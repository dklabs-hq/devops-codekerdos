# Quiz Answer Key — Session 37: Authorization and Security

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CABDCADBCA`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | 0610 Step 2's table. |
| 2 | **A** | Apply | 0610 Step 3 (impersonation). B shows bindings but not effective rights; C is a credential leak; D doesn't exist. |
| 3 | **B** | Analyse | The 0610 Fix-it. A, C and D are false. |
| 4 | **D** | Recall | 0610 Overview: RBAC only adds permissions. |
| 5 | **C** | Apply | 0610 Step 4. A, B and D are long-lived or over-privileged. |
| 6 | **A** | Recall | 0610 Step 5. |
| 7 | **D** | Analyse | 0610 Step 5's first attempt. A gives `ImagePullBackOff` on created pods; B and C give other events. |
| 8 | **B** | Recall | 0610 Step 6's table. |
| 9 | **C** | Apply | 0610 Cleanup's warning. A, B (drastic) and D don't stop a copy of the certificate. |
| 10 | **A** | Recall | 0610 Step 6's table. |

**If many learners miss the same question:** run `kubectl api-resources --api-group=apps` and the two `can-i` lines from the Fix-it
(Q3).
