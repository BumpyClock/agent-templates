---
name: programming
description: "Implement, debug, refactor, or review code with scoped changes and evidence."
---

# Programming

Keep review-only requests read-only. For diagnosis, gather evidence within scope and stop at findings unless a fix is requested. For implementation, carry the requested behavior through integration and verification.

Scale exploration and verification to uncertainty and the consequences of being wrong.

## Establish the contract

- Identify affected consumers, required behavior, compatibility constraints, and what would demonstrate success. Inspect the relevant owners, callers, and checks.
- For defects, reproduce or characterize the failure. Choose an observation that distinguishes plausible causes. Separate confirmed causes from hypotheses.

## Design and implementation

- Make the smallest complete change that leaves the design coherent. Follow project conventions. Avoid unrelated cleanup and speculative features. Fix defects at the responsible layer.
- Give each business rule one owner. Share code when consumers represent the same concept and should change together, not merely when their code looks similar.
- Use types, constraints, or executable checks to prevent invalid states. Validate untrusted input at its boundary. Trust established guarantees, but enforce authorization and mutable invariants where they can change.
- Address credible failures in proportion to likelihood and impact. For stateful or asynchronous work, consider ordering, partial failure, retries, cancellation, cleanup, and resource limits. Make failures observable. Recover only when the result remains valid.
- Before refactoring, capture existing behavior where it is uncertain. Migrate controlled callers in behavior-preserving steps. Preserve external and stored-data contracts unless their migration is authorized. Give compatibility bridges a removal condition.

## Code clarity and comments

Judge abstractions by the complexity they hide and the invariants they enforce. Prefer clear names and structure. Comment non-obvious constraints, intent, and tradeoffs. Preserve useful contract documentation, safety notes, licenses, and directives.

## Testing & validation

- Choose the smallest reliable checks covering the changed contract and material risks. Verify the actual result, not a proxy such as a timestamp or an agent's report. Respect required project checks.
- Test observable behavior with expectations independent of the implementation. Add durable tests for meaningful regression risks or coverage gaps.
- Use integration or end-to-end checks when correctness spans boundaries. Broaden verification when changes, failures, or unresolved risks warrant it.
- For performance changes, compare equivalent workloads against a representative baseline. Preserve correctness and limit claims to what you measured.
- Remove your temporary probes. Update documentation when the change makes it inaccurate.

## Conditional references

Open a reference only when its specific guidance is needed.

| Need | Reference |
| --- | --- |
| Repeated failures or uncertainty about state ownership, retries, testing, measurement, or delegation | [Principles](../pstack/principles/SKILL.md) |
| Module ownership or interface design | [Module design](../pstack/principles/references/module-design.md) |
| Behavior-preserving refactor or structural migration | [Refactoring](references/refactoring/clean-refactoring.md) |
| Error handling, fallback, or retry review | [Silent failures](references/error-handling/silent-failures.md) |
| Fixing a measured performance problem | [Performance](references/performance/perf-issue.md) |
| Diagnosing a live process | [Runtime forensics](references/performance/runtime-forensics.md) |
| Analyzing a supplied profile, trace, or dump | [Trace forensics](references/performance/trace-forensics.md) |
| Language or framework guidance | [Apple](references/apple/guide.md), [WinUI](references/winui/guide.md), [GPUI](references/gpui/guide.md), or [TypeScript contracts](references/languages/typescript-patterns.md) |
| Apple builds, concurrency, performance, simulators, or distribution | [iOS and macOS Development](../ios-macos-development/SKILL.md) |
| Persistent telemetry changes | [Telemetry](../engineering/telemetry/SKILL.md) |
