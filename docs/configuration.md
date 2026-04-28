# Configuration Reference

All configuration is stored in `config.json` (copied from `config.example.json`). The file uses
standard JSON. Keys not present in your config file fall back to the hardcoded defaults shown below.

---

## Minimal Required Config

```json
{
  "script_id": "YOUR_APPS_SCRIPT_DEPLOYMENT_ID",
  "auth_key":  "your-strong-secret-here"
}
```

Everything else has a sensible default.

---

## Full Reference

### Core / Required

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `script_id` | string | *(required)* | Google Apps Script Deployment ID obtained when you deploy `Code.gs`. Must not be the placeholder `"YOUR_APPS_SCRIPT_DEPLOYMENT_ID"`. |
| `auth_key` | string | *(required)* | Shared secret between the proxy and `Code.gs`. Must be identical in both places. Must not be empty or a known placeholder. |

### Network Settings

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `listen_host` | string | `"127.0.0.1"` | IP address the HTTP proxy binds to. Use `"0.0.0.0"` for all interfaces (or enable `lan_sharing`). |
| `listen_port` | integer | `8085` | HTTP proxy listen port. |
| `socks5_enabled` | boolean | `true` | Whether to start the SOCKS5 listener. |
| `socks5_port` | integer | `1080` | SOCKS5 proxy listen port. |
| `lan_sharing` | boolean | `false` | When `true`, the proxy automatically changes `listen_host` to `"0.0.0.0"` and logs all LAN-accessible addresses on startup. |

### Google Frontend / Relay

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `google_ip` | string | `"216.239.38.120"` | IP address of the Google edge node to connect through. Use `python main.py --scan` to find the fastest one. |
| `front_domain` | string | `"www.google.com"` | SNI hostname presented during the TLS handshake to the Google edge (visible to DPI). |
| `script_ids` | array of strings | — | For load balancing: list of multiple Deployment IDs. Requests are distributed round-robin. Overrides `script_id` when present. |
| `verify_ssl` | boolean | `true` | Whether to verify the TLS certificate returned by the Google edge against the CA bundle. Disable only for debugging. |

### Timeouts

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `relay_timeout` | integer (seconds) | `25` | Maximum time allowed for one complete relay request (from sending the JSON payload to receiving the full decoded response body). |
| `tls_connect_timeout` | integer (seconds) | `15` | Timeout for establishing the outbound TLS connection to `google_ip:443`. |
| `tcp_connect_timeout` | integer (seconds) | `10` | Timeout for direct TCP tunnels (bypass / SNI-rewrite paths). |

### Response Size Cap

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `max_response_body_bytes` | integer (bytes) | `209715200` (200 MB) | Hard upper limit for a single relay response body after decoding. Responses exceeding this are truncated and a warning is logged. |

### Parallel / Chunked Downloads

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `parallel_relay` | integer | `1` | Fan-out factor: send the same request to this many Apps Script instances in parallel and use the first response. Values > 1 reduce latency at the cost of using more quota. |
| `chunked_download_extensions` | array of strings | `[".zip", ".tar", ".mp4", ...]` | File extensions that trigger parallel range downloading. Use `[".*"]` to probe all GET downloads. |
| `chunked_download_min_size` | integer (bytes) | `5242880` (5 MB) | Minimum content-length for a range-parallel download to activate (even when the extension matches). |
| `chunked_download_chunk_size` | integer (bytes) | `524288` (512 KB) | Size of each individual range request chunk. |
| `chunked_download_max_parallel` | integer | `8` | Maximum simultaneous chunk requests for one file download. |
| `chunked_download_max_chunks` | integer | `256` | Soft upper bound on total chunks; chunk size is raised automatically for files that would exceed this. |

### Host Routing Rules

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `block_hosts` | array of strings | `[]` | Hosts that are refused with HTTP 403. Supports exact names (`ads.example.com`) and leading-dot suffix patterns (`.doubleclick.net`). |
| `bypass_hosts` | array of strings | `["localhost", ".local", ".lan", ".home.arpa"]` | Hosts that are passed through as a direct TCP tunnel without any MITM or relay. Useful for LAN resources or sites that break under MITM. |
| `direct_google_exclude` | array of strings | `["gemini.google.com", "mail.google.com", ...]` | Google subdomains that must go through the MITM relay path rather than the fast direct SNI tunnel. Required for Google apps that check OAuth cookies or use APIs that `UrlFetchApp` cannot replicate. |
| `direct_google_allow` | array of strings | `["www.google.com", "safebrowsing.google.com"]` | Google subdomains that are explicitly allowed to use the direct SNI tunnel even if they would otherwise be excluded. |
| `youtube_via_relay` | boolean | `false` | When `true`, routes YouTube through the Apps Script relay instead of the SNI-rewrite path. The relay path fixes "Video Unavailable" errors caused by Google enforcing SafeSearch on direct frontend IPs, at the cost of higher Apps Script quota usage. |
| `hosts` | object | `{}` | Manual DNS overrides: `{ "example.com": "1.2.3.4" }`. The proxy skips DNS resolution and connects directly to the mapped IP. |

### Logging

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `log_level` | string | `"INFO"` | Verbosity level. One of `"DEBUG"`, `"INFO"`, `"WARNING"`, `"ERROR"`. |

---

## Environment Variable Overrides

Any environment variable listed below takes precedence over the value in `config.json`. CLI flags
take precedence over environment variables.

| Variable | Corresponding config key |
|----------|--------------------------|
| `DFT_CONFIG` | Path to the config file (`-c`) |
| `DFT_AUTH_KEY` | `auth_key` |
| `DFT_SCRIPT_ID` | `script_id` |
| `DFT_PORT` | `listen_port` |
| `DFT_HOST` | `listen_host` |
| `DFT_SOCKS5_PORT` | `socks5_port` |
| `DFT_LOG_LEVEL` | `log_level` |
| `NO_COLOR` / `DFT_NO_COLOR=1` | Disable ANSI colors in log output |
| `FORCE_COLOR` / `DFT_FORCE_COLOR=1` | Force ANSI colors even when not a TTY |

---

## Command-Line Flags

All flags can be seen with `python main.py --help`.

| Flag | Description |
|------|-------------|
| `-c`, `--config PATH` | Path to config JSON file (default: `config.json`, env: `DFT_CONFIG`) |
| `-p`, `--port PORT` | Override HTTP proxy listen port |
| `--host HOST` | Override HTTP proxy listen host |
| `--socks5-port PORT` | Override SOCKS5 listen port |
| `--disable-socks5` | Disable the SOCKS5 listener entirely |
| `--log-level LEVEL` | Override log verbosity (`DEBUG`/`INFO`/`WARNING`/`ERROR`) |
| `-v`, `--version` | Print version and exit |
| `--install-cert` | Install the MITM CA certificate as a trusted root and exit |
| `--no-cert-check` | Skip the automatic CA trust check on startup |
| `--scan` | Probe all candidate Google IPs and recommend the fastest one, then exit |

---

## Example Configurations

### Minimal — Local Only

```json
{
  "script_id": "AKfycbxABCDEFGHIJ...",
  "auth_key": "my-long-random-secret-phrase-here"
}
```

### LAN Sharing

```json
{
  "script_id": "AKfycbxABCDEFGHIJ...",
  "auth_key": "my-long-random-secret-phrase-here",
  "lan_sharing": true,
  "listen_port": 8085,
  "socks5_port": 1080
}
```

### Multiple Script Deployments (Load Balancing)

```json
{
  "script_ids": [
    "AKfycbxDEPLOYMENT_ID_1",
    "AKfycbxDEPLOYMENT_ID_2",
    "AKfycbxDEPLOYMENT_ID_3"
  ],
  "auth_key": "my-long-random-secret-phrase-here"
}
```

> All deployments must share the same `AUTH_KEY` constant in their `Code.gs`.

### High-Performance Download

```json
{
  "script_id": "AKfycbxABCDEFGHIJ...",
  "auth_key":  "my-long-random-secret-phrase-here",
  "chunked_download_extensions": [".*"],
  "chunked_download_min_size": 1048576,
  "chunked_download_chunk_size": 1048576,
  "chunked_download_max_parallel": 16,
  "relay_timeout": 60
}
```

### Debug Mode

```json
{
  "script_id": "AKfycbxABCDEFGHIJ...",
  "auth_key":  "my-long-random-secret-phrase-here",
  "log_level": "DEBUG",
  "verify_ssl": true
}
```

---

## Security Considerations

- **Never commit `config.json`** — it is in `.gitignore` by default.
- **Use a long, random `auth_key`** — the setup wizard generates one automatically using
  Python's `secrets.token_urlsafe()`.
- **Never share the `ca/` directory** — it contains the MITM CA private key.
- **Keep `listen_host` as `127.0.0.1`** unless you specifically want LAN sharing and
  understand the security implications.
- **Apps Script quota**: Each deployment allows approximately 20,000 executions per 24 hours.
  Quota resets at midnight Pacific Time (10:30 AM Iran Time / UTC+3:30).
