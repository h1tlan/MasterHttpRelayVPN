# Configuration reference

This document explains how configuration enters the system and how the main
settings affect runtime behavior.

## Configuration sources and precedence

The project can receive configuration from four places:

1. `config.example.json`
   - template only, not used directly at runtime unless copied to `config.json`
   - also used by `setup.py` as the base for generated config values
2. `config.json`
   - the default runtime configuration file loaded by `main.py`
3. environment variables
   - used as targeted overrides for a subset of settings
4. CLI arguments
   - highest-precedence runtime overrides for key network and operational flags

Runtime loading happens in `main.py`:

- `--config` or `DFT_CONFIG` selects the config file path.
- the file is parsed as JSON.
- env and CLI overrides are applied.
- validation rejects placeholder `auth_key` or missing Apps Script deployment ID.
- `mode` is forcibly set to `"apps_script"` regardless of older configs.

## Config file creation paths

There are two supported ways to create `config.json`:

### 1. Interactive wizard

`python setup.py`

What it does:

- loads defaults from `config.example.json` if present
- generates a random `auth_key`
- prompts for one or more Apps Script deployment IDs
- prompts for LAN and port settings
- writes `config.json`
- backs up an existing file to `config.json.bak`

### 2. Manual creation

- copy `config.example.json` to `config.json`
- replace placeholders
- adjust operational settings as needed

## Required values

The program will refuse to start unless these are set correctly:

### `auth_key`

Purpose:

- shared secret between the Python proxy and the Apps Script relay

Where used:

- validated in `main.py`
- added to JSON payloads in `src/domain_fronter.py`
- checked against `AUTH_KEY` in `apps_script/Code.gs`

Important rule:

- `config.json["auth_key"]` must exactly match `AUTH_KEY` in `Code.gs`

If wrong:

- Apps Script returns `{"e":"unauthorized"}`
- the client ultimately sees a relay failure

### `script_id` or `script_ids`

Purpose:

- identifies the Google Apps Script web app deployment(s)

Where used:

- validated in `main.py`
- consumed by `src/domain_fronter.py` to construct `/macros/s/<id>/exec`
  or `/dev` request paths

Options:

- `script_id`: one deployment
- `script_ids`: multiple deployments for load balancing and fan-out

## Core transport and relay settings

### `mode`

Expected value:

- `"apps_script"`

Behavior:

- effectively fixed in the current codebase
- `main.py` force-sets it at runtime

### `google_ip`

Purpose:

- the IP address the local proxy connects to when fronting traffic through
  Google-facing infrastructure

Where used:

- `DomainFronter.connect_host` in `src/domain_fronter.py`
- SNI rewrite routing in `src/proxy_server.py`
- Google IP scanner recommendations in `src/google_ip_scanner.py`

Effect:

- controls the actual TCP destination for fronted TLS sessions

### `front_domain`

Purpose:

- the hostname sent as TLS SNI on outbound fronted connections

Where used:

- `DomainFronter.sni_host`
- startup logging in `main.py`
- IP scanner probe target
- SNI rewrite tunnels in `src/proxy_server.py`

Typical value:

- `www.google.com`

### `front_domains`

Purpose:

- optional list of alternative SNI hostnames for rotation

Where used:

- `_build_sni_pool()` in `src/domain_fronter.py`

Effect:

- if provided, each new TLS connection rotates SNI across this list
- intended to avoid a stable "always the same SNI" traffic fingerprint

### `verify_ssl`

Purpose:

- controls certificate verification for outbound fronted TLS connections

Where used:

- `DomainFronter._ssl_ctx()`
- `H2Transport._do_connect()`
- certificate-check behavior in the SNI-rewrite path inside `proxy_server.py`

Recommended value:

- `true`

If disabled:

- hostname verification and TLS verification are relaxed for outbound relay
  connections

### `relay_timeout`

Purpose:

- overall timeout for a relayed request

Where used:

- `DomainFronter.relay()`
- `_relay_payload_h1()`
- `_relay_with_retry()`
- H2 request timeouts

### `tls_connect_timeout`

Purpose:

- timeout for opening fronted TLS connections used by the relay

Where used:

- `DomainFronter._acquire()` for HTTP/1.1 pooled connections

### `tcp_connect_timeout`

Purpose:

- timeout for direct TCP tunnels and related direct-connect operations

Where used:

- `ProxyServer` in `src/proxy_server.py`

## Listener and networking settings

### `listen_host`

Purpose:

- host/IP where the HTTP proxy listener binds

Typical values:

- `127.0.0.1` for local-only use
- `0.0.0.0` for LAN use

Where used:

- `ProxyServer.host`
- startup logs in `main.py`

### `listen_port`

Purpose:

- local HTTP proxy port

Where used:

- `ProxyServer.port`
- browser/system proxy configuration by the user

### `socks5_enabled`

Purpose:

- enables the built-in SOCKS5 listener

Where used:

- `ProxyServer.start()`
- startup logs in `main.py`

### `socks5_host`

Purpose:

- bind host for the SOCKS5 listener

Default behavior:

- if omitted, inherits `listen_host`

Where used:

- `ProxyServer.socks_host`

### `socks5_port`

Purpose:

- local SOCKS5 listener port

Where used:

- `ProxyServer.socks_port`
- startup logs in `main.py`

Validation:

- `listen_port` and `socks5_port` cannot be the same on the same host

### `lan_sharing`

Purpose:

- exposes the proxy to other devices on the local network

Where used:

- `main.py`
- `setup.py`
- `src/lan_utils.py`

Effect:

- if enabled and `listen_host` is still `127.0.0.1`, `main.py` rewrites it to
  `0.0.0.0`
- startup logs print LAN IPs for other devices to use

Security implication:

- anyone on the local network may be able to use the proxy

## Relay scaling and performance settings

### `script_ids`

Purpose:

- multiple Apps Script deployments for distribution and resilience

Where used:

- `DomainFronter._script_ids`
- stable per-host script selection
- fan-out relay racing

Effect:

- allows traffic to be spread across several Apps Script deployments
- reduces impact of one slow or blacklisted deployment

### `parallel_relay`

Purpose:

- number of Apps Script deployments to race in parallel for eligible requests

Where used:

- `DomainFronter._parallel_relay`
- `_pick_fanout_sids()`
- `_relay_with_retry()`

Behavior:

- only useful when `script_ids` contains multiple deployments
- effectively capped by the number of configured IDs
- mainly benefits safe/retryable requests

### `max_response_body_bytes`

Purpose:

- hard cap on buffered response size

Where used:

- `DomainFronter`
- especially important in parallel download logic

Reason:

- prevents excessive memory use on oversized responses

## Download acceleration settings

These control parallel range downloading for large files.

### `chunked_download_extensions`

Purpose:

- list of filename extensions that should trigger range-download probing

Where used:

- normalized in `ProxyServer._normalize_download_extensions()`
- consulted by `_is_likely_download()`

Special behavior:

- `"*"` or `".*"` means "probe all GET downloads"

### `chunked_download_min_size`

Purpose:

- minimum file size before the proxy keeps parallel range downloading enabled

Where used:

- `ProxyServer`
- `DomainFronter.relay_parallel()`
- `DomainFronter.stream_parallel_download()`

### `chunked_download_chunk_size`

Purpose:

- size of each range request chunk

Effect:

- larger chunks reduce request count
- smaller chunks can improve parallelism but increase Apps Script usage

### `chunked_download_max_parallel`

Purpose:

- max number of concurrent range requests for one download

### `chunked_download_max_chunks`

Purpose:

- soft upper limit on total chunk count

Effect:

- chunk size is increased automatically if needed to stay under this cap

## Host policy and routing settings

### `block_hosts`

Purpose:

- explicit denylist

Accepted forms:

- exact hostname, such as `ads.example.com`
- suffix rule starting with `.`, such as `.doubleclick.net`

Where used:

- `ProxyServer._load_host_rules()`
- checked early in `_handle_target_tunnel()`

Effect:

- returns HTTP 403 and does not tunnel traffic

### `bypass_hosts`

Purpose:

- explicit direct-connect list

Where used:

- checked early in `_handle_target_tunnel()`

Effect:

- traffic bypasses MITM and relay logic
- useful for local resources or destinations that break under interception

### `hosts`

Purpose:

- manual hostname-to-IP override map

Where used:

- `ProxyServer._hosts_ip()`
- SNI rewrite decision path

Effect:

- acts like a fake DNS override before normal resolution/routing

### `direct_google_exclude`

Purpose:

- Google-owned hosts that should not use the direct fast path

Where used:

- merged into `_direct_google_exclude` in `ProxyServer`

Effect:

- forces more sensitive Google services toward relay or other alternate paths

### `direct_google_allow`

Purpose:

- Google-owned hosts explicitly allowed to use the direct shortcut

Where used:

- merged into `_direct_google_allow`

### `youtube_via_relay`

Purpose:

- route YouTube through Apps Script relay instead of the SNI-rewrite path

Where used:

- `ProxyServer.__init__()`

Effect:

- removes YouTube suffixes from the SNI-rewrite set
- can fix playback issues at the cost of more relay usage and latency

## Logging and observability

### `log_level`

Accepted values:

- `DEBUG`
- `INFO`
- `WARNING`
- `ERROR`

Where used:

- `main.py`
- `src/logging_utils.py`

Effect:

- controls runtime verbosity, including stats and relay diagnostics

## Environment variable overrides

Supported environment overrides in `main.py`:

- `DFT_CONFIG`
  - default config path
- `DFT_AUTH_KEY`
  - overrides `auth_key`
- `DFT_SCRIPT_ID`
  - overrides `script_id`
- `DFT_PORT`
  - overrides `listen_port`
- `DFT_HOST`
  - overrides `listen_host`
- `DFT_SOCKS5_PORT`
  - overrides `socks5_port`
- `DFT_LOG_LEVEL`
  - overrides `log_level`

Note:

- only `DFT_SCRIPT_ID` exists, not an environment override for `script_ids`

## CLI options

Supported arguments from `main.py`:

- `-c`, `--config`
- `-p`, `--port`
- `--host`
- `--socks5-port`
- `--disable-socks5`
- `--log-level`
- `--install-cert`
- `--no-cert-check`
- `--scan`
- `-v`, `--version`

### Operational CLI flags

#### `--install-cert`

Behavior:

- installs the generated CA certificate and exits

#### `--no-cert-check`

Behavior:

- skips automatic trust verification and auto-install attempt at startup

#### `--scan`

Behavior:

- probes candidate Google IPs and reports reachable/fast options

## Practical configuration profiles

### Minimal local-only setup

Good for:

- single machine use

Example intent:

- `listen_host = 127.0.0.1`
- `lan_sharing = false`
- one `script_id`
- `verify_ssl = true`

### Higher-throughput setup

Good for:

- heavier browsing or download use

Example intent:

- configure several `script_ids`
- set `parallel_relay` above 1
- keep `h2` installed
- keep chunked download settings enabled

### Safer LAN setup

Good for:

- trusted home/lab network use

Example intent:

- `lan_sharing = true`
- verify router/LAN trust
- consider narrowing `block_hosts` and `bypass_hosts`
- protect `config.json` and CA materials carefully

## Configuration pitfalls

### Placeholder values left in place

Symptoms:

- startup refusal before listeners begin

Cause:

- placeholder `auth_key` or `script_id`

### CA not trusted

Symptoms:

- browser certificate warnings
- HTTPS browsing failures while some non-browser traffic may still work

Cause:

- `apps_script` mode requires local HTTPS interception

### Multiple deployments with different auth keys

Symptoms:

- intermittent unauthorized or failed relays

Cause:

- all Apps Script deployments in `script_ids` must use the same `AUTH_KEY`

### Exposing proxy unintentionally

Symptoms:

- LAN devices can use the proxy when not expected

Cause:

- `lan_sharing = true` or `listen_host = 0.0.0.0`
