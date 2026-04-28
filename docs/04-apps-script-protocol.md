# 4. Apps Script relay protocol

This document describes the wire format spoken between the local
proxy ([`src/domain_fronter.py`](../src/domain_fronter.py)) and the
Apps Script relay ([`apps_script/Code.gs`](../apps_script/Code.gs)).
It is a private protocol — there is no version negotiation; both
sides must be deployed together.

## 4.1 Endpoint and transport

- **URL:** `https://script.google.com/macros/s/<deployment-id>/exec`
- **Method:** `POST`
- **Content-Type:** `application/json`
- **Transport:** TLS over the configured Google front-end IP.
  - `Host: script.google.com`
  - `SNI: www.google.com` (rotated; see [`02-architecture.md`](02-architecture.md) §2.1).
- **HTTP version:** HTTP/2 (preferred, ALPN-negotiated) or HTTP/1.1
  fallback.

The `<deployment-id>` is the value the user pastes into `script_id`
or `script_ids` in `config.json`. The proxy will follow exactly
**one** redirect when calling the script: Apps Script publishes
`/macros/s/<id>/exec` which 302-redirects to a versioned `/macros/s/<id>/exec?lib=…`
URL inside the same origin. The proxy probes the `/dev` variant on
startup; if that probe succeeds (no redirect, ~400 ms faster) the
relay calls go straight to it.

## 4.2 Authentication

Every request body must include a top-level `"k"` field equal to
the script's `AUTH_KEY` constant (the password the user pasted into
`Code.gs`). On mismatch, `Code.gs` returns:

```json
{ "e": "unauthorized" }
```

The shared key is set in two places that **must match exactly**:

- `auth_key` in `config.json` (read by `DomainFronter`).
- `AUTH_KEY` in `Code.gs` (read by `doPost`).

`main.py` refuses to start if `auth_key` is unset or one of three
known placeholder values (`""`, `"CHANGE_ME_TO_A_STRONG_SECRET"`,
`"your-secret-password-here"`).

## 4.3 Request envelopes

There are two envelopes. The relay decides which to use based on
the value of `req.q`:

### 4.3.1 Single

```json
{
  "k": "<auth_key>",
  "m": "GET",
  "u": "https://target.example/path?x=1",
  "h": { "User-Agent": "...", "Cookie": "..." },
  "b": "<base64 of request body>",
  "ct": "application/json",
  "r": false
}
```

| Field | Required | Type | Meaning |
|-------|----------|------|---------|
| `k`   | yes | string | Auth key (see §4.2). |
| `m`   | yes | string | HTTP method, lowercased by Apps Script before being passed to `UrlFetchApp`. |
| `u`   | yes | string | Absolute URL. Must start with `http://` or `https://`. |
| `h`   | no  | object | Request headers. Some headers are stripped by `Code.gs.SKIP_HEADERS` (host, connection, content-length, transfer-encoding, proxy-connection, proxy-authorization, priority, te). |
| `b`   | no  | string | Request body, base64-encoded. Empty body ⇒ omit the field. |
| `ct`  | no  | string | Content-Type override; only used when `b` is present. |
| `r`   | no  | bool   | Follow redirects. The proxy always sets `false` so the client sees origin redirects directly. |

The proxy currently only sends *origin-form* request headers; we
strip any user-IP-leaking headers in
`DomainFronter._STRIP_HEADERS` before they reach Apps Script.

### 4.3.2 Batch

```json
{
  "k": "<auth_key>",
  "q": [
    { "m": "GET",  "u": "https://a.example/...", "h": { ... } },
    { "m": "POST", "u": "https://b.example/...", "h": { ... }, "b": "..." },
    ...
  ]
}
```

`q` is an array of single requests *without* their own `k` field.
Apps Script processes them with `UrlFetchApp.fetchAll()`, which
runs all sub-fetches in parallel inside Google's data centers.
Limit per batch: **50** items
(`DomainFronter._batch_max = BATCH_MAX = 50`).

## 4.4 Response envelopes

### 4.4.1 Success — single

```json
{
  "s": 200,
  "h": { "Content-Type": "text/html; charset=utf-8", "Set-Cookie": [...] },
  "b": "<base64 of response body>"
}
```

| Field | Type | Meaning |
|-------|------|---------|
| `s` | int | HTTP status code from the origin server. |
| `h` | object | Response headers. `Set-Cookie` is an array since multiple cookies may be set; everything else is a string. Headers come from `getAllHeaders()` (preferred) or `getHeaders()` fallback. |
| `b` | string | Response body, base64-encoded. May be empty for `204`/`304`. |

### 4.4.2 Success — batch

```json
{
  "q": [
    { "s": 200, "h": { ... }, "b": "..." },
    { "s": 404, "h": { ... }, "b": "" },
    { "e": "bad url" },
    ...
  ]
}
```

The order matches the order of `q` in the request envelope. Items
that failed validation in Apps Script are returned as `{ "e": "..." }`
without `s/h/b`.

### 4.4.3 Error

When `Code.gs` itself fails (auth mismatch, JSON parse error,
internal exception), the response is:

```json
{ "e": "unauthorized" }
{ "e": "bad url" }
{ "e": "<internal exception toString>" }
```

The proxy maps `{ "e": ... }` to a synthetic `502 Bad Gateway`
response with the error string as a brief plain-text body, so the
browser can display it.

## 4.5 Body encoding

All request and response bodies are base64-encoded so that arbitrary
binary payloads can travel inside JSON without escaping issues.
This costs ~33% extra bandwidth on the relay link, which is
acceptable given that:

- Most large traffic is range-parallel-downloaded; chunk overhead is
  amortised.
- Static assets are cached locally for repeat hits.
- HTTP/2 HPACK compression eats most header overhead.

## 4.6 Header handling

### Stripped before sending to Apps Script

`DomainFronter._STRIP_HEADERS` (private, defined inside the file)
removes user-IP-leaking and proxy-internal headers before
forwarding. Notably:

- `x-forwarded-for`, `x-real-ip`, `cf-connecting-ip`,
  `x-forwarded-host`, `x-forwarded-proto`
- `forwarded`
- `via`, `proxy-connection`, `proxy-authorization`

This protects the user's real IP from being announced to the origin.

### Stripped by Apps Script (`SKIP_HEADERS`)

`Code.gs` removes hop-by-hop and protocol-control headers before
calling `UrlFetchApp.fetch`:

```
host, connection, content-length, transfer-encoding,
proxy-connection, proxy-authorization, priority, te
```

Browser capability headers (`sec-ch-ua*`, `sec-fetch-*`) are
deliberately preserved — modern apps (notably Google Meet) use
them for browser gating.

## 4.7 Method support

`UrlFetchApp.fetch` supports `GET`, `POST`, `PUT`, `DELETE`,
`PATCH`, `HEAD`. It **does not support `OPTIONS`** — preflight
requests are answered locally by `ProxyServer._cors_preflight_response`
without ever reaching Apps Script.

## 4.8 Limits

| Bound | Source | Notes |
|-------|--------|-------|
| Max URL length | `UrlFetchApp` ≈ 2048 chars | The proxy shortens overly long X / Twitter API GraphQL URLs before relaying. |
| Max response body | 50 MB on Apps Script | Quotas vary by account type; the proxy treats failures as transient. |
| Max requests / 24h | ~20,000 / deployment | See [Apps Script quotas](https://developers.google.com/apps-script/guides/services/quotas). Multiple deployments stack additively (use `script_ids`). |
| Max time per `UrlFetchApp.fetch` | 60 s | The proxy's own `relay_timeout` (default 25 s) is tighter to free up pool slots. |
| Max items per `fetchAll` batch | 50 | Hard-capped client-side via `BATCH_MAX`. |

## 4.9 Wire example

A minimal `curl` showing what the relay accepts (handy for
debugging):

```bash
KEY="my-secret-password"
SID="AKfycbx..."   # Deployment ID

curl -sS \
  --resolve script.google.com:443:216.239.38.120 \
  -H "Content-Type: application/json" \
  -d "{
    \"k\": \"$KEY\",
    \"m\": \"GET\",
    \"u\": \"https://example.com/\",
    \"h\": { \"User-Agent\": \"curl-debug\" }
  }" \
  "https://script.google.com/macros/s/$SID/exec"
```

To replicate the proxy's exact transport (TLS to Google's edge with
`SNI=www.google.com`, then `Host: script.google.com`), you'd need a
custom client; `curl --resolve` is the closest off-the-shelf
approximation and is good enough for protocol-level debugging.

## 4.10 Versioning and forward compatibility

The protocol is intentionally minimal so the on-the-wire shape can
remain stable while internals evolve. If you change the JSON shape,
you must:

1. Update `Code.gs` and re-deploy. **A new deployment** (not just
   editing the saved code) is required for `script.google.com` to
   serve the new version.
2. Update the corresponding constants and serialization helpers in
   `DomainFronter` (`_build_payload`, `_split_raw_response`,
   `_relay_batch`).

Backward compatibility for in-flight users matters because the
script ID is what they paste into `config.json` — breaking the
protocol forces them to redeploy. Practically, this means: if you
must change the shape, accept *both* the old and new shapes for at
least one release before removing the old path.
