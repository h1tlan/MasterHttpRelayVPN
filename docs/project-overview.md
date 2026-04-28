# Project overview

## What this project is

MasterHttpRelayVPN is a local proxy that routes browser or application web
traffic through a Google Apps Script relay. It is designed around one deployed
Apps Script web app and one local Python process:

1. A browser, desktop app, or mobile device sends traffic to the local proxy.
2. The local proxy converts HTTP requests into compact JSON relay requests.
3. The Python client connects to a Google frontend IP while presenting a benign
   TLS SNI such as `www.google.com`.
4. The HTTPS request is addressed to `script.google.com`, where the user's Apps
   Script deployment receives it.
5. Apps Script fetches the real target URL with `UrlFetchApp` and returns the
   status, headers, and base64-encoded body.
6. The local proxy turns that relay response back into a normal HTTP response
   for the client.

The project supports HTTP proxy traffic, HTTPS via local MITM interception, and
an optional SOCKS5 listener. It also contains optimizations for HTTP/2
multiplexing, connection pooling, request batching, static-response caching,
range-based large downloads, SNI rewriting for selected Google-owned domains,
LAN sharing, automatic local CA installation, and Google frontend IP scanning.

## Repository layout

```text
.
├── main.py                    # CLI entry point; loads config and starts services
├── setup.py                   # Interactive config.json generator
├── config.example.json        # Default user-editable configuration template
├── requirements.txt           # Optional feature dependencies
├── start.sh / start.bat       # Convenience launchers
├── apps_script/
│   └── Code.gs                # Google Apps Script relay deployed by the user
└── src/
    ├── proxy_server.py        # HTTP proxy, CONNECT, SOCKS5, MITM routing
    ├── domain_fronter.py      # Apps Script client, H1/H2 relay, batching, pooling
    ├── h2_transport.py        # Persistent HTTP/2 transport implementation
    ├── mitm.py                # Local CA and per-host certificate generation
    ├── cert_installer.py      # OS/browser trusted-root installation helpers
    ├── codec.py               # gzip/deflate/br/zstd response decoding
    ├── google_ip_scanner.py   # Candidate Google frontend IP probing
    ├── lan_utils.py           # LAN IPv4 detection and startup logging
    ├── logging_utils.py       # Color-aware structured console logging
    └── constants.py           # Shared defaults, limits, host policy lists
```

Generated runtime files are intentionally not part of source control:

- `config.json` - user secrets and deployment IDs.
- `ca/ca.crt` and `ca/ca.key` - local MITM CA certificate and private key.
- Temporary per-domain certificates - created under a temporary directory by
  `MITMCertManager`.

## Main components

### `main.py`

`main.py` is the runtime entry point. It:

- Parses command-line options.
- Loads `config.json` or optionally launches `setup.py` on a TTY when config is
  missing.
- Applies environment and CLI overrides.
- Validates required relay credentials.
- Forces `mode` to `apps_script`.
- Handles one-shot commands such as `--install-cert` and `--scan`.
- Configures logging, ensures the local CA exists, optionally attempts trusted
  CA installation, logs LAN access details, and starts `ProxyServer`.

The final async runtime is small:

```python
server = ProxyServer(config)
await server.start()
```

### `setup.py`

`setup.py` is an interactive wizard. It loads defaults from
`config.example.json`, prompts for:

- `auth_key`
- one or more Apps Script deployment IDs
- LAN sharing
- HTTP proxy host/port
- SOCKS5 enabled/port

It backs up an existing `config.json` to `config.json.bak` before overwriting.

### `apps_script/Code.gs`

`Code.gs` is the server-side relay. It exposes:

- `doPost(e)` for relay requests.
- `_doSingle(req)` for one target URL.
- `_doBatch(items)` for many target URLs using `UrlFetchApp.fetchAll()`.
- `_buildOpts(req)` to translate relay JSON into `UrlFetchApp` options.
- `_respHeaders(resp)` to preserve response headers.
- `doGet(e)` as a simple human-visible health page.

The relay authenticates every POST with `AUTH_KEY`; the local `auth_key` in
`config.json` must match this constant.

### `ProxyServer`

`src/proxy_server.py` accepts client connections. It owns:

- The HTTP proxy listener.
- The optional SOCKS5 listener.
- Host blocking and bypass policy.
- Direct tunnel decisions.
- SNI-rewrite decisions.
- HTTPS MITM interception.
- Plain HTTP relay handling.
- CORS preflight handling and CORS header injection.
- Response caching for selected static assets.
- Large-download detection and delegation to parallel streaming.

### `DomainFronter`

`src/domain_fronter.py` is the relay client. It owns all communication with
Google/Apps Script:

- Opens TLS to `google_ip:443` with configured/rotated front SNI.
- Sends HTTP requests with `Host: script.google.com`.
- Builds JSON relay payloads.
- Parses JSON relay responses back into raw HTTP response bytes.
- Uses HTTP/2 when available.
- Falls back to pooled HTTP/1.1.
- Coalesces identical GETs.
- Batches bursts of relay calls.
- Supports multiple script IDs, sticky per-host routing, fan-out racing, and
  temporary script blacklisting.
- Implements range probing and parallel download assembly/streaming.

### MITM and certificate installation

`src/mitm.py` creates a local root CA if needed and generates per-target server
certificates on demand. `src/cert_installer.py` checks and installs `ca/ca.crt`
into platform trust stores and Firefox profiles where possible.

The CA private key is local security-sensitive material. Users must not share
the `ca/` directory.

## Runtime modes and routing decisions

Although older names in comments refer to "DomainFront Tunnel", the current
project forces Apps Script mode. The interesting runtime behavior is not
multiple modes, but route selection:

- Normal HTTP and HTTPS web requests go through the Apps Script relay.
- Google-owned hosts that are known to work directly may use a raw direct
  tunnel.
- Selected Google/media/advertising hosts may use SNI-rewrite through the
  configured Google frontend IP.
- User-configured `bypass_hosts` go direct.
- User-configured `block_hosts` are refused.
- IP literals first try direct tunneling and may fall back to relay behavior for
  HTTP/HTTPS ports.
- Non-HTTP ports are direct-tunneled because Apps Script can only fetch HTTP(S)
  URLs.

## Dependencies

The basic code is Python standard-library heavy, but the practical Apps Script
HTTPS workflow depends on optional packages:

- `cryptography` - local CA and MITM certificates.
- `h2` - HTTP/2 multiplexing for faster relay traffic.
- `certifi` - stable CA bundle for TLS verification on non-Windows platforms.
- `brotli` - Brotli response decoding.
- `zstandard` - Zstandard response decoding.

The code is written for Python 3.10+ syntax such as `str | None`.
