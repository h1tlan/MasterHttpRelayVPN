# 11. Development guide

This document covers running from source, the local feedback loop,
how to contribute changes, and the conventions used by the
codebase.

## 11.1 Prerequisites

- Python 3.10 or newer.
- Git.
- A free Google account with one Apps Script deployment for
  end-to-end testing.

The core proxy ships **without third-party dependencies** for the
basic modes; HTTPS interception, HTTP/2, and modern Content-Encoding
need the optional packages in [`requirements.txt`](../requirements.txt).

## 11.2 Setting up a local environment

```bash
git clone https://github.com/masterking32/MasterHttpRelayVPN.git
cd MasterHttpRelayVPN

python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

Then either:

- Run `python setup.py` to generate `config.json` interactively, or
- `cp config.example.json config.json` and edit by hand.

For a local feedback loop you don't need to deploy to Apps Script
every time — see §11.5 below for the dev-server pattern.

## 11.3 Running the proxy

```bash
python main.py                          # standard run
python main.py --log-level DEBUG        # verbose
python main.py --no-cert-check          # skip CA install probe
python main.py -c configs/dev.json      # alternate config
python main.py --scan                   # scanner only
python main.py --install-cert           # install CA only
```

Stop with `Ctrl-C`; shutdown is graceful (cancels per-client tasks,
closes the relay).

## 11.4 Code layout conventions

```
MasterHttpRelayVPN/
├── main.py                  # entry point
├── setup.py                 # interactive wizard
├── start.sh / start.bat     # launchers
├── apps_script/
│   └── Code.gs              # the relay (lives in Google's runtime)
├── ca/                      # generated MITM CA — never commit
├── config.example.json      # ship-with reference config
├── config.json              # user config — never commit
├── requirements.txt         # optional deps (cryptography, h2, brotli, zstd)
├── docs/                    # this folder
└── src/                     # everything else
    ├── proxy_server.py      # listener + routing + cache
    ├── domain_fronter.py    # relay client
    ├── h2_transport.py      # HTTP/2 transport
    ├── codec.py             # gzip/deflate/br/zstd decoder
    ├── mitm.py              # MITM CA + per-domain leaves
    ├── cert_installer.py    # cross-platform CA installer
    ├── google_ip_scanner.py # latency scanner
    ├── lan_utils.py         # LAN IP discovery
    ├── logging_utils.py     # pretty colored logger
    └── constants.py         # shared tunables and tables
```

Conventions in the source:

- **No circular imports.** The dependency graph is a tree. New
  modules should import from `constants.py` and below, never
  reach upward.
- **Dataclasses + `@staticmethod` helpers** for small value
  objects (`HostStat`, `ProbeResult`, etc.).
- **Docstrings are honest about trade-offs.** Where a method
  takes a non-obvious approach (e.g. eager pool refill, IPv4-first
  DNS, half-close on direct tunnels), the docstring or an inline
  comment explains *why*. Preserve that style.
- **Tunables go in `constants.py`.** Don't sprinkle magic numbers.
- **Logger names** match component colors in
  [`logging_utils.py`](../src/logging_utils.py): `Main`, `Proxy`,
  `Fronter`, `H2`, `MITM`, `Cert`, `Codec`, `Scanner`, `LAN`,
  `asyncio`. Adding a new component? Add it to `COMPONENT_COLORS`
  too.
- **Comments avoid restating the code.** "Increment the counter"
  is bad; "Increment counter pre-emptively so a concurrent task
  doesn't observe a stale 0" is fine.

## 11.5 Local feedback loop without redeploying Apps Script

Roundtripping every change to `script.google.com` is slow. For
purely client-side work you can:

1. **Develop on a working `script_id`.** If you already have a
   deployed `Code.gs` that matches the protocol, point your dev
   `config.json` at it and iterate locally.
2. **Mock the relay.** A small `aiohttp` script that accepts the
   same JSON envelope and returns canned data lets you test the
   client without burning quota. Point `google_ip` at
   `127.0.0.1`, `front_domain` at `localhost`, set
   `verify_ssl: false`, and have your mock listen on 443.

For Apps Script changes themselves, edit `apps_script/Code.gs`
locally, paste it into the Apps Script editor, **create a new
deployment** (Deploy → New deployment), then update `script_id` in
your `config.json`. Editing the saved code without re-deploying
does not change what the public `/exec` URL serves.

## 11.6 Common dev tasks

### Adding a new config option

1. Document it here and in [`06-configuration.md`](06-configuration.md).
2. Add a default to `constants.py` if it's a tunable.
3. Read it via `_cfg_int` / `_cfg_float` in the relevant
   `__init__` so malformed user values fall back gracefully.
4. Surface it in `setup.py` only if the user *must* answer for it
   to make sense.

### Adding a new routing rule

Routing decisions live in `ProxyServer._handle_target_tunnel`. For
new built-in tables, add them to `constants.py` and reference them
through a class attribute. Always allow the user to extend the
table via config (see how `direct_google_exclude` extends
`GOOGLE_DIRECT_EXACT_EXCLUDE`).

### Adding a new optional dependency

1. Add it to `requirements.txt` with a clear comment.
2. Import it inside a `try/except ImportError` block at the top
   of the file that uses it.
3. Provide a graceful fallback path (or a clear runtime error)
   when it's missing. The relay must keep working in the
   "no-deps" mode for basic use.

### Changing the wire format

Beyond what was described in
[`04-apps-script-protocol.md`](04-apps-script-protocol.md):
preserve backward compatibility for at least one release before
removing the old shape, because users who already deployed the
old `Code.gs` will continue to use it for a while.

## 11.7 Logging discipline

- Use the right level: `DEBUG` for "interesting only when chasing
  a bug", `INFO` for normal operation, `WARNING` for "thing
  failed but we recovered", `ERROR` for "thing failed and is
  visible to the user".
- Long values (URLs, headers) should be truncated for INFO logs
  so the line doesn't wrap.
- Per-component loggers (`logging.getLogger("Proxy")`, etc.)
  are pre-coloured. Don't create new top-level loggers without
  registering them in `COMPONENT_COLORS`.

## 11.8 Pull request checklist

If you're contributing back:

- [ ] Code passes a quick smoke test: `python main.py --help`,
      `python main.py --scan`, and a real relay request through
      a deployed `Code.gs`.
- [ ] No new unconditional dependencies — the no-deps mode must
      still load.
- [ ] New config keys are documented in
      [`06-configuration.md`](06-configuration.md) and
      [`config.example.json`](../config.example.json).
- [ ] No log statements at `ERROR` for things that aren't
      actually errors; conversely, no recovery paths that swallow
      real errors silently.
- [ ] No leaks of secrets or local-IP-revealing headers in
      forwarded traffic.
- [ ] If you changed the wire format, you bumped
      `__version__` in `constants.py` and noted the
      compatibility window in the PR description.
- [ ] No unrelated reformat noise; preserve the existing
      indentation style and section headers in
      `proxy_server.py` / `domain_fronter.py`.

## 11.9 Tests

The repo doesn't ship unit tests, but the structure is amenable to
adding `pytest`-based ones:

- `DomainFronter` accepts a plain `dict`; you can construct one
  with a fake `script_id` and a mock `H2Transport`.
- `ProxyServer` accepts a `dict` config; you can plug in a
  `DomainFronter` subclass that returns canned responses.
- `MITMCertManager` can be instantiated freely thanks to its
  `tempfile.mkdtemp` cert directory.

If you add tests, put them under `tests/` and don't depend on
network access — a local mock relay is fine.

## 11.10 Releasing

1. Bump `__version__` in `src/constants.py`.
2. Tag the commit (`git tag v1.x.y`).
3. Push the tag and the branch.
4. If there are protocol changes, mention them in the release
   notes prominently — users have to redeploy `Code.gs`.

## 11.11 Coding style snapshot

```python
# from src/proxy_server.py — typical style
async def _handle_target_tunnel(self, host: str, port: int,
                                reader: asyncio.StreamReader,
                                writer: asyncio.StreamWriter):
    """Route a target connection through the Apps Script relay."""
    if self._is_blocked(host):
        log.warning("BLOCKED → %s:%d (matches block_hosts)", host, port)
        ...
```

- Type hints on public methods; `dict` / `list` literals where
  Python ≥3.10's PEP 604 syntax (`int | None`) helps readability.
- f-strings for messages with one or two values, `%s` for the
  hot path because it's lazy.
- `async def` with `await` rather than callback chains.
- Long routing branches use leading-comment headers (`# ── … ──`)
  to keep navigation easy in big files.
