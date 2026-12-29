---
name: to-tickets
description: Turn a plan, spec, or conversation into dependency-linked tracer-bullet tickets for drafting or authorized publication.
disable-model-invocation: true
---

# To Tickets

Break a plan, spec, or conversation into a set of **tickets**: tracer-bullet vertical slices, each declaring the tickets that **block** it.

When fetching tracker context or preparing publication, read [Tracker integration](../triage/TRACKER.md) for destination, role mapping, and authorization rules. Missing tracker setup does not block a draft breakdown.

## Independently verifiable tickets

Use settled requirements from the conversation, supplied sources, and relevant comments. Respect project vocabulary and ADRs.
Inspect code where it could change the scope, contract, or dependencies.

Each ticket should fit one focused session and deliver behavior a reviewer can demonstrate or verify across the layers involved.
Name the acceptance checks and only the prerequisites that actually block the work. A ticket without blockers can start immediately.

For a wide mechanical refactor that cannot land in independent slices, express the compatibility dependencies.
For example, introduce a replacement alongside the old form, migrate callers in reviewable groups, and remove the old form only when all callers have migrated.
If the groups cannot pass CI independently, identify the shared integration branch and the final verification ticket they all block.

## Approval and publication

Show each ticket's title, result, and blockers. Call out material choices about scope or dependencies.
A draft-only request ends with the proposed tickets and open decisions.
Obtain approval before publishing a new or materially changed breakdown. Reuse approval for an unchanged breakdown.

When publication to the selected tracker is requested or approved, publish the approved tickets using its configured operations:

- **Local files** → write one file per ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01` in dependency order (blockers first). Each file's "Blocked by" lists the numbers/titles it depends on. Use the per-ticket file template below: one ticket per file, never a single combined file.
- **A real issue tracker (GitHub, Linear, …)** → publish one issue per ticket in dependency order (blockers first) so each ticket's blocking edges can reference real identifiers. Use native blocking relationships where available; otherwise set each ticket's "Blocked by" to the blocking issues. A parent/sub-issue relationship is not a substitute for blocking. When the source is an existing issue and native sub-issues are supported, attach the published tickets to that source using the configured tracker operation. Apply the configured `ready-for-agent` role to fully specified tickets.

Hand off the **frontier**, the tickets whose blockers are all done. For a purely linear chain that means top to bottom. Return the published identifiers and any unfinished publication steps. Publishing tickets does not authorize implementing them.

Do not close or rewrite the parent issue. Adding the requested sub-issue relationships is part of publishing its approved breakdown.

<local-ticket-template>

# <NN>: <Ticket title>

**What to build:** the end-to-end behaviour this ticket makes work, from the user's perspective, not a layer-by-layer implementation list.

**Blocked by:** the numbers/titles of the tickets that gate this one, or "None (can start immediately)".

**Status:** <configured ready-for-agent value>

- [ ] Acceptance criterion 1
- [ ] Acceptance criterion 2

</local-ticket-template>

<issue-template>

## Parent

A reference to the parent issue on the tracker (if the source was an existing issue, otherwise omit this section).

## What to build

The end-to-end behaviour this ticket makes work, from the user's perspective, not layer-by-layer implementation.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Blocked by

- A reference to each blocking ticket, or "None (can start immediately)". Omit this section when blockers are recorded as native edges.

</issue-template>

In either form, avoid specific file paths or code snippets: they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.
