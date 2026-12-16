---
name: opt
description: "Use when review feedback arrives on your MR/PR ('address the review', 'respond to MR comments', 'the reviewer said X') — triage each finding against project reality, escalate accepted defects to root cause and bug class, settle a disposition for each, apply proportioned fixes, then push them and post the thread replies with no approval round: the run asks only what the evidence cannot settle (a scope decision, a contested or Critical finding), saves its report to a local file, and words with the invocation ('report only', 'no push', 'no replies') narrow what goes out"
---

<skill_overview>
The receiving side of code review. A fixed seven-step loop: resolve the target and ingest its review threads, normalize them into finding records, verify each against project reality, escalate accepted defects to root cause and bug class, settle a disposition for every finding, execute the fixes in tiers, then draft per-thread replies and deliver — issues filed, commits pushed, replies posted — with the report saved to a local file.

Two properties define it. Nothing is accepted at face value — a reviewer's claim is a hypothesis until checked against the code, the conventions, and the design that produced it. And the run asks only what the evidence cannot settle — a scope decision, a contested finding, a Critical finding. It never asks the architect to accept the dispositions it settled or to approve what it is about to send: the report says what is going out and why, and a saved copy is there to read afterwards.

peek gives reviews; opt receives them. Shared forge plumbing lives in `skills/common-patterns/forge-detection.md`; this skill never restates it.
</skill_overview>

<rigidity_level>
MEDIUM-LOW FREEDOM — the step order, the disposition vocabulary, the escalation trigger, and the three kinds of row the architect is asked about are rigid: they do not bend for small reviews, senior reviewers, or obvious fixes, and no confirmation is added on top of them. Investigation depth inside Step 3 and Step 4 adapts to what the finding actually claims.
</rigidity_level>

<quick_reference>
| Step | Action | How |
|------|--------|-----|
| 1 | Resolve & ingest | Parse argument (URL / number / branch / none) and any words narrowing what goes out; detect forge + rung (`forge-detection.md`); read threads WITH resolution state; record target state, worktree path, and pre-run tip; unresolved threads are the work queue |
| 2 | Normalize | One finding record per claim: source thread, reviewer, claim, location, class + severity (`pipeline-constants.md`) |
| 3 | Verify against reality | Code, conventions, ADRs, source epic's design and anti-patterns (its Boundaries are scope-decision context, never refutation); codebase-investigator for structure; every finding exits confirmed / refuted / contested with evidence |
| 4 | Escalation check | Accepted `[capability]` defects only: origin-or-symptom (root-cause-tracing) + class sweep for sibling sites (debugging-with-tools Rule 4). Finds; never acts |
| 5 | Dispositions | ONE table; the lead settles FIX NOW and DECLINE wherever the evidence settles them, with no question; only the asked rows go to the architect (AskUserQuestion), one question each — scope decisions (a cost line, no proposal: bring in / defer / drop, the defer option showing the issue's exact title and body), contested findings, Critical findings; FILE FOLLOW-UP is operator-only. Gate-state persisted on timeout |
| 6 | Execute (tiered) | Carve-out-eligible fixes lead-fixed at the worktree (bar: `pipeline-constants.md`); confirmed defects failing-test-first; class fixes across the sibling sites Step 5 settled; FILE FOLLOW-UP → the forge issue the architect chose, filed at Step 7 |
| 7 | Replies + delivery | Per-thread drafts in colleague prose; re-check target state; report assembled with its `Going out:` line, saved to its local file, printed; then no gate — issues filed, commits pushed, replies posted into their threads; every failure reported verbatim, never retried; the run ends with one line per thing that went out |
</quick_reference>

<when_to_use>
Use for:
- Review feedback that has arrived on your own MR/PR — a colleague's threads, a posted peek comment, or review text pasted into the session
- Deciding what to do about a review whose findings you are not sure are right for this project
- Turning an accepted review finding into the fix its bug class actually needs, rather than patching only the flagged line

**Don't use for:**
- Reviewing someone else's branch, MR, or PR → `hyperpowers:peek`
- Re-verifying a completed epic against its bd spec when no review exists → `hyperpowers:review-implementation`
- Claiming your own work is done with no reviewer involved → `hyperpowers:verification-before-completion`
</when_to_use>

<the_process>

## Step 1: Resolve & Ingest

Parse the `/opt` argument:
- MR/PR URL → forge and number from the URL shape
- Bare number → the current repo's MR/PR at that number
- Branch name → that branch's open MR/PR
- No argument → the current branch (`git branch --show-current`) and its open MR/PR
- Review text pasted into the session → the degradation floor; skip forge reads entirely and go to Step 2 with the pasted text as the sole source. Skipping the forge read also skips the only source of target state, so record it as `unknown` and carry that forward: with no target read there is nothing to push to or post on, and Step 7 hands the replies over as copy-paste. When the paste or the user names the MR/PR, read it through the normal path instead.

- **Vetoes from a run's sign-off** (`skills/common-patterns/decision-protocol.md`, Applying it) → the MR named with them is the target, and each veto is one more item in the queue beside its threads: the default as it was recorded, and what the user wants instead. It is the user's decision, not a claim to test: its record's thread reads `sign-off`, it exits Step 3 confirmed with the sign-off as evidence, its disposition is FIX NOW whatever it costs, and it gets no reply.

Anything else the user says with the invocation, or types while the run is working, that narrows what goes out — `report only`, `no push`, `no replies`, in whatever words — is recorded here and applied at Step 7. Narrowing only removes.

Run the Detection idiom from `skills/common-patterns/forge-detection.md` and state which rung of its Degradation ladder is in force. Then two reads, both taken from that file and never restated here: its Read command for the target itself, which carries the target's metadata, state and author; and its Review state commands for the threads with their resolution state — GitLab folds resolution per note from `discussions --paginate`, GitHub reads `reviewThreads` through GraphQL.

**Record the target state** (`open`, `merged`, `closed`, or `unknown` when no forge read happened) from that target read. Steps 5, 6 and 7 consult it.

**The work queue is the unresolved threads.** A resolved thread is settled — never re-triage it. Resolution is the reviewer's signal that the exchange is done, and honoring it is what makes a second `/opt` run on the same MR safe.

Three queue states this step must handle before anything else runs:

- **Nothing to triage.** Every thread is resolved, or the target carries no review activity at all, and no veto came in. Report that in at most three sentences — target, rung, thread counts — and end the run. No normalization, no escalation, no questions: a run with an empty queue fires nothing.
- **Awaiting-reviewer threads.** An unresolved thread whose latest comment is ours, with no reviewer activity after it, is awaiting-reviewer, not new work. It stays out of the queue and appears in Step 7's report as pending. A thread re-enters the queue only when a reviewer has commented after that last reply of ours — that new comment is the finding, not the whole thread again.

  **"Ours" is a login match, not a memory.** A fresh session remembers no prior run, so identity comes from the reads this step already made: the target's own author login — `/opt` runs on your own MR/PR, so its author is you — matched against the author each thread comment carries. Both operands come from the target read and the Review state reads already run above; the field names differ per forge and `skills/common-patterns/forge-detection.md` (Author fields) gives them. Step 7 posts every reply into its source thread rather than as a new top-level comment, so this loop's own replies are among the comments this check reads. That comparison is what makes a second `/opt` run on the same target idempotent, and it holds for replies posted by hand as well as by this loop. When the reads cannot establish that login, say so and treat every unresolved thread as work: a duplicated reply is recoverable, a dropped finding is not.
- **Merged or closed target.** The MR/PR moved on while the review sat. Keep going: triage, verification and dispositions are all still worth doing. But nothing may be pushed to a merged or closed target: no fix is applied, and every finding that would have been fixed — a FIX NOW or a scope decision alike — is written FILE FOLLOW-UP instead, its issue drafted and not filed (Step 6).

**peek-sourced comments.** A comment ending in `<!-- peek: <sha> -->` came from `hyperpowers:peek`: it opens with a verdict line and carries findings already anchored to severity and file:line. The line directly under its verdict — which findings need a re-review and which the author self-certifies — is the comment's follow-up line, not a finding: Step 2 records nothing for it. Treat that structure as a head start on Step 2 — and nothing more. It buys no exemption from Step 3; a structured claim is still a claim.

**The worktree.** Work happens on a checkout of the MR branch. If the current directory is already on that branch, use it. Otherwise find the worktree `hyperpowers:finishing-a-development-branch` kept when it created the MR (`git worktree list`), and if it is gone, re-create it: `git worktree add <path> <branch>`. Record two facts about it:

- **Worktree path** — Steps 3, 6 and 7 all use it.
- **Pre-run tip** — `git -C <worktree> rev-parse HEAD`, run immediately after the worktree is resolved, before any fix touches it. This SHA is the boundary of what the run pushes: Step 7's report counts the commits after it and the saved copy names it, so it must be captured before Step 6 can move HEAD.

**Ingestion valve.** Above **25 unresolved threads** in the queue, do not read them all in the lead. Dispatch one general-purpose subagent with the forge read commands and the Step 2 record schema, and have it return only the normalized finding records — no thread bodies. Below that threshold, read them in the lead: the comment text is needed for judgment in Step 3 and for reply drafting in Step 7 anyway, and 25 threads is where that stops being cheap.

## Step 2: Normalize

Each review item becomes one finding record:

```
F<n> | thread: <thread id / permalink>  | reviewer: <login>
claim:    <what the reviewer asserts, in their terms>
location: <file>:<line>  (or "unanchored" for a general comment)
class:    [capability] | [convention]
severity: <per the Severity Anchor>
```

Class tags and severity come from `skills/common-patterns/pipeline-constants.md` (Finding Classification; Severity Anchor). That file scopes classification to reviews "or otherwise" and gives the lead final say, which is the authority to tag prose comments a colleague wrote without any tag at all. Cite those definitions; do not restate them.

Severity is exactly one of the Severity Anchor's three words — Critical, Important, Suggestion. No fourth tier (`Minor`, `Low`, `Nice-to-have`) is invented for a convention nit that feels more actionable than "Suggestion" sounds; a non-blocking finding is Suggestion, full stop.

**One comment can hold several findings.** A reviewer who writes "this leaks a handle and the variable name is wrong" filed one comment and two findings: they get separate records, separate verification, and separate dispositions. They share a source thread, so Step 7 merges their replies back into one.

## Step 3: Verify Against Project Reality

No finding is accepted because a reviewer wrote it. Findings whose correctness is self-evident — a typo, a name the code plainly does not have — pass through with a one-line evidence note. Everything else gets checked against:

- **The code** at the worktree — read the cited site and its callers, not just the diff hunk.
- **Project conventions** — CLAUDE.md, sibling implementations, the surrounding file's existing style.
- **Architecture decisions** — `docs/arch/adr/` when it exists. A finding that contradicts a recorded decision is a DECLINE candidate with the strongest evidence there is.
- **The source epic's design and anti-patterns** — when the branch is identifiable (an `epic/<id>` branch name, or `bd:` trailers in the branch's commits), `bd show <epic-id>` and read its Design and Anti-Patterns. A reviewer suggesting exactly what the epic forbids is the single most common false finding this step catches. The epic's Boundaries and out-of-scope lines are not Anti-Patterns: an Anti-Pattern says the design must never do this and carries its reason; a Boundary says this epic chose not to do it. The epic is closed, so a Boundary refutes nothing and defers nothing — verify the finding against the code as if the line did not exist, and note the Boundary on the row: crossing it is a scope decision (Step 5), and the architect's call.

Dispatch `hyperpowers:codebase-investigator` for structure questions ("does anything else call this?", "is this pattern used elsewhere?"). With three or more independent questions, dispatch them in parallel per `hyperpowers:dispatching-parallel-agents`.

Every finding exits this step in exactly one state, with the evidence attached:

- **confirmed** — the claim holds against the code and the conventions.
- **refuted** — the claim does not hold, and the evidence says why. Feeds DECLINE.
- **contested** — the claim rests on a preference, a convention this project does not share, or information neither side has. Feeds DECLINE-with-reasoning or NEEDS REVIEWER INPUT.

## Step 4: Escalation Check

Runs on **accepted `[capability]` defects only** — confirmed findings heading for a fix. `[convention]` findings never enter this step: no root-cause pass, no sweep. Proportionality is a requirement, not a mood.

**(a) Origin or symptom.** Is the flagged site where the defect originates, or where it surfaces? Trace backward per `hyperpowers:root-cause-tracing` until you reach the site that creates the bad state. A reviewer points at what they can see; that is frequently not where the fix belongs. Record the answer as `origin` or `symptom — origin at <file>:<line>`.

**(b) Class sweep.** Does the same bug shape exist elsewhere? Grep for the pattern, or dispatch codebase-investigator when the shape is structural rather than textual. This is `hyperpowers:debugging-with-tools` Rule 4 — one fix, many symptoms prevented — applied to a reviewer's finding instead of a bug report. Record `no siblings` or `N sibling sites: <file>:<line>, ...`.

Both results attach to the finding's row in the Step 5 table as evidence. **This step finds and never acts.** How far a fix travels is settled at Step 5: an origin or sibling sites in files the branch already changes ride with the fix, and anything past them is a scope decision, which belongs to the architect — not to the loop that discovered it.

## Step 5: Dispositions

One table. Every finding in the queue appears exactly once:

```
| Finding | Source | Class / Severity | Evidence | Class sweep | Disposition |
|---------|--------|------------------|----------|-------------|-------------|
| F1 <one-line claim> | <reviewer>, thread <id> | [capability] / <tier> | confirmed — <evidence> | symptom; 3 sibling sites, all in files the branch changes | FIX NOW (+ class fix) |
| F2 <one-line claim> | <reviewer>, thread <id> | [convention] / <tier> | confirmed — <evidence> | n/a | FIX NOW |
| F3 <one-line claim> | <reviewer>, thread <id> | [capability] / <tier> | refuted — <evidence> | n/a | DECLINE — <reasoning> |
| F4 <one-line claim> | <reviewer>, thread <id> | [capability] / <tier> | confirmed — <evidence> | no siblings | scope decision — <cost>; <line crossed> |
```

Dispositions come from exactly four words, registered in `skills/common-patterns/loop-interfaces.md`. No fifth word is invented here or anywhere else:

- **FIX NOW** — fixed on this branch, in this run.
- **FILE FOLLOW-UP** — real, not now: a forge issue carries it (`skills/common-patterns/forge-detection.md`, Issues). The source epic is closed by the time an MR draws review, so follow-ups never reopen it. **Operator-only.** The lead never writes this word on an open target (registry: `skills/common-patterns/loop-interfaces.md`); the architect writes it at a scope decision row, and the merged-or-closed-target rule (Step 1) is the one place it is written for them.
- **DECLINE** — not doing it, **and the row carries the written reasoning**. Declining a finding the evidence refutes is the correct outcome, and the reasoning is what makes it a professional answer rather than a refusal.
- **NEEDS REVIEWER INPUT** — the disagreement or ambiguity needs the reviewer before anything is decided. Step 7 replies with the question.

**The lead settles what the evidence settles.** Outside the asked rows below, a confirmed finding whose fix fits the branch is FIX NOW and a refuted finding is DECLINE, with the evidence as its reasoning. Those rows are final as written: the architect is not asked to accept them, one by one or as a batch, and Step 6 works them.

**Asked rows.** Three kinds of row are the architect's to settle, and each takes its own question:

- **A scope decision row** — below.
- **A contested finding** — the evidence does not settle it, and the architect may hold what neither side has. The first option is the disposition the lead would take: DECLINE with its reasoning, or NEEDS REVIEWER INPUT.
- **A Critical finding** — the row where a wrong default costs the most. The first option is the disposition the evidence supports.

**Scope decision rows.** A confirmed finding whose fix — at the flagged site, at its origin, or across the sibling sites Step 4 found — reaches files the branch never touched, crosses a Boundary of the closed epic, or is simply larger than the branch gets no disposition from the lead. Its cell reads `scope decision — <cost of fixing it now: files, tests, rough size>; <the line it crosses, if any>`. When the finding's own fix fits the branch and only its sibling sites reach past it, the row is FIX NOW and the sibling sites are the scope decision, priced the same way. A ticket is work pushed onto a future session, and a review that spawns tickets is the exception, not the shape of a normal run. Whether the work comes in, waits, or dies is the architect's decision; the lead's job is to price it.

A scope decision has three options: bring it in (FIX NOW), defer it to a ticket (FILE FOLLOW-UP), or drop it (DECLINE, reasoning recorded). The defer option carries, as its preview, the exact title and body of the issue it would file — the title is the finding's one-line claim; the body is the finding, its evidence, and the MR/PR reference — so choosing it approves that issue as shown, and Step 7 files it without asking again. When the branch is open and the cost line names bounded work, FIX NOW is the recommended option; otherwise recommend nothing and let the cost line speak.

**Asking.** A run with no asked rows prints nothing here and goes straight to Step 6; the table reaches the architect in Step 7's report. Otherwise print the table, then ask the asked rows via AskUserQuestion, following `skills/common-patterns/question-format.md` for form and timeouts: one question per row, in as few forms as its cap allows, each question carrying the finding and its evidence so it can be answered without the table.

**On timeout.** An expired question box is not an answer. Re-ask in durable prose and HOLD, emitting a Gate-State Block per `skills/common-patterns/loop-interfaces.md`. When a bd epic is identifiable for the branch, persist that block to its notes (`bd update <epic-id> --append-notes`) even though the epic is closed — a closed epic is still the branch's durable home, and a fresh session reconstructs the gate from bd alone. When no epic is identifiable, the block lives in the session transcript only; say so explicitly in the re-ask, so the architect knows the state is not recoverable from bd.

## Step 6: Execute (Tiered)

Work the table as Step 5 left it: the rows the lead settled and the answers the architect gave. Nothing here is pushed, posted, or filed — Step 7 delivers.

**Tier 1 — lead-fixed at the worktree.** Only the findings the eligibility bar in `skills/common-patterns/pipeline-constants.md` (Peek Fix Carve-out) admits; its suite rule governs here too. Read that section and apply it whole — this skill paraphrases no part of it, because a half-copied bar is how one bar becomes two. Anything the bar excludes takes Tier 2 instead. Verify each edit by reading or grepping the changed site, and dispatch `hyperpowers:test-runner` for the suite evidence the carve-out requires; edits the carve-out demotes land in Tier 2 rather than going out the door. A finding against a comment's claim is fixed by cutting the comment to what is true or deleting it — never by extending it (`skills/common-patterns/prose-style.md`, Comment Policy).

**Tier 2 — confirmed defects, failing test first.** Write the test that reproduces the defect, watch it fail for the right reason, then fix. `hyperpowers:test-driven-development` owns the cycle and `hyperpowers:testing-anti-patterns` owns what the test must not do. A reviewer who found a real defect found a missing test with it.

**Tier 3 — class fixes.** Only the sibling sites Step 5 settled — those in files the branch already changes, and those the architect brought in — each through the Tier 2 path. A class fix with no test at each site is a claim, not a fix.

**A fix that needs a call.** When a fix turns out to rest on something the evidence does not settle — two shapes that behave differently, wording only its owner can ratify — its finding is contested after all: take it back to Step 5 and ask it there. Never guess it, and never ask to confirm a fix the evidence already settles.

**FILE FOLLOW-UP.** One forge issue per deferred finding, per `skills/common-patterns/forge-detection.md` (Issues), with the title and body the architect saw on the defer option at Step 5. Filing is a forge write, and Step 7 makes it. On a merged or closed target, where the word was written for the architect (Step 1), draft the issue the same way and do not file it: the draft goes in Step 7's report with the reply that would cite it, and both go out when the architect says so. Class-level work that needs design rather than mechanical repetition routes to `/hyperpowers:brainstorm` instead of becoming an issue nobody can execute. Forge issues exist for FILE FOLLOW-UP dispositions and for nothing else in this loop — a FIX NOW does not get a tracking issue, and a DECLINE never does. Nothing here goes in bd: the source epic is closed and bd holds no backlog (`skills/using-hyper/SKILL.md`, Where work is tracked).

Run `hyperpowers:verification-before-completion` before any claim that something is fixed. The reply drafted in Step 7 states what changed; that statement must already be evidence.

**Commits.** Additive on the MR branch, one per finding or per coherent fix. The reviewer is the reader: an imperative subject describing the change itself, no class tags, no disposition words, no step or skill names — `skills/common-patterns/prose-style.md`'s human-facing baseline governs. Never amend, squash, rebase, or force-push a branch under review.

## Step 7: Replies + Delivery

**Draft one reply per source thread**, merging the findings that shared it:

- **Fixed** — what changed, in the reviewer's terms, and the commit SHA.
- **Deferred** — what was filed and where, so the reviewer can see it was not dropped.
- **Declined** — the reasoning in plain colleague prose: what was checked, what it showed. Never "we disagree" alone, and never a plugin word in sight.
- **Needs input** — the specific question, asked so a one-line answer can settle it.

Reply prose follows `skills/common-patterns/prose-style.md` (human-facing baseline): lead with the outcome, no praise-padding, no hedging, and no internal vocabulary of any kind — not class tags, not severity words, not disposition words, not the names of these steps. The reviewer never sees this machinery and should never learn it exists.

**Re-check the target state** before anything leaves, re-reading it the way Step 1 did. If the MR/PR became merged or closed since Step 1, nothing is pushed: each fix already applied falls under the merged-target rule (Step 6, FILE FOLLOW-UP) — its issue drafted and not filed, its reply held with it — and its commits stay at the worktree. When Step 1 recorded `unknown`, nothing is pushed, filed, or posted: the report hands every reply over as copy-paste and names the commits left at the worktree.

**The report.** Assemble it before anything leaves, in two layers per the Audience Contract (`skills/common-patterns/prose-style.md`, The Reader) — one citation, not restated:

```
## Review Response: <MR/PR> — <branch>

[Top layer, at most 6 sentences at architect altitude: what the review changed about the
system, what was declined and on what grounds, what moved to follow-up work, and
anything still open. No file:line, no internal vocabulary.]
Going out: [the push: N commits to <branch>, or none and why; the replies: N threads, or copy-paste and why; the issues: which, or none; held: what waits on the architect, and why; anything the invocation narrowed away]

### Dispositions
[Evidence layer — the Step 5 table as executed, one row per finding, with commit
SHAs for fixes; a row the architect answered is marked `(asked)`]

### Replies
[one entry per source thread: the thread, then the exact text going out; a held
reply says what it waits on]

### Issues
[the exact title and body of each issue — those the architect chose at a scope
decision, which this run files, and those drafted on a merged or closed target,
which wait for the architect; "- (none)" when empty, which is the normal run]

### Pending
[Awaiting-reviewer threads carried from Step 1, and threads left open on
NEEDS REVIEWER INPUT; "- (none)" when empty]
```

Apply the narrowing recorded at Step 1 — `report only` holds everything, `no push` holds the push and every reply that cites a commit, `no replies` holds the replies — and write what is left on the `Going out:` line, with the reason for anything held. Save the report with the Write tool to `~/.hyperpowers/opt/<YYYY-MM-DD>-<HHMM>-<repo>-<number or branch>.md` (a `/` in a branch name becomes `-`): the file's first line names the target, the pre-run tip, and the date, and the report follows as printed. No shell command writes under `~/.hyperpowers/` — no `mkdir`, redirect, heredoc, or `cp`: the path is outside the working directory, where a shell write waits on a permission prompt, and the Write tool creates the directory itself. Then print it and deliver.

**Delivery.** No gate: what the `Going out:` line names goes out with no confirmation of the text, the diff, or the target. The order is issues, then the push, then the replies — a reply naming an issue that does not exist, or a SHA the branch does not carry, is worse than a late reply:

- Issues: file each issue the architect chose at a scope decision, as shown there (`skills/common-patterns/forge-detection.md`, Issues), and put its number into the reply that cites it.
- Push: `git -C <worktree> push origin HEAD:<branch>`. Never force-push.
- Post: one reply into each source thread, using the **Thread reply** write commands in `skills/common-patterns/forge-detection.md` — never that file's top-level comment form, which opens a conversation the reviewer's thread never sees and which, on GitHub, overwrites the previous reply instead of adding one. Its caveats govern the fallbacks per forge: C10 for the reply forms themselves — a rejected GitLab reply may go out as a top-level comment after all (C2: `note create` first, the legacy form second), while a rejected GitHub reply is handed over as copy-paste per C10, never pushed through the overwriting top-level form. At rung 2 or 3, hand the reply text over as copy-paste instead of posting.

**When something fails.** A rejected or non-fast-forward push, a refused issue, a reply the forge rejects past its fallback: report the tool's output verbatim; never retry by overwriting, never rebase, never work around it. Whatever cites the thing that failed stays back — a reply naming a commit that was not pushed, a deferred reply whose issue was not filed — and everything else still goes out. The closing lines say what stayed back and why.

**Thread resolution belongs to the reviewer.** Post the reply into the thread and leave the thread open. Resolving your own threads takes the reviewer's decision away from them and breaks the next run's work queue.

**Closing lines.** The run ends with one line per thing that went out — each issue (its number and URL), the push (branch and new tip), each reply (its URL) — one line per thing that stayed back, naming why, and a last line giving the saved report's path. At rung 2 or 3 a reply's line is its copy-paste text, since that is how it goes out. Nothing else: no recap of the report. Add the same lines to the saved report under `### Delivered` with the Edit tool, replacing the file's last line with itself plus the section, so the copy read later records what the run did as well as what it decided.

</the_process>

<critical_rules>
## Rules That Have No Exceptions

1. **No finding is accepted at face value.** Step 3 runs on every finding whose correctness is not self-evident — including findings from a senior reviewer, and including structured findings carrying a peek marker. A claim is a hypothesis until the code says otherwise.
2. **The run settles and delivers without asking; it asks only the asked rows.** "Accept these dispositions?" and "send this?" are not questions this loop asks, in any wording: the lead settles every row the evidence settles, and Step 7 files, pushes, and posts what the table produced with no confirmation of the text, the diff, or the target. The only questions the loop puts to the architect about a finding are Step 5's asked rows — a scope decision, a contested finding, a Critical finding. What the invocation narrowed away never leaves.
3. **Accepted `[capability]` defects always get the escalation check.** Origin-or-symptom, then class sweep. Fixing only the flagged line is the whack-a-mole this skill exists to prevent.
4. **`[convention]` findings never escalate.** No root-cause pass, no sweep, no forge issue. Proportionality is a rule here, not a preference.
5. **The escalation check finds; scope past the branch is the architect's.** An origin or sibling sites in files the branch already changes ride with the fix; anything past them is a scope decision row. Widening a fix past the branch without that answer is scope taken, not scope granted.
6. **DECLINE is a first-class outcome and always carries written reasoning.** A refuted finding gets declined with its evidence. Silently complying with a wrong finding damages the code and teaches the reviewer nothing.
7. **Forge issues exist only for FILE FOLLOW-UP, and FILE FOLLOW-UP is the architect's word.** The lead never writes it on an open target; a finding it cannot settle as FIX NOW or DECLINE is a scope decision the architect takes with the cost in front of them — bring in, defer, drop. No issue is filed whose exact title and body the architect has not seen: the defer option shows them, and a merged-target draft waits in the report. Not for fixes made, not for declines, not for tracking the run. A review that ends in new tickets is the exception.
8. **Resolved threads are settled; reviewer threads are the reviewer's to resolve.** Never re-triage a resolved thread, never resolve one yourself.
9. **Colleague-facing text carries zero plugin vocabulary.** Replies and commit messages name changes, not classes, severities, dispositions, or steps.
10. **Never rewrite the branch under review.** Additive commits only; no amend, squash, rebase, or force-push.
11. **Every report is saved before anything is delivered.** Step 7 writes the saved copy and closes it with the delivery lines; a run nobody watched is read from that file.

## Common Excuses

All of these mean: **STOP. Follow the process as written.**

- "The reviewer is senior, just do what they said" — seniority raises the prior, it does not replace Step 3. The most expensive findings to accept blindly are the confident ones.
- "They're obviously right, skip the verification" — self-evident findings pass Step 3 in one line. Deciding a finding is obvious *without opening the file* is the face-value failure wearing a different hat.
- "Just fix what they asked, don't go looking for more" — that is the escalation check being skipped by name. A confirmed defect gets the origin question and the sweep; Step 5 then settles how far the fix travels.
- "The sweep found four more sites, fix them all while I'm here" — the opposite failure. Sites in files the branch already changes ride with the fix; the rest are a scope decision row, priced and asked.
- "Confirm the dispositions before fixing, to be safe" — across 124 batch rounds the architect accepted the lead's dispositions as proposed in 121. The lead settles what the evidence settles; the asked rows are where the answers differed (28 of 219 scope decisions).
- "Show the replies and the diff before sending, to be safe" — across 143 send gates the first option was taken in 136, nobody chose to hold or to edit a reply, and the boxes sat open 129 hours. The table is the approval; Step 7 delivers what it produced, and the report records it.
- "Every finding should get a forge issue for traceability" — ceremony inflation. The MR thread is the trace; issues exist for FILE FOLLOW-UP only.
- "The epic said this was out of scope, so file it" — a closed epic's Boundary was a scoping choice, not a prohibition. Verify the finding on the code, put the Boundary on the row, and let the architect decide whether to cross it now. Only an Anti-Pattern refutes.
- "Keep the MR focused, ticket the rest" — scope is the architect's to give or hold. Price the work on the row and ask; a ticket nobody chose is work pushed onto a future session.
- "It's real but bigger than this branch" — that sentence is the cost line, not a disposition. Write what it would take and leave the cell to the architect.
- "Declining looks combative, just make the change" — a decline with evidence is a professional answer; a silent bad change is a defect with a reviewer's name on it.
- "I disagree, so decline it" — disagreement without evidence is a contested finding, and that row is asked. DECLINE requires something checked.
- "The review is one comment, this is too much process" — a one-finding run is one row in one table and, when the evidence settles it, no question at all. The loop scales down; skipping steps is not how.
- "Resolve the threads so the MR looks clean" — resolution is the reviewer's signal, and taking it breaks the next run's queue.
- "The MR is already merged, push the fix anyway" — a merged or closed target takes no pushes. The confirmed findings become follow-up issue drafts in the report, filed when the architect says so.
- "Restate the severity tiers here so the skill reads standalone" — cite `pipeline-constants.md`. Restating a single-sourced definition is how two definitions start disagreeing.
</critical_rules>

<verification_checklist>
Before the report is printed:
- [ ] Forge and degradation rung stated; target state recorded; any narrowing said with the invocation recorded; threads read WITH resolution state (Step 1)
- [ ] Work queue = unresolved threads only; awaiting-reviewer threads excluded and carried to the report; an empty queue ended the run with a short "nothing to triage" note and no questions (Step 1)
- [ ] Every review claim has its own finding record with class and severity assigned (Step 2)
- [ ] Every finding exits Step 3 confirmed, refuted, or contested — with evidence, and none accepted on the reviewer's authority alone
- [ ] Every accepted `[capability]` defect carries an origin-or-symptom answer and a class-sweep result; no `[convention]` finding was escalated (Step 4)
- [ ] One disposition table covered every finding exactly once, each ending in one of the four registered words; the lead settled every row the evidence settled and asked nothing about those rows; every scope decision row carried a cost line and its own question, the defer option showing the issue's exact title and body; every contested and every Critical finding took its own question; the lead wrote no FILE FOLLOW-UP on an open target; every DECLINE carries written reasoning; gate-state persisted on any timeout (Step 5)
- [ ] Fixes executed in tier: carve-out-eligible fixes verified and suite-checked, confirmed defects test-first, class fixes only across the sibling sites Step 5 settled; a fix that needed a call went back to Step 5; forge issues drafted for FILE FOLLOW-UP only (Step 6)
- [ ] Commit messages and reply drafts carry no internal vocabulary (Step 6, Step 7)
- [ ] Target state re-checked before delivery; nothing pushed to a merged or closed target, and nothing pushed, filed, or posted on an `unknown` one (Step 7)
- [ ] Report assembled in both layers with its `Going out:` line, dispositions, replies, issues, and pending threads; the invocation's narrowing applied; the report saved to its local file, then printed (Step 7)

Before the run ends:
- [ ] Delivered with no question: the issues the architect chose filed, then the push, then one reply into each source thread; nothing went out citing a commit or an issue that did not land; every failure reported verbatim and never retried; threads left for the reviewer to resolve (Step 7)
- [ ] The run ended with one line per thing that went out, one per thing that stayed back, and the saved report's path, with no recap; the same lines added to the saved report with the Edit tool (Step 7)
</verification_checklist>

<integration>
**This skill calls:**
- `hyperpowers:codebase-investigator` (Step 3 verification, Step 4 class sweep; in parallel per `hyperpowers:dispatching-parallel-agents` at 3+ independent questions)
- `hyperpowers:test-runner` (Step 6, suite evidence for capability-touching edits)
- `hyperpowers:test-driven-development` + `hyperpowers:testing-anti-patterns` (Step 6, Tier 2 and Tier 3 fixes)
- `hyperpowers:root-cause-tracing` and `hyperpowers:debugging-with-tools` (Step 4 escalation doctrine)
- `hyperpowers:verification-before-completion` (Step 6, before any fixed claim)
- `hyperpowers:brainstorming` (Step 6, design-shaped class work)
- general-purpose subagent (Step 1 ingestion valve, above 25 unresolved threads)

**This skill is called by:**
- User, via `/hyperpowers:opt`
- The lead of a run, with the vetoes a sign-off page returned on an open MR
- `hyperpowers:using-hyper`'s routing table, when review feedback arrives on the user's own MR/PR
- `hyperpowers:finishing-a-development-branch` — the worktree it keeps after creating an MR is where this loop works when feedback arrives

**Sibling, not overlap:** `hyperpowers:peek` reviews someone else's branch read-only and routes findings to its author. This skill is that author's side: it writes fixes on its own branch and answers the reviewer. Shared forge plumbing lives in `skills/common-patterns/forge-detection.md`, so neither duplicates the other.
</integration>
