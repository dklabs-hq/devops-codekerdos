# 0807 — Central Logging: Elasticsearch, Kibana and Filebeat on Kubernetes

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 8 · Monitoring, Logging & Security | 49 · Central logging with ELK | ⭐ Core 55 min · 🚀 Stretch 10 min | 🟢 A 10 GiB disk for Elasticsearch (about US$0.03 a day); no new nodes | ECK operator 3.6.0, Elasticsearch 9.6.0, Kibana 9.6.0, Filebeat 9.6.0, Helm |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Metrics say **that** something is wrong and how much. Logs say **what** happened, line by line. On Kubernetes, `kubectl logs`
isn't enough: logs vanish with the pod, live on many nodes, and you can't search a week across 40 pods with it. **Central
logging** ships every container's lines to one searchable store, with metadata, and keeps them for a set time.

| Part | Role | In this lab |
|---|---|---|
| **Filebeat** (DaemonSet) | On each node: reads `/var/log/containers/*.log`, adds pod/namespace/node metadata, ships in batches | Beat `filebeat` |
| **Elasticsearch** | Stores documents in **indices** (here a **data stream** with daily-ish backing indices), searches them in milliseconds | Elasticsearch `logs`, 1 node, 10 GiB |
| **Kibana** | Search (Discover, KQL), dashboards, alerting rules on logs | Kibana `logs` |
| **ECK** (Elastic Cloud on Kubernetes) | An **operator**: you declare `Elasticsearch`, `Kibana`, `Beat` objects; it creates StatefulSets, TLS certificates, users and passwords | namespace `elastic-system` |
| **ILM** (index lifecycle management) | Rolls indices over and deletes old ones | delete after 3 days |

```text
 node 1: containers ─► /var/log/containers/*.log ─► Filebeat ─┐  TLS + an ECK-made user
 node 2: containers ─► /var/log/containers/*.log ─► Filebeat ─┼────────────────────────► Elasticsearch "logs" ──► Kibana "logs"
                         (+ kubernetes.namespace, pod, node)  ┘                          data stream filebeat-9.6.0   https://localhost:5601
                                                                                         ILM: roll over daily, delete after 3 days
```

![Central logging with ECK: the ECK operator in elastic-system creates Elasticsearch, Kibana and Filebeat from three custom resources in the logging namespace; Filebeat runs on every worker node, reads the container log files, adds Kubernetes metadata and ships them over TLS to a one-node Elasticsearch with a 10 GiB volume; documents land in the filebeat-9.6.0 data stream, rolled over and deleted after 3 days by an ILM policy; Kibana reads Elasticsearch; both are reached only through kubectl port-forward with the elastic user's password from a Secret](images/0807-elk-on-kubernetes.svg)

> 💰 **Logging is where budgets go to die.** Every line is stored, indexed and kept. A chatty service at 100 lines a second makes
> about 8.6 million documents a day. Retention, sampling and dropping noise are cost decisions, not afterthoughts.

### Your scenario

> 🎫 **Ticket OB-8071 · from Meera:** "When the game day hit, we had to `kubectl logs` pod by pod. I want every container's logs in
> one place, searchable, for 3 days. No public endpoints, no passwords in Git, and it must survive a node restart."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Install an operator with Helm and run Elasticsearch and Kibana as custom resources
- Ship container logs with a Filebeat DaemonSet and Kubernetes autodiscover, and explain why it needs node access
- Use Elasticsearch's REST API safely (TLS verified, credentials never on the command line)
- Explain indices, data streams, shards and replicas, and set retention with ILM
- Recognise and recover from Elasticsearch's disk watermarks blocking writes

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Labs 0801–0806 | `kubectl get nodes`: 3 `Ready`; the shop serves products |
| Room for Elasticsearch | `kubectl describe nodes \| grep -A6 'Allocated resources'`: each worker below about 60 % of memory requests |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0807
cat > ~/codekerdos/labs/0807/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0807 — Start here. Namespace logging, the Elastic Helm repository, the ECK manifests in ob-shop-k8s (kept if present) and
# ~/codekerdos/labs/es.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0807"; mkdir -p "$W" && cd "$W"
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
FREE=$(kubectl get nodes -l '!node-role.kubernetes.io/control-plane' -o name | wc -l)
[ "$FREE" -ge 2 ] || { echo "  ✖ need 2 worker nodes (paused? → ~/codekerdos/labs/k8s-resume.sh)"; exit 1; }
ok "$FREE worker nodes"
kubectl create namespace logging --dry-run=client -o yaml | kubectl apply -f - >/dev/null
# Filebeat reads files on the nodes (hostPath, root): only this namespace allows it.
kubectl label namespace logging pod-security.kubernetes.io/enforce=privileged pod-security.kubernetes.io/warn=baseline \
  app.kubernetes.io/part-of=observability --overwrite >/dev/null
ok "namespace logging (Pod Security: privileged for Filebeat, warnings at baseline)"
helm repo add elastic https://helm.elastic.co >/dev/null 2>&1 || true
helm repo update elastic >/dev/null && ok "Helm repository elastic"
mkdir -p "$R/observability/logging"
[ -f "$R/observability/logging/elasticsearch.yaml" ] || cat > "$R/observability/logging/elasticsearch.yaml" <<'EOF'
# Elasticsearch for the cluster's logs (lab 0807), managed by the ECK operator. One node: a lab, not a production cluster.
# TLS and the "elastic" user's password are created by ECK; nothing is exposed outside the cluster.
apiVersion: elasticsearch.k8s.elastic.co/v1
kind: Elasticsearch
metadata:
  name: logs
  namespace: logging
spec:
  version: 9.6.0
  nodeSets:
    - name: default
      count: 1
      config:
        node.store.allow_mmap: false       # no need to raise vm.max_map_count on the nodes (fine for a lab; see In production)
      podTemplate:
        spec:
          containers:
            - name: elasticsearch
              env:
                - name: ES_JAVA_OPTS
                  value: "-Xms1g -Xmx1g"   # heap = half the container's memory
              resources:
                requests:
                  cpu: 250m
                  memory: 2Gi
                limits:
                  memory: 2Gi
      volumeClaimTemplates:
        - metadata:
            name: elasticsearch-data
          spec:
            accessModes: ["ReadWriteOnce"]
            resources:
              requests:
                storage: 10Gi
EOF
[ -f "$R/observability/logging/kibana.yaml" ] || cat > "$R/observability/logging/kibana.yaml" <<'EOF'
# Kibana for the logs (lab 0807): connects to Elasticsearch "logs" with credentials ECK manages
apiVersion: kibana.k8s.elastic.co/v1
kind: Kibana
metadata:
  name: logs
  namespace: logging
spec:
  version: 9.6.0
  count: 1
  elasticsearchRef:
    name: logs
  podTemplate:
    spec:
      containers:
        - name: kibana
          env:
            - name: NODE_OPTIONS
              value: "--max-old-space-size=700"
          resources:
            requests:
              cpu: 100m
              memory: 1Gi
            limits:
              memory: 1Gi
EOF
[ -f "$R/observability/logging/filebeat.yaml" ] || cat > "$R/observability/logging/filebeat.yaml" <<'EOF'
# Filebeat on every worker node (lab 0807): reads the containers' log files, adds Kubernetes metadata, ships to Elasticsearch.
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
ok "observability/logging/{elasticsearch,kibana,filebeat}.yaml"
cat > "$HOME/codekerdos/labs/es.sh" <<'EOF'
#!/usr/bin/env bash
# es.sh METHOD PATH [JSON] — Elasticsearch's REST API as the "elastic" user, through a short-lived port-forward.
# TLS is verified against ECK's own CA; the password goes to curl on standard input, never on the command line.
set -u
M=$1; P=$2; B=${3:-}; PF=""
CA=$(mktemp); trap 'rm -f "$CA"; [ -n "$PF" ] && kill "$PF" 2>/dev/null' EXIT
PW=$(kubectl get secret logs-es-elastic-user -n logging -o jsonpath='{.data.elastic}' | base64 -d)
kubectl get secret logs-es-http-certs-public -n logging -o jsonpath='{.data.ca\.crt}' | base64 -d > "$CA"
kubectl port-forward -n logging svc/logs-es-http 19200:9200 >/dev/null 2>&1 & PF=$!
H=logs-es-http.logging.svc
timeout 30 sh -c 'until curl -s -o /dev/null --cacert "$1" --resolve "$2:19200:127.0.0.1" "https://$2:19200"; do sleep 1; done' _ "$CA" "$H" \
  || { echo "✖ Elasticsearch not reachable" >&2; exit 1; }
curl -s --cacert "$CA" --resolve "$H:19200:127.0.0.1" -X "$M" -H 'Content-Type: application/json' ${B:+--data "$B"} --config - "https://$H:19200$P" <<CFG
user = "elastic:$PW"
CFG
echo
EOF
chmod +x "$HOME/codekerdos/labs/es.sh"; ok "es.sh"
echo "READY — next: Step 1"
START_SH
mv ~/codekerdos/labs/0807/start-lab.sh.tmp ~/codekerdos/labs/0807/start-lab.sh && chmod +x ~/codekerdos/labs/0807/start-lab.sh && ~/codekerdos/labs/0807/start-lab.sh
```

</details>

✅ **Checkpoint:** `2 worker nodes`, the namespace, the repository, the three manifests, `es.sh`, `READY`.

---

### ⭐ Step 1 — The ECK Operator

```bash
helm upgrade --install elastic-operator elastic/eck-operator --version 3.6.0 -n elastic-system --create-namespace --wait
helm list -n elastic-system
kubectl get pods -n elastic-system
kubectl get crd | grep k8s.elastic.co
kubectl logs -n elastic-system statefulset/elastic-operator --tail=5
```

✅ **Checkpoint:** `elastic-operator … deployed eck-operator-3.6.0`; `elastic-operator-0` `1/1 Running`; CRDs such as
`elasticsearches.elasticsearch.k8s.elastic.co`, `kibanas.kibana.k8s.elastic.co`, `beats.beat.k8s.elastic.co`.

> 🧠 **Operator pattern** (you met it with Prometheus): a controller that knows how to run one piece of software. You write 30
> lines of "what"; it creates the StatefulSet, Services, certificates, users and secrets, and handles upgrades in the right order.

---

### ⭐ Step 2 — Elasticsearch

```bash
source ~/codekerdos/labs/p8-env.sh
less observability/logging/elasticsearch.yaml
kubectl apply -f observability/logging/elasticsearch.yaml
kubectl get elasticsearch -n logging -w
```

Wait for `HEALTH green` and `PHASE Ready` (2–4 minutes; Ctrl+C ends the watch). Then look at what the operator made, and talk to the
cluster:

```bash
kubectl get statefulset,pod,svc,pvc,secret -n logging
~/codekerdos/labs/es.sh GET /
~/codekerdos/labs/es.sh GET '/_cluster/health?pretty'
~/codekerdos/labs/es.sh GET '/_cat/nodes?v&h=name,heap.percent,ram.percent,disk.used_percent,node.role'
```

| Setting in `elasticsearch.yaml` | Why |
|---|---|
| `count: 1` | One node: no high availability, fine for a lab. Production: 3 master-eligible nodes across zones |
| `ES_JAVA_OPTS: -Xms1g -Xmx1g`, memory `2Gi` | Heap = half the container; the rest is file cache, which makes searches fast |
| `node.store.allow_mmap: false` | Avoids raising the nodes' `vm.max_map_count`; costs some performance |
| `volumeClaimTemplates` 10 Gi | Data survives pod restarts and node pauses; encrypted gp3 (lab 0608) |
| No `http.service.type` | ClusterIP only: nothing outside the cluster can reach it |

| ECK created | For |
|---|---|
| `logs-es-default` StatefulSet, PVC `elasticsearch-data-logs-es-default-0` | The node and its disk |
| `logs-es-http` Service (9200, TLS) | Clients: Kibana, Filebeat, you |
| Secret `logs-es-elastic-user` | The superuser's generated password (key `elastic`) |
| Secret `logs-es-http-certs-public` | The CA that signed the HTTP certificate: `es.sh` verifies TLS with it |

✅ **Checkpoint:** `GET /` prints `"cluster_name" : "logs"` and `"number" : "9.6.0"`; health `"status" : "green"`, 1 node; the
node line shows heap and disk use with roles like `cdfhilmrstw`.

---

### ⭐ Step 3 — Kibana

```bash
source ~/codekerdos/labs/p8-env.sh
kubectl apply -f observability/logging/kibana.yaml
kubectl get kibana -n logging -w
```

When it's `green` (about 2 minutes), open it:

```bash
~/codekerdos/labs/obs-ui.sh start
kubectl get secret logs-es-elastic-user -n logging -o jsonpath='{.data.elastic}' | base64 -d; echo
```

Browse to https://localhost:5601 (accept the certificate warning: ECK's own CA signed it), sign in as `elastic` with that password.

✅ **Checkpoint:** `logs green`; Kibana's home page opens. **Stack Management → Index Management** shows no Filebeat data yet.

> 🔐 `elastic` is a superuser, like `root`. Use it to set things up, then give people their own users with limited roles (In
> Production).

---

### ⭐ Step 4 — Filebeat on Every Node

```bash
source ~/codekerdos/labs/p8-env.sh
less observability/logging/filebeat.yaml
kubectl apply -f observability/logging/filebeat.yaml
kubectl get beat -n logging -w
```

| In `filebeat.yaml` | Why |
|---|---|
| `kubernetes` autodiscover, `hints.enabled` | One input per container, created and removed as pods come and go; pods can tune it with `co.elastic.logs/*` annotations |
| `filestream`, `paths: /var/log/containers/*-<container id>.log`, `container` parser | The kubelet writes each container's output there; the parser strips the runtime's prefix |
| `prospector.scanner.symlinks: true` | `/var/log/containers` holds **symlinks** into `/var/log/pods` (both mounted, read-only) |
| `drop_event` for namespace `logging` | Filebeat shipping Elasticsearch's logs into Elasticsearch: a feedback loop of noise |
| `index.number_of_replicas: 0` | One node can't hold a replica; without this the cluster stays `yellow` |
| ClusterRole `get/list/watch` pods, namespaces, nodes | To add metadata. Read-only, nothing else |
| `runAsUser: 0`, hostPath mounts | The log files belong to root on the node: the reason `logging` isn't `restricted` |

When the Beat is `green` with 2 of 2 available (one per worker), check the data arriving:

```bash
~/codekerdos/labs/es.sh GET '/_data_stream?pretty' | grep -E '"name"|"status"|"ilm_policy"'
~/codekerdos/labs/es.sh GET '/_cat/indices?v&h=index,health,docs.count,store.size&expand_wildcards=all' | grep -E 'index|filebeat'
~/codekerdos/labs/es.sh GET '/filebeat-*/_search?size=0' '{"aggs":{"ns":{"terms":{"field":"kubernetes.namespace","size":10}}}}' \
  | python3 -c 'import json, sys; [print("%8d  %s" % (b["doc_count"], b["key"])) for b in json.load(sys.stdin)["aggregations"]["ns"]["buckets"]]'
~/codekerdos/labs/es.sh GET '/filebeat-*/_search?size=1&sort=@timestamp:desc&q=kubernetes.container.name:api' \
  | python3 -c 'import json, sys; s=json.load(sys.stdin)["hits"]["hits"][0]["_source"]; print(s["message"]); print({k: s["kubernetes"][k] for k in ("namespace", "node", "pod")})'
```

✅ **Checkpoint:** a data stream `filebeat-9.6.0`, status `GREEN`, ILM policy `filebeat`; one backing index `.ds-filebeat-9.6.0-…`
with thousands of documents; counts per namespace (`shop` on top, then `kube-system`, `monitoring`…, but **no** `logging`); the newest api line is your app's JSON as **one string** in `message`, with the pod, namespace and node as fields.

> 🧠 The app's JSON (`"level"`, `"status"`, `"request_id"`) is still just text inside `message`: you can't yet ask for "status 500
> in the last hour". Lab 0808 turns it into fields.

---

### ⭐ Step 5 — Retention: Three Days, Then Gone

Filebeat created an ILM policy called `filebeat` (roll over at 50 GB or 30 days, never delete). For us that's "keep everything
forever on a 10 GiB disk". Replace it:

```bash
~/codekerdos/labs/es.sh GET '/_ilm/policy/filebeat?pretty' | head -30
~/codekerdos/labs/es.sh PUT /_ilm/policy/filebeat '{
  "policy": {
    "phases": {
      "hot":    { "actions": { "rollover": { "max_age": "1d", "max_primary_shard_size": "2gb" } } },
      "delete": { "min_age": "3d", "actions": { "delete": {} } }
    },
    "_meta": { "managed_by": "ob-shop-k8s lab 0807", "ticket": "OB-8071" }
  }
}'
~/codekerdos/labs/es.sh GET '/_ilm/policy/filebeat' | python3 -c 'import json, sys; p=json.load(sys.stdin)["filebeat"]["policy"]["phases"]; print({k: v.get("min_age", "0ms") for k, v in p.items()}, p["hot"]["actions"]["rollover"])'
~/codekerdos/labs/es.sh GET '/.ds-filebeat-*/_ilm/explain?pretty' | grep -E '"index"|"phase"|"policy"' | head -6
```

Save the policy in Git too, so it can be recreated (the cluster is deleted after lab 0816):

```bash
source ~/codekerdos/labs/p8-env.sh
~/codekerdos/labs/es.sh GET '/_ilm/policy/filebeat' | python3 -c 'import json, sys; json.dump({"policy": json.load(sys.stdin)["filebeat"]["policy"]}, sys.stdout, indent=2)' \
  > observability/logging/ilm-filebeat.json
git add observability/logging && git commit -qm "OB-8071: ECK logging stack, 3-day retention" && git push -q
```

| Concept | Here |
|---|---|
| **Data stream** `filebeat-9.6.0` | One name to write to; behind it, hidden **backing indices** `.ds-filebeat-9.6.0-<date>-000001`, `-000002`… |
| **Rollover** | A new backing index each day (or at 2 GB): old ones stop changing and can be deleted whole |
| **Delete phase** `min_age: 3d` | 3 days after rollover the index is deleted: whole days of logs disappear at once, cheaply |
| **Shards and replicas** | Each index is 1 primary shard here; replicas 0 (one node) |

✅ **Checkpoint:** `{'hot': '0ms', 'delete': '3d'} {'max_age': '1d', 'max_primary_shard_size': '2gb'}`; the explain shows the
backing index with `"policy" : "filebeat"` in phase `hot`; `ilm-filebeat.json` committed.

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 6 — How Much Does Logging Cost?  ·  *stretch*

```bash
~/codekerdos/labs/es.sh GET '/_cat/indices/.ds-filebeat-*?v&h=index,docs.count,pri.store.size,creation.date.string'
~/codekerdos/labs/es.sh GET '/filebeat-*/_count' '{"query":{"range":{"@timestamp":{"gte":"now-1h"}}}}'
~/codekerdos/labs/es.sh GET '/filebeat-*/_search?size=0' '{"query":{"range":{"@timestamp":{"gte":"now-1h"}}},"aggs":{"c":{"terms":{"field":"kubernetes.container.name","size":5}}}}' \
  | python3 -c 'import json, sys; [print("%8d  %s" % (b["doc_count"], b["key"])) for b in json.load(sys.stdin)["aggregations"]["c"]["buckets"]]'
```

Write `~/codekerdos/labs/0807/sizing.md`: documents per hour, average bytes per document (store size ÷ documents), the projected
size of 3 days, the top 3 containers by volume, and one way to cut the biggest one.

✅ **Checkpoint:** tens of thousands of documents per hour, a few hundred bytes each; 3 days fit easily in 10 GiB; the top
containers are usually `api` and `web` (nginx access logs from the customers), then system pods such as `cilium-agent`. Ways to cut: drop health-check lines, sample
access logs, lower log levels, or annotate noisy pods with `co.elastic.logs/enabled: "false"`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "Logs Stopped at 11:02"  ·  ~12 min

> 🎫 **Incident OB-8072 · from Ravi:** "I wanted an early warning before the Elasticsearch disk fills, so I lowered the disk
> watermarks. Now Kibana shows nothing new since 11:02. Elasticsearch is green, Filebeat pods are running. The disk is 5 % full!"

Create the problem (Ravi's settings):

```bash
~/codekerdos/labs/es.sh PUT /_cluster/settings '{"persistent":{"cluster.routing.allocation.disk.watermark.low":"1%","cluster.routing.allocation.disk.watermark.high":"1%","cluster.routing.allocation.disk.watermark.flood_stage":"1%"}}'
sleep 60
~/codekerdos/labs/es.sh GET '/filebeat-*/_count' '{"query":{"range":{"@timestamp":{"gte":"now-1m"}}}}'
```

Investigate:

```bash
kubectl logs -n logging -l beat.k8s.elastic.co/name=filebeat --tail=200 | grep -iE 'block|429|flood' | tail -3
~/codekerdos/labs/es.sh GET '/.ds-filebeat-*/_settings/index.blocks*?pretty'
~/codekerdos/labs/es.sh GET '/_cat/allocation?v&h=node,disk.percent,disk.used,disk.total'
~/codekerdos/labs/es.sh GET '/_cluster/settings?pretty'
~/codekerdos/labs/es.sh GET '/_cluster/health?filter_path=status'
```

1. Why can't Filebeat write, though the disk is almost empty and the cluster is green?
2. Fix it so Elasticsearch accepts writes again, and prove it.
3. Were the logs from the gap lost? Explain.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. Watermarks are **percentages of disk used**. With the flood stage at `1%`, a disk that's 5 % used is "over" it, so Elasticsearch
   protected itself: it put `index.blocks.read_only_allow_delete: true` on every index on that node. Writes fail with
   `cluster_block_exception … disk usage exceeded flood-stage watermark` (HTTP 429), which is what Filebeat logs. Health stays
   green because all shards are still **allocated**; health doesn't measure writability. (Real early warnings come from monitoring
   `disk.percent`, not from lowering the thresholds that make Elasticsearch stop.)
2. Reset the three settings to their defaults (85 %, 90 %, 95 %) by setting them to `null`. Since 7.4 Elasticsearch removes the
   block by itself once usage is below the high watermark (checked every 30 s):

```bash
~/codekerdos/labs/es.sh PUT /_cluster/settings '{"persistent":{"cluster.routing.allocation.disk.watermark.low":null,"cluster.routing.allocation.disk.watermark.high":null,"cluster.routing.allocation.disk.watermark.flood_stage":null}}'
sleep 60
~/codekerdos/labs/es.sh GET '/_cluster/settings?pretty'
~/codekerdos/labs/es.sh GET '/.ds-filebeat-*/_settings/index.blocks*?pretty'
~/codekerdos/labs/es.sh GET '/filebeat-*/_count' '{"query":{"range":{"@timestamp":{"gte":"now-1m"}}}}'
```

   `"persistent" : { }`; no `blocks` in the settings (`{ }`); the count of the last minute is in the hundreds again.
3. No, not here. Filebeat only advances its position in each file (its **registry**) after Elasticsearch acknowledges a batch, so
   it retried and then sent the backlog; the gap fills in Kibana. Logs **are** lost if the block lasts longer than the files stay on
   the node: the kubelet rotates container logs at 10 MiB and keeps a few files, and a deleted pod's logs go with it.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0807/incident.md <<'EOF'
Symptom: <what Kibana, Filebeat and Elasticsearch showed>
Cause:   <why writes failed>
Fix:     <the change, the proof, and whether data was lost>
EOF
vim ~/codekerdos/labs/0807/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0807/incident.md <<'EOF'
Symptom: no new log documents after the change; Filebeat logged 429 cluster_block_exception (flood-stage watermark); Elasticsearch health green, disk about 5 % used
Cause:   Ravi set the disk watermarks (low, high, flood_stage) to 1 % used; the 5 %-full disk exceeded the flood stage, so Elasticsearch set index.blocks.read_only_allow_delete on every index
Fix:     reset the three watermark settings to null (defaults 85/90/95 %); Elasticsearch released the block by itself, writes resumed, Filebeat sent the backlog from its registry so nothing was lost; disk early warning belongs in monitoring, not in the watermarks
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0807/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Three dedicated master-eligible nodes plus data nodes across zones, replicas ≥ 1, snapshots to S3 (snapshot lifecycle
  management), `vm.max_map_count` raised instead of `allow_mmap: false`.
- Hot–warm–cold tiers and searchable snapshots for long retention at lower cost; or a managed service (Elastic Cloud, Amazon
  OpenSearch Service).
- Per-team users and roles (read-only on their namespaces' logs), single sign-on, audit logging; `elastic` locked away.
- Filebeat (or Elastic Agent) configured to drop noise at the source; a separate pipeline for security logs with longer retention.
- Alert on Elasticsearch itself: disk percent, heap, rejected writes, ingest lag.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0807
cat > ~/codekerdos/labs/0807/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0807 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0807/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0807; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
c_eck()     { [ "$(helm list -n elastic-system -o json 2>/dev/null | pj '[r["chart"] for r in d if r["name"] == "elastic-operator"][0]')" = eck-operator-3.6.0 ]; }
c_es()      { [ "$(k get elasticsearch logs -n logging -o jsonpath='{.status.health} {.status.phase} {.spec.version}')" = "green Ready 9.6.0" ]; }
c_kb()      { [ "$(k get kibana logs -n logging -o jsonpath='{.status.health}')" = green ]; }
c_fb()      { [ "$(k get beat filebeat -n logging -o jsonpath='{.status.health}')" = green ] \
              && [ "$(k get beat filebeat -n logging -o jsonpath='{.status.availableNodes}')" -ge 2 ]; }
c_psa()     { [ "$(k get ns logging -o jsonpath='{.metadata.labels.pod-security\.kubernetes\.io/enforce}')" = privileged ] \
              && [ "$(k get ns shop -o jsonpath='{.metadata.labels.pod-security\.kubernetes\.io/enforce}')" = restricted ]; }
c_shoplogs(){ [ "$(es GET '/filebeat-*/_count' '{"query":{"bool":{"filter":[{"term":{"kubernetes.namespace":"shop"}},{"range":{"@timestamp":{"gte":"now-10m"}}}]}}}' | pj 'd["count"]')" -gt 100 ]; }
c_nolog()   { [ "$(es GET '/filebeat-*/_count' '{"query":{"term":{"kubernetes.namespace":"logging"}}}' | pj 'd["count"]')" = 0 ]; }
c_ilm()     { [ "$(es GET /_ilm/policy/filebeat | pj 'd["filebeat"]["policy"]["phases"]["delete"]["min_age"]')" = 3d ] \
              && raw "$GHUSER/ob-shop-k8s" observability/logging/ilm-filebeat.json | grep -q '"delete"'; }
c_git()     { for f in elasticsearch kibana filebeat; do raw "$GHUSER/ob-shop-k8s" "observability/logging/$f.yaml" | grep -q 'k8s.elastic.co' || return 1; done; }
c_secret()  { ! git -C "$REPO" grep -qiE 'elastic:[A-Za-z0-9]{12,}' 2>/dev/null && ! git -C "$REPO" ls-files | grep -qiE '(^|/)(secrets|backups)/'; }
c_water()   { [ "$(es GET /_cluster/settings | pj 'json.dumps(d["persistent"])')" = "{}" ] \
              && ! es GET '/.ds-filebeat-*/_settings/index.blocks*' | grep -q read_only_allow_delete; }
c_incident(){ incident "$DIR/incident.md"; }
c_sizing()  { filled "$DIR/sizing.md" && [ "$(wc -l < "$DIR/sizing.md")" -ge 4 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "ECK operator 3.6.0"                                  "Step 1" c_eck
check 10 core    "Elasticsearch logs: green, Ready, 9.6.0"             "Step 2" c_es
check 5  core    "Kibana logs: green"                                  "Step 3" c_kb
check 10 core    "Filebeat green on 2+ nodes"                          "Step 4" c_fb
check 5  core    "logging privileged, shop still restricted"           "Step 0" c_psa
check 15 core    "Shop logs arriving (last 10 min)"                    "Step 4" c_shoplogs
check 5  core    "No logs from the logging namespace"                  "Step 4: drop_event" c_nolog
check 10 core    "ILM: delete after 3 days, policy in Git"             "Step 5" c_ilm
check 5  core    "Manifests in GitHub"                                 "Step 5: git push" c_git
check 5  core    "No password or secrets folder in the repository"     "Never commit credentials" c_secret
check 10 core    "Watermarks back to defaults, no write block"         "Fix-it, question 2" c_water
check 15 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 5  stretch "sizing.md"                                           "Step 6" c_sizing
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0807/verify.sh.tmp ~/codekerdos/labs/0807/verify.sh && chmod +x ~/codekerdos/labs/0807/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0807/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0807/verify.sh
```

| Check | Points |
|---|---|
| The operator and the three components | 35 |
| Logs flowing, noise dropped | 20 |
| Retention and Git | 20 |
| Fix-it and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0807/verify-result.txt`
2. `incident.md` (and `sizing.md` if you did the stretch) from `~/codekerdos/labs/0807`
3. A screenshot of Kibana **Stack Management → Index Management → Data streams** showing `filebeat-9.6.0`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `logs-es-default-0` `Pending`: `Insufficient memory` | Not enough room on the workers | `kubectl describe nodes`; scale the burner down if it's still there; check nothing else asks for gigabytes |
| Elasticsearch pod restarts, `OOMKilled` | Heap too big for the container | Heap must be about half the memory limit |
| Health `yellow` | Replicas can't be placed on one node | `es.sh GET '/_cat/shards?v' \| grep UNASSIGNED`; set `number_of_replicas: 0` on those indices |
| Filebeat pods: `violates PodSecurity` | Namespace label missing | Run the start block again |
| No documents | Filebeat can't reach Elasticsearch, or reads the wrong path | `kubectl logs -n logging -l beat.k8s.elastic.co/name=filebeat --tail=30` |
| `es.sh`: `Elasticsearch not reachable` | Port 19200 busy, or the cluster isn't ready | `kubectl get elasticsearch -n logging`; free the port |
| Kibana: `Kibana server is not ready yet` | Still starting (it's slow: a minute or two) | Wait; `kubectl logs -n logging -l kibana.k8s.elastic.co/name=logs --tail=20` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep the logging stack for the next lab.

```bash
~/codekerdos/labs/obs-ui.sh stop
rm -f ~/codekerdos/labs/0807/start-lab.sh
~/codekerdos/labs/k8s-pause.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Central logging = a shipper on every node (Filebeat), a store (Elasticsearch), a UI (Kibana); ECK runs them as custom resources.
- Filebeat needs root and the node's log directories: isolate it in its own namespace; everything else stays `restricted`.
- Data streams + ILM: write to one name, roll over daily, delete whole old indices; retention is a cost decision.
- Use the REST API with TLS verified and credentials off the command line.
- Disk watermarks protect Elasticsearch by blocking writes; health `green` doesn't mean writable.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Elastic Agent and Fleet (the successor to individual Beats)
- Logstash and ingest pipelines for heavy parsing
- OpenSearch, Loki and other log stores; snapshots and tiers

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [ECK: deploy Elasticsearch and Kibana](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s) · [Run Beats on ECK](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s/beats)
- [Filebeat on Kubernetes](https://www.elastic.co/docs/reference/beats/filebeat/running-on-kubernetes) · [Autodiscover hints](https://www.elastic.co/docs/reference/beats/filebeat/configuration-autodiscover-hints)
- [Data streams](https://www.elastic.co/docs/manage-data/data-store/data-streams) · [Index lifecycle management](https://www.elastic.co/docs/manage-data/lifecycle/index-lifecycle-management) · [Disk-based shard allocation (watermarks)](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/cluster-level-shard-allocation-routing-settings)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0808 — Kibana for Operators: Fields, KQL, Dashboards and Log Alerts](0808-kibana-for-operators.md)
