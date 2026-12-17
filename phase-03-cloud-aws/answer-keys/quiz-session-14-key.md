# Quiz Answer Key — Session 14: Monitoring With CloudWatch and CloudTrail

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `DABCABDACB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **D** | Recall | Memory is inside the OS: the agent sends it. A, B and C come from the hypervisor for free. |
| 2 | **A** | Analyse | No data = no such metric (the 0311 Fix-it: `CWAgent` vs `OrbitBazaar`). A high threshold gives `OK` (B); SNS isn't involved in evaluation (C); quiet servers still send data (D). |
| 3 | **B** | Recall | A one-off forced state for testing. It doesn't disable (A), delete history (C) or change settings (D). |
| 4 | **C** | Apply | Log → metric filter → alarm → SNS (lab 0311 Step 5). A watches the wrong signal; B and D don't notify. |
| 5 | **A** | Recall | Default retention is "never expire". B is wrong; C and D aren't what retention does. |
| 6 | **B** | Apply | Filters aren't retroactive (Troubleshooting in 0311). |
| 7 | **D** | Recall | Systems vs account activity. A and B are wrong; C is false (CloudWatch covers most services). |
| 8 | **A** | Analyse | Global service events are in `us-east-1` (lab 0312 Step 1). B, C and D are false. |
| 9 | **C** | Apply | Role + session name. Root (A) and an IAM user (B) look different; success/failure is in `errorCode` (D). |
| 10 | **B** | Analyse | Retention, all Regions, your bucket, integrity. Event history shows who (A) and is free (D); C is nonsense. |

**If many learners miss the same question:** re-teach at the start of Session 15 with `aws cloudwatch list-metrics` next to the broken
alarm (Q2) and one `lookup-events --region us-east-1` (Q8).
