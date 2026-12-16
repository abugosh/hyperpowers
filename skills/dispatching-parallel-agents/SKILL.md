---
name: dispatching-parallel-agents
description: Use when facing 3+ independent failures that can be investigated without shared state or dependencies - dispatches multiple Claude agents to investigate and fix independent problems concurrently
---

<skill_overview>
When facing 3+ independent failures, dispatch one agent per problem domain to investigate concurrently. Verify independence first, dispatch all in a single message, wait for every agent, check for conflicts, then verify the whole.
</skill_overview>

<rigidity_level>
MEDIUM FREEDOM - The six steps and their order are fixed, and the independence check is mandatory. Adapt the agent prompts to the problem.
</rigidity_level>

<when_to_use>
Three or more failures, in different files or subsystems, each understandable without the others.

**Don't use when:**
- There are only two: coordination costs more than it saves, so do them in sequence
- The failures may share a root cause, or fixing one may fix others
- Agents would edit the same files
- You don't yet know the system well enough to tell
</when_to_use>

<the_process>
**Announce:** "I'm using hyperpowers:dispatching-parallel-agents to investigate these independent failures concurrently."

Track the six steps in the repo's tracker (bd when the repo uses beads, TodoWrite otherwise).

## Step 1: Verify Independence

Different subsystems are not evidence of independence. For each pair of failures, ask:

1. Would fixing A affect B?
2. Do they touch the same code or files?
3. Do they share an error pattern, or a start date?

A yes to 1 puts them in one domain, handled by one agent. A yes to 2 or 3 means look closer: separate areas of the code with separate causes can stay apart, a shared cause cannot.

```
auth.test.ts, db.test.ts, api.test.ts failing
Does fixing auth affect db? NO
Does fixing db affect api?  YES - the API reads through db
→ 2 domains: auth | db + api. Below 3, so work them in sequence.
```

Three suites that all say "column not found" after a migration are one problem in three places.

## Step 2: Write One Prompt per Domain

Each prompt carries:

1. **Scope:** the one test file or subsystem, with the failing test names and error messages pasted in
2. **Goal:** what must be true at the end
3. **Constraints:** what not to change, and which shortcut not to take
4. **Output:** the root cause and what changed, file by file

```markdown
Fix the 3 failing tests in src/agents/agent-tool-abort.test.ts:

1. "should abort tool with partial output capture" - expects 'interrupted at' in message
2. "should handle mixed completed and aborted tools" - fast tool aborted instead of completed
3. "should properly track pendingToolCount" - expects 3 results but gets 0

These look like timing or race conditions. Read the tests, find the root cause,
and fix it: event-based waiting in place of arbitrary timeouts, or the abort
implementation if the bug is there. Never just increase a timeout. Don't change
code outside src/agents/.

Return: the root cause, and each file you changed with what changed in it.
```

**Returns that are reports.** A fixer returns a short summary inline. An agent whose return has sections — an investigation, an audit — gets a `Report path:` line and returns under `skills/common-patterns/report-file-contract.md`, so a stall leaves its partial work on disk and the re-dispatch resumes instead of restarting.

## Step 3: Dispatch in a Single Message

Make every Agent call in one message. Calls spread over several messages, each waiting for the last, run in sequence.

Agents run in the background and each return arrives on its own. Triage them as they come in, and start Step 5 only when all of them are in.

## Step 4: Triage Returns

| Return | Do |
|--------|-----|
| Complete: solved, with a specific, checkable summary | Hold it for Step 5 |
| Vague, or went down the wrong path | Re-dispatch with a tighter prompt |
| Needed another domain's result, so it wasn't independent | Re-dispatch after that domain finishes, with its result as context |
| Hit a real blocker | Investigate the blocker yourself, then re-dispatch with what you found |
| Stops mid-sentence | It was a report travelling inline: re-dispatch with a `Report path:` line |

One failed agent is not "the others succeeded, ship it". Every domain is solved or re-investigated.

## Step 5: Check for Conflicts

Read every summary. Did two agents edit the same file? Did they assume contradictory things? Do their domains meet at an integration point?

A conflict means the domains weren't independent. Apply neither fix automatically: resolve it by hand, or merge the domains and have one agent take both. When the agents assumed contradictory things, work out which is right and confirm it with the user before applying.

```
Agent 1: DEFAULT_TIMEOUT = 5000 (its tests were slow)
Agent 3: DEFAULT_TIMEOUT = 1000
→ Why were agent 1's tests slow? An unrelated cause. Fix that, keep 1000.
```

Tell the user which agent fixed what, which conflicts you found, and how you settled them.

## Step 6: Verify Integration

Run the full suite yourself, not only the fixed tests, per hyperpowers:verification-before-completion. An agent's "tests pass" was true before the other changes landed. On a regression, find which agent's change caused it, then decide whether the change or the test is wrong.
</the_process>

<verification_checklist>
- [ ] Independence checked pair by pair; 3 or more domains remained
- [ ] Each prompt had scope, goal, constraints, and output
- [ ] All agents dispatched in one message, and all returned before anything was integrated
- [ ] Every summary read; conflicts resolved by hand
- [ ] Full suite run after integration
- [ ] The user told who fixed what
</verification_checklist>

<integration>
**Uses:** the Agent tool, hyperpowers:verification-before-completion, and the hyperpowers:test-runner agent.

**Related:** hyperpowers:debugging-with-tools for a single failure; hyperpowers:fixing-bugs for the whole bug workflow.
</integration>
