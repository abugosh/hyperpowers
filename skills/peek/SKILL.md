---
name: peek
description: "Use when reviewing a colleague's branch, MR, or PR ('review this branch', 'review this MR', 'review this PR') — deep parallel-lens review (code, architecture, aimed-vs-achieved) with no bd spec required, running without a question from `/peek` through delivery: a report that opens with a verdict (APPROVE / APPROVE WITH CHANGES / REQUEST CHANGES) and weights the MR's prior review, then mechanical fixes pushed, a comment posted, and — when the verdict clears and the caller is not the author — a forge approval, with the report saved to a local file; words with the invocation ('report only', 'no fixes', 'no approval') narrow what goes out."
---

<skill_overview>
Review someone else's branch, MR, or PR with no bd spec: establish what it claims, judge it through three parallel lenses, synthesize one aimed-versus-achieved report, and deliver fixes, a comment, and an approval. The run asks nothing between `/peek` and its closing lines. The report says what is going out and why, and a saved copy is there to read afterwards.

The review protocol (mode charters, evidence rules, return contracts) lives in `agents/peek.md`. This skill wires the flow and never restates it.
</skill_overview>

<rigidity_level>
MEDIUM FREEDOM — the 8 steps run in order, every time, whatever the size of the diff or the state of CI. The run has two holds (no stated aim at all, Step 3; a lens failing twice, Step 4) and no others. Judgment within a lens and during synthesis adapts to the branch.
</rigidity_level>

<when_to_use>
- Reviewing a colleague's branch, MR, or PR on demand, before approving, merging, or commenting

**Don't use for:**
- Re-verifying a completed epic against its bd spec → `hyperpowers:review-implementation`
- Your own in-flight epic work → `hyperpowers:executing-plans` already reviews it
</when_to_use>

<the_process>

## Step 1: Resolve Target

Parse the `/peek` argument:
- MR/PR URL → forge and number from the URL shape
- Bare number → the current repo's MR/PR at that number
- Branch name → that branch
- No argument → the current branch (`git branch --show-current`)

Record anything the user says, with the invocation or while the run is working, that narrows what goes out (`report only`, `no fixes`, `no comment`, `no approval`, in whatever words). Step 6 applies it. Narrowing only removes.

Run the Detection idiom in `skills/common-patterns/forge-detection.md` and state which rung of its Degradation ladder is in force.

## Step 2: Worktree Setup

- **Remote target** (an MR/PR, or a branch that resolves on the remote): `git fetch origin <source-branch>`, then `git worktree add --detach <tmp-path> FETCH_HEAD`.
- **Local target** (no remote, the fetch fails, a local-only branch, or the current branch): `git worktree add --detach <tmp-path> <branch>`. The current branch always uses its local ref, even when the remote has one of the same name: local commits may be ahead.

`--detach` is required: git refuses a worktree for a branch that is already checked out. If neither a fetch nor a local ref resolves the target, abort with a clear message before creating anything.

Use a unique path under the system temp dir. Resolve the base ref with `forge-detection.md` (Base branch). Create the report directory `<run-dir>`, at `<scratchpad>/peek-<run-id>/`; it outlives the worktree.

Record:

- **Worktree path**, **report directory**, and **target kind** (remote or local).
- **Reviewed tip** — `git -C <tmp-path> rev-parse HEAD`, taken as soon as the worktree exists. Reverted fixes reset to it, and it is the marker SHA whenever no fix is delivered.
- **Checkout state** (local targets) — `git worktree list --porcelain | grep -F "branch refs/heads/<branch>"` in the target repo. A hit means a worktree holds that branch, and its ref must not move.
- **Delivery remote** (remote targets) — `git ls-remote --exit-code --heads origin <source-branch>`. A miss means a cross-fork MR: you can read it and cannot push to it.
- **Suite command** — the repo's standard test runner at the worktree, or none.

**The fix path** is available for a remote target whose branch is on `origin`, and for a local target whose branch is checked out nowhere. Every other target (the current branch, a cross-fork MR) is review-only. The user's own checkout is never touched.

## Step 3: RECON Dispatch

```
Agent tool:
  subagent_type: "hyperpowers:peek"
  model: "sonnet"    # the only model override in this skill
  prompt: |
    Mode: RECON
    Target: <branch> -> <base ref>
    Worktree path: <tmp-path>
    Forge: <gh | glab | none> at rung <1 | 2 | 3>
    Report path: <run-dir>/recon.md
```

Blocking. Check the return per the receiving rules in `skills/common-patterns/report-file-contract.md`, then read Stated Aims, Surprises, and Prior Review from the file. A doubt about an aim does not stop the run; the Calls line names the aims it rested on (Step 5).

From here until the report, print nothing.

**Hold when Stated Aims reads `(none)`.** Ask the user for the aim in one AskUserQuestion (`skills/common-patterns/question-format.md`; an expired box is not an answer) and carry the reply as the stated aims.

## Step 4: Parallel Lens Dispatch

One message, three blocking Agent calls to `hyperpowers:peek`, in modes CODE, ARCHITECTURE, and DELIVERY. Pass no `model`: the lenses inherit the session's, because review depth is the product.

Every prompt carries the mode, `Target: <branch> -> <base ref>`, the worktree path, the forge rung, its own report path (`<run-dir>/code.md`, `architecture.md`, or `delivery.md`), and RECON's stated aims, change inventory, and Prior Review block verbatim. In addition:
- **ARCHITECTURE and DELIVERY:** RECON's Surprises block, verbatim.
- **CODE:** the suite command from Step 2, or that none was detected.

Check each return per `skills/common-patterns/report-file-contract.md`. Re-dispatch a non-compliant lens once, alone, with the same prompt and path; the compliant files stand. **If the same lens fails again, hold:** show the user the partial file and ask how to proceed. Never synthesize without a lens unless the user says to, and then name the gap in Coverage.

## Step 5: Synthesis (Lead)

Read the four report files in full. Text a lens put in chat, and the counts on the return lines, are not inputs. Then, in this order:

**1. Route and dedup.** Move each `[out-of-lane: <LENS>]` line into that lens's findings. Same file:line and same defect is one finding, at the highest severity.

**2. Re-check.** Apply these moves. Each is visible in the report, by its marker where it has one. "Filled" is in the Severity Anchor's terms (`skills/common-patterns/pipeline-constants.md`). Never fill in a line the lens left out.

| Found | Move | Marker |
|-------|------|--------|
| Critical without a filled `Trigger:` or `Consequence:`, `Hits:` filled | Important | `[downgraded: no consequence named]` |
| The same, `Hits:` not filled | Suggestion | `[downgraded: no consequence named; no hit named]` |
| `[convention]` Critical, `Hits:` filled | Important | `[downgraded: convention]` |
| The same, `Hits:` not filled | Suggestion | `[downgraded: convention; no hit named]` |
| Important, `Hits:` not filled | Suggestion, keeping any `Maintainer cost:` line | `[downgraded: no hit named]` |
| Aim finding more severe than its table row supports | The row's severity | `[downgraded: aim partial]` |
| Suggestion that asks for no change (`agents/peek.md`, Shared Rule 10), with a real uncertainty | Questions for the Author | `[moved: no change asked]` |
| The same, with none | Dropped | named on a one-line `Dropped:` note ending Findings |
| Previously-reviewed finding without `Prior review:` | Questions for the Author | — |
| Aims-table row `missing` with no delivery-class Critical | File one, Trigger and Consequence from the row and the aim | `[lead-added: aim missing]` |
| Stance reshapes, `Declared by: none`, with no structural-class Critical | File one, Trigger and Consequence from the Stance reasoning | `[lead-added: undeclared reshape]` |

A Critical you file has no `Hits:` or `Maintainer cost:` line, and is not demoted for that. A finding missing Scope is delta. One missing Class gets its class from you.

**3. Re-review.** When RECON's `Prior peeks:` line reads anything but `(none)`, every Important that remains becomes a Suggestion marked `[downgraded: re-review]`, keeping its `Hits:` line. On an MR already reviewed, requiring a fix for anything below Critical restarts the review it was meant to finish: the push drops the approval, and the next review reads the new code and finds new Importants.

**4. Fix-eligibility.** Mark `[fix-proposed]` each finding that `skills/common-patterns/pipeline-constants.md` (Peek Fix Carve-out) makes eligible. A Critical never is, however obvious its fix. Skip this when the fix path is unavailable. Nothing is edited yet.

**5. Verdict, Path, Decision, Calls.**
- **Verdict** and **Path** are derived, never picked, per `skills/common-patterns/loop-interfaces.md` (Verdict Contracts). The report carries the verdict over every surviving finding, since nothing is fixed yet.
- **Decision** names what only the reader can decide (a declared reshape to accept or send back, an aim to drop from the description), each with the position Step 6 takes, or `(none)`.
- **Calls made without you** is one line naming what the review rested on: the aims by count and source, naming any drawn from a commit message or a thread; each Surprise left undeclared; whether the suite ran, with its result or why not; the Prior Review as read. Nothing else goes on it, and it does not restate the aims.

**6. Assemble** the report for the reader in `skills/common-patterns/prose-style.md` (Audience Contract). Every finding appears at its true severity whoever the author is.

```
## Peek Review: <branch> -> <base>

**Verdict: <APPROVE | APPROVE WITH CHANGES | REQUEST CHANGES>** — [one sentence, architect altitude: for REQUEST CHANGES or APPROVE WITH CHANGES the consequence that decides it; for APPROVE the system change that ships]

### What This Branch Does
[At most 6 sentences, architect altitude, role-based plain language: what the branch changes in
system terms (components/areas touched, contracts or behavior affected, magnitude) and what
that means for the system — no file:line, no lens names, no internal vocabulary] + RECON's
area-grouped Change Inventory rendered as a short list + one line of review history (who
approved and at what point; prior peeks)

### Aimed vs Achieved
[At most 4 sentences, top layer per the Audience Contract] + DELIVERY's per-aim table + Undeclared Changes

### Prior Peek Findings
[DELIVERY's closure list; omit this section when Prior Review lists no prior peeks]

### Overall Assessment
[At most 4 sentences, top layer per the Audience Contract: ARCHITECTURE's stance
(fits/fights/reshapes) stated as a system consequence, never as a lens citation; when
findings share a cause, that cause named here. Describes the system, never grades the
work — no quality, effort, or diligence words in either direction (prose-style.md,
Human-Facing Prose Baseline)]
Path: fix in place | rework   [exactly one, per loop-interfaces.md, Verdict Contracts]
Decision: [what only the reader can decide, each with the position this run takes on it; or (none)]
Calls made without you: [aims: count and sources, any commit- or thread-sourced aim named; surprises left undeclared; suite ran / did not, why; prior review as read]
Going out: [written at Step 6 — fixes: which findings, or none and why; the comment; the approval: given | held, with the reason | not available, with the reason; anything the invocation narrowed away]

### Findings
[evidence layer — Critical, then Important, then Suggestions — each with severity, class, scope, file:line, evidence, suggested direction, and any downgrade marker; `- (none)` when the lenses returned none]
[findings the lead can resolve at the worktree carry a trailing `[fix-proposed]` mark — Step 7 applies them; the mark is not work already done]

### Questions for the Author
[evidence layer — merged from all lenses, deduped; entries marked `[out-of-lane: <LENS>]` are routed into the owning
lens's Findings during this synthesis step instead — see agents/peek.md Shared Rule 3 for the marker; `- (none)` when empty]

### Coverage
[evidence layer — union of all four lenses' Coverage blocks; anything unreviewed listed explicitly, never silently dropped]
```

**7. Self-check.** Reread the top layer (verdict sentence, What This Branch Does, the Aimed vs Achieved narrative, Overall Assessment) against the grading-word list in `skills/common-patterns/prose-style.md`. Replace each hit with the evidence behind it, or delete it. An APPROVE with no findings is a short report; add nothing to make it look reviewed.

## Step 6: Election (Lead)

You decide what leaves the run. The user is not asked, whether or not anyone is watching: the report states the election, and Step 7 delivers it.

First run the identity read and the target read (`skills/common-patterns/forge-detection.md`, Identity and Read commands: state, author, number).

- **Fixes:** every `[fix-proposed]` finding. That the author is mid-rebase, or that a push makes the user a commit author, is no reason to hold one; the user has `no fixes` for that.
- **The comment:** always.
- **The approval** is available when all of these hold: the verdict is `APPROVE` or `APPROVE WITH CHANGES`; rung 1; the target is open; the caller is not its author (even where GitLab would allow it); and the caller has not already approved (C14, C15). Elect it unless the review found a reason for it to wait:
  - the forge would discard it before the merge (the project resets approvals on a push and the findings require one, or a rebase or force-push is pending), or
  - the merge is held on something outside this review that the approval would release (a merge order, a freeze).

  With no such reason to name, it goes out. An Important by itself is not one: the author fixes it and self-certifies.
- **Decision items:** each gets a position, which the comment carries as the review's ask. A declared reshape stands as declared. Anything else takes the direction the evidence supports, or goes to the author as an open question when the evidence does not settle it. An item is also an open question when a position would grant what only the user can (an exception, a waiver, a sign-off), commit the user to work, or remove or demote a finding.

Then apply the narrowing from Step 1. `report only` removes all three. `no comment` removes the approval too, because the comment carries the marker that records it.

Write the election on the `Going out:` line and each position on the `Decision:` line, with the reason for anything held, left open, or narrowed away.

**Save the report** with the Write tool to `~/.hyperpowers/peek/<YYYY-MM-DD>-<repo>-<number or branch>-<reviewed tip, 8 characters>.md` (a `/` in a branch name becomes `-`). Its first line names the target, the reviewed tip, and the date; the report follows as printed. Never write under `~/.hyperpowers/` from the shell, `mkdir` included: that path waits on a permission prompt, and the Write tool creates the directory itself.

Then print the report and go to Step 7, or to Step 8 when nothing was elected.

## Step 7: Delivery

What Step 6 elected goes out with no confirmation, in this order: fixes, comment, approval. Print nothing until the closing lines.

**Fixes.** At the worktree, under the Peek Fix Carve-out (`skills/common-patterns/pipeline-constants.md`):

1. One commit per finding, `[convention]` first. The subject is imperative, 60 characters or fewer; the body is exactly `Applied during review; details in the review comment.`; no plugin vocabulary. A fix to a comment cuts or deletes it, never extends it.
2. For `[capability]` fixes, dispatch `hyperpowers:test-runner` at the worktree on the suite command. If it is red, cannot run, or does not exist, reset those commits.
3. A fix that turns out to need judgment was never eligible: reset it.
4. Deliver.
   - Remote target: `git -C <tmp-path> push origin HEAD:<source-branch>`.
   - Local target: `git -C <target-repo> update-ref refs/heads/<branch> <new-sha> <reviewed-tip>`.
   - Never force-push, amend, squash, or rebase.
5. Derive the verdict again over the findings not fixed.

A reset fix returns to the comment as an ordinary finding at its original severity, and the run continues.

**The comment.** At most one leaves a run, written after the fixes have landed or been reset. Professional, direct, readable in under a minute, with no internal vocabulary, no restated report sections, and no Coverage (`skills/common-patterns/prose-style.md`). In order:

1. The report's `Verdict:` line, its one sentence included, both as they stand after the fixes.
2. The follow-up line:
   - any Critical: "The items marked Critical need a fix and a re-review; the Important items need a fix you verify yourself, no re-review." (drop the second clause when there is no Important)
   - Importants only: "Fix the Important items and merge; no re-review is needed."
   - Suggestions only: "Nothing blocks merge; the suggestions are yours to take or leave."
   - no findings: "Nothing blocks merge."
3. When fixes were delivered, a short `Fixed directly (N commits pushed)` list in the author's language.
4. The findings, the Decision positions as asks or open questions, and the questions.
5. `<!-- peek: <sha> -->`, the tip the author's branch carries when the run ends: the post-fix tip when fixes were delivered, otherwise the reviewed tip. The next RECON matches on it.

Post it with the Write commands in `forge-detection.md` (C2 on GitLab). At rung 2 or 3, hand over the same text, marker included, as copy-paste.

**The approval.** Only once the comment is out, confirm the branch still carries the marker's tip (`git ls-remote --heads origin <source-branch>`). If it moved, withdraw the approval and say so. Otherwise approve with the Approve command in `forge-detection.md`, on GitLab with `--sha <marker tip>`.

**When something fails** (a rejected push, an `update-ref` refused because the branch moved, a forge refusing the comment or the approval), report the tool's output verbatim. Never retry it or work around it. What was delivered stays; what was not stays undone, and undelivered fixes go back to being findings, under the verdict and marker that match.

**Closing lines.** One line per thing that went out: the push (branch and new tip), the comment (its URL, or at rung 2/3 the copy-paste text itself), the approval (the MR/PR URL). One line per elected thing that did not go out, with why. Last, the saved report's path. No recap. Add the same lines to the saved report under `### Delivered` with the Edit tool, replacing the file's last line with itself plus the section.

## Step 8: Cleanup

```
git worktree remove <tmp-path> --force
git worktree prune
```

Every path ends here, including an abort, a failed dispatch, and a run that elected nothing. The forced removal also discards any fix commit that was not delivered.

</the_process>

<verification_checklist>
Before the report is printed:
- [ ] All four report files read; every re-check move carries its marker; on a re-review no Important remains
- [ ] The report opens with the derived `Verdict:` line, carries `Path:`, `Decision:`, Calls, and `Going out:`, and ends with Coverage
- [ ] The only questions asked were the two holds; the report is saved

Before the run ends:
- [ ] Only what was elected went out, in order, and the marker names the tip the branch carries
- [ ] Closing lines printed and added to the saved report; worktree removed
</verification_checklist>

<integration>
**Calls:** the `hyperpowers:peek` agent (RECON, then three lenses); `hyperpowers:test-runner` (by the CODE lens, and by the lead before delivering a `[capability]` fix).

**Called by:** the user, via `/hyperpowers:peek`.
</integration>
