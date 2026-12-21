# The gate tools: what to build

Spec version: 4

This plugin ships no program. On first setup you write two Python files on the user's machine from this description, test them, and show the user what you made before they are used. Write them once; later sessions run them.

| File | Role |
|---|---|
| `~/.claude/gate/gate.py` | The one writer. Every gate change, in every place it is recorded, goes through it |
| `~/.claude/gate/gate_hook.py` | The hook. Reads one event from standard input and answers on standard output |

Rules for both files:

- Python 3.8 or later, standard library only. No packages to install, no network access of their own.
- They never run version-control commands. A project is simply a folder with an `AGENDA.md` at its root.
- The only outside program either may call is the GitHub command `gh`, and only `gate.py` calls it, only for the board operations listed below.
- All text files are read and written as UTF-8. Paths written into files use forward slashes.
- `gate.py` shares the agenda-reading logic with the hook by importing it from the hook file, so there is one parser.
- `gate.py` answers `--spec-version` by printing the spec version above. When a later version of this page carries a higher number, rebuild.

Messages for exit code 1 go to standard error; everything else, including the messages for codes 3, 4, 5 and 6, goes to standard output.

Keep each file readable: a short header comment saying what it is and what its exit codes mean, small functions, no cleverness. The user may read it.

## Vocabulary

- **Gates**, in order: Explore, Discuss, Capture, Plan, Execute, Maintain. **Side gates**, reachable from anywhere: Park, Retire, Close. Nine in all.
- Accepted spellings on input: `archive`, `archived` and `retired` mean Retire; `parked` means Park; `closed` means Close. Matching is case-insensitive; the canonical name is always what gets written.
- Legacy names in an existing agenda: `Act` means Execute; `Done` has no successor and is reported, never converted.
- **Priorities**: Now, Soon, Later, or empty.
- **Types**: the user's own list, read from the vault's `Configuration.md` (below). The first is the default.

## Settings

The settings file is `~/.claude/gate.json`, or the file named by the environment variable `GATE_CONFIG`. It is a JSON object with these optional keys: `vault` (folder path), `general` (a project folder for work with no folder of its own), and `board` (an object with `owner`, `project` as a number, `title`, and `repo`). The environment variable `GATE_VAULT` overrides the vault folder. A board counts as configured only when both `owner` and `project` are present.

`title` is the board's name as GitHub shows it. It is saved whenever a board is chosen or made, so that messages, the review and the session briefing can call the board by name. The number, not the title, is what identifies the board: a title is never used to find one. `~` in a path means the user's home folder.

One board is in use at a time. An account may own several; the tools never pick among them. See "More than one board" below.

## Files and their formats

Dates are `YYYY-MM-DD`. Inside a table cell a literal pipe is written `\|` and the cell stays on one line. Reading a table means splitting on unescaped pipes and trimming cells.

### In each project root

**`AGENDA.md`**: created only if missing, with this text and an empty table:

```
# Agenda: gates

Each item sits at one gate. The gates, their bounds and the transition rules
are in the gate skill. Only the user moves an item; transitions are
announced in chat and written here in the same turn.

| Item | Gate | Last change | Next step |
|---|---|---|---|
```

The agenda's table is the first table whose header has both an Item and a Gate column; columns are found by header name, case-insensitively, so users may reorder or add columns. Recognized headers: Item, Gate, Priority, Last change, Next step, Board. A Priority column is inserted directly after Gate the first time a priority is set; a Board column is appended the first time an item is linked to an issue. Adding a column touches the header, the separator and every row in one write. When changing one item, rewrite only that row and leave every other line of the file byte-for-byte as it was.

**`PLAN.md`** and **`DECISIONS.md`**: created only if missing, never otherwise touched by the tools.

```
# Plan

The plan for this project, or the index to where its plans and specs live.
One section per agenda item that has reached Plan, with its steps as
checkboxes so progress can be read at a glance.

## Index

No plan documents yet.

## Items
```

```
# Decisions ledger

The canonical register of this project's decisions. LOCKED = closed by the
user, never argue or reopen. SETTLED = in force, revisitable on new
evidence (acknowledge the entry when doing so). PENDING = awaiting the
user. Consult this file before questioning any decision.

## Locked

## Settled

## Pending
```

### In the vault

```
<vault>/
  Configuration.md
  Gate Ledger.md
  Projects/
    <project>/
      Gate Record.md
      Log.md
      Index.md
```

A project's name is its folder's name unless `init --name` gave another. `<project>` is that name with any of `\ / : * ? " < > | # ^ [ ]` replaced by `-`. The set of registered projects is the set of `Projects/*/Gate Record.md` files; each one's `root:` line says where the project folder is. A command finds its project's vault folder by matching the project folder against those `root:` lines (compared as resolved absolute paths, ignoring case on Windows), not by name. A command other than `init` run in a folder whose `AGENDA.md` is not registered exits 1 and says to run `init`. So does a command run where no `AGENDA.md` is found at or above the folder; `init` in such a folder uses the folder itself. In the vault's notes, `<project>` in a file path is the sanitized name and elsewhere the name as registered.

**`Configuration.md`**: created once by `setup`, never overwritten. The types are the bullet items under the heading "Types".

```
---
type: gate-configuration
---

# Gate configuration

Yours to edit. The gate skill reads this file; it never overwrites it.

## Types

What kind of work an item is. One per line. The first is the default for a
new item; the others are used only when you say so. If you use a GitHub
board, keep its Type field's options the same as this list.

- internal
- client
- shared
```

**`Gate Record.md`**: append-only. Rows are only ever added at the end.

```
---
type: gate-record
project: "<project>"
root: "<absolute path to the project folder>"
---

# <project>: gate record

Append-only. One row per gate change, oldest first.

| Date | Item | From | To | Note |
|---|---|---|---|---|
```

A new item's first row has `-` in From and the note `opened`, or `baseline at registration` for items that existed when the project was registered. A warned skip ends its note with `warned:` and the names of the warnings given, as described under `move`. A legacy gate is written with its old name and a marker, such as `Done (legacy)`.

**`Log.md`**: append-only, created at the first entry.

```
---
type: gate-log
project: "<project>"
---

# <project>: log

Append-only. Things that happened, oldest first. Decisions, plans and next
steps live in their own files; an entry here only points to them.

| Date | Item | Entry | Pointer |
|---|---|---|---|
```

**`Index.md`**: rewritten whole on every refresh.

```
---
type: project-index
project: "<project>"
root: "<absolute path to the project folder>"
updated: <today>
---

# <project>: index

Generated by the gate skill; edits here are overwritten.

- Gate record: [[Projects/<project>/Gate Record|gate record]]
- Plan: [PLAN.md](file:///<root, URL-encoded>/PLAN.md)
- Decision ledger: [DECISIONS.md](file:///<root, URL-encoded>/DECISIONS.md)
- Log: [[Projects/<project>/Log|log]]
- All projects: [[Gate Ledger]]

## Current gates

| Item | Gate | Priority | Last change | Board |
|---|---|---|---|---|

## Plan outline

- <each "## " heading in PLAN.md>
  - <each "### " heading beneath it>

## Decisions

### Locked (<count>)
- <each "### " title under "## Locked" in DECISIONS.md, or "None.">

### Settled (<count>)

### Pending (<count>)
```

**`Gate Ledger.md`**: rewritten whole on every refresh, one section per registered project in alphabetical order.

```
---
type: gate-ledger
updated: <today>
---

# Gate ledger

The current gate of every item in every registered project. Generated by the gate skill from each project's AGENDA.md; edits here are overwritten.

## <project>

[[Projects/<project>/Index|index]] · [[Projects/<project>/Gate Record|gate record]]

| Item | Gate | Priority | Since | Board | Next step |
|---|---|---|---|---|---|
```

In the index and the ledger a Board cell such as `tracker#9` is written as a link to the issue's page on GitHub.

## gate.py: commands

Every command except the setup ones takes `--project "<folder>"`; without it the project is the nearest folder at or above the current one that holds an `AGENDA.md`. An item may be named by any part of its name that matches exactly one item, case-insensitively; no match or several matches is an error that lists the candidates.

Exit codes, which the skills rely on:

| Code | Meaning |
|---|---|
| 0 | Done |
| 1 | Usage or data error; the message says what is wrong |
| 3 | Skip warning. Nothing was changed. Re-running with `--ack-skip` proceeds |
| 4 | The agenda disagrees with the gate record or with the board, or `setup-check` found something to fix |
| 5 | Input needed from the user (a priority, a charter). Nothing was changed |
| 6 | A board operation failed. Whatever markdown the command was due to write has already been written, and the message says so; for a command that writes no markdown (`board-check`, `board-setup`, `boards`) nothing was written. The message names the command that retries the board part |

Order of work in any command that writes: validate everything first; then write the markdown (agenda row, gate record, index, ledger); then the board. A board failure never undoes the markdown.

Order of checks in `add` and `move`, each stopping the command before anything is written: usage and data errors (unknown gate, item, type or priority) exit 1; then skip warnings exit 3 unless `--ack-skip` was passed; then missing inputs exit 5, all listed together.

An item name that equals one item exactly, ignoring case, selects that item even when it is also part of other items' names.

An item's history is every gate named in the From or To column of its rows in the gate record, plus the gate it is at now; `Act` counts as Execute, and `Done` counts as having been planned and executed.

The Last change cell is the date of the item's latest gate change. `add`, `move`, `sync --adopt` and `migrate` set it; `next`, `priority` and `log` do not. If the agenda's table lacks a Last change or Next step column when one is first needed, append it.

**`init [--name]`** registers a project. Refuses with code 1 if no vault folder has been chosen. Creates `AGENDA.md`, `PLAN.md` and `DECISIONS.md` where missing, creates the gate record, writes a baseline row for each item already in the agenda, and refreshes the index and ledger.

**`add "<item>" [--gate] [--next] [--note] [--priority] [--charter] [--type] [--repo] [--no-issue]`** opens an item, at Explore unless a gate is given. It appends the agenda row and a record row with From `-`, whose note is `--note` if given and otherwise `opened`. An item whose name already exists, ignoring case, is an error. The same priority and issue rules as `move` apply. `add` gives no skip warnings: an item opened at a later gate is the user saying where it already stands.

**`move "<item>" <gate> [--next] [--note] [--priority] [--ack-skip] [--charter] [--type] [--repo] [--no-issue]`** is a transition.

- Moving to the gate the item is already at changes nothing: say so and exit 0. A priority is set with the `priority` command, not this way.
- An item at legacy `Act` may be moved like any other; its From is written `Act (legacy)` and `Act` counts as having reached Execute.
- *Skip warnings.* Using the item's history in the gate record: moving to Execute or Maintain when the item has never been at Plan warns "Skips Plan". Moving to Maintain when the item has never been at Execute warns "Skips Execute". Moving to Maintain an item that is at Execute while `PLAN.md` has any unchecked checkbox, counted across the whole file, warns "Execute may be unfinished" and gives the count. Without `--ack-skip` the command prints the warnings and exits 3 having changed nothing. With it, the move proceeds and the record note carries the `warned:` suffix. The note is the user's note, if any, then the warnings' names joined by `; `, with the warnings after a single `warned:`, for example `per review; warned: Skips Plan; Skips Execute`.
- *Priority.* If the target gate is Discuss, the item has no priority and none was passed, print that a priority is needed and exit 5 having changed nothing. `--priority none` proceeds with it empty. Only Discuss asks: an item sent straight to a later gate is not asked.
- *Issue.* If a board is configured, the target gate is Discuss, Capture, Plan, Execute or Maintain, the item has no Board cell, and `--no-issue` was not passed, a charter is required: without `--charter`, exit 5 having changed nothing. A repository for the new issue is required too (see Board operations). All missing inputs are reported together in one exit 5.
- On success: update the item's Gate and Last change cells (and Next step, Priority if given), append the record row with the note, refresh index and ledger, then do the board work described below.
- If the target is Retire and the item's history shows it never reached Execute, still do it, and print a note that Close is the gate for work not acted on.

**`priority "<item>" <Now|Soon|Later|none>`** sets or clears the priority, refreshes the vault, and sets the board's Priority for a linked item. Clearing does not clear the board field; say so.

**`next "<item>" "<text>"`** overwrites the Next step. **`next "<item>" --waiting "<who or what>"`** writes `WAITING(<today>): <who or what>`. Both refresh the ledger and, for a linked item, overwrite the board's Next Action.

**`log "<item>" "<entry>" [--pointer]`** appends a row to the project's `Log.md` and, for a linked item, posts the entry as a comment on its issue.

**`status [--all]`** prints the current gates of this project, or of every registered project.

**`sync [--all] [--adopt]`** refreshes the index and ledger. It reports drift, meaning an item whose gate in the agenda differs from the last gate the record has for it, or that has no record row at all, and exits 4 if there is any. With `--adopt` it appends record rows that bring the record in line with the agenda, noted as adopted.

**`migrate`** renames legacy `Act` to Execute in the agenda, with record rows, and lists legacy `Done` items without changing them.

**`review [--stale-days N]`** is read-only, works from any folder, and prints a markdown report across every registered project. Its layout: a first line of the form `<n> item(s) across <m> project(s). Board: <state>.`, where the state names the board by its title and gives the number of items read, or says it was not read and why, or says no board is configured; a `## Items by gate` heading; under it one `### <Gate>` heading per gate that has items, in gate order with the side gates last and a final `### Other` for legacy or unrecognized names, each followed by a table with the columns Item, Project, Priority, Next step, Board; then a `## Needs attention` heading with one bullet per finding, written `- <item> (<project>): <what>`, for example `- Renew licence (office): waiting 3 days - supplier`. If there is nothing, write `Nothing needs attention.` A board that is configured but cannot be read is not an error here: say so in the first line and carry on without it, exit 0. The findings, each kind omitted when empty: waiting items with days elapsed since the `WAITING` date; items at Discuss through Maintain with no next step; the same with no priority; items not at a side gate whose latest date across the agenda, the record and the log is N or more days old (default 7); legacy or unrecognized gate names; and, when a board was read, linked items whose board gate or priority differs from the agenda, board items no agenda row links to, and items at Discuss through Maintain with no Board cell.

### Setup commands

**`setup-check`** is read-only. It prints one line per check, each starting `[ok]`, `[optional]`, `[TODO]`, `[FIX]` or `[note]`, then "Setup is complete." and exit 0, or "Setup is not complete" and exit 4. Checks: the Python version; whether the settings file exists; the vault folder and how many projects are registered; the types in `Configuration.md` and which is the default; the general project folder; whether `gh` is installed; whether it is signed in and as whom; whether the sign-in's permissions include `project`; and, if a board is configured, whether it can be read (named by its saved title and number), whether it has the four fields with every needed option, and whether the repository for new issues can be read. Two `[note]` lines belong here: one if the board's title on GitHub now differs from the saved one, giving both and the `setup --board-title` command that updates it; and one if the owner has other open projects, giving the count and saying which one is in use and that `boards` lists them. Neither note makes setup incomplete. Whether `gh` is installed is found by looking for it on the path, not by running it. One more check, always: whether the guard is installed, meaning that the user's Claude Code settings file, `.claude/settings.json` under the home folder, has under each of `hooks.SessionStart`, `hooks.PreToolUse` and `hooks.PostToolUse` at least one entry whose command contains `gate_hook.py`. All three present is `[ok]`; otherwise, including when the file is missing or cannot be read, it is `[optional]`, saying the guard is not installed and that the setup skill can add it. It never makes setup incomplete. The home folder is found as the hook finds it. A board with no repository for new issues is a `[TODO]` that names `setup --repo`. Missing GitHub is `optional` when no board is configured and `FIX` when one is. Each TODO or FIX line names the command or the user action that resolves it.

**`setup [--vault] [--general] [--owner] [--board-project] [--board-title] [--repo] [--no-board]`** writes the settings file, changing only the values given. When a vault is set it creates the folder and, if absent, `Configuration.md`. `--general` stores the path and does not create the folder. `--board-project` needs an owner, given now or saved earlier; without one, exit 1 asking for `--owner`. Changing the owner or the number discards the saved title before the new one is read. `--no-board` removes the `board` key. When `--board-project` is given and `gh` can read that project, the title is read from GitHub and saved; if it cannot be read, save what `--board-title` gave, or leave the title out and say so. This command makes no other call to GitHub.

**`boards [--owner]`** is read-only. It lists the GitHub projects of the owner (default: the configured board's owner, else the signed-in account): number, title, and whether closed, one per line, with the one in use marked `(in use)`. A failure exits 6.

**`board-setup [--title] [--owner] [--board-project] [--repo]`** creates a GitHub project titled as given for the owner (default: the signed-in account), or prepares an existing one named by `--board-project`. It adds whichever of the four fields are missing: Gate (single select, the nine gates), Priority (single select, the three priorities), Type (single select, the user's types), Next Action (text). An existing field is never altered; if it lacks options, say which so the user can add them by hand, and still exit 0. It then saves the board in the settings file with its owner, number, title and repository. With `--title`, if the owner already has an open project with that exact title, create nothing: list the matches with their numbers, say to pass `--board-project <number>` to use one or to choose another title, and exit 1. A failure exits 6 and, where the message suggests a permissions problem, says the sign-in may lack the `project` permission.

### Board operations

All through `gh`, with a 60-second timeout, treating a missing `gh`, a non-zero exit or unreadable output as a board failure with the first 400 characters of the message. Never print a token. Put every `gh` call behind one function named `run_gh`, which takes the arguments after `gh` as separate strings, returns standard output as text, and raises a board error on any failure. The tests replace that one function in the loaded module; nothing else may start `gh`. The one exception is `gh auth status`, whose answer may arrive on standard error and with a non-zero exit: read both streams and do not treat its exit code as a failure.

These are the only `gh` invocations to use, and the parts of their output to rely on. `<n>` is the board's number and `<owner>` its owner. Arguments are passed as a list, never through a shell.

| Purpose | Invocation | What comes back |
|---|---|---|
| Who is signed in | `gh api user --jq .login` | The login, as plain text |
| Sign-in permissions | `gh auth status` | Text on standard output or standard error containing a line `Token scopes:` followed by a comma-separated list. `project` must be in it. If the line is absent, report the permission as unknown, not as missing |
| List an owner's boards | `gh project list --owner <owner> --format json --limit 100` | JSON with `projects`, each having `number`, `title`, `closed` |
| Board id and title | `gh project view <n> --owner <owner> --format json` | JSON with `id`, `title` |
| Board fields | `gh project field-list <n> --owner <owner> --format json` | JSON with `fields`, each having `id`, `name` and, for single-select fields, `options` with `id` and `name` |
| Board items | `gh project item-list <n> --owner <owner> --format json --limit 500` | JSON with `items`, each having `id`, `title`, `content` (with `number` and `repository` as `owner/repo`, absent for drafts), and one key per field holding its value, the key being the field's name in lower case: `gate`, `priority`, `type`, `next action`. Match keys ignoring case |
| Set a single-select field | `gh project item-edit --project-id <board id> --id <item id> --field-id <field id> --single-select-option-id <option id>` | Nothing relied on |
| Set a text field | `gh project item-edit --project-id <board id> --id <item id> --field-id <field id> --text <text>` | Nothing relied on |
| Create an issue | `gh issue create --repo <owner/repo> --title <title> --body <body>` | The issue's address on the last line of output, ending `/issues/<number>` |
| Put an issue on the board | `gh project item-add <n> --owner <owner> --url <issue address> --format json` | JSON with `id`, the new item's id |
| Comment on an issue | `gh issue comment <number> --repo <owner/repo> --body <body>` | Nothing relied on |
| Issue state | `gh issue view <number> --repo <owner/repo> --json state` | JSON with `state`: `OPEN` or `CLOSED` |
| Close an issue | `gh issue close <number> --repo <owner/repo> --reason <completed or "not planned">` | Nothing relied on |
| Reopen an issue | `gh issue reopen <number> --repo <owner/repo>` | Nothing relied on |
| Can a repository be read | `gh repo view <owner/repo> --json name` | Success or failure |
| Create a board | `gh project create --owner <owner> --title <title> --format json` | JSON with `number` |
| Add a field | `gh project field-create <n> --owner <owner> --name <name> --data-type <SINGLE_SELECT or TEXT>`, plus `--single-select-options <comma-separated names>` for a single select | Nothing relied on |

An option is matched to a gate, priority or type by exact name. A field or option the board lacks is a board failure that names it. Read the board's id, fields and items at most once per command. Only close an issue that is open and only reopen one that is closed.

The repository for a new issue is `--repo` if given, else the settings' `repo`; a name with no slash belongs to the board's owner. If neither is set, the command exits 5 before writing anything and says to set one with `setup --repo`. An unknown `--type` likewise exits 1 before anything is written.

When a board step fails, exit 6 and name the retry: `board-create` if no issue was made, `board-push` once the Board cell has been written. `board-push` skips Priority and Next Action when the agenda has none, and its comment says the board was brought in line with the record. Every command that writes to the board for a linked item (`move`, `next`, `priority`, `log`, `board-push`) first confirms the issue is on the board in use. In `board-check` and `review`, a linked issue that is not on the board counts as a difference.

### More than one board

The settings name one board, by number, with its title saved beside it. The tools act only on that board and never choose between boards themselves.

- Every message about the board names it by its saved title and number, for example `board "Workstreams" (#1)`, so the user can tell which one was written to.
- `boards` lists what the owner has. `setup-check` notes when the owner has others.
- `board-setup --title` refuses to create a second board with a title already in use, as described above.
- A Board cell names an issue, not a board. `board-link` and every board write first confirm the issue is on the board in use; one that is not is a board failure saying which board was looked at. An issue may sit on other boards too; those are left alone.
- Switching boards is `setup --owner <owner> --board-project <number>`. Nothing is moved: items already linked stay linked to their issues, and `board-check --all` afterwards reports which of them are not on the new board. Adding them is the user's call, one `board-push` at a time after they add the issue to that board on GitHub.
- Choosing which board to use, when several exist, is always put to the user by the setup skill. Nothing in these tools guesses.

A Board cell holds `<repo>#<number>`, or `<owner>/<repo>#<number>` when the repository belongs to someone other than the board's owner.

- **`board-link "<item>" <ref>`** records the reference in the Board cell after confirming the issue is on the board. It changes nothing on the board. If the board's gate differs from the agenda's, it still links, says so, and exits 4. If the issue is not on the board, or the board cannot be read, nothing is written and it exits 6.
- **`board-check [--all]`** is read-only: for each linked item, whether the board's Gate and Priority match the agenda. Exit 4 on any difference.
- **`board-push "<item>"`** sets the board's Gate, Priority and Next Action from the agenda, posts a comment saying the board was brought in line, and closes or reopens the issue as its gate requires.
- **`board-create "<item>" --charter "..." [--type] [--repo]`** creates the issue for an item at Discuss through Maintain that has none. It refuses at Explore.
- **On a move of a linked item:** set the Gate field; post a comment of the form "Gate: <from> -> <to>, at the user's instruction." followed by the note if there is one; set Next Action and Priority if they were given.
- **Creating an issue:** the title is the item's name and the body is the charter. If the issue is made but adding it to the board fails, exit 6, give the new issue's address, and say to add it to the board on GitHub and then run `board-link`; do not make a second issue. Create it in the configured repository (or `--repo`), add it to the project, write the Board cell, then set Gate, Type (the default type unless `--type` names another type from the user's list; any other value is an error before anything is written), Priority and Next Action, and post a comment saying at which gate it was created.
- **Closing and reopening:** moving to Retire closes the issue as completed. Moving to Close closes it as completed if the item's history shows it reached Execute, and as not planned otherwise. Moving from Retire or Close to any other gate reopens it. Park and Maintain leave it open.

## gate_hook.py

The plugin registers no hooks. This program runs only if the user lets setup add it to their own Claude Code settings as a hook for three events; the setup skill does that, not `gate.py`.

One program for three events. It reads a single JSON object from standard input, with at least `hook_event_name`, `session_id` and `cwd`, and for tool events `tool_name` and `tool_input`. It always exits 0. Anything it cannot read, such as a broken payload, a missing file or a malformed agenda, makes it print nothing and exit 0: the hook must never block the user by failing. When it has something to say it prints one JSON object whose `hookSpecificOutput` names the event in `hookEventName`.

A gated project is the nearest folder at or above a path that holds an `AGENDA.md`. Outside one, the hook prints nothing.

Files inside a gated project are classified by their path relative to the project root:

- **Record**: `AGENDA.md`, `DECISIONS.md`, `NOTES.md`, `CLAUDE.md` or `GATE.md` at the root, and anything under `notes/` or `.claude/`.
- **Plan**: `PLAN.md` at the root, and anything under `specs/` or `plans/`.
- **Work**: everything else.

The session lock is a JSON file at `~/.claude/state/gate/<session id>.json`, with any character of the id outside letters, digits, underscore, dot and hyphen replaced by an underscore. It holds an object whose `gate` is a gate name or null.

**SessionStart.** In a gated project, put a briefing in `additionalContext`: a heading line with the project name and item count; one line per item with its gate (long names shortened); any legacy gate names; which of `PLAN.md` and `DECISIONS.md` are missing; the gate this session is locked to, if any; the session-lock file's path; the board in use, by its saved title, if one is configured; a line saying setup is incomplete if the settings file does not exist; and a closing line pointing to the gate skill. Keep it under 10,000 characters.

**PreToolUse**, for the Edit, Write and NotebookEdit tools. Take the target from `file_path` or `notebook_path`, resolved against `cwd` if relative. Outside a gated project, or for a record file, print nothing. Otherwise the gates in force are the session lock's gate alone if the session is locked, else the gates of all items. A plan file is in bounds if any gate in force is Plan, Execute or Maintain; a work file if any is Execute or Maintain. In bounds: print nothing. Out of bounds: answer with `permissionDecision` set to `ask` and a `permissionDecisionReason` that names the file, says whether it is a plan or work file, says why it is out of bounds (no item at the needed gates, with a short summary of where items are; or the session lock), and says to allow it only if the user ordered it directly as ad-hoc work. Never answer `deny`.

The session lock and the settings file are found under the home folder, taken from the environment (`USERPROFILE` on Windows, else `HOME`), so a test can point them elsewhere. A lock file whose `gate` is null or not a gate name, or that cannot be read, means the session is not locked. The hook names the project by its folder's name.

**PostToolUse**, for the Edit and Write tools, only when the file changed is named `AGENDA.md` and sits at a gated project's root. Always put in `additionalContext` a note beginning "Gate check:" that reports a missing Item-and-Gate table, legacy gate names, unrecognized gate names with the list of valid ones, and a reminder that the agenda was edited directly, so if a gate changed the record missed it and `sync` will show the drift.

## Before you finish: tests

Run these against a throwaway project and a throwaway vault in a temporary folder, with `GATE_CONFIG` pointing at a temporary settings file so nothing of the user's is touched. Do not use the user's real board; test board operations with a stand-in for the `gh` call inside your test, never by calling GitHub. Fix and re-run until all pass, then delete the temporary folder.

1. `init` before any vault is chosen exits 1 and creates nothing. `setup --vault` creates the vault folder and `Configuration.md`; `init` then creates the three root files, the record, the index and the ledger.
2. `add` opens an item at Explore. Moving it to Discuss with no priority exits 5 and changes nothing; with a priority it succeeds and the agenda gains a Priority column.
3. Moving from Discuss to Execute exits 3 with "Skips Plan" and changes nothing; with `--ack-skip` it succeeds and the record note ends `warned: Skips Plan`.
4. Moving an item that never reached Execute to Maintain warns "Skips Execute". Moving one from Execute to Maintain while `PLAN.md` has an unchecked checkbox warns "Execute may be unfinished".
5. `archive` as a gate name is recorded as Retire. An unknown gate name exits 1.
6. An ambiguous partial item name exits 1 and lists the candidates.
7. `next --waiting` writes the dated `WAITING` form; `log` appends a row and creates `Log.md`.
8. Editing a Gate cell by hand, then `sync`, exits 4 and names the item; `sync --adopt` clears it.
9. After any command, every line of `AGENDA.md` other than the changed row is unchanged, and no existing row of the gate record has changed.
10. With a stand-in board: an item at Explore gets no issue; entering Discuss without a charter exits 5; with one, the issue is created and linked; Retire closes as completed; moving back reopens; Close on a never-executed item closes as not planned; a failing board call exits 6 with the markdown already written; a type not in `Configuration.md` exits 1 before anything is written.
11. The hook, fed each event as JSON: prints nothing outside a gated project; briefs at session start; asks before a work file when no item is at Execute or Maintain, and before a plan file when no item is at Plan, Execute or Maintain; prints nothing for a record file; honours a session lock; prints nothing and exits 0 on garbage input.
12. `review` on the test project lists the item under its gate and reports the waiting item with its days.
13. A requirement on the other tests rather than a test of its own: the stand-in replaces `run_gh`, answers only the invocations in the table above, in the shapes given there, and records any other call as a failure. Tests 10 and 14 to 17 run against it and each asserts that no such call was made.
14. `setup-check`: exits 4 with a TODO before a vault is chosen; exits 0 with a vault and no board, with GitHub lines marked optional; with a board, names it by its saved title; prints the note when the title on GitHub differs from the saved one, and the note when the owner has a second open board; reports the `project` permission as unknown when the scopes line is absent; reports the guard as `[ok]` when a settings file under the test home folder has all three entries, and as `[optional]` when the file is missing or lacks one.
15. `board-setup --title`: creates the board and the four fields and saves owner, number, title and repository; run against a board that already has a Gate field lacking an option, it leaves that field alone, names the missing option and exits 0; with a title the owner already uses, it creates nothing and exits 1 listing the match. `boards` lists both boards and marks the one in use.
16. `board-link` to an issue on the board writes the Board cell and nothing on the board; to an issue not on it, writes nothing and exits 6 naming the board. `board-check` exits 4 when the board's gate differs and 0 when it matches. `board-push` sets Gate, Priority and Next Action, comments, and closes an open issue for an item at Close.
17. After `setup --board-project` pointing at a second board, `board-check --all` reports the linked items that are not on it, and no command writes to the first board.
18. `status` and `status --all` print each item with its gate. `migrate` renames `Act` to Execute with a record row and lists a `Done` item unchanged. A command run in a folder whose agenda is not registered exits 1 and names `init`.
19. Two items named `Foo` and `Foo bar`: `move Foo ...` selects `Foo`. `add` at Discuss with no priority exits 5; `add` at Plan asks for none and gives no skip warning. A move carrying a note and two warnings writes `<note>; warned: Skips Plan; Skips Execute`. With a board configured but no repository, entering Discuss with a charter exits 5 and writes nothing.
