---
name: define-spec
description: Turn confirmed product requirements into a verifiable behavioral specification when complexity or risk warrants one.
---

# Define a behavioral specification

Use the project's `docs/spec/_template.md` or an available canonical copy. Follow its section requirements and link the authoritative product requirements and existing contracts. If the template is unavailable, follow the repository's equivalent format or report the missing dependency.

Define what users and callers can observe. For simple features, capture purpose, scope, rules, and acceptance criteria. Add conditional sections when complexity or risk justifies them.

- For stateful workflows, name the states and triggering events. Define valid transitions, guards, invariants, and the outcome of invalid events.
- Where failure or interruption matters, define observable failure, retry, timeout, cancellation, and recovery behavior.
- Where operations overlap or repeat, specify concurrency, idempotency, ordering, and data-integrity guarantees. Document relevant data and interface contracts or link their authoritative definitions.
- Map acceptance criteria to observable outcomes under relevant success, failure, and boundary conditions. Use plain rules or a table when sufficient.

Surface unresolved material decisions and identify the affected rules and acceptance criteria. Preserve agreed behavioral contracts unless their changes are authorized. Keep architecture and implementation choices in their owning documents.
