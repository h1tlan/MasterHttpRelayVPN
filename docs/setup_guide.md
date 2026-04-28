# Setup Guide

This guide walks you through a complete, working installation of MasterHttpRelayVPN from scratch.

---

## Prerequisites

| Requirement | Minimum | Notes |
|-------------|---------|-------|
| Python | 3.10 | Use `python --version` to check |
| pip | Any recent | Comes with Python |
| Google account | Free | For deploying the Apps Script relay |
| Internet access | Required | At least to reach `script.google.com` initially |

---

## Step 1 — Clone the Repository

```bash
git clone https://github.com/masterking32/MasterHttpRelayVPN.git
cd MasterHttpRelayVPN
```

If you cannot reach GitHub directly, download the ZIP from the GitHub web interface (or use a
mirror) and extract it.

---

## Step 2 — Install Python Dependencies

```bash
pip install -r requirements.txt
```

If PyPI is blocked on your network, use a mirror:

```bash
pip install -r requirements.txt \
    -i https://mirror-pypi.runflare.com/simple/ \
    --trusted-host mirror-pypi.runflare.com
```

The `requirements.txt` contains:

| Package | Role |
|---------|------|
| `cryptography` | MITM TLS interception (required for HTTPS relay) |
| `h2` | HTTP/2 multiplexing — significantly faster relay |
| `certifi` | CA bundle for TLS verification (non-Windows) |
| `brotli` | Decompress `Content-Encoding: br` responses |
| `zstandard` | Decompress `Content-Encoding: zstd` responses |

---

## Step 3 — Deploy the Google Apps Script Relay

This is the free server-side component. It runs inside your Google account at no cost.

### 3a — Open Google Apps Script

Go to [https://script.google.com](https://script.google.com) and sign in with your Google account.

### 3b — Create a New Project

1. Click **New project** (top-left).
2. The editor opens with a default `function myFunction() {}` stub.

### 3c — Paste the Relay Code

1. **Select all** the default code in the editor and **delete it**.
2. Open `apps_script/Code.gs` from this project.
3. **Copy the entire file** and paste it into the Apps Script editor.

### 3d — Set Your Auth Key

Find this line near the top:

```javascript
const AUTH_KEY = "CHANGE_ME_TO_A_STRONG_SECRET";
```

Replace `CHANGE_ME_TO_A_STRONG_SECRET` with a long, random secret of your own. Example:

```javascript
const AUTH_KEY = "k9X2mPqR7vLwYnZsT4uB8cD1aE6fGhJo";
```

> Keep this value safe — you will need to enter the same string in `config.json`.

### 3e — Deploy as a Web App

1. Click **Deploy** (top-right) → **New deployment**.
2. Click the gear icon next to **Type** and choose **Web app**.
3. Configure:
   - **Description:** anything (e.g. "MasterHttpRelayVPN")
   - **Execute as:** Me
   - **Who has access:** Anyone
4. Click **Deploy**.
5. If prompted, authorize the app (required for `UrlFetchApp` to make external requests).
6. **Copy the Deployment ID** — it looks like:
   ```
   AKfycbxP9FhqMuY3vLwZkT2sN8oRjG7cD1aE4bX5...
   ```

> Important: After editing `Code.gs`, you must create a **new deployment** (not "Manage
> deployments" → edit). The live endpoint is pinned to a specific deployment version.

---

## Step 4 — Configure the Proxy

### Option A — Interactive Wizard (Recommended)

```bash
python setup.py
```

The wizard asks:
1. Your Deployment ID (from Step 3e).
2. Whether you want auto-generated `auth_key` (recommended).
3. Listen port and SOCKS5 port.

It writes `config.json` automatically.

### Option B — Manual

```bash
cp config.example.json config.json
```

Then edit `config.json`:

```json
{
  "script_id": "PASTE_YOUR_DEPLOYMENT_ID_HERE",
  "auth_key":  "k9X2mPqR7vLwYnZsT4uB8cD1aE6fGhJo",
  "listen_host": "127.0.0.1",
  "listen_port": 8085,
  "socks5_enabled": true,
  "socks5_port": 1080
}
```

Make sure `auth_key` exactly matches `AUTH_KEY` in `Code.gs`.

---

## Step 5 — Run the Proxy

```bash
python main.py
```

You should see output similar to:

```
──────────────────────────────────────────────────────
  MasterHttpRelayVPN  ·  Domain-Fronted Apps Script Relay · v1.1.0
──────────────────────────────────────────────────────
• INFO   [Main    ]  DomainFront Tunnel starting (Apps Script relay)
• INFO   [Main    ]  Apps Script relay : SNI=www.google.com → script.google.com
• INFO   [Main    ]  Script ID         : AKfycbx...
• INFO   [Main    ]  MITM CA is already trusted.
• INFO   [Main    ]  HTTP proxy         : 127.0.0.1:8085
• INFO   [Main    ]  SOCKS5 proxy       : 127.0.0.1:1080
```

---

## Step 6 — Configure Your Browser

Set your browser to use the local proxy:

| Setting | Value |
|---------|-------|
| Proxy type | HTTP |
| Proxy host | `127.0.0.1` |
| Proxy port | `8085` |
| SOCKS5 host | `127.0.0.1` |
| SOCKS5 port | `1080` |

### Firefox

Settings → General → Network Settings → Manual proxy configuration:
- HTTP Proxy: `127.0.0.1`, Port `8085`
- Check **Also use this proxy for HTTPS**

### Chrome / Edge (Windows)

Settings → System → Open computer's proxy settings → Manual setup:
- Address: `127.0.0.1`, Port: `8085`

### Proxy Switcher Extensions

- Firefox: [FoxyProxy Standard](https://addons.mozilla.org/en-US/firefox/addon/foxyproxy-standard/)
- Chrome/Edge: [SwitchyOmega](https://chrome.google.com/webstore/detail/proxy-switchyomega/)

These let you quickly switch between proxied and direct connections.

---

## Step 7 — Install the MITM CA Certificate

The proxy decrypts HTTPS traffic locally using a generated Certificate Authority. Your browser
must trust this CA certificate or it will show security warnings on every site.

The CA is generated automatically at `ca/ca.crt` on the first run.

The proxy attempts to install the CA automatically at startup. Check the log:
- `MITM CA is already trusted.` — nothing to do.
- `CA certificate installed.` — restart your browser.
- `Auto-install failed.` — follow the manual steps below.

### Windows (Manual)

1. Double-click `ca/ca.crt`.
2. Click **Install Certificate**.
3. Choose **Current User**.
4. Select **Place all certificates in the following store** → **Browse** → **Trusted Root Certification Authorities**.
5. Click **Next** → **Finish** → **Yes** on the security prompt.
6. Fully close and reopen your browser.

### macOS (Manual)

1. Double-click `ca/ca.crt` — it opens in Keychain Access.
2. Find the **MasterHttpRelayVPN** certificate in the login keychain.
3. Double-click it → expand **Trust** → set **When using this certificate** to **Always Trust**.
4. Close and enter your password.
5. Restart your browser.

### Linux — Debian / Ubuntu (Manual)

```bash
sudo cp ca/ca.crt /usr/local/share/ca-certificates/masterhttp-relay.crt
sudo update-ca-certificates
```

Restart your browser.

### Linux — RHEL / Fedora / CentOS (Manual)

```bash
sudo cp ca/ca.crt /etc/pki/ca-trust/source/anchors/masterhttp-relay.crt
sudo update-ca-trust extract
```

### Firefox (All Platforms)

Firefox uses its own certificate store separate from the OS:

1. Settings → Privacy & Security → Certificates → **View Certificates**.
2. **Authorities** tab → **Import**.
3. Select `ca/ca.crt`.
4. Check **Trust this CA to identify websites** → OK.
5. Restart Firefox.

Or run the auto-install command:

```bash
python main.py --install-cert
```

---

## Step 8 — Verify It Works

1. With the proxy running and your browser configured, visit `https://example.com`.
2. The page should load without certificate errors.
3. The proxy log should show relay activity.

---

## One-Command Quick Start (Windows / Linux / macOS)

The launcher scripts automate Steps 1–5:

**Windows:**
```cmd
start.bat
```

**Linux / macOS:**
```bash
chmod +x start.sh
./start.sh
```

These scripts:
1. Create a Python virtual environment (`.venv`).
2. Install all requirements.
3. Run `python setup.py` if `config.json` is missing.
4. Start `python main.py`.

---

## Updating the Relay

If you pull a new version of `Code.gs` from the repository:

1. Open [script.google.com](https://script.google.com), find your project.
2. Replace the code with the new version.
3. Click **Deploy** → **New deployment** (a new version, not editing the old one).
4. Copy the new Deployment ID.
5. Update `script_id` in `config.json`.
6. Restart the proxy.

---

## Finding the Fastest Google IP

If your current `google_ip` is blocked or slow:

```bash
python main.py --scan
```

The scanner probes 27 candidate Google frontend IPs and prints a latency table:

```
IP                   LATENCY      STATUS
-------------------- ------------ -------------------------
216.239.32.120          42ms   OK
216.239.34.120          45ms   OK
...

Recommended: Set "google_ip": "216.239.32.120" in config.json
```

Update `config.json` and restart.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Config not found` | No `config.json` present | Run `python setup.py` or copy from example |
| Certificate errors in browser | CA not installed | Follow Step 7 |
| `unauthorized` from relay | `auth_key` mismatch | Ensure `auth_key` in `config.json` equals `AUTH_KEY` in `Code.gs` |
| `502 Bad JSON` | Wrong `script_id` or Apps Script quota exhausted | Verify `script_id`; create a new deployment after editing `Code.gs`; wait for quota reset |
| Connection timeout | `google_ip` blocked | Run `--scan` to find a reachable IP |
| Slow browsing | Single deployment bottleneck | Deploy `Code.gs` to multiple projects and use `script_ids` array |
| YouTube videos don't play | SafeSearch enforcement on direct path | Set `"youtube_via_relay": true` |
| Telegram on SOCKS5 not working | SOCKS5 resolves hostnames to IPs, bypassing relay | Use HTTP proxy (`127.0.0.1:8085`) for Telegram instead |
| Chrome still shows errors after cert install | Chrome caches certs | Completely close all Chrome processes (check Task Manager) then reopen |
| `No Google IPs reachable` from `--scan` | All Google IPs blocked or network issue | Check your network; try from a different connection |
