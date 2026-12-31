# Quiz Answer Key — Session 46: Secrets and Role Tests

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `DBACBDCADB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **D** | Recall | 0711 Steps 1–2. A stores `result` in the state; B hides output only; C encrypts the bucket, but anyone who can read the state still reads the password. |
| 2 | **B** | Apply | 0711 Step 1's table: configuration, not a secret. A costs money and adds access checks for no reason; C would need a new image per change; D is for secrets. |
| 3 | **A** | Analyse | The 0711 Fix-it. B, C and D are false: the role's parameter reads still worked, and IAM changes need no restart. |
| 4 | **C** | Recall | 0711 Step 4's table. |
| 5 | **B** | Analyse | 0711 Step 4: `-var` isn't remembered, and a changed `*_wo_version` sends a new value. Hence the committed `terraform.tfvars`. D: a new random password is generated, not the old one. |
| 6 | **D** | Apply | 0711 Step 3's table: lookups run on the control node. A describes the run-time pattern (`orbit-config-check`, the SDK). |
| 7 | **C** | Recall | 0712's overview table. A is `syntax`; D is `destroy`; B isn't a stage. |
| 8 | **A** | Apply | 0712 Step 3: a test that never failed may test nothing. B, C and D are false. |
| 9 | **D** | Analyse | The 0712 Fix-it. A and B hide the problem; C changes only the output. |
| 10 | **B** | Recall | 0712 Step 1's table and Troubleshooting (the `iproute2` row). A, C and D are false. |

**If many learners miss the same question:** for Q3, show `terraform output secret_arn` next to the policy on the projector; for Q5,
run `terraform plan` without the `-var` and read the `1 -> 2`… `2 -> 1` line together.
