# Quiz Answer Key — Session 36: Storage and Scheduling

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `DBACBDCABD`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **D** | Recall | 0608 Step 2. A, B and C are false. |
| 2 | **B** | Apply | 0608 Step 2. A lives as long as the pod; C and D don't store files. |
| 3 | **A** | Analyse | 0608 Step 5. |
| 4 | **C** | Recall | 0608 Step 3 and the Fix-it. A makes PostgreSQL 18 refuse to start. |
| 5 | **B** | Apply | 0609 Step 3's table. A lets other pods in; C doesn't send the pods there; D is unrelated. |
| 6 | **D** | Recall | 0609 Step 2's table. A is too strict a reading. |
| 7 | **C** | Analyse | The 0609 Fix-it. A, B and D are false. |
| 8 | **A** | Recall | 0609 Step 4's table. |
| 9 | **B** | Apply | 0608 Step 6. A loses the data; C can't be edited in place; D isn't how Kubernetes resizes. |
| 10 | **D** | Recall | 0608 Step 2's table and Cleanup. |

**If many learners miss the same question:** show `kubectl get pvc -n ob-0608 -w` while creating the `notes` pod (Q1).
