# 0615 — Progressive Delivery: Argo Rollouts Canary With Prometheus Analysis

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 6 · Containers & Orchestration | 40 · Argo CD operations and progressive delivery | ⭐ Core 45 min (about 10 of them watching releases) · 🧪 Fix-it 10 min · 🚀 Stretch 10 min | 🟢 No extra cost: everything runs on your workers; the cleanup removes all of Argo CD | Argo Rollouts 1.11 (Helm chart 2.44.3), `kubectl argo rollouts`, Rollout, AnalysisTemplate, AnalysisRun, Prometheus 3.17, Argo CD resource actions |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In lab 0605 you ran a canary by hand: two Deployments, replica counts as the traffic split, and **you** looking at the logs before
promoting. **Argo Rollouts** automates exactly that: a `Rollout` is a Deployment with a release plan, and an **analysis** asks
Prometheus, at each step, whether the new version is healthy. Bad numbers abort the release and send everyone back to the stable
version, at 3 a.m. too, with nobody watching.

| Object | What it is | Today |
|---|---|---|
| **Rollout** | Replaces a Deployment: same pod template, plus a **strategy** with steps | `api`, 5 replicas: 20 % → wait → **analysis** → 50 % → wait → 100 % |
| **canaryService / stableService** | Two Services the controller points at the new and the old pods | `api-canary`, `api-stable` (and `api` for everyone) |
| **AnalysisTemplate** | A reusable check: a query, how often, what counts as success | Canary success rate ≥ 95 %, measured every 30 s, 4 times |
| **AnalysisRun** | One execution of a template during a release | `Successful` → continue; `Failed` / `Error` → **abort** |
| **Prometheus** | Where the numbers come from | A small Prometheus scraping the **canary probe**, which calls both versions 5 times a second |

```text
 git push (new image or config) ─► Argo CD syncs the Rollout ─► Argo Rollouts:
   step 1  setWeight 20  ── 1 of 5 pods runs the new version; api-canary → it, api-stable → the 4 others
   step 2  pause 30s
   step 3  analysis      ── Prometheus: sum(rate(ok, canary)) / sum(rate(all, canary)) ≥ 0.95 ?  ×4, every 30 s
             ├─ pass ──► step 4 setWeight 50 ─► step 5 pause 30s ─► 100 % : the new version is stable
             └─ fail (more than 1 bad measurement) ──► ABORT: canary scaled down, stable keeps 100 %, Rollout Degraded
```

> 💡 **Analogy:** a **food taster**. The new dish goes to one table first (the canary). A waiter (the probe) asks that table every few
> seconds whether it tastes right, the kitchen manager (the analysis) reads the answers, and only when the answers are good does the
> dish go to more tables. One bad report too many, and the dish goes back to the kitchen before the rest of the room ever sees it.

![Argo Rollouts canary with analysis: Argo CD syncs the Rollout api from Git; the Rollout keeps a stable ReplicaSet and a canary ReplicaSet and points the Services api-stable and api-canary at them; a canary probe pod calls both Services five times a second and exposes probe_requests_total by target and result; Prometheus scrapes it; at the analysis step an AnalysisRun queries Prometheus for the canary success rate every 30 seconds; if it stays at or above 95 percent the Rollout continues to 50 and 100 percent, otherwise it aborts and the stable version keeps all traffic](images/0615-rollouts-canary.svg)

### Your scenario

> 🎫 **Ticket OB-6151 · from Meera:** "Lab 0605's canary worked because someone stared at the logs. I want the same canary to judge
> itself: a few customers first, a real success-rate check, and an automatic way back if it's bad. Through Argo CD, of course."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Install Argo Rollouts and its kubectl plugin, and convert a Deployment into a Rollout with a canary strategy
- Write an AnalysisTemplate that queries Prometheus, and explain `interval`, `count`, `successCondition`, `failureLimit` and
  `consecutiveErrorLimit`
- Deploy the Rollout, its analysis and its metrics through Argo CD (one more file in the app of apps)
- Release a good version that promotes itself, and a bad one that aborts itself while customers stay on the stable version
- Diagnose an analysis that aborts every release because its query returns nothing
- Remove Argo CD, Argo Rollouts and Image Updater completely

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0613](../session-39-gitops-argocd/0613-app-of-apps-applicationsets.md) | The root Application deploys `gitops/apps/` |
| [0614](0614-argocd-rbac-image-updater.md) | Image `3.1.0` exists in GHCR (Step 3d) |
| [0605](../session-33-deployment-strategies/0605-deployment-strategies.md) | You remember the hand-made canary: this lab automates it |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0615
cat > ~/codekerdos/labs/0615/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0615 — Start here. Checks Argo CD, the root Application and image 3.1.0, creates namespace ob-0615, writes env.sh with
# helpers to query Prometheus. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0615"; mkdir -p "$W" && cd "$W"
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
export ARGOCD_OPTS="--port-forward --port-forward-namespace argocd --plaintext"
argocd account get-user-info 2>/dev/null | grep -c 'Logged In: true' >/dev/null || { echo "  ✖ not logged in to Argo CD → argocd login --username admin --password \"\$(cat ~/codekerdos/labs/secrets/argocd-admin.txt)\""; exit 1; }
kubectl get application root -n argocd >/dev/null 2>&1 || { echo "  ✖ Application root not found → lab 0613, Step 1"; exit 1; }
ok "Argo CD and the root Application"
T=$(curl -s "https://ghcr.io/token?scope=repository:$OWNER/ob-shop-api:pull" | python3 -c 'import json,sys; print(json.load(sys.stdin)["token"])')
curl -s -H "Authorization: Bearer $T" "https://ghcr.io/v2/$OWNER/ob-shop-api/tags/list" | grep -c '"3.1.0"' >/dev/null || { echo "  ✖ image 3.1.0 not in GHCR → lab 0614, Step 3d (git tag v3.1.0 && git push origin v3.1.0)"; exit 1; }
ok "images 3.0.0 and 3.1.0 in GHCR"
kubectl create namespace ob-0615 --dry-run=client -o yaml | kubectl apply -f - >/dev/null
kubectl label namespace ob-0615 lab=0615 --overwrite >/dev/null
ok "namespace ob-0615"
cat > env.sh <<EOF
export NS=ob-0615 GHUSER=$GHUSER OWNER=$OWNER IMG=$IMG
export ARGOCD_OPTS="--port-forward --port-forward-namespace argocd --plaintext"
cd $R
EOF
cat >> env.sh <<'EOF'
export Q_CANARY='sum(rate(probe_requests_total{target="canary", result="ok"}[30s])) / sum(rate(probe_requests_total{target="canary"}[30s]))'
export Q_STABLE='sum(rate(probe_requests_total{target="stable", result="ok"}[30s])) / sum(rate(probe_requests_total{target="stable"}[30s]))'
# promq '<PromQL>': ask the lab's Prometheus through the Kubernetes API (no port-forward), print the first value
promq() { kubectl get --raw "/api/v1/namespaces/ob-0615/services/prometheus:9090/proxy/api/v1/query?query=$(python3 -c 'import sys,urllib.parse; print(urllib.parse.quote(sys.argv[1]))' "$1")" \
  | python3 -c 'import json,sys; r=json.load(sys.stdin)["data"]["result"]; print(r[0]["value"][1] if r else "empty result: []")'; }
EOF
ok "env.sh (promq helper, Q_CANARY, Q_STABLE)"
echo "READY — run: source ~/codekerdos/labs/0615/env.sh"
START_SH
mv ~/codekerdos/labs/0615/start-lab.sh.tmp ~/codekerdos/labs/0615/start-lab.sh && chmod +x ~/codekerdos/labs/0615/start-lab.sh && ~/codekerdos/labs/0615/start-lab.sh
```

</details>

✅ **Checkpoint:** `Argo CD and the root Application`, `images 3.0.0 and 3.1.0 in GHCR`, `namespace ob-0615`, then `READY`.

---

### ⭐ Step 1 — Install Argo Rollouts and Its Plugin

```bash
source ~/codekerdos/labs/0615/env.sh
cat > platform/argo-rollouts-values.yaml <<'EOF'
# Argo Rollouts (chart argo-rollouts 2.44.3 = v1.11.0): one controller, no dashboard (we use the kubectl plugin)
controller:
  replicas: 1
  resources:
    requests: { cpu: 25m, memory: 64Mi }
    limits: { memory: 256Mi }
dashboard:
  enabled: false
EOF
helm upgrade --install argo-rollouts argo/argo-rollouts --version 2.44.3 --namespace argo-rollouts --create-namespace \
  -f platform/argo-rollouts-values.yaml --wait --timeout 5m
kubectl get pods -n argo-rollouts
kubectl get crd | grep -E 'rollouts|analysis'
git add platform/argo-rollouts-values.yaml && git commit -m "OB-6151: Argo Rollouts values (chart 2.44.3)" && git push
cd /tmp
OS=$(uname -s | tr '[:upper:]' '[:lower:]'); ARCH=$(uname -m); [ "$ARCH" = x86_64 ] && ARCH=amd64; [ "$ARCH" = aarch64 ] && ARCH=arm64
curl -fsSLO "https://github.com/argoproj/argo-rollouts/releases/download/v1.11.0/kubectl-argo-rollouts-$OS-$ARCH"
curl -fsSLO "https://github.com/argoproj/argo-rollouts/releases/download/v1.11.0/argo-rollouts-checksums.txt"
grep " kubectl-argo-rollouts-$OS-$ARCH\$" argo-rollouts-checksums.txt | sha256sum --check
sudo install -m 0755 "kubectl-argo-rollouts-$OS-$ARCH" /usr/local/bin/kubectl-argo-rollouts
rm "kubectl-argo-rollouts-$OS-$ARCH" argo-rollouts-checksums.txt
kubectl argo rollouts version --short
```

🍎 **Mac:** replace `sha256sum --check` with `shasum -a 256 --check`.

✅ **Checkpoint:** one `argo-rollouts-…` pod `Running`; CRDs `rollouts`, `analysistemplates`, `analysisruns`,
`clusteranalysistemplates`, `experiments` (`.argoproj.io`); `kubectl-argo-rollouts-linux-amd64: OK`; `kubectl-argo-rollouts:
v1.11.0+4087e5c`. (`kubectl` finds any program named `kubectl-<name>` on your PATH: that's how plugins work.)

---

### ⭐ Step 2 — The API as a Rollout, With Its Own Metrics, Deployed by Argo CD

Five files in `k8s/0615`, and one more Application in the app of apps:

```bash
source ~/codekerdos/labs/0615/env.sh
mkdir -p k8s/0615
cat > k8s/0615/services.yaml <<'EOF'
# api: what customers use (every api pod). api-stable / api-canary: Argo Rollouts points each one at one version,
# so the probe can measure the canary on its own.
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
apiVersion: v1
kind: Service
metadata:
  name: api-stable
spec:
  selector:
    app: api
  ports:
    - name: http
      port: 8080
      targetPort: http
---
apiVersion: v1
kind: Service
metadata:
  name: api-canary
spec:
  selector:
    app: api
  ports:
    - name: http
      port: 8080
      targetPort: http
EOF
cat > k8s/0615/rollout.yaml <<EOF
# The api as a Rollout: a Deployment-like object with a canary strategy.
# 20 % → wait 30 s → analysis (success rate from Prometheus) → 50 % → wait 30 s → 100 %. A failed analysis aborts it.
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: api
spec:
  replicas: 5
  revisionHistoryLimit: 3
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
          image: ghcr.io/$OWNER/ob-shop-api:3.0.0
          env:
            - name: PAYMENT_URL
              value: http://payment.orbitbazaar.test
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            periodSeconds: 2
          resources:
            requests: { cpu: 25m, memory: 48Mi }
            limits: { memory: 128Mi }
  strategy:
    canary:
      canaryService: api-canary
      stableService: api-stable
      steps:
        - setWeight: 20
        - pause: { duration: 30s }
        - analysis:
            templates:
              - templateName: success-rate
        - setWeight: 50
        - pause: { duration: 30s }
EOF
cat > k8s/0615/analysis.yaml <<'EOF'
# Is the canary healthy? Its share of successful requests over the last 30 s, every 30 s, 4 times.
# Pass: 95 % or more. More than 1 failed measurement: the analysis fails and the Rollout aborts.
# More than 2 errors in a row (the query can't be evaluated): the analysis errors, and the Rollout aborts too.
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
spec:
  metrics:
    - name: success-rate
      interval: 30s
      count: 4
      failureLimit: 1
      consecutiveErrorLimit: 2
      successCondition: result[0] >= 0.95
      provider:
        prometheus:
          address: http://prometheus.ob-0615.svc:9090
          query: |
            sum(rate(probe_requests_total{target="canary", result="ok"}[30s]))
            /
            sum(rate(probe_requests_total{target="canary"}[30s]))
EOF
cat > k8s/0615/prometheus.yaml <<'EOF'
# A minimal Prometheus for the lab: scrapes only the canary probe, keeps 6 hours of data in an emptyDir.
# (Phase 8 installs the full kube-prometheus-stack.)
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus
data:
  prometheus.yml: |
    global:
      scrape_interval: 5s
    scrape_configs:
      - job_name: canary-probe
        static_configs:
          - targets: ["canary-probe:9100"]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus
spec:
  replicas: 1
  selector:
    matchLabels:
      app: prometheus
  template:
    metadata:
      labels:
        app: prometheus
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534
        fsGroup: 65534
      containers:
        - name: prometheus
          image: quay.io/prometheus/prometheus:v3.17.0
          args:
            - --config.file=/etc/prometheus/prometheus.yml
            - --storage.tsdb.path=/prometheus
            - --storage.tsdb.retention.time=6h
          ports:
            - name: web
              containerPort: 9090
          readinessProbe:
            httpGet:
              path: /-/ready
              port: web
          volumeMounts:
            - name: config
              mountPath: /etc/prometheus
            - name: data
              mountPath: /prometheus
          resources:
            requests: { cpu: 50m, memory: 128Mi }
            limits: { memory: 384Mi }
      volumes:
        - name: config
          configMap:
            name: prometheus
        - name: data
          emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: prometheus
spec:
  selector:
    app: prometheus
  ports:
    - name: web
      port: 9090
      targetPort: web
EOF
cat > k8s/0615/canary-probe.yaml <<'EOF'
# The canary probe: a small Python program (stdlib only) that measures the canary and the stable api separately
# and publishes the counts for Prometheus.
apiVersion: v1
kind: ConfigMap
metadata:
  name: canary-probe
data:
  canary-probe.py: |
    """canary-probe: sends a request every 0.2 s to the canary and to the stable api, counts the answers,
    and shows the counts to Prometheus at :9100/metrics as probe_requests_total{target, result}."""
    import os, threading, time, urllib.error, urllib.request
    from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

    TARGETS = {"canary": os.environ.get("CANARY_URL", "http://api-canary:8080/api/products"),
               "stable": os.environ.get("STABLE_URL", "http://api-stable:8080/api/products")}
    COUNTS = {(t, r): 0 for t in TARGETS for r in ("ok", "error")}
    LOCK = threading.Lock()


    def probe(target, url):
        while True:
            try:
                with urllib.request.urlopen(url, timeout=1) as resp:
                    result = "ok" if resp.status == 200 else "error"
            except (urllib.error.URLError, OSError):
                result = "error"   # HTTP 4xx/5xx (HTTPError is a URLError), refused, timed out
            with LOCK:
                COUNTS[(target, result)] += 1
            time.sleep(0.2)


    class Metrics(BaseHTTPRequestHandler):
        def do_GET(self):
            if self.path != "/metrics":
                self.send_response(404); self.end_headers(); return
            with LOCK:
                lines = [f'probe_requests_total{{target="{t}",result="{r}"}} {n}' for (t, r), n in sorted(COUNTS.items())]
            body = ("# HELP probe_requests_total Requests sent by the probe, by target and result.\n"
                    "# TYPE probe_requests_total counter\n" + "\n".join(lines) + "\n").encode()
            self.send_response(200)
            self.send_header("Content-Type", "text/plain; version=0.0.4")
            self.send_header("Content-Length", str(len(body)))
            self.end_headers()
            self.wfile.write(body)

        def log_message(self, *args):
            pass


    if __name__ == "__main__":
        for name, address in TARGETS.items():
            threading.Thread(target=probe, args=(name, address), daemon=True).start()
        ThreadingHTTPServer(("0.0.0.0", int(os.environ.get("PORT", "9100"))), Metrics).serve_forever()
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: canary-probe
spec:
  replicas: 1
  selector:
    matchLabels:
      app: canary-probe
  template:
    metadata:
      labels:
        app: canary-probe
    spec:
      containers:
        - name: probe
          image: python:3.14-slim
          command: ["python3", "-u", "/app/canary-probe.py"]
          ports:
            - name: metrics
              containerPort: 9100
          volumeMounts:
            - name: app
              mountPath: /app
          securityContext:
            runAsNonRoot: true
            runAsUser: 10001
            allowPrivilegeEscalation: false
          resources:
            requests: { cpu: 25m, memory: 32Mi }
            limits: { memory: 64Mi }
      volumes:
        - name: app
          configMap:
            name: canary-probe
---
apiVersion: v1
kind: Service
metadata:
  name: canary-probe
spec:
  selector:
    app: canary-probe
  ports:
    - name: metrics
      port: 9100
      targetPort: metrics
EOF
cat > gitops/apps/rollouts-0615.yaml <<EOF
# Lab 0615: the api as a Rollout, with its probe and Prometheus, deployed from k8s/0615
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: rollouts-0615
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/$GHUSER/ob-shop-k8s.git
    targetRevision: main
    path: k8s/0615
  destination:
    server: https://kubernetes.default.svc
    namespace: ob-0615
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
EOF
git add k8s/0615 gitops/apps && git commit -m "OB-6152: api as a Rollout with canary analysis" && git push
argocd app get root --refresh >/dev/null && sleep 20
argocd app wait rollouts-0615 --health --timeout 300 >/dev/null
argocd app get rollouts-0615 | tail -12
kubectl argo rollouts get rollout api -n "$NS"
sleep 30; promq "$Q_STABLE"; promq "$Q_CANARY"
```

| In the Rollout | Meaning |
|---|---|
| `spec.template` | Exactly what a Deployment has: the pods don't know they're in a Rollout |
| `setWeight: 20` | Without a traffic router, the weight is the **share of pods**: 1 of 5 runs the new version |
| `pause: { duration: 30s }` | Let the canary serve a while before judging it; `pause: {}` waits for a person (stretch) |
| `analysis: templates: success-rate` | Run the AnalysisTemplate now; continue only if it succeeds |
| `canaryService` / `stableService` | The controller adds `rollouts-pod-template-hash` to these Services' selectors, so each reaches one version |

| In the AnalysisTemplate | Meaning |
|---|---|
| `interval: 30s` · `count: 4` | Measure every 30 s, 4 times (about 1.5 minutes) |
| `successCondition: result[0] >= 0.95` | `result` is the list the query returns; the first value must be at least 0.95 |
| `failureLimit: 1` | More than one measurement below 0.95 → `Failed` → the Rollout aborts |
| `consecutiveErrorLimit: 2` | More than two measurements that **couldn't be evaluated** in a row → `Error` → abort too |

✅ **Checkpoint:** `rollouts-0615` `Synced Healthy` with a Rollout, an AnalysisTemplate, 3 Services, 2 Deployments and 2 ConfigMaps;
the plugin shows `Status: ✔ Healthy`, `Strategy: Canary`, `Step: 5/5`, `SetWeight: 100`, image `…:3.0.0 (stable)` and 5 pods; both queries
print `1` (every probe request succeeds; before any release, `api-canary` also points at the stable pods).

---

### ⭐ Step 3 — A Good Release Promotes Itself

```bash
source ~/codekerdos/labs/0615/env.sh
sed -i 's/ob-shop-api:3.0.0/ob-shop-api:3.1.0/' k8s/0615/rollout.yaml
git commit -am "OB-6152: api 3.1.0" && git push
argocd app get rollouts-0615 --refresh >/dev/null
kubectl argo rollouts get rollout api -n "$NS" --watch
```

Watch it for about 3–4 minutes, then press **Ctrl+C** once it says `✔ Healthy` again. Then look at what the analysis measured:

```bash
source ~/codekerdos/labs/0615/env.sh
kubectl get analysisruns -n "$NS"
kubectl get analysisruns -n "$NS" --sort-by=.metadata.creationTimestamp \
  -o jsonpath='{.items[-1].status.metricResults[0].measurements[*].value}'; echo
argocd app get rollouts-0615 | grep -E 'Sync Status|Health Status'
```

✅ **Checkpoint:** in the watch: `॥ Paused` (`CanaryPauseStep`) at `Step: 1/5`, `SetWeight: 20`, images `…:3.0.0 (stable)` and `…:3.1.0
(canary)` with 1 canary pod; then `◌ Progressing` at step 3 with an `AnalysisRun` `✔`; then 50 %, then `✔ Healthy` with `…:3.1.0 (stable)`.
One AnalysisRun `Successful` with four values close to `1`. Argo CD showed the Application `Suspended` while the Rollout paused, and
`Healthy` at the end.

---

### ⭐ Step 4 — A Bad Release Aborts Itself

> 🎫 **OB-6153 · from Ravi:** "New inventory cache, behind the `FAULT_PERCENT` switch for now. Ship it." (In this lab the switch makes
> 30 % of product requests fail: the bug nobody saw in testing.)

```bash
source ~/codekerdos/labs/0615/env.sh
sed -i '/value: http:\/\/payment.orbitbazaar.test/a\            - name: FAULT_PERCENT\n              value: "30"' k8s/0615/rollout.yaml
grep -n -A5 'env:' k8s/0615/rollout.yaml
git commit -am "OB-6153: enable the new inventory cache" && git push
argocd app get rollouts-0615 --refresh >/dev/null
kubectl argo rollouts get rollout api -n "$NS" --watch
```

About a minute after the analysis starts, press **Ctrl+C**. What did customers on the stable version see meanwhile, and what does
Argo CD say?

```bash
source ~/codekerdos/labs/0615/env.sh
promq "$Q_STABLE" | tee ~/codekerdos/labs/0615/stable-during-abort.txt
kubectl get analysisruns -n "$NS"
kubectl get analysisruns -n "$NS" --sort-by=.metadata.creationTimestamp \
  -o jsonpath='{.items[-1].status.metricResults[0].measurements[*].value}'; echo
kubectl argo rollouts get rollout api -n "$NS" | head -12
argocd app get rollouts-0615 | grep -E 'Sync Status|Health Status'
```

The cluster is safe, but Git still says "FAULT_PERCENT 30": **fix forward in Git**:

```bash
source ~/codekerdos/labs/0615/env.sh
git revert --no-edit HEAD && git push
argocd app get rollouts-0615 --refresh >/dev/null && sleep 20
kubectl argo rollouts get rollout api -n "$NS" | head -8
argocd app get rollouts-0615 | grep -E 'Health Status'
```

✅ **Checkpoint:** the analysis measures values around `0.7` and the Rollout ends `✖ Degraded` with a message like `RolloutAborted: Rollout
aborted update to revision 3: Metric "success-rate" assessed Failed due to failed (2) > failureLimit (1)`; the canary pod is gone and
`…:3.1.0 (stable)` serves everything; the stable success rate stayed `1`; Argo CD reports the Application `Synced` (Git and cluster
agree on the spec) but **`Degraded`**. After the revert, the Rollout is `✔ Healthy` again within seconds (going back to the stable
template needs no canary steps) and so is the Application.

| Who rolled back what | Where |
|---|---|
| Argo Rollouts | The **cluster**, immediately: canary scaled down, all traffic on stable. It never touches Git |
| You | **Git**, afterwards: `git revert`, so the desired state is honest again (the Rollouts FAQ calls this "roll forward") |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 5 — A Person at the Gate, Through Argo CD  ·  *stretch*

Some releases need a human "go" after the canary has run. Make the first pause wait forever, release a config change, and resume it
with an Argo CD **resource action** (no kubectl plugin needed, so it also works for people who only have Argo CD access):

```bash
source ~/codekerdos/labs/0615/env.sh
sed -i '0,/- pause: { duration: 30s }/s//- pause: {}/' k8s/0615/rollout.yaml
sed -i 's#http://payment.orbitbazaar.test#http://payment-v2.orbitbazaar.test#' k8s/0615/rollout.yaml
git commit -am "OB-6155: payment v2, with a manual gate after 20 %" && git push
argocd app get rollouts-0615 --refresh >/dev/null && sleep 30
kubectl argo rollouts get rollout api -n "$NS" | head -8
argocd app get rollouts-0615 | grep -E 'Health Status'
argocd app actions list rollouts-0615 --kind Rollout
argocd app actions run rollouts-0615 resume --kind Rollout --resource-name api
kubectl get events -n argocd --field-selector reason=ResourceActionRan | tail -2 | tee ~/codekerdos/labs/0615/resume.txt
```

Wait until the Rollout is `✔ Healthy` (about 2.5 minutes: `kubectl argo rollouts get rollout api -n "$NS" --watch`), then put the timed
pause back, so later releases don't wait for a person:

```bash
source ~/codekerdos/labs/0615/env.sh
sed -i 's/- pause: {}/- pause: { duration: 30s }/' k8s/0615/rollout.yaml
git commit -am "OB-6155: timed pause again" && git push
```

✅ **Checkpoint:** `॥ Paused` with `Message: CanaryPauseStep` and no time limit; Argo CD shows `Health Status: Suspended`; the action list
has `resume` enabled (and `abort`, `pause`, `promote-full`, `skip-current-step`, `restart`; `retry` is disabled: nothing was aborted); the event says the action `resume` ran on `Rollout api`; the release finishes with
payment v2. (Putting the timed pause back changes only the strategy, not the pods: no new release.)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "Every Release Is Aborted, Even the Good Ones"  ·  ~10 min

> 🎫 **Incident OB-6154 · from Ravi:** "I tidied up the analysis: the canary is the `api-canary` Service, so that's what the query
> should say. Since then nothing gets released. My 5 % welcome discount is a one-line config change and it was aborted twice."

Create the problem (Ravi's two commits):

```bash
source ~/codekerdos/labs/0615/env.sh
sed -i 's/target="canary"/target="api-canary"/g' k8s/0615/analysis.yaml
git commit -am "OB-6154: query names the canary Service" && git push
sed -i '/            - name: PAYMENT_URL/i\            - name: DISCOUNT_PERCENT\n              value: "5"' k8s/0615/rollout.yaml
git commit -am "OB-6154: 5 % welcome discount" && git push
argocd app get rollouts-0615 --refresh >/dev/null && sleep 150
```

Investigate:

```bash
source ~/codekerdos/labs/0615/env.sh
kubectl argo rollouts get rollout api -n "$NS" | head -10
kubectl get analysisruns -n "$NS"
kubectl get analysisruns -n "$NS" --sort-by=.metadata.creationTimestamp -o jsonpath='{.items[-1].status.message}'; echo
kubectl get analysisruns -n "$NS" --sort-by=.metadata.creationTimestamp \
  -o jsonpath='{.items[-1].status.metricResults[0].measurements[*].value}'; echo
grep -n 'target=' k8s/0615/analysis.yaml
promq 'sum(rate(probe_requests_total{target="api-canary"}[30s]))'
kubectl exec deploy/canary-probe -n "$NS" -- python3 -c "import urllib.request; print(urllib.request.urlopen('http://localhost:9100/metrics').read().decode())"
```

1. Was the canary bad? What did the analysis actually measure, and what phase did it end in?
2. Why does the query return nothing, although both Services exist and the probe is running?
3. Fix it, release the discount, and prove the analysis measures again.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. Nothing was wrong with the canary. The AnalysisRun ended **`Error`**, not `Failed`: its message is like `Metric "success-rate"
   assessed Error due to consecutiveErrors (3) > consecutiveErrorLimit (2): "Error Message: …"` (an index out of range), and every
   measurement value is `[]`: the query returned **no data**, so `result[0]` doesn't exist. An `Error` aborts the Rollout like a
   `Failed`.
2. A PromQL label selector matches **label values in the metric**, not names of Kubernetes objects. The probe exports
   `target="canary"` and `target="stable"` (see `/metrics`); no series has `target="api-canary"`, so the query is empty. Prometheus
   doesn't complain about a selector that matches nothing: it just returns `[]`.
3. Put the probe's label back (and test the query **before** trusting it), then retry the release:

```bash
source ~/codekerdos/labs/0615/env.sh
sed -i 's/target="api-canary"/target="canary"/g' k8s/0615/analysis.yaml
promq "$Q_CANARY"
git commit -am "OB-6154: query uses the probe's label (target=canary)" && git push
argocd app get rollouts-0615 --refresh >/dev/null && sleep 15
argocd app actions run rollouts-0615 retry --kind Rollout --resource-name api
sleep 200
kubectl argo rollouts get rollout api -n "$NS" | head -8
kubectl get analysisruns -n "$NS" --sort-by=.metadata.creationTimestamp -o custom-columns='NAME:.metadata.name,STATUS:.status.phase' | tail -2
```

   `promq` prints `1`; after `retry` the release runs all its steps again: a new AnalysisRun `Successful` with values near `1`, and the
   Rollout `✔ Healthy` with the discount. (A belt-and-braces condition: `len(result) > 0 && result[0] >= 0.95` turns "no data" into a
   `Failed` measurement with a clearer meaning.)

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0615/incident.md <<'EOF'
Symptom: <what the Rollout and the AnalysisRun showed for a harmless change>
Cause:   <why the query returned nothing>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0615/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0615/incident.md <<'EOF'
Symptom: a harmless config change (5 % discount) was aborted; the AnalysisRun ended Error ("consecutiveErrors (3) > consecutiveErrorLimit (2)") and every measurement value was [] although the canary was fine
Cause:   the query was changed to target="api-canary" (a Service name) but the probe's metric label is target="canary", so Prometheus returned no series and result[0] could not be evaluated
Fix:     query back to target="canary" (tested with promq first, it returned 1), committed, then argocd app actions run … retry; the new AnalysisRun was Successful and the Rollout is Healthy with the discount
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0615/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Analysis runs on **real user traffic**, split precisely by a **traffic router** (Gateway API plugin for Traefik, Istio, NGINX,
  ALB): 5 % of requests instead of 1 of 5 pods. Queries use the service's own metrics (Phase 8: RED metrics, latency percentiles), not
  a probe.
- Several metrics per analysis: error rate **and** p95 latency **and** saturation; `ClusterAnalysisTemplate` shares them across teams;
  a background analysis watches the whole rollout.
- Queries are tested in Prometheus first, and written so "no data" fails clearly (`len(result) > 0 && …`).
- Notifications (Slack) on abort; the fix is a commit; dashboards show releases as annotations.
- Blue/green with **pre-promotion analysis** for apps that can't run two versions side by side for long.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0615
cat > ~/codekerdos/labs/0615/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0615 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0615/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0615; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
NS=ob-0615
rawf() { raw "$GHUSER/ob-shop-k8s" "$1"; }
RO()   { k get rollout api -n $NS -o json; }
ARS()  { k get analysisruns -n $NS -o jsonpath='{range .items[*]}{.status.phase}{"\n"}{end}'; }
promq(){ k get --raw "/api/v1/namespaces/$NS/services/prometheus:9090/proxy/api/v1/query?query=$(python3 -c 'import sys,urllib.parse; print(urllib.parse.quote(sys.argv[1]))' "$1")" | python3 -c 'import json,sys; r=json.load(sys.stdin)["data"]["result"]; print(r[0]["value"][1] if r else "")'; }
c_plugin()  { kubectl argo rollouts version --short 2>/dev/null | grep -q 'v1[.]11[.]0'; }
c_install() { helm list -n argo-rollouts -o json 2>/dev/null | pj '[r["chart"]+" "+r["status"] for r in d if r["name"]=="argo-rollouts"][0]' | grep -qx 'argo-rollouts-2.44.3 deployed' \
              && [ "$(k get deploy argo-rollouts -n argo-rollouts -o jsonpath='{.status.readyReplicas}')" = 1 ]; }
c_app()     { k get application rollouts-0615 -n argocd -o json | pj 'd["spec"]["source"]["path"]=="k8s/0615" and d["status"]["sync"]["status"]=="Synced" and "automated" in d["spec"]["syncPolicy"]' | grep -qx True \
              && rawf gitops/apps/rollouts-0615.yaml | grep -q 'path: k8s/0615'; }
c_stack()   { [ "$(k get deploy prometheus -n $NS -o jsonpath='{.status.readyReplicas}')" = 1 ] && [ "$(k get deploy canary-probe -n $NS -o jsonpath='{.status.readyReplicas}')" = 1 ] \
              && promq 'sum(rate(probe_requests_total{target="stable", result="ok"}[1m])) / sum(rate(probe_requests_total{target="stable"}[1m]))' | grep -qE '^(1|0[.]9[5-9])'; }
c_rollout() { RO | pj 'c=d["spec"]["strategy"]["canary"]; c["canaryService"]=="api-canary" and c["stableService"]=="api-stable" and any("analysis" in s for s in c["steps"]) and d["status"].get("availableReplicas")==5' | grep -qx True; }
c_good()    { ARS | grep -qx Successful && RO | pj 'd["spec"]["template"]["spec"]["containers"][0]["image"]' | grep -q ':3.1.0$'; }
c_bad()     { ARS | grep -qx Failed && has "$LABS/ob-shop-k8s" '^Revert "OB-6153' && ! rawf k8s/0615/rollout.yaml | grep -q FAULT_PERCENT \
              && grep -qE '^(1|0[.]9[5-9])' "$DIR/stable-during-abort.txt"; }
c_fixit()   { ARS | grep -qx Error && rawf k8s/0615/analysis.yaml | grep -q 'target="canary"' && ! rawf k8s/0615/analysis.yaml | grep -q 'api-canary' \
              && RO | pj 'd["status"]["phase"]=="Healthy" and any(e["name"]=="DISCOUNT_PERCENT" for e in d["spec"]["template"]["spec"]["containers"][0].get("env",[]))' | grep -qx True \
              && [ "$(k get analysisruns -n $NS --sort-by=.metadata.creationTimestamp -o jsonpath='{.items[-1].status.phase}')" = Successful ]; }
c_incident(){ incident "$DIR/incident.md"; }
c_gate()    { grep -q 'resume' "$DIR/resume.txt" && RO | pj 'any("payment-v2" in e.get("value","") for e in d["spec"]["template"]["spec"]["containers"][0].get("env",[])) and d["spec"]["strategy"]["canary"]["steps"][1]["pause"].get("duration")=="30s"' | grep -qx True; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "kubectl argo rollouts v1.11.0"                    "Step 1" c_plugin
check 10 core    "Argo Rollouts chart 2.44.3 running"               "Step 1" c_install
check 10 core    "Application rollouts-0615 from the app of apps"   "Step 2: gitops/apps/rollouts-0615.yaml" c_app
check 10 core    "Prometheus and the probe: stable success rate ~1" "Step 2" c_stack
check 10 core    "Rollout api: canary services, analysis step, 5 pods" "Step 2" c_rollout
check 15 core    "Good release: analysis Successful, 3.1.0 stable"  "Step 3" c_good
check 15 core    "Bad release: analysis Failed, reverted in Git"    "Step 4: stable-during-abort.txt, git revert" c_bad
check 15 core    "Fix-it: query fixed, release succeeded"           "Fix-it" c_fixit
check 10 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 10 stretch "Manual gate resumed through Argo CD"              "Step 5" c_gate
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0615/verify.sh.tmp ~/codekerdos/labs/0615/verify.sh && chmod +x ~/codekerdos/labs/0615/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0615/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0615/verify.sh
```

| Check | Points |
|---|---|
| Plugin, controller, the Application, Prometheus and the probe | 35 |
| The Rollout, the good and the bad release | 40 |
| Fix-it and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0615/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0615`
3. The output of `kubectl get analysisruns -n ob-0615` (before the cleanup)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `rollouts-0615` `Unknown`: `the server could not find the requested resource` (Rollout) | Argo Rollouts' CRDs weren't installed before the sync | Step 1; then `argocd app sync rollouts-0615` |
| The Rollout stays at `Step: 1/5` with 0 canary pods ready | The new image can't start (`ImagePullBackOff`, a missing `PAYMENT_URL`) | `kubectl get pods -n ob-0615`; `kubectl logs` on the new pod |
| AnalysisRun `Error`: `connection refused` / `no such host` | Prometheus not ready, or the address is wrong | `kubectl get pods -n ob-0615`; the address is `http://prometheus.ob-0615.svc:9090` |
| `promq` prints `empty result: []` right after Step 2 | Prometheus has fewer than two scrapes yet | Wait 30 seconds |
| The good release aborts with values just under `0.95` | Too few nodes free: the canary pod restarts or is slow | `kubectl get pods -n ob-0615 -o wide`; free memory (delete leftover lab namespaces); `argocd app actions run rollouts-0615 retry --kind Rollout --resource-name api` |
| `argocd app actions run` says `permission denied` | You're using Ravi's config from lab 0614 | Use your admin login |
| After the revert, Argo CD still shows `Degraded` | The Rollout hasn't been reconciled yet | Wait 20 seconds; `kubectl argo rollouts get rollout api -n ob-0615` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup: Remove Argo CD, Argo Rollouts and Image Updater

Run `verify.sh` **first**. This ends the GitOps labs: remove everything they installed, **in this order** (the controllers must still
be running while their objects are deleted, because those objects carry finalizers that only their controller removes):

```bash
source ~/codekerdos/labs/0615/env.sh
argocd app delete root --yes --wait
kubectl get applications,applicationsets,appprojects,imageupdaters -n argocd
kubectl delete namespace shop-dev shop-prod ob-0615
kubectl delete namespace shop-staging --ignore-not-found
helm uninstall argocd-image-updater argocd -n argocd
helm uninstall argo-rollouts -n argo-rollouts
kubectl delete crd applications.argoproj.io applicationsets.argoproj.io appprojects.argoproj.io \
  rollouts.argoproj.io analysisruns.argoproj.io analysistemplates.argoproj.io clusteranalysistemplates.argoproj.io \
  experiments.argoproj.io imageupdaters.argocd-image-updater.argoproj.io
kubectl delete namespace argocd argo-rollouts
rm -f ~/codekerdos/labs/secrets/argocd-admin.txt ~/codekerdos/labs/secrets/argocd-ravi.txt
kubectl get namespaces
```

| Step | Why this order |
|---|---|
| `argocd app delete root` | Deletes, through finalizers, the Project, the ApplicationSet (and its Applications), the `ImageUpdater` and `rollouts-0615` with its Rollout, Prometheus and probe |
| Delete `shop-dev`, `shop-prod` | The ApplicationSet deliberately **left their workloads running** (`preserveResourcesOnDeletion`, lab 0613) |
| `helm uninstall`, then the CRDs | Helm keeps CRDs on purpose (deleting a CRD deletes every object of that kind); you delete them yourself once nothing uses them |

✅ **Checkpoint:** after the first command, only `appproject.argoproj.io/default` (Argo CD's built-in Project) is left; the last listing shows no `argocd`,
`argo-rollouts`, `shop-*` or `ob-0615` namespace. On GitHub, **revoke** the fine-grained token `ob-image-updater` (and delete the OAuth
App `ob-argocd-lab` if you made one).

> 💾 Everything you built is still in Git: `platform/*.yaml` and `gitops/`. A new cluster gets the whole setup back with one `helm
> install` of Argo CD and one `kubectl apply -f gitops/root.yaml`. That's GitOps as disaster recovery.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A **Rollout** is a Deployment with a release plan: `setWeight`, `pause`, `analysis` steps; without a traffic router, weight = share of pods.
- An **AnalysisTemplate** turns "looks fine to me" into a query with a threshold: `interval`, `count`, `successCondition`,
  `failureLimit`, `consecutiveErrorLimit`. `Failed` **or** `Error` aborts the release.
- An abort fixes the **cluster** immediately; you then fix **Git** (`git revert`) so the desired state is honest again.
- Argo CD understands Rollouts: `Suspended` while paused, `Degraded` after an abort, and actions (`resume`, `retry`, `abort`) for
  people without cluster access.
- Test analysis queries before you trust them: a selector that matches nothing returns `[]`, not an error, and blocks every release.
- Remove GitOps tooling in order: Applications first (finalizers), then controllers, then CRDs.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Traffic routers (Gateway API plugin, Istio, NGINX, ALB) for precise percentages and header-based canaries
- Blue/green Rollouts with pre- and post-promotion analysis; Experiments
- Analysis with the web, job, CloudWatch or Datadog providers; `ClusterAnalysisTemplate`
- Rollouts notifications and the Rollouts dashboard; Flagger, the other progressive delivery tool

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Argo Rollouts: concepts](https://argo-rollouts.readthedocs.io/en/stable/concepts/) · [Canary strategy](https://argo-rollouts.readthedocs.io/en/stable/features/canary/) · [kubectl plugin](https://argo-rollouts.readthedocs.io/en/stable/features/kubectl-plugin/)
- [Analysis and progressive delivery](https://argo-rollouts.readthedocs.io/en/stable/features/analysis/) · [Prometheus provider](https://argo-rollouts.readthedocs.io/en/stable/analysis/prometheus/)
- [Argo CD integration (FAQ)](https://argo-rollouts.readthedocs.io/en/stable/FAQ/) · [Argo CD resource actions](https://argo-cd.readthedocs.io/en/stable/operator-manual/resource_actions/)
- [argo-rollouts Helm chart](https://github.com/argoproj/argo-helm/tree/main/charts/argo-rollouts) · [Prometheus querying basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0616 — AI Insight: AIOps, Anomaly Detection in Kubernetes Logs](../session-41-aiops/0616-aiops-log-anomalies.md)
