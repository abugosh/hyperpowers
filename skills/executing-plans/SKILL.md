---
name: executing-plans
description: Use when one or more bd epics have complete task trees and are ready to build - runs them as lanes of one run, dispatching a background executor per task in the lane's worktree, two-stage review per task, agent-run validation, an end-of-epic review, then opens each lane's MR and closes its epic.
---

<skill_overview>
The lead runs one or more planned epics to open MRs. Each epic is a lane with its own worktree. Per task, the lead dispatches a fresh executor and runs a two-stage review (its own epic-coherence check, then a code-reviewer's outcome check that answers the lead's questions). Per lane, it runs the validation task and the end-of-epic reviewer, opens the MR, and closes the epic. It asks the user nothing between the harvest and the sign-off page. Epic requirements are immutable.
</skill_overview>

<rigidity_level>
MEDIUM FREEDOM — Which lane to move next, and what to ask a reviewer, are judgment. Dispatch, review, caps, and hard stops are rigid (follow exactly).

The lead never implements task work in the lead context. One carve-out: the fix for a `[convention]` finding, which the lead applies directly. A convention fix never changes behavior, and a convention fix to a comment cuts or deletes it, never extends it (`skills/common-patterns/prose-style.md`, Comment Policy). The moment a fix would change behavior it is `[capability]`: retag it in a one-line bd note and dispatch it.
</rigidity_level>

<quick_reference>
| Step | Action | Home of the rule |
|------|--------|------------------|
| 1 Startup | Open the run; load each epic; check specs; create or find worktrees | `run-contract.md` |
| 2 The loop | One task in flight per lane; act on each return as it arrives | `run-contract.md`; Heavy-Job Gate in `pipeline-constants.md` |
| 3 Dispatch | Verify the branch, record the base SHA, dispatch in the background | `run-contract.md`, Dispatch |
| 4 Returns | DONE → Stage 1, Stage 2, close. BLOCKED, NEEDS_HELP → re-dispatch or hard stop. RUNNING → no action | `loop-interfaces.md`, Verdict Contracts |
| 5 Validation | The lane's last task exercises the change; defects go through the fix loop | `spec-templates.md`, Validation kind |
| 6 Hard stop | Park the lane, persist its gate-state, move the others | `decision-protocol.md`, Hard stops |
| 7 Lane completion | End-of-epic reviewer, architecture check, MR, close the epic | `finishing-a-development-branch`, Option 2 |
| 8 Run end | Sign-off page; apply what the user pastes back | `decision-protocol.md`, Sign-off |

The `.md` files named here are in `skills/common-patterns/`.
</quick_reference>

<when_to_use>
Use after brainstorming or a planner has produced a complete task tree for each epic (`skills/common-patterns/pipeline-constants.md`, Complete Task Tree). Takes one epic or several; with several, each is a lane of the same run.

Invoked mid-epic, it resumes from the run directory and bd.
</when_to_use>

<the_process>

**Announce:** "I'm using the executing-plans skill."

## 1. Startup

**Open the run** (`skills/common-patterns/run-contract.md`). Each epic's bd notes name its run directory on a `Run:` line. With none, create the directory and `PLAN.md`, and write the line. When `LEDGER.md` already has entries, this is a resume: follow that file's resuming order.

**Load each epic:**

```bash
bd show <epic-id> --json | jq -r '.[0] | .title, .design, .notes'
bd list --parent <epic-id> --all -n 0
```

Hold for the whole session:
- **Requirements** — immutable. Never water one down.
- **Success Criteria** — what the lane must show.
- **Anti-Patterns** — forbidden. Reject any change that violates one.
- The latest **GATE STATE** block, when there is one: resume from what it records.

**Check every spec.** A task with an empty spec, or one carrying an elision or placeholder ("[Remaining steps truncated]", "[see parent]", "[TBD]", "[detailed above]"), has no spec. Route it through `hyperpowers:writing-plans` now, before that lane starts; never mid-flight.

**Check the worktrees.** Every lane has a worktree and a branch per repo, recorded in `PLAN.md`'s lane table.

## 2. The Loop

Take the next ready task in every lane that has none in flight: its blocking dependencies are closed, and the Heavy-Job Gate (`skills/common-patterns/pipeline-constants.md`) lets it start. Then act on each return as its notification arrives, and dispatch that lane's next step before turning to another. Append one line to `LEDGER.md` per event: dispatch, return, review result, close, default, hard stop.

The run ends when no lane can move: each is closed, parked, kept local at the user's word, or waiting on a parked lane.

## 3. Dispatch

Subagents can and do switch branches. Before every dispatch, and before every commit of your own in a worktree:

```bash
git -C <worktree> branch --show-current    # must be the lane's branch; if not, check it out
git -C <worktree> rev-parse HEAD           # this task's base SHA; Stage 1 diffs against it
```

Dispatch `hyperpowers:executor` with the template in `skills/common-patterns/run-contract.md` (Dispatch). Model: `sonnet`, or `opus` when the task's spec or notes carry `Executor: opus` (`skills/common-patterns/pipeline-constants.md`, Executor Promotion Flag).

The prompt is the template and nothing else: no epic context, no other task's details, no pasted spec. The spec's Why section is the executor's context.

### Re-dispatch

The same template, with the task's first base SHA, so reviews see the whole task, and one of these blocks beneath it:

| Why | Block |
|-----|-------|
| Stage 1 found a conflict with the epic | `The prior attempt conflicts with the epic:` and the violations |
| The DONE commit is missing, or the tree is dirty | `The prior run returned DONE but the work did not land: <what you found>. Check git log and git status, complete what remains, commit everything, and return the real hash.` |
| Stage 2 raised `[capability]` concerns | `Code review found:` and those concern lines only, then `Explain the fix in the commit message body, not in a comment.` |
| BLOCKED, now resolved | `The prior executor was blocked: <what>. Resolution: <instruction>.` |
| NEEDS_HELP, now answered | `Answer to your question: <answer>.` |
| Validation items need another run | `Run only these items again and replace their entries in EVIDENCE.md: <items>.` |
| The executor stopped without a verdict | `A prior executor stopped without finishing. Check git log and git status, and continue from there.` |

## 4. Handle the Return

Parse the first word. Report lines (`RED:`, `FLAG:`) feed Stage 2 and never change the flow.

### RUNNING

The executor is waiting on a long command. Set the timer `skills/common-patterns/run-contract.md` (Waiting on an executor) describes and move another lane. The verdict comes in a later notification.

### DONE

A spec with a Tests section whose DONE carries no `RED:` line counts as carrying `FLAG: no RED evidence`.

**Stage 1 — the lead's epic-coherence check.** First, that the work landed:

```bash
git -C <worktree> merge-base --is-ancestor <done-hash> HEAD   # exit 0 = landed
git -C <worktree> status --porcelain                          # must print nothing
```

A non-zero exit, a malformed hash included, or any output from `status`, untracked files included, means it did not land: re-dispatch without reading the diff. Otherwise read everything the executor committed:

```bash
git -C <worktree> diff <base-SHA>..HEAD
```

Read it for what the code-reviewer cannot see, because it is never given the epic:
- a violated anti-pattern
- a watered-down requirement
- a contradiction with another task, done or still to come, or with another lane

Any of these: re-dispatch. Do not re-check the task's spec line by line; that is Stage 2. Do write down what the diff raises that the diff cannot settle: a test you cannot tell would have failed before, a caller you cannot see, a value the spec leaves open. Those are Stage-2 questions.

What the boy-scout rule (`skills/common-patterns/prose-style.md`) fixes in a file the spec names is not drift. Opening a file the spec does not name is drift. The same rule sorts everything else a task or a validation turns up: work the ask needs becomes a task in this lane, and the rest is a `Seen, not filed` line on the end page unless it clears the project's intake rule.

**Stage 2 — the code-reviewer's outcome check**, at the depth the spec sets (`skills/common-patterns/pipeline-constants.md`, Review Depth Flag).

Number the questions. Every `FLAG:` line gets at least one that quotes it; Stage 1 adds its own. Ask one thing per question, and only what evidence can settle — "Would `<test>` fail at `<base-SHA>`?", "Which caller reaches `settings.ts:88` with an unscoped session?" — and never state a verdict or a reassurance ("the lead has accepted this", "the suite is already green"): a review is only worth dispatching if it can disagree.

```
Agent tool:
  subagent_type: "hyperpowers:code-reviewer"
  model: "sonnet"    # "opus" if the spec carries `Review: full`
  run_in_background: true
  prompt: |
    Stage-2 review of one task. Depth: <outcome|full>

    Task: <task-id>
    Spec: <the same command the executor was given>
    Worktree: <absolute path>
    Branch: <lane branch>
    Base: <base-SHA>
    Head: <done-hash>
    Environment: <the executor-environment file, or none>

    Executor report:
    <the RED: and FLAG: lines verbatim, or "none">

    Questions from the lead:
    1. <question, or "none">

    Review per your charter (agents/code-reviewer.md) and reply per your
    Stage-2 verdict contract (skills/common-patterns/loop-interfaces.md).
```

Read every `ANSWER` line before acting on the verdict. The lead owns final classification of each concern and may retag it with a one-line bd note (`skills/common-patterns/pipeline-constants.md`, Finding Classification).

- **`[convention]` concerns:** fix them yourself at the worktree now, verify each by grep or read, commit, and record it: `bd update <task-id> --append-notes "Convention concerns lead-fixed: <short list> (<commit hash>)"`. No re-dispatch and no second review.
- **`[capability]` concerns:** re-dispatch with those lines, then review again. On the task's first re-dispatch, promote it: `bd update <task-id> --append-notes "Executor: opus (auto-promoted after Stage 2 [capability] CONCERNS)"`.
- **Both:** fix the convention lines first, then re-dispatch.

**Closing.** Only the lead closes a task, and only two things allow it: a Stage-2 PASS, or a verdict whose every concern was `[convention]` and is now fixed, verified, and recorded. A verdict with any `[capability]` line closes only when a later Stage 2 passes. The Stage-2 round cap (`skills/common-patterns/pipeline-constants.md`, Round Caps) is a hard stop. Then `bd close <task-id>`.

### BLOCKED

- **The spec or the environment is at fault** (wrong path, ambiguous step, missing fixture): resolve it and re-dispatch.
- **First BLOCKED on this task:** promote it as well, with the same kind of note. A BLOCKED return is always a capability signal. A task is promoted once.
- **The approach is broken, or what the remaining tasks assume is false:** hard stop.
- **Two BLOCKED returns on one task, or three different tasks BLOCKED in one lane:** hard stop.

A validation task follows section 5 instead.

When the block shows that an upstream shared plan is wrong (a contract, schema, or interface it asserts), also write a plan-impact notice to the epic's notes (`skills/common-patterns/loop-interfaces.md`). Sessions never edit the shared document.

### NEEDS_HELP

Answer from the epic, the plan, or the code, and re-dispatch. When none of them settles it, the answer you would recommend is a default: number it, record it, and re-dispatch with it (`skills/common-patterns/decision-protocol.md`, Defaults). When every possible answer changes a requirement, it is a hard stop. Never do the work in the lead context.

## 5. Validation

An epic whose change a user or caller can observe has a validation task, last in its tree (`skills/common-patterns/spec-templates.md`, Validation kind). Dispatch it like any other task, with the lane's base on the `Base:` line. Its DONE names the worktree's current HEAD, because it changes no code.

- **Stage 1:** read `EVIDENCE.md`. Every planned item has a before and an after.
- **Stage 2:** the code-reviewer checks the evidence against the spec's items. Add `Evidence: <run directory>/validation/<epic-id>/EVIDENCE.md` to its dispatch.
- **Each `FLAG: defect`** is a `[capability]` gap. Create a fix task (section 7, gap tasks), run it through sections 3 and 4, then re-dispatch the validation task for the affected items. The validation task stays open until a run has no defect left.
- **BLOCKED by its environment:** close it with `bd close <task-id> --reason "not run: <why>"` and record the default. The lane goes on.

## 6. Hard Stops

`skills/common-patterns/decision-protocol.md` (Hard stops) names the only four and how a lane parks. In the gate-state, and on the card the call becomes, say:
- where the lane stands, in system terms
- what failed and what it means for the system
- what remaining work it affects
- one recommendation: replan the remaining tasks, revert and redesign, or continue with named adjustments

Never redesign the plan yourself. Every other lane keeps moving.

## 7. Lane Completion

When `bd list --parent <epic-id> -n 0` returns nothing (it lists every task not closed):

**a. Dispatch the end-of-epic reviewer. MANDATORY.** Per-task review sees one diff at a time; this reviewer caught real gaps on 7 of 7 reworked epics that had passed it.

```
Agent tool:
  subagent_type: "hyperpowers:reviewer"
  run_in_background: true
  prompt: |
    Review the implementation for epic <epic-id>.
    Follow agents/reviewer.md exactly.
    Epic: bd -C <repo holding the epic> show <epic-id> --json | jq -r '.[0] | .title, .design, .notes'

    Worktree: <absolute path>     # one set of three per repo
    Branch: <lane branch>
    Base: <the lane's base SHA>

    Environment: <the executor-environment file, or none>
    Validation evidence: <run directory>/validation/<epic-id>/EVIDENCE.md, or "not run: <why>", or "none planned"
    Report path: <run directory>/reviews/<epic-id>/review-<round>.md
    Delegation: one test-runner per repo, nothing else (agents/reviewer.md Rule 6).
```

It returns one `REVIEW VERDICT:` line. Read the gap entries and Suggestions from the file's `## Implementation Review:` block. Handle a non-compliant return per `skills/common-patterns/report-file-contract.md`; it never counts as a gap round.

**b. GAPS FOUND.** The lead owns final classification, as in Stage 2. Settle any `UNCERTAIN` row of the Evidence Summary with evidence of your own, or treat it as a `[capability]` gap.

- **`[convention]` gaps:** fix, verify each against its entry, commit, and record in the epic's notes: `bd update <epic-id> --append-notes "Convention gaps lead-fixed: <short list> (<commit hash>)"`.
- **`[capability]` gaps — gap tasks:** create a fix task per gap, with a spec per `skills/common-patterns/spec-templates.md`, and link it (`bd dep add <task> <epic-id> --type parent-child`). Run it through sections 3 and 4. When the fix changes something the validation exercised, re-dispatch the validation task for those items.

A round with any `[capability]` gap is reviewed again once everything is fixed. **A round whose gaps were all `[convention]` closes on your fix: go to step c, with no re-review.** The cap on gap rounds is in `skills/common-patterns/pipeline-constants.md` (Round Caps); needing a round beyond it is a hard stop.

**c. Approved.**

1. Persist the completion gate-state, with its `Verdict: APPROVED` marker line, to the epic's notes (`skills/common-patterns/loop-interfaces.md`). Include any plan-impact notice: the implementation departed from an upstream shared plan in a way other services depend on.
2. Record the reviewer's Suggestions in the epic's notes. Not acting on them is a default; they go on the end page. One worth an issue becomes an issue draft there.
3. Run the post-build Architecture Impact Check (`skills/common-patterns/architecture-impact-check.md`, Post-Build Routing). A model update runs at the lane's worktree and is committed on its branch; with no model, the changes go in the lane's entry on the end page.
4. Run `hyperpowers:finishing-a-development-branch` Option 2 for the lane, without its options question. It pushes each repo's branch, opens the MRs, closes the epic, and keeps the worktrees for review rounds. Remove the lane's own stack. Then start any lane that was waiting on this one: its worktrees, then its planner (`skills/common-patterns/run-contract.md`).

Nothing waits on the user here. The one exception is a user who said, at the harvest or with the invocation, that a branch stays local: that lane stops after step 3 with its epic open, and they run `/hyperpowers:finish-branch`.

## 8. Run End

When no lane can move, remove the stacks the run started (`skills/common-patterns/run-contract.md`, What a run starts, it removes). Then build the end page, open it, and apply the block the user pastes back, all per `skills/common-patterns/decision-protocol.md` (Sign-off). The page is the report; print its path and nothing that repeats it.

</the_process>

<examples>

<example>
<scenario>A DONE with a flag, through both stages</scenario>
<code>
Lane A, base a1b2c3d. The executor returns:
"DONE: 3f9a1b2 — Added error handling to auth.ts:validate() and committed.
RED: rejects missing token — expected status 401, received 500
FLAG: auth.ts:52 returns 401 for an expired token too; the spec names only missing tokens"

Stage 1: 3f9a1b2 is in history, the tree is clean, and the diff a1b2c3d..HEAD breaks no
anti-pattern and touches nothing another lane owns.
Stage 2, with the report lines and one question:
  1. FLAG "auth.ts:52 returns 401 for an expired token too" — which callers reach validate()
     with an expired token, and does any test pin the status they get?
It returns:
"PASS
ANSWER 1: one caller, session.ts:30 (refresh path); auth.test.ts:88 asserts 401 — read, not run"

The lead closes the task, adds a ledger line, and dispatches lane A's next.
</code>
</example>

<example>
<scenario>Re-reviewing a round that found only comment wording</scenario>
<code>
REVIEW VERDICT: GAPS FOUND — 2 gaps — report: .../review-1.md
Both gaps are [convention]: a comment that argues with a reviewer, a stale docstring.

Lead: "I changed files after the review, so I'll re-dispatch the reviewer to confirm."
</code>
<why_it_fails>
- The second review reads the whole epic again to confirm two deleted lines. Of 31 rounds like this one, 22 came back approved, 7 found only convention gaps again, and 2 found a capability gap.
- Some epics went round three times on wording and then stopped to ask the user "Ship it?".
</why_it_fails>
<correction>
Cut the comment, fix the docstring, grep both sites, commit, record the fix in the epic's notes, write the gate-state with its marker, and open the MR.
</correction>
</example>

<example>
<scenario>A hard stop in one lane of three</scenario>
<code>
Lane B: three tasks return BLOCKED. They all call /api/v2/tasks, and the live API is still v1
with a different schema.

The lead persists lane B's gate-state, leaves its branch and worktree alone, and drafts the card:
"The sync job was planned against version 2 of the tasks API. Production still runs version 1,
where a task has one owner instead of a list. Example: a task shared by Grace and Henry comes
back with Grace only. (A, recommended) build against version 1 now... (B) wait for version 2..."
Lanes A and C carry on, finish, and open their MRs. Then the end page opens with B's card on it.
</code>
</example>

</examples>

<critical_rules>

1. **Two-stage review on every DONE.** Neither stage is skipped. Fixing a convention finding yourself is what happens after Stage 2, never instead of it.
2. **The end-of-epic reviewer runs on every lane**, and again after any round with a `[capability]` gap.
3. **The lead never implements task work**, and never pastes a spec.
4. **Requirements are immutable, and the plan is not yours to redesign.** Both are hard stops.
5. **Tasks are planned up front.** The only ones created here fix a reviewer gap or a validation defect, or build work the ask needs that the plan missed. SRE review never runs between tasks.
6. **Nothing is dispatched in a main checkout**, and a lane never has two tasks in flight.
7. **A finished lane opens its MR.** It does not wait for the user, for another lane, or for a validation that could not run.

## Common Rationalizations

- "Stage 1 looked fine, I'll skip Stage 2" → Both stages, every DONE.
- "Every task passed review, so the end-of-epic reviewer is redundant" → Per-task review sees one diff at a time. Dispatch it.
- "I can answer this NEEDS_HELP and just do it" → Answer in the re-dispatch.
- "This concern is borderline, I'll call it `[convention]` and save a dispatch" → If the fix touches behavior, it is `[capability]`.
- "This convention fix is growing, but I'm halfway through" → Stop, retag it, dispatch it.
- "I'll promote it, the reviewer raised a concern" → Promotion is for `[capability]` failures only.
- "The executor said it is waiting, so it died" → Of 37 such returns, 26 were followed by a real verdict. Wait for the timer.

</critical_rules>

<verification_checklist>

Before each dispatch:
- [ ] The task has a complete spec, and its dependencies are closed
- [ ] The worktree is on the lane's branch; base SHA recorded
- [ ] The Heavy-Job Gate allows it

After each DONE:
- [ ] The hash is in history and the tree is clean
- [ ] Stage 1 read the whole range; Stage 2 ran at the spec's depth with a question per FLAG
- [ ] Every concern fixed and recorded, or re-dispatched; round cap respected
- [ ] Task closed on one of the two allowed paths; ledger line written

Before a lane's MR:
- [ ] No open tasks; validation ran, or closed as `not run: <why>` with a default recorded
- [ ] Reviewer verdict read from its file; every gap resolved by class; re-reviewed only if a round carried a `[capability]` gap
- [ ] Gate-state with its marker persisted; Suggestions recorded; architecture check run

Before the run ends:
- [ ] Every lane's epic is closed with its MRs open, parked with a gate-state, kept local at the user's word, or waiting on a parked lane
- [ ] Every stack in `LEDGER.md` is removed, or named on the end page with who needs it
- [ ] The end page carries every call, default, parked question, and issue draft, and is open in front of the user

</verification_checklist>

<integration>

**Calls:** agents/executor.md (per task; Sonnet unless promoted) · agents/code-reviewer.md (per task; Opus at full depth) · agents/reviewer.md (per lane) · hyperpowers:ponder (post-build, when a model exists) · hyperpowers:finishing-a-development-branch (Option 2, per lane)

**Called by:** hyperpowers:brainstorming Step 8 · the user, via /hyperpowers:execute-plan

**bd command reference:** `skills/common-patterns/bd-commands.md`

</integration>
