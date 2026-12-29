# Diagnose a live process

Explain a live process's CPU use, memory growth, delay, or intermittent behavior to the extent the evidence allows.
For a supplied capture without live access, use [trace forensics](trace-forensics.md).

## Evidence for the diagnosis

Tie the symptom to the right process and time interval. Identify the executable, build, revision, configuration, and workload where known.
Use existing metrics, targeted logs, or a native profiler when they can answer the question.
The symptom determines whether CPU samples, scheduler events, heap evidence, or request traces are useful.

Make the observation reproducible. Record the tool version, clock, capture interval, sampling settings, and workload state.
Account for dropped events, pauses, and measurement overhead.
Use [trace forensics](trace-forensics.md) when capture semantics affect attribution.

Cite the events or stacks that explain the symptom, the matching source, and any retained artifacts.
Distinguish confirmed causes from alternatives. State what missing symbols, source maps, or capture gaps prevent you from concluding.

## Protect the live environment

A process you started or the user named is in scope. Ask before attaching to a production or shared process.
Bound capture duration, resource use, and service impact before collecting data.

Prefer existing observations or a controlled reproduction over changing the live process.
Code injection, hot patches, and user-visible mutations require explicit authorization, including for diagnosis.
Before intervening, state the prediction, affected scope, recovery procedure, and stop condition.
Report what changed. Restore the prior state when safe unless the owner authorizes persistence.

Profilers and heap snapshots can pause a process or change resource use.
Use the least intrusive capture that can answer the question.
For a production or shared process, stop when overhead exceeds the service-impact limit the owner set.
When a safe intervention is unavailable, report uncertainty rather than infer a confirmed cause.

Restrict capture scope to the authorized process, interval, and data.
Avoid secrets and unrelated private content in logs, captures, commands, and reports.
Keep captures local and follow the applicable retention policy. Preserve user-supplied originals.
Keep the evidence needed to reproduce the diagnosis within those limits.
Remove only temporary files you created when they are no longer needed and cleanup is authorized.
Share only the redacted evidence necessary for the diagnosis.

## Separate observations from causes

A hot stack identifies captured activity, not necessarily the cause of user delay.
A retained object identifies reachability, not necessarily a leak.
An intervention supports causality only to the extent that its controls exclude competing explanations.
State those controls and their limits.

Stop at the report unless a correction is authorized.
