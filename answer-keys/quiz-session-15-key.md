# Quiz Answer Key — Session 15: A Production Docker Host on EC2

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `ABDACCADBD`

| Q | Answer | Level | Why it is right — and why the others are wrong |
|---|---|---|---|
| 1 | **A** | Recall | Roles give temporary, rotating credentials. |
| 2 | **B** | Analyse | The bridge network adds a hop. |
| 3 | **D** | Recall | The SSM agent connects outbound. |
| 4 | **A** | Apply | Encrypted store, fetched with the instance role, used via `*_FILE`. |
| 5 | **C** | Recall | `max-size`/`max-file` cap JSON log files. |
| 6 | **C** | Analyse | The host enforces signature verification. |
| 7 | **A** | Apply | Previous bundles and digests stay available. |
| 8 | **D** | Recall | Hosts are built from code. |
| 9 | **B** | Analyse | Enabled Docker + restart policies make recovery automatic. |
| 10 | **D** | Apply | Run Command is logged and IAM-controlled. |

**If many learners miss the same question:** re-teach that point at the start of the next session with a 2-minute live demo, not by reading the answer.
