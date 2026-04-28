# Operations playbook

This document explains how to install, deploy, run, maintain, and troubleshoot
MasterHttpRelayVPN from an operator or maintainer perspective.

## 1. Operational model

The project has two halves:

1. a local Python proxy process running on the user's machine,
2. a Google Apps Script web app deployed from `apps_script/Code.gs`.

There is no custom Python backend service to deploy in a VM or container.
Operationally, that means the local machine runs the proxy and Google runs the
relay logic.

## 2. Normal setup sequence

### Fast path

- Windows: `start.bat`
- Linux/macOS: `./start.sh`

The launcher scripts:

1. find or use Python 3.10+,
2. create `.venv`,
3. upgrade `pip`,
4. install `requirements.txt`,
5. run `setup.py` if `config.json` does not exist,
6. start `main.py`.

This path is best for end users because it reduces the setup steps to one
command.

### Manual path

The manual sequence is:

1. clone the repo,
2. install Python dependencies,
3. deploy `apps_script/Code.gs`,
4. create or generate `config.json`,
5. run `python main.py`,
6. trust the generated CA certificate.

## 3. Deploying the Google Apps Script relay

The relay code lives in `apps_script/Code.gs`.

### Required deployment steps

1. Open Google Apps Script.
2. Create a new project.
3. Replace the default code with the contents of `apps_script/Code.gs`.
4. Change `AUTH_KEY` to a secret value.
5. Deploy as a web app.
6. Set:
   - Execute as: Me
   - Who has access: Anyone
7. Copy the deployment ID.
8. Put that ID into `config.json` as `script_id`, or into `script_ids` if you
   are using multiple deployments.

### Important operational rule

If `Code.gs` changes, editing the Apps Script source alone is not enough.
Operators must create a new deployment and update the deployment ID in the
local config.

That rule matters because many runtime failures that look like networking
problems are actually stale deployment problems.

## 4. Config generation and maintenance

### Using the setup wizard

`setup.py` is an interactive config generator.

It:

- loads defaults from `config.example.json` if present,
- generates a strong random `auth_key`,
- asks for one or more Apps Script deployment IDs,
- asks whether LAN sharing should be enabled,
- asks for HTTP and SOCKS5 port settings,
- writes `config.json`,
- and creates `config.json.bak` if overwriting an existing config.

### Maintaining config safely

Operators should treat `config.json` as sensitive because it contains:

- Apps Script deployment IDs,
- relay auth credentials,
- network exposure settings,
- and policy settings that can materially change routing behavior.

Files and directories that should not be shared:

- `config.json`
- `ca/`
- any generated private key material

## 5. Certificate operations

### Why the CA exists

HTTPS relay mode works by locally terminating browser TLS, reading the HTTP
request, relaying it through Apps Script, then re-encrypting traffic back to
the browser.

That only works if the browser trusts the local CA generated in `ca/ca.crt`.

### How CA generation works

`src/mitm.py` creates:

- `ca/ca.key`
- `ca/ca.crt`

If those files already exist, the proxy reuses them. Otherwise it generates a
new CA and stores it on disk.

Per-domain certificates are then generated dynamically and cached in a
temporary directory for runtime use.

### Trust installation behavior

`main.py` checks whether the CA is already trusted unless `--no-cert-check` is
used.

If trust is missing, it attempts automatic installation through
`src/cert_installer.py`.

Supported system stores:

- Windows
- macOS
- Linux

The installer also attempts best-effort Firefox NSS installation if Firefox
profiles and `certutil` are available.

### Manual recovery

If trust installation fails:

- use `python main.py --install-cert`, or
- install `ca/ca.crt` manually into the OS trust store,
- and import it into Firefox separately if needed.

### Rotation and reset

If an operator wants to rotate the local trust root, they can delete the `ca/`
directory and restart the project. The proxy will generate a new CA.

However, every browser and system store will then need the new CA installed
again.

## 6. Runtime operation

### Starting normally

Common command:

```bash
python3 main.py
```

Common variants:

```bash
python3 main.py -c /path/to/config.json
python3 main.py --log-level DEBUG
python3 main.py --disable-socks5
python3 main.py --scan
python3 main.py --install-cert
```

### What a healthy startup looks like

On successful startup, operators should see logs showing:

- banner/version,
- Apps Script relay mode,
- configured script ID(s),
- CA trust state,
- HTTP proxy listener address,
- optional SOCKS5 listener address,
- and optional LAN exposure information.

### What happens after startup

The process enters `ProxyServer.start()` and serves forever until interrupted.
During runtime:

- the relay pool warms lazily on first demand,
- HTTP/2 may connect and stay alive,
- Apps Script keepalive traffic may run every few minutes,
- clients connect through HTTP proxy or SOCKS5 listeners,
- and connections are routed per-host and per-port.

## 7. Multi-deployment operations

The system supports multiple Apps Script deployments using `script_ids`.

### Benefits

- distributes traffic across multiple Apps Script deployments,
- reduces dependence on one slow or cold script instance,
- enables stable per-host script selection,
- and allows fan-out racing when `parallel_relay > 1`.

### Operational rules

- all script deployments must use the same `AUTH_KEY`,
- all must expose compatible `Code.gs` behavior,
- and all deployment IDs must remain valid.

### What fan-out does

With multiple script IDs and working HTTP/2 support, the relay can race several
Apps Script deployments for the same request and keep the first successful
response.

This helps tail latency when one Apps Script container is slow or unhealthy.

### Blacklisting behavior

When a script ID behaves badly, the relay can temporarily blacklist it for
`SCRIPT_BLACKLIST_TTL`. This is an operational resilience feature, not just a
performance feature.

## 8. Download-heavy workloads

The project has two large-download optimization paths:

1. `relay_parallel()`
2. `stream_parallel_download()`

Operators should know that these features:

- use range requests,
- increase Apps Script request fan-out,
- improve throughput for large downloads,
- and are controlled by chunk size, parallelism, and extension heuristics.

Important operational trade-off:

- more parallelism can improve speed,
- but it can also consume more relay executions and increase pressure on the
  Apps Script quota.

That makes `chunked_download_*` and `parallel_relay` tuning important for
operators balancing performance against quota usage.

## 9. LAN exposure and shared use

If `lan_sharing` is enabled and the configured listen host is still
`127.0.0.1`, `main.py` rewrites the HTTP listener host to `0.0.0.0`.

That means the proxy becomes reachable from the local network.

Operational implications:

- other devices can use the proxy,
- trust and credential exposure risk increase,
- and the machine running the proxy becomes shared infrastructure.

Operators enabling LAN sharing should:

- verify the network is trusted,
- understand that `config.json` contains credentials,
- and carefully choose whether SOCKS5 should also be exposed.

`src/lan_utils.py` logs discovered LAN addresses to make this easier for the
operator.

## 10. Logging and observability

### Logging behavior

The project uses custom formatted logging from `src/logging_utils.py`.

Operationally useful log areas include:

- startup configuration,
- direct vs relay routing,
- batch relay decisions,
- cache hits,
- range download progress,
- H2 connection status,
- rate-limit or quota-like response hints,
- and direct tunnel failure fallbacks.

### Debug mode

`--log-level DEBUG` is useful when investigating:

- repeated H2 reconnects,
- unexpected routing choices,
- failed batching,
- certificate installation issues,
- and host-specific relay behavior.

### Built-in response tracing

`ProxyServer._log_response_summary()` reports structured details for redirects,
interesting hosts, and rate-limited responses. This is one of the best places
to inspect behavior without packet captures.

## 11. Common failure modes

### 1. `config.json` missing

Symptoms:

- startup exits immediately,
- or `main.py` offers to run the setup wizard.

Fix:

- run `setup.py`, or
- copy `config.example.json` to `config.json` and fill it out.

### 2. Unauthorized relay responses

Symptoms:

- Apps Script returns an unauthorized error,
- relayed requests fail consistently.

Fix:

- ensure `config.json.auth_key` exactly matches `AUTH_KEY` in `Code.gs`,
- and re-deploy Apps Script if needed.

### 3. HTTPS browser certificate warnings

Symptoms:

- browser warnings on every HTTPS site,
- MITM path appears broken.

Fix:

- trust `ca/ca.crt`,
- fully restart the browser,
- import the cert into Firefox separately if needed.

### 4. Relay returns HTML instead of expected JSON

Symptoms:

- `502 Bad JSON`,
- unexpected HTML response bodies,
- Apps Script endpoint acting unlike the deployed relay.

Fix:

- verify `script_id`,
- confirm the Apps Script deployment is current,
- create a new deployment if `Code.gs` changed,
- check for Apps Script quota exhaustion.

### 5. Direct Google routes fail

Symptoms:

- some Google domains work directly and some do not,
- fallback to MITM relay occurs.

Fix:

- inspect `direct_google_allow` and `direct_google_exclude`,
- verify current `google_ip`,
- and use `--scan` to choose a better reachable IP.

### 6. Telegram or non-HTTP protocols behave unexpectedly

Symptoms:

- SOCKS5 connection succeeds but application traffic still fails,
- raw IP or non-HTTP protocols do not relay properly.

Why:

- the project can only relay HTTP semantics through Apps Script,
- non-HTTP protocols on blocked IPs cannot always be rescued,
- and Telegram's protocol behavior differs between HTTP proxy mode and SOCKS5.

Fix:

- prefer HTTP proxy mode for traffic that depends on hostname-aware routing,
- do not expect arbitrary blocked non-HTTP traffic to work through the Apps
  Script relay path.

## 12. Safe operational changes

Changes that are relatively safe to adjust:

- `log_level`
- `listen_port`
- `socks5_port`
- `lan_sharing`
- `google_ip`
- `script_ids`

Changes that require more care:

- `auth_key`
- `front_domain`
- `front_domains`
- `verify_ssl`
- `hosts`
- `block_hosts`
- `bypass_hosts`
- `parallel_relay`
- all `chunked_download_*` settings

These higher-impact settings can alter security, visibility to DPI systems,
origin behavior, performance, or quota consumption.

## 13. Maintenance checklist

When maintaining a running deployment, check:

1. Is the Apps Script deployment current?
2. Does `AUTH_KEY` still match the local config?
3. Is `google_ip` still reachable and performant?
4. Is the local CA still trusted in OS and browser stores?
5. Are large downloads using too much quota?
6. Are problematic domains better handled through bypass, relay, or SNI rewrite?
7. If using multiple script IDs, are all of them healthy?

## 14. Upgrade considerations

When changing core relay behavior, maintainers should think about:

- backward compatibility with existing `config.json` files,
- whether new config keys should default safely,
- whether Apps Script payload format changes require a new relay deployment,
- whether batch, H2, or download paths need operator-facing documentation,
- and whether CA or routing changes alter the security model.

## 15. Practical mental model for operators

The simplest reliable way to think about the project is:

- the browser talks to a local proxy,
- the proxy either tunnels directly, rewrites SNI, or decrypts and relays HTTP,
- the relay is Apps Script,
- and the most common operational problems are caused by config mismatch,
  stale Apps Script deployment, missing CA trust, or blocked/slow frontend IPs.

If operators keep that model in mind, most troubleshooting decisions in this
project become much easier.
