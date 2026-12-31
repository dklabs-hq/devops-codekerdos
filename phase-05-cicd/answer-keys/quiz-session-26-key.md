# Quiz Answer Key — Session 26: DevSecOps with GitHub Actions

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `ACBDCABDBC`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **A** | Recall | 0508 Overview. B, C and D describe other things. |
| 2 | **C** | Apply | 0508 Step 3's design table. A publishes unscanned images; B publishes PR images; D publishes from PRs. |
| 3 | **B** | Analyse | The 0508 Fix-it. A and C weaken the gate; D lets a red gate pass. |
| 4 | **D** | Recall | 0508 Step 3. A, B and C are false. |
| 5 | **C** | Apply | 0508 Troubleshooting. A is for GHCR; B is for SonarQube; D is for history scans. |
| 6 | **A** | Recall | 0508 Step 6 and 0504 Step 1. B, C and D are false. |
| 7 | **B** | Analyse | 0508 Troubleshooting; the `Name the image` step. A, C and D are unrelated. |
| 8 | **D** | Apply | 0508 Step 2. A, B and C are the opposite of hardening. |
| 9 | **B** | Recall | 0508 Overview. A is EKS; C and D are other tools. |
| 10 | **C** | Analyse | 0506 Step 3 and 0508. A, B and D are false. |

**If many learners miss the same question:** open one learner's repository → **Security → Code scanning** on the shared screen
(Q1) and click an alert through to the exact line of code.
