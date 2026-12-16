# Common Rationalizations - STOP

These rationalizations appear across multiple contexts. When you catch yourself thinking any of these, STOP - you're about to violate a skill.

## Process Shortcuts

| Excuse | Reality |
|--------|---------|
| "This is simple, can skip the process" | Simple tasks done wrong become complex problems. |
| "Just this once" | No exceptions. Process exists because exceptions fail. |
| "I'm confident this will work" | Confidence ≠ evidence. Run the verification. |
| "I'm tired" | Exhaustion ≠ excuse for shortcuts. |
| "No time for proper approach" | Shortcuts cost more time in rework. |
| "Partner won't notice" | They will. Trust is earned through consistency. |
| "Different words so rule doesn't apply" | Spirit over letter. Intent matters. |
| "I'll add a confirmation step before the expensive part, to be safe" | Across 89 peek intent gates the aims changed in about 6 runs and the user took the recommended option 78% of the time. A stop the skill does not name costs the user a round for nothing; the report is where they judge, with the findings in front of them (`skills/peek/SKILL.md`). |
| "Show the exact thing before it goes out, to be safe" | 117 of about 118 peek delivery approvals went through unchanged, and 136 of 143 opt send gates took the first option with no hold and no reply edited. An election is the approval; what was elected goes out, and a second look at the same decision is the needy workflow the evidence removed. |
| "Confirm the dispositions before acting on them, to be safe" | 121 of 124 opt batch rounds accepted the lead's dispositions as proposed, while 28 of 219 scope decisions were answered differently from the first option. The lead settles what the evidence settles and asks the rows it cannot (`skills/opt/SKILL.md`, Step 5). |
| "Nobody is watching this run, so ask before anything goes out" | Across 204 answered peek decision rounds the user posted the comment in 205 of 206 questions, followed the lead's approve-or-hold call in 119 of 119 and took every offered fix in 155 of 162, while the boxes sat open 166 hours and 6 elected deliveries were lost to a branch that moved during the wait. Where a skill elects, the election goes out and the report is the record (`skills/peek/SKILL.md`, Step 6). |
| "The finding needs a push, and a push resets approvals, so hold the approval on this re-review" | 24 of 47 later-round peek runs held their approval on that reasoning; two raters both found a must-fix behind none of those holds, and one found one behind 3. 51 of 64 later-round Importants were in code changed since the previous review, so each required fix bought another round. On a re-review only a Critical holds (`skills/peek/SKILL.md`, Step 5). |

## Verification Shortcuts

| Excuse | Reality |
|--------|---------|
| "Should work now" | RUN the verification command. |
| "Looks correct" | Run it and see the output. |
| "Tests probably pass" | Probably ≠ verified. Run them. |
| "Linter passed, must be fine" | Linter ≠ compiler ≠ tests. Run everything. |
| "Partial check is enough" | Partial proves nothing about the whole. |
| "Agent said success" | Agents lie/hallucinate. Verify independently. |
| "I'm confident this fixes it" | Confidence ≠ evidence. Run the verification. |

## Documentation Shortcuts

| Excuse | Reality |
|--------|---------|
| "File probably exists" | Use tools to verify. Don't assume. |
| "Design mentioned it, must be there" | Codebase changes. Verify current state. |
| "I can verify quickly myself" | Use investigator agents. Prevents hallucination. |
| "User can figure it out during execution" | Your job is exact instructions. No ambiguity. |

## Planning Shortcuts

| Excuse | Reality |
|--------|---------|
| "Can skip exploring alternatives" | Comparison reveals issues. Always propose 2-3. |
| "Partner knows what they want" | Questions reveal hidden constraints. Always ask. |
| "Whole design at once for efficiency" | Incremental validation catches problems early. |
| "Checklist is just suggestion" | Track every item in the repo's tracker (bd when beads is present, TodoWrite otherwise). |
| "Subtask can reference parent for details" | NO. Subtasks must be complete. NO placeholders, NO "see parent". |
| "I'll use placeholder and fill in later" | NO. Write actual content NOW. No meta-references like "[detailed above]". |
| "Design field is too long, use placeholder" | A placeholder is a missing spec. Write the content the task needs — and only that; length is not the goal. |
| "Should I continue to the next task?" | YES. You have a tracked plan. Execute it. Don't interrupt your own workflow. |
| "Let me ask user's preference for remaining tasks" | NO. The user gave you the work. Do it. Only ask at natural completion points. |
| "Should I stop here or keep going?" | Your tracker tells you. If tasks remain, continue. |
| "Spec is truncated but the gist is clear" | A truncated spec (e.g. "[Remaining steps truncated]") is a missing spec. Route through writing-plans. |

## Execution Shortcuts

| Excuse | Reality |
|--------|---------|
| "Task is already tracked, don't need step tracking" | Tasks have 4-8 implementation steps. Without substep tracking, steps 4-8 get skipped. |
| "Made progress on the task, can move on" | Progress ≠ complete. All substeps must finish. 2/6 steps = 33%, not done. |
| "Other tasks are waiting, should continue" | Current task incomplete = blocked. Finish all substeps first. |
| "Can finish remaining steps later" | Later never comes. Complete all substeps now before closing task. |
| "It's real but out of scope, file a follow-up" | A ticket is the operator's decision, never the loop's default. Price the work and ask: bring in, defer, or drop. |
| "I'll file a bd issue so it's tracked" | bd holds epics in flight, never a backlog. Work that outlives the epic is a forge issue, proposed at a gate and filed on approval (`skills/using-hyper/SKILL.md`, Where work is tracked). |
| "The user said fix it, no need to ask about an issue" | Creating a forge issue is an outward write; the proposal is shown first and a decline is recorded. Filing without asking and skipping silently are both wrong. |
| "The epic's Boundaries said not to touch this" | A closed epic's Boundary was a scoping choice, not a prohibition. Only an Anti-Pattern refutes; a Boundary is gate context. |

## Dispatch Shortcuts

| Excuse | Reality |
|--------|---------|
| "The report is short enough to return inline" | A report with section headings travels by file (`report-file-contract.md`). Short reports truncate too; the file costs nothing. |
| "The subagent put the whole report in chat, I'll use that" | A chat report is the truncation path. Read nothing from it; re-dispatch once with the same path so the agent resumes from the file. |
| "Re-dispatch fresh, the partial file is junk" | The partial file is the evidence a resume starts from. Same path, same prompt; the agent continues from the first missing section. |
| "The file write failed, returning inline is the fallback" | There is no fallback. Fix the write, then return the one line. |
| "I'll tell the reviewer I've accepted this as forced, or that the suite is already green" | A reviewer's dispatch carries questions, never the lead's verdict (executing-plans, Stage 2). A verdict in the prompt anchors the review toward PASS. |

## Run Shortcuts

| Excuse | Reality |
|--------|---------|
| "I fixed the comments after the review, so it needs another review" | After 31 rounds that found only `[convention]` gaps, the second review approved 22, found only `[convention]` gaps again in 7, and a `[capability]` gap in 2. Verify the fix and move on (`pipeline-constants.md`, Round Caps). |
| "The branch is built and approved; the user will say when to open the MR" | 33 of 66 open epics in one repo were approved and never closed, some for months. The user calls it "inventory on a shelf rotting". Open the MR (`executing-plans`, Lane Completion). |
| "Validation couldn't run, so I'll hold the MR" or "I'll mention it in the description" | Held work rots, and two MRs that said "Walk pending" in prose were merged unwalked. Open the MR with an unresolved thread (`finishing-a-development-branch`, Option 2). |
| "I should check this choice with the user before going on" | Build sessions spent 294 hours blocked on question boxes in two weeks. After the harvest, take the option you would recommend, number it, and go on (`decision-protocol.md`, Defaults). |
| "I'll sum up the calls and defaults in a closing report" | The user on those reports: "kinda squishy, I'll end up asking a few times and not doing a good review". Every call is a card with a disposition (`decision-protocol.md`, Sign-off). |
| "The question is clear, I don't need an example" | It is clear to whoever wrote it. The replies were "Give me an example so I understand" and "Not sure what this means". Use the card (`question-format.md`). |
| "The executor ended its turn without a verdict, so re-dispatch it" | 26 of 37 such returns were followed by a real verdict. `RUNNING:` means wait for the timer (`run-contract.md`, Waiting on an executor). |
| "Cap the executors to keep the host healthy" | 53% of 1,019 dispatches ran alone and only 7 ran more than four wide; what failed was heavy commands across sessions. Gate those (`pipeline-constants.md`, Heavy-Job Gate). |

## Quality Shortcuts

| Excuse | Reality |
|--------|---------|
| "Small gaps don't matter" | Spec is contract. All criteria must be met. |
| "Will fix in next MR" | This MR should complete this work. Fix now. |
| "Partner will review anyway" | You review first. Don't delegate your quality check. |
| "Good enough for now" | "Now" becomes "forever". Do it right. |

## Comment Shortcuts

| Excuse | Reality |
|--------|---------|
| "It's an invariant, so the policy allows it" | The policy allows the sentence that states it, not the paragraph that proves it. |
| "This clause is subtle, one sentence won't hurt" | Make the code say it. If you cannot name the wrong edit the comment prevents, there is no comment. |
| "The reviewer requires evidence for every claim" | Evidence goes in the test and the commit body. A comment that argues with a reviewer is noise even when true. |
| "Someone might 'simplify' this away, so I'll warn them" | A comment written for an imagined critic is noise. One sentence of hazard, or nothing. |
| "The reviewer said the comment was wrong, so I corrected it" | A wrong comment is cut or deleted, never extended. |
| "Every clause here has a hazard" | Then each gets one sentence. A hazard that needs a paragraph is an ADR. |
| "The policy is never numeric, so volume can't be a finding" | Shape is evidence. A comment longer than its code is presumed misplaced until each sentence passes. |
| "The spec explained it, so the code should too" | The spec is for the executor. Nothing in Why or Context is transcribed into comments. |
| "The value changed, so the comment should say why and what it was" | Lineage lives in the commit body and the issue. The comment holds the live constraint in one sentence, or nothing. |

## TDD Shortcuts

| Excuse | Reality |
|--------|---------|
| "Test is obvious, can skip RED phase" | If you don't watch it fail, you don't know it works. |
| "Will adapt this code while writing test" | Delete it. Start fresh from the test. |
| "Can keep it as reference" | No. Delete means delete. |
| "Test is simple, don't need to run it" | Simple tests fail for subtle reasons. Run it. |
| "Tests after achieve the same goals" (deadline/authority pressure) | Tests-after prove nothing about intent. Test first, even shipping in 10 minutes. |
| "Deleting X hours of work is wasteful" | Sunk cost. Untested code is the waste. |

## Research Shortcuts

| Excuse | Reality |
|--------|---------|
| "I can research quickly myself" | Use agents. You'll hallucinate or waste context. |
| "Agent didn't find it first try, must not exist" | Be persistent. Refine query and try again. |
| "I know this codebase" | You don't know current state. Always verify. |
| "Obvious solution, skip research" | Codebase may have established pattern. Check first. |

## Skill Routing Shortcuts

| Excuse | Reality |
|--------|---------|
| "This is just a simple question" | Questions are tasks. Check the routing table. |
| "I can check git/files quickly" | Files lack context. Check for skills first. |
| "Let me gather information first" | Skills tell you HOW to gather. Check first. |
| "This doesn't need a formal skill" | If a skill exists, using it is mandatory. |
| "I remember this skill" | Skills evolve. Load the current version via the Skill tool. |
| "This doesn't count as a task" | Taking action = task. Check the routing table. |
| "The skill is overkill for this" | Skills exist because "simple" becomes complex. |
| "I'll just do this one thing first" | Check for skills BEFORE doing anything. |
| "Instruction was specific so I can skip the workflow" | Specific instructions = WHAT, not HOW. Route through the table. |

**All of these mean: STOP. Follow the requirements exactly.**

## Skill Authoring Shortcuts

| Excuse | Reality |
|--------|---------|
| "Agents probably do X here, I'll add a rule" | A hypothesis. Ask the user; edit when the failure is recorded (`skills/writing-skills/SKILL.md`). |
| "A quick subagent run will tell me if the wording works" | It shows the wording renders once. Read it as the agent would, then author. |
| "The fixture passed, so the fix works" | A pass proves rendering, not a field rate. Long-session failures rarely reproduce short. |
| "I'll add an exception clause for the case that broke" | Cut the sentence the case falsified. One rule, no branch. |
| "I'll restate the rule here so the reader needn't follow the link" | That is the drift. Cite the home by path. |
| "I'll commit this and show the diff after" | The diff is the hand-off. The user edits first; commit on their word. |

## Why This Matters

Rationalizations are how good processes fail:
1. Developer thinks "just this once"
2. Shortcut causes subtle bug
3. Bug found in production/MR
4. More time spent fixing than process would have cost
5. Trust damaged

**No shortcuts. Follow the process. Every time.**
