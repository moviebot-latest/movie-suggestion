# CineBot v12.6.2 Final

## Deploy on Render

1. Push this folder to a GitHub repository.
2. Create a Render **Web Service** connected to that repository.
3. Build command: `pip install -r requirements.txt`
4. Start command: `python main.py`
5. Add the environment variables below in Render.

## Environment variables

| Variable | Required | Purpose |
|---|---:|---|
| `TOKEN` | Yes | Telegram bot token from BotFather |
| `ADMIN_ID` | Recommended | Your Telegram numeric user ID; required for missing-episode admin alerts |
| `GROUP_IDS` | Optional | Comma-separated source chat IDs. If omitted, defaults to the two configured sources below |
| `GROQ_API` | Optional | Groq API key for AI title cleanup, typo correction and AI features |
| `GROQ_MODEL` | Optional | Groq model override; default is `openai/gpt-oss-20b` |
| `TMDB_API` | Optional | TMDB API key for movie/series metadata |
| `OMDB_API` | Optional | OMDb API key for movie metadata |
| `TURSO_DATABASE_URL` | Recommended | Turso database URL for persistent storage across Render restarts |
| `TURSO_AUTH_TOKEN` | Recommended | Turso authentication token |

Default source IDs (used only when `GROUP_IDS` is not set):

- `-1004448937834`
- `-1003922968690`

## Telegram source setup

- Add the bot to both source groups/channels.
- Make the bot an **administrator** in each source.
- The bot indexes new video/document posts in configured sources.
- Historical backfill is intentionally disabled. The bot does not forward, copy, or re-upload old source messages.
- Only one active polling instance may use the same bot token. Stop duplicate Render services/workers before starting this one.

## Persistence warning

Without both Turso variables, the bot falls back to local SQLite/JSON files. Render local storage may be ephemeral, so data can be lost on restart or redeploy.

## Important

The source passed offline static and parser checks. Live Telegram, API credentials, Turso and Render deployment were not tested because they require your private credentials and deployed environment.
