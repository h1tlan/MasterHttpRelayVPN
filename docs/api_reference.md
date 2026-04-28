# API Reference

This document describes the public-facing Python interfaces of MasterHttpRelayVPN. Since the
project is a self-contained application rather than a library, "public API" means the classes and
functions you would use if embedding, extending, or testing the components.

All source files live under `src/`. Add that directory to `sys.path` to import them
(as `main.py` does automatically).

---

## `proxy_server.py`

### `class ResponseCache`

An in-memory LRU response cache that avoids repeated relay calls for the same resource.

```python
from proxy_server import ResponseCache
cache = ResponseCache(max_mb=50)
```

#### `ResponseCache(max_mb: int = 50)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `max_mb` | int | Maximum cache size in megabytes. Individual entries larger than `max_mb / 4` are never cached. Default: 50. |

#### `ResponseCache.get(url: str) → bytes | None`

Return the cached raw HTTP response bytes for `url`, or `None` on cache miss or expiry.
Updates `self.hits` / `self.misses` counters.

#### `ResponseCache.put(url: str, raw_response: bytes, ttl: int = 300) → None`

Store `raw_response` under `url` with a TTL of `ttl` seconds. Silently ignored if the entry is
too large or `raw_response` is empty. Evicts least-recently-inserted entries to stay within the
size cap.

#### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `hits` | int | Cumulative cache hit count |
| `misses` | int | Cumulative cache miss count |

---

### `class ProxyServer`

The core asyncio proxy server. Accepts HTTP CONNECT and SOCKS5 CONNECT connections from browsers
and routes them through the relay.

```python
from proxy_server import ProxyServer
server = ProxyServer(config)
```

#### `ProxyServer(config: dict)`

Constructs the server but does not open any sockets. Call `await server.start()` to bind.

`config` is the parsed `config.json` dictionary. See [configuration.md](configuration.md) for all
recognized keys.

Raises `SystemExit` with a helpful message if `cryptography` is not installed (required for MITM).

#### `async ProxyServer.start() → None`

- Creates `MITMCertManager` and `DomainFronter`.
- Starts the HTTP proxy `asyncio.Server` on `listen_host:listen_port`.
- Starts the SOCKS5 `asyncio.Server` on `socks5_port` (if `socks5_enabled`).
- Runs indefinitely until `stop()` is called or the loop is cancelled.

#### `async ProxyServer.stop() → None`

Gracefully shuts down both servers and the `DomainFronter`.

---

## `domain_fronter.py`

### `class HostStat`

A dataclass for per-host traffic statistics, populated automatically by `DomainFronter`.

```python
from domain_fronter import HostStat
```

#### Fields

| Field | Type | Description |
|-------|------|-------------|
| `requests` | int | Total relay requests for this host |
| `cache_hits` | int | Requests served from `ResponseCache` |
| `bytes` | int | Total decoded response bytes |
| `total_latency_ns` | int | Cumulative relay latency in nanoseconds |
| `errors` | int | Relay errors for this host |

---

### `_build_sni_pool(front_domain: str, overrides: list | None) → list[str]`

Build the ordered list of SNI hostnames to rotate through on new outbound TLS connections.

| Parameter | Type | Description |
|-----------|------|-------------|
| `front_domain` | str | The configured `front_domain` value |
| `overrides` | list or None | Value of `front_domains` in config; if provided, used directly |

Returns a deduplicated list of lowercase hostnames. Guaranteed to be non-empty (falls back to
`["www.google.com"]`).

Priority:
1. `overrides` list, if non-empty.
2. `FRONT_SNI_POOL_GOOGLE` if `front_domain` ends with `.google.com`.
3. `[front_domain]`.

---

### `class DomainFronter`

The relay engine. Manages connection pools, batching, HTTP/2, and communication with Google Apps Script.

```python
from domain_fronter import DomainFronter
fronter = DomainFronter(config)
```

#### `DomainFronter(config: dict)`

Reads relay configuration from the same `config` dict as `ProxyServer`. Notable keys read:
`google_ip`, `front_domain`, `front_domains`, `script_id`, `script_ids`, `auth_key`,
`verify_ssl`, `relay_timeout`, `tls_connect_timeout`, `parallel_relay`, and all
`chunked_download_*` keys.

#### `async DomainFronter.relay(url, method, headers, body, *, stateful, follow_redirects) → tuple[int, dict, bytes]`

Send a single request through the Apps Script relay.

| Parameter | Type | Description |
|-----------|------|-------------|
| `url` | str | Full URL to fetch (e.g. `https://example.com/path`) |
| `method` | str | HTTP method (`GET`, `POST`, etc.) |
| `headers` | dict[str, str] | Request headers to forward |
| `body` | bytes or None | Request body (or `None` for bodyless methods) |
| `stateful` | bool | When `True`, bypasses GET coalescing and batching (used for requests with cookies / auth headers) |
| `follow_redirects` | bool | Whether the Apps Script should follow HTTP redirects |

Returns `(status_code: int, headers: dict[str, str], body: bytes)`.

Raises `Exception` on relay failure (timeout, network error, Apps Script error).

#### `async DomainFronter.relay_parallel(url, method, headers, body, *, n) → tuple[int, dict, bytes]`

Fan-out relay: send the same request to `n` Apps Script instances simultaneously and return the
first successful response. Used when `parallel_relay > 1`.

#### `async DomainFronter.stop() → None`

Close all pooled connections and cancel background tasks (pool maintainer, stats logger).

---

## `h2_transport.py`

### `class H2Transport`

A persistent HTTP/2 client to a single `connect_host:443` endpoint with automatic stream
multiplexing and reconnection.

```python
from h2_transport import H2Transport, H2_AVAILABLE
```

#### `H2_AVAILABLE: bool`

Module-level flag — `True` if the `h2` package is installed. `DomainFronter` checks this before
instantiating `H2Transport`.

#### `H2Transport(connect_host, sni_host, verify_ssl=True, sni_hosts=None)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `connect_host` | str | IP address to open the TCP/TLS connection to |
| `sni_host` | str | Default SNI hostname for new TLS connections |
| `verify_ssl` | bool | Whether to verify the server certificate |
| `sni_hosts` | list[str] or None | Optional rotation pool; each new connection picks the next entry round-robin |

#### `async H2Transport.request(method, url, headers, body) → tuple[int, dict, bytes]`

Send one HTTP/2 stream on the shared connection.

| Parameter | Type | Description |
|-----------|------|-------------|
| `method` | str | HTTP method |
| `url` | str | Full URL (scheme + host + path) |
| `headers` | dict[str, str] | Request headers |
| `body` | bytes or None | Request body |

Returns `(status_code, response_headers_dict, response_body_bytes)`.

Auto-connects on first call. Follows HTTP 301/302/307/308 redirects (as new streams on the
same connection). Raises `Exception` on unrecoverable error.

#### `async H2Transport.close() → None`

Send HTTP/2 GOAWAY frame and close the TLS connection.

---

### `class _StreamState`

Internal class. Represents the state of a single in-flight HTTP/2 stream.

| Field | Type | Description |
|-------|------|-------------|
| `status` | int | HTTP status code (0 until the response HEADERS frame arrives) |
| `headers` | dict[str, str] | Response headers |
| `data` | bytearray | Accumulated response body data |
| `done` | asyncio.Event | Signaled when the stream is complete |
| `error` | str or None | Error message if the stream failed |

---

## `mitm.py`

### Module-level paths

```python
from mitm import CA_DIR, CA_KEY_FILE, CA_CERT_FILE
```

| Constant | Value | Description |
|----------|-------|-------------|
| `CA_DIR` | `<project_root>/ca/` | Directory where CA files are stored |
| `CA_KEY_FILE` | `<project_root>/ca/ca.key` | CA private key (PEM) |
| `CA_CERT_FILE` | `<project_root>/ca/ca.crt` | CA certificate (PEM) |

---

### `class MITMCertManager`

Manages the MITM CA and per-domain server certificates.

```python
from mitm import MITMCertManager
mgr = MITMCertManager()
```

#### `MITMCertManager()`

On construction:
- Loads existing `ca/ca.key` + `ca/ca.crt` if present.
- Otherwise generates a new 2048-bit RSA CA (valid 10 years, `BasicConstraints: CA=True`).
- Creates a temporary directory for per-domain leaf certs.

#### `MITMCertManager.get_server_context(domain: str) → ssl.SSLContext`

Return an `ssl.SSLContext` configured with a leaf certificate for `domain`, ready to use on the
server side of a TLS connection (for wrapping browser sockets).

The context is cached in memory; subsequent calls for the same domain return the same object
without regenerating the certificate.

The leaf certificate:
- 2048-bit RSA key.
- CN and SAN set to `domain` (DNS name or IP address as appropriate).
- Signed by the local CA.
- Valid for 365 days.
- ALPN: `["http/1.1"]`.

---

### `_safe_domain_filename(domain: str) → str`

Sanitise a domain name for use in a file path (replaces all non-alphanumeric, non-`.`, non-`-`
characters with `_`). Truncated to 120 characters.

---

## `cert_installer.py`

### `is_ca_trusted(cert_path: str) → bool`

Return `True` if the certificate at `cert_path` appears to be installed in the system trust store.

Dispatches to platform-specific logic:
- **Windows**: Checks by SHA-1 thumbprint in the user root store via `certutil`.
- **macOS**: Looks for the cert name in the keychain with `security find-certificate`.
- **Linux**: Checks known anchor directories and scans common CA bundle files by SHA-1
  fingerprint.

Returns `False` on any error (not installed, missing tools, etc.).

```python
from cert_installer import is_ca_trusted
if is_ca_trusted("ca/ca.crt"):
    print("CA is trusted")
```

---

### `install_ca(cert_path: str, cert_name: str = "MasterHttpRelayVPN") → bool`

Install the certificate at `cert_path` as a trusted root CA.

- **Windows**: `certutil -addstore -user Root` (then system store, then PowerShell).
- **macOS**: `security add-trusted-cert -k login.keychain-db` (then system keychain with sudo).
- **Linux**: Copies to the appropriate anchor directory and runs the distro's update command.
- **Firefox**: Best-effort installation into all detected Firefox profile NSS databases using
  the NSS `certutil` command.

Returns `True` if the system-store installation succeeded, `False` otherwise.
Firefox installation is attempted regardless and does not affect the return value.

```python
from cert_installer import install_ca
ok = install_ca("ca/ca.crt")
```

---

## `codec.py`

### `supported_encodings() → str`

Return an `Accept-Encoding` header value string advertising only encodings that are actually
decodable with the currently installed packages.

Example values:
- `"gzip, deflate"` (no optional packages)
- `"gzip, deflate, br"` (brotli installed)
- `"gzip, deflate, br, zstd"` (both optional packages installed)

---

### `decode(body: bytes, encoding: str) → bytes`

Decode `body` according to the `Content-Encoding` value `encoding`.

| Encoding | Requires |
|----------|---------|
| `gzip` | stdlib `gzip` |
| `deflate` | stdlib `zlib` (tries zlib wrapper, then raw deflate) |
| `br` | `brotli` package (passes through raw if not installed) |
| `zstd` | `zstandard` package (passes through raw if not installed) |
| `a, b` (multi) | Applied in reverse order (inner first) |
| `identity` / empty | Returns `body` unchanged |

On any decompression failure, returns the original (compressed) `body` and logs a debug message.
Never raises.

---

### `has_brotli() → bool`

Return `True` if the `brotli` package is available.

### `has_zstd() → bool`

Return `True` if the `zstandard` package is available.

---

## `google_ip_scanner.py`

### `class ProbeResult`

Dataclass representing the result of a single IP probe.

| Field | Type | Description |
|-------|------|-------------|
| `ip` | str | The IP that was probed |
| `latency_ms` | int or None | Round-trip latency in milliseconds, or `None` on failure |
| `error` | str or None | Error description on failure |
| `ok` | bool (property) | `True` if `latency_ms` is not `None` |

---

### `async _probe_ip(ip, sni, semaphore, timeout) → ProbeResult`

Probe a single IP by opening a TLS connection to `ip:443` with SNI set to `sni`, sending a
minimal HTTP HEAD request, and measuring round-trip latency. Internal function — use `run()` or
`scan_sync()` instead.

---

### `async run(front_domain: str) → bool`

Scan all `CANDIDATE_IPS` in parallel (up to `GOOGLE_SCANNER_CONCURRENCY` at once) and print a
formatted results table. Recommends the lowest-latency IP.

Returns `True` if at least one IP is reachable, `False` otherwise.

---

### `scan_sync(front_domain: str) → bool`

Synchronous wrapper around `run()` suitable for calling from non-async code.

```python
from google_ip_scanner import scan_sync
ok = scan_sync("www.google.com")
```

---

## `constants.py`

Exports all shared tunable constants. Key exports:

| Constant | Type | Default | Description |
|----------|------|---------|-------------|
| `__version__` | str | `"1.1.0"` | Project version |
| `MAX_REQUEST_BODY_BYTES` | int | 100 MB | Hard cap on inbound browser request body |
| `MAX_RESPONSE_BODY_BYTES` | int | 200 MB | Hard cap on relay response body |
| `MAX_HEADER_BYTES` | int | 64 KB | Hard cap on header block size |
| `CLIENT_IDLE_TIMEOUT` | int | 120 s | Idle client connection timeout |
| `RELAY_TIMEOUT` | int | 25 s | Default relay request timeout |
| `TLS_CONNECT_TIMEOUT` | int | 15 s | TLS connect timeout |
| `TCP_CONNECT_TIMEOUT` | int | 10 s | Direct TCP connect timeout |
| `POOL_MAX` | int | 50 | HTTP/1.1 pool max connections |
| `POOL_MIN_IDLE` | int | 15 | Minimum idle connections maintained |
| `CONN_TTL` | float | 45.0 s | HTTP/1.1 connection TTL |
| `SEMAPHORE_MAX` | int | 50 | Max concurrent outbound relay calls |
| `WARM_POOL_COUNT` | int | 30 | Pre-opened connections at startup |
| `BATCH_WINDOW_MICRO` | float | 0.005 s | Micro-batch collection window |
| `BATCH_WINDOW_MACRO` | float | 0.050 s | Macro-batch collection window |
| `BATCH_MAX` | int | 50 | Max items per batch |
| `SCRIPT_BLACKLIST_TTL` | float | 600 s | Blacklist duration for failing script IDs |
| `FRONT_SNI_POOL_GOOGLE` | tuple | `("www.google.com", ...)` | Default SNI rotation pool |
| `STATS_LOG_INTERVAL` | float | 300 s | Per-host stats log interval |
| `CACHE_MAX_MB` | int | 50 | Response cache size cap |
| `CANDIDATE_IPS` | tuple | 27 IPs | Google frontend IPs for the scanner |
| `SNI_REWRITE_SUFFIXES` | tuple | YouTube, etc. | Domains routed via SNI rewrite |
| `GOOGLE_DIRECT_EXACT_EXCLUDE` | frozenset | Gmail, Drive, etc. | Google apps that must use relay |
| `GOOGLE_DIRECT_ALLOW_EXACT` | frozenset | www.google.com, etc. | Google apps that may direct-tunnel |
| `STATIC_EXTS` | tuple | `.css`, `.js`, images, etc. | Extensions for cache TTL heuristics |
| `LARGE_FILE_EXTS` | frozenset | `.zip`, `.mp4`, etc. | Extensions for range-download trigger |

---

## `logging_utils.py`

### `configure(level: str = "INFO", *, stream=None) → None`

Install the `PrettyFormatter` on the root logger. Safe to call multiple times; replaces prior
handlers set up by this function. Also suppresses benign asyncio TLS EOF warning noise.

```python
from logging_utils import configure
configure("DEBUG")
```

---

### `print_banner(version: str, *, stream=None) → None`

Print the startup banner with color support detection.

---

### `class PrettyFormatter(logging.Formatter)`

Column-aligned formatter that produces output like:

```
12:34:56.789  • INFO   [Proxy   ]  Relay OK 200 example.com
12:34:56.800  ! WARN   [MITM    ]  CA not trusted
```

Color is detected automatically (disabled when stdout is not a TTY, `NO_COLOR` is set, or on
Windows without ANSI console support).

#### `PrettyFormatter(*, use_color: bool)`

---

## `lan_utils.py`

### `get_network_interfaces() → dict[str, list[str]]`

Return a mapping of synthetic interface labels to lists of non-loopback IPv4 addresses.

Uses two strategies:
1. UDP "connect trick" to discover the primary outbound interface.
2. `socket.getaddrinfo(hostname, AF_INET)` for multi-homed hosts.

---

### `get_lan_ips(port: int = 8085) → list[str]`

Return a list of `"ip:port"` strings for all non-loopback, non-link-local IPv4 addresses on
the machine — suitable for displaying to the user as LAN access addresses.

---

### `log_lan_access(port: int = 8085, socks_port: int | None = None) → None`

Log `get_lan_ips()` results at `INFO` level for both the HTTP and (optionally) SOCKS5 ports.

---

## `apps_script/Code.gs` — Google Apps Script API

The relay endpoint exposed by the deployed Apps Script web app.

### `doPost(e)` — Main Entry Point

Called by Google when the web app receives an HTTP POST.

**URL**: `https://script.google.com/macros/s/{DEPLOYMENT_ID}/exec`

**Authentication**: `req.k` must equal `AUTH_KEY` or the response is `{ "e": "unauthorized" }`.

**Single request body**:

```json
{
  "k":  "<AUTH_KEY>",
  "m":  "GET",
  "u":  "https://example.com/",
  "h":  { "Accept": "text/html" },
  "b":  null,
  "ct": null,
  "r":  true
}
```

| Field | Type | Description |
|-------|------|-------------|
| `k` | string | Auth key |
| `m` | string | HTTP method (`GET`, `POST`, etc.) |
| `u` | string | URL to fetch (must start with `http://` or `https://`) |
| `h` | object | Request headers to forward |
| `b` | string or null | Base64-encoded request body |
| `ct` | string or null | `Content-Type` for the request body |
| `r` | boolean | Whether to follow redirects (default `true`) |

**Single response body**:

```json
{ "s": 200, "h": { "content-type": "text/html" }, "b": "<base64>" }
```

| Field | Type | Description |
|-------|------|-------------|
| `s` | int | HTTP status code |
| `h` | object | Response headers |
| `b` | string | Base64-encoded response body |

**Batch request body**:

```json
{
  "k": "<AUTH_KEY>",
  "q": [
    { "m": "GET", "u": "https://a.com/", "h": {}, "r": true },
    { "m": "GET", "u": "https://b.com/", "h": {}, "r": true }
  ]
}
```

**Batch response body**:

```json
{
  "q": [
    { "s": 200, "h": {}, "b": "<base64>" },
    { "s": 404, "h": {}, "b": "<base64>" }
  ]
}
```

Batch responses are in the same order as the request items. Failed items contain `{ "e": "<message>" }`.

### `doGet(e)` — Health Check

Returns a trivial HTML page. Useful to confirm the deployment is live without triggering a fetch.

### `_doSingle(req)` — Internal

Calls `UrlFetchApp.fetch(req.u, opts)` and returns the result.

### `_doBatch(items)` — Internal

Calls `UrlFetchApp.fetchAll(requests)` for parallel fetching of all items, then maps results
back into the response array preserving order.

### `_buildOpts(req)` — Internal

Converts the JSON request into the `UrlFetchApp` options object. Strips hop-by-hop headers
listed in `SKIP_HEADERS`.

### `_respHeaders(resp)` — Internal

Calls `resp.getAllHeaders()` when available (preserves duplicate headers), falling back to
`resp.getHeaders()`.
