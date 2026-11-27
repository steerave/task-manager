# Features: Task Manager

A command-line task list for Joe that keeps each task as a plain file in his Obsidian vault.
He types a task in plain words, and each day gets one Obsidian note of every open task, where a ticked box marks the task done.

Last real work: 2026-04-15, fixing task names that a full stop mangled. Joe kept using it until 2026-06-28, the last daily note in the vault.

**Code:** TM
**Use:** parked

## How to read this file

A feature is one thing the project does for Joe, named in plain words.
Its state is `built` (Joe uses it today on the real thing), `half built` (a part works, and a main part is missing or was never used for real) or `backlog` (nothing is built).
`TM-F4` is feature 4, `TM-F4-2` is line 2 of feature 4, and `TM-3` is open item 3 of `docs/open-items.md`.
An id never changes and is never given again.
A line keeps its number when it moves from "Left" to "Done".
A new feature or line gets the highest number plus one.
Nothing is deleted: a line that is no longer wanted moves under "Dropped" with the date and why.
A "left" line names the open items behind it.
The facts are in those items.
Every open item names its feature on its `**Feature:**` line.
The rule is "Feature lists" in Joe's global `CLAUDE.md`.

The features below marked `built` were used for real until late June 2026, and nothing shows use since.
Whether Joe still uses it is a question for him in open item 1.

## 1. Adding a task in plain words

**Id:** TM-F1
**State:** built
**What it does:** Joe types one sentence, such as "call dentist next Tuesday personal", and a task file lands in the vault with its due date, domain, priority and category worked out.

**Done:**

- 1: `task add` reads a due date, a domain, a priority and a category out of one plain sentence.
- 2: A task it cannot place gets the Inbox tag, so nothing is filed in the wrong place.
- 3: Each task is one plain text file, named by its date, a short name and a number.
- 4: The number counts up across all days, so the number alone (`0011`) finds a task in every command.
- 5: A date is read only after "due", "by" or "before", so words like "sun" in "sun room" stay in the name (2026-04-09).
- 6: A full stop in a task name no longer mangles it (2026-04-15).

**Left:**

- 7: Ask Claude to read a sentence the rules cannot place.
  It is planned for version 0.2, nothing is built, and it would cost money on each use.
  You get: Fewer tasks land in the Inbox for you to sort by hand. Each use would cost money.
  Marks: small gain, middle job, Claude does.

## 2. Working through the list

**Id:** TM-F2
**State:** built
**What it does:** Commands to list, finish, change, delete, park and re-rank tasks from the terminal.

**Done:**

- 1: `task list` filters by domain, due date, priority and status, and hides finished tasks.
- 2: `task done`, `task update` and `task delete` finish, change and remove a task.
- 3: `task waiting` marks a task as waiting on someone else (2026-03-31).
- 4: `task priority` sets high, medium or low in one step (2026-04-04).

**Left:**

- 5: `task edit` opens a task in a text editor.
  It is planned for version 0.2 and not built.
  You get: You open a task in your editor with one command. Today you look for its file in the vault.
  Marks: small gain, small job, Claude does.

## 3. The daily note in Obsidian

**Id:** TM-F3
**State:** built
**What it does:** One Obsidian note a day shows every open task grouped by domain, with what is waiting, what got done today and today's events.

**Done:**

- 1: Open tasks are grouped by domain and sorted by priority, then due date, with late tasks marked in place (2026-04-04).
- 2: The note has Waiting On, Completed Today and Events sections.
- 3: Each task links to its own file and shows when it was last changed.
- 4: The note rebuilds itself after every command, so it is always current.
- 5: Older notes move to an archive folder, so only today's note sits on top (2026-04-05).
- 6: `/today` in Claude Code makes the note from the newest code.
- 7: It was used for real: 49 daily notes, from 2026-03-30 to 2026-06-28, and about 126 task files are in the vault.

## 4. Ticking tasks off in Obsidian

**Id:** TM-F4
**State:** built
**What it does:** A box Joe ticks in the daily note marks that task done at the next rebuild, so he never has to go back to the terminal to finish a task.

**Done:**

- 1: A ticked box marks its task done when the note is next made.
- 2: Ticks are read before every rebuild, so no command wipes them out (2026-04-05).
- 3: Ticks in older and archived notes count too, so a box ticked yesterday still closes the task (2026-04-05).
- 4: A waiting task's half-ticked box never closes it.

## 5. The iCloud calendar

**Id:** TM-F5
**State:** built
**What it does:** Joe adds an event to his iCloud calendar in plain words, and the daily note shows today's events and the rest of the week.

**Done:**

- 1: `task calendar add` puts an event on the iCloud Home calendar from one sentence, all day or timed, one hour long by default.
- 2: Today's events show in the daily note.
- 3: A This Week's Calendar section shows the rest of the week, day by day (2026-04-06).
- 4: Repeating events show on each day they fall (2026-04-06).
- 5: Events are kept for the day, so other commands do not ask iCloud again, and the note still works with no network or no password set.

**Left:**

- 6: `task calendar delete` and `task calendar list`.
  They are planned and not built.
  You get: You look up or remove an event from the terminal, not in the calendar app.
  Marks: small gain, small job, Claude does.
- 7: More than one calendar, as in `task calendar work add`.
  It is planned and not built.
  You get: A work event goes on its own calendar. Today every event goes on Home.
  Marks: small gain, small job, Claude does.
- 8: Full two-way sync between tasks and the calendar, with the password kept in the system keychain.
  It is planned for version 1.5 and not built.
  You get: A task with a due date shows on your calendar by itself, and the password is kept in a safer place.
  Marks: middle gain, big job, Claude does.

## 6. Domains, tags and first-time setup

**Id:** TM-F6
**State:** built
**What it does:** Tags come only from one fixed list, so Obsidian searches stay tidy, and the first run asks where the vault is.

**Done:**

- 1: Only tags in the fixed list are ever given; nothing invents new ones.
- 2: `task domains` and `task tags` show and add to that list.
- 3: The first run asks for the vault folder and remembers it.
- 4: The domain "personal-projects" became "projects", in the code and in the task files already made (2026-04-05).

## 7. The weekly review

**Id:** TM-F7
**State:** backlog
**What it does:** A weekly note of what got done, what slipped and what comes next, with old untouched tasks flagged.
It is planned for version 0.2, and nothing is built.
**Works for real when:** One command writes a note of the week: what got done, what slipped and what comes next.

**Left:**

- 1: `task weekly` writes a summary of the week.
  You get: Once a week you see what got done, what slipped and what comes next.
  Marks: middle gain, middle job, Claude does, must-have.
- 2: Tasks untouched for 14 days or more are flagged in it.
  You get: A task you have not touched for two weeks stops hiding in the list.
  Marks: small gain, small job, Claude does.
- 3: `task stats` counts the tasks finished each week and by domain.
  It is planned for version 1.0.
  You get: You see how many tasks you finish each week, and in which domain.
  Marks: small gain, small job, Claude does.

## 8. Repeating tasks and reminders

**Id:** TM-F8
**State:** backlog
**What it does:** Tasks that come back on a schedule, and an alert on the desktop when a task is due.
It is planned for version 1.0, and nothing is built.
**Works for real when:** A repeating task comes back on its day by itself, and a desktop alert shows when a task is due.

**Left:**

- 1: Repeating tasks, as in "every Monday: weekly review".
  You get: A task such as the weekly review comes back by itself. You stop typing it again.
  Marks: middle gain, middle job, Claude does, must-have.
- 2: A desktop alert when a task is due.
  You get: You hear that a task is due without opening the daily note.
  Marks: middle gain, middle job, Claude does, must-have.

## 9. Putting finished tasks away

**Id:** TM-F9
**State:** backlog
**What it does:** Finished tasks move out of the way, and the tool stays fast with hundreds of tasks.
It is planned for version 0.2, and nothing is built.
Today finished task files stay with the open ones; only old daily notes are archived.
**Works for real when:** Finished tasks move to a folder for their year, away from the open ones.

**Left:**

- 1: Finished tasks move to an archive folder for their year.
  You get: The task folder holds only open tasks. Today about 126 files sit in it together.
  Marks: small gain, small job, Claude does, must-have.
- 2: A small index file keeps it fast past 200 tasks.
  You get: Nothing today. The vault holds about 126 tasks, and the tool is fast with that many.
  Marks: small gain, middle job, Claude does.

## 10. Bigger ideas for later

**Id:** TM-F10
**State:** backlog
**What it does:** The ideas the plan puts after version 1.0.
Nothing is built.

**Left:**

- 1: A full-screen view in the terminal, driven by the keyboard.
  You get: You work through the whole list on one screen, with the keyboard.
  Marks: small gain, big job, Claude does.
- 2: Questions in plain words, such as "what did I finish last week?".
  You get: You ask a question about your tasks in plain words and get the answer.
  Marks: small gain, middle job, Claude does.
- 3: Subtasks, and tasks that wait on other tasks.
  You get: A big task breaks into steps, and a task can wait on another task.
  Marks: small gain, big job, Claude does.
- 4: A focus timer for one task at a time.
  You get: A timer keeps you on one task at a time.
  Marks: small gain, small job, Claude does.
- 5: A read-only web page of the tasks.
  You get: You see your tasks in a browser, with no terminal and no Obsidian.
  Marks: small gain, middle job, Claude does.
- 6: Install with one command, from npm or Homebrew.
  You get: Nothing for you today. It makes the tool easy for other people to install.
  Marks: small gain, small job, Claude does.

## 11. Housekeeping

**Id:** TM-F11
**State:** none
**What it does:** Work that belongs to no feature: tidy-up, notes to bring up to date, and questions for Joe.

**Done:**

- 1: Lint, build and tests run on GitHub at every push (2026-05-24).
  Whether they pass today is not known.

**Left:**

- 2: Joe says if he still uses it, and if its code should stay public.
  You get: Your answer says if any other line here is worth doing, and if the code stays public.
  Marks: middle gain, small job, Joe answers.
  Open items: 1.
- 3: The built copy of the `task` command is from 2026-04-01 and misses everything since. Nothing on this PC runs it: the daily note is made from the source.
  You get: Nothing today, because the daily notes were made from the newest code. It matters only when you want to type `task` by itself again.
  Marks: small gain, small job, Claude does.
  Open items: 2.
- 4: The notes on top of the project match what is built.
  You get: A new session reads a true picture of the project, not an old one.
  Marks: small gain, small job, Claude does.
  Open items: 3.
- 5: A leftover working copy from May is removed.
  You get: One spare copy less on the disk. Nothing else changes for you.
  Marks: small gain, small job, Claude does.
  Open items: 4.
