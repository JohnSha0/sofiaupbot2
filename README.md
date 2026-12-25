# TG URL Uploader Bot (`sofiaupbot2`)

Modernized for **Python 3.11+**, **`yt-dlp`**, **`kurigram`** (Pyrogram v2), and **free container hosting** (Koyeb / Render / local Linux).

## Deploy for Free (Koyeb / Render)
1. Create a **Docker** Web Service pointing to this repo (`Dockerfile` included, exposes healthcheck on `$PORT`).
2. Set environment variables:
   * `WEBHOOK=True`
   * `TG_BOT_TOKEN` (from `@BotFather`)
   * `APP_ID` & `API_HASH` (from `my.telegram.org`)
   * `AUTH_USERS` (your Telegram numeric user ID)
3. Deploy!

## Run Locally
```bash
pip install -r requirements.txt
WEBHOOK=True TG_BOT_TOKEN=... APP_ID=... API_HASH=... AUTH_USERS=... python3 bot.py
```
