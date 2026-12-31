# Assignment Phase 5 — Design (and Implement) a Secure CI/CD Pipeline

| Phase | Covers | Effort | Cost | Tools |
|---|---|---|---|---|
| 5 · CI/CD Pipelines | Sessions 23–28 · Labs 0501–0510 | 5–6 hours, take-home | 🟢 Free (everything is checked locally; GitHub is optional for the stretch goals) | Markdown, Mermaid, YAML, Jenkinsfile, Python 3 + PyYAML (for `check.sh`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

"Design a CI/CD pipeline for this service" is one of the most common DevOps interview tasks, and a real first assignment in many
jobs. In this assignment you **design** a pipeline for a client from its requirements, **write it down** so a team could review and
run it, and **implement** it: GitHub Actions workflows, a Jenkinsfile and the deployment files, with every security and quality gate
from this phase.

| Deliverable | What you prove | Points |
|---|---|---|
| `PIPELINE.md` | You can turn requirements into a reasoned design: stages, gates, environments, secrets, supply chain, rollback | Auto + trainer |
| `.github/workflows/ci-cd.yml` | Pull requests and `main`: tests, secrets, SAST, SCA, container gates, publish, staging | Auto |
| `.github/workflows/release.yml` | Production from release tags, approved, with a pinned host key | Auto |
| `Jenkinsfile` | The same gates on Jenkins | Auto |
| `deploy/compose.yaml`, `deploy/deploy.sh` | A hardened runtime and a health-checked deploy with rollback | Auto |

### The client

> 🎫 **Ticket KE-501 · from Orbit Bazaar's consulting arm:** "Kirana Express (they liked the branching strategy) now has a backend:
> the **Kirana Partner API**, which the Partner App calls to accept orders. A small Python service, two developers, one on-prem
> Jenkins the platform team insists on keeping, and deployments by copying files over SSH. Last year a partner key leaked in a
> commit and took two days to rotate. Design and set up their pipeline."

**Kirana Partner API requirements**

| # | Requirement |
|---|---|
| P1 | The service lives in a GitHub repository; it's Python 3.12 (also tested on 3.13) with `pytest` tests, and ships as a container image |
| P2 | **Every pull request** is tested and scanned before it can merge: secrets, own code (with a quality gate), dependencies (high and critical block). Merging without green checks must be impossible |
| P3 | **Every merge to `main`** is deployed to **staging** automatically |
| P4 | **Production** is deployed only from a **release tag** `vX.Y.Z`, after **two approvals**, never from a branch |
| P5 | Images are **hardened** (non-root, health check, read-only at runtime), scanned for HIGH/CRITICAL fixable vulnerabilities and misconfigurations, carry an **SBOM**, and are published to GHCR **only after every gate** |
| P6 | Deployment is to an **EC2** server over **SSH**, with a **pinned host key**, a **health check** and **automatic rollback** |
| P7 | **No secrets** in the repository or logs; each secret reaches only the job that needs it; `GITHUB_TOKEN` read-only by default; security tools **pinned and verified** |
| P8 | The on-prem **Jenkins** keeps a **nightly** run of the same gates on `main` (no deployments from Jenkins), with a team notification on failure |
| P9 | AI tools may draft YAML and Jenkinsfiles, but a human reviews everything and no secret goes into an AI tool |
| P10 | A bad release must be **undone in under five minutes**, without anyone logging in to the server |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

**Everything here is new work.** The block creates `~/codekerdos/labs/assignment-p5/kirana-pipeline` with the Partner API's code
(app, tests, a hardened `Dockerfile`, `sonar-project.properties`), a `PIPELINE.md` template, and the review tool from lab 0509 in
`~/codekerdos/labs/assignment-p5/tools/`. It's safe to run again: it never overwrites files you've started.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

````bash
mkdir -p ~/codekerdos/labs/assignment-p5
cat > ~/codekerdos/labs/assignment-p5/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Assignment Phase 5 — Start here. Creates the Kirana Partner API project, the PIPELINE.md template and tools/pipeline-check.py.
# Never overwrites files you've started.
set -euo pipefail
W="$HOME/codekerdos/labs/assignment-p5"; mkdir -p "$W/tools" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
python3 -c 'import yaml' 2>/dev/null || { echo "  ✖ PyYAML missing → sudo apt install -y python3-yaml"; exit 1; }
cat > tools/pipeline-check.py <<'CHECKER'
#!/usr/bin/env python3
"""pipeline-check.py <file>… — reviews GitHub Actions workflows (*.yml) and Jenkinsfiles for common AI and copy-paste mistakes.
Exit code: 0 = no findings, 1 = findings. It's a seatbelt, not a full linter: a human still reviews the logic."""
import re
import sys

import yaml

MIN_MAJOR = {"actions/checkout": 6, "actions/setup-python": 6, "actions/upload-artifact": 7, "actions/download-artifact": 8,
             "docker/login-action": 4, "docker/build-push-action": 7, "docker/setup-buildx-action": 4,
             "github/codeql-action/upload-sarif": 4, "SonarSource/sonarqube-scan-action": 8}
BANNED_ACTIONS = ("aquasecurity/trivy-action", "aquasecurity/setup-trivy")
SECRETY = r"(TOKEN|SECRET|PASSWORD|PASSWD|KEY|HOOK|CRED)"


def floats(node, path=""):
    if isinstance(node, dict):
        for k, v in node.items():
            yield from floats(v, f"{path}.{k}")
    elif isinstance(node, list):
        for i, v in enumerate(node):
            yield from floats(v, f"{path}[{i}]")
    elif isinstance(node, float):
        yield path, node


def common(text):
    """Rules for both kinds of file, on the raw text."""
    out = []
    for n, line in enumerate(text.splitlines(), 1):
        code = line.split("#", 1)[0] if not line.lstrip().startswith("//") else ""
        if re.search(r"StrictHostKeyChecking[ =]+no", code):
            out.append(f"line {n}: StrictHostKeyChecking=no trusts ANY server: pin the host key (known_hosts) instead")
        if re.search(r"\|\|\s*true\b", code):
            out.append(f"line {n}: '|| true' hides failures: a gate must be able to fail")
        if re.search(r"--exit-code[ =]+0\b|exit-code:\s*['\"]?0\b", code):
            out.append(f"line {n}: scanner exit code 0 turns the gate off")
        if re.search(r"--privileged", code):
            out.append(f"line {n}: --privileged gives the container full control of the host")
        if re.search(r"curl[^|\n]*\|\s*(sudo\s+)?(ba)?sh\b", code):
            out.append(f"line {n}: 'curl … | sh' runs unverified code: download, verify a checksum, then run")
        if re.search(r"[\w}/.-]:latest\b", code):
            out.append(f"line {n}: ':latest' is not a version: deploy an immutable tag (sha-…, v1.2.3)")
    return out


def check_workflow(text):
    out = common(text)
    try:
        doc = yaml.safe_load(text)
    except yaml.YAMLError as e:
        return [f"YAML error: {e}"]
    if not isinstance(doc, dict):
        return ["not a workflow (no mapping at the top)"]
    on = doc.get("on", doc.get(True))                      # YAML 1.1 reads the key `on` as True
    events = on if isinstance(on, (dict, list)) else [on]
    if "pull_request_target" in events:
        out.append("on: pull_request_target runs with secrets and write access for pull requests from forks: use pull_request")
    perms = doc.get("permissions")
    if perms is None:
        out.append("no top-level permissions: set 'permissions: contents: read' and grant more per job")
    elif perms == "write-all":
        out.append("permissions: write-all gives every job every power")
    for name, job in (doc.get("jobs") or {}).items():
        if job.get("permissions") == "write-all":
            out.append(f"job {name}: permissions: write-all")
        for i, step in enumerate(job.get("steps") or [], 1):
            uses = str(step.get("uses", ""))
            if uses:
                ref = uses.split("@", 1)[1] if "@" in uses else ""
                action = uses.split("@", 1)[0]
                if ref in ("main", "master", "latest", "HEAD", ""):
                    out.append(f"job {name} step {i}: {uses} follows a moving branch: pin a version (or a commit SHA)")
                if action.startswith(BANNED_ACTIONS):
                    out.append(f"job {name} step {i}: {action} had its tags hijacked in March 2026: install a pinned, checksum-verified Trivy instead")
                m = re.match(r"v(\d+)", ref)
                if action in MIN_MAJOR and m and int(m.group(1)) < MIN_MAJOR[action]:
                    out.append(f"job {name} step {i}: {uses} is outdated: use @v{MIN_MAJOR[action]} or newer")
            run = str(step.get("run", ""))
            if re.search(r"\$\{\{\s*secrets\.", run):
                out.append(f"job {name} step {i}: a secret is pasted into the script by '${{{{ secrets.… }}}}': pass it through env: instead")
            if re.search(r"\$\{\{\s*github\.event\.", run):
                out.append(f"job {name} step {i}: '${{{{ github.event.… }}}}' in run: is script injection: pass it through env:")
    for path, value in floats(doc):
        out.append(f"{path} = {value}: YAML read a number; quote versions (\"3.10\", not 3.10)")
    return out


def check_jenkinsfile(text):
    out = common(text)
    if re.search(r"^\s*agent\s+any\b", text, re.M):
        out.append("agent any: may run on the controller (and ours has 0 executors): use agent { label 'linux' }")
    for n, line in enumerate(text.splitlines(), 1):
        if re.search(r'\bsh\s+"[^"]*\$\{?\w*' + SECRETY, line, re.I):
            out.append(f"line {n}: a secret inside a double-quoted (Groovy) string: use single quotes so the shell expands it")
        if re.search(r"snyk\s+auth\s+\S", line):
            out.append(f"line {n}: 'snyk auth <token>' puts the token on the command line: set SNYK_TOKEN in the environment")
    stages = re.findall(r"stage\s*\(\s*['\"][^'\"]+['\"]\s*\)\s*\{\s*\n\s*(\w+)", text)
    for first in stages:
        if first not in ("steps", "when", "agent", "environment", "options", "input", "parallel", "stages", "post", "tools", "matrix"):
            out.append(f"a stage starts with '{first}' instead of steps {{ … }}: declarative syntax error")
    return out


def main(paths):
    total = 0
    for p in paths:
        text = open(p, encoding="utf-8").read()
        kind = "workflow" if p.endswith((".yml", ".yaml")) else "jenkinsfile"
        findings = check_workflow(text) if kind == "workflow" else check_jenkinsfile(text)
        print(f"── {p} ({kind}): {len(findings)} finding(s)")
        for f in findings:
            print(f"   ✖ {f}")
        total += len(findings)
    print("✅ no findings" if total == 0 else f"❌ {total} finding(s): fix them, then run again")
    return 0 if total == 0 else 1


if __name__ == "__main__":
    if len(sys.argv) < 2:
        sys.exit(__doc__)
    sys.exit(main(sys.argv[1:]))
CHECKER
chmod +x tools/pipeline-check.py
ok "tools/pipeline-check.py"
if [ -d kirana-pipeline/app ]; then ok "kirana-pipeline exists: kept"; else
  mkdir -p kirana-pipeline/app kirana-pipeline/tests kirana-pipeline/.github/workflows kirana-pipeline/deploy && cd kirana-pipeline
  touch app/__init__.py tests/__init__.py
  cat > app/orders.py <<'EOF_FILE'
"""Kirana Express partner orders. Amounts are whole rupees."""

DELIVERY_FEE = 25
FREE_DELIVERY_FROM = 500


def order_total(items):
    """items: list of (price, quantity). Adds the delivery fee below FREE_DELIVERY_FROM."""
    subtotal = sum(price * qty for price, qty in items)
    return subtotal if subtotal >= FREE_DELIVERY_FROM else subtotal + DELIVERY_FEE
EOF_FILE
  cat > app/server.py <<'EOF_FILE'
"""Kirana Partner API: GET /health and GET /orders/sample. Python standard library only."""
import json
import os
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

from app.orders import order_total

VERSION = os.environ.get("APP_VERSION", "dev")


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/health":
            body, status = {"status": "ok", "version": VERSION}, 200
        elif self.path == "/orders/sample":
            body, status = {"items": [[120, 2], [45, 3]], "total": order_total([(120, 2), (45, 3)])}, 200
        else:
            body, status = {"error": "not found"}, 404
        data = json.dumps(body).encode()
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)


if __name__ == "__main__":
    ThreadingHTTPServer(("0.0.0.0", int(os.environ.get("PORT", "8000"))), Handler).serve_forever()
EOF_FILE
  cat > tests/test_orders.py <<'EOF_FILE'
import unittest

from app.orders import order_total


class OrderTotalTest(unittest.TestCase):
    def test_small_order_pays_delivery(self):
        self.assertEqual(order_total([(120, 2), (45, 3)]), 400)

    def test_free_delivery_from_500(self):
        self.assertEqual(order_total([(250, 2)]), 500)
EOF_FILE
  cat > Dockerfile <<'EOF_FILE'
FROM python:3.14-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /srv
RUN useradd --system --uid 10001 --no-create-home --shell /usr/sbin/nologin app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app/ app/
USER 10001
EXPOSE 8000
HEALTHCHECK CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"]
CMD ["python", "-m", "app.server"]
EOF_FILE
  printf '# Runtime dependencies (none yet)\n' > requirements.txt
  printf 'pytest==9.2.0\npytest-cov==7.1.0\n' > requirements-dev.txt
  printf 'sonar.organization=kirana-express\nsonar.projectKey=kirana-express_partner-api\nsonar.sources=app\nsonar.tests=tests\nsonar.python.version=3.12\nsonar.python.coverage.reportPaths=reports/coverage.xml\n' > sonar-project.properties
  cat > PIPELINE.md <<'EOF_FILE'
# Kirana Partner API: CI/CD Pipeline Design

## 1. Context and goals
<who uses the API, what can go wrong today, and the 3–5 goals this pipeline must meet (tie them to P1–P10)>

## 2. Pipeline overview
<a mermaid flowchart of the whole path, from a pull request to production>

## 3. Stages and gates
<a table: Stage | Tool | Runs on (PR / main / tag) | Gate: fails when | Evidence kept — at least 8 rows>

## 4. Triggers and branching
<which events start what: pull requests, merges to main, release tags; and the branch rules that make the checks required>

## 5. Environments and approvals
<staging and production: who approves, which refs may deploy, which secrets and variables each holds>

## 6. Secrets and identities
<every secret: where it lives, which job gets it, how it's rotated; GITHUB_TOKEN permissions; what never goes into Git or AI tools>

## 7. Supply chain
<how tools and actions are pinned and verified, how base images and dependencies are updated, the SBOM>

## 8. Deployment and rollback
<how a release reaches EC2, how health is checked, how and how fast it rolls back, how to redeploy an old version>

## 9. Jenkins and GitHub Actions
<which system does what for Kirana and why; how you keep their gates identical>

## 10. Risks, trade-offs and next steps
<at least three risks or trade-offs you accepted, and what you'd do with more time or budget>
EOF_FILE
  python3 -m unittest discover -s tests -q 2>&1 | tail -1
  cd "$W"; ok "kirana-pipeline: app, tests, Dockerfile, sonar-project.properties, PIPELINE.md template"
fi
echo "READY — work in: cd ~/codekerdos/labs/assignment-p5/kirana-pipeline"
START_SH
mv ~/codekerdos/labs/assignment-p5/start-lab.sh.tmp ~/codekerdos/labs/assignment-p5/start-lab.sh && chmod +x ~/codekerdos/labs/assignment-p5/start-lab.sh && ~/codekerdos/labs/assignment-p5/start-lab.sh
````

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📐 The Specification

### Part 1 · Design it: `PIPELINE.md`

Fill in all **10 sections** of the template (no `<…>` line left), **at least 700 words**, with:

- In section 2, a ` ```mermaid ` block with a **`flowchart`** of the whole path from a pull request to production.
- In section 3, a **table** with at least **8 stages**: Stage | Tool | Runs on | Gate: fails when | Evidence kept.
- Every requirement P1–P10 visibly addressed somewhere (the trainer checks this).

### Part 2 · Implement it

| File | Must contain |
|---|---|
| `.github/workflows/ci-cd.yml` | `on:` `pull_request` and `push` to `main`; tests in a **matrix** (3.12 and 3.13); gitleaks; SonarQube Cloud with `sonar.qualitygate.wait=true`; Snyk with `--severity-threshold=high`; `trivy config` and `trivy image … --exit-code 1`; tools installed with `sha256sum -c`; the push to GHCR only `if: github.event_name == 'push'`; a summary job with `if: always()`; a `staging` job with `environment: staging` that runs after the image job |
| `.github/workflows/release.yml` | `on: release: types: [published]`; a job with `environment: production`; SSH with a `known_hosts` file from a variable; runs `deploy.sh` |
| `Jenkinsfile` | `agent { label 'linux' }`; stages for gitleaks, SonarQube (`withSonarQubeEnv` + quality gate wait), Snyk (via `withCredentials`), Trivy config and image; no deployment |
| `deploy/compose.yaml` | The image as `${IMAGE}:${TAG}`; `read_only: true`, `cap_drop: [ALL]`, `no-new-privileges` |
| `deploy/deploy.sh` | Pull and start a tag, check `/health` for that version, roll back to the previous tag and `exit 1` if it isn't healthy |

All three pipeline files must pass `tools/pipeline-check.py` with **no findings**, and nothing in the project may look like a
secret.

> 💡 You've written nearly all of this in labs 0504–0510. Reuse it, adapt it to Kirana (`/opt/kirana`, staging **and** production,
> two Python versions), and make the design document explain your choices.

### Stretch goals

| # | Goal |
|---|---|
| S1 | Every `uses:` in both workflows pinned to a **40-character commit SHA** with the version as a comment |
| S2 | `.github/dependabot.yml` keeping `github-actions`, `pip` and `docker` up to date weekly |
| S3 | `OIDC.md`: a one-page design that removes SSH entirely (GitHub OIDC → IAM role → SSM Run Command), with the IAM trust policy |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Check Your Work

<details>
<summary>👉 <b>Click to view</b> — create <code>check.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/assignment-p5
cat > ~/codekerdos/labs/assignment-p5/check.sh.tmp <<'CHECK_SH'
#!/usr/bin/env bash
# Assignment Phase 5 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/assignment-p5/assignment-result.txt for submission.
# Read-only: it reads your assignment repository and documents on this machine; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=assignment-p5; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
R="$DIR/kirana-pipeline"; PC() { python3 "$DIR/tools/pipeline-check.py" "$@"; }
CICD="$R/.github/workflows/ci-cd.yml"; REL="$R/.github/workflows/release.yml"; JF="$R/Jenkinsfile"
hasall() { F=$1; shift; for w in "$@"; do grep -qF -- "$w" "$F" || return 1; done; }
c_files()   { for f in PIPELINE.md .github/workflows/ci-cd.yml .github/workflows/release.yml Jenkinsfile deploy/compose.yaml deploy/deploy.sh; do [ -s "$R/$f" ] || return 1; done; }
c_doc()     { python3 - "$R/PIPELINE.md" <<'PY'
import re, sys
t = open(sys.argv[1], encoding="utf-8").read()
assert all(re.search(rf"^## {n}\. ", t, re.M) for n in range(1, 11)), "10 sections"
assert not re.search(r"^<[^>]*>$", t, re.M), "template lines left"
assert len(t.split()) >= 700, "at least 700 words"
m = re.search(r"^```mermaid\n(.*?)^```", t, re.M | re.S)
assert m and re.search(r"^\s*(flowchart|graph)\b", m.group(1), re.M), "mermaid flowchart"
PY
}
c_table()   { python3 - "$R/PIPELINE.md" <<'PY'
import re, sys
t = open(sys.argv[1], encoding="utf-8").read()
sec = re.search(r"^## 3\. .*?(?=^## 4\. )", t, re.M | re.S).group(0)
rows = [l for l in sec.splitlines() if l.startswith("|") and not re.match(r"^\|[\s:|-]+\|$", l)]
assert len(rows) - 1 >= 8, "at least 8 stage rows"
assert all(l.count("|") >= 6 for l in rows), "5 columns"
PY
}
c_cicd()    { PC "$CICD" && hasall "$CICD" 'gitleaks git' 'sonarqube-scan-action@' 'sonar.qualitygate.wait=true' 'snyk test' '--severity-threshold=high' 'trivy config' 'trivy image' '--exit-code 1' 'sha256sum -c' "github.event_name == 'push'" 'if: always()' \
              && python3 - "$CICD" <<'PY'
import sys, yaml
d = yaml.safe_load(open(sys.argv[1]))
on = d.get("on", d.get(True))
assert "pull_request" in on and "main" in str(on["push"]), "triggers"
jobs = d["jobs"]
vers = [v for j in jobs.values() for v in (j.get("strategy", {}).get("matrix", {}) or {}).get("python", [])]
assert {"3.12", "3.13"} <= set(map(str, vers)), "matrix 3.12 + 3.13"
def env(j): e = j.get("environment"); return e.get("name") if isinstance(e, dict) else e
st = [j for j in jobs.values() if env(j) == "staging"]
assert st and st[0].get("needs"), "staging job after the image"
PY
}
c_release() { PC "$REL" && hasall "$REL" 'known_hosts' 'deploy.sh' && python3 - "$REL" <<'PY'
import sys, yaml
d = yaml.safe_load(open(sys.argv[1]))
on = d.get("on", d.get(True))
assert "published" in on["release"]["types"]
envs = [(j.get("environment") or {}) for j in d["jobs"].values()]
assert any((e.get("name") if isinstance(e, dict) else e) == "production" for e in envs)
PY
}
c_jenkins() { PC "$JF" && hasall "$JF" "label 'linux'" 'gitleaks' 'withSonarQubeEnv' 'sonar.qualitygate.wait=true' 'withCredentials' 'snyk test' 'trivy config' 'trivy image' && ! grep -qE 'deploy\.sh|docker compose' "$JF"; }
c_deploy()  { hasall "$R/deploy/compose.yaml" '${IMAGE}:${TAG}' 'read_only: true' 'ALL' 'no-new-privileges' && hasall "$R/deploy/deploy.sh" '/health' 'exit 1' && grep -qiE 'PREV|previous' "$R/deploy/deploy.sh"; }
c_secrets() { P='AKIA[0-9A-Z]{16}|-----BEGIN [A-Z ]*PRIVATE KEY-----|gh[pousr]_[A-Za-z0-9]{20,}|github_pat_|sq[pua]_[0-9a-f]{30,}|[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}'
              [ -d "$R/app" ] && ! grep -rIqE --exclude-dir=.git --exclude-dir=.venv "$P" "$R"; }
s_pinned()  { U=$(cat "$CICD" "$REL" 2>/dev/null | grep -E '^[[:space:]]*-?[[:space:]]*uses:'); [ -n "$U" ] && ! printf '%s\n' "$U" | grep -vqE '@[0-9a-f]{40}'; }
s_deps()    { F="$R/.github/dependabot.yml"; [ -s "$F" ] && hasall "$F" 'github-actions' 'pip' 'docker'; }
s_oidc()    { F="$R/OIDC.md"; [ -s "$F" ] && [ "$(wc -w < "$F")" -ge 200 ] && grep -q 'id-token' "$F" && grep -qi 'ssm' "$F"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Assignment Phase 5 · check.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "All six files exist"                             "Part 1 and Part 2" c_files
check 15 core    "PIPELINE.md: 10 sections, 700+ words, flowchart" "Part 1" c_doc
check 5  core    "Stages table: 8+ rows, 5 columns"                "Part 1, section 3" c_table
check 15 core    "ci-cd.yml: every gate, staging, clean review"    "Part 2; run tools/pipeline-check.py" c_cicd
check 10 core    "release.yml: tag, production, pinned host key"   "Part 2" c_release
check 10 core    "Jenkinsfile: same gates, agent label, clean"     "Part 2" c_jenkins
check 5  core    "compose.yaml hardened, deploy.sh rolls back"     "Part 2" c_deploy
check 5  core    "Nothing in the project looks like a secret"      "P7: remove it, and rotate it if it was real" c_secrets
check 5  stretch "S1: every action pinned by commit SHA"           "Stretch S1" s_pinned
check 5  stretch "S2: Dependabot for actions, pip and docker"      "Stretch S2" s_deps
check 5  stretch "S3: OIDC.md (no SSH) design"                     "Stretch S3" s_oidc
line "──────────────────────────────────────────────────────────────────────"
line "Automatic checks: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX   ·   The trainer marks the rest (see Rubric)"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/assignment-result.txt"; echo "Saved to $DIR/assignment-result.txt"
CHECK_SH
mv ~/codekerdos/labs/assignment-p5/check.sh.tmp ~/codekerdos/labs/assignment-p5/check.sh && chmod +x ~/codekerdos/labs/assignment-p5/check.sh
echo "✔ check.sh created. Run it with: ~/codekerdos/labs/assignment-p5/check.sh"
```

</details>

```bash
~/codekerdos/labs/assignment-p5/check.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📊 Rubric (100 points)

| Area | Points | Full marks look like |
|---|---|---|
| Automatic checks | 70 | Every `check.sh` core line is ✅ |
| Design reasoning | 15 | Each choice is tied to a requirement (P2, P4, P10…); trade-offs are honest (the open SSH port, single server, outside services) and there's a credible next step |
| Security thinking | 10 | Secrets per environment and per job, least-privilege tokens, pinned and verified tools, an answer for a leaked key, AI rules (P9) |
| Clarity | 5 | The diagram matches the workflows; tables are complete; a new engineer could operate the pipeline from the document |

> **Pass mark:** 60 / 100.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📤 Submission

1. A zip of the project: `cd ~/codekerdos/labs/assignment-p5 && zip -qr kirana-pipeline.zip kirana-pipeline -x 'kirana-pipeline/.venv/*'`
2. `assignment-result.txt`
3. Stretch: the extra files are inside the zip

Submit before **Phase 6** starts. Together with Mini Project 4 this is a strong portfolio piece: "I designed a DevSecOps pipeline
with gates, environments and rollback, and implemented it on both GitHub Actions and Jenkins."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `check.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| ❌ on `PIPELINE.md` although it's long | A template line `<…>` is left, a heading was renamed (`## 3. Stages and gates` must start with `## 3. `), or the mermaid block isn't a `flowchart` | `grep -nE '^<.*>$' PIPELINE.md`; `grep -n '^## ' PIPELINE.md` |
| ❌ on the stages table | Fewer than 8 rows, or a row with fewer than 5 columns | Count the rows in section 3; every row needs 6 pipe characters |
| ❌ on a workflow, and `pipeline-check.py` shows findings | Old action versions, a secret in `run:`, `\|\| true`, `StrictHostKeyChecking=no`, … | `python3 ~/codekerdos/labs/assignment-p5/tools/pipeline-check.py <file>` and fix each line |
| ❌ on `ci-cd.yml` with no findings | A required piece is missing (matrix, a gate, the staging job's `needs`) | Compare with Part 2's table, one item at a time |
| ❌ *Nothing looks like a secret* | A real-looking token or a private key is in a file | Remove it; if it was ever real, rotate it (lab 0504) |
| `yaml.scanner.ScannerError` | YAML indentation or a `:` inside an unquoted value | Quote the value; spaces only |
