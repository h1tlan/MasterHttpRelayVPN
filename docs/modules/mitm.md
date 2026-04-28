# Module: `src/mitm.py`

**Role:** MITM (Man-in-the-Middle) Certificate Authority manager. Generates and manages a local
CA certificate and per-domain leaf certificates, enabling the proxy to transparently intercept
and relay HTTPS traffic.

**Requires:** `pip install cryptography`

---

## Why MITM Is Needed

When a browser makes an HTTPS request, the proxy receives an HTTP CONNECT tunnel request. To read
the request URL and headers (required for the relay JSON payload), the proxy must terminate the
browser's TLS connection. Without a trusted certificate, the browser shows a security error.

The solution:
1. Generate a local CA certificate (`ca/ca.crt`).
2. The user installs this CA in their browser/OS trust store **once**.
3. For each HTTPS host the browser visits, the proxy generates and signs a leaf certificate
   on the fly.
4. The browser trusts the leaf certificate because it chains to the trusted local CA.

---

## Module-Level Constants

| Constant | Default Path | Description |
|----------|-------------|-------------|
| `CA_DIR` | `<project_root>/ca/` | Directory for CA files |
| `CA_KEY_FILE` | `<project_root>/ca/ca.key` | CA RSA private key (PEM) |
| `CA_CERT_FILE` | `<project_root>/ca/ca.crt` | CA certificate (PEM) |

These paths are computed relative to the project root (one level above `src/`), not the current
working directory.

---

## Class: `MITMCertManager`

### `MITMCertManager()`

Initialization:
1. Create a temporary directory for per-domain cert/key files
   (`tempfile.mkdtemp(prefix="domainfront_certs_")`).
2. Call `_ensure_ca()`.

### `_ensure_ca()`

- If `ca/ca.key` and `ca/ca.crt` both exist → load them with `cryptography`.
- Otherwise → call `_create_ca()`.

### `_create_ca()`

Generates a fresh CA:

```
RSA 2048-bit key
│
└── Self-signed certificate
    ├── CN: MasterHttpRelayVPN
    ├── O:  MasterHttpRelayVPN
    ├── valid for 3650 days (10 years)
    ├── BasicConstraints: CA=True, pathLen=0
    └── KeyUsage: digitalSignature, keyCertSign, cRLSign
```

Saves:
- `ca/ca.key` (PEM, `0o600` permissions on POSIX)
- `ca/ca.crt` (PEM, world-readable)

Logs a warning instructing the user to install the CA.

---

### `get_server_context(domain: str) → ssl.SSLContext`

Return a cached `ssl.SSLContext` ready to accept TLS connections from the browser for `domain`.

On first call for a given domain:
1. `_generate_domain_cert(domain)` → `(key_pem, cert_pem)`.
2. Write `{safe_domain}.crt` (leaf cert + CA chain) and `{safe_domain}.key` to the temp dir.
3. Create `ssl.SSLContext(PROTOCOL_TLS_SERVER)`.
4. Set ALPN to `["http/1.1"]`.
5. Load the cert chain.
6. Cache the context under the domain name.

On subsequent calls → return cached context immediately.

---

### `_generate_domain_cert(domain: str) → tuple[bytes, bytes]`

Generate a leaf certificate for `domain`:

```
RSA 2048-bit key
│
└── Signed by local CA
    ├── CN: domain (max 64 chars)
    ├── SAN: DNS:domain  (or IPAddress for IP literals)
    ├── valid for 365 days
    └── SHA-256 signature
```

Returns `(key_pem, cert_pem)` as raw PEM bytes.

---

## Helper Function

### `_safe_domain_filename(domain: str) → str`

Sanitises a domain for use in a file path. Replaces characters that are forbidden in Windows
file names (`:`, `?`, `*`, etc.) and non-ASCII with `_`. Truncates to 120 characters.

Example: `[::1]` → `___1_` (safe for all platforms).

---

## Certificate Properties

### CA Certificate

| Property | Value |
|----------|-------|
| Algorithm | RSA 2048-bit |
| Validity | 10 years |
| Self-signed | Yes |
| CA constraint | `BasicConstraints: CA=True, pathLen=0` |
| Key usage | `digitalSignature, keyCertSign, cRLSign` |
| Signature | SHA-256 |

### Leaf Certificates

| Property | Value |
|----------|-------|
| Algorithm | RSA 2048-bit |
| Validity | 1 year |
| Signed by | Local CA |
| SAN | DNS name or IP address |
| ALPN (SSL context) | `http/1.1` |

---

## Security Notes

- The CA private key is restricted to `0o600` (read/write for owner only) on POSIX systems.
- The `_ctx_cache` keeps SSL contexts in memory for the lifetime of the process. Memory usage
  scales linearly with the number of distinct domains visited.
- Leaf certificates are written to a `tempfile.mkdtemp()` directory. On most systems, temp
  directories are cleaned up on reboot.
- Installing the CA in the system trust store gives the proxy the ability to intercept
  **all** HTTPS from any browser on the machine. See [security.md](../security.md) for details.
