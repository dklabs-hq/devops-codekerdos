# 0811 — Trivy in Depth: SBOMs, Secrets, Misconfigurations and the Cluster

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 8 · Monitoring, Logging & Security | 51 · Security scanning and AWS security services | ⭐ Core 60 min (5 of them waiting for CI) · 🚀 Stretch 10 min | 🟢 Nothing extra | Trivy 0.76.2 (image, fs, config, sbom, k8s), CycloneDX, GitHub Actions, GitHub code scanning (SARIF) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

You've scanned with Trivy since Phase 5, mostly as a pass/fail step. Today you use it the way a security team does: to know **what
you ship** (an SBOM), to find secrets and insecure settings **before** they're merged, to see what's **running** in the cluster, and
to manage accepted risks so the gate stays meaningful.

| Scan | Command | Finds | When |
|---|---|---|---|
| Image | `trivy image` | CVEs in OS packages and libraries, secrets baked into layers | Before push; and nightly, since new CVEs appear in old images |
| SBOM | `trivy image --format cyclonedx`, then `trivy sbom` | The full list of components; re-scan it later without the image | At release; attach it to the release |
| Repository | `trivy fs --config trivy.yaml .` | Vulnerable dependencies (`requirements.txt`), secrets, misconfigurations in Dockerfile and chart | Every pull request |
| Chart | `trivy config --helm-values …` | Kubernetes misconfigurations in the **rendered** chart | Every pull request |
| Cluster | `trivy k8s` | Vulnerabilities and misconfigurations of what actually runs | Regularly; after incidents |
| Licences | `--scanners license` | Licences of every component (GPL in a product you sell?) | At release |

```text
 pull request ── security.yml: trivy fs (vuln, secret, misconfig) ── SARIF ──► Code scanning tab
                                         └── gate: HIGH/CRITICAL, fixable ──► ✗ blocks the merge
 tag v4.1.1 ──── image.yml: build ─► trivy image gate (CRITICAL) ─► SBOM ─► push ─► GitHub release + sbom.cdx.json
 cluster ─────── trivy k8s --include-namespaces shop ─► what really runs (api, nginx, postgres)
 risk register ─ .trivyignore.yaml: id + statement + expired_at ─► reported again after the date
```

![Trivy across the life cycle: pull requests run a repository scan for dependencies, secrets and misconfigurations that uploads SARIF to GitHub code scanning and fails on fixable HIGH or CRITICAL findings; tags build the image, gate it on fixable CRITICAL vulnerabilities, generate a CycloneDX SBOM, push only after the gate and attach the SBOM to the GitHub release; trivy k8s scans the workloads running in the shop namespace; accepted risks live in .trivyignore.yaml with a statement and an expiry date](images/0811-trivy-deep.svg)

### Your scenario

> 🎫 **Ticket OB-8091 · from Meera:** "Our biggest customer's security questionnaire asks: do you have an SBOM per release, do you
> scan for secrets and misconfigurations before merge, what runs in production and with which CVEs, and how do you track
> accepted risks? I want 'yes' to all four, with evidence."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Read an image scan: OS vs library findings, severity, fixed version, `ignore-unfixed`
- Generate, inspect and re-scan a CycloneDX SBOM; attach it to a release
- Scan a repository and a rendered Helm chart for secrets and misconfigurations
- Scan the running workloads of a namespace with `trivy k8s`
- Record accepted risks with a statement and an expiry date
- Run Trivy in CI as a gate and as a report (SARIF), and spot a gate that doesn't gate

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Lab 0809 | `ghcr.io/<you>/ob-shop-api:4.1.0` exists and the shop runs it |
| Your repository is public | Code scanning (SARIF upload) is free for public repositories |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

The block installs Trivy 0.76.2 into `~/.local/bin` (checksum-verified; it replaces the 0.75.0 from Phase 7) and puts the
repository's Trivy settings and the two workflows into `ob-shop-k8s`.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0811
cat > ~/codekerdos/labs/0811/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0811 — Start here. Trivy 0.76.2 (checksum-verified) into ~/.local/bin; trivy.yaml, .trivyignore.yaml and the workflows
# security.yml + image.yml (scan before push, SBOM release) into ob-shop-k8s. Existing files are kept, except image.yml,
# which this lab upgrades. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0811"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
LABS="$HOME/codekerdos/labs"
[ -f "$LABS/k8s.env" ] || { echo "  ✖ $LABS/k8s.env not found → lab 0801, Step 0"; exit 1; }
. "$LABS/k8s.env"
command -v kubectl >/dev/null 2>&1 || { echo "  ✖ kubectl not found → lab 0801, Step 0"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "  ✖ kubectl can't reach the cluster → run ~/codekerdos/labs/k8s-login.sh (k8s-myip.sh if your IP changed)"; exit 1; }
ok "cluster reachable: $(kubectl get nodes --no-headers 2>/dev/null | grep -c ' Ready ') nodes Ready ($(kubectl version -o json 2>/dev/null | python3 -c 'import json,sys; print(json.load(sys.stdin)["serverVersion"]["gitVersion"])' 2>/dev/null))"
OWNER=$(echo "$GHUSER" | tr '[:upper:]' '[:lower:]'); IMG="ghcr.io/$OWNER/ob-shop-api"
R="$LABS/ob-shop-k8s"
if [ -d "$R/.git" ]; then git -C "$R" switch -q main && git -C "$R" pull -q --ff-only && ok "ob-shop-k8s updated"
else gh repo clone "$GHUSER/ob-shop-k8s" "$R" -- -q && ok "cloned $GHUSER/ob-shop-k8s"; fi
TRV=0.76.2; PKG="trivy_${TRV}_Linux-64bit.tar.gz"
mkdir -p "$HOME/.local/bin"
if [ "$("$HOME/.local/bin/trivy" --version 2>/dev/null | head -1)" = "Version: $TRV" ]; then ok "Trivy $TRV already installed"
else
  T=$(mktemp -d); B="https://github.com/aquasecurity/trivy/releases/download/v$TRV"
  curl -fsSLo "$T/$PKG" "$B/$PKG" && curl -fsSLo "$T/checksums.txt" "$B/trivy_${TRV}_checksums.txt"
  EXP=$(grep " $PKG\$" "$T/checksums.txt" | cut -d' ' -f1); GOT=$(sha256sum "$T/$PKG" | cut -d' ' -f1)
  [ -n "$EXP" ] && [ "$EXP" = "$GOT" ] || { echo "  ✖ checksum mismatch for $PKG: stop and tell the trainer"; exit 1; }
  tar -xzf "$T/$PKG" -C "$HOME/.local/bin" trivy && rm -rf "$T"
  ok "installed $("$HOME/.local/bin/trivy" --version | head -1) (checksum matches)"
fi
command -v trivy | grep -q "$HOME/.local/bin" || echo "  ⚠ another trivy comes first in PATH: $(command -v trivy)"
cd "$R"; mkdir -p .github/workflows security
[ -f trivy.yaml ] || cat > trivy.yaml <<'EOF'
# Trivy settings for ob-shop-k8s (lab 0811): every trivy command in this folder reads them (trivy <cmd> --config trivy.yaml)
severity:
  - CRITICAL
  - HIGH
exit-code: 1                       # a finding at these severities fails the command: that's what makes it a gate
scan:
  scanners:
    - vuln
    - secret
    - misconfig
  skip-dirs:
    - observability/tests/.gen
vulnerability:
  ignore-unfixed: true             # nothing to upgrade to yet: track it, don't block on it
ignorefile: .trivyignore.yaml      # accepted risks, each with a reason and an expiry date
EOF
[ -f .trivyignore.yaml ] || cat > .trivyignore.yaml <<'EOF'
# Accepted risks for ob-shop-k8s (lab 0811). Every entry needs a statement (why) and expired_at (when we look again):
# after that date Trivy reports the finding again, so nothing is ignored forever.
vulnerabilities: []
misconfigurations: []
secrets: []
EOF
[ -f .github/workflows/security.yml ] || cat > .github/workflows/security.yml <<'EOF'
name: security
on:
  pull_request:
  push:
    branches: [main]
  schedule:
    - cron: "23 3 * * 1"           # every Monday: new CVEs appear in code that didn't change
  workflow_dispatch:
permissions:
  contents: read
concurrency:
  group: security-${{ github.ref }}
  cancel-in-progress: true
jobs:
  trivy:
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      security-events: write       # upload results to the repository's Code scanning tab
    env:
      TRIVY_VERSION: "0.76.2"
    steps:
      - uses: actions/checkout@v6
      - name: Install Trivy (pinned, checksum-verified)
        run: |
          curl -fsSLO "https://github.com/aquasecurity/trivy/releases/download/v${TRIVY_VERSION}/trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz"
          curl -fsSLO "https://github.com/aquasecurity/trivy/releases/download/v${TRIVY_VERSION}/trivy_${TRIVY_VERSION}_checksums.txt"
          grep " trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz\$" "trivy_${TRIVY_VERSION}_checksums.txt" | sha256sum -c -
          tar -xzf "trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz" trivy
          sudo install -m 0755 trivy /usr/local/bin/trivy
      - name: Report everything to Code scanning (never fails)
        run: trivy fs --config trivy.yaml --exit-code 0 --format sarif --output trivy-fs.sarif .
      - name: Upload the SARIF report
        if: always()
        uses: github/codeql-action/upload-sarif@v4
        with:
          sarif_file: trivy-fs.sarif
          category: trivy-fs
      - name: Gate - fail on HIGH or CRITICAL (dependencies, secrets, Dockerfile, chart)
        run: trivy fs --config trivy.yaml .
EOF
cat > .github/workflows/image.yml <<'EOF'
name: image
on:
  push:
    tags: ["v*"]
  workflow_dispatch:
permissions:
  contents: read
jobs:
  build:
    runs-on: ubuntu-24.04
    permissions:
      contents: write              # create the GitHub release that carries the SBOM
      packages: write
    env:
      TRIVY_VERSION: "0.76.2"
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v6
        with:
          python-version: "3.14"     # the same Python as the image
      - name: Run the tests (with the app's requirements, so the tracing tests run too)
        run: |
          python -m pip install --quiet -r api/requirements.txt
          python -m unittest discover -s tests -v
      - name: Work out the image name and version
        id: meta
        run: |
          OWNER="${GITHUB_REPOSITORY_OWNER,,}"
          VERSION="${GITHUB_REF_NAME#v}"
          [ "$GITHUB_REF_TYPE" = tag ] || VERSION="0.0.0-${GITHUB_SHA::7}"
          echo "image=ghcr.io/$OWNER/ob-shop-api" >> "$GITHUB_OUTPUT"
          echo "version=$VERSION" >> "$GITHUB_OUTPUT"
      - uses: docker/setup-buildx-action@v4
      - name: Build (not pushed yet)
        uses: docker/build-push-action@v7
        with:
          context: .
          load: true
          build-args: APP_VERSION=${{ steps.meta.outputs.version }}
          tags: ${{ steps.meta.outputs.image }}:${{ steps.meta.outputs.version }}
      - name: Install Trivy (pinned, checksum-verified)
        run: |
          curl -fsSLO "https://github.com/aquasecurity/trivy/releases/download/v${TRIVY_VERSION}/trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz"
          curl -fsSLO "https://github.com/aquasecurity/trivy/releases/download/v${TRIVY_VERSION}/trivy_${TRIVY_VERSION}_checksums.txt"
          grep " trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz\$" "trivy_${TRIVY_VERSION}_checksums.txt" | sha256sum -c -
          tar -xzf "trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz" trivy
          sudo install -m 0755 trivy /usr/local/bin/trivy
      - name: Gate - no fixable CRITICAL vulnerability may be published
        run: trivy image --severity CRITICAL --ignore-unfixed --exit-code 1 --ignorefile .trivyignore.yaml "${{ steps.meta.outputs.image }}:${{ steps.meta.outputs.version }}"
      - name: SBOM (CycloneDX)
        run: trivy image --format cyclonedx --output sbom.cdx.json "${{ steps.meta.outputs.image }}:${{ steps.meta.outputs.version }}"
      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Push (only after the gate passed)
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          build-args: APP_VERSION=${{ steps.meta.outputs.version }}
          tags: ${{ steps.meta.outputs.image }}:${{ steps.meta.outputs.version }}
      - name: Release with the SBOM attached
        if: github.ref_type == 'tag'
        env:
          GH_TOKEN: ${{ github.token }}
        run: gh release create "$GITHUB_REF_NAME" sbom.cdx.json --title "$GITHUB_REF_NAME" --notes "ob-shop-api ${{ steps.meta.outputs.version }} · SBOM (CycloneDX) attached"
EOF
ok "trivy.yaml, .trivyignore.yaml, security.yml, image.yml (new: gate before push, SBOM release)"
trivy image --download-db-only --quiet && ok "vulnerability database downloaded"
echo "READY — next: Step 1"
START_SH
mv ~/codekerdos/labs/0811/start-lab.sh.tmp ~/codekerdos/labs/0811/start-lab.sh && chmod +x ~/codekerdos/labs/0811/start-lab.sh && ~/codekerdos/labs/0811/start-lab.sh
```

</details>

✅ **Checkpoint:** `Trivy 0.76.2` installed (checksum matches), the files line, `vulnerability database downloaded`, `READY`.

---

### ⭐ Step 1 — Read an Image Scan Properly

```bash
source ~/codekerdos/labs/p8-env.sh
cd ~/codekerdos/labs/0811
trivy image --scanners vuln,secret "$IMG:4.1.0" 2>/dev/null | head -40
trivy image --scanners vuln --format json --output scan-4.1.0.json "$IMG:4.1.0"
python3 - <<'EOF'
import json, collections
d = json.load(open("scan-4.1.0.json"))
for r in d.get("Results", []):
    v = r.get("Vulnerabilities") or []
    c = collections.Counter(x["Severity"] for x in v)
    fixable = sum(1 for x in v if x.get("FixedVersion"))
    print(f'{r["Target"][:60]:<60} {r["Class"]:<10} total {len(v):>3}  fixable {fixable:>3}  {dict(c)}')
EOF
```

| Column / idea | Means |
|---|---|
| **Target** `… (debian 13.x)` | OS packages from the base image (`python:3.14-slim`) |
| **Target** `Python` | Libraries installed with pip (`psycopg`) |
| **Severity** | From the CVE's score: CRITICAL ≥ 9, HIGH ≥ 7 … but your **exposure** matters too |
| **Fixed Version** empty | No patched package exists yet: `ignore-unfixed` keeps these out of the gate (you can't act on them) |
| **Status** `will_not_fix`, `affected` | The distribution's own verdict on the package |

Answer from your output:

```bash
cat > ~/codekerdos/labs/0811/scan-notes.md <<'EOF'
# Image scan of ob-shop-api:4.1.0 (lab 0811)
1. OS findings (total / fixable): <answer>
2. Python library findings (total / fixable): <answer>
3. Highest severity, and its package: <answer>
4. Would the CRITICAL gate (fixable only) pass? <answer>
5. What fixes most OS findings without touching your code? <answer>
EOF
vim ~/codekerdos/labs/0811/scan-notes.md
```

✅ **Checkpoint:** two targets (the Debian base and `Python`); the numbers depend on the day's database, mostly LOW and MEDIUM OS
findings with few or no fixable CRITICAL ones; answer 5: **rebuild on the latest base image** (`docker build --pull`), which is why
images are rebuilt regularly even when the code doesn't change.

---

### ⭐ Step 2 — An SBOM: What Exactly Do We Ship?

A **Software Bill of Materials** lists every component in the image with its version and licence. Customers ask for it, and with
it you can answer "are we affected by the new CVE?" in seconds, **without** the image.

```bash
source ~/codekerdos/labs/p8-env.sh
cd ~/codekerdos/labs/0811
trivy image --format cyclonedx --output sbom-4.1.0.cdx.json "$IMG:4.1.0"
python3 -c 'import json; d=json.load(open("sbom-4.1.0.cdx.json")); c=d["components"]; print(d["bomFormat"], d["specVersion"], len(c), "components"); [print(" ", x["name"], x.get("version")) for x in c if x["name"] in ("psycopg", "psycopg-binary", "openssl", "libssl3t64", "python")]'
trivy sbom --severity HIGH,CRITICAL sbom-4.1.0.cdx.json 2>/dev/null | tail -15
trivy image --scanners license --severity HIGH,CRITICAL "$IMG:4.1.0" 2>/dev/null | head -20
```

| Format | Who uses it |
|---|---|
| **CycloneDX** (OWASP) | Security tooling, vulnerability management; what we attach to releases |
| **SPDX** (Linux Foundation) | Licence compliance; required by some governments (`--format spdx-json`) |

✅ **Checkpoint:** `CycloneDX 1.6` (or newer) and a few hundred components; `psycopg`/`psycopg-binary` `3.3.11` listed; `trivy
sbom` reports the same vulnerabilities as the image scan; the licence scan shows any GPL-family licences in OS packages as HIGH
(normal for a Debian base image: you don't modify or link them into a product; a lawyer decides policy, not Trivy).

---

### ⭐ Step 3 — The Repository and the Chart, Before Merge

`trivy.yaml` holds the repository's settings, so local runs and CI behave the same:

```bash
source ~/codekerdos/labs/p8-env.sh
cat trivy.yaml
trivy fs --config trivy.yaml --exit-code 0 .
trivy config --helm-values charts/values-shop.yaml --severity MEDIUM,HIGH,CRITICAL --exit-code 0 charts/ob-shop
trivy config --severity LOW,MEDIUM,HIGH,CRITICAL --exit-code 0 Dockerfile
```

Now prove the secret scanner works, on a throw-away folder (a **fake** token with the right shape; never test with a real one):

```bash
mkdir -p /tmp/leak-demo && printf 'GITHUB_TOKEN=ghp_%s\n' "$(openssl rand -hex 18)" > /tmp/leak-demo/settings.env
trivy fs --scanners secret --exit-code 0 /tmp/leak-demo
rm -rf /tmp/leak-demo
```

| Scanner | Looks at | In this repository |
|---|---|---|
| `vuln` | Lock and requirement files: `api/requirements.txt` | `psycopg[binary]==3.3.11` and the two `opentelemetry-*` pins |
| `secret` | Every file: tokens, keys, passwords by pattern | Should find nothing; a fake `ghp_…` token is found at once |
| `misconfig` | Dockerfile, Kubernetes YAML, Helm charts (rendered with your values), Terraform | The chart's pods are non-root, read-only, drop capabilities (Phase 6): few or no findings |

✅ **Checkpoint:** the repository scan prints no HIGH/CRITICAL tables (or a short list you can explain); the chart scan's summary
has few failures, mostly LOW/MEDIUM such as `KSV-0110` (default namespace) or image tags; the Dockerfile scan reports `DS-0026`
(no `HEALTHCHECK`, LOW: Kubernetes probes do that job); the secret demo finds `GitHub Personal Access Token` with severity
CRITICAL.

---

### ⭐ Step 4 — What Actually Runs

Your repository is one view; the cluster is the truth. Scan every workload in `shop`:

```bash
cd ~/codekerdos/labs/0811
trivy k8s --include-namespaces shop --disable-node-collector --scanners vuln,misconfig --severity HIGH,CRITICAL \
  --report summary 2>/dev/null | tee k8s-shop-summary.txt
trivy k8s --include-namespaces shop --disable-node-collector --scanners vuln --severity CRITICAL --format json --output k8s-shop.json 2>/dev/null
python3 -c 'import json; d=json.load(open("k8s-shop.json")); [print(r["Kind"], r["Name"], sum(len(x.get("Vulnerabilities") or []) for x in r.get("Results", []))) for r in d.get("Resources", [])]'
```

✅ **Checkpoint:** a summary table per workload: `Deployment/shop-api`, `Deployment/shop-web`, `StatefulSet/shop-db` with
vulnerability and misconfiguration counts; images you didn't build (nginx, postgres) carry their own findings, which you fix by
**bumping their tags** in the chart's values.

> 🔐 `trivy k8s` reads with your kubeconfig and pulls the images from their registries; it changes nothing in the cluster
> (`--disable-node-collector` skips the privileged node-inspection job).

---

### ⭐ Step 5 — Accepted Risks, With an Expiry Date

Some findings you accept: no fix exists, or the vulnerable code path is never used. Record them **in Git** with a reason and a
date to look again. Pick one finding from Step 1 (any severity; an OS package is typical) and accept it for 60 days:

```bash
source ~/codekerdos/labs/p8-env.sh
python3 - "$HOME/codekerdos/labs/0811/scan-4.1.0.json" <<'EOF'
import json, sys
d = json.load(open(sys.argv[1]))
v = [x for r in d.get("Results", []) for x in (r.get("Vulnerabilities") or [])]
for x in sorted(v, key=lambda x: x["Severity"])[:5]:
    print(x["VulnerabilityID"], x["PkgName"], x["Severity"], x.get("FixedVersion") or "no fix")
EOF
read -rp "CVE ID to accept: " CVE
read -rp "Why it's acceptable (one line): " WHY
EXP=$(date -u -d '+60 days' +%Y-%m-%d)
python3 - "$CVE" "$WHY" "$EXP" <<'EOF'
import sys, yaml, datetime
cve, why = sys.argv[1:3]
exp = datetime.date.fromisoformat(sys.argv[3])     # written as a YAML date, the format Trivy reads
doc = yaml.safe_load(open(".trivyignore.yaml")) or {}
vulns = doc.get("vulnerabilities") or []
if not any(v.get("id") == cve for v in vulns):
    vulns.append({"id": cve, "statement": why + " (OB-8092)", "expired_at": exp})
doc["vulnerabilities"] = vulns
head = [l for l in open(".trivyignore.yaml") if l.startswith("#")]
open(".trivyignore.yaml", "w").write("".join(head) + yaml.safe_dump(doc, sort_keys=False))
EOF
cat .trivyignore.yaml
trivy image --ignorefile .trivyignore.yaml --scanners vuln "$IMG:4.1.0" 2>/dev/null | grep -c "$CVE" || true
trivy image --ignorefile .trivyignore.yaml --scanners vuln --show-suppressed "$IMG:4.1.0" 2>/dev/null | grep -i -A4 'suppressed' | head -8
git add trivy.yaml .trivyignore.yaml && git commit -qm "OB-8092: accepted risk $CVE until $EXP" && git push -q
```

✅ **Checkpoint:** `.trivyignore.yaml` lists your CVE with `statement` and `expired_at` 60 days ahead; the table scan no longer
shows it (`0`), the suppressed section lists it with your statement; committed. After the date, Trivy reports it again and someone has to decide again. That's the point: an ignore
list without expiry dates only grows.

---

### ⭐ Step 6 — Trivy in CI: a Report and a Gate

```bash
source ~/codekerdos/labs/p8-env.sh
less .github/workflows/security.yml
git diff --stat HEAD -- .github/workflows/image.yml
git add .github/workflows && git commit -qm "OB-8093: security workflow (SARIF + gate), image scanned before push, SBOM on releases" && git push -q
sleep 10; gh run watch "$(gh run list --workflow security.yml --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status
git tag v4.1.1 && git push -q origin v4.1.1
sleep 10; gh run watch "$(gh run list --workflow image.yml --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status
gh release view v4.1.1 --json assets --jq '.assets[].name'
```

| `security.yml` | `image.yml` (new) |
|---|---|
| On pull requests, pushes to `main`, every Monday, by hand | On tags `v*` |
| Step 1: full scan → **SARIF** → GitHub **Security → Code scanning** (never fails: it's the report) | Build with `load: true`: the image stays on the runner |
| Step 2: the **gate** (`trivy fs --config trivy.yaml .`): fails on fixable HIGH/CRITICAL | Gate: fixable CRITICAL fails **before** the push: a vulnerable image never reaches the registry |
| `security-events: write` only for this job | SBOM, push, then `gh release create` with `sbom.cdx.json` (`contents: write`) |

Roll the shop to 4.1.1 (same code, scanned path):

```bash
source ~/codekerdos/labs/p8-env.sh
grep -q 'tag: "4.1.1"' charts/values-shop.yaml || sed -i '/^  image:/,/repository:/{/repository:/a\    tag: "4.1.1"
}' charts/values-shop.yaml
cat charts/values-shop.yaml
helm upgrade shop charts/ob-shop -n shop -f charts/values-shop.yaml --rollback-on-failure --timeout 5m
~/codekerdos/labs/promq.sh 'count by (version) (shop_build_info{namespace="shop"})'
git add charts/values-shop.yaml && git commit -qm "OB-8093: shop on 4.1.1" && git push -q
```

✅ **Checkpoint:** `security` ✓; `image` ✓ for `v4.1.1`; the release has `sbom.cdx.json`; in GitHub, **Security → Code
scanning** lists Trivy results (category `trivy-fs`); `values-shop.yaml` has `tag: "4.1.1"` under `api.image`; after a minute
`shop_build_info` shows `4.1.1` on both pods.

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 7 — "Are We Affected?" From the SBOM Alone  ·  *stretch*

A new CVE is announced in a library. With the release's SBOM you answer without pulling anything:

```bash
cd ~/codekerdos/labs/0811
gh release download v4.1.1 --repo "$GHUSER/ob-shop-k8s" --pattern sbom.cdx.json --output sbom-4.1.1.cdx.json --clobber
python3 -c 'import json, sys; c=json.load(open("sbom-4.1.1.cdx.json"))["components"]; print([x["name"] + " " + x.get("version", "") for x in c if "ssl" in x["name"]])'
trivy sbom --severity CRITICAL,HIGH --exit-code 0 sbom-4.1.1.cdx.json 2>/dev/null | tail -5
```

Write `affected.md`: which OpenSSL packages and versions 4.1.1 ships, and how you'd answer a customer asking "are you affected by
CVE-X in OpenSSL 3.x?" within an hour.

✅ **Checkpoint:** the OpenSSL packages of the Debian base (`libssl3t64` / `openssl`) with versions; the answer: look up the
version range of the CVE, compare with the SBOM of **every** release still running, and re-scan each SBOM after the database
update.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "Security Is Green, But…"  ·  ~12 min

> 🎫 **Incident OB-8094 · from the customer's security team:** "Your public repository's `requirements.txt` pins PyYAML 5.3,
> which has a critical remote-code-execution CVE. Your README says every change is gated by a scanner. Explain."
> **Ravi:** "I added PyYAML for a config feature, and the security job kept failing on something, so I made it non-blocking for
> now. It's green."

Create the problem (Ravi's two commits):

```bash
source ~/codekerdos/labs/p8-env.sh
echo 'PyYAML==5.3' >> api/requirements.txt
sed -i 's/^      - name: Gate - fail on HIGH or CRITICAL (dependencies, secrets, Dockerfile, chart)$/&\n        continue-on-error: true    # TODO make blocking again/' .github/workflows/security.yml
git commit -qam "Ravi: add PyYAML; make security job non-blocking for now" && git push -q
sleep 10; gh run watch "$(gh run list --workflow security.yml --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status; echo "exit: $?"
```

Investigate:

```bash
source ~/codekerdos/labs/p8-env.sh
RUN=$(gh run list --workflow security.yml --limit 1 --json databaseId --jq '.[0].databaseId')
gh run view "$RUN" --log | grep -E 'PyYAML|CVE-2020-14343|Total:' | head -6
gh run view "$RUN" --json jobs --jq '.jobs[].steps[] | "\(.conclusion)  \(.name)"'
grep -n -B1 -A1 'continue-on-error' .github/workflows/security.yml
trivy fs --config trivy.yaml --exit-code 0 . 2>/dev/null | grep -E 'CVE-2020-14343|CVE-2020-1747'
grep -rn 'import yaml' api/ || echo "nobody imports yaml"
```

1. Why is the workflow green although the gate step found CRITICAL vulnerabilities?
2. What's the actual risk, and what's the right fix (two parts)?
3. Fix it and prove the gate gates again.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `continue-on-error: true` on the gate step: the step **fails** (Trivy exits 1 on CVE-2020-14343 and CVE-2020-1747, both
   CRITICAL in PyYAML 5.3), but the job and the workflow are reported as **success**. The step list shows `failure  Gate - …` inside
   a green run. A gate that can't fail is a report with a misleading name.
2. PyYAML before 5.4 lets `yaml.load()` (`full_load`) run arbitrary code from crafted YAML. Nobody imports `yaml` in the app, so the
   dependency is **unused**: remove it (smaller image, no risk). If it were needed: pin `PyYAML>=6.0.2` and use `yaml.safe_load`.
   And remove `continue-on-error`. A flaky gate is fixed by fixing the finding or recording an accepted risk with an expiry, never
   by disabling the gate. Then require the `security` check in branch protection so it can't be bypassed by accident.
3. Revert both, prove locally, push, watch:

```bash
source ~/codekerdos/labs/p8-env.sh
sed -i '/^PyYAML==5.3$/d' api/requirements.txt
sed -i '/continue-on-error: true    # TODO make blocking again/d' .github/workflows/security.yml
cat api/requirements.txt
trivy fs --config trivy.yaml . >/dev/null 2>&1; echo "local gate exit code: $?"
git commit -qam "OB-8094: remove unused PyYAML 5.3 (CVE-2020-14343); the security gate blocks again" && git push -q
sleep 10; gh run watch "$(gh run list --workflow security.yml --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status
gh run view "$(gh run list --workflow security.yml --limit 1 --json databaseId --jq '.[0].databaseId')" --json jobs --jq '.jobs[].steps[] | "\(.conclusion)  \(.name)"' | grep Gate
```

   `requirements.txt` holds only `psycopg` and the two OpenTelemetry pins; local exit code `0`; the run is green **and** the step list shows
   `success  Gate - …`. (To see the gate block for real: put the PyYAML line back on a branch, open a pull request: the check is red.)

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0811/incident.md <<'EOF'
Symptom: <what the customer found, and what CI showed>
Cause:   <the two changes and why the gate didn't stop them>
Fix:     <the change, the proof, and how to keep the gate honest>
EOF
vim ~/codekerdos/labs/0811/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0811/incident.md <<'EOF'
Symptom: requirements.txt pinned PyYAML 5.3 (CVE-2020-14343, CVE-2020-1747, CRITICAL) on main while the security workflow was green
Cause:   Ravi added an unused PyYAML 5.3 and put continue-on-error: true on the Trivy gate step, so the step failed but the job and workflow reported success
Fix:     removed PyYAML (nothing imports yaml) and continue-on-error; local trivy fs exit 0, workflow green with the Gate step itself successful; keep it honest by requiring the security check in branch protection and recording accepted risks with expiry instead of disabling gates
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0811/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- **Sign** images and SBOMs (Sigstore cosign, keyless with GitHub OIDC) and verify signatures at admission (Kyverno, policy
  controller), so only scanned, signed images run: lab 0813.
- Rescan running images continuously: the Trivy Operator writes `VulnerabilityReport` objects in the cluster; findings flow to a
  vulnerability management tool (Dependency-Track ingests SBOMs).
- **VEX** (Vulnerability Exploitability eXchange) documents state "not affected, because…" per product, machine-readable, shared
  with customers; Trivy reads them with `--vex`.
- Dependabot or Renovate opens upgrade pull requests; the gate decides, humans review.
- Severity is triaged with context: internet exposure, exploit known (CISA KEV, EPSS), data handled.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0811
cat > ~/codekerdos/labs/0811/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0811 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0811/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0811; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
[ -f "$LABS/k8s.env" ] || { echo "❌ $LABS/k8s.env not found: lab 0801, Step 0"; exit 1; }
. "$LABS/k8s.env"
command -v kubectl >/dev/null 2>&1 || { echo "❌ kubectl not found: lab 0801, Step 0"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "❌ kubectl can't reach the cluster: run ~/codekerdos/labs/k8s-login.sh (or k8s-myip.sh if your IP changed)"; exit 1; }
k()   { kubectl "$@" 2>/dev/null; }                                         # k <kubectl args…>   (read-only calls)
enc() { python3 -c 'import sys, urllib.parse; print(urllib.parse.quote(sys.argv[1], safe=""))' "$1"; }
pq()  { kubectl get --raw "/api/v1/namespaces/monitoring/services/kps-prometheus:http-web/proxy/api/v1/query?query=$(enc "$1")" 2>/dev/null; }   # pq '<PromQL>' → JSON
pv()  { pq "$1" | pj 'd["data"]["result"][0]["value"][1] if d["data"]["result"] else ""'; }   # pv '<PromQL>' → the first value
REPO="$LABS/ob-shop-k8s"
c_trivy()   { [ "$("$HOME/.local/bin/trivy" --version 2>/dev/null | head -1)" = "Version: 0.76.2" ]; }
c_notes()   { filled "$DIR/scan-notes.md" && [ "$(grep -cE '^[1-5]\. .+: .+' "$DIR/scan-notes.md")" -eq 5 ] && grep -qi 'pull\|base image\|rebuild' "$DIR/scan-notes.md"; }
c_sbom()    { python3 -c 'import json, sys; d=json.load(open(sys.argv[1])); sys.exit(0 if d["bomFormat"] == "CycloneDX" and len(d["components"]) > 50 else 1)' "$DIR/sbom-4.1.0.cdx.json" 2>/dev/null; }
c_k8s()     { grep -q 'shop-api' "$DIR/k8s-shop-summary.txt" 2>/dev/null && grep -q 'shop-db' "$DIR/k8s-shop-summary.txt"; }
c_ignore()  { raw "$GHUSER/ob-shop-k8s" .trivyignore.yaml | python3 -c '
import sys, yaml, datetime
d = yaml.safe_load(sys.stdin) or {}
v = d.get("vulnerabilities") or []
today = datetime.date.today()
ok = [x for x in v if x.get("id") and x.get("statement") and x.get("expired_at")]
ok = [x for x in ok if today < datetime.date.fromisoformat(str(x["expired_at"])[:10]) <= today + datetime.timedelta(days=91)]
sys.exit(0 if ok and len(ok) == len(v) else 1)'; }
c_secwf()   { raw "$GHUSER/ob-shop-k8s" .github/workflows/security.yml | grep -q 'upload-sarif@v4' && ! raw "$GHUSER/ob-shop-k8s" .github/workflows/security.yml | grep -q 'continue-on-error'; }
c_secrun()  { [ "$(g "repos/$GHUSER/ob-shop-k8s/actions/workflows/security.yml/runs?branch=main&per_page=1" --jq '.workflow_runs[0].conclusion')" = success ]; }
c_sarif()   { g "repos/$GHUSER/ob-shop-k8s/code-scanning/analyses?per_page=5" --jq '.[].tool.name' 2>/dev/null | grep -qi trivy; }
c_release() { g "repos/$GHUSER/ob-shop-k8s/releases/tags/v4.1.1" --jq '.assets[].name' 2>/dev/null | grep -qx 'sbom.cdx.json'; }
c_running() { [ "$(k get pods -n shop -l app.kubernetes.io/component=api -o jsonpath='{range .items[*]}{.spec.containers[0].image}{"\n"}{end}' | grep -c ':4\.0\.1$')" -ge 2 ]; }
c_noyaml()  { ! raw "$GHUSER/ob-shop-k8s" api/requirements.txt | grep -qi pyyaml; }
c_incident(){ incident "$DIR/incident.md"; }
c_affected(){ filled "$DIR/affected.md" && grep -qi 'ssl' "$DIR/affected.md"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "Trivy 0.76.2 in ~/.local/bin"                        "Step 0" c_trivy
check 10 core    "scan-notes.md: five answers"                         "Step 1" c_notes
check 10 core    "CycloneDX SBOM of 4.1.0"                             "Step 2" c_sbom
check 5  core    "Cluster scan of the shop saved"                      "Step 4" c_k8s
check 10 core    "Accepted risk with statement and expiry (≤ 90 days)" "Step 5" c_ignore
check 10 core    "security.yml: SARIF upload, no continue-on-error"    "Step 6 / Fix-it" c_secwf
check 10 core    "security workflow green on main"                     "Step 6 / Fix-it" c_secrun
check 5  core    "Trivy results in Code scanning"                      "Step 6" c_sarif
check 10 core    "Release v4.1.1 carries sbom.cdx.json"                "Step 6" c_release
check 5  core    "Shop runs 4.1.1"                                     "Step 6: tag in values-shop.yaml, helm upgrade" c_running
check 5  core    "PyYAML removed"                                      "Fix-it, question 3" c_noyaml
check 15 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 5  stretch "affected.md"                                         "Step 7" c_affected
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0811/verify.sh.tmp ~/codekerdos/labs/0811/verify.sh && chmod +x ~/codekerdos/labs/0811/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0811/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0811/verify.sh
```

| Check | Points |
|---|---|
| Trivy, the image scan and the SBOM | 25 |
| Cluster scan and accepted risks | 15 |
| CI: report, gate, release with SBOM, rollout | 40 |
| Fix-it and `incident.md` | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0811/verify-result.txt`
2. `scan-notes.md` and `incident.md` from `~/codekerdos/labs/0811`
3. A screenshot of GitHub **Security → Code scanning** with the Trivy tool shown

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `trivy: command not found` or an old version | `~/.local/bin` not in `PATH`, or another Trivy first | `export PATH="$HOME/.local/bin:$PATH"` (add it to `~/.bashrc`); `command -v trivy` |
| `TOOMANYREQUESTS` downloading the database | GHCR rate limit for anonymous pulls | Wait a few minutes, or `gh auth token \| docker login ghcr.io -u "$GHUSER" --password-stdin` first |
| `trivy k8s`: `forbidden` | kubeconfig expired (24 h) | `~/codekerdos/labs/k8s-login.sh` |
| SARIF upload: `Advanced Security must be enabled` | The repository is private | Make it public (lab 0601) |
| `gh release create`: `HTTP 403` | The workflow lacks `contents: write` | Use the `image.yml` from Step 0 |
| `image` workflow fails at the gate | A fixable CRITICAL in the base image or a library | Rebuild on the newest base (`python:3.14-slim` is re-pulled on each build); bump the library; or accept with expiry if no exposure |
| `.trivyignore.yaml` ignored | Wrong key or date format | `vulnerabilities:` list with `id`, `statement`, `expired_at: 2027-03-01` (an unquoted date) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

```bash
rm -f ~/codekerdos/labs/0811/start-lab.sh ~/codekerdos/labs/0811/k8s-shop.json
~/codekerdos/labs/k8s-pause.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Read scans by target (OS vs libraries), severity **and** fixability; rebuild images often to pick up base fixes.
- An SBOM per release answers "what do we ship, are we affected?" without the image; attach it to the release.
- Scan the repository (dependencies, secrets, misconfigurations) and the **rendered** chart before merge; scan the cluster for
  what really runs.
- Accepted risks live in Git with a reason and an expiry date.
- CI needs both a report (SARIF, never fails) and a gate (fails); `continue-on-error` on a gate turns it into theatre.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Image signing with cosign and admission policies (Kyverno): lab 0813
- Trivy Operator for continuous in-cluster scanning
- VEX documents and Dependency-Track

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Trivy documentation](https://trivy.dev/latest/docs/) · [SBOM](https://trivy.dev/latest/docs/supply-chain/sbom/) · [Kubernetes scanning](https://trivy.dev/latest/docs/target/kubernetes/)
- [Filtering and `.trivyignore.yaml`](https://trivy.dev/latest/docs/configuration/filtering/) · [Configuration file](https://trivy.dev/latest/docs/references/configuration/config-file/)
- [CycloneDX](https://cyclonedx.org/) · [GitHub: uploading SARIF](https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/uploading-a-sarif-file-to-github) · [CVE-2020-14343 (NVD)](https://nvd.nist.gov/vuln/detail/CVE-2020-14343)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0812 — AWS Security Services: GuardDuty, Security Hub and Alerts by Email](0812-aws-security-services.md)
