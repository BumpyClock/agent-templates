---
name: data-structure-audit
description: Use when the user requests a complete, read-only codebase audit of data structures, state models, algorithms, control flow, or ownership.
---

# Data structure audit

Deliver one report outside the repository showing where a simpler representation would prevent mistakes or reduce work.
Use read-only inspection. Do not run tests, edit repository files, implement recommendations, commit, or push.

## Coverage

Account for every identifiable subsystem, including shared infrastructure, platform bridges, generated contracts, tests, and tooling where material.
Give each a stable name or ID, an ownership boundary, and the key implementation files, public interfaces, callers, and tests that support the assessment.
Assign cross-cutting findings to one owner and identify the affected consumers.

Each assessed subsystem has a recommendation or an explicit reason to skip it.
An inaccessible or unexamined area is a coverage gap, not a skip. Do not claim a complete audit while gaps remain.

## What merits a recommendation

Show the concrete cost of the current representation and why the alternative removes it. Examples include:

- Related flags or nullable fields admit impossible states that a discriminated union could exclude.
- Multiple consumers reconstruct the same domain model or enforce the same rule independently.
- A mapping, reducer, or command model would remove repeated branches rather than move them.
- Repeated scans dominate a real access pattern that an index could serve more efficiently.
- Competing owners or lifecycle transitions permit stale updates.

Prefer clear local code over speculative abstractions. Fewer lines or a more uniform style alone do not justify a change.

## Evidence and priorities

For each finding, cite current files and lines. Explain the affected behavior, proposed representation, smallest credible scope, migration risks, and confidence.
Distinguish existing coverage from checks an implementer would need to add or run.

Base the report on current source evidence, including any evidence supplied by reviewers.
Resolve duplicates and conflicting interpretations. Use independent review where it would change confidence in coverage or a consequential finding.
State what was independently validated and what remains uncertain.

Rank recommendations by impact, confidence, effort, affected consumers, and prerequisites. Identify the best first changes and why.
Report coverage and repository status, distinguishing pre-existing changes from anything attributable to the audit.
