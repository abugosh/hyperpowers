---
name: sre-task-refinement
description: Use when reviewing bd task specs before execution — checks that a cold executor with no context can run each spec, that the edge cases with consequences are covered, and that every item traces to a requirement; strengthens and trims specs directly.
---

<skill_overview>
Review bd task specs as a Google Fellow SRE would, for one reader: a cold executor, a fresh agent whose only context is the spec. Anything it would have to ask is missing; anything it does not need is cost.
</skill_overview>

<rigidity_level>
LOW FREEDOM - Every category applies to every task, however straightforward the task looks and however many there are.
</rigidity_level>

<when_to_use>
- **Batch mode** (mainline): the complete task tree of an epic, reviewed once as a unit. Brainstorming Step 7 dispatches it.
- **Single-task mode**: one spec that hyperpowers:writing-plans repaired or expanded.

Not for a task already being implemented, for understanding code (codebase-investigator), for debugging (debugging-with-tools), or for creating a plan (brainstorming).
</when_to_use>

<the_process>
## How This Skill Is Invoked

A fresh subagent loads this skill; the dispatch names the epic or task. The review never runs in the context that wrote or repaired the plan, because an author is the weakest reviewer of its own tasks.

**Authority.** Strengthen specs directly with `bd update`. Remove or narrow an item when you name the reason: it fails the Category 9 trace, or it exceeds what the requirements ask. Preserve the other sections. Do not create, close, re-classify, or reorder tasks: splits, new tasks, reclassification, and reordering are recommendations in your report.

**Single-task mode** returns, as the final message, one verdict per task (APPROVE, NEEDS REVISION, or REJECT) followed by its block in the per-task format below. It is data for the lead.

**Batch mode** writes a report file and returns one line.

## Report File Contract (batch mode)

`skills/common-patterns/report-file-contract.md` governs. Specific to this skill:

1. The dispatch supplies the absolute path. Create the file before reviewing the first task.
2. Append each task's review block as you finish it, then the Cross-Task Analysis.
3. The file ends with the `### Batch Verdict` block. Before returning, `grep -c "### Batch Verdict" <path>` must return at least 1.
4. A file that already holds task blocks is a re-dispatch: keep them and resume at the first task not yet reviewed.

The final message is exactly (registered in `skills/common-patterns/loop-interfaces.md`, Verdict Contracts):

```
SRE VERDICT: <APPROVE|NEEDS REVISION|REJECT> — report: <path> — <N> specs updated
```

## Review Process

```bash
bd list --parent <epic-id>   # all children
bd show <task-id>            # the spec, and what it blocks or is blocked by
```

For each task:

1. Read it and apply Categories 1-9.
2. Update the spec with `bd update <task-id> --design "..."` (never `--description`, which is the title line). Pass the whole design: every original section in full, with your additions and trims.
   - A **medium** spec takes additions inside its existing sections. Add no section the tier's template lacks (`skills/common-patterns/spec-templates.md`).
   - A **simple** spec has only Goal, Why, Changes, and Verification. When a finding needs another section, recommend reclassification to medium instead.
3. Read it back with `bd show` and confirm every section holds real content, no placeholder.
4. Write the task's review block.

In batch mode, then run the Cross-Task Analysis.

## The Nine Categories

Time bands and the ceiling are in `skills/common-patterns/pipeline-constants.md`; the sections each tier carries are in `skills/common-patterns/spec-templates.md`.

### 1. Task Granularity

- Classified simple or medium, within the band and under the ceiling
- Carries exactly its tier's sections, with the prep-refactor, validation, and pure-documentation exceptions
- A `Kind: prep-refactor` line names a task in this tree, and that spec has no Tests section
- Independently completable, with a clear deliverable

Over the ceiling: recommend a split (below).

### 2. Implementability

- A cold executor can implement it without a question
- Functions are described by signature and behavior, tests by what they verify
- Every file path is given, or marked "TBD: new file"

### 3. Verification Quality

- **Simple:** at least one specific, measurable outcome, plus the standing "Pre-commit hooks passing" line
- **Medium:** 3 or more measurable criteria, automated where possible. Prep-refactor: the suite command, green before and after
- No criterion that cannot be checked ("works well", "is implemented")

### 4. Dependency Structure

Parent-child and blocking relationships are correct, the order makes sense, and nothing is circular.

### 5. Safety & Quality Standards

- The epic has an Anti-Patterns (FORBIDDEN) section. It covers every task by default.
- A task that carries risk beyond it (regex, concurrency, a new external dependency) has its own anti-patterns for that risk. This is the only case where a simple task needs them.
- A task that touches a failure path says how errors are handled.

### 6. Edge Cases & Failure Modes

Ask of each task: malformed input; empty, nil, or zero; load and concurrency; dependency failure; Unicode; large input. Which of these reach this task, and what happens when they do?

Add the ones that reach it with a consequence you can name: the case, the mitigation, and similar code that handles it, in Context (medium) or Verification (simple). A case that cannot reach the task, or has no consequence in this epic, is not added, and is trimmed if the spec carries it.

### 7. Red Flags

Any of these you cannot fix under Authority rejects the plan. One you fix is a Changes Made entry.

- Placeholder or meta-reference in place of content: "[detailed above]", "[as specified]", "[will be added]", "TODO", "we'll handle this later"
- Vague instruction: "implement properly", "add support", "make it work"
- No simple/medium classification, or a task over the ceiling with no recommended split in the report
- A Tests section missing where the tier requires one
- A circular dependency
- A failure of Category 3 or 5

### 8. Test Meaningfulness

For each test specified: what bug does it catch? Could production code break while it still passes? Does it assert a value (`result == expected`) and not mere existence (`result != nil`)?

Strengthen or replace tautological tests ("test_user_model_exists") and vague ones ("test_vin_validation" becomes "test_invalid_vin_checksum_rejected" and "test_lowercase_vin_normalized").

### 9. Scope Proportionality

Name what each implementation item and verification criterion traces to: an epic requirement or success criterion, an anti-pattern, or an edge case with a named consequence. Your own additions are held to the same test. An item that traces to nothing is trimmed, and recorded under Removed / Over-specified with the reason. When part of it traces, narrow it: where the requirement says "suite passes", a 90% coverage criterion becomes that.

Trims never change the verdict. A task whose items mostly trace to nothing is a structural finding (recommend drop or merge), and that can.

## Recommending Task Splits

Split along component or file boundaries, never by line or minute counts. Each subtask is independently completable and verifiable, with enough detail for a cold executor. Put the recommendation under the task's `Not applied (structural)`; in batch mode the Batch Verdict lists it too.

```markdown
### Recommended Split: bd-3 (was N min, exceeds ceiling)

1. **Subtask 1: [component]** (simple/medium)
   - Goal: [what it achieves]
   - Changes/Implementation: [scope]
   - Verification: [how completion is checked]
   - Depends on: [none, or the subtask whose output it uses]
```

## Cross-Task Analysis (batch mode)

- **Dependency completeness:** a task that uses another's output, or reads a file another creates, has a `bd dep`.
- **Systemic gaps and excess:** the same edge case missing from several tasks; a shared utility, migration, or config change several tasks assume and none provides; Verification strong in some tasks and vague in others; the same untraceable item pasted across tasks (trim it everywhere, one reason).
- **Classification consistency:** spec depth matches the label. A simple task is not faulted for lacking medium-tier sections.
- **Coverage:** every epic success criterion maps to a task. An epic whose change a user or caller can observe has a validation task (`skills/common-patterns/spec-templates.md`, Validation kind).

## Output Format

Per task:

```markdown
#### [Task Name] (bd-N)
**Classification**: [simple / medium] ([✅ Within range / ❌ Too large - split recommended])
**Status**: [✅ Ready / ⚠️ Needs Minor Improvements / ❌ Needs Major Revision]

**Critical Issues** (must fix):
- [blocking problems]

**Not applied (structural)**:
- [what needs a change Authority does not cover; include a recommended `Executor: opus` or `Review: full` flag (`skills/common-patterns/pipeline-constants.md`), which the lead sets]

**Changes Made**:
- [specific improvements made via `bd update`]

**Removed / Over-specified**:
- [item trimmed or narrowed — reason; or "None — every item traces"]
```

The report file in batch mode:

```markdown
## Plan Review Results

### Epic: [Name] ([epic-id])

### Task-by-Task Review
[one block per task, as above]

## Cross-Task Analysis

### Granularity Consistency
[all within range / exceptions]

### Dependency Completeness
[all declared / missing, with the recommendation]

### Systemic Gaps and Excess
[patterns across tasks, or "None found"]

### Classification Consistency
[mismatches between spec depth and label]

### Epic Coverage
| Success Criterion | Covered By |
|-------------------|------------|
| [criterion text]  | bd-N, bd-M |
| [criterion text]  | ❌ No task covers this |

### Summary of Changes
- bd-3 - Added empty-input handling (R2); removed benchmark criterion (no requirement sets a performance bound)

### Batch Verdict
[APPROVE ✅ / NEEDS REVISION ⚠️ / REJECT ❌]
[NEEDS REVISION: the structural changes the lead must make, splits included, before a re-review]
[REJECT: the fundamental problems that need redesign]
```
</the_process>

<examples>
<example>
<scenario>Replacing vague criteria without over-specifying (Categories 3 and 9 together)</scenario>

<code>
# Epic: R1 "files encrypted at rest with AES-256-GCM", R2 "key derived from the user's
# passphrase", R3 "existing suite passes". Anti-pattern: NO unwrap in production code.

# bd-7 Verification, as written:
- [ ] Encryption is implemented correctly
- [ ] Code is good quality
- [ ] Coverage >90% via cargo tarpaulin
</code>

<why_it_fails>
The first two cannot be checked. The third can, and traces to nothing. Replacing them with everything measurable (a 10MB test, an iteration count, docstrings, key zeroizing) is the same failure from the other side: the executor spends its budget on items no requirement asked for.
</why_it_fails>

<correction>
```markdown
## Verification
- [ ] AES-256-GCM with a unique IV per call; auth tag verified on decrypt (R1)
- [ ] `rg '\.unwrap\(\)' src/crypto/` returns 0 (anti-pattern: NO unwrap)
- [ ] `cargo test crypto` passes: roundtrip; wrong key fails auth; modified ciphertext fails auth; empty plaintext carries a tag (the CLI accepts an empty file)
- [ ] `cargo test` passes (R3)
```

Report: **Removed / Over-specified**: coverage >90% — no requirement sets a threshold; R3 says the suite passes.
</correction>
</example>
</examples>

<integration>
**Called by:** hyperpowers:brainstorming Step 7 and hyperpowers:analyzing-test-effectiveness Step 5 (batch); hyperpowers:writing-plans and hyperpowers:managing-bd-tasks (single-task).
</integration>
