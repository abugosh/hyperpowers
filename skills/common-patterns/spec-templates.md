# Task Spec Templates (Two-Tier)

Single source of truth for the two-tier task spec format and the
prep-refactor and validation kinds. Brainstorming, writing-plans, sre-task-refinement, and
the executor all reference this file — never restate the templates.

Time bands, the hard ceiling, and the spec-depth rule are defined in
`skills/common-patterns/pipeline-constants.md`. This file carries the
template bodies and classification examples only.

Both tiers REQUIRE a Why section — the executor must understand how the task
fits the epic and what breaks if it is skipped.

## Simple task spec

Fields: Goal, Why, Changes, Verification — nothing more.

```markdown
## Goal
[One sentence: what changes]

## Why
[How this task fits into the epic — what breaks if it is skipped]

## Changes
- `exact/path/to/file.ext` line N: [exact change, complete replacement text]
- `exact/path/to/other.ext`: [add/remove/replace what]

## Verification
[Exact command to confirm the change is correct, e.g. grep, test run, or manual check]
- Pre-commit hooks passing
```

The Verification field's final line is standing: every simple task ends with "Pre-commit hooks passing" — the executor's commit runs the hooks, making them the one universal automated check for mechanical edits. sre-task-refinement Category 3 verifies this line by citing this file.

## Medium task spec

Fields: Goal, Why, Context, Implementation, Tests, Verification, Boundaries.
The canonical field name is `## Implementation` (not "Implementation
guidance" or other variants).

```markdown
## Goal
[One sentence: what is delivered]

## Why
[How this task fits into the epic — what depends on it, what breaks if skipped]

## Context
[Key files, functions, or patterns the executor must read before starting]

## Implementation
[Step-by-step: what to create/modify/delete, with exact file paths. Follow the
spec-depth rule (skills/common-patterns/pipeline-constants.md): write intent —
goal, constraints, test cases, verification commands, boundaries. Complete code
only where the planning session verified the exact site.]

For new features (TDD):
1. Write the failing test
2. Run to confirm RED
3. Implement minimal code
4. Run to confirm GREEN
5. Refactor, keep green

Include in each step:
- Exact file path
- Complete code where the planning session verified the exact site; otherwise
  the constraints and expected shape, per the spec-depth rule
- Exact command to run
- Expected output

## Tests
[Which tests to write and what they must assert — omit this section for
pure-documentation tasks]

## Verification
[Exact commands to confirm all success criteria]

## Boundaries
[What is explicitly out of scope for this task]
```

## Standing scope

The boy-scout rule (`skills/common-patterns/prose-style.md`) applies to every
task at both tiers: noise-comment cleanup within spec-named files is always
in-scope. Specs need not restate it, and Boundaries sections do not need to
re-grant it.

The comment policy in the same file is standing scope too: every comment a
task adds to or leaves in a spec-named file must pass it, and a reviewer
files a failure as a `[convention]` concern opening `Contract: comment
policy`. A spec's Why and Context are written for the executor — they
explain the hazards so the executor honors them, and nothing in them is
transcribed into the code.

## Prep-refactor kind

A task that changes no behavior and exists so a named following task's
change is small: make the change easy, then make the easy change. Either
tier may carry it. The spec declares it with one standing line directly
under `## Goal`:

    Kind: prep-refactor (for bd-<id>)

The line is a Boundary in itself: no behavior change. A change that needs a
test's expected value to move, or new behavior to land, belongs to the task
it names. There is no Tests section — there is no new behavior to test; the
existing suite is the evidence, so Verification names the suite command,
green before the change and green after. Consumers cite this section; none
restates it.

## Validation kind

An epic whose change a user or a caller can observe has one task that
exercises the change the way they reach it: a browser walk for a screen,
requests against a running stack for an API. It is the last task in the tree,
so it runs before the end-of-epic review. It is a medium spec with one
standing line directly under `## Goal`:

    Kind: validation

- **Context** carries the plan settled at the harvest: the method, the
  persona and data, what the environment needs and how to get it (the
  executor-environment file, `run-contract.md`), and how to leave a shared
  stack as it was found.
- **Implementation** lists what to exercise, item by item, each with what
  should be seen. Every item is captured twice: after, at the lane's
  worktree, and before, at a temporary worktree the executor adds at the
  dispatch's `Base:` (`git worktree add --detach`) and removes when done.
- **Verification** is that `validation/<epic-id>/EVIDENCE.md` in the run
  directory has an entry per item: what was done, what was seen before and
  after, the screenshot or response file, and `works` or `defect`.
- There is no Tests section and no commit. The task changes no code.

**A defect** is reported, not fixed: the executor returns DONE with one
`FLAG: defect: <what, where>` line each. The lead handles it as a
`[capability]` gap (executing-plans, Validation). A defect the before capture
also shows is not this epic's: it becomes an issue draft on the sign-off
page.

**When it cannot run** (no browser connected, stack down) the executor
returns BLOCKED naming what is missing. The task is not promoted or retried.
What the lead does then is in executing-plans, Validation.

## Classification examples

Definitions and time bands live in `pipeline-constants.md`. Examples:

- **Simple:** rename, config change, documentation update, applying a
  pre-defined pattern to a file. Mechanical, exact known edits, no judgment.
- **Medium:** new component with architectural decisions, logic with
  non-obvious edge cases, test suite requiring coverage strategy. Reserved
  for irreducible complexity that cannot be fully specified upfront.

A task with an Implementation section and Tests section must be classified
as medium, and so is a validation task. A task with only exact change descriptions can be simple.
