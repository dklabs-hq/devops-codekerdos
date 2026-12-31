# 0505 — Container Security in Jenkins: Hardened Images and Trivy

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 5 · CI/CD Pipelines | 24 · DevSecOps with Jenkins | ⭐ Core 65 min · 🚀 Stretch 10 min | 🟡 `ob-jenkins` while it runs (≈ US$0.09 per hour) | Docker (on the agent only), Trivy, CycloneDX SBOM, Jenkins |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

From Phase 6 on, Orbit Bazaar ships its services as **container images**. An image is the app **plus** an operating system layer
and libraries you didn't write, so it can carry vulnerabilities, run as root, or hide a secret in a layer. Today the pipeline builds
the deals service as a **hardened image** and refuses to pass it on unless it's clean.

> 🧭 Docker is installed **on the Jenkins server only** (for the agent), not on your laptop. Phase 6 teaches Docker properly;
> today you need just enough to read a Dockerfile and let the pipeline build it.

| Idea | What it is | Today |
|---|---|---|
| **Dockerfile** | The recipe for an image: base image, files, commands, user, start command | Small, non-root, health-checked |
| **Base image** | The image you build on; you inherit its packages **and their CVEs** | `python:3.14-slim` (Debian, minimal) |
| **Image hardening** | Fewer packages, non-root user, no secrets, pinned versions, read-only at runtime | Each line in Step 2 |
| **Misconfiguration scan** | Checks the Dockerfile against best-practice rules | `trivy config` |
| **Image scan** | Checks every package inside the built image for known CVEs (and secrets) | `trivy image` |
| **SBOM** | Software Bill of Materials: the list of every component in the image | CycloneDX JSON, archived per build |
| **`--ignore-unfixed`** | Only fail on vulnerabilities that **have** a fix you can apply | Keeps the gate actionable |

> 💡 **Analogy:** the image is a **packed lunch box** for the server. Hardening means packing only what's needed, sealing it
> (read-only), and not leaving the house keys in it. Trivy checks the **packing list** (Dockerfile) and then **opens the box**
> (image) to check every item's best-before date (CVEs). The SBOM is the **ingredients label**.

![Container security in the Jenkins pipeline: after the code gates, Trivy config checks the Dockerfile, docker build --pull builds ob-deals:N, Trivy image scans it for HIGH and CRITICAL fixable vulnerabilities and secrets and writes a CycloneDX SBOM, a smoke test runs the container read-only with all capabilities dropped and checks /health and that the user is 10001; any failure stops the pipeline](images/0505-container-security.svg)

### Your scenario

> 🎫 **Ticket OB-5051 · from Meera:** "Next quarter the deals service moves to containers. Build the image in the pipeline now:
> non-root, minimal, health-checked, with an ingredients list, and nothing with a fixable high or critical CVE gets through."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Read a Dockerfile and explain each hardening choice (base, user, layers, health check, `.dockerignore`)
- Scan a Dockerfile for misconfigurations and an image for CVEs and secrets with Trivy, as pipeline gates
- Generate and read an SBOM
- Smoke-test a container with runtime hardening: read-only filesystem, no capabilities, no privilege escalation
- Explain `--ignore-unfixed`, severity thresholds and when an exception is acceptable
- Pin a base image by digest

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0504](0504-jenkins-security-gates.md) done | The pipeline passes gitleaks, SonarQube and Snyk; `requirements.txt` exists |
| Tunnel open | `~/codekerdos/labs/jenkins-up.sh` |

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
mkdir -p ~/codekerdos/labs/0505
cat > ~/codekerdos/labs/0505/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0505 — Start here. Checks Jenkins, clones ob-deals-api, and writes the script that installs Docker and Trivy on
# ob-jenkins for the agent. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0505"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
. "$HOME/codekerdos/labs/jenkins.env"
curl -fs -o /dev/null -u "$JUSER:$JTOKEN" http://localhost:8080/api/json \
  || { echo "  ✖ Jenkins doesn't answer on localhost:8080 → run ~/codekerdos/labs/jenkins-up.sh, then paste this block again"; exit 1; }
ok "Jenkins answers through the tunnel"
REPO="$GHUSER/ob-deals-api"
if [ -d ob-deals-api/.git ]; then git -C ob-deals-api pull -q --ff-only && ok "ob-deals-api updated"
else gh repo clone "$REPO" ob-deals-api -- -q && ok "cloned $REPO"; fi
[ -f ob-deals-api/requirements.txt ] || { echo "  ✖ requirements.txt not on main → lab 0504, Step 5"; exit 1; }
echo "export REPO=$REPO GHUSER=$GHUSER" > env.sh
cat > setup-docker.sh <<'SETUP'
#!/usr/bin/env bash
# Installs Docker (Ubuntu's packages) and Trivy (pinned, checksum-verified) on ob-jenkins, and lets the agent's user build
# images. Runs as root.
set -euo pipefail
apt-get update -y -q && apt-get install -y -q docker.io docker-buildx >/dev/null
systemctl enable --now docker
usermod -aG docker jenkins-agent
TV=0.75.0
T=$(mktemp -d) && cd "$T"
curl -fsSLO "https://github.com/aquasecurity/trivy/releases/download/v$TV/trivy_${TV}_Linux-64bit.tar.gz"
curl -fsSLO "https://github.com/aquasecurity/trivy/releases/download/v$TV/trivy_${TV}_checksums.txt"
grep " trivy_${TV}_Linux-64bit.tar.gz\$" "trivy_${TV}_checksums.txt" | sha256sum -c -
tar -xzf "trivy_${TV}_Linux-64bit.tar.gz" trivy && install -m 0755 trivy /usr/local/bin/trivy
cd / && rm -rf "$T"
echo "--- installed:"; docker --version; trivy --version | head -1; id jenkins-agent
SETUP
ok "setup-docker.sh (Docker + Trivy 0.75.0, agent user in the docker group)"
echo "READY — run: source ~/codekerdos/labs/0505/env.sh && source ~/codekerdos/labs/jenkins.env"
START_SH
mv ~/codekerdos/labs/0505/start-lab.sh.tmp ~/codekerdos/labs/0505/start-lab.sh && chmod +x ~/codekerdos/labs/0505/start-lab.sh && ~/codekerdos/labs/0505/start-lab.sh
```

</details>

✅ **Checkpoint:** `Jenkins answers`, `setup-docker.sh …`, `READY`.

> 🔁 **New terminal?** Always start with `source ~/codekerdos/labs/0505/env.sh && source ~/codekerdos/labs/jenkins.env`.

---

### ⭐ Step 1 — Docker and Trivy for the Agent

```bash
source ~/codekerdos/labs/0505/env.sh && source ~/codekerdos/labs/jenkins.env && cd ~/codekerdos/labs/0505
cat setup-docker.sh
jssh 'sudo bash -s' < setup-docker.sh
curl -s -u "$JUSER:$JTOKEN" -X POST http://localhost:8080/computer/agent-1/doDisconnect -o /dev/null -w 'agent disconnect: HTTP %{http_code}\n'
sleep 3
curl -s -u "$JUSER:$JTOKEN" -X POST http://localhost:8080/computer/agent-1/launchSlaveAgent -o /dev/null -w 'agent launch: HTTP %{http_code}\n'
sleep 10
jssh 'sudo -u jenkins-agent docker run --rm hello-world | grep -m1 Hello'
```

**🔍 Two things to know:** (1) group membership only applies to **new** logins, so the agent is reconnected to pick up the `docker`
group. (2) The `docker` group is **root-equivalent** on that machine (anyone in it can start a container that mounts `/`). That's
acceptable on a dedicated build agent; never on a shared or production server.

✅ **Checkpoint:** `trivy_0.75.0_Linux-64bit.tar.gz: OK`, `Version: 0.75.0`, `groups=…docker`, both agent calls `HTTP 302` (or
`200`), and `Hello from Docker!`.

---

### ⭐ Step 2 — A Hardened Dockerfile

```bash
source ~/codekerdos/labs/0505/env.sh && cd ~/codekerdos/labs/0505/ob-deals-api
git pull -q --ff-only
cat > Dockerfile <<'EOF'
# syntax=docker/dockerfile:1
# Orbit Bazaar deals service: a small, non-root image (lab 0505).
FROM python:3.14-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PORT=8000

WORKDIR /srv

RUN groupadd --system --gid 10001 app \
 && useradd --system --uid 10001 --gid app --no-create-home --shell /usr/sbin/nologin app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ app/

USER 10001:10001
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"]
CMD ["python", "-m", "app.server"]
EOF
printf '.git\n.github\n.venv\n__pycache__\n*.pyc\ntests\nreports\ndist\nJenkinsfile\nsonar-project.properties\n.gitleaksignore\n*.md\n' > .dockerignore
cat .dockerignore
```

**🔍 Every line is a decision**

| Line | Hardening choice |
|---|---|
| `FROM python:3.14-slim` | A **slim** base: Python plus a minimal Debian, no compilers or extra tools, so far fewer packages (and CVEs) than the full image |
| `ENV PYTHONDONTWRITEBYTECODE=1` | No `.pyc` files written at runtime: lets the container run with a **read-only** filesystem |
| `useradd --system --uid 10001 … app` | A dedicated user with no login shell and no home |
| `COPY requirements.txt` then `RUN pip install --no-cache-dir` | Dependencies in their own layer (cached until requirements change), no pip cache left in the image |
| `COPY app/ app/` + `.dockerignore` | Only the app. `.dockerignore` keeps `.git` (history, maybe secrets), tests, CI files and the venv **out** of the image |
| `USER 10001:10001` | The app runs as **non-root**. If it's ever compromised, the attacker isn't root in the container |
| `HEALTHCHECK` | Docker itself checks `/health` and marks the container `unhealthy` if it stops answering |
| `CMD ["python", …]` | Exec form: Python is PID 1 and receives stop signals directly (lab 0004) |

✅ **Checkpoint:** the Dockerfile and `.dockerignore` are written (not committed yet).

---

### ⭐ Step 3 — Container Gates in the Pipeline

```bash
source ~/codekerdos/labs/0505/env.sh && cd ~/codekerdos/labs/0505/ob-deals-api
python3 - <<'EOF'
import pathlib
p = pathlib.Path("Jenkinsfile")
s = p.read_text()
container_stages = r"""    stage('Dockerfile: Trivy config') {
      steps {
        sh 'trivy config --skip-dirs .venv,reports --severity HIGH,CRITICAL --exit-code 1 .'
      }
    }

    stage('Build image') {
      steps {
        sh 'docker build --pull -t "ob-deals:$BUILD_NUMBER" .'
      }
    }

    stage('Image: Trivy scan') {
      steps {
        sh '''
          trivy image --scanners vuln,secret --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 "ob-deals:$BUILD_NUMBER"
          trivy image --format cyclonedx --output reports/sbom.cdx.json "ob-deals:$BUILD_NUMBER"
        '''
      }
    }

    stage('Image: smoke test') {
      steps {
        sh '''
          docker run -d --name "ob-smoke-$BUILD_NUMBER" -p 127.0.0.1::8000 \
            --read-only --cap-drop ALL --security-opt no-new-privileges \
            -e APP_VERSION="image-$BUILD_NUMBER" "ob-deals:$BUILD_NUMBER"
          PORT=$(docker port "ob-smoke-$BUILD_NUMBER" 8000/tcp | head -1 | cut -d: -f2)
          curl -fsS --retry 10 --retry-connrefused --retry-delay 1 "http://127.0.0.1:$PORT/health"
          echo "runs as uid $(docker exec "ob-smoke-$BUILD_NUMBER" id -u)"
          test "$(docker exec "ob-smoke-$BUILD_NUMBER" id -u)" = 10001
        '''
      }
      post {
        always {
          sh 'docker ps -aq --filter "name=ob-smoke-$BUILD_NUMBER" | xargs -r docker rm -f'
        }
      }
    }

"""
anchor = "    stage('Package') {"
assert anchor in s, "Package stage not found: is this the Jenkinsfile from lab 0504?"
assert "Trivy config" not in s, "container stages are already there"
s = s.replace(anchor, container_stages + anchor, 1)
s = s.replace("      archiveArtifacts artifacts: 'reports/**', allowEmptyArchive: true\n",
              "      archiveArtifacts artifacts: 'reports/**', allowEmptyArchive: true\n"
              "      sh 'docker images -q \"ob-deals:$BUILD_NUMBER\" | xargs -r docker rmi -f'\n", 1)
p.write_text(s)
EOF
grep -n "stage(" Jenkinsfile
git add Dockerfile .dockerignore Jenkinsfile
git commit -m "OB-5052: hardened image, Trivy config and image gates, SBOM, smoke test"
git push
```

**🔍 The container stages**

| Stage | What it checks | Fails when |
|---|---|---|
| Dockerfile: Trivy config | ~20 Dockerfile rules (root user, `ADD` from URLs, `latest` tags, secrets in `ENV`, …) | A HIGH or CRITICAL misconfiguration |
| Build image | `docker build --pull`: always pulls the **newest** base, so OS fixes arrive with every build | The build fails |
| Image: Trivy scan | Every OS package and Python package in the image, plus secrets left in layers | A HIGH/CRITICAL vulnerability **with a fix available**, or a secret |
| Image: smoke test | The container starts **read-only**, with **no Linux capabilities** and no privilege escalation, answers `/health`, and runs as uid **10001** | Any of these isn't true |
| `post always` | Archives the SBOM and removes the test image | |

Wait for the build (the first Trivy run downloads its vulnerability database: a minute more), then:

```bash
source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" http://localhost:8080/job/ob-deals-pipeline/lastBuild/consoleText \
  | grep -E 'Misconfigurations|Total: |runs as uid|QUALITY GATE STATUS|no leaks|vulnerable paths|Finished:'
```

✅ **Checkpoint:** a `Dockerfile │ dockerfile │ 0` misconfiguration row, `Total: 0 (HIGH: 0, CRITICAL: 0)` lines for the image,
`runs as uid 10001`, and `Finished: SUCCESS`.

---

### ⭐ Step 4 — Read the SBOM

```bash
source ~/codekerdos/labs/jenkins.env && cd ~/codekerdos/labs/0505
curl -s -u "$JUSER:$JTOKEN" http://localhost:8080/job/ob-deals-pipeline/lastSuccessfulBuild/artifact/reports/sbom.cdx.json -o sbom.cdx.json
python3 - <<'EOF'
import json
b = json.load(open("sbom.cdx.json"))
comps = b.get("components", [])
print(b["bomFormat"], b["specVersion"], "·", len(comps), "components")
kinds = {}
for c in comps:
    kinds[c.get("type", "?")] = kinds.get(c.get("type", "?"), 0) + 1
print("by type:", kinds)
for c in comps:
    if c.get("name", "").lower() in ("werkzeug", "openssl", "libc6", "python"):
        print(" ", c["name"], c.get("version"))
EOF
```

**🔍 Why keep an SBOM:** when the next big vulnerability is announced ("OpenSSL x.y is affected!"), you search your SBOMs and know
in minutes **which images, which builds** contain it, instead of guessing. Many customers and governments now require one.

✅ **Checkpoint:** `CycloneDX 1.x · <100-ish> components`, with libraries (`werkzeug`), OS packages (`libc6`, `openssl`) and their
versions.

---

### 🚀 Step 5 — Pin the Base Image by Digest  ·  *stretch*

A tag like `python:3.14-slim` moves when it's rebuilt; a **digest** (`@sha256:…`) never does. Pin it, and let a bot (Dependabot or
Renovate) propose updates:

```bash
source ~/codekerdos/labs/0505/env.sh && source ~/codekerdos/labs/jenkins.env && cd ~/codekerdos/labs/0505/ob-deals-api
git pull -q --ff-only
DIGEST=$(jssh "sudo -u jenkins-agent docker pull -q python:3.14-slim >/dev/null && sudo -u jenkins-agent docker image inspect --format '{{index .RepoDigests 0}}' python:3.14-slim" | sed 's/^python@//')
echo "$DIGEST"
sed -i "s|^FROM python:3.14-slim\$|FROM python:3.14-slim@$DIGEST|" Dockerfile
grep '^FROM' Dockerfile
git commit -am "OB-5053: pin the base image by digest" && git push
```

✅ **Checkpoint:** `FROM python:3.14-slim@sha256:…` and the next build is green.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "pip Needs Root"  ·  ~10 min

> 🎫 **Incident OB-5054 · from Asha:** "I'm adding a plugin system that installs extra packages when the container starts, and
> `pip` complained about permissions. I removed the `USER` line and now it works on my laptop. But Jenkins rejects it?"

Create the problem (Asha's push):

```bash
source ~/codekerdos/labs/0505/env.sh
T=$(mktemp -d) && gh repo clone "$REPO" "$T/asha" -- -q && cd "$T/asha"
grep -v '^USER ' Dockerfile > Dockerfile.new && mv Dockerfile.new Dockerfile
git diff --stat
GIT_AUTHOR_NAME="Asha Verma" GIT_AUTHOR_EMAIL="asha@orbitbazaar.example" GIT_COMMITTER_NAME="Asha Verma" \
  GIT_COMMITTER_EMAIL="asha@orbitbazaar.example" git -c commit.gpgsign=false commit -qam "OB-5054: let pip install plugins at startup"
git push -q && cd ~ && rm -rf "$T"
```

Wait for the build, then:

```bash
source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" http://localhost:8080/job/ob-deals-pipeline/lastBuild/consoleText | grep -E 'DS-?[0-9]+|Failures:|Finished:'
curl -s http://localhost:8000/health; echo
```

1. Which gate stopped the build, with which rule? Did any later stage run?
2. Why is "the app runs as root inside the container" a real risk, even though it's "only a container"?
3. Fix it, and answer Asha's actual need without root.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. **Dockerfile: Trivy config** failed with `DS-0002 (HIGH): Specify at least 1 USER command in Dockerfile with non-root user as
   argument`. Build image, the image scan, smoke test and Deploy never ran: `/health` still shows the previous build.
2. A process running as root inside a container is root on the container's filesystem and is one kernel bug, mount or
   misconfiguration away from root on the **host**. If the deals service is ever exploited, the attacker should land as an
   unprivileged user with nothing writable. Containers share the host's kernel: they are isolation, not a security boundary
   strong enough to rely on alone.
3. Put the `USER` line back. Installing packages **at runtime** is the real problem: the image should be **immutable** (everything
   installed at build time, read-only at runtime) so what was scanned is exactly what runs. Plugins go in `requirements.txt` and
   are installed during the build, as root, **before** `USER`:

```bash
source ~/codekerdos/labs/0505/env.sh && cd ~/codekerdos/labs/0505/ob-deals-api
git pull -q --ff-only
sed -i 's|^EXPOSE 8000$|USER 10001:10001\nEXPOSE 8000|' Dockerfile
grep -n -B1 -A1 '^USER' Dockerfile
git commit -am "OB-5054: run as non-root again; plugins are installed at build time"
git push
```

   The next build passes the config scan (`0` misconfigurations) and the smoke test prints `runs as uid 10001`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0505/incident.md <<'EOF'
Symptom: <which stage failed, with which rule>
Cause:   <what Asha changed, and why it's a risk>
Fix:     <what you changed, and the proof>
EOF
vim ~/codekerdos/labs/0505/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ push the fix first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0505/incident.md <<'EOF'
Symptom: the build after Asha's push failed at "Dockerfile: Trivy config" with DS-0002 (HIGH): no non-root USER; no image was built or deployed
Cause:   the USER 10001:10001 line was removed so pip could install plugins at runtime, which makes the app run as root and the image mutable
Fix:     restored USER 10001:10001 before EXPOSE; plugins belong in requirements.txt (installed at build time); next build: 0 misconfigurations, runs as uid 10001, SUCCESS
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0505/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Base images are **distroless** or minimal hardened images, pinned by digest and rebuilt automatically when the base gets fixes.
- Images are scanned in the pipeline **and** continuously in the registry: new CVEs appear for old images every day.
- Images are **signed** (Sigstore cosign) and the cluster only runs signed images that passed the gates (Phase 6, Docker level 3).
- Runtime hardening is enforced by the platform: read-only root filesystem, no root, dropped capabilities (Kubernetes Pod Security
  Standards).
- Accepted risks live in `.trivyignore` with the CVE, the reason, the owner and an **expiry date**, reviewed every sprint.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Keep the tunnel open, then:

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0505
cat > ~/codekerdos/labs/0505/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0505 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0505/verify-result.txt for submission.
# Read-only: it reads your AWS account, your Jenkins (through the SSH tunnel) and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0505; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
LOG() { jget "job/ob-deals-pipeline/$1/consoleText"; }
c_tools()    { V=$(jssh 'docker --version; trivy --version; id jenkins-agent'); printf '%s' "$V" | grep -q 'Docker version' && printf '%s' "$V" | grep -q 'Version: 0.75.0' && printf '%s' "$V" | grep -q '(docker)'; }
c_docker()   { D=$(raw "$REPO" Dockerfile); U=$(printf '%s\n' "$D" | sed -n 's/^USER[[:space:]]\{1,\}//p' | tail -1)
               [ -n "$U" ] && ! printf '%s' "$U" | grep -qE '^(0|root)(:|$)' && printf '%s' "$D" | grep -q '^HEALTHCHECK' \
               && printf '%s' "$D" | grep -qE '^FROM python:3\.[0-9]+-slim' && ! printf '%s' "$D" | grep -qE '^ADD +https?://' \
               && raw "$REPO" .dockerignore | grep -qx '.git'; }
c_jfile()    { F=$(raw "$REPO" Jenkinsfile); for w in 'trivy config' 'docker build --pull' 'trivy image' '--exit-code 1' 'HIGH,CRITICAL' 'cyclonedx' '--read-only' '--cap-drop ALL'; do printf '%s' "$F" | grep -qF -- "$w" || return 1; done
               ! printf '%s' "$F" | grep -q '|| *true'; }
c_green()    { L=$(LOG lastBuild); printf '%s' "$L" | grep -q 'Finished: SUCCESS' && printf '%s' "$L" | grep -q 'Total: 0 (HIGH: 0, CRITICAL: 0)' && printf '%s' "$L" | grep -q 'runs as uid 10001'; }
c_sbom()     { [ "$(jget job/ob-deals-pipeline/lastSuccessfulBuild/artifact/reports/sbom.cdx.json | pj 'd["bomFormat"] == "CycloneDX" and len(d.get("components", [])) > 20')" = True ]; }
c_ds002()    { for n in $(jget 'job/ob-deals-pipeline/api/json?tree=builds[number]' | pj '" ".join(str(b["number"]) for b in d["builds"])'); do
                 L=$(LOG "$n"); printf '%s' "$L" | grep -qE 'DS-?0002' && printf '%s' "$L" | grep -q 'Finished: FAILURE' && return 0; done; return 1; }
c_live()     { N=$(jget job/ob-deals-pipeline/lastSuccessfulBuild/api/json | pj 'd["number"]'); curl -fsS --max-time 5 http://localhost:8000/health | grep -q "\"build-$N\""; }
c_incident() { incident "$DIR/incident.md"; }
c_digest()   { raw "$REPO" Dockerfile | grep -qE '^FROM python:3\.[0-9]+-slim@sha256:[0-9a-f]{64}$'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · Jenkins user: ${JUSER:-?}"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Docker + Trivy 0.75.0; agent in docker group"    "Step 1: setup-docker.sh, then reconnect agent-1" c_tools
check 15 core    "Dockerfile: slim, non-root, healthcheck, ignore" "Step 2 (and the Fix-it)" c_docker
check 15 core    "Jenkinsfile: config + image gates, SBOM, smoke"  "Step 3" c_jfile
check 15 core    "Last build green: 0 HIGH/CRITICAL, uid 10001"    "Step 3; after the Fix-it, wait for the build" c_green
check 10 core    "CycloneDX SBOM archived"                         "Step 3: trivy image --format cyclonedx" c_sbom
check 10 core    "The config gate stopped the root image"          "Fix-it: Asha's push must fail first" c_ds002
check 10 core    "Live service = last green build"                 "Keep the tunnel open" c_live
check 15 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "Base image pinned by digest"                     "Step 5" c_digest
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0505/verify.sh.tmp ~/codekerdos/labs/0505/verify.sh && chmod +x ~/codekerdos/labs/0505/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0505/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0505/verify.sh
```

| Check | Points |
|---|---|
| Tools, Dockerfile, Jenkinsfile | 40 |
| Green build, SBOM, live service | 35 |
| Fix-it evidence and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0505/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0505`
3. A screenshot of the green build's graph showing all the gates

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `permission denied while trying to connect to the Docker daemon socket` in the build | The agent connected before it joined the `docker` group | Step 1's disconnect/launch lines (or **Nodes → agent-1 → Disconnect**, then **Launch agent**) |
| `Total: 1 (HIGH: 1, …)` in the image scan | A fixable HIGH/CRITICAL CVE in the base image or a library | Read the table: if it's a library, upgrade it in `requirements.txt`; if it's the OS, rebuild (`--pull` fetches the fixed base). If no fixed base exists yet, see the next row |
| You must ship despite a finding | A real, reviewed exception | `.trivyignore` with `CVE-…  # reason, owner, exp:2027-01-31` (Trivy honours `exp:`), committed through review. Never `--exit-code 0` |
| `failed to download vulnerability DB` | The server can't reach `mirror.gcr.io` (rare) | Rebuild; check `jssh 'curl -sI https://mirror.gcr.io'` |
| Smoke test: `Read-only file system` in the container log | Something writes to disk at runtime | That's the hardening working: write to a mounted volume or `--tmpfs /tmp`, not the image |
| `no space left on device` | Old images and layers | `jssh 'sudo docker system prune -af'` (safe on a build agent) |
| `python3 - <<'EOF'` says `container stages are already there` | You ran Step 3 twice | Fine: `git status` shows nothing new to commit |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep Docker, Trivy and the Jenkinsfile: lab 0509 reads them. Stop the server:

```bash
~/codekerdos/labs/jenkins-down.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- An image inherits its base image's packages and CVEs: start **slim**, add only what the app needs, `.dockerignore` the rest.
- Run as a **non-root** user, write nothing at runtime, and smoke-test with `--read-only --cap-drop ALL --security-opt no-new-privileges`.
- Two Trivy gates: **`trivy config`** for the Dockerfile, **`trivy image`** for what's inside; fail on HIGH/CRITICAL **with a fix**.
- `docker build --pull` and digest pinning control what base you get; an **SBOM** records what you shipped.
- Images are immutable: install at **build** time, never at start-up.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Multi-stage builds and distroless images (Phase 6, Docker level 3)
- Image signing and admission control (cosign, policy engines)
- Registry scanning and continuous monitoring of deployed images
- Rootless Docker and Podman on build agents

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Dockerfile best practices](https://docs.docker.com/build/building/best-practices/) · [Dockerfile reference: USER, HEALTHCHECK](https://docs.docker.com/reference/dockerfile/)
- [Trivy: misconfiguration scanning](https://trivy.dev/latest/docs/scanner/misconfiguration/) · [Trivy: container images](https://trivy.dev/latest/docs/target/container_image/)
- [Trivy: filtering and `.trivyignore`](https://trivy.dev/latest/docs/configuration/filtering/) · [CycloneDX](https://cyclonedx.org/)
- [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 24 notes](notes-session-24.md) · [Session 24 quiz](quiz-session-24.md) · [DevSecOps cheat sheet](cheatsheet-devsecops.md)
