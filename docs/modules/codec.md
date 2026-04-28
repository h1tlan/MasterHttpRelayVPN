# Module: `src/codec.py`

**Role:** Content-Encoding decoder. Decompresses HTTP response bodies received from the Apps
Script relay before passing them back to the browser.

---

## Background

When `UrlFetchApp` fetches a URL on the Apps Script side, it may receive a compressed response
(servers typically prefer sending compressed data). The compressed bytes are base64-encoded and
returned inside the relay JSON. The Python proxy must decompress them before forwarding to the
browser.

This module handles all common HTTP compression formats:

| Encoding | Standard | Library |
|----------|---------|---------|
| `gzip` | RFC 1952 | Python stdlib `gzip` |
| `deflate` | RFC 1951/1950 | Python stdlib `zlib` |
| `br` | Brotli | `brotli` package (optional) |
| `zstd` | Zstandard | `zstandard` package (optional) |

---

## Functions

### `supported_encodings() → str`

Return a string suitable for the `Accept-Encoding` request header. Only includes encodings
that are actually decodable with the installed packages.

| Packages installed | Return value |
|--------------------|-------------|
| None (base) | `"gzip, deflate"` |
| `brotli` only | `"gzip, deflate, br"` |
| `zstandard` only | `"gzip, deflate, zstd"` |
| Both | `"gzip, deflate, br, zstd"` |

Used by `DomainFronter` to populate the `Accept-Encoding` header on relay requests, so servers
only compress with formats the proxy can decompress.

---

### `decode(body: bytes, encoding: str) → bytes`

Decompress `body` according to `encoding` (the value of the `Content-Encoding` response header).

**Behaviour by encoding value:**

| Value | Action |
|-------|--------|
| `""` or `"identity"` | Return `body` unchanged |
| `"gzip"` | `gzip.decompress(body)` |
| `"deflate"` | `zlib.decompress(body)` with automatic retry as raw deflate on failure |
| `"br"` | `brotli.decompress(body)` — pass through if `brotli` not installed |
| `"zstd"` | `_ZSTD_DCTX.decompress(body)` — pass through if `zstandard` not installed |
| `"a, b"` (multi) | Applied in reverse order: first `b`, then `a` |
| Unknown value | Return `body` unchanged (logged at DEBUG) |

On any decompression failure, returns the original (compressed) bytes and logs a `DEBUG` message.
**Never raises.**

**Multi-encoding example:**
```
Content-Encoding: gzip, br

decode(body, "gzip, br")
  → decode(body, "br")  first (inner)
  → decode(result, "gzip")  then (outer)
```

---

### `has_brotli() → bool`

Return `True` if the `brotli` package is importable.

---

### `has_zstd() → bool`

Return `True` if the `zstandard` package is importable.

---

## Module-Level State

| Variable | Description |
|----------|-------------|
| `_HAS_BR` | `True` if `brotli` imported successfully |
| `_HAS_ZSTD` | `True` if `zstandard` imported successfully |
| `_ZSTD_DCTX` | Shared `ZstdDecompressor()` instance (or `None`) |

---

## Installation

```bash
# For Brotli support:
pip install brotli>=1.1.0

# For Zstandard support:
pip install zstandard>=0.22.0

# Both:
pip install -r requirements.txt
```

Without these packages, the proxy still works but may pass compressed bodies through unchanged
for sites that serve `br` or `zstd` exclusively. Most servers will fall back to `gzip` when the
`Accept-Encoding` header doesn't include `br`/`zstd`, so the impact is usually minimal.

---

## Deflate Quirk

The `deflate` encoding is ambiguous in HTTP: some servers send proper zlib-wrapped data (RFC
1950) while others send raw DEFLATE data (RFC 1951). `codec.decode` tries the zlib wrapper
first and silently retries with raw deflate if the wrapper parse fails:

```python
try:
    return zlib.decompress(body)          # zlib wrapper (RFC 1950)
except zlib.error:
    return zlib.decompress(body, -zlib.MAX_WBITS)  # raw deflate (RFC 1951)
```
