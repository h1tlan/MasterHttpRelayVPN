# Operations Guide

This guide explains how to install, run, operate, and troubleshoot
MasterHttpRelayVPN from the perspective of a user or maintainer.

## Normal setup sequence

1. Install Python 3.10 or newer.
2. Clone the repository.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Deploy `apps_script/Code.gs` as a Google Apps Script web app.
5. Set the same secret in:
   - `AUTH_KEY` inside `apps_script/Code.gs`
   - `auth_key` inside local `config.json`
6. Put the Apps Script deployment ID in `script_id` or `script_ids`.
7. Start the proxy:

   ```bash
   python3 main.py
   ```

8. Configure the browser or application to use the local HTTP proxy, usually
   `127.0.0.1:8085`.
9. Trust the generated CA certificate if HTTPS interception is required.

The launcher scripts (`start.sh` and `start.bat`) automate virtual environment
creation, dependency installation, setup wizard execution, and startup.

## Apps Script deployment

The Apps Script file is the remote relay component. It must be deployed as a web
app:

1. Open Google Apps Script.
2. Create a new project.
3. Replace the default script with `apps_script/Code.gs`.
4. Change `AUTH_KEY` to a strong secret.
5. Deploy as:
   - Type: Web app
   - Execute as: Me
   - Access: Anyone
6. Copy the deployment ID.

Important operational detail: editing Apps Script code does not automatically
update the active web app deployment. If `Code.gs` changes, create a new
deployment and update local config if the deployment ID changes.

## Startup behavior

`main.py` performs these steps:

1. Parses command-line arguments.
2. Loads `config.json` or the path passed with `--config`.
3. Applies environment variable and CLI overrides.
4. Validates required values.
5. Forces `mode` to `apps_script`.
6. Handles one-shot commands such as `--install-cert` and `--scan`.
7. Configures logging and prints the banner.
8. Ensures the MITM CA exists.
9. Optionally checks whether the CA is trusted and attempts installation.
10. Applies LAN-sharing host behavior.
11. Starts the HTTP and optional SOCKS5 listeners.

## Certificate operations

HTTPS interception depends on a local trusted CA.

### Generated files

`src/mitm.py` writes:

- `ca/ca.key` - private CA key
- `ca/ca.crt` - public CA certificate to trust

Per-site certificates are generated into a temporary directory at runtime and
cached in memory by hostname.

### Trust checks and install attempts

At normal startup, unless `--no-cert-check` is used, `main.py` calls
`is_ca_trusted(CA_CERT_FILE)`.

If the CA is not trusted, it calls `install_ca(CA_CERT_FILE)`.

`src/cert_installer.py` supports:

- Windows user root store through `certutil`
- Windows system root store as fallback
- PowerShell import fallback
- macOS login keychain
- macOS system keychain as fallback
- Debian/Ubuntu `update-ca-certificates`
- RHEL/Fedora/CentOS `update-ca-trust extract`
- Arch `trust extract-compat`
- Firefox NSS profile installation when `certutil` and profiles are present

### Manual install

If automatic installation fails, install `ca/ca.crt` manually as a trusted root
certificate and restart browsers.

Never share the `ca/` directory. Possession of `ca.key` allows signing
certificates trusted by machines that installed `ca.crt`.

## Browser and application proxy settings

For the HTTP proxy:

- Host: `127.0.0.1`
- Port: `8085` by default
- Type: HTTP

For SOCKS5:

- Host: `127.0.0.1`
- Port: `1080` by default
- Type: SOCKS5

HTTPS browser traffic normally enters as HTTP `CONNECT` requests to the HTTP
proxy. The proxy then performs MITM for relayable HTTPS traffic.

SOCKS5 works for many TCP destinations, but HTTP proxy mode carries more HTTP
context and may work better for applications that can use it.

## LAN sharing

By default, users should keep the proxy on localhost.

When `lan_sharing` is true:

1. `main.py` changes `listen_host` from `127.0.0.1` to `0.0.0.0` when needed.
2. The proxy binds to all interfaces.
3. `log_lan_access()` prints local IPv4 addresses and ports.

LAN IP detection uses only the Python standard library:

- A UDP socket route lookup finds the primary outbound IPv4 address.
- Hostname resolution may add other IPv4 addresses.
- Loopback and unspecified addresses are ignored.

Security implications:

- Other devices on the same network can use the proxy.
- No built-in client authentication is enforced by the local proxy.
- Use LAN sharing only on trusted networks.

## Google IP scanning

Use:

```bash
python3 main.py --scan
```

The scanner:

1. Reads `front_domain` from config.
2. Probes candidate Google frontend IPs from `constants.CANDIDATE_IPS`.
3. Opens TLS to each IP with SNI set to `front_domain`.
4. Sends a minimal `HEAD /` request.
5. Measures latency for reachable IPs.
6. Prints a sorted table and recommends the fastest reachable IP.

Update `google_ip` in `config.json` with the recommendation if the configured
IP is slow or blocked.

## Runtime performance behavior

### First request

The first relayed request can be slower because the client may:

- Generate or load the MITM CA.
- Start the Apps Script container.
- Pre-warm HTTP/1.1 TLS connections.
- Establish the HTTP/2 transport.

### Warm state

After warmup:

- HTTP/2, when available, carries many concurrent requests over one TLS
  connection.
- HTTP/1.1 pool fallback keeps idle fronted TLS connections ready.
- Keepalive tasks periodically ping Apps Script.
- Static asset GETs may be coalesced, batched, or cached.

### Large downloads

For configured file extensions or matching `Accept` headers:

1. The proxy sends an initial Range probe.
2. If the origin supports ranges and the file is large enough, remaining ranges
   are fetched concurrently.
3. Streaming mode writes chunks to the client incrementally while spooling
   out-of-order chunks to a temporary file.
4. The host is temporarily disabled for streaming acceleration after failures.

## Logs

Logging is configured by `src/logging_utils.py`.

Components include:

- `Main`
- `Proxy`
- `Fronter`
- `H2`
- `MITM`
- `Cert`
- `Scanner`
- `LAN`
- `Codec`

Set `log_level` or `DFT_LOG_LEVEL=DEBUG` for detailed troubleshooting.

Useful log patterns:

- `CONNECT -> host:port` - browser HTTPS tunnel accepted.
- `MITM -> METHOD URL` - decrypted HTTP request is being relayed.
- `SNI-rewrite tunnel` - SNI rewrite path selected.
- `Direct tunnel` - raw TCP path selected.
- `Batch relay` - multiple relay payloads grouped.
- `Parallel download` - range acceleration active.
- `H2 temporarily disabled` - repeated H2 failures caused cooldown.
- `Blacklisted script` - one deployment failed and is temporarily avoided.
- `RATE LIMIT detected` - response body suggests quota/rate limits.

## Troubleshooting

### Config not found

Run:

```bash
python setup.py
```

or copy `config.example.json` to `config.json` and fill in secrets.

### Refuses to start because `auth_key` is a placeholder

Set a strong random secret in both:

- local `config.json`
- `AUTH_KEY` in Apps Script

### Missing `script_id`

Deploy `Code.gs` and paste the deployment ID into local config.

### Unauthorized relay response

The local `auth_key` does not match `AUTH_KEY` in Apps Script.

### Bad JSON or HTML instead of JSON

Common causes:

- Wrong deployment ID.
- Apps Script quota exhausted.
- Apps Script was edited but not redeployed.
- Google returned an error page before the script response.

### Certificate warnings in browser

Install `ca/ca.crt` as a trusted root and fully restart the browser.

Firefox may require separate import into its own certificate store.

### Some local or LAN resources break

Add hosts to `bypass_hosts`, for example:

```json
"bypass_hosts": ["localhost", ".local", ".lan", ".home.arpa"]
```

### A site should never be proxied

Add it to `block_hosts`.

### YouTube page loads but video playback fails

Try:

```json
"youtube_via_relay": true
```

This forces YouTube through the Apps Script relay instead of the SNI-rewrite
path, at the cost of higher Apps Script usage.

### Large downloads are unreliable

Consider lowering:

- `chunked_download_max_parallel`
- `chunked_download_chunk_size`

or removing the extension from `chunked_download_extensions`.

### H2 repeatedly fails

The code automatically cools H2 down and falls back to HTTP/1.1. If this is
persistent, check whether the `h2` package is installed and whether the network
allows HTTP/2 ALPN to the configured Google frontend IP.

## Operational limits

Important limits come from multiple layers:

- Apps Script daily quotas and execution limits.
- `MAX_REQUEST_BODY_BYTES` for inbound browser request bodies.
- `max_response_body_bytes` for buffered relay responses.
- Browser trust store requirements for MITM.
- Local CPU and memory for large range downloads.
- Network/DPI behavior for the chosen `google_ip` and `front_domain`.

## Safe maintenance practices

- Do not commit `config.json`.
- Do not commit or share `ca/`.
- Rotate `auth_key` if it may have been exposed.
- Keep `requirements.txt` dependencies current.
- Re-deploy Apps Script after modifying `Code.gs`.
- Test both HTTP and HTTPS browsing after certificate or proxy routing changes.
