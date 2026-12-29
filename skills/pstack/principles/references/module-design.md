# Module design

A deep module hides substantial behavior behind an interface that is easier to understand than its implementation. The interface includes everything callers must know, including ordering, invariants, failure modes, configuration, and performance constraints.

## The deletion test

Imagine removing the module while preserving its behavior. If complexity disappears, the module may be unnecessary. If callers must reconstruct decisions, coordinate steps, or enforce invariants, the module earns its place.

For example, a single `save` method still exposes transaction management if every caller must open, commit, and roll back a transaction. Move that responsibility inside when saving is the whole transaction. Keep it with the caller when several operations must succeed together.

## Where dependencies belong

A seam is a place where behavior can vary without changing callers. Introduce one when it isolates a changing dependency, separates ownership, or enables necessary substitution. Adapter count alone does not justify or rule out a seam.

Keep test-only substitutions internal unless callers also need control over configuration, lifetime, or implementation. A fake can exercise failure handling but cannot establish compatibility with a real service.

## Comparing interfaces

When materially different designs remain plausible, sketch each at a representative call site. Compare what callers must know, where a likely change would require edits, and which contracts tests can exercise directly. Prefer the design that simplifies common use without hiding obligations callers must fulfill.
