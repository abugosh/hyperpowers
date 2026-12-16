---
name: building-hooks
description: Use when creating Claude Code hooks - covers the keep-criterion for whether a hook should exist, real hook events and schemas, the two hook jobs (context injection, PreToolUse enforcement), and mandatory contract testing
---

<skill_overview>
Claude Code hooks do two jobs here: **context injection** (`SessionStart` and `UserPromptSubmit` return text that reaches the model) and **enforcement** (`PreToolUse` denies a tool call before it runs). Before either, the keep-criterion decides whether a hook should exist at all. Most "make Claude stop doing X" requests belong in a skill or `CLAUDE.md`.
</skill_overview>

<rigidity_level>
MEDIUM FREEDOM - Two things are non-negotiable: run the keep-criterion before building any enforcement hook, and ship contract-test fixtures written against Claude Code's real schema, with a green `./hooks/test/contract-test.sh`, before wiring it. Language, structure, and log format adapt to the job.
</rigidity_level>

<when_to_use>
- Delivering text into the model's context at session start or prompt submit
- Denying a specific, mechanically detectable tool call that keeps slipping past prompt-level rules

**Never for:** a behavior problem that fails the keep-criterion, anything that needs LLM reasoning (hooks are deterministic scripts), slow work (hooks sit on the critical path), or "enforcement" on an event that can't enforce.
</when_to_use>

<keep_criterion>
An enforcement hook earns its place only when the failure is all three (HOOKS.md, The Keep-Criterion, is the source of truth):

> (a) mechanically checkable at a tool boundary, (b) recurrent despite
> prompt-level instruction, and (c) cheap to verify against Claude Code's
> real I/O contract.

**Passes:** `version-bump-guard`. A missed version bump is checkable from the command and git state, kept happening, and is covered end to end by contract tests.

**Fails:** the edit-log and Stop-reminder pipeline deleted on 2026-07-07 (HOOKS.md, History). It read fields Claude Code does not send and emitted `permissionDecision` from events where that does nothing, so it never blocked anything despite being labeled "(blocking)".

Most behavior problems fail (a) or (b). Put a MUST rule in the governing skill or `CLAUDE.md`; that is where behavior rules belong.
</keep_criterion>

<blocking_facts>
- **`PreToolUse` with `permissionDecision: deny` is the only way to block a tool call before it runs.** It is the only enforcement this plugin uses.
- **`permissionDecision` does nothing outside `PreToolUse`.** By `PostToolUse` the tool has already run.
- **Exit code 1 never blocks.** The message is surfaced and execution proceeds, so `... || exit 1` enforces nothing. Only exit code 2 is a blocking error.
- The platform can block on other events, through exit 2 or a top-level `decision: "block"`: `Stop` can prevent stopping, `UserPromptSubmit` can block a prompt. This plugin uses neither, because no case has passed the keep-criterion.
</blocking_facts>

<hook_events>
| Event | Fires | Capability |
|-------|-------|------------|
| SessionStart | session begins or resumes (source: startup / resume / clear / compact) | cannot block; stdout / `additionalContext` reaches context |
| UserPromptSubmit | before Claude processes a prompt | can block (`decision: "block"` erases the prompt); stdout becomes context; 30s default timeout |
| PreToolUse | before a tool call | `hookSpecificOutput.permissionDecision` allow/deny/ask; matcher = tool name |
| PermissionRequest | when a permission dialog would appear | can allow/deny via `hookSpecificOutput.decision` |
| PostToolUse | after a tool call succeeds | cannot block; `decision: "block"` only feeds a reason back to Claude |
| PostToolUseFailure | after a tool call fails | the real failure event (there is no "tool-error" event); cannot block |
| Stop | when Claude finishes responding | can prevent stopping (exit 2 / `decision: "block"`; `stop_hook_active` guard, hard cutoff after 8 consecutive blocks) |
| SubagentStop | subagent finishes | as Stop, for subagents |
| PreCompact | before context compaction | can block compaction; rarely needed |
| SessionEnd | session terminates | cannot block; 1.5s default timeout |

About 30 events exist. Check any event you use against https://code.claude.com/docs/en/hooks before writing a fixture for it.

The default timeout is 600 seconds except where the table says otherwise. **All matching hooks run in parallel**: a `10-` or `20-` filename prefix orders nothing. If one hook needs another's output, combine them or share a file.
</hook_events>

<schemas>
Hooks receive JSON on **stdin** and return JSON on **stdout**.

**Every event:** `session_id`, `cwd`, `hook_event_name`

**Added per event:**
- `PreToolUse` — `tool_name`, `tool_input`, `tool_use_id`
- `PostToolUse` — the `PreToolUse` fields plus `tool_response`
- `UserPromptSubmit` — `prompt`
- `SessionStart` — `source`

**Output:**
- Context: `{"hookSpecificOutput": {"hookEventName": "...", "additionalContext": "..."}}`
- Enforcement: `{"hookSpecificOutput": {"hookEventName": "PreToolUse", "permissionDecision": "deny", "permissionDecisionReason": "..."}}`

**Fail open.** Every error path — unparseable stdin, a failed command, a missing file, unexpected state — exits 0 with no output, which Claude Code reads as "allow". A bug in a hook must never block work: false-allows are acceptable, false-denies are not.
</schemas>

<worked_examples>
Read the one that matches your job. They are the only two hooks this plugin ships, and HOOKS.md documents both.

- **Context injection:** `hooks/session-start.sh` reads the using-hyper skill and emits it as `additionalContext`. It has nothing to deny, so the keep-criterion does not apply. Copy its output wrapper exactly.
- **Enforcement:** `hooks/pre-tool-use/02-version-bump-guard.py` denies a push of the default branch that changes the plugin without a version bump. Three things to copy: it is inert outside plugin repos; it tokenizes the command instead of searching for "push", so an echoed "push" never trips it and `time git push` does; and a `try/except` around `main()` exits 0.
</worked_examples>

<building_a_new_hook>
1. **Run the keep-criterion** (enforcement hooks only). If any leg fails, stop; it is a prompt-level fix.
2. **Design it to fail open.**
3. **Write fixtures first** in `hooks/test/contract-test.sh`, against the official schema, never against what the hook assumes. A test that encodes the hook's own mistake passes forever.
4. **Implement** until `./hooks/test/contract-test.sh` is green. It builds throwaway git repos, pipes fixture JSON through the live scripts, and asserts on their output.
5. **Wire it** into `hooks/hooks.json` (matcher and `hooks` array).
6. **Document it** in HOOKS.md: event, input, output, what it guards, how it fails open.

Run the contract tests after any change to an existing hook too.

A hook that "works when I try it manually" but has no fixture is not done. To look at one case by hand:

```bash
printf '%s' '{"tool_name":"Bash","tool_input":{"command":"git push"},"cwd":"/path/to/repo"}' \
  | python3 hooks/pre-tool-use/02-version-bump-guard.py; echo "exit=$?"
```
</building_a_new_hook>

<security>
Hooks run with your credentials and full system access. Use absolute paths, touch only what the hook needs, and keep secrets out of anything it logs.

The model's tool input is untrusted data. Inspect it, never execute it:

```bash
cmd=$(jq -r '.tool_input.command')
eval "$cmd"                       # ❌ runs whatever the model produced
case "$cmd" in *"rm -rf /"*) ...  # ✅ reads it and decides
```
</security>

<verification_checklist>
Before calling a hook done:
- [ ] An enforcement hook passes all three keep-criterion legs, in writing
- [ ] Fixtures match the real schema, and `./hooks/test/contract-test.sh` is green
- [ ] Every error path exits 0 and allows
- [ ] It is fast
- [ ] Wired in `hooks/hooks.json` and documented in HOOKS.md

**Can't check all boxes?** It's not ready.
</verification_checklist>

<integration>
**Source of truth:** HOOKS.md. When this skill and HOOKS.md disagree, HOOKS.md wins; update it when you add or change a hook.

**Related:** hyperpowers:verification-before-completion, hyperpowers:testing-anti-patterns (the self-confirming fixture).

**Guides:**
- [resources/hook-examples.md](resources/hook-examples.md) — 6 complete examples; Example 6 is the enforcement one
- [resources/hook-patterns.md](resources/hook-patterns.md) — 14 reusable techniques (path validation, project-root detection, caching)
- [resources/testing-hooks.md](resources/testing-hooks.md) — testing at four levels
</integration>
