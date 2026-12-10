# Quiz Answer Key — Lab 01-01: Docker Engine on WSL2 & Your First Production Containers

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `ACCADBDABD`

| Q | Answer | Level | Why it is right — and why the others are wrong |
|---|---|---|---|
| 1 | **A** | Recall | `runc` sets up the walls and starts the process, then exits; the shim stays. `dockerd` manages objects, `containerd` supervises, the CLI only sends API calls. |
| 2 | **C** | Recall | cgroups enforce resource limits. Namespaces control what a process can see; seccomp filters system calls; images hold files. |
| 3 | **C** | Apply | Writes go to the container's writable layer, which is deleted with the container. The image never changes and no volume was used. |
| 4 | **A** | Apply | Equal memory and swap values mean no swap; the OOM killer sends SIGKILL (137) and Docker records `OOMKilled=true`. |
| 5 | **D** | Recall | `unless-stopped` remembers a manual stop. `always` restarts it again at the next engine start; `on-failure` ignores reboots after a clean exit; `no` never restarts. |
| 6 | **B** | Analyse | Plain Docker marks health but never acts on it; the process keeps running until something else (LB, orchestrator, monitoring) reacts. |
| 7 | **D** | Apply | Small in-memory writable folders keep the security benefit. Removing the flag loses it; `--privileged` is dangerous; the tag does not matter. |
| 8 | **A** | Analyse | In Alpine `localhost` may resolve to `::1`; with a read-only filesystem Nginx cannot add its IPv6 listener. Use `127.0.0.1`. Inside the container the port is 80, which the check already uses. |
| 9 | **B** | Recall | `max-size` and `max-file` are json-file/local driver options. `none` discards logs; there is no `--logs` flag; a tmpfs does not rotate Docker's log file. |
| 10 | **D** | Analyse | Anyone with the socket can start a container mounting `/` — full host control. Logs should come from a central system or a scoped, audited mechanism. |

**If many learners miss the same question:** re-teach that point at the start of the next session with a 2-minute live demo, not by reading the answer.
