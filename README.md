# Blip (CLI) for TerraMaster TOS 7 (`blip-okm`)

**Blip** is a lightweight, native internet speed test utility written in Rust providing both an interactive Terminal User Interface (TUI) and a scriptable command-line interface (CLI). It ships as a single self-contained binary with zero runtime dependencies.

---

## Key Features

- **Interactive TUI & Scriptable CLI:** Run `blip` for a real-time dashboard with live latency, download/upload cards, and `btop`-style braille graphs, or run `blip --cli` / `--simple` / `--json` / `--csv` for non-interactive scripts and cron jobs.
- **Bufferbloat & Link Quality Scoring:** Run `blip --bufferbloat` for extended soak tests with waveform-aligned blip Scores (`A+` to `F`), tail-spike detection, and application readiness metrics (Web/4K, Calls, Gaming, SSH/RDP).
- **Privacy Mode & Local History:** Redact ISP, ASN, IP addresses, and location via `--privacy` (or press `P` in the TUI), skip saving with `--no-save`, or inspect/export local SQLite test history (`--history`, `--export`).
- **Multi-Server & Themes:** Uses Cloudflare Anycast by default, supports `--fastest` / `--country` / `--list-servers`, and includes built-in TUI themes (Catppuccin, Dracula, Tokyo Night, Nord, Gruvbox, etc.).

---

## First-Time Setup & Usage

Blip is a **CLI-only (`NOEXEC`)** utility with no background service or login credentials:

1. Open SSH or the **Terminal** app in TerraMaster TOS 7.
2. Run any of the following commands (available globally via `/usr/local/bin/blip` and `/etc/profile.d/blip-okm.sh`):
   - `blip` — Launch the interactive TUI speed test
   - `blip --cli` — One-shot CLI speed test with formatted summary
   - `blip --cli --privacy --no-save` — One-shot test with PII redacted and no history saved
   - `blip --bufferbloat` — Extended bufferbloat soak test
   - `blip --simple --no-save` — Minimal Ping / Download / Upload output
   - `blip --json --no-save` — Structured JSON output
   - `blip --doctor` — Diagnose runtime, TLS, DNS, endpoint, and SQLite health
   - `blip --help` — Full list of flags and options
3. View documentation, usage examples, and the privacy/license notice at `/blip-okm/` in your TOS 7 browser session.

---

## Folder Permissions & Installation Path

- **Application Directory:** `/usr/local/blip-okm/`
- **Binary Location:** `/usr/local/blip-okm/bin/program/blip` (symlinked at `/usr/local/bin/blip`)
- **Permissions:** No background daemon runs and no shared NAS media/download folder permissions are needed. Local SQLite history (when enabled) is stored in the invoking terminal user's home/data directory (or a custom path via `--db <PATH>`).

---

## Installation on TerraMaster TOS 7

1. **TOS 7 App Center (Online):** Search for **Blip (cli)** (`blip-okm`) in App Center.
2. **Manual Installation:** Download the `.deb` package from [TMNASCommunity Downloads](https://tmnascommunity.eu/download/blip) or the GitHub Releases page, open **App Center > Settings > Install App Manually**, and select the package.

---

## Support & License

- **Package Maintainer:** OutkastM ([TMNASCommunity](https://tmnascommunity.eu/download/blip))
- **Upstream Project:** [picogeeks/blip](https://github.com/picogeeks/blip) (MIT License)
- **Privacy & License Notice:** See `privacy_and_license_notice.md` inside the package.
