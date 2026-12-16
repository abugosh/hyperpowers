---
name: refactoring-safely
description: Use when refactoring code, diagnosing code or design smells, choosing refactor targets, or deciding refactor vs rewrite - diagnoses with evidence, designs the target, then makes test-preserving transformations in small steps
---

<skill_overview>
Refactoring changes code structure without changing behavior; tests must stay green throughout or you're rewriting, not refactoring. Diagnose, design, then change one small thing at a time, all on one bd issue.
</skill_overview>

<rigidity_level>
MEDIUM FREEDOM - The two reports come before any code change, and the change→test→commit cycle is followed strictly, however small the change or slow the tests. Depth of analysis and choice of patterns adapt to the codebase.
</rigidity_level>

<when_to_use>
Extracting duplication, renaming for clarity, reorganizing files or modules, simplifying code while preserving what it does; finding what to refactor when an area keeps breaking; deciding between refactor and rewrite.

**Don't use for:**
- Changing or adding functionality, even alongside a restructure: do it separately
- Fixing bugs (hyperpowers:fixing-bugs): a bug fix is a behavior change
- Code without tests: first write tests that record the current behavior, edge cases and errors included, and see them pass, then refactor under them. They pass at once because the code already exists, so the RED step of hyperpowers:test-driven-development does not apply
</when_to_use>

<the_process>
**No code changes until the refactor's bd issue carries both `## Diagnosis Report` and `## Refactor Design Spec`.** Given an existing issue, run `bd show <refactor-id>` and start at the first step whose section is missing.

## 1. Diagnose

Name the module, component, or system boundary, and what is out of scope. Read the production code paths, the tests or their absence, the entry points and call chains, and any concurrency or IPC boundary. Match what you find against `resources/smell-catalog.md`, `resources/test-smells.md`, and `resources/concurrency-ipc-traps.md`; every smell cites a file, a function, and the behavior.

Then decide:
- Tests absent and behavior unknown → tests that record the current behavior come first
- 3+ refactor attempts failed, or the behavior itself is unstable → consider a rewrite. A rewrite is new build work: take the report to hyperpowers:brainstorming and stop here
- High change risk over a large scope → split into smaller refactors

Create the refactor's one tracking issue with the report:

```bash
bd create "Refactor: [target]" --type task --priority 2 \
  --description "[one-line refactor summary]" \
  --design "$(cat <<'EOF'
## Diagnosis Report

### Scope
- In scope / Out of scope / Constraints:

### Evidence
- Files, entry points, tests, and concurrency or IPC boundaries reviewed:

### Smells and Traps
| Smell, test smell, or trap | Evidence | Severity | Change risk | Blast radius | Likely to recur | Direction |

### Decision
- Refactor or rewrite, and why:
- Most likely regressions:

### Targets, in priority order
1.

### Non-goals and Open Questions
-
EOF
)"
```

## 2. Design

Choose patterns that answer the diagnosed smells (`resources/patterns-and-choices.md`). Make invalid states unrepresentable, parse at the boundary, and give failure modes explicit error types (`resources/type-driven-design.md`).

`bd update <refactor-id> --design` replaces the whole field, so write the diagnosis back unchanged and add:

```
## Refactor Design Spec

### Target Design
- Components and responsibilities:
- Composition boundaries and ownership:
- Data flow and error flow:

### Pattern Mapping
| Smell or trap | Pattern | Why |

### Dependency Injection
- What becomes an interface, how it is injected, the default implementation:

### Invariants and Types
- Invalid states removed, boundary parsing, error types:

### Test Strategy
- Happy path per component; error path per dependency failure; concurrency or IPC where it applies:

### Sequence
1.

### Non-goals
-
```

## 3. Verify Tests Pass

Run the full suite through the hyperpowers:test-runner agent before touching anything. If any test fails, fix it first; a red suite can't tell you what your refactoring broke.

## 4. Start the Issue

```bash
bd update <refactor-id> --status in_progress
```

The issue already carries the goal and approach. Use its id in every commit below.

## 5. Make ONE Small Change

The smallest transformation that compiles: extract one method, rename one variable, move one function, inline one constant, extract one interface. If it touches more than the one function being changed, the place it is extracted or moved to, and the references to it, it is too big.

Extracting several methods at once, renaming while moving, and "while I'm here" improvements are not one change. Neither is a stricter check slipped into an extracted validator: that is a behavior change, and it ships as its own commit with its own test.

The transformation leaves no comment saying what moved, what it used to be, or why; the commit message and the refactor issue carry that. A docstring the move made stale is corrected in the same change (`skills/common-patterns/prose-style.md`, Comment Policy and Boy-Scout Rule).

## 6. Run Tests Immediately

After every change, through hyperpowers:test-runner. All tests still pass, or:

1. Stop, and undo the change: `git restore <file>`
2. Understand why it broke
3. Make a smaller change

Never go on with a failing test, and never edit an assertion to get past one: changing assertions means you are rewriting. After three failures, question the approach. It may need more tests first, or a rewrite.

## 7. Commit

```bash
Dispatch hyperpowers:test-runner agent: "Run: git add src/user_service.rs && git commit -m 'refactor(<refactor-id>): extract email validation to function

No behavior change. All tests pass.

Part of <refactor-id>'"
```

One transformation per commit, so a later break costs one revert and each step can be reviewed alone.

## 8. Repeat 5-7 Until Complete

```
1. Extract validate_email()               ✓ committed
2. Extract validate_name()                ✓ committed
3. Create UserValidator struct            ✓ committed
4. Move validations into UserValidator    ✓ committed
5. Update UserService to use it           ✓ committed
```

## 9. Final Verification

Run the full suite and the linter through hyperpowers:test-runner. Review the whole diff (`git diff main...HEAD`) for behavior changes and for anything that isn't simpler than before. The old implementation goes in the same refactor: no fallback path, legacy flag, `V2` name, or test of removed code stays behind.

Then close the issue. `bd update --design` replaces the whole field, so re-emit both artifact sections and append the completion notes:

```bash
bd update <refactor-id> --design "
## Diagnosis Report
[unchanged — re-emit from bd show <refactor-id>]

## Refactor Design Spec
[unchanged — re-emit from bd show <refactor-id>]

## Completed
- Created UserValidator with email, name, age validation
- Removed duplicated validation from 3 services
- All tests pass; no behavior changes; 8 transformations, each tested
"

bd close <refactor-id>
```
</the_process>

<refactor_vs_rewrite>
**Refactor** when tests exist and pass, the business logic stays the same, and the change breaks into small steps that are each worth having.

**Rewrite** when the architecture or the requirements have changed fundamentally, when rebuilding is easier than modifying, or after 3+ failed attempts. That is new build work: hyperpowers:brainstorming.

**Strangler fig**, to replace a system too large to refactor at once or one that can't go down: build the new component beside the old, route requests through a façade that sends each operation to one or the other, compare results, and retire the old one operation at a time. Each step ships alone and can be rolled back.
</refactor_vs_rewrite>

<verification_checklist>
Before closing the issue:

- [ ] The issue carried the diagnosis and the design before any code changed
- [ ] Every transformation was tested and committed on its own
- [ ] Full suite passes; no new linter warnings
- [ ] No behavior changed, and no assertion was edited
- [ ] The code is simpler than before
- [ ] No comment records what moved or why
- [ ] The issue says what was done

**Can't check all boxes?** Return to the process and fix it first.
</verification_checklist>

<integration>
**Calls:** hyperpowers:verification-before-completion, hyperpowers:brainstorming (on a rewrite), and the hyperpowers:test-runner agent.

**Guides:** [smells](resources/smell-catalog.md), [test smells](resources/test-smells.md), [concurrency and IPC traps](resources/concurrency-ipc-traps.md), [choosing patterns](resources/patterns-and-choices.md), [types that rule out invalid states](resources/type-driven-design.md), [common patterns](resources/refactoring-patterns.md), [a complete session](resources/example-session.md).
</integration>
