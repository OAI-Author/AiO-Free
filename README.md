<p align="center">
  <img src="logo.png" alt="AiO-Free logo" width="96" height="96">
</p>

# AiO-Free — Standalone qBittorrent Search Plugin

> **Version:** `1.0.0` (`#VERSION: 1.0.0`)

**AiO-Free** is a free, completely standalone single-file search plugin for [qBittorrent](https://www.qbittorrent.org/). It searches **67 public torrent trackers** simultaneously and deduplicates results locally by `info_hash`.

> **Note:** This edition is completely self-contained (`aio_free.py` only — no loader, no auto-updates, no remote workers, and no DHT index). Because it updates rarely, continued availability of individual public trackers is not guaranteed.
>
> For the full **!AiO! Search** version with 70+ trackers, automatic rule updates, and optional DHT search, visit **[https://dht.pp.ua](https://dht.pp.ua)** (open client source: [OAI-Author/AiO](https://github.com/OAI-Author/AiO)).

## Contents

- `aio_free.py` — complete standalone qBittorrent search plugin (code + 67 built-in tracker definitions).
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

Type commands directly into the qBittorrent search box alongside your query (case-insensitive, `/` or `\`):

- `/h` — show help and the numbered list of all 67 built-in trackers (`/o01` – `/o67`).
- `/i` — print per-tracker timing and deduplication statistics.
- `/d` — disable local `info_hash` deduplication for the current search.
- `/t=NNN` — override search timeout in seconds (`1`–`179`, default `20`).
- `/n=NN` — max results per tracker (`1`–`100`, default `20`).
- `/oNN` — search only tracker `NN` (multiple allowed, e.g. `/o1 /o2`).
- `/eNN` — exclude tracker `NN` (multiple allowed, e.g. `/e1 /e2`).

## Privacy & Security

- Zero project servers, zero update checks, zero telemetry, and zero files written to disk.
- Strict TLS by default (sites with broken upstream TLS or plain HTTP are tagged `[no-TLS]` / `[HTTP]`), SSRF/DNS-rebinding IP checks, 4 MiB response size cap, and output sanitization. See [`PRIVACY.md`](PRIVACY.md) for details.
