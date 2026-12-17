# Quiz Answer Key — Session 8: Mini Project 5A

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BCADACBADC`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Analyse | Maintained official images get rebuilt with fixes; you add a few files. Ubuntu can run Apache (A); volumes are still needed (C). |
| 2 | **C** | Apply | Compose interpolates `$VAR` itself; `$$` escapes to a literal `$` for the container's shell. |
| 3 | **A** | Recall | Only `backend` members can resolve and reach `db`; `internal` removes the outside route. MySQL could use two networks (B); nothing should publish 3306 (D). |
| 4 | **D** | Apply | Readable by the app user, unreachable for others. 777 (A), environment variables (B) and root (C) all weaken security. |
| 5 | **A** | Recall | `run --rm` starts a one-off container for that service, with its volumes, networks and secrets. |
| 6 | **C** | Analyse | One transaction gives a consistent InnoDB snapshot without long locks. It doesn't compress (A) or encrypt (D). |
| 7 | **B** | Apply | Only a successful restore into a fresh database proves the backup. |
| 8 | **A** | Analyse | Init-time variables apply to an empty data directory only, just like Postgres init scripts in lab 0014. |
| 9 | **D** | Apply | Change it where it's checked (MySQL) first, then the secret, then restart the app. A loses data; C is manual and lost on recreate. |
| 10 | **C** | Recall | Secrets and backups contain passwords and customer data. |

**If many learners miss the same question:** re-teach that point at the start of Session 9 with a
2-minute live demo, not by reading the answer.
