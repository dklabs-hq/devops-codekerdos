# Quiz Answer Key — Session 18: Mini Project 2 and Phase 3 Review

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BACDACBDBD`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Analyse | `curl` works, browser fails with CORS: the origin mismatch of Part E. A, C and D would break `curl` too. |
| 2 | **A** | Recall | Preflight for non-simple requests (JSON content type). B, C and D are false. |
| 3 | **C** | Apply | One model, one action, logs (Part A). A, B and D grant far too much. |
| 4 | **D** | Analyse | Failing safely and alerting is the design (Part D). A, B and C would hide or worsen the failure. |
| 5 | **A** | Recall | Throttling returns 429 above the limits. B, C and D are unrelated. |
| 6 | **C** | Apply | Validation before the expensive call (R2). A ignores the limit; B and D are the wrong codes. |
| 7 | **B** | Analyse | Multi-AZ = automatic failover across AZs (K3). A and C fail with the AZ; D is in the same AZ. |
| 8 | **D** | Recall | Privacy doesn't change query speed. A, B and C are real reasons. |
| 9 | **B** | Apply | NAT gateways cost ~US$40+/month each before data. A, C and D are free. |
| 10 | **D** | Analyse | Ties the choice to the requirement and names the alternative's trade-off. A, B and C aren't reasons. |

**If many learners miss the same question:** review Q1–Q2 with a live preflight replay, and Q7/Q10 with the assignment's reference
section 6, before Phase 4 starts.
