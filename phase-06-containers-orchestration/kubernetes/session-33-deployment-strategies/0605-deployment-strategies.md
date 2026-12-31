# 0605 — Deployment Strategies: Rolling, Recreate, Blue/Green, Canary

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 6 · Containers & Orchestration | 33 · Deployment strategies | ⭐ Core 85 min · 🚀 Stretch 10 min | 🟢 No extra cost: runs on your cluster | kubectl rollout, Services, labels, `ob-shop-api` 1.0.0 → 3.0.0 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Every release is a risk. A **deployment strategy** decides how the old version is replaced by the new one: how fast, how many users
see the new version first, and how quickly you can go back.

| Strategy | How | Downtime | Rollback | Extra capacity | Kubernetes way |
|---|---|---|---|---|---|
| **Rolling update** | Replace pods a few at a time, each new one must be **ready** first | None | `kubectl rollout undo` (minutes) | A little (`maxSurge`) | Deployment default |
| **Recreate** | Stop **all** old pods, then start the new ones | Yes | Redeploy | None | `strategy: Recreate` |
| **Blue/green** | Run the new version **next to** the old one, test it, then switch **all** traffic at once | None | Switch back (seconds) | Double | Two Deployments, flip the Service's selector |
| **Canary** | Send a **small share** of traffic to the new version, watch it, then grow the share | None | Remove the canary (seconds) | A little | Two Deployments behind one Service (here); exact weights with Gateway API (lab 0606) |

| Rolling update setting | Meaning | Today |
|---|---|---|
| `maxSurge` | How many pods **above** `replicas` may exist during the update | `1` |
| `maxUnavailable` | How many pods **below** `replicas` may be not ready | `0`: never lose capacity |
| `minReadySeconds` | A new pod must stay ready this long before it counts | `5` |
| `progressDeadlineSeconds` | No progress for this long → the rollout is marked **failed** (it doesn't undo itself) | `120` |

> 💡 **Analogy:** rolling = changing a train's carriages one at a time while it runs; recreate = stopping the train; blue/green = a
> second train on the next platform, then moving everyone across; canary = letting a few passengers try the new train first.

![Deployment strategies: a rolling update replaces pods one by one with maxSurge 1 and maxUnavailable 0; Recreate stops every old pod before starting new ones, leaving a gap; blue/green runs two Deployments, color blue and color green, and the shop Service's selector is switched from blue to green at once; a canary runs three stable pods and one canary pod behind the same Service so about a quarter of requests reach the new version](images/0605-strategies.svg)

### Your scenario

> 🎫 **Ticket OB-6051 · from Meera:** "Sale day is coming. Releases must never drop a single request, a bad release must be undone in
> seconds, and the risky payment change (3.0.0) must go to a few customers first."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Tune a rolling update (`maxSurge`, `maxUnavailable`, `minReadySeconds`, `progressDeadlineSeconds`) and prove it drops no requests
- Watch a bad release get stuck safely, roll it back, then fix it forward
- Compare the Recreate strategy's downtime with a rolling update
- Run a blue/green release by switching a Service's selector, and roll back in seconds
- Run a canary with replica ratios, and promote it
- Debug a rollout stuck on unschedulable pods

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0604](../session-32-config-probes/0604-configmaps-secrets-probes.md) | Probes, requests and limits, ConfigMaps |
| Cluster | `~/codekerdos/labs/k8s-login.sh` lists 3 `Ready` nodes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

The start script runs the API at **1.0.0** with everything from lab 0604 (probes, resources) and a rolling-update strategy, and
writes a `traffic` helper.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0605
cat > ~/codekerdos/labs/0605/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0605 — Start here. Checks the cluster and GitHub, updates ob-shop-k8s, creates namespace ob-0605 with the api
# Deployment (4 × 1.0.0) and Service, and writes env.sh with the traffic helper. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0605"; mkdir -p "$W" && cd "$W"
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
kubectl create namespace ob-0605 --dry-run=client -o yaml | kubectl apply -f - >/dev/null
kubectl label namespace ob-0605 lab=0605 --overwrite >/dev/null
mkdir -p "$R/k8s/0605"
if [ ! -f "$R/k8s/0605/api.yaml" ]; then
cat > "$R/k8s/0605/api.yaml" <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 4
  minReadySeconds: 5
  progressDeadlineSeconds: 120
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: $IMG:1.0.0
          ports:
            - name: http
              containerPort: 8080
          resources:
            requests:
              cpu: 25m
              memory: 48Mi
            limits:
              memory: 128Mi
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            periodSeconds: 2
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 10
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
fi
kubectl apply -n ob-0605 -f "$R/k8s/0605/api.yaml" >/dev/null
kubectl annotate deployment api -n ob-0605 kubernetes.io/change-cause="OB-6051: start at 1.0.0" --overwrite >/dev/null
kubectl rollout status deployment/api -n ob-0605 --timeout=180s >/dev/null && ok "namespace ob-0605: api (4 × 1.0.0) and its Service"
cat > env.sh <<EOF
export NS=ob-0605 IMG=$IMG GHUSER=$GHUSER
cd $R
EOF
cat >> env.sh <<'EOF'
# traffic <service> [seconds]: 2 requests a second to http://<service>:8080/api/info from a throw-away pod; counts answers by version
traffic() {
  kubectl run "traffic-$(date +%s)" -n "$NS" --rm -i --restart=Never --quiet --image=busybox:1.37 -- \
    sh -c "seq $(( ${2:-20} * 2 )) | xargs -I{} sh -c 'wget -qO- -T 1 http://$1:8080/api/info 2>/dev/null | grep -o \"\\\"version\\\": \\\"[^\\\"]*\\\"\" || echo FAIL; sleep 0.5'" | sort | uniq -c
}
EOF
ok "env.sh (NS=ob-0605, traffic helper)"
echo "READY — run: source ~/codekerdos/labs/0605/env.sh"
START_SH
mv ~/codekerdos/labs/0605/start-lab.sh.tmp ~/codekerdos/labs/0605/start-lab.sh && chmod +x ~/codekerdos/labs/0605/start-lab.sh && ~/codekerdos/labs/0605/start-lab.sh
```

</details>

✅ **Checkpoint:** `namespace ob-0605: api (4 × 1.0.0) and its Service`, then `READY`.

Try the helper. It runs a `busybox` pod that calls the `api` Service twice a second and counts the answers by version
(`FAIL` = a request that didn't get an answer):

```bash
source ~/codekerdos/labs/0605/env.sh
traffic api 10
```

✅ **Checkpoint:** `20 "version": "1.0.0"`, no `FAIL`.

---

### ⭐ Step 1 — A Rolling Update That Drops Nothing

Start the upgrade, and **at the same time** send traffic for 40 seconds:

```bash
source ~/codekerdos/labs/0605/env.sh
sed -i 's/ob-shop-api:1.0.0/ob-shop-api:2.0.0/' k8s/0605/api.yaml
kubectl apply -f k8s/0605/api.yaml -n "$NS"
kubectl annotate deployment api -n "$NS" kubernetes.io/change-cause="OB-6052: 2.0.0" --overwrite
traffic api 40
kubectl rollout status deployment/api -n "$NS"
kubectl get rs -n "$NS" -o wide
kubectl describe deployment api -n "$NS" | sed -n '/^Events:/,$p'
```

**🔍 Reading the events**

`Scaled up replica set api-<new> from 0 to 1` → (new pod ready for 5 s) → `Scaled down … api-<old> from 4 to 3` → `Scaled up … to 2` …
With `maxSurge: 1` and `maxUnavailable: 0` there are always **at least 4 ready pods** and at most 5. A new pod only counts once its
**readiness probe** passes and it has stayed ready for `minReadySeconds`.

✅ **Checkpoint:** `traffic` shows a mix of `"1.0.0"` and `"2.0.0"` and **no `FAIL`**; the ReplicaSet for `2.0.0` has 4 pods, the one
for `1.0.0` has 0; the events alternate scale-up and scale-down one pod at a time.

---

### ⭐ Step 2 — A Bad Release, Stuck Safely, Then Rolled Back

> 🎫 **Ticket OB-6053 · from Asha:** "3.0.0 is out. Deploy it."

```bash
source ~/codekerdos/labs/0605/env.sh
sed -i 's/ob-shop-api:2.0.0/ob-shop-api:3.0.0/' k8s/0605/api.yaml
kubectl apply -f k8s/0605/api.yaml -n "$NS"
kubectl annotate deployment api -n "$NS" kubernetes.io/change-cause="OB-6053: 3.0.0" --overwrite
kubectl rollout status deployment/api -n "$NS" --timeout=60s || echo "⚠ rollout did not finish"
kubectl get pods -n "$NS" -l app=api
traffic api 10
```

The new pod is in `CrashLoopBackOff`, but customers notice **nothing**: with `maxUnavailable: 0`, Kubernetes never removed an old pod
because no new pod became ready. Find out why the new pod crashes:

```bash
source ~/codekerdos/labs/0605/env.sh
kubectl logs -n "$NS" -l app=api --prefix --tail=1 | grep -i payment
sleep 60
kubectl get deployment api -n "$NS" -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}{"\n"}{end}'
```

After `progressDeadlineSeconds` (120 s) the `Progressing` condition turns `False` with reason **`ProgressDeadlineExceeded`**: your
pipeline's alarm bell. Kubernetes doesn't undo it for you: you do.

```bash
source ~/codekerdos/labs/0605/env.sh
kubectl rollout history deployment/api -n "$NS"
kubectl rollout undo deployment/api -n "$NS"
kubectl rollout status deployment/api -n "$NS"
kubectl rollout history deployment/api -n "$NS"
sed -i 's/ob-shop-api:3.0.0/ob-shop-api:2.0.0/' k8s/0605/api.yaml
kubectl diff -f k8s/0605/api.yaml -n "$NS" | grep -E '^[-+] ' | grep -v -E 'generation|change-cause|last-applied' || echo "✔ the file matches the cluster again"
```

✅ **Checkpoint:** the 3.0.0 pod's log says `PAYMENT_URL is required since version 3.0.0; refusing to start`; `traffic` showed only
`2.0.0`, no `FAIL`; `Progressing=False ProgressDeadlineExceeded`; after the undo the history's newest revision is the 2.0.0 template
again, all pods run `2.0.0`, and the file says `2.0.0` too.

> ⚠️ `rollout undo` changes the **cluster**, not your file. Always bring the file back in line (the `sed`), or the next `apply`
> re-deploys the bad version.

---

### ⭐ Step 3 — Fix Forward: 3.0.0 With Its Configuration

3.0.0 needs to know where the payment service is. Give it `PAYMENT_URL` from a ConfigMap, then release again:

```bash
source ~/codekerdos/labs/0605/env.sh
kubectl create configmap payment -n "$NS" --from-literal=PAYMENT_URL=http://payments.orbitbazaar.internal:9000 \
  --dry-run=client -o yaml > k8s/0605/payment-config.yaml
kubectl apply -f k8s/0605/payment-config.yaml -n "$NS"
python3 - <<'PY'
import pathlib
p = pathlib.Path("k8s/0605/api.yaml"); t = p.read_text()
t = t.replace("ob-shop-api:2.0.0", "ob-shop-api:3.0.0")
t = t.replace("""          resources:""", """          envFrom:
            - configMapRef:
                name: payment
          resources:""", 1)
p.write_text(t)
PY
kubectl apply -f k8s/0605/api.yaml -n "$NS"
kubectl annotate deployment api -n "$NS" kubernetes.io/change-cause="OB-6054: 3.0.0 with PAYMENT_URL" --overwrite
traffic api 40
kubectl rollout status deployment/api -n "$NS"
git add k8s/0605 && git commit -m "OB-6054: api 3.0.0 with PAYMENT_URL; rolling update settings" && git push
```

✅ **Checkpoint:** `traffic` moves from `2.0.0` to `3.0.0` with no `FAIL`; `rollout status` says `successfully rolled out`.

---

### ⭐ Step 4 — Recreate: the Strategy With a Gap

```bash
source ~/codekerdos/labs/0605/env.sh
sed -e 's/^  name: api$/  name: api-recreate/' -e 's/app: api$/app: api-recreate/' -e 's/ob-shop-api:3.0.0/ob-shop-api:1.0.0/' \
    -e '/rollingUpdate:/,/maxUnavailable: 0/d' -e 's/type: RollingUpdate/type: Recreate/' k8s/0605/api.yaml > k8s/0605/api-recreate.yaml
grep -nE 'name: api|app: |type: |image:' k8s/0605/api-recreate.yaml
kubectl apply -f k8s/0605/api-recreate.yaml -n "$NS"
kubectl rollout status deployment/api-recreate -n "$NS"
sed -i 's/ob-shop-api:1.0.0/ob-shop-api:2.0.0/' k8s/0605/api-recreate.yaml
kubectl apply -f k8s/0605/api-recreate.yaml -n "$NS"
traffic api-recreate 30
kubectl describe deployment api-recreate -n "$NS" | sed -n '/^Events:/,$p' | tail -3
```

✅ **Checkpoint:** `traffic` shows `1.0.0`, then a run of **`FAIL`**, then `2.0.0`; the events show `Scaled down … to 0` **before**
`Scaled up … to 4`. Recreate is for apps that can't run two versions at once (an old and a new version that would corrupt shared
data): you trade a short outage for safety.

---

### ⭐ Step 5 — Blue/Green: Switch Everything at Once

> 🎫 **Ticket OB-6055 · from Meera:** "For the sale, run the new version fully warmed up next to the old one, test it privately,
> then switch everyone over in one go. And switch back in seconds if anything looks wrong."

```bash
source ~/codekerdos/labs/0605/env.sh
cat > k8s/0605/blue-green.yaml <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-blue
spec:
  replicas: 2
  selector:
    matchLabels:
      app: shop
      color: blue
  template:
    metadata:
      labels:
        app: shop
        color: blue
    spec:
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
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-green
spec:
  replicas: 2
  selector:
    matchLabels:
      app: shop
      color: green
  template:
    metadata:
      labels:
        app: shop
        color: green
    spec:
      containers:
        - name: api
          image: $IMG:3.0.0
          envFrom:
            - configMapRef:
                name: payment
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
---
apiVersion: v1
kind: Service
metadata:
  name: shop
spec:
  selector:
    app: shop
    color: blue
  ports:
    - port: 8080
      targetPort: http
---
apiVersion: v1
kind: Service
metadata:
  name: shop-preview
spec:
  selector:
    app: shop
    color: green
  ports:
    - port: 8080
      targetPort: http
EOF
kubectl apply -f k8s/0605/blue-green.yaml -n "$NS"
kubectl rollout status deployment/shop-green -n "$NS"
traffic shop 5
traffic shop-preview 5
```

Customers use `shop` (blue, 2.0.0). Testers use `shop-preview` (green, 3.0.0). Green passes its tests: switch.

```bash
source ~/codekerdos/labs/0605/env.sh
kubectl patch service shop -n "$NS" -p '{"spec":{"selector":{"app":"shop","color":"green"}}}'
traffic shop 5
kubectl patch service shop -n "$NS" -p '{"spec":{"selector":{"app":"shop","color":"blue"}}}'
traffic shop 5
kubectl patch service shop -n "$NS" -p '{"spec":{"selector":{"app":"shop","color":"green"}}}'
sed -i '/^  name: shop$/,/color: blue$/s/color: blue$/color: green/' k8s/0605/blue-green.yaml
kubectl diff -f k8s/0605/blue-green.yaml -n "$NS" >/dev/null && echo "✔ the file says green too"
```

✅ **Checkpoint:** `shop` answers `2.0.0` and `shop-preview` `3.0.0`; after the first patch `shop` answers only `3.0.0`, after the second
only `2.0.0` again (your rollback: one command, instant), and it ends on green, with the file matching.

> 💡 The switch is instant because nothing starts or stops: the Service just selects other, already-ready pods. The price is
> **double** the pods during the release. After a quiet day, scale blue down (`kubectl scale deployment shop-blue --replicas=0`).

---

### ⭐ Step 6 — Canary: a Few Customers First

```bash
source ~/codekerdos/labs/0605/env.sh
cat > k8s/0605/canary.yaml <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout-stable
spec:
  replicas: 3
  selector:
    matchLabels:
      app: checkout
      track: stable
  template:
    metadata:
      labels:
        app: checkout
        track: stable
    spec:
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
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: checkout
      track: canary
  template:
    metadata:
      labels:
        app: checkout
        track: canary
    spec:
      containers:
        - name: api
          image: $IMG:3.0.0
          envFrom:
            - configMapRef:
                name: payment
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
---
apiVersion: v1
kind: Service
metadata:
  name: checkout
spec:
  selector:
    app: checkout
  ports:
    - port: 8080
      targetPort: http
EOF
kubectl apply -f k8s/0605/canary.yaml -n "$NS"
kubectl rollout status deployment/checkout-canary -n "$NS"
kubectl rollout status deployment/checkout-stable -n "$NS"
traffic checkout 30
```

The Service selects **only** `app: checkout`, so it spreads requests over all 4 pods: about **1 in 4** goes to the canary. Watch the
canary's logs and error rate; when it's healthy, **promote** it (stable becomes 3.0.0) and remove the canary:

```bash
source ~/codekerdos/labs/0605/env.sh
kubectl logs -n "$NS" deployment/checkout-canary --tail=3
python3 - <<'PY'
import pathlib
p = pathlib.Path("k8s/0605/canary.yaml"); t = p.read_text()
stable, rest = t.split("---\n", 1)
stable = stable.replace("image: ", "envFrom:\n            - configMapRef:\n                name: payment\n          image: ", 1).replace(":2.0.0", ":3.0.0")
p.write_text(stable + "---\n" + rest.replace("  replicas: 1\n", "  replicas: 0\n", 1))
PY
kubectl apply -f k8s/0605/canary.yaml -n "$NS"
kubectl rollout status deployment/checkout-stable -n "$NS"
traffic checkout 10
git add k8s/0605 && git commit -m "OB-6055: blue/green shop, canary promoted to 3.0.0" && git push
```

✅ **Checkpoint:** before the promotion, `traffic` shows roughly **3 : 1** between `2.0.0` and `3.0.0` (it's random per request, so 45 :
15 or 48 : 12 is normal); after it, only `3.0.0`, and `checkout-canary` has 0 replicas.

> 💡 Replica ratios are coarse (1 in 4 needs 4 pods; 1 in 100 needs 100). Lab 0606 sets **exact weights** with Gateway API, and
> tools like Argo Rollouts or Flagger automate the whole canary: shift 5 % → 25 % → 100 %, checking error rates at each step, and
> roll back on their own.

---

### 🚀 Step 7 — Pause a Rollout Halfway  ·  *stretch*

```bash
source ~/codekerdos/labs/0605/env.sh
kubectl set env deployment/api -n "$NS" DISCOUNT_PERCENT=5
kubectl rollout pause deployment/api -n "$NS"
kubectl get rs -n "$NS" -l app=api
kubectl get deployment api -n "$NS" -o jsonpath='{.spec.paused}{"\n"}'
traffic api 10
kubectl rollout resume deployment/api -n "$NS"
kubectl annotate deployment api -n "$NS" kubernetes.io/change-cause="OB-6056: discount 5, rolled out with a pause" --overwrite
kubectl rollout status deployment/api -n "$NS"
```

✅ **Checkpoint:** while paused, both an old and a new ReplicaSet have pods and `spec.paused` is `true`; after `resume` the rollout
finishes. A paused rollout is a manual canary: check the new pods, then resume (or undo). (`kubectl set env` changed only the
cluster: add `DISCOUNT_PERCENT` to the file if you want to keep it.)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The Rollout Never Finishes"  ·  ~15 min

> 🎫 **Incident OB-6057 · from Ravi:** "I gave the reports API more memory, because it was getting OOMKilled. The deploy has been
> 'waiting for rollout to finish' for ten minutes. The old pods still work, but the new one never starts."

Create the problem (Ravi's Deployment and his change):

```bash
source ~/codekerdos/labs/0605/env.sh
cat > k8s/0605/reports.yaml <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: reports
spec:
  replicas: 2
  strategy:
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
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
          resources:
            requests:
              memory: 64Mi
            limits:
              memory: 128Mi
EOF
kubectl apply -f k8s/0605/reports.yaml -n "$NS" && kubectl rollout status deployment/reports -n "$NS"
sed -i 's/memory: 64Mi/memory: 256Gi/; s/memory: 128Mi/memory: 256Gi/' k8s/0605/reports.yaml
kubectl apply -f k8s/0605/reports.yaml -n "$NS"
kubectl rollout status deployment/reports -n "$NS" --timeout=45s || echo "⚠ still waiting"
kubectl get pods -n "$NS" -l app=reports
```

Investigate:

```bash
source ~/codekerdos/labs/0605/env.sh
kubectl describe pod -n "$NS" -l app=reports | grep -A4 '^Events:' | tail -4
kubectl get pods -n "$NS" -l app=reports -o custom-columns='POD:.metadata.name,PHASE:.status.phase,MEM-REQ:.spec.containers[0].resources.requests.memory'
kubectl get nodes -o custom-columns='NODE:.metadata.name,MEM-ALLOCATABLE:.status.allocatable.memory'
```

1. What state is the new pod in, and what does the scheduler say?
2. Why is the rollout stuck instead of failing outright, and why are customers fine?
3. Fix it (Ravi wanted twice the memory) and prove the rollout finishes.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `Pending`. Event `FailedScheduling`: `0/3 nodes are available: 1 node(s) had untolerated taint {node-role.kubernetes.io/control-plane: },
   2 Insufficient memory`. It asks for **256Gi** (gibibytes); a `t3.small` has about 1.4 GiB allocatable. No node will ever fit it.
2. A rolling update with `maxUnavailable: 0` only removes an old pod once a new one is **ready**. The new pod never gets scheduled, so
   the old pods keep running and serving: safe, but stuck (until `progressDeadlineSeconds`, default 600 s, marks it failed).
3. `Gi` was meant to be `Mi`: twice the memory is a 128Mi request and a 256Mi limit:

```bash
source ~/codekerdos/labs/0605/env.sh
sed -i '0,/memory: 256Gi/s//memory: 128Mi/; s/memory: 256Gi/memory: 256Mi/' k8s/0605/reports.yaml
grep -A4 'resources:' k8s/0605/reports.yaml
kubectl apply -f k8s/0605/reports.yaml -n "$NS"
kubectl rollout status deployment/reports -n "$NS"
kubectl get pods -n "$NS" -l app=reports
git add k8s/0605/reports.yaml && git commit -m "OB-6057: reports memory 128Mi/256Mi (not Gi)" && git push
```

   The new pods schedule, `rollout status` says `successfully rolled out`, and the Pending pod is gone (its ReplicaSet was replaced).

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0605/incident.md <<'EOF'
Symptom: <what the rollout and the new pod showed>
Cause:   <why the pod could not be scheduled, and why the rollout waited>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0605/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0605/incident.md <<'EOF'
Symptom: kubectl rollout status for reports kept waiting; the new pod stayed Pending with FailedScheduling "Insufficient memory" while the 2 old pods kept serving
Cause:   the memory request/limit were typed as 256Gi instead of Mi; no node has that much allocatable memory, and with maxUnavailable 0 the old pods are only removed after a new pod is ready, so the rollout waited forever
Fix:     set requests.memory 128Mi and limits.memory 256Mi in reports.yaml and applied; the rollout finished ("successfully rolled out") with 2 Running pods; committed and pushed
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0605/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- The pipeline watches the rollout (`kubectl rollout status --timeout`, or Argo CD's health) and **rolls back automatically** when it
  fails or error rates rise.
- **Progressive delivery** tools (Argo Rollouts, Flagger) run canaries and blue/green with real traffic weights and automatic
  analysis of metrics (error rate, latency) at each step.
- **Feature flags** separate *deploying* code from *releasing* a feature: risky changes ship switched off.
- Database changes are made **backwards-compatible** (expand → migrate → contract), so the old and new versions can run side by side
  during a rolling or canary release.
- `PodDisruptionBudgets` (lab 0611) protect capacity during node maintenance, as `maxUnavailable` does during releases.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0605
cat > ~/codekerdos/labs/0605/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0605 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0605/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0605; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
NS=ob-0605; OWNER=$(echo "${GHUSER:-}" | tr '[:upper:]' '[:lower:]'); IMG="ghcr.io/$OWNER/ob-shop-api"
raw() { gh api -H 'Accept: application/vnd.github.raw' "repos/$GHUSER/ob-shop-k8s/contents/$1" 2>/dev/null; }
D() { k get deployment "$1" -n $NS -o json | pj "$2"; }
img() { D "$1" 'd["spec"]["template"]["spec"]["containers"][0]["image"].split(":")[-1]'; }
ready() { D "$1" 'd["status"].get("readyReplicas",0)'; }
proxy() { k get --raw "/api/v1/namespaces/$NS/services/$1:8080/proxy/api/info"; }
c_strategy(){ [ "$(D api '"%s %s %s %s" % (d["spec"]["strategy"]["rollingUpdate"]["maxSurge"], d["spec"]["strategy"]["rollingUpdate"]["maxUnavailable"], d["spec"]["minReadySeconds"], d["spec"]["progressDeadlineSeconds"])')" = "1 0 5 120" ]; }
c_api()     { [ "$(img api)" = 3.0.0 ] && [ "$(ready api)" -ge 4 ] && D api 'd["spec"]["template"]["spec"]["containers"][0]["envFrom"][0]["configMapRef"]["name"]' | grep -qx payment; }
c_history() { H=$(k rollout history deployment/api -n $NS); printf '%s' "$H" | grep -q 'OB-6052' && printf '%s' "$H" | grep -q 'OB-6054' \
              && [ "$(printf '%s\n' "$H" | grep -cE '^[0-9]+ ')" -ge 4 ]; }
c_recreate(){ [ "$(D api-recreate 'd["spec"]["strategy"]["type"]')" = Recreate ] && [ "$(img api-recreate)" = 2.0.0 ]; }
c_bg()      { [ "$(k get svc shop -n $NS -o jsonpath='{.spec.selector.color}')" = green ] && [ "$(ready shop-blue)" -ge 2 ] && [ "$(ready shop-green)" -ge 2 ] \
              && proxy shop | grep -q '"version": "3.0.0"' && raw k8s/0605/blue-green.yaml | grep -A6 '^  name: shop$' | grep -q 'color: green'; }
c_canary()  { [ "$(img checkout-stable)" = 3.0.0 ] && [ "$(ready checkout-stable)" -ge 3 ] && [ "$(D checkout-canary 'd["spec"]["replicas"]')" = 0 ] \
              && [ "$(k get svc checkout -n $NS -o jsonpath='{.spec.selector}')" = '{"app":"checkout"}' ]; }
c_git()     { raw k8s/0605/api.yaml | grep -q 'ob-shop-api:3.0.0' && raw k8s/0605/payment-config.yaml | grep -q PAYMENT_URL && raw k8s/0605/canary.yaml | grep -q 'replicas: 0'; }
c_reports() { [ "$(D reports 'd["spec"]["template"]["spec"]["containers"][0]["resources"]["limits"]["memory"]')" = 256Mi ] && [ "$(ready reports)" -ge 2 ] \
              && [ -z "$(k get pods -n $NS -l app=reports --field-selector=status.phase=Pending -o name)" ]; }
c_incident(){ incident "$DIR/incident.md"; }
c_pause()   { k rollout history deployment/api -n $NS | grep -q 'OB-6056' && [ "$(D api 'd["spec"].get("paused", False)')" = False ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "api: maxSurge 1, maxUnavailable 0, 5 s, 120 s"   "Step 0 (don't change the strategy)" c_strategy
check 15 core    "api: 3.0.0 with PAYMENT_URL, 4 ready"            "Steps 2–3" c_api
check 10 core    "Rollout history: 2.0.0, undo, 3.0.0 + config"    "Steps 1–3: annotate each change-cause" c_history
check 10 core    "api-recreate: Recreate strategy, 2.0.0"          "Step 4" c_recreate
check 15 core    "Blue/green: shop → green (3.0.0), file agrees"   "Step 5" c_bg
check 10 core    "Canary promoted: stable 3.0.0, canary 0"         "Step 6" c_canary
check 5  core    "Manifests in Git"                                "Steps 3, 6: git push" c_git
check 10 core    "reports fixed: 128Mi/256Mi, 2 ready, none Pending" "Fix-it" c_reports
check 15 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "Paused-and-resumed rollout recorded"             "Step 7" c_pause
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0605/verify.sh.tmp ~/codekerdos/labs/0605/verify.sh && chmod +x ~/codekerdos/labs/0605/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0605/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0605/verify.sh
```

| Check | Points |
|---|---|
| Rolling update: settings, the release, rollback and fix forward | 35 |
| Recreate, blue/green and canary | 35 |
| Manifests in Git | 5 |
| Fix-it: `reports` | 10 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0605/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0605`
3. The output of `traffic api 40` during the Step 3 release (a mix of versions, no `FAIL`)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `traffic`: `error: pod traffic-… already exists` | Two runs in the same second | Run it again |
| `traffic` prints only `FAIL` | The Service name is wrong, or it has no ready pods | `kubectl get svc,endpointslices -n ob-0605` |
| `FAIL`s during the Step 1 rolling update | The readiness probe is missing, or `maxUnavailable` isn't `0` | Compare `k8s/0605/api.yaml` with Step 0 |
| `rollout undo` says `already rolled back` / goes to the wrong version | It goes back **one** revision | `kubectl rollout history …`; `kubectl rollout undo … --to-revision=<n>` |
| Step 4's `sed` file has `app: api-recreate` in only some places | An edited `api.yaml` with different spacing | Check with `grep`; fix the file with `vim` so name, selector and labels all say `api-recreate` |
| Blue/green `kubectl diff` still shows a change | The `sed` didn't change the `shop` Service's selector | Edit `k8s/0605/blue-green.yaml`: the `shop` Service's `color:` must be `green` |
| A pod `Pending` with `Insufficient cpu`/`memory` | The two small nodes are full (this lab runs 20+ pods) | `kubectl scale deployment shop-blue --replicas=0 -n ob-0605` frees room |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**, then:

```bash
kubectl delete namespace ob-0605
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A **rolling update** with readiness probes, `maxSurge: 1` and `maxUnavailable: 0` drops no requests; a bad release gets **stuck**,
  not broken, and `progressDeadlineSeconds` reports it.
- `kubectl rollout undo` fixes the cluster in seconds; then fix the file and **fix forward**.
- **Recreate** = downtime, for apps that can't run two versions at once.
- **Blue/green** = two full versions; switching the Service's selector is an instant release and an instant rollback.
- **Canary** = a small share first; replica ratios are coarse, Gateway API weights (lab 0606) and rollout tools are precise.
- A request in `Gi` instead of `Mi` makes pods unschedulable: read `FailedScheduling` events.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Argo Rollouts and Flagger (automated canary analysis)
- Feature flags
- Shadow (mirrored) traffic and A/B testing by header or cookie
- Database migrations during zero-downtime releases

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Deployments: updating, rolling back, strategies](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) · [Performing a rolling update](https://kubernetes.io/docs/tutorials/kubernetes-basics/update/update-intro/)
- [kubectl rollout](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/) · [Canary deployments with labels](https://kubernetes.io/docs/concepts/workloads/management/#canary-deployments)
- [Assigning pods to nodes / scheduling failures](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0606 — Ingress with Traefik, and Gateway API](../session-34-ingress-gateway/0606-ingress-gateway-api.md)
