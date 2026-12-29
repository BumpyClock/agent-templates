# Autonomous delivery skill

Use this skill by request for substantial work that needs a verified result within a shared scope and budget.
One agent can own a tightly coupled change. Independent work can proceed in parallel when it reduces delay or improves the evidence without creating more rework.

## Installation

Use the [repository linker](../../../README.md) to install this adaptation, including its invocation settings.
Installing the skill does not grant access, start workers, or require a particular model or orchestration tool.

## Use

Example prompt:

> Use autonomous-delivery for this cross-repository feature. Verify that the
> new client works with both server versions. Local edits and tests are
> authorized. Ask before publishing or deploying.

Another example:

> Use autonomous-delivery to investigate these competing explanations.
> Identify the evidence that distinguishes them and any remaining uncertainty.
> Return a supported recommendation, not an implementation.

Provide the desired outcome, important constraints, permitted external actions,
and any model or resource preferences. An outer coordinator can delegate to
local orchestrators, but all descendants remain within the shared scope and
budget. Broad autonomy is not permission for unrelated or irreversible work.

## Recurring work and recovery

For authorized recurring work, a checkpoint should let a new session identify what changed,
what is already in progress, and which actions are safe to resume without duplicating work.

Example authorization:

> For the next four hours, use session automation to check this workstream every
> ten minutes. Triage new evidence, unblock existing owners and continue authorized
> local fixes and tests. Do not publish or deploy. Preserve the latest checkpoint
> after each cycle; no new work after the cutoff. Report material blockers rather
> than repeating unchanged status.

For an explicitly ongoing objective, a successful cycle is not a reason to stop
the schedule. For finite work, clear it when done or expired. Cadence, scope,
permissions, resource limits, overlap handling and stop conditions must be explicit;
installation or a request to explain this pattern does not start an automation.

## Format and sharing

Uses the open [Agent Skills specification](https://agentskills.io/specification).
GitHub documents personal and project skill paths in
[About agent skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills).

Adapted from [Evan Boyle's autonomous-delivery skill](https://gist.github.com/EvanBoyle/8c1a97f682d92dab8c09d0e1ea73f4a0), version 2.1.0. [MIT license](LICENSE).
