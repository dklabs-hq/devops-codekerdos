# Quiz Answer Key — Session 1: What DevOps Is, and Why It Matters

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CBCBADCABD`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | DevOps is a way of working: shared ownership, automation, feedback. It isn't a tool (A) or a title (B), and it replaces big-batch waterfall rather than speeding it up (D). |
| 2 | **B** | Recall | Change failure rate and time to restore measure stability. A is the two speed metrics. C mixes one of each. Uptime and server count (D) aren't DORA metrics. |
| 3 | **C** | Apply | Lead time = 45 days waiting for the quarterly release on average + 18 days of hand-offs. Coding (A) takes hours; there were no automated tests (B); restore time (D) is a separate metric. |
| 4 | **B** | Analyse | Same bug rate in both modes (D is false), so the difference is batch size and automated tests: fewer bugs escape and each failure involves 2 changes, not 180. A is not in the model; C is the opposite. |
| 5 | **A** | Recall | The wall of confusion is the Dev-vs-Ops split with work thrown over the wall. B, C and D are literal readings of "wall". |
| 6 | **D** | Apply | The shell looks only in `PATH` folders for a name without `/`; `./` means "this folder". The file is fine (A), Bash exists (B), and `sudo` wouldn't help (C). |
| 7 | **C** | Apply | Culture first: tools without shared ownership, small batches and feedback change little. A and B treat DevOps as a shopping list; D is false. |
| 8 | **A** | Recall | Culture, Automation, Lean, Measurement, Sharing. The others are invented. |
| 9 | **B** | Analyse | 30 / 2 + 18 = 33 days. The 18 days of hand-offs stay in every release, so lead time can't drop below them. A needs automation; C and D contradict the lab results. |
| 10 | **D** | Analyse | Blame makes people hide problems; fixing the system prevents repeats. People are still accountable (A is wrong); B and C are false. |

**If many learners miss the same question:** re-teach that point at the start of Session 2 with a
2-minute example from lab 0101, not by reading the answer.
