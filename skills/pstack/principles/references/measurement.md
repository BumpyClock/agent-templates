# Measurement

Before comparing alternatives, define the smallest difference that would change the decision. Estimate normal variation with repeated runs of the same workload.

- **Check the work.** Count correct completions, errors, and skipped cases. Confirm the timed region includes the intended work. A faster response may be a rejection or a cache hit.
- **Compare like with like.** Hold inputs and settings constant except for the change under study. Alternate runs to expose warmup or drift. For model evaluations, compare the same tasks at the same effort and score outcomes, not instruction recitation.
- **Explain the effect.** Use traces or counters to identify the bottleneck. A change to a 10 ms step cannot by itself save 30 ms per request. Check the full path before claiming a user-visible gain.

Report the workload, run count, and spread with the result. If variation obscures the difference, report it as inconclusive. Separate an observed difference from an unverified explanation.
