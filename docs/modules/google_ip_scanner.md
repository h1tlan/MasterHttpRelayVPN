# Module: `src/google_ip_scanner.py`

**Role:** Scans a list of candidate Google frontend IP addresses to find the fastest reachable
one for use as `google_ip` in the configuration.

---

## Purpose

The proxy connects to a specific Google edge IP (`google_ip`) on port 443 for all relay traffic.
Different IPs have different latencies depending on your network location and which IPs your ISP
routes efficiently. Some IPs may be blocked entirely on certain networks.

The scanner:
1. Probes 27 candidate IPs in parallel.
2. Measures round-trip latency for each.
3. Prints a formatted results table.
4. Recommends the fastest reachable IP.

---

## Usage

```bash
python main.py --scan
```

Or programmatically:

```python
from google_ip_scanner import scan_sync
ok = scan_sync("www.google.com")
```

---

## Candidate IPs

The 27 candidate IPs are defined in `constants.CANDIDATE_IPS` and span multiple Google ASNs
and geographic regions:

| ASN prefix | Range | Notes |
|-----------|-------|-------|
| `216.239.3x.120` | Four IPs | Google Fiber / core |
| `142.250.*` | Fourteen IPs | Google's main CDN |
| `172.217.*` | Eight IPs | Google CDN (older) |
| `34.107.*` | One IP | Google Cloud region |

---

## Classes

### `ProbeResult`

```python
@dataclass
class ProbeResult:
    ip: str
    latency_ms: int | None
    error: str | None

    @property
    def ok(self) -> bool: ...
```

| Field | Description |
|-------|-------------|
| `ip` | The IP address that was probed |
| `latency_ms` | Round-trip time in milliseconds; `None` on failure |
| `error` | Human-readable error message; `None` on success |
| `ok` | `True` when `latency_ms` is not `None` |

---

## Functions

### `async _probe_ip(ip, sni, semaphore, timeout) → ProbeResult`

Probe a single IP address:
1. Open a TLS connection to `ip:443` with SNI set to `sni`.
2. Send `HEAD / HTTP/1.1\r\nHost: {sni}\r\nConnection: close\r\n\r\n`.
3. Read up to 256 bytes of the response.
4. Check that the response starts with `HTTP/`.
5. Record elapsed time.

Certificate verification is **disabled** for the scanner (the goal is reachability + latency,
not security). Errors are caught and returned as `ProbeResult.error` strings:

| Error type | `error` string |
|-----------|---------------|
| `asyncio.TimeoutError` | `"timeout"` |
| `ConnectionRefusedError` | `"connection refused"` |
| `ConnectionResetError` | `"connection reset"` |
| `OSError` | `"network error: {strerror}"` |
| Any other exception | `"probe failed: {ExceptionType}"` |

---

### `async run(front_domain: str) → bool`

Scan all `CANDIDATE_IPS` and display results.

1. Create `asyncio.Semaphore(GOOGLE_SCANNER_CONCURRENCY)` (default: 8 parallel probes).
2. Launch all probe tasks with `asyncio.gather`.
3. Sort results: reachable first (by ascending latency), then unreachable (by error).
4. Print results table:
   ```
   IP                   LATENCY      STATUS
   -------------------- ------------ -------------------------
   216.239.32.120          42ms   OK
   142.250.80.142       —            timeout
   ```
5. Print top 3 fastest IPs.
6. Print recommended `google_ip` setting.

Returns `True` if at least one IP is reachable, `False` if none are.

---

### `scan_sync(front_domain: str) → bool`

Synchronous wrapper around `run()` for use from non-async code.

```python
def scan_sync(front_domain: str) -> bool:
    try:
        return asyncio.run(run(front_domain))
    except KeyboardInterrupt:
        print("\nScan interrupted by user.")
        return False
    except Exception as e:
        log.error(f"Scan failed: {e}")
        return False
```

---

## Scanner Constants (from `constants.py`)

| Constant | Value | Description |
|----------|-------|-------------|
| `GOOGLE_SCANNER_TIMEOUT` | 4 s | Timeout per IP probe |
| `GOOGLE_SCANNER_CONCURRENCY` | 8 | Max parallel probes |
| `CANDIDATE_IPS` | 27 IPs | Addresses to probe |

---

## Example Output

```
Scanning 27 Google frontend IPs
  SNI: www.google.com
  Timeout: 4s per IP
  Concurrency: 8 parallel probes

IP                   LATENCY      STATUS
-------------------- ------------ -------------------------
216.239.32.120          42ms   OK
216.239.34.120          45ms   OK
216.239.36.120          52ms   OK
216.239.38.120          61ms   OK
142.250.80.142       —            timeout
142.250.179.110         89ms   OK
...

Result: 15 / 27 reachable

Top 3 fastest IPs:
  1. 216.239.32.120 (42ms)
  2. 216.239.34.120 (45ms)
  3. 216.239.36.120 (52ms)

Recommended: Set "google_ip": "216.239.32.120" in config.json
```
