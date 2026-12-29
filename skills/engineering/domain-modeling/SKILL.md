---
name: domain-modeling
description: Sharpen project domain terms or author glossary and ADR content. Use for terminology decisions, not merely reading existing definitions.
---

# Domain Modeling

Build and sharpen the project's domain model by challenging terms and testing them against concrete scenarios. This skill changes or proposes changes to the model, rather than merely reading `GLOSSARY.md` for vocabulary.

## Requested mode

In discussion or review, return proposed glossary wording and decisions without changing files. Agreement on a term is not by itself permission to edit the repository.

When glossary or ADR edits are authorized, persist resolved terms and qualifying decisions within that scope as they settle. Do not ask again for each entry. Finish with the requested proposals or edits, identifying any material decision still unresolved.

## File structure

Use the repository's existing glossary convention. Read a legacy `CONTEXT.md` or `CONTEXT-MAP.md` when it owns domain vocabulary; do not create a competing glossary or rename it without authorization. For new glossaries, use the names below.

Most repos have a single context:

```
/
├── GLOSSARY.md
├── docs/
│   └── adr/
│       ├── 0001-event-sourced-orders.md
│       └── 0002-postgres-for-write-model.md
└── src/
```

If a `GLOSSARY-MAP.md` exists at the root, the repo has multiple contexts. The map points to where each one lives:

```
/
├── GLOSSARY-MAP.md
├── docs/
│   └── adr/                          ← system-wide decisions
├── src/
│   ├── ordering/
│   │   ├── GLOSSARY.md
│   │   └── docs/adr/                 ← context-specific decisions
│   └── billing/
│       ├── GLOSSARY.md
│       └── docs/adr/
```

During authorized editing, create files lazily. Create `GLOSSARY.md` when the first term is resolved, and `docs/adr/` when the first ADR is needed.

## What a term must distinguish

A reader should be able to apply the term to a concrete case and distinguish it from neighboring concepts.
For example, if "account" could mean a Customer or a User, propose names that distinguish them.

Separate current behavior from intended behavior. If code cancels entire Orders but the discussion allows partial cancellation, clarify whether the rule is changing.
Use the glossary, code, and representative scenarios to resolve ambiguity. Ask when the distinction remains consequential.

Capture settled terms in the proposal or authorized edit using [the glossary format](./GLOSSARY-FORMAT.md).
Keep implementation details, feature specifications, and working notes out of the glossary.

### Offer ADRs sparingly

Only offer to create an ADR when all three are true:

1. **Hard to reverse**: the cost of changing your mind later is meaningful
2. **Surprising without context**: a future reader will wonder "why did they do it this way?"
3. **The result of a real trade-off**: there were genuine alternatives and you picked one for specific reasons

If any of the three is missing, skip the ADR. Use the format in [ADR-FORMAT.md](./ADR-FORMAT.md).
