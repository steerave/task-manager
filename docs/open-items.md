# Open items: Task Manager

Open work for this project lives here, never only in a chat.
Each item has a number that is never reused, a status, the feature it belongs to, and a plain line.
The rule is "Open Items" in Joe's global `CLAUDE.md`.

## 1. Does Joe still use the task manager, and should its code stay public?

**Status:** open
**Feature:** TM-F11 Housekeeping
**Plain:** Question for Joe: do you still use the task manager, and should its code stay public on GitHub?

Found 2026-11-26, writing the feature list.

- The vault shows real use: 49 daily notes from 2026-03-30 to 2026-06-28, and about 126 task files, the newest changed 2026-06-29.
  The calendar cache in the vault was last written 2026-06-04.
  Nothing in the vault or in git shows use after June.
- The last code change was 2026-04-15, then CI on 2026-05-24, a worktree ignore on 2026-08-29 and a pointer file on 2026-09-03.
- The answer sets the state of features 1 to 6 in `docs/features.md`: they stay `built` if he uses it, and become `half built`, or the project is retired, if not.
- AgentOS `docs/status.md` (phase 0 notes) records `steerave/task-manager` as a public repository, when the other project repositories were private.
  It holds code and docs only, no task data, and `.env` is ignored.
  AgentOS has no rule yet for what may be public, so the choice is Joe's.

Done looks like: Joe has said whether he uses it and whether it stays public, the states in `docs/features.md` match his answer, and this item is closed.

## 2. The built copy of the task command is seven months old

**Status:** open
**Feature:** TM-F11 Housekeeping
**Plain:** The ready-to-run copy of the tool was made on 1 April and misses every change since, so running it that way gives the old behaviour.

Found 2026-11-26, writing the feature list.

- `package.json` points the `task` command at `dist/cli.js`.
  The newest files in `dist/` are from 2026-04-01.
  `dist/core/` has no `noteRefresher.js`, and `dist/commands/` has no `priority.js`, so the auto-refresh, the flat daily note, the archive and every fix since 2026-04-02 are missing from it.
- No `task` link was found in the global npm folder of this PC, so how Joe ran the command day to day is not known.
  The `/today` command in `.claude/commands/today.md` runs the source with `ts-node`, so that path was current.
- The README's install steps say `npm run build` then `npm link`.

Done looks like: either the copy is rebuilt and the `task` command runs the newest code, or the README says to run it from source; Joe's answer to item 1 decides whether this is worth doing.

## 3. The project notes no longer match what is built

**Status:** open
**Feature:** TM-F11 Housekeeping
**Plain:** The notes that describe the project are out of date in several places, so a new session reads a wrong picture.

Found 2026-11-26, writing the feature list.

- `README.md` says the tests number 52; the test files hold about 82 tests.
- `CLAUDE.md` lists the project tree without `src/calendar/`, `noteRefresher.ts`, `taskResolver.ts`, `launcherConfig.ts`, `waiting.ts` or `priority.ts`, and says the daily note generator makes today, this-week and next-week notes (it makes one note).
- `CLAUDE.md` lists `@anthropic-ai/sdk` in the stack; it is not in `package.json`.
- `CLAUDE.md` has been ignored by git since 2026-04-08 (commit `b9855ab`), so a fresh clone has no `CLAUDE.md`, while `.hermes.md` tells every session to read it first.
- `docs/spec.md` still says "Status: Draft" and describes three daily notes.
- `docs/status.md` stops at 2026-04-06; the fixes of 2026-04-09 and 2026-04-15 and the CI of 2026-05-24 are not in it.
- `CHANGELOG.md` has two "Added" and two "Fixed" headings under "Unreleased", and `package.json` is still version 0.1.0 after all the work since.

Done looks like: each note above says what is built today, `CLAUDE.md` is either tracked again or the pointer in `.hermes.md` says it is local only, and the changelog has one heading of each kind.

## 4. A leftover working copy from May

**Status:** open
**Feature:** TM-F11 Housekeeping
**Plain:** A spare copy of the project made by an old session is still on disk and should be cleared away.

Found 2026-11-26, writing the feature list.

- `git worktree list` shows `.claude/worktrees/zealous-haibt-7cdcce` at `bf96d31` (detached), made 2026-05-03.
- Its branch `claude/zealous-haibt-7cdcce` has no commit that `main` does not have, and its working tree is clean.

Done looks like: the worktree and its branch are removed, and `git worktree list` shows `main` only.
