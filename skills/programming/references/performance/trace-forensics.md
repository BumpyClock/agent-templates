# Diagnose a supplied capture

Explain the reported symptom using the supplied CPU profile, event trace, thread dump, or heap snapshot.
The diagnosis should stand on the capture alone, without requiring live access.

## Evidence for the diagnosis

Preserve the original unchanged and keep derived files separate.
Identify the format, producer version, interval, workload, build, and revision where available.
Use a native profiler or format-aware parser to establish clock units, sample weights, event boundaries, and missing data before aggregation.
For transformed data, preserve source identifiers and check record counts and totals against the native interpretation.

Make each material observation traceable to the capture. Cite relevant timestamps, thread IDs, stack paths, object IDs, or queries.
Match symbols and source maps to the captured build. Explain how missing metadata or truncation limits the diagnosis.

For comparisons, identify the revision difference and any other changed conditions.
Check that workloads, environments, capture settings, durations, and metric definitions support the comparison.
Report what the evidence establishes, which explanation it favors, and what remains unresolved.

## Interpret the metric

- For CPU profiles, use sample weights or sample intervals according to the capture format.
  Raw sample counts do not always represent equal time.
  CPU time across threads is not wall-clock latency.
  Sampled stacks may omit off-CPU waits and short events.
- For call trees, distinguish self cost from inclusive cost.
  Avoid addition of inclusive costs across ancestors and descendants.
  A large inclusive cost does not establish expensive work inside that function itself.
- For event traces, distinguish elapsed intervals from actual CPU execution.
  Respect thread and clock domains before event alignment.
  Use duration-normalized rates only when workload and event semantics make those rates comparable.
- For heap captures, distinguish allocation volume from retained memory.
  Follow retainer paths to understand reachability.
  Account for shared references before addition of retained sizes.
  One snapshot can show retention but cannot establish growth over time.
  For a growth claim, require comparable measurements across time.
  Record workload differences and garbage-collection state for every capture.
- For thread dumps, report the captured stack and wait state.
  One stack observation cannot establish how long a thread remained there.

## Bound attribution and access

Missing symbols limit source attribution but do not erase supported timing, thread-state, or memory observations.
Report opaque frames as opaque frames.
Keep source claims conditional when the build or source revision is unknown.

A matched before-and-after difference establishes an association, not causality by itself.
Use source evidence and available controls to assess the proposed mechanism.
When alternatives remain, name the evidence that could distinguish them.

Keep capture access within the supplied task and authorized storage.
Exclude secrets and unrelated private content from derived reports.
Retain derived data only as long as the task and applicable policy require.
Do not obtain unrelated captures or assume permission to instrument a live process.

Stop at the report unless live evidence collection or a fix is authorized.
