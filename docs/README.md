# MasterHttpRelayVPN Documentation

This directory contains a detailed, code-oriented explanation of how
MasterHttpRelayVPN works.

## Documents

- [Project overview](project-overview.md) - purpose, components, repository layout,
  and the high-level runtime model.
- [Architecture and request flow](architecture.md) - end-to-end HTTP, HTTPS,
  SOCKS5, MITM, Apps Script relay, SNI-rewrite, caching, batching, and download
  acceleration flows.
- [Configuration reference](configuration.md) - every important setting in
  `config.example.json`, environment variable overrides, command-line options,
  and security-sensitive values.
- [Operations guide](operations.md) - setup, startup, certificate handling,
  LAN sharing, Google IP scanning, troubleshooting, and practical runtime
  behavior.
- [Development notes](development-notes.md) - module responsibilities,
  extension points, invariants, risks, and testing/verification guidance.

## Project summary

MasterHttpRelayVPN runs a local HTTP and optional SOCKS5 proxy. Browser or app
traffic enters the local proxy, and most web requests are converted into JSON
relay calls to a user-deployed Google Apps Script web app. The local client
connects to a Google frontend IP with a safe SNI such as `www.google.com`, then
sends an HTTPS request whose HTTP `Host` is `script.google.com`. The Apps Script
relay uses `UrlFetchApp` to fetch the real destination and returns status,
headers, and a base64 body. The local proxy reconstructs a normal HTTP response
for the browser.

For HTTPS sites, the proxy performs local TLS interception with a generated
local CA certificate. The user must trust `ca/ca.crt` on the client machine or
browser. Some Google-owned or media domains can also be handled with direct
tunnels or SNI-rewrite paths when that is faster or more compatible than a full
Apps Script relay.
