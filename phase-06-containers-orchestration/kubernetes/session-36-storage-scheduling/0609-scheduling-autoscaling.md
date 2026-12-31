# 0609 — Scheduling and Autoscaling

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 6 · Containers & Orchestration | 36 · Storage & scheduling (part 2) | ⭐ Core 60 min · 🚀 Stretch 10 min | 🟢 No extra cost: runs on your cluster | Node labels, nodeSelector, affinity, taints and tolerations, topology spread, HorizontalPodAutoscaler, metrics-server |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

The **scheduler** decides which node each new pod runs on. By default it picks any node with enough free **requests**, spreading a
little. You can steer it, and an **autoscaler** can change how many pods there are.

| Tool | What it says | Hard or soft |
|---|---|---|
| **nodeSelector** | "Only on nodes with this label" | Hard |
| **Node affinity** | The same, with expressions (`In`, `NotIn`, `Exists`), and a *preferred* form | `required…` hard · `preferred…` soft |
| **Pod anti-affinity** | "Not on a node (or zone) that already runs pods like me" | Hard or soft |
| **Topology spread constraints** | "Keep my pods evenly spread over nodes or zones (at most N apart)" | `DoNotSchedule` hard · `ScheduleAnyway` soft |
| **Taint** (on a node) + **toleration** (on a pod) | A node repels every pod that doesn't explicitly tolerate it | Hard (`NoSchedule`) |
| **HorizontalPodAutoscaler (HPA)** | "Keep average CPU around 50 % of requests, between 2 and 6 replicas" | — |

```text
 scheduler, for each new pod:  filter (enough requests? selector/affinity match? taints tolerated?) → score (spread, preferences) → bind
 HPA, every 15 s:  metrics-server says CPU = 180 % of requests on 2 pods → desired = ceil(2 × 180 / 50) = 8 → capped at 6
```

> 💡 **Analogy:** the scheduler is a **restaurant host** seating guests: "this party needs a table for four" (requests), "only by the
> window" (nodeSelector), "not next to the other party" (anti-affinity), "that room is reserved" (taint) "unless you have a booking"
> (toleration). The HPA is the **manager calling in more waiters** when the queue grows, and sending them home when it's quiet.

![Scheduling and autoscaling: the scheduler filters nodes (taints, nodeSelector, affinity, free requests) and scores them (topology spread, preferences) before binding each pod; the api pods are spread one per worker node with a topology spread constraint; the reports-batch pods tolerate the dedicated=batch taint and select the batch node; the HorizontalPodAutoscaler reads CPU from metrics-server and scales the api Deployment between 2 and 6 replicas](images/0609-scheduling-hpa.svg)

### Your scenario

> 🎫 **Ticket OB-6091 · from Meera:** "Losing one node must never take the whole API down, so spread it. Nightly report jobs get a node
> of their own. And for the sale, the API should grow by itself when it's busy, and shrink when it isn't."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Read node labels and taints; place pods with nodeSelector and node affinity
- Spread replicas across nodes with topology spread constraints and anti-affinity
- Dedicate a node with a taint, and let only tolerating pods use it
- Autoscale a Deployment on CPU with an HPA, generate load, and watch it scale up and down
- Diagnose a pod that stays Pending because no node matches its affinity

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0604](../session-32-config-probes/0604-configmaps-secrets-probes.md) | Requests and limits |
| [0601](../session-29-kops-cluster/0601-kops-cluster-on-aws.md) | metrics-server: `kubectl top nodes` works |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0609
cat > ~/codekerdos/labs/0609/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0609 — Start here. Checks the cluster (and metrics-server) and GitHub, updates ob-shop-k8s, creates namespace ob-0609,
# writes env.sh with the names of your two worker nodes. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0609"; mkdir -p "$W" && cd "$W"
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
kubectl top nodes >/dev/null 2>&1 || { echo "  ✖ metrics-server isn't answering → lab 0601, Troubleshooting (metricsServer)"; exit 1; }
kubectl create namespace ob-0609 --dry-run=client -o yaml | kubectl apply -f - >/dev/null
kubectl label namespace ob-0609 lab=0609 --overwrite >/dev/null
mkdir -p "$R/k8s/0609"
N1=$(kubectl get nodes -l node-role.kubernetes.io/node -o jsonpath='{.items[0].metadata.name}')
N2=$(kubectl get nodes -l node-role.kubernetes.io/node -o jsonpath='{.items[1].metadata.name}')
ok "namespace ob-0609; workers: $N1, $N2"
cat > env.sh <<EOF
export NS=ob-0609 IMG=$IMG GHUSER=$GHUSER N1=$N1 N2=$N2
cd $R
EOF
ok "env.sh (NS=ob-0609, N1, N2)"
echo "READY — run: source ~/codekerdos/labs/0609/env.sh"
START_SH
mv ~/codekerdos/labs/0609/start-lab.sh.tmp ~/codekerdos/labs/0609/start-lab.sh && chmod +x ~/codekerdos/labs/0609/start-lab.sh && ~/codekerdos/labs/0609/start-lab.sh
```

</details>

✅ **Checkpoint:** `namespace ob-0609; workers: i-0…, i-0…`, then `READY`.

---

### ⭐ Step 1 — What the Scheduler Sees

```bash
source ~/codekerdos/labs/0609/env.sh
kubectl get nodes -L topology.kubernetes.io/zone,node.kubernetes.io/instance-type,kops.k8s.io/instancegroup
kubectl describe node "$N1" | grep -E '^Labels:' -A12 | head -14
kubectl get nodes -o custom-columns='NODE:.metadata.name,TAINTS:.spec.taints[*].key'
kubectl describe node "$N1" | sed -n '/Allocated resources:/,/Events:/p'
```

| What you see | Why it matters |
|---|---|
| Labels `topology.kubernetes.io/zone=ap-south-1a`, `node.kubernetes.io/instance-type=t3.small`, `kops.k8s.io/instancegroup=nodes-ap-south-1a` | Well-known labels set by the cloud and kops: what selectors and spread constraints use |
| The control plane has the taint `node-role.kubernetes.io/control-plane` | Why your pods never land there: they don't tolerate it |
| `Allocated resources` | The **sum of requests** on the node, the scheduler's view of "full" (not the real usage) |

✅ **Checkpoint:** 3 nodes in `ap-south-1a`, two `t3.small` workers; only the control plane has a taint.

---

### ⭐ Step 2 — Spread the API Over Both Nodes

```bash
source ~/codekerdos/labs/0609/env.sh
cat > k8s/0609/api.yaml <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 4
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
          whenUnsatisfiable: DoNotSchedule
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
          resources:
            requests:
              cpu: 100m
              memory: 48Mi
            limits:
              cpu: 500m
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
EOF
kubectl apply -f k8s/0609/api.yaml -n "$NS"
kubectl rollout status deployment/api -n "$NS"
kubectl get pods -n "$NS" -l app=api -o custom-columns='POD:.metadata.name,NODE:.spec.nodeName' --sort-by=.spec.nodeName
```

| Field | Meaning |
|---|---|
| `topologyKey: kubernetes.io/hostname` | The "domains" to spread over: each node is one (`topology.kubernetes.io/zone` would spread over zones) |
| `maxSkew: 1` | The busiest and the emptiest domain may differ by at most 1 pod |
| `whenUnsatisfiable: DoNotSchedule` | Hard rule: rather stay Pending than break it. (`ScheduleAnyway` makes it a preference) |
| `cpu: 100m` request | The HPA in Step 4 measures CPU **as a percentage of this request** |

✅ **Checkpoint:** 2 api pods on each worker. One node dying would take only half of them.

---

### ⭐ Step 3 — A Node Reserved for Reports: Labels, Taints, Tolerations

> 🎫 **Ticket OB-6092:** "The nightly reports eat CPU. Give them their own node, and keep everything else off it."

```bash
source ~/codekerdos/labs/0609/env.sh
kubectl label node "$N2" orbitbazaar.example/pool=batch --overwrite
kubectl taint node "$N2" dedicated=batch:NoSchedule --overwrite
kubectl get nodes -L orbitbazaar.example/pool -o custom-columns='NODE:.metadata.name,POOL:.metadata.labels.orbitbazaar\.example/pool,TAINTS:.spec.taints[*].key'
kubectl run plain -n "$NS" --image=busybox:1.37 --restart=Never --overrides='{"spec":{"nodeSelector":{"orbitbazaar.example/pool":"batch"}}}' -- sleep 600
sleep 10
kubectl get pod plain -n "$NS"
kubectl describe pod plain -n "$NS" | grep -A3 '^Events:' | tail -2
kubectl delete pod plain -n "$NS" --now
```

The pod **wants** the batch node (nodeSelector) but doesn't **tolerate** its taint: it stays `Pending`. A report job needs both:

```bash
source ~/codekerdos/labs/0609/env.sh
cat > k8s/0609/reports-batch.yaml <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: reports-batch
spec:
  replicas: 2
  selector:
    matchLabels:
      app: reports-batch
  template:
    metadata:
      labels:
        app: reports-batch
    spec:
      tolerations:
        - key: dedicated
          operator: Equal
          value: batch
          effect: NoSchedule
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: orbitbazaar.example/pool
                    operator: In
                    values: ["batch"]
      containers:
        - name: api
          image: $IMG:2.0.0
          resources:
            requests:
              cpu: 25m
              memory: 48Mi
            limits:
              memory: 128Mi
EOF
kubectl apply -f k8s/0609/reports-batch.yaml -n "$NS"
kubectl rollout status deployment/reports-batch -n "$NS"
kubectl get pods -n "$NS" -o custom-columns='POD:.metadata.name,NODE:.spec.nodeName' --sort-by=.spec.nodeName
```

| Piece | Job |
|---|---|
| **Taint** `dedicated=batch:NoSchedule` on the node | Keeps **other** pods **off** the node |
| **Toleration** in the pod | Allows **this** pod onto a tainted node (but doesn't send it there) |
| **Node affinity** `orbitbazaar.example/pool In [batch]` | **Sends** the pod to the batch node |

You need both halves: a toleration alone could still land the reports on the shared node; affinity alone would be blocked by the
taint.

Now release the node for the rest of the course (the taint would keep **every** later lab's pods off it). The reports keep running:
taints with `NoSchedule` and affinity `…IgnoredDuringExecution` only act at scheduling time:

```bash
source ~/codekerdos/labs/0609/env.sh
kubectl taint node "$N2" dedicated=batch:NoSchedule-
kubectl get nodes -o custom-columns='NODE:.metadata.name,TAINTS:.spec.taints[*].key'
kubectl get pods -n "$NS" -l app=reports-batch -o wide
```

✅ **Checkpoint:** `plain` stayed `Pending` with `1 node(s) had untolerated taint {dedicated: batch}`; both `reports-batch` pods run on
`$N2`; after removing the taint only the control plane is tainted, and the reports still run.

---

### ⭐ Step 4 — Autoscale the API on CPU

```bash
source ~/codekerdos/labs/0609/env.sh
cat > k8s/0609/api-hpa.yaml <<'EOF'
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
  minReplicas: 2
  maxReplicas: 6
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 60
EOF
sed -i 's/replicas: 4/replicas: 2/' k8s/0609/api.yaml
kubectl apply -n "$NS" -f k8s/0609/api.yaml -f k8s/0609/api-hpa.yaml
sleep 30
kubectl get hpa api -n "$NS"
kubectl top pods -n "$NS" -l app=api
```

Now the sale starts: three load generators call `/api/burn?ms=100` (100 ms of CPU work per request) non-stop for 4 minutes:

```bash
source ~/codekerdos/labs/0609/env.sh
cat > k8s/0609/load.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: load
spec:
  replicas: 3
  selector:
    matchLabels:
      app: load
  template:
    metadata:
      labels:
        app: load
    spec:
      containers:
        - name: load
          image: busybox:1.37
          command: ["sh", "-c", "seq 2400 | xargs -I{} wget -qO- -T 3 'http://api:8080/api/burn?ms=100'; sleep 3600"]
          resources:
            requests:
              cpu: 10m
              memory: 16Mi
            limits:
              memory: 32Mi
EOF
kubectl apply -f k8s/0609/load.yaml -n "$NS"
kubectl get hpa api -n "$NS" --watch
```

Watch for 3–4 minutes (`TARGETS` climbs above `50%`, `REPLICAS` grows to 4, 5, 6), then Ctrl+C and stop the sale:

```bash
source ~/codekerdos/labs/0609/env.sh
kubectl describe hpa api -n "$NS" | sed -n '/^Events:/,$p'
kubectl get pods -n "$NS" -l app=api -o custom-columns='POD:.metadata.name,NODE:.spec.nodeName' --sort-by=.spec.nodeName
kubectl delete deployment load -n "$NS"
kubectl get hpa api -n "$NS" --watch
```

Ctrl+C when `REPLICAS` is back to `2` (about 1–2 minutes after the CPU drops), then commit:

```bash
source ~/codekerdos/labs/0609/env.sh
git add k8s/0609 && git commit -m "OB-6091: lab 0609: spread api, batch node, HPA" && git push
```

| Piece | Meaning |
|---|---|
| `averageUtilization: 50` | Target: average CPU use = 50 % of the pods' CPU **request** (50 m of 100 m) |
| desired replicas | `ceil(current × currentUtilization / target)`, between `minReplicas` and `maxReplicas` |
| `stabilizationWindowSeconds: 60` | Scale down only if lower numbers held for 60 s (default 300 s), so a short dip doesn't remove pods |
| New pods still spread | The topology spread constraint applies to every new replica too |
| `replicas: 2` in the file | Once an HPA owns a Deployment, the HPA sets `replicas`. Many teams remove `replicas` from the file entirely, so a later `apply` can't reset the HPA's choice |

✅ **Checkpoint:** `TARGETS` above 50 % and `REPLICAS` up to `6` (or close: the small nodes may run out of room); events
`New size: 4; reason: cpu resource utilization (percentage of request) above target`; after the load stops, back to `2`.

> 💡 An HPA scales **pods**. When the **nodes** are full, the **cluster autoscaler** or **Karpenter** adds nodes (kops supports both);
> here, extra pods would wait in `Pending`.

---

### 🚀 Step 5 — Scale on Memory Too  ·  *stretch*

```bash
source ~/codekerdos/labs/0609/env.sh
python3 - <<'PY'
import pathlib
p = pathlib.Path("k8s/0609/api-hpa.yaml"); t = p.read_text()
t = t.replace("""  behavior:""", """    - type: Resource
      resource:
        name: memory
        target:
          type: AverageValue
          averageValue: 100Mi
  behavior:""")
p.write_text(t)
PY
kubectl apply -f k8s/0609/api-hpa.yaml -n "$NS"
sleep 20
kubectl get hpa api -n "$NS"
git add k8s/0609/api-hpa.yaml && git commit -m "OB-6093: HPA on CPU and memory" && git push
```

✅ **Checkpoint:** `TARGETS` shows two values, like `cpu: 2%/50%, memory: 31Mi/100Mi`. The HPA computes a replica count for each metric
and uses the **highest**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The Reports API Never Starts"  ·  ~10 min

> 🎫 **Incident OB-6094 · from Ravi:** "I pinned the reports API to `ap-south-1b`, where our analytics database will live, for low
> latency. Both pods have been `Pending` for 10 minutes."

Create the problem (Ravi's Deployment):

```bash
source ~/codekerdos/labs/0609/env.sh
cat > k8s/0609/reports-api.yaml <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: reports-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: reports-api
  template:
    metadata:
      labels:
        app: reports-api
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: topology.kubernetes.io/zone
                    operator: In
                    values: ["ap-south-1b"]
      containers:
        - name: api
          image: $IMG:2.0.0
          resources:
            requests:
              cpu: 25m
              memory: 48Mi
EOF
kubectl apply -f k8s/0609/reports-api.yaml -n "$NS"
sleep 15
kubectl get pods -n "$NS" -l app=reports-api
```

Investigate:

```bash
source ~/codekerdos/labs/0609/env.sh
kubectl describe pod -n "$NS" -l app=reports-api | grep -A3 '^Events:' | tail -2
kubectl get nodes -L topology.kubernetes.io/zone
```

1. What exactly does the scheduler say?
2. Why can no node ever satisfy this rule in your cluster?
3. Fix it so the pods run now, but would still **prefer** `ap-south-1b` if the cluster ever had nodes there, and prove it.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `FailedScheduling: 0/3 nodes are available: 1 node(s) had untolerated taint {node-role.kubernetes.io/control-plane: }, 2 node(s)
   didn't match Pod's node affinity/selector.`
2. All nodes are in `ap-south-1a` (one zone, lab 0601). A **required** affinity to `ap-south-1b` can't be met, so the pods wait forever.
3. Turn the hard rule into a **preference**: the scheduler favours `ap-south-1b` nodes when they exist, and uses others otherwise:

```bash
source ~/codekerdos/labs/0609/env.sh
python3 - <<'PY'
import pathlib
p = pathlib.Path("k8s/0609/reports-api.yaml"); t = p.read_text()
t = t.replace("""          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: topology.kubernetes.io/zone
                    operator: In
                    values: ["ap-south-1b"]""", """          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              preference:
                matchExpressions:
                  - key: topology.kubernetes.io/zone
                    operator: In
                    values: ["ap-south-1b"]""")
p.write_text(t)
PY
kubectl apply -f k8s/0609/reports-api.yaml -n "$NS"
kubectl rollout status deployment/reports-api -n "$NS"
kubectl get pods -n "$NS" -l app=reports-api -o wide
git add k8s/0609/reports-api.yaml && git commit -m "OB-6094: reports-api prefers ap-south-1b instead of requiring it" && git push
```

   Both pods run (in `ap-south-1a`). The right long-term fix is to add nodes in `ap-south-1b` (a kops instance group there), then the
   preference does the rest.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0609/incident.md <<'EOF'
Symptom: <what the pods and the scheduler showed>
Cause:   <why no node matched>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0609/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0609/incident.md <<'EOF'
Symptom: both reports-api pods stayed Pending; FailedScheduling "0/3 nodes are available: ... 2 node(s) didn't match Pod's node affinity/selector"
Cause:   a requiredDuringScheduling node affinity demanded topology.kubernetes.io/zone=ap-south-1b, but every node in the cluster is in ap-south-1a
Fix:     changed it to preferredDuringScheduling (weight 100) for ap-south-1b and applied; both pods are Running on the ap-south-1a workers; committed and pushed
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0609/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Workloads spread over **zones** (`topology.kubernetes.io/zone`) as well as nodes, with three zones' worth of nodes.
- Dedicated pools are separate **node groups** (kops instance groups, EKS node groups) created with their labels and taints, so a
  replaced node comes back labelled and tainted automatically (labels set by hand with `kubectl` are lost when a node is replaced).
- The **cluster autoscaler** or **Karpenter** adds nodes when pods are Pending and removes idle ones; HPAs and node autoscaling work
  together.
- HPAs use custom metrics too (requests per second, queue length) through Prometheus adapters or KEDA.
- **PriorityClasses** let critical pods evict less important ones when the cluster is full.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0609
cat > ~/codekerdos/labs/0609/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0609 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0609/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0609; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
NS=ob-0609
raw() { gh api -H 'Accept: application/vnd.github.raw' "repos/$GHUSER/ob-shop-k8s/contents/$1" 2>/dev/null; }
nodes_of() { k get pods -n $NS -l app="$1" --field-selector=status.phase=Running -o jsonpath='{range .items[*]}{.spec.nodeName}{"\n"}{end}' | sort -u; }
c_spread()  { k get deploy api -n $NS -o jsonpath='{.spec.template.spec.topologySpreadConstraints[0].topologyKey} {.spec.template.spec.topologySpreadConstraints[0].maxSkew}' | grep -qx 'kubernetes.io/hostname 1' \
              && [ "$(nodes_of api | wc -l)" -ge 2 ]; }
c_batch()   { [ "$(k get deploy reports-batch -n $NS -o jsonpath='{.status.readyReplicas}')" = 2 ] && [ "$(nodes_of reports-batch | wc -l)" -eq 1 ] \
              && N=$(nodes_of reports-batch) && [ "$(k get node "$N" -o jsonpath='{.metadata.labels.orbitbazaar\.example/pool}')" = batch ] \
              && k get deploy reports-batch -n $NS -o jsonpath='{.spec.template.spec.tolerations[0].key}' | grep -qx dedicated; }
c_untaint() { ! k get nodes -o jsonpath='{range .items[*]}{.spec.taints[*].key}{"\n"}{end}' | grep -q dedicated; }
c_hpa()     { [ "$(k get hpa api -n $NS -o jsonpath='{.spec.minReplicas} {.spec.maxReplicas} {.spec.metrics[0].resource.target.averageUtilization}')" = "2 6 50" ] \
              && [ -n "$(k get hpa api -n $NS -o jsonpath='{.status.lastScaleTime}')" ]; }
c_scaled()  { k get events -n $NS --field-selector involvedObject.kind=HorizontalPodAutoscaler,reason=SuccessfulRescale -o jsonpath='{range .items[*]}{.message}{"\n"}{end}' | grep -q 'above target'; }
c_noload()  { ! k get deploy load -n $NS -o name | grep -q .; }
c_git()     { raw k8s/0609/api-hpa.yaml | grep -q 'averageUtilization: 50' && raw k8s/0609/reports-batch.yaml | grep -q 'tolerations'; }
c_reports() { [ "$(k get deploy reports-api -n $NS -o jsonpath='{.status.readyReplicas}')" = 2 ] \
              && k get deploy reports-api -n $NS -o jsonpath='{.spec.template.spec.affinity.nodeAffinity}' | grep -q preferredDuringScheduling \
              && ! k get deploy reports-api -n $NS -o jsonpath='{.spec.template.spec.affinity.nodeAffinity}' | grep -q requiredDuringScheduling; }
c_incident(){ incident "$DIR/incident.md"; }
c_memory()  { k get hpa api -n $NS -o jsonpath='{.spec.metrics[*].resource.name}' | grep -q memory; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 15 core    "api spread over both workers (maxSkew 1)"        "Step 2" c_spread
check 15 core    "reports-batch: tolerates, on the batch node"     "Step 3" c_batch
check 10 core    "No node is left with the dedicated taint"        "Step 3: kubectl taint node … dedicated=batch:NoSchedule-" c_untaint
check 10 core    "HPA api: 2–6 replicas, 50 % CPU, has scaled"     "Step 4" c_hpa
check 10 core    "HPA scaled up for CPU above target"              "Step 4: the load Deployment (run verify within the hour)" c_scaled
check 5  core    "Load generator removed"                          "Step 4: kubectl delete deployment load" c_noload
check 5  core    "Manifests in Git"                                "Step 4: git push" c_git
check 15 core    "reports-api runs with a preferred zone"          "Fix-it" c_reports
check 15 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "HPA also scales on memory"                       "Step 5" c_memory
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0609/verify.sh.tmp ~/codekerdos/labs/0609/verify.sh && chmod +x ~/codekerdos/labs/0609/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0609/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0609/verify.sh
```

| Check | Points |
|---|---|
| Spreading, the batch node, the taint removed | 40 |
| The HPA and its scaling | 25 |
| Manifests in Git | 5 |
| Fix-it: `reports-api` | 15 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0609/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0609`
3. The `Events:` part of `kubectl describe hpa api -n ob-0609` showing the scale-up

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `TARGETS` shows `<unknown>/50%` | metrics-server has no data for the pods yet, or the pods have no CPU **request** | Wait a minute; check `resources.requests.cpu` in `api.yaml` |
| HPA stays at 2 under load | The load pods aren't running, or `/api/burn` isn't reached | `kubectl logs deployment/load -n ob-0609`; `kubectl get pods -l app=load` |
| New api pods `Pending` during the scale-up | The two small workers are full (requests) | Expected near 6 replicas; it's the cluster autoscaler's job in production |
| api pods `Pending` with `didn't match pod topology spread constraints` | A taint or full node leaves only one usable node; `DoNotSchedule` refuses to break the spread | Remove the batch taint (Step 3); check `kubectl describe node` |
| `error: taint "dedicated" not found` | Already removed | Fine |
| Later labs' pods only run on one node | The batch taint is still there | `kubectl taint node <node> dedicated=batch:NoSchedule-` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. Delete the namespace and remove the node label (the taint is already gone):

```bash
source ~/codekerdos/labs/0609/env.sh
kubectl delete namespace ob-0609
kubectl label node "$N2" orbitbazaar.example/pool-
kubectl get nodes -L orbitbazaar.example/pool -o custom-columns='NODE:.metadata.name,TAINTS:.spec.taints[*].key'
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- The scheduler **filters** nodes (requests, selectors, affinity, taints) then **scores** them (spread, preferences).
- `nodeSelector` / node affinity **attract** pods; **taints** **repel** them unless they carry a matching **toleration**: dedicated
  nodes need both.
- Topology spread constraints (or anti-affinity) keep replicas on different nodes or zones, so one failure doesn't take them all.
- `required…` rules can leave pods Pending forever; `preferred…` rules bend.
- An **HPA** scales replicas to keep a metric near its target, measured against **requests**; metrics-server provides CPU and memory.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- The cluster autoscaler and Karpenter
- PriorityClasses and preemption
- The Vertical Pod Autoscaler, KEDA and custom metrics
- Pod affinity (co-locating pods) and `NoExecute` taints

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Assigning pods to nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/) · [Taints and tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
- [Pod topology spread constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/) · [Well-known labels](https://kubernetes.io/docs/reference/labels-annotations-taints/)
- [Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) · [HPA walkthrough](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0610 — Authorization and Security: RBAC, Pod Security, NetworkPolicies](../session-37-rbac-security/0610-rbac-pod-security.md)
