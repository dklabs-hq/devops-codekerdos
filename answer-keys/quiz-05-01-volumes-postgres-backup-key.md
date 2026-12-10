# Quiz Answer Key — Lab 05-01: Volumes, Postgres and Backups That Restore

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `DBDABDACCA`

| Q | Answer | Level | Why it is right — and why the others are wrong |
|---|---|---|---|
| 1 | **D** | Recall | Only the writable layer belongs to the container. |
| 2 | **B** | Apply | The postgres image declares `VOLUME`, so Docker made an unnamed volume that is now dangling. |
| 3 | **D** | Recall | The `dangling=true` filter shows unused volumes. |
| 4 | **A** | Analyse | The entrypoint initialises only a new, empty data directory. |
| 5 | **B** | Recall | Logical dumps contain objects and rows, not files. |
| 6 | **D** | Apply | Copying files of a live database can capture an inconsistent state. |
| 7 | **A** | Analyse | Unverified backups are not a recovery plan; restore tests measure RTO too. |
| 8 | **C** | Apply | tmpfs lives in memory and vanishes with the container. |
| 9 | **C** | Recall | Labels make ownership and purpose queryable. |
| 10 | **A** | Analyse | Bind mounts keep host ownership; UIDs must match. |

**If many learners miss the same question:** re-teach that point at the start of the next session with a 2-minute live demo, not by reading the answer.
