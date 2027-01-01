# Iran Men's Barbershops Scraper (Portable Linux Bundle)

Self-contained, resumable scraper for collecting **men's barbershops (آرایشگاه مردانه / پیرایش)** across all **31 Iranian provinces (1,176 cities)** from **Balad** and **Neshan** internal JSON/XHR APIs.

## Bundle Contents
- `scrape_iran_barbershops.py` — Standalone Python scraper (IPv4-forced `httpx`, strict men-only filter, Neshan 429 token rotation + 60s cooldown, SQLite WAL checkpointing, deduplicated Excel export).
- `data/iran_cities.json` — Bundled dataset of 1,176 Iranian cities across all 31 provinces with WGS84 coordinates and smart grid tiers (`metro`, `major`, `medium`, `small`).
- `requirements.txt` — `httpx`, `openpyxl`.
- `run.sh` — One-command launcher that creates `.venv`, installs dependencies, and runs the scraper.

## Quick Start on Ubuntu / Debian

Ensure Python 3 venv is available (`sudo apt update && sudo apt install -y python3-venv`), then:

### Run in `tmux` (recommended)
```bash
tmux new -s barbershops './run.sh --province all --sources balad,neshan --output iran_mens_barbershops.xlsx'
```
Detach with `Ctrl+B` then `D`; reattach anytime with `tmux attach -t barbershops`.

### Or run in background with `nohup`
```bash
nohup ./run.sh --province all --sources balad,neshan --output iran_mens_barbershops.xlsx > scraper.log 2>&1 &
tail -f scraper.log
```

## Useful CLI Options
- **Specific provinces only:** `./run.sh --province tehran,alborz,isfahan`
- **Balad only first (fastest):** `./run.sh --province all --sources balad`
- **Then Neshan separately:** `./run.sh --province all --sources neshan`
- **Export partial/full checkpoint anytime (offline):** `./run.sh --export-only --output iran_mens_barbershops.xlsx`
- **Output Excel columns:** `province`, `city`, `source`, `name`, `category`, `phone`, `address`, `latitude`, `longitude`, `link`
# Tehran-scrapper
