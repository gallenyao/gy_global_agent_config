# [Project name]

## Project Context

Start with the [project snapshot](docs/progress.md) and the relevant [task record](docs/tasks/). Read the applicable parts of [product](docs/product.md), [architecture](docs/architecture.md), [specifications](docs/spec/), and [lessons](docs/lessons.md) for the work in scope. Follow links to specific sections or records as needed.

## Documentation

- Product owns intent, users, requirements, and scope. Specifications own agreed behavior. Architecture owns technical design, boundaries, and verification strategy.
- Task records own individual delivery outcomes, execution, and evidence. Progress is the current project snapshot. Lessons capture durable preventive rules and their enforcement.
- Use the [spec template](docs/spec/_template.md) and [task template](docs/tasks/_template.md). Complete required fields at the applicable lifecycle stage, conditional fields when their trigger applies, and optional fields when useful. Link to the authoritative section or record and keep facts in their owning document.

## Platform Scope

Check [Platform Status](docs/architecture.md#platform-status) and work only on authorized platforms. Obtain authorization before initializing an inactive platform. Follow the platform's instructions and internal architecture when available. Preserve root behavioral contracts and follow the platform's native source, build, test, and lint conventions.

## Execution and Engineering Guardrails

- For substantial work, define the outcome, scope, non-goals, behavioral requirements, acceptance criteria, and verification evidence in the task contract. Keep the implementation plan adaptive and agent-owned.
- Implement, verify, diagnose, and repair autonomously within the authorized scope. Preserve agreed specifications, invariants, and protected constraints. Obtain authorization before changing them. Never weaken tests, assertions, lint rules, or CI checks to get a pass.
- Before editing, inspect the Git branch, working tree, and existing changes. Preserve other work and obtain explicit authorization before overwriting, reverting, or discarding unrelated changes. Isolate concurrent writers in separate checkouts or worktrees on distinct branches, keep task records independent, and verify integrated behavior.
- Recover from routine difficulties when a reasonable path exists. Escalate material decisions, conflicting requirements, missing permissions, exhausted budgets, or repeated attempts without meaningful progress.

## Verification

Use the project's canonical entry point and required project-specific checks listed under [Configured Verification](docs/architecture.md#configured-verification). Run the checks applicable to the task and authorized active platforms. [Planned Verification](docs/architecture.md#planned-verification) describes future coverage. If no entry point is configured, use available targeted checks and report the gap.

Record the checks run and their results against each acceptance criterion in the task record. Review the diff for scope and explicitly report skipped, unavailable, or inconclusive checks.

## Delivery Policy

- Use the project's stable branch, `main` by default, as the base for focused branches. Follow the project's branch naming convention, or use a short, task-specific branch name when none is defined. Commit directly to the stable branch only for an explicitly authorized hotfix.
- Perform commits, pushes, PRs, and merges within the authorized delivery scope. Pass the applicable project checks before delivery and honor branch protections, CI, and required reviews before merging. Record the completed handoff in the task before marking it DONE.

## Project-specific Constraints

<!-- Conditional. List concrete rules that always apply in this repository, such as protected paths or compatibility requirements. Link their authoritative sources. Omit this section if none apply. -->
