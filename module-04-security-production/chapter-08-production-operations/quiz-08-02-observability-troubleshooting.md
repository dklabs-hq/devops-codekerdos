# Quiz — Lab 08-02: Observability and Troubleshooting Under Pressure

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Which command shows container OOM events as they happen?

- **A.** `docker logs`
- **B.** `docker events --filter event=oom`
- **C.** `docker ps`
- **D.** `docker top`

### Q2 · Apply

The site is slow. Your first step on the host:

- **A.** Restart everything
- **B.** Reboot the host
- **C.** Scale up EC2
- **D.** Collect evidence quickly: `docker ps`, `stats`, `events --since`, `logs --since`

### Q3 · Analyse

Memory for notifier-worker repeatedly climbs to 100% and drops, but the container stays Up with `OOMKilled=false`. What is happening?

- **A.** A child process inside the container is being OOM-killed by the kernel; the main process survives
- **B.** Nothing
- **C.** Docker is broken
- **D.** Prometheus is wrong

### Q4 · Recall

Which component scrapes metrics and evaluates alert rules?

- **A.** Grafana
- **B.** cAdvisor
- **C.** Prometheus
- **D.** node-exporter

### Q5 · Apply

Alert before the disk fills rather than when it is full:

- **A.** `disk > 99%`
- **B.** Check daily by hand
- **C.** `predict_linear(node_filesystem_avail_bytes[30m], 3600) < 0`
- **D.** Bigger disk

### Q6 · Analyse

A container's log file grew to several GB despite log rotation in `daemon.json`. Why?

- **A.** That container was started with its own `--log-opt max-size`, which overrides the daemon defaults
- **B.** daemon.json is ignored
- **C.** Rotation only works on Mondays
- **D.** Logs are in a volume

### Q7 · Recall

cAdvisor provides:

- **A.** Host disk metrics only
- **B.** Dashboards
- **C.** Alert routing
- **D.** Per-container resource metrics (CPU, memory, throttling, network)

### Q8 · Apply

Which processes are running inside the catalog-api container?

- **A.** `docker stats`
- **B.** `docker top <container>`
- **C.** `docker port`
- **D.** `docker diff`

### Q9 · Analyse

Which alert is best for paging the on-call engineer at night?

- **A.** CPU above 70% for 1 minute
- **B.** A container restarted once
- **C.** Image older than 30 days
- **D.** Storefront unavailable to users / error rate high for 5 minutes

### Q10 · Recall

Safe routine disk cleanup on a production Docker host:

- **A.** `docker image prune -a --filter until=168h` after checking `docker system df`
- **B.** `docker system prune -a --volumes`
- **C.** Delete `/var/lib/docker`
- **D.** `rm -rf` the logs

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ Your Answers

| Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 | Q9 | Q10 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

Submit this table to your trainer. Revise with the [session notes](notes-08-02-observability-troubleshooting.md) first if you are unsure.
