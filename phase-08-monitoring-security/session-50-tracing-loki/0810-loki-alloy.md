# 0810 — Logs with Loki and Grafana Alloy: LogQL, and Logs ↔ Traces

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 8 · Monitoring, Logging & Security | 50 · Tracing and Loki | ⭐ Core 60 min · 🚀 Stretch 10 min | 🟢 A 5 GiB disk for Loki (about US$0.02 a day); no new nodes | Grafana Loki 3.7.11 (chart `grafana-community/loki` 22.8.1), Grafana Alloy 1.23 (chart `grafana/alloy` 1.17.0), LogQL, Grafana |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

You already ship every container's logs to Elasticsearch (labs 0807–0808). Many teams use **Loki** instead, or next to it, for
operational logs. Same files, very different design:

| | Elasticsearch (lab 0807) | Loki (this lab) |
|---|---|---|
| What gets indexed | Every field of every document (an inverted index) | Only a few **labels** per stream (`namespace`, `pod`, `container`…); the lines are compressed chunks |
| Query language | KQL, Query DSL, ES\|QL | **LogQL**: a stream selector like PromQL, then filters and parsers |
| Cost | Fast search on anything; the index is often bigger than the data | Cheap storage (object storage in production); a query scans the chunks of the selected streams |
| Best at | Ad-hoc search across any field, security analytics, long retention with tiers | High-volume operational logs, next to Prometheus and Tempo in Grafana |
| The rule you must not break | Mapping explosions (too many distinct field names) | **Label cardinality**: never a label per request, user or trace |

**Grafana Alloy** is Grafana's OpenTelemetry-compatible collector (the successor of Promtail and Grafana Agent). Here it does
Filebeat's job: a DaemonSet that tails the node's container log files and pushes them to Loki.

```text
 node 1, node 2:  /var/log/pods/<ns>_<pod>_<uid>/<container>/0.log
                          │  (read-only hostPath)
                          ▼
 Alloy (DaemonSet, monitoring) ─ discovery.kubernetes (this node's pods) ─ relabel → labels: namespace, pod, container, app
                          │       loki.process: cri → json (shop api) → label: level · structured metadata: trace_id, request_id
                          ▼
 Loki (1 pod, monitoring, 5 GiB, 3 days) :3100  ◄──── Grafana: Explore → Loki (LogQL)
                                                        log line "trace_id" ──► Tempo trace ──► "Logs for this span" ──┘
```

![Logs with Loki: on each worker node a Grafana Alloy pod discovers the pods running on that node, tails their log files under /var/log/pods read-only, keeps only four bounded labels (namespace, pod, container, app), parses the shop API's JSON to add a level label and to attach trace_id and request_id as structured metadata rather than labels, and pushes the streams to a single Loki pod in the monitoring namespace with a 5 GiB disk and 3 days of retention; Grafana queries Loki with LogQL; a trace_id in a log line links to the trace in Tempo, and a span in Tempo links back to the log lines with the same trace ID](images/0810-loki-alloy.svg)

> 🧠 **Labels vs structured metadata.** Every distinct label combination is a separate **stream** with its own index entry and
> chunks. `{pod="shop-api-7f…"}` is fine: a few dozen values. A label per request ID would create one stream per request.
> Values that are unique per request go into **structured metadata**: stored with the line, filterable, never indexed.

### Your scenario

> 🎫 **Ticket OB-8105 · from Meera:** "Grafana has our metrics and, since yesterday, traces. I want logs there too, linked both
> ways: from an error line to its trace, from a slow span to its log lines. And I want numbers: what does Loki cost us compared
> with Elasticsearch for the same logs?"

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain how Loki stores logs (streams, labels, chunks) and why label cardinality decides its cost and stability
- Run Loki in monolithic mode and Grafana Alloy as a DaemonSet log collector on Kubernetes
- Parse JSON logs in the pipeline and choose correctly between labels and structured metadata
- Write LogQL: stream selectors, line filters, parsers, label filters, metric queries
- Link logs and traces both ways in Grafana, and compare Loki with Elasticsearch using real numbers

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Lab 0809 | `~/codekerdos/labs/tempoq.sh '{resource.service.name="ob-shop-api"}' 1` lists a trace; api log lines carry `trace_id` |
| Labs 0807–0808 | `kubectl get elasticsearch,kibana,beat -n logging`: all `green` (for the comparison) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0810
cat > ~/codekerdos/labs/0810/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0810 — Start here. Checks Tempo (lab 0809); adds the grafana Helm repository; writes the Loki and Alloy values and the
# linked Tempo + Loki data sources into ob-shop-k8s, and ~/codekerdos/labs/lokiq.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0810"; mkdir -p "$W" && cd "$W"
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
helm status tempo -n monitoring >/dev/null 2>&1 || { echo "  ✖ Tempo isn't installed → lab 0809"; exit 1; }
ok "Tempo found"
helm repo add grafana-community https://grafana-community.github.io/helm-charts >/dev/null 2>&1 || true
helm repo add grafana https://grafana.github.io/helm-charts >/dev/null 2>&1 || true
helm repo update grafana-community grafana >/dev/null && ok "Helm repositories grafana-community and grafana"
mkdir -p "$R/observability/loki" "$R/observability/tracing"
[ -f "$R/observability/loki/loki-values.yaml" ] || cat > "$R/observability/loki/loki-values.yaml" <<'EOF'
# Grafana Loki 3.7 in monolithic mode (lab 0810): chart grafana-community/loki, version pinned in the install command.
# One pod, logs on a 5 GiB disk (filesystem storage), 3 days of retention like Elasticsearch, no authentication because it is
# reachable only inside the cluster (Grafana, Alloy). Production: object storage (S3) and the distributed mode.
deploymentMode: Monolithic

loki:
  auth_enabled: false              # one tenant ("fake"); multi-tenant installs send X-Scope-OrgID
  commonConfig:
    replication_factor: 1
  storage:
    type: filesystem
  schemaConfig:
    configs:
      - from: "2026-01-01"
        store: tsdb
        object_store: filesystem
        schema: v13
        index:
          prefix: loki_index_
          period: 24h
  limits_config:
    retention_period: 72h          # deleted by the compactor after 3 days
    allow_structured_metadata: true
    volume_enabled: true
    max_global_streams_per_user: 1000   # default 5000: lowered so a cardinality mistake fails loudly on this small cluster
  compactor:
    retention_enabled: true
    delete_request_store: filesystem
  ingester:
    chunk_idle_period: 3m          # a quiet stream is flushed (and leaves memory) after 3 minutes
  pattern_ingester:
    enabled: false
  ui:
    enabled: false

singleBinary:
  replicas: 1
  persistence:
    enabled: true
    size: 5Gi
  resources:
    requests:
      cpu: 50m
      memory: 256Mi
    limits:
      memory: 768Mi

# Not needed for one small Loki: the nginx gateway, the memcached caches, the canary and its Helm test, the rules sidecar.
gateway:
  enabled: false
chunksCache:
  enabled: false
resultsCache:
  enabled: false
lokiCanary:
  enabled: false
test:
  enabled: false
sidecar:
  rules:
    enabled: false
monitoring:
  serviceMonitor:
    enabled: true
    labels:
      release: kps
EOF
[ -f "$R/observability/loki/alloy-values.yaml" ] || cat > "$R/observability/loki/alloy-values.yaml" <<'EOF'
# Grafana Alloy as the log shipper for Loki (lab 0810): chart grafana/alloy, version pinned in the install command.
# A DaemonSet like Filebeat: each pod reads the container log files of ITS node (/var/log/pods, read-only), adds the pod's
# Kubernetes labels, parses the shop api's JSON lines and pushes to Loki inside the cluster.
alloy:
  mounts:
    varlog: true                   # hostPath /var/log, read-only: that's why the monitoring namespace allows privileged pods
  extraEnv:
    - name: NODE_NAME              # used below: discover only the pods of this node
      valueFrom:
        fieldRef:
          fieldPath: spec.nodeName
  enableReporting: false
  resources:
    requests:
      cpu: 20m
      memory: 96Mi
    limits:
      memory: 256Mi
  configMap:
    content: |
      // 1. Which pods run on this node? (Kubernetes API, filtered by node name)
      discovery.kubernetes "pods" {
        role = "pod"
        selectors {
          role  = "pod"
          field = "spec.nodeName=" + sys.env("NODE_NAME")
        }
      }

      // 2. Labels: FEW and bounded. namespace, pod, container, app. Never request IDs, user IDs or trace IDs.
      discovery.relabel "pods" {
        targets = discovery.kubernetes.pods.targets
        rule {
          source_labels = ["__meta_kubernetes_namespace"]
          target_label  = "namespace"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_name"]
          target_label  = "pod"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_container_name"]
          target_label  = "container"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_label_app_kubernetes_io_name", "__meta_kubernetes_pod_label_app"]
          regex         = "^;*([^;]+)(;.*)?$"
          target_label  = "app"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_uid", "__meta_kubernetes_pod_container_name"]
          separator     = "/"
          target_label  = "__path__"
          replacement   = "/var/log/pods/*$1/*.log"
        }
      }

      // 3. Tail the files. Read positions live in the pod: a NEW Alloy pod reads the files again from the start, and Loki
      //    drops the exact duplicates (same stream, timestamp and line).
      local.file_match "pods" {
        path_targets = discovery.relabel.pods.output
      }
      loki.source.file "pods" {
        targets    = local.file_match.pods.targets
        forward_to = [loki.process.pods.receiver]
      }

      // 4. Parse: the container runtime's line format first, then the shop api's JSON
      loki.process "pods" {
        stage.cri {}
        stage.match {
          selector = "{namespace=\"shop\", container=\"api\"}"
          stage.json {
            expressions = { level = "level", trace_id = "trace_id", request_id = "request_id" }
          }
          stage.labels {
            values = { level = "" }                       // 3 values (info, warning, error): fine as a label
          }
          stage.structured_metadata {
            values = { trace_id = "", request_id = "" }   // unique per request: metadata, NOT labels
          }
        }
        stage.label_drop {
          values = ["filename"]                         // the file path that loki.source.file adds: nothing pod doesn't say
        }
        forward_to = [loki.write.local.receiver]
      }

      // 5. Push to Loki
      loki.write "local" {
        endpoint {
          url = "http://loki.monitoring.svc:3100/loki/api/v1/push"
        }
      }

controller:
  type: daemonset
EOF
grep -q 'uid: loki' "$R/observability/tracing/datasources.yaml" 2>/dev/null || cat > "$R/observability/tracing/datasources.yaml" <<'EOF'
# Grafana data sources for traces and logs (labs 0809, 0810). The Grafana sidecar loads every ConfigMap labelled
# grafana_datasource=1. Tempo ↔ Loki are linked both ways: a span opens its log lines, a log line's trace_id opens the trace.
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-datasources-tracing
  namespace: monitoring
  labels:
    grafana_datasource: "1"
data:
  tracing.yaml: |
    apiVersion: 1
    datasources:
      - name: Tempo
        uid: tempo
        type: tempo
        access: proxy
        url: http://tempo.monitoring.svc:3200
        editable: false
        jsonData:
          nodeGraph:
            enabled: true
          tracesToLogsV2:
            datasourceUid: loki
            spanStartTimeShift: "-2m"
            spanEndTimeShift: "2m"
            customQuery: true
            query: '{namespace="shop", container="api"} | trace_id="$${__trace.traceId}"'
      - name: Loki
        uid: loki
        type: loki
        access: proxy
        url: http://loki.monitoring.svc:3100
        editable: false
        jsonData:
          maxLines: 1000
          derivedFields:
            - name: TraceID
              matcherType: label
              matcherRegex: trace_id
              datasourceUid: tempo
              url: "$${__value.raw}"
              urlDisplayLabel: Open the trace in Tempo
EOF
ok "observability/loki/{loki,alloy}-values.yaml, observability/tracing/datasources.yaml (Tempo + Loki)"
cat > "$HOME/codekerdos/labs/lokiq.sh" <<'EOF'
#!/usr/bin/env bash
# lokiq.sh '<LogQL>' [limit]          — query Loki over the last 15 minutes: log lines (newest first) or a metric table.
# lokiq.sh labels | lokiq.sh values L — label names, or the values of label L, seen in the last 15 minutes.
# Goes through the Kubernetes API server's service proxy: no port-forward, nothing public.
set -u
L="/api/v1/namespaces/monitoring/services/loki:3100/proxy/loki/api/v1"
enc() { python3 -c 'import sys, urllib.parse; print(urllib.parse.quote(sys.argv[1], safe=""))' "$1"; }
START="$(( $(date +%s) - 900 ))000000000"
case "${1:-}" in
  labels) kubectl get --raw "$L/labels?start=$START" | python3 -c 'import json, sys; print(" ".join(json.load(sys.stdin).get("data", [])))'; exit ;;
  values) kubectl get --raw "$L/label/$2/values?start=$START" | python3 -c 'import json, sys; v=json.load(sys.stdin).get("data", []); print("%d values: %s" % (len(v), " ".join(v[:15])))'; exit ;;
esac
if printf '%s' "$1" | grep -qE '^[[:space:]]*(sum|count|avg|min|max|topk|bottomk|sort|rate|count_over_time|bytes_over_time|bytes_rate|quantile_over_time|avg_over_time|max_over_time)\b'; then
  kubectl get --raw "$L/query?query=$(enc "$1")" | python3 -c '
import json, sys
r = json.load(sys.stdin)["data"]["result"]
for x in sorted(r, key=lambda x: -float(x["value"][1])):
    print("%-14s %s" % (x["value"][1], json.dumps(x["metric"])))
print("%d series" % len(r))'
else
  kubectl get --raw "$L/query_range?query=$(enc "$1")&limit=${2:-10}&start=$START&direction=backward" | python3 -c '
import json, sys, time
rows = []
for s in json.load(sys.stdin)["data"]["result"]:
    for v in s["values"]:
        rows.append((int(v[0]), s["stream"].get("pod", "?"), v[1]))
for ts, pod, line in sorted(rows, reverse=True):
    print("%s  %-30s %s" % (time.strftime("%H:%M:%S", time.localtime(ts / 1e9)), pod[:30], line[:150]))
print("%d lines" % len(rows))'
fi
EOF
chmod +x "$HOME/codekerdos/labs/lokiq.sh"; ok "lokiq.sh"
echo "READY — next: Step 1"
START_SH
mv ~/codekerdos/labs/0810/start-lab.sh.tmp ~/codekerdos/labs/0810/start-lab.sh && chmod +x ~/codekerdos/labs/0810/start-lab.sh && ~/codekerdos/labs/0810/start-lab.sh
```

</details>

✅ **Checkpoint:** `Tempo found`, both Helm repositories, the three files, `lokiq.sh`, `READY`.

---

### ⭐ Step 1 — Loki, One Pod

```bash
source ~/codekerdos/labs/p8-env.sh
less observability/loki/loki-values.yaml
helm upgrade --install loki grafana-community/loki --version 22.8.1 -n monitoring \
  -f observability/loki/loki-values.yaml --wait --timeout 6m
kubectl get statefulset,pod,svc,pvc -n monitoring -l app.kubernetes.io/name=loki
kubectl get --raw /api/v1/namespaces/monitoring/services/loki:3100/proxy/ready; echo
```

| Setting in `loki-values.yaml` | Why |
|---|---|
| `deploymentMode: Monolithic`, `singleBinary.replicas: 1` | All of Loki in one process: right for up to a few tens of GB a day. `SimpleScalable` is deprecated; big installs run `Distributed` |
| `storage.type: filesystem`, schema `v13` on `tsdb` | Chunks and the TSDB index on the pod's 5 Gi disk. Production: S3 (and then more than one replica) |
| `auth_enabled: false` | One tenant. Reachable only inside the cluster: no ingress, ClusterIP only |
| `retention_period: 72h`, compactor `retention_enabled` | 3 days, like Elasticsearch; the compactor deletes older data |
| `allow_structured_metadata: true` | Lets Alloy attach `trace_id` and `request_id` to lines without making them labels |
| `max_global_streams_per_user: 1000` | A guard rail (default 5000), lowered so a cardinality mistake fails loudly on a small cluster |
| `gateway`, caches, canary, test: off | Each is another pod; none is needed for one small Loki |

✅ **Checkpoint:** `loki … deployed`; pod `loki-0` `Running` with all containers ready; a `Bound` 5 Gi PVC; Service `loki` on `3100`;
`/ready` prints `ready` (it may say `Ingester not ready` for the first 15 s or so: ask again).

---

### ⭐ Step 2 — Alloy on Every Node

```bash
source ~/codekerdos/labs/p8-env.sh
less observability/loki/alloy-values.yaml
helm upgrade --install alloy grafana/alloy --version 1.17.0 -n monitoring \
  -f observability/loki/alloy-values.yaml --wait --timeout 5m
kubectl get daemonset,pod -n monitoring -l app.kubernetes.io/name=alloy -o wide
kubectl logs -n monitoring -l app.kubernetes.io/name=alloy -c alloy --tail=200 | grep -iE 'level=(error|warn)' | tail -3
sleep 30
~/codekerdos/labs/lokiq.sh labels
~/codekerdos/labs/lokiq.sh values namespace
~/codekerdos/labs/lokiq.sh '{namespace="shop", container="api"}' 5
```

| In the Alloy pipeline | Why |
|---|---|
| `discovery.kubernetes` with `field = "spec.nodeName=" + sys.env("NODE_NAME")` | Each Alloy pod discovers only the pods of **its** node (`NODE_NAME` comes from the downward API) |
| `discovery.relabel`: `namespace`, `pod`, `container`, `app` | The **only** labels: bounded, meaningful, the same ones Prometheus uses |
| `__path__ = /var/log/pods/*<uid>/<container>/*.log` | Where the kubelet writes each container's output; `alloy.mounts.varlog: true` mounts `/var/log` read-only |
| `stage.cri` | Strips the container runtime's prefix and uses its timestamp; adds the label `stream` (`stdout`/`stderr`) |
| `stage.match` on `{namespace="shop", container="api"}` → `stage.json` | Parse JSON only where it is JSON (the same lesson as lab 0808's conditional processor) |
| `level` → label; `trace_id`, `request_id` → `stage.structured_metadata` | 3 values → label. Unique per request → metadata |
| `stage.label_drop` for `filename` | `loki.source.file` adds the file's path as a label: one more value per pod that says nothing new |

✅ **Checkpoint:** a DaemonSet with 2 pods `Running`, one per worker; no `error` lines (a `warn` about the UI is fine); labels
include `app container level namespace pod stream` (and Loki's own `service_name`, `detected_level`), **not** `request_id` or
`filename`; namespaces
such as `kube-system`, `monitoring`, `shop`, `traefik`; 5 api lines, newest first, each the app's JSON.

---

### ⭐ Step 3 — LogQL by Example

Run each query; note the answer:

| # | LogQL | What it does |
|---|---|---|
| 1 | `{namespace="shop", container="api"} \|= "error"` | Stream selector (uses the index), then a **line filter** (scans the text) |
| 2 | `{namespace="shop", container="api"} \| json \| status >= 400` | A **parser** turns the JSON into temporary labels; a **label filter** on them |
| 3 | `sum by (status) (count_over_time({namespace="shop", container="api"} \| json [5m]))` | A **metric query**: requests per status in 5 minutes, from logs |
| 4 | `quantile_over_time(0.95, {namespace="shop", container="api"} \| json \| unwrap ms [5m]) by (pod)` | p95 latency per pod, computed from the `ms` field of the log lines |
| 5 | `{namespace="shop", container="api"} \| trace_id="<your trace id>"` | Filter on **structured metadata**: the line of your Step 5 trace from lab 0809 |

```bash
~/codekerdos/labs/lokiq.sh '{namespace="shop", container="api"} |= "error"' 5
~/codekerdos/labs/lokiq.sh '{namespace="shop", container="api"} | json | status >= 400' 5
~/codekerdos/labs/lokiq.sh 'sum by (status) (count_over_time({namespace="shop", container="api"} | json [5m]))'
~/codekerdos/labs/lokiq.sh 'quantile_over_time(0.95, {namespace="shop", container="api"} | json | unwrap ms [5m]) by (pod)'
~/codekerdos/labs/lokiq.sh "{namespace=\"shop\", container=\"api\"} | trace_id=\"$(cat ~/codekerdos/labs/0809/trace-id.txt)\"" 5
```

Compare query 3 with the metric you already have: `~/codekerdos/labs/promq.sh 'sum by (status) (increase(http_requests_total{namespace="shop", route="/api/products"}[5m]))'`.
Then write:

```bash
cat > ~/codekerdos/labs/0810/logql.md <<'EOF'
1. <how many lines, and what they were>
2. <any 4xx/5xx? which paths>
3. <counts per status, and how they compare with Prometheus>
4. <p95 per pod in ms>
5. <found your line? which pod>
EOF
vim ~/codekerdos/labs/0810/logql.md
```

✅ **Checkpoint:** query 1 often returns nothing (no errors: good); query 2 returns 404s from crawlers or nothing; query 3 a few
hundred `200`s, close to Prometheus's number (logs miss nothing here, but `/healthz` and `/metrics` aren't logged, Prometheus
counts only `/api/products` in this comparison); query 4 a few ms per pod; query 5 **one** line, older than 15 minutes only if you
did lab 0809 long ago (then `lokiq.sh` shows `0 lines`: use Grafana with a longer time range). `logql.md` has five filled lines.

> 🔍 Queries 3 and 4 make metrics out of logs. Handy for a one-off question, but expensive to run every 30 seconds on a dashboard:
> for anything permanent, emit a real metric (you did, in lab 0803).

---

### ⭐ Step 4 — Logs ↔ Traces in Grafana

```bash
source ~/codekerdos/labs/p8-env.sh
grep -nE 'uid:|derivedFields|tracesToLogsV2|query:' observability/tracing/datasources.yaml
kubectl apply -f observability/tracing/datasources.yaml
kubectl rollout restart deployment/kps-grafana -n monitoring && kubectl rollout status deployment/kps-grafana -n monitoring --timeout=180s
~/codekerdos/labs/grafana-api.sh /api/datasources | python3 -c 'import json, sys; [print(x["uid"], x["type"], x["url"]) for x in json.load(sys.stdin)]'
~/codekerdos/labs/obs-ui.sh start
```

In Grafana (http://localhost:3000):

1. **Explore → Loki**, query `{namespace="shop", container="api"} | json | status = 200`, open a line: its **structured metadata**
   shows `trace_id` with an **Open the trace in Tempo** link. Click it: the trace opens in a split view.
2. In the trace, select the `GET /api/products` span and click **Logs for this span**: Loki runs
   `{namespace="shop", container="api"} | trace_id="…"` and shows exactly that request's line.

| In `datasources.yaml` | Why |
|---|---|
| Loki `derivedFields` with `matcherType: label`, `matcherRegex: trace_id` | Turns the `trace_id` metadata into a link to the data source with UID `tempo` |
| Tempo `tracesToLogsV2` with a custom `query` | The reverse link; `$${__trace.traceId}` is written with `$$` so Grafana's provisioning doesn't treat it as an environment variable |
| Fixed UIDs `tempo`, `loki` | Links and dashboards refer to data sources by UID: stable names, the same in every environment |

✅ **Checkpoint:** the list shows `prometheus`, `alertmanager` (from kube-prometheus-stack), `tempo` and `loki`; both links work in
Grafana. Take the screenshot for Submit now (the trace with its log line below it).

---

### ⭐ Step 5 — Loki or Elasticsearch? Measure

The same logs went to both stores for a while now. Compare an hour:

```bash
~/codekerdos/labs/promq.sh 'sum(rate(loki_distributor_bytes_received_total[1h])) * 3600'
~/codekerdos/labs/promq.sh 'sum(rate(loki_distributor_lines_received_total[1h])) * 3600'
~/codekerdos/labs/promq.sh 'max by (persistentvolumeclaim) (kubelet_volume_stats_used_bytes{persistentvolumeclaim=~".*loki.*|elasticsearch-data.*"})'
~/codekerdos/labs/es.sh GET '/_cat/indices/.ds-filebeat-*?v&h=index,docs.count,pri.store.size&bytes=mb'
~/codekerdos/labs/es.sh GET '/filebeat-*/_count' '{"query":{"range":{"@timestamp":{"gte":"now-1h"}}}}'
~/codekerdos/labs/promq.sh 'sum by (pod) (container_memory_working_set_bytes{namespace=~"monitoring|logging", container=~"loki|alloy|elasticsearch|filebeat|kibana"})'
```

Fill in the comparison, with **your** numbers:

```bash
cat > ~/codekerdos/labs/0810/comparison.md <<'EOF'
| | Elasticsearch + Filebeat | Loki + Alloy |
|---|---|---|
| Lines (documents) in the last hour | <n> | <n> |
| Disk used now | <MB> | <MB> |
| Memory of the store and the shippers | <MB> | <MB> |
| Query for "api 5xx in the last hour" | <KQL> | <LogQL> |
| Fastest for | <your view> | <your view> |
Decision for Orbit Bazaar: <one sentence, with a reason>
EOF
vim ~/codekerdos/labs/0810/comparison.md
git add observability/loki observability/tracing/datasources.yaml
git commit -qm "OB-8105: Loki + Alloy, logs linked to traces in Grafana" && git push -q
```

✅ **Checkpoint:** tens of thousands of lines an hour in both; Elasticsearch's disk and memory are several times Loki's (an index
on every field, a JVM, Kibana); KQL `kubernetes.container.name : "api" and shop.status >= 500` vs LogQL
`{namespace="shop", container="api"} | json | status >= 500`; a decision with a reason (for example: Loki for operational logs
next to metrics and traces, Elasticsearch where people search arbitrary fields or keep security logs for months). Committed.

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 6 — Who Logs the Most?  ·  *stretch*

```bash
~/codekerdos/labs/lokiq.sh 'topk(5, sum by (namespace, container) (bytes_over_time({namespace=~".+"}[1h])))'
~/codekerdos/labs/lokiq.sh 'topk(5, sum by (namespace, container) (count_over_time({namespace=~".+"}[1h])))'
```

Write `~/codekerdos/labs/0810/volume.md`: the top 3 containers by bytes, what they log (look at 3 lines of each with `lokiq.sh`),
and for the biggest one, the Alloy stage that would drop its noise (for example `stage.drop` with an `expression` on health checks).

✅ **Checkpoint:** usually `cilium-agent`, `api`, `web` (nginx access logs), `elasticsearch` near the top; a concrete `stage.drop`
or `stage.match` + `stage.drop` idea for the biggest one.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The New Pods Have No Logs"  ·  ~15 min

> 🎫 **Incident OB-8106 · from Ravi:** "Searching by request ID felt slow, so I moved `request_id` from structured metadata to
> the labels in Alloy: instant lookups! After this morning's deploy the new api pods have **no logs** in Grafana. Old pods' logs are there. Loki is `Running`."

Create the problem (Ravi's change, a burst of customers, then the deploy):

```bash
source ~/codekerdos/labs/p8-env.sh
sed -e 's/values = { level = "" }  /values = { level = "", request_id = "" }  /' \
    -e 's/values = { trace_id = "", request_id = "" }/values = { trace_id = "" }/' observability/loki/alloy-values.yaml > /tmp/alloy-ravi.yaml
grep -c 'level = "", request_id' /tmp/alloy-ravi.yaml
helm upgrade alloy grafana/alloy --version 1.17.0 -n monitoring -f /tmp/alloy-ravi.yaml --wait
seq 1200 | xargs -P 8 -I{} curl -s -o /dev/null --max-time 5 "http://$LB/api/products"
kubectl rollout restart deployment/shop-api -n shop && kubectl rollout status deployment/shop-api -n shop --timeout=180s
sleep 60
```

Investigate:

```bash
kubectl get pods -n shop -l app.kubernetes.io/component=api
~/codekerdos/labs/lokiq.sh 'sum by (pod) (count_over_time({namespace="shop", container="api"}[1m]))'
kubectl logs -n monitoring -l app.kubernetes.io/name=alloy -c alloy --tail=300 | grep -m3 -iE '429|limit'
~/codekerdos/labs/promq.sh 'sum by (reason) (increase(loki_discarded_samples_total[10m]))'
~/codekerdos/labs/promq.sh 'sum(loki_ingester_memory_streams)'
~/codekerdos/labs/lokiq.sh values request_id
```

1. Why do the **new** pods have no logs, while old pods' lines still arrive?
2. Why is a label per request ID wrong in Loki, even before any limit is hit?
3. Fix it, and prove the new pods' logs arrive. How does Ravi get fast lookups by request ID instead?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. Each distinct label set is a **stream**. With `request_id` as a label, every request created a new stream: the burst made over
   a thousand, past `max_global_streams_per_user: 1000`. Loki now refuses lines that would create **new** streams (`429 …
   Maximum active stream limit exceeded`, `loki_discarded_samples_total{reason="stream_limit"}`); lines for streams that already
   exist still get in. New pods mean new `pod` label values, so new streams: refused. (With the default 5000 it just takes longer;
   without any limit Loki's memory and index grow until it falls over.)
2. A stream per request means an index entry, a chunk and memory per request: the index becomes as big as the data, chunks stay
   tiny and uncompressed, queries open thousands of streams. Loki is fast **because** it indexes little.
3. Put the original values back (`request_id` only as structured metadata) and wait for the one-line streams to go idle and be
   flushed (3 minutes, `chunk_idle_period`); then new streams are accepted again:

```bash
source ~/codekerdos/labs/p8-env.sh
helm upgrade alloy grafana/alloy --version 1.17.0 -n monitoring -f observability/loki/alloy-values.yaml --wait
sleep 300
~/codekerdos/labs/promq.sh 'sum(loki_ingester_memory_streams)'
kubectl get pods -n shop -l app.kubernetes.io/component=api -o name
~/codekerdos/labs/lokiq.sh 'sum by (pod) (count_over_time({namespace="shop", container="api"}[1m]))'
RID=$(kubectl logs -n shop deploy/shop-api --tail=20 | grep '"request_id"' | tail -1 | python3 -c 'import json, sys; print(json.loads(sys.stdin.read())["request_id"])')
sleep 10
~/codekerdos/labs/lokiq.sh "{namespace=\"shop\", container=\"api\"} | request_id=\"$RID\"" 1
```

   Memory streams back to about a hundred; both **current** pod names appear with counts; the request-ID lookup finds `1 lines`.
   Fast lookups by request ID: structured metadata filters like this one, inside a selector that narrows the streams
   (`{namespace="shop", container="api"}` and a short time range). Loki 3 also offers **bloom filters** for such needle-in-haystack
   searches at scale; the label stays out.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0810/incident.md <<'EOF'
Symptom: <what was missing, and what Alloy and Loki said>
Cause:   <what the label change did to streams>
Fix:     <the change, the proof, and how to look up request IDs instead>
EOF
vim ~/codekerdos/labs/0810/incident.md
rm -f /tmp/alloy-ravi.yaml
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0810/incident.md <<'EOF'
Symptom: after the deploy the new api pods had no lines in Loki while old pods' lines kept arriving; Alloy logged 429 Maximum active stream limit exceeded; loki_discarded_samples_total grew with reason stream_limit
Cause:   request_id was added as a Loki label, so every request created its own stream; over a thousand streams hit max_global_streams_per_user (1000) and Loki refused every line that needed a new stream, including the new pods'
Fix:     restored alloy-values.yaml from Git (request_id only as structured metadata), waited for the idle streams to flush; memory streams back to about a hundred and both new pods' lines arrive; request IDs are found with a structured metadata filter inside a narrow stream selector
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0810/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Loki in `Distributed` mode on S3 (or a managed service such as Grafana Cloud), several replicas, caches, per-tenant limits
  set deliberately and alerting on `loki_discarded_samples_total`.
- One collector per node for everything: Alloy (or the OpenTelemetry Collector) ships logs, metrics and traces, with label rules
  reviewed like code.
- Retention per tenant or per stream (`retention_stream`): audit logs kept longer than debug logs.
- Logs, metrics and traces share labels (`namespace`, `pod`, `service.name`) so every signal links to the others; exemplars link
  metric spikes to example traces.
- Teams choose one log store per purpose; running two full pipelines for the same logs, as in this lab, doubles the bill.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0810
cat > ~/codekerdos/labs/0810/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0810 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0810/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0810; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
lq()  { kubectl get --raw "/api/v1/namespaces/monitoring/services/loki:3100/proxy/loki/api/v1/query?query=$(enc "$1")" 2>/dev/null; }
lv()  { lq "$1" | pj 'sum(float(x["value"][1]) for x in d["data"]["result"])' | cut -d. -f1; }
chart() { helm list -n "$1" -o json 2>/dev/null | pj '[r["chart"] + " " + r["status"] for r in d if r["name"] == "'"$2"'"][0]'; }
c_loki()    { [ "$(chart monitoring loki)" = "loki-22.8.1 deployed" ] \
              && [ "$(k get --raw /api/v1/namespaces/monitoring/services/loki:3100/proxy/ready)" = ready ]; }
c_alloy()   { [ "$(chart monitoring alloy)" = "alloy-1.17.0 deployed" ] \
              && [ "$(k get ds alloy -n monitoring -o jsonpath='{.status.numberReady}')" -ge 2 ]; }
c_lines()   { [ "$(lv 'sum(count_over_time({namespace="shop", container="api"}[5m]))')" -gt 50 ] 2>/dev/null; }
c_meta()    { [ "$(lv 'sum(count_over_time({namespace="shop", container="api"} | trace_id!="" [5m]))')" -gt 10 ] 2>/dev/null; }
c_level()   { lq 'sum by (level) (count_over_time({namespace="shop", container="api"}[5m]))' | grep -q '"level":"info"'; }
c_ds()      { "$LABS/grafana-api.sh" /api/datasources/uid/loki 2>/dev/null | grep -q '"matcherRegex":"trace_id"' \
              && "$LABS/grafana-api.sh" /api/datasources/uid/tempo 2>/dev/null | grep -q 'tracesToLogsV2'; }
c_git()     { raw "$GHUSER/ob-shop-k8s" observability/loki/loki-values.yaml | grep -q 'max_global_streams_per_user' \
              && raw "$GHUSER/ob-shop-k8s" observability/loki/alloy-values.yaml | grep -q 'stage.structured_metadata' \
              && raw "$GHUSER/ob-shop-k8s" observability/tracing/datasources.yaml | grep -q 'uid: loki'; }
c_logql()   { filled "$DIR/logql.md" && [ "$(grep -cE '^[1-5]\. .{6,}' "$DIR/logql.md")" -eq 5 ]; }
c_compare() { filled "$DIR/comparison.md" && grep -q '^Decision for Orbit Bazaar: .\{10,\}' "$DIR/comparison.md"; }
c_fixed()   { ! helm get values alloy -n monitoring 2>/dev/null | grep -q 'level = "", request_id' \
              && P=$(lq 'sum by (pod) (count_over_time({namespace="shop", container="api"}[2m]))' | pj '" ".join(sorted(x["metric"]["pod"] for x in d["data"]["result"]))') \
              && N=0 && for p in $(k get pods -n shop -l app.kubernetes.io/component=api --field-selector=status.phase=Running -o jsonpath='{.items[*].metadata.name}'); do
                   case " $P " in *" $p "*) N=$((N + 1)) ;; *) return 1 ;; esac; done && [ "$N" -ge 2 ]; }
c_incident(){ incident "$DIR/incident.md" && grep -qiE 'stream' "$DIR/incident.md"; }
c_volume()  { filled "$DIR/volume.md" && grep -qiE 'stage\.(drop|match)' "$DIR/volume.md"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Loki 22.8.1 deployed and ready"                      "Step 1" c_loki
check 10 core    "Alloy 1.17.0 on 2+ nodes"                            "Step 2" c_alloy
check 10 core    "Shop api lines in Loki (last 5 min)"                 "Step 2" c_lines
check 10 core    "trace_id as structured metadata"                     "Step 2: stage.structured_metadata" c_meta
check 5  core    "level is a label"                                    "Step 2: stage.labels" c_level
check 10 core    "Grafana links Loki → Tempo and Tempo → Loki"         "Step 4" c_ds
check 5  core    "Loki, Alloy and data sources in GitHub"              "Step 5: git push" c_git
check 5  core    "logql.md: five answers"                              "Step 3" c_logql
check 10 core    "comparison.md with a decision"                       "Step 5" c_compare
check 15 core    "No request_id label; every api pod's logs arrive"    "Fix-it, question 3 (wait 5 minutes after the fix)" c_fixed
check 10 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 5  stretch "volume.md with a drop rule"                          "Step 6" c_volume
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0810/verify.sh.tmp ~/codekerdos/labs/0810/verify.sh && chmod +x ~/codekerdos/labs/0810/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0810/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0810/verify.sh
```

| Check | Points |
|---|---|
| Loki and Alloy running, lines arriving | 30 |
| Labels and structured metadata right | 15 |
| Grafana links, Git, LogQL, comparison | 30 |
| Fix-it and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0810/verify-result.txt`
2. `logql.md`, `comparison.md` and `incident.md` (and `volume.md` if you did the stretch) from `~/codekerdos/labs/0810`
3. A screenshot of Grafana showing a trace with **Logs for this span** open below it (Step 4)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `helm install loki`: `Cannot run more than 1 Monolithic replica without an object storage backend` | `singleBinary.replicas` above 1 | Keep 1 with filesystem storage |
| `loki-0` `Pending` | No room, or the PVC can't bind | `kubectl describe pod loki-0 -n monitoring`; check the node's memory requests |
| Alloy pods `CrashLoopBackOff`, log `parse error` | A typo in the Alloy configuration | `kubectl logs -n monitoring ds/alloy -c alloy \| head -20`; compare with Git |
| `lokiq.sh labels` prints nothing | Alloy can't push, or no files matched | Alloy logs: `connection refused` → Loki not ready; nothing at all → check `alloy.mounts.varlog: true` |
| `lokiq.sh`: `parse error … unexpected` | Shell quoting ate a quote | Copy the query exactly; use single quotes around it |
| Query 4: `unwrap` errors | Lines without `ms` (non-request lines) | Add `\| ms != ""` before `unwrap`, or ignore: Loki skips them and counts errors |
| Grafana: no **Open the trace** link | The Loki data source wasn't reloaded | Step 4's restart again; `kubectl get cm grafana-datasources-tracing -n monitoring -o yaml \| grep -c derivedFields` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep Loki and Alloy running for now; Mini Project 7 removes the whole cluster.

```bash
~/codekerdos/labs/obs-ui.sh stop
rm -f ~/codekerdos/labs/0810/start-lab.sh /tmp/alloy-ravi.yaml
~/codekerdos/labs/k8s-pause.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Loki indexes labels, not text: cheap storage, and queries that first select streams, then scan.
- Labels must be few and bounded; per-request values belong in structured metadata.
- Alloy is a programmable pipeline: discover, relabel, parse, then send; parse only what you know the format of.
- LogQL reads like PromQL: selector, filters, parsers, and metric queries over log lines.
- Logs, traces and metrics are most useful linked: a trace ID in the line, data sources that know each other.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Loki's ruler (alerts and recording rules from LogQL)
- Bloom filters, the pattern ingester and Grafana's **Logs Drilldown** app
- Shipping logs over OTLP with the OpenTelemetry Collector; Kubernetes events as logs

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Loki: architecture and labels](https://grafana.com/docs/loki/latest/get-started/labels/) · [Structured metadata](https://grafana.com/docs/loki/latest/get-started/labels/structured-metadata/) · [Monolithic Helm install](https://grafana.com/docs/loki/latest/setup/install/helm/install-monolithic/)
- [LogQL](https://grafana.com/docs/loki/latest/query/) · [Metric queries](https://grafana.com/docs/loki/latest/query/metric_queries/)
- [Grafana Alloy](https://grafana.com/docs/alloy/latest/) · [loki.process](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.process/) · [Trace to logs in Grafana](https://grafana.com/docs/grafana/latest/datasources/tempo/configure-tempo-data-source/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0811 — Trivy in Depth: SBOMs, Secrets, Misconfigurations and the Cluster](../session-51-security/0811-trivy-deep.md)
