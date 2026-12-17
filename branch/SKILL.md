---
name: branch
description: >
  Decide which branch work belongs on, and create or switch branches. Use before the first
  edit of any task that changes files in a git repository, before a commit whenever the
  commit skill's branch checks fail or are unsure, and when the user asks to create, switch, start or open a branch.
---

# Branches

## Purpose

**Each branch has one purpose**: one sentence, in English, saying what the branch delivers,
stored as its git description. The default branch (`main`) has no purpose.
**Every commit must serve the purpose of the branch it lands on**; the only exception is a
simple change (rule 3 below).

**Learn the purpose once per branch per session**, when switching to it or at its first commit:

- Read `git config branch.<name>.description`, and check whether it was merged with
  `gh pr list --head <name> --state all --json state` (without `gh`:
  `git branch --merged origin/<default>`, which misses squash and rebase merges).
- If the description is empty, infer the purpose from the branch name and
  `git log --oneline --no-merges <default>..HEAD`, save it with
  `git config branch.<name>.description "<purpose>"`, and mention it in your summary.
- Keep it in mind for the rest of the session: do not reread it or the history before each commit.

## Where work goes

**At the start of a task**, before the first edit, take the first rule that matches:

1. **The current branch was merged**: it is closed; never commit on it. With a clean working
   tree (see "Creating a branch"), run `git switch <default> && git pull --ff-only`, then
   apply rules 3 to 5 from there. If the pull cannot fast-forward, stop and ask.
2. **The task serves the current branch's purpose**, fixes and refactors the work needs
   included: stay here.
3. **Simple change** (a typo, a one-line tweak, a config bump: one that does not change behavior, touches only a few lines, and needs no explanation beyond the title), even if unrelated: stay on
   the current branch, including `main`.
4. **Serves another open branch** (local or remote, not merged): tell the user which one and
   ask before moving there.
5. **Otherwise**: create a new branch.

**During the task**, branches do not change. If you find something that does not serve the
current branch's purpose and is not a simple change (a feature, fix or refactor of its own),
do not implement it and do not switch or create a branch for it: finish the current task and
list it for the user at the end, with what it is, why it is needed and the branch type it
would get (e.g. `fix/login-timeout`). The same goes for a change the commit skill sends here
that does not fit: do not commit it; tell the user.

## Creating a branch

- Only at the start of a task (rule 5 above), never in the middle of one.
- **The working tree must be clean.** If there are uncommitted changes, whoever made them,
  ask the user what to do before creating the branch. Never commit, stash or carry them on
  your own.
- Name it `<type>/<short-kebab-description>` with the conventional commit types, e.g.
  `feat/alert-thread-replies`, `fix/login-timeout`.
- `git fetch origin && git switch -c <name> origin/<default>`, then save its description.
- Tell the user the branch name and purpose in one line, then start editing. Do not wait
  for confirmation.

## Switching branches

- **Use `git switch`, not `git checkout`**.
- **Uncommitted changes**: ask before switching, as when creating a branch.
- Never discard work to make a switch possible: no `git reset --hard`, `git checkout -- .`,
  `git clean` or `git stash drop`.

## Updating a branch with the default branch

Only when the user explicitly asks, never on your own. `git fetch origin`, then:

- **Branch not on the remote yet**: `git rebase origin/<default>`.
- **Branch already pushed**: `git merge origin/<default>`, so its history is not rewritten
  and no force push is needed.
- **Conflicts**: stop, list the conflicting files and ask before resolving them.

## Not yours to do

- Never delete branches.
- Push and open pull requests only when the user explicitly asks.
