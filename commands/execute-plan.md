---
description: Build one or more planned epics - executor per task, reviews, validation, then an open MR per lane
---

Use the hyperpowers:executing-plans skill exactly as written.

**Arguments:** one epic id or several. Each epic is a lane of the same run (`skills/common-patterns/run-contract.md`).

**What it does:** The lead dispatches a background executor per task in the lane's own worktree, reviews each task in two stages, runs the lane's validation task and the end-of-epic reviewer, opens the MR, and closes the epic. It asks nothing on the way: choices become recorded defaults, a hard stop parks one lane while the others continue, and the run ends with a sign-off page (`skills/common-patterns/decision-protocol.md`).

**Resumption:** the skill resumes from the run directory named in the epic's bd notes, and from bd itself.
