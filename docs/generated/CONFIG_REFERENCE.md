# Configuration Reference

This document describes runtime configuration behavior based on `main.py`, `setup.py`, `config.example.json`, and `src/*`.

---

## Configuration Sources and Precedence

Order of precedence for effective runtime config:

1. Base file from `--config` (or `DFT_CONFIG`, default `config.json`)
2. Environment overrides:
   - `DFT_AUTH_KEY` -> `auth_key`
   - `DFT_SCRIPT_ID` -> `script_id`
   - `DFT_PORT` -> `listen_port`
   - `DFT_HOST` -> `listen_host`
   - `DFT_SOCKS5_PORT` -> `socks5_port`
   - `DFT_LOG_LEVEL` -> `log_level`
3. CLI overrides:
   - `-p/--port` -> `listen_port`
   - `--host` -> `listen_host`
   - `--socks5-port` -> `socks5_port`
   - `--disable-socks5` -> `socks5_enabled=False`
   - `--log-level` -> `log_level`

Additional forced behavior:

- `main.py` force-sets `config["mode"] = "apps_script"` regardless of file value.

---

## Required Keys

The process refuses to run if these are not valid:

- `auth_key`:
  - Must exist
  - Must not be an empty string
  - Must not be known placeholder values:
    - `CHANGE_ME_TO_A_STRONG_SECRET`
    - `your-secret-password-here`
- `script_id` or `script_ids`:
  - Must exist and not equal placeholder `YOUR_APPS_SCRIPT_DEPLOYMENT_ID`

---

## Core Network Settings

### `listen_host`

- Purpose: bind address for HTTP proxy listener.
- Effective default: `127.0.0.1`.
- If `lan_sharing=true` and `listen_host` is still `127.0.0.1`, `main.py` changes it to `0.0.0.0`.

### `listen_port`

- Purpose: HTTP proxy port.
- `ProxyServer` internal default if omitted: `8080`.
- Example config uses `8085`.

### `socks5_enabled`

- Purpose: enable SOCKS5 listener.
- Default: `true` in code path.

### `socks5_host`

- Purpose: SOCKS5 bind host.
- Default: inherits `listen_host` inside `ProxyServer`.

### `socks5_port`

- Purpose: SOCKS5 port.
- Default: `1080`.
- Guard: if `socks5_host == listen_host` and `socks5_port == listen_port`, startup fails with ValueError.

---

## Relay and Fronting Settings

### `google_ip`

- Purpose: outbound destination IP for fronted TLS connections.
- Default: `216.239.38.120`.
- Used by:
  - `DomainFronter.connect_host`
  - SNI-rewrite tunnel path in `ProxyServer`

### `front_domain`

- Purpose: SNI hostname shown in outbound TLS handshake.
- Default: `www.google.com`.

### `front_domains` (optional)

- Purpose: explicit SNI rotation list.
- If set, replaces auto-generated pool.
- If not set and `front_domain` is Google-owned, code uses `FRONT_SNI_POOL_GOOGLE`.

### `script_id` / `script_ids`

- `script_id`: single Apps Script deployment ID.
- `script_ids`: multiple deployment IDs for distribution and fan-out.
- Routing behavior:
  - Stable per-host script mapping via host-hash where possible
  - Blacklisted IDs are skipped temporarily

### `auth_key`

- Purpose: shared secret sent as `k` in relay payload.
- Must match `AUTH_KEY` in `apps_script/Code.gs`.

### `verify_ssl`

- Purpose: verify TLS certificates on outbound fronted connections.
- Default: `true`.
- If false:
  - TLS hostname checks disabled
  - certificate verification disabled (`CERT_NONE`)

### `parallel_relay`

- Purpose: fan-out relay request races across multiple script IDs.
- Effective range: `1..len(script_ids)`.
- Requires H2 path and multiple IDs to be useful.

---

## Timeout and Size Controls

### `relay_timeout`

- Default: `25` seconds.
- Used as request timeout wrapper around relay attempts.

### `tls_connect_timeout`

- Default: `15`.
- Used for opening outbound TLS connections in fronter.

### `tcp_connect_timeout`

- Default: `10`.
- Used for direct/SNI-rewrite TCP connect paths.

### `max_response_body_bytes`

- Default: `209715200` (200 MiB).
- Enforced while reading and decoding relay responses.
- Oversize returns 502-style error response.

---

## Host Policy and Routing Controls

### `block_hosts`

- Purpose: deny traffic to matching hosts.
- Formats supported:
  - exact host (`ads.example.com`)
  - suffix rule with leading dot (`.doubleclick.net`)
- Effect: tunnel request denied; proxy returns 403 where applicable.

### `bypass_hosts`

- Purpose: route hosts directly (no MITM, no relay).
- Same matching format as `block_hosts`.

### `hosts`

- Purpose: manual host->IP override map.
- Used by `_sni_rewrite_ip` first.
- Supports exact and parent suffix lookup.

### `direct_google_exclude`

- Purpose: deny direct shortcut for specific Google domains (force relay/MITM path instead).
- Merged with constants default exclude list.

### `direct_google_allow`

- Purpose: allow direct shortcut for selected Google domains.
- Merged with constants default allow list.

### `youtube_via_relay`

- Default: `false`.
- If true, removes YouTube domains from SNI-rewrite suffix list so they route via Apps Script relay.

---

## Download Acceleration Controls

These control range-based parallel download behavior.

### `chunked_download_extensions`

- List of file extensions considered likely large downloads.
- Supports `"*"` or `".*"` marker to match all GET downloads.

### `chunked_download_min_size`

- Default: `5242880` (5 MiB).
- Below this size, parallelization is skipped.

### `chunked_download_chunk_size`

- Default: `524288` (512 KiB).
- May be auto-raised if too many chunks would be needed (`max_chunks` cap).

### `chunked_download_max_parallel`

- Default: `8`.
- Max simultaneous range fetches per download.

### `chunked_download_max_chunks`

- Default: `256`.
- Soft cap used to tune chunk size upward.

---

## LAN Sharing

### `lan_sharing`

- Runtime code default (`main.py`): false if missing.
- `config.example.json` currently sets `true` (note mismatch with runtime fallback behavior).

When enabled:

- Proxy may bind to all interfaces (`0.0.0.0`) when listen host is localhost.
- Startup logs LAN URLs through `lan_utils.log_lan_access`.

---

## CLI Flags (Operational)

- `--install-cert`: install CA and exit.
- `--no-cert-check`: skip startup CA trust check/auto-install.
- `--scan`: run Google IP scanner and exit.
- `-v/--version`: print version.

---

## Practical Minimal Config

```json
{
  "mode": "apps_script",
  "google_ip": "216.239.38.120",
  "front_domain": "www.google.com",
  "script_id": "YOUR_DEPLOYMENT_ID",
  "auth_key": "YOUR_STRONG_SECRET",
  "listen_host": "127.0.0.1",
  "listen_port": 8085,
  "socks5_enabled": true,
  "socks5_port": 1080,
  "verify_ssl": true
}
```

