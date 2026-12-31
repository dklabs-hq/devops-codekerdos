# Quiz Answer Key — Session 51: Security Scanning and AWS Security Services

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `DACBCDBACB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **D** | Recall | 0811 Steps 2 and 6. A, B and C are other artefacts. |
| 2 | **A** | Apply | 0811 Step 1's checkpoint. B and C hide findings; D makes things worse. |
| 3 | **C** | Recall | 0811 Step 5. A has no reason or date; B and D are nonsense. |
| 4 | **B** | Analyse | The 0811 Fix-it. Trivy scans requirements files (A); SARIF is a separate step (C); PyYAML 5.3 has two CRITICAL CVEs (D). |
| 5 | **C** | Recall | 0811 Step 4. A, B and D are false. |
| 6 | **D** | Apply | 0811 Step 3. A and B create real leaks; C is false. |
| 7 | **B** | Recall | The 0812 overview. No agents (A); C and D aren't GuardDuty sources. |
| 8 | **A** | Analyse | 0812 Step 3's answer. B, C and D are false. |
| 9 | **C** | Apply | 0812 Step 1 and Fix-it. A and D compare a number with strings; B sends everything. |
| 10 | **B** | Analyse | The 0812 cost guard and Step 4. A, C and D are false. |

**If many learners miss the same question:** run Q9's two patterns through `aws events test-event-pattern` live, then show a
workflow run with a failed step inside a green job (Q4).
