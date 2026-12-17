---
name: commit
description: >
  Create conventional commit messages. Use whenever
  creating any git commit, including when Claude commits on its own initiative, and when the user says
  "commit this", "save changes", "git commit", asks to commit code, write a commit message,
  or format git history. Follows conventional commits specification.
---

# Conventional Commits

Follow these rules when creating commits.

## Branching

Commit on the current branch only when **all** of these hold:

1. **You know the branch is not merged**: you checked it in this session, as the `branch`
   skill describes. Skip this on the default branch (`main`).
2. **Every change in the commit fits the branch**, in one of two ways:
   - **It serves the branch's purpose**, read from `git config branch.<name>.description`:
     the branch's work needs it to be complete or correct, fixes and refactors included.
     A change merely noticed along the way does not serve it. The default branch has no
     purpose, so nothing qualifies this way there.
   - **It is a simple change** (a typo, a one-line tweak, a config bump: one that does not change behavior, touches only a few lines, and needs no explanation beyond the title), even if unrelated
     to the purpose, including on `main`.

If any condition fails or you are unsure (the description is empty, the merge status is
unknown, a change only partly fits), do not commit here: follow the `branch` skill, which
decides where the commit goes. Never stretch the purpose to make a change fit.

## Rules

- **One commit per logical change**: never combine unrelated fixes or features. Three independent changes = three commits.
- **Only commit files you changed**: never pull in unrelated files from concurrent sessions.
- **Lowercase**: write the whole message, title and body, in lowercase. Use uppercase only where the word requires it: acronyms (API, PR, CPF, RG), and code identifiers or paths as they are spelled (`README.md`, `getUserId`). The one exception: the body starts with an uppercase letter.
- **Always include a body**: no title-only commits. Explain what and why in a single paragraph of at most 5 lines (wrapped at ~72 characters).
- **`merge` type**: use `merge` (not a merge commit) when merging a feature branch.
- **Sequence commits** to maximise option value: foundational infrastructure first, then features that build on it.

## Examples

All on `feat/alert-thread-replies`, checked as not merged, with the description
"Post alert updates as replies in the original Slack thread".

**Serves the purpose: commit here.** The feature itself:

```
feat(alerts): add slack thread replies for alert updates

When an alert is updated or resolved, post a reply to the original
slack thread instead of creating a new message. this keeps related
notifications grouped together.
```

**Serves the purpose with another type: commit here.** A bug in the new replies is part of the
same work; the type is `fix`, but the purpose decides the branch, not the type:

```
fix(alerts): fall back to a new message when the thread is gone

If the original slack message was deleted, the reply failed and the
update was lost. post a new message instead.
```

**Simple change, unrelated: commit here.** A typo noticed in the README:

```
docs(readme): fix typo in install command

The install command in `README.md` had "npm instal", which fails
when copied.
```

**Not simple, unrelated: do not commit here.** A timeout bug in the login flow, noticed while
testing alerts: it does not serve the purpose and is not simple, so follow the `branch` skill,
which puts it on a new branch such as `fix/login-timeout`.

**Mixed: split.** If the staged changes include the thread fallback and the login fix, commit
the fallback here and send the login fix through the `branch` skill.

## References

- [Conventional Commits Specification](https://www.conventionalcommits.org/en/v1.0.0/#specification)
