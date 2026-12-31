# Quiz Answer Key — Session 43: Terraform in Production

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `DBCADACBDB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **D** | Recall | 0705 Step 2. A, B and C are false. |
| 2 | **B** | Apply | 0705 Step 3 and the "Accepting a risk" section. A hides everything; C breaks the shop; D adds noise without a decision. |
| 3 | **C** | Analyse | The 0705 Fix-it: fmt and validate pass; the tests fail. D only runs after an apply. |
| 4 | **A** | Recall | 0705 Step 4's rules table. B: checks only warn; C: preconditions run before; D: validation sees only the value. |
| 5 | **D** | Apply | 0705 Step 4: a check block is a warning. A, B and C don't happen. |
| 6 | **A** | Recall | 0706 Step 1. B is what OIDC replaces; C and D are false. |
| 7 | **C** | Analyse | The 0706 Fix-it. A, B and D are false. |
| 8 | **B** | Apply | 0706 Step 2. A and D stop parallel runs, not unreviewed ones; C is style. |
| 9 | **D** | Recall | 0706 Step 3's workflow table; Step 5 uses it for drift. |
| 10 | **B** | Analyse | 0706 Step 1's table. A, C and D are false. |

**If many learners miss the same question:** open a failed run's log together and find the `sub` claim in the error (Q7); then show the
trust policy side by side.
