# Privacy Policy

`AiO-Free` (`aio_free.py`) is a standalone single-file qBittorrent search plugin.

## 1. Network Requests

- **Public torrent trackers only:** Search queries are sent directly to the 75 public torrent sites embedded inside `aio_free.py`.
- **No background project backend servers:** During normal searches and `/h`, `AiO-Free` makes **zero** requests to any project server, worker, update endpoint, announcement service, or DHT index.
- **Explicit `/full` command only:** Only when you explicitly type `/full` in the qBittorrent search box does `AiO-Free` send HTTPS `GET` requests to `https://dht.pp.ua` (fallback `https://aio-worker2.workacc2026-oai.workers.dev`) to download `/plugin/manifest.json`, `/plugin/aio.py`, `/plugin/core.py`, `/plugin/Config.aio`, and `/plugin/aio.ico`. Every executable/config artifact is verified against the hardcoded RSA-2048 public key and SHA-256 checksums before being written to disk.
- **No telemetry or analytics:** No install, startup, update, or usage data is ever collected or transmitted.

## 2. Local Files

- During normal searches, `AiO-Free` does not write configuration, cache, key, or log files to disk.
- Only if you explicitly run `/p=off`, `/porno=off`, or `/anime=off`, a single marker file (`aio_free_perfect.off`, `aio_free_porno.off`, or `aio_free_anime.off`) is created next to `aio_free.py`; running the corresponding `=on` command deletes it.
- Only if you explicitly run `/full`, the verified full `!AiO! Search` files (`aio.py`, `Config.aio`, optional `aio.ico`, and `__aio/*`) are installed into the same `nova3/engines/` directory with automatic rollback if any write fails. `AiO-Free` itself and `qBittorrent.ini` are not modified.
- `sys.dont_write_bytecode = True` is set to avoid creating `__pycache__/*.pyc` files.

## 3. Built-In Safety Controls

- **TLS verification by default:** Standard certificate and hostname verification (`CERT_REQUIRED`, `check_hostname = True`) is enforced via `ssl.create_default_context()` (with only `VERIFY_X509_STRICT` cleared so Python 3.13+ accepts system certificates missing `Authority Key Identifier`); built-in trackers with broken upstream TLS are clearly labeled `[no-TLS]` in `/h` and search results.
- **SSRF & DNS-rebinding checks:** Private, loopback, link-local, CGNAT, and metadata IP addresses are blocked both before connection and after socket connect, and redirects/pagination stay pinned to each tracker's declared hosts.
- **Resource & output bounds:** Responses and gzip streams are capped at 4 MiB, and control characters/`|` delimiters are stripped from emitted fields.
