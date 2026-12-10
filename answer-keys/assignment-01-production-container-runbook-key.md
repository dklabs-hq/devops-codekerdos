# Answer Key — Assignment 01: Production Container Runbook & On-Call Drill

> 🔒 Trainer and grader use only. Automatic part: 60 points (`verify.sh`). This key covers the **40 manual points**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Model solution — Part A (`ob-seller-web`)

```bash
cd ~/labs/assignment-01
docker run -d --name ob-seller-web \
  --restart unless-stopped \
  --memory 96m --memory-swap 96m --cpus 0.25 --pids-limit 100 \
  --read-only --tmpfs /usr/local/apache2/logs:rw,size=8m \
  -v "$PWD/site:/usr/local/apache2/htdocs:ro" \
  -p 8081:80 \
  --health-cmd "wget -q --spider http://127.0.0.1/ || exit 1" \
  --health-interval 10s --health-timeout 3s --health-retries 3 --health-start-period 5s \
  --log-opt max-size=10m --log-opt max-file=3 \
  --label app=orbit-bazaar --label env=dev --label owner=seller-success \
  httpd:2.4-alpine
```

**Why `/usr/local/apache2/logs`:** with `--read-only` Apache exits with
`could not create /usr/local/apache2/logs/httpd.pid`. The official image already sends access and error
logs to stdout/stderr, so only the PID file needs a writable place.

## Model solution — Part B (incident by incident)

| Incident | Evidence the learner should show | Root cause | Accepted fix | Good prevention |
|---|---|---|---|---|
| **INC-1** `ob-orders-sync` | `docker ps -a` → `Exited (137)`; `inspect` → `OOMKilled=true`, `RestartCount=2`; log line "loading all open orders into memory" | The job reads ~100 MB into a 32 MiB limit; the kernel OOM killer ends it; `on-failure:2` gives up after two retries | A **decision with justification**: measure the real peak (`docker stats` during a run) and raise the limit with headroom (e.g. 256 MiB), **or** send it back to the orders team to stream/batch the data. Removing the limit is **wrong** | Size limits from measured peaks; alert on `OOMKilled`; load-test jobs with production-sized data |
| **INC-2** `ob-invoice-web` | `Exited (127)`; logs/`inspect .State.Error`: `exec: "ngnix": executable file not found` | Typo in the command: `ngnix` instead of `nginx` | Recreate with the same name, image, labels and `-p 8082:80`, and the image's normal command (`nginx -g 'daemon off;'` or no command at all) | Use the image's default `CMD`; review `docker run` commands; a smoke test after deploy |
| **INC-3** `ob-report-worker` | `docker stop` takes ~10 s; `Exited (137)`; `OOMKilled=false` | A shell script runs as **PID 1** without a `SIGTERM` handler; PID 1 ignores the signal, so Docker waits 10 s and sends `SIGKILL` (137) | Recreate with **`--init`** and the **same command**; `docker stop` now returns in < 2 s with exit 0/143 | `--init` (or tini) for shell-based containers; `exec` the real process; handle `SIGTERM` in code |
| **INC-4** `ob-catalog-api` | `Exited (1)`; logs: `FATAL: DATABASE_URL is not set`; `RestartCount=3` | Required configuration missing; `on-failure:3` restarted it three times, then stopped | Recreate with `-e DATABASE_URL=postgres://catalog@ob-postgres:5432/catalog` (same command, name, labels) | A required-variable check at start (it has one — good); keep config in a reviewed env file; in production a secret file (Lab 04-02) |
| **INC-5** `ob-audit-logger` | `docker inspect --format '{{.LogPath}}'` + `sudo du -h <path>` → tens of MB; `docker system df` alone does **not** show logs | 400 000 DEBUG lines written to a `json-file` log with **no rotation** | Recreate with `--log-opt max-size=10m --log-opt max-file=3` (or `--log-driver local`); same name, image, command, labels | Default rotation in `/etc/docker/daemon.json`; no DEBUG level in production; disk alert on `/var/lib/docker` |

**The key 137 lesson (INC-1 vs INC-3):** both show exit code 137 (SIGKILL). `OOMKilled=true` means the
kernel killed it for memory; `OOMKilled=false` + a ~10 s stop means `docker stop` killed it after the grace
period.

## Model short answers (Part C)

1. **Promo page disappeared:** it was copied into the container's writable layer, which is deleted with
   the container. Better: a **bind mount** (content managed on the host, e.g. a static site updated by a
   deploy job) or **baking it into the image** at build time (immutable, versioned releases). A **volume**
   suits data the app writes, not content you ship.
2. **Unhealthy but running:** Docker's health check only *reports* status; plain Docker does not restart
   unhealthy containers. Production needs something that acts on it: a load balancer health check that
   removes the instance, an orchestrator (Swarm/Kubernetes/ECS), Compose `depends_on: service_healthy`
   for start order, or monitoring that alerts (Lab 08-02).
3. **"We don't need `--memory`":** without a limit, one leaking container can use all 16 GB; the kernel
   then kills processes host-wide — possibly the database or `dockerd`. A limit contains the failure to one
   container, which its restart policy brings back (Lab 01-01 Step 9 showed exit 137 at 64 MiB).
4. **Telling the two 137s apart:** `docker inspect --format '{{.State.OOMKilled}}'` — `true` for INC-1,
   `false` for INC-3; and the timing: INC-3 always dies exactly ~10 s after `docker stop`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Marking guide — manual 40 points

| Criterion | Pts | Full | Partial | None |
|---|---|---|---|---|
| **Incident report** — 4 per incident × 5 | 20 | Per incident: real pasted evidence **and** correct root cause **and** exact fix **and** a prevention that would work (4) | Root cause right but evidence missing or fix vague (2) · only symptom restated (1) | Missing or wrong (0) |
| **Runbook** | 10 | Every section of the template present; every command copy-pastes and works; explains *why* the page updates without a restart (bind mount) and what `unless-stopped` does after reboot (10) | Sections present but 1–2 commands wrong or missing explanations (5–7) | Missing, or not usable by another learner (0–3) |
| **Short answers** — 2.5 each | 10 | Correct and tied to something observed (2.5) | Correct but generic, no observation (1.5) | Wrong (0) |

**Common mistakes to deduct for:** INC-1 "fixed" by removing `--memory`; INC-3 fixed by changing the
command (the brief says same command); INC-5 answered with `docker system df` only; runbook using `sudo`
for docker commands that do not need it.
