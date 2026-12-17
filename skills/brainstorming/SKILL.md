---
name: brainstorming
description: Use when creating or developing anything, before writing code - refines rough ideas into bd epics with immutable requirements
---

<skill_overview>
Turn a rough idea into a validated design, stored as a bd epic with immutable requirements, and create its complete, verified task tree; executing-plans builds it. Steps 1-4 are the harvest: held with the user, closed by a signed page. Steps 5-8 ask nothing, and their choices are recorded defaults (`skills/common-patterns/decision-protocol.md`).
</skill_overview>

<rigidity_level>
HIGH FREEDOM - The step order is fixed. How you question, research, and present within a step adapts to context.
</rigidity_level>

<when_to_use>
- A new feature or a rough idea, before any code
- An upstream plan document (phase-doc slice) to design into an epic
- One or more leaf epics from preordain, to design and plan
- A tension handed over by /intuition's Resolution Protocol
- You are a planner with a brief: run Steps 5-7 only (`skills/common-patterns/run-contract.md`, Planner brief)

**Don't use for:**
- An epic that already has its complete task tree → hyperpowers:executing-plans
- Fixing bugs → hyperpowers:fixing-bugs
- Standalone refactoring → hyperpowers:refactoring-safely. A refactor that exists to make this epic's change small is a prep-refactor task inside the epic (Step 6b).
</when_to_use>

<the_process>

**Announce:** "I'm using the brainstorming skill."

## Step 1 — Understanding the Idea

**Detect the entry from what the user gave you; never ask which mode this is.**

- **An upstream plan document** (a path or a pasted slice) → ingest it, below.
- **A forge issue** (`#N` or a URL) → read it (`skills/common-patterns/forge-detection.md`, Issues). Its title and body are the ask, and the epic's Provenance cites it.
- **Existing epics with no task tree** → each is a lane. Its Requirements and Settled Decisions are binding; the harvest covers its Open for Design items.
- **Several ideas or issues** → one harvest, one lane each.
- **A resumed epic** → read its notes for the latest GATE STATE block and pick up there. If its Provenance cites a planning-repo file that changed since the recorded SHA, raise a provenance drift flag first (`skills/common-patterns/loop-interfaces.md`, Signal Policy).
- **Just an idea** → go straight to investigating. Never ask for a document or an issue that does not exist.

**Ingesting a document.** Extract everything that binds this work, using the slice sections in `skills/common-patterns/brainstormable-unit.md` where the document follows them. Dependencies and Release Framing bind too: missed sequencing is what later BLOCKED returns trace back to. Record the source path and its commit SHA (`git -C <planning-repo> rev-parse HEAD`), or path and date, flagged unversioned. Then play back the frontier: "Settled by the plan: [...]. Open for this session: [...]." Never re-ask what the document settles.

**Investigate before questioning.** When the topic touches the codebase, dispatch research first and share what you found, with your opinion. Evidence-grounded questions ("passport-config.ts already handles sessions — extend it, or is this a reason to go stateless?") reveal constraints that generic ones miss.

**Question** with AskUserQuestion, in the card shape of `skills/common-patterns/question-format.md`. Record each question, its answer, and what it implies for the requirements or anti-patterns; these become Key Decisions Made in the epic.

**Sizing gate.** Once you have a scope estimate, check it against `skills/common-patterns/pipeline-constants.md` (Sizing Gate). If it fires, offer preordain:

> "This scope looks large for a single epic (~[N] tasks across [M] components). The preordain can decompose it into leaf epics with dependencies, so each epic stays focused. Continue here, or escalate to /preordain?"

The user can override. Record the override in the epic's Design Rationale.

## Step 2 — Exploring Approaches

**Research before proposing:**
- What the codebase already has → `hyperpowers:codebase-investigator`
- A new integration or an unfamiliar library → `hyperpowers:internet-researcher`
- Both → dispatch both in one message

Pass no model override; this is design-tier work. Keep the findings, dead ends included, for the epic. If research turns up nothing, ask the user for direction.

**Propose 2-3 approaches with trade-offs,** the recommended one first, tied to specific findings ("matches the existing pattern at path/to/file.ts").

**Prefer the smallest delta that meets the immutable requirements.** Between two approaches that meet them and the anti-patterns, take the smaller diff and the fewer new concepts. A diff that works around the problem's origin is not the smaller one: the problem stays, and the next epic pays for it. Name the origin now, for the epic's Origin line. If the approach is small only once the current structure changes, name that change too; it becomes a prep-refactor task (Step 6b).

**Read the state of the code the change touches, and propose how much of it to improve on the way.** Ask the investigator for it with the research: in the files the approach names, what is tangled, what has no tests, which defects and dead code sit beside the change. Then propose the side improvements worth making while the lanes are in those files, each named by file and by what changes, or none. Clean code gets none, and so does rough code the change barely touches. Work the ask needs is not a side improvement; it is the ask. The proposal is a call on the harvest page, your recommendation first, and what the user signs is all the side improvement the run does (`skills/common-patterns/prose-style.md`, Boy-Scout Rule).

## Step 3 — Presenting the Design

Present it in sections of 200-300 words, with findings inline, and ask after each whether it looks right: architecture, components, data flow, error handling, testing, validation. When the user changes a requirement, return to Step 1.

**The validation plan.** When a user or a caller will be able to observe the change, propose how an agent will exercise it the way they reach it: the method (a browser walk, requests against a running stack), the persona and data, and what the environment needs, including anything the user must leave ready, such as a connected browser. Check now what is ready. It goes on the harvest page as a card, and Step 6 turns the answer into a task.

**Structural friction.** When the architect is unsure where a responsibility belongs, worries about coupling, says something "feels off", or mentions a shim or a contradicted pattern, offer /intuition; they decide:

> "This sounds like structural friction. /intuition can examine your architecture for tensions before you commit. If you'd like to run it, describe the area, e.g. 'examine the [A]/[B] boundary for tensions'. Continue with the current design, or run /intuition?"

**Shared plans.**
- If the design shows that an upstream plan document is wrong, write a plan-impact notice (`skills/common-patterns/loop-interfaces.md`) to the epic's notes and raise it at the next gate. Sessions never edit the shared document.
- If you discover mid-design that a plan document governs this area, ingest it then (Step 1) and reconcile the design with it.

## Step 4 — Architecture Impact Check

Run the check in `skills/common-patterns/architecture-impact-check.md` against the validated design. Record YES or NO for each question in the epic, and offer /intuition on any YES, as that file says.

### Close the Harvest

1. Create the run directory, or open the one this run has, and write `PLAN.md`: the lanes, the calls and their answers, the defaults so far (`skills/common-patterns/run-contract.md`).
2. Build and open the harvest sign-off page, and wait for the block the user pastes back (`skills/common-patterns/decision-protocol.md`, Sign-off). It says what signing starts. List calls already answered in conversation as settled.
3. Apply the sign-off, create the worktrees, and fill in the lane table.

**This is the last question until the run ends.** With one lane, carry on here. With several, write each lane's brief and dispatch a planner for Steps 5-7 per lane that waits on no other. Copy each planner's defaults into `PLAN.md`, and start a planned lane (Step 8) without waiting for the others.

When the deliverables are prose for agents (Step 6b), there is no run: skip this section, and present the design in the conversation.

## Step 5 — Creating the bd Epic

The epic is the contract: its requirements are immutable, and tasks adapt to them.

- **The lane already has an epic:** fill it in with `bd update <epic-id> --design` and the full template. Its Requirements carry over word for word, its Settled Decisions go under Key Decisions Made, and its Boundaries under Scope Boundaries; the harvest's answers add to them.
- **There is a run:** `bd update <epic-id> --append-notes "Run: <run directory>"`.
- **Anti-patterns are required, each with its reason.** They are what stops a requirement being watered down when a blocker appears.
- **No bare "None" or "N/A".** An empty subsection says "None because [grounded reason]".

```bash
bd create "[Feature Name]" \
  --type epic \
  --priority [0-4] \
  --description "[One-line summary for bd list views]" \
  --design "$(cat <<'EOF'
## Requirements (IMMUTABLE)
[What MUST be true when complete — specific, testable]
- Requirement 1: [concrete requirement]
- Requirement 2: [concrete requirement]

## Success Criteria (MUST ALL BE TRUE)
- [ ] Criterion 1 (objective, testable — e.g., 'Integration tests pass')
- [ ] Criterion 2 (objective, testable)
- [ ] All tests passing
- [ ] Pre-commit hooks passing

## Anti-Patterns (FORBIDDEN)
- ❌ [Pattern] ([reasoning] — e.g., 'NO localStorage tokens (security: httpOnly prevents XSS token theft)')
- ❌ [Pattern] ([reasoning])

## Approach
[2-3 paragraph summary of chosen approach and why it was selected over alternatives]

## Architecture
[Key components, data flow, integration points, affected files]

## Architecture Impact
(Step 4 result — questions per skills/common-patterns/architecture-impact-check.md)

- Q1 new component: [YES/NO]
- Q2 public interface change: [YES/NO]
- Q3 cross-component dependency added/removed: [YES/NO]
- Q4 new request path (2+ components): [YES/NO]
- Q5 responsibility moved: [YES/NO]

Result: [N] YES. /intuition [was offered and run / was offered and deferred / was not offered (0 YES)].

## Provenance
[Source: <planning-repo file> @ <commit SHA>, ingested <date> — or "<path> + <date>, unversioned" for untracked input — or "None because idea-first entry with no governing plan document"]
[Issue: #<N> <title> (<forge>) — the ask this epic executes, which finishing-a-development-branch closes (skills/common-patterns/forge-detection.md, Issues); several epics may cite one issue — or "Issue: none because <reason>"]

## Design Rationale

### Problem
[1-2 sentences: what problem this solves, why the status quo is insufficient]
Origin: [where the problem originates — the site, decision, or missing piece that produces it, so the design targets the cause. When the origin is out of scope: "out of scope here because <reason>; tracked in <forge issue #N or sibling epic bd-id>, or not tracked because <reason>"]

### Research Findings
**Codebase:**
- [file.ts:line] — [what it does, why relevant]
- [pattern discovered, implications]

**External:**
- [API/library] — [key capability or constraint discovered]
- None because [specific reason — e.g., this is a skill-framework refactor with no external dependencies]

### Key Decisions Made

| Question | User Answer | Implication |
|----------|-------------|-------------|
| [Socratic question asked] | [User's response] | [How this shapes requirements or anti-patterns] |

### Approaches Considered

#### 1. [Chosen Approach] (chosen)

**What it is:** [2-3 sentence description]

**Investigation:**
- Researched [X] — found [Y]
- Referenced [file:line] — shows [pattern]

**Pros:**
- [benefit with evidence]

**Cons:**
- [drawback and mitigation]

**Chosen because:** [specific reasoning linking to requirements and codebase patterns]

#### 2. [Rejected Approach A] (rejected)

**What it is:** [2-3 sentence description]

**Why explored:** [what made this seem viable initially]

**Investigation:**
- [what was researched or tried]

**Pros:**
- [benefits it would have had]

**Cons:**
- [fatal flaw or significant drawback]

**REJECTED BECAUSE:** [specific reasoning, linking to anti-patterns or requirements]

**DO NOT REVISIT UNLESS:** [specific condition that would change this decision]

[One such block per rejected approach]

### Scope Boundaries

**In scope:**
- [explicit inclusions]
- Side improvements signed at the harvest: [each, by file and what changes] | none, because [the state of the code that says so]

**Out of scope:**
- [explicit exclusions with reasoning — e.g., "GitHub OAuth: deferred to future epic; single provider is sufficient now"]
- None because [specific reason if nothing is explicitly excluded]

### Open Questions
- [uncertainties to resolve during implementation]
- [decisions deferred to execution phase]
- None because [specific reason if all questions were resolved during brainstorm]
EOF
)"
```

## Step 6 — Decomposition and Task Tree

### 6a — Sizing Gate Re-Check

Only if scope grew since Step 1. If the gate fires, continue with the larger tree and record that as a default, with what grew. The end page carries it as a card.

### 6b — Decomposition Strategy

Decide the split and record it as a default: how many simple and medium tasks, why they are grouped that way, and, for each medium task, the judgment that makes it irreducible.

- **Classification sets spec depth, not model** (`skills/common-patterns/pipeline-constants.md`; examples in `skills/common-patterns/spec-templates.md`). Put design judgment in the spec, so that execution is mechanical where it can be and deliberate where it cannot. For a refactor epic, define the pattern now so that each task applies it.
- **A task over the hard ceiling is split.**
- **Flags** (`pipeline-constants.md`): `Executor: opus` for an irreducibly hard task; `Review: full` for a pattern-setting one, whose code later tasks copy or extend.
- **Prep-refactor task:** the structure change Step 2 named, ahead of the feature task (`spec-templates.md`, Prep-refactor kind).
- **Side improvements:** each one signed at the harvest is a task of its own, or a named line in the Changes of the task already in that file. A fix to a defect carries its test. Nothing signed, nothing added.
- **Validation task:** an epic whose change a user or caller can observe ends with one, blocked by every other task and carrying the plan signed at the harvest (`spec-templates.md`, Validation kind).
- **Prose artifacts:** when the deliverables are skills, agent prompts, or common patterns, the build is author-editor (`hyperpowers:writing-skills`). Create no task tree, skip Steps 7 and 8, and record the choice in the epic's notes as a BUILD MODEL block.

### 6c — Create Complete Task Tree

Create every task now; `pipeline-constants.md` (Complete Task Tree) is the contract.

**Verify before creating.** Check every file, section, and symbol a spec names against the code at the lane's worktree. Use `hyperpowers:codebase-investigator` for structure questions, and Read for the exact sites a Changes or Implementation line will name. Correct the draft to what you found.

**No conditional steps.** Each line is a definite action on a verified target:
- ❌ "Update `index.js` if exists"
- ✅ "Modify `src/index.ts:45`" (verified: exists)

Use the tier's template from `skills/common-patterns/spec-templates.md`:

```bash
bd create "Task N: [Specific Deliverable]" \
  --type feature \
  --priority [match-epic] \
  --description "[One-line summary for bd list views]" \
  --design "$(cat <<'EOF'
[Spec body from the tier's template]
EOF
)"
bd dep add bd-[task] bd-[epic] --type parent-child
bd dep add bd-[task-B] bd-[task-A]    # B runs after A
```

Create the task a prep-refactor names before the prep-refactor itself, so its `Kind:` line carries a real id.

## Step 7 — Batch SRE Review

Required for every tree, however small. It runs once against the full tree, as a fresh blocking subagent: an author is the weakest reviewer of its own tasks. Pass no model override.

```
Agent tool:
  subagent_type: "general-purpose"
  prompt: |
    Load the skill hyperpowers:sre-task-refinement with the Skill tool and
    run its BATCH MODE against epic <epic-id>.
    Inputs: bd show <epic-id>, then bd show each child task, with --json.
    Verify references at: <the lane's worktrees>
    Write your full report to: <run directory>/reviews/<epic-id>/sre-<round>.md
    Spec edits follow the skill's Authority rule.
    Return exactly the one-line verdict per the Report File Contract in
    skills/sre-task-refinement/SKILL.md:
    SRE VERDICT: <APPROVE|NEEDS REVISION|REJECT> — report: <path> — <N> specs updated
```

Parse the verdict word, then read the report file.

- **APPROVE** → Step 8.
- **NEEDS REVISION** → revise, then dispatch a fresh review with the same block. The re-review cap is in `skills/common-patterns/pipeline-constants.md` (Round Caps); needing another round is a hard stop.
  1. The reviewer has already applied its strengthening and trims. Do not re-apply them.
  2. For each structural recommendation (add, split, or reorder tasks; `Executor: opus`; `Review: full`), apply it with bd, or decline it with a reason recorded as a default in the epic's notes. Step 6c's verification applies to a new task.
  3. Only a fresh review returns APPROVE; you never mark the tree approved yourself.
- **REJECT** → a plan-level failure, so a hard stop. Its card carries the report's critical problems; redesign returns to Step 6b or earlier, as the user directs.
- **Non-compliant return** (no parseable verdict line, no file or no `### Batch Verdict` in it, or the two verdicts disagree) → handle per `skills/common-patterns/report-file-contract.md`: one re-dispatch, then park the lane. It never counts as a revision round.

## Step 8 — Start Execution

A planner stops here and returns its lines (`skills/common-patterns/run-contract.md`, Planner brief).

The session holding the run records the tree in `PLAN.md`:

```
[epic-id] — [X] simple, [Y] medium
  [bd-task-id] [simple|medium] — [what this task does]
```

It persists a gate-state to the epic's notes, with the defaults on its Decided line and any plan-impact notices (`skills/common-patterns/loop-interfaces.md`). Then it loads `hyperpowers:executing-plans` with the Skill tool for the lanes that are planned, without asking.

</the_process>

<examples>
`examples.md` holds worked examples of skipped research, an upfront task tree, and missing anti-patterns.
</examples>

<verification_checklist>
Before executing-plans starts (a planner checks only the Plan group):

**Harvest (Steps 1-4):**
- [ ] Approaches rest on research, including a read of the touched code's state; the side-improvement call is on the page; the impact check ran; /intuition was offered on any YES or friction
- [ ] The harvest page is signed and applied; run directory, `PLAN.md`, and worktrees exist

**Plan (Steps 5-7):**
- [ ] The epic has all 8 sections, an Origin line, a reason on every anti-pattern, and no bare "None"
- [ ] Every task is classified, linked to the epic, and names only verified targets; a validation task exists when the change can be observed
- [ ] A fresh batch SRE review returned APPROVE, or the lane is parked
</verification_checklist>

<integration>
**Calls:** codebase-investigator, internet-researcher (Steps 1, 2, 6c); general-purpose planners (Step 4, several lanes); sre-task-refinement (Step 7); executing-plans (Step 8); /intuition, offered at Steps 3 and 4.

**Called by:** new-feature requests, via using-hyper; preordain's leaf epics; /intuition's Resolution Protocol.
</integration>
