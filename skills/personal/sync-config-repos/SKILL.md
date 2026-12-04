---
name: sync-config-repos
description: Update ~/Projects/agent-templates, ~/Projects/dotfiles, and their git submodules from remote, resolving safe conflicts and reporting blockers.
disable-model-invocation: true
---

# Sync config repos

Update `~/Projects/agent-templates`, `~/Projects/dotfiles`, and their git submodules from their remotes.

## Boundaries

- Skip any target repository that does not exist and report the missing path.
- Never discard local work. Do not run `git reset --hard`, `git checkout --`, `git clean -fd`, or force-push.
- Do not push changes or create commits beyond completing a pull merge or rebase, unless the user asks.
- Update the two repositories independently so a conflict in one does not block the other.

## Update procedure

Repeat these steps for each repository:

1. Run `git status --short --branch` and record the starting commit and upstream branch.
2. If the branch has no upstream or `HEAD` is detached, stop updating that repository and report its state.
3. If tracked local changes would block a pull, run `git stash push -m "sync-config-repos: auto-stash"`. Leave untracked files alone unless they collide with incoming remote files.
4. Run `git fetch --prune`. Fast-forward with `git merge --ff-only` when possible. If local and remote commits diverged, run `git pull --rebase`.
5. If `.gitmodules` exists or `git submodule status` lists submodules, inspect each submodule and stash blocking local changes first. Then run `git submodule sync --recursive` and `git submodule update --init --recursive --remote --merge`.
6. Leave any resulting submodule pointer update in the parent repository uncommitted.
7. If you created an auto-stash in step 3, run `git stash pop`.

## Conflict handling

Resolve a conflict automatically only when the intended result is unambiguous. Examples include disjoint additive edits, whitespace-only differences, or regenerated lockfiles. Inspect the diff, stage the resolved files, and finish the rebase, merge, or stash pop.

Stop and report to the user when a conflict is ambiguous or destructive. Examples include competing edits to the same setting, script, or secret, modify/delete conflicts, and binary files. Leave the repository in its current paused state so no edits are lost, then continue with the other repository.

## Completion

Report the outcome for each repository and submodule:

- Branch name and starting and ending commits, or note that it was already up to date.
- Auto-resolved conflicts, listing each file and how it was resolved.
- Unresolved conflicts, listing the repository or submodule, conflicting files, both sides' changes, current git state, and the decision needed.
- Remaining stashes or uncommitted submodule pointer updates.
- If `agent-templates` or `dotfiles/secrets` changed, note that the user can re-run `bun scripts/link-agent-templates/link-agent-templates.ts --setup all`.
