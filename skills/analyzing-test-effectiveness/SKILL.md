---
name: analyzing-test-effectiveness
description: Use to audit test quality with Google Fellow SRE scrutiny - dispatches the test-effectiveness-analyst agent for the analysis, creates a bd epic with improvement tasks, then runs batch SRE refinement against the full task tree.
---

<skill_overview>
Orchestrate a test-effectiveness audit end to end: confirm scope, dispatch the test-effectiveness-analyst agent, agree with the user what to act on, create a bd epic with the improvement tasks, and run one batch SRE review before handing off to execution.

The methodology (RED/YELLOW/GREEN criteria, corner-case categories, mutation-testing commands) lives in `agents/test-effectiveness-analyst.md`. This skill never restates it and never does the categorizing itself.
</skill_overview>

<rigidity_level>
MEDIUM FREEDOM - Follow the five steps exactly. Task wording is flexible, but every generated task carries its two-tier spec sections.
</rigidity_level>

<when_to_use>
- Production bugs appear despite high coverage, or you suspect coverage gaming
- Before a major refactoring, or when taking on an unfamiliar codebase
- hyperpowers:review-implementation flagged test quality

**Don't use for:** writing new tests (hyperpowers:test-driven-development), debugging failures (hyperpowers:debugging-with-tools), or just running tests (the hyperpowers:test-runner agent).
</when_to_use>

<the_process>
**Announce:** "I'm using hyperpowers:analyzing-test-effectiveness to audit test quality with Google Fellow SRE-level scrutiny."

## Step 1: Scope

A module, directory, or suite the user named is the scope. When it is the whole codebase or otherwise ambiguous, ask with AskUserQuestion which suites to take: one dispatch over a monorepo produces a report too large to act on. State the confirmed scope in one sentence; it goes into the dispatch.

## Step 2: Dispatch the Analyst

Dispatch a fresh subagent, with no model override (the agent's own frontmatter pin governs):

```
Agent tool:
  subagent_type: "hyperpowers:test-effectiveness-analyst"
  prompt: |
    Analyze test effectiveness for: [confirmed scope from Step 1].
    Apply the skeptical RED/YELLOW/GREEN methodology and corner-case
    discovery process you own. Write the complete report per your
    Output Format (Return Contract) section — per-test justifications,
    missing corner cases, the improvement plan, then the executive
    summary — to:
    Report path: <scratchpad>/test-audit-<date>/report.md
    Return exactly the one-line TEST AUDIT: template from that section.
```

Check the return per the receiving rules in `skills/common-patterns/report-file-contract.md` — file present, `## Executive Summary` present — before Step 3. On a non-compliant return re-dispatch once with the same path (the analyst resumes from the sections on disk), then escalate to the user with the partial file.

If a finding is thin or a category looks wrong, ask the analyst to elaborate, or put that call to the user.

## Step 3: Present Findings

Relay the executive summary, the report's last section: tests analyzed, RED/YELLOW/GREEN counts and percentages, missing corner cases. Then agree with the user what to act on:

- Remove the RED tests?
- Strengthen the YELLOW tests?
- Add missing corner cases, and to which priority: P0 only (the modules the report marks `Priority: HIGH`), or further?
- Validate with mutation testing once those land?

The answer decides which of the four tasks below get created.

## Step 4: Create the bd Epic and Tasks

Create them even for a small set of fixes; improvements that aren't tracked get lost. Fill every bracket from the analyst's report. The formats are in `skills/common-patterns/spec-templates.md`.

### Epic

```bash
bd create "Test Quality Improvement: [Module/Project]" \
  --type epic \
  --priority 1 \
  --description "Remove tautological tests, strengthen weak ones, add missing corner cases" \
  --design "$(cat <<'EOF'
## Goal
Improve test effectiveness by removing tautological tests, strengthening weak tests, and adding missing corner case coverage.

## Success Criteria
- [ ] All RED tests removed or replaced with meaningful tests
- [ ] All YELLOW tests strengthened with proper assertions
- [ ] All P0 missing corner cases covered
- [ ] Mutation score ≥80% for P0 modules

## Scope
[Summary of modules analyzed and findings, from the Step 2 report]

## Anti-patterns
- ❌ Adding tests that only check `!= nil`
- ❌ Adding tests that verify mock behavior
- ❌ Adding happy-path-only tests
- ❌ Leaving tautological tests "for coverage"
EOF
)"
```

### Task: Remove Tautological Tests — simple

```bash
bd create "Remove tautological tests from [module]" \
  --type task \
  --priority 0 \
  --description "Delete RED-rated tests that pass regardless of code correctness" \
  --design "$(cat <<'EOF'
## Goal
Delete the RED-rated tests the analyst identified — they pass regardless of code correctness and provide false confidence.

## Why
Tautological and mock-testing tests inflate coverage without catching bugs. They must come out before the strengthen task, so effort isn't spent polishing tests that are about to be deleted.

## Changes
- `[file:line]` - [test name]: delete ([one-line reason from the analyst's RED section])
[... one line per RED test in the analyst's report]

## Verification
- Test suite still passes after deletion: [project test command]
- None of the deleted test names remain in the suite (grep the suite for each name)
EOF
)"
```

### Task: Strengthen Weak Tests — medium

```bash
bd create "Strengthen weak assertions in [module]" \
  --type task \
  --priority 1 \
  --description "Replace YELLOW-rated weak assertions with exact-value checks and missing edge cases" \
  --design "$(cat <<'EOF'
## Goal
Replace each YELLOW test's weak assertion with an exact-value check, and add the edge cases the analyst flagged as missing from happy-path-only tests.

## Why
A weak assertion or happy-path-only test passes even when the production logic is wrong — strengthening these is what turns high coverage into bug-catching coverage. Depends on the removal task landing first, so strengthening isn't wasted on soon-to-be-deleted tests.

## Context
Read the analyst's YELLOW section for each test below — it already has the file:line breakdown, the current weak assertion, and the specific bug that slips through.

## Implementation
For each YELLOW test in the analyst's report:
- `[file:line]` - [test name]: current `[weak assertion]` → strengthen to `[exact-value assertion]`
[... one line per YELLOW test]

## Tests
Each strengthened test must name the specific bug it now catches (test name or adjacent comment) and assert exact production values — never `!= nil`, `> 0`, or `toBeDefined()`.

## Verification
- Test suite passes with the strengthened assertions: [project test command]
- No remaining weak-assertion patterns (`!= nil`, `not.toBeNull()`, etc.) in the listed files

## Boundaries
Do not add new corner-case tests here — that is the next task. Do not touch tests outside the YELLOW list from the analyst's report.
EOF
)"
```

### Task: Add Missing Corner Cases — medium

```bash
bd create "Add missing corner case tests for [module]" \
  --type task \
  --priority 1 \
  --description "Cover the P0 corner cases the analyst identified as missing" \
  --design "$(cat <<'EOF'
## Goal
Add tests for the P0 corner cases the analyst's report flagged as missing, using TDD.

## Why
Missing corner cases (empty input, unicode, concurrency, injection) are exactly where production bugs hide despite high coverage — this is the epic's actual coverage gain, not cleanup. Depends on the strengthen task so new tests follow the same exact-assertion bar.

## Context
Read the analyst's "Missing Corner Case Tests" table for the module(s) in scope — it lists each corner case, its bug risk, and a recommended test name.

## Implementation
For each corner case in the analyst's table:
1. Write the failing test first (RED)
2. Run it — confirm it fails for the right reason
3. Implement the minimal production fix if the corner case reveals a real gap
4. Run it — confirm it passes (GREEN)

Corner cases to add (from the analyst's report):
- [recommended test name] - prevents [bug risk]
[... one line per P0 corner case]

## Tests
Each new test must document the specific bug it prevents (test name or comment) and use a meaningful assertion — no line-hitters.

## Verification
- All new tests pass: [project test command]
- Spot-check 1-2 new tests by manually removing the corresponding production guard and confirming the test fails

## Boundaries
Limit to the P0 corner cases from the analyst's report. P1/P2 cases become follow-up tasks only if the user asked for them in Step 3.
EOF
)"
```

### Task: Validate with Mutation Testing — simple

```bash
bd create "Validate test improvements with mutation testing" \
  --type task \
  --priority 1 \
  --description "Prove the improved suite catches more bugs via mutation score" \
  --design "$(cat <<'EOF'
## Goal
Run mutation testing against the improved suite and confirm the mutation score meets the epic's target.

## Why
Coverage alone is a vanity metric — this epic exists because of it. Mutation score is the evidence that removing RED tests, strengthening YELLOW tests, and adding corner cases actually improved bug-catching ability. Depends on the prior three tasks.

## Changes
- Run the mutation-testing tool for the project's language (see `agents/test-effectiveness-analyst.md` Output Format for the per-language command — Pitest/Stryker/mutmut/Stryker.NET)
- If the score is below target, list surviving mutants and open follow-up tasks to kill them — do not lower the target

## Verification
- P0 modules: mutation score ≥80%
- P1 modules: mutation score ≥70%
- No surviving mutants in critical paths (auth, payments)
EOF
)"
```

### Link the Tasks

```bash
# bd-1 is the epic; bd-2 remove, bd-3 strengthen, bd-4 add, bd-5 validate
bd dep add bd-2 bd-1 --type parent-child  # repeat for every task

# each task depends on the one before it; skip over any task not created
bd dep add bd-3 bd-2
bd dep add bd-4 bd-3
bd dep add bd-5 bd-4
```

## Step 5: Batch SRE Review

**MANDATORY.** This session wrote the tasks, so the review comes from a context that did not. One review covers the whole tree. No model override:

```
Agent tool:
  subagent_type: "general-purpose"
  prompt: |
    Load the skill hyperpowers:sre-task-refinement with the Skill tool and
    run its BATCH MODE against epic <epic-id> (the test improvement tasks).
    Inputs: bd show <epic-id>, then bd show each child task.
    Write your full report to: <absolute path in the lead's session
    scratchpad, e.g. <scratchpad>/sre-batch-<epic-id>.md>.
    Spec edits follow the skill's Authority rule.
    Return exactly the one-line verdict per the Report File Contract in
    skills/sre-task-refinement/SKILL.md:
    SRE VERDICT: <APPROVE|NEEDS REVISION|REJECT> — report: <path> — <N> specs updated
```

Parse the verdict word from the returned `SRE VERDICT:` line, then read the full report from the file at the path it names. Non-compliant return (final message lacks a parseable `SRE VERDICT:` line, OR the report file is missing or lacks `### Batch Verdict`, OR the chat line's verdict word contradicts the report file's `### Batch Verdict`): re-dispatch ONCE (fresh subagent, same block, same path — the reviewer resumes from the tasks already in the file, per `skills/common-patterns/report-file-contract.md`); on a second non-compliant return, persist a gate-state to the epic's bd notes and escalate via AskUserQuestion with whatever partial report exists. This re-dispatch counter is separate from NEEDS REVISION handling — channel failure vs plan quality.

On APPROVE, or NEEDS REVISION once its changes are made, give the user the epic id and hand off to hyperpowers:executing-plans. On REJECT, show the user the report's critical problems and don't hand off.
</the_process>

<verification_checklist>
- [ ] Scope confirmed before the dispatch
- [ ] Report received by file, with its Executive Summary
- [ ] Findings presented and the action agreed with the user
- [ ] Epic and agreed tasks created, linked, and ordered, with no placeholder left in a spec
- [ ] One batch SRE review run over the full tree, and its verdict acted on
</verification_checklist>

<integration>
**Calls:** the hyperpowers:test-effectiveness-analyst agent (Step 2), hyperpowers:sre-task-refinement in batch mode (Step 5), then hyperpowers:executing-plans.

**Called by:** the user, and hyperpowers:review-implementation when it flags test quality.
</integration>
