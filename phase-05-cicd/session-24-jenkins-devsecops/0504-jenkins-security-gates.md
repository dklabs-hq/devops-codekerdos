# 0504 — DevSecOps in Jenkins: Secrets, Code and Dependency Gates

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 5 · CI/CD Pipelines | 24 · DevSecOps with Jenkins | ⭐ Core 70 min · 🚀 Stretch 10 min | 🟡 `ob-jenkins` while it runs (≈ US$0.09 per hour) · 🟢 SonarQube Cloud and Snyk: free plans, free for public repositories | gitleaks, SonarQube Cloud, Snyk, Jenkins SonarQube Scanner plugin, `pytest-cov` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

**DevSecOps** means security checks run **inside** the pipeline, on every change, automatically, instead of a security review
weeks after release. Each check is a **gate**: if it finds something serious, the pipeline stops and nothing is deployed.
Today the `ob-deals` pipeline gets three gates in front of Deploy.

| Gate | Question it answers | Tool | Fails the build when |
|---|---|---|---|
| **Secret scanning** | Did someone commit a password, key or token? | **gitleaks** | Any secret is found in the Git history |
| **SAST** (static application security testing) + quality | Is our *own code* vulnerable, buggy, untested? | **SonarQube Cloud** | The **quality gate** fails (new bugs, vulnerabilities, unreviewed hotspots, coverage below 80% on new code, …) |
| **SCA** (software composition analysis) | Do the *libraries we use* have known vulnerabilities (CVEs)? | **Snyk** | A dependency has a **high** or **critical** vulnerability |

| Word | Meaning |
|---|---|
| **Shift left** | Find problems as early (as far "left" in the pipeline) as possible: cheaper and faster to fix |
| **Quality gate** | A set of conditions a project must meet (SonarQube's default: *Sonar way*) |
| **Security gate** | A pipeline stage that stops on findings above a threshold |
| **CVE** | A public ID for a known vulnerability (`CVE-2023-25577`); severity from **low** to **critical** |
| **False positive** | A finding that isn't a real problem: documented and suppressed, never silenced by turning the scanner off |

> 💡 **Analogy:** an airport. **gitleaks** is the check that nobody packed a weapon (a secret) in their bag; **SonarQube** inspects
> the plane you built yourself; **Snyk** checks that the spare parts you bought from suppliers aren't on a recall list. The plane
> doesn't leave until all three say yes.

![The DevSecOps pipeline in Jenkins: Secrets scan with gitleaks, Setup, Test with coverage, SAST with SonarQube Cloud and its quality gate, SCA with Snyk at high severity, then Package, Deploy and Notify; any gate that fails stops the pipeline before Deploy; tokens come from Jenkins credentials; reports are archived](images/0504-jenkins-devsecops.svg)

### Your scenario

> 🎫 **Ticket OB-5041 · from security:** "Last quarter a competitor leaked an API key in a public repository and a dependency with
> a known remote-code-execution bug went to production. Not here. Every `ob-deals` build must scan for secrets, check our code and
> our dependencies, and refuse to deploy if anything serious turns up."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain secret scanning, SAST and SCA, and where each runs in a pipeline
- Install security tools on an agent with **checksum verification**
- Connect Jenkins to SonarQube Cloud and fail the pipeline on the **quality gate**
- Run Snyk with a token from Jenkins credentials and fail on high-severity vulnerabilities
- Fix a vulnerable dependency by upgrading it, and prove the gate opens again
- Respond to a committed secret: remove, rotate, and record the historical finding

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0503](../session-23-jenkins/0503-harden-jenkins.md) done | `agent-1` online; `ob-deals-pipeline` runs on it |
| A **SonarQube Cloud** account | Step 2 creates it: [sonarcloud.io](https://sonarcloud.io) → **Log in with GitHub** (free) |
| A **Snyk** account | Step 2 creates it: [app.snyk.io](https://app.snyk.io) → **Sign up with GitHub** (free plan) |

> 🔐 You'll create two **tokens** today. They go into Jenkins credentials only: never into Git, the terminal history, chats or AI
> tools.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

```bash
~/codekerdos/labs/jenkins-up.sh
```

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0504
cat > ~/codekerdos/labs/0504/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0504 — Start here. Checks Jenkins and the agent, clones ob-deals-api, and writes the script that installs gitleaks and
# Snyk on ob-jenkins (with checksum checks). Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0504"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
. "$HOME/codekerdos/labs/jenkins.env"
curl -fs -o /dev/null -u "$JUSER:$JTOKEN" http://localhost:8080/api/json \
  || { echo "  ✖ Jenkins doesn't answer on localhost:8080 → run ~/codekerdos/labs/jenkins-up.sh, then paste this block again"; exit 1; }
curl -fs -u "$JUSER:$JTOKEN" 'http://localhost:8080/computer/api/json?tree=computer[displayName,offline]' | grep -q '"agent-1","offline":false' \
  || { echo "  ✖ agent-1 isn't online → lab 0503, Step 2 (or Nodes → agent-1 → Launch agent)"; exit 1; }
ok "Jenkins answers, agent-1 is online"
REPO="$GHUSER/ob-deals-api"
if [ -d ob-deals-api/.git ]; then git -C ob-deals-api pull -q --ff-only && ok "ob-deals-api updated"
else gh repo clone "$REPO" ob-deals-api -- -q && ok "cloned $REPO"; fi
echo "export REPO=$REPO GHUSER=$GHUSER" > env.sh
cat > setup-scanners.sh <<'SETUP'
#!/usr/bin/env bash
# Installs gitleaks (pinned version) and the Snyk CLI on ob-jenkins, verifying each download's SHA-256 checksum. Runs as root.
set -euo pipefail
T=$(mktemp -d) && cd "$T"
GL=8.30.1
curl -fsSLO "https://github.com/gitleaks/gitleaks/releases/download/v$GL/gitleaks_${GL}_linux_x64.tar.gz"
curl -fsSLO "https://github.com/gitleaks/gitleaks/releases/download/v$GL/gitleaks_${GL}_checksums.txt"
grep " gitleaks_${GL}_linux_x64.tar.gz\$" "gitleaks_${GL}_checksums.txt" | sha256sum -c -
tar -xzf "gitleaks_${GL}_linux_x64.tar.gz" gitleaks && install -m 0755 gitleaks /usr/local/bin/gitleaks
curl -fsSLO https://downloads.snyk.io/cli/stable/snyk-linux
curl -fsSLO https://downloads.snyk.io/cli/stable/sha256sums.txt.asc
grep ' snyk-linux$' sha256sums.txt.asc | sha256sum -c -
install -m 0755 snyk-linux /usr/local/bin/snyk
cd / && rm -rf "$T"
echo "--- installed:"; gitleaks version; snyk --version
SETUP
ok "setup-scanners.sh (gitleaks 8.30.1 + Snyk CLI, checksum-verified)"
echo "READY — run: source ~/codekerdos/labs/0504/env.sh && source ~/codekerdos/labs/jenkins.env"
START_SH
mv ~/codekerdos/labs/0504/start-lab.sh.tmp ~/codekerdos/labs/0504/start-lab.sh && chmod +x ~/codekerdos/labs/0504/start-lab.sh && ~/codekerdos/labs/0504/start-lab.sh
```

</details>

✅ **Checkpoint:** `Jenkins answers, agent-1 is online`, `setup-scanners.sh …`, `READY`.

> 🔁 **New terminal?** Always start with `source ~/codekerdos/labs/0504/env.sh && source ~/codekerdos/labs/jenkins.env`.

---

### ⭐ Step 1 — Install the Scanners on the Agent, Verified

```bash
source ~/codekerdos/labs/0504/env.sh && source ~/codekerdos/labs/jenkins.env && cd ~/codekerdos/labs/0504
cat setup-scanners.sh
jssh 'sudo bash -s' < setup-scanners.sh
```

**🔍 Why check a checksum?** Security tools run with access to your code and your CI secrets, which makes them a favourite target.
In March 2026 attackers published a poisoned release of a popular scanner (Trivy v0.69.4) and moved existing version tags of its
GitHub Action to malware for about 12 hours; pipelines that pulled "latest" sent their secrets to the attackers. So: **pin a
version**, **verify the checksum** the project publishes, and update deliberately.

✅ **Checkpoint:** two `OK` lines from `sha256sum -c`, then `8.30.1` and a Snyk version like `1.13xx.x`.

---

### ⭐ Step 2 — Accounts and Tokens: SonarQube Cloud and Snyk

**SonarQube Cloud** (in the browser):

1. [sonarcloud.io](https://sonarcloud.io) → **Log in with GitHub** → **Import an organization** → choose **your personal
   account** → install the SonarQube Cloud app for **Only select repositories: `ob-deals-api`** → choose the **Free** plan →
   **Create organization**.
2. **Analyze a new project** → tick `ob-deals-api` → **Set up** → new code: **Previous version** → **Create project**.
3. In the project: **Administration** → **Analysis Method** → switch **Automatic Analysis off** (we analyse from CI; both at once
   would conflict).
4. In the project: **Information** (bottom left). Note the **Organization Key** and the **Project Key**.
5. Top right: your avatar → **My Account** → **Security** → token name `jenkins-ob-deals` → **Generate Token** → copy it.

**Snyk** (in the browser):

1. [app.snyk.io](https://app.snyk.io) → **Sign up** with GitHub → free plan. (Skip the "import projects" wizard: we scan from CI.)
2. Bottom left: your name → **Account settings** → **Auth Token** (or **Personal access tokens** → **Generate**) → copy it.

Now store both tokens in Jenkins as **Secret text** credentials (**Manage Jenkins → Credentials → System → Global credentials →
Add Credentials**):

| ID | Secret | Description |
|---|---|---|
| `sonar-token` | the SonarQube Cloud token | SonarQube Cloud analysis (lab 0504) |
| `snyk-token` | the Snyk token | Snyk CLI (lab 0504) |

```bash
source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" 'http://localhost:8080/manage/credentials/store/system/domain/_/api/json?depth=1&tree=credentials[id,typeName]'; echo
```

✅ **Checkpoint:** the list includes `sonar-token` and `snyk-token` (Secret text), next to `ob-notify-webhook` and `agent-1-ssh`.

---

### ⭐ Step 3 — Connect Jenkins to SonarQube Cloud

1. **Manage Jenkins** → **Plugins** → **Available plugins** → **SonarQube Scanner** → **Install**.
2. **Manage Jenkins** → **System** → **SonarQube servers**: tick **Environment variables** (*Enable injection of SonarQube server
   configuration as build environment variables*) → **Add SonarQube**: Name `SonarQube Cloud` · Server URL `https://sonarcloud.io`
   · Server authentication token `sonar-token` → **Save**.
3. **Manage Jenkins** → **Tools** → **SonarQube Scanner installations** → **Add SonarQube Scanner**: Name `sonar-scanner`, tick
   **Install automatically** (from Maven Central, latest version) → **Save**.

Then put the project's SonarQube settings in the repository. Paste your keys from Step 2 when asked:

```bash
source ~/codekerdos/labs/0504/env.sh && cd ~/codekerdos/labs/0504/ob-deals-api
printf 'SonarQube Cloud Organization Key: '; read -r SONAR_ORG
printf 'SonarQube Cloud Project Key: '; read -r SONAR_KEY
cat > sonar-project.properties <<EOF
# SonarQube Cloud settings for the ob-deals service (lab 0504). No secrets here: the token comes from Jenkins.
sonar.organization=$SONAR_ORG
sonar.projectKey=$SONAR_KEY
sonar.projectName=ob-deals-api
sonar.sources=app
sonar.tests=tests
sonar.python.version=3.12
sonar.python.coverage.reportPaths=reports/coverage.xml
EOF
printf 'pytest==9.2.0\npytest-cov==7.1.0\n' > requirements-dev.txt
cat sonar-project.properties requirements-dev.txt
```

✅ **Checkpoint:** `sonar-project.properties` shows your organization and project keys; `requirements-dev.txt` has `pytest` and
`pytest-cov`.

---

### ⭐ Step 4 — The Pipeline With Three Gates

```bash
source ~/codekerdos/labs/0504/env.sh && cd ~/codekerdos/labs/0504/ob-deals-api
cat > Jenkinsfile <<'EOF'
// Jenkinsfile — the ob-deals pipeline with security gates: secrets → test → SAST → SCA → package → deploy.
pipeline {
  agent { label 'linux' }

  options {
    timestamps()
    ansiColor('xterm')
    timeout(time: 20, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '20'))
    disableConcurrentBuilds()
  }

  environment {
    APP_DIR      = '/opt/ob-deals'
    SCANNER_HOME = tool 'sonar-scanner'
  }

  stages {
    stage('Secrets: gitleaks') {
      steps {
        sh 'mkdir -p reports && gitleaks git --no-banner --redact --verbose --report-format sarif --report-path reports/gitleaks.sarif .'
      }
    }

    stage('Setup') {
      steps {
        sh '''
          python3 -m venv .venv
          .venv/bin/pip install --quiet -r requirements-dev.txt
          if [ -f requirements.txt ]; then .venv/bin/pip install --quiet -r requirements.txt; fi
        '''
      }
    }

    stage('Test') {
      steps {
        sh '.venv/bin/python -m pytest --junitxml=reports/junit.xml --cov=app --cov-report=xml:reports/coverage.xml'
      }
    }

    stage('SAST: SonarQube') {
      steps {
        withSonarQubeEnv('SonarQube Cloud') {
          sh '"$SCANNER_HOME/bin/sonar-scanner" -Dsonar.qualitygate.wait=true -Dsonar.qualitygate.timeout=300'
        }
      }
    }

    stage('SCA: Snyk') {
      steps {
        withCredentials([string(credentialsId: 'snyk-token', variable: 'SNYK_TOKEN')]) {
          sh 'snyk test --all-projects --exclude=.venv,reports --command=.venv/bin/python --severity-threshold=high'
        }
      }
    }

    stage('Package') {
      steps {
        sh 'mkdir -p dist && tar --exclude=__pycache__ -czf "dist/ob-deals-${BUILD_NUMBER}.tar.gz" app'
        archiveArtifacts artifacts: 'dist/*.tar.gz', fingerprint: true
      }
    }

    stage('Deploy') {
      steps {
        sh '''
          REL="$APP_DIR/releases/$BUILD_NUMBER"
          mkdir -p "$REL"
          tar -xzf "dist/ob-deals-$BUILD_NUMBER.tar.gz" -C "$REL"
          echo "APP_VERSION=build-$BUILD_NUMBER" > "$REL/version.env"
          ln -sfn "$REL" "$APP_DIR/current"
          sudo /usr/bin/systemctl restart ob-deals
          curl -fsS --retry 10 --retry-connrefused --retry-delay 1 http://localhost:8000/health
        '''
      }
    }

    stage('Notify') {
      steps {
        withCredentials([string(credentialsId: 'ob-notify-webhook', variable: 'HOOK')]) {
          sh 'echo "Would POST the result of build $BUILD_NUMBER to $HOOK"'
        }
      }
    }
  }

  post {
    always {
      junit allowEmptyResults: true, testResults: 'reports/junit.xml'
      archiveArtifacts artifacts: 'reports/**', allowEmptyArchive: true
    }
    success {
      echo "✅ Build ${env.BUILD_NUMBER} passed every gate and is live"
    }
    failure {
      echo "❌ Build ${env.BUILD_NUMBER} stopped at a gate: the live version was not changed"
    }
  }
}
EOF
git add Jenkinsfile sonar-project.properties requirements-dev.txt
git commit -m "OB-5042: security gates: gitleaks, SonarQube quality gate, Snyk"
git push
```

**🔍 The new stages**

| Stage | Command | Gate |
|---|---|---|
| Secrets: gitleaks | `gitleaks git --redact …` scans **every commit** in the history | Exit 1 on any finding. `--redact` keeps the secret out of the Jenkins log |
| Test | `pytest --cov=app --cov-report=xml:…` | Tests as before, plus a **coverage** report for SonarQube |
| SAST: SonarQube | `withSonarQubeEnv('SonarQube Cloud')` passes the server and token; `sonar.qualitygate.wait=true` makes the scanner **wait for the quality gate** and fail if it's red | SonarQube Cloud can't call our private Jenkins back (no webhook), so the scanner waits instead |
| SCA: Snyk | `snyk test --all-projects --command=.venv/bin/python` checks the packages installed in the venv | Exit 1 on **high** or **critical** |
| `post always` | Archives `reports/**` (gitleaks SARIF, JUnit, coverage) | Evidence for every build, pass or fail |

Wait for the polled build (about 2 minutes, a little longer the first time: the scanner downloads itself), then:

```bash
source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" http://localhost:8080/job/ob-deals-pipeline/lastBuild/consoleText \
  | grep -E 'no leaks found|leaks found|QUALITY GATE STATUS|vulnerable paths|Tested [0-9]+ |Finished:'
```

👀 On SonarQube Cloud: the `ob-deals-api` project now shows **Passed**, with Reliability, Security, Maintainability, Coverage and
Duplications. On the Jenkins job page, a SonarQube badge links to it.

✅ **Checkpoint:** `no leaks found`, `QUALITY GATE STATUS: PASSED`, Snyk `no vulnerable paths found`, `Finished: SUCCESS`.

---

### ⭐ Step 5 — Prove the Dependency Gate Bites

> 🎫 **Ticket OB-5043 · from Asha:** "The admin page will use Werkzeug. I pinned the version from the tutorial I followed."

```bash
source ~/codekerdos/labs/0504/env.sh && cd ~/codekerdos/labs/0504/ob-deals-api
git pull -q --ff-only
printf '# Runtime dependencies of the deals service\nWerkzeug==2.2.2\n' > requirements.txt
git add requirements.txt && git commit -m "OB-5043: add Werkzeug for the admin page"
git push
```

Wait for the build. It turns **red** at **SCA: Snyk**, and Package and Deploy never run:

```bash
source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" http://localhost:8080/job/ob-deals-pipeline/lastBuild/consoleText | grep -E '✗|Upgrade|Tested|Finished:' | head -12
curl -s http://localhost:8000/health; echo
```

Fix it the right way: **upgrade** to the current release, which contains the fixes:

```bash
source ~/codekerdos/labs/0504/env.sh && cd ~/codekerdos/labs/0504/ob-deals-api
LATEST=$(curl -s https://pypi.org/pypi/werkzeug/json | python3 -c 'import json,sys; print(json.load(sys.stdin)["info"]["version"])')
echo "latest Werkzeug: $LATEST"
sed -i "s/^Werkzeug==.*/Werkzeug==$LATEST/" requirements.txt
git commit -am "OB-5043: Werkzeug $LATEST (fixes the high-severity CVEs Snyk reported)"
git push
```

**🔍 What Snyk told you:** each `✗ High severity vulnerability … in werkzeug@2.2.2` line names the CVE, the vulnerable package and
the version that fixes it (`Upgrade werkzeug@2.2.2 to werkzeug@… to fix`). The old version's bugs were fixed years ago; pinning an
old version from a tutorial quietly brings them back.

✅ **Checkpoint:** the first build `Finished: FAILURE` at Snyk while `/health` still shows the previous build; after the upgrade,
`Finished: SUCCESS` with `no vulnerable paths found`.

---

### 🚀 Step 6 — Faster: Run the Scans in Parallel  ·  *stretch*

SAST and SCA don't depend on each other. Run them side by side:

```bash
source ~/codekerdos/labs/0504/env.sh && cd ~/codekerdos/labs/0504/ob-deals-api && git pull -q --ff-only
python3 - <<'EOF'
import pathlib, re
p = pathlib.Path("Jenkinsfile")
s = p.read_text()
start = s.index("    stage('SAST: SonarQube') {")
end = s.index("    stage('Package') {")
block = "".join("    " + line if line.strip() else line for line in s[start:end].splitlines(keepends=True))
p.write_text(s[:start] + "    stage('Scans') {\n      parallel {\n" + block + "      }\n    }\n\n" + s[end:])
EOF
git diff --stat && git commit -am "OB-5044: SAST and SCA in parallel" && git push
```

✅ **Checkpoint:** the next build's graph shows **SAST: SonarQube** and **SCA: Snyk** side by side inside **Scans**, and it's green.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "Just a Test Key"  ·  ~15 min

> 🎫 **Incident OB-5045 · from Ravi:** "I connected the partner stock feed. I put the partner's API key in the code for now; it's
> only a test key, I'll move it later. But Jenkins is red at the very first stage?"

Create the problem (Ravi's push):

```bash
source ~/codekerdos/labs/0504/env.sh
T=$(mktemp -d) && gh repo clone "$REPO" "$T/ravi" -- -q && cd "$T/ravi"
cat > app/partners.py <<'EOF'
"""Partner integrations (OB-5045)."""

PARTNER_URL = "https://partners.orbitbazaar.example/v1/stock"
PARTNER_API_KEY = "obk_live_7Qm2vX9pLr4TzW8nK3sJ5hYd"
EOF
git add app/partners.py
GIT_AUTHOR_NAME="Ravi Kumar" GIT_AUTHOR_EMAIL="ravi@orbitbazaar.example" GIT_COMMITTER_NAME="Ravi Kumar" \
  GIT_COMMITTER_EMAIL="ravi@orbitbazaar.example" git -c commit.gpgsign=false commit -qm "OB-5045: partner stock feed"
git push -q && cd ~ && rm -rf "$T"
```

Wait for the build, then read the finding:

```bash
source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" http://localhost:8080/job/ob-deals-pipeline/lastBuild/consoleText | grep -E 'Finding:|RuleID:|File:|Line:|Commit:|Fingerprint:|leaks found|Finished:'
```

1. What did gitleaks find, and did the secret's value appear in the Jenkins log?
2. Ravi says "I'll move it later". Why is it already too late to simply delete the line?
3. Fix it properly so the pipeline is green again. What must happen to the key itself?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `RuleID: generic-api-key` in `app/partners.py` line 4, in Ravi's commit, with a `Fingerprint:` line. The value shows as
   `REDACTED` thanks to `--redact`: the CI log (readable by everyone with Jenkins access) doesn't spread it further.
2. `ob-deals-api` is **public**: the key is in GitHub's history, readable by anyone, and bots scan public pushes for keys within
   minutes. Deleting the line only hides it from the newest version. The key must be treated as **leaked**.
3. Three parts: (a) **rotate**: revoke the key at the partner and issue a new one (here it's fake, so there's nothing to revoke);
   (b) **remove** it from the code and read it from the environment (the server provides it, like `APP_VERSION`); (c) **record**
   the old finding in `.gitleaksignore` with its fingerprint and the reason, so the history finding (now harmless) stops failing
   the build. Never silence gitleaks with `|| true` or by deleting the stage.

```bash
source ~/codekerdos/labs/0504/env.sh && source ~/codekerdos/labs/jenkins.env && cd ~/codekerdos/labs/0504/ob-deals-api
git pull -q --ff-only
cat > app/partners.py <<'EOF'
"""Partner integrations (OB-5045)."""
import os

PARTNER_URL = "https://partners.orbitbazaar.example/v1/stock"
PARTNER_API_KEY = os.environ.get("PARTNER_API_KEY", "")   # provided by the server, never in Git
EOF
FP=$(curl -s -u "$JUSER:$JTOKEN" http://localhost:8080/job/ob-deals-pipeline/lastBuild/consoleText | grep -m1 'Fingerprint:' | sed 's/.*Fingerprint: *//; s/\r$//')
echo "fingerprint: $FP"
printf '# OB-5045: partner key committed by mistake; revoked and replaced at the partner on %s. History only.\n%s\n' "$(date +%F)" "$FP" > .gitleaksignore
cat .gitleaksignore
python3 -m unittest discover -s tests -q 2>&1 | tail -1
git add app/partners.py .gitleaksignore
git commit -m "OB-5045: partner key from the environment; leaked key rotated"
git push
```

   The next build: `no leaks found` and `Finished: SUCCESS`. A **new** secret in any later commit still fails the gate: the ignore
   file lists only that one fingerprint (commit, file, rule, line).

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0504/incident.md <<'EOF'
Symptom: <which stage failed, and what gitleaks reported>
Cause:   <what Ravi committed, and why deleting it isn't enough>
Fix:     <rotate, remove, record: what you did, and the proof>
EOF
vim ~/codekerdos/labs/0504/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ push the fix first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0504/incident.md <<'EOF'
Symptom: the build after Ravi's push failed at "Secrets: gitleaks": generic-api-key in app/partners.py line 4 (value REDACTED in the log); nothing was deployed
Cause:   a live partner API key was hard-coded and pushed to a public repository, so it is in the public Git history; deleting the line would not un-leak it
Fix:     key revoked and replaced at the partner (fake here), code reads PARTNER_API_KEY from the environment, the old finding's fingerprint recorded in .gitleaksignore with the reason; next build: no leaks found, SUCCESS
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0504/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Secret scanning runs **before** the push too: a `pre-commit` hook with gitleaks, and GitHub **push protection**, so most secrets
  never reach the server.
- Scanners run in **parallel** and report into one place (SARIF into a dashboard, SonarQube, Snyk), with owners and due dates per
  finding.
- Thresholds are agreed with security: block on **critical/high** with a fix available; track the rest. Exceptions are written
  down with an **expiry date**, never by turning a scanner off.
- Tools and their databases are pinned and mirrored internally; their updates go through the same review as any dependency.
- Dependency updates are automated (Dependabot, Renovate, Snyk fix PRs), so upgrading is routine instead of an emergency.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Keep the tunnel open, then:

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0504
cat > ~/codekerdos/labs/0504/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0504 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0504/verify-result.txt for submission.
# Read-only: it reads your AWS account, your Jenkins (through the SSH tunnel) and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0504; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
REPO="$GHUSER/ob-deals-api"
JF()   { raw "$REPO" Jenkinsfile; }
SKEY() { raw "$REPO" sonar-project.properties | sed -n 's/^sonar.projectKey=//p' | tr -d '\r'; }
LOG()  { jget "job/ob-deals-pipeline/$1/consoleText"; }
c_tools()    { V=$(jssh 'gitleaks version; snyk --version'); printf '%s' "$V" | grep -q '8.30.1' && printf '%s' "$V" | grep -qE '^1\.[0-9]+'; }
c_jenkins()  { C=$(jget 'manage/credentials/store/system/domain/_/api/json?depth=1&tree=credentials[id]'); printf '%s' "$C" | grep -q '"sonar-token"' && printf '%s' "$C" | grep -q '"snyk-token"' \
               && jssh 'sudo cat /var/lib/jenkins/hudson.plugins.sonar.SonarGlobalConfiguration.xml' | grep -q 'sonarcloud.io'; }
c_jfile()    { F=$(JF); for w in 'gitleaks git' '--redact' 'withSonarQubeEnv' 'sonar.qualitygate.wait=true' 'snyk test' '--severity-threshold=high' "label 'linux'"; do printf '%s' "$F" | grep -qF -- "$w" || return 1; done
               ! printf '%s' "$F" | grep -q '|| *true'; }
c_props()    { P=$(raw "$REPO" sonar-project.properties); printf '%s' "$P" | grep -q '^sonar.organization=.' && printf '%s' "$P" | grep -q '^sonar.projectKey=.' && ! printf '%s' "$P" | grep -qi 'token'; }
c_gate()     { K=$(SKEY); [ -n "$K" ] && [ "$(curl -fsS --max-time 10 "https://sonarcloud.io/api/qualitygates/project_status?projectKey=$K" | pj 'd["projectStatus"]["status"]')" = OK ]; }
c_green()    { L=$(LOG lastBuild); for w in 'no leaks found' 'QUALITY GATE STATUS: PASSED' 'no vulnerable paths' 'Finished: SUCCESS'; do printf '%s' "$L" | grep -qF "$w" || return 1; done; }
c_scabite()  { for n in $(jget 'job/ob-deals-pipeline/api/json?tree=builds[number]' | pj '" ".join(str(b["number"]) for b in d["builds"])'); do
                 L=$(LOG "$n"); printf '%s' "$L" | grep -qi 'werkzeug@2.2.2' && printf '%s' "$L" | grep -q 'Finished: FAILURE' && return 0; done; return 1; }
c_fixit()    { raw "$REPO" .gitleaksignore | grep -q ':app/partners.py:generic-api-key:' && ! raw "$REPO" app/partners.py | grep -q 'obk_live_' \
               && raw "$REPO" requirements.txt | grep -q '^Werkzeug==' && ! raw "$REPO" requirements.txt | grep -q 'Werkzeug==2.2.2'; }
c_incident() { incident "$DIR/incident.md"; }
c_parallel() { JF | grep -q 'parallel *{' && LOG lastBuild | grep -q 'Finished: SUCCESS'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · Jenkins user: ${JUSER:-?}"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "gitleaks 8.30.1 and Snyk installed on the agent" "Step 1: setup-scanners.sh" c_tools
check 10 core    "Jenkins: sonar/snyk tokens, SonarQube Cloud set" "Steps 2–3" c_jenkins
check 15 core    "Jenkinsfile: gitleaks, quality gate, Snyk gates" "Step 4" c_jfile
check 5  core    "sonar-project.properties: keys, no token"        "Step 3" c_props
check 15 core    "SonarQube Cloud quality gate: OK"                "Step 4; Automatic Analysis off" c_gate
check 15 core    "Last build passed all three gates"               "Step 5 upgrade and Fix-it, then wait for the build" c_green
check 10 core    "The Snyk gate stopped Werkzeug 2.2.2"            "Step 5: push the old version first" c_scabite
check 10 core    "Fix-it: key out of code, finding recorded"       "Fix-it: env var, .gitleaksignore; Step 5 upgrade" c_fixit
check 15 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "Scans run in parallel, build green"              "Step 6" c_parallel
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0504/verify.sh.tmp ~/codekerdos/labs/0504/verify.sh && chmod +x ~/codekerdos/labs/0504/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0504/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0504/verify.sh
```

| Check | Points |
|---|---|
| Tools, tokens, SonarQube connection, Jenkinsfile, properties | 35 |
| The gates: quality gate OK, green build, Snyk stopped the old version | 40 |
| Fix-it and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0504/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0504`
3. A screenshot of your SonarQube Cloud project overview (Passed)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `sha256sum: WARNING: 1 computed checksum did NOT match` | A broken or tampered download | **Stop.** Run the script again; if it fails twice, tell the trainer. Never install a file that fails its checksum |
| `No tool named sonar-scanner found` | Step 3.3 missing or named differently | **Tools → SonarQube Scanner installations**: name exactly `sonar-scanner` |
| `SonarQube installation defined in this job (SonarQube Cloud) does not match any configured installation` | The server name differs | **System → SonarQube servers**: name exactly `SonarQube Cloud` |
| `You are running CI analysis while Automatic Analysis is enabled` | Automatic Analysis still on | Project → **Administration → Analysis Method** → off; rebuild |
| `Project not found` / `Not authorized` from the scanner | Wrong organization or project key, or an expired token | Compare `sonar-project.properties` with the project's **Information** page; new token → update `sonar-token` |
| `QUALITY GATE STATUS: FAILED` | The quality gate found something on new code | Open the link in the log: fix the issues it lists (that's the gate working) |
| Snyk: `Authentication error (SNYK-0005)` | Wrong or missing token | Update the `snyk-token` credential |
| Snyk: `Could not detect supported target files` | `.venv` wasn't created, or no requirements files | Check the Setup stage; `requirements-dev.txt` must exist |
| `fingerprint:` empty in the Fix-it | The last build isn't the gitleaks failure (a newer build ran) | Use the failed build's number: replace `lastBuild` with that number in the `FP=` line |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep the SonarQube Cloud project, the Snyk account and the tokens: labs 0505 and 0508 use them. Stop the server:

```bash
~/codekerdos/labs/jenkins-down.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- DevSecOps = security **gates** in the pipeline: secrets (**gitleaks**), own code (**SonarQube**, SAST), libraries (**Snyk**, SCA).
- A gate fails the build **before** Deploy; reports are archived for every build.
- Pin and **checksum-verify** your security tools: they're a prime supply-chain target.
- Jenkins + SonarQube Cloud: `withSonarQubeEnv` + `sonar.qualitygate.wait=true` when SonarQube can't call Jenkins back.
- Vulnerable dependency? **Upgrade** to a fixed version; don't lower the threshold.
- Committed secret? **Rotate, remove, record**: in a public repository it's leaked the moment it's pushed.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Pre-commit hooks for gitleaks on every laptop
- DAST (testing the running app, for example OWASP ZAP) and IaC scanning
- Custom quality gates and quality profiles (paid SonarQube Cloud plans)
- Snyk monitoring (`snyk monitor`) and automatic fix pull requests

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [gitleaks](https://github.com/gitleaks/gitleaks) · [OWASP DevSecOps Guideline](https://owasp.org/www-project-devsecops-guideline/)
- [SonarQube Cloud: Jenkins setup](https://docs.sonarsource.com/sonarqube-cloud/advanced-setup/ci-based-analysis/jenkins/global-setup) · [Quality gates](https://docs.sonarsource.com/sonarqube-cloud/standards/managing-quality-gates/introduction-to-quality-gates)
- [Snyk CLI: snyk test](https://docs.snyk.io/developer-tools/snyk-cli/commands/test) · [Verifying Snyk CLI binaries](https://docs.snyk.io/developer-tools/snyk-cli/install-the-snyk-cli/verifying-cli-standalone-binaries)
- [Trivy supply-chain incident advisory (GHSA-69fq-xp46-6x23)](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0505 — Container Security in Jenkins: Hardened Images and Trivy](0505-jenkins-container-security.md)
