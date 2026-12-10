# Quiz — Lab 01-02: Container Operations & Troubleshooting

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

A container exits with code **127**. What is the most likely cause?

- **A.** Out of memory
- **B.** A segmentation fault
- **C.** The command in CMD/ENTRYPOINT was not found
- **D.** It was stopped with SIGTERM

### Q2 · Recall

What does `docker stop` send first?

- **A.** SIGKILL
- **B.** SIGHUP
- **C.** SIGTERM
- **D.** SIGSTOP

### Q3 · Analyse

A worker always takes exactly 10 seconds to stop and then shows `Exited (137)`, with `OOMKilled=false`. Why?

- **A.** PID 1 ignores SIGTERM, so Docker kills it after the grace period
- **B.** It runs out of memory while stopping
- **C.** The image is too large
- **D.** The restart policy is `always`

### Q4 · Apply

You cannot change a worker's shell-script command, but `docker stop` must be fast. What do you add?

- **A.** `--stop-timeout 1`
- **B.** `--restart no`
- **C.** `--privileged`
- **D.** `--init`

### Q5 · Recall

Which command shows what happened to containers in the last 30 minutes, including `die` and `oom`?

- **A.** `docker ps`
- **B.** `docker events --since 30m --until $(date +%s)`
- **C.** `docker top`
- **D.** `docker diff`

### Q6 · Apply

Which flag gives a container a 20-second grace period every time it is stopped?

- **A.** `--health-timeout 20s`
- **B.** `--time 20`
- **C.** `--restart on-failure:20`
- **D.** `--stop-timeout 20`

### Q7 · Analyse

`docker ps -a` shows `Exited (1)`. What is your first evidence step?

- **A.** `docker logs <name>` — the application explains code 1
- **B.** Delete and recreate it
- **C.** Increase memory
- **D.** Run `docker system prune`

### Q8 · Recall

Exit code **139** means:

- **A.** SIGTERM
- **B.** Segmentation fault (SIGSEGV)
- **C.** Command not executable
- **D.** Docker daemon error

### Q9 · Apply

You need to free disk on a shared server without touching other teams. Which is safest?

- **A.** `docker system prune -a --volumes -f`
- **B.** `rm -rf /var/lib/docker`
- **C.** `docker volume prune -f`
- **D.** `docker container prune --filter label=lab=01-02`

### Q10 · Analyse

A container keeps restarting. Which single command gives the restart count, last exit code and OOM flag?

- **A.** `docker inspect --format '{{.RestartCount}} {{.State.ExitCode}} {{.State.OOMKilled}}' x`
- **B.** `docker stats x`
- **C.** `docker logs -f x`
- **D.** `docker port x`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ Your Answers

| Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 | Q9 | Q10 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

Submit this table to your trainer. Revise with the [session notes](notes-01-02-container-operations-troubleshooting.md) first if you are unsure.
