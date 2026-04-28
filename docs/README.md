# MasterHttpRelayVPN — Documentation

This directory contains comprehensive technical documentation for the MasterHttpRelayVPN project
(also called **DomainFront Tunnel**), version 1.1.0.

---

## Table of Contents

### Getting Started

| Document | Description |
|----------|-------------|
| [overview.md](overview.md) | What the project does, high-level architecture, key features |
| [setup_guide.md](setup_guide.md) | Step-by-step installation and configuration guide |

### Configuration & Operation

| Document | Description |
|----------|-------------|
| [configuration.md](configuration.md) | Full `config.json` reference, CLI flags, env var overrides |
| [apps_script.md](apps_script.md) | Google Apps Script relay — deployment, quota, auth, schema |
| [security.md](security.md) | Security model, CA risks, auth key management, threat model |

### Developer Reference

| Document | Description |
|----------|-------------|
| [architecture.md](architecture.md) | Internals: concurrency model, data flows, component design |
| [api_reference.md](api_reference.md) | Full API reference for all public classes and functions |

### Module Documentation

| Module | Document |
|--------|----------|
| `src/proxy_server.py` | [modules/proxy_server.md](modules/proxy_server.md) |
| `src/domain_fronter.py` | [modules/domain_fronter.md](modules/domain_fronter.md) |
| `src/h2_transport.py` | [modules/h2_transport.md](modules/h2_transport.md) |
| `src/mitm.py` | [modules/mitm.md](modules/mitm.md) |
| `src/cert_installer.py` | [modules/cert_installer.md](modules/cert_installer.md) |
| `src/codec.py` | [modules/codec.md](modules/codec.md) |
| `src/google_ip_scanner.py` | [modules/google_ip_scanner.md](modules/google_ip_scanner.md) |
| `src/constants.py` | [modules/constants.md](modules/constants.md) |
| `src/logging_utils.py` | [modules/logging_utils.md](modules/logging_utils.md) |
| `src/lan_utils.py` | [modules/lan_utils.md](modules/lan_utils.md) |

---

## Quick Navigation

**I want to set up the proxy from scratch** → [setup_guide.md](setup_guide.md)

**I want to understand how the system works** → [architecture.md](architecture.md)

**I want to configure advanced options** → [configuration.md](configuration.md)

**I want to deploy or troubleshoot the Apps Script relay** → [apps_script.md](apps_script.md)

**I have security questions** → [security.md](security.md)

**I want to extend or embed the proxy code** → [api_reference.md](api_reference.md)

---

## Project Summary

MasterHttpRelayVPN routes internet traffic through a **Google Apps Script web app** deployed to
your free Google account. The outbound TLS connection uses `www.google.com` as the SNI hostname,
making the traffic appear to be normal Google HTTPS to any network-level DPI system. The real
destination URL is carried inside the encrypted tunnel and processed by `UrlFetchApp` on Google's
infrastructure.

```
Browser  →  Local Proxy  →  Google Edge (SNI: www.google.com)  →  Apps Script  →  Internet
         ←                ←  (encrypted, appears as Google HTTPS)              ←
```

Key technologies:
- **Python asyncio** — single-threaded non-blocking I/O for all network operations
- **cryptography** — MITM CA and leaf certificate generation
- **h2** — HTTP/2 multiplexing for significantly better throughput
- **Google Apps Script `UrlFetchApp`** — server-side URL fetching within Google's data center

See [overview.md](overview.md) for the complete picture.
