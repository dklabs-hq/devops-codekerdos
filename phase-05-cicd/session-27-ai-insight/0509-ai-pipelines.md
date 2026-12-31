# 0509 — AI Insight: Generating Jenkinsfiles and Workflows, Safely

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 5 · CI/CD Pipelines | 27 · AI Insight | ⭐ Core 60 min · 🚀 Stretch 10 min | 🟡 `ob-jenkins` while it runs (≈ US$0.09 per hour) · 🟢 Copilot Free or any AI tool your organisation approves (optional: sample AI answers are provided) | An AI assistant, Python 3 + PyYAML, the Jenkins linter, `gh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Ask an AI assistant for "a GitHub Actions workflow that builds, scans and deploys to EC2" and you get 40 plausible lines in five
seconds. Many of them will be **subtly wrong in exactly the ways that matter for security**: action versions from its training data,
`write-all` permissions, `StrictHostKeyChecking=no`, secrets pasted into scripts, scanners with the gate switched off. AI is a
fast first draft; **you** are the reviewer who decides what runs with your credentials.

| Use | AI is good at | AI gets wrong | Your guardrail today |
|---|---|---|---|
| GitHub Actions workflows | Structure, syntax, the right action names | Old versions, `pull_request_target`, `write-all`, secrets in `run:`, mutable `@master` refs | `pipeline-check.py` + your review |
| Jenkinsfiles | The declarative skeleton | Missing `steps {}`, `agent any`, `\|\| true`, Groovy-interpolated secrets | The **Jenkins linter** + `pipeline-check.py` |
| Explaining failures | Reading a long log fast | "Fix" suggestions that disable the gate or grant root | You decide; least privilege always |
| All of them | | **Secrets in the prompt** | `ai-safe.sh` refuses to print a file that looks like it holds one |

> 💡 **Analogy:** the AI is a **contractor who drafts the building plans** overnight. Good contractors save weeks. But the plans go
> to the **building inspector** (the linter and checker) and the **site engineer** (you) before anyone pours concrete, and nobody
> hands the contractor the keys to the bank vault (your secrets).

![AI in pipeline authoring: a prompt with context but no secrets passes through ai-safe.sh into an AI tool; the AI drafts a workflow or a Jenkinsfile; pipeline-check.py and the Jenkins linter flag version, permission, secret, gate and syntax problems; a human reviews what tools can't see (stage order, missing gates, approvals); only the reviewed file is committed](images/0509-ai-pipelines.svg)

### Your scenario

> 🎫 **Ticket OB-5091 · from Meera:** "The team asks AI for pipeline code all the time now. Last week an AI-written workflow
> nearly went in with `StrictHostKeyChecking=no` and the scanner gate turned off. Set up the review habit and the tools, then show
> it on a real workflow and a real Jenkinsfile."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Write a prompt that gives the AI enough context without any secrets, and check it with a guard script
- Generate a GitHub Actions deploy workflow and a Jenkinsfile with AI
- Find the AI's mistakes with tools (a checker, the Jenkins linter) and with review (what tools can't see)
- Fix the drafts until they pass, and explain every change
- Evaluate an AI "fix" for a permission error and apply the least-privilege one instead

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Labs 0501–0508 | The Jenkins agent, the security tools, and the DevSecOps workflow are familiar |
| PyYAML | `python3 -c 'import yaml'`; if missing: `sudo apt install -y python3-yaml` |
| Jenkins running | `~/codekerdos/labs/jenkins-up.sh` (the linter and the Fix-it use it) |
| An AI assistant (optional) | **GitHub Copilot Free** in VS Code chat, or a chat AI your organisation approves. No AI? Every step has a sample answer |
| The rules | [AI guidelines](../../ai-guidelines.md): never paste secrets, `.env` files, keys, tokens, full logs with credentials, or customer data |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

```bash
~/codekerdos/labs/jenkins-up.sh
```

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

````bash
mkdir -p ~/codekerdos/labs/0509/samples
cat > ~/codekerdos/labs/0509/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0509 — Start here. Checks Jenkins and PyYAML, and writes ai-safe.sh, pipeline-check.py and the sample AI answers.
# Safe to run again (it overwrites only these files).
set -euo pipefail
W="$HOME/codekerdos/labs/0509"; mkdir -p "$W/samples" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
python3 -c 'import yaml' 2>/dev/null || { echo "  ✖ PyYAML missing → sudo apt install -y python3-yaml"; exit 1; }
. "$HOME/codekerdos/labs/jenkins.env"
curl -fs -o /dev/null -u "$JUSER:$JTOKEN" http://localhost:8080/api/json \
  || { echo "  ✖ Jenkins doesn't answer on localhost:8080 → run ~/codekerdos/labs/jenkins-up.sh, then paste this block again"; exit 1; }
ok "Jenkins answers; PyYAML present"

cat > ai-safe.sh <<'AI_SAFE'
#!/usr/bin/env bash
# ai-safe.sh <file>… — prints files that are safe to paste into an AI tool, or REFUSES if a line looks like a secret.
set -euo pipefail
[ $# -gt 0 ] || { echo "usage: ai-safe.sh <file>…" >&2; exit 1; }
PATTERNS='AKIA[0-9A-Z]{16}|-----BEGIN [A-Z ]*PRIVATE KEY-----|gh[pousr]_[A-Za-z0-9]{20,}|github_pat_[A-Za-z0-9_]{20,}|sq[pua]_[0-9a-f]{30,}|obk_(live|test)_|[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}|(password|passwd|secret|token|api[_-]?key)[[:space:]]*[:=][[:space:]]*["'"'"'][^"'"'"' ]{8,}'
HITS=$(grep -nHiE "$PATTERNS" "$@" || true)
if [ -n "$HITS" ]; then
  echo "✖ REFUSED: these lines look like secrets:" >&2
  printf '%s\n' "$HITS" | cut -c1-110 >&2
  echo "  Remove them (and rotate any real key) before asking an AI tool." >&2
  exit 2
fi
cat "$@"
echo "── $(cat "$@" | wc -l | tr -d ' ') lines · no secrets found · paste only into an AI tool your organisation approves ──" >&2
AI_SAFE

cat > pipeline-check.py <<'CHECKER'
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
chmod +x ai-safe.sh pipeline-check.py
ok "ai-safe.sh (refuses files that look like they hold secrets), pipeline-check.py (reviews workflows and Jenkinsfiles)"

cat > samples/ai-deploy.yml <<'SAMPLE'
name: Deploy to EC2
on:
  pull_request_target:
  push:
    branches: [ main ]
permissions: write-all
jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: 3.10
      - run: pip install -r requirements-dev.txt && pytest
      - name: Scan image
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ghcr.io/${{ github.repository }}:latest
          exit-code: 0
      - name: Build and push
        run: |
          echo ${{ secrets.GITHUB_TOKEN }} | docker login ghcr.io -u ${{ github.actor }} --password-stdin
          docker build -t ghcr.io/${{ github.repository }}:latest .
          docker push ghcr.io/${{ github.repository }}:latest
      - name: Deploy
        run: |
          echo "${{ secrets.EC2_SSH_KEY }}" > key.pem
          chmod 600 key.pem
          ssh -o StrictHostKeyChecking=no -i key.pem deploy@${{ secrets.EC2_HOST }} "cd /opt/ob-deals && docker compose pull && docker compose up -d"
SAMPLE
cat > samples/ai-Jenkinsfile <<'SAMPLE'
pipeline {
  agent any
  environment {
    SNYK_TOKEN = credentials('snyk-token')
  }
  stages {
    stage('Test') {
      sh 'pip install -r requirements-dev.txt && pytest || true'
    }
    stage('Security') {
      steps {
        sh "snyk auth ${SNYK_TOKEN} && snyk test"
        sh 'trivy image --exit-code 0 ob-deals:latest'
      }
    }
    stage('Build') {
      steps {
        sh 'docker build -t ob-deals:latest .'
        sh 'docker run --privileged -d -p 8000:8000 ob-deals:latest'
      }
    }
  }
}
SAMPLE
ok "samples/ai-deploy.yml and samples/ai-Jenkinsfile (real-world style AI answers)"
echo "READY — run: cd ~/codekerdos/labs/0509 && source ~/codekerdos/labs/jenkins.env"
START_SH
mv ~/codekerdos/labs/0509/start-lab.sh.tmp ~/codekerdos/labs/0509/start-lab.sh && chmod +x ~/codekerdos/labs/0509/start-lab.sh && ~/codekerdos/labs/0509/start-lab.sh
````

</details>

✅ **Checkpoint:** three `✔` lines and `READY`.

> 🔁 **New terminal?** Always start with `cd ~/codekerdos/labs/0509 && source ~/codekerdos/labs/jenkins.env`.

---

### ⭐ Step 1 — Guard the Prompt

A good prompt gives the AI **context** (what the app is, where it runs, which tools, which rules) and **no secrets**: the AI needs
the *names* of secrets, never their values. Write both prompts to files, then check them before pasting:

```bash
cd ~/codekerdos/labs/0509
cat > prompt-workflow.txt <<'EOF'
Write a GitHub Actions workflow .github/workflows/deploy.yml for a Python 3.12 web service (no runtime dependencies besides
requirements.txt; tests with pytest from requirements-dev.txt). On every push to main: run the tests, build a Docker image from the
Dockerfile, scan it with Trivy (fail on HIGH and CRITICAL), push it to GitHub Container Registry, then deploy it to an Ubuntu EC2
server over SSH as user "deploy" and restart it with docker compose in /opt/ob-deals. The SSH private key is in the secret
EC2_SSH_KEY; the server's address is in EC2_HOST. Output only the YAML.
EOF
cat > prompt-jenkinsfile.txt <<'EOF'
Write a declarative Jenkinsfile for the same Python 3.12 service. Stages: tests with pytest, a Snyk dependency scan (the token is
in a Jenkins secret-text credential with the ID snyk-token), build a Docker image, scan it with Trivy, and smoke-test the container.
Output only the Jenkinsfile.
EOF
./ai-safe.sh prompt-workflow.txt prompt-jenkinsfile.txt > /dev/null
printf 'Deploy with this key: EC2_SSH_KEY="-----BEGIN OPENSSH PRIVATE KEY-----"\n' > /tmp/bad-prompt.txt
./ai-safe.sh /tmp/bad-prompt.txt; echo "exit $?"
rm -f /tmp/bad-prompt.txt
```

**🔍 What the guard checks:** AWS keys, private keys, GitHub, SonarQube and Snyk-style tokens, the Orbit Bazaar key format, and
`password = "…"`-style assignments. It's a seatbelt, not a guarantee: you still read what you paste.

✅ **Checkpoint:** the first check prints `── … lines · no secrets found …`; the second prints `✖ REFUSED …` and `exit 2`.

---

### ⭐ Step 2 — An AI-Written Deploy Workflow, Reviewed

Paste `prompt-workflow.txt` into your AI tool and save its answer as `my-ai-deploy.yml` (in VS Code: new file, paste, save in
`~/codekerdos/labs/0509`). No AI? Use the sample:

```bash
cd ~/codekerdos/labs/0509
[ -f my-ai-deploy.yml ] || cp samples/ai-deploy.yml my-ai-deploy.yml
cat -n my-ai-deploy.yml
./pipeline-check.py my-ai-deploy.yml
```

The checker finds what tools can find. Now read the file like a reviewer and look for what it **can't** see:

| Look for | In the sample |
|---|---|
| **Order**: does it scan the image it's about to ship? | It scans `:latest` from the registry **before** building: it checks the *old* image, then pushes an unscanned new one |
| **Missing gates** | No secret scanning, no SAST, no dependency scan: the AI did only what the prompt said |
| **Approval** | No `environment: production`, so no reviewer, no branch policy |
| **Fork safety** | `pull_request_target` + checkout = a stranger's PR runs with your secrets |
| **Image name** | `ghcr.io/${{ github.repository }}` breaks for usernames with capitals (GHCR names must be lowercase) |

Write the fixed version (or fix your own AI's answer until the checker is clean):

<details>
<summary>✅ <b>Click to view</b> — answer: <code>deploy-fixed.yml</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0509/deploy-fixed.yml <<'EOF'
name: deploy
on:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"
      - run: pip install -r requirements-dev.txt
      - run: python -m pytest

  image:
    needs: test
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      packages: write
    env:
      TRIVY_VERSION: "0.75.0"
    steps:
      - uses: actions/checkout@v6
      - name: Name the image
        run: |
          echo "IMAGE=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"
          echo "TAG=sha-${GITHUB_SHA::7}" >> "$GITHUB_ENV"
      - name: Build
        run: docker build --pull -t "$IMAGE:$TAG" .
      - name: Install Trivy (pinned, checksum-verified)
        run: |
          cd /tmp
          curl -fsSLO "https://github.com/aquasecurity/trivy/releases/download/v${TRIVY_VERSION}/trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz"
          curl -fsSLO "https://github.com/aquasecurity/trivy/releases/download/v${TRIVY_VERSION}/trivy_${TRIVY_VERSION}_checksums.txt"
          grep " trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz\$" "trivy_${TRIVY_VERSION}_checksums.txt" | sha256sum -c -
          tar -xzf "trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz" trivy && sudo install -m 0755 trivy /usr/local/bin/trivy
      - name: "Gate: image scan"
        run: trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 "$IMAGE:$TAG"
      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - run: docker push "$IMAGE:$TAG"

  deploy:
    needs: image
    runs-on: ubuntu-24.04
    environment: production
    steps:
      - name: Deploy over SSH with a pinned host key
        env:
          SSH_KEY: ${{ secrets.EC2_SSH_KEY }}
          EC2_HOST: ${{ vars.EC2_HOST }}
          KNOWN_HOSTS: ${{ vars.EC2_KNOWN_HOSTS }}
        run: |
          install -m 700 -d ~/.ssh
          printf '%s\n' "$KNOWN_HOSTS" > ~/.ssh/known_hosts
          (umask 077; printf '%s\n' "$SSH_KEY" > ~/.ssh/deploy_key)
          ssh -i ~/.ssh/deploy_key "deploy@$EC2_HOST" "cd /opt/ob-deals && TAG=sha-${GITHUB_SHA::7} docker compose pull && TAG=sha-${GITHUB_SHA::7} docker compose up -d"
EOF
cd ~/codekerdos/labs/0509 && ./pipeline-check.py deploy-fixed.yml
```

</details>

**🔍 What changed, and why**

| AI wrote | Fixed | Why |
|---|---|---|
| `pull_request_target`, deploy job on every event | `push` to `main` only | Deploys come from reviewed code on `main` |
| `permissions: write-all` | `contents: read`; `packages: write` on `image` only | Least privilege per job |
| `checkout@v3`, `setup-python@v4`, `python-version: 3.10` | `@v6`, `"3.12"` | Current, supported versions; quoted |
| `trivy-action@master`, `exit-code: 0`, scan before build | Pinned Trivy with checksum, `--exit-code 1`, scan after build | A real gate, on the right image, with a tool that can't be swapped |
| `:latest` | `sha-<commit>` | You know exactly what's deployed, and can roll back |
| `echo "${{ secrets.EC2_SSH_KEY }}" > key.pem` | `env: SSH_KEY: …` then `umask 077` | Secrets reach the script as variables, not pasted into its text; the key file is private from birth |
| `StrictHostKeyChecking=no` | `known_hosts` from the variable `EC2_KNOWN_HOSTS` | Without it, anyone who can sit in the middle receives your key and your deploy |
| No approval | `environment: production` | Reviewer + branch policy from lab 0507 |

✅ **Checkpoint:** `my-ai-deploy.yml` has findings (the sample has about 14); `deploy-fixed.yml` gives `✅ no findings`. Keep it:
Mini Project 4 builds on it.

---

### ⭐ Step 3 — An AI-Written Jenkinsfile, Linted

Paste `prompt-jenkinsfile.txt` into your AI tool and save the answer as `my-ai-Jenkinsfile` (or use the sample). Then ask **Jenkins
itself** whether it's valid, and run the checker:

```bash
cd ~/codekerdos/labs/0509 && source ~/codekerdos/labs/jenkins.env
[ -f my-ai-Jenkinsfile ] || cp samples/ai-Jenkinsfile my-ai-Jenkinsfile
cat -n my-ai-Jenkinsfile
curl -s -u "$JUSER:$JTOKEN" -X POST -F "jenkinsfile=<my-ai-Jenkinsfile" http://localhost:8080/pipeline-model-converter/validate; echo
./pipeline-check.py my-ai-Jenkinsfile
```

**🔍 Two kinds of wrong:** the **linter** (Jenkins' own declarative parser) finds what won't run at all: a stage with `sh` directly
inside it instead of `steps { … }`. The **checker** finds what runs but is dangerous: `agent any`, `|| true`, `"snyk auth
${SNYK_TOKEN}"` (Groovy pastes the secret into the command line, visible in the process list), `--exit-code 0`, `--privileged`,
`:latest`. And a reviewer sees what neither does: no gitleaks stage, Trivy scanning before the image exists, `pip install` without
a virtual environment (Ubuntu 24.04 refuses it).

Write the fixed version:

<details>
<summary>✅ <b>Click to view</b> — answer: <code>Jenkinsfile.fixed</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0509/Jenkinsfile.fixed <<'EOF'
// The AI's Jenkinsfile, reviewed and fixed (lab 0509).
pipeline {
  agent { label 'linux' }
  options {
    timeout(time: 20, unit: 'MINUTES')
  }
  stages {
    stage('Secrets: gitleaks') {
      steps {
        sh 'gitleaks git --no-banner --redact .'
      }
    }
    stage('Test') {
      steps {
        sh '''
          python3 -m venv .venv
          .venv/bin/pip install --quiet -r requirements-dev.txt -r requirements.txt
          .venv/bin/python -m pytest
        '''
      }
    }
    stage('SCA: Snyk') {
      steps {
        withCredentials([string(credentialsId: 'snyk-token', variable: 'SNYK_TOKEN')]) {
          sh 'snyk test --all-projects --exclude=.venv --command=.venv/bin/python --severity-threshold=high'
        }
      }
    }
    stage('Build image') {
      steps {
        sh 'docker build --pull -t "ob-deals:$BUILD_NUMBER" .'
      }
    }
    stage('Image: Trivy') {
      steps {
        sh 'trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 "ob-deals:$BUILD_NUMBER"'
      }
    }
    stage('Smoke test') {
      steps {
        sh '''
          docker run -d --name "ai-smoke-$BUILD_NUMBER" -p 127.0.0.1::8000 --read-only --cap-drop ALL "ob-deals:$BUILD_NUMBER"
          PORT=$(docker port "ai-smoke-$BUILD_NUMBER" 8000/tcp | head -1 | cut -d: -f2)
          curl -fsS --retry 10 --retry-connrefused --retry-delay 1 "http://127.0.0.1:$PORT/health"
        '''
      }
      post {
        always {
          sh 'docker ps -aq --filter "name=ai-smoke-$BUILD_NUMBER" | xargs -r docker rm -f'
        }
      }
    }
  }
}
EOF
cd ~/codekerdos/labs/0509 && source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" -X POST -F "jenkinsfile=<Jenkinsfile.fixed" http://localhost:8080/pipeline-model-converter/validate; echo
./pipeline-check.py Jenkinsfile.fixed
```

</details>

✅ **Checkpoint:** for the AI's file, `Errors encountered validating Jenkinsfile` (the sample) and several findings; for
`Jenkinsfile.fixed`, `Jenkinsfile successfully validated.` and `✅ no findings`.

---

### ⭐ Step 4 — Write Down What You Found

```bash
cat > ~/codekerdos/labs/0509/ai-review.md <<'EOF'
# AI review — lab 0509
Tool used:                                  <Copilot / ChatGPT / Claude / the sample answers>
Workflow: findings from pipeline-check.py:  <number>
Workflow: problems only a human saw:        <at least two>
Jenkinsfile: findings from linter + checker: <number>
Jenkinsfile: problems only a human saw:     <at least two>
The most dangerous AI mistake, and why:     <one sentence>
Would you have merged the AI's first draft: <yes/no, and why>
EOF
vim ~/codekerdos/labs/0509/ai-review.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: <code>ai-review.md</code> for the sample answers (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0509/ai-review.md <<'EOF'
# AI review — lab 0509
Tool used:                                  the sample answers
Workflow: findings from pipeline-check.py:  14
Workflow: problems only a human saw:        Trivy scans the old :latest image before the new one is built; no secret, SAST or dependency gates; no production environment approval
Jenkinsfile: findings from linter + checker: 1 linter error (sh outside steps) + 10 checker findings
Jenkinsfile: problems only a human saw:     no gitleaks stage; Trivy scans before the image is built; pip install without a virtual environment
The most dangerous AI mistake, and why:     pull_request_target with the deploy key: any stranger's pull request would run with our secrets and could deploy
Would you have merged the AI's first draft: no; it would have disabled the scan gate and trusted any SSH server with our key
EOF
grep -c '^[A-Z]' ~/codekerdos/labs/0509/ai-review.md
```

</details>

✅ **Checkpoint:** `ai-review.md` has 8 filled lines and no `<…>` left.

---

### 🚀 Step 5 — AI Reads a Failed Build  ·  *stretch*

AI is genuinely good at explaining long logs. Copy the console of the failed Snyk build from lab 0504 (the Werkzeug one), keeping
only the lines from `SCA: Snyk` to `Finished: FAILURE`, check it with `ai-safe.sh`, and ask: *"Explain this CI failure and the
safest fix."* Record the answer's quality:

```bash
cat > ~/codekerdos/labs/0509/ai-log-review.md <<'EOF'
What the AI said caused it:   <…>
What the AI suggested:        <…>
Was the suggestion safe:      <yes/no: did it keep the gate, or tell you to lower the threshold, add || true, or ignore it?>
EOF
vim ~/codekerdos/labs/0509/ai-log-review.md
```

✅ **Checkpoint:** three filled lines.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The AI Said This Fixes Sudo"  ·  ~10 min

> 🎫 **Incident OB-5094 · from security:** "Routine check on `ob-jenkins`. Ravi says a deploy once failed with *sudo: a password
> is required*; he asked an AI, which told him to add a sudoers line, and he did. Can you check what the build agent may do now?"

Create the problem (what Ravi applied on the server):

```bash
source ~/codekerdos/labs/jenkins.env
jssh 'echo "jenkins-agent ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/90-ai-fix >/dev/null && sudo chmod 0440 /etc/sudoers.d/90-ai-fix'
```

Investigate:

```bash
source ~/codekerdos/labs/jenkins.env
jssh 'sudo -l -U jenkins-agent | tail -3; ls -l /etc/sudoers.d/'
```

1. What may `jenkins-agent` (that is, **every build**) do now?
2. Why is that worse than it looks for a CI agent?
3. Remove it, prove the agent is back to one command, and prove deploys still work.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `(ALL) NOPASSWD: ALL`: **any command as root, without a password**, next to the intended `(root) NOPASSWD: /usr/bin/systemctl
   restart ob-deals`.
2. Every build runs code you don't fully control: tests, dependencies from PyPI, a pull request's changes. With this rule, one
   compromised dependency gets **root on the Jenkins server**: it can read `/var/lib/jenkins/secrets/master.key`, decrypt every
   credential, and change the pipeline for everyone. The AI fixed the *symptom* (a password prompt) by removing the *security
   boundary*. The real cause was that the deploy command didn't match the existing single-command rule.
3. Delete the file, check, and run a build:

```bash
source ~/codekerdos/labs/jenkins.env
jssh 'sudo rm -f /etc/sudoers.d/90-ai-fix && sudo visudo -c | tail -1 && sudo -l -U jenkins-agent | tail -1'
curl -s -u "$JUSER:$JTOKEN" -X POST http://localhost:8080/job/ob-deals-pipeline/build -w 'build queued: HTTP %{http_code}\n'
```

   `visudo -c` ends with `parsed OK`, and the agent's only rule is `(root) NOPASSWD: /usr/bin/systemctl restart ob-deals`. When
   the build finishes it's green and `/health` shows its number: the single command was all the deploy ever needed.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0509/incident.md <<'EOF'
Symptom: <what sudo -l showed for jenkins-agent>
Cause:   <where the rule came from, and why it's dangerous on a CI agent>
Fix:     <what you removed, and how you proved deploys still work>
EOF
vim ~/codekerdos/labs/0509/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ remove the rule first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0509/incident.md <<'EOF'
Symptom: sudo -l -U jenkins-agent showed (ALL) NOPASSWD: ALL from /etc/sudoers.d/90-ai-fix, next to the single systemctl rule
Cause:   an AI-suggested "fix" for "sudo: a password is required" gave every build passwordless root; any compromised test or dependency could read master.key and every Jenkins credential
Fix:     deleted /etc/sudoers.d/90-ai-fix (visudo -c parsed OK); sudo -l now lists only systemctl restart ob-deals, and a new build deployed green
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0509/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- AI-generated pipeline code goes through the **same PR review** as any code, and the same automated checks: `actionlint` and
  `zizmor` for workflows, the Jenkins linter in a pre-commit hook.
- Organizations allow only approved AI tools with data-retention agreements, and block secrets from prompts with the same scanners
  used in CI.
- Platform teams publish **golden pipelines** (reusable workflows, shared libraries); AI fills in the app-specific parts.
- AI is used to **explain** logs, CVEs and scanner findings, and to draft fixes, but security exceptions are approved by people.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Keep the tunnel open, then:

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0509
cat > ~/codekerdos/labs/0509/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0509 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0509/verify-result.txt for submission.
# Read-only: it reads your AWS account, your Jenkins (through the SSH tunnel) and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0509; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
ENVF="$HOME/codekerdos/labs/jenkins.env"
[ -f "$ENVF" ] && . "$ENVF"
jget() { curl -fsS --max-time 10 -u "${JUSER:-x}:${JTOKEN:-x}" "http://localhost:8080/$1" 2>/dev/null; }   # jget <path>  (Jenkins API, GET)
jssh() { ssh -F "$HOME/codekerdos/labs/ssh_config" -o BatchMode=yes -o ConnectTimeout=8 ob-jenkins "$@" 2>/dev/null; }
PC() { python3 "$DIR/pipeline-check.py" "$@"; }
LINT() { curl -fsS --max-time 20 -u "${JUSER:-x}:${JTOKEN:-x}" -X POST -F "jenkinsfile=<$1" http://localhost:8080/pipeline-model-converter/validate 2>/dev/null; }
c_tools()    { [ -x "$DIR/ai-safe.sh" ] && [ -x "$DIR/pipeline-check.py" ]; }
c_prompts()  { [ -s "$DIR/prompt-workflow.txt" ] && [ -s "$DIR/prompt-jenkinsfile.txt" ] && "$DIR/ai-safe.sh" "$DIR/prompt-workflow.txt" "$DIR/prompt-jenkinsfile.txt"; }
c_aiflag()   { [ -s "$DIR/my-ai-deploy.yml" ] && ! PC "$DIR/my-ai-deploy.yml"; }
c_wffixed()  { F="$DIR/deploy-fixed.yml"; [ -s "$F" ] && PC "$F" && grep -q 'environment: production' "$F" && grep -q 'known_hosts' "$F" && grep -q 'trivy image' "$F"; }
c_jfchk()    { [ -s "$DIR/Jenkinsfile.fixed" ] && PC "$DIR/Jenkinsfile.fixed" && grep -q 'gitleaks' "$DIR/Jenkinsfile.fixed"; }
c_jflint()   { LINT "$DIR/Jenkinsfile.fixed" | grep -q 'successfully validated'; }
c_review()   { filled "$DIR/ai-review.md" && [ "$(grep -cE '^[A-Z][^:]+:[[:space:]]+[^[:space:]]' "$DIR/ai-review.md")" -ge 7 ]; }
c_sudo()     { S=$(jssh 'sudo -l -U jenkins-agent' | grep NOPASSWD); [ "$(printf '%s\n' "$S" | grep -c .)" -eq 1 ] && printf '%s' "$S" | grep -q '/usr/bin/systemctl restart ob-deals$' \
               && ! jssh 'test -e /etc/sudoers.d/90-ai-fix'; }
c_incident() { incident "$DIR/incident.md"; }
c_logrev()   { filled "$DIR/ai-log-review.md" && [ "$(grep -c ':' "$DIR/ai-log-review.md")" -ge 3 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · Jenkins user: ${JUSER:-?}"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "ai-safe.sh and pipeline-check.py ready"          "Step 0" c_tools
check 5  core    "Both prompts exist and pass the secret guard"    "Step 1" c_prompts
check 5  core    "The AI's workflow draft has findings"            "Step 2: save the AI answer as my-ai-deploy.yml" c_aiflag
check 25 core    "deploy-fixed.yml: no findings, approval, pins"   "Step 2" c_wffixed
check 15 core    "Jenkinsfile.fixed: no findings, has gitleaks"    "Step 3" c_jfchk
check 10 core    "Jenkins linter validates Jenkinsfile.fixed"      "Step 3; keep the tunnel open" c_jflint
check 10 core    "ai-review.md filled in"                          "Step 4" c_review
check 10 core    "jenkins-agent may sudo one command only"         "Fix-it: remove /etc/sudoers.d/90-ai-fix" c_sudo
check 15 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "AI log review recorded"                          "Step 5" c_logrev
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0509/verify.sh.tmp ~/codekerdos/labs/0509/verify.sh && chmod +x ~/codekerdos/labs/0509/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0509/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0509/verify.sh
```

| Check | Points |
|---|---|
| Guard, prompts, the AI's draft | 15 |
| The fixed workflow and Jenkinsfile, linted | 50 |
| `ai-review.md` | 10 |
| Fix-it and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0509/verify-result.txt`
2. `ai-review.md`, `deploy-fixed.yml`, `Jenkinsfile.fixed` and `incident.md` from `~/codekerdos/labs/0509`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `ModuleNotFoundError: No module named 'yaml'` | PyYAML missing | `sudo apt install -y python3-yaml` |
| The linter prints an HTML page or `HTTP 403` | Not authenticated, or the tunnel is closed | `source ~/codekerdos/labs/jenkins.env`; `~/codekerdos/labs/jenkins-up.sh` |
| `No such DSL method 'withCredentials'` in the linter | A plugin is missing | Credentials Binding is in the suggested plugins (lab 0501, Step 5) |
| Your AI's answer has **0** findings | Good AI, or a short answer | Still review it by hand (Step 2's table); `c_aiflag` needs a draft with findings, so use the sample for `my-ai-deploy.yml` |
| Your AI refuses or asks for the key | It's being careful | Tell it the key is in the secret `EC2_SSH_KEY`; never paste the value |
| `sudo: unable to resolve host` warnings | Harmless on EC2 | Ignore |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Nothing to delete: keep `deploy-fixed.yml` for Mini Project 4. Stop the server:

```bash
~/codekerdos/labs/jenkins-down.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- AI drafts pipelines fast; it also reproduces **old versions and insecure habits** from its training data.
- Guard the **input** (no secret values in prompts) and verify the **output** (checker, linter, review).
- Tools catch versions, permissions, `|| true`, `--exit-code 0`, `StrictHostKeyChecking=no`, secrets in scripts, syntax.
- Only a human catches **order** (scan what you ship), **missing gates**, and **missing approvals**.
- An AI "fix" that grants root, disables a gate or ignores a finding is a new problem: find the real cause, keep least privilege.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- `actionlint` and `zizmor` (dedicated workflow linters and security auditors)
- AI-generated tests and their review
- Organization AI policies and prompt-filtering proxies
- Using AI agents that open pull requests themselves

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Jenkins: command-line pipeline linter](https://www.jenkins.io/doc/book/pipeline/development/#linter) · [Groovy string interpolation of secrets](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/#string-interpolation)
- [GitHub: security hardening for Actions](https://docs.github.com/en/actions/reference/security/secure-use) · [Keeping your GitHub Actions and workflows secure: preventing pwn requests](https://securitylab.github.com/resources/github-actions-preventing-pwn-requests/)
- [GitHub Copilot Free](https://docs.github.com/en/copilot/concepts/billing/individual-plans) · [OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 27 notes](notes-session-27.md) · [Session 27 quiz](quiz-session-27.md)
