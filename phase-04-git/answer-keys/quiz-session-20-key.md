# Quiz Answer Key — Session 20: GitHub Collaboration

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CADBACDBCA`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | `fetch` only updates remote-tracking branches (0403 Step 6). A is `pull`; B is `push`; D is `fetch --prune`'s side effect on remote-tracking refs, not branches. |
| 2 | **A** | Apply | The 0403 Fix-it. B deletes Ravi's commit from GitHub; C throws away your commit; D is drastic and loses work. |
| 3 | **D** | Recall | Browser sign-in and `gh` as the credential helper (0403 Step 3). A, B and C expose secrets (URLs end up in config and logs; passwords don't work for Git over HTTPS). |
| 4 | **B** | Analyse | 0403 Step 5 and the stretch step: anyone can set any author name. A is false; C jumps to a conclusion; D is unrelated. |
| 5 | **A** | Apply | Linking keywords (0404 Step 5). B and C don't link; D is false. |
| 6 | **C** | Recall | `non_fast_forward` blocks force pushes (0404 Step 3). A blocks deletion; B requires PRs; D requires checks. |
| 7 | **D** | Analyse | GitHub refuses self-approval, which is why the solo labs use 0 approvals and Mini Project 3 uses 1. A, B and C are possible but not implied. |
| 8 | **B** | Apply | The 0404 Fix-it. A bypasses review; C is blocked too and wrong; D can't be pushed to `main` either (same rule) and adds noise. |
| 9 | **C** | Recall | One commit per PR (0404 Step 1). A is a merge commit; B and D are wrong. |
| 10 | **A** | Analyse | 0404 Step 6. B hides the review; C is a bypass; D loses the discussion and history. |

**If many learners miss the same question:** at the start of Session 21, push directly to a protected `main` on the shared screen (Q8),
read the GH013 message together and fix it with a branch and a PR.
