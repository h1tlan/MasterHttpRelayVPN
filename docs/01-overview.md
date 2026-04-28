# 1. Overview

## 1.1 What MasterHttpRelayVPN is

MasterHttpRelayVPN is a **local HTTP/SOCKS5 proxy** written in Python that
lets a user reach the open internet from a network that filters traffic
by hostname (DNS / SNI inspection / IP reputation), without renting a VPS
or hosting any infrastructure of their own.

The only "server" the user needs is a free **Google Apps Script** web app —
a tiny piece of JavaScript that runs inside Google's serverless platform.
That script (see [`apps_script/Code.gs`](../apps_script/Code.gs)) accepts
authenticated POST requests from the local proxy and uses Google's
`UrlFetchApp` API to fetch the real target URL on the user's behalf.

Because the script lives at `script.google.com`, and because Google's
front-end IPs serve hundreds of consumer products, the user's network can't
distinguish the proxy's traffic from "someone using Gmail" without breaking
Google itself.

## 1.2 The problem it solves

Modern censorship systems combine several techniques:

| Technique | What it inspects |
|-----------|------------------|
| DNS filtering | The hostname the client tries to resolve. |
| IP block lists | The IP address the client connects to. |
| **TLS SNI inspection** | The cleartext `server_name` extension in the TLS ClientHello. |
| Active probing | Servers that look unusual get probed and added to block lists. |
| HTTPS payload heuristics | Behavior, packet sizes, JA3/JA4 fingerprints. |

A naive HTTP proxy at `vps.example.com` is killed by all of the above the
moment it gets popular. The classic way around this is **domain fronting**:

1. Connect to a host the censor *can't* block (e.g. `www.google.com`).
2. Put the *real* destination inside the encrypted HTTP request, where the
   network can't see it (the `Host` header).
3. Have a server at the front-end (Google in our case) read that header and
   forward the request internally.

Most public CDNs (CloudFront, Fastly, Cloudflare) used to allow this and
have since closed the loophole. **Google Apps Script** still works because
the relay is co-tenanted with `*.google.com` services on the same edge IPs:
to block our traffic, the censor would have to block Google.

## 1.3 The high-level idea

```
   ┌────────┐   HTTP CONNECT / SOCKS5     ┌────────────────┐
   │ Browser │ ─────────────────────────► │  ProxyServer   │  (this tool)
   └────────┘                              │  127.0.0.1     │
                                           └──────┬─────────┘
                                                  │  TLS to 216.239.x.x
                                                  │  SNI: www.google.com
                                                  │  Host: script.google.com
                                                  ▼
                                         ┌──────────────────┐
                                         │ Google front-end │
                                         │      (CDN)       │
                                         └──────┬───────────┘
                                                │  internal route
                                                ▼
                                         ┌──────────────────┐
                                         │   Apps Script    │
                                         │   Code.gs        │
                                         │   UrlFetchApp    │
                                         └──────┬───────────┘
                                                │ public internet
                                                ▼
                                         ┌──────────────────┐
                                         │  target website  │
                                         └──────────────────┘
```

What the **network** sees:

- A normal-looking TLS connection to a Google IP, with `SNI=www.google.com`.
- The same TLS fingerprint Chrome / Firefox would produce when talking to
  Google.

What **Google** sees:

- A POST to `https://script.google.com/macros/s/<deployment-id>/exec`
  containing JSON with the target URL and headers.

What the **user's browser** sees:

- A perfectly normal-looking HTTP / HTTPS proxy on `127.0.0.1:8085`
  (HTTP) or `127.0.0.1:1080` (SOCKS5).

## 1.4 Why the SNI vs Host trick works

When a TLS client (like Chrome) opens a connection it does this in the
clear, before any encryption happens:

```
ClientHello
  server_name: www.google.com    ← visible to the network
```

The server then proves it owns `www.google.com`, the TLS handshake
completes, and **everything else** — including the HTTP `Host` header — is
encrypted.

So a packet that looks like

```
SNI:    www.google.com           (cleartext)
Host:   script.google.com        (inside TLS)
```

passes filtering as "Google" while being routed by the *back end* to the
Apps Script web app.

> **Note.** Google's front-end terminates TLS at their edge. Whether or
> not they internally route based on the Host header is opaque to us, but
> empirically it works for `script.google.com` on the same IPs that serve
> `www.google.com`.

## 1.5 Why HTTPS through a proxy needs MITM

A traditional `CONNECT www.example.com:443` over an HTTP proxy says: *"open
a raw TCP tunnel to that host and stop touching the bytes."* That works for
direct VPNs but not for us — we can't actually reach `www.example.com`,
the whole point is to *avoid* connecting to it.

So when the browser asks us to `CONNECT www.example.com:443`, we instead:

1. Lie. Tell the browser the tunnel is open.
2. Speak TLS to the browser **as** `www.example.com`, presenting a
   certificate signed by our *own* local CA.
3. Decrypt the HTTP request the browser sends inside that TLS.
4. Wrap that request as JSON and send it to Apps Script for fetching.
5. Take the JSON response, re-frame it as an HTTPS response, and write it
   back over the TLS the browser thinks goes to `www.example.com`.

This is **HTTPS interception**, exactly what corporate proxies and tools
like mitmproxy do — except the upstream is our Apps Script relay.

For the local CA to be trusted you have to **install `ca/ca.crt` once**, as
described in the main README's Step 6 and in [`07-mitm-and-certs.md`](07-mitm-and-certs.md).

## 1.6 Routing decisions at a glance

Not every host needs the relay. The proxy makes one of four decisions per
connection:

| Route | When | Why |
|-------|------|-----|
| **Direct tunnel** (no MITM) | LAN bypass hosts, IP literals (first try), allowed Google direct hosts. | Faster, end-to-end TLS, no Apps Script quota burned. |
| **SNI-rewrite tunnel** | Hosts in `SNI_REWRITE_SUFFIXES` (YouTube, googlevideo, fonts, doubleclick, …) and the `script.google.com` host itself. | Real SNI is DPI-blocked but the same edge IP serves `www.google.com`; we MITM the browser, then re-handshake to that IP with `SNI=www.google.com`. |
| **MITM + relay** | Default for HTTPS. | Hostname is unrelated to Google; we have to fetch via Apps Script. |
| **Plain HTTP + relay** | Port 80. | No TLS to MITM; we just read the request and relay. |

The full decision tree, including failure handling and per-host
short-term blacklists, is in [`03-traffic-flow.md`](03-traffic-flow.md).

## 1.7 What's in the box

- **Local proxy server** (HTTP and SOCKS5) — see
  [`src/proxy_server.py`](../src/proxy_server.py).
- **Domain-fronted relay client** with HTTP/2 multiplexing, batching,
  request coalescing, parallel range downloads, response cache, and
  per-host stats — see [`src/domain_fronter.py`](../src/domain_fronter.py)
  and [`src/h2_transport.py`](../src/h2_transport.py).
- **MITM CA generator and per-domain cert minter** — see
  [`src/mitm.py`](../src/mitm.py).
- **Cross-platform CA installer** for Windows, macOS, Linux and
  Firefox/NSS — see [`src/cert_installer.py`](../src/cert_installer.py).
- **Google IP scanner** to find a fast, unblocked frontend IP from your
  network — see [`src/google_ip_scanner.py`](../src/google_ip_scanner.py).
- **Content-encoding decoder** that handles gzip / deflate / brotli /
  zstd transparently — see [`src/codec.py`](../src/codec.py).
- **LAN sharing utilities** for exposing the proxy to other devices —
  see [`src/lan_utils.py`](../src/lan_utils.py).
- **Pretty colored logger** and startup banner —
  [`src/logging_utils.py`](../src/logging_utils.py).
- **Setup wizard** [`setup.py`](../setup.py) and one-click launchers
  [`start.sh`](../start.sh) / [`start.bat`](../start.bat).
- **Apps Script relay** [`apps_script/Code.gs`](../apps_script/Code.gs)
  with single + batch (`fetchAll`) modes.

A more rigorous component map and how they call each other lives in
[`02-architecture.md`](02-architecture.md).

## 1.8 What this project is *not*

- **Not a full VPN.** It only proxies HTTP/HTTPS traffic that goes
  through the local proxy. Other applications (games, custom protocols)
  must either support HTTP/SOCKS5 proxies or be wrapped in something
  that does.
- **Not anonymity.** Google sees the targets you visit (the script runs
  on your account). The censor sees your TLS to Google. If you need
  anonymity, use Tor.
- **Not unlimited.** Apps Script deployments are capped at roughly
  20,000 `UrlFetchApp` calls per 24 hours per Google account. Heavy
  use will exhaust the quota; the relay then returns HTML "quota
  exceeded" pages and the proxy logs `RATE LIMIT detected`.
- **Not invisible.** Sufficiently advanced active analysis (long-term
  flow correlation, JA3 anomalies under load, etc.) can in principle
  detect this. The goal is to defeat *passive* DNS/SNI/IP filtering,
  which is what most consumer-grade censorship deploys.
