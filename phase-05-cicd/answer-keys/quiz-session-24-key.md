# Quiz Answer Key — Session 24: DevSecOps with Jenkins

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CADBDACBDA`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | 0504 Overview. A is secret scanning; B is SAST; D is misconfiguration scanning. |
| 2 | **A** | Apply | 0504 Step 5. B and C weaken the gate; D confuses SAST with SCA. |
| 3 | **D** | Analyse | The 0504 Fix-it: rotate, remove, record. A is false; B silences the gate; C rewrites public history but the key was already exposed and still must be rotated. |
| 4 | **B** | Recall | 0504 Step 4's 🔍 table. A, C and D are false. |
| 5 | **D** | Apply | 0505 Overview and Step 3. A disables the gate; B scans only secrets; C makes the gate stricter, not more actionable. |
| 6 | **A** | Recall | The 0505 Fix-it. B is DS-0026 (LOW); C and D are image-scan findings. |
| 7 | **C** | Analyse | 0504 Step 1's 🔍 box. A, B and D are unrelated. |
| 8 | **B** | Apply | 0505 Step 4. A, C and D describe other tools. |
| 9 | **D** | Recall | 0505 Step 3 and 0508. A, B and C are the opposite of hardening. |
| 10 | **A** | Analyse | 0505 Fix-it, answer 3. B, C and D are minor or false. |

**If many learners miss the same question:** at the start of Session 25, run `git log -p --all -S obk_live_` in the shared
repository (Q3) to show that a "deleted" secret is one command away from anyone who clones it.
