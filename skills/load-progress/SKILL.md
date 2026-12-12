---
name: load-progress
description: Restore the relevant project and task context when asked to resume, catch up, load progress, or check status.
---

# Load progress

1. Locate the project root. Inspect the current Git branch, working tree, and changes without modifying them. Read `docs/progress.md` and relevant `docs/lessons.md`. For each missing file, fall back to its `context/` equivalent. Follow an explicit repository convention where it differs.
2. Resolve the requested or clearly active task from the snapshot and `docs/tasks/`. In a legacy project, use the established task record or `context/todo.md`. Read the task contract and execution record, the relevant parts of linked specifications, and available verification evidence. If several tasks fit, surface the choice instead of assuming one.
3. Summarize project state, task outcome and status, material Git changes, verification results or gaps, blockers, and the next action. Distinguish recorded evidence from the current checkout. Report missing or stale records and call a check current only when its evidence applies to the current changes.
4. Continue the task if requested. A recap alone leaves the checkout untouched.
