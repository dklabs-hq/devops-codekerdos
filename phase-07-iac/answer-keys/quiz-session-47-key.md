# Quiz Answer Key — Session 47: AI Insight and Mini Project 6

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BDCABCDABD`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | 0713 Step 1 and the AI rules. A, C and D leak state, credentials and secrets. |
| 2 | **D** | Apply | 0713 Step 2 and the AWS rules. A, B and C keep long-lived keys in code. |
| 3 | **C** | Analyse | 0713 Step 2: the draft validates and is still insecure. D is too strict: proven code is fine. |
| 4 | **A** | Recall | The 0713 Fix-it. B and D trust whatever the server presents; C throws away every pinned key. |
| 5 | **B** | Apply | 0713 Step 3's table and timings. A hides failures; C only adds output; D doesn't remove the repeated work. |
| 6 | **C** | Recall | 0714 Part C's table and Part E. A, B and D are false. |
| 7 | **D** | Analyse | The 0714 Fix-it. A, B and C are false. |
| 8 | **A** | Apply | 0714 Part D. B and D bypass Git; C causes downtime. |
| 9 | **B** | Recall | 0714 Overview and Key Takeaways. |
| 10 | **D** | Analyse | 0714 Part H's note and cost line. A, B and C are false. |

**If many learners miss the same question:** open `envs/mp6/main.tf` on the projector and read the two statements of
`read_site` side by side (Q7).
