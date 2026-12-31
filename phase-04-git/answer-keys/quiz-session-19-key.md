# Quiz Answer Key — Session 19: Git Core

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BDACCABDAB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | Patch mode stages hunk by hunk (0401 Step 3). Pushing (A), discarding (C, that's `git restore`) and history (D) are other commands. |
| 2 | **D** | Apply | `blame` shows the last commit and author per line (0401 Step 2). A–C don't show line history. |
| 3 | **A** | Analyse | The key is already exposed in history and clones: rotate first. `.gitignore` (B) doesn't touch history; `git rm` (C) leaves it in old commits; D ignores clones, laptops and future access. |
| 4 | **C** | Recall | `.gitignore` only affects untracked files (0401 Step 4). A, B and D don't happen. |
| 5 | **C** | Apply | Shared history is undone with `revert`. A rewrites shared history; B only changes your local last commit; D is absurd. |
| 6 | **A** | Analyse | The 0401 Fix-it: the reflog keeps every `HEAD` position. B is false; C and D are unrelated. |
| 7 | **B** | Recall | Fast-forward = the target didn't move (0402 Step 2). A gives a three-way merge; C a conflict; D forces a merge commit. |
| 8 | **D** | Apply | 0402 Step 4. A commits the markers (the 0402 Fix-it); B and C don't resolve anything. |
| 9 | **A** | Analyse | `--check` reports leftover conflict markers and fails the commit (0402 Fix-it, question 3). B and C run at the wrong time or do the wrong thing; D is false. |
| 10 | **B** | Analyse | 0402 Step 7's golden rule. A is false; C and D describe other things (D is a merge). |

**If many learners miss the same question:** at the start of Session 20, replay lab 0401's Fix-it live (Q6) and run `git reflog` on the
shared screen before anyone touches GitHub.
