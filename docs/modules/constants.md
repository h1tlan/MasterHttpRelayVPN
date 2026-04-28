# Module: `src/constants.py`

**Role:** Central repository for all tunable constants shared across the project. Values here
are chosen as safe defaults; most can be overridden via `config.json` where noted.

---

## Version

```python
__version__ = "1.1.0"
```

---

## Size Caps

| Constant | Value | Config Override | Description |
|----------|-------|----------------|-------------|
| `MAX_REQUEST_BODY_BYTES` | 100 MB | — | Maximum inbound browser request body size |
| `MAX_RESPONSE_BODY_BYTES` | 200 MB | `max_response_body_bytes` | Maximum relay response body after decoding |
| `MAX_HEADER_BYTES` | 64 KB | — | Maximum header block size |

---

## Timeouts

| Constant | Value | Config Override | Description |
|----------|-------|----------------|-------------|
| `CLIENT_IDLE_TIMEOUT` | 120 s | — | Idle browser connection timeout |
| `RELAY_TIMEOUT` | 25 s | `relay_timeout` | Per-relay request timeout |
| `TLS_CONNECT_TIMEOUT` | 15 s | `tls_connect_timeout` | Outbound TLS connect timeout |
| `TCP_CONNECT_TIMEOUT` | 10 s | `tcp_connect_timeout` | Direct TCP connect timeout |

---

## Google IP Scanner

| Constant | Value | Description |
|----------|-------|-------------|
| `GOOGLE_SCANNER_TIMEOUT` | 4 s | Per-IP probe timeout |
| `GOOGLE_SCANNER_CONCURRENCY` | 8 | Maximum parallel probes |
| `CANDIDATE_IPS` | 27 IPs | Google frontend IPs to probe |

The 27 candidate IPs span ASNs `216.239.x`, `142.250.x`, `172.217.x`, and `34.107.x`.

---

## Response Cache

| Constant | Value | Description |
|----------|-------|-------------|
| `CACHE_MAX_MB` | 50 MB | Maximum in-memory cache size |
| `CACHE_TTL_STATIC_LONG` | 3600 s | TTL for images and fonts |
| `CACHE_TTL_STATIC_MED` | 1800 s | TTL for CSS and JavaScript |
| `CACHE_TTL_MAX` | 86400 s | Hard cap on any explicit `max-age` |

---

## HTTP/1.1 Connection Pool

| Constant | Value | Description |
|----------|-------|-------------|
| `POOL_MAX` | 50 | Maximum pool size |
| `POOL_MIN_IDLE` | 15 | Minimum idle connections maintained |
| `CONN_TTL` | 45 s | Connection lifetime before replacement |
| `SEMAPHORE_MAX` | 50 | Maximum concurrent outbound relay calls |
| `WARM_POOL_COUNT` | 30 | Pre-opened connections at startup |

---

## Batch Windows

| Constant | Value | Description |
|----------|-------|-------------|
| `BATCH_WINDOW_MICRO` | 5 ms | First batch collection window |
| `BATCH_WINDOW_MACRO` | 50 ms | Extended window under high load |
| `BATCH_MAX` | 50 | Maximum items per batch |

---

## Fan-Out Relay

| Constant | Value | Description |
|----------|-------|-------------|
| `SCRIPT_BLACKLIST_TTL` | 600 s | Blacklist duration for failing script IDs |

---

## SNI Rotation Pool

```python
FRONT_SNI_POOL_GOOGLE = (
    "www.google.com",
    "mail.google.com",
    "accounts.google.com",
)
```

Google-owned SNIs that share the same edge IPs. Used to rotate the TLS SNI on each new
outbound connection, avoiding a static `"always www.google.com"` pattern detectable by DPI.

**Design note:** `www.google.com` and `mail.google.com` have been observed to have full
bandwidth through Google's edge. Other Google subdomains may have DPI shaping applied
at ~16 KB/s and are commented out in the pool.

---

## Per-Host Statistics

| Constant | Value | Description |
|----------|-------|-------------|
| `STATS_LOG_INTERVAL` | 300 s | How often to log per-host totals |
| `STATS_LOG_TOP_N` | 10 | How many hosts to include in each log entry |

---

## Google Routing Rules

### `GOOGLE_DIRECT_EXACT_EXCLUDE`

Google subdomains that must use the MITM relay path (not the fast direct SNI tunnel):
- `gemini.google.com`, `aistudio.google.com`, `notebooklm.google.com`, `labs.google.com`
- `meet.google.com`
- `accounts.google.com`, `ogs.google.com`
- `mail.google.com`, `calendar.google.com`, `drive.google.com`, `docs.google.com`
- `chat.google.com`, `photos.google.com`, `maps.google.com`
- `myaccount.google.com`, `contacts.google.com`, `classroom.google.com`, `keep.google.com`
- `play.google.com`, `translate.google.com`, `assistant.google.com`, `lens.google.com`

### `GOOGLE_DIRECT_SUFFIX_EXCLUDE`

Suffix pattern: `.meet.google.com` (any subdomain of Meet).

### `GOOGLE_DIRECT_ALLOW_EXACT`

Google subdomains that are preferred for the direct SNI tunnel:
- `www.google.com`, `google.com`, `safebrowsing.google.com`

### `GOOGLE_DIRECT_ALLOW_SUFFIXES`

Currently empty — all suffix-based allow rules go through the exclude list.

---

## Google Domain Detection

```python
GOOGLE_OWNED_SUFFIXES = (
    ".google.com", ".google.co",
    ".googleapis.com", ".gstatic.com",
    ".googleusercontent.com",
)

GOOGLE_OWNED_EXACT = frozenset({
    "google.com", "gstatic.com", "googleapis.com",
})
```

Used by `ProxyServer` to identify when a request is targeting a Google property and apply
the corresponding routing rules.

---

## SNI-Rewrite Suffixes

```python
SNI_REWRITE_SUFFIXES = (
    "youtube.com", "youtu.be", "youtube-nocookie.com",
    "ytimg.com", "ggpht.com", "gvt1.com", "gvt2.com",
    "doubleclick.net", "googlesyndication.com", "googleadservices.com",
    "google-analytics.com", "googletagmanager.com", "googletagservices.com",
    "fonts.googleapis.com", "script.google.com",
)
```

Hosts matching these suffixes are routed through a direct TLS tunnel to `google_ip` with the
SNI rewritten to `front_domain` (instead of the actual hostname). This bypasses DPI that
blocks the real domain name while still reaching the correct Google infrastructure.

YouTube-specific note: `youtube_via_relay: true` in config moves YouTube to the full MITM
relay path instead, which avoids SafeSearch enforcement issues.

---

## Trace Host Suffixes

```python
TRACE_HOST_SUFFIXES = (
    "chatgpt.com", "openai.com",
    "gemini.google.com", "google.com",
    "cloudflare.com", "challenges.cloudflare.com",
    "turnstile",
)
```

Extra debug logging is emitted for requests to these hosts, useful for diagnosing CAPTCHA and
fingerprinting issues.

---

## File Extension Heuristics

### `STATIC_EXTS`

Extensions used to assign longer cache TTLs:
`.css`, `.js`, `.mjs`, `.woff`, `.woff2`, `.ttf`, `.eot`,
`.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.svg`, `.ico`,
`.mp3`, `.mp4`, `.webm`, `.wasm`, `.avif`

### `LARGE_FILE_EXTS`

Extensions that trigger parallel range downloads (when the file also exceeds
`chunked_download_min_size`):
`.bin`, `.zip`, `.tar`, `.gz`, `.bz2`, `.xz`, `.7z`, `.rar`,
`.exe`, `.msi`, `.dmg`, `.deb`, `.rpm`, `.apk`,
`.iso`, `.img`,
`.mp4`, `.mkv`, `.avi`, `.mov`, `.webm`,
`.mp3`, `.flac`, `.wav`, `.aac`,
`.pdf`, `.doc`, `.docx`, `.ppt`, `.pptx`,
`.wasm`

---

## Stateful and Uncacheable Header Names

### `STATEFUL_HEADER_NAMES`

Request headers that indicate the request should skip batching and GET coalescing:
`cookie`, `authorization`, `proxy-authorization`, `origin`, `referer`,
`if-none-match`, `if-modified-since`, `cache-control`, `pragma`

### `UNCACHEABLE_HEADER_NAMES`

Request headers that prevent the response from being stored in `ResponseCache`:
`cookie`, `authorization`, `proxy-authorization`, `range`,
`if-none-match`, `if-modified-since`, `cache-control`, `pragma`
