# Common Anti-Patterns

Anti-patterns that apply across multiple skills. Reference this to avoid duplication.

## Language-Specific Anti-Patterns

### Rust

```
❌ No unwrap() or expect() in production code
   Use proper error handling with Result/Option

❌ No todo!(), unimplemented!(), or panic!() in production
   Implement all code paths properly

❌ No #[ignore] on tests without a forge issue reference
   Fix or track broken tests

❌ No unsafe blocks without documentation
   Document safety invariants

❌ Use proper array bounds checking
   Prefer .get() over direct indexing in production
```

### Swift

```
❌ No force unwrap (!) in production code
   Use optional chaining or guard/if let

❌ No fatalError() in production code
   Handle errors gracefully

❌ No disabled tests without a forge issue reference
   Fix or track broken tests

❌ Use proper array bounds checking
   Check indices before accessing

❌ Handle all enum cases
   No default: fatalError() shortcuts
```

### TypeScript

```
❌ No @ts-ignore or @ts-expect-error without a forge issue reference
   Fix type issues properly

❌ No any types without justification
   Use proper typing

❌ No .skip() on tests without a forge issue reference
   Fix or track broken tests

❌ No throw in async code without proper handling
   Use try/catch or Promise.catch()
```

## General Anti-Patterns

### Code Quality

```
❌ No TODOs or FIXMEs without a forge issue reference
   Track work in the forge issue tracker, not in code comments
   (skills/common-patterns/forge-detection.md, Issues; bd holds epics in flight, never a backlog)

❌ No stub implementations
   Empty functions, placeholder returns forbidden

❌ No commented-out code
   Delete it - version control remembers

❌ No debug print statements in commits
   Remove console.log, println!, print() before committing

❌ No "we'll do this later"
   Either do it now or propose a forge issue at a gate and reference it

❌ No comments written for the reviewer
   "Pinned: drop this and C1 reds", "not defensive padding", "do not simplify"
   — that is evidence and argument; it lives in the test, the commit body,
   and bd notes (skills/common-patterns/prose-style.md, Comment Policy)

❌ No comment that proves its own claim
   State the hazard in a sentence. The proof has a home, and it is never the code

❌ No comment that records lineage
   What the value was, who asked, which ticket, what was tried — git history
   and the forge issue hold that (skills/common-patterns/prose-style.md, Comment Policy)
```

### Testing

```
❌ Don't test mock behavior
   Test real behavior or unmock it

❌ Don't add test-only methods to production code
   Put in test utilities instead

❌ Don't mock without understanding dependencies
   Understand what you're testing first

❌ Don't skip verifications
   Run the test, see the output, then claim it passes
```

### Process

```
❌ Don't commit without running tests
   Verify tests pass before committing

❌ Don't create MR without running full test suite
   All tests must pass before MR creation

❌ Don't skip validations
   Always run lint, typecheck, tests before committing

❌ Don't force push without explicit request
   Respect shared branch history

❌ Don't assume backwards compatibility is desired
   Ask if breaking changes are acceptable

❌ Don't accept a multi-section report in a subagent's final message
   Reports travel by file; the return is one line (report-file-contract.md)

❌ Don't ask a question without its setting and a concrete example
   The user does not have the author's context (question-format.md, The Card)
   - The user's replies: "Explain that One Date decision, I'm not sure if I
     follow, give a couple examples", "Not sure what this means"
   - No internal ids: name the thing by what it does

❌ Don't hold a finished lane for the user
   Approved work goes up as an MR and its epic closes (executing-plans, Lane
   Completion)
   - What could not be validated is an unresolved thread on the MR, never a
     sentence in its description

❌ Don't write a path into an installed plugin in a brief, skill, or agent
   Planner briefs pinned 3.50.0, 3.50.1, and 3.51.0, and each was stranded by
   the next bump. Name the skill and load it with the Skill tool
   (run-contract.md, Planner brief)

❌ Don't keep a run's reports or worktrees in a scratchpad or /tmp
   A crash on 2026-12-15 cleared both; the run directories survived
   (run-contract.md, The run directory)

❌ Don't file a follow-up ticket as the exit for real-but-awkward work
   Tickets are the operator's call (loop-interfaces.md, Opt disposition)
   - Price the work: files, tests, size, the scope line it crosses
   - Ask: bring in / defer / drop — never propose the defer yourself
   - A run that ends in new tickets is the exception

❌ Don't file work that outlives the epic in bd
   bd holds the epic in flight; the forge issue is the ask
   (skills/using-hyper/SKILL.md, Where work is tracked)
   - Bugs outside an epic, review follow-ups, resolve-tension work → forge issue
   - Proposed at a gate with title and body; filed only on approval
   - A decline is recorded, never silent

❌ Don't add a stop or a re-approval a skill does not name
   An election is the gate; a second question on the same decision is oversight
   the user did not ask for (peek: 64 of 97 runs asked twice after the report,
   117 of ~118 delivery approvals went through unchanged; opt: 136 of 143
   send gates took the first option, none held)
   - Deliver what was elected; escalate only on a failure the skill names
   - "To be safe" is the rationalization, not a reason

❌ Don't ask where a skill elects
   A skill that names its own election delivers it unasked and records it in
   its report (peek, Step 6: the first option was taken on 257 of 258 comment
   and approval questions, every offered fix on 155 of 162; opt, Step 5: the
   lead's dispositions were accepted as proposed in 121 of 124 batch rounds)
   - A hold names a reason the review found; "nobody is watching" is not one
   - What only the user can grant goes to the author as a question, never
     granted for them

❌ Don't re-review a round that found only convention gaps
   The lead's verified fix closes it (pipeline-constants.md, Round Caps)
   - Some epics went three rounds on comment wording and then stopped to ask

❌ Don't require a fix on a re-review for anything below Critical
   Each required fix resets the approval and buys another full review of new
   code (peek: 24 of 47 later-round runs held their approval; two raters both
   found a must-fix behind none of those holds, one rater behind 3; the 22
   reviews that followed cost about $370)
   - An Important found on a re-review goes out as a marked Suggestion, with
     the approval (skills/peek/SKILL.md, Step 5)
   - A reproduced wrong result or private-data exposure is Critical in any
     round and still holds (pipeline-constants.md, Severity Anchor)

❌ Don't block a colleague's merge on a cost the next change pays
   On peek a `Maintainer cost:` line alone is a Suggestion
   (pipeline-constants.md, Severity Anchor): 64 of 116 Importants behind held
   approvals rested on one, no rater called any of them must-fix, and in 19
   of 55 held runs nothing else blocked

❌ Don't add or change a rule in a skill or agent prompt without a recorded observation
   The lead authors from evidence; a hypothesis is a question for the user
   (skills/writing-skills/SKILL.md)
   - Subagents: a fresh-agent editor pass, one live use or fixture when
     behavior is uncertain, the A/B probe when removing a guard
   - A sentence an observation falsified is cut, never qualified
```

## Refactoring Anti-Patterns

After refactoring, old code is dead code. Delete it.

```
❌ No fallback code after refactoring
   Old implementation should be DELETED, not kept as fallback
   - If new code works, old code is unnecessary
   - If new code doesn't work, fix it - don't keep old code "just in case"

❌ No "use old/legacy" conditionals
   Feature flags for old implementations = incomplete refactoring
   - USE_LEGACY_*, ENABLE_OLD_*, FALLBACK_TO_*
   - if (useLegacy) { oldImplementation() }
   - These should trigger immediate deletion of old code

❌ No backwards compatibility shims (unless external API)
   Internal code doesn't need backwards compatibility
   - Shims for internal callers = incomplete migration
   - Fix all callers, then delete the shim
   - Only external APIs may need temporary backwards compat

❌ No orphaned tests
   Tests must test current functionality, not removed code
   - Tests for deleted functions = orphaned tests
   - Tests importing removed modules = orphaned tests
   - Delete or update these tests

❌ No deprecation markers without timeline
   Either remove now or propose a forge issue with a removal date
   - @deprecated without action = "keep forever"
   - Every @deprecated needs: forge issue reference + removal date
   - If no external consumers, just delete it now

❌ No "V2" without removing V1
   Version suffixes = incomplete migration
   - authenticateV2() means authenticate() is dead
   - Rename V2 to the canonical name after migration
   - Delete all Vn-1 variants
```

## Project-Specific Additions

Each project may have additional anti-patterns. Check CLAUDE.md for:
- Project-specific code patterns to avoid
- Custom linting rules
- Framework-specific anti-patterns
- Team conventions
