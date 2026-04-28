# Module: `src/lan_utils.py`

**Role:** LAN utilities for detecting local network interfaces and IPv4 addresses, used when
`lan_sharing` is enabled to display the proxy addresses that other devices can connect to.

---

## Design Philosophy

- **Standard library only.** Previous versions used the `netifaces` package which requires a
  C compiler and causes install failures (especially on Windows ARM and Termux). This module
  uses only `socket` and `ipaddress` from the Python stdlib.
- **IPv4 only.** The proxy only listens on IPv4. IPv6 addresses are intentionally excluded to
  keep the output simple and because consumer routers and mobile clients almost universally
  use IPv4 for proxy configuration.

---

## Strategy

IP discovery uses two complementary approaches in order:

1. **UDP connect trick** — A `SOCK_DGRAM` socket is connected to `192.0.2.1:80`
   (TEST-NET-1; no packet is actually sent). The kernel selects the source address from its
   routing table, reliably returning the primary outbound IPv4 address. Works identically on
   Windows, Linux, macOS, and Android/Termux.

2. **Hostname resolution** — `socket.getaddrinfo(hostname, None, AF_INET)` enumerates
   additional IPv4 addresses bound to the host. This catches multi-homed machines (e.g.
   both Wi-Fi and Ethernet active).

---

## Functions

### `get_network_interfaces() → dict[str, list[str]]`

Return a mapping of synthetic interface labels to non-loopback IPv4 address lists.

```python
{
    "primary": ["192.168.1.100"],   # from UDP trick
    "host":    ["10.0.0.5"],        # from hostname resolution (if different)
}
```

Labels are best-effort synthetic names (`"primary"`, `"host"`), not actual interface names
like `eth0` or `en0`.

Loopback addresses (`127.x.x.x`) are filtered out. Duplicates are tracked with a `seen_ips`
set.

---

### `get_lan_ips(port: int = 8085) → list[str]`

Return a deduplicated list of `"ip:port"` strings suitable for display as LAN proxy addresses.

Filters: only includes private and link-local IPv4 addresses (using `ipaddress.IPv4Address.is_private`
and `.is_link_local`). Loopback and unspecified addresses are excluded.

```python
>>> get_lan_ips(8085)
["192.168.1.100:8085"]
```

---

### `log_lan_access(port: int = 8085, socks_port: int | None = None) → None`

Log the LAN-accessible proxy addresses at `INFO` level.

```
• INFO   [LAN     ]  LAN HTTP proxy   : 192.168.1.100:8085
• INFO   [LAN     ]  LAN SOCKS5 proxy : 192.168.1.100:1080
```

Called by `main.py` when `lan_sharing: true`.

---

## Private Helper

### `_primary_ipv4() → str | None`

Returns the system's primary outbound IPv4 address using a connected UDP socket.

```python
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.connect(('192.0.2.1', 80))  # no packet sent
return s.getsockname()[0]      # kernel fills in source address
```

Returns `None` on any `OSError`.
