# Quiz Answer Key — Session 5: Storage — Bind Mounts, Volumes and tmpfs

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BACBDACBCA`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | Named volumes are Docker-managed, survive replacement and can be backed up and reattached. `/mnt/c` is slow and fragile (A); tmpfs is lost on stop (C); the writable layer dies with the container (D). |
| 2 | **A** | Apply | `-v` creates a missing host path as an empty root-owned folder, so there's no `index.html`. Read-only is fine for Nginx (B); `-v` works (C). |
| 3 | **C** | Analyse | Matching the user ID makes the files yours. `chmod 777` is a security hole (A); tmpfs doesn't keep the report (B). |
| 4 | **B** | Analyse | `docker rm` without `-v` leaves anonymous volumes behind as dangling orphans; mount it into a new container to recover. Images never contain runtime data (C). |
| 5 | **D** | Recall | A volume lives on the same host and holds the same (possibly damaged) data. Volumes persist across restarts (A) and can be copied (B); they're on disk (C). |
| 6 | **A** | Apply | Init scripts run only on an empty data folder. Deleting the volume (B) wipes production data. C and D change nothing. |
| 7 | **C** | Recall | Environment values are visible in `docker inspect`; the `_FILE` form exposes only a path. |
| 8 | **B** | Apply | tmpfs is memory-only and is discarded when the container stops, including a restart. |
| 9 | **C** | Analyse | The tmpfs has its own fixed size; the host disk isn't involved. There's no implicit disk quota (A); `--privileged` is irrelevant and dangerous (D). |
| 10 | **A** | Recall | Read-only root blocks tampering; tmpfs gives the app small writable paths. It doesn't shrink images (B) or share host files (D). |

**If many learners miss the same question:** re-teach that point at the start of Session 6 with a
2-minute live demo, not by reading the answer.
