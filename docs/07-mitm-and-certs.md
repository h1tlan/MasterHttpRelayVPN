# 7. MITM and certificates

This document covers everything related to the local Certificate
Authority (CA): why it exists, how it's created, where it lives, and
how it's installed in OS / browser trust stores.

## 7.1 Why MITM is necessary

When a browser asks an HTTP proxy to `CONNECT example.com:443`, the
expected behaviour is a raw TCP tunnel: the proxy opens a socket to
`example.com:443` and copies bytes between the two ends.

We can't do that. Our entire reason for existing is that the network
won't let us reach `example.com` directly — that's why we relay
through Apps Script. So we have to:

1. Tell the browser the tunnel is open ("HTTP/1.1 200 Connection
   Established\r\n\r\n").
2. Speak TLS to the browser **as if we were `example.com`**.
3. Decrypt the request, send it to Apps Script, get the response,
   and write it back over the same TLS.

Step 2 requires presenting a certificate the browser trusts for
`example.com`. We can't get a real cert (we don't own
`example.com`), so we mint one ourselves with a private CA and
install **that CA** into the browser's trust store. Once the CA is
trusted, every leaf cert it signs is trusted too.

This pattern is exactly what mitmproxy, Burp Suite, Charles, and
corporate TLS-inspection gateways do.

## 7.2 The CA

Generated on first run by [`src/mitm.py`](../src/mitm.py)
(`MITMCertManager._create_ca`).

| Property | Value |
|----------|-------|
| Path | `<project>/ca/ca.crt` and `<project>/ca/ca.key` |
| Subject | `CN=MasterHttpRelayVPN, O=MasterHttpRelayVPN` |
| Algorithm | RSA-2048, SHA-256 |
| Validity | 10 years from generation |
| Constraints | `BasicConstraints CA:TRUE, pathlen:0` (can sign one level of leaves but not other CAs) |
| Key Usage | `digital_signature, key_cert_sign, crl_sign` |
| Permissions | `0o600` on POSIX (owner-only) |

**Important:** the private key (`ca.key`) is sensitive. Anyone with
it can mint certificates that your browser trusts for any
hostname. The CA dir is in `.gitignore` and the README repeatedly
warns against sharing it.

If you want to start fresh, delete the `ca/` folder. The next
launch generates a new CA and prompts to re-install it.

## 7.3 Per-domain leaf certificates

Generated lazily by `MITMCertManager.get_server_context(domain)`
(`src/mitm.py`).

| Property | Value |
|----------|-------|
| CN | The exact domain (truncated to 64 bytes for the spec) |
| SAN | A single `DNSName` (or `IPAddress` for IP literals) |
| Algorithm | RSA-2048, SHA-256 |
| Validity | 1 year |
| Storage | `tempfile.mkdtemp(prefix="domainfront_certs_")` (per-process, auto-cleaned by the OS) |
| Cache | `_ctx_cache: dict[domain, ssl.SSLContext]` (in memory) |

The first request to a new hostname pays the RSA keygen cost
(~150 ms on a desktop). Every subsequent request hits the cache.

The leaf cert chain written to disk is `<leaf>\n<ca>` so the
browser receives the full chain in the TLS handshake without needing
to fetch intermediates.

## 7.4 The `start_tls` upgrade

After we tell the client `200 Connection Established`, we have a
plaintext TCP connection. To turn it into a TLS server we use
`asyncio.AbstractEventLoop.start_tls(...)` with the per-domain
context built above:

```python
ssl_ctx = self.mitm.get_server_context(host)
new_transport = await loop.start_tls(
    transport, protocol, ssl_ctx, server_side=True,
)
writer._transport = new_transport
```

The same trick is used in `_do_sni_rewrite_tunnel` to MITM the
client side.

ALPN is set to `["http/1.1"]` only — we don't accept HTTP/2 from
the browser because we'd then have to re-implement HTTP/2 on the
proxy server side, which is a lot of code. Browsers fall back to
H1 when the server's ALPN doesn't list H2, and we transparently
use H2 *outbound* to Apps Script.

## 7.5 Auto-install on startup

`main.py` calls `is_ca_trusted(ca_crt)` early. If the CA is not
already trusted in the OS trust store, it tries `install_ca(ca_crt)`
and logs a warning if it fails (e.g. because admin rights are
needed).

You can skip the check with `--no-cert-check`.

You can run the install manually, possibly elevated, with:

```bash
python main.py --install-cert
```

## 7.6 What `install_ca` does on each platform

Implemented in [`src/cert_installer.py`](../src/cert_installer.py).

### Windows

Tries three strategies in order, stopping on the first success:

1. `certutil -addstore -user Root <crt>` — current-user store, no
   admin needed.
2. `certutil -addstore Root <crt>` — system store, requires
   admin.
3. PowerShell:
   `Import-Certificate -FilePath <crt> -CertStoreLocation Cert:\CurrentUser\Root`.

`is_ca_trusted` runs `certutil -verifystore -user Root` and
greps for the CA name.

### macOS

Runs:

```bash
security add-trusted-cert -d -r trustRoot \
    -k ~/Library/Keychains/login.keychain-db <crt>
```

This adds the CA to the user's login keychain with "Always Trust"
for SSL/X.509. Doesn't require admin (writes only to the user
keychain). Trust check uses `security verify-cert`.

### Linux

Auto-detects the trust-store flavor:

| Flavor | Command | Anchor dir |
|--------|---------|-----------|
| Debian / Ubuntu | `update-ca-certificates` | `/usr/local/share/ca-certificates/` |
| RHEL / Fedora / CentOS | `update-ca-trust` | `/etc/pki/ca-trust/source/anchors/` |
| Arch Linux | `trust anchor` (or fallback to update-ca-trust) | varies |

The function copies the cert into the right anchor directory and
runs the appropriate refresh command. All require `sudo` if not run
as root.

### Firefox / NSS

Firefox does *not* use the OS trust store. If `certutil` (the
NSS one, not Microsoft's) is on PATH and a Firefox profile is
discoverable, the installer runs:

```bash
certutil -A -n MasterHttpRelayVPN -t "C,," -i <crt> \
    -d sql:<firefox-profile-dir>
```

If `certutil` is not installed, the installer logs the manual
steps from the project README so the user can do it via Firefox
GUI.

## 7.7 What if the install fails?

The user can always do it by hand:

- **Windows:** double-click `ca/ca.crt`, click *Install Certificate*,
  choose *Current User*, *Place all certificates in the following
  store* → *Trusted Root Certification Authorities*.
- **macOS:** double-click `ca/ca.crt`, then in Keychain Access set
  the cert's *Trust → When using this certificate* to *Always
  Trust*.
- **Linux:** copy `ca.crt` to the system anchor directory and run
  the trust-update command.
- **Firefox:** Settings → Privacy & Security → Certificates → View
  Certificates → Authorities → Import → tick "Trust this CA to
  identify websites".

Then **fully close the browser** before reopening — Chrome/Edge
cache certificate decisions in memory.

## 7.8 Threat model

Trusting `MasterHttpRelayVPN`'s CA means: as long as the proxy is
running and your `ca/ca.key` private key is safe, the proxy can
mint certificates for any hostname. The risks are:

- **Local malware reading `ca/ca.key`**. Permissions are 600 on
  POSIX, but anything running as your user can still read the key.
  Treat the project folder like any other private key store.
- **Sharing your project folder.** Don't. The README and these
  docs both call this out.
- **Stale certificate after deletion.** If you delete `ca/` and
  regenerate a new CA, browsers will keep trusting the *old* CA
  until you remove it from the trust store. Re-running
  `--install-cert` adds the new CA but doesn't remove the old one.
  For paranoia, manually delete the old "MasterHttpRelayVPN"
  entry from the OS / Firefox trust store before re-installing.
