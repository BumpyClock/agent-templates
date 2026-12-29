---
name: split-to-prs
description: Split current work into small reviewable PRs.
disable-model-invocation: true
---
# Split to PRs

Give reviewers independently understandable PRs that together preserve all intended work.

## Hard rules

- Do not create branches, commit, push, or open PRs until the user approves the split plan.
- Never discard user work. No destructive git commands (`reset --hard`, `clean -fdx`, branch deletion, force-push, history rewrite) without explicit approval.
- Always save a recoverable snapshot before moving work around. This often starts from dirty work on `main`, so do not assume there is already a safe branch.
- Stage only named files or hunks. No `git add .` / `git add -A`.

## What the plan must explain

Account for committed and uncommitted work relative to the default branch. Use the conversation and ownership signals such as `CODEOWNERS` to identify reviewer boundaries.
Show what each PR delivers, its base, and any real dependencies. A diagram can help with complex stacks.
Prefer independent PRs off the default branch. Keep tightly coupled changes together and stack consumers on their prerequisites only when necessary.

## Recoverability and publication

- For tracked changes, this example saves a snapshot without changing the working tree. Protect untracked files separately before moving them:

  ```bash
  SHA=$(git stash create "pre-split")
  if [ -n "$SHA" ]; then
    git update-ref "refs/backup/pre-split-$(date +%s)" "$SHA"
  fi
  ```

- Each authorized PR should contain only its approved changes against the intended base. Verify the combined changes preserve the original work.

## Handoff

Keep it short: PR titles and URLs, plus anything left on the starting branch or working tree. Do not delete the backup ref or original branch unless the user asks.
