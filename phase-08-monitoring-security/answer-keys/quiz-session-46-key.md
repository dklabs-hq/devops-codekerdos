# Quiz Answer Key — Session 46: Observability and the Platform

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BCADABCDAB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | 0801 Step 3. Budgets work either way (A); speed (C) and Region (D) are unrelated. |
| 2 | **C** | Apply | 0801 Step 5 and Fix-it. `top` shows use (A is false); the control plane is tainted anyway (B); D is unrelated. |
| 3 | **A** | Recall | 0802 Step 3, query 3. Gauges (B) and info metrics (C) are read as they are; labels (D) don't decide it. |
| 4 | **D** | Analyse | 0802 Fix-it. Traefik exposes metrics (A); the operator reloads by itself (B); the NetworkPolicy is in `shop`, not `traefik` (C). |
| 5 | **A** | Recall | 0802 Step 2. B, C and D would publish admin UIs. |
| 6 | **B** | Apply | 0802 Step 1's values table. A hides a broken design; C is dangerous; D isn't how kops works. |
| 7 | **C** | Recall | 0802 Step 1. A is a known default; B puts it in Git; D isn't used. |
| 8 | **D** | Analyse | The 0802 overview. A, B and C misstate the frameworks. |
| 9 | **A** | Apply | 0802 Step 3, query 9. B, C and D misread a percentile. |
| 10 | **B** | Analyse | 0801's cost table: paused ≈ US$0.80 a day. A ignores storage; C and D are false. |

**If many learners miss the same question:** run Q9's query live and change 0.95 to 0.5 and 0.99; then Q2: show
`kubectl describe node` → *Allocated resources* next to `kubectl top node`.
