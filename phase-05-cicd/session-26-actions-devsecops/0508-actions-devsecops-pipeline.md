# 0508 — A Secure DevSecOps Pipeline in GitHub Actions

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 5 · CI/CD Pipelines | 26 · DevSecOps with GitHub Actions | ⭐ Core 75 min · 🚀 Stretch 10 min | 🟢 Free: Actions, code scanning, GHCR and kind on a public repository; SonarQube Cloud and Snyk free plans | GitHub Actions, gitleaks, SonarQube Cloud, Snyk, Trivy, Docker, kind, GHCR, SARIF |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In labs 0504–0505 Jenkins ran four security tools as gates. Today the **same tools, with the same commands and thresholds**, run in
GitHub Actions on every pull request, report their findings into GitHub's **Security** tab, and only a change that passes every
gate can merge and produce an image in the registry.

| Gate | Tool | Same as Jenkins? | Extra in Actions |
|---|---|---|---|
| Secrets | gitleaks 8.30.1 (checksum-verified) | ✅ `gitleaks git --redact` | Findings in **Security → Code scanning** (SARIF) |
| SAST + quality gate | SonarQube Cloud | ✅ same project, same quality gate | **Pull request analysis**: the gate judges only the PR's new code, and comments on the PR |
| SCA | Snyk | ✅ `snyk test … --severity-threshold=high` | SARIF into code scanning |
| Dockerfile + Kubernetes config | Trivy 0.75.0 `trivy config` | ✅ | Also checks the new Kubernetes manifest |
| Image | Trivy `trivy image`, SBOM, smoke test | ✅ | A throwaway **kind** cluster deploys the image; push to **GHCR** only from `main` |

| Word | Meaning |
|---|---|
| **SARIF** | A standard JSON format for scanner findings; GitHub shows SARIF files as **code scanning alerts** on the exact line |
| **GHCR** | GitHub Container Registry, `ghcr.io/<owner>/<repo>`: images next to the code, pushed with `GITHUB_TOKEN` |
| **kind** | "Kubernetes in Docker": a full Kubernetes cluster inside the runner, created and destroyed in about a minute |
| **Pin by SHA** | `uses: owner/action@<40-character commit>`: a tag can be moved (the Trivy attack did exactly that), a commit can't |

> 💡 **Analogy:** Jenkins and GitHub Actions are two **factories** in different cities. Today the second factory gets the **same
> inspection stations, the same checklists and the same pass marks**, so a part (a release) is equally trustworthy whichever
> factory made it.

![The devsecops workflow: on a pull request or a push to main, three jobs run in parallel, secrets with gitleaks, sast with SonarQube Cloud's quality gate, sca with Snyk, each uploading SARIF to code scanning; the image job needs all three and runs Trivy config on the Dockerfile and Kubernetes manifest, builds, scans with Trivy, writes an SBOM, smoke-tests the container read-only, deploys it to a kind cluster, and only on main pushes to GHCR; devsecops-passed sums up every job and is required by the ruleset](images/0508-actions-devsecops.svg)

### Your scenario

> 🎫 **Ticket OB-5081 · from security:** "Jenkins has gates now, but most of the team's changes arrive as pull requests on GitHub.
> Put the **same** checks there, make them required to merge, put the findings where developers see them, and let only a clean,
> scanned image into our registry."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Run gitleaks, SonarQube Cloud, Snyk and Trivy as parallel gate jobs in GitHub Actions, with the same thresholds as Jenkins
- Install security tools in CI safely: pinned versions, verified checksums, no mutable tags
- Upload findings as SARIF to GitHub code scanning
- Use SonarQube Cloud pull-request analysis as a merge gate
- Build, scan, smoke-test and deploy an image to a kind cluster, and push to GHCR only after every gate
- Write a hardened Kubernetes manifest that passes Trivy's checks
- Require the security summary check in the branch ruleset

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0504](../session-24-jenkins-devsecops/0504-jenkins-security-gates.md) and [0505](../session-24-jenkins-devsecops/0505-jenkins-container-security.md) | `sonar-project.properties`, `Dockerfile` and `requirements.txt` on `main`; SonarQube Cloud and Snyk accounts |
| [0506](../session-25-github-actions/0506-github-actions-workflows.md) and [0507](../session-25-github-actions/0507-secrets-environments-releases.md) | The `main-needs-green-ci` ruleset, auto-merge, read-only `GITHUB_TOKEN` |

> 🧭 Jenkins isn't needed today. Everything runs on GitHub's runners.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0508
cat > ~/codekerdos/labs/0508/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0508 — Start here. Checks GitHub and the files from labs 0504–0507, clones ob-deals-api, and writes env.sh and the updated
# ruleset. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0508"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
REPO="$GHUSER/ob-deals-api"
gh repo view "$REPO" --json name >/dev/null 2>&1 || { echo "  ✖ $REPO not found → lab 0501, Step 0"; exit 1; }
for f in sonar-project.properties Dockerfile requirements.txt .github/workflows/ci.yml; do
  gh api "repos/$REPO/contents/$f" --jq .name >/dev/null 2>&1 || { echo "  ✖ $f is not on main → labs 0504–0506"; exit 1; }
done
RID=$(gh api "repos/$REPO/rulesets" --jq '.[] | select(.name == "main-needs-green-ci") | .id')
[ -n "$RID" ] || { echo "  ✖ ruleset main-needs-green-ci not found → lab 0506, Step 3"; exit 1; }
ok "files from labs 0504–0507 are on main; ruleset $RID found"
if [ -d ob-deals-api/.git ]; then git -C ob-deals-api switch -q main && git -C ob-deals-api pull -q --ff-only && ok "ob-deals-api updated"
else gh repo clone "$REPO" ob-deals-api -- -q && ok "cloned $REPO"; fi
OWNER=$(printf '%s' "$GHUSER" | tr '[:upper:]' '[:lower:]')
echo "export REPO=$REPO GHUSER=$GHUSER OWNER=$OWNER RID=$RID" > env.sh
cat > ruleset-devsecops.json <<'EOF'
{
  "name": "main-needs-green-ci",
  "target": "branch",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] } },
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" },
    { "type": "pull_request",
      "parameters": {
        "required_approving_review_count": 0,
        "dismiss_stale_reviews_on_push": true,
        "require_code_owner_review": false,
        "require_last_push_approval": false,
        "required_review_thread_resolution": false
      }
    },
    { "type": "required_status_checks",
      "parameters": {
        "strict_required_status_checks_policy": false,
        "required_status_checks": [ { "context": "ci-passed" }, { "context": "devsecops-passed" } ]
      }
    }
  ],
  "bypass_actors": []
}
EOF
ok "env.sh, ruleset-devsecops.json"
echo "READY — run: source ~/codekerdos/labs/0508/env.sh && cd ~/codekerdos/labs/0508/ob-deals-api"
START_SH
mv ~/codekerdos/labs/0508/start-lab.sh.tmp ~/codekerdos/labs/0508/start-lab.sh && chmod +x ~/codekerdos/labs/0508/start-lab.sh && ~/codekerdos/labs/0508/start-lab.sh
```

</details>

✅ **Checkpoint:** `files from labs 0504–0507 are on main; ruleset <id> found` and `READY`.

> 🔁 **New terminal?** Always start with `source ~/codekerdos/labs/0508/env.sh && cd ~/codekerdos/labs/0508/ob-deals-api`.

---

### ⭐ Step 1 — Tokens as Repository Secrets

Create a **separate** SonarQube Cloud token for GitHub Actions (avatar → **My Account → Security** → name `github-actions-ob-deals`
→ **Generate**). One token per system means you can revoke one without breaking the other. Then:

```bash
source ~/codekerdos/labs/0508/env.sh
gh secret set SONAR_TOKEN --repo "$REPO"
gh secret set SNYK_TOKEN --repo "$REPO"
gh secret list --repo "$REPO"
```

Paste the new SonarQube token at the first prompt and your Snyk token (from lab 0504) at the second (typing is hidden).

✅ **Checkpoint:** `SONAR_TOKEN` and `SNYK_TOKEN` in the list, next to `NOTIFY_WEBHOOK`.

---

### ⭐ Step 2 — A Hardened Kubernetes Manifest

The image will be deployed to a throwaway Kubernetes cluster in CI. Kubernetes manifests are configuration too, so they get the
same hardening and the same Trivy check:

```bash
source ~/codekerdos/labs/0508/env.sh && cd ~/codekerdos/labs/0508/ob-deals-api
git switch -c feat/OB-5082-devsecops-workflow
mkdir -p k8s
cat > k8s/deployment.yaml <<'EOF'
# The deals service on Kubernetes, hardened (lab 0508). CI builds the image as ob-deals:ci and loads it into a kind cluster.
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ob-deals
  labels:
    app: ob-deals
spec:
  replicas: 2
  selector:
    matchLabels:
      app: ob-deals
  template:
    metadata:
      labels:
        app: ob-deals
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: web
          image: ob-deals:ci
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 8000
          env:
            - name: APP_VERSION
              value: kind-smoke
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            periodSeconds: 10
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 250m
              memory: 128Mi
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
---
apiVersion: v1
kind: Service
metadata:
  name: ob-deals
spec:
  selector:
    app: ob-deals
  ports:
    - port: 80
      targetPort: 8000
EOF
```

**🔍 The Kubernetes version of the Dockerfile's hardening** (Phase 6 explains Kubernetes properly)

| Setting | Meaning |
|---|---|
| `runAsNonRoot: true`, `runAsUser: 10001` | Kubernetes refuses to start the container as root |
| `readOnlyRootFilesystem: true` | Same as `docker run --read-only` |
| `allowPrivilegeEscalation: false`, `capabilities: drop: ["ALL"]` | Same as `--security-opt no-new-privileges --cap-drop ALL` |
| `seccompProfile: RuntimeDefault` | Blocks dangerous system calls |
| `automountServiceAccountToken: false` | The app gets no Kubernetes API credentials it doesn't need |
| `resources.limits` | A runaway container can't starve the node |
| `readinessProbe` on `/health` | Traffic only reaches pods that answer |

✅ **Checkpoint:** `k8s/deployment.yaml` written on branch `feat/OB-5082-devsecops-workflow`.

---

### ⭐ Step 3 — The DevSecOps Workflow

```bash
source ~/codekerdos/labs/0508/env.sh && cd ~/codekerdos/labs/0508/ob-deals-api
cat > .github/workflows/devsecops.yml <<'EOF'
name: devsecops
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: devsecops-${{ github.ref }}
  cancel-in-progress: true

env:
  GITLEAKS_VERSION: "8.30.1"
  TRIVY_VERSION: "0.75.0"

jobs:
  secrets:
    name: secrets (gitleaks)
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      security-events: write
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0
      - name: Install gitleaks (pinned, checksum-verified)
        run: |
          cd /tmp
          curl -fsSLO "https://github.com/gitleaks/gitleaks/releases/download/v${GITLEAKS_VERSION}/gitleaks_${GITLEAKS_VERSION}_linux_x64.tar.gz"
          curl -fsSLO "https://github.com/gitleaks/gitleaks/releases/download/v${GITLEAKS_VERSION}/gitleaks_${GITLEAKS_VERSION}_checksums.txt"
          grep " gitleaks_${GITLEAKS_VERSION}_linux_x64.tar.gz\$" "gitleaks_${GITLEAKS_VERSION}_checksums.txt" | sha256sum -c -
          tar -xzf "gitleaks_${GITLEAKS_VERSION}_linux_x64.tar.gz" gitleaks
          sudo install -m 0755 gitleaks /usr/local/bin/gitleaks
      - name: "Gate: no secrets in the history"
        run: gitleaks git --no-banner --redact --verbose --report-format sarif --report-path gitleaks.sarif .
      - name: Findings to code scanning
        if: always() && hashFiles('gitleaks.sarif') != ''
        uses: github/codeql-action/upload-sarif@v4
        with:
          sarif_file: gitleaks.sarif
          category: gitleaks

  sast:
    name: sast (SonarQube Cloud)
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0
      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"
      - name: Tests with coverage
        run: |
          pip install -r requirements-dev.txt
          python -m pytest --junitxml=reports/junit.xml --cov=app --cov-report=xml:reports/coverage.xml
      - name: "Gate: SonarQube Cloud quality gate"
        uses: SonarSource/sonarqube-scan-action@v8
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        with:
          args: -Dsonar.qualitygate.wait=true -Dsonar.qualitygate.timeout=300

  sca:
    name: sca (Snyk)
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      security-events: write
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"
      - name: Install the dependencies into a venv
        run: |
          python -m venv .venv
          .venv/bin/pip install --quiet -r requirements-dev.txt -r requirements.txt
      - name: Install the Snyk CLI (checksum-verified)
        run: |
          cd /tmp
          curl -fsSLO https://downloads.snyk.io/cli/stable/snyk-linux
          curl -fsSLO https://downloads.snyk.io/cli/stable/sha256sums.txt.asc
          grep ' snyk-linux$' sha256sums.txt.asc | sha256sum -c -
          sudo install -m 0755 snyk-linux /usr/local/bin/snyk
      - name: "Gate: no high or critical vulnerable dependencies"
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        run: snyk test --all-projects --exclude=.venv --command=.venv/bin/python --severity-threshold=high --sarif-file-output=snyk.sarif
      - name: Findings to code scanning
        if: always() && hashFiles('snyk.sarif') != ''
        uses: github/codeql-action/upload-sarif@v4
        with:
          sarif_file: snyk.sarif
          category: snyk

  image:
    name: image (Trivy, kind, GHCR)
    needs: [secrets, sast, sca]
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      packages: write
      security-events: write
    steps:
      - uses: actions/checkout@v6
      - name: Install Trivy (pinned, checksum-verified)
        run: |
          cd /tmp
          curl -fsSLO "https://github.com/aquasecurity/trivy/releases/download/v${TRIVY_VERSION}/trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz"
          curl -fsSLO "https://github.com/aquasecurity/trivy/releases/download/v${TRIVY_VERSION}/trivy_${TRIVY_VERSION}_checksums.txt"
          grep " trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz\$" "trivy_${TRIVY_VERSION}_checksums.txt" | sha256sum -c -
          tar -xzf "trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz" trivy
          sudo install -m 0755 trivy /usr/local/bin/trivy
      - name: "Gate: Dockerfile and Kubernetes manifests"
        run: trivy config --severity HIGH,CRITICAL --exit-code 1 .
      - name: Name the image
        run: |
          echo "IMAGE=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"
          echo "TAG=sha-${GITHUB_SHA::7}" >> "$GITHUB_ENV"
      - name: Build
        run: >
          docker build --pull --provenance=false
          --label "org.opencontainers.image.source=https://github.com/$GITHUB_REPOSITORY"
          -t "$IMAGE:$TAG" -t ob-deals:ci .
      - name: Reports (SBOM and full scan for code scanning)
        run: |
          trivy image --format cyclonedx --output sbom.cdx.json "$IMAGE:$TAG"
          trivy image --format sarif --output trivy-image.sarif "$IMAGE:$TAG"
      - name: "Gate: image vulnerabilities and secrets"
        run: trivy image --scanners vuln,secret --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 "$IMAGE:$TAG"
      - name: Image findings to code scanning
        if: always() && hashFiles('trivy-image.sarif') != ''
        uses: github/codeql-action/upload-sarif@v4
        with:
          sarif_file: trivy-image.sarif
          category: trivy-image
      - uses: actions/upload-artifact@v7
        if: always()
        with:
          name: sbom
          path: sbom.cdx.json
      - name: "Gate: smoke test with a hardened runtime"
        run: |
          docker run -d --name smoke -p 8000:8000 --read-only --cap-drop ALL --security-opt no-new-privileges -e APP_VERSION="$TAG" "$IMAGE:$TAG"
          curl -fsS --retry 10 --retry-connrefused --retry-delay 1 http://localhost:8000/health
          test "$(docker exec smoke id -u)" = 10001
          docker rm -f smoke
      - name: "Gate: deploy to a throwaway Kubernetes cluster (kind)"
        run: |
          kind create cluster --name ci --wait 120s
          kind load docker-image ob-deals:ci --name ci
          kubectl apply -f k8s/deployment.yaml
          kubectl rollout status deployment/ob-deals --timeout=120s
          kubectl get pods -o wide
          kubectl port-forward service/ob-deals 8080:80 &
          sleep 3
          curl -fsS http://localhost:8080/health
      - name: Log in to GHCR
        if: github.event_name == 'push'
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Push (only from main, only after every gate)
        if: github.event_name == 'push'
        run: |
          docker tag "$IMAGE:$TAG" "$IMAGE:main"
          docker push "$IMAGE:$TAG"
          docker push "$IMAGE:main"

  devsecops-passed:
    if: always()
    needs: [secrets, sast, sca, image]
    runs-on: ubuntu-24.04
    steps:
      - name: Every gate must have passed
        run: |
          echo "secrets=${{ needs.secrets.result }} sast=${{ needs.sast.result }} sca=${{ needs.sca.result }} image=${{ needs.image.result }}"
          test "${{ needs.secrets.result }}-${{ needs.sast.result }}-${{ needs.sca.result }}-${{ needs.image.result }}" = "success-success-success-success"
EOF
git add k8s/deployment.yaml .github/workflows/devsecops.yml
git commit -m "OB-5082: DevSecOps workflow: gitleaks, SonarQube, Snyk, Trivy, kind, GHCR"
git push -u origin HEAD
gh pr create --fill && gh pr merge --squash --auto
```

**🔍 Design decisions**

| Decision | Why |
|---|---|
| Three scan jobs **in parallel**, `image` `needs` all three | Fast feedback; no image is built from code that failed a gate |
| Tools installed from **pinned releases with checksums**, not `aquasecurity/trivy-action` or `@latest` | The March 2026 Trivy attack moved 76 action tags to malware; a pinned binary with a verified checksum can't change under you |
| `permissions` per job | Only `image` may write packages; only the scanners may write code-scanning results; everything else reads |
| SARIF uploads with `if: always()` | Findings reach the **Security** tab even when (especially when) the gate fails |
| SBOM and full SARIF **before** the gate | Evidence exists for every build; the gate only decides pass or fail |
| `--provenance=false` | A plain single-platform image, which `kind load` imports reliably |
| Push only `if: github.event_name == 'push'` | PRs (including from forks, without secrets) build and test but never publish |
| `devsecops-passed` with `if: always()` | One summary check for the ruleset (the "skipped counts as passed" trap from lab 0506) |

Watch the PR's checks (5–8 minutes the first time):

```bash
source ~/codekerdos/labs/0508/env.sh && cd ~/codekerdos/labs/0508/ob-deals-api
sleep 20
gh pr checks --watch
gh pr view --json state,url --jq '"\(.state) \(.url)"'
```

👀 On the PR: the SonarQube Cloud bot comments with the **quality gate** result for the PR's new code. On the repository:
**Security → Code scanning** shows the tools (`gitleaks`, `snyk`, `trivy-image`) and any alerts.

✅ **Checkpoint:** every check green, including `devsecops-passed`, and the PR `MERGED` (auto-merge).

---

### ⭐ Step 4 — The Registry: Only After Every Gate

The merge to `main` runs the workflow again, and this time `image` pushes. When it's green:

```bash
source ~/codekerdos/labs/0508/env.sh && cd ~/codekerdos/labs/0508/ob-deals-api
git switch main && git pull --ff-only
RUN=$(gh run list --workflow devsecops.yml --branch main --event push --limit 1 --json databaseId --jq '.[0].databaseId')
gh run watch "$RUN" --exit-status
TAG="sha-$(git rev-parse --short=7 HEAD)"; echo "$TAG"
T=$(curl -s "https://ghcr.io/token?scope=repository:$OWNER/ob-deals-api:pull" | python3 -c 'import json,sys; print(json.load(sys.stdin)["token"])')
curl -s -o /dev/null -w "anonymous pull of :$TAG → HTTP %{http_code}\n" -H "Authorization: Bearer $T" \
  -H 'Accept: application/vnd.oci.image.manifest.v1+json, application/vnd.docker.distribution.manifest.v2+json' \
  "https://ghcr.io/v2/$OWNER/ob-deals-api/manifests/$TAG"
```

If the last line says `HTTP 401` or `403`, the package is private. Make it public (the production server in lab 0510 pulls it
without a password): `https://github.com/users/<you>/packages/container/ob-deals-api/settings` → **Danger Zone → Change
visibility → Public**. Then run the `curl` lines again.

**🔍 Why anonymous?** A public image needs no registry credentials on the server: one less secret to store. That's only acceptable
because the image contains **no secrets** (gitleaks and Trivy's secret scanner checked) and the code is public anyway.

✅ **Checkpoint:** the push run is green, and `anonymous pull of :sha-… → HTTP 200`. Your repository page shows **Packages: 1**.

---

### ⭐ Step 5 — Make the Security Gate Required

```bash
source ~/codekerdos/labs/0508/env.sh && cd ~/codekerdos/labs/0508
gh api -X PUT "repos/$REPO/rulesets/$RID" --input ruleset-devsecops.json --jq '"\(.name) \(.enforcement)"'
gh api "repos/$REPO/rules/branches/main" --jq '.[] | select(.type == "required_status_checks") | .parameters.required_status_checks[].context'
```

✅ **Checkpoint:** `main-needs-green-ci active`, then `ci-passed` and `devsecops-passed`.

---

### 🚀 Step 6 — Pin Actions by Commit SHA  ·  *stretch*

Tags can be moved; commits can't. Replace `actions/checkout@v6` with its commit SHA, keeping the version as a comment:

```bash
source ~/codekerdos/labs/0508/env.sh && cd ~/codekerdos/labs/0508/ob-deals-api
git switch -c chore/OB-5083-pin-actions
SHA=$(gh api repos/actions/checkout/commits/v6 --jq .sha); echo "actions/checkout v6 = $SHA"
sed -i "s|uses: actions/checkout@v6\$|uses: actions/checkout@$SHA # v6|" .github/workflows/devsecops.yml
grep -n 'actions/checkout' .github/workflows/devsecops.yml
git commit -am "OB-5083: pin actions/checkout by commit SHA" && git push -u origin HEAD
gh pr create --fill && gh pr merge --squash --auto
```

✅ **Checkpoint:** every `actions/checkout` line ends with `@<40 hex characters> # v6`, and the PR merges green. (Dependabot can
keep SHA pins up to date.)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The Coupon PR Is Blocked"  ·  ~15 min

> 🎫 **Incident OB-5085 · from Asha:** "My festive coupon codes PR is red on `sast (SonarQube Cloud)` and can't merge. The code
> works, I tried it! Can you see what Sonar wants?"

Create the problem (Asha's branch and PR):

```bash
source ~/codekerdos/labs/0508/env.sh
T=$(mktemp -d) && gh repo clone "$REPO" "$T/asha" -- -q && cd "$T/asha"
git switch -q -c feat/OB-5085-coupons
cat > app/coupons.py <<'EOF'
"""Festive sale coupon codes (OB-5085)."""
import random
import string

ALPHABET = string.ascii_uppercase + string.digits
PREFIX = "OB"
EXTRA_FOR_LUCKY = 5


def new_code(length=8):
    """A new coupon code like OB-7KQ2M9XA."""
    return PREFIX + "-" + "".join(random.choice(ALPHABET) for _ in range(length))


def new_codes(count, length=8):
    """`count` different coupon codes, sorted."""
    codes = set()
    while len(codes) < count:
        codes.add(new_code(length))
    return sorted(codes)


def is_valid(code):
    """True if the code has the right shape: OB- and at least six letters or digits."""
    if not code.startswith(PREFIX + "-"):
        return False
    body = code[len(PREFIX) + 1:]
    if len(body) < 6:
        return False
    return all(ch in ALPHABET for ch in body)


def discount_for(code, base_discount=10):
    """Valid codes give the base discount; codes ending in 7 give a little extra."""
    if not is_valid(code):
        return 0
    if code.endswith("7"):
        return base_discount + EXTRA_FOR_LUCKY
    return base_discount


def describe(code):
    """A short sentence for the checkout page."""
    pct = discount_for(code)
    if pct == 0:
        return "This code isn't valid."
    if pct > 10:
        return f"Lucky code! {pct}% off."
    return f"{pct}% off with {code}."
EOF
git add app/coupons.py
GIT_AUTHOR_NAME="Asha Verma" GIT_AUTHOR_EMAIL="asha@orbitbazaar.example" GIT_COMMITTER_NAME="Asha Verma" \
  GIT_COMMITTER_EMAIL="asha@orbitbazaar.example" git -c commit.gpgsign=false commit -qm "OB-5085: festive coupon codes"
git push -q -u origin HEAD
gh pr create --title "OB-5085: festive coupon codes" --body "Coupon codes for the festive sale. — Asha" --head feat/OB-5085-coupons
cd ~ && rm -rf "$T"
```

Wait for the checks (about 5 minutes), then investigate:

```bash
source ~/codekerdos/labs/0508/env.sh
gh pr checks feat/OB-5085-coupons
R=$(gh run list --branch feat/OB-5085-coupons --workflow devsecops.yml --limit 1 --json databaseId --jq '.[0].databaseId')
gh run view "$R" --log-failed | grep -iE 'QUALITY GATE|EXECUTION FAILURE|View details' | head -5
gh pr view feat/OB-5085-coupons --comments | grep -iE 'quality gate|hotspot|coverage|failed' | head -10
```

1. Which job failed, and what does the SonarQube Cloud comment on the PR list as failed conditions?
2. Open the details link. Why is `random.choice` a problem **for coupon codes** specifically? Why does coverage matter here?
3. Fix Asha's branch so the quality gate passes, and merge it.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `sast (SonarQube Cloud)` failed (`QUALITY GATE STATUS: FAILED`), so `image` was skipped and `devsecops-passed` failed: the
   ruleset blocks the merge. The PR comment lists the failed conditions on **new code**: **Security Hotspots Reviewed** below 100%
   (one hotspot: *"Make sure that using this pseudorandom number generator is safe here"*) and **Coverage** below 80% (the new
   module has no tests).
2. Python's `random` module is predictable: with enough observed codes, someone can work out its internal state and **predict
   the next coupon codes**, then redeem discounts they were never given. Anything used as a secret (tokens, codes, passwords)
   needs the `secrets` module (cryptographically secure). Coverage matters because code nobody tested is code nobody knows
   works: the gate asks for tests with every new piece of code.
3. Use `secrets.choice`, and add tests that cover the module:

```bash
source ~/codekerdos/labs/0508/env.sh && cd ~/codekerdos/labs/0508/ob-deals-api
git fetch -q origin && git switch feat/OB-5085-coupons
sed -i 's/^import random$/import secrets/; s/random\.choice(ALPHABET)/secrets.choice(ALPHABET)/' app/coupons.py
grep -n 'secrets' app/coupons.py
cat > tests/test_coupons.py <<'EOF'
import unittest

from app.coupons import describe, discount_for, is_valid, new_code, new_codes


class CouponTest(unittest.TestCase):
    def test_new_code_shape(self):
        code = new_code()
        self.assertTrue(code.startswith("OB-"))
        self.assertEqual(len(code), 11)
        self.assertTrue(is_valid(code))

    def test_new_codes_are_different(self):
        self.assertEqual(len(new_codes(20)), 20)

    def test_invalid_codes(self):
        self.assertFalse(is_valid("XX-ABCDEFGH"))
        self.assertFalse(is_valid("OB-ABC"))
        self.assertFalse(is_valid("OB-abc!efgh"))

    def test_discounts(self):
        self.assertEqual(discount_for("OB-ABCDEFGH"), 10)
        self.assertEqual(discount_for("OB-ABCDEFG7"), 15)
        self.assertEqual(discount_for("nope"), 0)

    def test_descriptions(self):
        self.assertIn("isn't valid", describe("nope"))
        self.assertIn("Lucky", describe("OB-ABCDEFG7"))
        self.assertIn("10% off", describe("OB-ABCDEFGH"))
EOF
python3 -m unittest discover -s tests -q 2>&1 | tail -1
git add app/coupons.py tests/test_coupons.py
git commit -m "OB-5085: coupon codes from the secrets module, with tests"
git push
sleep 20
gh pr checks feat/OB-5085-coupons --watch
gh pr merge feat/OB-5085-coupons --squash --auto
```

   The new run: `QUALITY GATE STATUS: PASSED`, every check green, and the PR merges. (In SonarQube Cloud the hotspot disappears
   because the code no longer uses `random`; marking it "Safe" without changing the code would be wrong here.)

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0508/incident.md <<'EOF'
Symptom: <which check failed, and which conditions SonarQube listed>
Cause:   <what in Asha's code triggered them, and why it matters>
Fix:     <what you changed, and the proof>
EOF
vim ~/codekerdos/labs/0508/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix and merge first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0508/incident.md <<'EOF'
Symptom: PR OB-5085 was blocked: sast (SonarQube Cloud) failed with QUALITY GATE STATUS: FAILED (security hotspot not reviewed, coverage on new code below 80%), so image was skipped and devsecops-passed failed
Cause:   coupon codes were generated with random.choice (predictable, so codes can be guessed) and the new module had no tests
Fix:     switched to secrets.choice and added tests/test_coupons.py; the next run passed the quality gate, every check went green and the PR was squash-merged
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0508/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- The scan jobs live in a **reusable workflow** owned by the security team; every repository calls it, so thresholds change in one
  place.
- Every third-party action is pinned by SHA, allowed by an organization policy list, and updated by Dependabot.
- Images are **signed** after the gates (cosign, keyless with OIDC) and carry the SBOM as an **attestation**; clusters admit only
  signed images.
- GitHub's own **CodeQL** (SAST), **Dependabot alerts** (SCA) and **secret scanning with push protection** run alongside or instead
  of third-party tools.
- Findings have owners and deadlines (critical in days, high in weeks), tracked from the Security tab.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0508
cat > ~/codekerdos/labs/0508/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0508 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0508/verify-result.txt for submission.
# Read-only: it reads your Git repositories and your GitHub account through the GitHub API; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0508; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
REPO="$GHUSER/ob-deals-api"; OWNER=$(printf '%s' "$GHUSER" | tr '[:upper:]' '[:lower:]')
WF() { raw "$REPO" .github/workflows/devsecops.yml; }
SKEY() { raw "$REPO" sonar-project.properties | sed -n 's/^sonar.projectKey=//p' | tr -d '\r'; }
lastds() { g "repos/$REPO/actions/workflows/devsecops.yml/runs?branch=main&event=push&per_page=1" --jq '.workflow_runs[0] | "\(.head_sha) \(.conclusion)"'; }
c_secrets()  { S=$(g "repos/$REPO/actions/secrets" --jq '.secrets[].name'); printf '%s' "$S" | grep -qx SONAR_TOKEN && printf '%s' "$S" | grep -qx SNYK_TOKEN; }
c_wf()       { F=$(WF); for w in 'gitleaks git' 'sonarqube-scan-action@' 'sonar.qualitygate.wait=true' 'snyk test' 'trivy config' 'trivy image' '--exit-code 1' 'kind create cluster' 'upload-sarif@' 'sha256sum -c' 'devsecops-passed'; do printf '%s' "$F" | grep -qF -- "$w" || return 1; done
               ! printf '%s' "$F" | grep -q 'trivy-action' && [ "$(printf '%s' "$F" | grep -c 'packages: write')" -eq 1 ]; }
c_k8s()      { K=$(raw "$REPO" k8s/deployment.yaml); for w in 'runAsNonRoot: true' 'readOnlyRootFilesystem: true' 'allowPrivilegeEscalation: false' 'drop: \["ALL"\]'; do printf '%s' "$K" | grep -q "$w" || return 1; done; }
c_run()      { set -- $(lastds); [ "${2:-}" = success ]; }
c_ghcr()     { set -- $(lastds); T=$(curl -fsS "https://ghcr.io/token?scope=repository:$OWNER/ob-deals-api:pull" | pj 'd["token"]'); [ -n "$T" ] \
               && curl -fsS -o /dev/null -H "Authorization: Bearer $T" -H 'Accept: application/vnd.oci.image.manifest.v1+json, application/vnd.docker.distribution.manifest.v2+json' "https://ghcr.io/v2/$OWNER/ob-deals-api/manifests/sha-${1:0:7}"; }
c_sarif()    { C=$(g "repos/$REPO/code-scanning/analyses?per_page=50" --jq '.[].category'); for c in gitleaks snyk trivy-image; do printf '%s' "$C" | grep -q "$c" || return 1; done; }
c_ruleset()  { g "repos/$REPO/rules/branches/main" --jq '.[] | select(.type == "required_status_checks") | .parameters.required_status_checks[].context' | grep -qx 'devsecops-passed'; }
c_fixit()    { [ -n "$(g "repos/$REPO/pulls?state=closed&per_page=50" --jq '.[] | select(.merged_at != null and (.title | test("OB-5085"))) | .number')" ] \
               && raw "$REPO" app/coupons.py | grep -q 'secrets.choice' && ! raw "$REPO" app/coupons.py | grep -q 'random.choice' && raw "$REPO" tests/test_coupons.py | grep -q 'class' \
               && g "repos/$REPO/actions/runs?branch=feat/OB-5085-coupons&per_page=30" --jq '[.workflow_runs[] | select(.name == "devsecops") | .conclusion] | join(" ")' | grep -q failure; }
c_gate()     { K=$(SKEY); [ -n "$K" ] && [ "$(curl -fsS --max-time 10 "https://sonarcloud.io/api/qualitygates/project_status?projectKey=$K" | pj 'd["projectStatus"]["status"]')" = OK ]; }
c_incident() { incident "$DIR/incident.md"; }
c_pinned()   { F=$(WF); printf '%s' "$F" | grep -qE 'actions/checkout@[0-9a-f]{40}' && ! printf '%s' "$F" | grep -q 'actions/checkout@v'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "SONAR_TOKEN and SNYK_TOKEN secrets set"          "Step 1" c_secrets
check 15 core    "devsecops.yml: 4 tools, verified, SARIF, gate"   "Step 3" c_wf
check 5  core    "k8s manifest hardened"                           "Step 2" c_k8s
check 15 core    "Latest devsecops run on main: green"             "Steps 3–4" c_run
check 10 core    "Image for main's HEAD pullable anonymously"      "Step 4: package visibility Public" c_ghcr
check 5  core    "gitleaks, snyk, trivy-image in code scanning"    "Step 3: upload-sarif steps" c_sarif
check 10 core    "Ruleset requires devsecops-passed"               "Step 5" c_ruleset
check 10 core    "OB-5085 fixed (secrets + tests) and merged"      "Fix-it" c_fixit
check 10 core    "SonarQube Cloud quality gate: OK"                "Fix-it, then the run on main" c_gate
check 15 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "actions/checkout pinned by commit SHA"           "Step 6" c_pinned
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0508/verify.sh.tmp ~/codekerdos/labs/0508/verify.sh && chmod +x ~/codekerdos/labs/0508/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0508/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0508/verify.sh
```

| Check | Points |
|---|---|
| Secrets, workflow, manifest | 25 |
| Runs, registry, code scanning, ruleset | 40 |
| Fix-it, quality gate and `incident.md` | 35 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0508/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0508`
3. A screenshot of **Security → Code scanning** (tools listed) and the URL of the OB-5085 PR

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `sast`: `You are running CI analysis while Automatic Analysis is enabled` | Automatic Analysis was turned back on | SonarQube Cloud project → **Administration → Analysis Method** → off |
| `sast`: `Project not found` or `Not authorized` | `SONAR_TOKEN` wrong, or a typo in `sonar-project.properties` | New token → `gh secret set SONAR_TOKEN`; compare the keys with the **Information** page |
| `sast`: `Quality Gate check timeout exceeded` | SonarQube Cloud's queue was busy | Re-run the job (`gh run rerun <id> --failed`); it isn't your code |
| `sca`: `Authentication error` | `SNYK_TOKEN` wrong or expired | `gh secret set SNYK_TOKEN` |
| `Resource not accessible by integration` on an upload-sarif step | The job lacks `security-events: write` | Compare the job's `permissions` with the block |
| `image`: `denied: permission_denied: write_package` | The job lacks `packages: write`, or the package belongs to another repository | Check `permissions`; package **Settings → Manage Actions access** → add `ob-deals-api` with Write |
| `image`: `Total: 1 (HIGH: 1 …)` | A fixable CVE in the base or a library | Same as lab 0505: upgrade the library, or re-run (the base gets rebuilt); a real exception goes in `.trivyignore` with an expiry |
| `kind load` fails with `content digest … not found` | The image was built with attestations | Keep `--provenance=false` in the build |
| `invalid reference format: repository name must be lowercase` | `IMAGE` not lowercased | Keep `${GITHUB_REPOSITORY,,}` |
| `devsecops-passed` stays **Expected — Waiting** on old PRs | They were opened before the workflow existed | Push a commit to the PR (or close and reopen it) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep everything: Mini Project 4 (lab 0510) deploys the image this workflow publishes, and runs the same gates.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- The **same** gates, tools, versions and thresholds in every CI system: a release is as safe from Actions as from Jenkins.
- Install security tools from **pinned releases with verified checksums**; pin actions by **SHA**. Mutable tags were the attack path.
- Scan jobs run in parallel; the image job `needs` them; one `devsecops-passed` check goes into the ruleset.
- **SARIF** puts every tool's findings in one place: **Security → Code scanning**.
- SonarQube Cloud on PRs judges **new code**: hotspots reviewed, coverage, no new issues.
- Build, scan, smoke-test, deploy to **kind**, and only then push to **GHCR**, and only from `main`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- CodeQL, Dependabot alerts and GitHub secret scanning push protection settings
- Reusable workflows and organization-wide required workflows
- Image signing (cosign) and SBOM attestations
- DAST against the running app in kind (OWASP ZAP)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Uploading a SARIF file to GitHub](https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/uploading-a-sarif-file-to-github) · [Working with the Container registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [SonarQube Cloud: GitHub Actions](https://docs.sonarsource.com/sonarqube-cloud/analyzing-source-code/ci-based-analysis/github-actions-for-sonarcloud) · [Snyk CLI](https://docs.snyk.io/developer-tools/snyk-cli)
- [Trivy](https://trivy.dev/latest/) · [kind quick start](https://kind.sigs.k8s.io/docs/user/quick-start/)
- [Security hardening for GitHub Actions: pin actions to a full-length commit SHA](https://docs.github.com/en/actions/reference/security/secure-use)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 26 notes](notes-session-26.md) · [Session 26 quiz](quiz-session-26.md)
