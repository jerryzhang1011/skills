# Launching the team

The team is meant to be always on. The `lead-team` command (`scripts/lead-team` in this skill; macOS Terminal only) opens one Terminal window per role from the repo root, starts the Lead first, and has each session run this skill in the right mode:

```bash
lead-team                # open every role that isn't already running
lead-team status         # which roles are running
lead-team dry-run        # print the commands it would run, without opening anything
lead-team fresh <role>   # drop a role's saved conversation so it starts clean next time
```

One-time install: symlink the script onto the PATH (`ln -s ~/.claude/skills/lead-team/scripts/lead-team ~/.local/bin/lead-team`), write the repo path to `~/.claude/lead-team/repo`, and optionally list the role names on one line in `~/.claude/lead-team/team`.

Each role has a fixed session id, so running `lead-team` after a reboot or a closed window resumes the same conversations with their context.

To open one role by hand: `claude -n backend "/lead-team role backend"` from the repo root. The name other sessions message is the one `ListAgents` reports, which is why roles register through the roster.

The `browser` role needs the Claude in Chrome integration, which the `--chrome` flag turns on. The launcher adds the flag for any role whose name starts with `browser`. By hand: `claude --chrome -n browser "/lead-team role browser"`. The Claude extension has to be installed in Chrome.

Leave every window in the same permission mode (don't switch one to plan or auto-accept and not the others). A session in a different mode from the sender holds incoming messages for approval and may let them expire, and the Lead then waits on a reply that never comes.

Opus 5.5 is a reasonable default for role sessions. If a role stalls often, switch that tab to Fable with `/model` (it costs more). Switching in place keeps the role's context.

## The per-message reminder

Long sessions drift. After a few hundred messages the Lead starts doing the work itself, and a role starts asking questions in its own tab. To hold the roles in place, the skill registers a hook (`scripts/turn-reminder`) in every session that invokes it. On each message the hook looks the session's name up in the roster:

- in the Lead's session it prints a few lines saying the session is the Lead, that work goes to the owning role, and what the Lead doesn't do itself (one line when the message comes from a role instead of the user);
- in a role's session it prints one line naming the role and saying that reports and questions go to the Lead;
- in any other session it prints nothing.

The hook needs no setup. It is declared in the skill's frontmatter, so it starts when the skill is invoked and lasts until the session exits, across compactions. Two things follow:

- A session reopened by hand (`claude --resume ...`) has no reminder until the skill is invoked in it again. The launcher always does this. By hand, type `/lead-team` or `/lead-team role <name>` once after reopening.
- The lookup uses the session's own name (the one given with `-n` or `/rename`), so the reminder works only for a named session that is on the roster under that name. A session renamed mid-run needs the skill invoked again so that it registers under the new name.

To check it, run `echo '{"session_title":"<lead session name>"}' | ~/.claude/skills/lead-team/scripts/turn-reminder`. It should print the Lead's reminder.
