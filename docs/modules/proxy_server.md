# Module: `src/proxy_server.py`

**Role:** Core asyncio proxy server — accepts browser connections (HTTP CONNECT and SOCKS5),
routes them, optionally performs MITM TLS interception, and relays them through the Apps Script
relay via `DomainFronter`.

---

## Overview

```
Browser TCP connection
        │
ProxyServer._on_client()
        │
        ├── "CONNECT host:port …"  →  _handle_target_tunnel(host, port)
        │                                       │
        │                         ┌─────────────▼──────────────────────┐
        │                         │        Routing Decision             │
        │                         │  1. block_hosts → 403              │
        │                         │  2. bypass_hosts → direct TCP      │
        │                         │  3. IP literal → direct TCP        │
        │                         │  4. SNI-rewrite → Google SNI       │
        │                         │  5. Google → direct tunnel         │
        │                         │  6. HTTPS → MITM relay             │
        │                         │  7. HTTP → plain relay             │
        │                         └────────────────────────────────────┘
        │
        └── Plain HTTP request  →  relay via DomainFronter directly
```

---

## Classes

### `ResponseCache`

A time-bounded LRU memory cache for GET responses. Avoids repeated relay calls for the same
static resource.

**Eviction policy:**
- Entries expire after their TTL elapses.
- When the total stored size would exceed `max_mb`, the oldest entry is evicted.
- Individual entries larger than `max_mb / 4` are never stored.

**TTL assignment** (in `ProxyServer._relay_smart`):
- `CACHE_TTL_STATIC_LONG` (3600 s) — images, fonts.
- `CACHE_TTL_STATIC_MED` (1800 s) — CSS, JavaScript.
- Explicit `max-age` from response headers (capped at `CACHE_TTL_MAX = 86400 s`).
- 0 (not cached) — if `Cache-Control: no-store` or authentication headers are present.

---

### `ProxyServer`

The top-level proxy server object.

#### Constructor

```python
ProxyServer(config: dict)
```

Reads the following config keys:
- `listen_host`, `listen_port` — HTTP proxy bind address.
- `socks5_enabled`, `socks5_port`, `socks5_host` — SOCKS5 listener.
- `block_hosts`, `bypass_hosts` — routing rules.
- `direct_google_exclude`, `direct_google_allow` — Google routing.
- `youtube_via_relay` — YouTube routing.
- `hosts` — manual DNS overrides.
- All relay / timeout / chunked-download settings (forwarded to `DomainFronter`).

Raises `SystemExit` if `cryptography` is not installed.

#### `async start()`

Opens both server sockets and runs indefinitely. Creates `MITMCertManager` and `DomainFronter`
on first call.

#### `async stop()`

Closes servers and calls `DomainFronter.stop()`.

---

## Key Internal Methods

### `_on_client(reader, writer)`

Coroutine called for each new HTTP proxy connection. Reads the first request line; dispatches
to CONNECT handling or plain HTTP relay.

### `_on_socks_client(reader, writer)`

Coroutine called for each new SOCKS5 connection. Implements:
- SOCKS5 greeting (method negotiation — no auth).
- CONNECT command (DOMAIN, IPv4, IPv6).
- Responds with `0x00 success` then calls `_handle_target_tunnel`.

UDP ASSOCIATE is not supported; BIND is not supported.

### `_handle_target_tunnel(reader, writer, host, port, ...)`

The routing brain. Applies the decision tree in priority order:

| Step | Condition | Action |
|------|-----------|--------|
| 1 | `host` in `block_hosts` | Send 403, close |
| 2 | `host` in `bypass_hosts` | `_direct_tunnel` (plain TCP) |
| 3 | `host` is IPv4/IPv6 literal | Try direct TCP first; if port 80/443 and failed, try relay |
| 4 | Host suffix in `SNI_REWRITE_SUFFIXES` | `_sni_rewrite_tunnel` to `google_ip` |
| 5 | Google domain, not in exclude list | `_direct_tunnel` to `google_ip` (same IP, correct SNI) |
| 6 | port 443 | MITM + relay |
| 7 | port 80 | Plain HTTP relay |

### `_mitm_and_relay(reader, writer, host, port)`

1. Sends `200 Connection established` to the browser.
2. Wraps the socket in TLS using `MITMCertManager.get_server_context(host)`.
3. Reads the decrypted HTTP request headers and body from the browser.
4. Checks `ResponseCache`.
5. Calls `_relay_smart` (which may use parallel range downloads).
6. Stores the response in `ResponseCache` if appropriate.
7. Writes the response back to the browser.

### `_relay_smart(url, method, headers, body, host, port)`

Decides between:
- **Parallel range download** — for large files (`LARGE_FILE_EXTS`, `chunked_download_min_size`,
  and `Accept-Ranges: bytes` confirmed via HEAD probe).
- **Single relay** — `DomainFronter.relay()`.

### `_direct_tunnel(reader, writer, host, port, *, connect_host=None, sni=None)`

Establishes a raw TCP (or TLS for SNI-rewrite) tunnel between the browser and the target.
Copies data bidirectionally using `asyncio.gather` on two copy coroutines.

### `_sni_rewrite_tunnel(reader, writer, host, port)`

Opens a TLS connection to `google_ip:443` with `sni=front_domain` (instead of `host`) so the
DPI sees `www.google.com`. The browser's TLS stack handles the rest of the handshake inside the
tunnel.

---

## Routing Constants (from `constants.py`)

| Constant | Description |
|----------|-------------|
| `SNI_REWRITE_SUFFIXES` | YouTube, DoubleClick, Google Analytics, etc. |
| `GOOGLE_OWNED_SUFFIXES` | `.google.com`, `.googleapis.com`, `.gstatic.com`, etc. |
| `GOOGLE_DIRECT_EXACT_EXCLUDE` | Gmail, Drive, Meet, etc. — must relay |
| `GOOGLE_DIRECT_ALLOW_EXACT` | www.google.com, safebrowsing.google.com — may direct-tunnel |
| `TRACE_HOST_SUFFIXES` | Extra debug logging for ChatGPT, Cloudflare, etc. |

---

## Error Handling

- Malformed request lines → logged at DEBUG and connection closed.
- Transfer-Encoding (chunked) bodies → `501 Not Implemented` (relay doesn't stream chunked).
- Request body exceeding `MAX_REQUEST_BODY_BYTES` → truncated with a warning.
- Relay errors → `502 Bad Gateway` with the error message.
- CORS preflight (`OPTIONS`) → `204 No Content` with wildcard CORS headers (Apps Script
  doesn't support OPTIONS).
- `ConnectionResetError` / `BrokenPipeError` → silently discarded (normal browser close).
