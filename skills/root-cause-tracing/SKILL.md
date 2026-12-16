---
name: root-cause-tracing
description: Use when errors occur deep in execution - traces bugs backward through call stack to find original trigger, not just symptom
---

<skill_overview>
Bugs manifest deep in the call stack; trace backward until you find the original trigger, then fix at source, not where the error appears.
</skill_overview>

<rigidity_level>
MEDIUM FREEDOM - Follow the backward trace strictly; adapt instrumentation and debugging techniques to your language and tools.
</rigidity_level>

<when_to_use>
- The error surfaces deep in execution, or in utility or library code, at the end of a long call chain
- It is unclear where the invalid value came from: "Database rejects empty string", "File not found: ''", a null dereference
- Something appears during a test run and you don't know which test causes it
</when_to_use>

<the_process>
## 1. Read the Symptom

Read the complete error and the whole stack.

```
Error: Invalid email format: ""
  at validateEmail (validator.ts:42)
  at UserService.create (user-service.ts:18)
  at ApiHandler.createUser (api-handler.ts:67)
```

Don't fix it here. The validator is right to complain.

## 2. Trace Backward

Find the code that directly failed, then ask of each caller in turn: where did it get this value? Keep going until you reach the code that **created** the bad value rather than passed it on.

```typescript
// validator.ts:42    throws because email is ""
// user-service.ts:18 passes request.email on
// api-handler.ts:67
const userRequest = { name: req.body.name, email: req.body.email || "" };  // created here
```

When the stack doesn't show it, see Seeing the Values below. Don't guess at the chain.

## 3. Ask Why It Was Created

The first suspicious line is not yet the root cause. Why does this default exist? Is the value optional or required, according to the API docs and the schema? Swapping `|| ""` for `|| "noreply@example.com"` fixes the error and fills the database with fake emails. The cause is that the API accepts a request it should reject.

## 4. Fix at Source

Write the regression test first (hyperpowers:test-driven-development).

```typescript
if (!req.body.email) return Response.badRequest("Email is required");
```

Then check whether other code paths make the same mistake.

## 5. Add Defense at Each Layer

After the source fix, make each layer the bad value passed through check its own assumption: an assertion in the service, an invariant error in the utility. This backs the fix up and never replaces it.
</the_process>

<debugging_approaches>
## Seeing the Values

**Instrument it.** Print the value and a backtrace where the error appears, then at each layer above:

```rust
eprintln!("DEBUG validate_email: {:?}\n{}", email, std::backtrace::Backtrace::force_capture());
```

In tests use `eprintln!()` or `console.error()`, not the logger, which may be suppressed. Then `cargo test 2>&1 | grep "DEBUG validate_email" -A 60` and look for the test file and line that start the chain. For an intermittent failure, leave the instrumentation in until it reproduces.

**Use a debugger.** Batch-mode commands you can run yourself are in [debugger-reference.md](../debugging-with-tools/resources/debugger-reference.md). When it takes an interactive session, give the user the breakpoint, the frames to walk (`bt`, `up`, `frame variable`), and the values to send back.

## Finding Which Test Pollutes

Run the test files one at a time and stop at the first that leaves the evidence behind, or bisect by halves when the suite is large. Remove the evidence first, then:

```bash
for test in $(find tests -name '*.test.ts'); do
  npm test "$test"
  if [ -e <path that should not exist> ]; then echo "FOUND POLLUTER: $test"; break; fi
done
```
</debugging_approaches>

<examples>
<example>
<scenario>A trace that ends in test setup</scenario>

`git init` fails deep in a utility with an empty directory. A check there would hide the problem. The trace:

```
1. git init runs with cwd=""
2. WorkspaceManager.init(projectDir="")
3. Session.create(projectDir="")
4. Test: Project.create(context.tempDir)
5. ROOT CAUSE: the test reads context.tempDir at top level, before beforeEach assigns it
```

The source fix makes the early read impossible: `tempDir` becomes a getter that throws "tempDir accessed before beforeEach!". Then the defenses: Project rejects an empty directory, Workspace requires the path to exist, and git init refuses to run outside the temp directory during tests.
</example>
</examples>

<verification_checklist>
- [ ] Traced the whole chain to where the bad value was created, not just passed
- [ ] Can say why it was created
- [ ] Fixed at that source, with a test that reproduces the original bug
- [ ] Checked other code paths for the same pattern
- [ ] Added a check at each layer the value passed through

**Can't check all boxes?** Keep tracing backward.
</verification_checklist>

<integration>
**Called by:** hyperpowers:debugging-with-tools (Phase 2), hyperpowers:opt (origin or symptom).

**Calls:** hyperpowers:test-driven-development, hyperpowers:verification-before-completion.
</integration>
