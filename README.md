# Open Elysium: issues

The public tracker for **Open Elysium**. This repository holds no code: it is where players report bugs and crashes,
and suggest fixes.

## Before you report

- Check the install notes in your release's `CHANGELOG.txt`: the game version it needs, and what must not be
  installed beside it.
- Search the [open and closed issues](../../issues?q=is%3Aissue) first; add to an existing report rather than open
  a new one.
- Anything that behaves differently from the unmodified game, without a patch note saying so, is a bug: report it.

## What a good report holds

1. **The release** (the first line of `CHANGELOG.txt`).
2. **How you start the game**: its command line, and any mod you run.
3. **What you did, what happened, what you expected**, where in the game, and the steps to reproduce.
4. **`console.log`**: add `-condebug` to the game's command line; the log is written to `logs\console.log` in the
   game's data folder (create the `logs` folder first).
5. **A save** from just before the problem, zipped, if there is one.
6. For a crash: any crash dialog's text, and the `.mdmp` file if the game wrote one.

## Open a report

[Bug report](../../issues/new?template=bug.yml) · [Crash](../../issues/new?template=crash.yml) ·
[Suggestion](../../issues/new?template=suggestion.yml)

Open Elysium is a non-commercial fan project. You need your own copy of the game.
