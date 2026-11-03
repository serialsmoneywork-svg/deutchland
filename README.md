# Deutschland RP bot — hosting files

## Files
- `bot.py`, `database.py`, `config.py` — application source; keep them together.
- `requirements.txt` — Python dependencies.
- `Procfile` — worker start command for hosts that support Procfile.

## Run
1. Use Python 3.10 or newer.
2. In your hosting control panel, add environment variable `BOT_TOKEN` and set its value to your newly rotated Telegram bot token. Do not put the token in source files or commit it.
3. Install dependencies: `pip install -r requirements.txt`.
4. Start the worker with `python bot.py` (or use the included `Procfile`).

The SQLite database `bot.db` is created automatically beside `database.py`. Configure persistent storage for it, and run only one bot instance. `API_FOOTBALL_KEY` is optional and is not used by this bot code currently.
