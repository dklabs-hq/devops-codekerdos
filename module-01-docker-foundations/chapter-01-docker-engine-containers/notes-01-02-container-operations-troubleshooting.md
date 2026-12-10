# Session Notes — Lab 01-02: Container Operations & Troubleshooting

| Module | Chapter | Lecture | Lab | Read time |
|---|---|---|---|---|
| 1 · Docker Foundations | 1 · Docker Engine & Containers | L02 | [Lab 01-02](lab-01-02-container-operations-troubleshooting.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Diagnose from evidence, in order — **state and exit code** first, then **logs**, then **inspect** and **events** — and remember that PID 1 must handle `SIGTERM`, or `docker stop` waits and kills it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Lifecycle states** | created → running → paused / restarting → exited → removed | `docker ps -a` shows every state |
| **Exit 0 / 1** | Clean exit / application error | Read the logs for 1 |
| **Exit 125 / 126 / 127** | Docker could not run it / command not executable / command not found | Usually a typo or wrong CMD |
| **Exit 137 / 143** | SIGKILL / SIGTERM | 137 + `OOMKilled=false` + 10 s stop = ignored SIGTERM |
| **Exit 139** | Segmentation fault (SIGSEGV) | A crash inside the program |
| **PID 1** | The first process in the container's PID namespace | Ignores signals it has no handler for |
| **`--init`** | Runs a tiny init (tini) as PID 1 that forwards signals and reaps zombies | Fixes shell-based containers |
| **Grace period** | `docker stop` sends SIGTERM, waits (default 10 s), then SIGKILL | Tune with `--stop-timeout` |
| **`docker events`** | Live stream and history of create/start/die/oom/health events | Shows what `ps` cannot: what happened before |
| **Safe pruning** | Remove only what matches a filter (label, age) | `docker system prune -a --volumes` is dangerous on servers |

![Container lifecycle states, exit codes and the docker stop timeline](images/lab-01-02-lifecycle-exit-codes.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker events --filter type=container` | Watch lifecycle events live (a second terminal) |
| `docker ps -a --filter name=x --format '{{.Status}}'` | State and exit code |
| `docker inspect --format '{{.State.ExitCode}} {{.State.OOMKilled}} {{.State.Error}}' x` | Exit evidence in one line |
| `docker inspect --format '{{json .Config.Cmd}}' x` | The exact command a container runs |
| `docker logs --since 10m --timestamps x` | Recent output with times |
| `docker stop -t 20 x` | Stop with a 20-second grace period |
| `docker run --init --stop-timeout 20 ...` | Signal-forwarding init and a longer default grace period |
| `docker run --stop-signal SIGINT ...` | Send another signal than SIGTERM on stop |
| `docker system df -v` | Disk use by images, containers, volumes and build cache |
| `docker container prune --filter label=lab=01-02` | Remove only stopped containers with a label |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes to Avoid

- Reading logs before looking at state and exit code — the code often tells you the answer.
- Calling every 137 "out of memory" — check `OOMKilled` and the timing first.
- Fixing a slow stop by shortening the timeout instead of handling SIGTERM.
- Running `docker system prune -a --volumes` on a server — it deletes data volumes and rollback images.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Handle SIGTERM in the application and `exec` the real process in entrypoint scripts; use `--init` when you cannot.
- Give slow-draining services a realistic `--stop-timeout`.
- Label everything and prune by label and age; never prune volumes automatically.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Interview Questions

Answer out loud first, then open the model answer.

<details>
<summary><b>1. What does `docker stop` do, step by step?</b></summary>

It sends SIGTERM to PID 1, waits for the grace period (10 s by default, or `-t`/`--stop-timeout`), then sends SIGKILL. A process that exits on SIGTERM stops immediately with 0 or 143.

</details>

<details>
<summary><b>2. Why does a shell script as PID 1 make `docker stop` take 10 seconds?</b></summary>

The kernel does not apply default signal actions to PID 1; without a handler, SIGTERM is ignored, so Docker waits and then kills it (137). Fix with `exec`, a trap, or `--init`.

</details>

<details>
<summary><b>3. How do you tell exit codes 126 and 127 apart?</b></summary>

127: the command was not found (typo, missing binary). 126: it was found but could not be executed (permissions, not executable, wrong format).

</details>

<details>
<summary><b>4. A container shows `Up 2 minutes` but users say it crashed. How can you prove it?</b></summary>

`docker events --since 30m --filter container=x` shows `die` and `start` events; `docker inspect` shows `RestartCount` and the last `StartedAt`.

</details>

<details>
<summary><b>5. How would you clean up disk on a production Docker host safely?</b></summary>

Measure with `docker system df -v`, remove stopped containers and dangling/old images with filters (label, `until=72h`), keep images needed for rollback, never prune volumes blindly.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Go Deeper

- [docker container stop](https://docs.docker.com/reference/cli/docker/container/stop/)
- [docker system events](https://docs.docker.com/reference/cli/docker/system/events/)
- [Prune unused Docker objects](https://docs.docker.com/engine/manage-resources/pruning/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** take the [session quiz](quiz-01-02-container-operations-troubleshooting.md) · revise with the [Chapter 01 cheat sheet](cheatsheet-01-docker-engine-containers.md)
