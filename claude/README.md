# Claude setup

Claude Code jobs that should follow me to a new machine or account. Global agent instructions are in `../agents/AGENTS.md`, which is symlinked to `~/.claude/CLAUDE.md`.

## What is here

| Repo path | Symlinked to | What it is |
|---|---|---|
| `scheduled-tasks/tech-news-digest/` | `~/.claude/scheduled-tasks/tech-news-digest/` | The prompt for the tech news digest scheduled task (`SKILL.md`) |
| `tech-news/interests.md` | `~/tech-news/interests.md` | Topics, skip list, sources and feedback log for the digest |
| `tech-news/delivery.example.md` | copied to `~/tech-news/delivery.md` if missing | Template for recipients and sender |

## What is deliberately not here

This repo is public, so these stay local:

- `~/tech-news/delivery.md`: the recipient and sender addresses (other people's email addresses).
- `~/tech-news/digests/`: past digests. A fresh machine just starts without history; the job only reads the latest one to avoid repeats.

## Restoring on a new machine or account

1. Run the installer (`python3 install.py`). It creates the directories, links the files above and copies `delivery.example.md` to `~/tech-news/delivery.md` if that file is missing.
2. Fill in `~/tech-news/delivery.md` with the real recipients and sender.
3. Install the Resend plugin in Claude Code and sign in to it. The digest is sent with its `send-email` tool, and the sender domain must be verified in that Resend account.
4. Register the schedule. The Claude desktop app keeps the schedule itself outside `SKILL.md`, so a linked folder alone is not enough. Ask Claude in the desktop app:

   > Create a scheduled task `tech-news-digest` from `~/.claude/scheduled-tasks/tech-news-digest/SKILL.md`, running at 12:15 every other day (cron `15 12 */2 * *`).

   Check with "list my scheduled tasks" afterwards that it shows up and is enabled.

## Adding another job

Put its prompt in `scheduled-tasks/<task-id>/SKILL.md`, add a symlink entry in `config.json` and a row in the table above, and note its schedule here. Keep anything personal (addresses, keys, tokens) in a local file next to the job, with an `.example` template in the repo.

## Schedules

| Task | Cron | Human |
|---|---|---|
| `tech-news-digest` | `15 12 */2 * *` | 12:15 every other day |
