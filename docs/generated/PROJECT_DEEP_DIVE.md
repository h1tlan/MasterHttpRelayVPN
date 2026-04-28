# MasterHttpRelayVPN Project Deep Dive

This document explains how the project works internally, from process startup to per-request routing and relay behavior.

## 1) What this project is

MasterHttpRelayVPN is a local proxy stack that:

1. Accepts browser/client traffic over HTTP proxy and optional SOCKS5.
2. Handles HTTPS by local TLS interception (MITM) when needed.
3. Relays HTTP requests through a Google Apps Script endpoint (`apps_script/Code.gs`) while fronting traffic through a configurable Google-facing IP and SNI.

Core idea:

- Outbound TLS goes to `google_ip:443`.
- TLS SNI is set to `front_domain` (for example `www.google.com`).
- HTTP `Host` is `script.google.com`.
- Apps Script fetches the real destination URL and returns status/headers/body (body is base64 in JSON).

Primary implementation files:

- `main.py`
- `src/proxy_server.py`
- `src/domain_fronter.py`
- `src/h2_transport.py`
- `src/mitm.py`
- `apps_script/Code.gs`

---

## 2) Startup lifecycle

Entry point: `python main.py` (`main()` in `main.py`).

### 2.1 Configuration and validation

`main.py`:

- Parses CLI flags (`-c`, `-p`, `--host`, `--socks5-port`, `--disable-socks5`, `--install-cert`, `--scan`, etc.).
- Loads JSON config (default `config.json` or `DFT_CONFIG`).
- Applies environment overrides:
  - `DFT_AUTH_KEY`, `DFT_SCRIPT_ID`
  - `DFT_PORT`, `DFT_HOST`, `DFT_SOCKS5_PORT`, `DFT_LOG_LEVEL`
- Rejects placeholder/empty auth keys.
- Forces mode to `apps_script`.
- Requires `script_id` or `script_ids`.

### 2.2 Optional one-shot actions

Before server start, main can exit after:

- `--install-cert`: installs `ca/ca.crt` to trust stores via `src/cert_installer.py`.
- `--scan`: probes candidate Google frontend IPs via `src/google_ip_scanner.py`.

### 2.3 Runtime initialization

`main.py` then:

- Configures logging (`src/logging_utils.py`).
- Ensures local CA exists (`src/mitm.py` creates `ca/ca.crt` and `ca/ca.key` on first run).
- Optionally auto-installs CA if not trusted.
- Applies LAN sharing behavior (`listen_host` may be forced from `127.0.0.1` to `0.0.0.0`).
- Starts `ProxyServer(config)` and awaits `server.start()`.

---

## 3) High-level runtime architecture

Logical path:

1. Client -> `ProxyServer`
2. `ProxyServer` decides route:
   - direct tunnel,
   - SNI-rewrite tunnel,
   - or MITM + Apps Script relay
3. `DomainFronter` executes relay over H2 or H1 pool
4. Apps Script fetches upstream target
5. Response is reconstructed and returned to client

Key objects:

- `ProxyServer` (`src/proxy_server.py`): ingress + policy engine.
- `DomainFronter` (`src/domain_fronter.py`): relay engine + pool + batching + fan-out.
- `H2Transport` (`src/h2_transport.py`): optional multiplexed relay transport.
- `MITMCertManager` (`src/mitm.py`): cert generation/caching for local TLS interception.

---

## 4) Inbound protocol handling

## 4.1 HTTP proxy listener

`ProxyServer.start()` creates:

- HTTP proxy server on `listen_host:listen_port`
- Optional SOCKS5 server on `socks5_host:socks5_port`

HTTP side (`_on_client`):

- Reads first request line + headers with caps (`MAX_HEADER_BYTES`).
- Rejects unsupported transfer-encoding (anything non-identity) with `501`.
- Routes by method:
  - `CONNECT` -> `_do_connect()`
  - others -> `_do_http()`

## 4.2 SOCKS5 listener

`_on_socks_client`:

- Implements SOCKS5 no-auth negotiation (`0x00`).
- Supports CONNECT command only.
- Parses IPv4, hostname, or IPv6 target.
- Hands off to `_handle_target_tunnel(host, port, ...)`.

---

## 5) CONNECT and tunnel routing matrix

`_handle_target_tunnel` in `src/proxy_server.py` is the routing core.

Decision order:

1. `block_hosts` match -> deny (`403`).
2. `bypass_hosts` match -> direct TCP tunnel.
3. IP literal target:
   - try direct first (short timeout),
   - if direct fails: fallback to relay for 80/443 only.
4. Host matches SNI-rewrite rules (`hosts` mapping or built-in suffixes):
   - use MITM + outbound TLS with rewritten SNI.
5. Google domain allowed for direct shortcut:
   - try direct tunnel,
   - fallback to relay on failure.
6. Otherwise:
   - port 443 -> MITM + relay HTTP stream
   - port 80 -> plain HTTP relay stream
   - other ports -> direct tunnel only

Important constants shaping this:

- `SNI_REWRITE_SUFFIXES`
- `GOOGLE_OWNED_SUFFIXES`, `GOOGLE_DIRECT_*`
- `TRACE_HOST_SUFFIXES`

All defined in `src/constants.py`.

---

## 6) MITM flow

For HTTPS relay paths, `_do_mitm_connect`:

1. Uses `MITMCertManager.get_server_context(host)` to get per-host fake cert.
2. Upgrades accepted client socket to TLS server mode (`loop.start_tls`).
3. Reads decrypted HTTP requests from that TLS stream.
4. Normalizes to full URL and relays using `DomainFronter`.
5. Writes synthesized raw HTTP responses back to client.

Certificate behavior (`src/mitm.py`):

- CA created once under `ca/`.
- Per-domain certs generated and cached in memory/context cache.
- Leaf certs include SAN as DNSName or IPAddress depending on target.
- MITM server ALPN is forced to `http/1.1`.

---

## 7) SNI-rewrite tunnel behavior

`_do_sni_rewrite_tunnel` does:

1. Local MITM from browser (decrypt inbound TLS).
2. Creates new outbound TLS socket to `connect_ip` (usually configured `google_ip`).
3. Uses `server_hostname=self.fronter.sni_host` (safe SNI, e.g. `www.google.com`).
4. Pipes plaintext application data between the two TLS sessions.

This hides the original blocked hostname from outbound TLS SNI while preserving app-layer protocol bytes.

---

## 8) Apps Script relay engine (`DomainFronter`)

`DomainFronter` is the most feature-dense component.

## 8.1 Payload model

Single request payload sent to Apps Script:

- `m`: method
- `u`: target URL
- `h`: filtered headers
- `b`: base64 body (optional)
- `ct`: content type (optional)
- `r`: redirect flag (`False` by default from Python side)
- `k`: auth key (injected before sending)

Apps Script returns JSON:

- `s`: status code
- `h`: headers
- `b`: base64 body
- or `e`: error

## 8.2 H2 first, H1 fallback

Relay strategy in `_relay_with_retry`:

1. If H2 is available, use `_relay_single_h2`.
2. On H2 failures, reconnect and retry within limits.
3. If H2 keeps failing, temporarily disable H2 and fallback to H1 pool.
4. H1 path uses pooled TLS connections and retry logic.

## 8.3 Connection pooling (H1)

H1 pool features:

- Max pool size (`POOL_MAX`)
- TTL-based connection validity (`CONN_TTL`)
- Background warmup (`WARM_POOL_COUNT`)
- Ongoing maintenance to keep idle minimum (`POOL_MIN_IDLE`)
- Semaphore guard (`SEMAPHORE_MAX`)

## 8.4 Request batching

`_batch_submit` + `_batch_timer` + `_batch_send`:

- Collects concurrent requests inside a small window.
- Sends one multi-item relay call (`q` list) using Apps Script `fetchAll`.
- Falls back to per-request mode on batch failures.
- Temporarily disables batch mode after errors and re-enables after cooldown.

## 8.5 GET coalescing

Concurrent identical GETs are deduplicated:

- One request is relayed.
- Waiters receive the same response.
- Disabled when `Range` is present (range chunks must remain independent).

## 8.6 Fan-out relay across multiple script IDs

When `parallel_relay > 1` and multiple `script_ids` are configured:

- Same request is raced across multiple script deployments (H2).
- First successful response wins.
- Slower/failing IDs can be temporarily blacklisted (`SCRIPT_BLACKLIST_TTL`).

## 8.7 Range-based parallel download acceleration

`relay_parallel` and `stream_parallel_download`:

1. Probe with first `Range` request.
2. If origin supports range (`206`), split remaining ranges.
3. Fetch chunks concurrently.
4. Reassemble to a single `200` response (for non-range original GET semantics).

Streaming variant progressively writes chunks to client with temporary spool file backing.

---

## 9) Response and HTTP normalization

`DomainFronter` rebuilds raw HTTP responses:

- Parses relay JSON.
- Decodes base64 body.
- Removes conflicting hop/framing headers.
- Re-emits repeated `Set-Cookie` correctly (special splitter logic).
- Sets correct `Content-Length`.

Additionally:

- Supports decoding compressed relay-body encodings via `src/codec.py`:
  - gzip, deflate
  - optional brotli and zstd when dependencies are installed

---

## 10) Caching and CORS behavior

In `ProxyServer`:

- In-memory response cache for selected static GETs (`ResponseCache`).
- Cache eligibility excludes stateful headers and request bodies.
- TTL derived from response cache-control or static heuristics.

CORS support:

- Local response for preflight `OPTIONS` (because Apps Script `UrlFetchApp` cannot handle OPTIONS in this flow).
- Injects permissive `Access-Control-*` headers for origin-bearing requests.

---

## 11) `apps_script/Code.gs` behavior

Server-side relay on Google Apps Script:

- Auth check: `req.k === AUTH_KEY`.
- Single mode: one `UrlFetchApp.fetch`.
- Batch mode: `UrlFetchApp.fetchAll` for parallel fetches.
- Header filtering with `SKIP_HEADERS`.
- Returns JSON wrapper with status/headers/base64 body.
- `validateHttpsCertificates: true` on outgoing fetch calls.

---

## 12) Shutdown behavior

`ProxyServer.stop()`:

- Closes listeners.
- Cancels active client tasks.
- Closes fronter resources (`DomainFronter.close()`), which:
  - cancels background tasks,
  - flushes H1 pool,
  - closes H2 transport if active.

This ensures clean process exit on `KeyboardInterrupt` and avoids dangling async tasks.

---

## 13) What is not present

- No automated test suite in this repository.
- No CI pipeline files visible in this tree.
- No formal API layer; this is an app/proxy runtime repository.

