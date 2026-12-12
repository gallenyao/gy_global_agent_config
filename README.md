# Agent engineering configuration

Edit `BASE.md` for shared instructions, `adapters/` for tool-specific instructions, and `lessons.md` for cross-project lessons. Each portable skill lives under `skills/<name>/SKILL.md`. Use `templates/project/` when starting a project that needs these conventions.

| Agent | Rendered global instructions | Portable skills |
| --- | --- | --- |
| Codex | `~/.codex/AGENTS.md` | `~/.agents/skills/<name>` |
| Claude Code | `~/.claude/CLAUDE.md` | `~/.claude/skills/<name>` |
| Cursor Agent | `~/.cursor/rules/agent-engineering.mdc` | `~/.agents/skills/<name>` |
| Antigravity | `~/.gemini/GEMINI.md` | `~/.gemini/config/skills/<name>` |

The renderer copies the rule text into native files and creates individual skill links. The legacy Codex and Claude lessons paths point to the canonical file. Cursor account and team rules remain under Cursor's controls. Cursor's bundled skills stay under `~/.cursor/skills-cursor`.

## Synchronization

Requires Bash, Python 3.8 or later, and the macOS file utilities. Run from the canonical repository so skill links point into `~/agent-config`.

```bash
./sync.sh --dry-run --adopt  # Review the initial migration
./sync.sh --adopt            # Adopt the audited paths after review
./sync.sh --dry-run          # Preview later changes
./sync.sh                    # Publish later changes
./sync.sh --check            # Exit 1 when changes are pending or drift exists
./sync.sh --dry-run --rollback sync-BACKUP
./sync.sh --rollback sync-BACKUP
```

Each apply backs up existing targets and verifies those backups before changing the runtime files. Backups and the local sync state are excluded from Git. Backups are stored in `.backups/` under the relative path from the home directory. To roll back, pass the backup directory name to the rollback commands above. Rollback verifies the saved copies, refuses unrecognized local changes, and resets the sync state. Roll back multiple syncs in reverse order. Keep backups until discovery checks pass.

Sync compares installed paths to both their previous and desired states. An independently edited entry is reported as drift and blocks the whole apply. Review the change, reconcile it into the source if appropriate, and restore the previous generated file or link before syncing again. A destination that already matches the desired state is accepted. The old Claude-to-Codex mirroring script has a separate retirement backup. Its original path now explains how to use this repository.

## Verify discovery

- Codex reads global `AGENTS.md` at startup. An active `AGENTS.override.md` takes precedence. Use a new session and confirm the global instructions and both skills.
- In Claude Code, start a fresh session, check `/memory` for the global file, and check the slash-menu for both skills.
- In Cursor, reload the window and check Customize → Rules and Skills, then verify that the local engineering rule applies to a fresh Agent chat. Account and team rules can also appear.
- In Antigravity, start a fresh session and check Customizations → Installed → Skills & Rules or search for a managed skill by name in the slash menu. The sync links each skill individually in the global skills directory and treats existing entries with the same name as drift when they differ.
