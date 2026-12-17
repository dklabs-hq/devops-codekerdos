# Quiz Answer Key — Session 9: Cloud Basics, a Secure Account and IAM

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CBDACBADCA`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | Users, permissions and firewall rules are "security **in** the cloud": yours. A, B and D are AWS's "security **of** the cloud". |
| 2 | **B** | Recall | `aws login` gives short-lived, auto-rotating credentials from the console sign-in. A, C and D create or share long-lived keys. |
| 3 | **D** | Apply | Cost budgets include credits by default, so net cost stays $0 on the Free plan. Budgets work on both plans (A), email directly (B) and update several times a day (C). |
| 4 | **A** | Analyse | The CLI reads `AWS_PROFILE` and looks for that profile name; lab 0301's Fix-it. B, C and D give other errors (`InvalidClientTokenId`, connection errors, sign-in failures). |
| 5 | **C** | Recall | Explicit Deny beats any Allow. Order doesn't matter (A); allows don't win over denies (B); there's no human step (D). |
| 6 | **B** | Apply | `ListBucket` acts on the bucket ARN; the prefix condition keeps it to `images/`. A breaks least privilege; C and D don't change the resource match. |
| 7 | **A** | Recall | Trust policy = who may assume the role. B is the permissions policy; C and D aren't part of it. |
| 8 | **D** | Analyse | Instance profile + role = temporary, rotated credentials, nothing stored. A and B store secrets; C exposes data to everyone. |
| 9 | **C** | Apply | The policy simulator evaluates the real policies. A is unsafe and slow, B is guessing, D only shows **your** identity. |
| 10 | **A** | Analyse | Only an explicit Deny overrides a later Allow (lab 0302 Step 5). `AmazonS3FullAccess` does include deletes (B); C and D don't block anything. |

**If many learners miss the same question:** re-teach at the start of Session 10 with a 2-minute live demo (simulator: draft vs
fixed policy for Q6; Q10 with and without the Deny).
