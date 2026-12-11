# Quiz Answer Key — Session 10: Production-Grade Images — the Notifier Worker

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `ADBDABDACC`

| Q | Answer | Level | Why it is right — and why the others are wrong |
|---|---|---|---|
| 1 | **A** | Recall | Empty means the default, root. |
| 2 | **D** | Apply | Files owned by root are read-only for the `node` user. |
| 3 | **B** | Analyse | Test the work, not the process. |
| 4 | **D** | Recall | `ci` is strict to the lock; `--omit=dev` keeps production only. |
| 5 | **A** | Recall | DL3007: using `latest` is error-prone. |
| 6 | **B** | Apply | Build args flow into labels at build time. |
| 7 | **D** | Analyse | The signal never reaches node if a shell is PID 1. |
| 8 | **A** | Recall | Exit codes are how pipelines gate steps. |
| 9 | **C** | Apply | Only the digest fixes the exact content. |
| 10 | **C** | Analyse | Pinning freezes security fixes too; updates must be deliberate and regular. |

**If many learners miss the same question:** re-teach that point at the start of the next session with a 2-minute live demo, not by reading the answer.
