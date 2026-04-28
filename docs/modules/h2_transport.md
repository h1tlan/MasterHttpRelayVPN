# Module: `src/h2_transport.py`

**Role:** HTTP/2 multiplexed transport for the Apps Script relay. Maintains a single persistent
TLS connection to Google's edge and runs many concurrent requests as independent HTTP/2 streams.

**Requires:** `pip install h2`

---

## Motivation

HTTP/1.1 requires one connection per concurrent request. Even with connection pooling, opening
30+ TLS connections to `google_ip:443` is expensive in terms of handshake latency and file
descriptors.

HTTP/2 multiplexes many logical streams over a single TCP+TLS connection:

| Approach | Connections | Concurrent requests | TLS handshakes |
|----------|-------------|--------------------|-|
| HTTP/1.1 pool (30 conns) | 30 | 30 | 30 |
| HTTP/2 (this module) | 1 | 100+ | 1 |

The `h2` library handles the HTTP/2 framing and flow control. This module wraps it with asyncio
primitives so each in-flight stream becomes an `asyncio.Event`-awaitable coroutine.

---

## Classes

### `_StreamState`

```python
class _StreamState:
    status: int                   # 0 until HEADERS frame arrives
    headers: dict[str, str]       # response headers
    data: bytearray               # accumulated DATA frames
    done: asyncio.Event           # set when stream ends (HEADERS + all DATA)
    error: str | None             # set on RST_STREAM or protocol error
```

One instance per in-flight HTTP/2 stream. Created by `H2Transport.request()` and populated
by `_read_loop()`.

---

### `H2Transport`

#### `H2Transport(connect_host, sni_host, verify_ssl=True, sni_hosts=None)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `connect_host` | str | IP address to connect to (e.g. `216.239.38.120`) |
| `sni_host` | str | Default TLS SNI hostname |
| `verify_ssl` | bool | Verify the server certificate |
| `sni_hosts` | list[str] or None | Optional SNI rotation pool |

Does not open any connection at construction time — the connection is lazy (opened on first call
to `request()`).

---

#### `async request(method, url, headers, body) → tuple[int, dict, bytes]`

Send one request as an HTTP/2 stream on the shared connection.

1. Ensures the connection is open (`_ensure_connected()`).
2. Encodes the request as HTTP/2 HEADERS + DATA frames.
3. Assigns a stream ID and stores a `_StreamState`.
4. Awaits `stream_state.done`.
5. Follows 301/302/307/308 redirects by issuing a new stream.
6. Decompresses the body with `codec.decode()`.
7. Returns `(status, headers, body)`.

Raises `Exception` on connection error, stream reset, or timeout.

---

#### `async close() → None`

Sends an HTTP/2 GOAWAY frame and closes the TLS connection.

---

#### `async _ensure_connected() → None`

Opens the TLS connection and starts the `_read_loop` background task if not already connected.
Handles reconnection throttling with `_reconnect_after` (back-off).

---

#### `async _read_loop() → None`

Background coroutine that runs as long as the connection is alive. Reads bytes from the TLS
socket, feeds them to the `h2.Connection` state machine, and dispatches events:

| Event | Action |
|-------|--------|
| `ResponseReceived` | Sets `stream.status` and `stream.headers` |
| `DataReceived` | Appends to `stream.data`; sends `WINDOW_UPDATE` |
| `StreamEnded` | Sets `stream.done` event |
| `StreamReset` | Sets `stream.error` and signals `done` |
| `WindowUpdated` | Signals the sender to flush pending data |
| `ConnectionTerminated` | Closes the connection, signals all pending streams as failed |
| `SettingsAcknowledged` | No-op |

---

## Connection Lifecycle

```
request() called
    │
    ├── _conn is None or not connected?
    │   yes → _ensure_connected()
    │         │
    │         ├── Open asyncio TCP+TLS connection to connect_host:443
    │         │   (SNI rotated round-robin from _sni_hosts)
    │         │
    │         ├── Initialize h2.Connection
    │         │   send client PREFACE + SETTINGS
    │         │   await server SETTINGS
    │         │
    │         └── Start _read_loop() background task
    │
    └── Send HEADERS frame (+ DATA frame if body exists)
        await stream_state.done
        return decoded response
```

---

## Configuration

`H2Transport` does not read `config.json` directly — it is instantiated by `DomainFronter` with
the relevant values extracted from the config.

Constants in `h2_transport.py`:

| Constant | Value | Description |
|----------|-------|-------------|
| `_PORT` | `443` | Always TLS |
| `_RECONNECT_THROTTLE` | 5 s | Minimum interval between reconnect attempts |
| `_MAX_REDIRECT` | 5 | Maximum redirect hops per request |

---

## Error Handling

- On any connection error inside `_read_loop`, all pending `_StreamState` objects are marked
  with `error = "connection lost"` and their `done` events are set, unblocking all waiting
  `request()` calls.
- `DomainFronter` monitors H2 failure counts and disables H2 after repeated errors, falling
  back to the HTTP/1.1 pool.

---

## Availability Check

```python
from h2_transport import H2_AVAILABLE
if H2_AVAILABLE:
    transport = H2Transport(...)
```

`H2_AVAILABLE` is `True` only when `import h2.connection` succeeds. The `h2` package can be
installed with `pip install h2>=4.1.0`.
