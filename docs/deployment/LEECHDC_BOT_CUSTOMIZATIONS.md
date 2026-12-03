# @mhjoyleechdc_bot Live Customizations Runbook

**Last updated:** 2026-10-01
**Container:** `serene_maxwell` (bot `@mhjoyleechdc_bot`), files under `/srv/bot-storage/serene_maxwell/`.

This bot runs a separate deployment of the codebase. Several changes were applied **inside the running container** (not in this repo). If the container is recreated from its image, re-apply them from `/srv/bot-storage/serene_maxwell/patches/`.

## Summary of changes

| Area | Change | Where |
| :--- | :--- | :--- |
| Drive auth | New OAuth `token.pickle` (file and MongoDB copy) | see [Drive Authentication Runbook](../storage/GDRIVE_OAUTH_SETUP.md) |
| Global thumbnail | Cine Motion image used for every leech and every user | `/app/global_thumb.jpg`, `users.THUMBNAIL` in MongoDB |
| Universal prefix | `MOTION PICTURE-@mhjoybots` on all uploaded names, including split parts | `config.py`, `settings.config`, `settings.deployConfig`, every user |
| Queue limit | `QUEUE_DOWNLOAD=2`, `QUEUE_UPLOAD=2` | `config.py`, both MongoDB config docs |
| Status API | Read-only `GET /api/status` for the HDHub4u pipeline | `status_export.py` plus host service `leech-status-api` |
| Drive auto-backup allowlist | Automatic Drive backup after a leech only for Mr. Nobody | `bot/helper/common.py` |
| Slow-task watchdog | Auto-cancels downloads under 100 KB/s or active uploads under 200 KB/s for 10 min (after 3 min grace) | `bot/helper/ext_utils/slow_task_watchdog.py` |
| Non-Premium TDLib uploads | Uploads of 500 MB or more go through the TDLib account pool (native threads) instead of CPU-bound Pyrogram; 2 GB parts. Off switch: `touch /app/tdlib_free_off` | `bot/helper/common.py` (`TDLIB_ALLOW_FREE`) |

**Source of truth (full details, IDs and rules live there, not here):** the bot's own checkout `/srv/bot-storage/serene_maxwell/app` (its own private repo). As of 2026-10-01 every change above is synced there and verified identical to the live container. Its `AGENTS.md` makes syncing mandatory for every future change.

Config values live in **three** places (`config.py` and the MongoDB documents `settings.config` and `settings.deployConfig`). Change all three or a restart reverts the value.

## Global thumbnail

- Fallback order: `-t` on the command, the user's own thumbnail, `/app/global_thumb.jpg`, then the auto-extracted video frame.
- `thumbnails/` is wiped and rebuilt from MongoDB on every start, so the image is also stored in `users.THUMBNAIL` for all existing users (backups of old thumbnails: `thumb_backup_20261001/`).
- Patched `telegram_uploader.py` and `tdlib_uploader.py` (`_user_settings`).
- Split parts get the thumbnail too (verified in Telegram Web).
- To change the image: replace `/app/global_thumb.jpg` (new users) and update `users.THUMBNAIL` (existing users).

## Universal filename prefix

`LEECH_FILENAME_PREFIX = "MOTION PICTURE-@mhjoybots"` is set globally and per user. Previous per-user values are in `patches/prefix_backup_20261001.json`.

## Queue limit

Two concurrent downloads and two concurrent uploads; extra tasks queue. Without it, concurrency was unlimited on a shared disk.

## Status API (HDHub4u integration)

- `status_export.py` (in `bot/helper/ext_utils/`, started from `bot/__main__.py`) writes `/tmp/leech_status.json` every 5 s.
- Host service `leech-status-api` (systemd, `/usr/local/bin/leech-status-api.py`) serves `GET /api/status` on localhost. Auth: header `X-API-Key`, key stored in a root-only env file on the host (never commit it).
- Response: `active`, `queued`, `busy`, `free_gb` (host disk), `limits`, `stale`, `tasks[]` (`id`, `name`, `state`, `progress` 0 to 1, `eta_s`).
- Expose it externally only through a TLS reverse proxy.

## Limits to know

- Max upload ~2 GB per file (`MAX_SPLIT_SIZE` = 2,097,152,000, upload sessions are not Premium); larger files are split into parts.
- **No FUSE** on this bot: extracting an archive (`-e`) needs about 2x the archive size on disk. The zero-double-storage engine exists only on `@mhjoyleech1bot` (`anasty-rss-mhjoybots-fuse-app-1`).
- Shared partition `/srv/bot-storage`: keep free space above the largest planned archive times 2.5.

## Drive auto-backup allowlist

Automatic Google Drive backup after a leech runs only for user IDs in `DRIVE_AUTO_BACKUP_USERS` (`bot/helper/common.py`), currently one user (Mr. Nobody). Everyone else gets a Telegram-only leech with no Drive line on the status card. Decided by the Telegram user who sent the command; group chat IDs are separate users. Edit the set and restart when idle to change it.

## Slow-task watchdog

Checks every 30 s and cancels through the task's normal cancel path (same as `/c`), then posts the reason in the chat. It judges only tasks in Download or Upload state, only after 3 min in that state, and uploads only once bytes are flowing, so queued tasks and uploads waiting for a slot are never cancelled. Any fast sample resets the 10 min clock. Kill switches inside the container: `/app/watchdog_off` disables it, `/app/watchdog_dry_run` only logs. Typical trigger: HDHub4u `pub-….r2.dev` links, which Cloudflare rate-limits (measured about 32 KB/s versus about 95 MB/s for `r2.cloudflarestorage.com` links).

## Re-applying after a container rebuild

Backups in `/srv/bot-storage/serene_maxwell/patches/`: `status_export.py`, `__main__.py.{before,after}-status`, `common.py.{before,after}-drive-gate`. The thumbnail patch (global fallback in both uploaders) and the config edits must be redone by hand. Always restart only when `/api/status` shows `active` and `queued` at 0.

## Helper-bot upload pool (2026-10-01)

Telegram uploads were slow because every upload went through user accounts whose home data center was about 170 ms from the server, and Telegram rate-limited them. Bot accounts live on a near data center and measured 15-19 MB/s each, and the speeds add up when several bots upload different files at the same time.

- `bot/core/helper_pool.py`: extra bots (`HELPER_BOT_TOKENS`) that upload files in parallel with the main bot. One file is uploaded by one bot; different files go to different bots, least loaded first. The main bot is a member of the pool too.
- The main bot keeps the dashboard and all commands. Helpers receive no updates and post only the uploaded files.
- Safe fallbacks: a helper that cannot post in the chat, is rate-limited or errors hands the file back to the main bot. Media groups and private chats always use the main bot.
- Sessions are stored on disk so a restart does not log the bots in again (Telegram rate-limits bot logins hard).
- Kill switch without a restart: create the file `/app/helper_off` in the container.
- 2026-10-17: the two original helper bots were banned by Telegram antispam and replaced by three new helper bots (four senders with the main bot). A banned helper shows `UserDeactivatedBan` in the log and its files fall back to the main bot; replace its token in `HELPER_BOT_TOKENS` (config.py and MongoDB) and restart when idle.
- The status API lists per-bot load and last speed under `uploaders`.
- Also fixed: a retried TDLib upload counted its bytes twice, so the dashboard showed over 100%.

## Upload thread leak fixes (2026-10-23, 2026-11-06)

Symptom: after a day or two every upload sits at 0 B, then fails with "Files Corrupted or unable to upload. Failed to invoke upload.SaveFilePart after 10 retries"; the container has thousands of `CryptoWorker` threads and is near its memory limit, so its CPU share is throttled.

- Cause: Kurigram (the Pyrogram fork) starts a one-thread crypto pool for every TCP transport and never shuts it down. Big uploads open several temporary connections, and every reconnect builds a new transport. A queued `Session.restart()` could also revive a temporary upload session after the upload had stopped it.
- Fix (`bot/core/telegram_speedups.py`): a temporary session's pool is shut down after it stops (2026-10-23); every closed or replaced connection shuts its pool down, and a finished temporary upload session can no longer restart (2026-11-06).
- Kill switch: environment variable `CRYPTO_POOL_FIX=0` (the 2026-11-06 part), then restart.
- Health check: the container's thread count should stay in the low hundreds; RAM after a restart is about 0.5 GiB.
- Not changed: file names, captions, tags, status API, destination chats.

## RSS cc line without a live mention (2026-11-06)

- When the sender of an order is a chat (the RSS channel), the `cc:` line of the reply card shows the chat title with a word joiner after every `@`. A title that contains an @handle no longer pings that account on every file.
- Kill switch: `CC_TITLE_NO_MENTION = False`, then restart.
- Not changed: users with a username or mention, file names, captions, tags, status API, destination chats.

## Upload self-heal (2026-11-08)

- A bot's cached upload connection can die silently: it still looks connected, but nothing it writes arrives and no error is raised. Files sent through it used to hang about 40 minutes and then fail with a false "Files Corrupted" message.
- Now the upload connection is pinged before each file and replaced if it does not answer; a part that fails on a network error is resent on a fresh connection; a file that still fails with a network error moves to another bot in the pool (up to 3 switches) and the failing bot is avoided for 15 minutes.
- Network failures now say "Upload failed: Telegram's connection kept failing on every bot tried; the file itself is fine." Only a real bad file is called corrupted. The status API reason for network failures is `upload_failed` or `timeout` instead of `extract_failed`.
- Kill switch: create the file `/app/upload_heal_off` in the container (takes effect at once), or set env `UPLOAD_SELF_HEAL=0`.
- Not changed: file names, split part names, document type, status API fields, destination chats.

## Partial jobs are reported (2026-11-08)

- A job could end "done" while one split part, or one file of a multi-file job, had failed. The event feed simply left that part out of `files[]`, so a consumer could not tell that anything was missing.
- The final event of every job now also has `files_total` (files or parts the uploader tried), `failed_files` (each file it gave up on, with `kind` = `network` when Telegram's connection failed and the file is fine, or `bad_file` when the same source would fail again) and `complete` (true only when everything arrived).
- Additive: no existing field, state, file name, caption or tag changed; `api_version` stays 1. Older events lack the new fields.
- Kill switch: create the file `/app/event_failed_files_off` in the container (takes effect at once), or set env `EVENT_FAILED_FILES=0`.

## A slow access check no longer drops a helper bot (2026-11-25)

- Before each upload the pool checks that a helper bot may post in the destination chat. A timeout, network error or flood wait during that check used to count as "not allowed to post", so healthy helper bots (all admins) were left out of the pool for two minutes whenever Telegram was slow.
- Now only a real answer from Telegram (left, banned, restricted, no post rights in a channel, or an access-refused error) marks a helper as unable to post. A failed check keeps the last known answer, or keeps the helper in the pool when there is none; it is never cached. A banned bot is still removed and the owner is alerted.
- No file names, captions, events or API fields changed.

## Health watchdog with automatic restart (2026-11-25)

- A small host service checks the bot every minute and restarts the container when it is clearly unwell: memory at 88% or more of its limit for 5 minutes, an abnormal thread count, uploads that stopped moving for 10 minutes or repeated upload failures, a status API that stopped answering, or (since 2026-11-27) uploads timing out on every bot (at least 15 bot switches and more switches than finished uploads in the last hour; this was behind the "Corrupted Files" split parts). It also restarts after 36 hours at a moment with no upload running (preferring the night), and after 48 hours regardless.
- Safety: 20 minutes between restarts, at most 4 in 6 hours (then it stops and tells the owner once), a dry-run mode and a kill switch. Before each restart it saves the list of running tasks, so lost orders can be resent.
- No bot code, file names, captions, events or API fields changed.

## Playable split resource bounds and fallback progress (2026-12-03)

- On 2160p H.265 files inside a 0.8-CPU / 3 GiB container, playable-split verification used to run two splits at once and up to 6 parallel decode checks per split without thread or stream limits, causing 120 s decode timeouts, 3x re-splits across `-map` variants, and cgroup OOM kills. A `ProcessLookupError` on an already-exited `ffmpeg` process also discarded finished splits and fell back to raw byte splitting with frozen status progress.
- Video splits (both playable `ffmpeg` and raw `split`) now run one at a time under `nice -n 19`, decode verification runs sequentially with `-threads 2 -an -sn -dn` (`-t 1.5` / `-sseof -2`), timeouts/stalls exit the variant loop without re-splitting, `proc.kill()` ignores exited processes, and raw byte-split fallback reports live byte progress.
- No file names, split part names, captions, tags, status API fields, or destination chats changed.
