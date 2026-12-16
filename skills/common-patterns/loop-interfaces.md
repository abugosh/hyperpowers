# Loop Interfaces

Single source of truth for the artifacts that cross the boundary between a
working session and its governor (the human rotating across parallel lanes
and runs, usually not watching any of them), and between per-repo sessions and a shared planning layer. Skills reference
these formats instead of restating them. Reports read by the governor
follow the Audience Contract in `skills/common-patterns/prose-style.md`.

## Gate-State Block

Emitted whenever a session pauses at a user gate, a lane parks at a hard
stop, or a lane completes (`decision-protocol.md`) — AND persisted to the
epic's bd notes (`bd update <epic-id> --append-notes`; `--notes` replaces
what is there), so a fresh session reconstructs the state from bd alone.
A stalled lane is acceptable only when the stall is visible on return.

Format (three sections, always in this order):

```
GATE STATE (<date>, <context>):
Where we are: <one or two sentences — phase, what is complete, what is in flight>
Decided: <decisions taken since the last gate; each default with its number>
Needs you: <the specific decision(s) or confirmation(s) the gate is waiting on;
  or "nothing — informational" for completion states>
```

Completion gate-states — emitted when the end-of-epic review closes — MUST
additionally include the fixed marker line
`Verdict: APPROVED (end-of-epic reviewer, <date>)`. A round that closed on
the lead's fix of `[convention]` gaps (`pipeline-constants.md`, Round Caps)
writes `Verdict: APPROVED (end-of-epic reviewer, <date>; convention gaps
lead-fixed, <commit hash>)` on one line. The marker is machine-checkable:
finishing-a-development-branch greps the epic's bd notes for
`Verdict: APPROVED (end-of-epic reviewer` before integrating.

Gate questions must be answerable hours later, never only via an expiring
interactive element. In a run, that durable form is the sign-off page
(`decision-protocol.md`, Sign-off); elsewhere it is prose.

The Decided section exists so that decisions made in conversation always
land in bd — a fresh session must never depend on chat history for a
decision's existence.

## Plan-Impact Notice

Emitted when per-repo work invalidates or constrains an assumption in a
shared planning layer (a phase document in a planning repo). Sessions NEVER
write the shared docs — the notice is carried upward and applied by the user.

Persist to bd (epic notes, prefixed `PLAN-IMPACT:`) and include in the
gate-state block's Decided or Needs-you section.

Format:

```
PLAN-IMPACT: <one-line title>
Assumption affected: <what the plan doc asserts, with file/section if known>
What was learned: <the evidence from this repo's work>
Siblings likely affected: <which other services/epics care, or "none known">
Proposed edit: <concrete wording or diff for the planning-repo doc — the
  user applies it at the base view>
```

## Signal Policy (pushed vs pulled)

**Pushed to the user** (surface immediately in the gate-state block, and on
the run's next sign-off page): plan-impact notices, provenance
drift flags (a cited plan doc changed since the epic recorded its SHA),
hard stops, lane-completion gate-states, and disagreement counter-signals
(a session's evidence-backed objection to a decision it is executing —
stated once at the gate; if the governor holds, their call stands and the
objection remains on record in the Decided section). These are drift-tier
or blocking — the costs the governor ranks highest.

**Pulled on demand** (recorded in bd, never volunteered): executor churn
statistics, token burn, and progress rollups. These are noise-tier — bd
holds them for whoever asks.

## Verdict Contracts

Single source for the seven verdict vocabularies in the pipeline, plus the one
non-verdict label that rides beside them (the peek report's `Path:` line, which
never changes a verdict).
Definition sites cite this section; parse sites must match it exactly.

- **Executor → lead** (defined in `agents/executor.md`, parsed by
  executing-plans): final message is exactly one of `DONE: <commit-hash> —
  <summary>`, `BLOCKED: <what failed, attempted, error>`, `NEEDS_HELP:
  <question, attempted, needed>`. One verdict line, no envelope. A DONE
  line may be followed by report lines, each opening with one of two
  words: `RED: <test> — <failure message as read>` (one per test written
  in the RED step; required when the spec has a Tests section) and
  `FLAG: <what and where>`. Report lines
  never feed control flow: the lead parses the first word, reads the DONE
  commit hash from its fixed position immediately after `DONE: `, and
  carries the report lines into the Stage-2 dispatch. Any other text after
  a DONE line is read as a FLAG line, never re-dispatched for format.
  BLOCKED and NEEDS_HELP stay one line and name any landed commit hashes
  in prose when partial commits exist. `RUNNING: <what is pending>, limit
  <minutes>m, log <path>` is an interim line, not a verdict: the lead takes no action on it and waits for
  the verdict (`run-contract.md`, Waiting on an executor).
- **Planner → lead** (brief in `run-contract.md`, dispatched by
  brainstorming): leading line `PLANNED: <epic-id> — <N> tasks`, the tree
  having passed batch SRE review, or `PARKED: <epic-id> — <the hard stop>`,
  its gate-state in the epic's notes. Then one `DEFAULT: <number>: <what was chosen>, over <the alternative>, because <why>`
  line per default taken.
- **Stage-2 code-reviewer → lead** (stated in `agents/code-reviewer.md`,
  dispatched by executing-plans at the depth `pipeline-constants.md` sets —
  Review Depth Flag): leading verdict line `PASS` or
  `CONCERNS: <one-line summary>`, followed by the concern list — one
  line per concern: `[capability|convention] <file>:<line> — <what and
  why>` — exactly one class tag per line, definitions in
  `pipeline-constants.md` (Finding Classification). Its why opens with
  `Contract:`, `Hits:`, or `Maintainer cost:` — which one, per
  `pipeline-constants.md` (Severity Anchor, in-epic paragraph). Then one
  `ANSWER <n>: <answer> — <evidence>` line per numbered question in the
  dispatch, in order, one sentence each; an answer that finds a defect
  also files it as a concern line. No SUGGESTION lines, and never the full structured review:
  the lead's context must not accumulate per-task review bodies.
- **End-of-epic reviewer → lead (completion)** (defined in `agents/reviewer.md`,
  report by file per `report-file-contract.md`): final message is exactly
  one line — `REVIEW VERDICT: <APPROVED|GAPS FOUND> — <N> gaps — report: <path>`.
  The structured verdict — Architect Summary, Tasks Reviewed, Evidence
  Summary, Gaps, Delta Checks — lives in the file at the path; the lead
  parses the verdict word immediately after `REVIEW VERDICT: ` and reads
  the file for the gap entries. Gap entries carry the same
  `[capability]`/`[convention]` tag and the same `Contract:` / `Hits:` /
  `Maintainer cost:` qualifier as Stage 2. A Suggestions section may follow
  the gap list; it never blocks approval.
- **SRE batch reviewer → lead** (defined in `skills/sre-task-refinement/SKILL.md`,
  batch mode, report by file per `report-file-contract.md`; dispatched by
  brainstorming Step 7 and analyzing-test-effectiveness Step 5): final
  message is exactly one line —
  `SRE VERDICT: <APPROVE|NEEDS REVISION|REJECT> — report: <path> — <N> specs updated`.
  The full report lives in the file at the path; the lead parses the verdict
  word immediately after `SRE VERDICT: ` and reads the report file on demand.
  The count covers specs strengthened and specs trimmed.
- **Peek synthesis → user** (derived in `skills/peek/SKILL.md` Step 5 from
  severities anchored in `pipeline-constants.md`, Severity Anchor): the
  review report and the draft comment open with exactly one of
  `Verdict: APPROVE`, `Verdict: APPROVE WITH CHANGES`,
  `Verdict: REQUEST CHANGES`. Derived mechanically after the synthesis
  re-check, over the findings not fixed by review (pipeline-constants.md,
  Peek Fix Carve-out; on runs without the fix path that is
  every surviving finding) — any Critical → REQUEST CHANGES; else any
  Important → APPROVE WITH CHANGES; else APPROVE.
  The lead never hand-picks it.
- **Peek report Path → user** (derived in `skills/peek/SKILL.md` Step 5,
  stated once under the report's Overall Assessment): exactly one of
  `Path: fix in place`, `Path: rework`. `fix in place` — each surviving
  finding is addressed where it stands and the branch's shape holds.
  `rework` — the surviving findings share one cause that has to be
  addressed at its source; fixing them one by one leaves the cause
  standing. Derivation: `rework` only when the lead names one cause shared
  by two or more surviving findings in the Overall Assessment sentences;
  otherwise `fix in place`. Path never changes the verdict, and the label
  never appears in colleague-facing text — the cause sentence may, in plain
  language. The accompanying `Decision:` line names what only the reader
  can decide (a declared reshape to accept or send back, an aim to drop
  from the description), each with the position the run took on it
  (`skills/peek/SKILL.md`, Step 6), or reads `(none)`.
- **Opt disposition → user** (defined in `skills/opt/SKILL.md`, Step 5;
  settled by the lead where the evidence settles it, by the user on the
  rows that step asks): every incoming review finding carries exactly one
  of `FIX NOW`, `FILE FOLLOW-UP`, `DECLINE`, `NEEDS REVIEWER INPUT` in the
  disposition table. `DECLINE` lines always carry written reasoning.
  `FILE FOLLOW-UP` is operator-only: the lead never writes it on an open
  target. A confirmed finding the lead can honestly settle as neither
  `FIX NOW` nor `DECLINE` enters the table as a scope decision — no
  disposition, the cost of fixing it now in its place — and the user
  chooses bring in (`FIX NOW`), defer (`FILE FOLLOW-UP`), or drop
  (`DECLINE`). The one lead-written `FILE FOLLOW-UP` is the merged or
  closed target, where the skill forces it and the issue waits unfiled
  for the user. A row the lead settles is final without a question, and
  dispositions never appear in colleague-facing text.

The vocabularies are deliberately stage-distinct — do not merge them; do
not invent new verdict words at any site. Return lines that carry no verdict
word (peek's RECON and lens lines, the intuition and test-audit lines) are
registered in `report-file-contract.md`, not here.
