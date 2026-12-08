# Lab 08-02 — Observability & Troubleshooting: Game Day on the Production Host

| Module | Chapter | Lecture | Duration | Cost | Tools |
|---|---|---|---|---|---|
| 4 · Security & Production | 8 · Production Operations | L16 | 120 min (10 demo · 60 lab · 40 game day · 10 recap) | 🟡 Low-cost · about US$0.10–0.20 (the Lab 08-01 instance) — **full teardown at the end** | Docker CLI, Compose, cAdvisor, node-exporter, Prometheus, Grafana, Session Manager |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: "The site is slow" — at 9 p.m. on the first day of the sale

The server from Lab 08-01 is running. Sooner or later something will go wrong on it: a process eats CPU,
a worker leaks memory, a dependency stops, a chatty container fills the disk. The on-call engineer needs
to **see** what is happening, be **told** before customers notice, and know **where to look** first.

| Hospital | Production host | What it means |
|---|---|---|
| Taking the pulse at the bedside | **`docker ps`, `stats`, `logs`, `events`, `inspect`** | Built-in tools — instant answers for one host, no setup |
| The ward's monitors with history | **cAdvisor + node-exporter → Prometheus** | Metrics every 15 seconds for every container and the host, kept for 7 days |
| The monitor's alarm | **Prometheus alert rules** | A rule turns "memory at 95% for a minute" into a named alert |
| The nurses' station screen | **Grafana** | One dashboard for the whole host |
| A fire drill | **Game day** | Faults injected on purpose, so the team practises before it is real |

![Observability on the production host: the Orbit Bazaar containers and the host are measured by cAdvisor and node-exporter; Prometheus scrapes both every 15 seconds and evaluates alert rules; Grafana shows the dashboard; the engineer reaches Grafana and Prometheus through Session Manager port forwarding; the built-in Docker tools give the first answers; a game-day script injects CPU, memory, dependency and log-flood faults](images/lab-08-02-observability.svg)

> **🤔 Quick check — the container is "Up". Is it fine?**
>
> Not necessarily. "Up" means the main process is running. It can be **unhealthy**, **throttled** to a
> crawl by its CPU limit, **losing processes to the OOM killer** without restarting, or writing gigabytes
> of logs. Each of these needs a different signal — that is what this lab is about.

### Naming

| Resource | Name |
|---|---|
| Lab folder (laptop) | `~/labs/lab-08-02` — the **ops kit**: `monitoring/`, `bin/ob-status.sh`, `bin/gameday.sh` |
| Ops kit in S3 | `s3://ob-releases-<account>-ap-south-1/bootstrap/ops-kit.tar.gz` |
| On the server | `/opt/orbit-bazaar/monitoring` (Compose project `ob-monitoring`), `/opt/orbit-bazaar/bin/*` |
| Ports (server, loopback only) | Grafana `127.0.0.1:3000`, Prometheus `127.0.0.1:9090` → laptop `13000`, `19090` |
| Game day state | `/var/lib/ob-gameday/` (root only) |

### Your Scenario

The Diwali sale at ***Orbit Bazaar*** (a fictional company) starts next week. The on-call rota is
ready, but nobody has practised. Today you build the monitoring, then run the company's first game day.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Diagnose a container problem with the built-in tools in the right order
- Read Docker events, health check history, restart and OOM information
- Run cAdvisor, node-exporter, Prometheus and Grafana as a Compose add-on, and justify the privileged exception
- Write alert rules for memory, CPU throttling, OOM, missing containers and disk filling up
- Find and fix CPU, memory, dependency and log-flood faults under time pressure
- Keep a production host clean: logs, images, releases

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- Lab 08-01 completed: `ob-docker-host` running with the `orbit-bazaar-prod` stack healthy
- If you stopped the instance: `aws ec2 start-instances --region ap-south-1 --instance-ids $(cat ~/labs/lab-08-01/instance-id.txt)` and wait two minutes

```bash
export IID=$(cat ~/labs/lab-08-01/instance-id.txt)
aws ssm describe-instance-information --region ap-south-1 --filters Key=InstanceIds,Values="$IID" --query 'InstanceInformationList[0].PingStatus' --output text
```

✅ **Checkpoint:** `Online`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
ob-docker-host
├── orbit-bazaar-prod   postgres · redis · catalog-api · orders-api · notifier-worker · storefront
└── ob-monitoring       (network ob-monitoring_default, nothing published except loopback)
      cadvisor        ── reads cgroups + Docker API (privileged: documented exception) ──┐
      node-exporter   ── reads host /proc, /sys, filesystems (read-only)                 ├─► prometheus :9090 ─► grafana :3000
                                                                    alerts.yml (6 rules) ┘      127.0.0.1         127.0.0.1
/opt/orbit-bazaar/bin   ob-status.sh (first look) · gameday.sh (fault injection) · deploy.sh
Laptop  ── aws ssm start-session (shell) · port forwarding 13000→3000, 19090→9090
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

### Step 0 — Variables (laptop)

```bash
export WORK=~/labs/lab-08-02
export AWS_REGION=ap-south-1
export ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
export BUCKET="ob-releases-$ACCOUNT-$AWS_REGION"
export IID=$(cat ~/labs/lab-08-01/instance-id.txt)
mkdir -p "$WORK"/{bin,monitoring/grafana/provisioning/datasources,monitoring/grafana/provisioning/dashboards,monitoring/grafana/dashboards} && cd "$WORK"
echo "$IID $BUCKET"
```

---

## Part A — The First Five Minutes  ·  ~20 min

> 🎫 **Ticket DKR-805 · from the on-call lead:** "When the pager goes off, I want one command that shows
> the state of the host on one screen. Then I want everyone to know the next five commands by heart."

### Step 1 — The Built-in Toolbox

Open a session (`aws ssm start-session --region "$AWS_REGION" --target "$IID"`), then on the **server**:

```bash
sudo -iu ubuntu
P="docker compose -p orbit-bazaar-prod"
# 1 What is running, and is it healthy?
$P ps --format 'table {{.Service}}\t{{.Status}}'
# 2 Who is using what — right now?
docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.MemPerc}}\t{{.PIDs}}'
# 3 What happened recently? (lifecycle events: start, die, oom, health)
docker events --since 30m --until "$(date +%s)" --filter type=container --filter event=die --filter event=start --filter event=oom | tail -10
# 4 What did it say?
$P logs --since 10m --timestamps catalog-api | tail -5
# 5 Why is it (un)healthy? — the last health check results
C=$($P ps -q catalog-api)
docker inspect --format '{{.State.Health.Status}} · restarts={{.RestartCount}} · oomkilled={{.State.OOMKilled}}' "$C"
docker inspect --format '{{range .State.Health.Log}}{{.ExitCode}} {{.Output}}{{end}}' "$C" | tail -3
# 6 Where are the logs, and are they rotated?
docker inspect --format '{{.LogPath}} {{json .HostConfig.LogConfig}}' "$C"
docker system df
```

**🔍 What the commands do — the order matters**

| # | Command | Answers |
|---|---|---|
| 1 | `compose ps` | Which service is down, restarting or unhealthy |
| 2 | `docker stats` | CPU % (100% = one core), memory **against the limit**, number of processes |
| 3 | `docker events` | The **history**: a container that died and restarted looks "Up" now; events show the `die` with its exit code, and `oom` |
| 4 | `logs --since --timestamps` | The application's own explanation, around the time of the event |
| 5 | `inspect … Health` | The last five health check results with their output; `RestartCount`, `OOMKilled` |
| 6 | `LogPath`, `LogConfig`, `system df` | Log files are under `/var/lib/docker/containers/`; `max-size` came from `daemon.json` |

✅ **Checkpoint:** six services healthy; `LogConfig` shows `"max-size":"10m"` and `"max-file":"3"`. Type `exit` twice.

### Step 2 — `ob-status.sh`: One Screen, One Command

On the **laptop**:

<details>
<summary>👉 <b>Click to view</b> — create <code>bin/ob-status.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/bin/ob-status.sh" <<'STATUS_SH'
#!/usr/bin/env bash
# Orbit Bazaar host — first look for on-call.   sudo ob-status.sh
set -u
P=orbit-bazaar-prod
REL=$(basename "$(readlink /opt/orbit-bazaar/current 2>/dev/null)" 2>/dev/null)
echo "══ $(hostname) · $(date '+%Y-%m-%d %H:%M:%S') · release ${REL:-none} · up $(uptime -p | cut -c4-)"
echo "── Services"
docker ps -a --filter label=com.docker.compose.project=$P --format '{{.Label "com.docker.compose.service"}}\t{{.Status}}' | sort | column -t -s $'\t'
echo "── Resources (limit = what the container may use)"
IDS=$(docker ps -q --filter label=com.docker.compose.project=$P)
[ -n "$IDS" ] && docker stats --no-stream --format '{{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.MemPerc}}' $IDS | sed "s/$P-//" | column -t -s $'\t'
echo "── Restarts / OOM kills"
for id in $(docker ps -aq --filter label=com.docker.compose.project=$P); do
  docker inspect --format '{{.Name}} restarts={{.RestartCount}} oomkilled={{.State.OOMKilled}} exit={{.State.ExitCode}}' "$id"
done | grep -v 'restarts=0 oomkilled=false exit=0' || echo "none"
echo "── Containers that are not part of a known project"
docker ps --format '{{.Names}}\t{{.Image}}\t{{.Status}}' | grep -vE "^($P|ob-monitoring)-" || echo "none"
echo "── Disk"
df -h / | awk 'NR==2 {print "root fs: " $3 " used of " $2 " (" $5 "), " $4 " free"}'
du -b /var/lib/docker/containers/*/*-json.log* 2>/dev/null | sort -rn | head -3 | while read -r b f; do
  printf '  log %6s MB  %s\n' "$((b / 1048576))" "$(docker inspect --format '{{.Name}}' "$(basename "$(dirname "$f")")" 2>/dev/null)"; done
echo "── Events, last 15 minutes (die, oom, unhealthy)"
docker events --since 15m --until "$(date +%s)" --filter type=container --filter event=die --filter event=oom --filter event=health_status \
  --format '{{.Action}}  {{.Actor.Attributes.name}}  {{.Actor.Attributes.exitCode}}' 2>/dev/null | grep -v 'health_status: healthy' | sort | uniq -c | sort -rn | head -8
echo "══ end"
STATUS_SH
chmod +x "$WORK/bin/ob-status.sh"
```

</details>

**🔍 What the script does:** the same questions as Step 1, condensed — services, resources against limits,
anything that restarted or was OOM-killed, **unknown containers** (something nobody deployed), disk and
the three largest log files, and a count of recent `die`/`oom`/`unhealthy` events. It reads
`/var/lib/docker`, so it runs with `sudo`. It is shipped to the server with the rest of the ops kit in Step 6.

---

## Part B — Metrics, Dashboards and Alerts  ·  ~30 min

> 🎫 **Ticket DKR-806 · from the on-call lead:** "Built-in tools show *now*. I need *history* and I need
> to be *told*. Keep it on the host, reachable only through Session Manager."

### Step 3 — The Monitoring Stack

<details>
<summary>👉 <b>Click to view</b> — create <code>monitoring/compose.monitoring.yaml</code> and <code>.env</code></summary>

```bash
CADVISOR_VERSION=$(curl -s https://api.github.com/repos/google/cadvisor/releases/latest | grep -oP '"tag_name":\s*"v\K[^"]+')
printf 'CADVISOR_VERSION=%s\n' "$CADVISOR_VERSION" | tee "$WORK/monitoring/.env"

cat > "$WORK/monitoring/compose.monitoring.yaml" <<'EOF'
# Orbit Bazaar — monitoring add-on.   cd /opt/orbit-bazaar/monitoring && docker compose up -d
name: ob-monitoring

x-defaults: &defaults
  restart: unless-stopped
  logging: { driver: json-file, options: { max-size: "10m", max-file: "3" } }

services:
  prometheus:
    <<: *defaults
    image: prom/prometheus:v3.5.0
    command: ["--config.file=/etc/prometheus/prometheus.yml", "--storage.tsdb.path=/prometheus",
              "--storage.tsdb.retention.time=7d", "--web.enable-lifecycle"]
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./alerts.yml:/etc/prometheus/alerts.yml:ro
      - prometheus-data:/prometheus
    ports: ["127.0.0.1:9090:9090"]
    cap_drop: [ALL]
    read_only: true
    deploy: { resources: { limits: { cpus: "0.5", memory: 512m } } }

  node-exporter:
    <<: *defaults
    image: prom/node-exporter:v1.9.1
    command: ["--path.rootfs=/host"]
    volumes: ["/:/host:ro,rslave"]
    cap_drop: [ALL]
    read_only: true
    deploy: { resources: { limits: { cpus: "0.2", memory: 64m } } }

  cadvisor:
    <<: *defaults
    image: ghcr.io/google/cadvisor:${CADVISOR_VERSION:?set CADVISOR_VERSION in .env}
    # EXCEPTION (documented): cAdvisor reads every container's cgroups, the Docker API and kernel OOM
    # messages. It runs privileged, publishes no port, and only Prometheus on this network can reach it.
    privileged: true
    devices: ["/dev/kmsg"]
    command: ["--docker_only=true", "--housekeeping_interval=15s", "--store_container_labels=false",
              "--disable_metrics=percpu,sched,tcp,udp,referenced_memory,cpu_topology,resctrl"]
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
      - /var/lib/containerd/:/var/lib/containerd:ro
      - /dev/disk/:/dev/disk:ro
    deploy: { resources: { limits: { cpus: "0.5", memory: 256m } } }

  grafana:
    <<: *defaults
    image: grafana/grafana:12.0.2
    user: "472:1000"            # grafana's uid; group 1000 (ubuntu) so it can read the 640 password file
    environment:
      GF_SECURITY_ADMIN_PASSWORD__FILE: /run/secrets/grafana_admin
      GF_USERS_ALLOW_SIGN_UP: "false"
      GF_ANALYTICS_REPORTING_ENABLED: "false"
      GF_ANALYTICS_CHECK_FOR_UPDATES: "false"
    secrets: [grafana_admin]
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - ./grafana/dashboards:/etc/grafana/dashboards:ro
    ports: ["127.0.0.1:3000:3000"]
    cap_drop: [ALL]
    depends_on: [prometheus]
    deploy: { resources: { limits: { cpus: "0.5", memory: 256m } } }

volumes:
  prometheus-data: {}
  grafana-data: {}

secrets:
  grafana_admin:
    file: ./grafana-admin.password
EOF
```

</details>

**🔍 What the file does**

| Service | Measures | Note |
|---|---|---|
| **cAdvisor** | Per container: CPU, throttling, memory, OOM events, network | Needs host access → `privileged` — the **one** documented exception; no published port |
| **node-exporter** | The host: CPU, memory, **filesystem free space** | Reads the host root **read-only** under `/host` |
| **Prometheus** | Scrapes both every 15 s, stores 7 days, evaluates alerts | Loopback port only |
| **Grafana** | Dashboards | Admin password from a file (not an environment variable), sign-up off |

> 🏢 **Production note:** a privileged monitoring agent is normal — and it is exactly what an attacker
> would want. Keep the list of such exceptions short and written down, pin them by version (or digest),
> and give them no network exposure. The Lab 07-01 audit will flag cAdvisor as `HIGH` — correctly.

### Step 4 — Prometheus Scrapes and Alert Rules

<details>
<summary>👉 <b>Click to view</b> — create <code>monitoring/prometheus.yml</code> and <code>monitoring/alerts.yml</code></summary>

```bash
cat > "$WORK/monitoring/prometheus.yml" <<'EOF'
global:
  scrape_interval: 15s
  evaluation_interval: 15s
rule_files: ["/etc/prometheus/alerts.yml"]
scrape_configs:
  - job_name: prometheus
    static_configs: [{ targets: ["localhost:9090"] }]
  - job_name: node
    static_configs: [{ targets: ["node-exporter:9100"] }]
  - job_name: cadvisor
    static_configs: [{ targets: ["cadvisor:8080"] }]
EOF

cat > "$WORK/monitoring/alerts.yml" <<'EOF'
groups:
  - name: orbit-bazaar-host
    rules:
      - alert: ScrapeTargetDown
        expr: up == 0
        for: 1m
        labels: { severity: critical }
        annotations: { summary: "Prometheus cannot scrape {{ $labels.job }}" }

      - alert: AppContainerMissing
        expr: count(container_last_seen{name=~"orbit-bazaar-prod-.+"}) < 6 or absent(container_last_seen{name=~"orbit-bazaar-prod-.+"})
        for: 1m
        labels: { severity: critical }
        annotations: { summary: "Fewer than 6 orbit-bazaar-prod containers are running" }

      - alert: ContainerMemoryNearLimit
        expr: container_memory_working_set_bytes{name=~"orbit-bazaar-prod-.+"} / (container_spec_memory_limit_bytes{name=~"orbit-bazaar-prod-.+"} > 0) > 0.85
        for: 30s
        labels: { severity: warning }
        annotations: { summary: "{{ $labels.name }} uses {{ $value | humanizePercentage }} of its memory limit" }

      - alert: ContainerOOMKill
        expr: increase(container_oom_events_total{name=~"orbit-bazaar-prod-.+"}[5m]) > 0
        labels: { severity: critical }
        annotations: { summary: "The kernel OOM-killed a process in {{ $labels.name }}" }

      - alert: ContainerCPUThrottled
        expr: rate(container_cpu_cfs_throttled_periods_total{name=~"orbit-bazaar-prod-.+"}[2m]) / rate(container_cpu_cfs_periods_total{name=~"orbit-bazaar-prod-.+"}[2m]) > 0.5
        for: 1m
        labels: { severity: warning }
        annotations: { summary: "{{ $labels.name }} is CPU-throttled in {{ $value | humanizePercentage }} of periods" }

      - alert: DiskWillFillWithin1h
        expr: predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[10m], 3600) < 0
        for: 2m
        labels: { severity: critical }
        annotations: { summary: "Root filesystem will be full within an hour at the current rate" }
EOF
```

</details>

**🔍 What the rules mean**

| Alert | Catches | Why this expression |
|---|---|---|
| `ScrapeTargetDown` | The monitoring itself is broken | `up` is 0 when a scrape fails — watch the watchers |
| `AppContainerMissing` | A service stopped and did not come back | Counts containers cAdvisor sees; a stopped container disappears |
| `ContainerMemoryNearLimit` | Heading for the OOM killer | Working set ÷ limit; `> 0` skips containers without a limit |
| `ContainerOOMKill` | A process was killed for memory — even if the container stays "Up" | The kernel's OOM event counter |
| `ContainerCPUThrottled` | Slow, not broken: the CPU limit is the bottleneck | Share of scheduling periods in which the container was throttled |
| `DiskWillFillWithin1h` | Logs or data growing fast | `predict_linear` extrapolates the last 10 minutes |

### Step 5 — Grafana: Data Source and Dashboard

<details>
<summary>👉 <b>Click to view</b> — create the Grafana provisioning files and the dashboard</summary>

```bash
cat > "$WORK/monitoring/grafana/provisioning/datasources/prometheus.yaml" <<'EOF'
apiVersion: 1
datasources:
  - name: Prometheus
    uid: prom
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
EOF
cat > "$WORK/monitoring/grafana/provisioning/dashboards/orbit-bazaar.yaml" <<'EOF'
apiVersion: 1
providers:
  - name: orbit-bazaar
    folder: Orbit Bazaar
    type: file
    options: { path: /etc/grafana/dashboards }
EOF
python3 - "$WORK/monitoring/grafana/dashboards/orbit-bazaar-host.json" <<'EOF'
import json, sys
SEL = 'name=~"orbit-bazaar-prod-.+"'
ds = {"type": "prometheus", "uid": "prom"}
def panel(i, title, expr, unit, x, y, kind="timeseries", legend="{{name}}"):
    return {"id": i, "type": kind, "title": title, "datasource": ds, "gridPos": {"x": x, "y": y, "w": 12, "h": 8},
            "targets": [{"refId": "A", "datasource": ds, "expr": expr, "legendFormat": legend}],
            "fieldConfig": {"defaults": {"unit": unit}, "overrides": []}}
panels = [
  panel(1, "CPU (cores) per container", f'sum by (name) (rate(container_cpu_usage_seconds_total{{{SEL}}}[1m]))', "none", 0, 0),
  panel(2, "Memory — share of limit", f'container_memory_working_set_bytes{{{SEL}}} / (container_spec_memory_limit_bytes{{{SEL}}} > 0)', "percentunit", 12, 0),
  panel(3, "CPU throttling — share of periods", f'rate(container_cpu_cfs_throttled_periods_total{{{SEL}}}[1m]) / rate(container_cpu_cfs_periods_total{{{SEL}}}[1m])', "percentunit", 0, 8),
  panel(4, "OOM kills (last 5 min)", f'increase(container_oom_events_total{{{SEL}}}[5m])', "none", 12, 8),
  panel(5, "Root filesystem — free", 'node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}', "percentunit", 0, 16, legend="free"),
  panel(6, "orbit-bazaar-prod containers running", f'count(container_last_seen{{{SEL}}})', "none", 12, 16, kind="stat", legend="containers"),
]
json.dump({"uid": "ob-host", "title": "Orbit Bazaar — production host", "tags": ["orbit-bazaar"], "schemaVersion": 39,
           "time": {"from": "now-30m", "to": "now"}, "refresh": "10s", "panels": panels}, open(sys.argv[1], "w"), indent=1)
print("dashboard written:", len(panels), "panels")
EOF
find "$WORK/monitoring" -type f | sort
```

</details>

**🔍 What the files do:** Grafana **provisioning** creates the data source and loads the dashboard from
files at start-up — nothing is clicked together by hand, so a rebuilt host gets the same dashboard. The
Python snippet writes the dashboard JSON with six panels that match the six alerts.

### Step 6 — Ship the Ops Kit and Start Monitoring

<details>
<summary>👉 <b>Click to view</b> — create <code>bin/gameday.sh</code> (used in Part C — shipped now)</summary>

```bash
cat > "$WORK/bin/gameday.sh" <<'GAMEDAY_SH'
#!/usr/bin/env bash
# Orbit Bazaar game day — inject production faults on purpose.   Run with sudo on the host.
#   gameday.sh list | cpu | leak | redis | logs | mystery [n] | stop
set -u
P=orbit-bazaar-prod; D=/var/lib/ob-gameday; LOG=$D/gameday.log
[ "$(id -u)" = 0 ] || { echo "run with sudo"; exit 1; }
mkdir -p "$D" && chmod 700 "$D"
cid() { docker ps -q --filter label=com.docker.compose.project=$P --filter label=com.docker.compose.service="$1"; }
log() { echo "$(date -Is) $*" >> "$LOG"; }
inject() {
  case "$1" in
    cpu)   for _ in 1 2; do docker exec -d "$(cid catalog-api)" python -c "while True: pass"; done ;;
    leak)  nohup bash -c "for i in \$(seq 20); do docker exec \$(docker ps -q --filter label=com.docker.compose.service=notifier-worker) \
             node -e 'const a=[]; setInterval(() => a.push(Buffer.alloc(2e6, 1)), 500)'; sleep 10; done # ob-gameday-loop" >/dev/null 2>&1 & ;;
    redis) docker stop "$(cid redis)" >/dev/null ;;
    logs)  docker run -d --name ob-chatty --label app=orbit-bazaar --log-opt max-size=4g --log-opt max-file=1 \
             redis:7.4-alpine sh -c 'while :; do yes "WARN order-sync: seller feed timeout, retrying immediately" | head -n 200000; done' >/dev/null ;;
    *)     echo "unknown fault: $1"; return 1 ;;
  esac
}
case "${1:-list}" in
  list)  echo "faults: cpu (catalog-api burns CPU) · leak (notifier-worker leaks memory) · redis (redis stops) · logs (a chatty container)"
         echo "usage:  sudo gameday.sh <fault> | mystery [n] | stop" ;;
  cpu|leak|redis|logs) inject "$1" && log "start $1" && echo "fault '$1' injected — go and find it" ;;
  mystery)
         n="${2:-2}"; picks=$(printf '%s\n' cpu leak redis logs | shuf -n "$n")
         for f in $picks; do inject "$f"; echo "$(date -Is) $f" >> "$D/answers"; log "start mystery"; sleep 20; done
         echo "$n mystery fault(s) injected. Do not read $D — that is the answer key." ;;
  stop)  pkill -f ob-gameday-loop 2>/dev/null; docker rm -f ob-chatty >/dev/null 2>&1
         docker restart "$(cid catalog-api)" "$(cid notifier-worker)" >/dev/null 2>&1
         cd /opt/orbit-bazaar/current && docker compose -p $P --env-file prod.env -f compose.yaml -f compose.prod.yaml \
           -f compose.secure.yaml -f compose.digests.yaml up -d --wait --wait-timeout 180 >/dev/null 2>&1
         log "stop all"; echo "all faults removed"; docker compose -p $P ps --format 'table {{.Service}}\t{{.Status}}' ;;
  *)     echo "unknown command: $1"; exit 1 ;;
esac
GAMEDAY_SH
chmod +x "$WORK/bin/gameday.sh"
```

</details>

```bash
cd "$WORK" && tar -czf ops-kit.tar.gz bin monitoring && tar -tzf ops-kit.tar.gz | head -20
aws s3 cp --only-show-errors ops-kit.tar.gz "s3://$BUCKET/bootstrap/ops-kit.tar.gz" && echo uploaded
aws ssm start-session --region "$AWS_REGION" --target "$IID"
```

On the **server**:

```bash
sudo -iu ubuntu
export AWS_REGION=ap-south-1; B="ob-releases-$(aws sts get-caller-identity --query Account --output text)-$AWS_REGION"
aws s3 cp --region "$AWS_REGION" --only-show-errors "s3://$B/bootstrap/ops-kit.tar.gz" - | tar -xz -C /opt/orbit-bazaar
chmod 755 /opt/orbit-bazaar/bin/*.sh
cd /opt/orbit-bazaar/monitoring
( umask 027; openssl rand -hex 12 > grafana-admin.password )
docker compose up -d && sleep 20 && docker compose ps --format 'table {{.Service}}\t{{.Status}}'
curl -s http://127.0.0.1:9090/api/v1/targets | python3 -c 'import sys,json; [print(t["labels"]["job"], t["health"]) for t in json.load(sys.stdin)["data"]["activeTargets"]]'
curl -s http://127.0.0.1:9090/api/v1/rules | python3 -c 'import sys,json; print(sum(len(g["rules"]) for g in json.load(sys.stdin)["data"]["groups"]), "alert rules loaded")'
sudo /opt/orbit-bazaar/bin/ob-status.sh
cat grafana-admin.password
```

**🔍 What the commands do:** the ops kit lands in `/opt/orbit-bazaar/{bin,monitoring}`. The Grafana
password is generated **on the server** with mode 640 (readable by group `ubuntu` — the `user: "472:1000"`
line). The two `curl` lines ask Prometheus whether all three targets are `up` and how many rules it loaded.

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| Monitoring | `cadvisor`, `grafana`, `node-exporter`, `prometheus` all `Up` |
| Targets | `prometheus up`, `node up`, `cadvisor up` |
| Rules | `6 alert rules loaded` |
| Status | `ob-status.sh` prints every section and ends with `══ end`; *unknown containers*: `none` (`ob-monitoring-*` is a known project) |

Keep this session open — note the Grafana password.

### Step 7 — Open the Dashboard

Two new **laptop** terminals (`export IID=$(cat ~/labs/lab-08-01/instance-id.txt)` in each):

```bash
aws ssm start-session --region ap-south-1 --target "$IID" --document-name AWS-StartPortForwardingSession --parameters '{"portNumber":["3000"],"localPortNumber":["13000"]}'
```

```bash
aws ssm start-session --region ap-south-1 --target "$IID" --document-name AWS-StartPortForwardingSession --parameters '{"portNumber":["9090"],"localPortNumber":["19090"]}'
```

Open **http://localhost:13000** (user `admin`, the password from Step 6) → Dashboards → Orbit Bazaar →
**Orbit Bazaar — production host**. Open **http://localhost:19090/alerts** for Prometheus' alert list.

✅ **Checkpoint:** six panels with data; the stat panel shows **6**; all six alerts are *Inactive* (green).
Tickets DKR-805 and DKR-806 are done.

---

## Part C — Game Day  ·  ~40 min

> 🎫 **Ticket DKR-807 · from the engineering manager:** "Before the sale, every engineer handles each of
> the four classic failures once — with the dashboard, the alerts and the toolbox. Write down how you
> found each one: that becomes our runbook."

### How to play

For each fault: **inject** it on the server, then **detect** it (which alert, which panel, which command
showed it first?), **diagnose** the cause, **fix** it, and note the time from injection to fix. Use
`ob-status.sh` first every time. Record each in `gameday-notes.md` on the laptop:

```text
## FAULT: <cpu | leak | redis | logs>
- Injected at / fixed at:
- First signal (alert / panel / command):
- Evidence (commands and the line that proved it):
- Cause:
- Fix:
- What would prevent it in production:
```

Inject one at a time — wait until it is fixed before the next:

```bash
sudo /opt/orbit-bazaar/bin/gameday.sh list
sudo /opt/orbit-bazaar/bin/gameday.sh cpu      # then: leak, redis, logs
```

<details>
<summary>💡 <b>Click to view</b> — hints for each fault (try without them first)</summary>

| Fault | Where it shows | How to fix it properly |
|---|---|---|
| `cpu` | `docker stats`: catalog-api at ~50% (its limit is 0.5 CPU); throttling panel near 100%; `ContainerCPUThrottled` after a minute. `docker top <container>` lists extra `python -c` processes | Find the processes (`docker top`), restart the container; in real life roll back the release that introduced the busy loop |
| `leak` | Memory panel for notifier-worker climbs to 100% and drops — again and again; `ContainerOOMKill`; `docker events --filter event=oom`; `sudo dmesg \| grep -i oom` names the killed `node` process. The container stays **Up**, `OOMKilled=false` — only an extra process dies | Find what starts the process (`ps -ef \| grep "docker exec"` on the host), stop it. Lesson: OOM kills inside a container are invisible without metrics or events |
| `redis` | `AppContainerMissing`; stat panel **5**; notifier-worker turns **unhealthy** (heartbeat stops); orders return `"eventPublished":false`; `docker ps -a` shows redis `Exited (0)` | `docker compose … up -d` from `/opt/orbit-bazaar/current` (or `deploy.sh` with the current version). Why did `restart: unless-stopped` not bring it back? |
| `logs` | `DiskWillFillWithin1h`; disk panel falling; `ob-status.sh` shows an **unknown container** `ob-chatty` and a log file of hundreds of MB; `docker inspect … LogConfig` shows `max-size=4g` | Remove the container (the log goes with it). Lesson: `--log-opt` on one container **overrides** the safe defaults in `daemon.json` |

</details>

When all four are done:

```bash
sudo /opt/orbit-bazaar/bin/gameday.sh stop
sudo /opt/orbit-bazaar/bin/ob-status.sh
```

✅ **Checkpoint:** `gameday-notes.md` has four `## FAULT:` sections; after `stop` all six services are healthy,
no unknown containers, and the alerts are green again within about five minutes. Ticket DKR-807 is done.

---

## Part D — Keeping the Host Clean  ·  ~10 min

> 🎫 **Ticket DKR-808 · from the platform lead:** "Disks fill up slowly too — with old images and
> releases. Agree a clean-up rule that never deletes what a rollback needs."

On the **server**:

```bash
docker system df
docker image ls --format 'table {{.Repository}}\t{{.Tag}}\t{{.Size}}\t{{.CreatedSince}}' | head -15
ls -1t /opt/orbit-bazaar/releases
# Keep the 3 newest releases on disk (current is always among them after a deploy):
ls -1t /opt/orbit-bazaar/releases | tail -n +4 | sed 's|^|/opt/orbit-bazaar/releases/|' | xargs -r rm -rf
# Remove images no container uses that are older than 3 days:
docker image prune -a -f --filter "until=72h" | tail -1
docker builder prune -f --filter "until=72h" | tail -1
docker system df
```

**🔍 What the commands do:** `system df` shows images, containers, volumes and build cache, and how much
is **reclaimable**. `image prune -a` removes every image **not used by a container** — including the
images of the previous release. That is acceptable **only because** ECR keeps them (lifecycle rule: newest
10) and `deploy.sh` pulls what is missing — a rollback then takes a little longer, but still works. Never
run `docker volume prune` on a production host: an unattached volume may be the only copy of data.

✅ **Checkpoint:** at most three release folders; reclaimable space reduced. Ticket DKR-808 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it

Part C **is** this lab's break-it — four real faults with their write-up. Nothing more to break here.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Run on the **laptop**.

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/verify.sh" <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 08-02 — auto-checks (100 points). Saves $WORK/verify-result.txt
set -u
WORK="${WORK:-$HOME/labs/lab-08-02}"; AWS_REGION="${AWS_REGION:-ap-south-1}"
IID=$(cat "$HOME/labs/lab-08-01/instance-id.txt" 2>/dev/null)
SCORE=0; MAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; MAX=$((MAX + pts))
  if "$fn" >/dev/null 2>&1; then SCORE=$((SCORE + pts)); line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
remote() {
  local id; id=$(aws ssm send-command --region "$AWS_REGION" --instance-ids "$IID" --document-name AWS-RunShellScript \
    --parameters "$(python3 -c 'import json,sys; print(json.dumps({"commands":[sys.argv[1]]}))' "$1")" --query Command.CommandId --output text) || return 1
  aws ssm wait command-executed --region "$AWS_REGION" --command-id "$id" --instance-id "$IID" 2>/dev/null
  aws ssm get-command-invocation --region "$AWS_REGION" --command-id "$id" --instance-id "$IID" --query StandardOutputContent --output text
}
c_mon()    { [ "$(remote "docker ps --filter label=com.docker.compose.project=ob-monitoring --format '{{.Names}}' | wc -l")" -ge 4 ]; }
c_targets(){ [ "$(remote "curl -s http://127.0.0.1:9090/api/v1/targets | python3 -c 'import sys,json; print(sum(t[\"health\"]==\"up\" for t in json.load(sys.stdin)[\"data\"][\"activeTargets\"]))'")" -ge 3 ]; }
c_rules()  { [ "$(remote "curl -s http://127.0.0.1:9090/api/v1/rules | python3 -c 'import sys,json; print(sum(len(g[\"rules\"]) for g in json.load(sys.stdin)[\"data\"][\"groups\"]))'")" -ge 6 ]; }
c_grafana(){ remote "curl -s -u admin:\$(cat /opt/orbit-bazaar/monitoring/grafana-admin.password) 'http://127.0.0.1:3000/api/search?query=Orbit'" | grep -q '"uid":"ob-host"'; }
c_status() { remote "/opt/orbit-bazaar/bin/ob-status.sh" | grep -q '══ end'; }
c_game()   { r=$(remote "cat /var/lib/ob-gameday/gameday.log"); for f in cpu leak redis logs; do echo "$r" | grep -q "start $f" || return 1; done; echo "$r" | grep -q 'stop all'; }
c_clean()  { r=$(remote "docker ps -a --format '{{.Names}}' | grep -c '^ob-chatty\$'; pgrep -fc ob-gameday-loop; docker ps --filter label=com.docker.compose.project=orbit-bazaar-prod --format '{{.Status}}' | grep -c '(healthy)'")
             [ "$(echo "$r" | sed -n 1p)" = 0 ] && [ "$(echo "$r" | sed -n 2p)" = 0 ] && [ "$(echo "$r" | sed -n 3p)" -ge 6 ]; }
c_logcfg() { [ "$(remote "for c in \$(docker ps -q); do docker inspect --format '{{index .HostConfig.LogConfig.Config \"max-size\"}}' \$c; done | grep -vc '^10m\$'")" = 0 ]; }
c_notes()  { f="$WORK/gameday-notes.md"; [ -s "$f" ] && for x in cpu leak redis logs; do grep -qiE "^## FAULT: *$x" "$f" || return 1; done; }

line "Lab 08-02 · verify.sh · $(date '+%Y-%m-%d %H:%M') · user: ${USER:-$(id -un)} · instance: ${IID:-none}"
line "──────────────────────────────────────────────────────────────────────"
check 15 "ob-monitoring: four containers running"               "Step 6" c_mon
check 15 "Prometheus: all three targets up"                     "Steps 4, 6" c_targets
check 10 "Six alert rules loaded"                               "Step 4" c_rules
check 10 "Grafana dashboard provisioned (uid ob-host)"          "Step 5" c_grafana
check 10 "ob-status.sh installed and runs"                      "Steps 2, 6" c_status
check 10 "Game day: all four faults injected, then stopped"     "Part C" c_game
check 15 "Host clean: no ob-chatty, no loops, six healthy"      "gameday.sh stop" c_clean
check 5  "Every running container has 10m log rotation"         "ob-chatty must be gone" c_logcfg
check 10 "gameday-notes.md has the four FAULT sections"         "Part C template" c_notes
line "──────────────────────────────────────────────────────────────────────"
line "Score: $SCORE/$MAX"
if [ "$SCORE" -ge 70 ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
printf '%s' "$OUT" > "$WORK/verify-result.txt"; echo "Saved to $WORK/verify-result.txt"
VERIFY_SH
chmod +x "$WORK/verify.sh"
```

</details>

```bash
cd "$WORK" && ./verify.sh
```

| Check | Points |
|---|---|
| Monitoring stack, targets, rules, dashboard | 50 |
| Status script | 10 |
| Game day done and cleaned up | 30 |
| Notes | 10 |
| **Pass mark** | **70 / 100** |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

`verify-result.txt`, `gameday-notes.md`, the ops kit (`bin/`, `monitoring/` without the password), and
screenshots: the Grafana dashboard during the `leak` fault, and Prometheus `/alerts` with at least one alert
**Firing**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~20 min)

### E1 — Logs Off the Host: CloudWatch with the `awslogs` Driver

If the server dies, its logs die with it. Send them to CloudWatch Logs instead:

1. Add to the instance role: `logs:CreateLogStream`, `logs:PutLogEvents` on `arn:aws:logs:<region>:<account>:log-group:/orbit-bazaar/prod:*`; create the log group with a retention of 14 days.
2. In `compose.prod.yaml`, change the `x-logging` anchor to:

```yaml
x-logging: &logging
  driver: awslogs
  options:
    awslogs-region: ap-south-1
    awslogs-group: /orbit-bazaar/prod
    tag: "{{.Name}}"
    mode: non-blocking
    max-buffer-size: 4m
```

Discuss: `mode: non-blocking` vs the default blocking mode — what happens to the app when CloudWatch is
slow? Can `docker logs` still read these logs (dual logging)? What does this cost per GB?

### E2 — Who Gets Woken Up?

Prometheus *evaluates* alerts; **Alertmanager** routes them (Slack, email, PagerDuty), groups, silences
and de-duplicates them. Sketch the routing: which of the six alerts page someone at night, which wait for
office hours, and which should never exist without a runbook link?

### E3 — Health Is Not Readiness

`AppContainerMissing` counts containers. Design a **black-box** check instead: an external probe
(CloudWatch Synthetics, or a `blackbox_exporter`) that places a test order through the storefront every
minute. What does it catch that container metrics never will?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `CADVISOR_VERSION` is empty | GitHub API rate limit (60 requests/hour per IP) | Set it by hand from the cAdvisor releases page, without the leading `v` |
| `ghcr.io/google/cadvisor:…: not found` | Tag format differs for that release | Try the tag with a leading `v`; check the release notes |
| cAdvisor running, but no `name=` labels / target down | Old cAdvisor without containerd image-store support, or a missing mount | Use a recent release; keep the `/var/lib/containerd` and `/var/run` mounts |
| Grafana restarts: `permission denied … grafana_admin` | Password file not group-readable, or not owned by group 1000 | `chmod 640 grafana-admin.password`; created as `ubuntu` |
| Prometheus: `opening storage failed: permission denied` | Volume created by an earlier run with another user | `docker compose down -v` in `monitoring/` (only the metrics history is lost) |
| Dashboard empty | Data source UID mismatch or Prometheus not ready | Datasource UID must be `prom`; wait 30 s and refresh |
| `gameday.sh: run with sudo` | Needs root for `/var/lib/ob-gameday` | `sudo /opt/orbit-bazaar/bin/gameday.sh …` |
| `leak` produces no OOM | notifier-worker already restarted, or limit changed | Check `docker stats` limit is `128MiB`; run `leak` again |
| Alerts stay *Pending* | `for:` duration not reached yet | Wait — a pending alert has met the condition but not for long enough |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup — Full Teardown of Chapter 8

Do this **after Assignment 08 is marked** (it uses the same account and scripts). Run on the **laptop**:

<details>
<summary>👉 <b>Click to view</b> — create <code>teardown.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/teardown.sh" <<'TEARDOWN_SH'
#!/usr/bin/env bash
# Deletes every AWS resource of Chapters 7–8 for Orbit Bazaar. Asks once before starting.
set -u
R="${AWS_REGION:-ap-south-1}"; A=$(aws sts get-caller-identity --query Account --output text); B="ob-releases-$A-$R"
read -r -p "Delete the Orbit Bazaar host, role, bucket, parameter and ECR repositories in $A/$R? Type yes: " ok; [ "$ok" = yes ] || exit 1
for i in $(aws ec2 describe-instances --region "$R" --filters Name=tag:Name,Values=ob-docker-host Name=instance-state-name,Values=pending,running,stopping,stopped --query 'Reservations[].Instances[].InstanceId' --output text); do
  aws ec2 terminate-instances --region "$R" --instance-ids "$i" >/dev/null && echo "terminating $i" && aws ec2 wait instance-terminated --region "$R" --instance-ids "$i"
done
SG=$(aws ec2 describe-security-groups --region "$R" --filters Name=group-name,Values=ob-docker-host-sg --query 'SecurityGroups[0].GroupId' --output text)
[ "$SG" != None ] && aws ec2 delete-security-group --region "$R" --group-id "$SG" && echo "deleted $SG"
aws iam remove-role-from-instance-profile --instance-profile-name ob-docker-host-profile --role-name ob-docker-host-role 2>/dev/null
aws iam delete-instance-profile --instance-profile-name ob-docker-host-profile 2>/dev/null && echo "deleted instance profile"
aws iam delete-role-policy --role-name ob-docker-host-role --policy-name ob-release-read 2>/dev/null
for p in AmazonSSMManagedInstanceCore AmazonEC2ContainerRegistryReadOnly; do aws iam detach-role-policy --role-name ob-docker-host-role --policy-arn "arn:aws:iam::aws:policy/$p" 2>/dev/null; done
aws iam delete-role --role-name ob-docker-host-role 2>/dev/null && echo "deleted role"
aws s3 rm "s3://$B" --recursive --only-show-errors 2>/dev/null; aws s3api delete-bucket --bucket "$B" --region "$R" 2>/dev/null && echo "deleted bucket $B"
aws ssm delete-parameter --region "$R" --name /orbit-bazaar/prod/db_password 2>/dev/null && echo "deleted parameter"
for s in catalog-api orders-api notifier-worker storefront; do
  aws ecr delete-repository --region "$R" --repository-name "ob/$s" --force >/dev/null 2>&1 && echo "deleted ECR ob/$s"
done
echo "Teardown finished. Check the EC2 console's Volumes and the Billing page tomorrow."
TEARDOWN_SH
chmod +x "$WORK/teardown.sh"
```

</details>

```bash
cd "$WORK" && ./teardown.sh
```

✅ **Checkpoint:** every line says `terminating`/`deleted`; `aws ec2 describe-instances --filters Name=tag:Name,Values=ob-docker-host --query 'Reservations[].Instances[].State.Name' --output text` shows `terminated`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- First look in a fixed order: `ps` → `stats` → `events` → `logs` → `inspect` (health, restarts, OOM).
- "Up" is not "fine": unhealthy, throttled, OOM-killed processes and log floods all hide behind "Up".
- cAdvisor + node-exporter + Prometheus + Grafana give per-container history and alerts on one host.
- Alert on symptoms you can act on: missing containers, memory near limit, OOM kills, throttling, disk trend.
- Privileged monitoring agents are a documented exception — not a habit.
- Per-container `--log-opt` overrides `daemon.json`; find unknown containers fast.
- Clean up images and releases by rule, and only because the registry keeps what a rollback needs.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

- Ship logs and metrics **off** the host; a dead host must not take its evidence with it.
- Every alert has an owner, a severity and a runbook link; delete alerts nobody acts on.
- Run game days regularly — especially after big changes and before peak events.
- Keep monitoring itself monitored (`ScrapeTargetDown`, and an external "dead man's switch").
- Schedule clean-up (a systemd timer) with conservative filters; never prune volumes automatically.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| Alertmanager | Routes, groups and silences alerts | Needs Slack/email integration | Architect Extension E2 |
| Central logging (CloudWatch, Loki, ELK) | Searchable logs across hosts | Extra services and cost | Architect Extension E1 |
| Tracing (OpenTelemetry) | Follows one request across services | Needs application changes | — |
| Managed monitoring (CloudWatch Container Insights, Amazon Managed Prometheus/Grafana) | Same ideas, operated by AWS | AWS-specific, cost | — |
| Fleet monitoring | Many hosts, service discovery | One host in this course | Kubernetes program |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [docker container stats](https://docs.docker.com/reference/cli/docker/container/stats/) · [docker system events](https://docs.docker.com/reference/cli/docker/system/events/) · [docker system df](https://docs.docker.com/reference/cli/docker/system/df/) · [Prune unused objects](https://docs.docker.com/engine/manage-resources/pruning/)
- [Configure logging drivers](https://docs.docker.com/engine/logging/configure/) · [awslogs driver](https://docs.docker.com/engine/logging/drivers/awslogs/)
- [cAdvisor — running and Prometheus metrics](https://github.com/google/cadvisor/blob/master/docs/storage/prometheus.md)
- [Prometheus — alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) · [node_exporter](https://github.com/prometheus/node_exporter)
- [Grafana — provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/) · [Configure a Grafana Docker image](https://grafana.com/docs/grafana/latest/setup-grafana/configure-docker/)
