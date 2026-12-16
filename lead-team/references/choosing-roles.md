# Choosing roles

If `~/.claude/lead-team/roles.md` exists, it is the user's standing team for their repo: the roles, the paths each owns, and which role takes which kind of request. Use it as written, in both modes.

Otherwise, recommend the fewest roles that match how the user's work actually divides. A role earns a tab when it has its own area of the code, its own verification commands, and enough recurring work that kept context pays off. Look at the repo layout and recent commits before answering, name the paths each role would own, and make the paths disjoint. Offer to save the result to `roles.md`.

A typical web monorepo splits like this:

| Role | Owns | Brief it when |
|---|---|---|
| `lead` | nothing; manages the team | every task |
| `backend` | services, shared libraries, schema, migrations | most tasks |
| `frontend` | apps and UI libraries | the issue touches UI |
| `infra` | infrastructure code, deploy scripts, CI | the issue touches deploy or cloud resources |
| `reviewer` | read-only; reviews diffs, runs lint and tests | before a PR goes up |
| `browser` | no source paths; the browser (see `browser.md`) | a change needs checking in the running app, or a bug only shows in the browser |

Paths with no standing owner are assigned by the Lead per task in the brief. Whichever role owns the contracts (schema, shared types, migrations) goes first on cross-cutting changes.

## Requests that aren't code

Most of what a user types to the Lead after the first day is not "implement this issue". It is "resolve this PR", "push", "reply to that review", "check row 12", "update the sheet". If `roles.md` only lists paths, these have no owner, and the Lead ends up doing them itself. So `roles.md` should also say who takes each kind of request the user makes often:

| Request | Role |
|---|---|
| PR upkeep: update from the base branch, conflicts, failing CI, commit, push | the role that owns the PR's paths |
| review comments to address | the role that owns the paths; `reviewer` first if the user asks whether the comment is right |
| manual checks, screenshots | `browser` |
| PR comments and replies, tracker or spreadsheet updates | the role whose work they report |

Add a row whenever the Lead meets a kind of request that has no owner yet.

Idle roles cost nothing, so a user can keep the whole team open. The Lead briefs only the roles a task needs. Occasional work in other repos is better served by a single ordinary session, or a one-off worker, than by a standing role.
