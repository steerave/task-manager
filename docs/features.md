# Features: Task Manager

A command-line task list for Joe that keeps each task as a plain file in his Obsidian folder.
He types a task in plain words.
Each day gets one Obsidian note of every open task, where a ticked box marks the task done.

The last change to the code was on 2026-04-15, a fix for task names that a full stop mangled.
Joe kept using the task list until 2026-06-28, the date of the last daily note in his Obsidian folder.

**Code:** TM
**Use:** parked

## How to read this file

A feature is one thing the project does for Joe, named in plain words.
Its state is `built` (Joe uses it today on the real thing), `half built` (a part works, and a main part is missing, or Joe never used it on his real work) or `backlog` (nothing is built).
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
**What it does:** Joe types one sentence, such as "call dentist next Tuesday personal", and the tool saves it as a task file in his Obsidian folder. It works out the due date, the domain (work, personal or projects), the priority and the category.

**Done:**

- 1: `task add` reads a due date, a domain, a priority and a category out of one plain sentence.
- 2: A task it cannot place gets the Inbox tag, so nothing is filed in the wrong place.
- 3: Each task is one plain text file, named by its date, a short name and a number.
- 4: The number counts up across all days, so the number alone (`0011`) finds a task in every command.
- 5: A date is read only after "due", "by" or "before", so words like "sun" in "sun room" stay in the name (2026-04-09).
- 6: A full stop in a task name no longer mangles it (2026-04-15).

**Left:**

- 7: Claude builds a paid helper: when the tool's rules cannot work out where a task Joe typed belongs, an AI model reads the sentence.
  Today the tool's fixed rules work out a task's due date and its domain (work, personal or projects). When they cannot, the task gets the Inbox tag and Joe sorts it by hand. The plan puts the helper in version 0.2, and nothing is built.
  You get: Fewer tasks get the Inbox tag, so you sort fewer by hand. Each task the AI model reads would cost money.
  Marks: roadmap, small gain, middle job, Claude does.

## 2. Working through the list

**Id:** TM-F2
**State:** built
**What it does:** Joe types short commands to list his tasks, finish, change or delete one, mark one as waiting on someone else, and set its priority.

**Done:**

- 1: `task list` filters by domain, due date, priority and status, and hides finished tasks.
- 2: `task done`, `task update` and `task delete` finish, change and remove a task.
- 3: `task waiting` marks a task as waiting on someone else (2026-03-31).
- 4: `task priority` sets high, medium or low in one step (2026-04-04).

**Left:**

- 5: Claude builds a command that opens one task's file in Joe's text editor.
  Today there is no such command. To open a task's file, Joe looks for it in his Obsidian folder. The plan puts the command in version 0.2, and nothing is built.
  You get: You type one command with the task's number, and that task's file opens in your text editor.
  Marks: roadmap, small gain, small job, Claude does.

## 3. The daily note in Obsidian

**Id:** TM-F3
**State:** built
**What it does:** One Obsidian note a day shows every open task, grouped by domain (work, personal or projects). It also shows what is waiting, what got done today and today's events.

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
**What it does:** Joe ticks a box beside a task in the daily Obsidian note, and the tool marks that task done when it next makes the note. He types no command to finish a task.

**Done:**

- 1: A ticked box marks its task done when the note is next made.
- 2: Ticks are read before every rebuild, so no command wipes them out (2026-04-05).
- 3: Ticks in older and archived notes count too, so a box ticked yesterday still closes the task (2026-04-05).
- 4: A waiting task's half-ticked box never closes it.

## 5. The iCloud calendar

**Id:** TM-F5
**State:** built
**What it does:** Joe adds an event to his iCloud calendar in plain words, and the daily Obsidian note shows today's events and the rest of the week.

**Done:**

- 1: `task calendar add` puts an event on the iCloud Home calendar from one sentence, all day or timed, one hour long by default.
- 2: Today's events show in the daily note.
- 3: A This Week's Calendar section shows the rest of the week, day by day (2026-04-06).
- 4: Repeating events show on each day they fall (2026-04-06).
- 5: Events are kept for the day, so other commands do not ask iCloud again, and the note still works with no network or no password set.

**Left:**

- 6: Claude builds two commands for Joe's iCloud calendar: one lists the coming events, and one deletes an event.
  Today the task tool can add an event to the iCloud calendar, but it cannot list or delete one. Joe does that in the calendar app. The plan puts both commands in version 0.3, and nothing is built.
  You get: You look up your coming events, or remove one, by typing a command. You do not open the calendar app for it.
  Marks: roadmap, small gain, small job, Claude does.
- 7: Claude makes the task tool work with more than one iCloud calendar, so Joe names the calendar when he adds an event.
  Today every event Joe adds through the task tool goes on one iCloud calendar, named Home. The plan puts this in version 0.3, and nothing is built.
  You get: A work event goes on a work calendar, apart from your home events.
  Marks: roadmap, small gain, small job, Claude does.
- 8: Claude builds a two-way link between Joe's tasks and his iCloud calendar, and moves the iCloud password into the computer's own password store.
  Today a task with a due date does not show on the iCloud calendar. The iCloud password is kept in a plain settings file on this PC. The plan puts this in version 1.5, and nothing is built.
  You get: A task with a due date shows on your iCloud calendar with no typing from you. The iCloud password is kept in a safer place than a plain file.
  Marks: roadmap, middle gain, big job, Claude does.

## 6. Domains, tags and first-time setup

**Id:** TM-F6
**State:** built
**What it does:** The tags on a task come only from one fixed list, so Obsidian searches stay tidy. The first run asks Joe where his Obsidian folder is.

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
**Ready to use when:** One command writes a note of the week: what got done, what slipped and what comes next.

**Left:**

- 1: Claude builds a command that writes one Obsidian note for the week: what got done, what slipped and what comes next.
  Today the task tool writes one note for each day, and no note looks back over a week. The plan puts this in version 0.2, and nothing is built.
  You get: Once a week you read one note that says what you finished, what slipped and what comes next.
  Marks: middle gain, middle job, Claude does, must-have.
  Open items: 5.
- 2: Claude makes the planned weekly note of Joe's tasks flag each task that was not changed for 14 days or more.
  Today there is no weekly note yet. The daily Obsidian note shows when each task was last changed, but it does not mark the old ones. The plan puts this in version 0.2, and nothing is built.
  You get: Once a week you see which tasks you have not touched for two weeks, without reading the whole list.
  Marks: small gain, small job, Claude does.
- 3: Claude builds a command that counts the tasks Joe finished each week, and how many in each domain (work, personal or projects).
  Today the task tool keeps no count. The daily Obsidian note lists only the tasks finished that day. The plan puts this in version 1.0, and nothing is built.
  You get: You see how many tasks you finish each week, and how they split between work, personal and projects.
  Marks: roadmap, small gain, small job, Claude does.

## 8. Repeating tasks and reminders

**Id:** TM-F8
**State:** backlog
**What it does:** Tasks that come back on a schedule, and an alert on the desktop when a task is due.
It is planned for version 1.0, and nothing is built.
**Ready to use when:** A repeating task comes back on its day by itself, and a desktop alert shows when a task is due.

**Left:**

- 1: Claude builds repeating tasks: Joe types a task once, such as "every Monday: weekly review", and the tool makes it again each Monday.
  Today each task is made once. A task that comes back each week is typed again by Joe each week. The plan puts this in version 1.0, and nothing is built.
  You get: You type a repeating task one time only. After that it is on your list on each of its days, with no typing.
  Marks: middle gain, middle job, Claude does, must-have.
  Open items: 6.
- 2: Claude builds an alert that pops up on the computer screen when one of Joe's tasks is due.
  Today the task tool sends no alert. Joe sees that a task is due only when he opens the daily Obsidian note or lists his tasks. The plan puts this in version 1.0, and nothing is built.
  You get: You are told that a task is due while you work on something else, without opening the daily note.
  Marks: middle gain, middle job, Claude does, must-have.
  Open items: 7.

## 9. Putting finished tasks away

**Id:** TM-F9
**State:** backlog
**What it does:** Finished tasks move out of the way, and the tool stays fast with hundreds of tasks.
It is planned for version 0.2, and nothing is built.
Today finished task files stay with the open ones; only old daily notes are archived.
**Ready to use when:** Finished tasks move to a folder for their year, away from the open ones.

**Left:**

- 1: Claude makes the task tool move each finished task's file into an archive folder for its year.
  Today finished task files stay in the same Obsidian folder as the open ones, about 126 files together. Only old daily notes are moved to an archive. The plan puts this in version 0.2, and nothing is built.
  You get: The task folder in Obsidian has only your open tasks in it. The finished ones sit in a folder for their year.
  Marks: small gain, small job, Claude does, must-have.
  Open items: 8.
- 2: Claude adds a small index file that keeps the task tool fast when there are more than 200 tasks.
  Today there is no index. Joe's Obsidian folder has about 126 task files in it, and the tool is fast with that many. The plan puts this in version 0.2, and nothing is built.
  You get: Nothing today. The tool is fast with about 126 tasks, and the index matters only past 200.
  Marks: small gain, middle job, Claude does.

## 10. Bigger ideas for later

**Id:** TM-F10
**State:** backlog
**What it does:** The ideas the plan puts after version 1.0.
Nothing is built.

**Left:**

- 1: Claude builds a full-screen view of the task list in the terminal, which Joe moves through with the keyboard.
  Today Joe types one command for each thing he does to a task, and the list prints as plain text. The plan puts this view in version 2.0, and nothing is built.
  You get: You work through your whole task list on one screen, with the keyboard.
  Marks: roadmap, small gain, big job, Claude does.
- 2: Claude builds a command that answers a question Joe types in plain words, such as "what did I finish last week?".
  Today Joe can only filter the task list by domain (work, personal or projects), due date, priority or status. The plan puts this in version 2.0, and nothing is built.
  You get: You type a question about your tasks in plain words, and the tool gives you the answer.
  Marks: roadmap, small gain, middle job, Claude does.
- 3: Claude adds subtasks to the task tool, and a way to say that one task waits on another task.
  Today each task stands by itself. A task can be marked as waiting on someone else, but not on another task. The plan puts this in version 2.0, and nothing is built.
  You get: You break a big task into steps, and you mark that one task waits on another.
  Marks: roadmap, small gain, big job, Claude does.
- 4: Claude builds a focus timer: Joe picks one task, and a timer runs while he works on that task only.
  Today the task tool has no timer. The plan puts this in version 2.0, and nothing is built.
  You get: A timer keeps you on one task at a time.
  Marks: roadmap, small gain, small job, Claude does.
- 5: Claude builds a web page on this PC that shows Joe's tasks and cannot change them.
  Today Joe sees his tasks in Obsidian or in the terminal only. The plan puts this page in version 2.0, and nothing is built.
  You get: You see your tasks in a web browser, with no terminal and no Obsidian.
  Marks: roadmap, small gain, middle job, Claude does.
- 6: Claude sets the task tool up so that one command installs it from npm or Homebrew, two public stores for programs.
  Today a person who wants the tool copies its code from GitHub and types the five commands of the setup guide. The plan puts this in version 1.0, and nothing is built.
  You get: Nothing for you today. Other people could install the tool with one command.
  Marks: roadmap, small gain, small job, Claude does.

## 11. Housekeeping

**Id:** TM-F11
**State:** none
**What it does:** Work that belongs to no feature: tidy-up, notes to bring up to date, and questions for Joe.

**Done:**

- 1: Lint, build and tests run on GitHub at every push (2026-05-24).
  Whether they pass today is not known.

**Left:**

- 2: Joe answers two questions: does he still use the Task Manager, and does its code stay public on GitHub?
  Today the last daily note in Joe's Obsidian folder is from 2026-06-28, and nothing shows use since. The code is public on GitHub, with no task data in it.
  You get: Your first answer says if any other step for the Task Manager is worth doing. Your second says if its code stays public or is made private.
  Marks: middle gain, small job, Joe answers.
  Open items: 1.
- 3: Claude rebuilds the ready-to-run copy of the task tool from the newest code, or changes the setup guide to say: run it from source.
  Today the ready-to-run copy is from 2026-04-01 and misses every change since. Nothing on this PC runs it: of 49 daily notes, the last 45 were made from the newest code.
  You get: Nothing today, because your daily notes were made from the newest code. It matters only when you want to type the task command by itself in a terminal again.
  Marks: small gain, small job, Claude does.
  Open items: 2.
- 4: Claude brings the project's own notes up to date: the read-me, the instructions for Claude, the written plan, the status notes and the change log.
  Today seven points in these notes are out of date. For example, the read-me says 52 tests where there are about 82, and the status notes stop at 2026-04-06.
  You get: Nothing changes in the task tool. A new Claude session reads what is built today, so it does not plan from an old picture.
  Marks: small gain, small job, Claude does.
  Open items: 3.
- 5: Claude removes a spare working copy of the project that an old Claude session left on this PC in May.
  Today that copy, made on 2026-05-03, is still on the disk. It has no work in it that the main copy lacks, and nothing in it is unsaved.
  You get: One spare copy less on the disk. Nothing else changes for you.
  Marks: small gain, small job, Claude does.
  Open items: 4.
