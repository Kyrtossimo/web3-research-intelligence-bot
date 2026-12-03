# Web3 Research & Intelligence Bot

A small open-source research tool that collects posts from public RSS feeds, filters them by Web3 topics, removes duplicate links, and generates a dated Markdown digest.

## Why this project exists

Crypto research is noisy. This tool creates a transparent, reproducible digest from a configurable list of public sources. It does not provide investment advice and does not trade, connect to wallets, or require private API keys.

## Features

- Fetches public RSS/Atom feeds
- Filters entries using configurable keywords
- Deduplicates articles by URL
- Generates a Markdown report with source links
- Includes tests and a GitHub Actions workflow

## Quick start

Requires Python 3.10+.

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
python -m src.digest
```

The report is written to `reports/latest.md`.

## Configure sources and keywords

Edit `config.json`:

- `feeds`: public RSS/Atom feed URLs
- `keywords`: terms used to select relevant entries
- `max_items_per_feed`: maximum entries read from each feed

Only use sources you are allowed to access. Respect each publisher's terms and robots/access policies.

## Project structure

```text
.
├── .github/workflows/tests.yml
├── config.json
├── requirements.txt
├── src/digest.py
└── tests/test_digest.py
```

## Roadmap

- [x] RSS/Atom collection
- [x] Keyword filtering
- [x] Duplicate removal
- [x] Markdown digest
- [ ] Add source health checks
- [ ] Add sentiment labels with transparent rules
- [ ] Add optional Telegram delivery
- [ ] Add a small web dashboard

## Contributing

Issues and pull requests are welcome. Please include tests for behavior changes.

## Disclaimer

This project is for research and education only. It is not financial advice and does not make trading decisions.
