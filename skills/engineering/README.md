# Engineering

Skills I use daily for code work.

## User-invoked

Reachable only when you type them (Claude Code: `disable-model-invocation: true`; Codex: `policy.allow_implicit_invocation: false` in `agents/openai.yaml`).

- **[ask-matt](./ask-matt/SKILL.md)** — Ask which skill or flow fits your situation. A router over the user-invoked skills in this repo.
- **[triage](./triage/SKILL.md)** — Move issues through a state machine of triage roles.
- **[setup-matt-pocock-skills](./setup-matt-pocock-skills/SKILL.md)** — Configure this repo for the engineering skills (issue tracker, triage labels, domain doc layout). Run once per repo.
- **[to-spec](./to-spec/SKILL.md)** — Turn the current conversation into a spec and publish it to the issue tracker.
- **[to-tickets](./to-tickets/SKILL.md)** — Break any plan, spec, or conversation into a set of tracer-bullet tickets, each declaring its blocking edges — text in a local file, or native blocking links on a real tracker.
- **[wayfinder](./wayfinder/SKILL.md)** — Plan a huge chunk of work — more than one agent session can hold — as a shared map of decision tickets on the issue tracker, resolved one at a time until the way to the destination is clear.
- **[test-cleanup](./test-cleanup/SKILL.md)** — Audit an existing test suite against the programming skill's test standards: delete/rewrite/keep verdicts with evidence, report first, then apply approved cleanups.
- **[changelog](./changelog/SKILL.md)** — Create or update user-facing changelog entries, or set up PR entry generation using the separate GitHub Actions reference.
- **[split-to-prs](./split-to-prs/SKILL.md)** — Split current work into small reviewable PRs. Propose the slices and wait for approval before branching, committing, or opening PRs.
- **[deslop](./deslop/SKILL.md)** — Check the diff against main and remove AI-generated slop introduced in the branch without changing behavior.

## Model-invoked

Model- or user-reachable (rich trigger phrasing so the model can reach for them).

- **[prototype](./prototype/SKILL.md)** — Build a throwaway prototype to answer a design question: a runnable terminal app for state/logic, or several toggleable UI variations.

- **[diagnosing-bugs](./diagnosing-bugs/SKILL.md)** — Disciplined diagnosis loop for hard bugs and performance regressions: reproduce → minimise → hypothesise → instrument → fix → regression-test.
- **[domain-modeling](./domain-modeling/SKILL.md)** — Actively build and sharpen a project's domain model — challenge terms, stress-test with scenarios, update `GLOSSARY.md` and ADRs inline.
- **[principles](../pstack/principles/SKILL.md)** includes [module design](../pstack/principles/references/module-design.md) for evaluating boundaries, dependencies, and alternative interfaces.
- **[code-review](./code-review/SKILL.md)** — Review a PR, branch, commit, or local diff for actionable defects and regressions. Load Git scope and maintainability guidance as needed.
- **[autonomous-delivery](./autonomous-delivery/SKILL.md)** — Adapt an orchestrator-worker system for substantial implementation, cross-repository work, research, or migrations. Periodically reshape task boundaries, context, and specialization to improve quality and throughput together. MIT, Evan Boyle, v2.1.0.
