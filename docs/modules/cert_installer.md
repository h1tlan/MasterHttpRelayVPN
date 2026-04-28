# Module: `src/cert_installer.py`

**Role:** Cross-platform trusted CA certificate installer and trust verifier. Installs the MITM
CA certificate (`ca/ca.crt`) into the operating system's trust store and optionally into Firefox's
NSS certificate database.

**Supports:** Windows, macOS, Linux (Debian/Ubuntu, RHEL/Fedora/CentOS, Arch Linux), Firefox on
all platforms.

---

## Public API

### `is_ca_trusted(cert_path: str) → bool`

Return `True` if the certificate at `cert_path` appears to be installed and trusted by the OS.

| Platform | Check method |
|----------|-------------|
| Windows | `certutil -user -store Root` + SHA-1 thumbprint comparison |
| macOS | `security find-certificate -a -c MasterHttpRelayVPN` |
| Linux | Check anchor directories; fall back to scanning CA bundle files by SHA-1 |

Returns `False` on any error (command not found, cert not present, etc.).

---

### `install_ca(cert_path: str, cert_name: str = "MasterHttpRelayVPN") → bool`

Install `cert_path` as a trusted root CA in the system store.

Returns `True` if the system-store installation succeeded. Firefox installation is always
attempted (best-effort) but does not affect the return value.

If `cert_path` does not exist, logs an error and returns `False`.

---

## Platform-Specific Behaviour

### Windows

**Install (`_install_windows`)**:
1. `certutil -addstore -user Root <cert>` — per-user store (no elevation required).
2. If that fails: `certutil -addstore Root <cert>` — system store (requires admin).
3. If that also fails: `powershell -Command "Import-Certificate ..."` — PowerShell fallback.

**Trust check (`_is_trusted_windows`)**:
- Computes SHA-1 thumbprint of the PEM cert using `cryptography`.
- Runs `certutil -user -store Root` and checks if the thumbprint appears in the output.

---

### macOS

**Install (`_install_macos`)**:
1. `security add-trusted-cert -d -r trustRoot -k ~/Library/Keychains/login.keychain-db` —
   per-user login keychain.
2. If that fails: `sudo security add-trusted-cert -k /Library/Keychains/System.keychain`.

**Trust check (`_is_trusted_macos`)**:
- `security find-certificate -a -c MasterHttpRelayVPN` — returns non-empty on success.

---

### Linux

**Distro detection (`_detect_linux_distro`)**:
Checks the presence of distro-specific files:
- `/etc/debian_version` or `/etc/ubuntu` → `"debian"`
- `/etc/redhat-release` or `/etc/fedora-release` → `"rhel"`
- `/etc/arch-release` → `"arch"`
- Falls back to parsing `/etc/os-release`.

**Install (`_install_linux`)**:

| Distro | Anchor directory | Update command |
|--------|-----------------|----------------|
| Debian/Ubuntu | `/usr/local/share/ca-certificates/` | `update-ca-certificates` |
| RHEL/Fedora/CentOS | `/etc/pki/ca-trust/source/anchors/` | `update-ca-trust extract` |
| Arch | `/etc/ca-certificates/trust-source/anchors/` | `trust extract-compat` |

Each install attempt is tried without `sudo` first; if it fails with a permission error,
retried with `sudo`.

**Trust check (`_is_trusted_linux`)**:
1. Check if `{cert_name}.crt` exists in any of the anchor directories.
2. Fall back to scanning common CA bundle files:
   - `/etc/ssl/certs/ca-certificates.crt` (Debian)
   - `/etc/pki/tls/certs/ca-bundle.crt` (RHEL)
   - `/etc/ssl/ca-bundle.pem` (OpenSUSE)
   - `/etc/ca-certificates/ca-certificates.crt`
   
   Each PEM cert in the bundle is parsed and compared by SHA-1 fingerprint.

---

### Firefox NSS (`_install_firefox`)

Attempted on all platforms after the OS-level install.

1. Checks that the NSS `certutil` command is available.
2. Discovers Firefox profile directories:
   - Windows: `%APPDATA%\Mozilla\Firefox\Profiles\*`
   - macOS: `~/Library/Application Support/Firefox/Profiles/*`
   - Linux: `~/.mozilla/firefox/*.default*` and `~/.mozilla/firefox/*.release*`
3. For each profile: removes any existing entry with the same name, then installs with
   `certutil -A -n MasterHttpRelayVPN -t CT,,`.
4. Chooses between `sql:` (cert9.db) and `dbm:` (cert8.db) NSS format automatically.

---

## Helper Functions

### `_run(cmd, *, check=True, capture=True) → CompletedProcess`

Wrapper around `subprocess.run` with stdout/stderr capture.

### `_has_cmd(name) → bool`

Return `True` if `name` is found on `PATH` (using `shutil.which`).

### `_cert_thumbprint(cert_path) → str`

Compute the SHA-1 thumbprint of a PEM certificate as uppercase hex (no colons).
Used for Windows trust-store matching.

---

## Integration With `main.py`

On startup (unless `--no-cert-check` is passed):
```python
if not is_ca_trusted(CA_CERT_FILE):
    ok = install_ca(CA_CERT_FILE)
```

The `--install-cert` CLI flag calls `install_ca` and exits:
```bash
python main.py --install-cert
```

---

## Constant

```python
CERT_NAME = "MasterHttpRelayVPN"
```

Used as the certificate name in all trust store operations (Windows, Firefox). The Linux
installer derives the anchor filename from this: `MasterHttpRelayVPN.crt`.
