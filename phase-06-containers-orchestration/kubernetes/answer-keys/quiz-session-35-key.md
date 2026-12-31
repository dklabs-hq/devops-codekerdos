# Quiz Answer Key — Session 35: Helm Basics

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `ACDBACBDAC`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **A** | Recall | 0607 Overview. |
| 2 | **C** | Apply | 0607 Step 3. A contacts the server; B and D need an installed release. |
| 3 | **D** | Analyse | The 0607 Fix-it. A, B and C are false (no HPA on `shop-ravi`). |
| 4 | **B** | Recall | 0607 Step 1. |
| 5 | **A** | Apply | 0607 Step 5 (formerly `--atomic`). B replaces objects; C reuses old values; D skips hooks. |
| 6 | **C** | Recall | 0607 Step 2's table and Step 6. |
| 7 | **B** | Analyse | 0607 Step 2's table and Step 4. |
| 8 | **D** | Recall | 0607 Step 2's table. |
| 9 | **A** | Apply | 0607 Step 4. B and C drift; D is undone by the next upgrade. |
| 10 | **C** | Recall | 0607 Step 5: rollback is a new revision. |

**If many learners miss the same question:** run `helm template` with and without the Fix-it's values and grep `replicas` (Q3).
