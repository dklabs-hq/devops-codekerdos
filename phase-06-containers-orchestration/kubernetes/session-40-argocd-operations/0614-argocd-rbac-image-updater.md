# 0614 — Argo CD Access Control and Automatic Image Updates

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 6 · Containers & Orchestration | 40 · Argo CD operations and progressive delivery | ⭐ Core 45 min (5 of them waiting for image builds) · 🧪 Fix-it 10 min · 🚀 Stretch 15 min | 🟢 No extra cost: GitHub Actions minutes for two image builds (free for public repositories) | Local accounts, `policy.csv`, `argocd admin settings rbac can`, project roles and JWT tokens, Argo CD Image Updater 1.5 (`ImageUpdater` resource), fine-grained GitHub token, Dex + GitHub (stretch) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Argo CD can change every namespace in the cluster, so **who may use Argo CD for what** matters as much as Kubernetes RBAC (lab 0610).
And once deploys go through Git, the last manual step is editing the image tag after every build: a robot can do that, **through
Git**, so the change is still reviewed and recorded.

| Who | Identity | Allowed (today) | How |
|---|---|---|---|
| You | `admin` (local) | Everything | Lab 0612; in real teams switched off once SSO works |
| Ravi, a shop developer | `ravi` (local account; SSO in the stretch) | See project `shop`, read logs, sync **only** `shop-dev` | `g, ravi, role:shop-developer` in `policy.csv` |
| The CI pipeline | Project role `proj:shop:ci`, a **JWT** that expires | Sync `shop-dev`, nothing else | `roles:` in the AppProject (in Git) |
| Image Updater | A **fine-grained GitHub token** in a Kubernetes Secret | Open pull requests on `ob-shop-k8s` | `ImageUpdater` resource (in Git) |

```text
 RBAC rule:   p, <subject or role>, <resource>, <action>, <project>/<object>, allow|deny        g, <user or group>, <role>
              p, role:shop-developer, applications, sync, shop/shop-dev, allow

 Image Updater loop (every minute):
   GHCR tags ─► ImageUpdater "shop": newest tag matching 3.x and ^3.x.y$ ─► newer than what shop-dev runs?
        ─► branch image-updater-… + pull request "chore: update images for argocd/shop-dev"  (api.image.tag in gitops/envs/dev/values.yaml)
        ─► you merge ─► shop-dev syncs by itself (lab 0613) ─► the new image runs
```

> 💡 **Analogy:** a **hotel key-card system**. Every card (account, token) opens only certain doors (`policy.csv`), the cleaner's card
> works only on one floor and only today (a project role token that expires), and the night porter who restocks the minibars (Image
> Updater) doesn't get a master key: he leaves a note at reception (a pull request) for someone to approve.

![Access control and image updates: the admin, Ravi with role shop-developer, and the CI pipeline with a project role JWT all reach the Argo CD API through port-forward; policy.csv lets Ravi read project shop and sync only shop-dev, the JWT may only sync shop-dev; Image Updater reads tags from GHCR, chooses the newest 3.x tag, and opens a pull request on GitHub that changes api.image.tag in gitops/envs/dev/values.yaml using a fine-grained token; after the merge Argo CD syncs shop-dev](images/0614-rbac-image-updater.svg)

### Your scenario

> 🎫 **Ticket OB-6141 · from Meera:** "Ravi needs to deploy to dev without being able to touch prod. The pipeline needs to trigger a dev
> sync, with a token that can't do anything else. And I'm tired of 'bump the tag' commits: when a new 3.x image is built, I want a pull
> request for dev waiting for me."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Add a local account and write Argo CD RBAC rules (`policy.csv`); test them with `argocd admin settings rbac can` and a real login
- Give a pipeline a project role with a short-lived JWT that can sync only one Application
- Install Argo CD Image Updater and configure an `ImageUpdater` resource: semver constraint, allowed tags, Helm parameters, Git
  write-back through pull requests
- Store a fine-grained GitHub token in a Secret without writing it to a file, and explain when such a token is still needed
- Diagnose an image update that never happens because the tag filter doesn't match the registry's tags

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0613](../session-39-gitops-argocd/0613-app-of-apps-applicationsets.md) | `argocd app list` shows `root`, `shop-dev` (auto) and `shop-prod` (manual), all `Synced` |
| [0601](../session-29-kops-cluster/0601-kops-cluster-on-aws.md) | The repository's `image` workflow builds `ghcr.io/<you>/ob-shop-api:<version>` when you push a tag `v<version>` |
| GitHub | You can create a fine-grained personal access token (Settings → Developer settings) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0614
cat > ~/codekerdos/labs/0614/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0614 — Start here. Checks Argo CD, your login and lab 0613's Applications, writes env.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0614"; mkdir -p "$W" && cd "$W"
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
argocd account get-user-info 2>/dev/null | grep -c 'Logged In: true' >/dev/null || { echo "  ✖ not logged in to Argo CD → argocd login --username admin --password \"\$(cat ~/codekerdos/labs/secrets/argocd-admin.txt)\""; exit 1; }
for a in root shop-dev shop-prod; do
  kubectl get application "$a" -n argocd >/dev/null 2>&1 || { echo "  ✖ Application $a not found → lab 0613"; exit 1; }
done
ok "Argo CD: root, shop-dev, shop-prod"
[ -f "$R/platform/argocd-values.yaml" ] || { echo "  ✖ platform/argocd-values.yaml not in ob-shop-k8s → lab 0612, Step 1"; exit 1; }
gh workflow view image -R "$GHUSER/ob-shop-k8s" >/dev/null 2>&1 || { echo "  ✖ the image workflow isn't in ob-shop-k8s → lab 0601"; exit 1; }
ok "image workflow in $GHUSER/ob-shop-k8s; current dev image: $(kubectl get deploy shop-api -n shop-dev -o jsonpath='{.spec.template.spec.containers[0].image}' 2>/dev/null)"
cat > env.sh <<EOF
export GHUSER=$GHUSER OWNER=$OWNER IMG=$IMG
export ARGOCD_OPTS="--port-forward --port-forward-namespace argocd --plaintext"
cd $R
EOF
cat >> env.sh <<'EOF'
# tags <image-name>: list the tags of a public GHCR image (anonymous pull token; nothing secret)
tags() { local t; t=$(curl -s "https://ghcr.io/token?scope=repository:$OWNER/$1:pull" | python3 -c 'import json,sys; print(json.load(sys.stdin)["token"])') && curl -s -H "Authorization: Bearer $t" "https://ghcr.io/v2/$OWNER/$1/tags/list"; echo; }
EOF
ok "env.sh (and the tags helper)"
echo "READY — run: source ~/codekerdos/labs/0614/env.sh"
START_SH
mv ~/codekerdos/labs/0614/start-lab.sh.tmp ~/codekerdos/labs/0614/start-lab.sh && chmod +x ~/codekerdos/labs/0614/start-lab.sh && ~/codekerdos/labs/0614/start-lab.sh
```

</details>

✅ **Checkpoint:** `Argo CD: root, shop-dev, shop-prod`, the current dev image `ghcr.io/<you>/ob-shop-api:3.0.0`, then `READY`.

---

### ⭐ Step 1 — A Developer Account That Can't Touch Prod

Accounts and rules are Argo CD configuration, so they go into a second values file **in Git**:

```bash
source ~/codekerdos/labs/0614/env.sh
cat > platform/argocd-rbac-values.yaml <<'EOF'
# lab 0614: a local account for Ravi, and who may do what (used together with argocd-values.yaml)
configs:
  cm:
    accounts.ravi: login          # may log in (UI and CLI); no API tokens
  rbac:
    policy.default: ""            # anyone not listed below sees nothing
    policy.csv: |
      # role:shop-developer: look at everything in project shop, read logs, sync only shop-dev
      p, role:shop-developer, applications, get, shop/*, allow
      p, role:shop-developer, applications, sync, shop/shop-dev, allow
      p, role:shop-developer, logs, get, shop/*, allow
      p, role:shop-developer, projects, get, shop, allow
      g, ravi, role:shop-developer
EOF
helm upgrade argocd argo/argo-cd --version 10.21.2 --namespace argocd \
  -f platform/argocd-values.yaml -f platform/argocd-rbac-values.yaml --wait --timeout 10m
git add platform/argocd-rbac-values.yaml && git commit -m "OB-6141: account ravi, role shop-developer" && git push
argocd account list
umask 077
openssl rand -base64 24 | tr -d '/+=' | cut -c1-24 > ~/codekerdos/labs/secrets/argocd-ravi.txt
umask 022
argocd account update-password --account ravi --current-password "$(cat ~/codekerdos/labs/secrets/argocd-admin.txt)" \
  --new-password "$(cat ~/codekerdos/labs/secrets/argocd-ravi.txt)"
```

Ask Argo CD what Ravi may do (it reads `argocd-rbac-cm` through your kubeconfig):

```bash
argocd admin settings rbac can ravi get applications shop/shop-prod -n argocd
argocd admin settings rbac can ravi sync applications shop/shop-dev -n argocd
argocd admin settings rbac can ravi sync applications shop/shop-prod -n argocd
argocd admin settings rbac can ravi delete applications shop/shop-dev -n argocd
argocd admin settings rbac can ravi get applications default/root -n argocd
```

Then **be** Ravi, with a separate CLI configuration so your admin login stays as it is:

```bash
source ~/codekerdos/labs/0614/env.sh
RAVI=~/codekerdos/labs/secrets/argocd-ravi.config
argocd --config "$RAVI" login --username ravi --password "$(cat ~/codekerdos/labs/secrets/argocd-ravi.txt)"
argocd --config "$RAVI" app list
argocd --config "$RAVI" account can-i sync applications shop/shop-prod
argocd --config "$RAVI" app sync shop-prod 2>&1 | tail -1 | tee ~/codekerdos/labs/0614/ravi-denied.txt
argocd --config "$RAVI" app sync shop-dev | grep -E '^(Phase|Message)'
```

| Piece | Meaning |
|---|---|
| `accounts.ravi: login` | A local user who may log in (UI, CLI); `apiKey` would let it create API tokens instead |
| `policy.default: ""` | Logged-in users with no matching rule see **nothing** (the safe default; `role:readonly` is the common alternative) |
| `p, role:shop-developer, applications, sync, shop/shop-dev, allow` | A permission: subject, resource, action, `project/object`, effect |
| `g, ravi, role:shop-developer` | Ravi gets the role (with SSO: `g, <github-org>:<team>, role:…`) |
| `argocd admin settings rbac can` | Tests the rules **offline**: no login, no guessing |

✅ **Checkpoint:** `argocd account list` shows `admin` and `ravi` (`login`); the five checks print `Yes`, `Yes`, `No`, `No`, `No`; as Ravi,
`app list` shows only `shop-dev` and `shop-prod` (not `root`), `can-i` says `no`, syncing prod fails with `PermissionDenied desc =
permission denied: applications, sync, shop/shop-prod, sub: ravi, …`, and syncing dev ends `Phase: Succeeded`.

---

### ⭐ Step 2 — A Token for the Pipeline That Can Only Sync Dev

A pipeline shouldn't log in as a person. A **project role** gives it exactly one permission, through a token that expires:

```bash
source ~/codekerdos/labs/0614/env.sh
cat >> gitops/apps/project-shop.yaml <<'EOF'
  # lab 0614: a project role for the pipeline — it may look at and sync shop-dev, nothing else
  roles:
    - name: ci
      description: The CI pipeline may sync shop-dev, nothing else
      policies:
        - p, proj:shop:ci, applications, get, shop/shop-dev, allow
        - p, proj:shop:ci, applications, sync, shop/shop-dev, allow
EOF
git commit -am "OB-6142: project role ci (sync shop-dev only)" && git push
argocd app get root --refresh >/dev/null && sleep 10
argocd proj role list shop
TOKEN=$(argocd proj role create-token shop ci --expires-in 1h --token-only)
argocd app sync shop-dev --auth-token "$TOKEN" | grep -E '^(Phase|Message)' | tee ~/codekerdos/labs/0614/ci.txt
argocd app sync shop-prod --auth-token "$TOKEN" 2>&1 | tail -1 | tee -a ~/codekerdos/labs/0614/ci.txt
argocd app list --auth-token "$TOKEN"
unset TOKEN
argocd proj role get shop ci | tail -3
IAT=$(kubectl get appproject shop -n argocd -o jsonpath='{.status.jwtTokensByRole.ci.items[0].iat}')
argocd proj role delete-token shop ci "$IAT"
```

✅ **Checkpoint:** `ROLE-NAME ci`; with the token, dev ends `Phase: Succeeded`, prod fails with `PermissionDenied desc = permission
denied`, and `app list` shows only `shop-dev`; `role get` lists one token with `EXPIRES-AT` an hour away, which you then revoke.

> 🔐 In a real pipeline the token is a **GitHub environment secret** (like lab 0510's deploy key), created with `--expires-in`, rotated,
> and never printed. The token never existed in a file here either: a variable, used, then `unset`.

---

### ⭐ Step 3 — Image Updater: New Images Become Pull Requests

**3a. Install it** next to Argo CD:

```bash
source ~/codekerdos/labs/0614/env.sh
cat > platform/image-updater-values.yaml <<'EOF'
# Argo CD Image Updater (chart argocd-image-updater 1.5.4 = v1.5.1), in the argocd namespace
config:
  interval: 1m                    # look at the registry every minute (default 2m)
  log.level: info
  git.user: argocd-image-updater
  git.email: argocd-image-updater@orbitbazaar.test
resources:
  requests: { cpu: 25m, memory: 64Mi }
  limits: { memory: 256Mi }
EOF
helm upgrade --install argocd-image-updater argo/argocd-image-updater --version 1.5.4 --namespace argocd \
  -f platform/image-updater-values.yaml --wait --timeout 5m
kubectl get pods -n argocd -l app.kubernetes.io/name=argocd-image-updater
git add platform/image-updater-values.yaml && git commit -m "OB-6143: Image Updater values (chart 1.5.4)" && git push
```

**3b. Give it a key that opens one door.** Image Updater runs **outside GitHub**, so GitHub Actions' built-in token can't help, and
`gh auth` belongs to you, not to a robot. This is the case where a **fine-grained personal access token** is still the right tool:
one repository, two permissions, a short expiry. On GitHub: **Settings → Developer settings → Personal access tokens → Fine-grained
tokens → Generate new token**:

| Field | Value |
|---|---|
| Token name · Expiration | `ob-image-updater` · **7 days** |
| Repository access | **Only select repositories** → `ob-shop-k8s` |
| Permissions → Repository | **Contents: Read and write** (push the branch) · **Pull requests: Read and write** (open the PR); Metadata: read is added for you |

Copy the token, then put it straight into a Secret (hidden input, never in a file or in your history):

```bash
source ~/codekerdos/labs/0614/env.sh
read -rs -p "Paste the fine-grained token (input hidden): " GH_PAT; echo
printf '%s' "$GH_PAT" | kubectl create secret generic git-creds -n argocd \
  --from-literal=username="$GHUSER" --from-file=password=/dev/stdin
unset GH_PAT
kubectl get secret git-creds -n argocd -o jsonpath='{.data}' | python3 -c 'import json,sys; print(sorted(json.load(sys.stdin)))'
```

**3c. Tell it what to watch**, as a resource managed by the root Application:

```bash
source ~/codekerdos/labs/0614/env.sh
cat > gitops/apps/image-updater-shop.yaml <<EOF
# Watch GHCR for new 3.x images of the api and propose them for shop-dev as a pull request
# that changes api.image.tag in gitops/envs/dev/values.yaml.
apiVersion: argocd-image-updater.argoproj.io/v1alpha1
kind: ImageUpdater
metadata:
  name: shop
  namespace: argocd
spec:
  writeBackConfig:
    method: git:secret:git-creds
    gitConfig:
      repository: https://github.com/$GHUSER/ob-shop-k8s.git
      branch: main
      writeBackTarget: helmvalues:/gitops/envs/dev/values.yaml
      pullRequest:
        github: {}
  applicationRefs:
    - namePattern: shop-dev
      images:
        - alias: api
          imageName: ghcr.io/$OWNER/ob-shop-api:3.x
          commonUpdateSettings:
            updateStrategy: semver
            allowTags: regexp:^3[.][0-9]+[.][0-9]+$
          manifestTargets:
            helm:
              name: api.image.repository
              tag: api.image.tag
EOF
git add gitops/apps && git commit -m "OB-6143: ImageUpdater shop (3.x for shop-dev, via pull requests)" && git push
argocd app get root --refresh >/dev/null && sleep 70
kubectl get imageupdater -n argocd
tags ob-shop-api
kubectl logs deployment/argocd-image-updater-controller -n argocd --since=2m | grep -oE 'msg="(Found|no newer|latest|Processing)[^"]*"' | tail -4
```

| Field | Meaning |
|---|---|
| `imageName: ghcr.io/…/ob-shop-api:3.x` | The image, with a **semver constraint**: any 3.y.z, never 4.0.0 |
| `allowTags: regexp:^3[.][0-9]+[.][0-9]+$` | Only tags that look exactly like `3.y.z` (no `3.2.0-rc1`, no `latest`) |
| `manifestTargets.helm.name` / `tag` | Which Helm parameters hold the image: `api.image.repository`, `api.image.tag` |
| `method: git:secret:git-creds` | Write back to **Git** with the token in Secret `git-creds` (the other method, `argocd`, would change the Application directly: fast, but not GitOps) |
| `writeBackTarget: helmvalues:/gitops/envs/dev/values.yaml` | The file to edit, from the top of the repository |
| `pullRequest: github: {}` | Push a branch and open a pull request instead of committing to `main` |

✅ **Checkpoint:** `shop` with `APPS 1`, `IMAGES 1`, `READY True`; the registry lists tags `1.0.0`, `2.0.0`, `3.0.0`; the log says `Found
1 tags in registry` (only `3.0.0` passes the filter) and `Processing results: applications=1 images_considered=1 … images_updated=0`.

**3d. Release 3.1.0** and watch the pull request arrive:

```bash
source ~/codekerdos/labs/0614/env.sh
git tag v3.1.0 && git push origin v3.1.0
sleep 15; gh run watch "$(gh run list --workflow image --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status
tags ob-shop-api
sleep 90
gh pr list --state open
PR=$(gh pr list --state open --json number,headRefName --jq '[.[] | select(.headRefName | startswith("image-updater-"))][0].number')
gh pr diff "$PR"
gh pr merge "$PR" --squash --delete-branch
git switch main && git pull --ff-only
argocd app get shop-dev --refresh >/dev/null && sleep 30
kubectl get deploy shop-api -n shop-dev -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
```

✅ **Checkpoint:** the workflow ends `✓`; the tags now include `3.1.0`; a pull request **`chore: update images for argocd/shop-dev`**
from a branch `image-updater-…`; its diff changes `tag: "3.0.0"` to `tag: "3.1.0"` in `gitops/envs/dev/values.yaml` and nothing else;
after the merge `shop-dev` runs `ghcr.io/<you>/ob-shop-api:3.1.0`. Prod still runs `3.0.0`: promotion stays a decision (lab 0613).

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 4 — Single Sign-On With GitHub  ·  *stretch*

Local accounts don't scale and don't leave when people do. Argo CD's bundled **Dex** can log people in with GitHub:

1. GitHub → **Settings → Developer settings → OAuth Apps → New OAuth App**: name `ob-argocd-lab`, homepage `http://localhost:8080`,
   callback `http://localhost:8080/api/dex/callback`. Copy the **Client ID**; generate a **client secret**.
2. Store the secret (hidden input), labelled so Argo CD may read it, and write the SSO values (your Client ID and your GitHub email
   go in as variables):

```bash
source ~/codekerdos/labs/0614/env.sh
read -rs -p "Paste the OAuth client secret (input hidden): " GH_OAUTH; echo
printf '%s' "$GH_OAUTH" | kubectl create secret generic argocd-github-sso -n argocd --from-file=clientSecret=/dev/stdin
unset GH_OAUTH
kubectl label secret argocd-github-sso -n argocd app.kubernetes.io/part-of=argocd
read -r -p "OAuth Client ID: " GH_CLIENT_ID
read -r -p "Your GitHub account's primary email: " GH_EMAIL
cat > platform/argocd-sso-values.yaml <<EOF
# lab 0614 stretch: log in with GitHub through Dex (used together with the two other Argo CD values files)
dex:
  enabled: true
configs:
  cm:
    dex.config: |
      connectors:
        - type: github
          id: github
          name: GitHub
          config:
            clientID: $GH_CLIENT_ID
            clientSecret: \$argocd-github-sso:clientSecret
  rbac:
    scopes: "[groups, email]"
    policy.csv: |
      p, role:shop-developer, applications, get, shop/*, allow
      p, role:shop-developer, applications, sync, shop/shop-dev, allow
      p, role:shop-developer, logs, get, shop/*, allow
      p, role:shop-developer, projects, get, shop, allow
      g, ravi, role:shop-developer
      g, $GH_EMAIL, role:shop-developer
EOF
helm upgrade argocd argo/argo-cd --version 10.21.2 --namespace argocd -f platform/argocd-values.yaml \
  -f platform/argocd-rbac-values.yaml -f platform/argocd-sso-values.yaml --wait --timeout 10m
kubectl get deploy argocd-dex-server -n argocd
git add platform/argocd-sso-values.yaml && git commit -m "OB-6144: SSO with GitHub (Dex)" && git push
```

3. `kubectl port-forward svc/argocd-server -n argocd 8080:80`, open **http://localhost:8080**, click **LOG IN VIA GITHUB**, authorise.
   You see `shop-dev` and `shop-prod` but not `root`, and **Sync** on `shop-prod` is refused: same role as Ravi.

✅ **Checkpoint:** `argocd-dex-server` `1/1`; after the GitHub login, the user menu shows your email; the shop-developer rules apply.
(`$argocd-github-sso:clientSecret` tells Argo CD to read the value from that Secret: the secret itself is not in the values file.)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "Image Updater Ignores Our New Release"  ·  ~10 min

> 🎫 **Incident OB-6145 · from Ravi:** "Our Git tags are `v3.x.y`, so I made the filter stricter: only tags starting with `v3.`. Then
> I released v3.2.0. The image is built and it's in GHCR, but no pull request has come for twenty minutes. The updater looks healthy."

Create the problem (Ravi's change and release):

```bash
source ~/codekerdos/labs/0614/env.sh
sed -i 's/allowTags: regexp:.*/allowTags: regexp:^v3[.]/' gitops/apps/image-updater-shop.yaml
git commit -am "OB-6145: only consider v3 tags" && git push
argocd app get root --refresh >/dev/null
git tag v3.2.0 && git push origin v3.2.0
sleep 15; gh run watch "$(gh run list --workflow image --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status
sleep 90
```

Investigate:

```bash
source ~/codekerdos/labs/0614/env.sh
gh pr list --state open
kubectl get imageupdater -n argocd
tags ob-shop-api
kubectl logs deployment/argocd-image-updater-controller -n argocd --since=2m | grep -oE 'msg="(Found|no |latest|Processing)[^"]*"' | tail -4
grep -n -B2 -A2 allowTags gitops/apps/image-updater-shop.yaml
```

1. What does the updater say about the tags it found, and what tags are really in GHCR?
2. Why does `^v3[.]` match none of them, although the Git tag is `v3.2.0`?
3. Fix it in Git and prove that 3.2.0 reaches dev through a pull request.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `READY True`, no errors, but `Found 0 tags in registry`, then `no newer version of image found` and `images_updated=0`. GHCR
   has `1.0.0`, `2.0.0`, `3.0.0`, `3.1.0`, `3.2.0`.
2. The **Git** tag is `v3.2.0`, but the workflow strips the `v` when it names the **image** (`VERSION="${GITHUB_REF_NAME#v}"`), so the
   image tag is `3.2.0`. `allowTags` filters image tags, and no image tag starts with `v`. Nothing matches, so there is never "a newer
   version", and nothing looks wrong. (The semver constraint `3.x` alone accepts both forms; the regex is the strict part.)
3. Put the exact image-tag pattern back, push, and merge the pull request that follows:

```bash
source ~/codekerdos/labs/0614/env.sh
sed -i 's/allowTags: regexp:.*/allowTags: regexp:^3[.][0-9]+[.][0-9]+$/' gitops/apps/image-updater-shop.yaml
git commit -am "OB-6145: allowTags matches image tags (3.y.z, no v)" && git push
argocd app get root --refresh >/dev/null && sleep 90
kubectl logs deployment/argocd-image-updater-controller -n argocd --since=2m | grep -oE 'msg="(Found|Setting|Committing)[^"]*"' | tail -3
PR=$(gh pr list --state open --json number,headRefName --jq '[.[] | select(.headRefName | startswith("image-updater-"))][0].number')
gh pr diff "$PR" | grep '^[-+] '
gh pr merge "$PR" --squash --delete-branch && git switch main && git pull --ff-only
argocd app get shop-dev --refresh >/dev/null && sleep 30
kubectl get deploy shop-api -n shop-dev -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
```

   `Found 3 tags in registry` (`3.0.0`, `3.1.0`, `3.2.0`), `Setting new image to ghcr.io/<you>/ob-shop-api:3.2.0`, `Committing 1
   parameter update(s) for application shop-dev`; the pull request changes `tag: "3.1.0"` to `tag: "3.2.0"`; dev runs `3.2.0`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0614/incident.md <<'EOF'
Symptom: <what the updater logged, and what GHCR really had>
Cause:   <why the tag filter matched nothing>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0614/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0614/incident.md <<'EOF'
Symptom: after releasing v3.2.0 no pull request came; the ImageUpdater was READY with no errors, but logged "Found 0 tags in registry" and "no newer version of image found", while GHCR had 3.0.0, 3.1.0 and 3.2.0
Cause:   allowTags was changed to regexp:^v3[.] because the Git tags start with v, but the image workflow strips the v, so image tags are 3.y.z and none matched the filter
Fix:     allowTags back to regexp:^3[.][0-9]+[.][0-9]+$ in Git; the updater found 3 tags, opened a pull request for 3.2.0, I merged it and shop-dev runs ob-shop-api:3.2.0
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0614/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- **SSO for everyone**, local accounts off (`admin.enabled: false`), RBAC by identity-provider **groups** (`g, orbit:shop-team,
  role:shop-developer`); `policy.default: role:readonly` or nothing, depending on how open the company is.
- Pipelines use **project role tokens** (or, better, no token at all: they only commit to Git and let Argo CD pull).
- Image Updater authenticates to GitHub as a **GitHub App** (no person's token, fine-grained by design, tokens that rotate by
  themselves) and, where commits must be signed, signs its commits; private registries use pull secrets.
- Dev and staging update automatically, often **without** a pull request; production is promoted by people.
- Every token has an **expiry** and an owner; leaked tokens are revoked at once (GitHub: Settings → Developer settings; Argo CD:
  `argocd proj role delete-token`).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0614
cat > ~/codekerdos/labs/0614/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0614 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0614/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0614; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
perm() { stat -c %a "$1" 2>/dev/null || stat -f %Lp "$1"; }
can()  { argocd admin settings rbac can "$@" -n argocd 2>/dev/null | tail -1; }
img()  { k get deploy shop-api -n shop-dev -o jsonpath='{.spec.template.spec.containers[0].image}'; }
c_account() { [ "$(k get configmap argocd-cm -n argocd -o jsonpath='{.data.accounts\.ravi}')" = login ] && [ -n "$(k get secret argocd-secret -n argocd -o jsonpath='{.data.accounts\.ravi\.password}')" ] \
              && [ "$(perm "$LABS/secrets/argocd-ravi.txt")" = 600 ] && rawf platform/argocd-rbac-values.yaml | grep -q 'g, ravi, role:shop-developer'; }
c_rbac()    { [ "$(can ravi sync applications shop/shop-dev)" = Yes ] && [ "$(can ravi sync applications shop/shop-prod)" = No ] \
              && [ "$(can ravi get applications shop/shop-prod)" = Yes ] && [ "$(can ravi delete applications shop/shop-dev)" = No ] && [ "$(can ravi get applications default/root)" = No ]; }
c_ravi()    { grep -q 'permission denied: applications, sync, shop/shop-prod, sub: ravi' "$DIR/ravi-denied.txt"; }
c_role()    { k get appproject shop -n argocd -o json | pj '[r["policies"] for r in d["spec"].get("roles",[]) if r["name"]=="ci"][0]' | grep -q 'applications, sync, shop/shop-dev, allow' \
              && rawf gitops/apps/project-shop.yaml | grep -q 'name: ci'; }
c_token()   { grep -qE 'Phase: +Succeeded' "$DIR/ci.txt" && grep -q 'PermissionDenied' "$DIR/ci.txt"; }
c_iu()      { helm list -n argocd -o json 2>/dev/null | pj '[r["chart"]+" "+r["status"] for r in d if r["name"]=="argocd-image-updater"][0]' | grep -qx 'argocd-image-updater-1.5.4 deployed' \
              && [ "$(k get deploy argocd-image-updater-controller -n argocd -o jsonpath='{.status.readyReplicas}')" = 1 ]; }
c_creds()   { [ "$(k get secret git-creds -n argocd -o jsonpath='{.data}' | pj '",".join(sorted(d))')" = password,username ] && ! git -C "$LABS/ob-shop-k8s" grep -qE 'github_pat_|ghp_' HEAD; }
c_cr()      { k get imageupdater shop -n argocd -o json | pj 'd["spec"]["writeBackConfig"]["method"]=="git:secret:git-creds" and "github" in d["spec"]["writeBackConfig"]["gitConfig"]["pullRequest"] and d["spec"]["applicationRefs"][0]["images"][0]["manifestTargets"]["helm"]["tag"]=="api.image.tag"' | grep -qx True \
              && rawf gitops/apps/image-updater-shop.yaml | grep -q 'writeBackTarget: helmvalues:/gitops/envs/dev/values.yaml'; }
c_pr()      { [ "$(g "repos/$GHUSER/ob-shop-k8s/pulls?state=closed&per_page=50" --jq '[.[] | select(.merged_at != null) | select(.head.ref | startswith("image-updater-"))] | length')" -ge 1 ] && img | grep -qE ':3[.][1-9][0-9]*[.][0-9]+$'; }
c_fixit()   { img | grep -q ':3.2.0$' && rawf gitops/envs/dev/values.yaml | grep -q 'tag: "3.2.0"' && rawf gitops/apps/image-updater-shop.yaml | grep -qF 'allowTags: regexp:^3[.][0-9]+[.][0-9]+$'; }
c_incident(){ incident "$DIR/incident.md"; }
c_sso()     { [ "$(k get deploy argocd-dex-server -n argocd -o jsonpath='{.status.readyReplicas}')" = 1 ] && k get configmap argocd-cm -n argocd -o jsonpath='{.data.dex\.config}' | grep -q 'type: github' \
              && [ "$(k get secret argocd-github-sso -n argocd -o jsonpath='{.metadata.labels.app\.kubernetes\.io/part-of}')" = argocd ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Account ravi with its own password (file 600)"    "Step 1" c_account
check 10 core    "RBAC: ravi syncs shop-dev only (5 checks)"        "Step 1: platform/argocd-rbac-values.yaml" c_rbac
check 10 core    "Ravi's prod sync was refused"                     "Step 1: ravi-denied.txt" c_ravi
check 5  core    "Project role ci: sync shop-dev, in Git"           "Step 2" c_role
check 10 core    "CI token: dev synced, prod refused"               "Step 2: ci.txt" c_token
check 10 core    "Image Updater 1.5.4 running"                      "Step 3a" c_iu
check 5  core    "git-creds Secret (no token in the repository)"    "Step 3b" c_creds
check 10 core    "ImageUpdater shop: Helm targets, PRs, write-back" "Step 3c" c_cr
check 10 core    "An image-updater PR merged; dev on 3.1+"          "Step 3d" c_pr
check 10 core    "Fix-it: tag filter fixed, dev runs 3.2.0"         "Fix-it" c_fixit
check 10 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 10 stretch "SSO with GitHub through Dex"                      "Step 4" c_sso
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0614/verify.sh.tmp ~/codekerdos/labs/0614/verify.sh && chmod +x ~/codekerdos/labs/0614/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0614/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0614/verify.sh
```

| Check | Points |
|---|---|
| Account, RBAC rules, refused prod sync | 30 |
| Project role and its token | 15 |
| Image Updater, token Secret, `ImageUpdater`, the merged pull request | 35 |
| Fix-it and `incident.md` | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0614/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0614`
3. The links to the two merged `image-updater-…` pull requests

Never submit anything from `~/codekerdos/labs/secrets/`, the token, or the OAuth client secret.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `account 'ravi' does not exist` | The Helm upgrade didn't include `argocd-rbac-values.yaml` | Run the `helm upgrade` with **both** `-f` files (always, from now on) |
| Ravi sees no Applications at all | `g, ravi, role:shop-developer` missing or misspelt | `kubectl get configmap argocd-rbac-cm -n argocd -o yaml`; test with `argocd admin settings rbac can` |
| `create-token` says `permission denied` | You ran it with Ravi's config | Drop `--config`: tokens are created as admin |
| `ImageUpdater` `READY False` | The CRD isn't installed, or the Application isn't Helm | `kubectl describe imageupdater shop -n argocd`; `argocd app get shop-dev \| grep Helm` |
| Log: `could not get creds` / `authentication required` / `403` on push | Secret missing, wrong key names, or token without **Contents** and **Pull requests** write on this repository | Recreate the token (Step 3b) and `kubectl delete secret git-creds -n argocd` before creating it again |
| Log: `Found N tags` but `no newer version` | The running tag is already the newest allowed | Expected until a newer `3.y.z` image exists |
| No PR, log: `pending spec update` then an error mentioning `pull request` | Token lacks **Pull requests: Read and write** | Edit the token's permissions on GitHub (same token value) |
| `gh run list` shows nothing | The workflow hadn't started yet | Wait a few seconds; `gh run list --workflow image` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. **Keep** Argo CD, the accounts and Image Updater: lab 0615 builds on them and removes everything at its end.
Log Ravi out, and shorten the token's life now that you've seen it work:

```bash
argocd --config ~/codekerdos/labs/secrets/argocd-ravi.config logout port-forward
rm -f ~/codekerdos/labs/secrets/argocd-ravi.config
```

On GitHub, **revoke** the fine-grained token `ob-image-updater` once lab 0615 is done (or let its 7-day expiry do it); if you did the
stretch, delete the OAuth App `ob-argocd-lab` then too.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Argo CD RBAC: `p, subject, resource, action, project/object, effect` and `g, user-or-group, role`; test rules with `argocd admin
  settings rbac can` before anyone relies on them.
- Default to **no access** (`policy.default: ""`); give people roles per project, ideally through SSO groups.
- Pipelines get a **project role** with one permission and a token that **expires**; tokens live in secret stores and variables, never
  in files.
- Image Updater turns new registry tags into **Git changes** (here: pull requests), so automatic updates stay reviewed and traceable.
- Filters must match **image** tags, not Git tags; an over-strict filter fails silently ("no newer version"), so check the log's
  `Found N tags`.
- A fine-grained token is still the right tool for a robot outside GitHub: one repository, minimal permissions, short expiry (better:
  a GitHub App).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- OIDC providers other than GitHub (Okta, Entra ID, Google) and group claims
- Argo CD API keys for local accounts (`apiKey`), and the Argo CD audit log
- Image Updater with private registries, digest and calver strategies, commit signing, webhooks from the registry
- GitHub App credentials for Image Updater

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Argo CD RBAC](https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/) · [Local users](https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/) · [Projects: roles and tokens](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/#configuring-rbac-with-projects)
- [SSO with Dex and GitHub](https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/#dex)
- [Argo CD Image Updater](https://argocd-image-updater.readthedocs.io/en/stable/) · [Update methods (Git, pull requests)](https://argocd-image-updater.readthedocs.io/en/stable/basics/update-methods/) · [Update strategies](https://argocd-image-updater.readthedocs.io/en/stable/basics/update-strategies/)
- [Fine-grained personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0615 — Progressive Delivery: Argo Rollouts Canary With Prometheus Analysis](0615-argo-rollouts-canary-analysis.md)
