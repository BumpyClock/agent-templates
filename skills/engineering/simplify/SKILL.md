---
name: simplify
description: Review the current diff and remove unnecessary complexity for net less code.
disable-model-invocation: true
---

# Simplify

Review the current diff from first principles and look for simplifications that result in net less code.

## Pass order

1. Challenge anything unnecessary, overly complicated, or built on weak assumptions.
2. Delete what is not needed before reshaping what remains.
3. Simplify the remaining code once dead weight is gone.

Prefer deleting over simplifying, simplifying over optimizing, and optimizing over automating.

## What to cut

- **Overdefensive validations.** Remove checks already asserted upstream, or checks that can fail with an acceptable downstream error instead. Keep checks at trust boundaries and real invariants.
- **Over-generalized functions and one-time helpers.** Inline small single-use helpers and trim speculative parameters or branches. Keep a helper only when it isolates real complexity or avoids meaningful duplication.
- **Redundant or low-value tests.** Delete tests that duplicate coverage or do not guard meaningful behavior.

## Completion

Apply worthwhile simplifications while preserving intended behavior. If no simplification is worthwhile, leave the code unchanged and say so.
