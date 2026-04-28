# Generated project documentation

This directory contains a detailed, code-oriented explanation of how
MasterHttpRelayVPN works internally.

The docs were written from the current repository state, with the goal of
explaining:

- what the project does,
- how startup and runtime flow work,
- how traffic is routed,
- how configuration keys map to code paths,
- and how to operate or troubleshoot the system.

## What this project is

At a high level, this repository implements a local proxy that accepts HTTP
proxy traffic and optional SOCKS5 traffic, then decides how to move that
traffic onward:

1. directly to the target,
2. through an SNI-rewrite tunnel using a Google-facing IP,
3. or through a Google Apps Script relay after locally decrypting HTTPS.

The server-side "relay" is not a separate Python service in this repository.
Instead, it is the `apps_script/Code.gs` file that must be deployed to Google
Apps Script as a web app.

## Recommended reading order

1. `architecture-overview.md`
   - Best first read if you want the big picture.
2. `request-lifecycle.md`
   - Best if you want to understand runtime behavior for a single request.
3. `configuration-reference.md`
   - Best if you want to know what every config key or CLI flag does.
4. `module-reference.md`
   - Best for maintainers who want a file-by-file map of the codebase.
5. `operations-playbook.md`
   - Best for setup, deployment, operations, and troubleshooting.

## Document map

| File | Purpose |
| --- | --- |
| `architecture-overview.md` | System architecture, major components, routing modes, performance features, and trust boundaries |
| `request-lifecycle.md` | End-to-end request flow from local client connection to Apps Script response and back |
| `configuration-reference.md` | Config keys, environment variables, CLI overrides, and where each setting is consumed |
| `module-reference.md` | File-by-file explanation of entry points, modules, classes, and support utilities |
| `operations-playbook.md` | Setup, deployment, certificate handling, load balancing, LAN sharing, and troubleshooting |

## Short summary

The project combines several techniques:

- a local asyncio-based proxy server,
- a local MITM certificate authority for HTTPS interception,
- domain fronting toward a Google-facing endpoint,
- a Google Apps Script web app that fetches target URLs,
- optional HTTP/2 multiplexing for throughput,
- batching, request coalescing, and connection pooling,
- and parallel range downloads for large files.

That makes the project more than "just a proxy". It is a routing engine with
multiple traffic strategies and a Google Apps Script relay backend.

## Source areas covered by these docs

- `main.py`
- `setup.py`
- `start.sh`
- `start.bat`
- `config.example.json`
- `apps_script/Code.gs`
- `src/proxy_server.py`
- `src/domain_fronter.py`
- `src/h2_transport.py`
- `src/mitm.py`
- `src/cert_installer.py`
- `src/google_ip_scanner.py`
- `src/logging_utils.py`
- `src/lan_utils.py`
- `src/codec.py`
- `src/constants.py`

## Intended audience

These docs are aimed at:

- maintainers extending the project,
- contributors trying to understand the current architecture,
- operators deploying the project for real use,
- and reviewers who want a code-anchored explanation of behavior.
