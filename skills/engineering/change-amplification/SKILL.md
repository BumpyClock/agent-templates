---
name: change-amplification
description: "Find PR change-amplification from missing owners/contracts; rank cleanup backlog."
disable-model-invocation: true
---

# Change Amplification

Find PRs showing change amplification: one intended change forced edits across multiple conceptually separate places because architecture lacked one clear owner, contract, or boundary.

Not a blame report or list of bad PRs. Output = ranked backlog of missing boundaries with PR links as evidence.

## Inputs

Use PR history, current code, repo docs/tests. Prefer `gh` for PR data.

```bash
gh pr list --state merged --limit 100 --json number,title,url,body,mergedAt,files,additions,deletions
gh pr view <pr> --json number,title,url,body,files,commits,mergedAt
gh pr diff <pr> --patch
```

If target window, repo, or PR set unclear, ask or choose bounded recent window and say so.

## Candidate Detection

Look for PRs where:
- one intended conceptual change appears in title/body,
- edits span conceptually separate layers or artifacts: source, tests, config, prompts, docs, generated code, scripts, migrations,
- repeated edits look like drift from a missing owner/contract/boundary,
- same invariant encoded in multiple places,
- tests had to change in many areas because no single contract captured behavior.

Reject PRs where breadth was justified:
- genuine cross-cutting feature,
- intentional broad refactor,
- generated/mechanical update only,
- migration that necessarily touches all call sites,
- formatting/rename-only breadth,
- one-time cleanup with no future leverage.

## Evidence for an actionable cleanup

PR history shows the past cost. Current source must show why the same change would still require coordination across owners.
Account for types, tests, or lint rules that may already prevent drift.
Omit resolved issues or mark them `Resolved`. Keep `Needs investigation` items outside the actionable backlog.

Name the smallest change that would make the next similar PR local. Explain which check could prevent drift and when any compatibility path could be removed.

## Ranking

Prioritize recurring changes where a small ownership fix removes coordination or defect risk.
Explain the expected benefit relative to implementation cost and how reliably future drift can be detected.

## Output

```markdown
## Ranked Change-Amplification Backlog

### 1. <missing boundary / owner / contract>
- PR evidence: <PR title> <PR link>
- Intended change: <single conceptual change>
- Amplification evidence: <paths grouped by concept>
- Current-code validation: <what was checked; why issue still exists>
- Why architectural: <missing owner/contract/boundary>
- Better architecture: <smallest localizing change>
- Mechanical prevention: <test/type/lint/contract check>
- Deletion criterion: <compat path to remove later>
- Leverage: High | Medium | Low — <why>

## Rejected Candidates
- <PR link/title>: rejected because <genuine cross-cutting/refactor/resolved/etc.>

## Verification Notes
- Commands/data sources used.
- Limits or blind spots.
```

Findings evidence-backed. No private transcript paths, secrets, or unrelated personal data.
