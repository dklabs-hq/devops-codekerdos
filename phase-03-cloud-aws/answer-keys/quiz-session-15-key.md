# Quiz Answer Key — Session 15: Backup and Disaster Recovery

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BACDABCDAB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | RTO = time to recover. A is RPO; C and D aren't objectives. |
| 2 | **A** | Apply | 01:30 → 18:00 = 16.5 hours of writes lost. RPO with nightly backups is up to 24 h, but this failure's loss is the gap since the last backup. |
| 3 | **C** | Recall | Warm standby runs a reduced copy. Pilot light (B) keeps only the core (data) running; A restores later; D runs full copies. |
| 4 | **D** | Recall | Selections pick resources (by tag or ARN). The vault stores (A), the rule schedules (B), recovery points are results (C). |
| 5 | **A** | Analyse | Case-sensitive tags (lab 0313 Step 2 note). B, C and D are false. |
| 6 | **B** | Apply | Permissions ≠ trust (the 0313 Fix-it). A, C and D don't affect assuming the role. |
| 7 | **C** | Recall | EC2 recovery points are AMIs (lab 0313 Step 3). |
| 8 | **D** | Analyse | Blast radius: Region failures and compromised admins. A, B and C are false. |
| 9 | **A** | Apply | Move data to services with continuous protection. B and D don't change RPO; C makes it worse. |
| 10 | **B** | Analyse | Untested backups are a hope. A, C and D miss the point. |

**If many learners miss the same question:** at the start of Session 16, compare three learners' `dr-drill.md` numbers and ask what
made the fastest RTO fastest (Q1–Q2, Q10).
