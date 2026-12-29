# Resolve a performance issue

Use for an authorized correction to a measured performance problem.
For diagnosis without a fix, use [runtime forensics](runtime-forensics.md) or [trace forensics](trace-forensics.md).

## What counts as an improvement

Establish the baseline and define success before editing. Use a metric users care about and a representative workload.
For example, the target might be a latency limit or a reduction larger than measurement noise.

The change should address the dominant cost. Connect the relevant code to evidence from a profile, trace, or query plan.
Explain what distinguishes the likely cause from alternatives and what measurable effect the change should have.
Keep the fix within scope. Verify output, error behavior, and required side effects independently of timing.

## Comparable measurements

Make the baseline and changed result reproducible. Include the revisions, build configuration, command, and inputs.
Match relevant conditions such as hardware, concurrency, warmup, and cache state. Exclude unrelated changes.
When noise or drift matters, repeat matched trials or alternate baseline and changed runs.

Report both measurements, the absolute difference, and where to find the evidence.
For repeated trials, include run counts, central estimates, and dispersion.
State whether the result met the criterion, fell short, or was inconclusive.
Without a reliable baseline, explain the limitation instead of claiming a speedup.

## Options by measured cause

- Eliminate unnecessary work when source and contract evidence show that no required behavior depends on it.
  A profile locates cost but cannot establish that work is unnecessary.
- Divide the problem when cost grows with input size.
  Reduce each operation's input or separate independent work.
  Account for coordination overhead and shared resource limits before parallel execution.
- Cache when identical inputs cause repeated computation or requests.
  Define invalidation, freshness, and memory bounds before reuse.
- Add an index or indirection when repeated scans or expensive access dominate.
  Include construction, maintenance, and extra access costs in the comparison.
- Batch when many small operations each incur fixed overhead.
  Preserve ordering and failure semantics where the contract requires them.
  Bound batch delay so throughput gains do not conceal worse interactive latency.
- Hedge requests when a slow attempt dominates tail latency and spare capacity can absorb duplicate work.
  Require safe side effects and a bounded cancellation policy before duplicate execution.
  Measure added load as well as tail latency.
- Defer work when results are unused or unnecessary until later.
  Measure first-use latency so deferred cost remains visible.
- Schedule required work outside the interactive interval when that interval contains the measured delay.
  Measure user latency and total resource cost separately.

## Bound the conclusion

Use comparable units and the same metric definition for both revisions.
Compute ratios only when the denominator is positive and above measurement resolution.
State the ratio direction and denominator.
Reject ratios between unrelated metrics or unmatched workloads.
Do not present ratios of sample shares as runtime speedups.

Account for profiler overhead before a user-latency claim.
Treat a microbenchmark gain as evidence for that operation, not automatically for the end-to-end task.
Distinguish the observed delta from the evidence that supports a causal mechanism.
When conditions differ or the signal remains within noise, report the comparison as inconclusive.

If the observed effect contradicts the prediction, reassess the cause before another edit.
The requested target bounds the work. Broader optimization, commits, and pull requests need separate authorization.
