# Session Notes — Session 2: Container Lifecycle & the Production `docker run`

| Level | Session | Labs | Read time |
|---|---|---|---|
| 1 · Beginner | 2 of 19 | [0004](0004-lifecycle-logs-exit-codes.md) · [0005](0005-restart-policies-limits.md) · [0006](0006-production-docker-run.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Every container leaves evidence (state, exit code, logs, events) that you read **before** acting, and
every production container runs with a restart policy, limits, a read-only root, a health check, log
rotation and labels.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Recap of Session 1 quiz; "2 AM, the order page is down" |
| 0:10–0:45 | Lab [0004](0004-lifecycle-logs-exit-codes.md): states, `docker events`, exit codes, crash loop |
| 0:45–1:15 | Lab [0005](0005-restart-policies-limits.md): restart policies, OOM, CPU limits, `docker update` |
| 1:15–1:50 | Lab [0006](0006-production-docker-run.md): environment variables, the production `docker run`, healing proof |
| 1:50–2:00 | Recap and [quiz](quiz-session-02.md) |

> 🤖 The **AI Insight** below runs in the recap if time allows; otherwise it's 10 minutes of homework.

> 🤖 The **AI Insight** below runs in the recap if time allows; otherwise it's 10 minutes of homework.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **States** | created → running ⇄ paused → exited → removed | `run` = `create` + `start` |
| **`docker events`** | Live stream of everything the engine does | Shows crash loops and OOM kills as they happen |
| **Exit codes** | 0 OK · 1 app error · 125 Docker refused · 127 not found · 137 SIGKILL · 143 SIGTERM | 128 + n = killed by signal n |
| **OOMKilled** | The kernel killed the container for using more memory than allowed | 137 + `OOMKilled=true` → raise the limit or fix the leak |
| **`docker stop`** | SIGTERM (or the image's stop signal), wait 10 s, then SIGKILL | Apps must handle SIGTERM |
| **Process 1** | Ignores signals it has no handler for | `--init`, exec-form commands, or handle SIGTERM |
| **Restart policies** | `no`, `on-failure[:N]`, `always`, `unless-stopped` | Services: `unless-stopped` |
| **Memory limit** | `--memory X --memory-swap X` | Over the limit → killed |
| **CPU limit** | `--cpus 0.5` | Over the limit → slowed down, not killed |
| **`--pids-limit`** | Maximum number of processes | Stops fork bombs |
| **`docker update`** | Change limits and restart policy of a running container | Write the change back into your deploy files |
| **Environment variables** | `-e`, `--env-file`: settings from outside the image | Not for secrets: `docker inspect` shows them |
| **Read-only root + tmpfs** | Container files can't be changed; small in-memory folders where writes are needed | Stops tampering and stray files |
| **Health check** | A command run **inside** the container on a schedule | Docker reports unhealthy; it doesn't restart |
| **Log rotation** | `--log-opt max-size=10m --log-opt max-file=3` | Logs can't fill the disk |

![The production container](images/0006-production-container.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker events --filter label=lab=0004` | Watch engine events live |
| `docker create` / `pause` / `unpause` / `kill` | The less common state changes |
| `docker inspect <c> --format '{{.State.ExitCode}} {{.State.OOMKilled}}'` | Why it stopped |
| `docker inspect <c> --format '{{json .State}}' \| python3 -m json.tool` | The whole state, readable |
| `docker run --restart unless-stopped …` | Restart after crashes and reboots |
| `docker run --memory 128m --memory-swap 128m --cpus 0.5 --pids-limit 100 …` | Limits |
| `docker stats --no-stream` | CPU, memory, processes per container |
| `docker update --cpus 0.25 --restart unless-stopped <c>` | Change a running container |
| `docker run -e NAME=value --env-file file …` | Settings from outside |
| `docker run --read-only --tmpfs /run:rw,size=1m …` | Read-only root with a writable in-memory folder |
| `docker run --health-cmd "…" --health-interval 10s …` | Health check |
| `docker inspect <c> --format '{{range .State.Health.Log}}{{.Output}}{{end}}'` | Why a health check fails |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Restarting a broken container before reading its state and logs | The evidence is gone | `docker ps -a`, `docker logs`, `docker inspect` first |
| Using a restart policy to "fix" a crash loop | It hides the error and floods the logs | Read the logs; fix the cause |
| `--restart always` for services | A container you stopped comes back after a reboot | `unless-stopped` |
| `--memory` without `--memory-swap` | The container may push extra memory to swap; the limit isn't real | Same value for both |
| Health check against the **host** port | Always unhealthy: nothing listens there inside | Use the container port and `127.0.0.1` |
| Passwords in `-e` | Visible in `docker inspect` and process listings | Secrets as files (Sessions 7 and 12) |
| `--read-only` without `--tmpfs` for paths the app writes to | The app crashes with `Read-only file system` | Add a small `--tmpfs` for each path |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Runbooks start with **evidence**: state, exit code, `OOMKilled`, restart count, logs.
- Every service: `unless-stopped`, memory + CPU + PID limits, read-only root, health check, log
  rotation, `app`/`env`/`owner` labels, all written down in a Compose file (Session 7).
- OOM kills and crash loops are **alerts**, not something to tune away silently.
- Apps handle SIGTERM so deploys don't lose in-flight work.

━━━━━━━━━━━━━━━━━━━━━━━━━━


## 🤖 AI Insight (10 min)

**Goal:** let AI help with diagnosis **without** leaking secrets, and check it against evidence.

**Try it:** take a crashed container from lab 0004 and send only the **state**, never the full `inspect`:

```bash
docker inspect ob-exit-137 --format '{{json .State}}' | python3 -m json.tool
```

```text
This is the State of a Docker container that stopped. What happened, and what should I check first?
<paste the State JSON>
```

**Prove it:** compare the AI's answer with your `exit-codes.md` from lab 0004. Did it notice
`"OOMKilled": true`? Did it suggest raising the memory limit **and** checking for a leak, or only "restart it"?

**What to look for:** advice to restart before reading logs; ignoring `OOMKilled`; and, if you had pasted the
full `docker inspect`, every environment variable (passwords included) would have gone to the AI tool.

**Takeaway:** share the minimum evidence, and make the AI's diagnosis match the evidence, not the other way round.

> Follow the [AI guidelines](../../ai-guidelines.md): never paste secrets, `.env` files or full `docker inspect` output into an online AI tool.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. A container shows exit code 137. What two things could have caused it, and how do you tell them apart?
2. What is the difference between `docker stop` and `docker kill`?
3. Why does `docker stop` sometimes take exactly 10 seconds?
4. Compare `always` and `unless-stopped`. Which do you use for a web service, and why?
5. What happens when a container exceeds its memory limit? Its CPU limit?
6. Docker marks a container `unhealthy`. What does Docker do about it?
7. Name five settings you would put on every production container, and the risk each one removes.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Start containers automatically](https://docs.docker.com/engine/containers/start-containers-automatically/) · [Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)
- [`docker run`](https://docs.docker.com/reference/cli/docker/container/run/) · [`docker events`](https://docs.docker.com/reference/cli/docker/system/events/) · [`docker update`](https://docs.docker.com/reference/cli/docker/container/update/)
- [Configure logging drivers](https://docs.docker.com/engine/logging/configure/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 3 — Images: tags vs digests, layers, `docker commit`, your first Dockerfile.
