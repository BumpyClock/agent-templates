# Silent Failures

Use when reviewing error handling, fallback behavior, retries, optional/null handling, logging, or user-facing failure states.

## What a caller can rely on

Required work either succeeds or produces an observable failure. Users get actionable feedback and maintainers have enough context to diagnose it.
Recovery is valid only when the fallback satisfies the contract. Unexpected failures must still surface.
A mock or fake implementation belongs in tests, prototypes, previews, or an explicit offline mode, not a production success path.

Empty catches, log-and-continue handlers, defaults, and optional chaining matter when they hide a failure or skip required work.
For retries, distinguish a recovered attempt from a final failure the caller never sees.

## Output

For each issue: location, severity, the hidden error it can mask, user impact, and recommended fix. Scale detail (example fixes, repro steps) to severity.
