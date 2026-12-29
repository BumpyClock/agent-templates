---
name: simplify
description: Simplify the current diff while preserving behavior and useful coverage.
disable-model-invocation: true
---

# Simplify

Reduce the effort needed to understand and maintain the change. Preserve required behavior, useful boundaries, and test coverage.
Prefer removing unnecessary work over making it faster or adding automation for it.

## What to cut

- **Overdefensive validations.** Remove checks already asserted upstream, or checks that can fail with an acceptable downstream error instead. Keep checks at trust boundaries and real invariants.
- **Over-generalized functions and one-time helpers.** Inline small single-use helpers and trim speculative parameters or branches. Keep a helper only when it isolates real complexity or avoids meaningful duplication.
- **Redundant or low-value tests.** Delete tests that duplicate coverage or do not guard meaningful behavior.

## Completion

Apply worthwhile simplifications while preserving intended behavior. If no simplification is worthwhile, leave the code unchanged and say so.
