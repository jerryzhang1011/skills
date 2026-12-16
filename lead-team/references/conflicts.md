# Avoiding conflicts between sessions

The team shares one checkout of the repo and switches branches in it. There are no worktrees. Several sessions writing at once is safe when these hold.

- **One checkout, one branch at a time.** Every role works in the directory it was launched in. The committer role switches the checkout to the issue's branch (a new branch for a new issue, the PR's own branch for work on an open PR), and every role on that issue works there. Switching to the issue's branch is part of setup and needs no extra approval. The Lead writes the current branch on the roster, so that anyone can see what the checkout holds.
- **Only one branch is live, so work on another branch waits.** Two issues can't be in progress at once. The Lead queues the second on the roster and tells the user. Read-only work is the exception: a review of a pushed PR, or a browser check on staging, doesn't need the checkout.
- **Clean tree before every switch.** A branch switch with uncommitted changes either fails or carries the changes onto the wrong branch, and a careless cleanup loses them. So the committer runs `git status` first. If there is uncommitted work, it doesn't discard it, stash it or carry it across on its own call. It reports to the Lead what is there, and the Lead asks the user: commit it to its branch, or drop it.
- **After a switch, generated files can be stale.** The committer runs the repo's code generation again (see its `CLAUDE.md` or README), and the install step when the lockfile changed, before anyone trusts a test result.
- **The Lead never switches the branch.** It asks the committer to. A Lead that takes the checkout "for a small fix" has started doing the work.
- **One task per role session**, or one batch that the role runs itself. A batch of separate PRs goes item by item: switch, fix, commit, push, next.
- **Disjoint paths.** Each role edits only the paths it owns. If a task needs a file outside its paths, the role asks the Lead, and the Lead routes it to the owner or grants a one-off exception.
- **Contract first.** When a change crosses roles (an API schema, shared types, a migration), the owning role lands it first and runs the generator. Only then does the Lead release the dependent roles. They see the change at once, because they share the checkout.
- **One session runs git.** The Lead names one role per issue as the committer. Two sessions staging in the same checkout corrupt each other's index. The Lead is never the committer.
- **Shared local resources are single-use.** The dev server and local database belong to one role at a time. The Lead says who has them. The dev server serves whatever branch the checkout is on, which is what the `browser` role checks locally. The browser always belongs to the `browser` role.

If the user asks to run two issues at the same time, a second worktree is the way to do it. Don't set one up otherwise.
