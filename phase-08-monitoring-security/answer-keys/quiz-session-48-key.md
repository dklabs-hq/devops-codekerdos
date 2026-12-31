# Quiz Answer Key — Session 48: Alerting and Incidents

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CDBAADCBBC`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | 0805 Step 1 and Step 3's table. A would put a secret in Git; B and D aren't used. |
| 2 | **D** | Apply | 0805 Step 2's table and 0804's note on burn. A and B ignore the 1-hour window; C is unrelated. |
| 3 | **B** | Recall | 0805 Step 2's test table. A is `promtool check`; C is `amtool alert add`; D is false. |
| 4 | **A** | Analyse | The 0805 Fix-it. B, C and D would break both channels or none. |
| 5 | **A** | Recall | 0805 Step 3's table. B, C and D describe other settings or nothing. |
| 6 | **D** | Apply | 0806 Step 2 and the runbook. A comes last; B changes nothing; C destroys data. |
| 7 | **C** | Recall | 0806 Step 5. A and D miss the point; names may appear (B) without blame. |
| 8 | **B** | Analyse | The 0806 Fix-it. A and C don't explain anything (A keeps the variable: it's in the Deployment's spec); D doesn't record kubectl changes. |
| 9 | **B** | Apply | 0805 Step 5. A and D change the rule for everyone; C hides every other alert too. |
| 10 | **C** | Analyse | 0806 Step 4's answer. A, B and D contradict the observations. |

**If many learners miss the same question:** run `amtool config routes test` with `team=Shop` and `team=shop` side by side (Q4),
then redo Q2's arithmetic: `python3 -c 'print(2/60)'`.
