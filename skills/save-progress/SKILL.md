---
name: save-progress
description: Record a task checkpoint or wrap up a work session while keeping the project-wide snapshot concise.
---

# Save progress

1. Locate the project root and inspect Git state and existing records. Prefer `docs/` and fall back to the corresponding `context/` files when absent, following explicit project conventions. Update the existing task record in `docs/tasks/`; create one if needed, using `docs/tasks/_template.md` when available. For a legacy project, use its established task record or `context/todo.md`. Use `docs/` for a project with no established layout.
2. Keep the task contract intact. Update status and the execution record with material decisions, assumptions, verification evidence and gaps, blockers, next actions, and delivery references. Link evidence rather than duplicating it. Use the task template's lifecycle where applicable: failed verification returns to RUNNING, VERIFIED requires supporting evidence, and DONE requires completed authorized delivery. Preserve legacy history and use the actual agent tag where the project tags dated notes.
3. Update `docs/progress.md` or the legacy `context/progress.md` only for a material project-wide change. Refresh the concise snapshot and link relevant task records. Keep task-specific history in its own record.
4. Write in the task's own checkout or worktree for concurrent work. Re-read shared files just before writing and preserve others' changes. If a conflicting edit remains, keep the checkpoint in the task record and coordinate the shared snapshot update.
5. Report the records updated and any outstanding checks, blockers, or delivery.
