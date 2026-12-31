# 0602 — Pods, ReplicaSets and Deployments

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 6 · Containers & Orchestration | 30 · Workloads | ⭐ Core 75 min · 🚀 Stretch 10 min | 🟢 No extra cost: runs on your cluster from lab 0601 | kubectl, YAML, `ob-shop-api` 1.0.0 / 2.0.0 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In Docker you ran a **container**. In Kubernetes you never run a container directly: you ask the API for **objects**, and
controllers make them real.

| Object | What it is | Who keeps it alive |
|---|---|---|
| **Pod** | The smallest thing Kubernetes runs: one or more containers that share an IP and can share disks. Pods are **disposable**: when one dies, it's gone | Nobody (on its own) |
| **ReplicaSet** | "Keep **N** pods matching these labels running." A pod dies → it starts another | The ReplicaSet controller |
| **Deployment** | Manages ReplicaSets for you: changing the image creates a **new** ReplicaSet and moves pods over step by step (a **rolling update**), and can roll back | The Deployment controller |
| **Label** | A `key: value` tag on any object (`app: api`) | — |
| **Selector** | A query on labels: how a ReplicaSet (or a Service, lab 0603) finds **its** pods | — |
| **Namespace** | A folder for objects: names only need to be unique inside it, and access and quotas can be set per namespace | — |

```text
 Deployment api ─────────► ReplicaSet api-6d4f… (image 2.0.0, 3 pods) ──► pod api-6d4f…-a1b2c
   │ (you change the image)                                               pod api-6d4f…-c3d4e
   └─ keeps the old one ──► ReplicaSet api-7b9c… (image 1.0.0, 0 pods)    pod api-6d4f…-e5f6g
                            (for "rollout undo")
```

> 💡 **Analogy:** a Pod is **one worker**; a ReplicaSet is a **supervisor** told "always have three workers on shift"; a Deployment
> is the **manager** who, when the job changes, hires the new crew one by one and sends the old crew home, without ever leaving
> the shop empty.

The key idea is **declarative**: you write the *desired state* in YAML (`replicas: 3`, `image: …:2.0.0`) and `kubectl apply` it;
controllers compare it with reality all the time and fix any difference. You don't say *how*.

![Workloads: you apply a Deployment; the Deployment controller creates a ReplicaSet for each pod template (image 1.0.0, then 2.0.0); each ReplicaSet keeps its number of pods running, found by the labels app=api and tier=backend plus a pod-template-hash; the scheduler puts the pods on the two worker nodes; deleting a pod makes the ReplicaSet start a replacement](images/0602-workloads.svg)

### Your scenario

> 🎫 **Ticket OB-6021 · from Meera:** "Run the shop API on the cluster: three copies, so one crash never takes it down, and an
> upgrade from 1.0.0 to 2.0.0 without downtime. Everything as YAML in the repository."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Run, inspect, log, exec into and delete a pod; port-forward to it
- Write a pod as YAML, generate YAML with `--dry-run=client -o yaml`, and look up fields with `kubectl explain`
- Show how a ReplicaSet uses labels and selectors to keep N pods running, and why you rarely create one yourself
- Create a Deployment, scale it, roll it out to a new version, and read its rollout history
- Organise work with namespaces and labels; read events to debug a pod that won't start

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0601](../session-29-kops-cluster/0601-kops-cluster-on-aws.md) | `~/codekerdos/labs/k8s-login.sh` lists 3 `Ready` nodes; images `1.0.0`–`3.0.0` public on GHCR |

> 🧭 **Killercoda warm-up (optional, free):** the [Kubernetes playground](https://killercoda.com/playgrounds/scenario/kubernetes)
> scenarios on **Pods** and **Deployments** practise the same commands on a throw-away cluster.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0602
cat > ~/codekerdos/labs/0602/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0602 — Start here. Checks the cluster and GitHub, updates ob-shop-k8s, creates the lab namespace, writes env.sh.
# Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0602"; mkdir -p "$W" && cd "$W"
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
kubectl create namespace ob-0602 --dry-run=client -o yaml | kubectl apply -f - >/dev/null
kubectl label namespace ob-0602 lab=0602 --overwrite >/dev/null
ok "namespace ob-0602"
mkdir -p "$R/k8s/0602"
cat > env.sh <<EOF
export NS=ob-0602 IMG=$IMG GHUSER=$GHUSER
cd $R
EOF
ok "env.sh (NS=ob-0602, IMG=$IMG)"
echo "READY — run: source ~/codekerdos/labs/0602/env.sh"
START_SH
mv ~/codekerdos/labs/0602/start-lab.sh.tmp ~/codekerdos/labs/0602/start-lab.sh && chmod +x ~/codekerdos/labs/0602/start-lab.sh && ~/codekerdos/labs/0602/start-lab.sh
```

</details>

✅ **Checkpoint:** `cluster reachable: 3 nodes Ready (v1.36.8)`, `namespace ob-0602`, then `READY`.

> 🔁 **New terminal?** `~/codekerdos/labs/k8s-login.sh` once per session, then `source ~/codekerdos/labs/0602/env.sh` (it also takes
> you into `~/codekerdos/labs/ob-shop-k8s`).

---

### ⭐ Step 1 — Your First Pod

```bash
source ~/codekerdos/labs/0602/env.sh
kubectl run hello --image="$IMG:1.0.0" --port 8080 -n "$NS"
kubectl get pods -n "$NS" -o wide --watch
```

Press **Ctrl+C** when `hello` shows `1/1 Running`. Then look inside:

```bash
kubectl describe pod hello -n "$NS" | sed -n '/^Node:/p;/^IP:/p;/Containers:/,/Conditions:/p;/^Events:/,$p'
kubectl logs hello -n "$NS"
kubectl exec hello -n "$NS" -- python3 -c 'import urllib.request; print(urllib.request.urlopen("http://localhost:8080/api/info").read().decode())'
kubectl port-forward -n "$NS" pod/hello 8080:8080 >/dev/null & PF=$!; sleep 2
curl -s localhost:8080/api/info; echo
curl -s localhost:8080/api/products; echo
kill $PF
```

| Command | What it does |
|---|---|
| `kubectl run hello --image=…` | Creates **one pod** (the quick, imperative way: fine for experiments, never for real work) |
| `get pods -o wide --watch` | Live list: `ContainerCreating` (pulling the image) → `Running`; `-o wide` adds the pod's IP and node |
| `describe pod` | Everything about it: node, IP, container, image, state, and **Events** at the bottom (scheduled, pulled, created, started) |
| `logs` | The container's stdout: the API's JSON log lines |
| `exec … -- <command>` | Runs a command **inside** the container (the image has Python but no `curl`) |
| `port-forward pod/hello 8080:8080` | Tunnels `localhost:8080` on your laptop, through the API server, to port 8080 of the pod: for debugging only |

Now delete it, and watch what happens:

```bash
kubectl delete pod hello -n "$NS"
kubectl get pods -n "$NS"
```

✅ **Checkpoint:** `/api/info` returned `"version": "1.0.0"` and `"pod": "hello"`; after the delete, `No resources found in ob-0602
namespace.` A bare pod is **not** restarted by anyone once it's deleted, or when its node dies.

---

### ⭐ Step 2 — A Pod as YAML

Real work is **declarative**: a YAML file in Git, applied with `kubectl apply`. You don't have to type YAML from memory: let
kubectl draft it.

```bash
source ~/codekerdos/labs/0602/env.sh
kubectl run hello --image="$IMG:1.0.0" --port 8080 --dry-run=client -o yaml
kubectl explain pod.metadata.labels
kubectl explain pod.spec.containers.env
```

The tidied-up version, with **labels** and an environment variable:

```bash
cat > k8s/0602/pod.yaml <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: hello
  labels:
    app: hello
    tier: backend
spec:
  containers:
    - name: api
      image: $IMG:1.0.0
      ports:
        - containerPort: 8080
      env:
        - name: SHOP_NAME
          value: "Orbit Bazaar (pod from YAML)"
EOF
kubectl apply -f k8s/0602/pod.yaml -n "$NS"
kubectl get pods -n "$NS" --show-labels
kubectl get pod hello -n "$NS" -o jsonpath='{.status.podIP}{"  "}{.spec.nodeName}{"\n"}'
kubectl exec hello -n "$NS" -- python3 -c 'import urllib.request; print(urllib.request.urlopen("http://localhost:8080/api/info").read().decode())'
```

**🔍 Reading the YAML**

| Field | Meaning |
|---|---|
| `apiVersion: v1`, `kind: Pod` | Which kind of object, and which version of its API (`kubectl api-resources` lists them) |
| `metadata.name`, `metadata.labels` | Its name (unique per namespace and kind) and its labels: the handles everything else uses to find it |
| `spec.containers[]` | The containers: name, image (always with an exact tag), ports, environment |
| `<<EOF` (no quotes) | The shell fills in `$IMG` while writing the file, so the file holds your real image name |
| `-n "$NS"` | The namespace. (You could also put `namespace:` in the YAML) |

✅ **Checkpoint:** `hello  1/1  Running … app=hello,tier=backend`; `/api/info` shows `"shop": "Orbit Bazaar (pod from YAML)"`.

---

### ⭐ Step 3 — A ReplicaSet Keeps N Pods Alive

```bash
source ~/codekerdos/labs/0602/env.sh
cat > k8s/0602/replicaset.yaml <<EOF
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: hello-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: hello
  template:
    metadata:
      labels:
        app: hello
        tier: backend
    spec:
      containers:
        - name: api
          image: $IMG:1.0.0
          ports:
            - containerPort: 8080
EOF
kubectl apply -f k8s/0602/replicaset.yaml -n "$NS"
kubectl get rs,pods -n "$NS" --show-labels
```

Count the pods. You asked for 3, but there are only **2 new** ones. Why? Then kill one and watch:

```bash
kubectl delete pod -n "$NS" "$(kubectl get pods -n "$NS" -l app=hello -o jsonpath='{.items[0].metadata.name}')"
kubectl get pods -n "$NS" -l app=hello
kubectl scale rs hello-rs --replicas=5 -n "$NS"
kubectl get pods -n "$NS" -l app=hello
kubectl get pod hello -n "$NS" -o jsonpath='{.metadata.ownerReferences[0].kind}{"/"}{.metadata.ownerReferences[0].name}{"\n"}'
```

**🔍 What happened**

- The selector `app: hello` **also matched your pod from Step 2**, so the ReplicaSet **adopted** it (look at its new
  `ownerReferences`) and only created two more. Selectors are queries: anything with matching labels counts.
- You deleted a pod → the ReplicaSet saw 2 of 3 and started a new one within seconds. That's **self-healing**.
- `kubectl scale` changed the desired number; the controller did the rest.

A ReplicaSet can't **upgrade** anything, though: change its image and only *new* pods get it. That's why you use **Deployments**.
Remove it (this also deletes its pods, including the adopted `hello`):

```bash
kubectl delete rs hello-rs -n "$NS"
kubectl get pods -n "$NS"
```

✅ **Checkpoint:** only 2 pods were created at first; the deleted pod was replaced; `ReplicaSet/hello-rs` was `hello`'s owner;
after deleting the ReplicaSet, no pods are left.

---

### ⭐ Step 4 — A Deployment: Scale, Upgrade, History

> 🎫 **Ticket OB-6022:** "Three replicas of the API, 1.0.0 today, 2.0.0 next, with no gap in service. And a record of what changed."

```bash
source ~/codekerdos/labs/0602/env.sh
cat > k8s/0602/deployment.yaml <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  labels:
    app: api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
        tier: backend
    spec:
      containers:
        - name: api
          image: $IMG:1.0.0
          ports:
            - containerPort: 8080
EOF
kubectl apply -f k8s/0602/deployment.yaml -n "$NS"
kubectl rollout status deployment/api -n "$NS"
kubectl get deploy,rs,pods -n "$NS" -o wide
```

Notice the names: `api` (Deployment) → `api-<hash>` (ReplicaSet) → `api-<hash>-<random>` (pods), spread over both nodes. Scale up,
then **upgrade** by changing the image in the file:

```bash
kubectl scale deployment api --replicas=4 -n "$NS"
kubectl get pods -n "$NS" -l app=api
sed -i 's/replicas: 3/replicas: 4/; s/ob-shop-api:1.0.0/ob-shop-api:2.0.0/' k8s/0602/deployment.yaml
kubectl diff -f k8s/0602/deployment.yaml -n "$NS"
kubectl apply -f k8s/0602/deployment.yaml -n "$NS"
kubectl annotate deployment api -n "$NS" kubernetes.io/change-cause="OB-6022: upgrade to 2.0.0" --overwrite
kubectl rollout status deployment/api -n "$NS"
kubectl get rs -n "$NS" -o wide
kubectl rollout history deployment/api -n "$NS"
kubectl port-forward -n "$NS" deployment/api 8080:8080 >/dev/null & PF=$!; sleep 2
curl -s localhost:8080/api/info; echo
kill $PF
```

| Command | What it does |
|---|---|
| `kubectl rollout status` | Waits until the new pods are ready and the old ones gone |
| `sed -i …` then `apply` | The file in Git stays the truth: change it, then apply it. (`kubectl scale` alone would be undone by the next `apply` of an old file) |
| `kubectl diff -f` | Shows what `apply` **would** change on the live object, before you do it |
| `annotate … change-cause` | A note stored on the Deployment and copied into the rollout history |
| `get rs -o wide` | Two ReplicaSets now: the new one (`2.0.0`, 4 pods) and the old one (`1.0.0`, **0** pods), kept so you can roll back |
| `rollout history` | One revision per pod template: `1` and `2  OB-6022: upgrade to 2.0.0` |

✅ **Checkpoint:** 4 pods `Running`; two ReplicaSets (`DESIRED 4` with `:2.0.0`, `DESIRED 0` with `:1.0.0`); `/api/info` shows
`"version": "2.0.0"`.

Self-healing, at Deployment scale. Delete **every** pod at once:

```bash
kubectl delete pods -n "$NS" -l app=api --wait=false
kubectl get pods -n "$NS" -l app=api --watch
```

Ctrl+C when 4 new pods are `Running`: the ReplicaSet replaced all of them.

---

### ⭐ Step 5 — Namespaces, Labels and Selectors

```bash
source ~/codekerdos/labs/0602/env.sh
kubectl get namespaces --show-labels
kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide
kubectl get pods --all-namespaces -l app=api
kubectl get pods -n "$NS" -L tier -l 'tier in (backend,frontend)'
kubectl label pods -n "$NS" -l app=api team=checkout
kubectl get pods -n "$NS" -l app=api,team=checkout
kubectl config set-context --current --namespace="$NS"
kubectl get pods
kubectl config set-context --current --namespace=default
```

| Idea | What you just saw |
|---|---|
| Namespaces | `default`, `kube-system` (the cluster's own pods), `kube-public`, `kube-node-lease`, and your `ob-0602` |
| `-l k8s-app=kube-dns` | Selectors work on every object and in every namespace: CoreDNS's pods carry that label |
| `-A -l app=api` | Across all namespaces |
| `-l 'tier in (…)'`, `-L tier` | A set-based selector; `-L` shows the label as a column |
| `kubectl label` | Labels can be added to live objects. (These ones will vanish when the pods are replaced: the template doesn't have them) |
| `set-context --namespace` | Changes the default namespace for your kubeconfig, so you can drop `-n`. Set it back so later labs don't surprise you |

Commit the manifests (manifests live in Git, next to the code):

```bash
source ~/codekerdos/labs/0602/env.sh
git add k8s/0602
git commit -m "OB-6021: lab 0602 manifests: pod, replicaset, api deployment"
git push
```

✅ **Checkpoint:** `kube-dns` pods found in `kube-system`; the `team=checkout` selector returns your 4 api pods; the push succeeds.

---

### 🚀 Step 6 — Events and the Pod Lifecycle  ·  *stretch*

```bash
source ~/codekerdos/labs/0602/env.sh
kubectl get events -n "$NS" --sort-by=.lastTimestamp | tail -15
kubectl get pod -n "$NS" -l app=api -o jsonpath='{range .items[*]}{.metadata.name}{"  "}{.status.phase}{"  restarts="}{.status.containerStatuses[0].restartCount}{"  "}{.spec.nodeName}{"\n"}{end}'
kubectl explain deployment.spec.revisionHistoryLimit
kubectl patch deployment api -n "$NS" -p '{"spec":{"revisionHistoryLimit":5}}'
kubectl get deployment api -n "$NS" -o jsonpath='{.spec.revisionHistoryLimit}{"\n"}'
```

Events (`Scheduled`, `Pulling`, `Pulled`, `Created`, `Started`, `Killing`, `ScalingReplicaSet`) are the cluster's diary: kept for
about an hour. `revisionHistoryLimit` is how many old ReplicaSets a Deployment keeps for rollbacks (default 10).

✅ **Checkpoint:** events list the scale-ups and the rollout; the last command prints `5`. A later `kubectl apply` of your file keeps
it: `apply` only manages the fields that are **in** the file (check with `kubectl diff -f k8s/0602/deployment.yaml -n "$NS"`).
Put it in the YAML anyway if you want it in Git.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The New Pods Never Start"  ·  ~15 min

> 🎫 **Incident OB-6023 · from Ravi:** "I deployed the checkout API for my team. The Deployment exists, but none of its pods ever
> become ready. I copied the image name from the release notes."

Create the problem (Ravi's Deployment):

```bash
source ~/codekerdos/labs/0602/env.sh
cat > k8s/0602/api-ravi.yaml <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-ravi
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api-ravi
  template:
    metadata:
      labels:
        app: api-ravi
    spec:
      containers:
        - name: api
          image: $IMG:2.0
          ports:
            - containerPort: 8080
EOF
kubectl apply -f k8s/0602/api-ravi.yaml -n "$NS"
sleep 30
kubectl get deploy,pods -n "$NS" -l app=api-ravi
```

Investigate:

```bash
source ~/codekerdos/labs/0602/env.sh
kubectl describe pod -n "$NS" -l app=api-ravi | sed -n '/Image:/p;/^Events:/,$p' | head -20
kubectl get events -n "$NS" --field-selector reason=Failed --sort-by=.lastTimestamp | tail -3
```

1. What `STATUS` do the pods show, and what does the **Events** section say exactly?
2. Why does the kubelet keep retrying slower and slower?
3. Fix it in the file, apply it, and prove both pods run.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `ErrImagePull`, then `ImagePullBackOff`. Events: `Failed to pull image "ghcr.io/<you>/ob-shop-api:2.0": … not found` and
   `Error: ErrImagePull`, then `Back-off pulling image`. The registry has `2.0.0`, not `2.0`: tags are exact strings, not versions.
2. **BackOff**: after each failure the kubelet waits longer (10 s, 20 s, 40 s… up to 5 minutes) so a broken image doesn't hammer the
   registry. The Deployment keeps the pods, so it starts by itself once the image exists.
3. Correct the tag in the file and apply:

```bash
source ~/codekerdos/labs/0602/env.sh
sed -i 's/ob-shop-api:2.0$/ob-shop-api:2.0.0/' k8s/0602/api-ravi.yaml
grep 'image:' k8s/0602/api-ravi.yaml
kubectl apply -f k8s/0602/api-ravi.yaml -n "$NS"
kubectl rollout status deployment/api-ravi -n "$NS"
kubectl get pods -n "$NS" -l app=api-ravi
git add k8s/0602/api-ravi.yaml && git commit -m "OB-6023: api-ravi: exact image tag 2.0.0" && git push
```

   `rollout status` reports `successfully rolled out`, and both `api-ravi` pods are `1/1 Running`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0602/incident.md <<'EOF'
Symptom: <what the pods showed, and the event message>
Cause:   <why the image couldn't be pulled>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0602/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0602/incident.md <<'EOF'
Symptom: api-ravi pods stuck in ErrImagePull / ImagePullBackOff; events said "Failed to pull image ghcr.io/<me>/ob-shop-api:2.0 ... not found"
Cause:   the image tag 2.0 does not exist in GHCR; only 2.0.0 does (tags are exact strings), so the kubelet could not pull it and backed off
Fix:     changed the image to ob-shop-api:2.0.0 in api-ravi.yaml, kubectl apply; rollout status "successfully rolled out", 2 pods 1/1 Running
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0602/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Nobody runs bare pods or ReplicaSets: workloads are **Deployments** (stateless), **StatefulSets** (databases, lab 0608),
  **DaemonSets** (one pod per node: log and network agents like Cilium) or **Jobs/CronJobs** (run to completion).
- Manifests live in Git and are applied by a pipeline or a GitOps tool (Argo CD, Flux) that keeps the cluster equal to the
  repository. `kubectl edit` on production is an emergency tool.
- Images are pinned by **digest** (`@sha256:…`) or immutable tags, never `latest`.
- Teams get their own **namespaces**, with access rules (lab 0610) and quotas (lab 0611).
- A standard label set (`app.kubernetes.io/name`, `/version`, `/part-of`, `/managed-by`) lets every tool find and group things.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0602
cat > ~/codekerdos/labs/0602/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0602 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0602/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0602; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
NS=ob-0602; OWNER=$(echo "${GHUSER:-}" | tr '[:upper:]' '[:lower:]'); IMG="ghcr.io/$OWNER/ob-shop-api"
D() { k get deployment "$1" -n $NS -o json; }
raw() { gh api -H 'Accept: application/vnd.github.raw' "repos/$GHUSER/ob-shop-k8s/contents/$1" 2>/dev/null; }
c_ns()      { [ "$(k get ns $NS -o jsonpath='{.metadata.labels.lab}')" = 0602 ]; }
c_pod()     { [ "$(k get pod hello -n $NS -o name)" = "" ] && raw k8s/0602/pod.yaml | grep -q 'kind: Pod' && raw k8s/0602/replicaset.yaml | grep -q 'kind: ReplicaSet'; }
c_deploy()  { [ "$(D api | pj 'd["spec"]["template"]["spec"]["containers"][0]["image"]')" = "$IMG:2.0.0" ] \
              && [ "$(D api | pj 'd["status"].get("readyReplicas",0)')" -ge 4 ] && [ "$(D api | pj 'd["spec"]["selector"]["matchLabels"]["app"]')" = api ]; }
c_labels()  { [ "$(k get pods -n $NS -l app=api,tier=backend --no-headers | grep -c ' Running ')" -ge 4 ]; }
c_history() { R=$(k get rs -n $NS -l app=api -o json | pj '" ".join(sorted(r["spec"]["template"]["spec"]["containers"][0]["image"].split(":")[-1]+"="+str(r["spec"]["replicas"]) for r in d["items"]))'); \
              printf '%s' "$R" | grep -q '1.0.0=0' && printf '%s' "$R" | grep -q '2.0.0=4'; }
c_cause()   { k rollout history deployment/api -n $NS | grep -q 'OB-6022'; }
c_git()     { raw k8s/0602/deployment.yaml | grep -q 'ob-shop-api:2.0.0' && raw k8s/0602/deployment.yaml | grep -q 'replicas: 4'; }
c_ravi()    { [ "$(D api-ravi | pj 'd["spec"]["template"]["spec"]["containers"][0]["image"]')" = "$IMG:2.0.0" ] && [ "$(D api-ravi | pj 'd["status"].get("readyReplicas",0)')" -ge 2 ] \
              && raw k8s/0602/api-ravi.yaml | grep -q 'ob-shop-api:2.0.0'; }
c_incident(){ incident "$DIR/incident.md"; }
c_limit()   { [ "$(D api | pj 'd["spec"]["revisionHistoryLimit"]')" = 5 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "Namespace ob-0602 (label lab=0602)"              "Step 0: start-lab.sh" c_ns
check 10 core    "Pod and ReplicaSet YAML in Git, stray pod gone"  "Steps 2–3, then git push (Step 5)" c_pod
check 20 core    "Deployment api: image 2.0.0, 4 ready"            "Step 4" c_deploy
check 10 core    "4 running pods labelled app=api,tier=backend"    "Step 4: the pod template labels" c_labels
check 10 core    "ReplicaSets: 1.0.0 kept at 0, 2.0.0 at 4"        "Step 4: the upgrade with sed + apply" c_history
check 5  core    "Rollout history has the change-cause"            "Step 4: kubectl annotate … change-cause" c_cause
check 10 core    "deployment.yaml in Git: 2.0.0, 4 replicas"       "Step 5: git add k8s/0602 && git push" c_git
check 15 core    "api-ravi fixed: 2.0.0, 2 ready, in Git"          "Fix-it" c_ravi
check 15 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "revisionHistoryLimit is 5"                       "Step 6" c_limit
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0602/verify.sh.tmp ~/codekerdos/labs/0602/verify.sh && chmod +x ~/codekerdos/labs/0602/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0602/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0602/verify.sh
```

| Check | Points |
|---|---|
| Namespace, pod and ReplicaSet | 15 |
| The Deployment, its labels, its rollout and history | 45 |
| Manifests in Git | 10 |
| Fix-it: `api-ravi` | 15 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0602/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0602`
3. The link to `k8s/0602/` in your `ob-shop-k8s` repository

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `error: You must be logged in to the server (Unauthorized)` | The 24-hour admin certificate expired | `~/codekerdos/labs/k8s-login.sh` |
| `Unable to connect to the server … i/o timeout` | Your public IP changed | `~/codekerdos/labs/k8s-myip.sh` |
| Pod `Pending` for minutes | Not enough room on the nodes, or a node isn't ready | `kubectl describe pod <name>`: the event says why (`Insufficient memory`, …); `kubectl get nodes` |
| `ImagePullBackOff` on `1.0.0`/`2.0.0` | The GHCR package isn't public, or `$IMG` is wrong | `echo $IMG`; lab 0601, Step 5 |
| `unable to listen on port 8080` (port-forward) | An old port-forward is still running | `pkill -f "port-forward"` and try again |
| `error: the server doesn't have a resource type "rs"` | Typo, or no `-n` and you're looking in `default` | `kubectl get rs -n ob-0602` |
| `The Deployment "api" is invalid: spec.selector … field is immutable` | You changed the selector of an existing Deployment | Selectors can't change: put the old one back, or delete and recreate the Deployment |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. Then delete the lab's namespace, which deletes **everything** in it:

```bash
kubectl delete namespace ob-0602
kubectl get namespaces
```

The manifests stay in your repository, and the cluster stays up for the next lab.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- You declare the desired state in YAML and `kubectl apply` it; controllers keep reality equal to it.
- A **pod** is disposable; a **ReplicaSet** keeps N pods matching its **selector** alive; a **Deployment** manages ReplicaSets to
  roll out new versions and keep history.
- **Labels and selectors** connect everything: be careful, a selector matches *any* object with those labels.
- `get / describe / logs / exec / port-forward / events` are how you look inside; events tell you why a pod won't start.
- Change the file in Git, `kubectl diff`, then `kubectl apply`: the repository stays the truth.
- A **namespace** groups a lab, a team or an app, and deleting it removes everything inside.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Multi-container pods (sidecars, init containers)
- DaemonSets, Jobs and CronJobs
- Pod disruption budgets and priority (lab 0611)
- GitOps tools (Argo CD, Flux)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) · [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/) · [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Labels and selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) · [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
- [Declarative management with kubectl apply](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/) · [Debug pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0603 — Services and Cluster Networking](../session-31-services-networking/0603-services-networking.md)
