---
name: brainstorming
description: Use when creating or developing anything, before writing code - refines rough ideas into bd epics with immutable requirements
---

<skill_overview>
Turn rough ideas into validated designs stored as bd epics with immutable requirements, and create the complete, verified task tree; executing-plans runs it. Steps 1-4 are the harvest, held with the user and closed by a sign-off page; Steps 5-8 ask nothing, and their choices are recorded defaults (`skills/common-patterns/decision-protocol.md`).
</skill_overview>

<rigidity_level>
HIGH FREEDOM - The 8-step order is fixed, but Socratic questioning within steps adapts to context.
</rigidity_level>

<quick_reference>
| Step | Action | Deliverable |
|------|--------|-------------|
| 1 | Detect entry (doc/idea/existing epic/resume); investigate first; evidence-grounded questions (AskUserQuestion); evaluate sizing gate | Understanding grounded in findings; escalation offer if gate fires |
| 2 | Research codebase and external patterns; propose 2-3 approaches; smallest delta that meets the requirements | Recommended option with trade-offs documented |
| 3 | Present design in sections (200-300 words each); friction detection | Validated architecture; /intuition offered if friction detected |
| 4 | Architecture Impact Check (5 structural questions); close the harvest | Impact recorded in epic; /intuition offered if any YES; run directory, signed harvest page, worktrees |
| 5 | Create bd epic with IMMUTABLE requirements, or fill in the existing one | Epic with 8 top-level sections (incl. Provenance) and anti-patterns |
| 6 | Re-check sizing gate if scope grew; record the decomposition; create complete task tree | All tasks planned upfront with simple/medium classification (spec depth), a validation task when the change can be observed |
| 7 | Dispatch fresh subagent for SRE batch review of full task tree | Refined task tree ready for handoff; non-APPROVE verdicts loop to the cap (`pipeline-constants.md`) or park the lane |
| 8 | Record the plan and start executing-plans | The run moves on with no question |
</quick_reference>

<when_to_use>
- User describes new feature to implement
- User has rough idea that needs refinement
- An upstream plan document (phase-doc slice) needs designing into an epic — provide it and Step 1 ingests it as a second entry (slice shape: `skills/common-patterns/brainstormable-unit.md`)
- About to write code without clear requirements
- Need to explore approaches before committing
- Requirements exist but architecture unclear
- /intuition Resolution Protocol routes here with a tension as context
- A leaf epic from preordain, or several, needs designing and planning
- You are a planner with a brief: run Steps 5-7 only (`skills/common-patterns/run-contract.md`, Planner brief)

**Don't use for:**
- Executing existing plans (use hyperpowers:executing-plans)
- Fixing bugs (use hyperpowers:fixing-bugs)
- Standalone refactoring (use hyperpowers:refactoring-safely) — a refactor that exists to make this epic's feature change small is a prep-refactor task inside the epic (Step 6b)
- An epic that already has its complete task tree (use hyperpowers:executing-plans)
</when_to_use>

<the_process>

**Announce:** "I'm using the brainstorming skill."

---

## Step 1 — Understanding the Idea

**Entry detection (automatic — never interrogate about mode):**
- The user provided an upstream plan document (a path into a planning-repo checkout, or a pasted slice) → run **Ingestion** below, then question only what it leaves open.
- No document → **idea-first** entry, fully supported: proceed directly to investigation and questioning. Nothing ever asks for a doc that doesn't exist.
- The user named a forge issue (`#N` or a URL) → read it (`skills/common-patterns/forge-detection.md`, Issues); its title and body are the ask, and the epic's Provenance cites it on the Issue line. An epic needs no issue — nothing asks for one that doesn't exist.
- The user named one or more existing epics with no task tree (preordain's leaf epics) → each is a lane. Read its design: Requirements and Settled Decisions are binding and never re-asked; the harvest covers its Open for Design items. Step 5 fills that epic in.
- Several ideas or issues at once → one harvest covers them all, one lane each.
- Resuming an epic whose design carries a Provenance section → verify the cited planning-repo file's current state first; if it changed since the recorded SHA, surface a provenance drift flag (signal policy: `skills/common-patterns/loop-interfaces.md`) before continuing. On any resume, also read the epic's bd notes for the latest GATE STATE block and pick up from the state it records.

**Ingestion (document provided):**
Read the document. Extract what binds this work — using the slice sections in `skills/common-patterns/brainstormable-unit.md` where the doc follows them (Deliverable & Requirements, Contracts, Dependencies, Boundaries, Settled Decisions, Open for Design, Release Framing) and best judgment where it doesn't. Dependencies and Release Framing carry binding constraints too — sequencing and release-ordering are exactly what mid-execution BLOCKED returns trace back to. Record provenance at ingest: source file path plus its commit SHA (`git -C <planning-repo> rev-parse HEAD`); for untracked or unversioned input, fall back to path + date, flagged unversioned. Then play back the settled/open frontier: "Settled by the plan: [...]. Open for this session: [...]." **Never re-ask what the document settles** — the question round below covers only its Open-for-design items. Several epics may cite the same slice.

**Investigate before questioning.** When the topic touches the codebase, dispatch research agents FIRST — before the first question — and share what you find. Bring information, offer an opinion, then ask: evidence-grounded questions ("passport-config.ts already handles sessions — extend it, or is this an excuse to go stateless?") reveal the hidden constraints that generic questions miss. Do not open with an interrogation.

**Questioning:** follow `skills/common-patterns/question-format.md`: every question is a card (setting, example, options with their cost, recommendation), and an expired box is not an answer.

**As each question is answered, record in "Key Decisions Made":**
- Question asked
- User's answer
- Implication for requirements or anti-patterns

**Sizing gate — evaluate now:**

With a scope estimate in hand from the questions above, check the thresholds in `skills/common-patterns/pipeline-constants.md`. If any fire, offer escalation to preordain:

> "This scope looks large for a single epic (~[N] tasks across [M] components). The preordain can decompose it into leaf epics with dependencies, so each epic stays focused. Continue here, or escalate to /preordain?"

This is a gate the user can override — not a hard block. If the user says "proceed anyway," continue to Step 2 and note the override for the epic's Design Rationale once created (Step 5); the task tree created in Step 6 must reflect the overridden scope.

---

## Step 2 — Exploring Approaches

**Research first, propose second.** Never propose an approach before researching what already exists.

**When to dispatch which agent:**
- Similar feature exists in the codebase → dispatch `hyperpowers:codebase-investigator`
- New integration or unfamiliar library → dispatch `hyperpowers:internet-researcher`
- Both apply → dispatch both in a single message (they run in parallel)

Research dispatches inherit the session model — this is design-tier investigation; do not pass a cheaper model override.

**Capture research findings** as you go: file paths/patterns from codebase, API capabilities/constraints from external sources, dead-end paths (what was explored, why abandoned).

**Propose 2-3 approaches with trade-offs.** Lead with the recommended option and link the recommendation to specific findings (e.g., "matches existing pattern at path/to/file.ts").

**Smallest delta that meets the immutable requirements is a selection criterion.** Tie-break: when two approaches meet the requirements and the anti-patterns, prefer the smaller diff and the fewer new concepts. A diff that works around the problem's origin rather than changing it is not the smaller one: the class of problem stays and the next epic pays for it. Name the origin now; Step 5 records it on the Origin line. When the recommended approach is small only once the current structure changes, name that structure change now; Step 6b turns it into a prep-refactor task.

---

## Step 3 — Presenting the Design

**Once approach is chosen, present design in 200-300 word sections:**
- Ask after each section: "Does this look right so far?"
- Cover in order: architecture, components, data flow, error handling, testing, validation
- Show research findings inline (e.g., "auth/passport-config.ts already does X")
- Be ready to go back and clarify any section

**The validation plan.** When a user or a caller will be able to observe the change, propose how an agent will exercise it the way they reach it: the method (a browser walk, requests against a running stack), the persona and data, and what the environment needs, including anything the user must leave ready, such as a connected browser. Check now what is ready. It goes on the harvest page as a card, and Step 6c turns the answer into a task (`skills/common-patterns/spec-templates.md`, Validation kind).

**Design-time friction detection.** If the architect expresses structural friction during design — uncertainty about where responsibility belongs, coupling concerns, "feels off" comments, difficulty deciding between two component boundaries, mention of a "shim" or pattern contradiction — offer /intuition explicitly. Do NOT auto-redirect; the architect decides.

**Plan-impact detection.** If design work reveals that an assumption from an upstream shared plan document is wrong or must change (a contract shape, a sibling-service boundary, a sequencing constraint), emit a plan-impact notice (format: `skills/common-patterns/loop-interfaces.md`) into the epic's bd notes and surface it at the next gate — the user carries it to the planning repo; sessions never write the shared docs.

**Late binding.** If an idea-first session discovers mid-design that a shared plan document governs this area, ingest the relevant slice then: extract its binding constraints, record provenance (file + commit SHA, as in Step 1's ingestion block), and reconcile the design with the document's settled decisions before proceeding.

Suggested phrasing: *"This sounds like structural friction. /intuition can examine your architecture for tensions before you commit. If you'd like to run it, pass prose focus describing the area — e.g., 'examine the [A]/[B] boundary for tensions' — so /intuition can target evidence gathering. Continue with current design, or run /intuition?"*

---

## Step 4 — Architecture Impact Check

After the design is validated, run the Architecture Impact Check against the designed solution. The 5 questions, recording rule, and routing live in `skills/common-patterns/architecture-impact-check.md` — do not restate them. Record YES/NO for each in the epic's Architecture Impact section (Step 5 template); if 1+ YES, offer /intuition per that file's routing.

### Close the Harvest

1. Create the run directory, or open the one this run already has, and write `PLAN.md`: the lanes, the calls and their answers, the defaults so far (`skills/common-patterns/run-contract.md`).
2. Build and open the harvest sign-off page, and wait for the block the user pastes back (`skills/common-patterns/decision-protocol.md`, Sign-off). It says what signing starts. Calls already answered in this conversation are listed as settled, not asked again.
3. Apply the sign-off, create the worktrees, and fill in the lane table.

**This is the last question until the run ends.** With several lanes, write each lane's brief and dispatch a planner for Steps 5-7 per lane that waits on no other; with one, carry on here. Copy each planner's defaults into `PLAN.md`, and start a planned lane (Step 8) without waiting for the others.

When the deliverables are prose for agents (Step 6b, Prose artifacts) there is no run: skip this section, and present the design in the conversation.

---

## Step 5 — Creating the bd Epic

After the harvest is signed, create the epic as an immutable contract.

**When the lane already has an epic,** fill it in instead of creating one: `bd update <epic-id> --design` with the full template below. Its Requirements carry over word for word, its Settled Decisions go under Key Decisions Made, and its Boundaries under Scope Boundaries; the harvest's answers add to them.

When there is a run, record it: `bd update <epic-id> --append-notes "Run: <run directory>"`.

**Anti-patterns section is required.** It prevents watering down requirements when blockers occur. Always include reasoning.

**Example anti-patterns:**
- ❌ NO localStorage tokens (security: httpOnly prevents XSS token theft)
- ❌ NO new user model (consistency: must integrate with existing db/models/user.ts)
- ❌ NO mocking OAuth in integration tests (validation: defeats purpose of testing real flow)

**Create the epic:**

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

#### 3. [Rejected Approach B] (rejected, if applicable)

**What it is:** [2-3 sentence description]

**Why explored:** [what made this seem viable]

**Investigation:**
- [what was researched]

**Pros:**
- [benefits it would have had]

**Cons:**
- [fatal flaw]

**REJECTED BECAUSE:** [specific reasoning]

**DO NOT REVISIT UNLESS:** [specific condition]

### Scope Boundaries

**In scope:**
- [explicit inclusions]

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

**Every subsection that could reasonably be empty MUST have a "None because [grounded reason]" entry.** Bare "None" or "N/A" is forbidden — it enables skip-thinking rationalization.

---

## Step 6 — Sizing Gate, Decomposition Strategy, Then Complete Task Tree

### 6a — Sizing Gate Re-Check

The sizing gate was already evaluated at Step 1 exit (thresholds in `skills/common-patterns/pipeline-constants.md`). Re-run it now only if scope grew past that Step 1 estimate during design (Steps 2-5) — e.g., research or design surfaced additional components or tasks. If scope did not grow, proceed directly to 6b.

If a re-check fires, continue with the larger tree and record that as a default, with what grew. The end page carries it as a card.

---

### 6b — Decomposition Strategy

Before creating any task, decide the split and record it as a default (`skills/common-patterns/decision-protocol.md`):

- How many simple and medium tasks
- The split rationale (e.g., "grouped by file group: X tasks for config files, Y tasks for core logic")
- For each medium task, the judgment or design decision that makes it irreducibly complex

**Classification determines spec depth.** All executors run on Sonnet regardless of classification. Classification sets spec depth, not model — promotion to Opus happens only via the `Executor: opus` flag (`skills/common-patterns/pipeline-constants.md`). Simple tasks need only Goal, Why, Changes, and Verification — the spec is concise because the work is mechanical. Medium tasks require fuller specs with Context, Implementation steps, Tests, and Boundaries — the spec is detailed because the executor must make judgment calls.

For refactor epics: define the pattern during planning so each executor task is a mechanical application of that pattern (simple spec). For new features: extract design judgment into the spec (medium spec) so execution becomes deliberate.

**Prep-refactor tasks.** When Step 2 found that the chosen approach is small only once the current structure changes, make that change its own task ahead of the feature task, carrying the prep-refactor kind (`skills/common-patterns/spec-templates.md`, Prep-refactor kind).

**Prose artifacts.** When the epic's deliverables are skills, agent prompts, or common patterns, the build is author-editor per `hyperpowers:writing-skills`: no task tree is created beyond the epic design, Steps 7 and 8 do not run, and the epic's bd notes record that choice as a BUILD MODEL block.

**Hard ceiling: see `skills/common-patterns/pipeline-constants.md`. No exceptions.** Tasks estimated over the ceiling must be split.

**Validation task.** An epic whose change a user or caller can observe ends with one, blocked in bd by every other task and carrying the plan signed at the harvest (`skills/common-patterns/spec-templates.md`, Validation kind).

---

### 6c — Create Complete Task Tree

Create ALL tasks for the epic upfront — the handoff contract this step must satisfy is defined in `skills/common-patterns/pipeline-constants.md` (Complete Task Tree). Every task must be classified as **simple** or **medium** (time bands defined in the same file) and linked to the epic.

**Pre-create verification (MANDATORY):** Before any task is created in bd, verify every file, section, and symbol its spec references against the code at the lane's worktree — for each drafted task:

- **Broad structure questions** (does a pattern already exist, what's the shape of a directory, is a dependency present) → dispatch `hyperpowers:codebase-investigator`. Report findings as:
  - ✓ Confirmed assumptions → use in the spec as drafted
  - ✗ Incorrect assumptions → adjust the spec to match reality
  - + Found additional → document and incorporate
- **Exact edit sites** (the specific file/line/function a Changes or Implementation entry will name) → read directly with the Read tool before writing the exact change into the spec.
- Adjust drafts to match what verification found before moving on to the next task.

**Conditional steps are forbidden.** Every Changes/Implementation line states a definitive action against a verified target.

❌ "Update `index.js` if exists"
❌ "Modify `config.py` (if present)"

✅ "Create `src/auth.ts`" (verified: doesn't exist)
✅ "Modify `src/index.ts:45`" (verified: exists)

**Spec body per tier:** use the templates in `skills/common-patterns/spec-templates.md` — simple (Goal, Why, Changes, Verification) or medium (Goal, Why, Context, Implementation, Tests, Verification, Boundaries). Do not restate or improvise the templates; that file is the single source.

```bash
bd create "Task N: [Specific Deliverable]" \
  --type feature \
  --priority [match-epic] \
  --description "[One-line summary for bd list views]" \
  --design "$(cat <<'EOF'
[Spec body from the tier's template in skills/common-patterns/spec-templates.md]
EOF
)"
bd dep add bd-[task] bd-[epic] --type parent-child
```

**Classification guide:** time bands, definitions, and examples are in `skills/common-patterns/pipeline-constants.md` and `skills/common-patterns/spec-templates.md` — cite, never restate.

A task spec may carry the `Executor: opus` promotion flag for irreducibly hard tasks — see `skills/common-patterns/pipeline-constants.md` for the full promotion policy. A pattern-setting task — one whose code later tasks in the tree are specified to copy or extend — carries `Review: full` (same file, Review Depth Flag).

Create a prep-refactor's named task before the prep task so its `Kind:` line carries a real id, then set task dependencies in bd so execution order is clear: `bd dep add bd-[task-B] bd-[task-A]` (bd's default dependency type — it gates readiness) for tasks that must run in sequence.

---

## Step 7 — Batch SRE Review

**REQUIRED. Do not skip.**

Dispatch the review as a fresh blocking subagent — the review must come from a context that did not author the plan. Fresh eyes are the point: an author reviewing its own just-written tasks is the weakest possible comparator.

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

Do not pass a model override — the review inherits the session model.

SRE refinement runs **once against the full task tree** — not per-task, not just the first task. It applies the skill's checklist to every task.

The full task tree review catches systemic gaps (e.g., missing error handling across all tasks). Skipping on "feels heavy" grounds is exactly the rationalization the rule guards against.

**Handle the batch verdict**

The dispatch above returns the one-line `SRE VERDICT:` template (`skills/sre-task-refinement/SKILL.md`). Parse the verdict word from that line, then read the full report — cross-task analysis, epic-coverage table, recommendations — from the report file at the path the line names. Never invent new verdict words:

- **APPROVE** → proceed to Step 8.
- **NEEDS REVISION** → run the revision loop below, then re-dispatch a fresh SRE batch review using the same dispatch block above. The cap on re-reviews is in `skills/common-patterns/pipeline-constants.md` (Round Caps); needing a round beyond it is a hard stop (`skills/common-patterns/decision-protocol.md`).
- **REJECT** → no loop: a plan-level failure, so a hard stop. The card carries the report's critical problems; redesign returns to Step 6b or earlier as the user directs.
- **Non-compliant return** → the final message lacks a parseable `SRE VERDICT:` line, OR the report file is missing or lacks `### Batch Verdict`, OR the chat line's verdict word contradicts the report file's `### Batch Verdict` → re-dispatch ONCE (fresh subagent, same dispatch block, same path — the reviewer resumes from the tasks already in the file, per `skills/common-patterns/report-file-contract.md`). On a second non-compliant return: park the lane, with whatever partial report exists named in its gate-state. This counter is separate from the NEEDS-REVISION cap above — one tracks channel failure (no usable return at all), the other tracks plan quality (the plan itself needs work); a non-compliant return never counts against the NEEDS-REVISION cap.

**Revision loop (NEEDS REVISION):**

1. Spec strengthening and trimming are already applied — the SRE reviewer updates specs directly via `bd update` (its Authority rule, `skills/sre-task-refinement/SKILL.md`). Do not re-apply.
2. For each structural recommendation in the report file (add a task, split a task, reorder dependencies, promote a task via the `Executor: opus` flag, or mark it `Review: full`): either apply it with plain bd commands (`bd create` + `bd dep add` for tree changes; `bd update` adding the `Executor: opus` or `Review: full` line to the task's spec — SRE batch review is a named recommendation source for both flags in `skills/common-patterns/pipeline-constants.md`; Step 6c's pre-create verification applies to any new task), or explicitly decline it with a recorded reason in the epic's bd notes, as a default.
3. Re-dispatch the SRE batch review as a fresh subagent. The lead never marks the tree approved itself — only a fresh SRE run can return APPROVE.

---

## Step 8 — Start Execution

A planner stops here and returns its lines (`skills/common-patterns/run-contract.md`, Planner brief).

The session holding the run records the tree in `PLAN.md`, one line per task:

```
[epic-id] — [X] simple, [Y] medium
  [bd-task-id] [simple|medium] — [what this task does]
```

and persists a gate-state to the epic's notes, with the defaults on its Decided line and any accumulated plan-impact notices (`skills/common-patterns/loop-interfaces.md`). Then load `hyperpowers:executing-plans` with the Skill tool for the lanes that are planned.

</the_process>

<examples>
Worked examples (skipped-research, upfront-task-tree, missing-anti-patterns) live in `examples.md`. Read that file when you need a concrete reference.
</examples>

<key_principles>
- **Investigate, share, opine, then ask** — evidence-grounded questions beat interrogation; one critical question at a time
- **Multiple choice preferred** — Easier to answer; include recommended default
- **Delegate research** — Use codebase-investigator and internet-researcher agents
- **Smallest delta** — Step 2's criterion; every design item traces to a requirement or goes
- **Explore alternatives** — Propose 2-3 approaches before settling
- **Incremental validation** — Present design in sections, validate each
- **Epic is contract** — Requirements immutable, tasks adapt
- **Anti-patterns prevent shortcuts** — Explicit forbidden patterns stop rationalization under pressure
- **Complete task tree upfront** — All tasks planned before execution; execution order set by dependencies
</key_principles>

<critical_rules>
1. **Use AskUserQuestion tool** → Don't print questions and wait
2. **Research BEFORE proposing** → Use agents to understand context before suggesting approaches
3. **Propose 2-3 approaches with trade-offs** → Don't jump to a single solution
4. **Epic requirements IMMUTABLE** → Tasks adapt, requirements don't
5. **Include anti-patterns section with reasoning** → Prevents watering down requirements when blockers occur
6. **Ask at the harvest, not after it** → Everything only the user can decide, the validation plan included, is settled by the signed harvest page; from Step 5 on, choices are recorded defaults
7. **Run SRE batch review before handoff, as a fresh subagent** → Reviews full task tree once from a context that did not author it; catches systemic gaps and weak criteria
8. **Offer /intuition when design-time friction detected** → Architect-decides routing, not a gate
9. **Architecture Impact Check required before epic finalization** → 5 questions, record result in epic, offer /intuition if any YES
10. **Subsection 'None' requires grounded justification** → "None because [specific reason]"; bare "None" enables skip-thinking
11. **No task created with unverified references** → Verify files, sections, and symbols before bd create

**Common excuses that mean STOP and follow the process:**
- "Requirements obvious, don't need questions" — Questions reveal hidden complexity
- "I know this pattern, don't need research" — Research might show a better way or a conflict
- "Scope is small, sizing gate doesn't apply" — Check task count and components anyway; gate is cheap
- "I'll check the task breakdown with the user before creating it" — The harvest was the last question. Record the split as a default; the sign-off is where it can be vetoed
- "Anti-patterns section is overkill" — Prevents rationalization under pressure
- "Epic can evolve" — Requirements are a contract; tasks evolve, requirements don't
- "Batch SRE review is overkill for a small plan" — Full-tree review catches systemic gaps a per-task pass misses
- "Only one box checked, /intuition not worth it" — Offer it; the architect decides
- "'None' is fine here" — Bare 'None' enables skip-thinking; write the reason
</critical_rules>

<verification_checklist>
Before handing off to executing-plans:

- [ ] Used AskUserQuestion for all clarifying questions
- [ ] Researched codebase + external (when applicable); proposed 2-3 approaches
- [ ] Architecture Impact Check done (Step 4); /intuition offered if 1+ YES or friction detected
- [ ] bd epic has all 8 sections (incl. Provenance); Design Rationale has 6 subsections and Problem carries an Origin line; every empty subsection has "None because [reason]"
- [ ] Anti-patterns include reasoning ("NO X (reason: Y)")
- [ ] Harvest page signed and applied; run directory, `PLAN.md`, and worktrees in place
- [ ] Sizing gate checked; decomposition recorded as a default; a validation task exists when the change can be observed; all tasks classified (simple/medium for spec depth) and linked to epic
- [ ] Every task spec reference verified against the codebase before creation
- [ ] Batch SRE review dispatched as fresh subagent against full task tree; refinements applied; verdict handled per Step 7's batch-verdict protocol (looped to APPROVE, or the lane parked)
- [ ] Tree recorded in `PLAN.md`; executing-plans started, or planner lines returned

**Can't check all boxes?** Return to the process and complete the missing steps. A planner checks only what Steps 5-7 cover.
</verification_checklist>

<integration>
**Calls:** codebase-investigator, internet-researcher (Step 2); general-purpose planners (end of Step 4, several lanes); sre-task-refinement (Step 7); executing-plans (Step 8).

**Bidirectional with /intuition:**
- brainstorm → /intuition: design-time friction (Step 3) or Impact Check 1+ YES (Step 4)
- /intuition → brainstorm: Resolution Protocol "Brainstorm" option hands off with tension as context

**Called by:** new-feature requests; using-hyper (mandatory before code); /intuition Step 4 Resolution Protocol.

**Tools required:** AskUserQuestion (Rule 1).
</integration>

<resources>
**When stuck:**
- User gives vague answer → Ask a follow-up multiple choice question with a recommended default
- Research yields nothing → Ask user for direction explicitly
- Too many approaches → Narrow to top 2-3; explain why others were eliminated
- User changes requirements mid-design → Acknowledge, return to Step 1
- Architecture Impact Check results in debate → Offer /intuition; the architect decides
- "None" feels right for a subsection → Write "None because [specific reason]"; this is load-bearing

**Worked examples:** see `examples.md` for skipped-research, upfront-task-tree, and missing-anti-patterns scenarios.
</resources>
