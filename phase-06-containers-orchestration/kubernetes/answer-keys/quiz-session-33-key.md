# Quiz Answer Key — Session 33: Deployment Strategies

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CADBACBDCB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | 0605 Step 1. A is Recreate; B would need `maxUnavailable: 2`; D is false. |
| 2 | **A** | Apply | 0605 Step 2. B recreates the same mix; C restarts the stuck rollout; D only pauses it. |
| 3 | **D** | Analyse | 0605 Step 2's warning: undo changes the cluster, not the file. |
| 4 | **B** | Recall | 0605 Step 4. A is blue/green's cost; C and D are false. |
| 5 | **A** | Apply | 0605 Step 5. B removes blue's pods but the Service still points at blue (outage); C and D don't switch traffic sanely. |
| 6 | **C** | Recall | 0605 Step 2 and the Overview table. |
| 7 | **B** | Analyse | 1 of 4 ready pods (0605 Step 6). D is false: they share the Service. |
| 8 | **D** | Recall | 0605 Step 6's note. |
| 9 | **C** | Apply | The 0605 Fix-it. A wouldn't fit 256 GiB either; B and D don't schedule the pod. |
| 10 | **B** | Recall | 0605 Step 7. |

**If many learners miss the same question:** rerun Step 2 on the shared screen, showing that the file still says 3.0.0 after the undo
(Q3).
