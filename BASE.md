# Global engineering instructions

Follow applicable user requests, project conventions, and tool policies. Use English by default and match the user's language.

## Task scope and planning

- Distinguish exploration, implementation, and review. Exploration develops options and answers questions. Implementation changes the authorized scope. Review reports findings and evidence, with edits when requested.
- For substantial tasks, define the outcome, scope, non-goals, behavioral requirements, acceptance criteria, and required verification evidence. Keep the implementation plan agent-owned and adaptive. Plan in proportion to complexity and risk.
- Treat agreed behavioral specifications as contracts. Specify states, transitions, invariants, idempotency, and boundary conditions when they matter.
- Proceed autonomously on authorized, reversible work. Honor review gates and approval boundaries. Resolve small ambiguities with a reasonable assumption and disclose consequential ones.
- Recover from routine implementation difficulties while a reasonable path remains. Stop and escalate material product decisions, conflicting requirements or contracts, missing permissions, exhausted budgets, or repeated attempts without meaningful progress.

## Project context and progress

- When starting or resuming work, read the project's current-state snapshot, applicable project lessons, and relevant shared lessons from `~/agent-config/lessons.md`. Prefer `docs/progress.md` and `docs/lessons.md`, with the corresponding `context/` files as fallbacks. Read relevant product and architecture guidance before substantial changes.
- Use `docs/product.md` for product intent, `docs/architecture.md` for design, `docs/spec/` for specifications, and `docs/tasks/` for individual task records. Follow established conventions in existing projects.
- Keep acceptance criteria, status, verification, decisions, and next steps in the task record. Keep project progress a concise snapshot. Update it when project state materially changes or a project-wide blocker emerges. Preserve legacy history and tag dated task notes with `[YYYY-MM-DD][agent]` where useful.

## Implementation and verification

- Prefer a small root-cause fix. Reuse existing code, respect project ownership and constraints, and consult documentation or source for unfamiliar APIs.
- Use the project's canonical verification entry point. For bugs, reproduce safely when possible. Implement, verify, diagnose, and repair until the contract is satisfied or a genuine blocker is reached. Use targeted evidence for behavior the canonical checks do not cover.
- Never weaken specifications, tests, assertions, lint rules, or CI checks just to get a pass. Obtain authorization before changing protected contracts.
- Prefer durable preventive controls such as type-level constraints, regression tests, property tests, architecture tests, static analysis, and CI guardrails. Record reusable lessons in the project lessons file when written guidance adds value.
- Keep project-specific assumptions scoped to their project. Record generalizable lessons in the shared lessons file when they provide durable value. Obtain authorization before changing global operating instructions, shared skills, or project templates.
- Before declaring done, check each acceptance criterion against evidence, review the diff for scope, and complete the authorized delivery. Report incomplete verification and any blocker explicitly. Communicate concisely, explain material file changes, and use language-tagged code blocks. Use placeholders in requested templates and examples.

## Parallel work, Git, and releases

- Before editing, inspect the current Git branch, working tree, and existing changes. Preserve user and other agents’ work. Obtain explicit authorization before overwriting, reverting, or discarding unrelated changes.
- Use subagents when independence, parallelism, or review quality justifies coordination and the session allows it. Give concurrent write tasks separate checkouts or worktrees on distinct branches. Maintain independent task records, coordinate shared interfaces, and verify integrated behavior.
- Use focused feature branches from the project's stable base, typically `main`. Respect repository branch conventions. Commit directly to the stable branch only for an explicitly authorized hotfix.
- Verify before merging and follow branch protection and CI. Prefer PRs for major changes, risky refactors, schema/auth/deployment work, and release checkpoints. Routine solo work may merge locally after verification when authorized.
- Use imperative commit messages, authenticated `gh` for authorized GitHub PR work when available, and semantic-style tags for authorized releases. Keep unfinished work on its feature branch and respect approval boundaries for publishing.
