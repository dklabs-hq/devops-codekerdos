# Quiz Answer Key — Session 45: Golden Images

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CADBDACBAD`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | 0709's overview. A and B are about reference servers and backups; D is the **base** image a golden image starts from. |
| 2 | **A** | Apply | 0709 Step 1 (`nginx_status_token: ""`): a secret in an image is in every copy, readable by anyone who can launch it. B, C and D are exactly what images are for. |
| 3 | **D** | Analyse | 0709 Step 1's table. A, B and C are false: the filter would work without it, which is the danger. |
| 4 | **B** | Recall | 0709 Step 1, provisioner 3. It doesn't touch snapshots (A), uninstall cloud-init (C) or encrypt anything (D: `encrypted = true` does that). |
| 5 | **D** | Analyse | The 0709 Fix-it. A deletes the previous image (no rollback, broken launches); B is the same by hand; C dodges the problem. |
| 6 | **A** | Apply | 0710 Steps 2–3: deploy what was released. B deploys untested builds; C is a hardcoded, unreviewed ID; D skips your image. |
| 7 | **C** | Analyse | 0710 Step 5: lab 0703 added `ignore_changes = [ami]`; `replace_triggered_by` fixes it. A, B and D are false. |
| 8 | **B** | Recall | 0710 Step 5's table. It works on any resource (A); C and D are not what it does. |
| 9 | **A** | Apply | The 0710 Fix-it. B and C throw away least privilege and OIDC; D can't fix a permission. |
| 10 | **D** | Analyse | 0710's cleanup: snapshots bill per GB-month and the schedule would build an image every month. A, B and C cost nothing. |

**If many learners miss the same question:** for Q7, show `terraform plan` on the projector before and after the module change: one
line in `lifecycle` decides whether a release reaches the servers.
