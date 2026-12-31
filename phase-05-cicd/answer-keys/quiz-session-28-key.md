# Quiz Answer Key — Session 28: Mini Project 4 · Phase 5 Wrap-up

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CADBACBDCA`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | 0510 Part D's table. A is backwards; B and D are false. |
| 2 | **A** | Apply | 0510 Part D ("Which image?" step). B is mutable; C skips the gates; D deploys nothing new. |
| 3 | **D** | Analyse | The 0510 Fix-it. A, B and C don't produce a missing-variable `KeyError`. |
| 4 | **B** | Recall | 0510 Part B. A is trust-on-first-use; C comes from the same untrusted network (used only to compare); D is false. |
| 5 | **A** | Apply | 0510 Stretch. B is slow; C bypasses the pipeline; D breaks everything. |
| 6 | **C** | Analyse | 0510 Part C. A, B and D are false. |
| 7 | **B** | Recall | 0510 Part D's table. A, C and D are false. |
| 8 | **D** | Apply | 0510 `deploy.sh`. A and B pass even when an old container answers or the new one crashes later; C is unrelated. |
| 9 | **C** | Recall | 0510 Part A's 🔍 table. A, B and D are false. |
| 10 | **A** | Analyse | 0502 Step 6 and 0510. B describes 0502's Poll SCM deploys; C and D are false. |

**If many learners miss the same question:** redeploy an old tag with `workflow_dispatch` on the shared screen (Q5) and watch
`/health` change version within a minute.
