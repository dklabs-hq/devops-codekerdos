# 0612 — GitOps with Argo CD: Install, Sync, Self-Heal, Waves and Hooks

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 6 · Containers & Orchestration | 39 · GitOps with Argo CD | ⭐ Core 45 min · 🧪 Fix-it 10 min · 🚀 Stretch 10 min | 🟢 No extra cost: Argo CD runs on the workers you already have, reached through `kubectl port-forward` (no load balancer) | Argo CD 3.6 (Helm chart 10.21.2), `argocd` CLI, Applications, auto-sync, self-heal, prune, sync waves, PreSync/PostSync hooks |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Until now **you** changed the cluster: `kubectl apply`, `helm upgrade`, from your laptop. That works for one person. With a team it
ends in "who changed this, and what's really running?". **GitOps** turns it round: the desired state of the cluster lives in **Git**,
and a controller **inside** the cluster keeps the cluster equal to Git, all the time. **Argo CD** is that controller.

| GitOps principle | What it means | In Argo CD |
|---|---|---|
| **Declarative** | You describe *what* you want, not the commands to get there | Manifests, Helm charts, Kustomize in a repository |
| **Versioned** | Every change is a commit: reviewed, traceable, revertible | `git log` is the change log of your cluster |
| **Pulled** | The cluster fetches changes; no pipeline or laptop needs cluster credentials | Argo CD polls Git (every ~3 min) or gets a webhook |
| **Reconciled** | Differences are detected and corrected continuously | **Self-heal** reverts manual changes; **prune** deletes what left Git |

| Term | Meaning |
|---|---|
| **Application** | An Argo CD object: "render **this** path of **this** repo at **this** revision, apply it to **this** namespace" |
| **Sync status** | `Synced` / `OutOfSync`: does the cluster match Git? |
| **Health status** | `Healthy` / `Progressing` / `Degraded` / `Missing`: is what's running actually working? |
| **Sync** | Make the cluster match Git (`kubectl apply`, done by Argo CD) |
| **Auto-sync** · **prune** · **self-heal** | Sync by itself when Git changes · delete objects removed from Git · undo changes made outside Git |
| **Sync wave** | A number on a resource; lower waves are applied (and must be healthy) first |
| **Hook** | A resource that runs at a moment of the sync: `PreSync` (before), `PostSync` (after), `SyncFail` (if it failed) |

```text
  you ── git push ──► GitHub: ob-shop-k8s ◄── polls / webhook ── Argo CD (namespace argocd)
                       charts/ob-shop                             repo-server: renders the chart with your values
                       gitops/envs/dev/values.yaml                application-controller: compares and syncs
                       k8s/0612/waves/                                        │ kubectl apply · prune · self-heal
                                                                              ▼
  kubectl scale … ── (drift) ──────────────────────────────────────►  namespace ob-0612: shop (api, web) · orders
                    reverted in seconds by self-heal
```

> 💡 **Analogy:** a **thermostat**. You set the temperature (Git); the thermostat measures the room all the time and heats or cools
> until it matches. Open a window (a `kubectl` edit) and the thermostat simply brings the room back. You don't argue with the room:
> you change the setting.

![Argo CD GitOps loop: you push manifests, a Helm chart and its values to GitHub; inside the cluster Argo CD's repo-server renders them and the application-controller compares the result with the live objects in namespace ob-0612; a sync applies the difference; with auto-sync, prune and self-heal, changes in Git are applied by themselves, objects removed from Git are deleted, and manual changes such as kubectl scale are reverted; sync waves order the resources and PreSync and PostSync hook Jobs run before and after](images/0612-argocd-gitops.svg)

### Your scenario

> 🎫 **Ticket OB-6121 · from Meera:** "Last week three of us ran `helm upgrade` from our laptops with three different values files.
> Nobody can tell me what's in the cluster right now. From today, **Git is the only way in**: install Argo CD, put the shop under it,
> and show me that a manual change doesn't survive."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain the four GitOps principles and how Argo CD implements them
- Install Argo CD with Helm in a small, private configuration, and reach it only through `kubectl port-forward`
- Replace the initial admin password and keep the new one out of Git
- Create an Application for a Helm chart with per-environment values; read its sync and health status; diff and sync it
- Turn on auto-sync with prune and self-heal, and prove that drift is reverted and removed objects are pruned
- Order a release with sync waves and PreSync/PostSync hooks
- Diagnose a sync stuck on a hook

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0601](../session-29-kops-cluster/0601-kops-cluster-on-aws.md) | `~/codekerdos/labs/k8s-login.sh` lists 3 `Ready` nodes; images `3.0.0` public on GHCR |
| [0606](../session-34-ingress-gateway/0606-ingress-gateway-api.md) | Traefik and `traefik-gateway` (for the prune test in Step 4) |
| [0607](../session-35-helm/0607-helm-package-deploy.md) | Helm 4.3.3; `charts/ob-shop` in your `ob-shop-k8s` repository (public) |
| Memory | Argo CD needs about 600 MiB on the workers: delete namespaces left from earlier labs (the start script lists them) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0612
cat > ~/codekerdos/labs/0612/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0612 — Start here. Checks the cluster, Helm, GitHub and the chart from lab 0607, creates namespace ob-0612 and the
# private folder ~/codekerdos/labs/secrets, writes env.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0612"; mkdir -p "$W" && cd "$W"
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
command -v helm >/dev/null 2>&1 || { echo "  ✖ helm not found → lab 0607, Step 1"; exit 1; }
[ -f "$R/charts/ob-shop/Chart.yaml" ] || { echo "  ✖ charts/ob-shop not in ob-shop-k8s → lab 0607 (and git push)"; exit 1; }
VIS=$(gh repo view "$GHUSER/ob-shop-k8s" --json visibility --jq .visibility 2>/dev/null || true)
[ "$VIS" = PUBLIC ] || { echo "  ✖ ob-shop-k8s must be public: Argo CD reads it without credentials → gh repo edit $GHUSER/ob-shop-k8s --visibility public --accept-visibility-change-consequences"; exit 1; }
ok "$(helm version --short), charts/ob-shop ($(grep '^version:' "$R/charts/ob-shop/Chart.yaml")), repository public"
LEFT=$(kubectl get namespaces -l lab -o name 2>/dev/null | grep -v '/ob-0612$' | tr '\n' ' ' || true)
[ -z "$LEFT" ] || echo "  ⚠ left from earlier labs: $LEFT— free the memory: kubectl delete <each one>"
kubectl create namespace ob-0612 --dry-run=client -o yaml | kubectl apply -f - >/dev/null
kubectl label namespace ob-0612 lab=0612 --overwrite >/dev/null
ok "namespace ob-0612"
install -d -m 700 "$LABS/secrets"
ok "$LABS/secrets (700): passwords live here, never in Git"
cat > env.sh <<EOF
export NS=ob-0612 GHUSER=$GHUSER OWNER=$OWNER IMG=$IMG
export ARGOCD_OPTS="--port-forward --port-forward-namespace argocd --plaintext"
cd $R
EOF
ok "env.sh (NS, OWNER, IMG; ARGOCD_OPTS: the argocd CLI reaches Argo CD through a kubectl port-forward)"
echo "READY — run: source ~/codekerdos/labs/0612/env.sh"
START_SH
mv ~/codekerdos/labs/0612/start-lab.sh.tmp ~/codekerdos/labs/0612/start-lab.sh && chmod +x ~/codekerdos/labs/0612/start-lab.sh && ~/codekerdos/labs/0612/start-lab.sh
```

</details>

✅ **Checkpoint:** `repository public`, `namespace ob-0612`, then `READY`. A `⚠ left from earlier labs` line? Delete those namespaces
now (`kubectl delete namespace ob-0611`, …): Argo CD needs the memory.

---

### ⭐ Step 1 — Install Argo CD and the CLI

Argo CD is a set of controllers in its own namespace. Install it with its official Helm chart, with a values file **in Git**
(Argo CD's own configuration is code too):

```bash
source ~/codekerdos/labs/0612/env.sh
cat > platform/argocd-values.yaml <<'EOF'
# Argo CD for the lab cluster (chart argo-cd 10.21.2 = Argo CD v3.6.7).
# Small on purpose: no Dex, no notifications, one replica of everything. The UI and the API are reached only through
# kubectl port-forward (no LoadBalancer, no Ingress), so TLS is switched off inside the cluster (server.insecure).
configs:
  cm:
    url: http://localhost:8080
    admin.enabled: true
    exec.enabled: false
  params:
    server.insecure: true
dex:
  enabled: false
notifications:
  enabled: false
controller:
  resources:
    requests: { cpu: 100m, memory: 256Mi }
    limits: { memory: 768Mi }
repoServer:
  resources:
    requests: { cpu: 50m, memory: 128Mi }
    limits: { memory: 512Mi }
server:
  resources:
    requests: { cpu: 25m, memory: 64Mi }
    limits: { memory: 256Mi }
applicationSet:
  resources:
    requests: { cpu: 25m, memory: 64Mi }
    limits: { memory: 256Mi }
redis:
  resources:
    requests: { cpu: 25m, memory: 32Mi }
    limits: { memory: 128Mi }
EOF
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update argo
helm upgrade --install argocd argo/argo-cd --version 10.21.2 --namespace argocd --create-namespace \
  -f platform/argocd-values.yaml --wait --timeout 10m
kubectl get pods -n argocd
git add platform/argocd-values.yaml && git commit -m "OB-6121: Argo CD values (chart 10.21.2)" && git push
```

| Pod | What it does |
|---|---|
| `argocd-repo-server` | Clones your repository and **renders** it: plain YAML, Helm (`helm template`), Kustomize |
| `argocd-application-controller-0` | Compares rendered manifests with the live objects, **syncs**, prunes, self-heals |
| `argocd-server` | The API and the web UI (the `argocd` CLI talks to it) |
| `argocd-applicationset-controller` | Generates Applications from templates (lab 0613) |
| `argocd-redis` | A cache for the others |
| Not installed | Dex (single sign-on, lab 0614's stretch) and notifications: switched off to save memory |

Now the CLI: one binary, checked against the published checksums:

```bash
cd /tmp
OS=$(uname -s | tr '[:upper:]' '[:lower:]'); ARCH=$(uname -m); [ "$ARCH" = x86_64 ] && ARCH=amd64; [ "$ARCH" = aarch64 ] && ARCH=arm64
curl -fsSLO "https://github.com/argoproj/argo-cd/releases/download/v3.6.7/argocd-$OS-$ARCH"
curl -fsSLO "https://github.com/argoproj/argo-cd/releases/download/v3.6.7/cli_checksums.txt"
grep " argocd-$OS-$ARCH\$" cli_checksums.txt | sha256sum --check
sudo install -m 0755 "argocd-$OS-$ARCH" /usr/local/bin/argocd
rm "argocd-$OS-$ARCH" cli_checksums.txt
argocd version --client --short
```

🍎 **Mac:** replace `sha256sum --check` with `shasum -a 256 --check`.

✅ **Checkpoint:** five pods `Running` (`argocd-application-controller-0`, `argocd-applicationset-controller-…`, `argocd-redis-…`,
`argocd-repo-server-…`, `argocd-server-…`); `argocd-linux-amd64: OK`; `argocd: v3.6.7+803c55c`.

---

### ⭐ Step 2 — Log In and Replace the Admin Password

Argo CD generated a random `admin` password into a Secret. Use it **once**, replace it with your own (kept in your private folder),
and delete the Secret:

```bash
source ~/codekerdos/labs/0612/env.sh
umask 077
argocd admin initial-password -n argocd | head -1 > ~/codekerdos/labs/secrets/argocd-initial.txt
openssl rand -base64 24 | tr -d '/+=' | cut -c1-24 > ~/codekerdos/labs/secrets/argocd-admin.txt
argocd login --username admin --password "$(cat ~/codekerdos/labs/secrets/argocd-initial.txt)"
argocd account update-password --current-password "$(cat ~/codekerdos/labs/secrets/argocd-initial.txt)" \
  --new-password "$(cat ~/codekerdos/labs/secrets/argocd-admin.txt)"
kubectl delete secret argocd-initial-admin-secret -n argocd
rm ~/codekerdos/labs/secrets/argocd-initial.txt
umask 022
ls -l ~/codekerdos/labs/secrets/
argocd account get-user-info
```

| Piece | Why |
|---|---|
| `ARGOCD_OPTS="--port-forward --port-forward-namespace argocd --plaintext"` (from `env.sh`) | Every `argocd` command opens its own short-lived port-forward to `argocd-server` with **your kubeconfig**: Argo CD has no public address at all. `--plaintext` because TLS is off inside the cluster (`server.insecure`) and the tunnel is already encrypted by the Kubernetes API |
| `umask 077` | Files created now are readable by you only (`-rw-------`) |
| `"$(cat …)"` | The password goes from the file to the command without appearing on screen or in your shell history |
| Deleting `argocd-initial-admin-secret` | Argo CD's own advice: the first password is only for the first login |

**The web UI** (optional, worth a look): in a **second terminal** run `kubectl port-forward svc/argocd-server -n argocd 8080:80`
and open **http://localhost:8080** in your Windows browser. User `admin`; to paste the password without printing it, run
`clip.exe < ~/codekerdos/labs/secrets/argocd-admin.txt` (🍎 Mac: `pbcopy <`). Stop the port-forward with Ctrl+C when you're done.

✅ **Checkpoint:** `'admin:login' logged in successfully`, `Password updated`, `secret "argocd-initial-admin-secret" deleted`;
`argocd-admin.txt` is `-rw-------`; `Logged In: true`, `Username: admin`.

---

### ⭐ Step 3 — Your First Application, Synced by Hand

An Application points Argo CD at your chart **and** at a values file for one environment. Argo CD reads **GitHub**, not your laptop,
so everything must be pushed first:

```bash
source ~/codekerdos/labs/0612/env.sh
mkdir -p gitops/envs/dev k8s/0612
cat > gitops/envs/dev/values.yaml <<EOF
# shop in the dev environment: values for charts/ob-shop, read by Argo CD
shop:
  name: Orbit Bazaar (dev)
  discountPercent: 10
api:
  replicas: 1
  image:
    repository: ghcr.io/$OWNER/ob-shop-api
    tag: "3.0.0"
  paymentUrl: http://payment.dev.orbitbazaar.test
web:
  replicas: 1
EOF
cat > k8s/0612/shop-app.yaml <<EOF
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shop-0612
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io   # deleting the app deletes what it deployed
spec:
  project: default
  source:
    repoURL: https://github.com/$GHUSER/ob-shop-k8s.git
    targetRevision: main
    path: charts/ob-shop
    helm:
      releaseName: shop
      valueFiles:
        - ../../gitops/envs/dev/values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: ob-0612
EOF
git add gitops k8s/0612 && git commit -m "OB-6122: shop dev values and Application shop-0612" && git push
kubectl apply -f k8s/0612/shop-app.yaml
argocd app get shop-0612
argocd app diff shop-0612 | head -20
argocd app sync shop-0612
argocd app wait shop-0612 --health --timeout 180
kubectl get pods -n "$NS"
```

| Field | Meaning |
|---|---|
| `source.repoURL` · `targetRevision` · `path` | Which repository, which branch (or tag, or commit), which folder |
| `helm.releaseName: shop` | Objects are named `shop-api`, `shop-web`, … (without it, the release would be named after the Application) |
| `helm.valueFiles` | Paths **relative to the chart folder**: `../../gitops/envs/dev/values.yaml` is the dev file at the top of the repo |
| `destination` | Which cluster (`kubernetes.default.svc` = the one Argo CD runs in) and namespace |
| `finalizers: resources-finalizer…` | Deleting the Application also deletes what it deployed (cleanup in one command) |
| No `syncPolicy` | **Manual** sync: Argo CD shows the difference, a person decides |

✅ **Checkpoint:** `argocd app get` first shows `Sync Status: OutOfSync from main (…)` and `Health Status: Missing`, with six
resources `OutOfSync Missing` (2 ConfigMaps, 2 Services, 2 Deployments); `diff` shows them as new (`> apiVersion: v1 …`);
`sync` ends with `Phase: Succeeded` and `Message: successfully synced (all tasks run)`; `wait` reports every resource `Synced Healthy`;
`shop-api-…` and `shop-web-…` are `1/1 Running`.

> 📝 **Rendered, not installed:** Argo CD runs `helm template` and applies the result. There is **no Helm release**: `helm list -n
> ob-0612` is empty. Argo CD is now the only thing that changes these objects.

---

### ⭐ Step 4 — The GitOps Loop: Change Git, Then Try to Cheat

**4a. A change through Git.** Dev gets a 15 % discount:

```bash
source ~/codekerdos/labs/0612/env.sh
sed -i 's/discountPercent: 10/discountPercent: 15/' gitops/envs/dev/values.yaml
git commit -am "OB-6123: dev discount 15" && git push
argocd app get shop-0612 --refresh | grep -E 'Sync Status|shop-config|Deployment'
argocd app diff shop-0612 | head -8
argocd app sync shop-0612 && argocd app wait shop-0612 --health --timeout 180
kubectl get configmap shop-config -n "$NS" -o jsonpath='{.data.DISCOUNT_PERCENT}'; echo
```

`--refresh` asks Argo CD to look at Git **now** instead of at its next poll (about every 3 minutes; teams add a GitHub webhook to make it
instant).

✅ **Checkpoint:** `OutOfSync from main (…)` with `shop-config` and `shop-api` out of sync (the chart's `checksum/config` annotation
restarts the API when its configuration changes); the diff shows `DISCOUNT_PERCENT: "10"` → `"15"`; after the sync, `15`.

**4b. Let Argo CD sync by itself**, prune and self-heal:

```bash
source ~/codekerdos/labs/0612/env.sh
cat >> k8s/0612/shop-app.yaml <<'EOF'
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
EOF
kubectl apply -f k8s/0612/shop-app.yaml
git commit -am "OB-6123: shop-0612 syncs by itself, prunes and self-heals" && git push
argocd app get shop-0612 | grep -E 'Sync Policy|Sync Status'
```

**4c. Try to cheat.** Scale by hand, then delete a ConfigMap:

```bash
source ~/codekerdos/labs/0612/env.sh
kubectl scale deployment shop-api -n "$NS" --replicas 4
sleep 5; kubectl get deployment shop-api -n "$NS"
kubectl delete configmap shop-config -n "$NS"
sleep 5; kubectl get configmap shop-config -n "$NS"
kubectl get events -n argocd --field-selector involvedObject.name=shop-0612 --sort-by=.lastTimestamp \
  | tail -6 | tee ~/codekerdos/labs/0612/selfheal-events.txt
```

✅ **Checkpoint:** `Sync Policy: Automated (Prune)`; a few seconds after the `scale`, `shop-api` is back to `1/1`; the deleted ConfigMap
exists again (`AGE` a few seconds); the events say `Initiated automated sync to '…'` and `Partial sync operation to … succeeded`
(self-heal syncs only what drifted).

**4d. Prune: what leaves Git leaves the cluster.** Give dev a route through Traefik, test it, then take it out of Git again:

```bash
source ~/codekerdos/labs/0612/env.sh
cat >> gitops/envs/dev/values.yaml <<'EOF'
route:
  enabled: true
  hostname: shop-dev.orbitbazaar.test
EOF
git commit -am "OB-6123: dev route" && git push
argocd app get shop-0612 --refresh >/dev/null && argocd app wait shop-0612 --sync --health --timeout 120 >/dev/null
kubectl get httproute -n "$NS"
LB=$(kubectl get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
curl -s -H "Host: shop-dev.orbitbazaar.test" "http://$LB/api/info" | tee ~/codekerdos/labs/0612/route.txt; echo
sed -i 's/^  enabled: true/  enabled: false/' gitops/envs/dev/values.yaml
git commit -am "OB-6123: no public route for dev yet" && git push
argocd app get shop-0612 --refresh >/dev/null && sleep 10
kubectl get httproute -n "$NS"
```

✅ **Checkpoint:** `shop` appears under `kubectl get httproute`; the API answers through Traefik with `"shop": "Orbit Bazaar (dev)"`
and `"discount": 15`; after the second push, `No resources found in ob-0612 namespace.`: the route was **pruned**.

| Setting | Without it | With it |
|---|---|---|
| `automated` | Git changes wait for someone to press Sync | Applied by themselves after the next poll or `--refresh` |
| `prune: true` | Objects removed from Git stay running, marked as extra | Deleted |
| `selfHeal: true` | Manual changes stay until the next Git change | Reverted within seconds |

---

### ⭐ Step 5 — Order Matters: Sync Waves and Hooks

Ravi's new `orders` service needs, **in this order**: the database migrated, its configuration, the service, the app, then a smoke
test. Hooks run at moments of the sync; waves order everything inside a moment.

```bash
source ~/codekerdos/labs/0612/env.sh
mkdir -p k8s/0612/waves
cat > k8s/0612/waves/release-info.yaml <<'EOF'
# Sync wave -1: created before everything else in the Sync phase
apiVersion: v1
kind: ConfigMap
metadata:
  name: release-info
  annotations:
    argocd.argoproj.io/sync-wave: "-1"
data:
  PAYMENT_URL: http://payment.dev.orbitbazaar.test
  RELEASE: "OB-6125"
EOF
cat > k8s/0612/waves/db-migrate.yaml <<'EOF'
# PreSync hook: runs (and must succeed) before any resource of this revision is applied
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migrate
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
spec:
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: busybox:1.37
          command: ["sh", "-c", "echo 'applying migrations up to 0041'; sleep 5; echo 'schema is at 0041'"]
          resources:
            requests: { cpu: 10m, memory: 16Mi }
            limits: { memory: 32Mi }
EOF
cat > k8s/0612/waves/orders.yaml <<EOF
# Sync wave 1: the orders API starts only after wave -1 (its configuration) is applied and healthy.
# The Service has no annotation, so it is in wave 0.
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders
  annotations:
    argocd.argoproj.io/sync-wave: "1"
spec:
  replicas: 1
  selector:
    matchLabels:
      app: orders
  template:
    metadata:
      labels:
        app: orders
    spec:
      containers:
        - name: api
          image: ghcr.io/$OWNER/ob-shop-api:3.0.0
          envFrom:
            - configMapRef:
                name: release-info
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
          resources:
            requests: { cpu: 25m, memory: 48Mi }
            limits: { memory: 128Mi }
---
apiVersion: v1
kind: Service
metadata:
  name: orders
spec:
  selector:
    app: orders
  ports:
    - name: http
      port: 8080
      targetPort: http
EOF
cat > k8s/0612/waves/smoke-test.yaml <<'EOF'
# PostSync hook: runs after every resource is applied and healthy
apiVersion: batch/v1
kind: Job
metadata:
  name: smoke-test
  annotations:
    argocd.argoproj.io/hook: PostSync
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
spec:
  backoffLimit: 1
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: smoke
          image: busybox:1.37
          command: ["sh", "-c", "wget -qO- http://orders:8080/api/info && echo && echo 'smoke test passed'"]
          resources:
            requests: { cpu: 10m, memory: 16Mi }
            limits: { memory: 32Mi }
EOF
cat > k8s/0612/waves-app.yaml <<EOF
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: waves-0612
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/$GHUSER/ob-shop-k8s.git
    targetRevision: main
    path: k8s/0612/waves
  destination:
    server: https://kubernetes.default.svc
    namespace: ob-0612
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
EOF
git add k8s/0612 && git commit -m "OB-6125: orders with sync waves and hooks" && git push
kubectl apply -f k8s/0612/waves-app.yaml
argocd app wait waves-0612 --sync --health --operation --timeout 240 >/dev/null
argocd app get waves-0612 | tail -7
kubectl get jobs,configmaps,services,deployments -n "$NS" --sort-by=.metadata.creationTimestamp \
  -o custom-columns='KIND:.kind,NAME:.metadata.name,CREATED:.metadata.creationTimestamp' | grep -v -e shop- -e kube-root
kubectl logs job/db-migrate -n "$NS"; kubectl logs job/smoke-test -n "$NS"
```

```text
 PreSync phase         Sync phase                                              PostSync phase
 ───────────────       ─────────────────────────────────────────────────       ──────────────
 Job db-migrate   ──►  wave -1: ConfigMap release-info                    ──►  Job smoke-test
 (must succeed)        wave  0: Service orders (no annotation)                 (after all is healthy)
                       wave  1: Deployment orders (waits until healthy)
```

| Annotation | Meaning |
|---|---|
| `argocd.argoproj.io/hook: PreSync` / `PostSync` | Not a normal resource: created at that moment of **every** sync; a failing hook fails the sync |
| `argocd.argoproj.io/hook-delete-policy: BeforeHookCreation` | Keep the finished Job (you can read its logs) until the next sync replaces it |
| `argocd.argoproj.io/sync-wave: "-1"` | Applied before wave 0; Argo CD waits until each wave is **healthy** before the next |

✅ **Checkpoint:** `db-migrate` and `smoke-test` show `Succeeded` with `HOOK` `PreSync` / `PostSync`; the creation times are in the order
Job `db-migrate` → ConfigMap `release-info` → Service `orders` → Deployment `orders` → Job `smoke-test`; the logs say `schema is at
0041` and `smoke test passed` (after the JSON from `/api/info`).

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 6 — Roll Back the GitOps Way  ·  *stretch*

Someone pushes a wrong discount. Try Argo CD's rollback button first:

```bash
source ~/codekerdos/labs/0612/env.sh
sed -i 's/discountPercent: 15/discountPercent: 90/' gitops/envs/dev/values.yaml
git commit -am "OB-6127: dev discount (typo)" && git push
argocd app get shop-0612 --refresh >/dev/null && sleep 15
kubectl get configmap shop-config -n "$NS" -o jsonpath='{.data.DISCOUNT_PERCENT}'; echo
argocd app history shop-0612
argocd app rollback shop-0612 1 2>&1 | tail -1 | tee ~/codekerdos/labs/0612/rollback.txt
git revert --no-edit HEAD && git push
argocd app get shop-0612 --refresh >/dev/null && sleep 15
kubectl get configmap shop-config -n "$NS" -o jsonpath='{.data.DISCOUNT_PERCENT}'; echo
```

✅ **Checkpoint:** `90` after the typo; the rollback is refused with `rollback cannot be initiated when auto-sync is enabled` (a rollback
that Git doesn't know about would be undone by the next sync); after `git revert`, `15` again, and `git log` shows **why** it changed.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The Release Is Stuck"  ·  ~10 min

> 🎫 **Incident OB-6126 · from Ravi:** "I added migration 0042 (a new discount column) to `orders`. Argo CD says it's syncing… for ten
> minutes now. Nothing has changed in the cluster. It worked when I tested the script on my laptop."

Create the problem (Ravi's commit):

```bash
source ~/codekerdos/labs/0612/env.sh
cat > k8s/0612/waves/migrations-0042.yaml <<'EOF'
# Ravi's new migration script (a normal resource: no hook annotation)
apiVersion: v1
kind: ConfigMap
metadata:
  name: migrations-0042
data:
  0042_add_discount.sql: |
    ALTER TABLE orders ADD COLUMN IF NOT EXISTS discount_percent int NOT NULL DEFAULT 0;
EOF
cat > k8s/0612/waves/db-migrate.yaml <<'EOF'
# PreSync hook: runs (and must succeed) before any resource of this revision is applied
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migrate
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
spec:
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: busybox:1.37
          command: ["sh", "-c", "echo 'applying migrations up to 0042'; cat /migrations/0042_add_discount.sql; sleep 5; echo 'schema is at 0042'"]
          volumeMounts:
            - name: migrations
              mountPath: /migrations
          resources:
            requests: { cpu: 10m, memory: 16Mi }
            limits: { memory: 32Mi }
      volumes:
        - name: migrations
          configMap:
            name: migrations-0042
EOF
sed -i 's/RELEASE: "OB-6125"/RELEASE: "OB-6126"/' k8s/0612/waves/release-info.yaml
git add k8s/0612/waves && git commit -m "OB-6126: migration 0042 (discount column)" && git push
argocd app get waves-0612 --refresh >/dev/null && sleep 60
```

Investigate:

```bash
source ~/codekerdos/labs/0612/env.sh
argocd app get waves-0612 --show-operation | sed -n '12,30p'
kubectl get pods -n "$NS" -l job-name=db-migrate
kubectl get events -n "$NS" --field-selector reason=FailedMount | tail -2
```

1. What is the sync operation doing, and what is the `db-migrate` pod doing?
2. Why does the hook wait forever? (Think about **when** the ConfigMap `migrations-0042` is created.)
3. Unstick the sync, fix the order **in Git**, and prove the migration ran.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `Phase: Running`, `Message: waiting for completion of hook batch/Job/db-migrate`; `migrations-0042` and `release-info` are
   `OutOfSync`. The pod is stuck in `ContainerCreating`: `MountVolume.SetUp failed for volume "migrations" : configmap
   "migrations-0042" not found`.
2. The ConfigMap is a **normal** resource, so it is applied in the **Sync** phase. The Job is a **PreSync** hook: it runs **before**
   the Sync phase, so the ConfigMap it mounts doesn't exist yet. The pod waits for its volume, the Job never finishes, and Argo CD
   waits for the Job. (On Ravi's laptop, and in any cluster where an older sync had already created the ConfigMap, it "works".)
3. Stop the operation, make the ConfigMap a PreSync hook in an **earlier wave** than the Job, and push:

```bash
source ~/codekerdos/labs/0612/env.sh
argocd app terminate-op waves-0612
cat > k8s/0612/waves/migrations-0042.yaml <<'EOF'
# The migration script is needed BY the PreSync hook, so it must exist BEFORE it: make it a PreSync hook too,
# in an earlier wave (-1) than the Job (wave 0, the default). Within a phase, Argo CD applies hooks wave by wave.
apiVersion: v1
kind: ConfigMap
metadata:
  name: migrations-0042
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/sync-wave: "-1"
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
data:
  0042_add_discount.sql: |
    ALTER TABLE orders ADD COLUMN IF NOT EXISTS discount_percent int NOT NULL DEFAULT 0;
EOF
git commit -am "OB-6126: migration script is a PreSync hook in wave -1, before the Job" && git push
argocd app get waves-0612 --refresh >/dev/null
argocd app wait waves-0612 --sync --health --operation --timeout 240 >/dev/null
argocd app get waves-0612 --show-operation | sed -n '15,30p'
kubectl logs job/db-migrate -n "$NS"
```

   `Application 'waves-0612' operation terminating` (the operation ends `Failed`, `Operation terminated`); then `Phase: Succeeded`,
   with `migrations-0042` and `db-migrate` both `Succeeded` / `PreSync`; the log ends with the `ALTER TABLE …` line and `schema is
   at 0042`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0612/incident.md <<'EOF'
Symptom: <what the sync operation and the db-migrate pod showed>
Cause:   <why the PreSync hook could never finish>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0612/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0612/incident.md <<'EOF'
Symptom: waves-0612 stayed in Phase Running with "waiting for completion of hook batch/Job/db-migrate"; the db-migrate pod was stuck in ContainerCreating with FailedMount: configmap "migrations-0042" not found
Cause:   the migration ConfigMap was a normal resource (Sync phase) but the Job that mounts it is a PreSync hook, which runs before the Sync phase, so the ConfigMap did not exist yet and the hook could never finish
Fix:     terminated the operation (argocd app terminate-op) and made migrations-0042 a PreSync hook in sync-wave -1 (before the Job) in Git; the next sync succeeded and the job log says "schema is at 0042"
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0612/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Argo CD is installed **by Argo CD** too (it manages its own Helm release from Git), with high availability (several repo-servers,
  Redis HA) and SSO instead of a local admin; `admin.enabled: false` once SSO works.
- A **GitHub webhook** tells Argo CD about each push (no 3-minute wait); the UI is behind an Ingress with TLS and SSO, often only on
  the VPN.
- **Pipelines never touch the cluster**: CI builds and tests the image, then commits the new tag to the GitOps repository (by hand, a
  pull request, or Argo CD Image Updater: lab 0614). Production syncs are often manual or limited by **sync windows**.
- Database migrations as **PreSync hooks** are common, with `backoffLimit`, timeouts and idempotent scripts (`IF NOT EXISTS`); a
  `SyncFail` hook can alert the team.
- Many teams keep **two repositories**: application code, and the GitOps repo with the environments.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0612
cat > ~/codekerdos/labs/0612/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0612 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0612/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0612; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
NS=ob-0612
rawf() { raw "$GHUSER/ob-shop-k8s" "$1"; }
A()    { k get application "$1" -n argocd -o json; }
perm() { stat -c %a "$1" 2>/dev/null || stat -f %Lp "$1"; }
c_cli()     { argocd version --client --short 2>/dev/null | grep -q 'v3[.]6[.]7'; }
c_install() { helm list -n argocd -o json 2>/dev/null | pj '[r["chart"]+" "+r["status"] for r in d if r["name"]=="argocd"][0]' | grep -qx 'argo-cd-10.21.2 deployed' \
              && for x in argocd-server argocd-repo-server argocd-applicationset-controller argocd-redis; do [ "$(k get deploy "$x" -n argocd -o jsonpath='{.status.readyReplicas}')" -ge 1 ] || return 1; done \
              && [ "$(k get sts argocd-application-controller -n argocd -o jsonpath='{.status.readyReplicas}')" = 1 ]; }
c_private() { ! k get deploy argocd-dex-server -n argocd -o name | grep -q . && ! k get deploy argocd-notifications-controller -n argocd -o name | grep -q . \
              && [ "$(k get svc argocd-server -n argocd -o jsonpath='{.spec.type}')" = ClusterIP ] && rawf platform/argocd-values.yaml | grep -q 'server.insecure: true'; }
c_password(){ ! k get secret argocd-initial-admin-secret -n argocd -o name | grep -q . && [ -s "$LABS/secrets/argocd-admin.txt" ] \
              && [ "$(perm "$LABS/secrets/argocd-admin.txt")" = 600 ] && [ "$(perm "$LABS/secrets")" = 700 ] && ! git -C "$LABS/ob-shop-k8s" ls-files | grep -q secrets/; }
c_app()     { A shop-0612 | pj 'd["status"]["sync"]["status"]=="Synced" and d["status"]["health"]["status"]=="Healthy" and d["spec"]["source"]["path"]=="charts/ob-shop" and d["spec"]["source"]["helm"]["valueFiles"]==["../../gitops/envs/dev/values.yaml"] and d["spec"]["source"]["helm"]["releaseName"]=="shop"' | grep -qx True; }
c_discount(){ [ "$(k get configmap shop-config -n $NS -o jsonpath='{.data.DISCOUNT_PERCENT}')" = 15 ] && rawf gitops/envs/dev/values.yaml | grep -q 'discountPercent: 15'; }
c_auto()    { A shop-0612 | pj 'd["spec"]["syncPolicy"]["automated"].get("prune") is True and d["spec"]["syncPolicy"]["automated"].get("selfHeal") is True' | grep -qx True \
              && rawf k8s/0612/shop-app.yaml | grep -q 'selfHeal: true'; }
c_drift()   { [ "$(k get deploy shop-api -n $NS -o jsonpath='{.spec.replicas}')" = 1 ] && grep -qE 'automated sync|Partial sync operation' "$DIR/selfheal-events.txt"; }
c_prune()   { grep -q '"discount": 15' "$DIR/route.txt" && ! k get httproute -n $NS -o name | grep -q . && rawf gitops/envs/dev/values.yaml | grep -A1 '^route:' | grep -q 'enabled: false'; }
c_waves()   { A waves-0612 | pj 'd["status"]["sync"]["status"]=="Synced" and d["status"]["health"]["status"]=="Healthy"' | grep -qx True \
              && [ "$(k get job smoke-test -n $NS -o jsonpath='{.status.succeeded}')" = 1 ] && [ "$(k get deploy orders -n $NS -o jsonpath='{.status.readyReplicas}')" = 1 ] \
              && rawf k8s/0612/waves/orders.yaml | grep -q 'sync-wave: "1"' && rawf k8s/0612/waves/smoke-test.yaml | grep -q 'hook: PostSync'; }
c_fixit()   { rawf k8s/0612/waves/migrations-0042.yaml | grep -q 'hook: PreSync' && rawf k8s/0612/waves/migrations-0042.yaml | grep -q 'sync-wave: "-1"' \
              && A waves-0612 | pj 'd["status"]["operationState"]["phase"]' | grep -qx Succeeded && k logs job/db-migrate -n $NS | grep -q 'schema is at 0042'; }
c_incident(){ incident "$DIR/incident.md"; }
c_revert()  { grep -q 'rollback cannot be initiated when auto-sync is enabled' "$DIR/rollback.txt" && has "$LABS/ob-shop-k8s" '^Revert "OB-6127'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "argocd CLI v3.6.7"                                "Step 1" c_cli
check 10 core    "Argo CD chart 10.21.2 deployed, all pods ready"   "Step 1: helm upgrade --install argocd …" c_install
check 5  core    "No Dex, no notifications, ClusterIP only"         "Step 1: platform/argocd-values.yaml" c_private
check 10 core    "Initial secret gone, password file 600, not in Git" "Step 2" c_password
check 15 core    "shop-0612: Synced, Healthy, chart + dev values"   "Step 3" c_app
check 10 core    "Discount 15 from Git, live in the ConfigMap"      "Step 4a" c_discount
check 10 core    "Auto-sync with prune and self-heal"               "Step 4b: kubectl apply -f k8s/0612/shop-app.yaml" c_auto
check 5  core    "Drift reverted (replicas 1, events saved)"        "Step 4c: selfheal-events.txt" c_drift
check 5  core    "Route tested, then pruned"                        "Step 4d: route.txt; enabled: false" c_prune
check 10 core    "waves-0612: waves and hooks, all healthy"         "Step 5" c_waves
check 5  core    "Fix-it: migration ConfigMap is a PreSync hook"    "Fix-it" c_fixit
check 10 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 10 stretch "Rollback refused, git revert instead"             "Step 6" c_revert
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0612/verify.sh.tmp ~/codekerdos/labs/0612/verify.sh && chmod +x ~/codekerdos/labs/0612/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0612/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0612/verify.sh
```

| Check | Points |
|---|---|
| Install, CLI, private setup, password | 30 |
| The Application, Git changes, auto-sync, drift, prune | 45 |
| Waves and hooks, Fix-it and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0612/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0612`
3. The output of `argocd app list` and `argocd app get waves-0612 | tail -7`

Never submit anything from `~/codekerdos/labs/secrets/`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `helm upgrade --install` times out, pods `Pending` (`Insufficient memory`) | Namespaces from earlier labs still running | `kubectl get namespaces -l lab`; delete the old ones; run the `helm` command again |
| `cannot find ready pod with selector … argocd-server` | Argo CD isn't running yet, or `ARGOCD_OPTS` points at the wrong namespace | `kubectl get pods -n argocd`; `source ~/codekerdos/labs/0612/env.sh` |
| `Unauthenticated desc = invalid session` | Your Argo CD login expired (24 hours) | `argocd login --username admin --password "$(cat ~/codekerdos/labs/secrets/argocd-admin.txt)"` |
| `ComparisonError … repository not found` / `authentication required` | The repository is private, or `repoURL` has a typo | `gh repo view --json visibility`; `grep repoURL k8s/0612/*.yaml` |
| `ComparisonError … values.yaml: no such file or directory` | The values file isn't pushed, or the relative path is wrong | `git push`; the path is relative to `charts/ob-shop` |
| Still `Synced` to the old commit after a push | Argo CD hasn't polled Git yet | `argocd app get <app> --refresh` |
| `ImagePullBackOff` on `shop-api` | `ghcr.io/$OWNER/…` was written with an empty `OWNER` | `echo $OWNER`; source `env.sh`, write the file again, push |
| `Unable to create … PostSync hook` / `smoke test` fails | The `orders` Service has no ready pod yet, or DNS is slow | `argocd app sync waves-0612` again; `kubectl logs job/smoke-test -n ob-0612` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. Delete this lab's Applications (their finalizer deletes everything they deployed) and the namespace.
**Keep Argo CD**: labs 0613–0615 use it, and lab 0615 removes it.

```bash
source ~/codekerdos/labs/0612/env.sh
argocd app delete shop-0612 waves-0612 --yes --wait
kubectl delete namespace ob-0612
argocd app list
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- **GitOps**: the desired state lives in Git; a controller in the cluster **pulls** it and **keeps** the cluster equal to it.
- An **Application** = repo + revision + path (+ Helm values) → cluster + namespace. **Sync status** (matches Git?) and **health**
  (works?) are different questions.
- `automated` + `prune` + `selfHeal`: Git changes apply themselves, removed objects are deleted, manual changes are reverted.
- To change or roll back anything, **change Git** (`git revert`); `argocd app rollback` is refused while auto-sync is on.
- **Sync waves** order resources; **hooks** run at moments of the sync; a hook that can't finish blocks the whole sync.
- Argo CD itself is configured from Git (`platform/argocd-values.yaml`), reached only through `kubectl port-forward`, with the admin
  password outside Git.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Argo CD managing its own installation, high availability, and sharding for many clusters
- Git webhooks, sync windows, notifications (Slack messages on sync failures)
- Kustomize sources, multi-source Applications, and config management plugins
- Managing other clusters from one Argo CD (`argocd cluster add`)
- Flux, the other CNCF GitOps tool

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Argo CD: core concepts](https://argo-cd.readthedocs.io/en/stable/core_concepts/) · [Getting started](https://argo-cd.readthedocs.io/en/stable/getting_started/) · [argo-cd Helm chart](https://github.com/argoproj/argo-helm/tree/main/charts/argo-cd)
- [Automated sync policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/) · [Helm in Argo CD](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/)
- [Sync phases and waves](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/) · [Resource hooks](https://argo-cd.readthedocs.io/en/stable/user-guide/resource_hooks/)
- [OpenGitOps principles](https://opengitops.dev/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0613 — App of Apps, Projects and ApplicationSets](0613-app-of-apps-applicationsets.md)
