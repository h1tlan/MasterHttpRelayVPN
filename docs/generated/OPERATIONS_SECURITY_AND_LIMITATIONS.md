# Operations, Security, and Limitations

This document covers practical operation, certificate trust behavior, privacy/security boundaries, and known technical limits derived from the codebase.

---

## 1. Operational workflow (end-to-end)

### 1.1 Typical first-time setup flow

1. Clone repository.
2. Launch via:
   - Linux/macOS: `./start.sh`
   - Windows: `start.bat`
3. Launcher behavior:
   - Creates `.venv` if missing.
   - Installs dependencies from `requirements.txt`.
   - Falls back to Runflare mirror if PyPI fails.
   - Runs `setup.py` when `config.json` is missing.
4. `setup.py` asks for:
   - `auth_key` (shared secret)
   - one or more Apps Script deployment IDs
   - LAN/host/port/SOCKS preferences
5. Run `main.py`.
6. Configure browser proxy to local HTTP endpoint (and optional SOCKS5 endpoint).
7. Trust generated local CA (`ca/ca.crt`) so HTTPS MITM works without browser TLS errors.

---

## 2. Runtime operation details

### 2.1 Startup checks

On `main.py` startup:

- Loads config from `config.json` (or custom path).
- Applies env/CLI overrides.
- Rejects placeholder/empty `auth_key`.
- Forces `mode=apps_script`.
- Verifies `script_id`/`script_ids` exists.
- Creates CA if missing (`mitm.py` side effect).
- Optionally auto-checks and auto-installs CA trust.
- Starts HTTP listener and optional SOCKS5 listener.

### 2.2 Special operational modes

- `--scan`: runs Google IP probe and exits.
- `--install-cert`: only installs CA and exits.
- `--no-cert-check`: suppresses trust-state auto-check/install at startup.

### 2.3 Runtime maintenance behavior

`DomainFronter` background tasks:

- Pool warm-up and maintenance.
- Optional H2 connect/prewarm and keepalive.
- H1 keepalive fallback when H2 unavailable.
- Optional periodic per-host stats logger (meaningful at DEBUG levels).

---

## 3. Certificate and trust model

### 3.1 Local CA generation

`src/mitm.py`:

- CA material:
  - `ca/ca.key`
  - `ca/ca.crt`
- Generated once if not present.
- CA validity: ~10 years.
- Leaf cert validity: ~1 year.
- Per-domain leaf certs are created as needed and cached.

### 3.2 Why trust is required

For HTTPS relaying in `apps_script` mode, the local proxy terminates TLS from browser clients. Browsers must trust this local CA to avoid certificate warnings/blocks.

### 3.3 Trust installation behavior

`src/cert_installer.py` supports:

- Windows:
  - `certutil` user Root store first.
  - fallback to system Root.
  - PowerShell fallback.
- macOS:
  - login keychain first.
  - fallback system keychain via sudo.
- Linux:
  - distro detection and update tooling (`update-ca-certificates`, `update-ca-trust`, `trust extract-compat`) with sudo fallback.
- Firefox:
  - best-effort NSS profile installation using `certutil`.

### 3.4 Trust check behavior

`is_ca_trusted()` performs platform-specific trust checks (fingerprint-based where applicable).

---

## 4. Security and privacy boundaries

### 4.1 What this proxy can see

Because HTTPS is MITM-terminated locally for relay mode, the local process can observe plaintext:

- URLs
- headers (including cookies/auth headers when present)
- request/response bodies

This is required by the architecture (it needs plaintext HTTP to package for Apps Script relay).

### 4.2 Secret material

Sensitive items:

- `auth_key` in `config.json`
- `AUTH_KEY` in `apps_script/Code.gs`
- local CA private key (`ca/ca.key`)

Operational guidance:

- Never commit/share `config.json`.
- Never share `ca/`.
- Rotate key + redeploy script if leakage is suspected.

### 4.3 Header privacy controls

Relay payload builder strips potentially sensitive forwarding headers before upstream fetch:

- `x-forwarded-for`, `x-real-ip`, `forwarded`, `via`, etc.
- proxy auth/connection headers.

This reduces accidental leakage of client topology/IP metadata to destination origins.

### 4.4 SSL verification toggles

- `verify_ssl: true` (recommended): validates front-side TLS certs.
- `verify_ssl: false`: disables hostname/verification on front-side connections, increasing interception risk on the transport path.

---

## 5. Network exposure and LAN sharing

### 5.1 Default listening behavior

Default host is local-only (`127.0.0.1`) unless LAN sharing is enabled and host remains localhost, in which case `main.py` changes it to `0.0.0.0`.

### 5.2 LAN risk profile

When bound to all interfaces:

- any reachable LAN client can potentially use the proxy port(s),
- trust boundary expands from one machine to the local network,
- firewall and local network segmentation matter more.

---

## 6. Reliability and resilience mechanisms

### 6.1 Multi-layer retries/fallbacks

- H2 attempts with reconnect logic.
- fallback to H1 pool when H2 fails.
- script ID fan-out race when configured and healthy.
- script ID blacklist for temporary unhealthy deployments.
- range chunk retries for parallel downloads.

### 6.2 Failure containment

- request size caps.
- header caps.
- per-host temporary disablement for streaming download path after failures.
- direct-tunnel temporary disablement for repeatedly failing targets.

---

## 7. Known technical limitations

From implementation:

- Non-identity `Transfer-Encoding` request bodies are rejected (`501`).
- Request body cap defaults to 100 MB.
- Response body cap defaults to 200 MB (configurable).
- Non-HTTP protocols cannot be relayed through Apps Script payload semantics.
- Apps Script relay only accepts HTTP/HTTPS URLs.
- Quota and execution constraints of Apps Script apply.
- No built-in authentication for proxy clients (open proxy risk if exposed to untrusted networks).

---

## 8. Troubleshooting-oriented signals in logs

Log components:

- `Main`, `Proxy`, `Fronter`, `H2`, `MITM`, `Cert`, `Scanner`, `LAN`

Useful diagnostics:

- direct tunnel fallback messages indicate policy/path changes
- H2 disable/reconnect messages indicate transport instability
- batch disable cooldown messages indicate fetchAll/batch failures
- quota/rate-limit hints in response summary assist Apps Script quota diagnosis

---

## 9. Testing and quality posture

Repository currently has:

- no formal test suite,
- no CI test workflow in the scanned tree.

Implication:

- reliability relies on runtime behavior and manual verification,
- changes to parsing/routing/streaming logic have higher regression risk without automated tests.

---

## 10. Suggested hardening and maintenance practices

1. Keep `verify_ssl=true` unless absolutely necessary.
2. Keep listen host local unless LAN usage is intentional.
3. Protect and periodically rotate `auth_key`.
4. Do not share CA private key; regenerate CA if compromise suspected.
5. Use multiple script deployments (`script_ids`) for resilience.
6. Monitor logs for quota/rate-limit and blacklist patterns.
7. Add regression tests around:
   - CONNECT routing matrix
   - relay JSON parsing/edge cases
   - range download assembly
   - CORS preflight/injection behavior

