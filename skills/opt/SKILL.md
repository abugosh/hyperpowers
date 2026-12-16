---
name: opt
description: "Use when review feedback arrives on your MR/PR ('address the review', 'respond to MR comments', 'the reviewer said X') — triage each finding against project reality, escalate accepted defects to root cause and bug class, settle a disposition for each, apply proportioned fixes, then push them and post the thread replies with no approval round: the run asks only what the evidence cannot settle (a scope decision, a contested or Critical finding), saves its report to a local file, and words with the invocation ('report only', 'no push', 'no replies') narrow what goes out"
---

<skill_overview>
The receiving side of code review on your own MR/PR: ingest the threads, test each claim against the project, find the root cause and siblings of the real defects, settle a disposition for every finding, fix, and reply.

Two rules shape the run. A reviewer's claim is a hypothesis until checked, whoever wrote it. And the run asks the architect only what the evidence cannot settle (Step 5, Asked rows). It never asks them to accept the dispositions or to approve what is about to go out; the saved report records both.
</skill_overview>

<rigidity_level>
MEDIUM-LOW FREEDOM — the step order, the four disposition words, the escalation check, and the three kinds of asked row are fixed, for a one-comment review as much as a large one. Investigation depth in Steps 3 and 4 follows what the finding claims.
</rigidity_level>

<when_to_use>
- Review feedback arrived on your own MR/PR: a colleague's threads, a posted peek comment, or review text pasted into the session
- A run's sign-off page returned vetoes on an open MR

**Don't use for:**
- Reviewing someone else's branch, MR, or PR → `hyperpowers:peek`
- Re-verifying an epic against its bd spec with no review → `hyperpowers:review-implementation`
- Checking your own work with no reviewer → `hyperpowers:verification-before-completion`
</when_to_use>

<the_process>

## Step 1: Resolve & Ingest

**The target.** Parse the `/opt` argument:
- MR/PR URL → forge and number from the URL shape
- Bare number → the current repo's MR/PR at that number
- Branch name → that branch's open MR/PR
- No argument → the current branch (`git branch --show-current`) and its open MR/PR
- Pasted review text → when the paste or the user names the MR/PR, read it as above. Otherwise the paste is the only source: skip the forge reads, record the target state as `unknown`, and go to Step 2.
- Vetoes from a run's sign-off (`skills/common-patterns/decision-protocol.md`, Applying it) → the MR named with them. Each veto joins the queue as the user's decision, not a claim to test: its claim is the default as recorded and what the user wants instead, its thread reads `sign-off`, it exits Step 3 confirmed, its disposition is FIX NOW whatever it costs, and it gets no reply.

Record anything the user says, with the invocation or while the run is working, that narrows what goes out (`report only`, `no push`, `no replies`, in whatever words). Step 7 applies it. Narrowing only removes.

**The reads.** From `skills/common-patterns/forge-detection.md`: run the Detection idiom and state the rung in force, read the target, and read the threads with their resolution (Review state). Record the **target state**: `open`, `merged`, `closed`, or `unknown`.

**The queue is the unresolved threads.** A resolved thread is settled; never re-triage it.

- **Awaiting reviewer.** An unresolved thread whose latest comment is ours is not new work. It goes to the report's Pending section, and re-enters the queue only when a reviewer comments after it; that comment is then the finding. "Ours" means the comment's author login matches the target's author login (that file, Author fields) and the comment does not end in a peek marker: authors peek their own MRs, and that comment is a review whoever posted it. If the reads cannot establish the login, say so and treat every unresolved thread as work: a duplicate reply is recoverable, a dropped finding is not.
- **Nothing to triage.** When no thread is left and no veto came in, say so in at most three sentences (target, rung, thread counts) and end the run.
- **Merged or closed target.** Carry on through triage and verification, but apply and push nothing. Every finding that would have been fixed or priced becomes FILE FOLLOW-UP, its issue drafted and not filed.
- **A peek comment** ends in `<!-- peek: <sha> -->` and carries findings with severity and file:line. Use that structure in Step 2; it earns no exemption from Step 3. The line under its verdict is follow-up guidance, not a finding.

**The worktree.** Use the current directory if it is on the MR branch; otherwise the worktree hyperpowers:finishing-a-development-branch kept (`git worktree list`); otherwise `git worktree add <path> <branch>`. Record its path, and the **pre-run tip** (`git -C <worktree> rev-parse HEAD`) before any fix touches it.

**Over 25 unresolved threads,** dispatch one general-purpose subagent with the read commands and the Step 2 record format, returning only the records. At or below that, read them yourself: you need the text for judgment and replies.

## Step 2: Normalize

One record per claim. A comment that makes two claims is two findings with separate verification and dispositions; they share a thread, so their replies merge in Step 7.

```
F<n> | thread: <thread id / permalink>  | reviewer: <login>
claim:    <what the reviewer asserts, in their terms>
location: <file>:<line>  (or "unanchored" for a general comment)
class:    [capability] | [convention]
severity: Critical | Important | Suggestion
```

Class and severity are defined in `skills/common-patterns/pipeline-constants.md` (Finding Classification; Severity Anchor). There is no fourth tier: a non-blocking nit is a Suggestion.

## Step 3: Verify Against Project Reality

A finding that is evident once you open the file (a typo, a name the code does not have) passes with a one-line evidence note. Check every other one against:

- **The code** at the worktree: the cited site and its callers, not just the diff hunk.
- **Conventions:** CLAUDE.md, sibling implementations, the surrounding file.
- **Decisions:** `docs/arch/adr/`, when it exists. A finding that contradicts one is a strong DECLINE candidate.
- **The source epic,** when the branch identifies it (an `epic/<id>` name, or `bd:` trailers in its commits): `bd show <epic-id>`, Design and Anti-Patterns. A reviewer suggesting what the epic forbids is the most common false finding. An **Anti-Pattern** refutes. A **Boundary** does not: it was one closed epic's scoping choice, so verify the finding as if it were not there, and note on the row that the fix would cross it.

Use `hyperpowers:codebase-investigator` for structure questions, in parallel when there are three or more (`hyperpowers:dispatching-parallel-agents`).

Every finding leaves in one state, with its evidence:
- **confirmed** — the claim holds.
- **refuted** — it does not, and the evidence says why.
- **contested** — it rests on a preference, a convention this project does not share, or information neither side has. Disagreeing without evidence is contested, not refuted.

## Step 4: Escalation Check

For every confirmed `[capability]` finding, and never for a `[convention]` one:

- **Origin or symptom?** Trace back to the site that creates the bad state (`hyperpowers:root-cause-tracing`). Reviewers point at what they can see. Record `origin`, or `symptom — origin at <file>:<line>`.
- **Siblings?** Look for the same bug shape elsewhere, by grep or, when the shape is structural, codebase-investigator. Record `no siblings`, or `N sibling sites: <file>:<line>, ...`.

This step finds and changes nothing. Step 5 settles how far each fix travels.

## Step 5: Dispositions

One table, every finding in it exactly once:

```
| Finding | Source | Class / Severity | Evidence | Class sweep | Disposition |
|---------|--------|------------------|----------|-------------|-------------|
| F1 <one-line claim> | <reviewer>, thread <id> | [capability] / <tier> | confirmed — <evidence> | symptom; 3 sibling sites, all in files the branch changes | FIX NOW (+ class fix) |
| F2 <one-line claim> | <reviewer>, thread <id> | [convention] / <tier> | confirmed — <evidence> | n/a | FIX NOW |
| F3 <one-line claim> | <reviewer>, thread <id> | [capability] / <tier> | refuted — <evidence> | n/a | DECLINE — <reasoning> |
| F4 <one-line claim> | <reviewer>, thread <id> | [capability] / <tier> | confirmed — <evidence> | no siblings | scope decision — <cost>; <line crossed> |
```

The four words (registered in `skills/common-patterns/loop-interfaces.md`):

- **FIX NOW** — fixed on this branch, in this run.
- **DECLINE** — not doing it, with the reasoning written on the row. A wrong finding is declined, not quietly complied with.
- **NEEDS REVIEWER INPUT** — the reviewer has to answer something first. Step 7 asks them.
- **FILE FOLLOW-UP** — real, not now; a forge issue carries it. This is the architect's word. You write it only on a merged or closed target (Step 1).

**What you settle.** Outside the asked rows below, a confirmed finding whose fix fits the branch is FIX NOW, and so are its origin and sibling sites in files the branch already changes. A refuted finding is DECLINE. These rows are final.

**Asked rows.** Three kinds go to the architect, one question each:

- **A contested finding.** First option: what you would do, DECLINE with its reasoning or NEEDS REVIEWER INPUT.
- **A Critical finding.** First option: the disposition the evidence supports.
- **A scope decision.** The fix, at the site, its origin, or its siblings, reaches files the branch never touched, crosses the epic's Boundary, or is larger than the branch. You price it and do not settle it: the cell reads `scope decision — <cost of fixing it now: files, tests, rough size>; <the line it crosses, if any>`. When only the siblings reach past the branch, the finding is FIX NOW and the siblings are the scope decision. Three options:
  - bring it in (FIX NOW), recommended when the branch is open and the cost line names bounded work; otherwise recommend nothing
  - defer it (FILE FOLLOW-UP), with the exact issue title and body as the option's preview: the title is the finding's one-line claim; the body is the finding, its evidence, and the MR/PR reference. Choosing it approves that issue as shown.
  - drop it (DECLINE, with the reasoning)

**Asking.** With no asked rows, print nothing and go to Step 6. Otherwise print the table and ask with AskUserQuestion (`skills/common-patterns/question-format.md`), each question carrying its finding and evidence so it can be answered without the table.

An expired box is not an answer. Re-ask in prose and hold, with a Gate-State Block (`skills/common-patterns/loop-interfaces.md`). Persist it to the branch's epic, closed or not (`bd update <epic-id> --append-notes`). With no identifiable epic, say that the state lives only in this session.

## Step 6: Execute

Work the table. Nothing is pushed, posted, or filed yet.

- **Tier 1, direct edits.** Findings eligible under `skills/common-patterns/pipeline-constants.md` (Peek Fix Carve-out; read it, its suite rule applies here). Verify each by reading or grepping the site, with suite evidence from `hyperpowers:test-runner` where the carve-out requires it. An edit the suite rule demotes goes to Tier 2. A wrong comment is cut or deleted, never extended.
- **Tier 2, every fix Tier 1 does not admit.** Failing test first (`hyperpowers:test-driven-development`, `hyperpowers:testing-anti-patterns`).
- **Tier 3, sibling sites.** The ones Step 5 settled, each through Tier 2 with its own test.

**A fix that turns out to need a call** (two shapes that behave differently, wording only its owner can ratify) makes its finding contested: ask it under Step 5. Never guess it.

**FILE FOLLOW-UP.** One issue per deferred finding, as the architect saw it; Step 7 files it. On a merged or closed target it is drafted only: the issue and the reply that cites it wait in the report until the architect says so. Work that needs design goes to `/hyperpowers:brainstorm` instead. No other disposition gets an issue, and deferred work never goes in bd (`skills/using-hyper/SKILL.md`, Where work is tracked).

**Commits.** One per finding or coherent fix, added on top of the branch; never amend, squash, rebase, or force-push. The reviewer reads them: an imperative subject about the change, with no class, disposition, step, or skill names.

Run `hyperpowers:verification-before-completion` before saying anything is fixed.

## Step 7: Replies + Delivery

**Draft one reply per source thread,** merging the findings that share it:

- **Fixed** — what changed, in the reviewer's terms, and the commit SHA.
- **Deferred** — what was filed, and where.
- **Declined** — what was checked and what it showed.
- **Needs input** — a question a one-line answer can settle.

Lead with the outcome. No praise, no hedging, and no internal vocabulary: no class, severity, disposition, or step names (`skills/common-patterns/prose-style.md`, human-facing baseline).

**Re-read the target state.** If it became merged or closed since Step 1, push nothing: applied fixes stay at the worktree, their issues are drafted and not filed, and their replies are held. If it is `unknown`, push, file, and post nothing: the report hands over every reply as copy-paste and names the commits left at the worktree.

**Assemble the report** (two layers, per `skills/common-patterns/prose-style.md`, The Reader):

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

Apply the narrowing from Step 1: `report only` holds everything; `no push` holds the push and every reply that cites a commit; `no replies` holds the replies. Give the reason for anything held on the `Going out:` line.

**Save it** with the Write tool to `~/.hyperpowers/opt/<YYYY-MM-DD>-<HHMM>-<repo>-<number or branch>.md` (a `/` in a branch name becomes `-`). Its first line names the target, the pre-run tip, and the date; the report follows as printed. Never write under `~/.hyperpowers/` from the shell, `mkdir` included: that path waits on a permission prompt, and the Write tool creates the directory itself.

**Print the report, then deliver what `Going out:` names,** in this order, so that no reply cites something that does not exist:

1. **Issues** the architect chose (`skills/common-patterns/forge-detection.md`, Issues). Put each number into the reply that cites it.
2. **Push:** `git -C <worktree> push origin HEAD:<branch>`.
3. **Replies,** each into its own thread, with the Thread reply commands in `forge-detection.md`, never the top-level form. Caveat C10 gives the fallback when one is rejected. At rung 2 or 3, hand the text over as copy-paste. Leave every thread open: resolving it is the reviewer's signal, and the next run's queue depends on it.

**When something fails,** report the tool's output verbatim. Beyond a reply's C10 fallback, do not retry, rebase, or work around it. Hold whatever cites the thing that failed; everything else still goes out.

**Closing lines.** One line per thing that went out: each issue (number and URL), the push (branch and new tip), each reply (its URL, or at rung 2/3 its copy-paste text). One line per thing held, with why. Last, the saved report's path. No recap. Add the same lines to the saved report under `### Delivered` with the Edit tool, replacing the file's last line with itself plus the section.

</the_process>

<verification_checklist>
Before the report is printed:
- [ ] Every claim in the queue has a record, an evidence-backed state, and one row in the table
- [ ] Every confirmed `[capability]` finding has an origin answer and a sibling sweep
- [ ] Only asked rows were asked, and each was
- [ ] Commits and replies carry no internal vocabulary; the target state was re-read; the report is saved

Before the run ends:
- [ ] Issues, push, and replies went out in order, and nothing cites what did not land
- [ ] Closing lines printed and added to the saved report
</verification_checklist>

<integration>
**Calls:** `hyperpowers:codebase-investigator`, `hyperpowers:test-runner`, `hyperpowers:test-driven-development`, `hyperpowers:testing-anti-patterns`, `hyperpowers:root-cause-tracing`, `hyperpowers:verification-before-completion`, `hyperpowers:brainstorming` (design-shaped follow-up work).

**Called by:** the user, via `/hyperpowers:opt`; the lead of a run, with vetoes from its sign-off page; the using-hyper routing table.
</integration>
