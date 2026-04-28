# 5. Per-module reference

Reference for every Python module in the project, in the order they
appear in the call graph. Each entry lists the module's
responsibilities, public interface, key internal helpers, and the
trade-offs it makes. Pair this document with the actual files in
[`../src/`](../src/) — line numbers are anchors, not contracts.

## 5.1 `main.py`

**Role:** entry point. Loads configuration, applies env/CLI overrides,
sets up logging, ensures the MITM CA exists and is trusted, and starts
the asyncio event loop with the `ProxyServer`.

**Public CLI** (also see [`06-configuration.md`](06-configuration.md)):

```
python3 main.py [-c PATH] [-p PORT] [--host HOST] [--socks5-port N]
                [--disable-socks5] [--log-level LEVEL] [-v]
                [--install-cert] [--no-cert-check] [--scan]
```

**Notable details:**

- `_PLACEHOLDER_AUTH_KEYS` blocks startup if the user forgot to set
  a real password.
- The `_make_exception_handler` silences a benign Windows
  `ConnectionResetError` originating from
  `_ProactorBasePipeTransport._call_connection_lost` during socket
  cleanup; everything else falls through to the default asyncio
  handler.
- `--scan` runs the [Google IP scanner](#5_8-srcgoogle_ip_scannerpy)
  and exits.
- `--install-cert` runs the [cert installer](#5_7-srccert_installerpy)
  and exits. Without this flag the proxy still tries to install the
  CA on first run if it isn't already trusted, then continues.

## 5.2 `setup.py` (interactive wizard)

**Role:** writes a fresh `config.json` from a friendly Q&A. Lives at
the project root rather than under `src/`.

It loads `config.example.json` as the base, asks for the deployment
ID(s), suggests a 32-char `auth_key` (or accepts a user-supplied one),
prompts for LAN-sharing / port choices, and writes the resulting JSON
with sane indentation. If a `config.json` already exists it's backed
up to `config.json.bak`.

The wizard is also auto-launched by `start.sh` / `start.bat` on first
run.

## 5.3 `src/constants.py`

**Role:** the single source of truth for tunables.

Everything here is a Python constant; nothing else in the project
defines its own defaults for these values (DRY). Whenever you change
behaviour, look first to see if a constant already exists.

Notable groups:

- **Size caps** — `MAX_REQUEST_BODY_BYTES`, `MAX_RESPONSE_BODY_BYTES`,
  `MAX_HEADER_BYTES`.
- **Timeouts** — `CLIENT_IDLE_TIMEOUT`, `RELAY_TIMEOUT`,
  `TLS_CONNECT_TIMEOUT`, `TCP_CONNECT_TIMEOUT`.
- **Google IP scanner** — `CANDIDATE_IPS`, `GOOGLE_SCANNER_*`.
- **Pool & batching** — `POOL_MAX`, `POOL_MIN_IDLE`, `CONN_TTL`,
  `WARM_POOL_COUNT`, `BATCH_*`, `SEMAPHORE_MAX`, `SCRIPT_BLACKLIST_TTL`.
- **Routing tables** — `GOOGLE_DIRECT_ALLOW_*`,
  `GOOGLE_DIRECT_*_EXCLUDE`, `GOOGLE_OWNED_*`, `SNI_REWRITE_SUFFIXES`,
  `FRONT_SNI_POOL_GOOGLE`, `TRACE_HOST_SUFFIXES`.
- **Heuristics** — `STATIC_EXTS`, `LARGE_FILE_EXTS`,
  `STATEFUL_HEADER_NAMES`, `UNCACHEABLE_HEADER_NAMES`.
- **Caching** — `CACHE_MAX_MB`, `CACHE_TTL_*`.
- **Stats** — `STATS_LOG_INTERVAL`, `STATS_LOG_TOP_N`.

The version string `__version__` lives here too.

## 5.4 `src/proxy_server.py`

**Role:** the local proxy. It owns the listener sockets, the routing
state machine, the in-memory response cache, and the wire glue
between the browser/SOCKS5 client and the relay.

### 5.4.1 `ResponseCache`

Tiny LRU keyed by URL. Stores raw HTTP/1.1 byte responses with a
TTL. `parse_ttl` derives the TTL from the response (`max-age`,
content-type, file extension). Static assets get long TTLs; dynamic
content (HTML / JSON / `Set-Cookie` / `private` / `no-store`) are
never cached. Hard cap is `CACHE_MAX_MB` (50 MB).

### 5.4.2 `ProxyServer`

Public methods worth knowing:

| Method | Purpose |
|--------|---------|
| `__init__(config)` | Constructs `DomainFronter`, `MITMCertManager`, validates config, builds rule sets. |
| `start()` | Opens HTTP and (optionally) SOCKS5 listeners; runs `serve_forever`. |
| `stop()`  | Cancels listeners and outstanding client tasks; calls `fronter.close()`. |
| `_on_client(reader, writer)` | Top-level HTTP handler. |
| `_on_socks_client(reader, writer)` | Top-level SOCKS5 handler. |
| `_handle_target_tunnel(host, port, reader, writer)` | Decides direct / sni-rewrite / mitm / plain-http (see [`03-traffic-flow.md`](03-traffic-flow.md) §3.3). |
| `_do_direct_tunnel(...)` | Splice raw TCP bytes between client and target. |
| `_do_sni_rewrite_tunnel(...)` | MITM the browser, then re-handshake outbound with rewritten SNI. |
| `_do_mitm_connect(...)` | MITM TLS, run `_relay_http_stream`. |
| `_do_plain_http_tunnel(...)` | Like above without the start_tls step. |
| `_relay_http_stream(...)` | Loop: read decrypted requests, relay, write back. |
| `_relay_smart(...)` | Pick `relay()` or `relay_parallel()` based on URL/headers. |
| `_maybe_stream_download(...)` | Hand off large file downloads to the streaming path. |
| `_cors_preflight_response(...)` / `_inject_cors_headers(...)` | Locally answer / patch CORS so cross-origin XHR works. |
| `_log_response_summary(...)` | Inspect non-2xx + traced hosts and log a one-line summary including rate-limit detection. |

Internal state worth noting:

- `_block_hosts`, `_bypass_hosts`: tuples of `(exact_set, suffix_tuple)`
  built by `_load_host_rules`. Lookup is O(1) for exact + O(n) for
  suffix.
- `_direct_fail_until: dict[host, unix_ts]`: per-host short-term
  blacklist of direct connections (see `_remember_direct_failure`,
  `_direct_temporarily_disabled`).
- `_hosts: dict[str, str]`: optional manual DNS overrides from the
  config; checked before any built-in routing rule.
- `_download_extensions` / `_download_any_extension`: parsed once
  in `_normalize_download_extensions`. Supports `*` / `.*` to opt
  *all* GET downloads into the parallel-range path.

### 5.4.3 Helpers at the top of the file

- `_is_ip_literal(host)` — strips `[]` and tries
  `ipaddress.ip_address`.
- `_parse_content_length(header_block)` — extracts a single
  `Content-Length` integer; returns 0 on absence/malformed.
- `_has_unsupported_transfer_encoding(...)` — true if the request
  uses a non-`identity` Transfer-Encoding (we don't stream chunked
  bodies through the relay).

## 5.5 `src/domain_fronter.py`

**Role:** the relay client. Talks to Apps Script over TLS, manages
the connection pool, the H2 transport, the batch collector, the
coalescer, the parallel range downloader, and per-host stats.

### 5.5.1 `DomainFronter` lifecycle

1. `__init__(config)` reads everything it needs and constructs
   helpers; nothing happens on the network yet.
2. First call to `relay()` triggers `_warm_pool()`, which opens
   `WARM_POOL_COUNT` (30) HTTP/1.1 connections in the background to
   absorb burst traffic, and primes the H2 transport.
3. Background tasks (started lazily): `_maintenance_task`,
   `_keepalive_task`, `_warm_task`, `_stats_task`, `_batch_task`.
4. `close()` cancels every background task and tears the pool down.

### 5.5.2 Connection management

- `_pool: list[(reader, writer, t_created)]` — LIFO list of idle
  TLS connections to Google.
- `_pool_lock: asyncio.Lock` — guards mutations.
- `_acquire()` checks TTL (`CONN_TTL = 45 s`), pops a healthy
  connection or opens a fresh one; eagerly schedules a replacement
  via `_add_conn_to_pool()` so a request never has to wait for a
  re-warm.
- `_release()` returns a connection if it's still young and
  hasn't been closed by the remote.
- `_open()` does the actual TLS handshake, with `TCP_NODELAY` set
  so small writes don't wait for Nagle (~40 ms savings per H2 frame
  burst).
- `_next_sni()` rotates through `_sni_hosts` so DPI can't
  fingerprint "always one SNI".

### 5.5.3 Multi-script support

When `config.script_ids` is a list, `_next_script_id` round-robins
across them, skipping any in `_sid_blacklist` (set by
`_blacklist_sid` for `SCRIPT_BLACKLIST_TTL`). Per-host stickiness is
handled by `_script_id_for_key(host)` (sticky by hash so the same
host always lands on the same script — important for sites that
care about session continuity).

If `config.parallel_relay > 1` and at least two non-blacklisted
script IDs are available, `_relay_fanout` races multiple scripts
for the same payload and keeps the first non-error response.

### 5.5.4 Batching, coalescing, retry

- `_batch_submit(payload)` — accumulates pending requests and
  flushes them via `fetchAll`. Two-tier timer (5 ms / 50 ms) per
  `_batch_timer`. Hard cap 50 / batch.
- `_coalesced_submit(key, payload)` — for concurrent identical GETs
  (no Range), deduplicates: only one outbound request, all callers
  share the future.
- `_relay_with_retry(payload)` — chooses H2/H1, retries safe methods
  (`GET`/`HEAD`/`OPTIONS`) up to twice on transport errors.

### 5.5.5 Parallel range downloads

`relay_parallel` and `stream_parallel_download` implement
RFC 7233-style range chunking to overcome the per-call ~2 s Apps
Script latency on big files:

1. Initial probe: `Range: bytes=0-<chunk-1>` — succeeds with `206`
   if the origin supports ranges.
2. Parse `Content-Range: bytes 0-N/TOTAL` to get total size.
3. Spawn up to `chunked_download_max_parallel` (8 default) range
   fetches in flight at once via H2 multiplexing.
4. Stream chunks to a `tempfile.SpooledTemporaryFile`, then to the
   client.

Per-host failures (parallel returns 200 instead of 206, etc.)
disable streaming for that host for `_DOWNLOAD_STREAM_COOLDOWN`
(300 s) so we fall back gracefully to single-shot relay.

### 5.5.6 Stats

`_per_site: dict[host, HostStat]` collects request counts, cache
hits, bytes, cumulative latency, errors. `_stats_task` logs the top
`STATS_LOG_TOP_N` (10) hosts every `STATS_LOG_INTERVAL` (300 s).

## 5.6 `src/h2_transport.py`

**Role:** a thin asyncio wrapper around the `h2` package that gives
us a single persistent HTTP/2 connection.

### 5.6.1 Why a custom transport?

`aiohttp` and `httpx` both support HTTP/2, but bringing them in
would balloon the dependency footprint (the proxy is meant to run
on a Raspberry Pi or a Termux Android shell). The bare `h2` library
is just a state machine; we feed it bytes and it tells us what to
write.

### 5.6.2 Lifecycle

- `H2Transport(connect_host, sni_host, …)` is constructed once by
  `DomainFronter` and cached in `self._h2`.
- `connect()` opens a TLS socket with ALPN
  `["h2", "http/1.1"]`. If the server picks `h2`, we initialize an
  `h2.connection.H2Connection`, send `SETTINGS` (with a generous
  `MAX_CONCURRENT_STREAMS`), and start a background reader task.
- `request(...)` allocates a stream id, writes headers (and body
  if any), then awaits a `_StreamState.done` event populated by the
  reader as `ResponseReceived` / `DataReceived` / `StreamEnded`
  events arrive.
- Auto-reconnect: if the reader sees a `ConnectionTerminated`, it
  marks the transport unhealthy. The next request reconnects.

### 5.6.3 Why streams instead of pool

A pool of 30 H1 connections gives 30 concurrent requests. One H2
connection gives `min(local_cap, server_cap)` concurrent streams,
typically 100+. For burst page loads that pull dozens of resources,
the H2 path easily doubles the perceived throughput.

## 5.7 `src/cert_installer.py`

**Role:** install the local CA into OS and browser trust stores.

| Platform | Strategy |
|----------|----------|
| Windows | `certutil -addstore -user Root <crt>` (no admin); falls back to system store; falls back to PowerShell `Import-Certificate`. |
| macOS | `security add-trusted-cert -d -r trustRoot -k ~/Library/Keychains/login.keychain-db <crt>`. |
| Linux | Detects `update-ca-certificates` (Debian/Ubuntu), `update-ca-trust` (RHEL/Fedora), or `trust anchor` (Arch). Copies the cert to the right system path and updates the bundle. |
| Firefox / NSS | If `certutil` (NSS) is on PATH and a Firefox profile exists, runs `certutil -A -n MasterHttpRelayVPN -t "C,," -i <crt> -d sql:<profile>`. |

`is_ca_trusted(path)` does a best-effort check (`certutil
-verifystore Root` on Windows; OpenSSL verify on macOS/Linux) so
`main.py` only runs the installer on first launch.

## 5.8 `src/google_ip_scanner.py`

**Role:** TLS-probe each entry in `CANDIDATE_IPS` from
[`constants.py`](../src/constants.py), measure latency, and print a
ranked table. Used when the configured `google_ip` becomes slow or
blocked.

Algorithm: open a TLS connection to `ip:443` with
`server_hostname=front_domain`, send a tiny HEAD request, read 256
bytes, close. Time the full round-trip.

Concurrency: bounded by `GOOGLE_SCANNER_CONCURRENCY` (8). Per-IP
timeout: `GOOGLE_SCANNER_TIMEOUT` (4 s).

## 5.9 `src/mitm.py`

**Role:** generate a self-signed CA on first run, mint per-domain
leaf certificates on demand, hand back a ready-to-use
`ssl.SSLContext` to `ProxyServer`.

- CA is stored at `<project>/ca/{ca.crt,ca.key}` (10-year validity,
  RSA-2048, marked CA with `path_length=0`).
- Leaf certs are 1-year validity, RSA-2048, with the SAN set to the
  exact domain (or IP literal if applicable).
- Leaf cert files are written under a `tempfile.mkdtemp` directory
  scoped to the process (cleared on exit by the OS).
- Filename safety: IPv6 literals like `[::1]` are sanitised by
  `_safe_domain_filename` so the temp file path is valid on
  Windows.

`get_server_context(domain)` caches the SSL context per domain; the
first call costs RSA keygen, subsequent calls are O(1).

## 5.10 `src/codec.py`

**Role:** decode `Content-Encoding`. Stdlib `gzip`/`deflate`
always; `brotli` and `zstandard` if installed. `decode(body, enc)`
is robust — on any decompression error it returns the original
bytes (so a misbehaving origin can't crash a request).
`supported_encodings()` builds the `Accept-Encoding` value the
relay advertises (so origins don't send `br` / `zstd` if we can't
decode them).

## 5.11 `src/lan_utils.py`

**Role:** discover the machine's IPv4 LAN address(es) for log
output when `lan_sharing` is enabled.

The implementation deliberately uses only the standard library so
that Windows users don't need a C compiler (the project previously
depended on `netifaces`, which is a packaging mess). The two
strategies are: (1) UDP "connect trick" (kernel picks the source
address for `192.0.2.1:80`); (2) `getaddrinfo(hostname, AF_INET)`
to enumerate multi-homed hosts.

## 5.12 `src/logging_utils.py`

**Role:** pretty colored logging.

- `configure(level, stream)` installs a `PrettyFormatter` on the
  root logger and removes any prior pretty handler so repeated
  configures don't stack.
- Per-component colors are stable (Main = cyan, Proxy = blue,
  Fronter = purple, H2 = teal, MITM = orange, Cert = magenta).
- An `_AsyncioNoiseFilter` suppresses the harmless
  `returning true from eof_received() has no effect when using ssl`
  warning that Python's stdlib emits during MITM `start_tls`.
- Auto-detects color support: respects `NO_COLOR`, `FORCE_COLOR`,
  and falls back gracefully on dumb terminals. On Windows it
  attempts to enable VT escapes via the Console API.

## 5.13 `apps_script/Code.gs`

See [`04-apps-script-protocol.md`](04-apps-script-protocol.md) for
the wire format. The script is intentionally tiny (~140 lines of
JS) because:

- Apps Script editing is awkward; we want to minimise the surface
  the user has to copy/paste/redeploy.
- Anything that can be done locally (header rewriting, retry,
  caching) should be done locally so we don't burn quota.
- Apps Script execution time counts against the daily quota — keep
  per-call work minimal.
