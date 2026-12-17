# Quiz Answer Key — Session 16: Cost Optimization

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `ACBDABCDAB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **A** | Recall | EBS bills per GB-month, attached or not. Terminated instances (B), roles (C) and SGs (D) are free. |
| 2 | **C** | Apply | 118 idle hours of 168 ≈ 70 % saved. A commits to paying for idle hours; B and D don't help. |
| 3 | **B** | Recall | Interruptible work → Spot. A costs more; C and D are for other needs. |
| 4 | **D** | Analyse | Right-size, then commit. A locks in waste; B and C don't address the oversizing. |
| 5 | **A** | Recall | Cost allocation tags appear in Cost Explorer and reports. B, C and D are false. |
| 6 | **B** | Apply | The gateway endpoint removes NAT data charges for S3 (lab 0307 stretch). A costs more; C is a security hole; D isn't a fix. |
| 7 | **C** | Analyse | Orphan interfaces are the classic blocker (the 0314 Fix-it). A, B and D don't live in VPCs. |
| 8 | **D** | Recall | Safe automation reports; humans approve deletions. A, B and C are false. |
| 9 | **A** | Apply | Retention stops "forever" storage. B and C are destructive; D doesn't apply to logs. |
| 10 | **B** | Analyse | Thresholds vs learned patterns. A is wrong; C is false (it alerts); D is false. |

**If many learners miss the same question:** at the start of Session 17, run `waste-finder.sh` live on the trainer's account and talk
through each section (Q1, Q7, Q8).
