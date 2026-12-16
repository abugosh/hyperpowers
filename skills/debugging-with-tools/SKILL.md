---
name: debugging-with-tools
description: Use when encountering bugs or test failures - systematic debugging using debuggers, internet research, and agents to find root cause before fixing
---

<skill_overview>
Random fixes waste time and create new bugs. Always use tools to understand root cause BEFORE attempting fixes. Symptom fixes are failure.
</skill_overview>

<rigidity_level>
MEDIUM FREEDOM - Complete the phases in order: investigate, hypothesize, test, fix. Adapt the tools to the language and context. Never skip investigation or guess at a fix.
</rigidity_level>

<when_to_use>
Any technical issue: test failures, bugs, unexpected behavior, build failures, integration issues, performance problems.

Above all when one quick fix looks obvious, when time is short, or when the last fix didn't work. "The fix is obvious", "just a quick try", and "no time for debugging" are the cases this skill is for.
</when_to_use>

<the_process>

## Phase 1: Investigate with Tools

Gather evidence before attempting any fix.

**1. Read the complete error**: the whole message, every stack frame, the line numbers, paths, and error codes.

**2. Search first.** Dispatch `hyperpowers:internet-researcher` with the exact error text and the library version:

```
"Search for error: [exact error message]
- Check Stack Overflow solutions
- Look for GitHub issues in [library] version [X]
- Find official documentation explaining this error
- Check if this is a known bug"
```

**3. Inspect the state.** Find out what the values actually are at the failure. Either:
- Run a debugger in batch mode yourself, or add temporary instrumentation: a print of the variables, an assertion on the assumption. Commands are in [resources/debugger-reference.md](resources/debugger-reference.md).
- When only an interactive session will do, give the user the exact commands, what to inspect at the breakpoint, and what to send back.

**4. Investigate the code around it.** Dispatch `hyperpowers:codebase-investigator`:

```
"Error occurs in function X at line Y.
Find:
- How is X called? What are the callers?
- What does variable Z contain at this point?
- Are there similar functions that work correctly?
- What changed recently in this area?"
```

## Phase 2: Form a Hypothesis

From the evidence, state what you know, a theory that explains it, and a prediction that would test the theory:

```
Known: Error "null pointer" at auth.rs:45 when email is empty
Theory: Empty email bypasses validation, passes null to login()
Prediction: Adding validation before login() will prevent the error
```

**Error deep in execution, origin unclear?** Use hyperpowers:root-cause-tracing to trace back to the original trigger before forming a hypothesis.

## Phase 3: Test the Hypothesis

Make the smallest change that tests the prediction, run the reproduction, and read the result. Rejected: return to Phase 1 with what you learned. Confirmed: go on.

## Phase 4: Fix the Root Cause

1. Write a test that reproduces the bug and watch it fail (hyperpowers:test-driven-development)
2. Fix the cause, not the place it surfaced, with a minimal change
3. Look for the same cause elsewhere. One endpoint missing an ownership check usually means the check has no home, and a fix to that endpoint alone brings the bug back next door.
4. Watch the test pass, then run the full suite (hyperpowers:test-runner)
5. Remove the temporary instrumentation and commit

</the_process>

<examples>
<example>
<scenario>The obvious fix adds dead code</scenario>

`test_login_expired_token` expects `Err(TokenExpired)` and gets `Ok(User)`. "The expiration check is wrong", so a second check goes in:

```rust
if token.expires_at < now() { return Err(AuthError::TokenExpired); }
```

The test still fails. Printing the values would have shown why:

```
DEBUG: expires_at = 2099-01-01T00:00:00Z, now = 2024-01-15T10:30:00Z
```

The check was right and the token was wrong: `create_token()` hardcodes 2099. The fix belongs there.
</example>
</examples>

<verification_checklist>

Before proposing any fix:
- [ ] Read the complete error
- [ ] Dispatched internet-researcher if the error was unclear
- [ ] Inspected the actual state with a debugger or instrumentation
- [ ] Dispatched codebase-investigator to understand the surrounding code
- [ ] Tested a hypothesis drawn from that evidence, and it held

Before committing:
- [ ] A test that failed before the fix passes after it
- [ ] The fix addresses the cause, and other places with the same cause were checked
- [ ] Full suite passes; temporary instrumentation is gone

</verification_checklist>

<integration>
**Calls:** hyperpowers:root-cause-tracing, hyperpowers:test-driven-development, and the internet-researcher, codebase-investigator, and test-runner agents.

**Called by:** hyperpowers:fixing-bugs, and any skill that meets unexpected behavior.

Full walkthrough: [resources/debugging-session-example.md](resources/debugging-session-example.md).
</integration>
