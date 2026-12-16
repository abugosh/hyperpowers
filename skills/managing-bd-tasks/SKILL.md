---
name: managing-bd-tasks
description: Use for advanced bd operations on an epic in flight - splitting tasks mid-flight, merging duplicates, changing dependencies, bulk status updates, recovering from mistakes
---

<skill_overview>
Advanced bd operations for managing complex task structures; bd is the source of truth for this repo's execution state, keep it accurate. (Shared plan documents may sit above bd in multi-service work — see skills/common-patterns/loop-interfaces.md.)
</skill_overview>

<rigidity_level>
HIGH FREEDOM - These are operational patterns, not rigid workflows. Adapt them while holding to the principles: keep bd accurate, merge don't delete, document changes, update as you go.
</rigidity_level>

<when_to_use>
Splitting a task that turned out too large, merging duplicates, changing dependencies after work started, bulk updates, recovering from a mistake, archiving an epic, querying bd for status.

**Basic operations** (create, show, close, update) are in skills/common-patterns/bd-commands.md. Naming, priorities, and sizing are in [resources/task-naming-guide.md](resources/task-naming-guide.md).

Use the bd CLI, never `.beads/issues.jsonl` directly. Work that outlives the epic is a forge issue, not a bd task (`skills/using-hyper/SKILL.md`, Where work is tracked).
</when_to_use>

<operations>
`bd update --design` replaces the whole field. Every design update below starts from `bd show` and carries the existing text forward.

## Operation 1: Split a Task Mid-Flight

**When:** the remaining work is clearly beyond the hard ceiling (`skills/common-patterns/pipeline-constants.md`) or spans several areas. Split when you discover it. Having started is not a reason to push through. If you can't see where to divide it, ask the user.

**1. Create a subtask per slice of the remaining work**, each with a self-contained spec under the ceiling (`skills/common-patterns/spec-templates.md`, simple tier). `## Why` says what it was split from and what it builds on:

```bash
bd create "Password hashing" --type task --priority 1 \
  --description "bcrypt hashing split out of bd-5" --design "
## Goal
Hash passwords with bcrypt before storage and verify hashes on login.

## Why
Split out of bd-5 — the login endpoint (bd-12) depends on this logic existing first.

## Changes
- \`src/auth/password.ts\`: hash passwords with bcrypt before storage
- \`src/auth/password.ts\`: verify a submitted password against the stored hash

## Verification
- Manual: a new user's stored password is a bcrypt hash; the correct password logs in, an incorrect one fails
- Pre-commit hooks passing
"
# Returns bd-14. Create bd-12 (auth endpoints) and bd-13 (sessions) the same way.
```

**2. Link them** to each other and to the original task's epic:

```bash
bd dep add bd-12 bd-14                     # bd-12 depends on bd-14
bd dep list bd-5 -t parent-child           # shows the parent epic, e.g. bd-1
bd dep add bd-12 bd-1 --type parent-child  # repeat for every subtask
bd list --parent bd-1 --all -n 0           # confirm the epic's children
```

**3. SRE review (REQUIRED).** An unreviewed split spec is what this operation exists to prevent. Dispatch one fresh subagent covering all the new subtasks, with no model override:

```
Agent tool:
  subagent_type: "general-purpose"
  prompt: |
    Load the skill hyperpowers:sre-task-refinement with the Skill tool and
    run its SINGLE-TASK MODE against bd-12, bd-13, bd-14.
    Inputs: bd show bd-12, bd show bd-13, bd show bd-14; bd show bd-1 for
    epic requirements context.
    Spec edits follow the skill's Authority rule.
    Return: per-task verdict (APPROVE / NEEDS REVISION / REJECT) with one-line
    reasons and an exact list of bd updates applied.
```

Apply NEEDS REVISION fixes before starting any subtask.

**4. Close the original** once its design records what was completed and where the rest went:

```bash
bd update bd-5 --design "[existing design]

## Status
✓ Login form completed
✗ Remaining work split: bd-14 password hashing (first), bd-12 auth endpoints, bd-13 sessions
"
bd close bd-5 --reason "Split into bd-12, bd-13, bd-14"
```

**5. Work them in order.** `bd ready` shows the first unblocked one.

## Operation 2: Merge Duplicates

Closing a duplicate without reading it loses whatever only it said.

1. `bd show` both. Keep the one with the more complete design, more work done, or more dependents.
2. Rewrite the kept task's design to cover both, and say in `## Why` what came from the other: "Merged from bd-9, which added the update path; bd-7 only covered creation."
3. Move the dependents: for each issue in `bd dep list bd-9 --direction=up`, `bd dep remove bd-10 bd-9` then `bd dep add bd-10 bd-7`. Then give bd-7 anything bd-9 itself was waiting on (`bd dep list bd-9`, ignoring its parent epic).
4. Close the other with a reference: `bd close bd-9 --reason "Duplicate: merged into bd-7"`.

## Operation 3: Change Dependencies

```bash
bd dep remove bd-10 bd-9
bd dep add bd-10 bd-11             # across epics works too
bd dep list bd-10                  # what bd-10 depends on
bd dep list bd-10 --direction=up   # what depends on bd-10
```

Then update the dependent task's design: name the new dependency in `## Why` and use it in the steps. A spec that doesn't mention what it waits for sends its executor in blind.

## Operation 4: Bulk Updates

List, review, act, verify:

```bash
bd list --parent bd-1 --status open -n 0 --json | jq -r '.[] | select(.title | startswith("test:")) | .id' > /tmp/ids
cat /tmp/ids                                     # review before acting
[ -s /tmp/ids ] && bd close $(cat /tmp/ids)      # close takes several ids
# then re-run the bd list line without the redirect: it should print nothing
```

For closing finished work, reopening related tasks, or changing priorities. Never to hide unfinished tasks.

## Operation 5: Recover from Mistakes

- **Closed by accident:** `bd update bd-15 --status open` (or `in_progress`)
- **Wrong dependency:** `bd dep remove`, then `bd dep add`
- **Design overwritten:** `bd history bd-10 --json | jq -r '.[].Issue.design'` prints the design at each earlier commit, newest first; write the right one back with `bd update --design`
- **Epic structured wrong:** create new tasks with the right structure, move the work, and close the old ones with a reference. Don't delete; the trail matters.

## Other

- **Archive an epic:** `bd close bd-1 --reason "Archived"`
- **Metrics:** `bd list --json -n 0` through `jq`
</operations>

<red_flags>
- Several tasks in progress at once → focus on one
- A task in progress for days → blocked, or too large
- Many open tasks with no dependencies → nothing says what comes first
- An epic with 20+ tasks → split the epic
- A closed task with unmet criteria → not done, reopen it
</red_flags>

<verification_checklist>
- [ ] bd matches reality, and ready tasks are actually unblocked
- [ ] Nothing from a merged duplicate was lost
- [ ] Changed dependencies are in the dependent tasks' designs
- [ ] Split-created specs passed SRE review
- [ ] Every task belongs to an epic
</verification_checklist>

<integration>
**Calls:** hyperpowers:sre-task-refinement (single-task mode, Operation 1).

**Related:** hyperpowers:writing-plans (specs for tasks that lack them), hyperpowers:executing-plans (working through tasks), hyperpowers:verification-before-completion (before closing).
</integration>
