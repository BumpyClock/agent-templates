# Clean refactoring

Refactor when requested or when the requested change needs one clear owner for a concept.
Leave unrelated duplication alone. Treat bug fixes and new behavior as separate scope.

## Behavior and ownership

The simpler design should preserve outputs, errors, side effects, and required compatibility.
Capture uncertain behavior before structural edits. Verify it through affected consumers, including configuration and string-based references.
Migrate callers in units that preserve behavior. Account for stale references and any retained compatibility bridge.

## Design tradeoffs

- Size the refactor by the expected simplification, behavior risk, and reviewability.
- Reuse an existing owner when its semantics match. Similar syntax alone does not justify a shared abstraction.
- Do not preserve dev-only compatibility by default. Unshipped scaffolding should move to the clean contract immediately.
- Preserve required public API, CLI, configuration, and stored-data compatibility unless the authorized migration replaces that contract.
- Reuse owned values in consumers and consistency checks. Preserve independent expectations for computational and external contracts in tests.
- When divergence was the bug class, make ownership visible in tests, debug output, logs, or stats.
- Use real or asymmetric fixtures/assets for orientation, geometry, layout, ordering, and framing bugs. Symmetric placeholders can hide flipped coordinate frames or swapped axes.
- Assess existing coverage before a refactor. Add tests only for material gaps and when justified.
- For a large reshape, compare old and new outputs on representative inputs when existing checks leave equivalence uncertain.
- Update docs/specs with the new invariant and owner, not a mechanical file list.

## Smells

- Same business rule in two modules.
- Config read in many places with local defaults.
- Adapter that only renames fields between internal shapes.
- Test oracle computes the expected value by duplicating production logic.
- Compatibility wrapper with no removal trigger.
- "Temporary" branch older than the feature it supported.
- An abstraction hides no useful decision or invariant, regardless of caller count.

## Verification

- Relevant existing or revised checks cover paths that used to diverge.
- Old and new surfaces report or exercise the same source of truth.
- Stale owner/adapter path is deleted, or remaining bridge has explicit removal condition.
- Diff does not include unrelated cleanup.
