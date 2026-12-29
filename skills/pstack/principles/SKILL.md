---
name: principles
description: "Resolve engineering decisions about module interfaces, repeated failures, test quality, measurement validity, state ownership, retries, migrations, design tradeoffs, automation, or delegation."
---

# Principles

Use the row that changes your decision. Most tasks need none or one. Open a reference only if the row leaves a question unresolved.

| Trigger | Decision |
| --- | --- |
| Two fixes based on the same assumption fail the same check | Test the shared assumption before trying another fix. See [Diagnosis](references/diagnosis.md). |
| The cause of a defect is unclear | Find where the system first produced an invalid state or mishandled a valid one. See [Diagnosis](references/diagnosis.md). |
| A measurement will influence a decision | Define what result would change the decision. Check that the intended work ran and the effect exceeds the noise. See [Measurement](references/measurement.md). |
| A test might miss a defect or break on a harmless refactor | Check what a consumer can observe and derive expectations independently. See [Testing](references/testing.md). |
| A requirement adds repeated exceptions or flags that must stay in sync | Reconsider who owns the rule. Choose a representation that removes invalid states or duplicated decisions. |
| Choosing a module boundary, designing an interface, or evaluating an abstraction | Compare what callers must know with what the module hides. If you removed it, which decisions would fall back to callers? See [Module design](references/module-design.md). |
| A reader struggles to trace a value | Reduce the layers they must follow and the mutable state they must remember. |
| An operation can restart or run twice | Compare actual state with the goal. Apply only the missing changes, accounting for partial writes and stale resources. |
| Concurrent actors write to the same target | Separate independent writes. If one shared target is essential, enforce coordination with a single writer, lock, or atomic update. |
| A migration spans dependent changes | Verify at meaningful boundaries. Allow temporary breakage only within a planned, reversible step, not across a required compatibility boundary. |
| Repetition makes omissions likely or results hard to check | Use the smallest repeatable transformation or check that addresses the risk. |
| Parallel implementation could save time | Settle interfaces, ownership, and acceptance checks before splitting work. Keep one integration owner. Skip delegation if coordination outweighs the benefit. |
| A consequential design choice depends on how an interaction feels | Compare representative prototypes when existing evidence cannot settle the choice. |
