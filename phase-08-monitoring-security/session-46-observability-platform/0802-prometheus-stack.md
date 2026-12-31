# 0802 — Prometheus, Grafana and Alertmanager with kube-prometheus-stack

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 8 · Monitoring, Logging & Security | 46 · Observability and the platform | ⭐ Core 50 min · 🚀 Stretch 15 min | 🟢 Nothing extra: it runs on the cluster from 0801 (plus an 8 GiB disk, about US$0.02 a day) | Helm 4, kube-prometheus-stack 96.9.5, Prometheus, Grafana, Alertmanager, PromQL |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

**Monitoring** answers "is it working, and how well?" with numbers over time. On Kubernetes, the standard way to get it is
**kube-prometheus-stack**: one Helm chart that installs a whole monitoring system, wired together and with useful defaults.

| Part | What it does | You'll reach it at |
|---|---|---|
| **Prometheus Operator** | Watches custom resources (`ServiceMonitor`, `PrometheusRule`, …) and turns them into Prometheus configuration | (runs in the background) |
| **Prometheus** | **Scrapes** every target every 30 s, stores the samples as **time series**, evaluates rules | http://localhost:9090 |
| **Alertmanager** | Receives firing alerts, groups them and sends notifications (Slack in lab 0805) | http://localhost:9093 |
| **Grafana** | Dashboards over Prometheus (and later Elasticsearch) | http://localhost:3000 |
| **node-exporter** | One per node: CPU, memory, disk, network of the machine | a target |
| **kube-state-metrics** | The state of Kubernetes objects: pods, deployments, restarts, requests | a target |
| **kubelet / cAdvisor** | Per-container CPU, memory, throttling | a target |

```text
            ServiceMonitor / PodMonitor / Probe ──► Prometheus Operator ──► Prometheus config
                                                                               │
 node-exporter ×3 ─┐                                                           ▼
 kube-state-metrics ┼──── scrape every 30 s (pull, HTTP /metrics) ────► Prometheus ──rules──► Alertmanager ──► (Slack, 0805)
 kubelet/cAdvisor ─┤                                                    TSDB 3 days       ▲
 apiserver, CoreDNS┘                                                       │ PromQL        └── silences, grouping
 traefik (Fix-it) ─┘                                                       ▼
                                                                        Grafana dashboards
```

![kube-prometheus-stack in the monitoring namespace: the Prometheus Operator turns ServiceMonitors and PrometheusRules labelled release=kps into Prometheus configuration; Prometheus scrapes node-exporter, kube-state-metrics, the kubelet and cAdvisor, the API server, CoreDNS and Traefik every 30 seconds and keeps 3 days on an encrypted 8 GiB volume; rules send alerts to Alertmanager; Grafana reads Prometheus; you reach the three UIs only through kubectl port-forward](images/0802-prometheus-stack.svg)

| Idea | In one line |
|---|---|
| **Pull model** | Prometheus fetches `/metrics` from each target; a target that can't be fetched gets `up = 0`, itself a signal |
| **Time series** | A metric name + labels, e.g. `container_memory_working_set_bytes{namespace="shop", pod="shop-api-…"}`, with a value every scrape |
| **Four golden signals** | Latency, traffic, errors, saturation: what users feel (Google SRE) |
| **RED** (for services) | **R**ate, **E**rrors, **D**uration |
| **USE** (for resources) | **U**tilisation, **S**aturation, **E**rrors of CPU, memory, disk, network |

### Your scenario

> 🎫 **Ticket OB-8021 · from Meera:** "Install the standard monitoring stack, pinned and configured from Git. Nothing of it may be
> reachable from the internet. Then show me, in numbers, how the cluster is doing."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Install kube-prometheus-stack with Helm from a values file in Git, with a Grafana password that never touches Git
- Turn off scrapes that can't work on kops (scheduler, controller manager, etcd, kube-proxy) instead of living with false alerts
- Reach Prometheus, Grafana and Alertmanager through `kubectl port-forward` only
- Read targets and write PromQL: selectors, `rate()`, `sum by`, `topk`, ratios
- Explain how the operator selects `ServiceMonitor`s, and fix one it ignores

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Lab 0801 | `~/codekerdos/labs/k8s-resume.sh` (if paused), `~/codekerdos/labs/k8s-login.sh`, then `kubectl get nodes`: 3 `Ready` |
| Helm 4 | `helm version --short` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

The block checks the cluster, creates the `monitoring` namespace, adds the chart repository, puts the stack's values file into your
repository, and writes two helpers: `obs-ui.sh` (port-forwards) and `promq.sh` (PromQL from the terminal).

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0802
cat > ~/codekerdos/labs/0802/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0802 — Start here. Namespace monitoring, the Helm repository, observability/kps-values.yaml in ob-shop-k8s,
# ~/codekerdos/labs/obs-ui.sh and promq.sh. Safe to run again (it never overwrites your values file).
set -euo pipefail
W="$HOME/codekerdos/labs/0802"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
LABS="$HOME/codekerdos/labs"
[ -f "$LABS/k8s.env" ] || { echo "  ✖ $LABS/k8s.env not found → lab 0801, Step 0"; exit 1; }
. "$LABS/k8s.env"
command -v kubectl >/dev/null 2>&1 || { echo "  ✖ kubectl not found → lab 0801, Step 0"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "  ✖ kubectl can't reach the cluster → run ~/codekerdos/labs/k8s-login.sh (k8s-myip.sh if your IP changed)"; exit 1; }
ok "cluster reachable: $(kubectl get nodes --no-headers 2>/dev/null | grep -c ' Ready ') nodes Ready ($(kubectl version -o json 2>/dev/null | python3 -c 'import json,sys; print(json.load(sys.stdin)["serverVersion"]["gitVersion"])' 2>/dev/null))"
OWNER=$(echo "$GHUSER" | tr '[:upper:]' '[:lower:]'); IMG="ghcr.io/$OWNER/ob-shop-api"
R="$LABS/ob-shop-k8s"
if [ -d "$R/.git" ]; then git -C "$R" switch -q main && git -C "$R" pull -q --ff-only && ok "ob-shop-k8s updated"
else gh repo clone "$GHUSER/ob-shop-k8s" "$R" -- -q && ok "cloned $GHUSER/ob-shop-k8s"; fi
command -v helm >/dev/null 2>&1 || { echo "  ✖ helm not found → lab 0607, Step 1"; exit 1; }
kubectl create namespace monitoring --dry-run=client -o yaml | kubectl apply -f - >/dev/null
# node-exporter reads the host (hostNetwork, hostPID, hostPath): the namespace must allow it, and only this namespace.
kubectl label namespace monitoring pod-security.kubernetes.io/enforce=privileged pod-security.kubernetes.io/warn=baseline \
  app.kubernetes.io/part-of=observability --overwrite >/dev/null
ok "namespace monitoring (Pod Security: privileged for node-exporter, warnings at baseline)"
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts >/dev/null 2>&1 || true
helm repo update prometheus-community >/dev/null && ok "Helm repository prometheus-community"
mkdir -p "$R/observability" "$R/platform"
if [ ! -f "$R/observability/kps-values.yaml" ]; then
cat > "$R/observability/kps-values.yaml" <<'EOF'
# kube-prometheus-stack for the ob-k8s cluster (lab 0802). Chart pinned in the install command; only our changes are here.
# Nothing is exposed outside the cluster: Prometheus, Grafana and Alertmanager are reached with kubectl port-forward.
fullnameOverride: kps

# kops runs the scheduler, controller manager, etcd and kube-proxy bound to localhost on the nodes: Prometheus can't scrape them,
# and the chart's default alerts would fire forever ("KubeSchedulerDown"). Turn those scrapes off instead of living with noise.
kubeScheduler:
  enabled: false
kubeControllerManager:
  enabled: false
kubeEtcd:
  enabled: false
kubeProxy:
  enabled: false

defaultRules:
  rules:
    etcd: false
    kubeSchedulerAlerting: false
    kubeSchedulerRecording: false
    kubeControllerManager: false
    kubeProxy: false

prometheus:
  prometheusSpec:
    scrapeInterval: 30s
    evaluationInterval: 30s
    retention: 3d                  # labs only; production keeps 15–30 days locally and more in long-term storage
    retentionSize: 6GB
    resources:
      requests:
        cpu: 100m
        memory: 700Mi
      limits:
        memory: 1500Mi
    storageSpec:
      volumeClaimTemplate:
        spec:
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 8Gi
    # Only ServiceMonitors, PodMonitors, Probes and PrometheusRules labelled release: kps are loaded (the chart's default).

alertmanager:
  alertmanagerSpec:
    resources:
      requests:
        cpu: 10m
        memory: 32Mi
      limits:
        memory: 128Mi

grafana:
  admin:
    existingSecret: grafana-admin  # created with kubectl in lab 0802; the password is never in Git
    userKey: admin-user
    passwordKey: admin-password
  persistence:
    enabled: false                 # dashboards are code (ConfigMaps), so Grafana can be rebuilt at any time
  defaultDashboardsTimezone: browser
  grafana.ini:
    analytics:
      reporting_enabled: false
      check_for_updates: false
    users:
      allow_sign_up: false
    auth.anonymous:
      enabled: false
  sidecar:
    dashboards:
      enabled: true
      label: grafana_dashboard     # any ConfigMap with this label, in any namespace, becomes a dashboard
      searchNamespace: ALL
  resources:
    requests:
      cpu: 50m
      memory: 192Mi
    limits:
      memory: 512Mi

kube-state-metrics:
  resources:
    requests:
      cpu: 10m
      memory: 64Mi
    limits:
      memory: 192Mi

prometheus-node-exporter:
  resources:
    requests:
      cpu: 10m
      memory: 24Mi
    limits:
      memory: 64Mi

prometheusOperator:
  resources:
    requests:
      cpu: 20m
      memory: 64Mi
    limits:
      memory: 256Mi
EOF
  ok "observability/kps-values.yaml written"; else ok "observability/kps-values.yaml kept"; fi
L="$HOME/codekerdos/labs"
cat > "$L/obs-ui.sh" <<'EOF'
#!/usr/bin/env bash
# obs-ui.sh start|stop|status — port-forwards to the observability UIs on localhost. Nothing is exposed to the internet.
set -u
D="$HOME/codekerdos/labs/.pf"; mkdir -p "$D"
UIS="prometheus:monitoring:kps-prometheus:9090:9090 alertmanager:monitoring:kps-alertmanager:9093:9093 grafana:monitoring:kps-grafana:3000:80 kibana:logging:logs-kb-http:5601:5601 elasticsearch:logging:logs-es-http:9200:9200"
case "${1:-start}" in
start)
  for u in $UIS; do IFS=: read -r name ns svc lp rp <<< "$u"
    kubectl get svc "$svc" -n "$ns" >/dev/null 2>&1 || continue
    [ -f "$D/$name.pid" ] && kill -0 "$(cat "$D/$name.pid")" 2>/dev/null && { echo "✔ $name already on localhost:$lp"; continue; }
    nohup kubectl port-forward -n "$ns" "svc/$svc" "$lp:$rp" > "$D/$name.log" 2>&1 & echo $! > "$D/$name.pid"
    echo "✔ $name → http$( [ "$name" = kibana ] || [ "$name" = elasticsearch ] && echo s)://localhost:$lp"
  done
  echo "Grafana user admin, password: kubectl get secret grafana-admin -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d; echo" ;;
stop)
  for f in "$D"/*.pid; do [ -f "$f" ] && kill "$(cat "$f")" 2>/dev/null; rm -f "$f"; done; echo "✔ port-forwards stopped" ;;
status)
  for f in "$D"/*.pid; do [ -f "$f" ] && { kill -0 "$(cat "$f")" 2>/dev/null && echo "✔ $(basename "$f" .pid) running" || echo "✖ $(basename "$f" .pid) stopped"; }; done ;;
esac
EOF
cat > "$L/promq.sh" <<'EOF'
#!/usr/bin/env bash
# promq.sh '<PromQL>' — run an instant query against the cluster's Prometheus (through the API server) and print a table.
set -u
Q=$(python3 -c 'import sys, urllib.parse; print(urllib.parse.quote(sys.argv[1], safe=""))' "$1")
kubectl get --raw "/api/v1/namespaces/monitoring/services/kps-prometheus:http-web/proxy/api/v1/query?query=$Q" | python3 -c '
import json, sys
d = json.load(sys.stdin)
if d.get("status") != "success":
    sys.exit("✖ " + d.get("error", "query failed"))
r = d["data"]["result"]
if d["data"]["resultType"] == "scalar":
    print(r[1]); sys.exit()
if not r:
    print("(no data)")
for s in r[:25]:
    m = s["metric"]; name = m.pop("__name__", "")
    labels = ", ".join(f"{k}={v}" for k, v in sorted(m.items()))
    value = s["value"][1]
    print(f"{value:>14}  {name}{{{labels}}}")
if len(r) > 25:
    print(f"… {len(r) - 25} more series")'
EOF
chmod +x "$L/obs-ui.sh" "$L/promq.sh"; ok "obs-ui.sh and promq.sh"
echo "READY — next: Step 1"
START_SH
mv ~/codekerdos/labs/0802/start-lab.sh.tmp ~/codekerdos/labs/0802/start-lab.sh && chmod +x ~/codekerdos/labs/0802/start-lab.sh && ~/codekerdos/labs/0802/start-lab.sh
```

</details>

✅ **Checkpoint:** `✔` lines for GitHub, the cluster, `ob-shop-k8s`, the namespace, the repository, the values file and the two
helpers, then `READY`.

---

### ⭐ Step 1 — Read the Values, Then Install

Open the values file and read it **before** you install: everything that differs from the chart's defaults is in it, with a reason.

```bash
source ~/codekerdos/labs/p8-env.sh
less observability/kps-values.yaml
```

| Setting | Why |
|---|---|
| `fullnameOverride: kps` | Short names: `kps-prometheus`, `kps-grafana`, `kps-alertmanager` |
| `kubeScheduler`, `kubeControllerManager`, `kubeEtcd`, `kubeProxy`: `enabled: false` | kops binds them to `localhost` on the nodes; scraping them would fail and fire `…Down` alerts forever. **An alert that's always firing teaches people to ignore alerts** |
| `retention: 3d`, `retentionSize: 6GB`, an 8 GiB volume | Enough for the labs; the volume keeps data across pod restarts and pauses |
| `grafana.admin.existingSecret` | The admin password comes from a Secret you create now: it's never in Git, never in Helm's values |
| `grafana.persistence.enabled: false` | Dashboards are **code** (lab 0804), so Grafana's disk holds nothing you'd miss |
| `sidecar.dashboards.label: grafana_dashboard` | Any ConfigMap with this label becomes a dashboard |
| Requests and limits everywhere | So the scheduler can plan (lab 0801) and nothing can eat a node |

Create the Grafana password, then install, pinned:

```bash
source ~/codekerdos/labs/p8-env.sh
kubectl get secret grafana-admin -n monitoring >/dev/null 2>&1 || kubectl create secret generic grafana-admin -n monitoring \
  --from-literal=admin-user=admin --from-literal=admin-password="$(openssl rand -base64 18)"
helm upgrade --install kps prometheus-community/kube-prometheus-stack --version 96.9.5 \
  --namespace monitoring --values observability/kps-values.yaml --wait --timeout 10m
helm list -n monitoring
kubectl get pods -n monitoring
kubectl get crd | grep monitoring.coreos.com
git add observability/kps-values.yaml && git commit -qm "OB-8021: kube-prometheus-stack values (pinned chart 96.9.5)" && git push -q
```

✅ **Checkpoint:** `kps … deployed kube-prometheus-stack-96.9.5`; pods `prometheus-kps-prometheus-0` `2/2`,
`alertmanager-kps-alertmanager-0` `2/2`, `kps-grafana-…` `3/3`, `kps-operator-…`, `kps-kube-state-metrics-…` and three
`kps-prometheus-node-exporter-…` all `Running`; 10 CRDs ending in `monitoring.coreos.com` (`servicemonitors`, `prometheusrules`,
`probes`, …).

---

### ⭐ Step 2 — Open the Three UIs (localhost only)

```bash
~/codekerdos/labs/obs-ui.sh start
kubectl get secret grafana-admin -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

In your browser (WSL forwards `localhost` to Windows):

| URL | Look at |
|---|---|
| http://localhost:9090/targets | **Status → Target health**: every target, its last scrape, its error if any |
| http://localhost:9090/rules · /alerts | The chart's rules; `Watchdog` is **always** firing, on purpose (lab 0805 explains) |
| http://localhost:3000 | Sign in as `admin` with the password above → **Dashboards** → *Kubernetes / Compute Resources / Cluster*, *Node Exporter / Nodes* |
| http://localhost:9093 | Alertmanager: the `Watchdog` alert, grouped; silences |

```bash
~/codekerdos/labs/promq.sh 'count by (job) (up == 1)'
~/codekerdos/labs/promq.sh 'up == 0'
```

✅ **Checkpoint:** the Target health page shows every target `UP`; `count by (job)` lists about 8 jobs (`apiserver`, `coredns`,
`kubelet`, `node-exporter`, `kube-state-metrics`, `kps-prometheus`, `kps-alertmanager`, `kps-operator`, …); `up == 0` prints
`(no data)`.

> 🔐 The port-forwards bind to `127.0.0.1` on your laptop, through your 24-hour admin certificate. Nobody else can reach these UIs,
> and nothing about them is published on the cluster's load balancers.

---

### ⭐ Step 3 — PromQL in Ten Queries

Run each one in the Prometheus UI (**Query**, then **Graph**) or with `promq.sh`. Read the table: it's how you'll write every
dashboard and alert in this phase.

```bash
P=~/codekerdos/labs/promq.sh
$P 'up{job="node-exporter"}'
$P 'node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes'
$P 'sum by (namespace) (rate(container_cpu_usage_seconds_total{container!=""}[5m]))'
$P 'topk(5, sum by (namespace, pod) (container_memory_working_set_bytes{container!=""}))'
$P 'sum by (namespace) (kube_pod_container_resource_requests{resource="memory"}) / 1024^3'
$P 'sum(kube_pod_status_phase{phase="Running"}) by (namespace)'
$P 'increase(kube_pod_container_status_restarts_total[1h]) > 0'
$P 'sum by (code) (rate(apiserver_request_total[5m]))'
$P 'histogram_quantile(0.95, sum by (le) (rate(apiserver_request_duration_seconds_bucket{verb="GET"}[5m])))'
$P 'predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[1h], 24*3600) < 0'
```

| # | Query | PromQL idea | Signal |
|---|---|---|---|
| 1 | `up{job=…}` | **Selector**: a metric name filtered by labels; `up` is 1 when the last scrape worked | Is it there? |
| 2 | available / total | Arithmetic between two series with the same labels | Saturation (memory) |
| 3 | `sum by (namespace) (rate(…[5m]))` | `rate()` turns an ever-growing **counter** into per-second speed over a window; `sum by` aggregates | Utilisation (CPU) |
| 4 | `topk(5, …)` | The biggest 5 | Who uses the memory? |
| 5 | requests / 1024³ | **Gauges** (values that go up and down) need no `rate()` | What's reserved |
| 6 | `kube_pod_status_phase` | kube-state-metrics: the API's objects as metrics | Traffic of the platform |
| 7 | `increase(…[1h]) > 0` | Counter growth over a window, filtered | Errors (restarts) |
| 8 | `sum by (code)` | Split a rate by status code | Errors (API) |
| 9 | `histogram_quantile(0.95, …)` | A percentile from histogram buckets | Latency |
| 10 | `predict_linear(…, 24h) < 0` | Extrapolate: "will the disk fill within a day?" | Saturation, before it hurts |

Now answer four questions about **your** cluster, in a file:

```bash
cat > ~/codekerdos/labs/0802/promql.md <<'EOF'
# PromQL answers (lab 0802)
1. Which namespace requests the most memory, and how much (GiB)? Query: <query> · Answer: <answer>
2. How much memory is available on each worker right now (%)? Query: <query> · Answer: <answer>
3. Which pod uses the most CPU, averaged over 5 minutes? Query: <query> · Answer: <answer>
4. How many containers restarted in the last hour? Query: <query> · Answer: <answer>
EOF
vim ~/codekerdos/labs/0802/promql.md
```

✅ **Checkpoint:** every query returns data (except 7 and 10, which may print `(no data)`: nothing restarted, no disk is filling);
`promql.md` has four queries and four answers from your cluster.

<details>
<summary>✅ <b>Click to view</b> — answer: example queries for <code>promql.md</code> (your numbers will differ)</summary>

```bash
cat > ~/codekerdos/labs/0802/promql.md <<'EOF'
# PromQL answers (lab 0802)
1. Which namespace requests the most memory, and how much (GiB)? Query: topk(1, sum by (namespace) (kube_pod_container_resource_requests{resource="memory"})) / 1024^3 · Answer: monitoring, 1.2 GiB
2. How much memory is available on each worker right now (%)? Query: 100 * node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes · Answer: 71 % and 68 % on the workers, 45 % on the control plane
3. Which pod uses the most CPU, averaged over 5 minutes? Query: topk(1, sum by (namespace, pod) (rate(container_cpu_usage_seconds_total{container!=""}[5m]))) · Answer: kube-system/kube-apiserver-…, 0.12 cores
4. How many containers restarted in the last hour? Query: sum(increase(kube_pod_container_status_restarts_total[1h])) · Answer: 0
EOF
```

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 4 — A Community Dashboard, Kept as Code  ·  *stretch*

Grafana's library has dashboards for most tools. Store one as a **ConfigMap** instead of clicking "Import", so it survives Grafana
being rebuilt. The CoreDNS dashboard (ID 14981) works on any cluster:

```bash
source ~/codekerdos/labs/p8-env.sh
mkdir -p observability/dashboards
curl -fsSL "https://grafana.com/api/dashboards/14981/revisions/latest/download" -o observability/dashboards/coredns.json
python3 -c 'import json; d=json.load(open("observability/dashboards/coredns.json")); print(d["title"], len(d.get("panels", [])), "panels")'
kubectl create configmap dashboard-coredns -n monitoring --from-file=observability/dashboards/coredns.json --dry-run=client -o yaml \
  | kubectl label --local -f - grafana_dashboard=1 -o yaml | kubectl apply -f -
git add observability/dashboards/coredns.json && git commit -qm "OB-8022: CoreDNS dashboard as code" && git push -q
```

✅ **Checkpoint:** the title prints; within a minute **Dashboards** in Grafana lists it (the sidecar picked up the labelled
ConfigMap). If panels say *Datasource not found*, open the dashboard's settings → **Variables** and pick `Prometheus`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "Traefik's Metrics Never Arrive"  ·  ~12 min

> 🎫 **Incident OB-8023 · from Ravi:** "I turned on Traefik's ServiceMonitor yesterday so we can see edge traffic. The
> ServiceMonitor exists, the metrics Service exists, Traefik serves metrics, but Prometheus has no Traefik target. At all."

Create the problem (Ravi's values file, then the Helm upgrade he ran):

```bash
source ~/codekerdos/labs/p8-env.sh
cat > /tmp/traefik-metrics-ravi.yaml <<'EOF'
metrics:
  prometheus:
    service:
      enabled: true
    serviceMonitor:
      enabled: true
EOF
helm upgrade traefik traefik/traefik --version 43.4.0 -n traefik -f platform/traefik-values.yaml -f /tmp/traefik-metrics-ravi.yaml --wait
sleep 60
~/codekerdos/labs/promq.sh 'up{namespace="traefik"}'
```

Investigate:

```bash
kubectl get servicemonitor -A
kubectl get servicemonitor -n traefik -o jsonpath='{.items[0].metadata.labels}'; echo
kubectl get prometheus -n monitoring kps-prometheus -o jsonpath='{.spec.serviceMonitorSelector}{"\n"}{.spec.serviceMonitorNamespaceSelector}{"\n"}'
kubectl get servicemonitor -n monitoring kps-kubelet -o jsonpath='{.metadata.labels.release}'; echo
```

1. Which ServiceMonitors does this Prometheus load, by what rule?
2. Why is Traefik's ignored, although it's valid and in the right shape?
3. Fix it **in Git** and prove the target is up. Then query something Traefik measures.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `serviceMonitorSelector` is `{"matchLabels":{"release":"kps"}}` and the namespace selector is `{}` (all namespaces): Prometheus
   loads every ServiceMonitor, anywhere, that carries the label `release: kps`. The chart's own (like `kps-kubelet`) have it.
2. Traefik's ServiceMonitor has only Traefik's own labels (`app.kubernetes.io/…`, `helm.sh/chart`), no `release: kps`. The operator
   silently skips it: no error, no event, just no target. (This selector is deliberate: several Prometheus instances can share a
   cluster, each choosing its monitors by label.)
3. Use the values file from your repository, which adds the label, and keep it in Git:

```bash
source ~/codekerdos/labs/p8-env.sh
cat > platform/traefik-metrics.yaml <<'EOF'
# Traefik metrics for Prometheus (lab 0802), added on top of platform/traefik-values.yaml
metrics:
  prometheus:
    service:
      enabled: true                # a Service in front of Traefik's metrics port (9100)
    serviceMonitor:
      enabled: true
      additionalLabels:
        release: kps               # without this label kube-prometheus-stack ignores the ServiceMonitor
EOF
helm upgrade traefik traefik/traefik --version 43.4.0 -n traefik -f platform/traefik-values.yaml -f platform/traefik-metrics.yaml --wait
kubectl get servicemonitor -n traefik -o jsonpath='{.items[0].metadata.labels.release}'; echo
sleep 60
~/codekerdos/labs/promq.sh 'up{namespace="traefik"}'
~/codekerdos/labs/promq.sh 'sum by (code) (rate(traefik_entrypoint_requests_total[5m]))'
git add platform/traefik-metrics.yaml && git commit -qm "OB-8023: Traefik ServiceMonitor with release label" && git push -q
```

   The label prints `kps`; `up{namespace="traefik"}` is `1`; the second query shows request rates by status code at the edge (send a
   few `shop /api/info` requests if it's empty).

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0802/incident.md <<'EOF'
Symptom: <what Prometheus showed for Traefik>
Cause:   <why the ServiceMonitor was ignored>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0802/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0802/incident.md <<'EOF'
Symptom: Traefik's ServiceMonitor and metrics Service existed, but Prometheus had no Traefik target (up{namespace="traefik"} returned no data)
Cause:   kube-prometheus-stack's Prometheus only selects ServiceMonitors labelled release=kps (serviceMonitorSelector); Traefik's had no such label, so the operator skipped it silently
Fix:     added metrics.prometheus.serviceMonitor.additionalLabels release=kps in platform/traefik-metrics.yaml and ran helm upgrade; up{namespace="traefik"} is 1 and traefik_entrypoint_requests_total has data; committed
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0802/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- **Long-term storage:** Prometheus keeps days to weeks locally; Thanos, Cortex/Mimir or a managed service (Amazon Managed Service
  for Prometheus) keep months, across clusters, via `remote_write`.
- **High availability:** two Prometheus replicas scraping the same targets, Alertmanager in a cluster of three that de-duplicates
  notifications.
- **Upgrades are deliberate:** chart major versions change CRDs; read the upgrade notes, upgrade CRDs first, test in staging.
- **Access:** Grafana behind single sign-on (OIDC), Prometheus and Alertmanager not exposed at all, or only behind an
  authenticating proxy. Never `type: LoadBalancer` for these.
- **Monitoring the monitoring:** the `Watchdog` alert feeds a dead man's switch (an external service that pages when it *stops*
  hearing it).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0802
cat > ~/codekerdos/labs/0802/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0802 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0802/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0802; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line()  { OUT="$OUT$1"$'\n'; printf '%s\n' "$1"; }
check() {   # check <points> <core|stretch> <description> <hint> <function>
  local pts=$1 kind=$2 desc=$3 hint=$4 fn=$5
  if [ "$kind" = stretch ]; then SMAX=$((SMAX + pts)); desc="🚀 $desc"; else MAX=$((MAX + pts)); fi
  if "$fn" >/dev/null 2>&1; then
    if [ "$kind" = stretch ]; then SSCORE=$((SSCORE + pts)); else SCORE=$((SCORE + pts)); fi
    line "$(printf '✅ %-54s %3s/%-3s' "$desc" "$pts" "$pts")"
  else
    line "$(printf '❌ %-54s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"
  fi
}
sha()      { if command -v sha256sum >/dev/null 2>&1; then sha256sum; else shasum -a 256; fi; }
filled()   { [ -s "$1" ] && ! grep -q '<[^>]*>' "$1"; }     # file exists and no <placeholders> are left
incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$1")" -eq 3 ]; }
subj()     { git -C "$1" log --format=%s "${2:-HEAD}" 2>/dev/null; }       # subj <repo> [rev] → commit subjects
has()      { subj "$1" "${3:-HEAD}" | grep -qE "$2"; }                     # has <repo> <regex> [rev]
command -v git >/dev/null 2>&1 || { echo "❌ git not found: sudo apt install -y git"; exit 1; }
command -v gh >/dev/null 2>&1 || { echo "❌ GitHub CLI (gh) not found: lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null) || GHUSER=""
[ -n "$GHUSER" ] || { echo "❌ gh isn't signed in: run  gh auth login --hostname github.com --git-protocol https --web  and then run verify.sh again"; exit 1; }
g()   { gh api "$@" 2>/dev/null; }                                          # g <endpoint> [--jq …]   (GET only)
raw() { gh api -H 'Accept: application/vnd.github.raw' "repos/$1/contents/$2${3:+?ref=$3}" 2>/dev/null; }   # raw <owner/repo> <path> [ref]
command -v aws >/dev/null 2>&1 || { echo "❌ AWS CLI not found: lab 0301, Step 3 installs it"; exit 1; }
export AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || echo ap-south-1)}" AWS_PAGER=""
aws sts get-caller-identity >/dev/null 2>&1 || { echo "❌ The AWS CLI isn't signed in: run  aws login --remote  and then run verify.sh again"; exit 1; }
a()   { aws "$@" 2>/dev/null; }                                             # a <aws args…>   (read-only calls)
pj()  { python3 -c 'import json,sys; d=json.load(sys.stdin); print(eval(sys.argv[1]))' "$1" 2>/dev/null; }   # pj '<python expr on d>' < json
LABS="$HOME/codekerdos/labs"
[ -f "$LABS/k8s.env" ] || { echo "❌ $LABS/k8s.env not found: lab 0801, Step 0"; exit 1; }
. "$LABS/k8s.env"
command -v kubectl >/dev/null 2>&1 || { echo "❌ kubectl not found: lab 0801, Step 0"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "❌ kubectl can't reach the cluster: run ~/codekerdos/labs/k8s-login.sh (or k8s-myip.sh if your IP changed)"; exit 1; }
k()   { kubectl "$@" 2>/dev/null; }                                         # k <kubectl args…>   (read-only calls)
enc() { python3 -c 'import sys, urllib.parse; print(urllib.parse.quote(sys.argv[1], safe=""))' "$1"; }
pq()  { kubectl get --raw "/api/v1/namespaces/monitoring/services/kps-prometheus:http-web/proxy/api/v1/query?query=$(enc "$1")" 2>/dev/null; }   # pq '<PromQL>' → JSON
pv()  { pq "$1" | pj 'd["data"]["result"][0]["value"][1] if d["data"]["result"] else ""'; }   # pv '<PromQL>' → the first value
REPO="$LABS/ob-shop-k8s"
c_release() { [ "$(helm list -n monitoring -o json 2>/dev/null | pj '[r["chart"] for r in d if r["name"] == "kps"][0]')" = kube-prometheus-stack-96.9.5 ]; }
c_pods()    { [ "$(k get pods -n monitoring --no-headers | grep -cv ' Running ')" -eq 0 ] && k get pod prometheus-kps-prometheus-0 -n monitoring --no-headers | grep -q '2/2'; }
c_secret()  { k get secret grafana-admin -n monitoring >/dev/null && ! grep -q 'adminPassword' "$REPO/observability/kps-values.yaml"; }
c_values()  { git -C "$REPO" ls-files --error-unmatch observability/kps-values.yaml >/dev/null 2>&1 \
              && grep -q 'fullnameOverride: kps' "$REPO/observability/kps-values.yaml" && [ -z "$(git -C "$REPO" status --porcelain observability/kps-values.yaml)" ]; }
c_targets() { [ "$(pv 'count(up == 1)')" -ge 8 ] && [ -z "$(pv 'count(up == 0)')" ]; }
c_noisy()   { [ -z "$(pv 'count(up{job=~"kube-scheduler|kube-controller-manager|kube-etcd|kube-proxy"})')" ]; }
c_watchdog(){ k get --raw /api/v1/namespaces/monitoring/services/kps-alertmanager:http-web/proxy/api/v2/alerts | grep -q '"alertname":"Watchdog"'; }
c_promql()  { filled "$DIR/promql.md" && [ "$(grep -cE '^[1-4]\. .*Query: .*\(.*· Answer: .+' "$DIR/promql.md")" -eq 4 ]; }
c_traefik() { [ "$(pv 'sum(up{namespace="traefik"})')" -ge 1 ] && [ "$(k get servicemonitor -n traefik -o jsonpath='{.items[0].metadata.labels.release}')" = kps ] \
              && git -C "$REPO" ls-files --error-unmatch platform/traefik-metrics.yaml >/dev/null 2>&1; }
c_incident(){ incident "$DIR/incident.md"; }
c_ui()      { [ -x "$LABS/obs-ui.sh" ] && [ -x "$LABS/promq.sh" ]; }
c_dash()    { [ "$(k get configmap -A -l grafana_dashboard=1 --no-headers | grep -vc '^monitoring *kps-')" -ge 1 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "kube-prometheus-stack 96.9.5 deployed as kps"      "Step 1" c_release
check 10 core    "Every monitoring pod Running (Prometheus 2/2)"     "Step 1: kubectl get pods -n monitoring" c_pods
check 10 core    "Grafana password only in a Secret"                 "Step 1: kubectl create secret generic grafana-admin" c_secret
check 10 core    "kps-values.yaml committed and unchanged"           "Step 1: git add, commit, push" c_values
check 10 core    "8+ targets up, none down"                          "Step 2: Target health page" c_targets
check 5  core    "No scrapes for kops-local components"              "Step 1: kubeScheduler…kubeProxy enabled: false" c_noisy
check 5  core    "Alertmanager receives the Watchdog alert"          "Step 2" c_watchdog
check 10 core    "promql.md: four queries, four answers"             "Step 3" c_promql
check 10 core    "Traefik scraped, ServiceMonitor labelled, in Git"  "Fix-it, question 3" c_traefik
check 15 core    "incident.md has Symptom, Cause and Fix"            "Fix-it: fill in all three lines" c_incident
check 5  core    "obs-ui.sh and promq.sh in place"                   "Step 0" c_ui
check 5  stretch "A community dashboard as a labelled ConfigMap"     "Step 4" c_dash
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0802/verify.sh.tmp ~/codekerdos/labs/0802/verify.sh && chmod +x ~/codekerdos/labs/0802/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0802/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0802/verify.sh
```

| Check | Points |
|---|---|
| The stack installed from Git, healthy, password only in a Secret | 40 |
| Targets, no noise, Alertmanager | 20 |
| PromQL answers | 10 |
| Fix-it and `incident.md` | 25 |
| Helpers | 5 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0802/verify-result.txt`
2. `promql.md` and `incident.md` from `~/codekerdos/labs/0802`
3. A screenshot of Prometheus **Target health** with every target up

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `helm upgrade … timed out waiting for the condition` | Images still pulling (first install pulls about 1 GB) | `kubectl get pods -n monitoring`; run the same `helm upgrade --install` again: it's idempotent |
| `prometheus-kps-prometheus-0` `Pending` | Its volume claim waits for a node, or memory is short | `kubectl describe pod …`; check requests vs allocatable (lab 0801, Step 5) |
| `node-exporter` pods: `violates PodSecurity "restricted"` | The namespace label from Step 0 is missing | Run the start block again |
| Grafana: `Invalid username or password` | Using the chart's default password | Use the one from the `grafana-admin` Secret (Step 2) |
| `obs-ui.sh`: `address already in use` | Something else on that port, or an old forward | `~/codekerdos/labs/obs-ui.sh stop`, then `start` |
| `promq.sh`: `the server could not find the requested resource` | Prometheus not installed yet, or a typo in the service name | `kubectl get svc -n monitoring kps-prometheus` |
| A dashboard panel shows `No data` | That metric isn't collected here (for example etcd on kops) | Expected for kops-local components; we turned those scrapes off |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep the stack: every lab until Mini Project 7 uses it.

```bash
~/codekerdos/labs/obs-ui.sh stop
rm -f ~/codekerdos/labs/0802/start-lab.sh /tmp/traefik-metrics-ravi.yaml
~/codekerdos/labs/k8s-pause.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- kube-prometheus-stack = operator + Prometheus + Alertmanager + Grafana + exporters, configured through **custom resources**.
- Install it **pinned**, from a **values file in Git**; secrets come from Kubernetes Secrets, never from values.
- Prometheus **pulls**; `up` is the first signal. Turn off scrapes that can't work instead of tolerating red.
- PromQL basics: selectors, `rate()` for counters, gauges as they are, `sum by`, `topk`, `histogram_quantile`, `predict_linear`.
- The operator loads only `ServiceMonitor`s that match its **selector** (`release: kps`); everything else is silently ignored.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Thanos/Mimir and `remote_write` to long-term storage
- Prometheus Agent mode and OpenTelemetry collectors
- Recording rules for the cluster's own dashboards (the chart ships them)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [kube-prometheus-stack chart](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack) · [Prometheus Operator: ServiceMonitor and selectors](https://prometheus-operator.dev/docs/developer/getting-started/)
- [PromQL basics](https://prometheus.io/docs/prometheus/latest/querying/basics/) · [Query functions](https://prometheus.io/docs/prometheus/latest/querying/functions/) · [Metric types](https://prometheus.io/docs/concepts/metric_types/)
- [Google SRE book: Monitoring distributed systems (the four golden signals)](https://sre.google/sre-book/monitoring-distributed-systems/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0803 — Instrument the Shop: /metrics, a ServiceMonitor and a Synthetic Check](../session-47-metrics-dashboards/0803-instrument-the-app.md)
