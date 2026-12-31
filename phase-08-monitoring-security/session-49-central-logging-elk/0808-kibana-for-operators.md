# 0808 — Kibana for Operators: Fields, KQL, Dashboards and Log Alerts

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 8 · Monitoring, Logging & Security | 49 · Central logging with ELK | ⭐ Core 60 min · 🚀 Stretch 10 min | 🟢 Nothing extra | Filebeat processors, Kibana (Discover, KQL, Lens, dashboards, rules), Kibana REST API |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Logs in one place are a start. Logs you can **ask questions** are the goal: "which requests failed in the last hour, on which pod,
and how slow were they?" That needs **fields**, a query language, saved views and alerts.

| You do | So that |
|---|---|
| Decode the app's JSON lines into fields (`shop.status`, `shop.ms`, `shop.request_id`) at the shipper | You can filter, aggregate and alert on them |
| Create a **data view** and query in **KQL** | Anyone can search without knowing Elasticsearch's query DSL |
| Follow one request by its `X-Request-ID` | Jump from "a slow request" to its exact log line |
| Build a dashboard and export it to Git | Same discipline as Grafana: dashboards are code |
| Create a **log alert rule** | Kibana watches the logs for patterns metrics can't see |

![From text to answers: Filebeat's decode_json_fields processor turns the shop API's JSON log line into fields under shop (level, status, path, ms, request_id); Kibana's data view over filebeat-* lets you query them with KQL in Discover, follow a request by its X-Request-ID, build a Lens dashboard exported as NDJSON into Git, and run an Elasticsearch query rule every minute that writes to an alert index when 5xx lines pass a threshold; Alertmanager stays the paging path](images/0808-kibana-operators.svg)

| Kibana's free (Basic) licence | Has | Doesn't have |
|---|---|---|
| Alerting | Rules (Elasticsearch query, index threshold, …), connectors **Index** and **Server log** | Slack, email, webhook connectors (paid) |
| So in this phase | Kibana rules record to an index; **Alertmanager** keeps paging Slack | |

### Your scenario

> 🎫 **Ticket OB-8081 · from Asha:** "During the game day I wanted 'show me every 500 from the API, with its pod and duration'. I got
> walls of text. Give us fields, a shared logs dashboard, and an alert when 500s pile up in the logs."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Parse structured (JSON) logs into fields with a Filebeat processor, only where they apply
- Create a data view and write KQL queries for real operator questions
- Correlate a single request across systems with a request ID
- Build a Kibana dashboard and keep it in Git as saved objects (NDJSON)
- Create an Elasticsearch query rule and connector through Kibana's API

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Lab 0807 | `kubectl get elasticsearch,kibana,beat -n logging`: all `green`; `~/codekerdos/labs/es.sh GET /` answers |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0808
cat > ~/codekerdos/labs/0808/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0808 — Start here. Checks the logging stack and writes ~/codekerdos/labs/kibana.sh (Kibana's REST API, TLS verified,
# password on standard input). Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0808"; mkdir -p "$W" && cd "$W"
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
for kind in elasticsearch kibana beat; do
  [ "$(kubectl get "$kind" -n logging -o jsonpath='{.items[0].status.health}' 2>/dev/null)" = green ] || { echo "  ✖ $kind isn't green → lab 0807"; exit 1; }
done
ok "Elasticsearch, Kibana and Filebeat green"
cat > "$HOME/codekerdos/labs/kibana.sh" <<'EOF'
#!/usr/bin/env bash
# kibana.sh METHOD PATH [JSON] — Kibana's REST API as "elastic", through a short-lived port-forward, TLS verified with ECK's CA.
set -u
M=$1; P=$2; B=${3:-}; PF=""
CA=$(mktemp); trap 'rm -f "$CA"; [ -n "$PF" ] && kill "$PF" 2>/dev/null' EXIT
PW=$(kubectl get secret logs-es-elastic-user -n logging -o jsonpath='{.data.elastic}' | base64 -d)
kubectl get secret logs-kb-http-certs-public -n logging -o jsonpath='{.data.ca\.crt}' | base64 -d > "$CA"
kubectl port-forward -n logging svc/logs-kb-http 15601:5601 >/dev/null 2>&1 & PF=$!
H=logs-kb-http.logging.svc
timeout 60 sh -c 'until curl -s -o /dev/null --cacert "$1" --resolve "$2:15601:127.0.0.1" "https://$2:15601/api/status"; do sleep 1; done' _ "$CA" "$H" \
  || { echo "✖ Kibana not reachable" >&2; exit 1; }
curl -s --cacert "$CA" --resolve "$H:15601:127.0.0.1" -X "$M" -H 'Content-Type: application/json' -H 'kbn-xsrf: true' \
  ${B:+--data "$B"} --config - "https://$H:15601$P" <<CFG
user = "elastic:$PW"
CFG
echo
EOF
chmod +x "$HOME/codekerdos/labs/kibana.sh"
"$HOME/codekerdos/labs/kibana.sh" GET /api/status | grep -q '"level":"available"' && ok "kibana.sh reaches Kibana"
echo "READY — next: Step 1"
START_SH
mv ~/codekerdos/labs/0808/start-lab.sh.tmp ~/codekerdos/labs/0808/start-lab.sh && chmod +x ~/codekerdos/labs/0808/start-lab.sh && ~/codekerdos/labs/0808/start-lab.sh
```

</details>

✅ **Checkpoint:** `Elasticsearch, Kibana and Filebeat green`, `kibana.sh reaches Kibana`, `READY`.

---

### ⭐ Step 1 — From a String to Fields

Today an api line arrives like this (one string in `message`):

```bash
~/codekerdos/labs/es.sh GET '/filebeat-*/_search?size=1&sort=@timestamp:desc&q=kubernetes.container.name:api' \
  | python3 -c 'import json, sys; print(json.load(sys.stdin)["hits"]["hits"][0]["_source"]["message"])'
```

Add a processor that decodes it, **only** for the shop's api container (other containers don't write JSON, and decoding them would
fill your indices with error fields):

<details>
<summary>👉 <b>Click to view</b> — the new <code>observability/logging/filebeat.yaml</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
source ~/codekerdos/labs/p8-env.sh
cat > observability/logging/filebeat.yaml <<'EOF'
# Filebeat on every worker node (labs 0807, 0808): reads the containers' log files, adds Kubernetes metadata, ships to Elasticsearch.
# It needs to read files on the node as root: the one privileged workload in the logging namespace, and it publishes no port.
apiVersion: v1
kind: ServiceAccount
metadata:
  name: filebeat
  namespace: logging
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: filebeat
rules:
  - apiGroups: [""]
    resources: ["namespaces", "pods", "nodes"]
    verbs: ["get", "watch", "list"]
  - apiGroups: ["apps"]
    resources: ["replicasets"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["batch"]
    resources: ["jobs"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: filebeat
subjects:
  - kind: ServiceAccount
    name: filebeat
    namespace: logging
roleRef:
  kind: ClusterRole
  name: filebeat
  apiGroup: rbac.authorization.k8s.io
---
apiVersion: beat.k8s.elastic.co/v1beta1
kind: Beat
metadata:
  name: filebeat
  namespace: logging
spec:
  type: filebeat
  version: 9.6.0
  elasticsearchRef:
    name: logs
  config:
    filebeat.autodiscover:
      providers:
        - type: kubernetes
          node: ${NODE_NAME}
          hints.enabled: true
          hints.default_config:
            type: filestream
            id: kubernetes-container-logs-${data.kubernetes.pod.name}-${data.kubernetes.container.id}
            paths:
              - /var/log/containers/*-${data.kubernetes.container.id}.log
            parsers:
              - container: ~
            prospector.scanner.symlinks: true
    processors:
      - drop_event:                    # the logging stack's own chatter would drown everything else
          when:
            equals:
              kubernetes.namespace: logging
      - if:                            # lab 0808: the shop's API writes one JSON object per line: turn it into fields
          and:
            - equals:
                kubernetes.namespace: shop
            - equals:
                kubernetes.container.name: api
        then:
          - decode_json_fields:
              fields: ["message"]      # the field holding the log line
              target: shop             # shop.level, shop.status, shop.ms, shop.request_id …
              add_error_key: true      # a line that isn't JSON gets error.message instead of silently vanishing
              overwrite_keys: false
    setup.template.settings:
      index.number_of_replicas: 0      # one Elasticsearch node: replicas could never be assigned
  daemonSet:
    podTemplate:
      spec:
        serviceAccountName: filebeat
        automountServiceAccountToken: true
        terminationGracePeriodSeconds: 30
        containers:
          - name: filebeat
            securityContext:
              runAsUser: 0
            env:
              - name: NODE_NAME
                valueFrom:
                  fieldRef:
                    fieldPath: spec.nodeName
            resources:
              requests:
                cpu: 50m
                memory: 128Mi
              limits:
                memory: 384Mi
            volumeMounts:
              - name: varlogcontainers
                mountPath: /var/log/containers
                readOnly: true
              - name: varlogpods
                mountPath: /var/log/pods
                readOnly: true
        volumes:
          - name: varlogcontainers
            hostPath:
              path: /var/log/containers
          - name: varlogpods
            hostPath:
              path: /var/log/pods
EOF
echo "✔ observability/logging/filebeat.yaml written"
```

</details>

```bash
source ~/codekerdos/labs/p8-env.sh
git diff observability/logging/filebeat.yaml
kubectl apply -f observability/logging/filebeat.yaml
kubectl rollout status daemonset/filebeat-beat-filebeat -n logging --timeout=180s
sleep 60
~/codekerdos/labs/es.sh GET '/filebeat-*/_search?size=1&sort=@timestamp:desc&q=kubernetes.container.name:api' \
  | python3 -c 'import json, sys; print(json.dumps(json.load(sys.stdin)["hits"]["hits"][0]["_source"].get("shop"), indent=1))'
~/codekerdos/labs/es.sh GET '/filebeat-*/_mapping/field/shop.status,shop.ms,shop.request_id?pretty' | grep -E '"full_name"|"type"' | sort -u
git add observability/logging/filebeat.yaml && git commit -qm "OB-8081: decode the API's JSON logs into shop.* fields" && git push -q
```

| In the processor | Why |
|---|---|
| `if:` namespace `shop` **and** container `api` | Only lines you know are JSON; nginx and Traefik keep their own formats |
| `target: shop` | Fields land under `shop.*` and can't collide with Filebeat's own (`log.level`, `kubernetes.pod`…) |
| `add_error_key: true` | A line that isn't JSON (a stack trace, a startup message) gets `error.message`: you can find parsing failures |
| Parse at the shipper, not at query time | Fields are indexed once; every search and dashboard afterwards is cheap |

✅ **Checkpoint:** the rollout finishes; the newest api document has a `shop` object: `level`, `msg`, `method`, `path`, `status`,
`ms`, `request_id`, `pod`, `version`, `ts`; the mapping shows `shop.status` as `long`, `shop.ms` as `float` (or `double`),
`shop.request_id` as `keyword`.

---

### ⭐ Step 2 — A Data View and KQL

A **data view** tells Kibana which indices to search and which field is time. Create it with the API, so it's repeatable:

```bash
~/codekerdos/labs/kibana.sh POST /api/data_views/data_view '{"override": true, "data_view": {"id": "cluster-logs", "name": "Cluster logs", "title": "filebeat-*", "timeFieldName": "@timestamp"}}' \
  | python3 -c 'import json, sys; v=json.load(sys.stdin)["data_view"]; print(v["id"], v["title"], v["timeFieldName"])'
~/codekerdos/labs/obs-ui.sh start
```

Open **Discover** (https://localhost:5601/app/discover), pick **Cluster logs**, last 15 minutes. Add the columns
`kubernetes.pod.name`, `shop.status`, `shop.path`, `shop.ms`. Then answer these with **KQL** (the search bar), writing each
query and its answer:

```bash
cat > ~/codekerdos/labs/0808/kql.md <<'EOF'
# KQL answers (lab 0808), last 15 minutes
1. Every request the shop API answered with a 5xx. Query: <query> · Count: <answer>
2. Product requests slower than 20 ms. Query: <query> · Slowest (ms): <answer>
3. API lines from one pod only (pick one). Query: <query> · Count: <answer>
4. Lines containing the word "error" outside the shop and monitoring namespaces. Query: <query> · Top namespace: <answer>
5. nginx access log lines (the web container) for /api/products. Query: <query> · Count: <answer>
EOF
vim ~/codekerdos/labs/0808/kql.md
```

| KQL | Means |
|---|---|
| `field : value` | Equals (keyword) or contains the word (text) |
| `field >= 500`, `field < 20` | Ranges on numbers and dates |
| `a and b`, `a or b`, `not a` | Boolean logic; brackets group |
| `field : ("x" or "y")` | One of several values |
| `field : *` | The field exists |

✅ **Checkpoint:** five queries with counts from your cluster (question 1 may be `0` now; it won't be in Step 5).

<details>
<summary>✅ <b>Click to view</b> — answer: example queries for <code>kql.md</code></summary>

```text
1. kubernetes.namespace : "shop" and shop.status >= 500
2. shop.path : "/api/products" and shop.ms > 20
3. kubernetes.container.name : "api" and kubernetes.pod.name : "shop-api-6f9c7d8b5-x2kqp"
4. message : "error" and not kubernetes.namespace : ("shop" or "monitoring")
5. kubernetes.container.name : "web" and message : "/api/products"
```

</details>

---

### ⭐ Step 3 — Follow One Request

The API takes an `X-Request-ID` header (or makes one) and logs it. Send a request with your own ID, through the load balancer, and
find it:

```bash
source ~/codekerdos/labs/p8-env.sh
TRACE="ob-trace-$(date +%H%M%S)"
curl -s -o /dev/null -D - -H "X-Request-ID: $TRACE" "http://$LB/api/products" | grep -i x-request-id
echo "$TRACE" > ~/codekerdos/labs/0808/trace-id.txt
sleep 20
~/codekerdos/labs/es.sh GET '/filebeat-*/_search' "{\"query\":{\"term\":{\"shop.request_id\":\"$TRACE\"}}}" \
  | python3 -c 'import json, sys; [print(h["_source"]["kubernetes"]["pod"]["name"], h["_source"]["shop"]["status"], h["_source"]["shop"]["ms"], "ms") for h in json.load(sys.stdin)["hits"]["hits"]]'
```

In Discover, search `shop.request_id : "ob-trace-…"` (your ID) and expand the document.

✅ **Checkpoint:** the response carries `X-Request-ID: ob-trace-…` (Traefik and nginx passed your header through); exactly one log
document: the pod that served it, status `200`, its duration. That's how you go from "a customer says request X failed" or "the
p99 spiked at 14:03" to the exact line.

> 🧠 In production a tracing system (OpenTelemetry) carries a **trace ID** through every service automatically and links metrics,
> logs and traces. A request ID in logs is the first step, and works with any stack.

---

### ⭐ Step 4 — A Shop Logs Dashboard, Saved to Git

Build three panels with **Lens** (Dashboards → **Create dashboard** → **Create visualization**, data view **Cluster logs**; add the
filter `kubernetes.namespace : "shop" and kubernetes.container.name : "api"` to each):

| Panel | Lens setup |
|---|---|
| `API lines by status` | Bar, vertical stacked · horizontal axis `@timestamp` · vertical **Count** · breakdown `shop.status` |
| `Slowest paths (p95 ms)` | Table · rows `shop.path` (top 5) · metric **Percentile** 95 of `shop.ms` |
| `Errors per pod` | Bar, horizontal · filter adds `and shop.status >= 500` · rows `kubernetes.pod.name` · **Count** |

Save the dashboard as `Shop logs`. Then export it, with everything it references, as NDJSON:

```bash
source ~/codekerdos/labs/p8-env.sh
DID=$(~/codekerdos/labs/kibana.sh GET '/api/saved_objects/_find?type=dashboard&search_fields=title&search=Shop' \
  | python3 -c 'import json, sys; print([o["id"] for o in json.load(sys.stdin)["saved_objects"] if o["attributes"]["title"] == "Shop logs"][0])')
~/codekerdos/labs/kibana.sh POST /api/saved_objects/_export "{\"objects\": [{\"type\": \"dashboard\", \"id\": \"$DID\"}], \"includeReferencesDeep\": true}" \
  > observability/logging/kibana-shop-logs.ndjson
python3 -c 'import json, sys; [print(o.get("type", "summary"), o.get("attributes", {}).get("title", o.get("exportedCount", ""))) for o in map(json.loads, filter(str.strip, open(sys.argv[1])))]' observability/logging/kibana-shop-logs.ndjson
git add observability/logging/kibana-shop-logs.ndjson && git commit -qm "OB-8082: Shop logs dashboard (Kibana saved objects)" && git push -q
```

✅ **Checkpoint:** the export lists `index-pattern Cluster logs`, `dashboard Shop logs` (Lens panels live inside the dashboard),
and a summary line with `exportedCount`. To recreate it on a new cluster: `POST /api/saved_objects/_import?overwrite=true` with
that file.

---

### ⭐ Step 5 — A Log Alert Rule

Metrics alerts cover the SLO. A log rule catches patterns in **content**: here, a burst of 5xx lines from the API. On the free
licence the action writes to an index (`ob-log-alerts`), which you can show on a dashboard or feed to other tools.

```bash
CID=$(~/codekerdos/labs/kibana.sh POST /api/actions/connector '{"name": "log-alerts-index", "connector_type_id": ".index", "config": {"index": "ob-log-alerts", "refresh": true}}' \
  | python3 -c 'import json, sys; print(json.load(sys.stdin)["id"])')
echo "connector: $CID"
python3 - "$CID" > /tmp/rule.json <<'EOF'
import json, sys
query = {"query": {"bool": {"filter": [{"term": {"kubernetes.namespace": "shop"}}, {"term": {"kubernetes.container.name": "api"}},
                                       {"range": {"shop.status": {"gte": 500}}}]}}}
print(json.dumps({
    "name": "Shop API: 5xx burst in logs", "rule_type_id": ".es-query", "consumer": "alerts", "tags": ["shop", "OB-8083"],
    "schedule": {"interval": "1m"},
    "params": {"searchType": "esQuery", "index": ["filebeat-*"], "timeField": "@timestamp", "esQuery": json.dumps(query),
               "size": 5, "threshold": [20], "thresholdComparator": ">", "timeWindowSize": 5, "timeWindowUnit": "m"},
    "actions": [{"id": sys.argv[1], "group": "query matched",
                 "frequency": {"summary": False, "notify_when": "onActionGroupChange", "throttle": None},
                 "params": {"documents": [{"rule": "{{rule.name}}", "date": "{{context.date}}", "value": "{{context.value}}",
                                           "conditions": "{{context.conditions}}"}]}}]}))
EOF
~/codekerdos/labs/kibana.sh POST /api/alerting/rule "$(cat /tmp/rule.json)" | python3 -c 'import json, sys; r=json.load(sys.stdin); print(r.get("id"), r.get("name"), r.get("enabled"), r.get("message", ""))'
```

Now make it fire: 30 % of product requests fail for a few minutes (about 180 failed lines in 5 minutes, above the threshold of 20):

```bash
kubectl create configmap shop-chaos -n shop --from-literal=FAULT_PERCENT=30 --dry-run=client -o yaml | kubectl apply -f -
sleep 240
~/codekerdos/labs/es.sh GET '/ob-log-alerts/_search?size=3&sort=date:desc' | python3 -c 'import json, sys; [print(h["_source"]) for h in json.load(sys.stdin)["hits"]["hits"]]'
kubectl delete configmap shop-chaos -n shop
```

In Kibana: **Stack Management → Rules → Shop API: 5xx burst in logs** shows the alert **Active**, its history, and the action.
Discover with `shop.status >= 500` shows the lines themselves, with `shop.msg` = `request` and status `500`.

✅ **Checkpoint:** the rule is created (`True` = enabled); within about 4 minutes `ob-log-alerts` holds a document like
`{'rule': 'Shop API: 5xx burst in logs', 'value': '183', 'conditions': 'Number of matching documents is greater than 20 …'}`; after the
fault is removed, the alert recovers within about 6 minutes. (Your Prometheus burn-rate alerts may page Slack too: that's the
paging path; this rule is evidence in the logs.)

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 6 — Which Lines Failed to Parse?  ·  *stretch*

`add_error_key` marks lines that aren't JSON. Find them, and decide whether they matter:

```bash
~/codekerdos/labs/es.sh GET '/filebeat-*/_search?size=3' '{"query":{"bool":{"filter":[{"term":{"kubernetes.container.name":"api"}},{"exists":{"field":"error.message"}}]}}}' \
  | python3 -c 'import json, sys; d=json.load(sys.stdin); print(d["hits"]["total"]["value"], "lines"); [print(h["_source"]["error"]["message"][:100], "|", h["_source"]["message"][:80]) for h in d["hits"]["hits"]]'
kubectl rollout restart deployment/shop-api -n shop && kubectl rollout status deployment/shop-api -n shop
```

Restart the api, wait a minute, run the query again, and write `parse-errors.md`: how many, which lines, and whether to keep, fix or
drop them.

✅ **Checkpoint:** usually `0` lines (every line the API writes is JSON, including startup and shutdown); if any appear they're
non-JSON output such as a Python traceback, which you'd want to **keep** (an error key is better than a lost stack trace) and
alert on.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The Fields Disappeared"  ·  ~10 min

> 🎫 **Incident OB-8084 · from Asha:** "Since this morning the Shop logs dashboard is empty and `shop.status >= 500` finds nothing,
> though the logs are there." **Ravi:** "I renamed `message` to `msg` in the Filebeat config. The app's field is called `msg`,
> so it seemed more consistent."

Create the problem (Ravi's change, deployed):

```bash
source ~/codekerdos/labs/p8-env.sh
sed -i 's/fields: \["message"\]/fields: ["msg"]/' observability/logging/filebeat.yaml
git commit -qam "Ravi: consistent field names" && git push -q
kubectl apply -f observability/logging/filebeat.yaml
kubectl rollout status daemonset/filebeat-beat-filebeat -n logging --timeout=180s
sleep 60
```

Investigate:

```bash
~/codekerdos/labs/es.sh GET '/filebeat-*/_count' '{"query":{"bool":{"filter":[{"term":{"kubernetes.container.name":"api"}},{"range":{"@timestamp":{"gte":"now-1m"}}}]}}}'
~/codekerdos/labs/es.sh GET '/filebeat-*/_count' '{"query":{"bool":{"filter":[{"exists":{"field":"shop.status"}},{"range":{"@timestamp":{"gte":"now-1m"}}}]}}}'
~/codekerdos/labs/es.sh GET '/filebeat-*/_search?size=1&sort=@timestamp:desc&q=kubernetes.container.name:api' \
  | python3 -c 'import json, sys; s=json.load(sys.stdin)["hits"]["hits"][0]["_source"]; print(sorted(s)); print(s["message"][:120])'
kubectl get beat filebeat -n logging -o yaml | grep -A3 decode_json_fields
```

1. What does `fields:` in `decode_json_fields` refer to, and why did Ravi's change silently stop the parsing?
2. Fix it, deploy, and prove new documents have fields again.
3. How would you have caught this before the dashboard went empty?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `fields:` names the **event field that holds the JSON text**, which is Filebeat's `message` (the whole log line). `msg` is a key
   **inside** the JSON, which doesn't exist on the event before decoding. A processor whose source field is missing does nothing
   and reports no error (`add_error_key` only reports JSON that can't be parsed), so lines still arrive (first count in the
   hundreds) but without `shop.*` (second count `0`, the document's keys have no `shop`).
2. Put it back, deploy, check:

```bash
source ~/codekerdos/labs/p8-env.sh
sed -i 's/fields: \["msg"\]/fields: ["message"]/' observability/logging/filebeat.yaml
kubectl apply -f observability/logging/filebeat.yaml
kubectl rollout status daemonset/filebeat-beat-filebeat -n logging --timeout=180s
sleep 60
~/codekerdos/labs/es.sh GET '/filebeat-*/_count' '{"query":{"bool":{"filter":[{"exists":{"field":"shop.status"}},{"range":{"@timestamp":{"gte":"now-1m"}}}]}}}'
git commit -qam "OB-8084: decode_json_fields reads the event field message, not a key inside the JSON" && git push -q
```

   The count of documents with `shop.status` in the last minute is back in the hundreds; the dashboard fills from that moment (the
   gap stays: documents aren't re-parsed after indexing).
3. Monitor the **parsing itself**: a log rule (like Step 5) that fires when api lines in the last 5 minutes have **no**
   `shop.status`, or a ratio "parsed ÷ all api lines" on the dashboard. And test pipeline changes on a copy first (a staging
   cluster, or Filebeat's `-e -d "processors"` locally against a sample file).

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0808/incident.md <<'EOF'
Symptom: <what the dashboard and queries showed>
Cause:   <why the fields disappeared>
Fix:     <the change, the proof, and how to catch it earlier>
EOF
vim ~/codekerdos/labs/0808/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0808/incident.md <<'EOF'
Symptom: Shop logs dashboard empty and shop.status queries found nothing, while api log lines still arrived in Elasticsearch with the JSON only in message
Cause:   Ravi changed decode_json_fields fields from message to msg; fields names the event field holding the JSON text, msg only exists inside the JSON, so the processor found no source field and silently did nothing
Fix:     fields back to ["message"], Filebeat rolled out, documents with shop.status in the last minute back in the hundreds; catch it earlier with a log rule on api lines missing shop.status and by testing pipeline changes on a copy first
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0808/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Applications log in a shared schema (Elastic Common Schema, or OpenTelemetry's log data model): `log.level`, `trace.id`,
  `http.response.status_code`… so dashboards and rules work across services.
- Heavier parsing goes into Elasticsearch **ingest pipelines** (versioned, testable with the `_simulate` API) or Logstash.
- Kibana objects (data views, dashboards, rules) are managed as code: saved-object exports in Git, the Terraform `elasticstack`
  provider, or the API from CI.
- Log alerts page through a paid connector or through Alertmanager/an incident tool via webhook; free-tier teams send the index
  documents onward with a small consumer.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0808
cat > ~/codekerdos/labs/0808/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0808 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0808/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0808; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
es() { "$LABS/es.sh" "$@" 2>/dev/null; }
kb() { "$LABS/kibana.sh" "$@" 2>/dev/null; }
c_proc()    { k get beat filebeat -n logging -o json | pj 'json.dumps(d["spec"]["config"])' | grep -q '"fields": \["message"\]' \
              && raw "$GHUSER/ob-shop-k8s" observability/logging/filebeat.yaml | grep -q 'fields: \["message"\]'; }
c_fields()  { [ "$(es GET '/filebeat-*/_count' '{"query":{"bool":{"filter":[{"exists":{"field":"shop.status"}},{"range":{"@timestamp":{"gte":"now-5m"}}}]}}}' | pj 'd["count"]')" -gt 50 ]; }
c_dv()      { [ "$(kb GET /api/data_views/data_view/cluster-logs | pj 'd["data_view"]["title"]')" = "filebeat-*" ]; }
c_kql()     { filled "$DIR/kql.md" && [ "$(grep -cE '^[1-5]\. .*Query: .+ · ' "$DIR/kql.md")" -eq 5 ] && grep -q 'shop.status' "$DIR/kql.md"; }
c_trace()   { T=$(cat "$DIR/trace-id.txt" 2>/dev/null); [ -n "$T" ] && [ "$(es GET '/filebeat-*/_count' "{\"query\":{\"term\":{\"shop.request_id\":\"$T\"}}}" | pj 'd["count"]')" -ge 1 ]; }
c_dash()    { [ "$(kb GET '/api/saved_objects/_find?type=dashboard&search_fields=title&search=Shop' | pj 'sum(1 for o in d["saved_objects"] if o["attributes"]["title"] == "Shop logs")')" -ge 1 ] \
              && raw "$GHUSER/ob-shop-k8s" observability/logging/kibana-shop-logs.ndjson | grep -q '"type":"dashboard"'; }
c_rule()    { kb GET '/api/alerting/rules/_find?search=OB-8083&search_fields=tags' | pj '[r["rule_type_id"] for r in d["data"]]' | grep -q "'.es-query'"; }
c_fired()   { [ "$(es GET '/ob-log-alerts/_count' | pj 'd["count"]')" -ge 1 ] && ! k get configmap shop-chaos -n shop >/dev/null 2>&1; }
c_incident(){ incident "$DIR/incident.md"; }
c_parse()   { filled "$DIR/parse-errors.md"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Filebeat decodes message (live and in Git)"          "Step 1 / Fix-it" c_proc
check 15 core    "New api documents have shop.* fields"                "Step 1" c_fields
check 5  core    "Data view cluster-logs on filebeat-*"                "Step 2" c_dv
check 10 core    "kql.md: five queries with answers"                   "Step 2" c_kql
check 10 core    "Your request ID found in the logs"                   "Step 3" c_trace
check 10 core    "Dashboard Shop logs saved and exported to Git"       "Step 4" c_dash
check 10 core    "Elasticsearch query rule OB-8083"                    "Step 5" c_rule
check 15 core    "The rule fired into ob-log-alerts; fault removed"    "Step 5" c_fired
check 15 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 5  stretch "parse-errors.md"                                     "Step 6" c_parse
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0808/verify.sh.tmp ~/codekerdos/labs/0808/verify.sh && chmod +x ~/codekerdos/labs/0808/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0808/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0808/verify.sh
```

| Check | Points |
|---|---|
| JSON decoded into fields | 25 |
| Data view, KQL and the request trace | 25 |
| Dashboard in Git | 10 |
| The log rule and its firing | 25 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0808/verify-result.txt`
2. `kql.md` and `incident.md` from `~/codekerdos/labs/0808`
3. A screenshot of the **Shop logs** dashboard during Step 5 (status 500 bars visible)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No `shop` object on new documents | Processor indentation, or Filebeat not rolled out | `kubectl get beat filebeat -n logging -o yaml \| grep -A12 'if:'`; `kubectl rollout status daemonset/filebeat-beat-filebeat -n logging` |
| `shop.status` is `text`, ranges don't work | The first documents mapped it differently | New backing index fixes it: `es.sh POST /filebeat-9.6.0/_rollover`; then refresh the data view's fields |
| `kibana.sh`: `Kibana not reachable` | Kibana restarting, or port 15601 busy | `kubectl get kibana -n logging` |
| Rule API: `"statusCode":400` | A typo in the JSON, or a field name | Read the `message`; compare with `/tmp/rule.json`; or create the same rule in **Stack Management → Rules → Create rule → Elasticsearch query** |
| `ob-log-alerts` doesn't exist | The rule hasn't fired yet, or fewer than 20 errors in 5 minutes | Check `FAULT_PERCENT` is active (`promq.sh 'shop_fault_percent'`) and the customers are running |
| Discover: `No results` | Time range or data view | Last 15 minutes, data view **Cluster logs** |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep everything: Mini Project 7 uses it.

```bash
kubectl delete configmap shop-chaos -n shop --ignore-not-found
~/codekerdos/labs/obs-ui.sh stop
rm -f ~/codekerdos/labs/0808/start-lab.sh /tmp/rule.json
~/codekerdos/labs/k8s-pause.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Structured logs become fields at the shipper (`decode_json_fields` with a condition and a target); then everything is cheap.
- A data view + KQL lets anyone ask real questions: `kubernetes.namespace : "shop" and shop.status >= 500`.
- A request ID links one customer request to its log line; tracing generalises it.
- Kibana dashboards and rules are code too: saved-object NDJSON in Git, rules through the API.
- Processors fail silently when their source field is missing: monitor the parsing, not only the data.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Ingest pipelines and the `_simulate` API
- ES|QL (Elasticsearch's piped query language)
- Spaces, roles and field-level security in Kibana

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [decode_json_fields](https://www.elastic.co/docs/reference/beats/filebeat/decode-json-fields) · [Conditional processors](https://www.elastic.co/docs/reference/beats/filebeat/defining-processors)
- [KQL](https://www.elastic.co/docs/explore-analyze/query-filter/languages/kql) · [Data views](https://www.elastic.co/docs/explore-analyze/find-and-organize/data-views) · [Lens](https://www.elastic.co/docs/explore-analyze/visualize/lens)
- [Elasticsearch query rule](https://www.elastic.co/docs/explore-analyze/alerting/alerts/rule-type-es-query) · [Index connector](https://www.elastic.co/docs/reference/kibana/connectors-kibana/index-action-type) · [Saved objects export](https://www.elastic.co/docs/api/doc/kibana/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0809 — Distributed Tracing: OpenTelemetry and Grafana Tempo](../session-50-tracing-loki/0809-opentelemetry-tempo.md)
