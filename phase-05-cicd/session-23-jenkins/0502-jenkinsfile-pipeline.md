# 0502 — Pipelines as Code: the Jenkinsfile

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 5 · CI/CD Pipelines | 23 · Jenkins Fundamentals | ⭐ Core 65 min · 🚀 Stretch 10 min | 🟡 Credits: `ob-jenkins` from lab 0501 while it runs (≈ US$0.09 per hour) | Jenkins Pipeline (declarative), Git, `pytest`, systemd, `sudo` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Lab 0501's job lives in Jenkins as clicked settings. Nobody can review it, it has no history, and if the server dies it's gone.
A **pipeline** fixes that: the whole build, test and deploy process is written as code in a file called **`Jenkinsfile`**,
committed **next to the application**, and changed through Git like any other code.

Today you write a declarative pipeline that tests the deals service, packages it, **deploys it** to a systemd service, and uses a
stored secret, and you let Jenkins start it by itself whenever `main` changes.

| Idea | What it means | Today |
|---|---|---|
| **Pipeline** | A job defined as code: stages and steps | `Jenkinsfile` in `ob-deals-api` |
| **Declarative syntax** | A fixed structure: `pipeline { agent … stages { stage { steps { … } } } post { … } }` | The one Jenkins recommends |
| **Stage** | A named phase you see in the graph | Setup → Test → Package → Deploy → Notify |
| **Artifact** | A file a build keeps for later (a package, a report) | `ob-deals-<build>.tar.gz` |
| **Test report** | Test results Jenkins can read and chart (JUnit XML) | `reports/junit.xml` from `pytest` |
| **Credential** | A secret stored by Jenkins, handed to a step as a **masked** variable | `ob-notify-webhook` |
| **Trigger** | What starts a build automatically | **Poll SCM**: check GitHub every 2 minutes |

> 💡 **Analogy:** a freestyle job is a **recipe the chef keeps in their head**; a Jenkinsfile is the recipe **printed in the
> cookbook**, next to the dish, with every change dated and signed.

![The ob-deals pipeline: a push to main on GitHub is noticed by Poll SCM; Jenkins runs Setup (venv and pytest), Test (JUnit report), Package (tar.gz artifact), Deploy (unpack into a release folder, switch the current link, restart the ob-deals systemd service through one allowed sudo command, check /health) and Notify (secret masked as ****); post always publishes the test report](images/0502-jenkins-pipeline.svg)

### Your scenario

> 🎫 **Ticket OB-5021 · from Meera:** "Nobody knows how `ob-deals-freestyle` is configured except by clicking around. Put the
> build in the repository as a Jenkinsfile, and make it **deploy** the service when the tests pass. Every change to `main` should
> go live without anyone pressing a button, and a failing test must stop it."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Write a declarative `Jenkinsfile` with options, stages, steps and `post` conditions
- Run tests in an isolated Python environment and publish a JUnit test report
- Archive a versioned build artifact
- Deploy with least privilege: a dedicated service user and **one** allowed `sudo` command
- Store a secret as a Jenkins credential and use it without printing it
- Trigger builds automatically from Git changes with Poll SCM, and explain why webhooks are better when possible
- Explain why `|| true` on a test command is dangerous

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0501](0501-jenkins-on-ec2.md) done | `~/codekerdos/labs/jenkins-up.sh` ends with `✅ ob-jenkins is up` |
| The AnsiColor plugin | Installed in 0501, Step 5 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

Start Jenkins and the tunnel first:

```bash
~/codekerdos/labs/jenkins-up.sh
```

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0502
cat > ~/codekerdos/labs/0502/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0502 — Start here. Checks Jenkins (through the tunnel) and GitHub, clones ob-deals-api, and writes the script that
# prepares ob-jenkins to run the deals service. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0502"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
[ -f "$HOME/codekerdos/labs/jenkins.env" ] || { echo "  ✖ ~/codekerdos/labs/jenkins.env not found → lab 0501"; exit 1; }
. "$HOME/codekerdos/labs/jenkins.env"
[ -n "${JTOKEN:-}" ] || { echo "  ✖ no API token in jenkins.env → lab 0501, Step 4"; exit 1; }
curl -fs -o /dev/null -u "$JUSER:$JTOKEN" http://localhost:8080/api/json \
  || { echo "  ✖ Jenkins doesn't answer on localhost:8080 → run ~/codekerdos/labs/jenkins-up.sh, then paste this block again"; exit 1; }
ok "Jenkins answers through the tunnel as $JUSER"
REPO="$GHUSER/ob-deals-api"
gh repo view "$REPO" --json name >/dev/null 2>&1 || { echo "  ✖ $REPO not found → lab 0501, Step 0"; exit 1; }
if [ -d ob-deals-api/.git ]; then git -C ob-deals-api pull -q --ff-only && ok "ob-deals-api updated"
else gh repo clone "$REPO" ob-deals-api -- -q && ok "cloned $REPO"; fi
echo "export REPO=$REPO GHUSER=$GHUSER" > env.sh
cat > setup-deploy-target.sh <<'SETUP'
#!/usr/bin/env bash
# Prepares ob-jenkins to run the deals service that Jenkins deploys (lab 0502). Runs as root.
set -euo pipefail
id ob-deals >/dev/null 2>&1 || useradd --system --no-create-home --shell /usr/sbin/nologin ob-deals
install -d -o jenkins -g jenkins -m 0755 /opt/ob-deals /opt/ob-deals/releases
cat > /etc/systemd/system/ob-deals.service <<'UNIT'
[Unit]
Description=Orbit Bazaar deals service (deployed by Jenkins)
After=network-online.target

[Service]
User=ob-deals
WorkingDirectory=/opt/ob-deals/current
EnvironmentFile=/opt/ob-deals/current/version.env
ExecStart=/usr/bin/python3 -m app.server
Restart=on-failure
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
UNIT
systemctl daemon-reload
systemctl enable ob-deals 2>/dev/null
echo 'jenkins ALL=(root) NOPASSWD: /usr/bin/systemctl restart ob-deals' > /tmp/jenkins-ob-deals
visudo -cf /tmp/jenkins-ob-deals
install -m 0440 /tmp/jenkins-ob-deals /etc/sudoers.d/jenkins-ob-deals && rm -f /tmp/jenkins-ob-deals
echo "--- what the jenkins user may run as root:"
sudo -l -U jenkins | tail -1
SETUP
ok "setup-deploy-target.sh (service user, /opt/ob-deals, systemd unit, one sudo rule)"
echo "READY — run: source ~/codekerdos/labs/0502/env.sh && source ~/codekerdos/labs/jenkins.env"
START_SH
mv ~/codekerdos/labs/0502/start-lab.sh.tmp ~/codekerdos/labs/0502/start-lab.sh && chmod +x ~/codekerdos/labs/0502/start-lab.sh && ~/codekerdos/labs/0502/start-lab.sh
```

</details>

✅ **Checkpoint:** `Jenkins answers through the tunnel`, `ob-deals-api` cloned (or updated), `READY`.

> 🔁 **New terminal?** Always start with `source ~/codekerdos/labs/0502/env.sh && source ~/codekerdos/labs/jenkins.env`.

---

### ⭐ Step 1 — Prepare Somewhere to Deploy

Jenkins will deploy the deals service **on its own server** (lab 0510 deploys to a separate production server). Read the script,
then run it there as root:

```bash
source ~/codekerdos/labs/0502/env.sh && source ~/codekerdos/labs/jenkins.env && cd ~/codekerdos/labs/0502
cat setup-deploy-target.sh
jssh 'sudo bash -s' < setup-deploy-target.sh
```

**🔍 Least privilege for a deployment**

| Piece | Why |
|---|---|
| User `ob-deals` (no login shell, no home) | The service runs as a user that can do nothing else; a bug in the app can't touch Jenkins |
| `/opt/ob-deals/releases/<build>` owned by `jenkins` | Each deploy gets its own folder; `current` is a symlink to the live one, so rolling back is switching a link |
| `ob-deals.service` | systemd starts the app, restarts it if it crashes, and reads `APP_VERSION` from the release's `version.env` |
| `jenkins ALL=(root) NOPASSWD: /usr/bin/systemctl restart ob-deals` | Jenkins may run **exactly one** root command. Not `systemctl stop sshd`, not `bash`, not anything else |
| `visudo -cf` before installing | A syntax error in a sudoers file can lock everyone out of `sudo`: check first, install second |

✅ **Checkpoint:** `/tmp/jenkins-ob-deals: parsed OK`, then `(root) NOPASSWD: /usr/bin/systemctl restart ob-deals`.

---

### ⭐ Step 2 — Write the Jenkinsfile

> 🎫 **Ticket OB-5022:** "Pipeline as code: test, package, deploy, notify."

```bash
source ~/codekerdos/labs/0502/env.sh && cd ~/codekerdos/labs/0502/ob-deals-api
cat > Jenkinsfile <<'EOF'
// Jenkinsfile — the ob-deals pipeline: test → package → deploy → notify.
pipeline {
  agent any

  options {
    timestamps()
    ansiColor('xterm')
    timeout(time: 10, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '20'))
    disableConcurrentBuilds()
  }

  environment {
    APP_DIR = '/opt/ob-deals'
  }

  stages {
    stage('Setup') {
      steps {
        sh '''
          python3 -m venv .venv
          .venv/bin/pip install --quiet -r requirements-dev.txt
        '''
      }
    }

    stage('Test') {
      steps {
        sh '.venv/bin/python -m pytest --junitxml=reports/junit.xml'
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
      junit allowEmptyResults: true, testResults: 'reports/*.xml'
    }
    success {
      echo "✅ Build ${env.BUILD_NUMBER} is live"
    }
    failure {
      echo "❌ Build ${env.BUILD_NUMBER} failed: the live version was not changed"
    }
  }
}
EOF
git add Jenkinsfile
git commit -m "OB-5022: Jenkinsfile: test, package, deploy, notify"
git push
```

**🔍 Reading the Jenkinsfile**

| Part | Meaning |
|---|---|
| `agent any` | Run on any available executor (here: the built-in node) |
| `options { … }` | Timestamps and colours in the log, a 10-minute limit, keep the last 20 builds, one build at a time |
| `environment { APP_DIR = … }` | A variable for every stage |
| `sh '…'` / `sh '''…'''` | Run a shell command / a multi-line script. A non-zero exit code **fails the stage and stops the pipeline** |
| Single quotes `'…$BUILD_NUMBER…'` | The **shell** expands the variable at run time. Jenkins sets `BUILD_NUMBER`, `WORKSPACE`, `JOB_NAME`, … |
| `archiveArtifacts … fingerprint: true` | Keep the package with the build; the fingerprint lets Jenkins track where that exact file went |
| `ln -sfn "$REL" current` + `restart` | Switch the live version, then restart the service onto it |
| `curl --retry … /health` | The deploy only counts if the new version **answers**: a smoke test |
| `withCredentials([string(…)])` | Put the secret in `$HOOK` for this block only; Jenkins replaces it with `****` in the log |
| `post { always / success / failure }` | Runs after the stages: publish test results **whatever happened**, then report |

✅ **Checkpoint:** `git push` sent `OB-5022: Jenkinsfile: …` to `main`.

---

### ⭐ Step 3 — Store the Secret in Jenkins

The Notify stage needs a webhook URL. A real one would let anyone post messages to the team channel, so it never goes into Git.
(This one is fake.)

In the browser: **Manage Jenkins** → **Credentials** → **System** → **Global credentials (unrestricted)** → **+ Add Credentials**:

| Field | Value |
|---|---|
| Kind | **Secret text** |
| Scope | Global |
| Secret | `https://hooks.orbitbazaar.example/T0FAKE/B0502/notify-ci` |
| ID | `ob-notify-webhook` |
| Description | `Team channel webhook (fake, lab 0502)` |

→ **Create**.

```bash
source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" 'http://localhost:8080/manage/credentials/store/system/domain/_/api/json?depth=1&tree=credentials[id,typeName]'; echo
```

✅ **Checkpoint:** `{"id":"ob-notify-webhook","typeName":"Secret text"}` in the list. The API shows the ID and type, never the
secret.

---

### ⭐ Step 4 — The Pipeline Job, and Its First Run

In the browser: **+ New Item** → name `ob-deals-pipeline` → **Pipeline** → **OK**. Then:

1. **Triggers** → tick **Poll SCM** → Schedule: `H/2 * * * *` (check GitHub about every 2 minutes).
2. **Pipeline** → Definition: **Pipeline script from SCM** → SCM: **Git** → Repository URL
   `https://github.com/<your-username>/ob-deals-api.git` → Branch Specifier `*/main` → Script Path `Jenkinsfile`.
3. **Save** → **Build Now**.

Open the build: the **graph** shows each stage; click a stage to see its log. When it's green, look at the **Tests** and
**Artifacts** on the build page, then:

```bash
source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" 'http://localhost:8080/job/ob-deals-pipeline/lastBuild/api/json?tree=number,result,artifacts[fileName]'; echo
curl -s -u "$JUSER:$JTOKEN" 'http://localhost:8080/job/ob-deals-pipeline/lastBuild/testReport/api/json?tree=passCount,failCount'; echo
curl -s -u "$JUSER:$JTOKEN" http://localhost:8080/job/ob-deals-pipeline/lastBuild/consoleText | grep -E 'Would POST|Finished'
curl -s http://localhost:8000/health; echo
jssh 'ls -l /opt/ob-deals; systemctl is-active ob-deals'
```

**🔍 What you see:** `localhost:8000` reaches the **deals service** on the server through the same tunnel. Its version is
`build-1`: the build number Jenkins wrote into `version.env`. In the log, the webhook appears as `****`: Jenkins masks every
credential it hands out.

✅ **Checkpoint:** `"result":"SUCCESS"` with `ob-deals-1.tar.gz`, `"failCount":0,"passCount":10`, `Would POST the result of build 1
to ****`, `{"status": "ok", "version": "build-1"}`, and `current -> /opt/ob-deals/releases/1` with `active`.

> 💡 If your build number isn't 1 (you pressed **Build Now** twice), the numbers in the checkpoints shift: that's fine.

---

### ⭐ Step 5 — Continuous: Push and Let It Deploy

> 🎫 **Ticket OB-5023 · from marketing:** "5% off the moon-dust coffee, from today."

```bash
source ~/codekerdos/labs/0502/env.sh && cd ~/codekerdos/labs/0502/ob-deals-api
sed -i 's/"price": 349, "discount": 0/"price": 349, "discount": 5/' app/deals.py
git diff --stat
python3 -m unittest discover -s tests -q
git commit -am "OB-5023: 5% off moon-dust coffee"
git push
```

**Don't click anything.** Within about 2 minutes, a new build appears on its own. When it's finished:

```bash
source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" 'http://localhost:8080/job/ob-deals-pipeline/lastBuild/api/json?tree=number,result,actions[causes[shortDescription]]'; echo
curl -s http://localhost:8000/health; echo
curl -s http://localhost:8000/deals | python3 -m json.tool | grep -A2 COFFEE
```

**🔍 Poll SCM vs webhooks:** every 2 minutes Jenkins asks GitHub "anything new on `main`?" (that's *polling*). A **webhook** is
the opposite: GitHub calls Jenkins the moment you push, so builds start in seconds and nobody asks needlessly. Webhooks need
GitHub to **reach** Jenkins, and ours is deliberately unreachable, so polling is the right trade-off here.

✅ **Checkpoint:** build 2 with `"shortDescription":"Started by an SCM change"` and `SUCCESS`; `/health` says `build-2`, and
the coffee's `"sale_price": 332`.

---

### 🚀 Step 6 — A Human Gate Before Deploy  ·  *stretch*

Continuous **deployment** ships every green build. Many teams prefer continuous **delivery**: every green build is *ready* to
ship, and a person presses the button. Add an approval to the Deploy stage:

```bash
source ~/codekerdos/labs/0502/env.sh && cd ~/codekerdos/labs/0502/ob-deals-api && git pull -q --ff-only
python3 - <<'EOF'
import pathlib
p = pathlib.Path("Jenkinsfile")
s = p.read_text()
old = "    stage('Deploy') {\n      steps {\n"
new = "    stage('Deploy') {\n      input {\n        message 'Deploy this build to the deals service?'\n        ok 'Deploy'\n      }\n      steps {\n"
assert old in s, "Deploy stage not found"
p.write_text(s.replace(old, new, 1))
EOF
git diff
git commit -am "OB-5024: approval before deploy"
git push
```

Wait for the polled build: it stops at Deploy with **Paused for Input**. Click **Deploy** (on the graph, or the build's console).

✅ **Checkpoint:** the build's console shows `Approved by <you>` and the build is green.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "Green Enough to Ship?"  ·  ~15 min

> 🎫 **Incident OB-5025 · from support:** "Customers say the pillow costs ₹806 on the site, but the poster says ₹807. Jenkins
> shows a **yellow** build, not red. Ravi pushed something this morning."

Create the problem (Ravi's push to `main`):

```bash
source ~/codekerdos/labs/0502/env.sh
T=$(mktemp -d) && gh repo clone "$REPO" "$T/ravi" -- -q && cd "$T/ravi"
sed -i "s#junit.xml'\$#junit.xml || true'   // OB-5025: flaky tests must not block deploys#" Jenkinsfile
sed -i 's#return (price \* (100 - discount) + 50) // 100#return price * (100 - discount) // 100#' app/deals.py
git diff --stat
GIT_AUTHOR_NAME="Ravi Kumar" GIT_AUTHOR_EMAIL="ravi@orbitbazaar.example" GIT_COMMITTER_NAME="Ravi Kumar" \
  GIT_COMMITTER_EMAIL="ravi@orbitbazaar.example" git -c commit.gpgsign=false commit -qam "OB-5025: simpler rounding, unblock deploys"
git push -q && cd ~ && rm -rf "$T"
```

Wait for the polled build (about 2 minutes), then investigate:

```bash
source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" 'http://localhost:8080/job/ob-deals-pipeline/lastBuild/api/json?tree=number,result'; echo
curl -s -u "$JUSER:$JTOKEN" 'http://localhost:8080/job/ob-deals-pipeline/lastBuild/testReport/api/json?tree=passCount,failCount'; echo
curl -s http://localhost:8000/deals | python3 -m json.tool | grep -A2 PILLOW
curl -s http://localhost:8000/health; echo
```

1. What is the build's result, and what do the tests say?
2. Was the broken code deployed? How can that happen when a test failed?
3. Fix it so the live site is right **and** a failing test stops the pipeline again. Prove both.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `"result":"UNSTABLE"` (yellow) with `"failCount":1` (`test_rounds_up_from_half`: 806 ≠ 807).
2. Yes: `/health` shows the new build number and the pillow's `"sale_price": 806`. Ravi's `|| true` makes the test command
   **always exit 0**, so the Test stage "passed" and the pipeline carried on to Package and **Deploy**. Only at the very end did the
   `junit` step in `post` read the report, see a failure and mark the build UNSTABLE, after the broken code was already live.
   (The rounding change is the bug; `|| true` is what let it through.)
3. Undo Ravi's commit (both changes) with a revert: a new commit, so the history shows what happened. Pushing it deploys the
   fixed code:

```bash
source ~/codekerdos/labs/0502/env.sh && cd ~/codekerdos/labs/0502/ob-deals-api
git pull -q --ff-only
git log --oneline -3
git revert --no-edit HEAD
grep -n 'pytest' Jenkinsfile
grep -n 'return (price' app/deals.py
git push
```

   After the next polled build: `SUCCESS`, `"failCount":0`, the pillow back at `"sale_price": 807`, and `/health` at the new build
   number. From now on a failing test fails the **Test** stage (red), and Package and Deploy never run.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0502/incident.md <<'EOF'
Symptom: <the build result, the tests, and what customers saw>
Cause:   <the two changes, and which one let the bug go live>
Fix:     <what you did, and how you proved it>
EOF
vim ~/codekerdos/labs/0502/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ push the revert first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0502/incident.md <<'EOF'
Symptom: the polled build after Ravi's push was UNSTABLE with 1 failed test (test_rounds_up_from_half), yet it deployed: /deals showed the pillow at 806 instead of 807
Cause:   Ravi changed the rounding (the bug) and added "|| true" to the pytest step, so the Test stage always exited 0 and Deploy ran; junit only marked the build unstable afterwards in post
Fix:     git revert of Ravi's commit (pytest step without "|| true", rounding restored), pushed; the next polled build is SUCCESS with 0 failures and /deals shows 807 again
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0502/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- The Jenkinsfile is reviewed in pull requests like the code it builds. A **Multibranch Pipeline** builds every branch and PR
  with the same Jenkinsfile and reports the result back to GitHub.
- Deploys go to **separate** servers, through SSH agents, cloud APIs or Kubernetes, never onto the CI server itself.
- Credentials are scoped (per folder or job), rotated, and often fetched from a vault (AWS Secrets Manager, HashiCorp Vault).
- Shared steps live in a **shared library** so 50 services don't copy-paste 50 Jenkinsfiles.
- "Flaky" tests are fixed or quarantined with a ticket, never silenced with `|| true`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Keep the tunnel open (`~/codekerdos/labs/jenkins-up.sh`), then:

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0502
cat > ~/codekerdos/labs/0502/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0502 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0502/verify-result.txt for submission.
# Read-only: it reads your AWS account, your Jenkins (through the SSH tunnel) and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0502; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
JF() { raw "$REPO" Jenkinsfile; }
c_sudo()     { S=$(jssh 'sudo -l -U jenkins' | grep NOPASSWD); [ "$(printf '%s\n' "$S" | grep -c .)" -eq 1 ] && printf '%s' "$S" | grep -q '/usr/bin/systemctl restart ob-deals$'; }
c_jfile()    { F=$(JF); for w in "stage('Test')" "stage('Package')" "stage('Deploy')" junit archiveArtifacts withCredentials; do printf '%s' "$F" | grep -qF "$w" || return 1; done
               ! printf '%s' "$F" | grep -q '|| *true'; }
c_cred()     { jget 'manage/credentials/store/system/domain/_/api/json?depth=1&tree=credentials[id]' | grep -q '"ob-notify-webhook"'; }
c_job()      { C=$(jget job/ob-deals-pipeline/config.xml); for w in CpsScmFlowDefinition '<scriptPath>Jenkinsfile</scriptPath>' SCMTrigger "ob-deals-api"; do printf '%s' "$C" | grep -qF "$w" || return 1; done; }
c_green()    { [ "$(jget job/ob-deals-pipeline/lastBuild/api/json | pj 'd["result"]')" = SUCCESS ] \
               && [ "$(jget job/ob-deals-pipeline/lastBuild/testReport/api/json | pj 'd["failCount"] == 0 and d["passCount"] >= 10')" = True ]; }
c_artifact() { jget 'job/ob-deals-pipeline/lastSuccessfulBuild/api/json?tree=artifacts[fileName]' | grep -qE 'ob-deals-[0-9]+\.tar\.gz'; }
c_live()     { N=$(jget job/ob-deals-pipeline/lastSuccessfulBuild/api/json | pj 'd["number"]'); [ -n "$N" ] \
               && curl -fsS --max-time 5 http://localhost:8000/health | grep -q "\"build-$N\"" \
               && [ "$(curl -fsS --max-time 5 http://localhost:8000/deals | pj '[x["sale_price"] for x in d if x["sku"] == "OB-PILLOW"][0]')" = 807 ]; }
c_poll()     { jget 'job/ob-deals-pipeline/api/json?tree=builds[actions[causes[_class]]]' | grep -q 'SCMTrigger'; }
c_incident() { incident "$DIR/incident.md"; }
c_stretch()  { JF | grep -q 'input *{' && jget job/ob-deals-pipeline/lastSuccessfulBuild/consoleText | grep -q 'Approved by'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · Jenkins user: ${JUSER:-?}"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "jenkins may sudo exactly one command"            "Step 1: run setup-deploy-target.sh on the server" c_sudo
check 15 core    "Jenkinsfile on GitHub: stages, report, no || true" "Step 2 (and the Fix-it revert)" c_jfile
check 10 core    "Credential ob-notify-webhook exists"             "Step 3: Manage Jenkins → Credentials → Secret text" c_cred
check 10 core    "ob-deals-pipeline: from SCM, Poll SCM on"        "Step 4: Pipeline script from SCM, Jenkinsfile, Poll SCM H/2" c_job
check 15 core    "Last build green, 10+ tests, 0 failures"         "Step 4–5; after the Fix-it, wait for the polled build" c_green
check 5  core    "Package archived as an artifact"                 "Step 2: archiveArtifacts in the Package stage" c_artifact
check 15 core    "Live service = last green build, pillow ₹807"    "Fix-it: revert Ravi's commit and push; keep the tunnel open" c_live
check 5  core    "A build was started by Poll SCM"                 "Step 5: push a change and wait about 2 minutes" c_poll
check 15 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "Approval gate used before deploy"                "Step 6: input in the Deploy stage, then click Deploy" c_stretch
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0502/verify.sh.tmp ~/codekerdos/labs/0502/verify.sh && chmod +x ~/codekerdos/labs/0502/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0502/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0502/verify.sh
```

| Check | Points |
|---|---|
| Deploy target, Jenkinsfile, credential, job | 45 |
| Green build, artifact, live service, polling | 40 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0502/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0502`
3. A screenshot of the pipeline graph of the UNSTABLE build and of the green build after your revert

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `No such DSL method 'ansiColor'` | The AnsiColor plugin isn't installed | Lab 0501, Step 5; then **Build Now** |
| `ERROR: ob-notify-webhook` / `Could not find credentials entry with ID` | The credential's ID is different or missing | Step 3: the ID must be exactly `ob-notify-webhook` |
| `The virtual environment was not created successfully because ensurepip is not available` | `python3-venv` missing on the server | `jssh 'sudo apt-get install -y python3-venv'` |
| `sudo: a password is required` in Deploy | Step 1 wasn't run, or the command in the Jenkinsfile differs from the sudoers rule | Run Step 1; the Jenkinsfile must say exactly `sudo /usr/bin/systemctl restart ob-deals` |
| Deploy's `curl` fails after 10 retries | The service didn't start | `jssh 'sudo journalctl -u ob-deals -n 20 --no-pager'` |
| No polled build after 5 minutes | Poll SCM not ticked, or no first manual build | Configure → Triggers → Poll SCM `H/2 * * * *`; press **Build Now** once |
| `curl: (7) Failed to connect to localhost port 8000` | The tunnel was opened before 0502, or it closed | `~/codekerdos/labs/jenkins-up.sh` (it forwards 8080 **and** 8000) |
| `git push` rejected (`fetch first`) | Ravi's (or your other) commit is on GitHub but not in your clone | `git pull --rebase`, then `git push` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`, stop the server until next session (lab 0503 uses it again):

```bash
~/codekerdos/labs/jenkins-down.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A **Jenkinsfile** keeps the pipeline in Git, next to the code: reviewed, versioned, rebuilt in minutes.
- Declarative structure: `pipeline` → `agent`, `options`, `environment`, `stages` → `stage` → `steps`, then `post`.
- A step that exits non-zero **stops** the pipeline. `|| true` turns that safety off: never on tests.
- Publish test reports in `post { always { … } }`, and keep a versioned **artifact** of what you deployed.
- Deploy with **least privilege**: a service user, release folders, one allowed `sudo` command, a health check at the end.
- Secrets live in **credentials** and reach steps as masked variables; Poll SCM (or better, webhooks) makes it continuous.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Multibranch pipelines and pull-request builds
- Scripted pipeline syntax and shared libraries
- Parallel stages, matrix builds and build agents with labels
- Webhooks from GitHub (they need Jenkins to be reachable)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Pipeline: getting started](https://www.jenkins.io/doc/book/pipeline/getting-started/) · [Pipeline syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Using a Jenkinsfile](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/) · [Using credentials](https://www.jenkins.io/doc/book/using/using-credentials/)
- [Credentials Binding: string interpolation of secrets](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/#string-interpolation) · [JUnit plugin](https://plugins.jenkins.io/junit/)
- [sudoers manual](https://www.sudo.ws/docs/man/sudoers.man/) · [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0503 — Harden Jenkins: Users, Roles, Agents and Settings](0503-harden-jenkins.md)
