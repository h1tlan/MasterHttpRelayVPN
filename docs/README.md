# MasterHttpRelayVPN — Comprehensive Documentation

This folder contains a deep, engineering-oriented walkthrough of how
**MasterHttpRelayVPN** (a.k.a. *DomainFront Tunnel*) is built and how every
piece fits together. It is intended for:

- developers reading the codebase for the first time,
- contributors who want to add features or fix bugs,
- power users who want to understand exactly what the proxy is doing on
  their network and why.

For end-user setup instructions, see the project's top-level
[`../README.md`](../README.md) and [`../README_FA.md`](../README_FA.md).

---

## Table of contents

| # | Document | What's inside |
|---|----------|---------------|
| 1 | [`01-overview.md`](01-overview.md) | What this project is, the problem it solves, and the high-level idea (domain fronting via Google Apps Script). |
| 2 | [`02-architecture.md`](02-architecture.md) | Component map: `main.py`, the `ProxyServer`, `DomainFronter`, `H2Transport`, MITM, and `Code.gs`. How they cooperate at runtime. |
| 3 | [`03-traffic-flow.md`](03-traffic-flow.md) | Step-by-step walkthrough of a single request — from the browser's `CONNECT` to the bytes coming back. Covers all four routing modes (direct tunnel, SNI-rewrite, MITM+relay, plain HTTP+relay). |
| 4 | [`04-apps-script-protocol.md`](04-apps-script-protocol.md) | Wire format between the local proxy and the Apps Script relay: single requests, batch (`fetchAll`) requests, header rules, base64 body framing, error codes. |
| 5 | [`05-modules.md`](05-modules.md) | Per-file reference for everything in `src/`: public API, internal helpers, key data structures, and the trade-offs each module makes. |
| 6 | [`06-configuration.md`](06-configuration.md) | Every configuration knob in `config.json`, every CLI flag of `main.py`, and every environment variable. Includes recommended profiles. |
| 7 | [`07-mitm-and-certs.md`](07-mitm-and-certs.md) | How HTTPS interception works, how the local CA is generated, and how `cert_installer.py` handles Windows / macOS / Linux / Firefox trust stores. |
| 8 | [`08-performance.md`](08-performance.md) | Why the proxy is fast: HTTP/2 multiplexing, connection pool warming, request coalescing, batched relay (`fetchAll`), parallel range downloads, response cache, fan-out racing. |
| 9 | [`09-security-and-privacy.md`](09-security-and-privacy.md) | Threat model, what is and isn't hidden from the network, what Google can see, secret management, and operational hygiene. |
| 10 | [`10-troubleshooting.md`](10-troubleshooting.md) | Symptoms → causes → fixes for the common failure modes (cert errors, 502, quota exceeded, "video unavailable", Telegram via SOCKS5, etc.). |
| 11 | [`11-development.md`](11-development.md) | How to run from source, lay out a local dev loop, run the IP scanner, and contribute changes. Coding conventions and where to add things. |
| 12 | [`12-glossary.md`](12-glossary.md) | Domain fronting, SNI, MITM, ALPN, HPACK, deployment ID, fetchAll, and all the other terms used throughout the docs. |

---

## How to read this

If you only have time for one document, read [`01-overview.md`](01-overview.md)
followed by [`03-traffic-flow.md`](03-traffic-flow.md) — together they answer
"what is this thing and what happens when I hit a URL?".

If you're trying to fix or extend a specific area of the code, jump to the
relevant section in [`05-modules.md`](05-modules.md) — every module entry
links back to the files and line ranges it documents.

If you're operating an instance and something's wrong, start at
[`10-troubleshooting.md`](10-troubleshooting.md).

---

## Document conventions

- File and module names are written in `monospace`.
- Where a doc references the source, it points at the file in `src/` (or at
  `apps_script/Code.gs` for the relay) so you can open both side by side.
- Line numbers in cross-references are accurate at the time of writing but
  may drift as the code evolves; treat them as anchors, not contracts.
- Diagrams use plain ASCII so they render correctly in any terminal,
  GitHub, and offline.

---

## Versioning

These docs target **MasterHttpRelayVPN v1.1.0** (see
[`src/constants.py`](../src/constants.py) `__version__`). Behaviour described
here matches that release.
