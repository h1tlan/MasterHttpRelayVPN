# Google Apps Script Relay

This document covers everything you need to know about the Apps Script component of
MasterHttpRelayVPN — how it works, how to deploy it, how to configure it, and how to
maintain it.

---

## What Is the Apps Script Relay?

The relay is a Google Apps Script **web app** (`apps_script/Code.gs`) deployed to your
Google account. It acts as a server-side HTTP proxy running inside Google's infrastructure.

When the local Python proxy receives a browser request, it:
1. Serialises the request as a JSON object.
2. POSTs that JSON to the Apps Script deployment URL.
3. Apps Script fetches the real target URL using Google's `UrlFetchApp` API.
4. The response is encoded as JSON and returned to the Python proxy.
5. The proxy decodes the JSON, decompresses the body, and sends it back to the browser.

Because the TLS connection from the Python proxy to Google uses `www.google.com` as the SNI,
and the actual host inside the tunnel is `script.google.com`, network filters that only inspect
the TLS SNI see what appears to be normal Google traffic.

---

## Architecture of `Code.gs`

```
doPost(e)
├── Parse JSON body
├── Validate req.k == AUTH_KEY → reject if mismatch
├── if Array.isArray(req.q)
│   └── _doBatch(req.q)
│       └── UrlFetchApp.fetchAll([...]) ← parallel fetches
└── else
    └── _doSingle(req)
        └── UrlFetchApp.fetch(url, opts)
```

### Request Modes

**Single mode** — one URL per call:
```
POST /macros/s/{DEPLOYMENT_ID}/exec
{ "k": "secret", "m": "GET", "u": "https://example.com/", "h": {...} }
```

**Batch mode** — multiple URLs per call, fetched in parallel:
```
POST /macros/s/{DEPLOYMENT_ID}/exec
{ "k": "secret", "q": [ {URL_A}, {URL_B}, {URL_C} ] }
```

Batch mode is preferred because `UrlFetchApp.fetchAll()` runs all fetches concurrently inside
Google's data center, resulting in significantly lower total latency for pages with many
sub-resources.

---

## Deployment Instructions

### Initial Deployment

1. Open [https://script.google.com](https://script.google.com).
2. Click **New project**.
3. Delete all default code.
4. Copy the entire content of `apps_script/Code.gs` and paste it.
5. Change `AUTH_KEY`:
   ```javascript
   const AUTH_KEY = "your-strong-secret-here";
   ```
6. Click **Deploy** → **New deployment**.
7. Select **Web app** as the type.
8. Configure:
   - Execute as: **Me**
   - Who has access: **Anyone**
9. Click **Deploy** and authorize when prompted.
10. **Copy the Deployment ID** (the long string starting with `AKfycb...`).
11. Paste it as `script_id` in `config.json`.

### After Editing Code

Every time you update `Code.gs`, you must create a **new deployment**:
1. Click **Deploy** → **New deployment** (not "Manage deployments" → edit the existing one).
2. Copy the new Deployment ID.
3. Update `script_id` in `config.json`.
4. Restart the proxy.

Simply saving the code file does not update the live endpoint — Apps Script deployments are
version-pinned.

---

## Load Balancing With Multiple Deployments

Each Apps Script deployment has a quota of approximately **20,000 executions per 24 hours**.
High-usage users can deploy `Code.gs` to multiple projects and use all their IDs:

1. Repeat the deployment steps above for 2–5 different Apps Script projects.
2. Each project can use a different Google account if needed (but the `AUTH_KEY` must be
   the same in all of them).
3. Set `script_ids` (an array) in `config.json`:
   ```json
   {
     "script_ids": [
       "AKfycbxDEPLOYMENT_ID_1",
       "AKfycbxDEPLOYMENT_ID_2",
       "AKfycbxDEPLOYMENT_ID_3"
     ],
     "auth_key": "your-strong-secret-here"
   }
   ```
4. The Python proxy distributes requests round-robin across all deployments.
5. A deployment that fails repeatedly is temporarily blacklisted for 10 minutes
   (`SCRIPT_BLACKLIST_TTL`) before being retried.

---

## Authentication

The `AUTH_KEY` constant in `Code.gs` and the `auth_key` value in `config.json` must match
exactly (case-sensitive). The key is transmitted inside the encrypted TLS-HTTPS connection and
is never visible in plaintext.

If the keys do not match, Apps Script returns:
```json
{ "e": "unauthorized" }
```

The Python proxy logs this as an error and returns a 502 to the browser.

**Generating a strong key:**
```python
import secrets
print(secrets.token_urlsafe(32))
# Example: kP9mXqR7vLwYnZsT4uB8cD1aE6fGhJo5...
```

The interactive setup wizard (`python setup.py`) does this automatically.

---

## Request and Response Schema

### Single Request

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `k` | string | yes | Auth key |
| `m` | string | yes | HTTP method (`GET`, `POST`, `PUT`, etc.) |
| `u` | string | yes | Target URL (must start with `http://` or `https://`) |
| `h` | object | no | Headers to forward (key-value pairs) |
| `b` | string | no | Base64-encoded request body |
| `ct` | string | no | Content-Type for the request body |
| `r` | boolean | no | Follow redirects (default `true`) |

### Single Response

| Field | Type | Description |
|-------|------|-------------|
| `s` | integer | HTTP status code |
| `h` | object | Response headers |
| `b` | string | Base64-encoded response body |
| `e` | string | Error message (only present on failure) |

### Batch Request

```json
{
  "k": "<AUTH_KEY>",
  "q": [
    { "m": "GET", "u": "https://example.com/style.css", "h": {} },
    { "m": "GET", "u": "https://example.com/script.js",  "h": {} }
  ]
}
```

`q` is an array of item objects; each item has the same fields as a single request, except
no `k` field (the key is top-level only).

### Batch Response

```json
{
  "q": [
    { "s": 200, "h": { "content-type": "text/css" }, "b": "<base64>" },
    { "s": 200, "h": { "content-type": "text/javascript" }, "b": "<base64>" }
  ]
}
```

Responses are returned in the **same order** as the request items. Entries that fail have
`{ "e": "<error message>" }` instead of `s`/`h`/`b`.

---

## Header Handling

### Skipped Headers

The following headers are **stripped** before forwarding to the target URL (they are managed
by `UrlFetchApp` internally and cannot be overridden):

```javascript
const SKIP_HEADERS = {
  host: 1, connection: 1, "content-length": 1,
  "transfer-encoding": 1, "proxy-connection": 1, "proxy-authorization": 1,
  "priority": 1, te: 1,
};
```

### Preserved Headers

Browser capability headers (`sec-ch-ua-*`, `sec-fetch-*`, etc.) are intentionally kept.
Some Google applications (notably Google Meet) use these for browser fingerprinting and
will fail if they are missing.

---

## Quotas and Limits

| Limit | Value | Notes |
|-------|-------|-------|
| Executions per deployment/day | ~20,000 | Resets at midnight Pacific Time |
| `UrlFetchApp.fetch` calls | Counts toward executions | 1 per single request |
| `UrlFetchApp.fetchAll` batch size | Up to 50 URLs | Counts as 1 execution |
| Max URL response size | ~50 MB | Apps Script internal limit |
| Execution time per call | 30 seconds | Google hard limit on web app execution time |

When the daily quota is exhausted, Apps Script returns an HTML error page (not JSON). The
Python proxy detects this and returns a `502 Bad JSON` error to the browser with a log message.
The quota resets at midnight Pacific Time (UTC-8 / UTC-7 in DST):

| Region | Quota Reset Time |
|--------|-----------------|
| Pacific (PST) | Midnight |
| UTC | 08:00 |
| Iran (IRST) | 11:30 |
| India (IST) | 13:30 |

Use multiple deployments (see above) to increase your effective daily capacity.

---

## Verifying the Deployment

To check that your deployment is live and responding:

```bash
curl -s "https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec"
```

A healthy deployment returns an HTML page ("Welcome"). A broken or wrong ID may return a 404
or redirect to the Apps Script dashboard.

To test authentication:

```bash
curl -s -X POST \
  -H "Content-Type: application/json" \
  -d '{"k":"your-auth-key","m":"GET","u":"https://httpbin.org/get","h":{}}' \
  "https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec"
```

A successful response looks like:
```json
{ "s": 200, "h": { ... }, "b": "eyJ..." }
```

---

## Security Notes

- The deployment URL is public. Anyone who discovers it and knows your `AUTH_KEY` can use
  your relay quota. Keep `AUTH_KEY` secret.
- Apps Script executes as your Google account. It can access your Google services if you
  grant additional OAuth scopes. The default deployment needs only `UrlFetchApp` which
  makes external HTTP calls. Do not grant extra permissions unless needed.
- The Apps Script deployment runs on Google's servers. All target-URL traffic originates
  from Google's IP ranges, not yours. This is the mechanism that makes domain fronting work.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| `"e": "unauthorized"` | `AUTH_KEY` mismatch | Ensure exact match between `Code.gs` `AUTH_KEY` and `config.json` `auth_key` |
| `502 Bad JSON` | Wrong Deployment ID; quota exhausted; code edited but not re-deployed | Verify `script_id`; create a new deployment; wait for quota reset |
| `"e": "bad url"` | URL in request doesn't start with `http://` or `https://` | Internal proxy bug; report the site URL |
| Proxy slow after many requests | Single deployment quota nearing limit | Add more `script_ids` for load balancing |
| Apps Script returns HTML login page | Deployment set to "Only me" instead of "Anyone" | Re-deploy with "Who has access: Anyone" |
