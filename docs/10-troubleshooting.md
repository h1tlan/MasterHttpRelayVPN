# 10. Troubleshooting

Symptoms → causes → fixes for the failure modes seen in the wild.
For setup-time problems also see the *Troubleshooting* table in the
project root [`README.md`](../README.md).

## 10.1 The proxy refuses to start

### "Refusing to start: 'auth_key' is unset or uses a known placeholder."

You either left `auth_key` empty or kept the example value. Fix by
either re-running `python setup.py` (which generates a strong key)
or editing `config.json` to set a long random secret. **Set the
same value in `Code.gs` as `AUTH_KEY` and redeploy** (Apps Script
requires a *new* deployment when the code changes).

### "Missing 'script_id' in config."

You didn't paste the Apps Script Deployment ID. Follow Step 2 of
the README, then run `python setup.py` again or fill in
`config.json` manually.

### "Apps Script relay requires the 'cryptography' package."

Run `pip install -r requirements.txt`. If PyPI is blocked, use the
mirror as documented in the README.

### `OSError: [Errno 98] Address already in use`

Another process is bound to your `listen_port`. Either stop it or
change the port: `python main.py -p 9090`.

### "listen_port and socks5_port must differ on the same host"

Self-explanatory. Change one of `listen_port` / `socks5_port` in
`config.json`.

## 10.2 Browser shows certificate errors

The most common problem. Causes:

1. **CA not installed.** Run `python main.py --install-cert` (with
   `sudo` on Linux/macOS if needed). For Firefox: import the cert
   manually under Settings → Privacy & Security → Certificates.
2. **Browser is caching the old (real) cert.** Fully close the
   browser process — including background tabs (Chrome / Edge keep
   a process tray) — and reopen.
3. **Wrong CA installed.** If you deleted and recreated the `ca/`
   folder, the trust store still has the old CA. Either remove it
   manually or restore the old `ca/`.
4. **Antivirus interfering.** Some AV tools also do TLS interception
   and present their own cert. They generally cannot see through
   our MITM, and the user sees a "your connection is not private"
   error from the AV. Either whitelist `127.0.0.1:<port>` or
   disable AV TLS scanning.

## 10.3 Pages don't load at all

### Telegram works but no website loads

You haven't installed the CA. Telegram does its own TLS
verification at the protocol level; everything else is the
browser, which respects the trust store.

### "502 Bad Gateway" from the proxy

The relay returned an error. The most common reasons:

| Body hint | What it means | Fix |
|-----------|---------------|-----|
| `unauthorized` | Auth-key mismatch. | Make sure `Code.gs.AUTH_KEY` and `config.json.auth_key` are identical. After editing `Code.gs`, **create a new deployment** and update `script_id`. |
| Apps Script HTML "quota exceeded" | You hit the 20,000 call/24h limit. | Wait until reset (~midnight Pacific Time) or add more deployments to `script_ids`. Look for `RATE LIMIT detected!` in your log. |
| `502 Bad JSON` | Apps Script returned HTML instead of JSON — usually a stale deployment or a wrong `script_id`. | Re-deploy `Code.gs` and update `script_id`. |
| `bad url` | The relay rejected your URL. | Check that the URL begins with `http://` or `https://`. Some Apps Script versions reject non-standard schemes. |

### "Relay error: <something>" without an HTTP status

The proxy itself failed before getting an HTTP response. Common
causes:

- TLS handshake to Google failed (transient). Run `--scan` to
  pick a faster IP if it persists.
- DNS lookup for `script.google.com` is being blocked. The proxy
  doesn't resolve this name (it connects to `google_ip`
  directly), but if your network injects DNS responses on TLS-
  encrypted name resolution it can still cause TLS to fail.
- `cryptography` / `h2` upgrade broke. Reinstall:
  `pip install -r requirements.txt --force-reinstall`.

## 10.4 YouTube shows "Video Unavailable"

The SNI-rewrite path uses Google's frontend IP, which sometimes
enforces SafeSearch / region restrictions on `googlevideo.com`.

Fix: set `youtube_via_relay: true` in `config.json`. This routes
YouTube through the Apps Script relay instead. Costs more quota
but plays videos consistently.

## 10.5 Telegram works on HTTP proxy but not on SOCKS5

Expected behavior. SOCKS5 clients give the proxy a raw IP +
port; Telegram's MTProto isn't TLS, so we can't MITM it; the
target IP is blocked, so we can't direct-tunnel. There's nothing
to relay through Apps Script.

Fix: configure Telegram as an **HTTP proxy** (`127.0.0.1:8085`)
instead. Telegram then sends `CONNECT api.telegram.org:443`,
which goes through the SNI-rewrite path via Google. Some Telegram
clients call this "MTProto over HTTPS" or "HTTP proxy" — check
your client's settings.

## 10.6 Some sites are slow / load partial content

### Cloudflare challenge pages / Turnstile / captcha

Cloudflare's bot detection is aggressive against requests coming
from data-center IPs. The proxy logs `body_hint=captcha` /
`turnstile` when this happens. There's no general fix — you have
to solve the captcha once and Cloudflare will issue a cookie that
keeps you classified as human for a while.

### `chunked_download_extensions` not picking up your files

Make sure the file's extension is in the list (or use `".*"`).
Check that the URL actually has the extension (some CDNs strip
it; the proxy looks at the URL path, not the response
Content-Type).

### Streaming download falls back

If `stream_parallel_download` hits a per-host failure (origin
returns 200, inconsistent ranges, short chunks), the host is
blacklisted from streaming for 5 minutes. Subsequent requests use
the simple relay. Look for `Parallel streaming disabled for host
... after failure` in the log.

## 10.7 Apps Script returns HTML instead of JSON

You're hitting the public landing page. Causes:

- Wrong `script_id`.
- The deployment was deleted in Apps Script's UI.
- The deployment is set to `Execute as: me`, but Apps Script
  forced a re-authorization (e.g. you changed scopes or it's
  been a long time since the last call). Open the deployment in
  Apps Script, run any function once to grant permissions again,
  then redeploy.

## 10.8 Nothing in the log explains what's happening

Re-run with `--log-level DEBUG`:

```bash
python main.py --log-level DEBUG
```

This is verbose but will show: every CONNECT decision, every
relay request, every batch flush, every connection acquire /
release, every cache hit/miss.

## 10.9 The Google IP scanner reports zero reachable IPs

Either (a) your network is blocking *all* TLS to Google's data
centers (uncommon), or (b) your firewall is stopping outbound
connections from Python. Try:

- A normal browser: open `https://www.google.com`. If that fails
  too, the network is the problem.
- Firewall: allow Python to make outbound TLS connections.
- Corporate network: corporate proxies may need to be configured
  upstream. (This tool is not a corporate-proxy client; you'd
  need to layer it.)

## 10.10 SOCKS5 hangs forever

Often the client speaks SOCKS5 only and the destination is a raw
IP we can't MITM (Telegram MTProto, IRC, custom protocols). Look
for `Direct tunnel failed for ...` in the log; that's our
diagnosis. Solutions:

- Use the host's HTTP proxy port instead.
- Add the destination to `bypass_hosts` if it's something the
  network actually allows.

## 10.11 LAN clients can't reach the proxy

- Confirm `lan_sharing: true` (or `listen_host: "0.0.0.0"`) in
  the config.
- Confirm the firewall on the host machine allows incoming
  connections on `listen_port` and `socks5_port`. Windows
  Defender Firewall blocks new ports by default.
- Confirm the LAN client is on the same subnet (the startup log
  prints which IP:port pairs are reachable).

## 10.12 "AsyncIO event loop is closed" errors at shutdown

These are usually from connection-cleanup races on Windows. The
proxy already filters the most common false positives in
`_make_exception_handler` and `logging_utils`. If you still see
them frequently, run with `--log-level INFO` or `WARNING` to
suppress them — they're cosmetic.

## 10.13 Where to file a bug

If the suggestions above don't help, capture:

1. The exact error message and the surrounding 10–20 log lines
   with `--log-level DEBUG`.
2. Your Python version (`python --version`).
3. Your OS / browser.
4. A minimal repro URL (don't include sites that require login,
   or strip cookies before reporting).

Then open an issue on the [GitHub repo](https://github.com/masterking32/MasterHttpRelayVPN/issues).
Do **not** include your `auth_key` or `script_id` values in
public bug reports.
