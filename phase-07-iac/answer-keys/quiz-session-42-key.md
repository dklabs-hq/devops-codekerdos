# Quiz Answer Key — Session 42: Modules and Environments

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CABDCBDACA`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | 0703 Step 1. A doesn't exist; B is optional; D is a mistake inside a module. |
| 2 | **A** | Apply | 0703 Step 3: outputs are read as `module.<name>.<output>`. B, C and D aren't how outputs are referenced. |
| 3 | **B** | Analyse | 0703 Step 4 and the Fix-it: with `count` the address is the position. |
| 4 | **D** | Recall | The 0703 Fix-it. A, B and C describe other things. |
| 5 | **C** | Apply | 0704 Steps 1–2. A depends on memory; B and D don't separate state. |
| 6 | **B** | Analyse | The 0704 Fix-it. A, C and D wouldn't make prod's plan destroy dev's server. |
| 7 | **D** | Recall | 0704 Step 3. |
| 8 | **A** | Apply | 0704 Step 3's table. B and C are what they're bad at; D is false. |
| 9 | **C** | Recall | 0703 Step 2's table. |
| 10 | **A** | Analyse | 0703 Step 2's table. B, C and D are false. |

**If many learners miss the same question:** run `terraform state list` in `stacks/teams-ravi` before and after the `moved` blocks and
compare the addresses (Q3, Q4).
