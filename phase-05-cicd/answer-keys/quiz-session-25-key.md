# Quiz Answer Key — Session 25: GitHub Actions

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `DBCADBACDB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **D** | Recall | 0506 Fix-it. B is exactly Asha's mistake; A and C are ignored by GitHub. |
| 2 | **B** | Apply | 0506 Step 2. A duplicates code; C isn't valid; D is overkill. |
| 3 | **C** | Analyse | 0506 Step 3's 🔍 table. A is what happens **with** `if: always()`; B and D are false. |
| 4 | **A** | Recall | 0506 Step 2. B, C and D are false (artifacts move files; jobs get fresh runners). |
| 5 | **D** | Apply | 0507 Step 5. A and B grant every job more power; C adds a long-lived secret for no reason. |
| 6 | **B** | Analyse | The 0507 Fix-it. A, C and D are false. |
| 7 | **A** | Recall | 0507 Steps 3–4. B, C and D don't produce a review gate. |
| 8 | **C** | Apply | 0507 Steps 3–4 (releases + `v*` tag policy). A, B and D don't restrict production to tags. |
| 9 | **D** | Recall | 0507 Overview. A, B and C are false. |
| 10 | **B** | Analyse | 0507 In Production and 0509 Step 2. A, C and D are false or irrelevant. |

**If many learners miss the same question:** in the shared repository, temporarily require a check from a job with plain `needs:`
(Q3), open a failing PR and watch it become mergeable; then add `if: always()` and watch it block.
