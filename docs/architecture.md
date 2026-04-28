# Architecture and Request Flow

This document explains the runtime paths through MasterHttpRelayVPN. The main
objects are `ProxyServer`, which handles local clients, and `DomainFronter`,
which sends relayed requests to Google Apps Script through a Google frontend.

## High-level topology

```text
Browser / app
    |
    | HTTP proxy or SOCKS5
    v
Local ProxyServer
    |
    | routing decision:
    | - direct TCP tunnel
    | - SNI-rewrite tunnel
    | - MITM + Apps Script relay
    | - plain HTTP Apps Script relay
    v
DomainFronter
    |
    | TLS to configured google_ip:443
    | SNI: front_domain, usually www.google.com
    | HTTP Host: script.google.com
    v
Google Apps Script web app
    |
    | UrlFetchApp.fetch / fetchAll
    v
Target website
```

The network path sees a TLS connection to a Google frontend with a Google SNI.
The requested target URL is inside the JSON payload that is sent to the Apps
Script relay.

## Process startup

1. `main.py` parses command-line options.
2. It loads `config.json`, or offers `setup.py` when the config is missing and
   stdin is interactive.
3. It applies environment and CLI overrides.
4. It validates sensitive fields:
   - `auth_key` must exist and must not be a known placeholder.
   - `script_id` or `script_ids` must exist.
5. It forces `mode` to `apps_script`.
6. For normal proxy mode:
   - logging is configured with `logging_utils.configure()`;
   - a startup banner is printed;
   - the MITM CA is generated if missing;
   - CA trust is checked and optional auto-install is attempted;
   - LAN sharing settings are normalized;
   - `ProxyServer(config)` is started with `asyncio.run()`.

Special startup modes:

- `--install-cert` installs `ca/ca.crt` and exits.
- `--scan` probes candidate Google frontend IPs and exits.
- `--version` prints the value from `constants.__version__`.

## Local HTTP proxy entry point

`ProxyServer.start()` creates:

- an HTTP proxy listener on `listen_host:listen_port`;
- optionally a SOCKS5 listener on `socks5_host:socks5_port`.

Every HTTP-proxy client enters `_on_client()`:

1. Read the request line and headers.
2. Reject oversized headers and unsupported `Transfer-Encoding`.
3. If method is `CONNECT`, call `_do_connect()`.
4. Otherwise call `_do_http()`.

### Plain HTTP requests

For a non-`CONNECT` HTTP request, `_do_http()`:

1. Reads a bounded request body from `Content-Length`.
2. Parses method, URL, and headers.
3. Handles CORS preflight `OPTIONS` locally because Apps Script's
   `UrlFetchApp` does not support forwarding `OPTIONS`.
4. Tries streaming parallel download when the request looks like a large GET.
5. Checks the local cache for cacheable static GET responses.
6. Relays through `DomainFronter.relay()` or `relay_parallel()`.
7. Injects permissive CORS headers when the browser sent `Origin`.
8. Writes a reconstructed raw HTTP response to the client.

## SOCKS5 entry point

SOCKS5 clients enter `_on_socks_client()`:

1. Perform SOCKS5 no-auth negotiation.
2. Parse a `CONNECT` request for IPv4, domain, or IPv6 destinations.
3. Send a success response to the client.
4. Delegate to `_handle_target_tunnel(host, port, reader, writer)`.

Only SOCKS5 `CONNECT` is supported. UDP associate and bind commands are not
implemented.

## CONNECT routing decisions

HTTP `CONNECT` and SOCKS5 destinations converge in
`_handle_target_tunnel()`.

### 1. Block and bypass policy

The first decisions use configured host rules:

- `block_hosts` returns a 403/closed connection.
- `bypass_hosts` creates a direct tunnel with no MITM and no relay.

Rules support exact hostnames and leading-dot suffixes such as `.local`.

### 2. IP-literal destinations

For IPv4 or IPv6 literal hosts:

1. Try a direct TCP tunnel first with a short timeout.
2. If it fails, remember the failure temporarily.
3. For port 443, fall back to MITM + relay.
4. For port 80, fall back to plain HTTP relay.
5. For other ports, fail because non-HTTP payloads cannot be relayed through
   Apps Script.

This path helps clients such as Telegram rotate away from blocked IPs quickly.

### 3. SNI-rewrite domains

For configured or built-in domains that can be served through a Google frontend
IP, the proxy uses `_do_sni_rewrite_tunnel()`:

1. Accept TLS from the browser using a generated MITM certificate for the real
   host.
2. Open outbound TLS to `google_ip` with SNI set to `front_domain`.
3. Pipe decrypted application bytes between the two TLS sessions.

The ISP sees only the safe outbound SNI. Built-in suffixes include YouTube,
Google media/ads assets, fonts, and `script.google.com`. Setting
`youtube_via_relay` removes YouTube suffixes from this shortcut so YouTube uses
the Apps Script relay path instead.

### 4. Google-owned direct shortcut

For Google-owned hosts that are known to work directly and are not in the
direct-exclude list, the proxy uses a raw direct tunnel. This avoids unnecessary
MITM/relay overhead for safe Google services.

If a direct Google tunnel fails, the host is temporarily remembered and future
connections fall back to relay for a while.

### 5. HTTPS MITM relay

For normal HTTPS on port 443, `_do_mitm_connect()`:

1. Upgrades the client stream to TLS using a per-host certificate from
   `MITMCertManager`.
2. Reads decrypted HTTP/1.1 requests from the client.
3. Normalizes origin-form paths into full URLs.
4. Applies CORS handling, cache checks, large-download heuristics, and relay
   selection.
5. Writes the raw reconstructed response back inside the client TLS session.

The proxy advertises only `http/1.1` in the local MITM TLS context.

### 6. Non-HTTP ports

For ports other than 80 and 443, the proxy tries a direct tunnel. Apps Script is
an HTTP fetch relay and cannot carry arbitrary TCP protocols.

## DomainFronter relay protocol

`DomainFronter` owns all communication with Apps Script. It connects to:

- TCP address: `google_ip`
- TLS SNI: `front_domain` or a rotated SNI from the Google SNI pool
- HTTP host: `script.google.com`
- path: `/macros/s/<script_id>/exec` or `/dev`

### Single request payload

The Python proxy sends JSON like:

```json
{
  "k": "shared-auth-key",
  "m": "GET",
  "u": "https://example.com/path",
  "h": {"User-Agent": "..."},
  "b": "base64-request-body",
  "ct": "application/json",
  "r": false
}
```

Field meanings:

- `k`: shared auth key, matched against `AUTH_KEY` in `Code.gs`.
- `m`: HTTP method.
- `u`: absolute target URL.
- `h`: filtered request headers.
- `b`: base64 request body, present only when the client sent a body.
- `ct`: content type for the Apps Script payload.
- `r`: redirect behavior; the proxy sets `false` so the browser/app sees
  redirects and cookies.

The Apps Script returns:

```json
{
  "s": 200,
  "h": {"content-type": "text/html"},
  "b": "base64-response-body"
}
```

Python reconstructs:

```text
HTTP/1.1 200 OK
content-type: text/html
Content-Length: ...

<decoded body bytes>
```

### Batch payload

When multiple relay calls arrive close together, Python can send:

```json
{
  "k": "shared-auth-key",
  "q": [
    {"m": "GET", "u": "https://a.example/asset.js"},
    {"m": "GET", "u": "https://b.example/image.png"}
  ]
}
```

`Code.gs` processes the batch with `UrlFetchApp.fetchAll()`, so Google fetches
all targets in parallel. The response shape is `{ "q": [...] }`.

## HTTP/2 and HTTP/1.1 relay transports

`DomainFronter` prefers HTTP/2 when the optional `h2` dependency is available.

### HTTP/2 path

`H2Transport` maintains one TLS connection and multiplexes many concurrent
streams. It:

- negotiates ALPN `h2`;
- uses one stream per relay request;
- follows redirects on new streams;
- acknowledges data for flow control;
- auto-reconnects on connection loss;
- sends keepalive pings;
- decodes `gzip`, `deflate`, `br`, and `zstd` when supported.

If HTTP/2 fails repeatedly, `DomainFronter` disables it briefly and falls back
to HTTP/1.1.

### HTTP/1.1 path

When HTTP/2 is unavailable or temporarily disabled, `DomainFronter` uses a pool
of keep-alive TLS connections to the Google frontend. It:

- pre-warms a pool on first relay;
- keeps a minimum idle pool;
- expires old connections after `CONN_TTL`;
- retries safe methods after connection failures;
- follows Apps Script redirects on the same connection where possible.

## SNI rotation

When `front_domain` is a Google property, `DomainFronter` builds a rotation pool
from `FRONT_SNI_POOL_GOOGLE`. Each new outbound TLS connection uses the next SNI
in the pool. This reduces the fingerprint of every connection always using
exactly the same SNI.

The configured `front_domain` remains first in the pool for stable defaults.

## Multiple Apps Script deployments

Configuration can use either:

- `script_id`: one deployment;
- `script_ids`: multiple deployments.

Multiple deployments enable:

- stable per-host script selection via a hash;
- round-robin fallback for no-key operations;
- fan-out relay when `parallel_relay` is greater than 1 and HTTP/2 is active;
- short-term blacklisting of failing script IDs.

Fan-out relay races several deployments for safe retryable requests and returns
the first successful response. Slow or failing deployments are blacklisted for
`SCRIPT_BLACKLIST_TTL`.

## Coalescing, batching, and statefulness

The relay distinguishes stateful requests from static asset requests.

Stateful requests include:

- non-GET/HEAD methods;
- requests with bodies;
- cookies, authorization, origin, referer, cache-control, validators;
- HTML/JSON accepts;
- navigation or CORS fetch modes.

Stateful requests use ordered single-request relay to preserve browser behavior.

Static GETs can use:

- coalescing: concurrent identical GETs wait on the same owner request;
- batching: short 5 ms and 50 ms windows gather burst traffic into one
  Apps Script `fetchAll()` call;
- local caching for successful static responses with safe cache headers.

## Response cache

`ResponseCache` is an in-memory LRU-like cache for static GET responses. It:

- caches only successful 200 responses;
- avoids private, no-store, and Set-Cookie responses;
- respects `max-age` up to a hard cap;
- uses extension/content-type heuristics for static assets;
- refuses very large responses.

The cache is process-local and disappears when the proxy exits.

## Large download acceleration

Large downloads can use range-based acceleration.

Selection happens when:

- the method is GET;
- there is no request body;
- the client did not already send a `Range` header;
- the URL extension or `Accept` header looks like a large file;
- the host is not temporarily disabled for streaming failures.

Two implementations exist:

1. `relay_parallel()` buffers the whole response in memory and returns it after
   all chunks complete.
2. `stream_parallel_download()` streams to the client incrementally, using a
   temporary file to spool out-of-order chunks.

Both start with a range probe. If the origin does not return a valid 206
response, the code falls back to a normal relay path. If the client made a
plain GET, synthetic 206 responses are rewritten to 200 where needed.

Chunk size may be increased automatically to keep the number of relay requests
under `chunked_download_max_chunks`.

## CORS handling

The local proxy handles CORS in two places:

- preflight `OPTIONS` requests are answered locally with a 204 response;
- normal responses receive permissive `Access-Control-*` headers when the
  original request included `Origin`.

This is necessary because Apps Script cannot forward `OPTIONS` using
`UrlFetchApp`, and browsers enforce CORS even though the proxy successfully
retrieves the target resource.

## Header filtering

The Python side strips headers that can leak user or proxy metadata before
building the relay payload, including:

- `x-forwarded-for`
- `x-real-ip`
- `forwarded`
- `via`
- proxy authorization/connection headers
- `accept-encoding`

The Apps Script side also skips hop-by-hop and proxy headers such as `host`,
`connection`, `content-length`, `transfer-encoding`, `te`, and proxy headers.

## Content decoding

`codec.py` exposes:

- `supported_encodings()`
- `decode(body, encoding)`

It supports:

- `gzip` and `deflate` using the standard library;
- `br` when `brotli` is installed;
- `zstd` when `zstandard` is installed.

Both HTTP/1.1 and HTTP/2 relay paths decode compressed Google/frontend
responses before parsing relay JSON.

## Certificate architecture

`MITMCertManager` manages:

- persistent root CA files:
  - `ca/ca.key`
  - `ca/ca.crt`
- per-host leaf certificates generated on demand;
- in-memory SSL context cache;
- temporary files for leaf cert/key pairs used by `ssl.SSLContext`.

The CA key is stored under the project root and should never be shared. On
POSIX systems the generated key is chmodded to `0600`.

`cert_installer.py` can install the CA into:

- Windows current user or system root store;
- macOS login or system keychain;
- Linux trust stores for Debian/Ubuntu, RHEL/Fedora, and Arch families;
- Firefox NSS profiles on a best-effort basis.

## Google IP scanner

`google_ip_scanner.py` probes candidate frontend IPs from `constants.py`:

1. Opens TLS to each IP with SNI set to `front_domain`.
2. Sends a minimal HEAD request.
3. Measures latency.
4. Prints a table sorted by successful latency.
5. Recommends the fastest reachable IP for `google_ip`.

The scanner uses bounded concurrency and does not use the proxy relay path.

