# Quiz Answer Key — Session 34: Ingress with Traefik, and Gateway API

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BDACDBCADB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | 0606 Overview's note (Kubernetes blog, Nov 2025 and Jan 2026). A, C and D are false. |
| 2 | **D** | Apply | 0606 Step 3. A fails (no DNS); B bypasses the ingress; C asks the load balancer for DNS, which it doesn't serve. |
| 3 | **A** | Recall | 0606 Step 5's table. |
| 4 | **C** | Analyse | The 0606 Fix-it. A gives `ResolvedRefs` problems or 503s, not `NoMatchingParent`; B and D are unrelated. |
| 5 | **D** | Apply | 0606 Step 4. A is roughly 10 % but coarse and wasteful (lab 0605); B and C don't exist / don't split. |
| 6 | **B** | Recall | 0606 Step 2's table. |
| 7 | **C** | Analyse | 0606 Fix-it answer 2. A is false (schema validation happens); B and D are false. |
| 8 | **A** | Recall | 0606 Overview table. |
| 9 | **D** | Apply | 0606 Step 2: pinned version, values file, idempotent. A has no version or values; B is not how Traefik is installed; C is incomplete. |
| 10 | **B** | Recall | 0606 Step 6: more matches = more specific. |

**If many learners miss the same question:** show the `deals` route's status before and after the fix (Q4, Q7).
