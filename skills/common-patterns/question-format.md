# Question Format

Single source of truth for how skills ask the user questions. Skills
reference this file — never restate a question-format template.

## The Card

Every question has this shape, whether it goes out through AskUserQuestion or
as a card on a sign-off page (`decision-protocol.md`). The user does not have
the author's context and may see only the question itself.

- **Setting.** What happens today and why it needs a decision, in the user's
  terms. No internal ids (tasks, epics, lanes, requirement or default
  numbers): name the thing by what it does.
- **Example.** One or two concrete cases: a named person, dates, amounts; a
  screenshot when it is about a screen.
- **Options.** Each with its consequence, and what it costs to change now
  versus later.
- **Recommendation.** One option, with the evidence for it.

❌ "Should the per-line clause key on `requires_review` or `review_status`?"

✅ "After Grace submits her new baby's enrollment, her medical card says
'takes effect once your changes are approved'. Her employer approves births
automatically, so nobody will review it. Should the card drop that sentence
when no review is coming?"

## Asking with AskUserQuestion

Never print questions and wait for a reply.

- The setting and the example go in the question text; each option's
  consequence and cost go in its description.
- Put your recommended option FIRST, labeled "(Recommended)".
- At most 4 questions per round; multiple choice preferred.
- Ask one critical/blocking question at a time; group lesser ones.
- Ground questions in evidence gathered first (investigate → share → opine →
  ask); generic interrogation misses hidden constraints.
- Stop once the design space is clear — remaining minor unknowns become Open
  Questions in the epic or record.

## Timeouts

An expired question box is not an answer: the user may be in another window.
At the harvest, and at any gate a skill outside the build chain names, re-ask
in durable form and hold; never go past on a timeout.
Between the harvest and the sign-off the build chain has nothing to time out:
it takes defaults (`decision-protocol.md`).
