# Development Notes

This document is for contributors who need to understand, modify, or verify the
project internals. It complements the user-oriented `README.md` and the
architecture documents in this directory.

## Runtime module responsibilities

### `main.py`

`main.py` is the process entry point.

Responsibilities:

- Parse command-line options.
- Load `config.json` or invoke the interactive wizard when possible.
- Apply environment and CLI overrides.
- Reject placeholder or missing `auth_key` values.
- Force Apps Script mode for current and older configs.
- Run one-shot commands:
  - `--install-cert`
  - `--scan`
- Configure logging and startup banner.
- Ensure the MITM CA exists before trust checks.
- Attempt CA installation unless `--no-cert-check` is set.
- Apply LAN sharing host changes.
- Start and stop `ProxyServer` under `asyncio.run()`.

Important invariant:

- `ProxyServer` receives a normalized config with `mode` set to
  `apps_script` and a usable `script_id` or `script_ids` value.

### `setup.py`

The setup wizard is intentionally simple and dependency-free.

Responsibilities:

- Load `config.example.json` as the base config when available.
- Generate a random default `auth_key`.
- Prompt for one or more Apps Script deployment IDs.
- Prompt for listen host, HTTP port, and SOCKS5 settings.
- Back up an existing `config.json` to `config.json.bak` before overwriting.
- Write formatted JSON.

Development caution:

- This file is named `setup.py`, but it is not a packaging setup script. It is
  an interactive configuration wizard.

### `src/proxy_server.py`

`ProxyServer` is the largest and most behavior-sensitive module.

Responsibilities:

- Accept HTTP proxy connections.
- Accept optional SOCKS5 connections.
- Parse request headers and bounded request bodies.
- Reject unsupported transfer encodings.
- Route `CONNECT` targets by policy:
  - `block_hosts`
  - `bypass_hosts`
  - IP literal direct attempt and fallback
  - configured host/IP overrides
  - SNI-rewrite domains
  - direct Google shortcut domains
  - MITM relay for HTTPS
  - plain HTTP relay for HTTP
  - direct tunnel for unsupported non-HTTP ports
- Generate and use per-host MITM certificates through `MITMCertManager`.
- Normalize browser requests into absolute URLs.
- Answer CORS preflight requests locally.
- Inject CORS headers when the browser sent an `Origin`.
- Cache eligible static GET responses.
- Detect likely large downloads and use streaming or buffered parallel range
  acceleration.

Important invariants:

- Browser-facing responses are raw HTTP/1.1 byte strings.
- The proxy must not forward unsupported chunked client requests to Apps
  Script; those are rejected locally.
- Synthetic range probes must not leak `206 Partial Content` to clients that
  sent normal GET requests unless the client actually sent `Range`.
- Direct tunnels preserve end-to-end TLS and do not inspect payload bytes.
- MITM paths require a trusted local CA.

### `src/domain_fronter.py`

`DomainFronter` is the local Apps Script relay client.

Responsibilities:

- Maintain fronting connection settings:
  - TCP destination IP: `google_ip`
  - TLS SNI: `front_domain` or rotating `front_domains`
  - HTTP host: `script.google.com`
- Pick Apps Script deployment IDs for:
  - single deployment use
  - stable per-host mapping
  - round-robin fallback
  - optional fan-out racing
- Build JSON relay payloads.
- Strip headers that can leak client IP/proxy topology.
- Prefer HTTP/2 when available.
- Fall back to pooled HTTP/1.1 when HTTP/2 is unavailable or failing.
- Pre-warm TLS connections and Apps Script containers.
- Keep connections and containers warm.
- Coalesce concurrent identical GETs.
- Batch short bursts of stateless requests.
- Retry safe requests.
- Parse Apps Script JSON into raw HTTP responses.
- Handle multi-valued `Set-Cookie` responses.
- Accelerate large downloads with range requests.
- Record per-host traffic statistics for DEBUG logs.

Important invariants:

- `auth_key` is added only to the Apps Script relay payload, not forwarded to
  target websites.
- `X-Forwarded-*`, `Forwarded`, `Via`, `X-Real-IP`, and proxy credential
  headers are stripped before relay.
- Stateful requests avoid batching/coalescing because ordering, cookies, and
  headers matter.
- HTTP/2 failures should disable H2 temporarily rather than causing reconnect
  storms.

### `src/h2_transport.py`

`H2Transport` owns a persistent HTTP/2 TLS connection to the Google frontend.

Responsibilities:

- Open TLS with ALPN `h2`.
- Rotate SNI values per new connection when configured.
- Maintain one `h2.connection.H2Connection`.
- Send each relay request as an independent HTTP/2 stream.
- Dispatch response events to per-stream state.
- Follow redirects as new streams.
- Decode response content encodings via `codec`.
- Reconnect on connection loss.
- Send PING keepalives.

Important invariant:

- Many relay requests can share one TLS connection, but writes must be guarded
  by `_write_lock` because H2 frame generation mutates shared connection state.

### `src/mitm.py`

`MITMCertManager` provides local certificate authority behavior.

Responsibilities:

- Create `ca/ca.key` and `ca/ca.crt` if missing.
- Load existing CA material if present.
- Generate per-domain leaf certificates signed by the local CA.
- Cache `ssl.SSLContext` objects per target domain.
- Store temporary leaf cert/key files in a temporary directory.

Important invariants:

- `ca/ca.key` is sensitive and should never be shared.
- POSIX permissions for `ca.key` are set to `0600` when possible.
- IP literal targets are represented as `x509.IPAddress` SAN entries; DNS names
  use `x509.DNSName`.

### `src/cert_installer.py`

The certificate installer is a best-effort platform integration layer.

Responsibilities:

- Detect whether the generated CA is already trusted.
- Install into:
  - Windows current-user Trusted Root store
  - macOS login or system keychain
  - Debian/Ubuntu, RHEL/Fedora, or Arch Linux CA trust stores
  - Firefox NSS profile stores when `certutil` is available

Development caution:

- Installation behavior depends on platform privileges. Treat failures as
  operational issues rather than proxy logic failures.

### `src/codec.py`

`codec` centralizes response decompression.

Supported encodings:

- Always:
  - `gzip`
  - `deflate`
- Optional:
  - `br` through `brotli`
  - `zstd` through `zstandard`

Important invariant:

- Decode failures return the original body. Relay logic should remain robust
  when an optional decoder is absent or an upstream sends malformed compressed
  data.

### `src/google_ip_scanner.py`

The scanner probes candidate Google frontend IPs.

Responsibilities:

- Open HTTPS connections to each candidate IP.
- Use the configured front domain as SNI.
- Send a small HEAD request.
- Measure latency.
- Print reachable IPs and recommend the fastest one.

### `src/lan_utils.py`

LAN utilities detect IPv4 addresses without third-party dependencies.

Responsibilities:

- Determine the primary outbound IPv4 address using the UDP connect trick.
- Enumerate additional hostname-bound IPv4 addresses.
- Return private or link-local LAN addresses with a port.
- Log HTTP and SOCKS5 LAN access addresses.

### `src/logging_utils.py`

Logging utilities configure readable console logs.

Responsibilities:

- Install a color-aware formatter.
- Keep component labels aligned.
- Respect `NO_COLOR`, `DFT_NO_COLOR`, `FORCE_COLOR`, and TTY status.
- Suppress known cosmetic asyncio SSL noise.
- Print the startup banner.

### `apps_script/Code.gs`

The Apps Script relay executes on Google's platform.

Responsibilities:

- Authenticate every POST with `AUTH_KEY`.
- Support single requests:
  - input: `{ k, m, u, h, b, ct, r }`
  - output: `{ s, h, b }`
- Support batch requests:
  - input: `{ k, q: [...] }`
  - output: `{ q: [...] }`
- Fetch targets with `UrlFetchApp.fetch` or `UrlFetchApp.fetchAll`.
- Preserve response code, response headers, and base64 response body.

Important invariants:

- `AUTH_KEY` in `Code.gs` must equal `auth_key` in `config.json`.
- Only `http://` and `https://` URLs are accepted.
- Hop-by-hop and proxy headers are skipped before origin fetches.

## Key control flow

### Startup

1. `main.py` parses args.
2. `main.py` loads config.
3. Overrides are applied.
4. Required secrets and deployment IDs are validated.
5. Logging is configured.
6. MITM CA exists or is generated.
7. Certificate trust is checked and optionally installed.
8. LAN sharing settings are applied.
9. `ProxyServer(config)` creates:
   - `DomainFronter`
   - `ResponseCache`
   - `MITMCertManager`
10. `ProxyServer.start()` opens HTTP and optional SOCKS5 listeners.

### First relay request

1. Proxy parses client request.
2. Proxy chooses relay path.
3. `DomainFronter.relay()` starts warming if not already warmed.
4. HTTP/2 transport starts in the background if available.
5. Payload is built and classified as stateful or stateless.
6. The request goes through direct retry, coalescing, batching, fan-out, H2, or
   H1 fallback depending on state and availability.
7. Apps Script returns JSON.
8. `DomainFronter` reconstructs HTTP response bytes.
9. `ProxyServer` optionally caches, logs, injects CORS headers, and writes the
   response to the client.

## Extension points

### Adding new host routing policy

Best location:

- `ProxyServer._handle_target_tunnel()`
- helper methods near existing host policy helpers
- constants in `constants.py` if the policy is static
- config fields if the policy should be user-controlled

Guidelines:

- Keep exact and suffix matching behavior explicit.
- Evaluate block and bypass rules first.
- Preserve direct tunnel behavior for protocols that cannot be relayed.
- Avoid adding new target-specific special cases unless compatibility requires
  them.

### Adding a new response encoding

Best location:

- `codec.py`
- update `requirements.txt` only if the decoder requires an external package
- ensure `supported_encodings()` advertises the encoding only when decode
  support is installed

Guidelines:

- Keep decode failures non-fatal.
- Update docs and optional dependency tables.

### Changing relay payload schema

Affected components:

- `DomainFronter._build_payload()`
- `apps_script/Code.gs`
- batch parsing in `DomainFronter`
- docs and deployment instructions

Guidelines:

- Keep older deployed `Code.gs` versions in mind. Users may update Python code
  before redeploying Apps Script.
- Fail clearly when the remote relay returns an unexpected schema.

### Changing download acceleration

Affected components:

- `ProxyServer._is_likely_download()`
- `ProxyServer._maybe_stream_download()`
- `DomainFronter.relay_parallel()`
- `DomainFronter.stream_parallel_download()`

Guidelines:

- Preserve normal browser GET semantics.
- Do not return synthetic partial responses for non-range client requests.
- Be mindful of Apps Script quota; more chunks means more executions.
- Keep memory caps and temporary file behavior explicit.

## Behavioral risks

### Apps Script quotas

Each relay call consumes Apps Script execution capacity. Batching, coalescing,
cache hits, direct tunnels, and large-chunk downloads reduce quota pressure.
Aggressive parallelism can improve latency but increases quota consumption.

### MITM trust boundary

The proxy can decrypt HTTPS only because the local user trusts the generated
CA. This is powerful and sensitive.

Risks:

- Sharing `ca.key` allows others to forge certificates trusted by that client.
- Running with LAN sharing exposes the proxy to other devices on the network.
- Browser-specific trust stores may need separate installation.

### Protocol limitations

Apps Script relays HTTP(S) requests, not arbitrary TCP streams.

Implications:

- HTTPS can be relayed only after local MITM turns it back into HTTP requests.
- Plain HTTP can be relayed directly.
- Non-HTTP ports generally need direct tunneling.
- SOCKS5 clients that connect to raw IPs may bypass host-based routing
  decisions.

### Header and cookie compatibility

Modern sites depend heavily on cookies, CORS headers, browser capability
headers, and multi-value headers.

Areas to test carefully:

- `Set-Cookie` splitting.
- CORS preflight handling.
- `Origin` response injection.
- Stateful request classification.
- Header stripping.

### HTTP/2 fallback behavior

HTTP/2 improves throughput, but failure handling must avoid reconnect storms.
When modifying H2 behavior, validate:

- H2 disabled cooldown.
- H1 fallback.
- stream timeout cleanup.
- pending stream wakeup on connection close.

## Testing and verification guidance

There is no dedicated automated test suite in the current repository. Use a
combination of syntax checks, focused unit-style snippets, and manual smoke
tests.

### Static checks

Run:

```bash
python -m py_compile main.py setup.py src/*.py
```

This catches syntax and import-time typing issues.

### Configuration validation

Run:

```bash
python -m json.tool config.example.json >/dev/null
```

### Scanner smoke test

With a valid config:

```bash
python main.py --scan
```

This validates scanner startup and network behavior.

### Startup smoke test

With a valid config and dependencies installed:

```bash
python main.py --no-cert-check --log-level DEBUG
```

Expected:

- startup banner prints
- proxy listeners start
- H2 availability is logged if `h2` is installed
- CA warnings are skipped because of `--no-cert-check`

### Browser smoke tests

1. Configure browser HTTP proxy to `127.0.0.1:8085`.
2. Install `ca/ca.crt` into the OS or browser trust store.
3. Visit:
   - an HTTP site
   - an HTTPS site
   - a static-heavy site
   - a Google-owned site
   - a large downloadable file
4. Watch logs for route decisions:
   - `MITM`
   - `Direct tunnel`
   - `SNI-rewrite tunnel`
   - `Parallel download`
   - `Batch relay`

### Apps Script compatibility test

After changing `Code.gs`:

1. Create a new Apps Script deployment.
2. Update `script_id`.
3. Make at least one simple GET request through the proxy.
4. Make one request that exercises headers and cookies.
5. If batch schema changed, load a page with many static subresources and watch
   for `Batch relay` logs.

## Code style notes

- The project favors dependency-light Python and explicit asyncio flows.
- Most modules use plain functions/classes rather than framework abstractions.
- Logging is component-scoped with names such as `Main`, `Proxy`, `Fronter`,
  `H2`, `MITM`, and `Cert`.
- Public user behavior is mostly controlled through `config.json` and CLI
  flags; avoid requiring code edits for normal operation.
- Security-sensitive defaults should be conservative, especially around
  secrets, local certificates, LAN exposure, and header forwarding.

## Common development mistakes to avoid

- Forwarding proxy metadata or IP-leaking headers to target websites.
- Treating all GETs as cacheable or coalescable.
- Batching requests that include cookies, authorization, or navigation context.
- Returning `206 Partial Content` to a client that sent a normal GET.
- Assuming SOCKS5 traffic always includes hostnames; some clients send IP
  literals.
- Forgetting that Apps Script code must be redeployed after changes.
- Making CA install mandatory for startup; it can legitimately fail without
  privileges.
- Closing both sides of a direct tunnel too aggressively before buffered TLS
  close data is flushed.
