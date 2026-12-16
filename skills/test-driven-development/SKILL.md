---
name: test-driven-development
description: Use when implementing features or fixing bugs - enforces RED-GREEN-REFACTOR cycle requiring tests to fail before writing code
---

<skill_overview>
Write the test first, watch it fail, write minimal code to pass. If you didn't watch the test fail, you don't know if it tests the right thing.
</skill_overview>

<rigidity_level>
LOW FREEDOM - Follow these exact steps in order. Do not adapt.

Violating the letter of the rules is violating the spirit of the rules.
</rigidity_level>

<when_to_use>
New features, bug fixes, refactoring that changes behavior: any production code.

**Ask your human partner for exceptions:**
- Throwaway prototypes that will be deleted
- Generated code
- Configuration files
- No test framework configured in the repo. This is a blocked path, not an exception you may grant yourself: ask for a framework to be configured or for an explicit exception on record. (Executors: a spec with a Tests section but no framework in the repo means return NEEDS_HELP — see agents/executor.md.)

Thinking "skip TDD just this once", "this is different because", or "pragmatic, not dogmatic"? Stop. That's rationalization. The time, authority, and sunk-cost versions are in `skills/common-patterns/common-rationalizations.md` (TDD Shortcuts).
</when_to_use>

<the_process>

**Iron Law: NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST.** Code written before its test is deleted and rewritten from the test. Not kept as "reference", not adapted while you write tests: a test shaped by existing code checks what the code does, not what was required.

## 1. RED - Write a Failing Test

One minimal test showing what should happen.

- One behavior ("and" in the name? split it)
- A name that describes the behavior
- Real code, with mocks only when unavoidable (hyperpowers:testing-anti-patterns)
- List now the edge cases and errors the requirement implies; each gets its own RED-GREEN cycle (step 6)

Examples in Rust, Swift, and TypeScript, with test commands: [resources/language-examples.md](resources/language-examples.md).

A test that is hard to write is telling you the design is hard to use. Simplify the interface, or inject the dependencies, before implementing.

## 2. Verify RED - Watch It Fail

**MANDATORY. Never skip.** Run the test and read the failure:

- It **fails**, rather than erroring on syntax. An error: fix it and re-run until it fails properly.
- The message is the one you expected ("function not found", or the assertion), because the feature is missing. If you can't explain the failure, keep fixing the test until you can.
- It did not pass. A test that passes immediately checks behavior that already exists and proves nothing: fix the test, or delete the code if you wrote it first.

**You run it.** Run the single test directly and read its failure message yourself. A summarizing runner (e.g. the test-runner agent) returning "1 failed" is NOT RED evidence — the required evidence is the failure message showing the feature is missing. Delegate only full-suite runs to test-runner.

## 3. GREEN - Write Minimal Code

The simplest code that passes the test. No features the test doesn't require, no refactoring of other code, no improvements beyond the test.

No comment narrates the change or explains why it was made; that is the commit message's job. The default is no comment, and one that stays states a hazard the code cannot show, in a sentence (`skills/common-patterns/prose-style.md`, Comment Policy).

## 4. Verify GREEN - Watch It Pass

**MANDATORY.** The new test passes, every other test still passes, and there are no errors or warnings. If the new test fails, fix the code, not the test. If another test fails, fix it before going on.

## 5. REFACTOR - Clean Up

Only after green, and staying green: remove duplication, improve names, extract helpers, cut noise comments and correct stale docstrings in the files you changed (`skills/common-patterns/prose-style.md`, Boy-Scout Rule). Add no behavior.

## 6. Repeat

Next failing test for the next behavior.

</the_process>

<verification_checklist>

Before marking work complete:

- [ ] Every new function or method has a test
- [ ] You watched each test fail, for the expected reason, before implementing
- [ ] Each test got the minimal code that passes it
- [ ] Edge cases and errors are covered
- [ ] Tests use real code, with mocks only where unavoidable
- [ ] No comment narrates the change
- [ ] All tests pass with no warnings

**Can't check all boxes?** You skipped TDD. Start over.

</verification_checklist>

<integration>
**Calls:** hyperpowers:testing-anti-patterns, hyperpowers:verification-before-completion, and the hyperpowers:test-runner agent for full-suite runs.

**Called by:** hyperpowers:fixing-bugs, hyperpowers:executing-plans, hyperpowers:refactoring-safely.

More worked cycles: [resources/example-workflows.md](resources/example-workflows.md).
</integration>
