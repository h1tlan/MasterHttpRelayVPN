# 3. Traffic flow

This document follows a single browser request from the moment the
browser opens a TCP connection to `127.0.0.1:8085` to the moment the
HTTP response bytes are delivered back. The goal is to make every
branching decision concrete and to map it back to source.

The entry point on the proxy side is `ProxyServer._on_client`
([`src/proxy_server.py`](../src/proxy_server.py)).

## 3.1 Listeners

`ProxyServer.start()` opens two listeners:

- **HTTP listener** at `listen_host:listen_port` (default
  `127.0.0.1:8085`). Implements the standard
  [HTTP CONNECT](https://www.rfc-editor.org/rfc/rfc9110.html) method
  *and* plain absolute-form HTTP, so it works as both a generic HTTP
  proxy and an HTTPS tunnel proxy. Handler: `_on_client`.
- **SOCKS5 listener** at `socks5_host:socks5_port` (default
  `127.0.0.1:1080`). Implements only the bare minimum needed to act
  as a SOCKS5 proxy: NoAuth, CONNECT command, ATYP IPv4 / domain /
  IPv6. Handler: `_on_socks_client`.

The listeners refuse to start if both are bound to the same host:port
combination (validated in `__init__`).

## 3.2 Request dispatch

```
_on_client / _on_socks_client
            │
            ▼
   ┌────────────────────┐    method == CONNECT
   │  request line read │ ─────────────────────────► _do_connect
   └─────────┬──────────┘
             │  plain HTTP request (GET /...)
             ▼
        _do_http
             │
             ▼
       _relay_smart  ──► fronter.relay(_parallel) → bytes  → writer
```

For SOCKS5 the path is shorter: the handler decodes the target
host/port and calls `_handle_target_tunnel(host, port, …)` directly.

## 3.3 The routing decision

For every CONNECT-like request we land in
`ProxyServer._handle_target_tunnel(host, port, reader, writer)`. The
decision tree, in order:

1. **`block_hosts`** — if `host` matches any rule, write
   `403 Forbidden` and close. Block rules accept exact names
   (`ads.example.com`) or leading-dot suffixes (`.doubleclick.net`).
2. **`bypass_hosts`** — if `host` matches, do `_do_direct_tunnel`.
   The default bypass list (`localhost`, `.local`, `.lan`, `.home.arpa`)
   keeps LAN resources untouched.
3. **IP literals** — if `host` is an IPv4/IPv6 literal, try a fast
   direct tunnel with a 4 s timeout.
   - On success, done.
   - On failure, blacklist the IP for 5 minutes, then:
     - port 443 → fall through to MITM + relay.
     - port 80 → plain HTTP relay.
     - other ports → give up; logged as failure.
   This branch is what makes Telegram (which CONNECTs to raw DC IPs
   like `149.154.175.50:443`) work transparently: when the DC is
   blocked we MITM-decrypt and relay through Apps Script.
4. **SNI rewrite** — if the host matches `_SNI_REWRITE_SUFFIXES`
   (e.g. `youtube.com`, `*.googlevideo.com`, `script.google.com`,
   `googlesyndication.com`, …) **or** has a hand-coded entry in the
   `hosts` config map, route via `_do_sni_rewrite_tunnel` to the
   configured `google_ip` with the cleartext SNI rewritten to
   `front_domain` (`www.google.com` by default).
5. **Direct Google shortcut** — if the host is recognised as
   "Google-owned and known to work directly" (see
   `_is_google_domain`), try a direct tunnel. Falls back to MITM +
   relay on failure or if the host is in `direct_google_exclude`.
6. **Default** — port 443 ⇒ MITM + relay. Port 80 ⇒ plain HTTP relay.
   Other ports ⇒ direct tunnel (XMPP, IMAP, SSH, etc. that can't be
   relayed through Apps Script).

## 3.4 Direct tunnel

Implemented in `_do_direct_tunnel`. Standard "open a TCP socket and
splice both directions" loop:

- DNS lookup is IPv4-first via `_open_tcp_connection` (some networks
  have flaky IPv6 routes; preferring v4 dramatically reduces tail
  latency).
- Per-direction copy task uses 64 KiB reads and `write_eof()` for
  half-close so TLS close-notify on one side doesn't kill the other
  prematurely.
- Errors are demoted to debug-level logs because clients flapping
  connections is normal and would otherwise spam the console.

## 3.5 SNI-rewrite tunnel

Implemented in `_do_sni_rewrite_tunnel`. Three steps:

1. **MITM-accept the browser's TLS** using a freshly minted
   leaf cert for `host` from `MITMCertManager`. We are now decrypting
   the browser's bytes locally.
2. **Open an outgoing TLS** to `connect_ip` (default: the configured
   `google_ip`) with `server_hostname=front_domain`. The network sees
   `SNI=www.google.com`; what's actually inside is the original
   protocol bytes (e.g. YouTube's QUIC alt-svc fallback HTTP/1.1).
3. **Splice the two TLS sessions** at the application layer. We're
   not interpreting the inner protocol — Google's edge does that and
   routes by `Host`.

This is how `youtube.com` works (its SNI is sometimes shaped, but the
edge IP is the same that serves `www.google.com`), and how
`script.google.com` itself can be reached when the network blocks the
SNI but allows Google IPs.

## 3.6 MITM + relay (HTTPS, the default path)

For `port == 443` and a non-Google host, `_do_mitm_connect` runs:

```
browser ─TLS(SNI=example.com)─► proxy
                                  │ MITMCertMgr.get_server_context("example.com")
                                  │ leaf cert signed by ca/ca.crt
                                  ▼
                           start_tls(server_side=True)
                                  │
                                  ▼
                       _relay_http_stream(host, port=443)
```

Inside `_relay_http_stream` the proxy reads decrypted HTTP/1.1
requests from the browser one by one (HTTP/2 from the browser is not
supported — most browsers fall back to H1 when ALPN says so, and our
server context advertises only `http/1.1`). For each request:

1. **Header block read** with a 64 KiB cap (`MAX_HEADER_BYTES`).
   Anything bigger ⇒ `431 Request Header Fields Too Large` and the
   tunnel closes; this prevents malformed JSON payloads being sent
   to Apps Script.
2. **Body read** with a 100 MiB cap (`MAX_REQUEST_BODY_BYTES`). We
   only support `Content-Length`-framed bodies; chunked transfer
   encoding from the client is rejected with `501 Not Implemented`
   because we'd otherwise have to buffer it all and re-frame as a
   length-delimited body for Apps Script anyway.
3. **URL normalization.** MITM traffic arrives as origin-form paths
   (`GET /foo HTTP/1.1`); SOCKS5 + plain HTTP also uses origin
   form. Reconstruct the absolute URL from `host` + `port` + path.
4. **CORS preflight short-circuit.** If `method == OPTIONS` and the
   browser sent `Access-Control-Request-Method`, we answer the
   preflight ourselves with a permissive `204` (Apps Script's
   `UrlFetchApp` can't issue OPTIONS).
5. **Streamed download branch.** If the request looks like a large
   file (`_is_likely_download` heuristic — extension or `Accept`
   markers) and parallel streaming isn't disabled for that host,
   `fronter.stream_parallel_download` takes over and streams the
   response progressively to the browser. See
   [`08-performance.md`](08-performance.md) for the algorithm.
6. **Cache lookup.** GET requests for static assets check the
   in-memory LRU `ResponseCache`. Hits skip the relay entirely.
7. **Relay.** `_relay_smart` decides between `relay()` (single) and
   `relay_parallel()` (range-parallel) based on size hints, and
   produces a fully assembled HTTP/1.1 response as bytes.
8. **CORS injection.** If the browser sent an `Origin` header, the
   relay's response gets `Access-Control-*` headers added /
   replaced so the browser doesn't block the response.
9. **Trace log.** `_log_response_summary` looks at the response —
   for hosts in `TRACE_HOST_SUFFIXES` (Cloudflare, OpenAI, Gemini, …)
   it inspects the body for captcha / turnstile / quota markers and
   logs them so the operator can see when something is being
   intercepted upstream.
10. **Write back to the browser.** The response bytes are written
    to the same TLS we set up in step 1.

The loop continues until the browser closes the tunnel or
`CLIENT_IDLE_TIMEOUT` (120 s) of inactivity passes.

## 3.7 Plain HTTP + relay (port 80)

`_do_plain_http_tunnel(host, port=80)` calls `_relay_http_stream`
*without* the `start_tls` step. Otherwise the loop is identical.

For absolute-form HTTP (proxy-style: `GET http://example.com/foo
HTTP/1.1`), `_do_http` parses the request directly out of the first
header block and goes straight to `_relay_smart` — no per-host
tunnel state machine, no MITM.

## 3.8 The relay path itself

Inside `DomainFronter.relay(method, url, headers, body)`:

1. **Coalesce key.** Concurrent identical GETs (same URL + a small
   set of vary headers like `accept-language`) are merged: only one
   real Apps Script request goes out, and all callers receive the
   same response future.
2. **Build payload.** `_build_payload` produces the JSON dict we
   send to `Code.gs`:

   ```json
   {
     "k": "auth_key",
     "m": "GET",
     "u": "https://target/path",
     "h": { "User-Agent": "...", "Cookie": "..." },
     "b": "<base64 body>",
     "ct": "application/json",
     "r": false
   }
   ```

   - Headers that would leak the user's IP (`x-forwarded-for`,
     `x-real-ip`, `cf-connecting-ip`, …) are stripped before
     forwarding.
3. **Submit to batch collector.** `_batch_submit` adds the payload
   to the pending list. The batch is flushed when full (50) or the
   timer fires (5 ms / 50 ms), whichever happens first.
4. **`_relay_with_retry`** picks H2 if available, H1 otherwise,
   races multiple script IDs (fan-out) when configured.
5. **`_relay_single_h2` / `_relay_single`** writes the JSON over
   the wire, reads the response, decodes the JSON envelope, and
   returns a fully-formed HTTP/1.1 response as bytes (status line +
   headers + body).
6. **Per-host stats** are updated with bytes / latency / error
   counters.

The exact wire format and JSON envelope are documented in
[`04-apps-script-protocol.md`](04-apps-script-protocol.md).

## 3.9 SOCKS5 specifics

SOCKS5 has weaker semantics than HTTP: the client only sends an IP
or hostname + port, not an HTTP request. We therefore have less
information when deciding the route — and for the IP-literal case,
no hostname at all.

This is why **Telegram on SOCKS5 doesn't work through the relay**:
Telegram's MTProto is wrapped in TLS-looking obfuscation but isn't
actually TLS, and it gives the SOCKS5 proxy only a Telegram DC IP.
We can't direct-connect (the IP is blocked), we can't MITM (the
bytes aren't TLS so we'd never complete the handshake), and we have
no hostname to relay through Apps Script. The remediation, called
out in the project README, is to configure Telegram as an **HTTP
proxy** instead — Telegram then sends hostnames in CONNECT lines and
we route them via SNI-rewrite through Google.

## 3.10 Stop / cleanup

`ProxyServer.stop()` (called when `KeyboardInterrupt` reaches the
`asyncio.run()` boundary in `main.py`) does:

1. Close all listeners.
2. Cancel every per-client task tracked in `_client_tasks`.
3. Await them with `return_exceptions=True` so a misbehaving handler
   doesn't block shutdown.
4. Call `DomainFronter.close()`, which:
   - cancels the batch timer / pool maintenance / warmer / stats
     tasks,
   - closes all H1 pool connections,
   - closes the H2 transport.

After that, `asyncio.run()` returns and the process exits cleanly.
