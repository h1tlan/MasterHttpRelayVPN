# Module: `src/domain_fronter.py`

**Role:** Apps Script relay engine. Manages outbound connections to Google's edge, serialises
requests into the relay JSON protocol, handles batching, HTTP/2 multiplexing, parallel range
downloads, SNI rotation, multi-deployment load balancing, and per-host statistics.

---

## Overview

```
DomainFronter.relay(url, method, headers, body)
        │
        ├── Stateful? (has cookie / auth / referer)
        │   yes → skip coalescing and batching
        │   no  → enter coalescing/batching path
        │
        ├── GET coalescing — is the same URL already in flight?
        │   yes → wait for that result and return it
        │   no  → proceed
        │
        ├── Batch window open?
        │   yes → add to pending batch; await batch completion event
        │   no  → open a new batch window and send when full / expired
        │
        └── Build JSON payload { k, m, u, h, b, ct, r }
                │
                ├── H2Transport available?
                │   yes → H2Transport.request(method, url, headers, body)
                │   no  → HTTP/1.1 pool socket
                │
                └── POST to https://script.google.com/macros/s/{id}/exec
                        │
                        └── Decode response → (status, headers, body)
```

---

## Classes

### `HostStat`

```python
@dataclass
class HostStat:
    requests: int = 0
    cache_hits: int = 0
    bytes: int = 0
    total_latency_ns: int = 0
    errors: int = 0
```

Accumulated per-destination-host counters. Used by `DomainFronter._stats_logger` to print
periodic summaries.

---

### `DomainFronter`

#### Constructor

```python
DomainFronter(config: dict)
```

Key initialization steps:
1. Build the SNI rotation pool (`_build_sni_pool`).
2. Select script IDs (single `script_id` or `script_ids` list).
3. If `h2` is installed, create `H2Transport`.
4. Create the HTTP/1.1 asyncio semaphore and connection pool.
5. Start background tasks: `_pool_maintainer`, `_stats_logger`.
6. Warm the connection pool (`_warm_pool`).

---

## Key Public Methods

### `async relay(url, method, headers, body, *, stateful=False, follow_redirects=True)`

Send one HTTP request through the Apps Script relay.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `url` | str | Target URL |
| `method` | str | HTTP method |
| `headers` | dict[str, str] | Browser-supplied request headers |
| `body` | bytes or None | Request body |
| `stateful` | bool | Bypass coalescing and batching |
| `follow_redirects` | bool | Whether Apps Script should follow redirects |

**Returns:** `(status: int, headers: dict, body: bytes)`

**Raises:** `Exception` on timeout, network error, or Apps Script error response.

---

### `async stop()`

Cancel background tasks, close all pooled connections, close `H2Transport`.

---

## Internal Mechanisms

### HTTP/1.1 Connection Pool

```
┌─────────────────────────────────────────────────────────┐
│  _pool: list[asyncio.StreamWriter]  (idle connections)  │
│  _pool_lock: asyncio.Lock                               │
│  _pool_semaphore: asyncio.Semaphore(SEMAPHORE_MAX=50)   │
└─────────────────────────────────────────────────────────┘
```

- `_get_connection()` — acquire semaphore, pop an idle connection from the pool or open a new one.
- `_return_connection(writer)` — push a healthy connection back to the pool.
- `_pool_maintainer()` — runs every 5 s; closes connections older than `CONN_TTL = 45 s`;
  refills pool to `POOL_MIN_IDLE = 15` connections.
- `_warm_pool()` — pre-opens `WARM_POOL_COUNT = 30` connections at startup so the first wave
  of requests doesn't wait for TLS handshakes.

Each connection is a TLS socket to `google_ip:443` with:
- SNI = next entry from the SNI rotation pool.
- `Host: script.google.com`.
- Keep-Alive (`Connection: keep-alive`, `Keep-Alive: timeout=45`).

### Batch Logic

```
t=0     relay(A) called → _batch_event is None → create new event
         open micro-batch window (BATCH_WINDOW_MICRO = 5 ms)
t=1ms   relay(B) called → _batch_event exists → subscribe to it
t=2ms   relay(C) called → _batch_event exists → subscribe to it
t=5ms   micro-window expires
         if queue < BATCH_MAX and load high → extend with macro-window (50 ms)
         otherwise → send batch { k, q: [A, B, C] }
         signal all waiters with results
```

Stateful requests skip this path entirely and are sent individually.

### GET Coalescing

Tracks in-flight GET requests in `_in_flight: dict[str, asyncio.Future]`.
- If the same URL is already in flight, the new caller awaits the same future.
- On completion, the result is broadcast to all waiters.
- Stateful requests and requests with `Range` headers skip coalescing.

### SNI Rotation

`_sni_idx` is incremented (modulo pool size) each time a new TLS connection is opened. The pool
defaults to `["www.google.com", "mail.google.com", "accounts.google.com"]` when `front_domain`
is a Google property.

Each SNI in the pool reaches the same Google edge IP, so rotating the SNI does not break routing
but makes the DPI fingerprint less static.

### Multi-Script Round-Robin

When `script_ids` has multiple entries:
- `_script_idx` is incremented per relay call (modulo active IDs).
- A script ID is added to `_blacklist: dict[str, float]` after `_H2_FAILURE_THRESHOLD`
  consecutive failures.
- `_get_script_id()` skips blacklisted IDs. After `SCRIPT_BLACKLIST_TTL = 600 s`, the ID is
  removed from the blacklist and retried.

### Parallel Range Downloads

Triggered when:
1. File extension is in `chunked_download_extensions` (or `".*"` matches all).
2. A HEAD request confirms `Accept-Ranges: bytes` and `Content-Length >= chunked_download_min_size`.

Algorithm:
1. Calculate number of chunks: `ceil(total / chunk_size)`, capped at `max_chunks`.
2. Launch up to `max_parallel` concurrent `relay()` calls with `Range` headers.
3. Collect all chunks.
4. Assemble in order.
5. Build a synthetic HTTP response with the reassembled body.

### H2 Failure Handling

`H2Transport` tracks consecutive failures with `_h2_fail_count`. After
`_H2_FAILURE_THRESHOLD = 3` consecutive failures:
- `_h2_disabled_until` is set to `now + _H2_FAILURE_COOLDOWN = 60 s`.
- All relay calls fall back to the HTTP/1.1 pool.
- After the cooldown, the next relay call attempts to reconnect H2.

### Per-Host Statistics

`_host_stats: dict[str, HostStat]` accumulates counters keyed by the request hostname.
`_stats_logger()` runs every `STATS_LOG_INTERVAL = 300 s` and logs the top
`STATS_LOG_TOP_N = 10` hosts by request count.

---

## Module Function

### `_build_sni_pool(front_domain, overrides) → list[str]`

Constructs the SNI hostname rotation list. See [api_reference.md](../api_reference.md) for
the full specification.

---

## Configuration Keys Read

| Key | Default | Description |
|-----|---------|-------------|
| `google_ip` | `216.239.38.120` | Connect target |
| `front_domain` | `www.google.com` | Default SNI |
| `front_domains` | — | Override SNI pool |
| `script_id` | *(required)* | Single deployment ID |
| `script_ids` | — | Multiple deployment IDs |
| `auth_key` | *(required)* | Relay authentication |
| `verify_ssl` | `true` | Verify Google edge cert |
| `relay_timeout` | 25 | Per-relay timeout (s) |
| `tls_connect_timeout` | 15 | TLS connect timeout (s) |
| `parallel_relay` | 1 | Fan-out multiplier |
| `chunked_download_*` | various | Range-download settings |
