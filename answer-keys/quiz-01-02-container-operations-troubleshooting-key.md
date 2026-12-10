# Quiz Answer Key — Lab 01-02: Container Operations & Troubleshooting

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CCADBDABDA`

| Q | Answer | Level | Why it is right — and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | 127 = command not found (often a typo). OOM is 137 with `OOMKilled=true`; segfault is 139; SIGTERM is 143. |
| 2 | **C** | Recall | SIGTERM first, SIGKILL only after the grace period. |
| 3 | **A** | Analyse | 10 s = default grace period; 137 = SIGKILL; `OOMKilled=false` rules out memory. |
| 4 | **D** | Apply | `--init` puts tini at PID 1, which forwards SIGTERM so the script's process can exit. A 1-second timeout just kills it sooner, uncleanly. |
| 5 | **B** | Recall | `docker events` with `--since/--until` replays the event history. `ps` shows only current state. |
| 6 | **D** | Apply | `--stop-timeout` sets the default grace period stored with the container. |
| 7 | **A** | Analyse | Exit 1 is an application error; its logs usually say why. |
| 8 | **B** | Recall | 128 + 11 (SIGSEGV) = 139. |
| 9 | **D** | Apply | A label filter removes only your stopped containers. The others delete images, volumes or everything. |
| 10 | **A** | Analyse | All three values live in the container's inspect JSON. |

**If many learners miss the same question:** re-teach that point at the start of the next session with a 2-minute live demo, not by reading the answer.
