---
name: improve-codebase-architecture
description: Identify module boundaries that could hide more complexity, illustrate the options in an HTML report, and explore a selected design.
disable-model-invocation: true
---

# Improve codebase architecture

Show where a simpler interface would make changes more local, code easier to navigate, or behavior easier to test.
Focus on the area the user named. Without a named area, recurring changes in repository history can identify promising candidates.

## What makes a candidate useful

Use [module design](../../pstack/principles/references/module-design.md) to judge what callers must know.
Look for concepts scattered across modules, interfaces as complex as their implementations, or tests that miss how pieces interact.
For a suspected pass-through, distinguish complexity that would disappear from decisions that would fall back on callers.

Ground each proposal in actual code, the project's vocabulary, and relevant architectural decisions.
If a proposal conflicts with an ADR, explain what evidence justifies reopening that decision.
Omit speculative alternatives that do not address observed friction.

## Visual report

Deliver one HTML file outside the repository in the OS temporary directory, named `architecture-review-<timestamp>.html`.
Give the user its absolute path and open it when supported and authorized.
See [HTML report guidance](HTML-REPORT.md) for the scaffold and diagram examples.

Each candidate should make the tradeoff visible:

- Name the affected files or modules and the problem they cause for callers or maintainers.
- Compare the current and proposed boundaries side by side. Show what moves, what callers no longer need to know, and how tests change.
- Rate the evidence `Strong`, `Worth exploring`, or `Speculative`. Explain important risks and ADR conflicts.

Recommend the strongest candidate and explain why. If none qualifies, say what the evidence ruled out.

## Selected design

The report supports a choice, not an implementation. If the user wants to explore a design, use their selection or ask which candidate matters.
Resolve open constraints, dependencies, ownership, and test implications with the user.
[Compare interfaces](../../pstack/principles/references/module-design.md#comparing-interfaces) at representative call sites when alternatives remain.

Keep terminology and decision proposals in the discussion unless documentation edits are authorized.
Use [domain modeling](../domain-modeling/SKILL.md) for glossary changes or a durable decision that future reviewers would otherwise revisit.
