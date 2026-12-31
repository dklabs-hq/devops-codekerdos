# Quiz Answer Key — Session 30: Workloads — Pods, ReplicaSets, Deployments

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `ADBCADCBDA`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **A** | Recall | 0602 Step 1. B and C: the scheduler places, the kubelet restarts **containers** inside a pod, not deleted pods; D: no Deployment owns it. |
| 2 | **D** | Apply | 0602 Step 3: the RS adopts the matching pod and creates 2. |
| 3 | **B** | Recall | 0602 Step 4: revisions = pod template changes, with `kubernetes.io/change-cause`. |
| 4 | **C** | Analyse | The 0602 Fix-it. A and B would show different errors (timeouts; `unauthorized`); D is unrelated. |
| 5 | **A** | Apply | 0602 Step 2. B reads an existing object; C documents fields; D needs a file and talks to the server. |
| 6 | **D** | Recall | 0602 Step 4's table, `revisionHistoryLimit` in Step 6. |
| 7 | **C** | Analyse | `apply` sets `replicas` from the file (0602 Step 4's table). A would need the file to say 6; B and D are wrong (no HPA here). |
| 8 | **B** | Recall | 0602 Cleanup. |
| 9 | **D** | Apply | 0602 Step 5: set-based selector. A means both at once (impossible); B: labels aren't fields; C only shows a column. |
| 10 | **A** | Recall | 0602 Troubleshooting: the selector is immutable. B, C and D can change. |

**If many learners miss the same question:** repeat 0602 Step 3 live (Q2), showing `ownerReferences` on the adopted pod.
