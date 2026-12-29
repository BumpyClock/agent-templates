# Engineering

## By request only

These skills set `disable-model-invocation: true` in `SKILL.md` and `policy.allow_implicit_invocation: false` in `agents/openai.yaml`.

- [Triage](./triage/SKILL.md) recommends issue or PR outcomes and applies authorized changes.
- [To spec](./to-spec/SKILL.md) turns settled decisions into a specification and publishes it when requested.
- [To tickets](./to-tickets/SKILL.md) defines verifiable work and its dependencies for drafting or approved publication.
- [Wayfinder](./wayfinder/SKILL.md) tracks decisions across sessions and distinguishes open questions from blocked work.
- [Test cleanup](./test-cleanup/SKILL.md) assesses test value and preserves useful coverage during authorized cleanup.
- [Changelog](./changelog/SKILL.md) describes user-visible changes or configures PR entry generation.
- [Split to PRs](./split-to-prs/SKILL.md) proposes reviewable PRs and waits for approval before moving work.
- [Deslop](./deslop/SKILL.md) removes unnecessary branch changes while preserving behavior.
- [Simplify](./simplify/SKILL.md) reduces complexity in the current diff while preserving behavior and useful coverage.
- [Code review](./code-review/SKILL.md) identifies actionable defects and regressions in the requested changes.
- [Change amplification](./change-amplification/SKILL.md) ranks ownership problems supported by PR history and current code.
- [Improve codebase architecture](./improve-codebase-architecture/SKILL.md) compares module boundaries in a visual report.
- [Autonomous delivery](./autonomous-delivery/SKILL.md) coordinates work toward a verified result within shared limits. Adapted from Evan Boyle, MIT, v2.1.0.

## By request or model selection

- [Prototype](./prototype/SKILL.md) answers a question with a state demo, comparable UI variants, or a behavioral probe.
- [Domain modeling](./domain-modeling/SKILL.md) clarifies terminology and proposes or records authorized glossary and ADR changes.
- [Data structure audit](./data-structure-audit/SKILL.md) identifies material simplifications across the codebase without changing it.
- [Telemetry](./telemetry/SKILL.md) defines what an application signal measures and verifies its privacy and delivery.
- [Wizard](./wizard/SKILL.md) guides a person through setup actions that require human input.

For module boundaries, dependencies, and alternative interfaces, see [module design](../pstack/principles/references/module-design.md).
