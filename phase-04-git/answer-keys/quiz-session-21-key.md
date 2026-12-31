# Quiz Answer Key — Session 21: Branching Strategies and AI Insight

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `DBACBDACBD`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **D** | Recall | 0405 Step 1. A is `develop`; B describes nothing in GitFlow; C is too narrow (releases land there too). |
| 2 | **B** | Apply | Hotfixes start at the production tag (0405 Step 4). A and C contain unreleased work; D is random. |
| 3 | **A** | Analyse | The 0405 Fix-it. B doesn't affect ancestry; C would show different symptoms; D doesn't happen. |
| 4 | **C** | Recall | 0405 Step 2. A, B and D are false. |
| 5 | **B** | Apply | Team 1 in 0405 Step 6. A adds ceremony; C creates huge merges; D is unsafe. |
| 6 | **D** | Recall | Feature flags (0405 Step 5). A, B and C are the opposite of trunk-based. |
| 7 | **A** | Analyse | 0406 Step 3. B is false; C and D miss the real problems. |
| 8 | **C** | Apply | 0406 Step 4: the key leaves the code, and a real key already pushed must be rotated. A leaks it; B leaves it in the repository; D defeats the guard. |
| 9 | **B** | Analyse | 0406 Step 5. A, C and D are false. |
| 10 | **D** | Analyse | 0406 Step 4's method: one AI point was a hallucination, and the product question came from a human. A, B and C skip verification. |

**If many learners miss the same question:** at the start of Session 22, show Q3's command on lab 0405's `ob-payments` repository before and
after the back-merge, then form the Mini Project 3 groups.
