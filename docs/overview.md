# MasterHttpRelayVPN — Project Overview

**Version:** 1.1.0  
**License:** MIT  
**Language:** Python 3.10+

---

## What Is This Project?

MasterHttpRelayVPN (also called **DomainFront Tunnel**) is a local proxy server that lets you bypass
DPI-based internet censorship without renting a VPS or setting up your own server. All you need is a
free Google account.

The proxy intercepts your browser's traffic, disguises it to look like normal HTTPS traffic to
`www.google.com`, and secretly relays it through a Google Apps Script web app that fetches the real
destination on your behalf.

---

## The Core Idea: Domain Fronting

Domain fronting exploits a property of large CDN networks where the TLS SNI hostname (visible to a
network firewall) differs from the actual `Host` header inside the encrypted tunnel (which tells the
server where to really send the request).

```
DPI / firewall sees:
  TLS SNI = www.google.com          ← looks like normal Google traffic

Inside the encrypted TLS tunnel:
  HTTP Host = script.google.com     ← the actual Google Apps Script endpoint
  POST body = { url: "https://example.com", ... }
```

The firewall inspects only the visible SNI, sees `www.google.com`, and allows the connection.
Inside the tunnel, the Apps Script receives the request, fetches `example.com` using
`UrlFetchApp`, and returns the full HTTP response as JSON back through the same channel.

---

## High-Level Architecture

```
                   Your Machine
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  ┌──────────┐  HTTP CONNECT    ┌─────────────────────┐  │
│  │ Browser  │ ──────────────►  │    ProxyServer       │  │
│  │          │ ◄──────────────  │  (proxy_server.py)   │  │
│  └──────────┘  plain HTTP/S    └──────────┬──────────┘  │
│                                           │              │
│                              ┌────────────▼────────────┐ │
│                              │   MITMCertManager        │ │
│                              │     (mitm.py)            │ │
│                              │ Decrypts HTTPS locally   │ │
│                              └────────────┬────────────┘ │
│                                           │              │
│                              ┌────────────▼────────────┐ │
│                              │    DomainFronter          │ │
│                              │  (domain_fronter.py)     │ │
│                              │  Serialises request to   │ │
│                              │  JSON, picks connection  │ │
│                              └────────────┬────────────┘ │
│                                           │              │
│                         ┌─────────────────▼────────────┐ │
│                         │   H2Transport (optional)      │ │
│                         │     (h2_transport.py)         │ │
│                         │  Multiplexes many requests    │ │
│                         │  over 1 TLS connection        │ │
│                         └─────────────────┬────────────┘ │
└───────────────────────────────────────────┼──────────────┘
                                            │ TLS to google_ip:443
                                            │ SNI = www.google.com
                                            │ Host = script.google.com
                                            ▼
                               ┌────────────────────────┐
                               │  Google Edge / CDN      │
                               └────────────┬───────────┘
                                            │ HTTPS to script.google.com
                                            ▼
                               ┌────────────────────────┐
                               │  Google Apps Script     │
                               │  (Code.gs)              │
                               │  UrlFetchApp.fetch()    │
                               └────────────┬───────────┘
                                            │ HTTP/HTTPS
                                            ▼
                               ┌────────────────────────┐
                               │  Target website         │
                               │  (example.com, etc.)   │
                               └────────────────────────┘
```

---

## What Gets Processed Where

| Stage | Component | Responsibility |
|-------|-----------|----------------|
| Accept client connection | `ProxyServer` | HTTP CONNECT + SOCKS5 |
| Decrypt HTTPS | `MITMCertManager` | Generate per-domain TLS certs on the fly |
| Route the request | `ProxyServer._handle_target_tunnel` | block / bypass / direct / relay |
| Serialize + send relay | `DomainFronter.relay()` | JSON payload, connection pool, batching |
| HTTP/2 transport | `H2Transport` | Multiplexed streams over one connection |
| Decode response body | `codec.decode()` | gzip / deflate / brotli / zstd |
| Google Apps Script | `Code.gs doPost()` | `UrlFetchApp` fetch, single + batch mode |
| CA management | `MITMCertManager` | Generate + cache RSA CA and leaf certs |
| CA installation | `cert_installer.install_ca()` | Windows / macOS / Linux / Firefox NSS |
| Find best Google IP | `google_ip_scanner.scan_sync()` | Parallel TLS probes, latency table |

---

## Key Features

- **No VPS required** — the relay runs on Google's own infrastructure for free.
- **HTTP and SOCKS5 listeners** — works with any browser or app that supports a proxy.
- **MITM TLS interception** — automatically generates a local CA and signs per-domain leaf
  certificates so HTTPS sites can be relayed transparently.
- **HTTP/2 multiplexing** — optionally uses a single persistent TLS connection with many concurrent
  streams instead of a pool of HTTP/1.1 sockets, dramatically increasing throughput.
- **Batch relay** — multiple concurrent requests are bundled into one Apps Script call using
  `UrlFetchApp.fetchAll`, reducing round-trip overhead.
- **Parallel range downloads** — large files are split into chunks that are downloaded in parallel
  and reassembled, similar to a download manager.
- **SNI rotation** — rotates through several `*.google.com` hostnames on successive TLS handshakes
  to avoid a static fingerprint.
- **Response cache** — frequently fetched static assets are cached in memory (LRU, 50 MB by
  default) to avoid redundant relay calls.
- **LAN sharing** — optionally listens on all interfaces so other devices on the network can use
  the proxy.
- **Cross-platform CA installer** — automatically installs the MITM CA certificate into the OS
  trust store (Windows / macOS / Linux) and Firefox's NSS database.
- **Google IP scanner** — probes 27 candidate Google frontend IPs in parallel and shows latency so
  you can pick the fastest one.
- **Multi-deployment load balancing** — distribute relay load across multiple Apps Script deployments.

---

## Requirements

| Requirement | Notes |
|-------------|-------|
| Python 3.10+ | Uses `match` syntax, `asyncio`, structural pattern matching |
| `cryptography` | MITM cert generation (effectively required for HTTPS relay) |
| `h2` | Optional — HTTP/2 multiplexing (significantly faster) |
| `certifi` | Optional — non-Windows TLS CA bundle |
| `brotli` | Optional — decompress `br` responses |
| `zstandard` | Optional — decompress `zstd` responses |
| Google account | For deploying `Code.gs` to Apps Script (free) |

---

## Quick Start

```bash
# Clone
git clone https://github.com/masterking32/MasterHttpRelayVPN.git
cd MasterHttpRelayVPN

# Install dependencies
pip install -r requirements.txt

# Deploy apps_script/Code.gs to Google Apps Script (see docs/apps_script.md)

# Interactive config wizard
python setup.py

# Run the proxy
python main.py
```

Then point your browser's HTTP proxy at `127.0.0.1:8085`.

---

## Disclaimer

MasterHttpRelayVPN is provided for educational, testing, and research purposes only. Use is subject
to Google's Terms of Service and all applicable laws. The authors accept no responsibility for
misuse or damages. See `LICENSE` for full terms.
