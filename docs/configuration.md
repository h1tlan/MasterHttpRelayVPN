# Configuration Reference

MasterHttpRelayVPN is configured primarily through `config.json`. The setup
wizard (`python setup.py`) creates this file from `config.example.json`.
`main.py` then applies environment variable and CLI overrides before starting
`ProxyServer`.

## Required relay settings

| Setting | Required | Default/example | Used by | Meaning |
| --- | --- | --- | --- | --- |
| `mode` | No | `apps_script` | `main.py` | Forced to `apps_script` for backward compatibility. |
| `script_id` | Yes, unless `script_ids` is set | `YOUR_APPS_SCRIPT_DEPLOYMENT_ID` | `DomainFronter` | Google Apps Script deployment ID. |
| `script_ids` | Alternative to `script_id` | unset | `DomainFronter` | List of deployment IDs for load balancing and fan-out. |
| `auth_key` | Yes | placeholder in example | `main.py`, `DomainFronter`, `Code.gs` | Shared secret. Must match `AUTH_KEY` in `apps_script/Code.gs`. |

`main.py` refuses to start when `auth_key` is missing or still uses a known
placeholder. This prevents accidentally deploying an open relay.

## Listener settings

| Setting | Default/example | Used by | Meaning |
| --- | --- | --- | --- |
| `listen_host` | `127.0.0.1` | `ProxyServer` | HTTP proxy bind host. Use `0.0.0.0` only for trusted LAN sharing. |
| `listen_port` | `8085` | `ProxyServer` | HTTP proxy port. |
| `socks5_enabled` | `true` | `ProxyServer` | Starts the built-in SOCKS5 listener when true. |
| `socks5_host` | falls back to `listen_host` | `ProxyServer` | Optional SOCKS5 bind host. |
| `socks5_port` | `1080` | `ProxyServer` | SOCKS5 proxy port. Must not equal `listen_port` on the same host. |
| `lan_sharing` | example has `true`; wizard default is `false` | `main.py`, `lan_utils.py` | When true, localhost bind is changed to `0.0.0.0` and LAN addresses are logged. |

LAN sharing exposes the proxy to other devices on the same network. The project
does not implement proxy-user authentication, so use it only on trusted networks.

## Fronting and TLS settings

| Setting | Default/example | Used by | Meaning |
| --- | --- | --- | --- |
| `google_ip` | `216.239.38.120` | `DomainFronter`, `ProxyServer` | Google frontend IP used for fronted relay and built-in SNI-rewrite suffixes. |
| `front_domain` | `www.google.com` | `DomainFronter`, `H2Transport`, SNI-rewrite | SNI name shown in outbound TLS handshakes. |
| `front_domains` | unset | `DomainFronter` | Optional SNI rotation pool override. |
| `verify_ssl` | `true` | `DomainFronter`, `H2Transport`, SNI-rewrite | Controls certificate verification on outbound TLS connections. |
| `tls_connect_timeout` | `15` | `DomainFronter` | Timeout for fronted TLS connection creation. |
| `tcp_connect_timeout` | `10` | `ProxyServer` | Timeout for direct TCP and SNI-rewrite outbound connections. |

When `front_domain` is Google-owned, `DomainFronter` builds an SNI rotation pool
from `constants.FRONT_SNI_POOL_GOOGLE`. This makes reconnects less repetitive
from the network observer's point of view.

## Routing policy

| Setting | Default/example | Used by | Meaning |
| --- | --- | --- | --- |
| `block_hosts` | `[]` | `ProxyServer` | Exact hosts or leading-dot suffix rules that return 403. |
| `bypass_hosts` | `localhost`, `.local`, `.lan`, `.home.arpa` | `ProxyServer` | Hosts that bypass MITM and relay and use direct TCP. |
| `hosts` | `{}` | `ProxyServer` | Manual host-to-IP overrides for SNI-rewrite decisions. |
| `direct_google_exclude` | Google apps list | `ProxyServer` | Google-owned hosts that must not use the direct Google shortcut. |
| `direct_google_allow` | `www.google.com`, `safebrowsing.google.com` | `ProxyServer` | Google-owned hosts allowed to use direct tunneling. |
| `youtube_via_relay` | `false` | `ProxyServer` | Routes YouTube through Apps Script relay instead of SNI-rewrite. |

`block_hosts` and `bypass_hosts` support:

- Exact names: `ads.example.com`
- Leading-dot suffixes: `.example.com`

`hosts` supports exact and parent-domain matching. For example, a `youtube.com`
entry also applies to `www.youtube.com`.

## Relay performance and limits

| Setting | Default/example | Used by | Meaning |
| --- | --- | --- | --- |
| `relay_timeout` | `25` | `DomainFronter` | Timeout for one relay attempt. |
| `parallel_relay` | `1` | `DomainFronter` | Number of Apps Script deployments to race for safe retryable requests. |
| `max_response_body_bytes` | `209715200` | `DomainFronter` | Cap on buffered or decoded relay response bodies. |
| `chunked_download_extensions` | large-file extension list | `ProxyServer` | URL extensions that trigger range download probing. Use `.*` to probe all GETs. |
| `chunked_download_min_size` | `5242880` | `ProxyServer`, `DomainFronter` | Minimum total size before parallel download remains enabled. |
| `chunked_download_chunk_size` | `524288` | `ProxyServer`, `DomainFronter` | Per-range request size. May be raised automatically. |
| `chunked_download_max_parallel` | `8` | `ProxyServer`, `DomainFronter` | Max concurrent range requests. |
| `chunked_download_max_chunks` | `256` | `ProxyServer`, `DomainFronter` | Soft maximum request count for a single large file. |

The code also has constants for cache size, connection pool size, batch windows,
and body/header caps in `src/constants.py`.

## Logging

| Setting | Default/example | Used by | Meaning |
| --- | --- | --- | --- |
| `log_level` | `INFO` | `logging_utils.py` | Root logger level. Accepted CLI choices are `DEBUG`, `INFO`, `WARNING`, `ERROR`. |

Color can be controlled with environment variables:

- `NO_COLOR` disables color.
- `DFT_NO_COLOR=1` disables color.
- `FORCE_COLOR` or `DFT_FORCE_COLOR` enables color.

## Environment variable overrides

`main.py` supports these environment variables:

| Environment variable | Replaces config key |
| --- | --- |
| `DFT_CONFIG` | Default config file path used by `--config` |
| `DFT_AUTH_KEY` | `auth_key` |
| `DFT_SCRIPT_ID` | `script_id` |
| `DFT_PORT` | `listen_port` |
| `DFT_HOST` | `listen_host` |
| `DFT_SOCKS5_PORT` | `socks5_port` |
| `DFT_LOG_LEVEL` | `log_level` |

CLI arguments take precedence over corresponding environment variables for host,
port, SOCKS5 port, and log level.

## Command-line options

Defined in `main.py`:

| Option | Effect |
| --- | --- |
| `-c`, `--config PATH` | Load a config file other than `config.json`. |
| `-p`, `--port PORT` | Override HTTP proxy port. |
| `--host HOST` | Override HTTP proxy bind host. |
| `--socks5-port PORT` | Override SOCKS5 proxy port. |
| `--disable-socks5` | Disable SOCKS5 listener. |
| `--log-level LEVEL` | Override logging level. |
| `-v`, `--version` | Print version from `constants.__version__`. |
| `--install-cert` | Install `ca/ca.crt` and exit. |
| `--no-cert-check` | Skip startup trust check/auto-install attempt. |
| `--scan` | Probe candidate Google IPs and exit. |

## Security-sensitive files and values

- `config.json` contains `auth_key`; do not commit or share it.
- `apps_script/Code.gs` must be deployed with a non-placeholder `AUTH_KEY`.
- `ca/ca.key` is the local MITM CA private key; do not share it.
- Trusting `ca/ca.crt` gives this local proxy the ability to issue browser-
  trusted certificates for HTTPS interception on that machine/browser.
