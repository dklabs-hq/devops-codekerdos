# Quiz Answer Key — Session 40: Mini Project 5B and the Phase 6 Assignment

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `DCABDACBDC`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **D** | Recall | 0613 Part B (`db.yaml`) and lab 0608. |
| 2 | **C** | Apply | 0613 Part A and Part B. A: base64 isn't encryption and it's in Git; B breaks the existing data; D leaks it in every image. |
| 3 | **A** | Analyse | 0613 Part B (`api.yaml`). |
| 4 | **B** | Recall | 0613 Part B (`networkpolicies.yaml`). |
| 5 | **D** | Apply | 0613 Part E's 💡 box. |
| 6 | **A** | Recall | 0613 Part F, Investigate. B shows no NetworkPolicy change; C and D don't compare revisions. |
| 7 | **C** | Analyse | 0613 Part F, answer 3. A, B and D are false. |
| 8 | **B** | Recall | Assignment K3. |
| 9 | **D** | Apply | Assignment K6 (and the chart's web template). A, B and C break `restricted` or the requirement. |
| 10 | **C** | Recall | 0613 Part H. B still costs (EBS, NLB, and kops restarts them); D leaves the cluster running. |

**If many learners miss the same question:** redo Part F's `diff` together on the projector (Q6, Q7).
