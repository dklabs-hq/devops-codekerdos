# Quiz Answer Key — Session 13: RDS

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BACADBCDAB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | Subnets across two or more AZs (lab 0309 Step 1). A is `ob-db-sg`; C and D are unrelated. |
| 2 | **A** | Recall | Secrets Manager holds a generated password, optionally rotated. B, C and D are false. |
| 3 | **C** | Apply | The 0309 Fix-it. A and B give other errors; D breaks least privilege. |
| 4 | **A** | Recall | Multi-AZ = high availability for infrastructure failures. A `DELETE` (B) and a bad release (C) are replicated too; it costs ~2× (D). |
| 5 | **D** | Apply | PITR to a new instance (lab 0310). A and B don't bring data back; C loses everything. |
| 6 | **B** | Analyse | The 0310 Fix-it. The password is the same as at the restore point (A); C and D are false or irrelevant to a timeout. |
| 7 | **C** | Recall | RPO = data loss window. A is RTO; B and D aren't objectives. |
| 8 | **D** | Apply | DNS names survive failovers; restores change the name. A, B and C are false. |
| 9 | **A** | Analyse | Network (no route), RDS setting (not public), firewall (SG chain). B, C and D don't affect reachability. |
| 10 | **B** | Apply | Deletion protection blocks deletes. A, C and D are unrelated. |

**If many learners miss the same question:** re-teach at the start of Session 14 with the RPO/RTO timeline from lab 0310's diagram
(Q4–Q7), drawn on the board.
