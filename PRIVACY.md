# Privacy Policy

`AiO-Free` (`aio_free.py`) is a standalone single-file qBittorrent search plugin.

## 1. Network Requests

- **Public torrent trackers only:** Search queries are sent directly to the 67 public torrent sites embedded inside `aio_free.py`.
- **No project backend servers:** `AiO-Free` makes **zero** requests to any project server, worker, update endpoint, announcement service, or DHT index.
- **No telemetry or analytics:** No install, startup, update, or usage data is ever collected or transmitted.

## 2. Local Files

- `AiO-Free` does not write configuration, cache, key, or log files to disk.
- `sys.dont_write_bytecode = True` is set to avoid creating `__pycache__/*.pyc` files.

## 3. Built-In Safety Controls

- **Strict TLS by default:** Standard certificate verification (`ssl.create_default_context()`) is enforced; the two built-in trackers with broken upstream TLS or plain HTTP are clearly labeled `[no-TLS]` or `[HTTP]` in `/h` and search results.
- **SSRF & DNS-rebinding checks:** Private, loopback, link-local, CGNAT, and metadata IP addresses are blocked both before connection and after socket connect, and redirects/pagination stay pinned to each tracker's declared hosts.
- **Resource & output bounds:** Responses and gzip streams are capped at 4 MiB, and control characters/`|` delimiters are stripped from emitted fields.
