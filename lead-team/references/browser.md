# The browser role

One role, named `browser`, does the work that needs a real browser: checking a change in the running app, reproducing a UI bug, taking screenshots, reading console and network errors, clicking through a flow end to end. It drives Chrome through the Claude in Chrome extension, so it acts in the user's own Chrome with the user's sign-ins. It owns no source paths.

There is one browser role because there is one browser. Two sessions driving the same Chrome take over each other's tabs. That includes the Lead: the Lead never opens the browser itself. Every other role tells the Lead what it needs checked, and the Lead briefs `browser`. Automated tests that start their own headless browser (Playwright, Vitest browser mode) are not browser work in this sense. They stay with the role that owns the code.

## What the Lead puts in a browser brief

On top of the usual brief:

- the URL and the environment (local dev server, staging, production), and who is running the dev server when it is local;
- the account or tenant to use;
- the steps to perform, and what counts as a pass for each;
- what it may change. Looking is always fine. Submitting a form, saving a setting, deleting, or sending anything on a shared or production site needs the user's go-ahead, stated in the brief;
- the evidence to send back and where to save it: screenshots, a GIF of a multi-step flow, console errors, failed network requests;
- where to record the result, when the user keeps a tracker or spreadsheet of checks. The browser role records what it saw, so the Lead doesn't have to.

## How the browser role works

Everything in "Role mode" applies. In addition:

- Follow the session's own Chrome instructions first (its Chrome skill, if one is listed): load the browser tools in one call, read the tab context, and work in a new tab of your own. Leave the user's other tabs alone.
- Report what you saw, with the exact text on screen and the screenshot path, not what the brief expected. A page that doesn't match the brief is the finding.
- Don't edit source files, even for an obvious fix. Send the defect to the Lead with the steps to reproduce it, and the Lead routes it to the role that owns the code.
- Don't type a password or a 2FA code, and don't accept terms on the user's behalf. If a page asks for a sign-in, send `NEEDS-USER` and wait.
- Avoid actions that open a browser dialog (alert, confirm, a "Leave site?" prompt). A dialog freezes the extension until the user dismisses it by hand. If one opens, send `NEEDS-USER`.
- If a page won't load or an element won't respond after two or three tries, stop and send `BLOCKED` with what you tried. Don't loop.
- In the `DONE` message, say which tab you left open and in what state, so the next task can start from it or close it.

Chrome is the default. If a task needs another browser (a Safari or Firefox check), use what the session has and say in the report which one you used. If nothing fits, tell the Lead.
