# Behavioral probe

Use a throwaway script or minimal runnable example to resolve a concrete behavior, API, or timing question.

## Evidence

A useful probe produces an observation that distinguishes plausible answers. It cannot settle a product preference.
Report the actual result, command, artifact path, relevant versions, inputs, and differences from the target environment.
If the result fits competing explanations, call it inconclusive.

Use assertions when they detect the behavior at issue.
For timing comparisons, preserve equivalent workloads and account for startup effects, caching, and run-to-run variation. Repeat trials when variation affects the conclusion.
For an API question, exercise the relevant implementation rather than a mock that assumes the answer.

## Limits

Keep synthetic examples representative of the property under study.
A fast toy workload does not establish a production performance bound.
A standalone script cannot settle a framework lifecycle question unless it reproduces the relevant lifecycle.

Use memory or explicitly disposable local data by default.
Obtain authorization before external writes, paid calls, production access, or changes to shared state.
Preserve secrets and unrelated data outside the output.
