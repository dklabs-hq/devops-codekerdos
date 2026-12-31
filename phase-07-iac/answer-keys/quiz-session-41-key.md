# Quiz Answer Key — Session 41: Terraform Fundamentals

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BDACBCADBC`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | 0701 Step 1. It holds no credentials (A) or locks (C), and it isn't state (D). |
| 2 | **D** | Apply | 0701 Step 3's plan-symbols table. S3 can't rename a bucket (A); Terraform doesn't ignore it (B) or keep both (C). |
| 3 | **A** | Analyse | The 0701 Fix-it: `moved` moves the state entry. B loses data and history; C is dangerous and unnecessary; D avoids the problem instead of solving it. |
| 4 | **C** | Recall | 0701 Step 0's `tf-env.sh` table: any `TF_VAR_<name>` fills variable `<name>`. |
| 5 | **B** | Apply | 0702 Step 3: the lock stops the second writer before it changes anything. A, C and D don't happen. |
| 6 | **C** | Recall | 0702 Step 5. A tries to create a bucket that exists; B is downtime and data loss; D only makes Terraform forget. |
| 7 | **A** | Analyse | 0702 Step 6: refresh-only updates state only. A normal `apply` would have removed the tag (B); code never changes by itself (C). |
| 8 | **D** | Apply | The 0702 Fix-it. A destroys the record of everything; locks don't expire (B); C removes the protection for everyone. |
| 9 | **B** | Recall | 0702 Step 1's table. A, C and D are false. |
| 10 | **C** | Analyse | 0701 Step 0 and the AWS rules: no long-lived keys. A, B and D are false. |

**If many learners miss the same question:** show a plan with `-/+` live (change the bucket's name, plan, revert) and read the
`# forces replacement` line together (Q2, Q3).
