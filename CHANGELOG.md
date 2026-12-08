# CineBot — v12 source indexing maintenance release

## Preserved from v11

- Existing movie/series search, TMDB/OMDb/Groq features, Healer, user data, group index schema, quality ranking and existing command aliases.
- Existing `GROUP_IDS` environment sources and dynamically registered sources.
- Existing index database rows are not deleted or rebuilt by this update.

## v12 changes

- Added `/indexall [limit]`: queues a bounded best-effort backfill attempt for every active source registered through `GROUP_IDS` or `/addsource`/`/addgroup`. Paused sources are skipped. Jobs run one at a time through the existing serialized worker.
- Added `/indexqueue` (alias `/queue`) for current in-process queue counters.
- Telegram polling now explicitly requests `channel_post` updates, required for channel auto-indexing.
- Pending Telegram updates are no longer deliberately discarded on each restart (`drop_pending_updates=False`). Telegram only retains pending updates for a limited period, so this is not a durable event log.
- `/removegroup` now also suppresses a source originally supplied by `GROUP_IDS`; `/startgroup` or `/addgroup` can restore it.
- `/allgroups` and `/sourcehealth` report environment and dynamic sources consistently, excluding explicitly removed environment sources.
- Updated `/help` with the new bulk-index and queue commands.

## Important Telegram/API limitations

- Telegram Bot API does not expose an arbitrary full chat-history iterator. The existing `/index_channel` worker and new `/indexall` command attempt to inspect sequential message IDs by forwarding messages where Telegram permits it; they cannot guarantee a complete history import. Protected content, inaccessible messages, deleted messages, large ID gaps, and forwarding restrictions can prevent import.
- `/indexall` is a best-effort backfill attempt, not a promise that every old message will be imported.
- Queue counters and queued tasks are process-local. They reset if Render restarts while jobs are waiting/running. New live uploads continue to be handled separately after the bot resumes receiving updates.
- For reliable persistence of indexed records and source configuration on Render, configure `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN`. Without Turso, local files may be ephemeral on hosted instances.
- Add the bot as an administrator in each source group/channel. Channel posts require `channel_post` updates and the bot's access to the channel.

## Commands

- `/addgroup CHAT_ID_OR_USERNAME [old_message_limit]` (alias `/addsource`)
- `/allgroups` (alias `/sources`)
- `/stopgroup CHAT_ID` (alias `/pausesource`)
- `/startgroup CHAT_ID` (alias `/resumesource`)
- `/removegroup CHAT_ID` (alias `/removesource`)
- `/index_channel CHAT_ID [limit]`
- `/indexall [limit]`
- `/indexqueue` (alias `/queue`)
- `/grpstats`, `/indexdashboard`, `/duplicates`, `/sourcehealth`, `/missingepisodes SERIES_NAME`

## Verification

- Python syntax compilation passed.
- ZIP integrity test passed.
- Static assertions verified channel-post polling and the new command registrations.
- Live Telegram, TMDB, Groq and Turso integration tests require the user's credentials and deployed environment; they are not claimed as passed.


## v12.1 polling update

- Polling now uses `Update.ALL_TYPES` so all update types supported by the installed
  python-telegram-bot version are requested.
- `drop_pending_updates=False` is retained so pending updates are not deliberately
  discarded at startup.
- This does not resolve Telegram `409 Conflict` if another process/service is
  polling with the same bot token. Keep exactly one running bot instance for the
  token (one Render instance and no duplicate worker or external host).
