# Diagnosis

## When fixes keep failing

Identify the assumption the failed fixes share. Choose an observation that would differ if it were false. Compare which cases fail, not just how often.

For example, two longer timeouts fail to prevent lost jobs. Check whether the worker ever received the missing jobs. If it did not, investigate dispatch before changing the timeout again.

## Where to fix the fault

Trace the failing input or state back to the first broken contract.

- If the state is valid, fix the consumer that mishandled it. An empty search result may need an empty view.
- If the state is invalid, find where it was produced or accepted. Treating a failed search as an empty result hides the failure.

For restart-only failures, inspect persisted configuration, caches, locks, and serialized state before clearing anything. Compare a failing run with a working one. If the evidence cannot distinguish the causes, report what remains uncertain.
