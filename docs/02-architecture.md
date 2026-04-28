# 2. Architecture

This document describes the runtime architecture: which components exist,
what each one is responsible for, and how they collaborate when the proxy
is running.

## 2.1 Runtime components

```
                         ┌─────────────────────────────┐
                         │        main.py              │
                         │  • argparse / env override  │
                         │  • config.json loading      │
                         │  • banner + logging setup   │
                         │  • CA auto-install check    │
                         │  • orchestrates ProxyServer │
                         └───────────────┬─────────────┘
                                         │  asyncio.run(_run(config))
                                         ▼
                         ┌─────────────────────────────┐
                         │       ProxyServer           │   src/proxy_server.py
                         │                             │
                         │  • HTTP/CONNECT listener    │
                         │  • SOCKS5 listener          │
                         │  • Routing decisions        │
                         │  • Response cache           │
                         │  • CORS / preflight         │
                         │  • Streamed downloads       │
                         └───┬───────────┬─────────────┘
                             │           │
              MITM TLS to    │           │  Direct or SNI-rewrite TLS
              browser using  │           │  to target host (no relay)
                ┌────────────▼──┐    ┌───▼─────────────┐
                │  MITMCertMgr  │    │  Direct tunnel  │
                │  src/mitm.py  │    │  / SNI rewrite  │
                └───────┬───────┘    └─────────────────┘
                        │
                        │  decrypted HTTP
                        ▼
                ┌──────────────────────────┐
                │     DomainFronter        │      src/domain_fronter.py
                │                          │
                │  • Connection pool       │
                │  • Batch collector       │
                │  • Coalescing            │
                │  • Parallel range DL     │
                │  • Per-host stats        │
                │  • Fan-out racing        │
                └────────┬───────┬─────────┘
                         │       │
            HTTP/2 mux   │       │  HTTP/1.1 fallback
                         ▼       ▼
                ┌──────────────────────────┐
                │      H2Transport         │      src/h2_transport.py
                │   ssl + h2 (one conn)    │
                └────────────┬─────────────┘
                             │  TLS, SNI=www.google.com
                             │  Host: script.google.com
                             ▼
                ┌──────────────────────────┐
                │  Google front-end IP     │
                │  216.239.x.x  (default)  │
                └────────────┬─────────────┘
                             │
                             ▼
                ┌──────────────────────────┐
                │       Code.gs            │      apps_script/Code.gs
                │   doPost(e):             │
                │     • single  → fetch    │
                │     • batch   → fetchAll │
                └────────────┬─────────────┘
                             │  UrlFetchApp
                             ▼
                ┌──────────────────────────┐
                │      Target website      │
                └──────────────────────────┘
```

Auxiliary modules:

| Module | Used by | Purpose |
|--------|---------|---------|
| [`src/codec.py`](../src/codec.py) | DomainFronter, H2Transport | Decode `Content-Encoding`: gzip/deflate/brotli/zstd. |
| [`src/cert_installer.py`](../src/cert_installer.py) | main.py, --install-cert | Install `ca/ca.crt` into OS + browser trust stores. |
| [`src/google_ip_scanner.py`](../src/google_ip_scanner.py) | main.py --scan | TLS-probe candidate Google IPs to find the fastest. |
| [`src/lan_utils.py`](../src/lan_utils.py) | main.py | Discover this machine's IPv4 LAN addresses for log output. |
| [`src/logging_utils.py`](../src/logging_utils.py) | everywhere | Pretty colored logging with stable per-component colors. |
| [`src/constants.py`](../src/constants.py) | everywhere | Tunable defaults, host classification tables. |

## 2.2 Module dependency graph

The static import graph is intentionally a tree (no circulars):

```
                main.py
                  │
                  ├── proxy_server.py ──► domain_fronter.py ──► h2_transport.py
                  │                                       └──► codec.py
                  │                       └──► mitm.py
                  │
                  ├── cert_installer.py
                  ├── google_ip_scanner.py
                  ├── lan_utils.py
                  └── logging_utils.py

  All of the above also import constants.py for shared defaults.
```

Apps Script's `Code.gs` is independent — it ships separately and only
shares the wire format with `domain_fronter.py`.

## 2.3 Process model

The whole proxy runs as a **single Python process with one asyncio event
loop**. Concurrency comes from cooperative tasks:

- One asyncio task per accepted client connection (HTTP and SOCKS5).
- One persistent `H2Transport` task per relay connection (handles all
  outbound streams).
- Background tasks owned by `DomainFronter`:
  - **Pool maintenance** — closes stale connections.
  - **Pool warmer** — pre-opens idle connections to absorb burst traffic.
  - **Keepalive** — heartbeats the H1 pool to keep edge state warm.
  - **Stats logger** — logs per-host totals every 5 minutes.
  - **Batch timer** — see §2.5.

There is no thread or process pool. The `cryptography`, `h2`, and `gzip`
calls run on the event loop thread; their CPU cost is small relative to
network latency.

## 2.4 Connection life cycle

For an outbound TLS connection to Google:

1. `DomainFronter._open()` creates a TCP socket, sets `TCP_NODELAY`,
   connects to `connect_host:443` (the configured `google_ip`), and wraps
   it in TLS with `server_hostname` rotated round-robin from the SNI pool.
2. The TLS context is built once via `_ssl_ctx()` and uses `certifi` for
   CA verification when available. On Windows we fall back to the system
   trust store because shipping `certifi` there causes packaging issues.
3. The connection is kept in `DomainFronter._pool` (HTTP/1.1) or owned by
   `H2Transport` (HTTP/2), with a TTL (`CONN_TTL` = 45 s) and a min-idle
   target (`POOL_MIN_IDLE` = 15) for warm capacity.

When the client speaks HTTP/1.1 and the connection is idle for too long,
the maintenance task closes it and the warmer opens a fresh one. The H2
transport stays open as long as it can; on consecutive failures it's
disabled for 60 s and we fall back to the H1 pool.

## 2.5 The batch path

Apps Script's `UrlFetchApp` exposes `fetchAll()`, which fires up to ~50
HTTP requests in parallel **inside Google's data centers**. We exploit
this to amortize the relay's round-trip cost on bursty traffic (loading a
web page that pulls 30 sub-resources simultaneously).

```
   client request 1 ─┐                                    ┌─ batched response 1
   client request 2 ─┤   ┌──────────────┐    JSON {q:[…]} │
   client request 3 ─┼─► │ batch buffer │ ──────────────► │  Code.gs:_doBatch
   client request 4 ─┤   │  (5–50 ms)   │                 │   UrlFetchApp.fetchAll
   client request 5 ─┘   └──────────────┘                 └─ batched response 5
```

`DomainFronter._batch_submit()` accumulates pending payloads in a list. A
two-tier timer fires the batch:

- **Micro window** = 5 ms → flush even singletons fast.
- **Macro window** = 50 ms → wait longer if more requests are stacking up.

When the batch is sent, the response is split per-item and dispatched to
each caller's future. If `fetchAll` ever fails (Apps Script can sometimes
choke on large fan-outs) the batcher is disabled for a 60 s cooldown and
the requests are re-played individually. See
[`08-performance.md`](08-performance.md) for the detailed numbers.

## 2.6 The HTTP/2 path

When the optional `h2` package is installed (see
[`requirements.txt`](../requirements.txt)) the relay uses **a single
HTTP/2 connection** for all outbound calls. This is dramatically faster
than the H1 pool because:

- One TLS handshake amortizes across hundreds of streams.
- HPACK header compression eats the overhead of repeating the relay
  endpoint URL.
- HTTP/2 flow control lets us buffer burst responses without slow-start
  re-tuning per stream.

The H2 transport (`src/h2_transport.py`) is auto-reconnecting. When the
remote closes a connection, the transport opens a new one and re-sends
in-flight streams that haven't received headers yet (idempotency rules
apply: we only retry safe methods).

If H2 fails too often (`_H2_FAILURE_THRESHOLD` = 3 consecutive errors),
it's disabled for `_H2_FAILURE_COOLDOWN` (60 s) and the request goes via
the H1 pool instead. This protects users from an Apps Script frontend
node that's having a bad day.

## 2.7 Per-host routing state

`ProxyServer` keeps two short-term, in-memory dictionaries:

- `_direct_fail_until: dict[host -> unix_ts]`
  When a direct tunnel fails for a host, it gets blacklisted for
  10 minutes (`SCRIPT_BLACKLIST_TTL` doesn't apply here — see
  `_remember_direct_failure`). On subsequent connects we skip the direct
  attempt entirely and go straight to the relay.

- `DomainFronter._sid_blacklist: dict[script_id -> unix_ts]`
  When one of the configured Apps Script deployments fails or hits a
  hard timeout, it's blacklisted for `SCRIPT_BLACKLIST_TTL` (10 minutes)
  so traffic re-routes to the surviving deployments. The blacklist is
  bypassed if *all* deployments are blacklisted.

Both maps are small (one entry per recently-seen host / script) and never
persisted — restarting the proxy clears them.

## 2.8 Configuration and overrides

Configuration is layered, in increasing priority:

1. **Defaults in code** — `src/constants.py` and the static defaults in
   `ProxyServer.__init__` / `DomainFronter.__init__`.
2. **`config.json`** — loaded once at startup by `main.py`.
3. **Environment variables** — `DFT_CONFIG`, `DFT_AUTH_KEY`,
   `DFT_SCRIPT_ID`, `DFT_PORT`, `DFT_HOST`, `DFT_SOCKS5_PORT`,
   `DFT_LOG_LEVEL`.
4. **CLI flags** — `--port`, `--host`, `--socks5-port`,
   `--disable-socks5`, `--log-level`, etc.

The fields actually consumed by each component are listed in
[`06-configuration.md`](06-configuration.md).

## 2.9 Failure isolation

The architecture is designed so one failing piece doesn't take down the
proxy:

| Failure | Reaction |
|---------|----------|
| Apps Script returns 502 / non-JSON | Caller gets a 502 with a brief error body; the connection (H1 or H2) is recycled; per-script-ID failure counter increments. |
| TLS handshake to Google fails | The connection is dropped from the pool; a new one is opened on the next call. |
| Direct tunnel to a Google domain fails | Host is blacklisted for 10 min; subsequent requests use the relay path. |
| `cryptography` not installed | Proxy refuses to start; logs a precise instruction (`pip install cryptography`). |
| `h2` not installed | H2 path is silently disabled; H1 path takes over. Logged once at startup. |
| `brotli` / `zstandard` not installed | The relay advertises only `gzip, deflate` in `Accept-Encoding` so origins don't send a coding we can't decode. |
| `certifi` not installed (Windows / fallback) | TLS context falls back to OS trust store. |
| User Apps Script quota exhausted | Relay returns Google's HTML quota page; `_log_response_summary` detects rate-limit markers and logs `RATE LIMIT detected!` so the operator notices. |

A more detailed list of error → recovery pairs is in
[`10-troubleshooting.md`](10-troubleshooting.md).

## 2.10 Testing seams

The codebase doesn't ship unit tests but is structured to make them easy
to add:

- `DomainFronter` accepts a plain `dict` config — you can hand it any
  fixture without monkey-patching globals.
- The wire format of `Code.gs` is JSON only, so an in-process fake
  relay (an `aiohttp` test server, say) can stand in for `script.google.com`
  by pointing `google_ip` at `127.0.0.1` with `verify_ssl=false`.
- `MITMCertManager` uses `tempfile.mkdtemp()` for per-domain certs, so
  each test run is isolated.

For hands-on dev workflow see [`11-development.md`](11-development.md).
