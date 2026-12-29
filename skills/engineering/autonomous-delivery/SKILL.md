---
name: autonomous-delivery
description: "Deliver verified outcomes across substantial implementation, research, or migration work. Coordinate independent workstreams when they improve quality or throughput."
compatibility: "Uses session orchestration and isolated workspaces when available. Without them, apply the same reasoning in one agent. Tools, models, access, and external actions remain subject to the host's capabilities and the user's authorization."
license: MIT
metadata:
  version: "2.1.0"
disable-model-invocation: true
---

# Autonomous delivery

Deliver the requested result within the user's authority, constraints, and budget. Judge progress by verified work, including integration and recovery, not by how many sessions are active.
Use the simplest organization that can meet the quality and timing requirements.

## Ownership

One owner is accountable for the user's outcome, shared contracts, integration, and acceptance.
Keep tightly coupled investigations with one owner. Separate work when independent decisions, expertise, or substantial context justify the handoffs.
A local coordinator is useful only when it can resolve decisions that would otherwise delay the wider effort.

Each assignment needs enough context to succeed independently: the result, scope, dependencies, decision authority, constraints, and evidence of completion.
For example:

> Own the client side of this protocol change. Preserve existing callers.
> The server owner controls the wire contract. Agree on it before depending on a change.
> Return the implementation, compatibility evidence, and any unresolved interface decisions.
> Local edits and tests are in scope. Publishing is not.

Delegation cannot expand permissions. Share limits on time, cost, concurrency, and further delegation across the whole effort.
Do not allocate the full shared budget to each owner. Report material resource use.
Respect user and host choices of tools, models, context, and reasoning settings.
Use economical execution for well-defined work and reserve deeper review for consequential uncertainty or conflicting evidence.

## Shared work and integration

Make ownership explicit for files, APIs, fixtures, environments, and limited resources.
Isolate independent edits where needed. Coordinate access when writers genuinely need the same state.
Settle shared interfaces before work depends on them. Other authorized work can proceed while an unrelated decision waits.

Use existing owners and completion events when available. Silence, activity, and idle status are weak evidence of progress.
Before replacing an owner, check the actual result and outstanding effects. Transfer responsibility explicitly and preserve completed work.
Avoid duplicate investigation and repeated polling. Use durable sessions for continuing ownership and bounded consultations for focused questions.

Review evidence in proportion to risk. Check the actual integrated result, not just each contribution in isolation.
Bind validation to the source revision and artifact it covers. Separate local checks, simulations, integration evidence, and live behavior.
Do not weaken checks or rerun until a failure disappears.

## When to change the approach

Reconsider the organization when evidence shows delays, repeated failures, lost context, or integration rework.
Use outcomes such as time to a usable result, defects, repeated questions, and rework to judge whether a change helped.
Compare similar work and account for uncertainty. A faster result with more defects does not establish a gain.

Examples:

- A small bug may need only a direct fix and regression evidence. A disputed concurrency assumption may justify a focused second opinion.
- When repositories disagree about a protocol, shared examples and compatibility checks can resolve more than additional parallel edits.
- In a migration, repeated exceptions may expose a gap in the transformation rule. Preserve compatibility and recovery while correcting it.
- For competing explanations, seek evidence that distinguishes them. Preserve source provenance and contradictory observations.

Adapt boundaries, tools, or concurrency only as needed. Keep useful context and accepted work.
Explain consequential tradeoffs in quality, cost, and timing rather than silently reducing scope.

## Authority and recovery

Planning does not authorize publication, merging, deployment, destructive changes, spending, or scheduling.
Protect private code, credentials, logs, and conversations. Never obtain credentials from another session or browser profile.
Preserve user checkouts, saved artifacts, and ongoing sessions.

A timed-out write has an unknown outcome. Reconcile receipts and live state before retrying.
Reuse operation identity where supported. A key alone does not guarantee exactly-once effects.
For state migrations, preserve a compatible recovery path rather than assuming rollback is safe.

For work that may resume, keep a compact checkpoint in an existing tracker or authorized location.
Include the objective, owners, dependencies, decisions, evidence, unresolved risks, next actions, and any ongoing experiment.
Reconcile it with current instructions, ownership, artifacts, and external state on resume. A checkpoint describes the past, not new authority.

## Recurring work

Only an explicitly authorized recurring objective warrants a schedule. A completed cycle does not end an ongoing mandate.
Use native scheduling where available. A same-session wakeup can retain coordination context.
A fresh session needs a durable checkpoint and an overlap rule. Disclose when the host cannot sustain the requested schedule.

The recurring contract identifies scope, permissions, cadence, owner, budget, evidence source, last processed position, and stop condition.
Keep secrets out of scheduled prompts. A useful wakeup can be as short as:

> Continue [objective] within [limits]. Reconcile [checkpoint] with current ownership and live state.
> Process new evidence since [watermark]. Preserve receipts and unresolved blockers.
> Stop at [completion, expiry, or cancellation].

Each cycle should cover new or materially changed evidence without duplicating active work or replaying uncertain effects.
Use a single writer, leases, or idempotency safeguards where needed. Update the checkpoint with verified results and the next due time.
When nothing changed, avoid repetitive updates and use backoff within the authorized cadence.

For example, triage can track issue updates rather than reread a backlog. Performance reviews need the observation window, source version, and sampling limits.
Failure-only logs cannot establish a failure rate. Reading diagnostics does not authorize replaying failed mutations.

At completion, expiry, or cancellation, stop admitting new work, remove the applicable schedule, and reconcile in-flight effects.
Extending a deadline, changing scope, or adding schedules requires authority.

## Completion

Preserve the verified result and stop unneeded helpers you own without disrupting user work.
Report what changed, the evidence, material decisions, and any blocked or unverified portion.
State what would unblock it. Include coordination details only when they explain a decision, risk, or changed forecast.
