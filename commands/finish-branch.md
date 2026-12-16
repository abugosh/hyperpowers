---
description: Integrate an approved epic's branch your way - merge locally, open the MR, keep, or discard
---

Use the hyperpowers:finishing-a-development-branch skill exactly as written.

**When to use:** An epic's end-of-epic review has approved and you want to choose what happens to its branch. A normal run doesn't need this: executing-plans opens each lane's MR and closes its epic itself.

**What it does:**
1. Verifies the review's approval and that all epic tasks are closed
2. Verifies tests pass
3. Presents integration options (merge locally, create MR, keep as-is, discard), unless you already said which
4. Executes your choice — merge/MR/keep close the epic; discard records a note and leaves it open
5. Cleans up the worktree after a merge or a discard; MR and keep leave it in place
