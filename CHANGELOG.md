
## v13.1.9 — Dark episode parsing regression + universal delivered-file expiry
- Confirmed the `Dark S01 Episode-03` filename parses as title `Dark`, season 1, episode 3 (`S01E0003`); kept the regression test.
- Applied the persistent 30-minute expiry to every indexed media type delivered by the file sender (video, document, animation, audio, voice, photo), plus duplicate-review copied previews and the admin CSV export.
- Warning is sent at minute 29; expiry remains persisted in Turso and is processed by the background worker after Render restarts.
- This only expires bot-delivered copies/messages. It does not delete the original indexed messages/files in source groups.
## v13.1.8 — User export and Turso read-safety fixes
- Fixed Export Users to generate a real UTF-8 CSV with proper quoting for commas/newlines and spreadsheet-formula protection.
- Export is generated in memory (no shared temporary filename), and Telegram DM failures now show an actionable message instead of silently failing.
- Critical data-safety fix: a transient Turso read error no longer writes default/empty JSON over existing persistent user/settings data. Defaults are initialized only when a key is genuinely absent.
- No database schema migration, destructive reset, video deletion, or re-indexing is performed.

## v13.1.6 — Filename parsing fixes for serials and movies
- Fixed Indian filename pattern `S01 Episode-03` (including hyphen/underscore/dot separators) so it is indexed as `S01E0003` instead of losing its episode number.
- Improved release-metadata cleanup for `Dual Audio`, `Web Series`, `UnCut South Movie`, channel-quality labels and audio bitrates while retaining the actual movie/show title.
- Added regression tests using the exact Dark S01 Episode-03 and Scene (2026) filename patterns supplied by the user.
- This is a parser/search-metadata fix; existing index rows are not retroactively rewritten. Newly indexed files use the corrected parser. Existing rows need a safe metadata repair/re-index of metadata only if they were already stored with a blank/wrong episode tag.

## v13.1.4 — Complete series lookup improvements
- Series lookup now uses multiple meaningful title tokens plus TMDB original-title aliases, reducing false matches and missed existing index records.
- Exact season/episode search is filtered in the database before result limits, preserving older episodes in long-running serials; legacy zero-padded tags are normalized.
- Episode results retain all available quality/language variants and sort highest quality first.
- Regular seasons and TMDB Season 0 Specials/Bonus are counted separately; season-pack `E0000` tags are not counted as individual episodes.
- Added numbered Bonus, Special, Extra, OVA/OAV, BTS, Reunion, Aftershow and Behind-the-Scenes parsing into Season 0.
- Series cards include IMDb reference links where available. If `OMDB_API` is configured, selected regular seasons compare IMDb/OMDb episode counts with TMDB.
- No indexed source records are deleted, modified, or re-indexed by these changes.

## v13.1.2 — Restore Turso-only storage
- Removed Neon/PostgreSQL selection and psycopg dependency.
- Turso/libsql is now the exclusive persistent backend for the entire bot.
- Startup requires both TURSO_DATABASE_URL and TURSO_AUTH_TOKEN; no silent local SQLite fallback on Render.
- Group index, JSON settings, request state, expiry timers, and healer records all use the same Turso database.
- Existing Turso tables and records are retained; no destructive database reset or re-index operation is performed by this code change.

## v13.1.1 — Bot-managed persistent server URLs

- Added `/servers` as a direct admin shortcut to the existing in-bot Server Manager.
- Server URL and display-name edits are validated and saved together to the persistent `servers` JSON record in Neon PostgreSQL.
- Bot-saved server URLs now remain authoritative after Render restarts/redeploys; `SERVER_S1_URL` … `SERVER_S6_URL` environment variables no longer override admin changes.
- Reset Default and approved Healer URL changes also use the same validated persistent save path.
- Admin receives an error instead of a false success message if the persistent save fails.

## v12.9.1 – Duplicate video preview
- Added an admin-only 🎬 Preview Videos button to each duplicate candidate.
- Clicking it copies up to 10 indexed source messages to the admin chat with source group/message IDs and quality/language metadata, enabling manual comparison before marking Reviewed.
- Preview is non-destructive; source messages and index rows are not changed. Copy failures are reported individually.

## v12.8.2 — Reliability fixes

- `/help` remains split into Telegram-safe chunks with per-chunk Markdown fallback.
- Delivered-video warning and deletion now use independent retry schedules with exponential backoff; deletion records are removed only after successful deletion or Telegram confirms the message is already gone.
- Repeated `/requestmovie` requests reuse the existing request; closed requests reopen, while already-open requests do not spam the admin with duplicate alerts.
- Auto-index defaults to the configured source allow-list (`AUTO_INDEX_ALL_GROUPS=0`) so unrelated groups are not indexed accidentally. Existing Render environment variables must also be set to `0` to apply this restriction.

# CineBot — v12 source indexing maintenance release

## v12.6.6 — Series index lookup fix

- Fixed the TMDB series hub reporting `Indexed episodes found: 0` when matching episode records were present in the group index but upload captions contained promotional suffixes.
- Added a dedicated title-token + season-tag lookup for series episode availability; it no longer depends on generic fuzzy-search similarity thresholds.
- Updated exact episode selection to use the same direct index lookup, retaining quality/language variants and existing group records.
- Existing database rows and original Telegram messages are not deleted.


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

- Historical backfill was attempted in earlier versions using temporary forwards, but this conflicted with the no-forward requirement and Telegram Bot API limitations. v12.6 disables these historical scan paths entirely.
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

## v12.4 – Long-running serial indexing and episode search
- Supports season/episode tags with up to five episode digits (for example S49E4888).
- Removes the explicit SxxEyyyy tag before show-title matching, then filters to the exact episode.
- Expands per-query index retrieval from 50 to 500 rows to reduce missing later/alternate video results.
- Keeps matching quality/language variants distinct across different source groups.
- Existing database rows and source registrations are preserved; old rows with previously mis-parsed filenames need re-indexing to gain the corrected episode metadata.

## v12.5 — Advanced serial indexing and missing-episode requests
- Expanded filename parsing for SxxExxxxx, `Season X Episode Y`, `Sxx Episode Y`, `Episode N`, and `Ep N` formats.
- Normalizes parsed episode tags to a consistent `SxxEyyyy` representation; season `00` means season unknown for episode-only filenames (no season is guessed).
- Keeps episode extraction regex-based and independent of AI title cleanup so AI title responses cannot overwrite episode numbers.
- Episode search command accepts season/episode and episode-only forms.
- Adds a persistent, deduplicated missing-episode request table and notifies `ADMIN_ID` when an indexed episode is not found. Admin notification requires `ADMIN_ID` to be configured in Render.
- Existing `group_files` rows are preserved; new parser behavior applies to newly indexed messages. Existing incorrectly parsed rows require a deliberate reindex/migration.

## v12.6 Advanced — safety, search and persistence fixes

- Disabled `/index_channel`, `/indexall`, `/scanfile`, and the optional old-message scan argument on `/addgroup`. Telegram Bot API does not provide arbitrary chat-history retrieval; the previous implementation forwarded source messages temporarily. These paths now perform no forward/copy. New live uploads continue to auto-index.
- Removed the forwarding implementation from the indexing worker and single-file scan command; no `forward_message` or `copy_message` calls remain in the source.
- Exact episode searches now accept `SxxExxxxx`, `Season X Episode Y`, `Sx Episode Y`, `Episode N`, and `Ep N` query formats, and filter by the canonical episode value in SQLite before applying a result cap. Episode-only searches match the requested episode number across known/unknown seasons. This avoids newer uploads hiding older requested episodes.
- Increased general title candidate retrieval cap to 5,000 while retaining exact episode filtering for targeted requests.
- Regex-parsed episode identity takes precedence over AI classification; AI cannot turn a tagged serial episode into a movie.
- Missing-episode admin notifications are sent only when a new request row is inserted, preventing repeat alerts for the same requester/series/season/episode.
- Added an index on `group_files.episode` for episode lookup performance.
- Startup prints a clear warning when Turso is not active because local Render disk may be ephemeral. Existing DB rows and schema data are preserved; migration only adds missing columns/indexes.

## v12.6 verification scope

- `python -m py_compile main.py` and `python -m compileall -q .` passed.
- Parser regression checks passed for `S49E4888`, `S05E07`, `Season 5 Episode 7`, `Episode 143`, and `Ep 546`.
- A legacy SQLite migration test confirmed an existing indexed row remains present and the episode index is created.
- Static scan confirmed no `forward_message` or `copy_message` calls remain in the source.
- ZIP integrity passed. Live Telegram, TMDB, Groq, Turso and Render integration tests still require the user's credentials and deployed environment; these are not claimed as passed.

## v12.6.1 — AI extraction hardening
- Groq requests now use a bounded concurrency semaphore, response-shape validation, token/temperature bounds, and a separate trusted system instruction when a caller supplies one.
- Filename/caption text is JSON-encoded and explicitly treated as untrusted data, reducing prompt-injection risk in AI title extraction.
- AI title extraction now rejects low-confidence or drastically changed titles and falls back to regex parsing; regex season/episode, quality, and language metadata remain authoritative.
- AI typo correction now uses conservative low-temperature instructions and rejects drastic title substitutions. AI remains optional: missing key, timeout, rate limit, malformed output, or validation failure falls back to non-AI search/indexing.
- Offline validation: Python syntax compilation and a mocked unrelated-title rejection test passed. Live Groq API behavior still requires the user's API key and deployed environment.


## v12.6.2 Final — runtime bug fixes and source defaults
- Added the missing shared sliding-window `_rate_check()` limiter used by AI-heavy commands; per-user requests are bounded and limiter memory is periodically pruned.
- Fixed an undefined `user` reference in the OMDb-to-TMDB TV-series fallback path; the requesting Telegram user is now passed explicitly.
- Configured the two requested source chat IDs as defaults when `GROUP_IDS` is not supplied: `-1004448937834` and `-1003922968690`. An explicit `GROUP_IDS` environment variable still overrides these defaults.
- Corrected `/addsource`, `/grpstats`, and `/help` text so it no longer suggests unsupported historical backfill or single-file scanning.
- Offline checks: Python syntax/compileall, unresolved-global static scan, sliding-window limiter behavior, five episode parser cases, and ZIP integrity passed.
- Not verified: live Telegram permissions/updates, Groq/TMDB/OMDb credentials, Turso connectivity, and Render deployment. These require the user's deployment environment.


## v12.6.3 — all-source live auto-indexing

- Added `AUTO_INDEX_ALL_GROUPS=1` by default: new video/document posts are indexed from every group/channel where the bot receives updates, not only the two default source IDs.
- `/stopgroup CHAT_ID` remains an opt-out for an individual chat. Set `AUTO_INDEX_ALL_GROUPS=0` to return to the explicit `GROUP_IDS` + `/addsource` allow-list.
- Added a diagnostic log when a media post has neither caption nor filename and cannot be meaningfully titled for search.
- Historical backfill remains disabled; this release does not fetch arbitrary old chat history or forward/copy/re-upload messages.


## v12.6.3 — Group 2 auto-index hardening

- Registered the group/channel media indexer in an earlier handler priority so conversation handlers cannot consume eligible media updates first.
- Added structured incoming/skipped/failed/success logs with source chat ID and message ID.
- Added admin `NEW VIDEO FOUND` notifications with group title/ID, message ID, normalized title, episode, quality, language and timestamp. Duplicate `(chat_id, message_id)` rows are ignored and do not trigger a new-video alert.
- Added `/sourcecheck CHAT_ID` to inspect Telegram access/admin status, watched/paused state and per-source indexed count.
- Added season-pack parsing for `S5` / `Season 5` names so `Panchayat S5` indexes under the canonical title `Panchayat` with season metadata.
- Kept group indexes separated by `chat_id`; no existing rows are cleared, and no source messages are deleted, forwarded, copied or re-uploaded.
- Offline syntax and parser tests passed. Live Group 2 delivery cannot be proven without the deployed bot's Telegram permissions and runtime logs.

## v12.6.5 — Group 2 media diagnostics
- Added explicit `[MEDIA-UPDATE]` logs before source filtering, including chat ID, media kind, MIME type and filename. This distinguishes Telegram update delivery from source filtering and parser/database failures.
- Unsupported document media now emits a diagnostic log instead of silently returning.
- If a valid video arrives without a caption or document filename, the admin receives a clear warning with group ID and message ID; the bot does not invent a misleading title.
- Existing group index rows and original source messages are untouched.
- Live Group 2 delivery still must be verified from the deployed Render logs and `/sourcecheck`; source code alone cannot prove Telegram is delivering updates.


## v12.7.0 — delivered-video expiry and bot attribution
- Added a clickable `@LatesttMoviebot` link to captions on indexed files delivered by the group-index search/send flow.
- The bot-delivered copy is scheduled for deletion after 30 minutes; a warning is sent at 28 minutes. The warning message is auto-deleted after 60 seconds.
- Only the message sent by this bot to the requesting chat is targeted. Source-group originals and stored index rows are not deleted.
- Existing temporary bot messages that already use the shared `auto_delete` helper retain their 60-second behavior; important/help/admin messages are not globally force-deleted.
- Expiry timers are in-memory asyncio tasks and can be lost if the Render process restarts before the 30-minute deadline.
- Offline checks: Python syntax compilation and ZIP integrity. Live Telegram send/delete permissions and deployment behavior require verification on the user's bot.


## v12.7.1 — persistent expiry and request resolution
- Persisted delivered-video expiry deadlines in the group index database.
- Added background worker to restore 28-minute warnings and 30-minute deletion after restarts.
- Added conservative auto-close for open missing-episode requests when a newly indexed item has an explicit matching SxxEyy tag and title.
- Source-group originals are not touched.

## v12.7.2 — Movie Missing-Request Workflow
- Added `/requestmovie <title> [year]` for users to request an unindexed movie.
- Added admin-only `/movierequests` and `/closemovierequest <id>` commands.
- Added persistent `missing_movie_requests` table; existing database tables and records are preserved.
- Movie requests notify the configured `ADMIN_ID` and requester receives an acknowledgement.
- Newly indexed movie records can auto-close matching open requests only when normalized title similarity is at least 0.92 and the supplied year does not conflict.
- Added movie request commands to `/help`.
- Existing episode request workflow remains available.


## v12 Advanced — 2026-12-11
- Added focused `/duplicate` command and full `/duplicates` audit.
- Added persistent admin duplicate review states via `/duplicatereview`.
- Duplicate reports distinguish repeated title/episode groups from distinct quality/language variants; no automatic source deletion.
- Updated `/start` version label and `/help` duplicate/index guidance; removed unrelated browser promotion.
- Clarified that Telegram Bot API cannot fetch arbitrary historical chat messages; historical backfill is not falsely reported as supported.

## v12.8 — Duplicate identity audit and source database diagnostics
- Persist Telegram `file_unique_id` for newly indexed videos; add a safe schema migration for existing databases.
- `/duplicate` now uses the common filename parser for season/episode forms, including long serial episode numbers.
- `/duplicates` reports candidate title/episode groups, known identical Telegram file IDs, and quality/language variants without deleting anything.
- Added inline admin review actions (approve/reject/reviewed/pending) and retained `/duplicatereview` command compatibility.
- Added read-only `/indexaudit` per-source health report.
- Existing historical records without `file_unique_id` are explicitly marked unknown rather than falsely classified as exact copies.


## v12.9 Advanced – Reliability and review UX
- Persisted short-lived bot-message deletion deadlines; pending deletions resume after restart when Turso persistence is configured.
- NEW VIDEO FOUND admin notices show a 60-second auto-delete notice and are scheduled for deletion.
- Delivered videos now warn at 29 minutes (one minute before expiry), with warning retries and reply-to-video context; deletion remains scheduled at 30 minutes with retry.
- Duplicate audit now displays 10 candidates per page with Previous/Next navigation and retains Approve/Reject/Reviewed/Pending actions.
- Existing server settings continue using the persistent JSON store; configure TURSO_DATABASE_URL and TURSO_AUTH_TOKEN to retain them across Render restarts/redeploys.

## v13.0.1 — Duplicate review hardening
- Duplicate review identity now includes normalized title, episode, quality, and language.
- Duplicate audit groups exact variants separately; different resolutions/languages are not merged.
- Added safe migration for `duplicate_reviews.quality` and `duplicate_reviews.language` on existing SQLite/Turso databases.
- Preview is restricted to the exact reviewed quality/language variant.
- Added read-only `/duplicateai` candidate review using Groq when configured, with strict episode/known-variant gates and no automatic approvals/deletions.
- Approve/Reject/Reviewed cards display the result and schedule deletion after 10 seconds; Pending cards remain.
- Added offline regression tests for duplicate keys, variant separation, and migration presence.


## v13.1.0 — Neon and media reliability update
- Added Neon PostgreSQL support through Render `DATABASE_URL`; PostgreSQL takes priority over legacy Turso configuration.
- Added a compatibility layer for the existing SQLite-style queries, including placeholders, conflict handling, schema auto-increment, schema introspection and duplicate-audit aggregation.
- Added `psycopg[binary]` to deployment requirements.
- Added support for more video, audio, image, archive and document extensions; photo, animation, voice and video-note uploads without captions receive a neutral media label rather than being dropped.
- Only delivered video copies receive the 29-minute warning / 30-minute deletion schedule. Source-group messages are not deleted.
- Render `SERVER_S1_URL` through `SERVER_S6_URL` values now override older saved URLs after every restart/redeploy; admin-saved URLs remain active when no environment override is configured.
- Added offline regression tests for PostgreSQL SQL translation, media classification, long episode numbers and server URL precedence. Live Neon and Telegram tests still require the deployment environment.

## v13.1.4 — Series & Episode Matching Improvements
- Strengthened series index matching to use all meaningful title tokens and TMDB original-title aliases instead of relying on a single longest word.
- Exact season/episode lookups normalize legacy zero-padding, retain all quality/language variants, and order best quality first.
- Season 0 is treated as Specials/Bonus separately from regular season and episode totals; season-pack E0000 tags are not counted as individual episodes.
- Added parsing for Bonus, Special, Extra, OVA/OAV, BTS, Reunion, Aftershow, and Behind-the-Scenes numbered extras.
- Series card separates regular episode totals from TMDB Specials/Bonus totals and exposes an IMDb reference when TMDB supplies an IMDb ID. When `OMDB_API` is configured, each regular season also gets an optional IMDb/OMDb episode-count cross-check against TMDB.
- No group index rows are deleted, rewritten, or re-indexed by these changes.

## v13.1.5 — Exact serial episode workflow
- Added exact bare-number episode search (`TMKOC 4888`) in addition to `Episode 4888` and `SxxExxxxx` selectors.
- Added `/latest <series>` and a Latest Episode inline button. Both distinguish newest indexed upload from highest episode number and link to the original source message.
- Added admin-only `/setepisode CHAT_ID MESSAGE_ID TITLE SEASON EPISODE` correction with a persistent audit trail; updates the existing Turso index row without re-indexing or touching source media.
- Added the new commands to help and README.

## Reindex reliability patch (2026-12-28)
- Replaced process-memory-only reindex cursor and preview with a Turso-persisted checkpoint and pending preview.
- Added `/reindextitles status`, `/reindextitles reset`, and configurable batch size (1–200).
- Prevented generating a later batch while an earlier preview is still pending, avoiding skipped rows.
- Preserved existing quality/language/year/episode values when the parser cannot recover a value from the filename.
- Expanded episode-number parsing and manual `/setepisode` validation to six digits for long-running serials.
