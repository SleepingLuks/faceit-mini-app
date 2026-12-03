# FACEIT Mini App

Frontend for the Knife Mode FACEIT Telegram Mini App.

## Hosting
This is a static frontend intended for GitHub Pages:
`https://sleepingluks.github.io/faceit-mini-app/`

## Current state
- Responsive dark red/black interface.
- Telegram WebApp SDK loaded.
- Telegram WebApp initialization and basic user display.
- Profile statistics, active duels, match history and leaderboard are UI placeholders.

## Security and backend
The browser must never receive the Telegram bot token or database credentials. Before showing account data, the backend must validate Telegram WebApp `initData` using the bot token stored in Render environment variables. Do not trust `initDataUnsafe` for authentication.

The next integration step is to connect this frontend to a protected API served by the existing bot/backend on Render, using the existing Aiven PostgreSQL database.
