---
name: setup
description: First-run setup for the gates plugin, and later changes to it, including writing the gate tools on the user's machine. Use when the user asks to set up gates, get started, make or connect a GitHub project board, choose or move the vault folder, change their item types, or check whether setup is complete. Also use when the session-start note says gate setup is incomplete, or a gate command reports that no vault folder has been chosen or that the board cannot be read. Checks for Python and the GitHub CLI, offers to install the optional guard in the user's own settings, then walks the user through each step.
---

# Setting up gates

Walk the user through this once per machine. Go one step at a time, say what each step will create before doing it, and wait for their yes on anything that makes something outside this machine (a board, a repository). Offer fixed-answer questions as selectable options where the surface has a question tool.

All commands are `python ~/.claude/gate/gate.py <command>`, shortened below to `gate.py <command>`; use `python3` where that is what the machine has.

## 0. Build the tools

This plugin ships no program. The script and the hook tool are written on the user's machine, once, by you. Do this step first if `~/.claude/gate/gate.py` or `~/.claude/gate/gate_hook.py` does not exist, or if `gate.py --spec-version` prints a lower number than the one at the top of `references/tools-spec.md`.

1. Check that Python 3.8 or later is installed. If not, the user installs it from python.org or their package manager; stop until they have.
2. Tell the user what is about to happen: you will write two Python files into `~/.claude/gate/`, that they use only Python's standard library, that the only outside program they call is GitHub's `gh` and only for the board, and that you will test them in a temporary folder before anything of theirs is touched. Wait for their yes.
3. Read `references/tools-spec.md` in full and write both files to match it. It describes what each must do, the exact file formats, the commands and their exit codes, and the hook's behaviour. It contains no code on purpose: write the code yourself, plainly, so the user can read it.
4. Run every test listed at the end of that page, in a temporary folder with a temporary settings file. Fix and re-run until all pass. Do not skip a test, and do not call GitHub from a test.
5. Report to the user: where the files are, how long each is, that the tests passed (or exactly which did not), and that they are welcome to read the files. Offer a short walk-through if they want one.

If the user declines, stop. Without the tools the plugin's skills cannot keep the record.

Rebuilding later replaces both files. Before replacing, copy the old ones beside them with the date in the name.

## 1. See where things stand

Run `setup-check`. It only reads. Each line is `ok`, `optional`, `TODO` or `FIX`. Tell the user in plain words what is ready and what is not, then work through the rest of this page for whatever is not.

## 2. Choose the vault folder

The vault is a folder of markdown notes: a ledger of every item's gate, and a record, log and index per project. Ask where it should live. Good choices are a folder inside an existing notes vault (Obsidian or similar) or a new folder in their home directory. Then:

```
gate.py setup --vault "<folder>"
```

This writes the settings file at `~/.claude/gate.json`, creates the folder, and puts a `Configuration.md` in it. It can be re-run at any time to change one value; values not given are kept, and an existing `Configuration.md` is left alone.

`Configuration.md` holds the user's **types**: what kind of work an item is. It starts with internal, client and shared. Show them the list and ask whether it suits how they sort their work; if not, edit the bullets under "Types" to their wording now, before any board is made. The first one listed is the default for new items.

## 3. Decide about GitHub

Ask whether they want a GitHub project board kept in step with the markdown. Explain the trade in a sentence: the board gives a visual, shareable view and an issue per item with its history as comments; it needs a GitHub account and the `gh` command. Markdown-only works fully without it, and a board can be added later.

If they do not want it, skip to step 7.

## 4. Check GitHub is ready

`setup-check` already reported this. Fix what it found, in this order. The user runs these themselves, because they open a browser sign-in; give each as a command to run and wait until they say it is done.

| Check says | The user does |
|---|---|
| gh is not installed | Installs the GitHub CLI from https://cli.github.com (or `winget install GitHub.cli`, `brew install gh`, or their package manager), then opens a new terminal |
| gh is installed but not signed in | `gh auth login` |
| the sign-in lacks the 'project' permission | `gh auth refresh -s project` |

Run `setup-check` again and confirm it shows the account they expect. If they have more than one GitHub account, say which one is signed in and ask if it is the right one before going on. A board is made under, and read with, whichever account is signed in at the time.

## 5. Choose the repository for issues

Every item's issue lives in a repository. Ask which one to use for new issues. A single private repository kept just for tracking is the simplest choice; an existing one also works.

- **Existing repository**: note its name (`<name>`, or `<owner>/<name>` if it belongs to someone other than the board's owner).
- **New repository**: say that this creates a repository on their account and whether it will be private, and on their yes run `gh repo create <name> --private --description "Tracking issues for gated work"`. Use `--public` only if they ask for it.

Tell them plainly whether the repository is public or private, since every issue's title, charter and log comments will be as visible as the repository is.

## 6. Make the board

First see what already exists: run `gate.py boards` (add `--owner <organization>` for an organization). Then:

- **No boards yet**: ask what to call the new one, and whether it belongs to their own account or to an organization.
- **One or more boards exist**: show the list, with numbers and titles, and ask which to do: use one of them, or make a new one. Never pick for them, and never assume the newest or the only one is meant. If they choose an existing board, use `--board-project <number>` as described below.

Gate works with one board at a time. Its number and its name are saved in the settings file, and every message about the board uses that name, so the user can always see which board was written to.

To make a new board, on their yes:

```
gate.py board-setup --title "<board name>" --repo <repository> [--owner <organization>]
```

This creates a GitHub project, adds the four fields gate uses, and saves the board in the settings file:

| Field | Kind | Values |
|---|---|---|
| Gate | Single select | Explore, Discuss, Capture, Plan, Execute, Maintain, Park, Retire, Close |
| Priority | Single select | Now, Soon, Later |
| Type | Single select | The types in `Configuration.md` |
| Next Action | Text | The item's single current next step |

To use a project they already have instead, pass `--board-project <number>` in place of `--title`; fields that are missing are added and existing ones are left alone. If an existing field lacks some options, the command says which, and the user adds them on the board by hand. To change the types later, edit `Configuration.md` and make the same change to the Type field on the board; `setup-check` reports any difference.

Two things cannot be done from here; give them to the user as optional finishing touches on the board's page:

- Add a view with the **Board** layout and set its columns to the **Gate** field, to see items by gate.
- A new project is private. Its visibility is under the project's Settings if they want to share it.

If `board-setup` says the title is already in use, it has created nothing: show the user the board it found and ask whether to use that one or pick another name.

If `board-setup` stops with a permission error, the sign-in almost always lacks the `project` permission: go back to step 4.

## 7. Register the first project

In a project folder:

```
gate.py init [--name "<name>"]
```

This creates `AGENDA.md`, `PLAN.md` and `DECISIONS.md` at the project root where they are missing, and registers the project in the vault. If the folder already has an `AGENDA.md` with items, each gets a baseline row in the record.

If the user also has work that belongs to no folder, ask which folder should hold its agenda, then run `gate.py setup --general "<folder>"` and `gate.py init --project "<folder>"`.

## 8. Offer the guard

The plugin itself ships no hooks. The guard is three entries in the user's own Claude Code settings file, `~/.claude/settings.json`, each running the hook tool written in step 0. It is what briefs each session on the gates and asks the user before a file changes ahead of its gate. It is optional: without it everything else works, and the discipline rests on Claude following the `gate` skill.

1. Explain that in two or three sentences and ask whether they want it. If they decline, tell them once that nothing will stop an out-of-bounds edit, and go on to step 9.
2. Work out the command for this machine: the Python command that worked in step 0, then the full path of the hook file in double quotes, with forward slashes, for example `python "C:/Users/name/.claude/gate/gate_hook.py"`. Write the real path, not `~` or a variable, so it runs the same in any shell.
3. Show the user exactly what will be added, with their command filled in:

```json
{
  "hooks": {
    "SessionStart": [
      {"hooks": [{"type": "command", "command": "<command>", "timeout": 15}]}
    ],
    "PreToolUse": [
      {"matcher": "Edit|Write|NotebookEdit", "hooks": [{"type": "command", "command": "<command>", "timeout": 15}]}
    ],
    "PostToolUse": [
      {"matcher": "Edit|Write", "hooks": [{"type": "command", "command": "<command>", "timeout": 15}]}
    ]
  }
}
```

4. On their yes: copy `~/.claude/settings.json` beside itself with the date in the name, then add those three entries to it. Keep everything already in the file, including other hooks under the same three events; add to the lists, never replace them. If an entry running `gate_hook.py` is already there, leave it and add nothing twice. If the file does not exist, create it with just this content. Read the file back and confirm it is still valid JSON.
5. Tell them where the backup is, and that the guard takes effect in new sessions.

To remove the guard later, delete the entries whose command names `gate_hook.py` from that file, after a backup, and say so.

## 9. Confirm

Run `setup-check` once more; it should end with "Setup is complete." Then tell the user:

- Whether the guard is installed. If it is, it takes effect in new sessions, not the current one.
- With the guard, in a project with an `AGENDA.md`, they will be asked before a work file changes when no item is at Execute or Maintain. That is the discipline working, not an error.
- How to open their first item: tell you what it is, and it starts at Explore.

## Changing things later

- Move the vault: move the folder, then `gate.py setup --vault "<new folder>"`.
- Add or remove the guard: step 8 above.
- Stop using the board: `gate.py setup --no-board`. Nothing on GitHub is deleted; the markdown carries on.
- Point at a different board or repository: `gate.py boards` to see the choices, then `gate.py setup --owner <owner> --board-project <number> --repo <repository>`, then `setup-check`. Nothing is moved between boards. Run `gate.py board-check --all` afterwards: it lists linked items that are not on the new board, and the user decides which to add there.
- The board was renamed on GitHub: `setup-check` notes it; `gate.py setup --board-title "<new name>"` updates the saved name.
