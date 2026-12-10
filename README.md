# CineBot v12.6.3 Group Index Hardened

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
| `ADMIN_ID` | Yes for admin alerts | Your Telegram numeric user ID; used for missing-episode and NEW VIDEO FOUND notifications |
| `GROUP_IDS` | Optional | Comma-separated source chat IDs used when `AUTO_INDEX_ALL_GROUPS=0` |
| `AUTO_INDEX_ALL_GROUPS` | Optional | Defaults to `1`; indexes new media posts from every group/channel where the bot receives updates. Set `0` for an explicit source allow-list |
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

- Add the bot to each group/channel from which you want new videos indexed.
- Make the bot an **administrator** in each source (especially channels); otherwise group privacy settings can prevent delivery of ordinary media posts. The bot must be able to receive source updates.
- With `AUTO_INDEX_ALL_GROUPS=1` (default), new video/document posts are indexed from every group/channel where the bot receives updates. Use `/stopgroup CHAT_ID` to pause a source.
- With `AUTO_INDEX_ALL_GROUPS=0`, only `GROUP_IDS` and sources added using `/addsource` are indexed.
- `/sourcecheck CHAT_ID` checks bot membership/admin status, auto-index setting, pause state, and indexed count for a source.
- `/grpstats` reports each group separately. The database keys every record by `(chat_id, message_id)`.
- Each newly indexed upload sends the admin a `NEW VIDEO FOUND` notice with group, message ID, title, episode, quality and time.
- Season-pack names such as `Panchayat S5` / `Panchayat Season 5` are normalized to the show title and tagged as season 5.
- Historical backfill is intentionally disabled. The bot does not forward, copy, or re-upload old source messages.
- Only one active polling instance may use the same bot token. Stop duplicate Render services/workers before starting this one.

## Persistence warning

Without both Turso variables, the bot falls back to local SQLite/JSON files. Render local storage may be ephemeral, so data can be lost on restart or redeploy.

## Important

The source passed offline syntax and parser checks. Live Telegram update delivery, bot admin permissions, API credentials, Turso and Render deployment must be verified in your deployed environment.


## v12.7.1 complete workflow notes
- Preserves the existing Group 1 / Group 2 indexing and search features.
- Delivered bot copies are tracked in `delivered_video_expiries`; the worker restores 28-minute warnings and 30-minute deletion deadlines after restart when the configured database is persistent.
- Open episode requests can auto-close only when a newly indexed filename/caption contains an explicit season+episode tag and a conservative title match.
- Configure `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN` on Render for persistent database state. Without persistent storage, restart survival cannot be guaranteed.
- Source-group messages are never deleted by the delivered-video expiry worker.

### Missing movie requests
- Users: `/requestmovie Movie Name [Year]`
- Admin: `/movierequests`
- Admin close: `/closemovierequest REQUEST_ID`
- Admin notifications require `ADMIN_ID` to be configured.
- Matching indexed movie uploads may automatically close a request only on a high title-similarity match and no conflicting supplied year.
