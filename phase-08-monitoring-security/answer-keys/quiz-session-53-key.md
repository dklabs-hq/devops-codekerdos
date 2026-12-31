# Quiz Answer Key — Session 53: AI Insight and Mini Project 7

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CBDABDACBC`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | 0815 Step 1. A, B and D are exactly what must never be shared. |
| 2 | **B** | Apply | 0815 Step 2. A and C confuse syntax with behaviour; D is false. |
| 3 | **D** | Recall | 0815 Step 3. A, B and C are false. |
| 4 | **A** | Analyse | The 0815 Fix-it. B, C and D don't read runbooks. |
| 5 | **B** | Recall | 0816 Part B's table. A and C put secrets in Git; D would fail later and unclearly. |
| 6 | **D** | Apply | 0816 Part D. A and B remove every control; C is Kibana's own service account. |
| 7 | **A** | Recall | 0816 Part A. B, C and D don't make anything safe. |
| 8 | **C** | Analyse | 0816 Part C's answer. A shows 502s at best (and has no access logs here); B and D are unrelated. |
| 9 | **B** | Apply | 0816 Part D's answer. A and C don't change the database; D puts a password in the terminal and history and changes the source of truth. |
| 10 | **C** | Analyse | 0816 Part H. A, B and D are false. |

**If many learners miss the same question:** run Q3's route tests with the payments routes in both orders, then show Q2's sample
against the unit test (`got: []`).
