# Legal Bot (Kazakhstan)

Telegram bot for answering legal questions and returning simple code/article matches.

## Requirements

- Python **3.11+**
- SQLite (bundled with Python)
- Telegram bot token
- OpenAI API key and Assistant ID

## Environment variables

The bot currently has hardcoded defaults in `legal_bot_merged_final.py`, but you should supply secrets via environment variables and then wire them into the script (or replace the constants) before running in production.

Recommended variables:

- `TELEGRAM_BOT_TOKEN` — Telegram bot token.
- `OPENAI_API_KEY` — OpenAI API key.
- `ASSISTANT_ID` — OpenAI Assistant ID used for responses.
- `ADMIN_USERNAME` — Telegram username for admin features.
- `DB_PATH` — SQLite database path (defaults to `kodeks.db`).

## Install dependencies

```bash
python -m venv .venv
source .venv/bin/activate
pip install -U pip
pip install python-telegram-bot openai requests pymorphy2 reportlab
```

## Database initialization

The bot creates the SQLite database and the `kodeks` table on startup via `init_db()`.
If you want to initialize it manually, just run the bot once or call the `init_db()` function in a Python shell. The default database file is `kodeks.db` in the project root.

You can trigger a manual sync of code data at any time via the Telegram command:

```
/sync_kodeks
```

## Update schedule

The job queue runs an auto-sync task every hour. The task itself only performs a refresh when at least 24 hours have passed since the last successful sync (`SYNC_INTERVAL = 1 day`). In practice, this means the bot will update at most once per day even though it checks hourly.

## Run the bot

```bash
python legal_bot_merged_final.py
```

## Scope disclaimer

This bot is intended **only** for KoAP/APPK (administrative offenses) use cases. It is not a substitute for professional legal advice and should not be used outside that scope.
