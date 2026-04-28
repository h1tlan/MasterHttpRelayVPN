# Module: `src/logging_utils.py`

**Role:** Pretty, column-aligned, ANSI-colored logging for MasterHttpRelayVPN. Provides a custom
`logging.Formatter`, a color auto-detection system, and a startup banner printer. Zero extra
dependencies — uses only the Python standard library.

---

## Functions

### `configure(level: str = "INFO", *, stream=None) → None`

Install the `PrettyFormatter` on the root `logging` logger.

- Safe to call multiple times; replaces prior handlers installed by this function without
  disturbing unrelated handlers.
- Installs `_AsyncioNoiseFilter` on the `asyncio` logger to suppress benign TLS EOF warnings.
- `stream` defaults to `sys.stderr`.

```python
from logging_utils import configure
configure("DEBUG")
```

---

### `print_banner(version: str, *, stream=None) → None`

Print the startup banner with automatic color support detection:

```
──────────────────────────────────────────────────────
  MasterHttpRelayVPN  ·  Domain-Fronted Apps Script Relay · v1.1.0
──────────────────────────────────────────────────────
```

Color is applied when the stream is a TTY and ANSI is supported (see `_supports_color`).

---

## Classes

### `PrettyFormatter(logging.Formatter)`

Column-aligned log formatter that produces lines like:

```
12:34:56.789  • INFO   [Proxy   ]  Relay OK 200 example.com
12:34:56.800  ! WARN   [MITM    ]  CA not trusted — attempting install
12:34:56.901  ✕ ERROR  [Fronter ]  Relay timeout for example.com
```

Format: `{time}  {level_glyph} {level_label}  [{component}]  {message}`

#### `PrettyFormatter(*, use_color: bool)`

| Parameter | Description |
|-----------|-------------|
| `use_color` | When `True`, ANSI escape codes are applied to time, level, and component fields |

---

### `_AsyncioNoiseFilter(logging.Filter)`

Suppresses the following benign asyncio warning that appears when wrapping streams in TLS:
```
returning true from eof_received() has no effect when using ssl
```

This originates in Python's own `StreamReaderProtocol` and cannot be fixed at the application
level.

---

## Color System

### `_supports_color(stream) → bool`

Returns `True` when ANSI color output is appropriate:

| Condition | Result |
|-----------|--------|
| `NO_COLOR` env var set | `False` |
| `DFT_NO_COLOR=1` env var set | `False` |
| `FORCE_COLOR` or `DFT_FORCE_COLOR` env var set | `True` |
| Stream has no `isatty` method or returns `False` | `False` |
| Linux/macOS TTY | `True` |
| Windows: ANSI VT successfully enabled via `kernel32` | `True` |
| Windows: VT not available | `False` |

---

## ANSI Palette

Color codes used (8-bit / truecolor compatible):

| Name | Code | Used For |
|------|------|---------|
| `FG_GRAY` | `\x1b[38;5;245m` | Timestamps, dim text |
| `FG_BLUE` | `\x1b[38;5;39m` | Proxy component |
| `FG_CYAN` | `\x1b[38;5;45m` | Main component |
| `FG_GREEN` | `\x1b[38;5;42m` | INFO level |
| `FG_YELLOW` | `\x1b[38;5;214m` | WARNING level |
| `FG_RED` | `\x1b[38;5;203m` | ERROR level |
| `FG_MAGENTA` | `\x1b[38;5;177m` | CRITICAL level, Cert component |
| `FG_PURPLE` | `\x1b[38;5;141m` | Fronter component |
| `FG_TEAL` | `\x1b[38;5;80m` | H2 component |
| `FG_ORANGE` | `\x1b[38;5;208m` | MITM component |

---

## Log Levels and Glyphs

| Level | Glyph | Style |
|-------|-------|-------|
| `DEBUG` | `·` | Dim gray |
| `INFO` | `•` | Green |
| `WARNING` | `!` | Bold yellow |
| `ERROR` | `✕` | Bold red |
| `CRITICAL` | `✕` | Bold magenta |

---

## Component Colors

Each component name gets a consistent color to make log scanning easier:

| Component | Color |
|-----------|-------|
| `Main` | Cyan |
| `Proxy` | Blue |
| `Fronter` | Purple |
| `H2` | Teal |
| `MITM` | Orange |
| `Cert` | Magenta |
| Any other | Gray |

---

## Disabling Colors

```bash
# Option 1: Standard NO_COLOR convention
NO_COLOR=1 python main.py

# Option 2: Project-specific
DFT_NO_COLOR=1 python main.py

# Option 3: Pipe output to a file (auto-detected as non-TTY)
python main.py 2>proxy.log
```
