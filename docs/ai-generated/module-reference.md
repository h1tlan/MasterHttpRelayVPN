# Module reference

This document explains the repository file-by-file so a maintainer can quickly
see where behavior lives and which code owns each concern.

## Top-level files

### `main.py`

Role:

- main CLI entry point,
- config loading and validation,
- environment variable and CLI overrides,
- optional certificate installation,
- optional Google IP scan,
- startup logging and process bootstrap.

Key responsibilities:

1. Add `src/` to `sys.path` so legacy flat imports keep working.
2. Parse command-line flags.
3. Load `config.json`.
4. Reject unsafe placeholder secrets or missing script identifiers.
5. Force `mode = "apps_script"`.
6. Ensure the MITM CA exists and optionally install/trust it.
7. Start `ProxyServer(config)` via `asyncio.run(...)`.

Important functions:

- `parse_args()`
- `main()`
- `_make_exception_handler(log)`
- `_run(config)`

### `setup.py`

Role:

- interactive setup wizard that writes `config.json`.

Important note:

- despite the filename, this is not setuptools packaging metadata,
- it is a user-facing configuration helper.

Responsibilities:

- read defaults from `config.example.json`,
- generate a random `auth_key`,
- prompt for Apps Script deployment IDs,
- configure listen host, ports, and SOCKS5,
- back up existing config before overwrite.

Key functions:

- `load_base_config()`
- `configure_apps_script(cfg)`
- `configure_network(cfg)`
- `write_config(cfg)`
- `main()`

### `start.sh`

Role:

- Linux/macOS bootstrap launcher.

Responsibilities:

- find a Python 3.10+ interpreter,
- create `.venv`,
- install dependencies,
- retry package installation via mirror if PyPI fails,
- run `setup.py` when config is missing,
- launch `main.py`.

### `start.bat`

Role:

- Windows bootstrap launcher with the same high-level flow as `start.sh`.

Differences:

- prefers `py -3` or `python`,
- uses Windows batch error handling,
- pauses on failure for visibility.

### `config.example.json`

Role:

- canonical list of supported configuration keys and representative defaults.

This file is not only for users. It also serves as a map of the tunables the
runtime expects to consume.

### `requirements.txt`

Role:

- dependency list for enhanced runtime behavior.

Important dependencies:

- `cryptography` for MITM certificate generation,
- `h2` for HTTP/2 multiplexing,
- `certifi` for stable CA trust bundles,
- `brotli` and `zstandard` for response decoding.

### `apps_script/Code.gs`

Role:

- remote relay implementation that runs on Google Apps Script.

This file is effectively the backend service for the Python proxy.

Responsibilities:

- authenticate each request with `AUTH_KEY`,
- execute single fetches,
- execute batch fetches in parallel via `UrlFetchApp.fetchAll`,
- return base64-encoded response bodies and response headers.

Limitations:

- no support for custom raw TCP,
- only HTTP(S) fetch semantics,
- only features available in Apps Script's `UrlFetchApp`.

## `src/` package-level overview

The `src/` directory contains the actual runtime implementation.

### `src/proxy_server.py`

Role:

- local proxy listener and routing engine.

This is the core runtime component that accepts client connections and decides
how to handle each destination.

Primary classes and helpers:

- `_is_ip_literal`
- `_parse_content_length`
- `_has_unsupported_transfer_encoding`
- `ResponseCache`
- `ProxyServer`

#### `ResponseCache`

Purpose:

- lightweight in-memory cache for cacheable GET responses.

Behavior:

- stores raw HTTP response bytes,
- expires entries by TTL,
- parses TTL from `Cache-Control` or static asset heuristics,
- avoids caching dynamic or credentialed content.

#### `ProxyServer`

Purpose:

- own listeners,
- own the `DomainFronter`,
- own the MITM certificate manager,
- coordinate request parsing and relay strategy.

Main responsibilities:

1. Start HTTP and optional SOCKS5 listeners.
2. Parse incoming client protocol data.
3. Apply block/bypass policy.
4. Decide among:
   - direct tunnel,
   - SNI rewrite tunnel,
   - plain HTTP relay,
   - MITM HTTPS relay.
5. Add local CORS fixes and response caching.
6. Shut down listeners and background resources cleanly.

Important methods:

- `start()`
- `stop()`
- `_on_client(...)`
- `_on_socks_client(...)`
- `_do_connect(...)`
- `_handle_target_tunnel(...)`
- `_do_direct_tunnel(...)`
- `_do_sni_rewrite_tunnel(...)`
- `_do_plain_http_tunnel(...)`
- `_do_mitm_connect(...)`
- `_relay_http_stream(...)`
- `_do_http(...)`
- `_relay_smart(...)`
- `_maybe_stream_download(...)`

Why this file matters:

- almost all end-user behavior is visible here first,
- policy changes usually start here,
- request routing bugs are usually rooted here or in `domain_fronter.py`.

### `src/domain_fronter.py`

Role:

- Apps Script relay client and outbound transport orchestrator.

If `proxy_server.py` decides a request should be relayed, this file is what
actually performs the relay.

Main capabilities:

- build JSON payloads for Apps Script,
- manage HTTP/1.1 TLS connection pools,
- optionally use one shared HTTP/2 connection,
- prewarm connections and Apps Script containers,
- batch concurrent requests,
- coalesce duplicate GETs,
- retry selected failures,
- distribute load across multiple script deployments,
- fan out across multiple script IDs for lower tail latency,
- accelerate downloads with range requests,
- stream large downloads to the client.

Important class:

- `DomainFronter`

Important methods:

- `relay(...)`
- `relay_parallel(...)`
- `stream_parallel_download(...)`
- `_build_payload(...)`
- `_is_stateful_request(...)`
- `_batch_submit(...)`
- `_relay_with_retry(...)`
- `_warm_pool()`
- `close()`

Supporting concepts owned here:

- SNI rotation pool,
- script ID round robin and sticky per-host selection,
- short-term script blacklist,
- H1 connection pool management,
- H2 transport fallback and recovery,
- per-host stats.

Why this file matters:

- it contains most of the performance work in the repository,
- it translates simple proxy traffic into optimized Apps Script usage,
- many latency and quota tradeoffs are implemented here.

### `src/h2_transport.py`

Role:

- persistent HTTP/2 transport for fronted connections.

Purpose:

- replace many H1 pooled connections with one multiplexed H2 connection.

Key advantages:

- lower handshake overhead,
- many concurrent streams on one connection,
- better throughput for bursty traffic and download fan-out.

Key classes:

- `_StreamState`
- `H2Transport`

Important methods:

- `ensure_connected()`
- `reconnect()`
- `request(...)`
- `_single_request(...)`
- `_reader_loop(...)`
- `ping()`
- `close()`

Why this file matters:

- if H2 is available, it is the highest-performance path to the Apps Script
  endpoint.

### `src/mitm.py`

Role:

- local certificate authority and per-domain server certificate generator.

Purpose:

- let the local proxy impersonate remote HTTPS origins to the browser so it can
  read HTTP requests and relay them through Apps Script.

Key class:

- `MITMCertManager`

Responsibilities:

- load or create a root CA in `ca/`,
- generate per-host certificates on demand,
- cache `ssl.SSLContext` objects by domain,
- distinguish between DNS names and IP literal SAN entries.

Why this file matters:

- HTTPS relay depends on it completely,
- certificate trust issues almost always involve this file plus
  `cert_installer.py`.

### `src/cert_installer.py`

Role:

- cross-platform trusted root certificate installation and detection.

Responsibilities:

- install the generated CA into:
  - Windows trust stores,
  - macOS keychains,
  - Linux trust stores,
  - Firefox NSS profiles.
- detect whether the CA already appears trusted.

Important functions:

- `is_ca_trusted(cert_path)`
- `install_ca(cert_path, cert_name=CERT_NAME)`

Why this file matters:

- it bridges the gap between generated CA files and actual browser trust.

### `src/google_ip_scanner.py`

Role:

- probe candidate Google frontend IPs and report latency/reachability.

Purpose:

- help the user choose a `google_ip` that works better from their network.

Key entry points:

- `run(front_domain)`
- `scan_sync(front_domain)`

### `src/logging_utils.py`

Role:

- colored and structured logging output.

Responsibilities:

- configure log formatting,
- suppress known noisy asyncio cleanup messages,
- print a startup banner with version information.

Key pieces:

- `PrettyFormatter`
- `configure(level, stream=None)`
- `print_banner(version, stream=None)`

### `src/lan_utils.py`

Role:

- discover LAN addresses and print connection hints.

Purpose:

- when `lan_sharing` is enabled, help the operator identify the reachable local
  IPs and ports to use from other devices.

Key functions:

- `_primary_ipv4()`
- `get_network_interfaces()`
- `get_lan_ips(...)`
- `log_lan_access(...)`

### `src/codec.py`

Role:

- decode compressed response bodies from origin servers.

Purpose:

- allow the relay to properly process `gzip`, `deflate`, `brotli`, and `zstd`
  encoded responses when support is installed.

Key functions:

- `supported_encodings()`
- `has_brotli()`
- `has_zstd()`
- `decode(body, encoding)`

### `src/constants.py`

Role:

- centralized defaults and policy tables.

Contains:

- version,
- timeouts,
- cache limits,
- pool sizes,
- batch windows,
- candidate Google IPs,
- domain allow/exclude sets,
- download heuristics,
- stateful request hints.

Why this file matters:

- it defines the default posture of the whole system,
- many "why does it do that?" questions are answered here.

## Mental model for maintainers

If you want to understand the code quickly, keep this ownership map in mind:

- startup and process orchestration: `main.py`
- initial user setup: `setup.py`
- inbound client parsing and routing: `src/proxy_server.py`
- outbound relay transport and optimization: `src/domain_fronter.py`
- high-performance H2 path: `src/h2_transport.py`
- HTTPS interception certificates: `src/mitm.py`
- CA installation into OS/browser trust: `src/cert_installer.py`
- environment tuning and shared tables: `src/constants.py`
- remote backend relay: `apps_script/Code.gs`

That division of responsibilities is stable across most features in the
repository.
