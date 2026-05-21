# claude-dream — collection

Brain-dump space while the project is still amorphous. Promote items out of here as they harden into specs, code, or Notion Ideas/Project rows.

## Premise

A Claude Code surface that *dreams* — synthesizes ideas, journal echoes, and recent session content into mashups, maturation paths, and kill-list candidates. Today this exists as three slash commands (`/idea-capture`, `/idea-sync`, `/idea-dream`) operating on the Notion **Ideas** DB. The next step is to make it a first-class surface, eventually inside `claude-sessions`.

## What's already in place

- `~/.claude/commands/idea-capture.md` — one-off spark → Notion row.
- `~/.claude/commands/idea-sync.md` — journal `#idea` lines → Notion rows (idempotent via `<!-- synced:ideas:<id> -->` sentinel).
- `~/.claude/commands/idea-dream.md` — weekly synthesis pass. Reads Ideas DB + last 7 days of `~/Notes/journals/` + `pages/claude___*.md`. Writes a `Dream Pass — YYYY-MM-DD` child page under the Ideas DB; bumps Heat/Last Touched/Status on cited rows.
- Notion **Ideas** DB: `06168458e2c34ff084d74c034bd2d211` (data source `814123be-4462-46bb-b600-15e9400ca22f`).

## Integration target: `claude-sessions`

`claude-sessions` already indexes every Claude Code session JSONL into SQLite and surfaces it via CLI, menubar, and a FastAPI+React dashboard. It also has an optional Notion todos overlay (`NOTION_TOKEN` + `CLAUDE_SESSIONS_NOTION_DB_ID`).

Natural extension points:

1. **Second Notion overlay: Ideas.** Mirror the todos pattern — env var `CLAUDE_SESSIONS_IDEAS_DB_ID`, a sync routine in `claude_sessions/dash/`, and a route that returns Raw/Cooking ideas.
2. **New CLI subcommand: `claude-sessions dream`.** Wraps the `/idea-dream` synthesis logic in Python so it runs unattended (cron / launchd) without needing a live Claude conversation. Reuses the indexed session content as the "journal echoes" source — it's richer than the Logseq journals alone.
3. **Dashboard route: `/dream/`.** Per-pass synthesis pages rendered from Notion + the local index. Lets the user browse past dream passes, click into cited ideas, and see which sessions sparked them.
4. **Menubar action.** "Run dream pass" item that fires the CLI and notifies on completion. Low priority.
5. **Idea capture from session.** Right-click a session row in the dashboard → "Capture as idea" → opens a modal that pre-fills Spark with the session prompt and Origin with the session id.

## Open questions

- Does the synthesis logic live in `claude-sessions` (pulls from Anthropic API directly) or stay as a slash command and call out to claude? The slash command is cheaper to maintain but won't run unattended.
- Should the Ideas DB id be a separate env var, or do we promote a single `CLAUDE_SESSIONS_NOTION_*` config namespace?
- Where does the `Dream Pass — YYYY-MM-DD` page live — Notion only, or also cached in SQLite for offline browsing in the dash?
- Does this become its own pypi package (`claude-dream`) that `claude-sessions` depends on optionally, or does it land as a `[dream]` extra inside the existing package?

## Collection bucket (drop sparks here)

<!-- Add raw thoughts below. Promote to Notion Ideas DB via `/idea-capture` once they're coherent enough. -->

-
