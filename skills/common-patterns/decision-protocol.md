# Decision Protocol

Single source for who decides what while work is planned and built, and how
those decisions reach the user. Consumers (brainstorming, executing-plans,
finishing-a-development-branch, opt) cite this file; none restates it. The
run, its lanes, and its directory are `run-contract.md`.

The protocol is the same whether or not the user is watching. It has four
parts: the harvest asks, defaults keep work moving, hard stops park a lane,
and the sign-off puts every decision in front of the user.

## Harvest

Before any lane is planned, settle the calls only the user can make: what the
change should do where the ask leaves it open, what is in and out, and how
the result will be validated. Each carries a recommendation. In brainstorming
this is Steps 1 to 4.

The harvest ends with a sign-off page (below), which also says what signing
it starts: the lanes, and the MRs that will open with no further question.
This is the only round that waits.

Calls are numbered across the run: `C1`, `C2`.

## Defaults

After the harvest, a choice that stays within the requirements is made, not
asked. Whoever meets it, lead or planner, takes the option they would have
recommended, records it, and continues.

- **Number:** per lane, `<lane letter>-D<n>` (`B-D3`), so planners working
  side by side never collide. A default for the whole run is `run-D<n>`.
- **Record:** in `PLAN.md`, and in the epic's bd notes on a gate-state's
  Decided line (`loop-interfaces.md`). Each says what was chosen, the
  alternative, and why.

Every default can be vetoed at the sign-off.

## Hard stops

Four things are never a default, and an expired question never crosses them:

1. A change to an immutable requirement or an anti-pattern.
2. A round needed beyond the cap (`pipeline-constants.md`, Round Caps).
3. A plan-level failure: the approach is broken, or what the remaining tasks
   assume is false.
4. An irreversible or outward action the run was not granted: a merge, a
   discard, a force-push. Pushing the lane's branch and opening its MR are
   granted by the harvest. Filing an issue also needs the user, but parks
   nothing: the draft is a card on the end page and is asked nowhere else
   (`prose-style.md`, Boy-Scout Rule).

A hard stop parks its lane. Persist the gate-state to the epic's notes,
leave the branch and worktree as they are, and carry on with every lane that
does not depend on it. The call becomes a card on the end page. When no lane
can move, the run ends and the page opens then.

## Sign-off

The lead opens a sign-off page twice: at the end of the harvest, and at the
end of the run. Nothing else reports decisions: no prose end report, no
summary the user has to dig calls out of.

**What goes on it:**

- **Cards:** every call; every default that changes what a user sees, what
  ships, data, or architecture; every parked lane's question; every issue
  draft, showing the exact title and body that would be filed. Each has the
  card shape in `question-format.md`.
- **One-liners:** every other default, each with a veto box.
- **Settled:** calls the user already answered in conversation, listed with
  the answer. They are not asked again.
- **Lanes** (end page): per lane, what was built in at most 6 sentences
  ending with `Issues: closes <n>, drafts <m>`, the MR links, and what
  validation showed or why it did not run. Written for the
  reader in `prose-style.md` (The Reader).

Every card needs a disposition before the page gives up its text. A page with
no cards waits for nothing.

**Making it.** Read `skills/common-patterns/signoff-page.html`, fill in the
JSON block its header comment describes, and Write the whole file to
`signoff-harvest.html` or `signoff-end.html` in the run directory. Change
nothing but the JSON. Put validation screenshots on the cards and lanes they
bear on, by path relative to the run directory. Then open it (`open <path>`
on macOS, `xdg-open` on Linux) and say in one line that it is waiting, with
its path. It is a local file and is never published.

**Applying it.** The user pastes back one block:

```
SIGN-OFF <run slug> <harvest|end>
C1: A (Hide the banner)
C2: other: hide it only on phones
B-D3: veto: keep the old label
Other defaults: accepted
END SIGN-OFF
```

1. Save it as pasted, beside the page.
2. Record each disposition in `PLAN.md`, and in the notes of the epic it
   belongs to as `USER DECISION <id>: <disposition>`. At the harvest an epic
   may not exist yet: whoever creates it carries them over. An answer that changes a requirement
   amends it by that entry.
3. File each approved issue exactly as the card showed it
   (`forge-detection.md`, Issues).
4. A veto in a lane whose MR is not open changes the plan before work
   continues. A veto in a lane whose MR is open goes to `hyperpowers:opt` as
   review feedback on that MR.
5. A parked lane whose call is answered resumes.

A run that resumes work after its end page ends with a fresh one, carrying
only what is new.

## peek and opt

Reviews deliver with no decision round: each elects what goes out, states the
election in its report, and delivers (`skills/peek/SKILL.md`, Step 6;
`skills/opt/SKILL.md`, Step 5). That is this protocol's default rule applied
to a review. Their own questions and reports stay as those skills define
them, and neither opens a sign-off page.
