# Hyperpowers

Strong guidance for Claude Code as a software development assistant.

Hyperpowers is a Claude Code plugin that provides structured workflows, best practices, and specialized agents to help you build software more effectively. Think of it as a pair programming partner that ensures you follow proven development patterns.

## Features

### Skills

Reusable workflows for common development tasks:

**Meta:**
- **using-hyper** - Session-start meta-skill: the routing table that sends every task through the right skill chain

**Feature Development:**
- **portent** - Draft or check multiservice phase planning docs in a planning repo; slices conform to the brainstormable-unit schema (`skills/common-patterns/brainstormable-unit.md`)
- **preordain** - Decompose large initiatives into leaf epics with dependencies; escalation target when brainstorming scope exceeds the sizing gate (see `skills/common-patterns/pipeline-constants.md`)
- **consider** - Lightweight Socratic thinking partner for exploring ideas before committing to build; routes to brainstorming or intuition when ready
- **brainstorming** - Interactive design refinement for one epic or several — settles the calls only you can make (how the change will be validated included) and closes with a sign-off page; then, with no further questions, produces each epic (with the problem's origin named) and its complete verified task tree, batch-reviewed by SRE
- **writing-plans** - Expand or repair specs for tasks that lack them (gap-fixes, amendments) — off the standard flow
- **executing-plans** - Builds one or more planned epics as lanes of a run, each in its own worktree: a background executor per task (Sonnet by default, promotable), two-stage review after each (Stage 2 an outcome check answering the lead's questions, full depth on `Review: full` pattern-setting tasks; convention findings fixed by the lead, capability findings re-dispatched), an agent-run validation of the change, and an end-of-epic review; then opens the MR and closes the epic. Choices along the way are recorded defaults, and the run ends with a sign-off page
- **review-implementation** - On-demand re-verification of an implementation against its bd epic spec (post-gap-fix re-check, auditing an epic implemented elsewhere, mid-epic sanity check) — the mainline gate already runs inside executing-plans' completion step
- **finishing-a-development-branch** - Verifies the end-of-epic reviewer's APPROVED marker in the epic's bd notes, then integrates: executing-plans uses its MR path for every finished lane, and you can run it yourself to merge locally, keep, or discard
- **sre-task-refinement** - Reviews the task tree so a cold executor can run each spec: strengthens weak criteria, adds the edge cases that have consequences, trims items no requirement needs; runs in batch against the full tree during brainstorming

**Bug Fixing & Debugging:**
- **debugging-with-tools** - Systematic investigation using debuggers, internet research, and agents
- **root-cause-tracing** - Trace backward through call stack to find original trigger
- **fixing-bugs** - Complete workflow from bug discovery to commit; tracked by the owning epic or a gated forge issue, never a bd issue

**Refactoring & Maintenance:**
- **refactoring-diagnosis** - Identify code/design smells and refactor targets
- **refactoring-design** - Create refactor design with composition, DI, and test strategy
- **refactoring-safely** - Test-preserving transformations in small steps with tests staying green

**Architecture:**
- **intuition** - Brand-informed empirical audit of architecture — finds concern concentration, coupling, shared mutable state, shearing-layer mismatches, workaround cascades, and drift through structured observation; neutral, both pulls of every tension
- **fact-or-fiction** - Opinionated design critique through Rich Hickey's lens — reads the code where change is frequent, names incidental complexity (what is braided, values vs places, information vs mechanism), ranks it by what it costs, and leans; runs alone or as intuition's second read before resolving tensions
- **ponder** - Architecture model ownership — dispatches the ponder subagent for all LikeC4 .c4 file operations (update, bootstrap, review)
- **peek** - Deep parallel-lens review of a branch/MR/PR without a bd spec — runs without a question from `/peek` through delivery: an architect-altitude report that opens with a verdict (APPROVE / APPROVE WITH CHANGES / REQUEST CHANGES), weights the MR's prior review, sits over file:line evidence, and tells the author which findings need a re-review and which they self-certify — on a re-review of an MR that already carries a peek, only a Critical holds and everything below it goes out as a suggestion; the run itself then elects what goes out — mechanical fixes (style cleanups and small, exact code fixes; severe findings always stay with the author) pushed as additive commits, a comment, and a forge approval on APPROVE and APPROVE WITH CHANGES when the reviewer is not the author — records the election in the report, saves the report to a local file, and ends in one line per thing that went out; `report only`, `no fixes`, or `no approval` with the invocation narrows it
- **opt** - Review-response for your own MR/PR — triages incoming review findings against project reality (decline-with-reasoning is first-class), escalates accepted defects to root-cause + bug-class sweeps, applies tiered fixes, then pushes them and posts the thread replies with no approval round; asks only scope decisions and contested or Critical findings, and saves its report to a local file

**Quality & Testing:**
- **test-driven-development** - Write tests first, ensure they fail, then implement
- **testing-anti-patterns** - Prevent common testing mistakes
- **verification-before-completion** - Always verify before claiming success
- **analyzing-test-effectiveness** - Audit test quality with SRE scrutiny — finds tautological tests, coverage gaming, and missing corner cases

**Task & Project Management:**
- **managing-bd-tasks** - Advanced bd operations on an epic in flight: splitting tasks, merging duplicates, dependencies, recovery

**Collaboration & Process:**
- **dispatching-parallel-agents** - Investigate independent failures concurrently
- **writing-skills** - Evidence-first author-editor method for skills, agent prompts, and common patterns

**Infrastructure & Customization:**
- **building-hooks** - Create custom hooks for automating quality checks and workflow enhancements

### Slash Commands

Quick access to key workflows:

- `/hyperpowers:portent` - Draft or check phase planning docs against the brainstormable-unit schema (planning-repo sessions)
- `/hyperpowers:preordain` - Decompose a large initiative into leaf epics with dependencies
- `/hyperpowers:consider` - Explore ideas before committing to build (optional framing argument)
- `/hyperpowers:brainstorm` - Start interactive design refinement, for an idea or for existing leaf epics
- `/hyperpowers:write-plan` - Expand or repair specs for tasks that lack them
- `/hyperpowers:execute-plan` - Build one or more planned epics, through to an open MR each
- `/hyperpowers:finish-branch` - Integrate an approved epic's branch your way: merge locally, open the MR, keep, or discard
- `/hyperpowers:review-implementation` - On-demand re-verification of a completed implementation against its spec (not the mainline gate — that runs inside executing-plans' completion step)
- `/hyperpowers:refactor-diagnose` - Diagnose code/design smells and refactor targets
- `/hyperpowers:refactor-design` - Design refactor with composition, DI, and test strategy
- `/hyperpowers:refactor-execute` - Execute refactor safely with tests staying green
- `/hyperpowers:intuition` - Brand-informed empirical audit of architecture — finds concern concentration, coupling, shared mutable state, shearing layer mismatches, and drift through structured observation
- `/hyperpowers:fact-or-fiction` - Opinionated Hickey critique of a design — names incidental complexity, ranks it by cost, and leans (optional focus argument)
- `/hyperpowers:ponder` - Architecture model ownership — update, bootstrap, or review LikeC4 models via ponder subagent
- `/hyperpowers:peek` - Review a branch, MR, or PR — no questions from invocation through delivery: a verdict-led, architect-altitude aimed-vs-achieved report, then mechanical fixes pushed as additive commits, a comment that states the follow-up each tier needs, and a forge approval, each elected by the run and recorded in the saved report; add `report only`, `no fixes`, or `no approval` to narrow what goes out
- `/hyperpowers:opt` - Respond to review feedback on an MR/PR — triage, proportioned fixes, push and replies with no approval round
- `/hyperpowers:analyze-tests` - Audit test quality - identify tautological tests, coverage gaming, missing corner cases

### Specialized Agents

Domain-specific agents for complex tasks:

- **executor** - Implements a single bd task; fresh background instance per task (Sonnet by default, promotable per `skills/common-patterns/pipeline-constants.md`); reads its self-contained spec from bd, works in the worktree the dispatch names, commits, returns a one-line status (DONE/BLOCKED/NEEDS_HELP) to lead, a DONE carrying RED evidence and FLAG lines for the lead to follow up
- **reviewer** - Verifies implementation against bd epic spec; APPROVED is defined positively and every gap is a contract miss or meets the Severity Anchor's Important bar; writes the verdict, led by an Architect Summary over file:line evidence, to a report file and returns one line
- **code-reviewer** - Stage-2 per-task review: an outcome check against the task spec that answers the lead's questions by default, plus code quality on `Review: full` tasks; a concern is a contract miss or meets the same Important bar
- **codebase-investigator** - Understand current codebase state and patterns
- **internet-researcher** - Research APIs, libraries, and current best practices
- **test-runner** - Run tests/validations/commits without context pollution (uses Haiku)
- **ponder** (subagent) - Single owner of all LikeC4 .c4 architecture-model operations (update, bootstrap, review); dispatched by the ponder skill
- **peek** (subagent) - Four-mode branch review engine (RECON, CODE, ARCHITECTURE, DELIVERY); dispatched by the peek skill, each reporting by file. RECON also gathers the MR's prior review state; lens findings carry anchored severity, class, and scope, and the skill derives a verdict (APPROVE / APPROVE WITH CHANGES / REQUEST CHANGES); the skill's lead then resolves fix-eligible findings at the worktree on the run's own election (the agent itself stays read-only); every Important carries the Severity Anchor's `Hits:` line (a maintainer cost alone is a Suggestion), synthesis demotes a finding that cannot fill it, a reproduced wrong result or private-data exposure is Critical, and on the same election the skill submits a forge approval on APPROVE and APPROVE WITH CHANGES when the reviewer is not the author
- **test-effectiveness-analyst** - Audits test effectiveness with SRE scrutiny (tautological tests, coverage gaming, weak assertions); writes a prioritized improvement plan to a report file

### Hooks System

Two hooks, each doing one job:

**Context Injection** (`SessionStart`) - Loads the `using-hyper` skill into context at the start of every session, so skill-routing guidance is present from the first prompt. It cannot block or deny anything — it only informs.

**Version Bump Guard** (`PreToolUse`, `Bash` matcher) - Denies a `git push` of the default branch when the outgoing range touches `skills/`, `agents/`, `commands/`, `hooks/`, `CLAUDE.md`, or `README.md` but `.claude-plugin/plugin.json`'s version didn't change in the same range.

See [HOOKS.md](HOOKS.md) for full I/O contracts, the criterion for adding a new hook, and how to run the contract tests.

## Key Benefits

### Context Efficiency with test-runner Agent

The **test-runner** agent solves a common problem: running tests, validations, or git commits can generate massive amounts of output that pollutes your context window with successful test results, formatting changes, and debug prints.

**How it works:**
- Agent runs commands in its own separate context
- Captures all output (test results, hook output, etc.)
- Returns **only**: summary statistics + complete failure details
- Filters out: passing test output, "Reformatted X files" spam, verbose formatting diffs

**Example:**
```bash
# Without agent: Your context gets 500 lines of passing test output
pytest tests/  # 47 tests pass, prints everything

# With test-runner agent: Your context gets clean summary
Agent(subagent_type="hyperpowers:test-runner", prompt="Run pytest tests/")
# Agent returns: "✓ 47 tests passed, 0 failed. Exit code 0."
```

**Benefits:**
- Keeps your context clean and focused
- Still provides complete failure details when tests fail
- Works with all test frameworks (pytest, cargo, npm, go)
- Handles 'Run: validate' for universal project validation (lint, typecheck, test)
- Provides verification evidence for verification-before-completion skill

## Installation

Install from the Claude Code plugin marketplace:

```
/plugin marketplace add abugosh/hyperpowers
/plugin install hyperpowers@abugosh
```

Verify installation by running `/help` - you should see the hyperpowers slash commands listed.

To update the plugin later:

```
/plugin update hyperpowers
```

## Usage

### Getting Started

The `using-hyper` skill automatically loads at the start of each conversation and establishes core workflows. It ensures you:

1. Check for relevant skills before starting any task
2. Follow mandatory workflows (brainstorming before coding, TDD, verification)
3. Track checklist items in the repo's task tracker (bd when the repo uses beads; TodoWrite otherwise)
4. Announce which skills you're using

**Where work is tracked:** a forge issue (GitLab or GitHub) is the ask; a bd epic is the execution of one ask. bd never holds a backlog — anything that outlives an epic (a bug found outside one, a review follow-up, resolve-tension work) is a forge issue, proposed at a gate and filed only on your approval. The rule lives in `skills/using-hyper/SKILL.md`; the commands in `skills/common-patterns/forge-detection.md` (Issues).

### Runs

Building is always a **run** of one or more **lanes**, one epic each, whether or not you are watching:

1. **Harvest.** You and Claude settle the calls only you can make. They end up on a local HTML page of cards; you answer each one and paste the result back.
2. **Build.** Nothing is asked from here. Choices within the requirements become numbered defaults. A lane that hits something only you can decide parks, and the others go on.
3. **Sign-off.** Each finished lane has an open MR. A second page carries every default and open question for you to accept, change, or veto.

The run's plan, ledger, reviews, and validation evidence live in `~/.hyperpowers/runs/<date>-<slug>/`. A project can name an executor-environment file in its CLAUDE.md (`Executor environment: <path>`) with its command wrappers, its heavy commands and their host limit, and what validation needs. The rules are in `skills/common-patterns/run-contract.md` and `skills/common-patterns/decision-protocol.md`.

### Example Workflow

```
User: I need to add user authentication to my app

Claude: I'm using the brainstorming skill to refine your authentication requirements.

[Questions, each with its setting and an example; research; a design and a validation plan]
[Opens the harvest page; you answer the cards and paste the sign-off back]
[Creates the epic and the complete verified task tree in bd; batch SRE review of the full tree]

Claude: I'm using the executing-plans skill.

[Dispatches a fresh executor per task in the epic's worktree]
[Runs two-stage review after each task]
[Runs the validation task: signs in through the new page, before and after, with screenshots]
[Reviewer verifies the whole against the epic and approves]
[Opens the MR with the validation evidence and the decisions made, and closes the epic]
[Opens the sign-off page]
```

## Philosophy

Hyperpowers embodies several core principles:

- **Incremental progress over big bangs** - Small changes that compile and pass tests
- **Learning from existing code** - Study patterns before implementing
- **Explicit workflows over implicit assumptions** - Make the process visible
- **Verification before completion** - Evidence over assertions
- **Test-driven when possible** - Red, green, refactor

## Contributing

Feedback and ideas are welcome! This repo doesn't accept direct issues or PRs — fork the repo and experiment on your own copy.

To share feedback, open an issue on your fork and tag [@abugosh](https://github.com/abugosh), or reach out directly.

### Adding New Skills

If you're extending your own fork:

1. Create a new directory in `skills/`
2. Add a `SKILL.md` file with the workflow
3. Follow the author-editor method in the `writing-skills` skill: start from a recorded observation, write for the agent that will read the file, run an editor pass
4. Run a live use or fixture only where a rule's behavior is genuinely uncertain

## License

MIT

## Author

Alex Bugosh

Fork of [withzombies/hyperpowers](https://github.com/withzombies/hyperpowers) by Ryan Stortz.

## Acknowledgments

Inspired by [obra/superpowers](https://github.com/obra/superpowers) - a strong foundation for structured development workflows
