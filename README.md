<p align="center">
  <img src="logo.png" alt="AiO-Free logo" width="96" height="96">
</p>

# AiO-Free — Standalone qBittorrent Search Plugin

> **Version:** `1.3.0` (`#VERSION: 1.3.0`)

**AiO-Free** is a free, completely standalone single-file search plugin for [qBittorrent](https://www.qbittorrent.org/). It searches **75 public torrent trackers** simultaneously and deduplicates results locally by `info_hash`.

> **Note:** This edition is completely self-contained (`aio_free.py` only — no loader, no auto-updates, no remote workers, and no DHT index). Because it updates rarely, continued availability of individual public trackers is not guaranteed.
>
> For the full **!AiO! Search** version with 79+ trackers, automatic rule updates, and optional DHT search, type **`/full`** in the qBittorrent search box (downloads, RSA-verifies, and installs `!AiO!` side-by-side while keeping `AiO-Free` intact) or visit **[https://dht.pp.ua](https://dht.pp.ua)** (open client source: [OAI-Author/AiO](https://github.com/OAI-Author/AiO)).

## Contents

- `aio_free.py` — complete standalone qBittorrent search plugin (code + 75 built-in tracker definitions).
- `aio_free.png` — 16×16 PNG qBittorrent search-engine icon (placed alongside `aio_free.py` in `nova3/engines/`).
- `logo.png` — repository logo.
- [`PRIVACY.md`](PRIVACY.md) — network and privacy disclosure.
- [`CHECKSUMS.txt`](CHECKSUMS.txt) — SHA-256 checksums of repository files.
- [`LICENSE`](LICENSE) — MIT License.

## Installation (qBittorrent 4.6 – 5.x)

1. Download `aio_free.py` (and verify against [`CHECKSUMS.txt`](CHECKSUMS.txt) if desired).
2. In qBittorrent, enable **View → Search Engine** and open the **Search** tab.
3. Click **Search plugins…** → **Install a new one…** → **Local file** and select `aio_free.py` (or use **Web link** with `https://raw.githubusercontent.com/OAI-Author/AiO-Free/main/aio_free.py`).

## Search Commands

Type commands directly into the qBittorrent search box alongside your query (case-insensitive, `/`, `\`, or Cyrillic `.` prefix):

- `/h` — show help and the numbered list of all 75 built-in trackers (`/o01` – `/o75`), with `[porno]` / `[anime]` tags.
- `/i` — print per-tracker timing and deduplication statistics.
- `/d` — disable local `info_hash` deduplication for the current search.
- `/c` — strip trackers (`&tr=`) from magnet links while keeping display name (`dn=`).
- `/m` — clean magnet links (drop dead/spam trackers, keep up to 8 best trackers).
- `/p=on`, `/p=off` — enable/disable smart title and magnet `dn=` cleanup (enabled by default; `/p` shows current status).
- `/porno=on`, `/porno=off` — include/exclude `[porno]` trackers in normal search (enabled by default; explicit `/oNN` still works; `/porno` shows current status).
- `/anime=on`, `/anime=off` — include/exclude `[anime]` trackers in normal search (enabled by default; explicit `/oNN` still works; `/anime` shows current status).
- `/t=NNN` — override search timeout in seconds (`1`–`179`, default `20`).
- `/n=NN` — max results per tracker (`1`–`100`, default `20`).
- `/oNN` — search only tracker `NN` (multiple allowed, e.g. `/o1 /o2`).
- `/eNN` — exclude tracker `NN` (multiple allowed, e.g. `/e1 /e2`).
- `/full` — explicitly download, RSA-2048 verify, and install the full `!AiO! Search` plugin (`aio.py`, `__aio/core.py`, `Config.aio`, signatures, and icon) side-by-side in `nova3/engines/` with automatic rollback on write error (`AiO-Free` and `qBittorrent.ini` are left untouched).

## Privacy & Security

- Zero background project servers, zero update checks, and zero telemetry. Only if you explicitly run `/full` does `AiO-Free` connect over HTTPS to `https://dht.pp.ua` (fallback `https://aio-worker2.workacc2026-oai.workers.dev`) to download and RSA-2048 verify the full `!AiO! Search` package.
- By default no files are written to disk; only if you explicitly run `/p=off`, `/porno=off`, or `/anime=off`, a tiny marker file (`aio_free_perfect.off`, `aio_free_porno.off`, or `aio_free_anime.off`) is stored next to `aio_free.py` and removed by `=on`; and only `/full` writes the full `!AiO!` plugin files.
- Strict TLS by default with `VERIFY_X509_STRICT` cleared for Python 3.13+ Windows certificate compatibility (sites with broken upstream TLS are tagged `[no-TLS]`), SSRF/DNS-rebinding IP checks, 4 MiB response size cap, and output sanitization. See [`PRIVACY.md`](PRIVACY.md) for details.
