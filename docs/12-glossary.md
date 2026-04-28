# 12. Glossary

Short definitions for terms used throughout the docs and the code.

**Apps Script.** Google's serverless JavaScript runtime,
script.google.com. Lets a Google account host a small web app for
free. We use it as the relay endpoint.

**ALPN (Application-Layer Protocol Negotiation).** A TLS extension
that lets client and server agree on `h2` (HTTP/2) or `http/1.1`
during the handshake. The proxy advertises only `http/1.1` to
browsers (so it doesn't have to implement an HTTP/2 server) but
negotiates `h2` outbound to Apps Script when available.

**auth_key / AUTH_KEY.** Shared secret between the proxy
(`config.json`) and the Apps Script (`Code.gs`). Without a match,
the relay returns `unauthorized`.

**Batch / `fetchAll`.** Apps Script API that fetches an array of
URLs in parallel inside Google's data centers. The proxy
accumulates concurrent relay calls into batches of up to 50 to
amortise the per-call latency.

**Bypass host.** Hostname (or `.suffix`) listed in
`bypass_hosts`. The proxy forwards bytes raw to the destination —
no MITM, no relay. Useful for LAN resources or sites that break
under MITM.

**CA (Certificate Authority).** An entity whose signature on
certificates is trusted by browsers. We generate a private CA at
`ca/ca.crt` and install it locally so the browser trusts our
forged per-domain certs.

**Coalescing.** Combining identical concurrent GETs into a single
outbound request. All callers wait on the same future.

**Codec.** A `Content-Encoding` decoder. We support gzip /
deflate by default and brotli / zstd if those packages are
installed.

**CONNECT.** The HTTP method browsers use to ask a proxy for a
TCP tunnel: `CONNECT example.com:443 HTTP/1.1`. We respond with
`200 Connection Established`, then either tunnel raw bytes (direct
mode) or speak TLS to the browser ourselves (MITM mode).

**Deployment ID.** The long opaque string produced by Apps Script
when you click *Deploy → New deployment*. The proxy uses it to
build the relay endpoint URL: `https://script.google.com/macros/s/<id>/exec`.

**Direct tunnel.** A route that opens a TCP socket to the
destination and copies bytes. Used for IP literals (first try),
LAN bypass hosts, and certain Google domains that don't need the
relay.

**DNS over HTTPS / DNS-poison.** DNS responses can be filtered or
forged by the network. The proxy doesn't rely on DNS for
`script.google.com` (it connects to the configured `google_ip`
directly), so DNS attacks against the relay path are ineffective.

**Domain fronting.** Technique where the cleartext SNI / Host
fields point at different services that share an edge IP, hiding
the real destination from networks that filter on hostname.
Most CDNs disabled this; Google Apps Script still permits it
because the script lives on the same edge as `*.google.com`.

**`fetchAll`.** See *Batch*.

**`front_domain`.** The cleartext SNI we use when contacting
Google's edge (default `www.google.com`). The censor sees only
this name.

**`google_ip`.** A specific Google front-end IP we connect to.
The default (`216.239.38.120`) is shared by many Google
properties. Run `--scan` to find a faster one for your network.

**HPACK.** Header compression for HTTP/2. Lets repeated long
header values (like our relay URL) be transmitted as a tiny
index reference after the first occurrence.

**HTTP/2 multiplexing.** Multiple concurrent requests share one
TCP/TLS connection as separate "streams". One H2 connection ≈
the throughput of dozens of H1 connections.

**LAN sharing.** When `lan_sharing: true`, the proxy binds to
`0.0.0.0` so other devices on your local network can use it.

**Leaf certificate.** Per-domain certificate signed by our CA,
minted on the fly when a browser CONNECTs to a new host.

**MITM (Man-in-the-Middle).** Sitting between the browser and the
"server", decrypting and re-encrypting TLS so we can read /
modify the HTTP request. The browser is told the connection is
fine because our self-signed CA is trusted.

**MTProto.** Telegram's transport protocol. It looks like TLS
junk but isn't TLS, so we can't MITM it; if the data-center IP
is blocked, MTProto over SOCKS5 stops working through the
proxy. Telegram over *HTTP proxy* works because it sends
hostnames we can SNI-rewrite.

**NSS (Network Security Services).** Mozilla's TLS / X.509 stack.
Firefox uses NSS for its trust store, separate from the OS one.
Hence the separate `certutil -A -d sql:<profile>` install path.

**Origin form.** Inside a TLS-decrypted HTTP request, the path is
relative (`GET /foo HTTP/1.1`) rather than absolute. The proxy
reconstructs the absolute URL using the host from CONNECT and the
port number.

**Pool warming.** Pre-opening idle TLS connections to the relay
so the first request doesn't pay handshake cost.

**Range download.** HTTP/1.1 byte-range requests
(`Range: bytes=0-N`). We use them to parallelize big-file
downloads across many relay calls.

**SNI (Server Name Indication).** The TLS extension that
identifies the requested hostname in cleartext during the
handshake. DPI boxes inspect it.

**SNI rewrite.** Routing strategy where we MITM the browser, then
re-handshake outbound to the same Google edge IP with a
*different* SNI (`www.google.com`) to hide the real hostname
from the network. Used for YouTube, googlevideo, googlesyndication,
script.google.com itself, etc.

**SOCKS5.** Protocol-agnostic proxy that ferries TCP connections
identified by host (or IP) + port. Older / simpler than HTTP
proxies; some apps speak SOCKS5 only.

**Stickiness (per-host).** Hashing each hostname to one of the
configured Apps Script deployments so the same site always lands
on the same script — important for session-bearing sites.

**Stream-parallel download.** A variant of range-parallel where
chunks are streamed to the browser as they arrive, rather than
buffered to a temp file.

**Turnstile.** Cloudflare's captcha replacement. Triggers more
often when the apparent client IP is a Google data center, which
is what target sites see when traffic comes via Apps Script.

**`UrlFetchApp`.** Apps Script's outbound HTTP client. Has a per-
deployment 24-hour quota of ~20,000 calls. Doesn't support
`OPTIONS`, which is why CORS preflights are answered locally.
