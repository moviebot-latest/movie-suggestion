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
| `ADMIN_ID` | Yes for admin alerts | Your Telegram numeric user ID; used for missing-episode and NEW FILE FOUND notifications |
| `GROUP_IDS` | Optional | Comma-separated source chat IDs used when `AUTO_INDEX_ALL_GROUPS=0` |
| `AUTO_INDEX_ALL_GROUPS` | Optional | Defaults to `0`; indexes only configured sources. Set `1` to index supported media from every group/channel where the bot receives updates |
| `GROQ_API` | Optional | Groq API key for AI title cleanup, typo correction and AI features |
| `GROQ_MODEL` | Optional | Groq model override; default is `openai/gpt-oss-20b` |
| `TMDB_API` | Optional | TMDB API key for movie/series metadata |
| `OMDB_API` | Optional | OMDb API key for movie metadata and IMDb-backed TV season episode-count cross-checks |
| `TURSO_DATABASE_URL` | Required | Original Turso/libsql database URL. |
| `TURSO_AUTH_TOKEN` | Required | Turso authentication token. Keep it private. |
| Server URLs | Bot-managed | Admins update Server 1–6 with `/servers` or Admin Panel → Manage Servers. Settings are saved in Turso and survive Render restarts/redeploys. Render `SERVER_S*_URL` variables are ignored. |

Default source IDs (used only when `GROUP_IDS` is not set):

- `-1004448937834`
- `-1003922968690`

## Telegram source setup

- Add the bot to each group/channel from which you want new supported media indexed.
- Make the bot an **administrator** in each source (especially channels); otherwise group privacy settings can prevent delivery of ordinary media posts. The bot must be able to receive source updates.
- With `AUTO_INDEX_ALL_GROUPS=0` (default), only configured `GROUP_IDS` and sources added using `/addsource` are indexed. Set `AUTO_INDEX_ALL_GROUPS=1` to index supported media from every group/channel where the bot receives updates. Use `/stopgroup CHAT_ID` to pause a source.
- `/sourcecheck CHAT_ID` checks bot membership/admin status, auto-index setting, pause state, and indexed count for a source.
- `/grpstats` reports each group separately. The database keys every record by `(chat_id, message_id)`.
- `/latest TMKOC` reports the most recently indexed upload and the highest numbered episode separately; each entry links to its original indexed Telegram message.
- Users can tap **Latest Episode** on the group-index completion keyboard. It uses the title from that search and reports both latest-indexed and highest-numbered episode.
- Admin-only correction: `/setepisode CHAT_ID MESSAGE_ID SERIES_TITLE SEASON EPISODE` updates the existing row in place and records an audit entry. It does not re-index, copy, or delete the original source message. Example: `/setepisode -1004448937834 1234 TMKOC 49 4888`.
- A bare trailing number after a series title (for example `TMKOC 4888`) is treated as an exact episode number. `Episode 4888` and `S49E4888` remain supported.
- Each newly indexed upload sends the admin a `NEW FILE FOUND` notice with group, message ID, title, episode, quality and time.
- Season-pack names such as `Panchayat S5` / `Panchayat Season 5` are normalized to the show title and tagged as season 5.
- Historical backfill is intentionally disabled. The bot does not forward, copy, or re-upload old source messages.
- Only one active polling instance may use the same bot token. Stop duplicate Render services/workers before starting this one.

## Persistence warning

The bot uses Turso/libsql exclusively for JSON settings, group indexes, expiry schedules, healer records, and other persistent state. Set both `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN`. Neon/PostgreSQL `DATABASE_URL` is ignored. The bot refuses to start if Turso is not configured, preventing accidental writes to ephemeral Render storage.

## Important

Supported group media includes video, audio, voice, video notes, animation, photos, documents, archives and common image/audio/video extensions. Uploads without captions or filenames are indexed under a neutral media-type label. The source passed offline syntax and parser regression checks. Live Telegram update delivery, bot admin permissions, Turso connectivity and Render deployment must still be verified in your deployed environment.


## v12.7.1 complete workflow notes
- Preserves the existing Group 1 / Group 2 indexing and search features.
- Delivered bot copies are tracked in `delivered_video_expiries`; the worker restores 29-minute warnings and 30-minute deletion deadlines after restart when the configured database is persistent.
- Open episode requests can auto-close only when a newly indexed filename/caption contains an explicit season+episode tag and a conservative title match.
- Configure Turso credentials on Render for persistent database state. Turso is the only supported persistent backend.
- Source-group messages are never deleted by the delivered-video expiry worker.

### Missing movie requests
- Users: `/requestmovie Movie Name [Year]`
- Admin: `/movierequests`
- Admin close: `/closemovierequest REQUEST_ID`
- Admin notifications require `ADMIN_ID` to be configured.
- Matching indexed movie uploads may automatically close a request only on a high title-similarity match and no conflicting supplied year.


## CineBot v12 audit notes

- Added `/duplicate <title> [S01E02]` for a focused indexed-file check.
- `/duplicates` now audits repeated title/episode groups across the existing index and creates pending admin review records.
- `/duplicatereview <review_key> <approved|rejected|reviewed|pending>` records an admin review decision. Review actions never delete source videos or index rows.
- Quality/language variants are shown and preserved; repeated title/episode does not automatically mean an exact duplicate.
- `/index_channel` and `/indexall` remain explicit about Telegram Bot API limits: bots cannot enumerate arbitrary old chat history. Old files must be reintroduced through an authorized import/forward workflow or another supported source; this build does not pretend to backfill unseen history.
- The configured source IDs remain `-1004448937834` and `-1003922968690` unless overridden with `GROUP_IDS`.

### Validation performed for this package

Python syntax compilation and ZIP integrity checks were run. Live Telegram button callbacks, actual source-group permissions, database credentials, Render deployment, and real message delivery require testing with the deployed bot and cannot be verified offline.

### v12.8 audit additions
- `/duplicate Movie Name [S01E02]`: check one indexed title/episode.
- `/duplicates`: read-only full duplicate-candidate scan with inline admin review buttons.
- `/duplicatereview <key> <approved|rejected|reviewed|pending>`: command alternative to the buttons.
- `/indexaudit`: read-only source-wise database integrity summary.
- Newly indexed media store Telegram `file_unique_id`. Existing rows are migrated safely; their old unique IDs cannot be reconstructed retroactively.

The audit never deletes videos or index rows. A matching title/episode is a review candidate, not proof that two files are byte-for-byte identical. Exact Telegram-file identity is reported only where `file_unique_id` is available.


### v12.8.2 reliability notes
- Recommended `AUTO_INDEX_ALL_GROUPS=0` restricts indexing to `GROUP_IDS` and sources explicitly added with `/addsource`. If this variable is already set to `1` in Render, change it to `0` manually.
- Delivered-video warning and delete operations retry independently after transient Telegram/API failures.
- Re-requesting a previously closed movie request reopens it; repeating an already-open request does not create another row or duplicate admin alert.


## v12.9 reliability notes
- Delivered bot copies expire 30 minutes after sending. A warning is sent at minute 29 and deletion retries continue after transient Telegram errors. Original source-group messages are not targeted.
- Bot messages scheduled through the existing `auto_delete` helper are stored in the index database and resumed by the expiry worker after restart.
- Duplicate audit (`/duplicates`) shows 10 candidates per page with Previous/Next buttons. Review actions update audit status only and never delete source videos.
- To retain server links, settings, and expiry schedules across Render restarts/redeploys, configure Turso credentials. Without a remote database, local Render disk persistence is not guaranteed.


### Duplicate video preview (v12.9.1)
Each duplicate audit candidate includes an admin-only **🎬 Preview Videos** button. It copies up to 10 matching source messages to the admin chat so the admin can compare the actual video files before selecting Reviewed/Approve/Reject. The bot must still have access to each source group/message; inaccessible messages are reported and are not deleted or modified.

### Duplicate review commands (v13.0.1)
- `/duplicate <title> [SxxExx]` — inspect indexed matches.
- `/duplicates` — paginated, variant-aware exact duplicate review (10 groups/page).
- `/duplicateai <title> [SxxExx]` — conservative AI title-alias candidate review. It is read-only; AI suggestions are never auto-approved or deleted. Episode, known quality, and known language metadata must match.
- Review cards support Preview Videos, Approve, Reject, Reviewed, and Pending. Approve/Reject/Reviewed cards are scheduled for cleanup after 10 seconds; Pending remains available.

Run offline regression tests with `python -m unittest discover -s tests -v`.


## Bot-managed server URLs

- Admins can send `/servers` or open `/admin` → **Manage Servers**.
- Choose Server 1–6, send its new `https://` URL, then send the display name.
- The complete server configuration is saved in the persistent JSON settings table in Turso/libsql (`json_store`, key `servers`).
- On startup, the saved bot configuration is authoritative. Render `SERVER_S1_URL` … `SERVER_S6_URL` variables do not override it.
- **Reset Default** restores the bundled defaults and saves that reset to Turso.
- Keep `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN` configured for Turso; without a persistent database, local fallback files are not durable on Render.

### Series catalogue and episode matching (v13.1.4)
Series metadata and season/episode lists are read from TMDB. Regular season totals are shown separately from Season 0 Specials/Bonus. If TMDB supplies an IMDb external ID, the series card includes an IMDb reference link. When `OMDB_API` is configured, selected regular seasons also compare the OMDb/IMDb episode count with TMDB. Telegram availability is checked against existing Turso `group_files` records using canonical and original series-title tokens, exact season/episode tags, and quality variants. Bonus/Special/Extra/OVA/BTS/Reunion/Aftershow/Behind-the-Scenes numbered files are parsed into Season 0. These changes do not delete or rebuild existing indexed records.


## Render health endpoints

- `GET /` returns HTTP 200 for Render's basic HTTP port check.
- `GET /healthz` (or `/readyz`) returns HTTP 200 only when the python-telegram-bot application and polling updater are running; otherwise it returns HTTP 503. Configure UptimeRobot to monitor `/healthz` if you want to detect a stopped bot process, rather than only checking the web listener.
- The HTTP server uses `ThreadingHTTPServer` so one slow monitor request cannot block other probes.
- These endpoints do **not** keep a Render Free service awake. Render Free may sleep after inactivity; use an always-on paid service or a non-sleeping host for continuous 24/7 operation.

### Durable old-title reindex batches (latest audit patch)
- `/reindextitles 50` previews the next 50 database rows after the last applied checkpoint.
- `/reindextitles apply` applies the saved preview and advances the checkpoint in Turso.
- Repeat `/reindextitles 50` then `/reindextitles apply` for each following batch; the next batch starts after the last applied row ID, not at row 1.
- `/reindextitles status` shows the saved checkpoint and whether a preview is waiting.
- `/reindextitles reset` resets only the reindex checkpoint; it does not delete index rows.
- A preview must be applied before another batch can be generated. Pending changes and cursor survive a Render restart because they are stored in Turso.
- Batch size accepts 1–200. The AI provider is optional; without `GROQ_API`, regex parsing is used.
