# 8. Performance

This document explains the optimizations the proxy uses to feel
fast despite every request having to round-trip through Google's
serverless platform.

## 8.1 The fundamental cost

A single Apps Script `UrlFetchApp.fetch()` call takes **~1.5–2.5
seconds** of latency from end to end. Most of that is Apps Script
container startup, billing accounting, and upstream fetch — there's
no way to speed up a single relay round-trip below that floor.

So the strategy is: **reduce the number of round-trips and overlap
the unavoidable ones.**

## 8.2 Connection pool warming

Implemented in `DomainFronter._warm_pool()`, `_refill_pool()`,
`_pool_maintenance_loop()`, `_keepalive_loop()`.

- On first call to `relay()`, open `WARM_POOL_COUNT` (30) HTTP/1.1
  TLS connections to Google in parallel.
- Maintain `POOL_MIN_IDLE` (15) idle connections at all times.
- Each connection has TTL `CONN_TTL` (45 s); when checked out and
  found stale, it's discarded and a fresh one opens in the
  background eagerly.
- Connections are LIFO-popped: the freshest connection is reused
  first (warm CPU caches at the edge).

Without warming, the *first* request after startup would pay 1×
TLS handshake + 1× relay = ~3 s. With warming the user sees only
the relay time.

## 8.3 HTTP/2 multiplexing

Implemented in [`src/h2_transport.py`](../src/h2_transport.py).

A single H2 connection multiplexes 100+ concurrent streams. For a
typical web page that pulls 30 sub-resources:

- **H1 pool**: 30 connections × 1 in-flight request each = 30
  requests in parallel. Realistic peak ≈ 30 / 2 s = 15 RPS.
- **H2 multiplex**: 1 connection × 100 streams = 100 in-flight.
  Realistic peak ≈ 100 / 2 s = 50 RPS.

H2 also amortises:

- TLS handshake (one per H2 lifetime, not one per H1 connection).
- HPACK header table — repeating long Apps Script URLs costs
  almost nothing after the first request.

When H2 fails 3 times consecutively (`_H2_FAILURE_THRESHOLD`),
the path is disabled for `_H2_FAILURE_COOLDOWN` (60 s) and the H1
pool takes over.

## 8.4 Batched relay (`fetchAll`)

Implemented in `DomainFronter._batch_submit()` /
`_batch_timer()` / `_batch_send()` /
`_relay_batch()`, served by `Code.gs._doBatch()`.

When multiple relay calls overlap on our side, we collect them
into one outbound request and ask Apps Script to issue them in
parallel inside Google's data centers via `UrlFetchApp.fetchAll`.

```
Local:     [req1, req2, req3, req4, req5]   one HTTP request
                            │
                            ▼
Apps Script:               fetchAll  →  5 origin fetches in parallel
                            │
                            ▼
Local:    [resp1, resp2, resp3, resp4, resp5]
```

One round-trip serves up to **50 requests** (`BATCH_MAX`). The
batch timer is two-tier:

- **Micro window** (5 ms) — flush singletons quickly.
- **Macro window** (50 ms) — wait if more requests are stacking up.

This is one of the largest wins in the codebase: a typical page
load goes from N × 2 s (sequential) to ⌈N / 50⌉ × 2 s (batched).

## 8.5 Request coalescing

Implemented in `_coalesced_submit()`.

If two browser tabs / iframes / preloaders kick off the *same*
GET at the same time, the second caller doesn't make an
independent relay request — it waits on the first caller's
future. Coalescing key includes a small set of vary-headers
(`accept`, `accept-language`, `user-agent`, `sec-fetch-*`) so
different identities still get separate fetches.

GETs with `Range` headers are *never* coalesced (each chunk has
to hit the origin independently).

## 8.6 Parallel range downloads

Implemented in `relay_parallel()` and
`stream_parallel_download()`.

Big files are fetched as N concurrent range requests via H2
streams:

```
GET file.iso  (12 MB)
   └► probe Range: bytes=0-524287          → 206, total=12 MB
   └► spawn ranges:
        bytes=524288-1048575
        bytes=1048576-1572863
        ... up to 8 concurrent
   └► chunks streamed to a SpooledTemporaryFile, then to client
```

Knobs (configurable, see
[`06-configuration.md`](06-configuration.md)):

| Knob | Default | What it does |
|------|---------|--------------|
| `chunked_download_min_size` | 5 MiB | Skip parallelization for small files. |
| `chunked_download_chunk_size` | 512 KiB | Per-range size. |
| `chunked_download_max_parallel` | 8 | Concurrent ranges in flight. |
| `chunked_download_max_chunks` | 256 | Soft cap; chunk size is auto-raised for huge files. |

Failure modes:

- Origin returns `200` instead of `206` → fall back to single
  relay (no range support).
- Per-host `_DOWNLOAD_STREAM_COOLDOWN` (300 s) blacklist when
  ranges return inconsistent totals or short chunks. Subsequent
  downloads to that host use the simple path.

## 8.7 Local response cache

Implemented in `ProxyServer.ResponseCache`.

- LRU keyed by URL, bounded by `CACHE_MAX_MB` (50 MiB).
- TTL derived from response (`max-age`, content-type, file
  extension). Static assets get long TTLs; dynamic content
  (HTML / JSON / `Set-Cookie` / `private` / `no-store`) is never
  cached.
- Skipped entirely for non-GET requests, requests with bodies,
  or requests carrying state-revealing headers (`Cookie`,
  `Authorization`, `Range`, `If-*`, `Cache-Control`,
  `Pragma`).

Effective hit rate on a "browse the same news site for 30
minutes" workload is ~30–40% (most of the wins are CSS/JS/fonts,
which are also the largest payloads).

## 8.8 Fan-out racing across deployments

Implemented in `_relay_fanout()`.

When `parallel_relay > 1` and at least two non-blacklisted
script IDs are configured, the proxy sends the same request to
N deployments simultaneously and uses whichever responds first.
The losing requests are cancelled.

This is the simplest defense against tail latency: when one
Apps Script container is cold (5–10 s) and another is warm
(2 s), the user sees 2 s.

Limited to safe / idempotent methods (`GET`, `HEAD`, `OPTIONS`)
to avoid duplicated side effects.

## 8.9 Per-host stickiness

`_script_id_for_key(host)` hashes the host to one of the
configured script IDs. Sites that care about server-side state
(login flows, OAuth, session cookies tied to outbound IP) thus
land on the same Apps Script account every time. This sacrifices
a bit of load-balance smoothness in exchange for not breaking
auth flows.

## 8.10 SNI rotation

`_build_sni_pool()` (and `_next_sni()` round-robin in
`H2Transport.connect`) rotates across `FRONT_SNI_POOL_GOOGLE`
on each new outbound TLS handshake, e.g.:

```
www.google.com → mail.google.com → accounts.google.com → ...
```

This isn't a performance optimization per se, but it prevents DPI
boxes from learning "this client always SNI's `www.google.com` —
suspicious" patterns. Some shaped DPI deployments aggressively
throttle constant-SNI flows; rotation sidesteps that.

## 8.11 Static-asset extension hint

`STATIC_EXTS` and `LARGE_FILE_EXTS` in `constants.py` drive
several heuristics:

- Cache TTL: long for `STATIC_EXTS`.
- Should this go via parallel-range? Yes for `LARGE_FILE_EXTS`.
- Is this a stateless GET we can coalesce? Yes for `STATIC_EXTS`
  unless headers say otherwise.

These tables are pre-computed sets / tuples for O(1) lookups
where possible, O(small-N) for suffix scans.

## 8.12 Bytes-on-the-wire optimizations

- **TCP_NODELAY** is set on the outbound socket so small frames
  are sent immediately rather than waiting for Nagle (~40 ms
  per H2 burst saved).
- **`Accept-Encoding`** is built from `codec.supported_encodings()`
  so origins don't waste bandwidth sending us a coding we'd just
  pass through. Brotli and zstd routinely save 15–25% over gzip on
  HTML/JS.
- **Header stripping** removes user-IP-leaking headers before
  they hit the relay, which also shrinks the HPACK / JSON
  payload.

## 8.13 What you can tune for your network

If your bottleneck is...

| Symptom | Likely cause | Knob |
|---------|--------------|------|
| First click is slow, subsequent fine | Cold pool / no H2 | Wait or precompile dependencies; install `h2`. |
| Heavy traffic stalls after a while | Apps Script quota for one deployment | Add more deployments to `script_ids`. |
| Tail latency spikes | A bad container | Set `parallel_relay: 2` or `3`. |
| Big downloads are still slow | Single relay path | Confirm `chunked_download_extensions` matches your file types; raise `chunked_download_max_parallel`. |
| Latency to Google itself is high | Wrong frontend IP | `python main.py --scan` and pick a faster IP. |
| Browser feels "stuck" reading tons of small files | Pool exhaustion | Install `h2`; consider raising `POOL_MAX` if you've patched `constants.py`. |
| Streaming downloads keep falling back to single relay | Origin doesn't honor ranges | Nothing to do; not all origins support `Range`. |
