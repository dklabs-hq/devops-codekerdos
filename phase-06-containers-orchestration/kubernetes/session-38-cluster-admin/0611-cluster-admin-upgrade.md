# 0611 — Cluster Administration: Upgrades, Nodes, Backups, Quotas

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 6 · Containers & Orchestration | 38 · Cluster administration & production | ⭐ Core 100 min (30 of them watching the upgrade roll) · 🚀 Stretch 15 min | 🟢 No extra cost beyond the cluster (replacement servers run a few minutes in parallel) | kops upgrade / reconcile / validate, `kubectl cordon / drain / uncordon`, PodDisruptionBudgets, etcd backups, ResourceQuota, LimitRange |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Running a cluster is a job of its own: keeping Kubernetes **up to date** (a minor version every 4 months, each supported for about
a year), taking nodes out for maintenance **without hurting apps**, keeping **backups** of the cluster's state, and stopping one team
from using up everything.

| Task | Tool | Today |
|---|---|---|
| Upgrade Kubernetes | `kops upgrade cluster` → `kops reconcile cluster`: control plane first, then each node is **drained** and **replaced** | 1.36.8 → **1.37.4** |
| Take a node out | `kubectl cordon` (no new pods) → `kubectl drain` (evict pods, respecting budgets) → `kubectl uncordon` | a worker |
| Protect availability | **PodDisruptionBudget**: "never evict below 2 ready pods" | `api`, Traefik |
| Back up the cluster | **etcd** snapshots: kops's etcd-manager writes them to the state store automatically | `backups/etcd/…` in S3 |
| Share fairly | **ResourceQuota** (namespace total), **LimitRange** (per-pod defaults and maximums) | `ob-0611` |

| Version skew rule | Meaning |
|---|---|
| Upgrade **one minor at a time** | 1.36 → 1.37 → 1.38, never 1.36 → 1.38 |
| Control plane **first**, then nodes | kubelets may be up to 3 minors **older** than the API server, never newer |
| kubectl within **±1 minor** of the API server | Your 1.36 kubectl works with 1.37 |

```text
 kops upgrade cluster --kubernetes-version 1.37.4 --yes     (writes the new version into the spec in S3)
 kops reconcile cluster --yes
   control plane: new instance with 1.37.4 ─► etcd restores from its disk ─► API back (a few minutes without API: one control plane)
   node 1: cordon ─► drain (PDBs respected) ─► terminate ─► new instance 1.37.4 joins ─► validate
   node 2: … the same
```

> 💡 **Analogy:** upgrading a cluster is **renovating a hotel while guests stay**: close one floor at a time (cordon), move its guests to
> other floors (drain), never move so many that a family is left without a room (PodDisruptionBudget), renovate, reopen (uncordon).

![Cluster administration: kops upgrade writes Kubernetes 1.37.4 into the spec in the S3 state store; kops reconcile replaces the control plane first (etcd keeps its data disk and its hourly backups in S3) and then each worker: cordon, drain while PodDisruptionBudgets keep at least two api pods and one Traefik pod running, terminate, and a new 1.37.4 node joins; a ResourceQuota caps the namespace's total requests and a LimitRange gives every container default requests and limits](images/0611-cluster-admin.svg)

### Your scenario

> 🎫 **Ticket OB-6111 · from Meera:** "Kubernetes 1.37 is out and 1.36 won't be patched forever. Upgrade the cluster **during the
> working day**: customers must not notice. And before that, prove we have backups."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Make apps and the ingress tier survive node maintenance with replicas, spreading and PodDisruptionBudgets
- Cordon, drain and uncordon a node, and explain what a PodDisruptionBudget allows
- Find kops's etcd backups in the state store and explain how a restore works
- Upgrade a kops cluster by one minor version, control plane first, following the version-skew rules, while measuring availability
- Set ResourceQuotas and LimitRanges for a namespace
- Diagnose a drain blocked by a PodDisruptionBudget

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0601](../session-29-kops-cluster/0601-kops-cluster-on-aws.md) | `source ~/codekerdos/labs/k8s-env.sh` works (kops credentials); `kops validate cluster` says ready |
| [0606](../session-34-ingress-gateway/0606-ingress-gateway-api.md) | Traefik and `platform/traefik-values.yaml` in your repository |
| [0609](../session-36-storage-scheduling/0609-scheduling-autoscaling.md) | Topology spread; **no** leftover `dedicated` taint |
| Time | The upgrade takes 25–35 minutes: start it **early** in the session |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

The start script runs the shop API (3 replicas, spread over the workers) with an HTTPRoute on Traefik, and writes a `probe` helper
that measures availability from your laptop.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0611
cat > ~/codekerdos/labs/0611/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0611 — Start here. Checks the cluster, kops, Traefik and GitHub, updates ob-shop-k8s, creates namespace ob-0611 with the api
# (3 replicas, spread) and an HTTPRoute. Writes env.sh with the probe helper. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0611"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
LABS="$HOME/codekerdos/labs"
[ -f "$LABS/k8s.env" ] || { echo "  ✖ $LABS/k8s.env not found → lab 0601, Step 0"; exit 1; }
. "$LABS/k8s.env"
command -v kubectl >/dev/null 2>&1 || { echo "  ✖ kubectl not found → lab 0601, Step 1"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "  ✖ kubectl can't reach the cluster → run ~/codekerdos/labs/k8s-login.sh (k8s-myip.sh if your IP changed)"; exit 1; }
ok "cluster reachable: $(kubectl get nodes --no-headers 2>/dev/null | grep -c ' Ready ') nodes Ready ($(kubectl version -o json 2>/dev/null | python3 -c 'import json,sys; print(json.load(sys.stdin)["serverVersion"]["gitVersion"])' 2>/dev/null))"
OWNER=$(echo "$GHUSER" | tr '[:upper:]' '[:lower:]'); IMG="ghcr.io/$OWNER/ob-shop-api"
R="$LABS/ob-shop-k8s"
if [ -d "$R/.git" ]; then git -C "$R" switch -q main && git -C "$R" pull -q --ff-only && ok "ob-shop-k8s updated"
else gh repo clone "$GHUSER/ob-shop-k8s" "$R" -- -q && ok "cloned $GHUSER/ob-shop-k8s"; fi
command -v kops >/dev/null 2>&1 || { echo "  ✖ kops not found → lab 0601, Step 1"; exit 1; }
helm status traefik -n traefik >/dev/null 2>&1 || { echo "  ✖ Traefik isn't installed → lab 0606, Step 2"; exit 1; }
[ -f "$R/platform/traefik-values.yaml" ] || { echo "  ✖ platform/traefik-values.yaml not in ob-shop-k8s → lab 0606, Step 2 (and git push)"; exit 1; }
if kubectl get nodes -o jsonpath='{range .items[*]}{.spec.taints[*].key}{"\n"}{end}' | grep -q dedicated; then
  echo "  ✖ a node still has the 'dedicated' taint from lab 0609 → kubectl taint node <node> dedicated=batch:NoSchedule-"; exit 1; fi
kubectl create namespace ob-0611 --dry-run=client -o yaml | kubectl apply -f - >/dev/null
kubectl label namespace ob-0611 lab=0611 --overwrite >/dev/null
mkdir -p "$R/k8s/0611"
cat > "$R/k8s/0611/api.yaml" <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: api
      containers:
        - name: api
          image: $IMG:2.0.0
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            periodSeconds: 2
          resources:
            requests:
              cpu: 25m
              memory: 48Mi
            limits:
              memory: 128Mi
---
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector:
    app: api
  ports:
    - name: http
      port: 8080
      targetPort: http
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: api
spec:
  parentRefs:
    - name: traefik-gateway
      namespace: traefik
      sectionName: web
  hostnames:
    - admin-lab.orbitbazaar.test
  rules:
    - backendRefs:
        - name: api
          port: 8080
EOF
kubectl apply -n ob-0611 -f "$R/k8s/0611/api.yaml" >/dev/null
kubectl rollout status deployment/api -n ob-0611 --timeout=180s >/dev/null && ok "namespace ob-0611: api (3 pods) and HTTPRoute admin-lab.orbitbazaar.test"
cat > env.sh <<EOF
export NS=ob-0611 IMG=$IMG GHUSER=$GHUSER
cd $R
EOF
cat >> env.sh <<'EOF'
LB=$(kubectl get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].hostname}' 2>/dev/null || true); export LB
# probe <seconds>: one request a second through Traefik to the api, from your laptop; writes OK/FAIL lines to probe.log
probe() { seq "$1" | xargs -I{} sh -c 'curl -s -o /dev/null -w "%{http_code}\n" --max-time 2 -H "Host: admin-lab.orbitbazaar.test" "http://$LB/api/info" | sed "s/^200$/OK/;s/^[0-9][0-9]*$/FAIL/"; sleep 1' >> ~/codekerdos/labs/0611/probe.log; }
EOF
ok "env.sh (NS=ob-0611, LB, probe helper)"
echo "READY — run: source ~/codekerdos/labs/0611/env.sh"
START_SH
mv ~/codekerdos/labs/0611/start-lab.sh.tmp ~/codekerdos/labs/0611/start-lab.sh && chmod +x ~/codekerdos/labs/0611/start-lab.sh && ~/codekerdos/labs/0611/start-lab.sh
```

</details>

✅ **Checkpoint:** `namespace ob-0611: api (3 pods) and HTTPRoute admin-lab.orbitbazaar.test`, then `READY`.

```bash
source ~/codekerdos/labs/0611/env.sh
curl -s -H "Host: admin-lab.orbitbazaar.test" "http://$LB/api/info"; echo
kubectl version
source ~/codekerdos/labs/k8s-env.sh && kops validate cluster
```

✅ **Checkpoint:** the API answers through Traefik; `Server Version: v1.36.8`; `Your cluster ob-k8s.k8s.local is ready`.

---

### ⭐ Step 1 — Make Apps and the Platform Survive a Node Going Away

An upgrade replaces **every** node. Anything with one replica, or with all replicas on one node, goes down at some point. Give the
API a **PodDisruptionBudget**, and make Traefik (one pod so far!) highly available:

```bash
source ~/codekerdos/labs/0611/env.sh
cat > k8s/0611/api-pdb.yaml <<'EOF'
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: api
EOF
kubectl apply -f k8s/0611/api-pdb.yaml -n "$NS"
kubectl get pdb -n "$NS"
cat >> platform/traefik-values.yaml <<'EOF'
# lab 0611: survive node maintenance — two pods on different nodes, at most one down at a time
deployment:
  replicas: 2
podDisruptionBudget:
  enabled: true
  maxUnavailable: 1
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app.kubernetes.io/name: traefik
EOF
helm upgrade traefik traefik/traefik --version 43.4.0 -n traefik -f platform/traefik-values.yaml --wait
kubectl get pods -n traefik -o wide
kubectl get pdb -A
git add k8s/0611 platform/traefik-values.yaml && git commit -m "OB-6111: PDB for api; Traefik: 2 replicas, spread, PDB" && git push
```

| Field | Meaning |
|---|---|
| `minAvailable: 2` | A **voluntary** disruption (drain, upgrade) may evict an api pod only if at least 2 stay ready. With 3 replicas: 1 at a time |
| `maxUnavailable: 1` (Traefik) | The other way to say it: at most 1 pod down at a time |
| What a PDB doesn't do | It can't stop **involuntary** disruptions (a node crashing): only replicas on several nodes help then |

✅ **Checkpoint:** PDB `api` with `ALLOWED DISRUPTIONS 1`; two Traefik pods on **different** nodes; PDB `traefik` with `ALLOWED
DISRUPTIONS 1`.

---

### ⭐ Step 2 — Where Are the Backups?

etcd holds **everything** the API knows. kops runs **etcd-manager** next to etcd, which snapshots it into the state store:

```bash
source ~/codekerdos/labs/k8s-env.sh
aws s3 ls "$KOPS_STATE_STORE/$KOPS_CLUSTER_NAME/backups/etcd/main/" | tail -5
aws s3 ls "$KOPS_STATE_STORE/$KOPS_CLUSTER_NAME/backups/etcd/events/" | tail -2
LATEST=$(aws s3 ls "$KOPS_STATE_STORE/$KOPS_CLUSTER_NAME/backups/etcd/main/" | awk '/PRE/{print $2}' | grep -v control | sort | tail -1)
echo "Latest main backup: $LATEST"
aws s3 ls "$KOPS_STATE_STORE/$KOPS_CLUSTER_NAME/backups/etcd/main/$LATEST"
aws s3api get-bucket-versioning --bucket "${KOPS_STATE_STORE#s3://}"
```

| What you see | Meaning |
|---|---|
| Folders named by date and time | One backup per hour (kops default), kept 90 days by default, older ones thinned out |
| `main` and `events` | Two etcd clusters: the real state (`main`) and the short-lived events (`events`) |
| `etcd.backup.gz` + `_etcd_backup.meta` | The snapshot and its description |
| Versioning `Enabled` (lab 0601) | Even a deleted or overwritten backup can be recovered |

**How a restore works** (not today: it rewinds the **whole** cluster): `etcd-manager-ctl --backup-store=<s3 path> restore-backup
<backup name>`, then restart etcd on the control plane; etcd-manager restores the snapshot. Everything created after that backup is
gone, which is why app data lives in volumes and databases with their own backups (lab 0608), and the manifests live in Git.

✅ **Checkpoint:** recent timestamped folders under `main/` (one from the last hour) and `events/`; the latest one contains
`etcd.backup.gz`.

---

### ⭐ Step 3 — Node Maintenance by Hand: Cordon, Drain, Uncordon

```bash
source ~/codekerdos/labs/0611/env.sh
N1=$(kubectl get nodes -l node-role.kubernetes.io/node -o jsonpath='{.items[0].metadata.name}'); echo "$N1"
kubectl get pods -A -o wide --field-selector spec.nodeName="$N1" | head -20
kubectl cordon "$N1"
kubectl get nodes
kubectl drain "$N1" --ignore-daemonsets --delete-emptydir-data --timeout=180s
kubectl get pods -n "$NS" -o wide
kubectl get pods -n traefik -o wide
curl -s -o /dev/null -w 'shop through Traefik: HTTP %{http_code}\n' -H "Host: admin-lab.orbitbazaar.test" "http://$LB/api/info"
kubectl uncordon "$N1"
kubectl get nodes
```

| Command | What it does |
|---|---|
| `kubectl cordon` | Marks the node `SchedulingDisabled`: running pods stay, no new pods arrive |
| `kubectl drain` | Cordons, then **evicts** every pod through the Eviction API, which checks PodDisruptionBudgets: one api pod at a time, waiting for its replacement elsewhere |
| `--ignore-daemonsets` | DaemonSet pods (Cilium, the EBS CSI node plugin) belong on every node: they're left alone |
| `--delete-emptydir-data` | Pods with `emptyDir` volumes may be evicted (that scratch data is lost) |
| `kubectl uncordon` | Back in service. Pods don't move back by themselves: new ones will land there over time |

✅ **Checkpoint:** `node/<N1> cordoned` → `SchedulingDisabled`; `drain` evicts the pods and ends with `node/<N1> drained`; all api pods
and both Traefik pods now run on the **other** worker (the second Traefik pod waits `Pending`: its spread rule forbids two on one node,
and the PDB kept the first one serving); the shop answers `HTTP 200`; after `uncordon`, the node is `Ready` again and the Pending
Traefik pod starts there.

---

### ⭐ Step 4 — Upgrade Kubernetes: 1.36.8 → 1.37.4

> ⏱️ Start this early: about 25–35 minutes. Do Steps 5–6 in a **second terminal** while it runs.

First, start measuring what customers see, in the **background** (one request a second for 45 minutes, logged to `probe.log`):

```bash
source ~/codekerdos/labs/0611/env.sh
: > ~/codekerdos/labs/0611/probe.log
(probe 2700 &)
sleep 5 && tail -3 ~/codekerdos/labs/0611/probe.log
```

Then the upgrade. `kops upgrade` changes the **spec**; `kops reconcile` makes the cloud match it, in the right order:

```bash
source ~/codekerdos/labs/k8s-env.sh
kops upgrade cluster --kubernetes-version 1.37.4
kops upgrade cluster --kubernetes-version 1.37.4 --yes
kops get cluster -o yaml | grep kubernetesVersion
kops reconcile cluster
kops reconcile cluster --yes
```

| Command | What it does |
|---|---|
| `kops upgrade cluster --kubernetes-version 1.37.4` | Shows what would change in the spec (preview) |
| `… --yes` | Writes `kubernetesVersion: 1.37.4` into the spec in S3. Nothing in AWS has changed yet |
| `kops reconcile cluster` | Preview: which cloud resources change, which instance groups need rolling |
| `kops reconcile cluster --yes` | Updates the launch templates, then rolls the **control plane** first, then each **node group**: drain (respecting PDBs), terminate, wait for the new node to join and validate, next. kops asks for this command for minor upgrades since 1.31, to keep the version-skew rules even during the roll |

While it rolls, watch in your second terminal (expect a few minutes of `Unable to connect…` while the single control plane is
replaced: the **API** is down, your **apps** are not):

```bash
kubectl get nodes -L kubernetes.io/hostname --watch
```

When `reconcile` finishes:

```bash
source ~/codekerdos/labs/k8s-env.sh
kops validate cluster --wait 15m
kubectl version
kubectl get nodes -o wide
kubectl get pods -A | grep -vE 'Running|Completed' | head
sleep 60
sort ~/codekerdos/labs/0611/probe.log | uniq -c
```

✅ **Checkpoint:** `kubernetesVersion: 1.37.4`; `reconcile` ends without errors; `validate` says **ready**; `Server Version: v1.37.4`;
three **new** nodes (new names, young `AGE`) all `v1.37.4`; no pod outside `Running`/`Completed`; `probe.log` shows hundreds of `OK` and
**zero or a handful** of `FAIL` (the data plane kept serving while the API and every node were replaced; a few failures can appear
when a load-balancer target changes).

> 🔄 Your kubectl 1.36 is fine with a 1.37 API (±1 minor). Update it later with lab 0601 Step 1's commands and `v1.37.4`.

---

### ⭐ Step 5 — Quotas and Limits for a Team Namespace

> 🎫 **Ticket OB-6112:** "One runaway test filled the cluster last month. Give the checkout namespace a budget, and sensible defaults
> for anyone who forgets requests and limits."

Do this in a second terminal while the upgrade runs (if the API is briefly unreachable, wait a minute and run it again):

```bash
source ~/codekerdos/labs/0611/env.sh
cat > k8s/0611/quota.yaml <<'EOF'
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-budget
spec:
  hard:
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.memory: 2Gi
    pods: "15"
    services.loadbalancers: "0"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
spec:
  limits:
    - type: Container
      defaultRequest:
        cpu: 25m
        memory: 32Mi
      default:
        memory: 128Mi
      max:
        memory: 512Mi
EOF
kubectl apply -f k8s/0611/quota.yaml -n "$NS"
kubectl describe resourcequota team-budget -n "$NS"
kubectl run nolimits -n "$NS" --image=busybox:1.37 --restart=Never -- sleep 600
kubectl get pod nolimits -n "$NS" -o jsonpath='{.spec.containers[0].resources}{"\n"}'
kubectl create service loadbalancer sneaky -n "$NS" --tcp=80:80 || echo "→ blocked by the quota"
kubectl run greedy -n "$NS" --image=busybox:1.37 --restart=Never --overrides='{"spec":{"containers":[{"name":"greedy","image":"busybox:1.37","command":["sleep","600"],"resources":{"limits":{"memory":"1Gi"}}}]}}' \
  || echo "→ blocked by the LimitRange"
kubectl delete pod nolimits -n "$NS" --now
git add k8s/0611/quota.yaml && git commit -m "OB-6112: quota and default limits for ob-0611" && git push
```

| Object | What it enforces |
|---|---|
| **ResourceQuota** `team-budget` | The namespace's **total**: CPU and memory requests, memory limits, pod count, and **no** LoadBalancer Services (a load balancer costs money) |
| **LimitRange** `defaults` | **Per container**: a request and limit are filled in if missing, and nothing may ask for more than 512Mi |
| Why both | With a quota on requests, every pod **must** declare them: the LimitRange's defaults make sure forgetful pods still get in |

✅ **Checkpoint:** `describe` shows `Used`/`Hard` (the api pods already count); `nolimits` got `requests` `cpu 25m, memory 32Mi` and
`limits` `memory 128Mi` without asking; `sneaky` fails with `exceeded quota: team-budget … services.loadbalancers`; `greedy` fails with
`maximum memory usage per Container is 512Mi`.

---

### ⭐ Step 6 — A Production Readiness Check

```bash
source ~/codekerdos/labs/0611/env.sh
kubectl get --raw='/readyz?verbose' | tail -5
kubectl get pods -A -o json > /tmp/pods.json
python3 - <<'PY'
import json
for p in json.load(open("/tmp/pods.json"))["items"]:
    ns, name = p["metadata"]["namespace"], p["metadata"]["name"]
    if ns.startswith("kube-"):
        continue
    for c in p["spec"]["containers"]:
        missing = [k for k in ("requests", "limits") if k not in c.get("resources", {})]
        if "readinessProbe" not in c:
            missing.append("readinessProbe")
        if missing:
            print(f"{ns}/{name}: missing {missing}")
PY
kubectl get pdb -A
kubectl get nodes -o custom-columns='NODE:.metadata.name,VERSION:.status.nodeInfo.kubeletVersion,OS:.status.nodeInfo.osImage,RUNTIME:.status.nodeInfo.containerRuntimeVersion'
```

✅ **Checkpoint:** `readyz check passed`; the script lists every pod (outside `kube-*`) missing requests, limits or a readiness probe:
each line is a to-do before production; PDBs for `api` and `traefik`; every node on `v1.37.4` with the same OS and containerd.

> 🧾 **Production checklist** (what you've now built, lab by lab): replicas ≥ 2 spread over nodes (0609) · readiness/liveness probes and
> requests/limits (0604) · PDBs (0611) · rolling updates with `maxUnavailable: 0` (0605) · non-root, read-only, restricted namespaces
> (0610) · NetworkPolicies (0610) · least-privilege RBAC (0610) · Secrets out of Git (0604) · backups of etcd and data (0611, 0608) ·
> pinned versions and images from CI (0601) · an upgrade routine (0611).

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 7 — Replace a Node the Cloud Way  ·  *stretch*

Nodes are cattle, not pets: a broken one is **replaced**, not repaired.

```bash
source ~/codekerdos/labs/0611/env.sh
OLD=$(kubectl get nodes -l node-role.kubernetes.io/node -o jsonpath='{.items[0].metadata.name}')
IID=$(kubectl get node "$OLD" -o jsonpath='{.spec.providerID}' | sed 's#.*/##'); echo "$OLD = $IID"
kubectl drain "$OLD" --ignore-daemonsets --delete-emptydir-data --timeout=180s
aws ec2 terminate-instances --instance-ids "$IID" --query 'TerminatingInstances[0].CurrentState.Name' --output text
kubectl get nodes --watch
```

Ctrl+C once a **new** node appears and is `Ready` (5–7 minutes: the Auto Scaling group noticed one instance missing and started
another, which installed Kubernetes and joined by itself). Record both names:

```bash
source ~/codekerdos/labs/0611/env.sh
NEW=$(kubectl get nodes -l node-role.kubernetes.io/node --sort-by=.metadata.creationTimestamp -o jsonpath='{.items[-1].metadata.name}')
echo "old=$OLD new=$NEW" | tee ~/codekerdos/labs/0611/replaced-node.txt
kubectl get nodes
```

✅ **Checkpoint:** `replaced-node.txt` names an old node that no longer exists and a new `Ready` node on `v1.37.4`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The Drain Never Finishes"  ·  ~15 min

> 🎫 **Incident OB-6113 · from Ravi:** "Patching night. I'm draining nodes, but the drain just keeps printing `error when evicting pods`
> and retrying, forever. It's the reports service I set up yesterday, with a PDB as the docs recommend."

Create the problem (Ravi's service and his budget):

```bash
source ~/codekerdos/labs/0611/env.sh
cat > k8s/0611/reports.yaml <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: reports
spec:
  replicas: 2
  selector:
    matchLabels:
      app: reports
  template:
    metadata:
      labels:
        app: reports
    spec:
      containers:
        - name: api
          image: $IMG:2.0.0
          readinessProbe:
            httpGet:
              path: /readyz
              port: 8080
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: reports
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: reports
EOF
kubectl apply -f k8s/0611/reports.yaml -n "$NS" && kubectl rollout status deployment/reports -n "$NS"
N=$(kubectl get pods -n "$NS" -l app=reports -o jsonpath='{.items[0].spec.nodeName}')
kubectl drain "$N" --ignore-daemonsets --delete-emptydir-data --timeout=60s || echo "⚠ drain gave up"
kubectl uncordon "$N"
```

Investigate:

```bash
source ~/codekerdos/labs/0611/env.sh
kubectl get pdb -n "$NS"
kubectl get deployment reports -n "$NS"
kubectl describe pdb reports -n "$NS" | grep -E 'Min available|Allowed disruptions|Current|Desired'
```

1. What did `drain` print, and what does the PDB's `ALLOWED DISRUPTIONS` say?
2. Why can this drain never succeed (and why would it block a kops upgrade too)?
3. Fix it so drains work **and** the reports service keeps serving during maintenance, then prove a drain finishes.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `evicting pod ob-0611/reports-…` then, again and again, `error when evicting pods/"reports-…" … (will retry after 5s): Cannot evict
   pod as it would violate the pod's disruption budget.`, until `--timeout` gave up. The PDB shows `MIN AVAILABLE 2`, `ALLOWED
   DISRUPTIONS 0`.
2. `minAvailable: 2` with **2** replicas means **no** pod may ever be evicted. A drain waits for an eviction that's never allowed; kops's
   rolling update drains the same way, so the upgrade would stall on that node (or, after its drain timeout, fail).
3. Give the budget room: more replicas than the minimum, or express it as `maxUnavailable: 1`. Do both:

```bash
source ~/codekerdos/labs/0611/env.sh
sed -i 's/replicas: 2/replicas: 3/; s/  minAvailable: 2/  maxUnavailable: 1/' k8s/0611/reports.yaml
kubectl apply -f k8s/0611/reports.yaml -n "$NS" && kubectl rollout status deployment/reports -n "$NS"
kubectl get pdb reports -n "$NS"
N=$(kubectl get pods -n "$NS" -l app=reports -o jsonpath='{.items[0].spec.nodeName}')
kubectl drain "$N" --ignore-daemonsets --delete-emptydir-data --timeout=180s
kubectl uncordon "$N"
kubectl get deployment reports -n "$NS"
git add k8s/0611/reports.yaml && git commit -m "OB-6113: reports 3 replicas, PDB maxUnavailable 1" && git push
```

   `ALLOWED DISRUPTIONS 1`; the drain evicts one reports pod at a time and ends with `node/… drained`; after `uncordon`, `reports` is
   `3/3`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0611/incident.md <<'EOF'
Symptom: <what the drain printed, and the PDB's status>
Cause:   <why no eviction was ever allowed>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0611/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0611/incident.md <<'EOF'
Symptom: kubectl drain kept retrying "Cannot evict pod as it would violate the pod's disruption budget" until it timed out; PDB reports showed ALLOWED DISRUPTIONS 0
Cause:   the PDB required minAvailable 2 while the Deployment had only 2 replicas, so no pod could ever be evicted (a kops rolling update would stall the same way)
Fix:     reports now has 3 replicas and the PDB uses maxUnavailable 1; ALLOWED DISRUPTIONS is 1, the drain finished ("drained") and reports stayed 3/3 after uncordon; committed and pushed
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0611/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Upgrades are **routine**: every minor within its support window, rehearsed on a staging cluster first, with the release notes'
  deprecations checked (`kubectl` warnings, tools like `pluto` / `kubent` find removed APIs in your manifests).
- **Three control-plane nodes** in three zones keep the API up during upgrades (today you saw minutes without an API).
- Nodes are replaced regularly for OS patches too (kops `rolling-update`, or Karpenter's drift/expiry), never patched by hand.
- etcd backups are tested by **restoring** them into a scratch cluster; the state store bucket has versioning, encryption and
  restricted access.
- Every team namespace gets a quota, a LimitRange, RBAC and default NetworkPolicies from a template, often managed with GitOps.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0611
cat > ~/codekerdos/labs/0611/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0611 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0611/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0611; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
[ -f "$LABS/k8s.env" ] || { echo "❌ $LABS/k8s.env not found: lab 0601, Step 0"; exit 1; }
. "$LABS/k8s.env"
command -v kubectl >/dev/null 2>&1 || { echo "❌ kubectl not found: lab 0601, Step 1"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "❌ kubectl can't reach the cluster: run ~/codekerdos/labs/k8s-login.sh (or k8s-myip.sh if your IP changed)"; exit 1; }
k()   { kubectl "$@" 2>/dev/null; }                                         # k <kubectl args…>   (read-only calls)
NS=ob-0611
raw() { gh api -H 'Accept: application/vnd.github.raw' "repos/$GHUSER/ob-shop-k8s/contents/$1" 2>/dev/null; }
SPEC() { aws s3 cp "$KOPS_STATE_STORE/$KOPS_CLUSTER_NAME/config" - 2>/dev/null; }
c_version() { SPEC | grep -q 'kubernetesVersion: 1.37.4' && k version -o json | pj 'd["serverVersion"]["gitVersion"]' | grep -qx 'v1.37.4'; }
c_nodes()   { [ "$(k get nodes --no-headers | wc -l)" -ge 3 ] && [ -z "$(k get nodes -o jsonpath='{range .items[*]}{.status.nodeInfo.kubeletVersion}{"\n"}{end}' | grep -v '^v1.37.4$')" ] \
              && [ -z "$(k get nodes --no-headers | grep -v ' Ready ')" ]; }
c_system()  { [ -z "$(k get pods -n kube-system --no-headers | grep -vE ' Running | Completed ')" ]; }
c_backups() { L=$(aws s3 ls "$KOPS_STATE_STORE/$KOPS_CLUSTER_NAME/backups/etcd/main/" --recursive 2>/dev/null | grep -v '/control/' | awk '{print $1" "$2}' | sort | tail -1); [ -n "$L" ] \
              && python3 -c 'import sys,datetime as d,time; t=d.datetime.strptime(sys.argv[1],"%Y-%m-%d %H:%M:%S").timestamp(); sys.exit(0 if time.time()-t < 3*3600 else 1)' "$L"; }
c_pdb()     { [ "$(k get pdb api -n $NS -o jsonpath='{.spec.minAvailable}')" = 2 ] && [ "$(k get deploy api -n $NS -o jsonpath='{.status.readyReplicas}')" -ge 3 ]; }
c_traefik() { [ "$(k get deploy traefik -n traefik -o jsonpath='{.status.readyReplicas}')" -ge 2 ] && k get pdb -n traefik -o name | grep -q . \
              && [ "$(k get pods -n traefik -l app.kubernetes.io/name=traefik -o jsonpath='{range .items[*]}{.spec.nodeName}{"\n"}{end}' | sort -u | wc -l)" -ge 2 ]; }
c_probe()   { F="$LABS/0611/probe.log"; [ "$(grep -c '^OK$' "$F" 2>/dev/null)" -ge 600 ] && [ "$(grep -c '^FAIL$' "$F")" -le 30 ]; }
c_uncordon(){ [ -z "$(k get nodes -o jsonpath='{range .items[*]}{.spec.unschedulable}{"\n"}{end}' | grep true)" ]; }
c_quota()   { [ "$(k get resourcequota team-budget -n $NS -o jsonpath='{.spec.hard.services\.loadbalancers}')" = 0 ] \
              && [ "$(k get limitrange defaults -n $NS -o jsonpath='{.spec.limits[0].max.memory}')" = 512Mi ]; }
c_git()     { raw platform/traefik-values.yaml | grep -q 'podDisruptionBudget' && raw k8s/0611/api-pdb.yaml | grep -q 'minAvailable: 2' && raw k8s/0611/quota.yaml | grep -q ResourceQuota; }
c_reports() { [ "$(k get pdb reports -n $NS -o jsonpath='{.spec.maxUnavailable} {.status.disruptionsAllowed}')" = "1 1" ] && [ "$(k get deploy reports -n $NS -o jsonpath='{.status.readyReplicas}')" = 3 ]; }
c_incident(){ incident "$DIR/incident.md"; }
c_replace() { F="$LABS/0611/replaced-node.txt"; [ -s "$F" ] && O=$(sed -n 's/.*old=\([^ ]*\).*/\1/p' "$F") && W=$(sed -n 's/.*new=\([^ ]*\).*/\1/p' "$F") \
              && ! k get node "$O" -o name >/dev/null 2>&1 && [ "$(k get node "$W" -o jsonpath='{.status.nodeInfo.kubeletVersion}')" = v1.37.4 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 15 core    "Spec and API server on 1.37.4"                   "Step 4: kops upgrade + reconcile" c_version
check 15 core    "All nodes Ready on kubelet v1.37.4"              "Step 4: kops validate cluster --wait 15m" c_nodes
check 5  core    "Every kube-system pod Running after the upgrade" "Step 4" c_system
check 5  core    "A recent etcd backup in the state store"         "Step 2" c_backups
check 10 core    "api PDB minAvailable 2, 3 ready"                 "Step 1" c_pdb
check 10 core    "Traefik: 2 ready pods on 2 nodes, with a PDB"    "Step 1: helm upgrade with the HA values" c_traefik
check 10 core    "Probe during the upgrade: ≥600 OK, ≤30 FAIL"     "Step 4: (probe 2700 &) before reconcile" c_probe
check 5  core    "No node left cordoned"                           "Step 3 / Fix-it: kubectl uncordon" c_uncordon
check 5  core    "Quota (no LoadBalancers) and LimitRange"         "Step 5" c_quota
check 5  core    "PDBs, Traefik values and quota in Git"           "Steps 1, 5: git push" c_git
check 5  core    "reports: 3 replicas, PDB maxUnavailable 1"       "Fix-it" c_reports
check 10 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "A node replaced by its Auto Scaling group"       "Step 7" c_replace
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0611/verify.sh.tmp ~/codekerdos/labs/0611/verify.sh && chmod +x ~/codekerdos/labs/0611/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0611/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0611/verify.sh
```

| Check | Points |
|---|---|
| The upgrade: spec, API server, nodes, system pods | 35 |
| Availability: PDBs, Traefik HA, the probe | 30 |
| Backups, uncordoned nodes, quotas, Git | 20 |
| Fix-it and `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0611/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0611`
3. The output of `sort ~/codekerdos/labs/0611/probe.log | uniq -c` and `kubectl get nodes -o wide` after the upgrade

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `kops reconcile` stops with `error draining node … Cannot evict pod` | A PDB allows no disruptions (the Fix-it's problem), or a pod has no controller | Fix the PDB; `kubectl get pdb -A` (`ALLOWED DISRUPTIONS 0`); run `kops reconcile cluster --yes` again: it carries on |
| `kops reconcile` says `cluster did not validate within …` | A new node is slow to join | `kops validate cluster --wait 15m`; then run `reconcile` again |
| `ExpiredToken` in the middle of the upgrade | The temporary credentials in that terminal expired | `aws login --remote`, `source ~/codekerdos/labs/k8s-env.sh`, run `kops reconcile cluster --yes` again: it resumes |
| `Unable to connect to the server` for a few minutes | The control plane is being replaced (one control plane) | Expected: wait. Apps keep serving |
| `error: You must be logged in to the server (Unauthorized)` afterwards | Your 24-hour admin certificate expired during the long session | `~/codekerdos/labs/k8s-login.sh` |
| `probe.log` is empty | `$LB` was empty, or the background job died with the terminal | `echo $LB`; start `(probe 2700 &)` again |
| A Traefik pod `Pending` after Step 1 | Only one worker can take it (cordoned node, or a leftover taint) | `kubectl get nodes`; uncordon; remove the lab 0609 taint |
| `backups/etcd/main/` is empty | Very new cluster, or a wrong path | `aws s3 ls "$KOPS_STATE_STORE/$KOPS_CLUSTER_NAME/backups/"` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. Delete the lab namespace; **keep** the upgraded cluster and Traefik's HA settings:

```bash
kubectl delete namespace ob-0611
kubectl get nodes
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Upgrade one minor version at a time, **control plane first**: `kops upgrade cluster` writes the version, `kops reconcile cluster`
  rolls the control plane, then the nodes.
- **cordon → drain → uncordon** takes a node out safely; `drain` evicts through **PodDisruptionBudgets**.
- Availability during maintenance needs **replicas on several nodes + a PDB that allows at least one disruption**; one replica, or a PDB
  with `minAvailable` = replicas, blocks maintenance.
- kops backs up **etcd** to the state store every hour; restoring rewinds the whole cluster, so data and manifests need their own
  backups.
- **ResourceQuotas** cap a namespace's total; **LimitRanges** give per-container defaults and maximums.
- With one control plane the **API** goes down during an upgrade; the **apps** don't.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Restoring etcd for real, and disaster-recovery drills for a whole cluster
- Highly available control planes and multi-zone node groups
- API server audit logging and encryption at rest configuration
- Upgrading kops itself and add-on versions; finding deprecated APIs with `pluto`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Version skew policy](https://kubernetes.io/releases/version-skew-policy/) · [Kubernetes releases](https://kubernetes.io/releases/)
- [kOps: Upgrading Kubernetes](https://kops.sigs.k8s.io/operations/updates_and_upgrades/) · [kOps etcd backup, restore and encryption](https://kops.sigs.k8s.io/operations/etcd_backup_restore_encryption/)
- [Safely drain a node](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/) · [Specifying a disruption budget](https://kubernetes.io/docs/tasks/run-application/configure-pdb/)
- [Resource quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/) · [Limit ranges](https://kubernetes.io/docs/concepts/policy/limit-range/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0612 — AI Insight: AIOps, Anomaly Detection in Kubernetes Logs](../session-39-aiops/0612-aiops-log-anomalies.md)
