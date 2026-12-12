---
name: improve-harness
description: Turn an escaped bug, recurring mistake, user correction, or meaningful failure into the smallest durable safeguard.
---

# Improve the engineering harness

Capture the original evidence, expected behavior, and why the existing checks missed it. Use a safe reproduction or the best available evidence. State what remains uncertain.

Choose the smallest effective safeguard, starting with the closest enforceable layer:

1. Safer implementation or type-level constraints.
2. Regression, property, or architecture tests.
3. Static analysis, lint rules, or CI guardrails.
4. A reusable script or skill when the workflow itself needs support.
5. A concise lesson when written guidance is useful.

Reuse existing checks and match the scope of the demonstrated failure. Preserve protected specifications, assertions, and verification and obtain approval for protected or shared configuration changes. Keep project assumptions local and avoid duplicate rules or restrictions unrelated to the failure.

Show that the safeguard can catch or prevent the original failure. For a regression test, demonstrate a failure for the right reason before the fix and a pass afterward when practical. Run the applicable canonical verification and report the evidence and any gaps. Record a durable lesson only when it adds value beyond the safeguard.
