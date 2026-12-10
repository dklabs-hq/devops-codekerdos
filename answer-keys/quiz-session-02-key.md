# Quiz Answer Key — Session 2: Container Lifecycle & the Production `docker run`

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BCBACBDACB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | `create` prepares the filesystem and settings; `start` launches the process. It exists (D is wrong) but isn't running or paused. |
| 2 | **C** | Apply | `OOMKilled=true` is the deciding detail: the kernel's OOM killer sent SIGKILL (128 + 9). A plain `exit(137)` (A) wouldn't set the flag. SIGTERM handling gives 0 or 143 (B). A missing image never starts (D). |
| 3 | **B** | Apply | 127 = command not found; the container stays `created` with an `executable file not found` error. 125 is the "Docker refused" code (A). |
| 4 | **A** | Analyse | Process 1 ignores signals it doesn't handle, so the 10-second timeout runs out and SIGKILL (137) follows. Fix with `--init`, exec-form commands or a SIGTERM handler. Memory (B), size (C) and restart policy (D) don't cause a fixed 10 s wait. |
| 5 | **C** | Recall | `unless-stopped` remembers a manual stop; `always` would bring it back (A). Containers are never deleted (B) or paused (D) by a reboot. |
| 6 | **B** | Apply | CPU over the limit is throttled, not killed. Only memory over the limit kills (A). |
| 7 | **D** | Analyse | `docker update` changes the restart policy and limits of an existing container. `docker restart` has no policy option (A); `docker run` creates a **new** container from an **image** (B); `commit` makes an image and doesn't change run settings (C). |
| 8 | **A** | Analyse | The check runs **inside** the container's network, where only port 80 is open; 8081 is the **host** side of `-p`. `wget` is fine (B), the cache is irrelevant (C), and health checks don't depend on restart policies (D). |
| 9 | **C** | Recall | Docker only **reports** health. Compose (`depends_on: service_healthy`), load balancers, monitoring or Kubernetes act on it. |
| 10 | **B** | Apply | Rotation keeps at most 3 × 10 MB per container. `--read-only` doesn't touch Docker's log files (A); memory limits are unrelated (C); `none` throws away all logs, which loses evidence (D). |

**If many learners miss the same question:** re-teach that point at the start of Session 3 with a
2-minute live demo, not by reading the answer.
