# Run Contract

Single source for how work is laid out and dispatched while it is being
built. Consumers (brainstorming, executing-plans,
finishing-a-development-branch, preordain, and the executor, reviewer, and
code-reviewer agents) cite this file; none restates it. What gets decided
during a run, and by whom, is `decision-protocol.md`.

## Runs and lanes

Every execution is a **run** of one or more **lanes**. A lane is one bd
epic, its branch, and its worktrees. One epic is a one-lane run and follows
every rule here: there is no separate way to execute a single epic, or to
execute while the user is watching.

One lead runs every lane. Judgment that crosses lanes (who holds a shared
test stack, which MR merges first, which lane owns a file two of them touch)
stays with the lead, where the user can talk to it mid-run.

A lane that depends on another lane starts, planning included, after that
lane's MR opens. Its worktrees branch from the other lane's branch, and its
MR description names the MR that merges first.

## The run directory

`~/.hyperpowers/runs/<YYYY-MM-DD>-<slug>/`, outside every repo. It survives
the session, a crash, and a reboot; a session scratchpad and `/tmp` do not.

| Path | What it holds |
|---|---|
| `PLAN.md` | The lane table, the calls and their answers, the defaults |
| `BRIEF-<lane letter>.md` | That lane's planner brief, when planners are dispatched |
| `LEDGER.md` | The lead's log: one line per event, appended as it happens |
| `signoff-harvest.html`, `signoff-end.html` | The sign-off pages, each with the pasted block saved beside it as `.txt` (`decision-protocol.md`) |
| `reviews/<epic-id>/` | `sre-<round>.md`, `review-<round>.md` |
| `validation/<epic-id>/` | `EVIDENCE.md`, screenshots, request and response captures |
| `logs/` | Output of long commands |

Brainstorming creates the directory at the harvest. A run that starts at
executing-plans, on epics planned elsewhere, creates it at startup. Each
epic's bd notes carry the line `Run: <run directory>`, so a fresh session
finds the run from the epic.

The lead writes here with the Write and Edit tools, never from the shell: the
path is outside the working directory, where a lead's shell write waits on a
permission prompt. The Write tool creates directories itself.

**PLAN.md's lane table** has one row per lane and repo:

| Lane | Epic | Repo | Worktree | Branch | Base | Depends on |
|---|---|---|---|---|---|---|

Lanes are lettered (`A`, `B`). `Base` is the SHA the branch was cut from.

**Resuming.** Read `PLAN.md`, then `LEDGER.md`, then each open epic's latest
gate-state, then git at each worktree. Git and bd win where the ledger
disagrees.

## Worktrees

Each lane gets its own worktree in every repo it touches, under one branch
name across those repos. Nothing is dispatched in a repo's main checkout. The
lead creates the worktrees when the harvest is signed, or at startup for
lanes planned elsewhere, and fills in the lane table. A dependent lane's are
created when the MR it waits for opens, from that lane's branch instead of
`origin/<default-branch>`.

```bash
git -C <repo> fetch -q origin <default-branch>
git -C <repo> worktree add -b <branch> <absolute-path> origin/<default-branch>
```

- The path is absolute: `git -C` resolves a relative one inside the repo.
- Location and branch name follow the project's conventions. With none, the
  branch is `<run slug>-<lane letter>` and the worktree is `<repo>-<branch>`
  beside the repo.
- When the branch already has a worktree (`git worktree list`), use it.

## What a run starts, it removes

A run removes every stack it started: containers, networks, and volumes. A
lane's own stack goes when its MR opens; a stack lanes share goes before the
end page is built. Each one is written in `LEDGER.md` when it starts, with the
command that removes it.

A stack someone still needs stays up, and the end page says so on the lane's
entry: its name, who needs it, and the command that removes it. Worktrees are
kept for review rounds and are not part of this.

Never remove, stop, or prune what the run did not start.

## The executor-environment file

What an agent must know to run a project's commands belongs to the project.
Its CLAUDE.md names the file on a line `Executor environment: <path>`, and
the file holds:

- clean-environment wrappers and the test, lint, and type-check commands;
- its heavy commands, the host-wide limit for them, and how to count the ones
  running (`pipeline-constants.md`, Heavy-Job Gate);
- what validation needs: the stack, how to bring it up or share it, the
  personas and data, the browser;
- how to remove a stack, and how to list what is left of one.

Every dispatch names the file. A project without one is dispatched with
`Environment: none`.

## Dispatch

Executors, Stage-2 code-reviewers, the end-of-epic reviewer, and planners are
dispatched with `run_in_background: true`. A lane has one task in flight at a
time; different lanes run side by side. There is no cap on how many: the only
limit is the Heavy-Job Gate (`pipeline-constants.md`).

Executor dispatch:

```
Execute this task.

Task: <task-id>
Spec: bd -C <repo holding the epic> show <task-id> --json | jq -r '.[0] | .title, .design'
Worktree: <absolute path>
Branch: <lane branch>
Base: <the worktree's HEAD at dispatch; for a validation task, the lane's base>
Environment: <absolute path, or none>
Run directory: <absolute path>
```

The executor reads its spec with that command; the lead never pastes one.
Plain `bd show` is for people: it wraps text and truncates table cells.

A re-dispatch is the same prompt with a reason block beneath it
(executing-plans, Re-dispatch).

Reviewers get the same `Worktree:`, `Branch:`, and `Base:` lines. The
end-of-epic reviewer and a validation task get one set per repo, each with
the lane's base in that repo. An agent
given those lines works there and nowhere else, whatever directory it starts
in.

## Waiting on an executor

A command that will outlast a foreground call (10 minutes) is started in the
background, and the executor ends its turn with one interim line:

```
RUNNING: <what is pending>, limit <minutes>m, log <path>
```

It is not a verdict, and the lead takes no action on it. When the command
ends the executor is notified, resumes, and returns its verdict in a later
notification.

The lead sets one timer for the stated limit (a background
`sleep <seconds>`). If the timer fires before a verdict arrives, stop the
executor (TaskStop), read `git log` and `git status` at the worktree, and
re-dispatch the task from what is there.

## Planner brief

In a run of several lanes, each lane is planned by its own planner: a
`general-purpose` agent on the session model, working from its
`BRIEF-<lane letter>.md`. With
one lane, the session that held the harvest does the planning itself.

```
# Planner brief: <run slug>

You plan one lane of this run. Load the skill hyperpowers:brainstorming with
the Skill tool and run Steps 5 to 7 for your lane. Steps 1 to 4 are done:
their result is PLAN.md.

Read first:
- <run directory>/PLAN.md: your lane's row, the calls and their answers, the
  defaults so far. Answers are binding. If the code proves a default wrong,
  record the replacement as a new default.
- <paths: research reports, issue texts, upstream plan documents>
- <the executor-environment file, or none>

Your lane: <letter>. Epic: <an existing epic id to fill in, or "create it">.
Verify every reference at your lane's worktrees, not at the main checkouts.
Write no code.

Ask the user nothing. A choice within the requirements is a default,
numbered from <letter>-D<next number>
(skills/common-patterns/decision-protocol.md, Defaults).

Final message, per skills/common-patterns/loop-interfaces.md (Verdict
Contracts, Planner):
PLANNED: <epic-id> — <N> tasks, or PARKED: <epic-id> — <the hard stop>
DEFAULT: <number>: <what was chosen>, over <the alternative>, because <why>
```

The lead copies each `DEFAULT:` line into `PLAN.md`. A brief names skills by
name, for the Skill tool to load; it never carries a path into an installed
plugin, which is stranded by the next version.
