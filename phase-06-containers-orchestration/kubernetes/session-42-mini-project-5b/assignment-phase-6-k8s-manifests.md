# Assignment Phase 6 — Design Kubernetes Manifests for an App, and Deploy Them on Killercoda

| Phase | Covers | Effort | Cost | Tools |
|---|---|---|---|---|
| 6 · Containers & Orchestration (Kubernetes) | Sessions 29–42 · Labs 0601–0617 | 4–5 hours at home (design) + one 1-hour Killercoda session (deploy and check) | 🟢 Free: GitHub and a Killercoda playground (no AWS) | YAML, Markdown, Mermaid, kubectl, a free [Killercoda](https://killercoda.com/playgrounds/scenario/kubernetes) account |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

"Here's an app and its requirements: write the Kubernetes manifests" is a classic DevOps interview task and a real first week in a
platform team. In this assignment you **design** the manifests for a client's app from requirements, **document** your design, and
**deploy** it on a fresh, throw-away cluster on **Killercoda**: if your YAML is right, it runs on any conformant cluster, not just the
one you built.

| Deliverable | What you prove | Points |
|---|---|---|
| `manifests/*.yaml` in your repository `kirana-deals-k8s` | You can turn requirements into correct, secure, production-style Kubernetes objects | Auto |
| The app running on Killercoda, checked by `check.sh` | Your manifests work on a cluster you didn't build | Auto |
| `DESIGN.md` | You can explain and defend your design | Auto + trainer |

### The client

> 🎫 **Ticket KE-601 · from Orbit Bazaar's consulting arm:** "Kirana Express is launching **Kirana Deals**, a daily-deals board. They've
> licensed our shop API (`ob-shop-api` 3.0.0) and want it on Kubernetes, the way we run ours. They'll run it on a cluster we don't
> control yet, so the manifests must be plain, portable YAML."

**Kirana Deals requirements**

| # | Requirement |
|---|---|
| K1 | Everything in a namespace **`deals`**, labelled `app.kubernetes.io/part-of: kirana-deals`, that enforces the **restricted** Pod Security Standard |
| K2 | Settings in a ConfigMap **`deals-config`**: `SHOP_NAME` = `Kirana Deals`, `DISCOUNT_PERCENT` = `30`, `PAYMENT_URL` = `http://payments.kirana.internal:9000` |
| K3 | A payment token in a Secret **`deals-secret`** (key `PAYMENT_TOKEN`), given to the API as an environment variable. The Secret is created **with `kubectl` on the cluster**: it is **never** in the repository |
| K4 | The API: Deployment **`deals-api`**, your image `ghcr.io/<you>/ob-shop-api:3.0.0`, **3** replicas, a rolling update that never drops below 3 ready pods, readiness `/readyz` and liveness `/healthz` probes, CPU and memory **requests** and a memory **limit**, and a container that passes `restricted` with a **read-only root filesystem** |
| K5 | The API reachable inside the cluster only: Service **`deals-api`**, ClusterIP, port 8080 |
| K6 | The storefront: Deployment **`deals-web`**, `nginxinc/nginx-unprivileged:1.30-alpine`, **2** replicas, serving `web/index.html` and `web/default.conf` (from a ConfigMap **`deals-web`**), also `restricted` and read-only (it needs a writable `/tmp`) |
| K7 | The storefront reachable from outside the cluster: Service **`deals-web`**, **NodePort 30080** → the pods' port 8080 |
| K8 | Network isolation: a **default-deny** ingress policy for the namespace, then only what's needed: anyone → web (8080); **web and the report job only** → api (8080) |
| K9 | Availability and scale: a PodDisruptionBudget for the API (at most 1 down) and an HPA for it (3–6 replicas, 60 % CPU) |
| K10 | A report every 5 minutes: CronJob **`deals-report`** (busybox) that fetches `http://deals-api:8080/api/products`, also `restricted` |
| K11 | Every object labelled `app.kubernetes.io/name: deals`, and every pod also with `app.kubernetes.io/component` (`api`, `web`, `report`) |
| K12 | `DESIGN.md` documenting the design (template provided) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start (at home, on your laptop)

The block creates the repository **`kirana-deals-k8s`** on your GitHub account: the storefront files in `web/`, an empty `manifests/`
folder and the `DESIGN.md` template. It's safe to run again: it never overwrites the repository once it exists.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/assignment-p6
cat > ~/codekerdos/labs/assignment-p6/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Assignment Phase 6 — Start here. Creates and publishes kirana-deals-k8s (web files, manifests/, DESIGN.md template).
# Never overwrites a repository that already exists.
set -euo pipefail
W="$HOME/codekerdos/labs/assignment-p6"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
REPO="$GHUSER/kirana-deals-k8s"
if gh repo view "$REPO" --json name >/dev/null 2>&1; then
  [ -d kirana-deals-k8s/.git ] || gh repo clone "$REPO" kirana-deals-k8s -- -q
  ok "$REPO already exists (kept)"
else
  rm -rf kirana-deals-k8s && mkdir -p kirana-deals-k8s/web kirana-deals-k8s/manifests && cd kirana-deals-k8s
cat > web/index.html <<'INDEX_HTML'
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Kirana Deals</title>
<style>body{font-family:sans-serif;max-width:640px;margin:2em auto}td,th{padding:4px 12px;text-align:left}small{color:#666}</style></head>
<body>
<h1 id="shop">Kirana Deals</h1>
<p><small id="meta">loading…</small></p>
<table><thead><tr><th>Product</th><th>Price</th><th>Today</th></tr></thead><tbody id="rows"></tbody></table>
<script>
fetch('/api/info').then(r => r.json()).then(i => {
  document.getElementById('shop').textContent = i.shop;
  document.getElementById('meta').textContent = 'version ' + i.version + ' · served by ' + i.pod + ' · ' + i.discount + '% off';
});
fetch('/api/products').then(r => r.json()).then(d => {
  document.getElementById('rows').innerHTML = d.products.map(p =>
    '<tr><td>' + p.name + '</td><td>₹' + p.price + '</td><td>₹' + p.final + '</td></tr>').join('');
});
</script>
</body>
</html>
INDEX_HTML
cat > web/default.conf <<'NGINX_CONF'
# nginx (unprivileged image): serve the deals page, pass /api/ to the deals-api Service
server {
    listen 8080;
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }
    location /api/ {
        proxy_pass http://deals-api:8080;
        proxy_set_header Host $host;
    }
}
NGINX_CONF
cat > DESIGN.md <<'DESIGN_MD'
# Kirana Deals on Kubernetes — Design

> Assignment Phase 6. Replace every `<…>` line with your own words. Keep the headings.

## 1. Context and requirements
<who the client is, what the app does, and the requirements K1–K12 in one paragraph>

## 2. Architecture
<a mermaid flowchart of the objects and the allowed traffic, then two or three sentences explaining it>

## 3. Objects
<a table: Object | Kind | Why it exists | Requirement — one row per object in manifests/>

## 4. Configuration and Secrets
<what is in deals-config and deals-web, how deals-secret is created, where it lives, how you would rotate it, why it is not in Git>

## 5. Health, scaling and availability
<probes and what each one does, requests and limits, the rolling-update settings, the PDB, the HPA>

## 6. Security
<the restricted Pod Security Standard, each securityContext setting and what it prevents, each NetworkPolicy and what it allows and blocks>

## 7. Deploying it
<the exact commands to deploy on a fresh cluster (Killercoda), in order, and how to check it works>

## 8. Production gaps and next steps
<at least four things you would change for real production (for example ingress/gateway and TLS, a database, GitOps, monitoring, multiple zones)>
DESIGN_MD
cat > README.md <<'README_MD'
# kirana-deals-k8s

Kubernetes manifests for **Kirana Deals** (Assignment Phase 6). Design: [DESIGN.md](DESIGN.md).

| Folder | What |
|---|---|
| `manifests/` | Plain Kubernetes YAML, applied in file-name order |
| `web/` | The storefront page and nginx config, turned into the `deals-web` ConfigMap |

The Secret `deals-secret` is created on the cluster with `kubectl`; it is never committed.
README_MD
  touch manifests/.gitkeep
  git init -q -b main && git add -A
  GIT_AUTHOR_NAME="Kirana Express" GIT_AUTHOR_EMAIL="it@kirana.example" GIT_COMMITTER_NAME="Kirana Express" \
    GIT_COMMITTER_EMAIL="it@kirana.example" git -c commit.gpgsign=false commit -qm "KE-601: storefront files and design template"
  gh repo create "$REPO" --public --source . --push --description "Kirana Deals on Kubernetes — Assignment Phase 6" >/dev/null
  cd "$W"; ok "published https://github.com/$REPO"
fi
echo "READY — work in ~/codekerdos/labs/assignment-p6/kirana-deals-k8s"
START_SH
mv ~/codekerdos/labs/assignment-p6/start-lab.sh.tmp ~/codekerdos/labs/assignment-p6/start-lab.sh && chmod +x ~/codekerdos/labs/assignment-p6/start-lab.sh && ~/codekerdos/labs/assignment-p6/start-lab.sh
```

</details>

✅ **Checkpoint:** `published https://github.com/<you>/kirana-deals-k8s`, then `READY`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📐 The Specification

### Part 1 · Write the manifests (at home)

Write your manifests in `manifests/`, one or more objects per file, **numbered** so they can be applied in order (`00-namespace.yaml`,
`10-config.yaml`, …). Rules:

- Every object has `namespace: deals` in its metadata (except the Namespace itself), so `kubectl apply -f manifests/` needs no `-n`.
- Generate the `deals-web` ConfigMap from the files (don't type HTML into YAML), with its labels, in one line (works without a cluster):
  `kubectl create configmap deals-web -n deals --from-file=web/index.html --from-file=web/default.conf --dry-run=client -o yaml | kubectl label --local -f - app.kubernetes.io/name=deals app.kubernetes.io/part-of=kirana-deals -o yaml > manifests/15-web-config.yaml`
- **No Secret manifest**, and no token, anywhere in the repository (K3).
- Use your image name in **lowercase** (`ghcr.io/<your-github-user-lowercase>/ob-shop-api:3.0.0`, public since lab 0601).

> 💡 You've written every one of these objects in labs 0602–0617. Reuse them; the job is to put them together **from requirements**,
> correctly, and to explain why.

### Part 2 · Document it: `DESIGN.md` (at home)

Fill in all **8 sections** of the template (no `<…>` line left), **at least 600 words**, with:

- In section 2, a ` ```mermaid ` **`flowchart`** of the objects and the allowed traffic.
- In section 3, a **table** of every object: Object | Kind | Why it exists | Requirement (K1–K12).
- Every requirement K1–K12 visibly addressed.

Commit and push both parts:

```bash
cd ~/codekerdos/labs/assignment-p6/kirana-deals-k8s
git add manifests DESIGN.md && git commit -m "KE-601: Kirana Deals manifests and design" && git push
```

### Part 3 · Deploy it on Killercoda (one 1-hour session)

1. Sign in to [killercoda.com](https://killercoda.com) (free account) and open the **Kubernetes playground** (latest version). You get a
   terminal on the control-plane node of a fresh two-node cluster, for 1 hour.
2. In **that** terminal: clone your repository, create the Secret (a random value: it's a stand-in for the real token), and deploy:

```bash
GH=your-github-user          # ← change to your GitHub user name
git clone "https://github.com/$GH/kirana-deals-k8s" && cd kirana-deals-k8s
kubectl apply -f manifests/00-namespace.yaml
kubectl create secret generic deals-secret -n deals --from-literal=PAYMENT_TOKEN="$(openssl rand -hex 16)"
kubectl apply -f manifests/ --dry-run=server
kubectl apply -f manifests/
kubectl get all,configmap,secret,networkpolicy,pdb,hpa,cronjob -n deals
kubectl wait deployment --all -n deals --for=condition=Available --timeout=180s
curl -s localhost:30080/api/info; echo
kubectl create job deals-report-now -n deals --from=cronjob/deals-report
```

3. Fix anything that fails **in your repository** (on your laptop: commit, push; then `git pull` in Killercoda and apply again). The
   playground is disposable; the repository is the truth.
4. Create `check.sh` in the **Killercoda** terminal (paste the block from *Check Your Work*), run it with your GitHub user name, then copy
   its whole output into `killercoda-result.txt` in your repository (on your laptop) and push it.

> ⏱️ The session lasts 1 hour. Have your manifests finished and pushed **before** you start it. If time runs out, open a new
> playground and start again from step 2: it takes 5 minutes.

### Stretch goals

| # | Goal |
|---|---|
| S1 | Prove the network policy works on Killercoda: a pod **without** labels can't reach `deals-api` (the `check.sh` stretch line tests it, if the playground's network plugin enforces policies) |
| S2 | `charts/deals`: the same app as a **Helm chart** in the repository, installed on Killercoda as release `deals` (instead of `kubectl apply`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Check Your Work (in the Killercoda terminal)

<details>
<summary>👉 <b>Click to view</b> — create <code>check.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/assignment-p6
cat > ~/codekerdos/labs/assignment-p6/check.sh.tmp <<'CHECK_SH'
#!/usr/bin/env bash
# Assignment Phase 6 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/assignment-p6/assignment-result.txt for submission.
# Read-only: it reads the Kubernetes cluster in this Killercoda session; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=assignment-p6; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
command -v kubectl >/dev/null 2>&1 || { echo "❌ kubectl not found: run this inside the Killercoda Kubernetes playground"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "❌ The cluster isn't ready yet: wait a minute and run check.sh again"; exit 1; }
k()   { kubectl "$@" 2>/dev/null; }
pj()  { python3 -c 'import json,sys; d=json.load(sys.stdin); print(eval(sys.argv[1]))' "$1" 2>/dev/null; }
GHNAME="${1:-}"; [ -n "$GHNAME" ] || { echo "Usage: ~/codekerdos/labs/assignment-p6/check.sh <your-github-user>"; exit 1; }
OWNER=$(echo "$GHNAME" | tr '[:upper:]' '[:lower:]'); NS=deals
raw() { curl -fsSL --max-time 15 "https://raw.githubusercontent.com/$GHNAME/kirana-deals-k8s/main/$1" 2>/dev/null; }
tree() { curl -fsSL --max-time 15 "https://api.github.com/repos/$GHNAME/kirana-deals-k8s/git/trees/main?recursive=1" 2>/dev/null | pj '"\n".join(t["path"] for t in d["tree"])'; }
NODEIP=$(k get nodes -l node-role.kubernetes.io/control-plane -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
site() { curl -fsS --max-time 8 "http://${NODEIP:-127.0.0.1}:30080$1"; }
D() { k get deployment "$1" -n $NS -o json | pj "$2"; }
c_ns()      { [ "$(k get ns $NS -o jsonpath='{.metadata.labels.pod-security\.kubernetes\.io/enforce} {.metadata.labels.app\.kubernetes\.io/part-of}')" = "restricted kirana-deals" ]; }
c_config()  { [ "$(k get cm deals-config -n $NS -o jsonpath='{.data.SHOP_NAME}|{.data.DISCOUNT_PERCENT}|{.data.PAYMENT_URL}')" = "Kirana Deals|30|http://payments.kirana.internal:9000" ]; }
c_secret()  { k get secret deals-secret -n $NS -o jsonpath='{.data.PAYMENT_TOKEN}' | grep -q . \
              && D deals-api '[e["valueFrom"]["secretKeyRef"]["name"] for e in d["spec"]["template"]["spec"]["containers"][0].get("env",[]) if e["name"]=="PAYMENT_TOKEN"][0]' | grep -qx deals-secret; }
c_api()     { [ "$(D deals-api 'd["status"].get("readyReplicas",0)')" -ge 3 ] && D deals-api 'd["spec"]["template"]["spec"]["containers"][0]["image"]' | grep -qE "/ob-shop-api:3\.0\.0$" \
              && [ "$(D deals-api '"%s %s" % (d["spec"]["strategy"]["rollingUpdate"]["maxUnavailable"], d["spec"]["replicas"])')" = "0 3" ] \
              && [ "$(D deals-api 'c=d["spec"]["template"]["spec"]["containers"][0]; "%s %s %s %s %s" % (c["readinessProbe"]["httpGet"]["path"], c["livenessProbe"]["httpGet"]["path"], bool(c["resources"]["requests"].get("cpu")), bool(c["resources"]["limits"].get("memory")), c["securityContext"]["readOnlyRootFilesystem"])')" = "/readyz /healthz True True True" ]; }
c_web()     { [ "$(D deals-web 'd["status"].get("readyReplicas",0)')" -ge 2 ] && D deals-web 'd["spec"]["template"]["spec"]["containers"][0]["image"]' | grep -q 'nginx-unprivileged:1.30' \
              && k get cm deals-web -n $NS -o jsonpath='{.data.default\.conf}' | grep -q 'deals-api:8080'; }
c_svc()     { [ "$(k get svc deals-api -n $NS -o jsonpath='{.spec.type} {.spec.ports[0].port}')" = "ClusterIP 8080" ] && [ "$(k get svc deals-web -n $NS -o jsonpath='{.spec.type} {.spec.ports[0].nodePort}')" = "NodePort 30080" ]; }
c_chain()   { site / | grep -q '<title>Kirana Deals</title>' && I=$(site /api/info) && printf '%s' "$I" | grep -q '"shop": "Kirana Deals"' && printf '%s' "$I" | grep -q '"discount": 30' && printf '%s' "$I" | grep -q '"version": "3.0.0"'; }
c_policies(){ [ "$(k get networkpolicy -n $NS -o json | pj 'sum(1 for p in d["items"] if not p["spec"]["podSelector"] and "Ingress" in p["spec"].get("policyTypes",[]) and not p["spec"].get("ingress"))')" -ge 1 ] \
              && [ "$(k get networkpolicy -n $NS --no-headers | wc -l)" -ge 3 ]; }
c_avail()   { [ "$(k get pdb -n $NS -o jsonpath='{.items[0].spec.maxUnavailable}')" = 1 ] && [ "$(k get hpa -n $NS -o jsonpath='{.items[0].spec.minReplicas} {.items[0].spec.maxReplicas} {.items[0].spec.metrics[0].resource.target.averageUtilization}')" = "3 6 60" ]; }
c_report()  { [ "$(k get cronjob deals-report -n $NS -o jsonpath='{.spec.schedule}')" = "*/5 * * * *" ] && k get jobs -n $NS -o jsonpath='{range .items[*]}{.status.succeeded}{"\n"}{end}' | grep -q '^1$'; }
c_labels()  { [ -z "$(k get deploy,svc,cm,cronjob -n $NS -l 'app.kubernetes.io/name!=deals' -o name | grep -v 'kube-root-ca')" ] \
              && [ -z "$(k get pods -n $NS -o json | pj '"\n".join(p["metadata"]["name"] for p in d["items"] if not p["metadata"].get("labels",{}).get("app.kubernetes.io/component"))')" ]; }
c_git()     { T=$(tree); [ "$(printf '%s\n' "$T" | grep -cE '^manifests/.*\.ya?ml$')" -ge 5 ] \
              && ! printf '%s\n' "$T" | grep -E '\.ya?ml$' | while read -r f; do raw "$f"; done | grep -qE '^kind: Secret'; }
c_design()  { M=$(raw DESIGN.md); [ "$(printf '%s' "$M" | grep -c '^## [1-8]\. ')" -ge 8 ] && [ "$(printf '%s' "$M" | wc -w)" -ge 600 ] \
              && printf '%s' "$M" | grep -q '```mermaid' && printf '%s' "$M" | grep -q 'flowchart' && ! printf '%s' "$M" | grep -qE '^<.*>$'; }
c_enforced(){ OVR='{"spec":{"securityContext":{"runAsNonRoot":true,"runAsUser":65534,"seccompProfile":{"type":"RuntimeDefault"}},"containers":[{"name":"c","image":"busybox:1.37","command":["sh","-c","wget -qO- -T 3 http://deals-api:8080/api/info && echo REACHED || echo BLOCKED"],"securityContext":{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]}}}]}}'; \
              k run "nolabel-$(date +%s)" -n $NS --rm -i --restart=Never --image=busybox:1.37 --overrides="$OVR" --pod-running-timeout=60s | grep -q BLOCKED; }
c_helm()    { command -v helm >/dev/null && helm list -n $NS -o json 2>/dev/null | grep -q '"name":"deals"' && raw charts/deals/Chart.yaml | grep -q '^name: deals'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Assignment Phase 6 · check.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: ${GHNAME:-?} · Killercoda $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "K1 namespace deals: restricted, part-of label"   "manifests/00-namespace.yaml" c_ns
check 5  core    "K2 ConfigMap deals-config: the three settings"   "K2" c_config
check 5  core    "K3 deals-secret exists, used via secretKeyRef"   "K3: kubectl create secret … (never in Git)" c_secret
check 10 core    "K4 deals-api: 3 ready, 3.0.0, rollout, probes, limits, read-only" "K4" c_api
check 5  core    "K6 deals-web: 2 ready, nginx 1.30, proxy to deals-api" "K6" c_web
check 5  core    "K5/K7 Services: ClusterIP 8080, NodePort 30080"  "K5, K7" c_svc
check 10 core    "Storefront and API answer through NodePort 30080" "K2, K4, K6, K7" c_chain
check 5  core    "K8 default-deny + allow policies"                "K8" c_policies
check 5  core    "K9 PDB (max 1 down) and HPA 3–6 at 60 %"         "K9" c_avail
check 5  core    "K10 CronJob every 5 min; a report job succeeded" "K10: kubectl create job … --from=cronjob/deals-report" c_report
check 5  core    "K11 labels: name=deals, every pod a component"   "K11" c_labels
check 5  core    "Repository: 5+ manifests, no Secret manifest"    "Part 1" c_git
check 5  core    "K12 DESIGN.md: 8 sections, 600+ words, flowchart" "Part 2" c_design
check 5  stretch "S1 an unlabelled pod can't reach deals-api"      "S1 (needs a policy-enforcing network plugin)" c_enforced
check 10 stretch "S2 Helm release deals from charts/deals"         "S2" c_helm
line "──────────────────────────────────────────────────────────────────────"
line "Automatic checks: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX   ·   The trainer marks the rest (see Rubric)"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/assignment-result.txt"; echo "Saved to $DIR/assignment-result.txt"
CHECK_SH
mv ~/codekerdos/labs/assignment-p6/check.sh.tmp ~/codekerdos/labs/assignment-p6/check.sh && chmod +x ~/codekerdos/labs/assignment-p6/check.sh
echo "✔ check.sh created. Run it with: ~/codekerdos/labs/assignment-p6/check.sh"
```

</details>

```bash
GH=your-github-user          # ← change to your GitHub user name
~/codekerdos/labs/assignment-p6/check.sh "$GH"
```

The result is saved in `~/codekerdos/labs/assignment-p6/assignment-result.txt` **in the playground**: copy the whole output (with the proof
code) into `killercoda-result.txt` in your repository before the session ends.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📊 Rubric (100 points)

| Area | Points | Full marks look like |
|---|---|---|
| Automatic checks | 70 | Every `check.sh` core line is ✅ (scaled from its points) |
| Design reasoning | 15 | Each object and setting is tied to a requirement (K1–K12); trade-offs are honest (NodePort instead of a gateway, no database, single cluster) |
| Security thinking | 10 | Restricted pods explained setting by setting, the Secret's lifecycle (who creates it, where it lives, how it's rotated), what each policy allows and blocks |
| Clarity | 5 | The diagram matches the manifests; section 7 lets someone else deploy it from scratch |

> **Pass mark:** 60 / 100.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📤 Submission

1. The link to your repository `kirana-deals-k8s` (manifests, `DESIGN.md`, `killercoda-result.txt`)
2. A screenshot of the Killercoda terminal showing `check.sh`'s result
3. Stretch: `charts/deals` in the same repository

Submit before **Phase 7** starts. With Mini Project 5B this is a strong portfolio pair: "I built and operated a production-style shop on
my own kops cluster, and I design portable manifests that run on any cluster."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Error from server (Forbidden): … violates PodSecurity "restricted:latest"` | A pod or the CronJob's pod template lacks a security setting | The error lists them: `runAsNonRoot`, `seccompProfile`, `allowPrivilegeEscalation`, `capabilities` |
| `namespaces "deals" not found` on apply | The namespace file wasn't applied first | `kubectl apply -f manifests/00-namespace.yaml`, then the rest |
| `deals-api` pods `CreateContainerConfigError` | `deals-secret` doesn't exist yet | Create it (Part 3, step 2); the pods start by themselves |
| `deals-api` pods `CrashLoopBackOff`, log `PAYMENT_URL is required` | `PAYMENT_URL` missing or misspelled in `deals-config` | K2 |
| `ImagePullBackOff` | Uppercase letters in the image name, or the package isn't public | Lowercase owner; GHCR package visibility **Public** (lab 0601) |
| `deals-web` `CrashLoopBackOff` with `Read-only file system` | No writable `/tmp` | An `emptyDir` volume mounted at `/tmp` (lab 0617's `web.yaml`) |
| The page loads but products don't | The api policy doesn't allow the web pods, or nginx points at the wrong Service | `kubectl get networkpolicy -n deals -o yaml`; `deals-web`'s `default.conf` must say `deals-api:8080` |
| HPA shows `<unknown>` | The playground has no metrics-server | Fine: the HPA object is what's checked |
| `check.sh`: GitHub lines ❌ | The repository is private, the user name is wrong, or the push didn't happen | `curl -s https://raw.githubusercontent.com/<you>/kirana-deals-k8s/main/DESIGN.md \| head` |
| The playground timed out | Free sessions last 1 hour | Start a new one; Part 3 takes 5 minutes from a finished repository |
