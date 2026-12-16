---
name: fixing-bugs
description: Use when encountering a bug - complete workflow from discovery through tracking (owning epic or forge issue), debugging, test-driven fix, verification, and closure
---

<skill_overview>
Bug fixing is a complete workflow: know where the bug is tracked, debug systematically, write a failing test, fix, verify, commit. Every bug is tracked in the forge issue tracker or owned by an epic, and every bug gets a regression test.
</skill_overview>

<rigidity_level>
LOW FREEDOM - Follow the steps in order. Never skip tracking or the regression test, whatever the size of the fix: "quick fix", "obvious bug", and "just one line" all go through every step.
</rigidity_level>

<when_to_use>
A test failure to fix, a reported bug, unexpected behavior, a regression, a production issue.

**Production emergencies:** hotfix first, but still establish tracking (Step 1) and add the regression test afterward.

**Too big for one sitting:** a fix that needs more than one task's worth of change is an epic, not a bug fix — route to `/hyperpowers:brainstorm` with the forge issue as the ask; the epic's Provenance cites `#<N>`.
</when_to_use>

<the_process>

## 1. Know Where the Bug Is Tracked

Decide this before any code changes. The boundary's one home is `skills/using-hyper/SKILL.md`, "Where work is tracked". A bug is tracked in exactly one of three places, and bd is never one of them.

**Inside an epic.** The bug is in code an in-flight epic owns, or surfaced while executing one of its tasks. The epic is the tracking: executing-plans handles it in the current task or as a reviewer gap-fix task. Record nothing else; Steps 2-6 still govern the fix itself.

**Outside an epic, issue exists.** The user named a forge issue, or an issue read (`skills/common-patterns/forge-detection.md`, Issues) finds one. Record `#<N>` for the commit body.

**Outside an epic, no issue.** Propose one at a gate — the exact title and body, shown before anything is filed:

```
Issue proposal (not yet filed):
  Title: Bug: [clear description]
  Body:
    ## Observed
    [what breaks and for whom]
    ## Reproduction
    1. [step]
    2. [step]
    ## Expected / Actual
    [what should happen / what happens]
    ## Environment
    [version, OS]
File it? (approve / decline / already tracked at <ref>)
```

On approval, create it per forge-detection's Issues section and record `#<N>`. On decline, record `Tracking: declined by user` for the commit body — the bug proceeds untracked by decision, never by omission. At rung 3 (no forge reachable) the proposal is the copy-paste text and the record reads `Tracking: not filed, no forge`.

## 2. Debug Systematically

Load hyperpowers:debugging-with-tools with the Skill tool and follow its Phases 1-3 to the root cause. Steps 3-6 here take the place of its Phase 4. A null check at the crash line is a symptom fix; the question is why the value was null.

The root cause and the tools that found it go in the commit body (Step 6) and in the regression test's name and assertion, never in a tracker write.

## 3. Write the Failing Test (RED)

Load hyperpowers:test-driven-development with the Skill tool. Write a test that reproduces the bug, run it, and watch it fail. A test that passes before the fix does not test the bug. Include the neighboring cases debugging turned up.

```python
def test_rejects_whitespace_email():
    with pytest.raises(ValidationError):
        create_user(email="   ")
```

The test's name and assertion carry what it guards; the issue number lives in the commit body, not in a docstring.

## 4. Implement the Fix (GREEN)

Fix the root cause with the minimal code that passes the test, and watch it pass.

The fix carries no comment about itself. Why the clause or value changed, what was rejected, and which issue asked for it go in the commit body; the forge issue and git history hold the lineage. A comment remains only for a hazard the code cannot show, in one sentence (`skills/common-patterns/prose-style.md`, Comment Policy).

## 5. Verify

Use hyperpowers:verification-before-completion. Through the hyperpowers:test-runner agent, confirm that the regression test and the full suite pass, that there are no new warnings, and that pre-commit hooks pass.

## 6. Classify and Commit

Classify the fix before committing. The evidence for the status is the commit body, not a tracker write.

| Status | Definition | Evidence | Next |
|--------|------------|----------|------|
| **FIXED** | Root cause addressed; regression test and full suite pass | Test output, suite output, root cause | Commit with `Closes #<N>` |
| **PARTIALLY_FIXED** | Some aspects addressed, others remain | What is addressed, with evidence, and what remains | Commit what is fixed; the issue stays open; tell the user what remains in one line. File nothing — a follow-up ticket is the operator's decision (`skills/common-patterns/common-anti-patterns.md`, ticket-as-exit entry) |
| **NOT_ADDRESSED** | The fix misses the actual bug | Why it missed, against the root cause | Return to Step 2; do not commit it as a fix |
| **CANNOT_DETERMINE** | Not enough information to verify | What is missing and how to get it | Gather reproduction data before committing |

```bash
git commit -m "fix: Reject empty email in user creation

Root cause: no validation on the email field at src/auth/user.py:23.
Regression test: tests/test_user.py::test_rejects_whitespace_email
Full suite: 145/145 pass

Closes #123"
```

The `Closes #<N>` line appears only when Step 1 recorded an issue and the status is FIXED; the forge closes the issue when the MR/PR merges into the default branch (`skills/common-patterns/forge-detection.md`, Closing keywords). When Step 1 recorded a decline or an unfiled proposal, the body carries that `Tracking:` line instead. Inside an epic, the executor's `bd: <task-id>` trailer is the record and no Closes line is written.

</the_process>

<verification_checklist>

Before claiming a bug fixed:
- [ ] Tracking decided: owning epic, existing issue, filed issue (approved at the gate), or decline on record
- [ ] Root cause found through debugging-with-tools, and the fix addresses it
- [ ] Regression test seen failing before the fix and passing after
- [ ] Full suite passes
- [ ] Commit body carries root cause, regression test, suite result, and the `Closes #<N>` or `Tracking:` line Step 6 calls for
- [ ] No comment narrates or justifies the fix

</verification_checklist>

<integration>
**Calls:** hyperpowers:debugging-with-tools, hyperpowers:test-driven-development, hyperpowers:verification-before-completion, and the hyperpowers:test-runner agent.

**Called by:** the using-hyper routing table, when a bug is found, reported, or fails a test.
</integration>
