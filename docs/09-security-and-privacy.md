# 9. Security and privacy

This document is a frank summary of the security and privacy
properties of MasterHttpRelayVPN. It is *not* legal or operational
advice — see also the disclaimer in the project root README.

## 9.1 Threat model

We assume an adversary that is one of:

| Adversary | Capability |
|-----------|-----------|
| **Passive ISP / national filter** | Sees every packet but only inspects DNS, TLS SNI, and IP destinations. Drops or downgrades flows that match block lists. |
| **Local attacker on your LAN** | Sees your traffic, may inject ARP/DHCP, may try to MITM. |
| **Local attacker on your machine** | Can read files in the project directory if your user account is compromised. |
| **Google** | Sees the cleartext URL and headers your relay forwards. Sees your account is making `UrlFetchApp` calls. |
| **Target website** | Sees the request the same way it would see any visitor whose connection comes from one of Google's data-center IP ranges. |

We do **not** defend against:

- Active correlation attacks (timing, packet size fingerprinting).
- Compromise of your Google account (the relay then has full
  access to your fronting capability).
- Browser-side exfiltration through trusted-CA misuse (see §9.5).

## 9.2 What's hidden from the network

- **The destination hostname.** Inside TLS to Google, only "POST
  /macros/s/.../exec" is visible. The target URL is in the JSON
  payload, encrypted.
- **The destination IP.** From the network's perspective, your
  only outbound connections are to Google front-end IPs.
- **The request and response bodies.** Both are inside TLS to
  Google (and base64 inside the JSON).

What's **not** hidden:

- That you're talking to Google. The censor learns nothing new —
  Google is normally allowed.
- The total volume and timing of traffic. Long-running large
  downloads still produce a recognisable pattern.
- The TLS fingerprint (JA3 / JA4) of Python's `ssl` module, which
  differs from Chrome / Firefox. Sophisticated DPI can flag this.

## 9.3 What Google can see

The relay runs in **your** Apps Script account. Google can see:

- The URLs you ask `UrlFetchApp` to fetch.
- The request and response headers and bodies (after the relay
  decodes them).
- Your account identity (it's bound to whoever created the
  deployment).

For practical purposes, treat Apps Script the same way you'd
treat a self-hosted proxy you control — with the difference that
Google owns the runtime and can read everything in transit.

## 9.4 What the target website can see

It sees a request from a Google data center. The proxy strips
client-IP-disclosing headers (`X-Forwarded-For`, `X-Real-IP`,
`CF-Connecting-IP`, `Forwarded`, …) before passing to Apps Script.
The target therefore sees:

- A Google data-center IP address as the connecting client.
- All other headers the user's browser sent (`User-Agent`, cookies,
  `Origin`, etc.).
- Whatever fingerprintable behavior the browser exhibits at the
  HTTP layer (cookies, OAuth tokens, JS-set headers).

This means:

- **You are not anonymous to the target.** If you're logged in
  to Twitter, Twitter knows it's you.
- **The target's bot-detection sees Google IPs.** Some sites
  (e.g. Cloudflare-protected ones) treat Google data-center IPs
  with elevated suspicion and may serve captchas more often. The
  proxy detects captcha / Turnstile patterns in the response and
  logs them so you know what happened.

## 9.5 The MITM CA risk

When you install `ca/ca.crt`, every TLS connection your browser
makes through the proxy is decrypted on your local machine. While
the proxy is running, **certificates signed by your CA are trusted
for any hostname**. If the CA private key (`ca/ca.key`) leaks:

- A local attacker can MITM your HTTPS *outside* of the proxy.
- A network attacker who plants a malicious DNS / network hijack
  can present a forged certificate that your browser will accept.

Mitigations:

- The CA key is stored with `0o600` permissions on POSIX.
- The directory is not committed (it's in `.gitignore`).
- The CA's `BasicConstraints` set `pathlen:0`, so even a stolen
  CA can't issue further intermediates.
- Validity is 10 years; you can manually rotate by deleting the
  `ca/` directory and re-launching.

If you stop using the proxy, **uninstall the CA from your
trust store.** The README and
[`07-mitm-and-certs.md`](07-mitm-and-certs.md) describe how.

## 9.6 Secret management

The shared secret (`auth_key` / `AUTH_KEY` in `Code.gs`) is the
only thing protecting your Apps Script deployment from being
called by strangers. If your deployment URL leaks (the public
`/exec` URL), an attacker who guesses the auth key can use **your
quota** to fetch arbitrary URLs from **your IP**.

Rules of thumb:

- Use a strong random key (the wizard generates one — 32 chars
  alphanumeric).
- Don't paste the key into screenshots, support tickets, or
  Telegram chats.
- If you suspect leak, generate a new key, edit `Code.gs`,
  **create a new deployment** (Apps Script doesn't update existing
  deployments when you edit the code), and update `script_id` in
  `config.json`.

## 9.7 LAN sharing risks

When `lan_sharing: true`, any device on your local network can
use the proxy. That includes:

- Devices you don't own (guests, IoT, malware on neighbors'
  devices if they're on your Wi-Fi).
- Web pages running JS in browsers on other LAN devices that can
  hit `http://<your-ip>:8085/`.

If you must share, prefer:

- A trusted subnet (your phone + laptop, not a public network).
- Bind to an explicit address (`listen_host: "192.168.1.10"`)
  rather than `0.0.0.0` so the proxy isn't reachable on every
  interface (e.g. a tethered USB device).
- Apply firewall rules to limit incoming connections to the
  port.

Each LAN client is also a possible vector to exhaust your Apps
Script quota.

## 9.8 Known protocol weaknesses

- **No replay protection.** A network attacker who captures a
  TLS-encrypted request to `script.google.com` cannot read it,
  but if they ever obtain the auth key they could replay any
  observed request. (Apps Script side has no nonce / sequence
  number.)
- **No body integrity.** We trust TLS for that.
- **No mutual auth.** The proxy authenticates Apps Script via
  Google's TLS certificate; Apps Script authenticates the proxy
  via the shared key only.

These are deliberate trade-offs to keep `Code.gs` tiny.

## 9.9 Safe defaults checklist

- [x] Refuse to start with placeholder `auth_key` values.
- [x] Strip user-IP-leaking headers before relaying.
- [x] Use TLS verification (`verify_ssl: true`) by default;
      bundle `certifi` on non-Windows; OS trust store on Windows.
- [x] Bind only to `127.0.0.1` unless `lan_sharing` is opted in.
- [x] Cache only static, non-credentialed responses.
- [x] Suppress benign Windows socket-cleanup noise instead of
      hiding real errors.
- [x] Hard caps on header / request body sizes to prevent abuse.
- [x] Per-script-ID and per-host short-term blacklists so a
      misbehaving target can't poison the proxy indefinitely.
