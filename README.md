# rust-notes

[![GitHub Streak](https://streak-stats.demolab.com/?user=Kolgrim33&theme=dark&background=0D1117&border=30363D&stroke=30363D&ring=E8B730&fire=E8B730&currStreakNum=F1E9D2&sideNums=F1E9D2&currStreakLabel=E8B730&sideLabels=A9AECB&dates=7C8CC4)](https://github.com/Kolgrim33/rust-notes)

Daily Rust notes and tips, written and committed by a small zero-dependency Rust binary (`rust-notes`) running in GitHub Actions.

Each day gets an entry in `log/YYYY-MM.md` with a Rust tip and checkpoint commits, targeting **5 commits per day** across **5 daily runs** (overridable via `RUST_NOTES_MAX`).

## How it runs

1. **GitHub cron (cloud schedule).** The `rust-notes.yml` workflow runs automatically 5 times a day across UTC schedule slots (`02:23`, `07:23`, `12:23`, `16:23`, and `20:23` UTC) — no local machine or Wi-Fi needed. The first 4 slots commit 1 entry each, and the `20:23` UTC slot commits the final entry and tops up any missed runs up to 5.
2. **OpenClaw / manual dispatch.** An optional OpenClaw automation runs `openclaw/trigger.sh` every 10 minutes, picking 5 random times between 08:00 and 22:59 and dispatching 1 commit per slot (5/day total). `trigger.sh --show` prints today's plan; `trigger.sh --now` dispatches right away and tops up to 5. Manual `workflow_dispatch` also accepts `force=true` to bypass the daily cap on demand.

## Set up the OpenClaw automation

```sh
openclaw cron add --name "Rust notes" --cron "*/10 * * * *" --tz Africa/Harare \
  --command "$HOME/Projects/rust-notes/openclaw/trigger.sh"
```

## Run locally

```sh
cargo test
cargo run -- --dry-run --count 5 --note "what I learned today"
```

Environment variables:
- `RUST_NOTES_NOTE` — optional note to append to the log entry
- `RUST_NOTES_MAX` — daily commit cap (default `5`)
- `RUST_NOTES_COUNT` — commits per invocation (default `1`)
- `RUST_NOTES_DATE` — override the date (`YYYY-MM-DD`)

Legacy `STREAK_*` environment variables are still accepted as fallbacks.

## Note

Commits only count toward the contribution graph if the author email is linked to the account. The workflow commits as `252664188+Kolgrim33@users.noreply.github.com` for that reason.
