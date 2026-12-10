# Cheat Sheet — Chapter 01: Docker Engine & Containers

> One page for revision and on-the-job reference. Covers Lab 01-01, Lab 01-02 and Assignment 01.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Run and look

| Command / setting | Use it to |
|---|---|
| `docker run -d --name web -p 8080:80 nginx:1.28-alpine` | start in the background, publish a port |
| `docker ps / docker ps -a` | running / all containers |
| `docker logs --tail 50 -f web` | follow the main process output |
| `docker exec -it web sh` | shell inside a running container |
| `docker cp ./f web:/path` | copy into a container |
| `docker rm -f web` | stop and delete (writable layer gone) |

## Production run flags

| Command / setting | Use it to |
|---|---|
| `--restart unless-stopped` | come back after crash/reboot, respect manual stop |
| `--memory 128m --memory-swap 128m` | hard memory limit, no swap |
| `--cpus 0.5 --pids-limit 100` | CPU share, fork-bomb protection |
| `--read-only --tmpfs /tmp` | immutable root, small writable memory folder |
| `-v $PWD/site:/usr/share/nginx/html:ro` | bind mount content read-only |
| `--health-cmd 'wget -q --spider http://127.0.0.1/ \|\| exit 1'` | health check (use 127.0.0.1 on Alpine) |
| `--log-opt max-size=10m --log-opt max-file=3` | rotated logs |
| `--label app=… --label owner=…` | ownership, search, cleanup |
| `--init --stop-timeout 20` | signal-forwarding PID 1, longer grace period |

## Evidence

| Command / setting | Use it to |
|---|---|
| `docker inspect --format '{{.State.ExitCode}} {{.State.OOMKilled}}' x` | why it stopped |
| `docker inspect --format '{{json .Config.Cmd}}' x` | what it runs |
| `docker events --since 30m --until $(date +%s)` | what happened |
| `docker stats --no-stream` | live resources |
| `docker inspect --format '{{.LogPath}}' x` | where the log file is |
| `docker system df -v` | disk use |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✅ Rules of Thumb

- Diagnose in order: state + exit code → logs → inspect → events.
- 137 is SIGKILL: check `OOMKilled` and the timing before blaming memory.
- PID 1 must handle SIGTERM — or use `--init`.
- Never edit files inside a container; never deploy `:latest`.
- The docker group is root.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧯 Quick Diagnosis

| You see | Look at | Usually means |
|---|---|---|
| `Exited (127)` | `.Config.Cmd` | Command typo / missing binary |
| `Exited (137)`, `OOMKilled=true` | `docker stats`, the limit | Memory limit too small or a leak |
| `Exited (137)` after exactly 10 s | `docker stop` timing | PID 1 ignores SIGTERM |
| `Exited (1)` and restarting | `docker logs` | Application error, often missing config |
| `(unhealthy)` but Up | `.State.Health.Log` | Health command or the app is failing |
| Disk filling | `.LogPath` + `du` | No log rotation |
