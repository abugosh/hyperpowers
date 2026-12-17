# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

Hyperpowers is a Claude Code plugin that provides structured workflows, best practices, and specialized agents for software development. It's a plugin system that adds skills (reusable workflows), slash commands (quick access to workflows), specialized agents (domain-specific task handlers), and hooks (automatic behaviors).

Inspired by [obra/superpowers](https://github.com/obra/superpowers).

## CRITICAL: Understanding User Requests in This Repository

**This is a plugin development project.** Your task is to improve the plugin (skills, hooks, agents, commands), NOT to debug the user's other projects.

### Common Pattern: Examples from Other Sessions

The user will frequently describe issues like:
- "Claude did X in another session and it was wrong"
- "I got this error: [some error from another project]"
- "Claude truncated the bd task and that caused problems"
- "Claude edited .git/hooks/pre-commit with sed"

**CRITICAL - These are NOT problems for you to investigate or debug.**

### What These Examples Actually Mean

When the user describes an issue from another session, they are:
1. **Providing evidence** of a pattern where Claude behaves incorrectly
2. **Requesting plugin improvements** to prevent that pattern
3. **NOT asking you** to fix those specific historical errors

### The Correct Response Pattern

**Bad response (trying to fix the other session):**
```
Let me investigate that error. Can you show me the file where the truncation occurred?
Let me check the bd task that was created. What was the full command?
```

**Good response (improving the plugin):**
```
This is a pattern we can prevent by strengthening the relevant skill. Let me
add an anti-pattern entry to writing-plans naming this exact failure, so
future specs can't be authored with truncated step lists.
```

### Translation Guide

| What user says | What they actually want |
|----------------|------------------------|
| "Claude truncated the bd task" | Strengthen the relevant skill (e.g. writing-plans' self-contained spec format) so the failure mode is designed out |
| "Claude edited pre-commit with sed" | Add a hard MUST rule to the relevant skill prohibiting workaround edits to git hooks; a one-off workaround fails the keep-criterion below |
| "The test-runner agent didn't activate" | Improve the agent's or skill's description so Claude recognizes when to invoke it |
| "Claude ignored the skill" | Strengthen the skill's description, add a Red Flag / anti-pattern entry, or sharpen the MUST wording |
| "This caused incomplete implementation" | Add an anti-pattern entry to the relevant skill naming exactly what went wrong |

A hook is the right fix only when the failure meets **all three** legs of the
keep-criterion: (a) mechanically checkable at a tool boundary, (b) recurrent
despite prompt-level instruction, and (c) cheap to verify against Claude
Code's real I/O contract (see `HOOKS.md`). Most behavior complaints are
prompt-level problems — they fail leg (a) or (b) — and belong in a skill,
not a hook.

### Your Goal in This Repository

**Always:** Improve the plugin to prevent bad patterns
**Never:** Try to investigate or fix issues from other sessions

You cannot access other sessions. You cannot fix past problems. You CAN prevent those problems from happening again by improving skills, hooks, agents, and commands in THIS repository.

### Examples of Correct Responses

**User:** "Claude edited .git/hooks/pre-commit with `sed -i` to work around an error"

**Correct response:**
- Check the keep-criterion first: this is a one-off workaround, not a pattern recurring despite prompt-level instruction — it fails leg (b), so a hook is not the answer
- Add a hard MUST rule to the relevant skill (e.g. verification-before-completion or test-driven-development, whichever governed the commit) prohibiting edits to git hooks as a way to bypass a failing check
- Only revisit the hook question if the same workaround recurs after the skill fix ships — that recurrence is the evidence the keep-criterion requires

**User:** "The bd task had '[Remaining steps truncated]' which caused incomplete implementation"

**Correct response:**
- Add an anti-pattern entry to writing-plans / executing-plans naming the truncation pattern explicitly and requiring self-contained task specs
- Add the phrase to the skill's Common Rationalizations or Red Flags section so future spec authors recognize it immediately
- This fails keep-criterion leg (a) too — "incomplete implementation" isn't mechanically checkable at a tool boundary without unacceptable false positives — so it stays a skill fix, not a hook

**User:** "Claude ran `./scripts/docker-test.sh` with 700+ lines of output and didn't suggest test-runner agent"

**Correct response:**
- Improve the test-runner agent's description (and any skill that references it) with the concrete trigger — verbose test/build output — so Claude recognizes the pattern
- Skill and agent activation is judged from descriptions Claude reads at runtime, not a separate matcher process; strengthening the description is the whole fix

## Plugin Structure

The repository is organized as follows:

- **skills/** - Reusable workflow definitions (each in its own directory with SKILL.md)
- **commands/** - Short slash names for skills whose own name is longer (`/write-plan` for writing-plans)
- **agents/** - Specialized agent prompts (executor, reviewer, code-reviewer, codebase-investigator, internet-researcher, test-runner, ponder, test-effectiveness-analyst)
- **hooks/** - Automatic behaviors triggered by events
- **.claude-plugin/** - Plugin metadata (plugin.json)

## Key Architecture Concepts

### Skills System

Skills are detailed workflow instructions stored in `skills/*/SKILL.md`. Each skill follows a specific pattern:

1. **Frontmatter** - YAML metadata (name, description)
2. **Overview** - Core principle and context
3. **The Process** - Step-by-step workflow with exact commands
4. **Common Rationalizations** - Mistakes to avoid
5. **Red Flags** - Anti-patterns to prevent
6. **Integration** - How this skill calls/is called by others

**Critical distinction:**
- Some skills are **rigid processes** (TDD, verification) - follow exactly, no adaptation
- Some skills are **flexible patterns** (architecture, naming) - adapt principles to context
- The skill itself tells you which type it is

### Skill Invocation Pattern

Every skill is a slash command under its own name: `/hyperpowers:peek` loads `skills/peek/SKILL.md` with whatever was typed after it.

A file in `commands/` gives a skill a shorter name: `commands/write-plan.md` expands to "Use the writing-plans skill exactly as written", and Claude loads the skill with the Skill tool. Never give a command file a skill's own name. The command then hides the skill: the Skill tool answers "already loaded" and the skill's text never arrives.

### bd Integration

Many skills integrate with `bd` (a task management tool). The workflows expect:

- **Epics** - High-level features/initiatives (created by brainstorming, or by preordain for large initiatives; closed when the MR opens)
- **Tasks** - Specific implementation steps (created by brainstorming Step 6c, executed by executor agent via executing-plans)
- **Dependencies** - Task relationships (blocking, parent-child)
- **Status tracking** - Open, in-progress, done, ready

**Where work is tracked.** A forge issue is the ask; a bd epic is the execution of one ask; bd never holds a backlog. The rule's one home is `skills/using-hyper/SKILL.md` (session-start duties) and the issue commands are in `skills/common-patterns/forge-detection.md` (Issues) — cite them, never restate.

Common bd commands:
```bash
bd list --type epic --status open       # Find open epics
bd ready                                 # Show ready tasks
bd show bd-1                            # Show task details
bd list --parent bd-1 --all -n 0        # List an epic's children (dep-tree doesn't)
bd status bd-3 --status in-progress     # Update task status
```

### Agent System

Specialized agents run in separate contexts to handle specific tasks:

1. **executor** (subagent) - Implements a single bd task. Dispatched fresh per task by executing-plans, in the background — Sonnet by default, promotable to Opus via the `Executor: opus` flag (see `skills/common-patterns/pipeline-constants.md`). Reads its self-contained spec from bd, works only in the worktree and on the branch the dispatch names, commits, and returns a one-line status (DONE, BLOCKED, or NEEDS_HELP) to the lead; a DONE may carry `RED:` lines (the test failures it watched) and `FLAG:` lines (deviations, skipped checks, calls it is unsure of) that become the lead's Stage-2 questions, and an interim `RUNNING:` line means a long command is still going (`skills/common-patterns/run-contract.md`).
2. **reviewer** (subagent, Opus) - Verifies implementation against bd epic spec with Google Fellow SRE scrutiny. APPROVED is defined positively and every gap is a contract miss or meets the Severity Anchor's Important bar (`skills/common-patterns/pipeline-constants.md`, in-epic paragraph), class-tagged for routing. Writes the verdict — led by an Architect Summary, system-level judgment with file:line evidence beneath — to a report file and returns one `REVIEW VERDICT:` line (`skills/common-patterns/report-file-contract.md`). Dispatched as one-shot subagent.
3. **test-runner** (uses Haiku) - Runs tests/hooks/commits, returns only summary + failures to keep context clean
4. **code-reviewer** - Stage-2 per-task review at the depth the task spec sets (`skills/common-patterns/pipeline-constants.md`, Review Depth Flag): an outcome check that answers the lead's questions by default, plus code quality on `Review: full` tasks. A concern is a contract miss or meets the same Important bar as the reviewer's gaps
5. **codebase-investigator** - Explores codebase state and patterns when planning/designing
6. **internet-researcher** - Researches APIs, libraries, docs when planning/designing
7. **ponder** (subagent) - Creates, updates, and reviews LikeC4 architecture models. Single owner of all .c4 file operations. Dispatched by the ponder skill in update, bootstrap, or review mode.
8. **peek** (subagent) - Reviews an arbitrary branch/MR/PR with no bd spec. Four modes (RECON, CODE, ARCHITECTURE, DELIVERY) dispatched by the peek skill, each writing its report to a file and returning one line (`skills/common-patterns/report-file-contract.md`); produces aimed-vs-achieved findings with anchored severity and class tags, synthesized into a verdict-led (APPROVE / APPROVE WITH CHANGES / REQUEST CHANGES) architect-altitude report with file:line evidence beneath; an Important carries the Severity Anchor's `Hits:` line (a `Maintainer cost:` line alone is a Suggestion on peek) and synthesis demotes one that cannot fill it, and a reproduced wrong result or private-data exposure is a production-class Critical; the skill then elects what goes out with no question — fix-eligible findings resolved at the review worktree and pushed as additive commits, a comment, and a forge approval on APPROVE and APPROVE WITH CHANGES when the reviewer is not the author (the agent stays read-only); RECON also gathers the MR's prior review state so findings on already-reviewed code must say what earlier reviewers missed, and its aims go to the lenses as written — a change the MR's own record explains is an aim, not a surprise.
9. **test-effectiveness-analyst** - Audits test effectiveness with Google Fellow SRE scrutiny (tautological tests, coverage gaming, weak assertions, missing corner cases); writes a prioritized improvement plan to a report file and returns one line. Dispatched by the analyzing-test-effectiveness skill.

**Critical pattern:** Agents keep verbose output (test results, formatting diffs) in their own context, returning only essential info to the main conversation. A multi-section report travels by file, never by final message (`skills/common-patterns/report-file-contract.md`).

**Delegation pattern:** Every execution is a run of one or more lanes, and a lane is one epic with its own worktree and branch (`skills/common-patterns/run-contract.md`). The executing-plans lead dispatches a fresh background executor per task, one task at a time per lane, with no cap on lanes beyond the Heavy-Job Gate (`skills/common-patterns/pipeline-constants.md`). After each executor returns, the lead runs a two-stage review (Stage 1: epic-coherence check by the lead; Stage 2: an outcome check by a fresh code-reviewer that answers the lead's questions, at full depth on `Review: full` tasks). Findings carry a class tag, `[capability]` or `[convention]` (`skills/common-patterns/pipeline-constants.md`, Finding Classification): convention findings the lead fixes directly and verifies by grep/read; capability findings re-dispatch through the promotion ladder, up to the round cap. Task specs are self-contained with Goal, Why, and Boundaries sections — executors need no cross-task context bridging.

**Decision pattern:** One protocol, attended or not (`skills/common-patterns/decision-protocol.md`): the calls only the user can make are settled at the harvest; after it, choices are numbered defaults; four hard stops park a lane while the others continue; and a local HTML sign-off page puts every call and default in front of the user with a disposition to give. Every question has the card shape in `skills/common-patterns/question-format.md`.

### Common Patterns Location

To avoid duplication, common elements are centralized in `skills/common-patterns/`:

- `bd-commands.md` - Standard bd command examples
- `run-contract.md` - The run directory, lanes and worktrees, removing the stacks a run started, the executor-environment file a project supplies, the dispatch template, waiting on long commands, the planner brief
- `decision-protocol.md` - Harvest, defaults, hard stops, and the sign-off page (template: `signoff-page.html`)
- `brainstormable-unit.md` - The unit schema: seven sections, two transports (phase-doc slice, bd leaf epic), cold-session test, additive-only evolution
- `report-file-contract.md` - How a subagent hands back a multi-section report: lead-supplied path, sections appended as completed, a terminal section, one return line, resume on re-dispatch; the consumer table names every dispatch under it
- `change-history.md` - Reading git history as change evidence: history-depth thresholds, the noise filter, the one-pass churn count; cited by intuition (rate-of-change) and fact-or-fiction (hotspots)
- `prose-style.md` - Comment policy (default no comment; the next-maintainer reader; the channel table for proof; cut-never-extend; shape as evidence), the boy-scout rule (what a run does with anything it finds: build what the ask needs, fix what is in reach, let the rest go, draft an issue once and only against the project's intake rule; side improvement beyond comments is granted only by the plan), the audience contract (reports written for the architect-governor reader, a top layer over an evidence layer), and the human-facing prose baseline

Skills reference these rather than duplicating content.

## Core Workflows

### Exploration (Pre-Brainstorm)

When the goal isn't yet clear — exploring whether to build something, clarifying problem framing, or thinking through an idea before committing:

1. **Consider** (`/hyperpowers:consider`) - Thinking partner that actively investigates the codebase, shares findings, and offers opinions. Dispatches codebase-investigator proactively when topic touches code. Routes to /brainstorm (commit-to-build) or /intuition (structural friction) when ready. Clean exit valid if no commitment made.

### Phase Planning (Multiservice / Planning Repo)

For initiatives planned as phase documents in a dedicated planning repo shared with colleagues:

1. **Portent** (`/hyperpowers:portent`) - Two verbs, run in a planning-repo session. `draft` structures roadmap thinking into a phase doc (phase overview + per-service slices); `check` audits an existing doc per slice (schema conformance, cold-session readiness, contract symmetry, release alignment). Signals only — flags and proposes, never decides, never writes service repos.

Each slice conforms to the brainstormable-unit schema (`skills/common-patterns/brainstormable-unit.md`), which is also rendered as bd leaf epics by preordain — one schema, two transports. Phase docs are colleague-facing: they read as normal engineering planning docs with no plugin vocabulary.

### Feature Development (Greenfield)

Complete workflow from idea to PR:

1. **Preordain** (`/hyperpowers:preordain`) - Entry point for large initiatives. Decomposes initiative into leaf epics with dependencies; each leaf epic is independently brainstormable and executable. Skip for single-epic work.
2. **Brainstorming** (`/hyperpowers:brainstorm`) - Entry point for leaf epics, one or several per run. Steps 1-4 are the harvest, held with the user: Socratic questioning to refine requirements, research codebase/external docs, pick the smallest delta that meets the immutable requirements (offering a prep-refactor task when the current structure makes that delta large), read the state of the touched code and settle how much side improvement the lanes do, settle the validation plan, and close with a signed sign-off page. Steps 5-7 ask nothing and can run headless as a planner per lane: produce or fill in the bd epic with immutable requirements, the problem's origin, and the complete VERIFIED task tree, then run batch SRE review against the full tree (Step 7). Escalates to preordain per the thresholds in `skills/common-patterns/pipeline-constants.md`
3. **Executing Plans** (`/hyperpowers:execute-plan`) - Runs one or more planned epics as lanes: background executor per task in the lane's worktree, two-stage review after each, then the lane's validation task (an agent exercises the change the way its user reaches it and records before/after evidence), then the still-mandatory end-of-epic reviewer gate (Opus). A round with a `[capability]` gap is re-reviewed; a round of `[convention]` gaps alone closes on the lead's fix. On approval the lane persists its gate-state (Verdict: APPROVED marker), runs the post-build Architecture Impact Check, opens a ready MR per repo, and closes the epic, with no stop for the user; a validation that could not run becomes an unresolved thread on the MR. The run ends with the sign-off page
4. **Review Implementation** (`/hyperpowers:review-implementation`) - On-demand re-verification against spec (post-gap-fix re-check, auditing an epic implemented elsewhere, mid-epic sanity check) — not the mainline step between executing-plans and finishing
5. **Finishing Branch** - Verifies the epic's completion gate-state (the end-of-epic reviewer's APPROVED marker in bd notes) before integrating. Executing-plans calls its MR path for every finished lane; `/hyperpowers:finish-branch` is the user's route to merge locally, keep, or discard

writing-plans (`/hyperpowers:write-plan`) is the off-mainline utility that expands or repairs specs for tasks lacking them (gap-fixes, mid-flight amendments) — not part of the standard flow.

### MR/Branch Review

For reviewing someone else's branch, MR, or PR with no bd spec involved: **Peek** (`/hyperpowers:peek`) resolves the target, gathers stated intent and prior review state (recon), fans out three parallel judgment lenses (CODE, ARCHITECTURE, DELIVERY), each reporting by file, then synthesizes a verdict-led aimed-vs-achieved report — architect-altitude summary over file:line evidence — with no stop and nothing printed in between; the report names every call made without the user. Nothing is asked after the report either: the run itself elects every fix-eligible finding (applied at the worktree, pushed as additive commits), the comment (carrying a re-peek marker and a follow-up line — Critical: fix and re-review; Important: fix and self-certify), a forge approval on APPROVE and APPROVE WITH CHANGES when the reviewer is not the author and the review found no reason for it to wait, and a position on each Decision item. On a re-review (RECON's Prior Review lists a prior peek) every Important becomes a marked Suggestion, so only a Critical holds the approval (`skills/peek/SKILL.md`, Step 5). The report's `Going out:` line records the election, the report is saved to a local file before delivery (`skills/peek/SKILL.md`, Step 6), and words with the invocation (`report only`, `no fixes`, `no approval`) narrow what goes out. Delivery escalates only on a forge refusal or a branch that moved, and the run ends with one line per thing that went out. No bd epic required.

### Review Response (Receiving Reviews)

For triaging and responding to review feedback on your own MR/PR: `/hyperpowers:opt` ingests incoming MR/PR review threads (or a pasted review, or a peek comment), triages every finding against project reality with an explicit disposition (fix now / file follow-up / decline with reasoning / needs reviewer input; file follow-up is operator-only — the loop prices real-but-out-of-scope work as a scope decision and the user chooses bring in, defer, or drop), escalates accepted defects to a root-cause check and class sweep, applies tiered fixes at the kept worktree, and delivers with no approval round — issues filed, commits pushed, colleague-facing replies posted into their threads. The lead settles every disposition the evidence settles; the run asks only scope decisions and contested or Critical findings (`skills/opt/SKILL.md`, Step 5). The report carries a `Going out:` line and is saved to a local file before delivery (Step 7), an issue is filed only after the user saw its title and body on a scope decision's defer option, and words with the invocation (`report only`, `no push`, `no replies`) narrow what goes out. Lead-only, no bd epic required.

### Architecture (Empirical, Brand-based)

Architecture uses Brand's empirical approach — observe actual change rates through git history rather than predicting forces upfront — with one opinionated read of the design alongside it (fact-or-fiction):

1. **Brainstorm** (`/hyperpowers:brainstorm`) - Primary entry point for new work. Includes Architecture Impact Check (5 structural questions) and design-time friction detection that routes to /intuition when structural uncertainty arises
2. **Build** - Implement the feature (executing-plans)
3. **Intuition** (`/hyperpowers:intuition`) - Intermittent diagnostic. Runs 9 structured analysis passes to find tensions (concern concentration, coupling, dependency direction, shared mutable state, rate-of-change mismatches, workaround cascades, mechanism bypass) from structural evidence, never from judging whether the design is simple. Before its resolution protocol it offers a fact-or-fiction read. The architect picks which tensions to take up, and the resolution protocol settles each one picked (accept via ADR, resolve via ADR + ticket, brainstorm for complex cases, investigate for deeper evidence)
4. **Fact-or-fiction** (`/hyperpowers:fact-or-fiction`) - Opinionated Hickey critique. Reads what the code means (data shapes, names, nouns) where change is frequent — hotspots from git history standalone, intuition's evidence when chained — names incidental complexity, ranks findings by cost (how tangled times how often changes pay for it), and leans. Runs alone, or as intuition's second read before its resolution protocol; the critique is not persisted, forge issues are filed on approval
5. **Ponder** (`/hyperpowers:ponder`) - Architecture model ownership. Dispatches ponder subagent for all .c4 file operations (update, bootstrap, review). Called by executing-plans completion (architecture checklist), review-implementation re-verification, and Intuition (model bootstrapping)

The architecture model (LikeC4 `.c4` files in `docs/arch/`) represents current codebase reality. ADR trail IS the architectural strategy.

### Test-Driven Development

Required for most implementation work:

1. Write test first (RED phase)
2. Watch test fail (verifies test actually tests something)
3. Write minimal code to pass (GREEN phase)
4. Refactor while keeping tests green
5. Commit

The `test-driven-development` skill enforces this rigorously.

### Bug Fixing & Debugging

Complete workflow for fixing bugs systematically:

1. **Know Where the Bug Is Tracked** - The owning epic, an existing forge issue, or the fix commit itself (never a bd issue, and no issue opened just to be closed)
2. **Debugging with Tools** - Use debuggers, internet-researcher, codebase-investigator to find root cause
3. **Write Failing Test** (RED phase) - Reproduce the bug in a test
4. **Implement Fix** (GREEN phase) - Minimal fix addressing root cause; no comment about the change, the commit body carries the why (`skills/common-patterns/prose-style.md`, Comment Policy, cited by fixing-bugs, test-driven-development, and refactoring-safely alike)
5. **Verify** - Run full test suite via test-runner agent, check for regressions
6. **Classify and Commit** - Evidence in the commit body; `Closes #<N>` when a forge issue exists

**Key Skills:**
- `debugging-with-tools` - Systematic investigation using debuggers, internet research, and agents
- `root-cause-tracing` - Trace backward through call stack to find original trigger
- `fixing-bugs` - Complete workflow from bug discovery to closure

**Critical:** Always use debugger and internet-researcher BEFORE attempting fixes. Never fix symptoms.

### Verification Pattern

Before claiming any work is complete:

1. Run verification commands (tests, lints, builds)
2. Capture output as evidence
3. Only claim success if verification passes
4. Use test-runner agent to avoid context pollution

The `verification-before-completion` skill makes this mandatory.

## Development Commands

This is a markdown plugin — skills, commands, and agent prompts are documentation with no runtime execution of their own. The one executable surface is `hooks/`, and it has real contract tests:

```bash
./hooks/test/contract-test.sh
```

### Changing the plugin

Skills, agents, and common patterns are authored, not generated: the method is `skills/writing-skills/SKILL.md` (evidence first, the lead authors for the agent that will read the file, an editor pass, a ledger, the diff handed to the user). This repo's delivery shape for one of those changes:

1. A bd task for a single-site fix, or a brainstormed epic when the change adds or moves a rule across files; either way the build is author-editor and the owning issue's notes carry the `LEDGER (<date>)` block the skill defines
2. One home per rule: a new cross-skill rule is a `skills/common-patterns/*.md` file (constants in `pipeline-constants.md`, verdict vocabularies in `loop-interfaces.md`), and every consumer cites it by path
3. A pointer in this file, and README wording where a skill or agent description changed
4. The version bump below, then `./hooks/test/contract-test.sh` even when hooks are untouched
5. The diff handed to the user; commit only on their word, subject `feat(bd-xxxx): <what> (vX.Y.0)` or `fix(bd-xxxx): <what> (vX.Y.Z)`; the user's approval of the diff is the close-out gate, and `bd close` names it

### Publishing

The plugin is published to the Claude Code marketplace:

```bash
# In the marketplace system (not in this repo)
claude-code plugins install hyperpowers@abugosh
```

Version is tracked in `.claude-plugin/plugin.json`.

## Philosophy and Principles

From the using-hyper skill and README:

1. **Incremental progress over big bangs** - Small changes that compile and pass tests
2. **Learning from existing code** - Study patterns before implementing
3. **Explicit workflows over implicit assumptions** - Make the process visible
4. **Verification before completion** - Evidence over assertions
5. **Test-driven when possible** - Red, green, refactor

### Mandatory Workflows

The `using-hyper` skill establishes these non-negotiable rules:

- **Check for relevant skills before ANY task** - If a skill exists for it, use it
- **Use Skill tool before announcing** - Load the actual skill file, don't rely on memory
- **Track checklists in the repo's tracker** - bd issues when the repo uses beads, TodoWrite otherwise; track progress explicitly
- **Follow brainstorming before coding** - Design first, code second
- **Use verification-before-completion** - Never claim success without evidence

## Common Pitfalls

From `using-hyper` - watch for these rationalizations:

- "This is just a simple question" → Wrong. Check for skills.
- "I can check git/files quickly" → Wrong. Files lack context. Check for skills.
- "Let me gather information first" → Wrong. Skills tell you HOW to gather.
- "This doesn't need a formal skill" → Wrong. If skill exists, use it.
- "I remember this skill" → Wrong. Skills evolve. Run current version.
- "The skill is overkill" → Wrong. Skills exist because simple things become complex.

## Current Limitations

Known coverage gaps:

**Currently covered:**
- ✅ Greenfield feature development (idea → design → implementation → PR)
- ✅ Bug fixing and debugging workflows (systematic investigation, root cause tracing)
- ✅ Refactoring workflows (test-preserving transformations)
- ✅ Advanced task management (splitting, merging, dependencies, recovery)
- ✅ Quality culture (TDD, verification, SRE review)
- ✅ Clean bd integration
- ✅ MR/branch review (peek)
- ✅ Code review response — triage + fix + reply (opt)

**Missing:**
- ❌ Incident response
- ❌ Merge conflict resolution
- ❌ Documentation workflows

Priority: Continue adding collaboration workflows (incident response, merge conflict resolution).

## File Naming Conventions

- Skills: `skills/<skill-name>/SKILL.md` (frontmatter + content)
- Commands: `commands/<command-name>.md` (frontmatter + brief invocation), only for a name no skill has
- Agents: `agents/<agent-name>.md` (frontmatter + detailed prompt)
- Common patterns: `skills/common-patterns/<pattern-name>.md`

## Important Notes

- This plugin is loaded automatically when installed; there's no runtime execution
- Skills are documentation that Claude reads at runtime, not executable code
- Changes to skill files take effect immediately in new conversations
- The test-runner agent uses Haiku model for cost efficiency
- The sre-task-refinement skill runs once against the full task tree during brainstorming Step 7; it strengthens and trims specs directly under its Authority rule and puts structural changes (splits, new tasks, reclassification) in its report
- Executor subagents default to Sonnet; a task spec may promote to Opus via the `Executor: opus` flag, and a pattern-setting task carries `Review: full` for a full-depth Stage-2 review on Opus (`skills/common-patterns/pipeline-constants.md`)
- **Always bump the version** in `.claude-plugin/plugin.json` before the final push of any change that modifies files in `skills/`, `agents/`, `commands/`, `hooks/`, `CLAUDE.md`, or `README.md`. Patch bump (x.y.Z) for fixes, minor bump (x.Y.0) for features/rewrites.

## Contributing Guidelines

From writing-skills skill:

1. No edit without a recorded observation, quoted verbatim in the ledger
2. Author the text for the agent that will read it; run a behavior check only when a rule's behavior is genuinely uncertain, at most once per changed behavior
3. Follow the skill structure pattern (Overview, Process, Rationalizations, Red Flags, Integration)
4. Reference common-patterns instead of duplicating content
5. Be explicit about whether skill is rigid (must follow exactly) or flexible (adapt principles)
