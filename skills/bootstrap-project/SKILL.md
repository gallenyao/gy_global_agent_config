---
name: bootstrap-project
description: Start a new project from the canonical skeleton or adopt the engineering framework in an existing repository.
---

# Bootstrap or adopt a project

Confirm the target, product intent, scope, and authorized platforms. Record only confirmed information. Surface material open decisions and leave the affected behavior unresolved. Inspect the target tree, existing instructions, Git history, branch, and worktree before writing.

Use the canonical `templates/project/` from an available agent-config checkout, such as `~/agent-config/templates/project/` locally, or an authoritative copy supplied by the user. If the source is unavailable, report that dependency. Keep both spec and task templates in the resulting project.

## Bootstrap a new project

- Copy the skeleton into the authorized new target. If existing project content is present, follow the adoption workflow. Initialize Git only if repository initialization is part of the authorized request and the target is outside an existing repository.
- Fill in the relevant product and architecture sections from confirmed information. Classify platform status accurately. Keep Reserved platform directories as placeholders with only `.gitkeep`. A platform can be Planned before its native setup is authorized and available.

## Adopt an existing project

- Inventory current instructions, docs (including legacy `context/`), platform layout, and existing verification. Map each document to its owner in the framework. Reuse authoritative files by reference where possible and add missing framework files where they fit. Keep references or explicit authority guidance for retained legacy records so blank placeholders cannot shadow them.
- Preserve history, user edits, native source layouts, and established conventions. For collisions or moves, propose a reconciliation and obtain authorization before overwriting, deleting, or irreversibly migrating content. Keep established applications in place and record their actual paths and statuses.

## Verify and report

Check the resulting structure and local document links. Confirm placeholder directories were left inactive and existing work was preserved. Separate runnable configured checks from planned checks in architecture, run applicable available checks, and report any gaps, unresolved decisions, or deferred migration.
