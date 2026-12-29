# Logic prototype

Give a domain expert a self-contained HTML file that answers a question about business rules, state transitions, or data shape.
It should open directly without a server, build step, or dependency installation.

## What the reviewer can learn

Make the question visible in the demo. Use the project's domain language for actions and state, not implementation names or raw JSON.
The reviewer can try actions in different orders, see what changed, and tell when an action is invalid and why.

Offer repeatable scenarios for cases that distinguish plausible models. For example, show a successful transition, an unusual ordering, or an action that should be rejected.
Start each scenario from a known state. Guided actions and free exploration should exercise the same logic.
Keep the controls and relevant state easy to compare as the scenario progresses.

## Model boundary

Keep the model independent of the DOM so the behavior is easy to inspect.
Choose a representation that exposes what is under discussion:

- A reducer `(state, action) => state` for discrete events.
- A state machine when the question is which actions are legal.
- Pure functions for transformations with no ongoing state.
- A class or module for behavior that owns state over time.

Use in-memory data unless persistence is the subject and access is authorized.
Verify the cases the demo claims to show. Hand over the runnable file with the answer or the remaining decision.
The demo is not production code.
