---
name: deslop
description: Remove unnecessary changes and style inconsistencies introduced by the branch without changing behavior.
disable-model-invocation: true
---

# Clean up the branch diff

Leave the branch diff against main consistent with nearby code. Judge the added complexity by its effect, not by presumed authorship.

## Focus Areas

- Extra comments that are unnecessary or inconsistent with local style
- Defensive checks, broad `try`/`catch`, or fallback paths added only to avoid understanding a trusted path
- Casts to `any` used only to bypass type issues
- Deeply nested code that should be simplified with guard clauses and early returns
- Single-use abstractions, wrappers, options, or config that the task did not need
- Naming, error handling, tests, or file structure that diverges from nearby code
- Queries with mutation, or commands not explicit about meaningful returns (CQS)
- Other patterns inconsistent with the file and surrounding codebase

## Output

Summarize what became simpler and what evidence supports unchanged behavior.

## Guardrails

- Preserve behavior. Treat bug fixes as separate work unless authorized.
- Prefer minimal, focused edits over broad rewrites.
- Verify the affected behavior with relevant checks.
