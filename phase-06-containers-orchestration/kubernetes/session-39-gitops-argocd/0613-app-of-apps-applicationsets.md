# 0613 — App of Apps, Projects and ApplicationSets: Every Environment From Git

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 6 · Containers & Orchestration | 39 · GitOps with Argo CD | ⭐ Core 45 min · 🧪 Fix-it 10 min · 🚀 Stretch 10 min | 🟢 No extra cost: two small environments on your workers | AppProject, the root Application (app of apps), ApplicationSet (Git directory generator, Go templates, `templatePatch`), pull-request promotion, `gh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In lab 0612 you wrote an Application by hand and applied it with `kubectl`. With two services and three environments that's six
hand-written Applications, applied from laptops: the very thing GitOps was meant to end. Three Argo CD features fix it:

| Feature | What it does | Today |
|---|---|---|
| **AppProject** | Guard rails for a team: which repositories, which clusters and namespaces, which kinds of objects | Project `shop`: your repo only, `shop-dev` and `shop-prod` only, no cluster-wide objects, no quota changes |
| **App of apps** | One **root** Application whose folder contains other Argo CD objects | `root` → `gitops/apps/`: the Project, the ApplicationSet, later more |
| **ApplicationSet** | A **template** plus a **generator** that produces Applications | One Application per folder under `gitops/envs/`: `shop-dev`, `shop-prod` |
| **Promotion** | Moving a change from dev to prod | Dev syncs by itself; prod changes through a **pull request** and a person pressing **Sync** |

```text
 kubectl apply -f gitops/root.yaml         ← the last kubectl apply; from now on, only Git
        │
        ▼
 Application root ──► gitops/apps/ ──► AppProject shop               (wave -1: the rules first)
                                   └─► ApplicationSet shop ──► generator: git directories gitops/envs/*
                                                                   ├─ gitops/envs/dev  ──► Application shop-dev  (auto-sync) ──► ns shop-dev
                                                                   └─ gitops/envs/prod ──► Application shop-prod (manual)    ──► ns shop-prod
```

| ApplicationSet generator | Produces one Application per … |
|---|---|
| `list` | element of a list you write |
| `git` (directories / files) | folder, or JSON/YAML file, in a repository (**today**) |
| `clusters` | cluster registered in Argo CD |
| `pullRequest` | open pull request (preview environments) |
| `matrix` / `merge` | combination of two generators (every env × every cluster) |

> 💡 **Analogy:** a **franchise**. Head office (the root app) keeps the rule book (the Project: what a branch may sell, and where) and
> a template that opens a branch for every address on its list (the ApplicationSet). Add an address, get a branch. But cross an address
> off by mistake and, by default, the template closes that branch: staff, stock and all. The Fix-it is about exactly that.

![App of apps and ApplicationSet: kubectl applies only the root Application; root deploys the folder gitops/apps from GitHub, which holds the AppProject shop in sync wave -1 and the ApplicationSet shop; the ApplicationSet's Git directory generator finds gitops/envs/dev and gitops/envs/prod and generates Application shop-dev with automated sync into namespace shop-dev and Application shop-prod with manual sync into namespace shop-prod; a change reaches prod through a pull request and a manual sync; the Project only allows those two namespaces and this repository](images/0613-app-of-apps.svg)

### Your scenario

> 🎫 **Ticket OB-6131 · from Meera:** "We'll have dev and prod now, staging soon. No more hand-made Applications: **an environment
> is a folder**. Dev may deploy itself; prod changes only through a reviewed pull request and only when a person says so. And the shop
> team must not be able to deploy anywhere else, by mistake or otherwise."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Restrict a team with an AppProject: source repositories, destinations, cluster-scoped and blocked resource kinds
- Bootstrap a cluster from one root Application (app of apps), and explain why sync waves order Projects before Applications
- Generate one Application per environment folder with an ApplicationSet, Go templates and `templatePatch`
- Promote a change from dev to prod through a pull request and a manual sync
- Explain what happens to an environment's workloads when its folder disappears, and protect them with `preserveResourcesOnDeletion`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0612](0612-argocd-gitops-fundamentals.md) | Argo CD running; `argocd account get-user-info` says `Logged In: true`; `gitops/envs/dev/values.yaml` in your repository |
| 0612 cleaned up | `argocd app list` shows no `shop-0612` / `waves-0612` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0613
cat > ~/codekerdos/labs/0613/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0613 — Start here. Checks Argo CD and your argocd login, creates the namespaces shop-dev and shop-prod (the platform team's
# job: the shop project may only deploy into them), writes env.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0613"; mkdir -p "$W" && cd "$W"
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
command -v argocd >/dev/null 2>&1 || { echo "  ✖ argocd CLI not found → lab 0612, Step 1"; exit 1; }
kubectl get statefulset argocd-application-controller -n argocd >/dev/null 2>&1 || { echo "  ✖ Argo CD isn't installed → lab 0612, Step 1"; exit 1; }
argocd account get-user-info 2>/dev/null | grep -c 'Logged In: true' >/dev/null || { echo "  ✖ not logged in to Argo CD → argocd login --username admin --password \"\$(cat ~/codekerdos/labs/secrets/argocd-admin.txt)\" (with ARGOCD_OPTS from env.sh)"; exit 1; }
ok "Argo CD $(argocd version --short 2>/dev/null | sed -n 's/^argocd-server: \(v[0-9.]*\).*/\1/p'), logged in as admin"
[ -f "$R/gitops/envs/dev/values.yaml" ] || { echo "  ✖ gitops/envs/dev/values.yaml not in ob-shop-k8s → lab 0612, Step 3"; exit 1; }
if argocd app list -o name 2>/dev/null | grep -c -e shop-0612 -e waves-0612 >/dev/null; then echo "  ✖ lab 0612's Applications still exist → lab 0612, Cleanup"; exit 1; fi
for n in shop-dev shop-prod; do
  kubectl create namespace "$n" --dry-run=client -o yaml | kubectl apply -f - >/dev/null
  kubectl label namespace "$n" lab=0613 --overwrite >/dev/null
done
ok "namespaces shop-dev and shop-prod (label lab=0613)"
cat > env.sh <<EOF
export GHUSER=$GHUSER OWNER=$OWNER IMG=$IMG
export ARGOCD_OPTS="--port-forward --port-forward-namespace argocd --plaintext"
cd $R
EOF
ok "env.sh"
echo "READY — run: source ~/codekerdos/labs/0613/env.sh"
START_SH
mv ~/codekerdos/labs/0613/start-lab.sh.tmp ~/codekerdos/labs/0613/start-lab.sh && chmod +x ~/codekerdos/labs/0613/start-lab.sh && ~/codekerdos/labs/0613/start-lab.sh
```

</details>

✅ **Checkpoint:** `logged in as admin`, `namespaces shop-dev and shop-prod (label lab=0613)`, then `READY`.

---

### ⭐ Step 1 — The Project, the ApplicationSet and the Root

Write the three files, a values file for prod, push, and apply **only** the root:

```bash
source ~/codekerdos/labs/0613/env.sh
mkdir -p gitops/apps gitops/envs/prod
cat > gitops/apps/project-shop.yaml <<EOF
# Guard rails for the shop team: one Git repository, two namespaces, no cluster-wide objects, no quota changes.
# Wave -1: the Project must exist before the Applications that use it.
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: shop
  namespace: argocd
  annotations:
    argocd.argoproj.io/sync-wave: "-1"
spec:
  description: The Orbit Bazaar shop, one Application per environment
  sourceRepos:
    - https://github.com/$GHUSER/ob-shop-k8s.git
  destinations:
    - server: https://kubernetes.default.svc
      namespace: shop-dev
    - server: https://kubernetes.default.svc
      namespace: shop-prod
  clusterResourceWhitelist: []
  namespaceResourceBlacklist:
    - group: ""
      kind: ResourceQuota
    - group: ""
      kind: LimitRange
    - group: networking.k8s.io
      kind: NetworkPolicy
  orphanedResources:
    warn: true
EOF
cat > gitops/apps/shop-envs.yaml <<EOF
# One Application per folder in gitops/envs: shop-dev, shop-prod, … Add a folder, get an environment.
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: shop
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
    - git:
        repoURL: https://github.com/$GHUSER/ob-shop-k8s.git
        revision: main
        directories:
          - path: gitops/envs/*
  template:
    metadata:
      name: 'shop-{{.path.basename}}'
      labels:
        env: '{{.path.basename}}'
    spec:
      project: shop
      source:
        repoURL: https://github.com/$GHUSER/ob-shop-k8s.git
        targetRevision: main
        path: charts/ob-shop
        helm:
          releaseName: shop
          valueFiles:
            - '../../{{.path.path}}/values.yaml'
      destination:
        server: https://kubernetes.default.svc
        namespace: 'shop-{{.path.basename}}'
  # dev deploys itself; every other environment waits for a person to press Sync
  templatePatch: |
    {{- if eq .path.basename "dev" }}
    spec:
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
    {{- end }}
EOF
cat > gitops/envs/prod/values.yaml <<EOF
# shop in production: values for charts/ob-shop, read by Argo CD
shop:
  name: Orbit Bazaar
  discountPercent: 10
api:
  replicas: 2
  image:
    repository: ghcr.io/$OWNER/ob-shop-api
    tag: "3.0.0"
  paymentUrl: http://payment.orbitbazaar.test
web:
  replicas: 1
EOF
cat > gitops/root.yaml <<EOF
# The root Application ("app of apps"): it deploys whatever is in gitops/apps — Projects, ApplicationSets, Applications.
# This is the last thing anyone applies with kubectl; from now on, Git is the only way in.
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/$GHUSER/ob-shop-k8s.git
    targetRevision: main
    path: gitops/apps
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
EOF
git add gitops && git commit -m "OB-6131: root app, project shop, ApplicationSet shop, prod values" && git push
kubectl apply -f gitops/root.yaml
sleep 45
argocd app list
argocd app get root | tail -4
kubectl get applicationset shop -n argocd -o jsonpath='{range .status.conditions[*]}{.type}={.status}{"\n"}{end}'
```

| In the ApplicationSet | Meaning |
|---|---|
| `generators: - git: directories: - path: gitops/envs/*` | One set of parameters per folder: `{{.path.path}}` = `gitops/envs/dev`, `{{.path.basename}}` = `dev` |
| `goTemplate: true` + `missingkey=error` | Go templates (`{{.path.basename}}`, `if`, functions); a misspelt parameter is an error instead of an empty string |
| `template` | An ordinary Application, with parameters: name `shop-dev`, namespace `shop-dev`, values `gitops/envs/dev/values.yaml` |
| `templatePatch` | A templated patch on top: **only** `dev` gets `automated` sync |
| `project: shop` | Every generated Application is held to the Project's rules |

| In the Project | Meaning |
|---|---|
| `sourceRepos` | Only your repository may be deployed |
| `destinations` | Only these namespaces of this cluster |
| `clusterResourceWhitelist: []` | No cluster-wide objects at all: no Namespaces, ClusterRoles, CRDs… |
| `namespaceResourceBlacklist` | Not even inside their namespaces: ResourceQuota, LimitRange, NetworkPolicy belong to the platform team (labs 0610, 0611) |
| `orphanedResources: warn: true` | Warn about objects in those namespaces that no Application manages |
| `sync-wave: "-1"` | The root applies the Project **before** the ApplicationSet whose Applications need it |

✅ **Checkpoint:** `argocd app list` shows `root` `Synced Healthy Auto-Prune`, `shop-dev` `Synced Healthy Auto-Prune` (it deployed itself)
and `shop-prod` `OutOfSync Missing Manual`; `root` shows the `ApplicationSet` and the `AppProject`, both `Synced`; the ApplicationSet's
conditions are `ErrorOccurred=False`, `ParametersGenerated=True`, `ResourcesUpToDate=True`.

---

### ⭐ Step 2 — Production Waits for a Person; the Project Says No

```bash
source ~/codekerdos/labs/0613/env.sh
argocd app diff shop-prod | head -12
argocd app sync shop-prod
argocd app wait shop-prod --health --timeout 180 | grep -E 'Sync Status|Health Status'
kubectl get deployments -n shop-prod
argocd proj get shop | head -12
argocd app create sneaky --project shop --repo "https://github.com/$GHUSER/ob-shop-k8s.git" --path charts/ob-shop \
  --dest-server https://kubernetes.default.svc --dest-namespace kube-system 2>&1 | tail -1 | tee ~/codekerdos/labs/0613/guard.txt
```

✅ **Checkpoint:** after the sync, `Synced` and `Healthy`; `shop-api` `2/2` and `shop-web` `1/1` in `shop-prod`; `argocd proj get` lists the
two destinations; creating `sneaky` in `kube-system` is refused: `InvalidSpecError: application destination server
'https://kubernetes.default.svc' and namespace 'kube-system' do not match any of the allowed destinations in project 'shop'`.

---

### ⭐ Step 3 — Promotion: Dev First, Prod by Pull Request

> 🎫 **OB-6133 · from Asha:** "Diwali sale: 20 % off. Try it in dev; when it looks right, take it to prod."

```bash
source ~/codekerdos/labs/0613/env.sh
sed -i 's/discountPercent: 15/discountPercent: 20/' gitops/envs/dev/values.yaml
git commit -am "OB-6133: dev discount 20 (Diwali sale)" && git push
argocd app get shop-dev --refresh >/dev/null && sleep 20
kubectl get configmap shop-config -n shop-dev -o jsonpath='{.data.DISCOUNT_PERCENT}'; echo
git switch -c promote-diwali-sale
sed -i 's/discountPercent: 10/discountPercent: 20/' gitops/envs/prod/values.yaml
git commit -am "OB-6133: promote the 20 % discount to prod" && git push -u origin promote-diwali-sale
gh pr create --fill --base main
gh pr diff
gh pr merge --squash --delete-branch
git switch main && git pull --ff-only
argocd app get shop-prod --refresh | grep -E 'Sync Status'
kubectl get configmap shop-config -n shop-prod -o jsonpath='{.data.DISCOUNT_PERCENT}'; echo
argocd app sync shop-prod && argocd app wait shop-prod --health --timeout 180 >/dev/null
kubectl get configmap shop-config -n shop-prod -o jsonpath='{.data.DISCOUNT_PERCENT}'; echo
```

✅ **Checkpoint:** dev shows `20` by itself; the pull request's diff changes only `gitops/envs/prod/values.yaml`; after the merge,
`shop-prod` is `OutOfSync` and still serves `10` until **you** sync it; then `20`.

| Who decides | dev | prod |
|---|---|---|
| What changes | Anyone who can push to `main` | A reviewed pull request (rulesets from Phase 4 can require reviews and checks) |
| When it reaches the cluster | Automatically, minutes after the merge | When a person presses **Sync** (in real teams often inside a **sync window**) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 4 — A New Environment Is a Folder  ·  *stretch*

```bash
source ~/codekerdos/labs/0613/env.sh
mkdir -p gitops/envs/staging
cat > gitops/envs/staging/values.yaml <<EOF
# shop in staging: values for charts/ob-shop, read by Argo CD
shop:
  name: Orbit Bazaar (staging)
  discountPercent: 10
api:
  replicas: 1
  image:
    repository: ghcr.io/$OWNER/ob-shop-api
    tag: "3.0.0"
  paymentUrl: http://payment.staging.orbitbazaar.test
web:
  replicas: 1
EOF
git add gitops/envs/staging && git commit -m "OB-6135: staging environment" && git push
kubectl annotate applicationset shop -n argocd argocd.argoproj.io/application-set-refresh=true --overwrite
sleep 10
argocd app list
kubectl get application shop-staging -n argocd -o jsonpath='{.status.conditions[0].message}'; echo
```

The ApplicationSet created `shop-staging` within seconds, and the Project stopped it. Allow the namespace in the Project **through
Git**, and create the namespace (the platform team's job):

```bash
source ~/codekerdos/labs/0613/env.sh
sed -i '/      namespace: shop-prod/a\    - server: https://kubernetes.default.svc\n      namespace: shop-staging' gitops/apps/project-shop.yaml
git commit -am "OB-6135: project shop may deploy to shop-staging" && git push
kubectl create namespace shop-staging && kubectl label namespace shop-staging lab=0613
argocd app get root --refresh >/dev/null && sleep 15
argocd app sync shop-staging && argocd app wait shop-staging --health --timeout 180 >/dev/null
argocd app list
```

✅ **Checkpoint:** first `shop-staging` `Unknown` with `InvalidSpecError` and the message `… namespace 'shop-staging' do not match any of
the allowed destinations in project 'shop'`; after the Project change, `shop-staging` `Synced Healthy Manual`.

> 💡 The ApplicationSet controller looks at Git every 3 minutes; the `application-set-refresh` annotation asks it to look now (teams
> add a webhook).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "We Renamed a Folder and Production Went Down"  ·  ~10 min

> 🎫 **Incident OB-6134 · from Ravi:** "Our naming standard says `production`, not `prod`, so I renamed the folder. A one-line
> change, no code. Two minutes later the prod shop was gone. Argo CD now shows a red `shop-production` and no `shop-prod` at all."

Create the problem (Ravi's commit):

```bash
source ~/codekerdos/labs/0613/env.sh
git mv gitops/envs/prod gitops/envs/production
git commit -m "OB-6134: rename prod to production (naming standard)" && git push
kubectl annotate applicationset shop -n argocd argocd.argoproj.io/application-set-refresh=true --overwrite
sleep 45
```

Investigate:

```bash
source ~/codekerdos/labs/0613/env.sh
argocd app list
kubectl get all -n shop-prod
kubectl logs deployment/argocd-applicationset-controller -n argocd --since=5m | grep -E 'Deleted application|created Application' | cut -c1-150
kubectl get application shop-production -n argocd -o jsonpath='{.status.conditions[0].message}'; echo
kubectl get application shop-dev -n argocd -o jsonpath='{.metadata.finalizers}'; echo
```

1. What happened to the Application `shop-prod` and to the workloads in `shop-prod`? What is wrong with `shop-production`?
2. Why did renaming a folder delete running workloads?
3. Bring production back, and make sure a disappearing folder can never take workloads with it again. Prove it.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. The ApplicationSet controller logged `created Application` for `shop-production` and `Deleted application` for `shop-prod`; `kubectl
   get all -n shop-prod` finds nothing (or pods `Terminating`). `shop-production` is `Unknown` with `InvalidSpecError`: namespace
   `shop-production` isn't an allowed destination of the Project (luckily: it would otherwise have deployed a second copy).
2. The generator produces one Application per **folder**. `prod` disappeared, so its Application was deleted; `production` appeared,
   so a new one was generated. Generated Applications carry the finalizer `resources-finalizer.argocd.argoproj.io` (you saw it on
   `shop-dev`), so deleting the Application **cascades** to everything it deployed. A rename is a delete plus a create.
3. Undo the rename, tell the ApplicationSet to keep workloads when it deletes an Application, and sync prod (it's manual):

```bash
source ~/codekerdos/labs/0613/env.sh
git revert --no-edit HEAD
cat >> gitops/apps/shop-envs.yaml <<'EOF'
  # an Application the generator no longer produces is deleted, but what it deployed keeps running
  syncPolicy:
    preserveResourcesOnDeletion: true
EOF
git commit -am "OB-6134: the ApplicationSet never deletes workloads" && git push
argocd app get root --refresh >/dev/null && sleep 10
kubectl annotate applicationset shop -n argocd argocd.argoproj.io/application-set-refresh=true --overwrite
sleep 15
argocd app list
argocd app sync shop-prod && argocd app wait shop-prod --health --timeout 180 >/dev/null
kubectl get deployments -n shop-prod
kubectl get applications -n argocd -l env -o custom-columns='APP:.metadata.name,FINALIZERS:.metadata.finalizers'
```

   `shop-production` is gone, `shop-prod` is back as `OutOfSync Missing` (manual: nothing deploys prod by itself, not even a fix);
   after the sync `shop-api` `2/2`; every generated Application now has `FINALIZERS` `<none>`: deleting one leaves its workloads
   running. (Another protection: `syncPolicy.applicationsSync: create-update`, which never lets the ApplicationSet delete an
   Application at all.)

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0613/incident.md <<'EOF'
Symptom: <what Argo CD and the shop-prod namespace showed after the rename>
Cause:   <why a renamed folder deleted running workloads>
Fix:     <the changes, and the proof>
EOF
vim ~/codekerdos/labs/0613/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0613/incident.md <<'EOF'
Symptom: after renaming gitops/envs/prod to production, the Application shop-prod disappeared, everything in namespace shop-prod was deleted, and a new shop-production showed InvalidSpecError (destination not allowed in project shop)
Cause:   the ApplicationSet generates one Application per folder, so the rename deleted shop-prod and created shop-production; generated Applications had the resources finalizer, so deleting shop-prod cascaded to its workloads
Fix:     reverted the rename, set syncPolicy.preserveResourcesOnDeletion: true on the ApplicationSet (generated apps now have no finalizer), and synced shop-prod by hand; shop-api is 2/2 again
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0613/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- One **bootstrap** Application per cluster (often installed by Terraform or a pipeline once), then everything else from Git:
  platform add-ons (ingress, cert-manager, monitoring), team Projects, team ApplicationSets.
- Projects per team, with **roles** and SSO groups (lab 0614); the platform team owns namespaces, quotas and network policies.
- ApplicationSets for **many clusters** (`clusters` generator) and **preview environments** per pull request (`pullRequest` generator);
  `preserveResourcesOnDeletion` or `applicationsSync: create-update` on anything that runs production.
- Promotion through pull requests with required reviews and checks; sometimes tools like Kargo automate the promotion steps.
- Production syncs inside **sync windows** (no deploys on Friday evening), with notifications to the team channel.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0613
cat > ~/codekerdos/labs/0613/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0613 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0613/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0613; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
rawf() { raw "$GHUSER/ob-shop-k8s" "$1"; }
A()    { k get application "$1" -n argocd -o json; }
c_project() { k get appproject shop -n argocd -o json | pj 'sorted(x["namespace"] for x in d["spec"]["destinations"])[:2]==["shop-dev","shop-prod"] and len(d["spec"]["sourceRepos"])==1 and d["spec"]["sourceRepos"][0].endswith("/ob-shop-k8s.git") and not d["spec"].get("clusterResourceWhitelist")' | grep -qx True \
              && rawf gitops/apps/project-shop.yaml | grep -q 'kind: AppProject'; }
c_root()    { A root | pj 'd["spec"]["source"]["path"]=="gitops/apps" and d["status"]["sync"]["status"]=="Synced" and d["status"]["health"]["status"]=="Healthy" and "automated" in d["spec"].get("syncPolicy",{})' | grep -qx True; }
c_appset()  { k get applicationset shop -n argocd -o json | pj 'd["spec"]["goTemplate"] is True and d["spec"]["generators"][0]["git"]["directories"][0]["path"]=="gitops/envs/*"' | grep -qx True \
              && A shop-dev | pj 'd["spec"]["project"]' | grep -qx shop && A shop-prod | pj 'd["spec"]["project"]' | grep -qx shop; }
c_policies(){ A shop-dev | pj '"automated" in (d["spec"].get("syncPolicy") or {}) and d["status"]["sync"]["status"]=="Synced"' | grep -qx True \
              && A shop-prod | pj '"automated" not in (d["spec"].get("syncPolicy") or {})' | grep -qx True; }
c_prod()    { A shop-prod | pj 'd["status"]["sync"]["status"]=="Synced" and d["status"]["health"]["status"]=="Healthy"' | grep -qx True \
              && [ "$(k get deploy shop-api -n shop-prod -o jsonpath='{.status.readyReplicas}')" = 2 ]; }
c_promo()   { [ "$(k get configmap shop-config -n shop-dev -o jsonpath='{.data.DISCOUNT_PERCENT}')" = 20 ] && [ "$(k get configmap shop-config -n shop-prod -o jsonpath='{.data.DISCOUNT_PERCENT}')" = 20 ] \
              && g "repos/$GHUSER/ob-shop-k8s/pulls?state=closed&per_page=50" --jq '[.[] | select(.merged_at != null) | .head.ref] | join(" ")' | grep -q 'promote-diwali-sale'; }
c_guard()   { grep -q 'do not match any of the allowed destinations' "$DIR/guard.txt" && ! k get application sneaky -n argocd -o name | grep -q .; }
c_fixit()   { k get applicationset shop -n argocd -o jsonpath='{.spec.syncPolicy.preserveResourcesOnDeletion}' | grep -qx true \
              && [ -z "$(A shop-prod | pj 'd["metadata"].get("finalizers") or ""')" ] && rawf gitops/envs/prod/values.yaml | grep -q discountPercent \
              && ! rawf gitops/envs/production/values.yaml | grep -q . && ! k get application shop-production -n argocd -o name | grep -q .; }
c_incident(){ incident "$DIR/incident.md"; }
c_staging() { A shop-staging | pj 'd["status"]["sync"]["status"]=="Synced" and d["status"]["health"]["status"]=="Healthy"' | grep -qx True && rawf gitops/apps/project-shop.yaml | grep -q 'namespace: shop-staging'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Project shop: one repo, two namespaces, no cluster objects" "Step 1: gitops/apps/project-shop.yaml" c_project
check 10 core    "root (app of apps): Synced, Healthy, automated"   "Step 1: kubectl apply -f gitops/root.yaml" c_root
check 15 core    "ApplicationSet: git directories → shop-dev, shop-prod" "Step 1: gitops/apps/shop-envs.yaml" c_appset
check 10 core    "dev automated, prod manual"                       "Step 1: templatePatch" c_policies
check 10 core    "shop-prod synced by hand, 2 api pods"             "Step 2: argocd app sync shop-prod" c_prod
check 15 core    "Discount 20 in dev and prod, via a merged PR"     "Step 3" c_promo
check 5  core    "Project refused an app in kube-system"            "Step 2: guard.txt" c_guard
check 15 core    "Fix-it: prod restored, workloads preserved on delete" "Fix-it" c_fixit
check 10 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 10 stretch "shop-staging from a folder, allowed by the Project" "Step 4" c_staging
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0613/verify.sh.tmp ~/codekerdos/labs/0613/verify.sh && chmod +x ~/codekerdos/labs/0613/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0613/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0613/verify.sh
```

| Check | Points |
|---|---|
| Project, root, ApplicationSet, sync policies | 45 |
| Production by hand, promotion by pull request, the guard rail | 30 |
| Fix-it and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0613/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0613`
3. The link to your merged pull request `promote-diwali-sale`, and the output of `argocd app list`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No `shop-dev` / `shop-prod` after a few minutes | The ApplicationSet couldn't read Git or has a template error | `kubectl get applicationset shop -n argocd -o yaml \| grep -A3 message` |
| `ErrorOccurred=True … map has no entry for key` | A misspelt parameter (`missingkey=error` caught it) | Compare with `{{.path.basename}}` / `{{.path.path}}` |
| `shop-dev` `Unknown`, `InvalidSpecError … not permitted in project` | The Project wasn't there yet, or its destinations don't match | `argocd proj get shop`; the Project file has wave `-1` |
| `resource :Namespace is not permitted in project shop` | An Application tried to create its namespace (`CreateNamespace=true`) | Namespaces are created by the platform team (`kubectl create namespace`), not by the project |
| `gh pr merge` refuses: review required | A ruleset on your repository requires an approving review | Ask a classmate to approve, or merge as admin if the ruleset lets you bypass |
| `root` `OutOfSync` after you changed something in the UI | Self-heal is on for root: the UI change is reverted | Change the files in `gitops/apps` instead |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. **Keep** `root`, `shop-dev` and `shop-prod`: labs 0614 and 0615 build on them (lab 0615 removes everything).
Only if you did the stretch, remove staging: revert its two commits (the folder and the Project destination), then delete the
namespace (the ApplicationSet now keeps workloads when it deletes an Application):

```bash
source ~/codekerdos/labs/0613/env.sh
git log --oneline --grep='^OB-6135' -n 2
git revert --no-edit $(git log --format=%h --grep='^OB-6135' -n 2) && git push
kubectl delete namespace shop-staging
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- An **AppProject** is a team's guard rail: allowed repositories, destinations and kinds of objects. Argo CD refuses everything else.
- **App of apps**: one root Application, applied once, deploys Argo CD's own objects from Git; sync waves put the Project first.
- An **ApplicationSet** turns a generator (folders, files, clusters, pull requests) plus a template into Applications; `templatePatch`
  varies them (auto-sync only for dev).
- Promotion = a **pull request** to the prod values, then a **manual sync**: review on the way in, a person on the way out.
- Generated Applications are **deleted when their input disappears**, and by default take their workloads with them:
  `preserveResourcesOnDeletion: true` (or `applicationsSync: create-update`) for anything that matters.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- `clusters`, `matrix` and `pullRequest` generators (many clusters, preview environments)
- Progressive syncs of ApplicationSets (dev, then staging, then prod, automatically)
- Applications in any namespace (team-owned Application objects outside `argocd`)
- Promotion tools such as Kargo; sync windows

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Projects](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/) · [Cluster bootstrapping (app of apps)](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/)
- [ApplicationSet](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/) · [Git generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Git/) · [Go templates and templatePatch](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/GoTemplate/)
- [Controlling resource modification and deletion](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Controlling-Resource-Modification/) · [Application deletion](https://argo-cd.readthedocs.io/en/stable/user-guide/app_deletion/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0614 — Argo CD RBAC, Project Roles and Image Updates](../session-40-argocd-operations/0614-argocd-rbac-image-updater.md)
