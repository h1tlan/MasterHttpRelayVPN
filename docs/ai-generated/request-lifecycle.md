# Request lifecycle

This document explains what happens to traffic after a client points its
browser or application at the local proxy. The implementation is centered on
`src/proxy_server.py` and `src/domain_fronter.py`.

## 1. Listener startup

At startup, `main.py` builds `ProxyServer(config)` and awaits
`server.start()`.

Inside `ProxyServer.start()`:

- an HTTP proxy listener is always created on `listen_host:listen_port`,
- an optional SOCKS5 listener is created on `socks5_host:socks5_port`,
- both are run with `asyncio.start_server(...)`,
- and the server blocks in `serve_forever()`.

Relevant code:

- `main.py`
- `src/proxy_server.py: start()`

## 2. Client connection entry points

There are two top-level entry points for traffic:

### HTTP proxy clients

`ProxyServer._on_client(...)` handles standard HTTP proxy traffic:

1. read the first request line,
2. read headers up to `MAX_HEADER_BYTES`,
3. reject unsupported `Transfer-Encoding`,
4. inspect the method,
5. dispatch:
   - `CONNECT` -> `_do_connect(...)`
   - any other method -> `_do_http(...)`

This is the path browsers use when configured with an HTTP proxy.

### SOCKS5 clients

`ProxyServer._on_socks_client(...)` performs:

1. SOCKS5 version negotiation,
2. method selection,
3. parsing the destination host and port,
4. acknowledging the CONNECT request,
5. and then delegating to `_handle_target_tunnel(...)`.

This means HTTP proxy and SOCKS5 traffic converge into the same routing logic
after protocol-specific handshakes are complete.

## 3. CONNECT handling

When the client sends:

```text
CONNECT example.com:443 HTTP/1.1
```

the proxy:

1. parses the target host and port in `_do_connect(...)`,
2. replies with `HTTP/1.1 200 Connection Established`,
3. and then calls `_handle_target_tunnel(host, port, reader, writer)`.

At this point the client believes it has a raw TCP tunnel. What happens next
depends on the routing decision:

- direct TCP tunnel,
- MITM TLS interception,
- or SNI-rewrite tunnel.

## 4. Routing decision tree

The central decision logic is `_handle_target_tunnel(...)`.

### Step 1: block rules

If the target matches `block_hosts`, the proxy returns HTTP 403 and stops.

### Step 2: bypass rules

If the target matches `bypass_hosts`, the proxy uses `_do_direct_tunnel(...)`.
This means:

- no MITM,
- no Apps Script relay,
- plain byte forwarding between client and destination.

### Step 3: IP-literal handling

If the destination is already an IP address:

- the proxy first tries a direct connection quickly,
- if that fails and the port is 80 or 443, it falls back to relay-capable
  paths:
  - port 443 -> `_do_mitm_connect(...)`
  - port 80 -> `_do_plain_http_tunnel(...)`
- if the port is not HTTP-like, it gives up after the direct attempt.

This behavior exists because relaying only makes sense for HTTP or HTTPS
traffic. Raw non-HTTP protocols cannot be converted into Apps Script fetches.

### Step 4: SNI-rewrite targets

If `_sni_rewrite_ip(host)` returns an override IP, the proxy uses
`_do_sni_rewrite_tunnel(...)`.

This path is used for domains whose TLS SNI is likely blocked, but which can
be reached through a Google-facing IP with the SNI rewritten to `front_domain`.

Typical examples are YouTube-related domains and other suffixes listed in
`constants.SNI_REWRITE_SUFFIXES`.

### Step 5: direct Google shortcut

If the host is considered a Google-owned domain and is allowed by the direct
allow-list logic:

- the proxy attempts a direct tunnel first,
- remembers failures temporarily,
- and falls back to relay or MITM if direct access is not working.

This avoids unnecessary relay overhead for selected Google domains.

### Step 6: default port-based behavior

If none of the earlier cases applied:

- port 443 -> `_do_mitm_connect(...)`
- port 80 -> `_do_plain_http_tunnel(...)`
- any other port -> `_do_direct_tunnel(...)`

That is the normal path for arbitrary websites.

## 5. Direct tunnel path

`_do_direct_tunnel(...)` is the simplest data path:

1. open an outbound TCP connection,
2. create async pumps in both directions,
3. copy bytes from client to destination and destination to client,
4. shut down when either side closes.

This path preserves end-to-end encryption because the proxy never decrypts the
TLS session.

It is used for:

- bypassed hosts,
- allowed Google domains,
- non-HTTP ports,
- and IP literals when direct connectivity works.

## 6. MITM HTTPS path

For most HTTPS sites, the proxy chooses `_do_mitm_connect(...)`.

### TLS upgrade

The sequence is:

1. the client has already completed `CONNECT`,
2. the proxy generates or retrieves a leaf certificate for the target host,
3. `loop.start_tls(...)` upgrades the existing connection into a TLS server,
4. the browser negotiates TLS with the proxy using the generated certificate,
5. after the handshake, the browser sends plain HTTP/1.1 requests over the
   decrypted stream.

Because the proxy is acting as the TLS server, the local CA certificate from
`ca/ca.crt` must be trusted by the browser or operating system.

### Decrypted HTTP stream handling

After TLS is established, `_relay_http_stream(...)` runs a loop that:

1. reads one HTTP request,
2. enforces header and body limits,
3. parses request headers and body,
4. normalizes the path into a full URL,
5. handles local CORS preflight responses,
6. optionally triggers streaming download acceleration,
7. checks the local cache for cacheable GET requests,
8. relays the request through `DomainFronter` if needed,
9. injects permissive CORS headers when the browser sent an `Origin`,
10. writes the raw HTTP response back to the client.

This loop continues until the browser closes the tunnel or times out.

## 7. Plain HTTP relay path

If traffic is already plain HTTP, `_do_http(...)` or `_do_plain_http_tunnel(...)`
performs a similar process without TLS interception.

Important behavior:

- request bodies are read based on `Content-Length`,
- unsupported transfer encodings are rejected,
- CORS preflights are handled locally,
- likely downloads can use streaming acceleration,
- GET responses may be cached,
- and the resulting raw HTTP response bytes are returned directly to the
  client.

The difference from HTTPS is simply that the request arrived in cleartext
already.

## 8. Local CORS handling

The project contains explicit browser-oriented CORS logic.

### Preflight requests

If the proxy sees:

- `OPTIONS`
- plus `Access-Control-Request-Method`

it returns a synthetic `204 No Content` from `_cors_preflight_response(...)`.

Why this exists:

- Google Apps Script `UrlFetchApp` does not support the browser's preflight
  semantics well enough for a transparent proxy,
- so forwarding preflight requests would break cross-origin fetch/XHR.

### Response header injection

If the original request contained `Origin`, `_inject_cors_headers(...)`
rewrites the response header block to add permissive `Access-Control-*`
headers.

This allows browser JavaScript clients to consume the returned response.

## 9. Cache behavior

`ResponseCache` inside `proxy_server.py` stores selected GET responses in
memory.

The cache is used only when:

- the method is `GET`,
- there is no request body,
- there are no uncacheable headers like cookies, auth, or range,
- and the URL looks like a static asset.

TTL is determined from:

- response cache headers if present,
- or static heuristics based on file extension and content type.

Dynamic content such as HTML or JSON is intentionally not cached by default.

## 10. Smart relay strategy selection

Once a request is headed to `DomainFronter`, `_relay_smart(...)` chooses
between several relay modes.

### Normal relay

Used for:

- API calls,
- HTML pages,
- authenticated requests,
- POST/PUT/PATCH/DELETE,
- and anything not classified as a likely large download.

### Parallel range relay

For likely large GET downloads, `relay_parallel(...)` can:

1. probe support with an initial `Range` request,
2. determine total file size,
3. split the remaining file into chunks,
4. fetch chunks concurrently,
5. and rebuild a normal response for the client.

This reduces the latency cost of Apps Script round-trips on large downloads.

### Streaming parallel relay

For some downloads, `stream_parallel_download(...)` writes response data to the
client incrementally instead of buffering everything in memory first.

That is especially useful for large media or package downloads.

## 11. What `DomainFronter` does with a request

`DomainFronter.relay(...)` is the main handoff from the local proxy into the
Apps Script transport layer.

For each request it:

1. ensures the transport is warmed,
2. builds a JSON payload with `_build_payload(...)`,
3. classifies the request as stateful or static,
4. chooses one of:
   - `_relay_with_retry(...)`
   - `_coalesced_submit(...)`
   - `_batch_submit(...)`
5. records per-host statistics.

### Payload contents

The payload typically contains:

- `m`: method
- `u`: full URL
- `h`: filtered headers
- `b`: base64-encoded request body if present
- `ct`: content type when a body exists
- `r`: redirect handling flag, forced false

Some headers are stripped so the upstream site does not see proxy-specific or
user-IP-leaking metadata.

## 12. Coalescing and batching

Two important optimizations reduce duplicate work.

### Request coalescing

If multiple identical cache-like GET requests arrive concurrently, the first
request performs the actual relay and the others wait for its result.

That avoids repeated relay work for the same asset.

### Batch relay

If several relay requests arrive close together, `DomainFronter` groups them
into one Apps Script batch payload and `Code.gs` executes them with
`UrlFetchApp.fetchAll(...)`.

This is especially valuable for pages that load many static subresources at
once.

## 13. Transport choice: H2 first, H1 fallback

When `h2` is installed and the remote side negotiates HTTP/2:

- `DomainFronter` prefers `_relay_single_h2(...)`,
- multiple logical requests share a single TLS connection,
- reconnect and cooldown logic handles transient failures.

If H2 is unavailable or failing:

- the project falls back to pooled HTTP/1.1 relay,
- using a semaphore, pre-warmed connections, and pool refill logic.

This makes the project resilient across environments with different library or
network capabilities.

## 14. Apps Script execution

Once the payload reaches `apps_script/Code.gs`:

1. `doPost(...)` parses the JSON body,
2. validates the shared secret `req.k`,
3. dispatches to `_doSingle(...)` or `_doBatch(...)`,
4. builds `UrlFetchApp` options,
5. fetches the destination URL,
6. returns JSON containing:
   - status code,
   - headers,
   - base64-encoded body.

Back in Python, `DomainFronter` reconstructs a raw HTTP/1.1 response from that
returned JSON and sends it back through `ProxyServer`.

## 15. Shutdown path

When the process stops:

- `ProxyServer.stop()` closes listeners,
- cancels tracked client tasks,
- and calls `await self.fronter.close()`.

`DomainFronter.close()` then:

- cancels background tasks,
- closes pooled HTTP/1.1 connections,
- closes the H2 transport if present,
- and leaves the proxy in a clean shutdown state.

## 16. Mental model summary

The easiest way to think about runtime behavior is:

1. accept local proxy traffic,
2. classify the target,
3. choose direct, SNI-rewrite, or MITM-plus-relay,
4. translate browser HTTP requests into Apps Script fetch jobs when needed,
5. optimize aggressively with caching, batching, pooling, H2, and chunking,
6. return a normal HTTP response to the client.

The design goal is not just "forward a request", but "forward it in the
fastest available way that still works under restrictive network conditions."
