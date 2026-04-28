# 6. Configuration reference

This document catalogs **every** way to configure MasterHttpRelayVPN:
the `config.json` file, command-line flags, and environment
variables.

## 6.1 `config.json`

`main.py` looks for `config.json` next to itself (or wherever
`-c PATH` / `DFT_CONFIG` points). Run `python setup.py` (or use the
one-click launcher) to generate a working file the first time.

A reference example lives at
[`config.example.json`](../config.example.json).

### 6.1.1 Required keys

| Key | Type | Description |
|-----|------|-------------|
| `auth_key` | string | Shared secret with `Code.gs.AUTH_KEY`. The proxy refuses to start with empty / placeholder values. |
| `script_id` *or* `script_ids` | string / array of string | Apps Script Deployment ID(s). When using multiple scripts, every deployment **must** use the same `AUTH_KEY`. |

### 6.1.2 Network keys

| Key | Default | Description |
|-----|---------|-------------|
| `mode` | `"apps_script"` | Reserved; the proxy force-sets it to `apps_script` for backward compatibility. |
| `listen_host` | `"127.0.0.1"` | Where to bind the HTTP listener. Set to `"0.0.0.0"` for LAN sharing. |
| `listen_port` | `8085` | HTTP proxy port. |
| `socks5_enabled` | `true` | Enable / disable the built-in SOCKS5 listener. |
| `socks5_host` | inherits `listen_host` | Bind address for SOCKS5. |
| `socks5_port` | `1080` | SOCKS5 proxy port. Must differ from `listen_port` on the same host. |
| `lan_sharing` | `false` | Convenience flag: when `true`, sets `listen_host=0.0.0.0` if it was localhost and prints LAN URLs at startup. |

### 6.1.3 Domain-fronting keys

| Key | Default | Description |
|-----|---------|-------------|
| `google_ip` | `"216.239.38.120"` | Google front-end IP we connect to. Use `--scan` to find the fastest one for your network. |
| `front_domain` | `"www.google.com"` | The TLS SNI we present. |
| `front_domains` | unset | Optional override list of SNIs to rotate through. When present, replaces the built-in `FRONT_SNI_POOL_GOOGLE`. |
| `verify_ssl` | `true` | Verify the certificate of the fronted Google connection. Disable only for ad-hoc debugging. |

### 6.1.4 Timeout keys

| Key | Default | Description |
|-----|---------|-------------|
| `relay_timeout` | `25` (s) | Total time budget for one relayed request. Anything taking longer is treated as failure. |
| `tls_connect_timeout` | `15` (s) | TLS handshake timeout to the Google edge. |
| `tcp_connect_timeout` | `10` (s) | TCP connect timeout for direct tunnels and SNI-rewrite outbound connections. |

### 6.1.5 Size and parallelism keys

| Key | Default | Description |
|-----|---------|-------------|
| `max_response_body_bytes` | `200 * 1024 * 1024` | Hard cap on the assembled response body. Larger responses fail. |
| `parallel_relay` | `1` | Number of Apps Script deployments to race per request. Effective only with `script_ids` ≥ 2 and HTTP/2 available. |
| `chunked_download_extensions` | see example | Extensions that opt into the parallel range download path. Use `"*"` or `".*"` to opt every download in. |
| `chunked_download_min_size` | `5 * 1024 * 1024` | Minimum total file size for parallel-range to stay enabled (smaller files fall back to single relay). |
| `chunked_download_chunk_size` | `512 * 1024` | Per-range chunk size. |
| `chunked_download_max_parallel` | `8` | Concurrent in-flight chunks. |
| `chunked_download_max_chunks` | `256` | Soft upper bound on total chunks per file (chunk size is auto-raised for very large files to stay under this). |

### 6.1.6 Per-host policy keys

| Key | Default | Description |
|-----|---------|-------------|
| `block_hosts` | `[]` | Hosts the proxy refuses to tunnel (returns `403`). Accepts exact names and leading-dot suffixes (`.doubleclick.net`). |
| `bypass_hosts` | `["localhost", ".local", ".lan", ".home.arpa"]` | Hosts that go straight to the destination without MITM or relay. |
| `direct_google_exclude` | see example | Google web apps that *must* use the MITM relay path instead of direct tunneling (Gemini, AI Studio, Meet, Mail, …). |
| `direct_google_allow` | `["www.google.com", "safebrowsing.google.com"]` | Google hosts that are *allowed* to use the direct tunnel shortcut. |
| `youtube_via_relay` | `false` | Force YouTube through the Apps Script relay rather than the SNI-rewrite path. Avoids SafeSearch enforcement on the Google frontend IP at the cost of more quota and latency. |
| `hosts` | `{}` | Manual DNS override map: `{"badblocked.com": "1.2.3.4"}`. Supports exact and parent-suffix matching. |

### 6.1.7 Logging keys

| Key | Default | Description |
|-----|---------|-------------|
| `log_level` | `"INFO"` | One of `DEBUG`, `INFO`, `WARNING`, `ERROR`. `DEBUG` produces a *lot* of output — useful when troubleshooting. |

## 6.2 Command-line flags

```text
python3 main.py [OPTIONS]

Options
  -c, --config PATH        Path to config file (default: config.json,
                           env: DFT_CONFIG).
  -p, --port N             Override listen_port (env: DFT_PORT).
      --host HOST          Override listen_host (env: DFT_HOST).
      --socks5-port N      Override socks5_port (env: DFT_SOCKS5_PORT).
      --disable-socks5     Don't open the SOCKS5 listener.
      --log-level LEVEL    DEBUG | INFO | WARNING | ERROR (env: DFT_LOG_LEVEL).
  -v, --version            Print version and exit.
      --install-cert       Install the MITM CA into trust stores and exit.
      --no-cert-check      Don't auto-install the CA on startup.
      --scan               Scan candidate Google IPs for latency and exit.
```

Flags always win over environment variables, which always win over
the file.

## 6.3 Environment variables

| Variable | Equivalent flag / key | Notes |
|----------|----------------------|-------|
| `DFT_CONFIG` | `--config` | Default config path. |
| `DFT_AUTH_KEY` | `auth_key` | Override the file value. |
| `DFT_SCRIPT_ID` | `script_id` | Override the single-script value. |
| `DFT_PORT` | `--port` | HTTP proxy port. |
| `DFT_HOST` | `--host` | HTTP proxy bind address. |
| `DFT_SOCKS5_PORT` | `--socks5-port` | SOCKS5 port. |
| `DFT_LOG_LEVEL` | `--log-level` | Log level. |
| `NO_COLOR` | — | Disable colored logging. |
| `FORCE_COLOR` / `DFT_FORCE_COLOR` | — | Force colored logging on a non-TTY. |
| `DFT_NO_COLOR=1` | — | Same as `NO_COLOR`. |

## 6.4 Recommended profiles

### 6.4.1 Default (single user)

```json
{
  "auth_key": "<32 random chars>",
  "script_id": "<deployment id>"
}
```

Everything else stays at the built-in defaults.

### 6.4.2 LAN sharing

```json
{
  "auth_key": "<...>",
  "script_id": "<...>",
  "lan_sharing": true,
  "listen_port": 8085,
  "socks5_port": 1080
}
```

Setting `lan_sharing` rebinds to `0.0.0.0` and prints LAN URLs.

### 6.4.3 High throughput (multiple deployments)

```json
{
  "auth_key": "<...>",
  "script_ids": [
    "DEPLOYMENT_1",
    "DEPLOYMENT_2",
    "DEPLOYMENT_3"
  ],
  "parallel_relay": 2,
  "chunked_download_extensions": [".*"]
}
```

`parallel_relay: 2` races 2 of 3 deployments per request and keeps
the first non-error response. `".*"` opts every download into the
parallel-range path.

### 6.4.4 Strict ad blocking

```json
{
  "auth_key": "<...>",
  "script_id": "<...>",
  "block_hosts": [
    ".doubleclick.net",
    ".googlesyndication.com",
    ".googleadservices.com",
    "ads.example.com"
  ]
}
```

The proxy returns `403` for every CONNECT to these hosts. Browsers
treat that as a blocked resource without retrying.

### 6.4.5 YouTube playback fixes

```json
{
  "auth_key": "<...>",
  "script_id": "<...>",
  "youtube_via_relay": true
}
```

Useful when YouTube returns "Video Unavailable" via the SNI-rewrite
path due to SafeSearch enforcement on the Google frontend IP.
