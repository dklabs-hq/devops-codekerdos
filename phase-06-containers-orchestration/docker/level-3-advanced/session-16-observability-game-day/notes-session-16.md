# Session Notes — Session 16: Observability and Troubleshooting Under Pressure

| Level | Session | Lab | Read time |
|---|---|---|---|
| 3 · Advanced | 16 · Observability & Game Day | [Lab 0029](0029-observability-troubleshooting.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Answer "what is wrong?" in five minutes with the built-in tools, then see it coming with **metrics, dashboards and alerts** (cAdvisor, node-exporter, Prometheus, Grafana) — and practise on real faults in a game day.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **First five minutes** | `ps` → `stats` → `events` → `logs --since` → `inspect` | One host, no setup |
| **`docker events`** | Stream of die/oom/health_status/restart events | What happened and when |
| **Metrics vs logs** | Numbers over time vs the app's own story | Metrics find, logs explain |
| **cAdvisor** | Per-container CPU, memory, throttling, network | Container view |
| **node-exporter** | Host CPU, memory, disk, filesystem | Host view |
| **Prometheus** | Scrapes targets, stores series, evaluates alert rules | `predict_linear` for disk |
| **Grafana** | Dashboards provisioned from files | Same dashboard on every host |
| **Alert quality** | Symptom-based, actionable, with a runbook | Page only when a human must act |
| **Hidden failures** | OOM kills of child processes, CPU throttling, per-container log overrides | Need events/metrics to see them |
| **Housekeeping** | `docker system df`, prune unused images safely | Never prune volumes blindly |

![cAdvisor and node-exporter → Prometheus (rules) → Grafana, next to the built-in tools](images/lab-08-02-observability.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker ps --format 'table {{.Names}}\t{{.Status}}'` | What is up / unhealthy |
| `docker stats --no-stream` | CPU and memory right now |
| `docker events --since 30m --until "$(date +%s)" --filter type=container` | What happened recently |
| `docker events --filter event=oom` | Watch OOM kills |
| `docker logs --since 10m --timestamps C` | The app's explanation |
| `docker inspect --format '{{.State.OOMKilled}} {{.RestartCount}} {{json .HostConfig.LogConfig}}' C` | State and config |
| `docker top C` | Processes inside a container |
| `docker system df  /  docker image prune -a --filter until=168h` | Disk use and safe cleanup |
| `curl -s localhost:9090/api/v1/alerts` | Firing Prometheus alerts |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes to Avoid

- Restarting containers before collecting evidence (logs, events, inspect).
- Alerting on causes (CPU 80%) instead of symptoms users feel.
- Assuming `OOMKilled=false` means no OOM — a child process can be killed while the container stays up.
- Publishing Prometheus/Grafana/cAdvisor to the internet.
- `docker system prune -a --volumes` on a production host.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Central logs (CloudWatch, Loki, ELK) and metrics retention off the host.
- Alerts route to an on-call rota with runbooks; review alert noise regularly.
- Blameless incident reports with timeline, impact, root cause and action items.

━━━━━━━━━━━━━━━━━━━━━━━━━━


## 🤖 AI Insight (10 min)

**Goal:** the syllabus's "AI-assisted log analysis and anomaly detection", with evidence first.

**Try it:** during the game day, collect the last lines of a failing service's logs, **redact** IPs and tokens,
and ask an assistant (or the local model from Session 17) to summarise the main problem.

```bash
docker logs --tail 200 <container> 2>&1 | sed -E 's/[0-9]{1,3}(\.[0-9]{1,3}){3}/<ip>/g; s/(token|password|key)=[^ ]+/\1=<redacted>/Ig' > /tmp/logs.txt
grep -ciE 'error|fatal|timeout|oom' /tmp/logs.txt
```

**Prove it:** every claim in the AI summary must match lines you can `grep`, and a metric in Grafana.

**What to look for:** a summary that names the **symptom** (timeouts) as the cause, invents errors that aren't
in the logs, or misses the first error (the real trigger) because it focuses on the loudest one.

**Takeaway:** AI shortens the reading; the timeline and the metrics still decide the root cause. Session 17
builds this into a tool.

> Follow the [AI guidelines](../../../../ai-guidelines.md): never paste secrets, `.env` files or full `docker inspect` output into an online AI tool.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Interview Questions

Answer out loud first, then open the model answer.

<details>
<summary><b>1. "The site is slow." What are your first five commands on a Docker host?</b></summary>

`docker ps` (status/health), `docker stats` (CPU/mem/throttling), `docker events --since` (restarts/OOM), `docker logs --since` of the suspect service, `docker inspect` for limits and config — then host `df -h`/`free`.

</details>

<details>
<summary><b>2. How do you detect an OOM kill that did not restart the container?</b></summary>

`docker events --filter event=oom`, kernel logs (`dmesg`), and cAdvisor/Prometheus OOM counters.

</details>

<details>
<summary><b>3. What makes a good alert?</b></summary>

It fires on user-facing symptoms or imminent failure (e.g. disk full within an hour), is actionable, has a runbook and rarely fires falsely.

</details>

<details>
<summary><b>4. Why does `restart: unless-stopped` not bring back a container that exited 0 after `docker stop`?</b></summary>

A manual stop is respected by `unless-stopped`; the restart policy only acts on exits Docker did not cause by user request (and on daemon start it skips manually stopped containers).

</details>

<details>
<summary><b>5. How do you keep a Docker host's disk healthy?</b></summary>

Log rotation defaults in `daemon.json`, watch `docker system df`, prune old images on a schedule, alert on disk-fill prediction, never prune volumes blindly.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Go Deeper

- [docker events](https://docs.docker.com/reference/cli/docker/system/events/)
- [Prometheus — alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
- [cAdvisor](https://github.com/google/cadvisor)
- [Google SRE — Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** take the [session quiz](quiz-session-16.md) · revise with the [Sessions 15–16 cheat sheet](../session-15-production-host-ec2/cheatsheet-sessions-15-16.md)
