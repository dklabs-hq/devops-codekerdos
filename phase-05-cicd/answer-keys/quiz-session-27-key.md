# Quiz Answer Key — Session 27: AI Insight — Generating Pipelines Safely

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BDCABCDADC`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | 0509 Step 1. A and C leak secrets; D produces insecure answers. |
| 2 | **D** | Apply | 0509 Step 2 (and lab 0406). A, B and C are false. |
| 3 | **C** | Analyse | 0509 Step 2's "only a human sees" table. A, B and D are false. |
| 4 | **A** | Recall | 0509 Step 3. B, C and D can't validate declarative syntax against your plugins. |
| 5 | **B** | Apply | 0509 Step 3's 🔍 box. A still interpolates; C prints it; D: masking doesn't protect the command line or the process list. |
| 6 | **C** | Analyse | 0509 Step 2 and 0510 Part B. A, B and D are false. |
| 7 | **D** | Recall | 0509 Step 2/3: missing stages aren't syntax errors. A, B and C are checker findings. |
| 8 | **A** | Apply | The 0509 Fix-it. B, C and D grant root to builds. |
| 9 | **D** | Recall | 0509 checker rules and 0504 Step 1. A, B and C are false. |
| 10 | **C** | Analyse | 0504 Step 5 and 0509 Step 5. A, B and D weaken the gate. |

**If many learners miss the same question:** run `./pipeline-check.py samples/ai-deploy.yml` on the shared screen, then go through
Step 2's "only a human sees" table line by line (Q3, Q7).
