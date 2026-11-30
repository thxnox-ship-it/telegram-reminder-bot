# Handover — telegram-reminder-bot

_Snapshot for continuing work in a fresh context window. Last updated: 2026-07-02 — 3 PM/6 PM slots added, wording tweaks, token-leak fix._

## What this project is
A Telegram bot that sends reminder messages to a chat at 9 AM / 12 PM / 3 PM /
6 PM / 9 PM **Singapore time (SGT)** on one of four schedules: date(s) of the
month, weekly (one weekday), monthly-by-weekday (first/second/second-last/last
X-day), or quarterly (every 3 months from a start date). Reminders run for
1–12 months (final message flagged) or indefinitely. Every send starts with a
`🙌 REMINDER:` header. Python, `python-telegram-bot[job-queue]==21.6`.

- **Local path:** `/Users/hxteo/Documents/Claude Code/telegram-reminder-bot`
- **GitHub:** https://github.com/thxnox-ship-it/telegram-reminder-bot (public)
- **Deploy:** Railway, **auto-deploys on push to `main`** (GitHub integration; no
  separate Railway push needed). Runs as a `worker` (`Procfile`, `railway.json`).
- **Main file:** `bot.py`. Tests: `test_schedule.py`. Docs: `README.md`.

## Current state (all DONE)
`main` is at commit `8a557ab` as of 2026-07-02, pushed to origin; Railway
auto-deploy triggered by that push. Local `main` tracks `origin/main`; working
tree clean (only untracked files are `HANDOVER.md` itself and `__pycache__/`
— both intentionally uncommitted). `python3 test_schedule.py` passes all 63+
checks (exit 0).

Shipped 2026-07-02 (this session):
- **New send slots:** 3 PM (☕) and 6 PM (🍽️) added alongside 9 AM/12 PM/9 PM
  — `SEND_HOURS`/`HOUR_LABELS`/`HOUR_EMOJI` now cover all five; both time
  keyboards render from those dicts instead of being hardcoded.
- **Security fix (commit `3277d5c`):** `httpx` was logging full request URLs
  at INFO, and Telegram's API embeds the bot token in the URL
  (`.../bot<TOKEN>/getUpdates`) — every poll leaked the live token into
  Railway's logs. User pasted one such log line into chat. Silenced `httpx`
  to WARNING. **User was told to revoke/rotate the token via @BotFather and
  update Railway's `BOT_TOKEN` — unconfirmed whether they've done this yet,
  treat as outstanding.**
- Several UI wording changes per user request (menu greeting, kind picker,
  ordinal/weekday prompts, duration question) — all cosmetic, no logic
  changes; see git log for exact copy.
- Added a 63-check stress-test section to `test_schedule.py` verifying
  weekly/monthly-by-weekday/quarterly firing against independently written
  reference calculations (not reusing bot.py's own scheduling code), plus
  end-to-end duration/indefinite correctness via the real `setup_callback`
  handler.

Fixes shipped earlier (session of 2026-06-30 → 07-01, commit `2ab62ac`):
- **Dedupe:** each reminder has `last_sent` (ISO date); sent at most once/day.
- **Catch-up:** `catch_up` job runs ~5s after boot, delivers today's missed
  slots (crash/redeploy/cold-start safe), deduped so no double-sends.
- **/start and /help** commands + BotFather registration via `set_my_commands`.
- **Expired-resume fix:** resuming an ended reminder now prompts for a new
  duration instead of silently doing nothing.
- **Change duration / extend** button in the reminder detail view.
- **Next fire date** shown in `/status` and detail; "⌛ Ended" status.
- Short-month note ("day 31 → 28 Feb") also shown when editing days.
- Back buttons added to previously dead-ending confirmations.
- Startup logs the resolved `DATA_FILE` and warns if it looks ephemeral.

Shipped in the 2026-07-01 (night) session — schedule types:
- **`type` field** per reminder: `monthly_date` (default when absent — old
  reminders migrate implicitly), `weekly` (`weekday` 0=Mon..6=Sun),
  `monthly_weekday` (`ordinal` first/second/second_last/last + `weekday`),
  `quarterly` (`start_date` ISO; fires every 3 months, short months clamp).
- **Engine:** `fires_on(r, day)` + `next_occurrence(r, after)` (forward scan,
  120-day cap + quarterly future-start shortcut) replaced
  `next_reminder_date()`; used by the send job, `/status`, and final-message
  detection.
- **Setup flow:** Create → "date(s) of month" vs "day of week"; day-of-week →
  weekly/monthly/quarterly branches, all inline buttons except quarterly's
  typed start date (`_parse_date`, several formats, past dates rejected).
- **♾ Indefinite** button on both duration keyboards → `end_date: None`
  (never expires, never sends a final message).
- **Header:** `🙌 REMINDER:\n` prepended at send time to every reminder,
  including pre-existing ones (not stored in `message`).
- Editing adapts per type ("Change schedule": weekday picker / ordinal+weekday
  pickers / typed start date / typed day numbers).

Data model per reminder:
`{id, type, hour, message, paused, end_date (ISO or null), last_sent}` plus
type-specific fields (`days` | `weekday` | `ordinal`+`weekday` | `start_date`),
stored as JSON keyed by chat_id at `DATA_FILE` (default `/data/reminders.json`).

## Tests
`test_schedule.py` imports the REAL functions from `bot.py` and drives
`send_reminders()` / `catch_up()` with a faked clock + in-memory store + captured
sends. 28 checks (monthly firing, hour filter, end-of-month clamp, pause, dedupe,
catch-up, extend, next_fire_date, weekly, monthly-by-weekday incl. second-last,
quarterly incl. Feb clamp, indefinite, header, date parsing). Run:
```
python3 test_schedule.py     # exits non-zero on failure
```
Note: local machine has `python-telegram-bot` 22.7 installed (repo pins 21.6);
tests pass on 22.7.

## OUTSTANDING — the one thing left
**Attach a persistent `/data` volume in the Railway dashboard.** Railway's
filesystem is ephemeral; without a mounted volume, all reminders + `last_sent`
state are wiped on every redeploy. Steps: Railway → service → Settings → Volumes
→ New Volume → mount path `/data`; confirm `DATA_FILE=/data/reminders.json` under
Variables; redeploy. User said "done" to this but it was NOT independently
verified — confirm the volume is actually mounted if unsure.

Optional follow-up: verify the latest Railway deploy went green.

## Gotchas / context for next session
- **Do NOT edit files via the GitHub web editor (CodeMirror) for this repo.**
  Pasting into it silently dropped a multibyte char (a `─` in a comment) in
  `test_schedule.py` during this session. Always push via git instead.
- **Auth quirk:** `gh auth status` reports "not logged in" and `~/.config/gh`
  doesn't exist in the Bash tool's view, yet `git push` to `origin/main` works
  (credential is in the macOS keychain via `credential.helper=osxkeychain`).
  So: git push works; don't trust `gh auth status`; don't probe the keychain
  (the auto-mode classifier blocks credential-scanning commands).
- Day-of-week scheduling was declined in the first session but the user
  reversed that on 2026-07-01 — weekly/monthly-by-weekday/quarterly now exist.

## Memory
Project memory file exists at
`~/.claude/projects/-Users-hxteo-Documents-Claude-Code/memory/telegram-reminder-bot.md`
(indexed in MEMORY.md) and reflects the above.
