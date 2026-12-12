# Project templates

Copy the contents of [project/](project/) into a new repository. Keep both `_template.md` files in that repository so local and cloud agents can create records from them. Fill in required content as it becomes relevant and follow the project's established conventions.

## Requirement levels

- **Required** means the content must exist or be populated at the applicable lifecycle stage.
- **Conditional** means the content is mandatory when its feature, platform, complexity, or risk applies.
- **Optional** means include it when it adds value.

Use these as guides. Remove irrelevant sections from working documents and leave reusable templates available.

## Document ownership

| Document | Owns |
| --- | --- |
| [Product](project/docs/product.md) | Vision, users, product requirements, and scope |
| [Specifications](project/docs/spec/_template.md) | Agreed behavior and its acceptance criteria |
| [Architecture](project/docs/architecture.md) | Technical design, boundaries, and verification strategy |
| [Tasks](project/docs/tasks/_template.md) | Individual delivery outcomes, execution, and evidence |
| [Progress](project/docs/progress.md) | The current project snapshot and links to active tasks |
| [Lessons](project/docs/lessons.md) | Durable preventive knowledge and its enforcement where applicable |

Keep each decision or requirement in the document that owns it. Link to its repository-relative path and section or identifier from other records. Agents maintain task records during execution and update progress when project state changes. Keep specs, architecture, and lessons accurate as agreed changes land. Obtain authorization before changing agreed product behavior, protected constraints, or acceptance criteria.

Create a feature spec when behavioral complexity or risk warrants one. Stateful, concurrent, financial, and data-integrity-sensitive workflows require the relevant rules, including states, transitions, or invariants where applicable.

## Platforms

Use a monorepo by default. Reserve `apps/android/`, `apps/ios/`, `apps/web/`, and `backend/`. Inactive platforms contain only `.gitkeep`. Defer native initialization, dependency installs, and CI for those platforms.

When activating a platform, establish its `AGENTS.md`, `CLAUDE.md`, `docs/architecture.md`, `scripts/verify`, and native project structure. Add a local `docs/spec/` only for genuinely platform-specific behavior. Reuse the architecture template and omit sections irrelevant to platform internals. Follow each ecosystem's native conventions for sources, builds, tests, and lint.

Root architecture owns shared boundaries, data ownership, platform relationships, and verification coordination. Active platforms own their internal technical design. Shared product requirements and behavior stay in root docs. Create root contracts, tests, configuration, and CI directories when they serve an actual purpose.

An active platform's `AGENTS.md` identifies the context to read (its internal architecture and relevant root specs), its authorized scope, platform-specific constraints, and configured verification commands, including where to run them. Link authoritative contracts and respect native conventions. Use a minimal `CLAUDE.md` import of the platform's `AGENTS.md`.

## Task lifecycle

Use DRAFT → READY → RUNNING → VERIFYING → VERIFIED → DONE. Move a blocked task to BLOCKED, record the obstacle and next action, and resume the appropriate state when resolved. Failed verification returns the task to RUNNING for repair. VERIFIED requires evidence against the agreed criteria. DONE requires authorized delivery to be complete. The [task template](project/docs/tasks/_template.md#lifecycle) defines the evidence expected at each stage.
