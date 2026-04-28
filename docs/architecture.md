# Architecture

This document describes the internal architecture of MasterHttpRelayVPN in detail — component
responsibilities, data flow, threading model, and the key design decisions that shape the
implementation.

---

## Repository Layout

```
MasterHttpRelayVPN/
├── main.py                    # CLI entry point, asyncio lifecycle
├── setup.py                   # Interactive configuration wizard
├── start.bat / start.sh       # One-command launcher (venv + deps + wizard + run)
├── config.example.json        # Default / template configuration
├── requirements.txt           # Python dependencies
│
├── apps_script/
│   └── Code.gs                # Google Apps Script relay (deployed to Google)
│
├── ca/                        # Runtime-generated, git-ignored
│   ├── ca.crt                 # MITM CA certificate (install in browser)
│   └── ca.key                 # CA private key (never share)
│
└── src/                       # All Python source modules
    ├── proxy_server.py        # Core proxy — HTTP CONNECT + SOCKS5 + routing
    ├── domain_fronter.py      # Relay engine — TLS to Google, JSON relay, pool
    ├── h2_transport.py        # HTTP/2 multiplexed client
    ├── mitm.py                # CA + per-domain leaf certificate management
    ├── cert_installer.py      # Cross-platform CA trust store installer
    ├── codec.py               # Content-Encoding decompressor
    ├── google_ip_scanner.py   # IP latency prober
    ├── constants.py           # Shared tunable constants
    ├── logging_utils.py       # Colored aligned log formatter + banner
    └── lan_utils.py           # LAN IP discovery helpers
```

---

## Concurrency Model

The entire application runs on a single Python thread using **`asyncio`** cooperative multitasking.
There are no threads, no multiprocessing, and no blocking I/O calls on the hot path.

```
asyncio event loop
├── asyncio.Server (HTTP proxy, tcp)
│   └── _on_client()            per accepted socket
├── asyncio.Server (SOCKS5, tcp)
│   └── _on_socks_client()      per accepted socket
├── H2Transport._read_loop()    background coroutine (if h2 installed)
├── DomainFronter._pool_maintainer()   periodic idle-connection reaper
└── DomainFronter._stats_logger()      periodic per-host stats printout
```

Every accepted client connection becomes an independent coroutine. The `asyncio.Semaphore` in
`DomainFronter` caps simultaneous outbound relay calls at `SEMAPHORE_MAX = 50`.

---

## Request Lifecycle (HTTPS Site)

```
Browser → TCP connect → ProxyServer._on_client()
                            │
                      Parse "CONNECT host:port HTTP/1.1"
                            │
                      _handle_target_tunnel(host, port)
                            │
                      ┌─────▼──────────────────────────────┐
                      │         Routing Decision            │
                      │  1. block_hosts? → 403             │
                      │  2. bypass_hosts? → direct TCP     │
                      │  3. IP literal? → direct TCP       │
                      │  4. SNI-rewrite suffix? → Google   │
                      │     direct tunnel (YouTube, etc.)  │
                      │  5. Google domain + not excluded?  │
                      │     → Google direct tunnel         │
                      │  6. HTTPS → MITM relay             │
                      │  7. HTTP port 80 → plain relay     │
                      └─────┬──────────────────────────────┘
                             │  (path 6: MITM relay)
                      Send "200 Connection established"
                             │
                      Start TLS with browser using
                      MITMCertManager.get_server_context(host)
                             │
                      Read decrypted HTTP request from browser
                             │
                      Check ResponseCache (GET only)
                             │
                      DomainFronter.relay(url, method, headers, body)
                             │
                   ┌─────────▼──────────────────────────────┐
                   │       DomainFronter                     │
                   │                                         │
                   │  Build JSON payload:                    │
                   │  { k, m, u, h, b, ct, r }              │
                   │                                         │
                   │  Is batch window open?                  │
                   │   yes → add to micro/macro batch        │
                   │   no  → send immediately                │
                   │                                         │
                   │  Pick connection:                       │
                   │   H2Transport.request()  (if h2)        │
                   │   HTTP/1.1 pool socket   (fallback)     │
                   │                                         │
                   │  TLS connection target:                 │
                   │   connect_host = google_ip              │
                   │   SNI = rotating FRONT_SNI_POOL entry   │
                   │   Host header = script.google.com       │
                   │   path = /macros/s/{script_id}/exec     │
                   └─────────┬──────────────────────────────┘
                             │  HTTPS POST
                    ┌────────▼──────────────────┐
                    │  Google Apps Script        │
                    │  Code.gs doPost()          │
                    │                            │
                    │  Validate req.k == AUTH_KEY│
                    │  UrlFetchApp.fetch(req.u)  │
                    │  Return {s, h, b} JSON     │
                    └────────┬──────────────────┘
                             │  JSON response
                   Back in DomainFronter:
                   Decode base64 body
                   codec.decode(body, content_encoding)
                             │
                   Back in ProxyServer:
                   Store in ResponseCache if cacheable
                   Write HTTP response to browser
```

---

## Component Details

### `main.py` — Entry Point

Responsibilities:
- Parse CLI arguments (`argparse`)
- Load and validate `config.json`
- Apply environment-variable overrides (`DFT_*`)
- Apply CLI-argument overrides
- Refuse placeholder `auth_key` values
- Bootstrap the MITM CA if it doesn't exist
- Optionally auto-install the CA
- Adjust `listen_host` when `lan_sharing = true`
- Run `asyncio.run(_run(config))`

Key functions:

| Function | Description |
|----------|-------------|
| `parse_args()` | Defines all CLI flags |
| `main()` | Config load, validation, logging setup, asyncio start |
| `_run(config)` | Creates `ProxyServer`, calls `start()`/`stop()` |
| `_make_exception_handler(log)` | Suppresses benign Windows WinError 10054 noise |

---

### `src/proxy_server.py` — Core Proxy

The `ProxyServer` class is the heart of the application.

**Startup** (`ProxyServer.start()`):
1. Instantiates `MITMCertManager` (requires `cryptography`).
2. Instantiates `DomainFronter` with config values.
3. Opens `asyncio.Server` on `listen_host:listen_port` (HTTP proxy).
4. Optionally opens a second `asyncio.Server` on `socks5_port` (SOCKS5).

**Per-connection handling** (`_on_client`):
- Reads the first line from the browser socket.
- If it's a `CONNECT host:port` request → handles as HTTPS tunnel.
- Otherwise → reads full HTTP request and relays as plain HTTP.

**Routing** (`_handle_target_tunnel`):

The routing logic is a priority-ordered chain of checks:

| Priority | Condition | Action |
|----------|-----------|--------|
| 1 | `host` matches `block_hosts` | Return 403, close |
| 2 | `host` matches `bypass_hosts` | Direct TCP tunnel (no MITM) |
| 3 | Host is an IP literal | Direct TCP first; relay if port 80/443 fails |
| 4 | Host matches `SNI_REWRITE_SUFFIXES` (YouTube, etc.) | TLS to `google_ip` with SNI rewrite |
| 5 | Host is a Google domain not in exclude list | Direct TLS tunnel to `google_ip` |
| 6 | `port == 443` | MITM then relay through Apps Script |
| 7 | `port == 80` | Plain HTTP relay through Apps Script |

**SOCKS5 handling** (`_on_socks_client`):
- Only `CONNECT` (TCP) is supported; UDP ASSOCIATE is rejected.
- After the SOCKS5 handshake, falls through to `_handle_target_tunnel`.

**`ResponseCache`**:
- Simple LRU dict: `{url: (raw_response_bytes, expiry_timestamp)}`.
- Max size: 50 MB (configurable via `CACHE_MAX_MB`).
- TTL heuristics based on file extension (static assets get longer TTL).
- Only caches `GET` requests without authentication or cache-control headers.

---

### `src/domain_fronter.py` — Relay Engine

`DomainFronter` manages everything that happens between the proxy and Google's edge.

**Connection management**:

Two transport modes operate in parallel (falling back to HTTP/1.1 if HTTP/2 fails):

```
┌─────────────────────────┐    ┌──────────────────────────┐
│    H2Transport          │    │  HTTP/1.1 connection pool │
│  1 TLS socket           │    │  up to POOL_MAX = 50      │
│  100+ concurrent streams │    │  sockets                  │
│  round-robin SNI pool   │    │  CONN_TTL = 45 s TTL      │
└─────────────────────────┘    └──────────────────────────┘
         ▲ preferred                      ▲ fallback
```

HTTP/1.1 pool behavior:
- Minimum `POOL_MIN_IDLE = 15` idle connections maintained.
- Background `_pool_maintainer` coroutine periodically removes expired connections and
  refills the pool to the minimum.
- On startup, `WARM_POOL_COUNT = 30` connections are pre-opened ("warmup").

**Request batching**:

When many concurrent requests arrive in a short window, they are batched into a single
Apps Script call that uses `UrlFetchApp.fetchAll()`, which processes all URLs in parallel
on Google's side.

```
t=0ms   request A arrives  → opens micro-batch window (5 ms)
t=1ms   request B arrives  → added to batch
t=2ms   request C arrives  → added to batch
t=5ms   window closes      → one POST { k, q: [A, B, C] }
                                              ↓
                             Google fetchAll([A, B, C]) → parallel fetches
                                              ↓
                             one JSON response { q: [resA, resB, resC] }
```

Batch constraints: max `BATCH_MAX = 50` items per batch; stateful requests (containing
`Cookie`, `Authorization`, etc.) skip batching.

**GET coalescing**:

If two concurrent `GET` requests for the same URL arrive while one is already in flight,
the second one waits for and reuses the first's result (deduplication).

**Parallel range downloads**:

For large files (detected by file extension or minimum size threshold), `DomainFronter`
probes with a `HEAD` request to check `Accept-Ranges: bytes`, then splits the download
into chunks of `chunked_download_chunk_size` bytes that are fetched in parallel and
reassembled in order.

**SNI rotation**:

`_build_sni_pool()` constructs a list of SNI hostnames to use for new outbound TLS
connections. If `front_domain` is a `*.google.com` property, the pool defaults to
`["www.google.com", "mail.google.com", "accounts.google.com"]`. Each new TLS handshake
picks the next SNI round-robin.

**Multi-script load balancing**:

If `script_ids` is a list, relay calls are distributed round-robin across deployments.
A script ID is temporarily blacklisted (`SCRIPT_BLACKLIST_TTL = 600 s`) after repeated
failures.

**Per-host statistics**:

`HostStat` dataclass tracks `requests`, `cache_hits`, `bytes`, `total_latency_ns`, and
`errors` per destination hostname. Every `STATS_LOG_INTERVAL = 300 s` the top
`STATS_LOG_TOP_N = 10` hosts are logged.

---

### `src/h2_transport.py` — HTTP/2 Client

`H2Transport` wraps the `h2` library into an asyncio-friendly client.

Key design:
- One persistent TLS connection to `google_ip:443`.
- Each relay call opens a new HTTP/2 stream (`_StreamState`).
- A background `_read_loop` coroutine demultiplexes incoming frames and signals waiting
  coroutines via `asyncio.Event`.
- On connection loss, `H2Transport` automatically reconnects (with a `_H2_FAILURE_COOLDOWN`
  back-off to avoid hammering after repeated failures).
- Follows HTTP redirects by sending a new stream on the same connection.

Performance advantage:
```
HTTP/1.1 pool of 30 connections:
  max 30 concurrent relay calls

HTTP/2 single connection with 100 streams:
  max 100 concurrent relay calls
  zero TLS handshake cost per request
  HTTP/2 header compression (HPACK)
```

---

### `src/mitm.py` — MITM Certificate Manager

`MITMCertManager` enables transparent HTTPS interception.

**CA lifecycle**:
1. On first instantiation, checks if `ca/ca.key` and `ca/ca.crt` exist.
2. If not, generates a 2048-bit RSA CA, marks it as a CA (`BasicConstraints: CA=True`),
   and saves both PEM files. Sets `0o600` permissions on `ca.key` on POSIX.
3. The CA is valid for 3650 days (10 years).

**Per-domain certificate generation** (`get_server_context`):
1. Generates a new 2048-bit RSA key.
2. Signs a certificate valid for 365 days, with the domain as SAN (DNS or IP).
3. Writes the leaf cert + CA chain and key to a temp directory.
4. Creates and caches an `ssl.SSLContext` with `PROTOCOL_TLS_SERVER`.
5. The cached context is reused for all future connections to the same domain.

**Browser integration**:

The user (or the auto-installer) must add `ca/ca.crt` to the OS / browser trusted root
store once. After that, browsers accept all per-domain leaf certs silently.

---

### `src/cert_installer.py` — CA Installer

`install_ca(cert_path)` and `is_ca_trusted(cert_path)` provide cross-platform CA management.

| Platform | Install method | Trust check method |
|----------|---------------|-------------------|
| Windows | `certutil -addstore -user Root` (then system store, then PowerShell) | `certutil -user -store Root` + SHA-1 thumbprint |
| macOS | `security add-trusted-cert -k login.keychain-db` (then system keychain) | `security find-certificate -c MasterHttpRelayVPN` |
| Linux (Debian/Ubuntu) | Copy to `/usr/local/share/ca-certificates/`, `update-ca-certificates` | Check anchor dir + scan bundle |
| Linux (RHEL/Fedora) | Copy to `/etc/pki/ca-trust/source/anchors/`, `update-ca-trust extract` | Check anchor dir + scan bundle |
| Linux (Arch) | Copy to `/etc/ca-certificates/trust-source/anchors/`, `trust extract-compat` | Check anchor dir + scan bundle |
| Firefox (all) | `certutil -A -n MasterHttpRelayVPN -t CT,,` into each NSS profile db | N/A (best-effort) |

---

### `src/codec.py` — Content-Encoding Decoder

A thin wrapper around decompression libraries with graceful fallback:

| Encoding | Library | Fallback |
|----------|---------|---------|
| `gzip` | stdlib `gzip` | Never fails |
| `deflate` | stdlib `zlib` (tries both wrapped and raw) | Never fails |
| `br` | `brotli` (optional) | Pass through raw bytes |
| `zstd` | `zstandard` (optional) | Pass through raw bytes |
| Multi (`gzip, br`) | Applied in reverse order | Each layer falls back independently |

`supported_encodings()` returns the `Accept-Encoding` string advertising only what is
actually installed.

---

### `src/google_ip_scanner.py` — IP Scanner

Scans `CANDIDATE_IPS` (27 Google frontend IPs from multiple ASNs and regions) to find
the fastest reachable one.

Algorithm:
1. Create `asyncio.Semaphore(GOOGLE_SCANNER_CONCURRENCY)` to cap at 8 parallel probes.
2. For each IP, `_probe_ip()` opens a TLS connection to `ip:443` with the configured SNI.
3. Sends a minimal `HEAD / HTTP/1.1` request and reads the first 256 bytes.
4. Records round-trip latency in milliseconds or the error string.
5. Sorts results by latency (reachable first), prints a table, and recommends the fastest IP.

---

### `src/constants.py` — Shared Constants

Central location for all tunable defaults. Notable constant groups:

| Group | Constants | Purpose |
|-------|-----------|---------|
| Size caps | `MAX_REQUEST_BODY_BYTES`, `MAX_RESPONSE_BODY_BYTES`, `MAX_HEADER_BYTES` | Guard against runaway memory |
| Timeouts | `CLIENT_IDLE_TIMEOUT`, `RELAY_TIMEOUT`, `TLS_CONNECT_TIMEOUT`, `TCP_CONNECT_TIMEOUT` | Network robustness |
| Pool | `POOL_MAX`, `POOL_MIN_IDLE`, `CONN_TTL`, `SEMAPHORE_MAX`, `WARM_POOL_COUNT` | HTTP/1.1 pool sizing |
| Batch | `BATCH_WINDOW_MICRO`, `BATCH_WINDOW_MACRO`, `BATCH_MAX` | Batching timing |
| SNI pool | `FRONT_SNI_POOL_GOOGLE` | Rotation hostnames |
| Google routing | `GOOGLE_DIRECT_EXACT_EXCLUDE`, `GOOGLE_DIRECT_ALLOW_EXACT`, ... | Direct tunnel decisions |
| File extensions | `STATIC_EXTS`, `LARGE_FILE_EXTS` | Cache TTL + range download heuristics |
| Trace hosts | `TRACE_HOST_SUFFIXES` | Extra logging for specific sites |

---

### `apps_script/Code.gs` — Google Apps Script Relay

Deployed as a Google Apps Script web app. Receives POST requests from `DomainFronter` and
fetches the target URL using Google's `UrlFetchApp`.

**Request schema (single mode)**:

```json
{
  "k":  "auth_key",
  "m":  "GET",
  "u":  "https://example.com/path",
  "h":  { "Accept": "text/html", ... },
  "b":  "<base64-encoded body or null>",
  "ct": "application/json",
  "r":  true
}
```

**Request schema (batch mode)**:

```json
{
  "k": "auth_key",
  "q": [
    { "m": "GET", "u": "https://a.com/", "h": {}, ... },
    { "m": "GET", "u": "https://b.com/", "h": {}, ... }
  ]
}
```

**Response schema**:

```json
{ "s": 200, "h": { "content-type": "text/html", ... }, "b": "<base64>" }
```

**Key implementation notes**:
- `AUTH_KEY` must match `auth_key` in `config.json` exactly. Requests with wrong keys return
  `{ "e": "unauthorized" }`.
- `SKIP_HEADERS` strips hop-by-hop headers (`host`, `connection`, `content-length`, etc.)
  that `UrlFetchApp` manages itself. Browser capability headers (`sec-ch-ua-*`, `sec-fetch-*`)
  are intentionally kept because apps like Google Meet use them for browser gating.
- Batch mode uses `UrlFetchApp.fetchAll()` which processes all URLs in parallel inside
  Google's execution environment, significantly reducing total latency.
- Request bodies are base64-encoded by the Python client and decoded with
  `Utilities.base64Decode()` on the Apps Script side.

---

## Data Flow Diagram (Batch Request)

```
Browser           ProxyServer        DomainFronter        Google (Apps Script)
   │                   │                   │                       │
   │── GET /a ────────►│                   │                       │
   │── GET /b ────────►│                   │                       │
   │── GET /c ────────►│                   │                       │
   │                   │── relay(a) ──────►│                       │
   │                   │── relay(b) ──────►│── batch window 5ms ──►│
   │                   │── relay(c) ──────►│                       │
   │                   │                   │── POST {q:[a,b,c]} ──►│
   │                   │                   │                       │── fetchAll([a,b,c])
   │                   │                   │                       │     (parallel)
   │                   │                   │◄── {q:[rA,rB,rC]} ───│
   │◄── response A ───│◄── result A ──────│                       │
   │◄── response B ───│◄── result B ──────│                       │
   │◄── response C ───│◄── result C ──────│                       │
```

---

## Security Model

**What is secured:**
- Communication between `DomainFronter` and Google's edge is always TLS (the SNI presented
  matches Google's certificate; optionally verified against `certifi`).
- `auth_key` is transmitted inside the TLS-encrypted POST body; it never appears in the
  clear-text SNI or URL.
- The MITM CA private key is restricted to `0o600` on POSIX.

**What is NOT secured:**
- The proxy does not authenticate local clients. Any process on the same machine (or, if
  `lan_sharing` is enabled, any device on the LAN) can use the proxy.
- Installing the MITM CA into the OS trust store allows the proxy to silently intercept
  all HTTPS from any browser on the machine. This is intentional but represents a significant
  trust change.
- Apps Script has a daily execution quota (~20,000 requests/24 h per deployment). Exceeding
  it causes 429/502 errors until the quota resets at midnight Pacific Time.

---

## Performance Tuning

| Config Key | Default | Effect |
|-----------|---------|--------|
| `parallel_relay` | 1 | Fan-out relay across multiple instances in parallel |
| `script_ids` | — | Round-robin across multiple Apps Script deployments |
| H2 (auto) | on if `h2` installed | Multiplexes requests; significant throughput boost |
| `chunked_download_max_parallel` | 8 | Parallel chunks for large-file downloads |
| `chunked_download_chunk_size` | 512 KB | Per-chunk size for range downloads |
| `relay_timeout` | 25 s | Increase for very large responses |
| `tls_connect_timeout` | 15 s | Reduce if your Google IP is fast |
| `google_ip` | 216.239.38.120 | Use `--scan` to find the lowest-latency IP |
