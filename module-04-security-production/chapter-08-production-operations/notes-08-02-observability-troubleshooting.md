# Session Notes — Lab 08-02: Observability and Troubleshooting Under Pressure

| Module | Chapter | Lecture | Lab | Read time |
|---|---|---|---|---|
| 4 · Security & Production | 8 · Production Operations | L16 | [Lab 08-02](lab-08-02-observability-troubleshooting.md) | 10 minutes |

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

**Next:** take the [session quiz](quiz-08-02-observability-troubleshooting.md) · revise with the [Chapter 08 cheat sheet](cheatsheet-08-production-operations.md)
