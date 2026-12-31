# 0510 — Mini Project 4: From Commit to Production on EC2, Through Every Gate

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 5 · CI/CD Pipelines | 28 · Mini Project 4 & Assignment | 🏗️ **Built live in class, solo** ~120 min · 🚀 Stretch 15 min | 🟡 Credits: one `t3.micro` + its public IP ≈ US$0.02 per hour while it exists. Terminate it in the Cleanup | GitHub Actions, GHCR, EC2, SSH, Docker Compose, everything from labs 0501–0509 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

This is Phase 5's mini project: **build a CI/CD pipeline: app code → automated test → deploy to AWS EC2.** You've built every piece
already. Today you connect them into one delivery line that a real team could run: a merge to `main` is tested, scanned, built into
a signed-off image, approved, deployed to a production server, health-checked, and **rolled back automatically** if it isn't
healthy.

```text
 PR ──► ci (tests on 3.12–3.14) ──┐
        devsecops (gitleaks · SonarQube · Snyk · Trivy · kind) ──► merge to main
                                                                    │
 main ──► devsecops (again, on main) ──► image ghcr.io/<you>/ob-deals-api:sha-1a2b3c4
                                                                    │  workflow_run: success
 deliver ──► ⏸ approval (environment: production) ──► SSH (pinned host key) ──► deploy.sh on EC2
                                                       docker compose pull + up → /health ok? ──► ✅ live
                                                                                     no ──► ↩ roll back
```

> 🏗️ **How this project works:** everyone builds **their own** pipeline into **their own** AWS account, live in class, step by
> step with the trainer. Absent? Follow the same steps at home: it's graded the same way.

### What you deliver

| # | Requirement |
|---|---|
| R1 | A production server `ob-deals-prod` (`t3.micro`, Ubuntu 24.04) with Docker Compose, a `deploy` user that can only log in with its key, IMDSv2 |
| R2 | A dedicated **deploy key** (ed25519) stored as a **`production` environment secret**; the server's host key pinned in a `production` variable from the EC2 **console output** (never `StrictHostKeyChecking=no`) |
| R3 | `deploy/compose.yaml` (hardened runtime) and `deploy/deploy.sh` (health check + automatic rollback) in the repository |
| R4 | `deliver.yml`: runs only after `devsecops` **succeeds** on `main`, deploys the exact image those gates approved, waits for **approval**, checks the public `/health` |
| R5 | The site on `http://<server>/` serves the version of `main`'s latest commit |
| R6 | The Fix-it: a release that breaks in production is rolled back automatically, then fixed forward |
| R7 | `mp4-report.md`: your pipeline in your own words, with links |

### Your scenario

> 🎫 **Ticket OB-5101 · from Meera:** "Time to go live. The deals service moves to its own production server. Every change must
> pass every check we've built, and nothing reaches customers without my approval. If a release breaks in production, the old
> version must be back within a minute, without anyone logging in."

![Mini Project 4: a merge to main runs devsecops, which pushes ghcr.io/<you>/ob-deals-api:sha-…; its success triggers deliver, which waits for approval in the production environment, then connects over SSH to ob-deals-prod using the deploy key from the environment secret and the host key pinned from the EC2 console, copies compose.yaml and deploy.sh, and runs deploy.sh: docker compose pull and up, check /health, keep the release or roll back to the previous tag; customers reach port 80](images/0510-mini-project-4.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Design and build a complete CI/CD pipeline from commit to a running server, reusing CI gates instead of duplicating them
- Deploy to EC2 over SSH safely: dedicated key, dedicated user, pinned host key, environment-scoped secret, approval
- Run a container in production with Docker Compose and a hardened runtime
- Implement health-checked deployments with automatic rollback, and redeploy any earlier version by its tag
- Diagnose a production-only failure caused by configuration drift

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0507](../session-25-github-actions/0507-secrets-environments-releases.md) | The `production` environment with you as required reviewer |
| [0508](../session-26-actions-devsecops/0508-actions-devsecops-pipeline.md) | `devsecops` green on `main`, the image pullable anonymously from GHCR |
| [0509](../session-27-ai-insight/0509-ai-pipelines.md) | `deploy-fixed.yml`: today's `deliver.yml` grows from it |
| AWS CLI signed in | `aws login --remote`; credits left (Billing → Credits) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Project Steps

### Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0510
cat > ~/codekerdos/labs/0510/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0510 — Start here. Checks AWS and GitHub, creates the dedicated deploy key, finds the default VPC and your IP, clones
# ob-deals-api, and writes the production server's first-boot script. Safe to run again (it never replaces the key).
set -euo pipefail
W="$HOME/codekerdos/labs/0510"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "AWS CLI signed in: account …${ACCOUNT: -4}, region $AWS_REGION"
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
REPO="$GHUSER/ob-deals-api"; OWNER=$(printf '%s' "$GHUSER" | tr '[:upper:]' '[:lower:]')
[ "$(gh api "repos/$REPO/actions/workflows/devsecops.yml/runs?branch=main&event=push&per_page=1" --jq '.workflow_runs[0].conclusion' 2>/dev/null)" = success ] \
  || { echo "  ✖ devsecops isn't green on main → lab 0508"; exit 1; }
gh api "repos/$REPO/environments/production" --jq .name >/dev/null 2>&1 || { echo "  ✖ no production environment → lab 0507, Step 3"; exit 1; }
ok "devsecops is green on main; the production environment exists"
mkdir -p ~/.ssh && chmod 700 ~/.ssh
if [ ! -f ~/.ssh/ob-deploy-key ]; then
  ssh-keygen -q -t ed25519 -N '' -C "ob-deals deploy key (GitHub Actions → ob-deals-prod)" -f ~/.ssh/ob-deploy-key
  ok "new deploy key ~/.ssh/ob-deploy-key (used only for this deployment)"
else ok "deploy key ~/.ssh/ob-deploy-key already exists: kept"; fi
VPC=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true --query 'Vpcs[0].VpcId' --output text)
SUBNET=$(aws ec2 describe-subnets --filters Name=vpc-id,Values="$VPC" Name=availability-zone,Values="${AWS_REGION}a" --query 'Subnets[0].SubnetId' --output text)
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export VPC=$VPC SUBNET=$SUBNET
export AMI=resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id
export REPO=$REPO GHUSER=$GHUSER OWNER=$OWNER
EOF
if [ -d ob-deals-api/.git ]; then git -C ob-deals-api switch -q main && git -C ob-deals-api pull -q --ff-only && ok "ob-deals-api updated"
else gh repo clone "$REPO" ob-deals-api -- -q && ok "cloned $REPO"; fi
PUB=$(cat ~/.ssh/ob-deploy-key.pub)
cat > userdata-prod.sh <<UD
#!/bin/bash
# ob-deals-prod: the production server. cloud-init runs this ONCE, as root, on the first boot.
set -euxo pipefail
apt-get update -y
apt-get install -y docker.io docker-compose-v2 curl
systemctl enable --now docker
useradd --create-home --shell /bin/bash --groups docker deploy
install -d -o deploy -g deploy -m 0700 /home/deploy/.ssh
echo '$PUB' > /home/deploy/.ssh/authorized_keys
chown deploy:deploy /home/deploy/.ssh/authorized_keys && chmod 0600 /home/deploy/.ssh/authorized_keys
install -d -o deploy -g deploy -m 0755 /opt/ob-deals
UD
ok "userdata-prod.sh (Docker + Compose, user deploy with the deploy key only, /opt/ob-deals)"
echo "READY — run: source ~/codekerdos/labs/0510/env.sh && cd ~/codekerdos/labs/0510"
START_SH
mv ~/codekerdos/labs/0510/start-lab.sh.tmp ~/codekerdos/labs/0510/start-lab.sh && chmod +x ~/codekerdos/labs/0510/start-lab.sh && ~/codekerdos/labs/0510/start-lab.sh
```

</details>

✅ **Checkpoint:** `devsecops is green on main`, a deploy key, `userdata-prod.sh …`, `READY`.

> 🔁 **New terminal?** Always start with `source ~/codekerdos/labs/0510/env.sh && cd ~/codekerdos/labs/0510`.

---

## Part A — The Production Server  ·  ~20 min

```bash
source ~/codekerdos/labs/0510/env.sh && cd ~/codekerdos/labs/0510
cat userdata-prod.sh
PSG=$(aws ec2 create-security-group --group-name ob-prod-sg --description "ob-deals-prod: HTTP from all, SSH for deployments" \
  --vpc-id "$VPC" --tag-specifications 'ResourceType=security-group,Tags=[{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0510}]' \
  --query GroupId --output text)
echo "export PSG=$PSG" >> env.sh
aws ec2 authorize-security-group-ingress --group-id "$PSG" --protocol tcp --port 80 --cidr 0.0.0.0/0 --query Return
aws ec2 authorize-security-group-ingress --group-id "$PSG" --protocol tcp --port 22 --cidr 0.0.0.0/0 --query Return
PID=$(aws ec2 run-instances --image-id "$AMI" --instance-type t3.micro \
  --security-group-ids "$PSG" --subnet-id "$SUBNET" --associate-public-ip-address \
  --user-data file://userdata-prod.sh --metadata-options HttpTokens=required,HttpEndpoint=enabled \
  --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=10,VolumeType=gp3,Encrypted=true,DeleteOnTermination=true}' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ob-deals-prod},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0510}]' \
                       'ResourceType=volume,Tags=[{Key=Name,Value=ob-deals-prod-root},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0510}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-running --instance-ids "$PID"
PIP=$(aws ec2 describe-instances --instance-ids "$PID" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
printf 'export PID=%s PIP=%s\n' "$PID" "$PIP" >> env.sh && echo "$PID $PIP"
```

**🔍 The SSH trade-off, honestly:** GitHub's runners connect from thousands of changing addresses, so port 22 must be open to the
internet (lab 0501's "my IP only" isn't possible here). What keeps that safe:

| Defence | How |
|---|---|
| **No passwords at all** | Ubuntu cloud images allow key login only; there is no EC2 key pair, and only the `deploy` user has a key |
| A **dedicated key** for this one job | If it leaks, you revoke one key; nothing else used it |
| The key reaches **only** the `production` job | Environment secret + required reviewer (lab 0507) |
| The **server** is verified too | Its host key is pinned (Part B), so a fake server can't receive the deployment |
| In production you'd remove the open port | OIDC + SSM Run Command, or a self-hosted runner inside the VPC (In Production) |

✅ **Checkpoint:** an `i-…` ID and a public IP; two security group rules (`80` and `22` from `0.0.0.0/0`).

---

## Part B — Pin the Server's Identity  ·  ~10 min

The first time you SSH to a server, it shows its **host key**: "trust me, I'm the server". Instead of trusting whatever answers,
read the real key from a channel an attacker can't touch: the instance's **console output**, which only your AWS account can see.
cloud-init prints the host keys there on first boot:

```bash
source ~/codekerdos/labs/0510/env.sh && cd ~/codekerdos/labs/0510
until aws ec2 get-console-output --instance-id "$PID" --latest --output text 2>/dev/null | grep -q 'END SSH HOST KEY KEYS'; do echo "… waiting for the first boot to print the host keys"; sleep 15; done
HOSTKEY=$(aws ec2 get-console-output --instance-id "$PID" --latest --output text | sed -n '/BEGIN SSH HOST KEY KEYS/,/END SSH HOST KEY KEYS/p' | grep -m1 '^ssh-ed25519 ' | cut -d' ' -f1,2)
echo "$PIP $HOSTKEY" > known_hosts.prod
cat known_hosts.prod
ssh-keyscan -t ed25519 "$PIP" 2>/dev/null | cut -d' ' -f2,3
until ssh -o UserKnownHostsFile=known_hosts.prod -o StrictHostKeyChecking=yes -i ~/.ssh/ob-deploy-key "deploy@$PIP" 'cloud-init status --wait >/dev/null; docker compose version' 2>/dev/null; do echo "… waiting for cloud-init"; sleep 15; done
```

**🔍 What you proved:** the key the network handed you (`ssh-keyscan`) is the same as the one AWS printed (console). Then you
logged in with `StrictHostKeyChecking=yes`: SSH refuses to connect if the server's key doesn't match `known_hosts.prod`. GitHub
Actions will use exactly this file.

✅ **Checkpoint:** `known_hosts.prod` holds `<IP> ssh-ed25519 AAAA…`; the `ssh-keyscan` line shows the **same** `AAAA…` key; then
`Docker Compose version v2.…`.

---

## Part C — Give GitHub the Keys to Production Only  ·  ~10 min

```bash
source ~/codekerdos/labs/0510/env.sh && cd ~/codekerdos/labs/0510
gh secret set EC2_SSH_KEY --repo "$REPO" --env production < ~/.ssh/ob-deploy-key
gh variable set EC2_HOST --repo "$REPO" --env production --body "$PIP"
gh variable set EC2_KNOWN_HOSTS --repo "$REPO" --env production < known_hosts.prod
gh secret list --repo "$REPO" --env production
gh variable list --repo "$REPO" --env production
```

**🔍 Why environment-level:** a repository secret is available to every workflow job (CI, scans, a PR's test job). An
**environment** secret is handed only to a job that declares `environment: production`, and only after the required reviewer
approves and the branch policy allows it. `< ~/.ssh/ob-deploy-key` sends the file directly: the private key is never shown or
typed.

✅ **Checkpoint:** `EC2_SSH_KEY` (and `PROD_API_KEY` from lab 0507) in the production secrets; `EC2_HOST` and `EC2_KNOWN_HOSTS` in
its variables.

---

## Part D — The Deployment Files and the Delivery Workflow  ·  ~30 min

> 🎫 **Ticket OB-5102:** "Deliver every approved build of `main` to production, with a health check and automatic rollback."

```bash
source ~/codekerdos/labs/0510/env.sh && cd ~/codekerdos/labs/0510/ob-deals-api
git switch -c feat/OB-5102-deliver-to-ec2
mkdir -p deploy
cat > deploy/compose.yaml <<'EOF'
# Production runtime for the deals service (lab 0510). IMAGE and TAG come from deploy.sh.
services:
  web:
    image: ${IMAGE}:${TAG}
    ports:
      - "80:8000"
    environment:
      APP_VERSION: ${TAG}
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped
EOF
cat > deploy/deploy.sh <<'EOF'
#!/usr/bin/env bash
# deploy.sh <image> <tag> — runs ON the production server as "deploy": start a release with Docker Compose, check /health,
# keep it if healthy, otherwise roll back to the previous release and fail.
set -euo pipefail
IMAGE=$1 TAG=$2
cd /opt/ob-deals
PREV=$(cat current-tag 2>/dev/null || echo "")
echo "▶ deploying $IMAGE:$TAG (previous: ${PREV:-none})"
export IMAGE TAG
docker compose pull --quiet
docker compose up -d --remove-orphans
for attempt in $(seq 1 20); do
  if curl -fsS --max-time 2 http://localhost/health 2>/dev/null | grep -q "\"version\": \"$TAG\""; then
    echo "$TAG" > current-tag
    echo "✅ $TAG is live (healthy after $attempt checks)"
    exit 0
  fi
  sleep 3
done
echo "❌ $TAG did not become healthy. Its last log lines:"
docker compose logs --tail 15 web || echo "(no logs)"
if [ -n "$PREV" ]; then
  TAG=$PREV docker compose up -d --remove-orphans
  echo "↩ rolled back to $PREV"
fi
exit 1
EOF
chmod +x deploy/deploy.sh
cat > .github/workflows/deliver.yml <<'EOF'
name: deliver
on:
  workflow_run:
    workflows: [devsecops]
    types: [completed]
    branches: [main]
  workflow_dispatch:
    inputs:
      tag:
        description: "Image tag to deploy, for example sha-1a2b3c4 (to roll back or forward by hand)"
        required: true

permissions:
  contents: read

concurrency:
  group: deliver-production
  cancel-in-progress: false

jobs:
  deploy:
    if: github.event_name == 'workflow_dispatch' || (github.event.workflow_run.conclusion == 'success' && github.event.workflow_run.event == 'push')
    runs-on: ubuntu-24.04
    environment:
      name: production
      url: http://${{ vars.EC2_HOST }}/
    env:
      EC2_HOST: ${{ vars.EC2_HOST }}
    steps:
      - uses: actions/checkout@v6
        with:
          ref: ${{ github.event.workflow_run.head_sha || github.sha }}
      - name: Which image?
        env:
          INPUT_TAG: ${{ inputs.tag }}
          RUN_SHA: ${{ github.event.workflow_run.head_sha }}
        run: |
          if [ -n "$INPUT_TAG" ]; then TAG="$INPUT_TAG"; else TAG="sha-${RUN_SHA::7}"; fi
          echo "IMAGE=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"
          echo "TAG=$TAG" >> "$GITHUB_ENV"
          echo "Deploying $TAG to $EC2_HOST"
      - name: SSH with the deploy key and the pinned host key
        env:
          SSH_KEY: ${{ secrets.EC2_SSH_KEY }}
          KNOWN_HOSTS: ${{ vars.EC2_KNOWN_HOSTS }}
        run: |
          install -m 700 -d ~/.ssh
          printf '%s\n' "$KNOWN_HOSTS" > ~/.ssh/known_hosts
          (umask 077; printf '%s\n' "$SSH_KEY" > ~/.ssh/deploy_key)
          printf 'Host prod\n  HostName %s\n  User deploy\n  IdentityFile ~/.ssh/deploy_key\n  IdentitiesOnly yes\n  StrictHostKeyChecking yes\n' "$EC2_HOST" > ~/.ssh/config
          ssh prod 'hostname; docker compose version'
      - name: Copy the deployment files
        run: scp deploy/compose.yaml deploy/deploy.sh prod:/opt/ob-deals/
      - name: Deploy, health-check, roll back on failure
        run: ssh prod "bash /opt/ob-deals/deploy.sh '$IMAGE' '$TAG'"
      - name: Customers can reach it
        run: curl -fsS --retry 5 --retry-delay 3 "http://$EC2_HOST/health"
      - name: Forget the key
        if: always()
        run: rm -f ~/.ssh/deploy_key
EOF
git add deploy .github/workflows/deliver.yml
git commit -m "OB-5102: deliver approved builds of main to ob-deals-prod, with rollback"
git push -u origin HEAD
gh pr create --fill && gh pr merge --squash --auto
```

**🔍 How the pieces connect**

| Piece | Decision |
|---|---|
| `on: workflow_run: workflows: [devsecops] … branches: [main]` | Deliver starts when the gates **finish** on `main`, and `if:` lets it run only if they **succeeded** on a **push**. No gate is duplicated, and no ungated image can be deployed |
| `TAG=sha-${RUN_SHA::7}` | Deploys the **exact** image devsecops built and scanned for that commit, never `:latest` |
| `environment: production` | Waits for your approval; only now does the job receive `EC2_SSH_KEY` |
| `StrictHostKeyChecking yes` + pinned `known_hosts` | Connects only to the real server |
| `concurrency: deliver-production`, no cancelling | Two deployments never overlap, and one in progress is never killed halfway |
| `deploy.sh` | Pull, start, poll `/health` for the **new** version for up to a minute; keep it, or put the previous tag back and **fail the job** |
| `workflow_dispatch` with `tag` | Deploy any earlier tag by hand: a manual rollback is just another deployment |
| `compose.yaml` | The same hardening as the CI smoke test: read-only, no capabilities, no privilege escalation, restart on crash |

Wait for the PR to merge (its checks take 5–8 minutes), then follow `main`:

```bash
source ~/codekerdos/labs/0510/env.sh && cd ~/codekerdos/labs/0510/ob-deals-api
gh pr view feat/OB-5102-deliver-to-ec2 --json state --jq .state
git switch main && git pull --ff-only
gh run list --workflow devsecops.yml --branch main --limit 1
```

---

## Part E — Approve, Deploy, Verify  ·  ~15 min

When `devsecops` on `main` is green, `deliver` starts and **waits**. Approve it (on GitHub: Actions → `deliver` → **Review
deployments** → **production** → **Approve and deploy**, or with the terminal block from lab 0507 using this run's ID), then:

```bash
source ~/codekerdos/labs/0510/env.sh && cd ~/codekerdos/labs/0510/ob-deals-api
RUN=$(gh run list --workflow deliver.yml --limit 1 --json databaseId --jq '.[0].databaseId')
gh run watch "$RUN" --exit-status
gh run view "$RUN" --log | grep -E 'Deploying|▶ deploying|✅|rolled back' | sed 's/.*Z //'
echo "main is at sha-$(git rev-parse --short=7 HEAD)"
curl -s "http://$PIP/health"; echo
curl -s "http://$PIP/" | grep -o '<h1>.*</h1>'
```

Open `http://<your server IP>/` in your browser: Orbit Bazaar's deals, live on AWS, version `sha-…`.

✅ **Checkpoint:** the run ends with `✅ sha-… is live`; `/health` returns the same `sha-…` as `main`; the page shows **🛒 Orbit
Bazaar deals**. On GitHub, **Environments → production** shows the deployment with its URL.

---

## Part F — Fix-it: "Green Everywhere, Down in Production"  ·  ~20 min

> 🎫 **Incident OB-5105 · from Ravi:** "I made the currency configurable (we're launching in Dubai next year). Tests, scans,
> the container smoke test and the kind deployment all pass. Merging now!"

Create the problem (Ravi's PR):

```bash
source ~/codekerdos/labs/0510/env.sh
T=$(mktemp -d) && gh repo clone "$REPO" "$T/ravi" -- -q && cd "$T/ravi"
git switch -q -c feat/OB-5105-currency
python3 - <<'EOF'
import pathlib
p = pathlib.Path("app/server.py"); s = p.read_text()
old = 'def main():\n    print(f"ob-deals {VERSION} listening on port {PORT}", flush=True)\n'
new = ('def main():\n    currency = os.environ["DEALS_CURRENCY"]          # OB-5105: required, no default\n'
       '    print(f"ob-deals {VERSION} listening on port {PORT}, prices in {currency}", flush=True)\n')
assert old in s; p.write_text(s.replace(old, new, 1))
p = pathlib.Path(".github/workflows/devsecops.yml"); s = p.read_text()
old = '-e APP_VERSION="$TAG" "$IMAGE:$TAG"'
assert old in s; p.write_text(s.replace(old, '-e APP_VERSION="$TAG" -e DEALS_CURRENCY=INR "$IMAGE:$TAG"', 1))
p = pathlib.Path("k8s/deployment.yaml"); s = p.read_text()
old = "            - name: APP_VERSION\n              value: kind-smoke\n"
assert old in s; p.write_text(s.replace(old, old + "            - name: DEALS_CURRENCY\n              value: INR\n", 1))
EOF
git diff --stat
git add -A
GIT_AUTHOR_NAME="Ravi Kumar" GIT_AUTHOR_EMAIL="ravi@orbitbazaar.example" GIT_COMMITTER_NAME="Ravi Kumar" \
  GIT_COMMITTER_EMAIL="ravi@orbitbazaar.example" git -c commit.gpgsign=false commit -qm "OB-5105: configurable currency"
git push -q -u origin HEAD
gh pr create --title "OB-5105: configurable currency" --body "DEALS_CURRENCY is now required. — Ravi" --head feat/OB-5105-currency
gh pr merge feat/OB-5105-currency --squash --auto
cd ~ && rm -rf "$T"
```

The PR goes green and merges itself; `devsecops` runs on `main`; `deliver` waits. **Approve it**, then watch:

```bash
source ~/codekerdos/labs/0510/env.sh && cd ~/codekerdos/labs/0510/ob-deals-api
git switch main && git pull -q --ff-only
RUN=$(gh run list --workflow deliver.yml --limit 1 --json databaseId --jq '.[0].databaseId')
gh run watch "$RUN"
gh run view "$RUN" --log-failed | grep -E 'deploying|KeyError|DEALS_CURRENCY|did not become healthy|rolled back' | sed 's/.*Z //' | head -8
curl -s "http://$PIP/health"; echo
echo "main is at sha-$(git rev-parse --short=7 HEAD)"
```

1. What happened to customers during this release? Which version is live now?
2. Every check passed. Why did it still break **in production only**?
3. Fix it forward (through a PR), and prove the new version is live.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. Almost nothing. The new container crashed on start (`KeyError: 'DEALS_CURRENCY'`), never answered `/health`, and after about a
   minute `deploy.sh` put the **previous** tag back (`↩ rolled back to sha-…`) and failed the job. `/health` shows the previous
   version, not `main`'s HEAD. The pipeline is red, the site is up: that's what rollback is for.
2. **Configuration drift.** Ravi added the new required variable everywhere *he* tested it: the CI smoke test (`-e
   DEALS_CURRENCY=INR`) and the kind manifest. Production's configuration lives in `deploy/compose.yaml`, which he didn't change.
   Tests can only prove what their environment contains. (Two lessons: keep one source of configuration, and give settings safe
   defaults or fail with a clear message.)
3. Add the setting to production's runtime, through a PR, and approve the deployment:

```bash
source ~/codekerdos/labs/0510/env.sh && cd ~/codekerdos/labs/0510/ob-deals-api
git switch main && git pull -q --ff-only
git switch -c fix/OB-5105-prod-currency
sed -i 's|^      APP_VERSION: ${TAG}$|      APP_VERSION: ${TAG}\n      DEALS_CURRENCY: INR|' deploy/compose.yaml
cat deploy/compose.yaml
git commit -am "OB-5105: production needs DEALS_CURRENCY too"
git push -u origin HEAD
gh pr create --fill && gh pr merge --squash --auto
```

   After it merges and `devsecops` is green, approve `deliver`. It ends with `✅ sha-… is live`, and `/health` shows `main`'s
   newest `sha-…`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0510/incident.md <<'EOF'
Symptom: <what the deploy log showed, and what customers saw>
Cause:   <why it passed CI and failed in production>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0510/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix forward first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0510/incident.md <<'EOF'
Symptom: the deliver run for OB-5105 failed: the new container crashed with KeyError 'DEALS_CURRENCY', /health never showed the new tag, deploy.sh rolled back to the previous tag, so customers kept the old version
Cause:   configuration drift: DEALS_CURRENCY became required and was added to the CI smoke test and the kind manifest, but not to production's deploy/compose.yaml
Fix:     added DEALS_CURRENCY: INR to deploy/compose.yaml through a PR; after approval deliver ended with "sha-… is live" and /health shows main's latest sha
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0510/incident.md
```

The last command must print `3`.

</details>

---

## Part G — The Report  ·  ~10 min

```bash
source ~/codekerdos/labs/0510/env.sh
cat > ~/codekerdos/labs/0510/mp4-report.md <<EOF
# Mini Project 4 — report

Repository:            https://github.com/$REPO
Site:                  http://$PIP/
Gates before an image: <list them in order>
How a release is approved: <who, where>
Last good deployment run:  <URL of a green deliver run>
Rolled-back deployment run: <URL of the OB-5105 deliver run>
How to roll back by hand:  <the exact command>
What I'd improve next:     <one change, and why>
EOF
vim ~/codekerdos/labs/0510/mp4-report.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: a completed <code>mp4-report.md</code> (paste the whole block, then fix the two run URLs)</summary>

```bash
source ~/codekerdos/labs/0510/env.sh
GOOD=$(gh run list --repo "$REPO" --workflow deliver.yml --status success --limit 1 --json url --jq '.[0].url')
BAD=$(gh run list --repo "$REPO" --workflow deliver.yml --status failure --limit 1 --json url --jq '.[0].url')
cat > ~/codekerdos/labs/0510/mp4-report.md <<EOF
# Mini Project 4 — report

Repository:            https://github.com/$REPO
Site:                  http://$PIP/
Gates before an image: tests on Python 3.12-3.14 (ci), gitleaks, SonarQube Cloud quality gate, Snyk (high), Trivy config, build, Trivy image (HIGH/CRITICAL fixable), smoke test read-only, kind deployment
How a release is approved: I approve the production environment's pending deployment on the deliver run (required reviewer)
Last good deployment run:  $GOOD
Rolled-back deployment run: $BAD
How to roll back by hand:  gh workflow run deliver.yml -f tag=sha-<previous commit>, then approve it
What I'd improve next:     replace the open SSH port with OIDC + SSM Run Command, so no deploy key exists at all
EOF
cat ~/codekerdos/labs/0510/mp4-report.md
```

</details>

✅ **Checkpoint:** 8 filled lines, no `<…>` left.

---

### 🚀 Stretch — Roll Back and Forward by Hand

Deploy the previous good version on purpose, check it, then deploy `main` again:

```bash
source ~/codekerdos/labs/0510/env.sh && cd ~/codekerdos/labs/0510/ob-deals-api
git switch main && git pull -q --ff-only
OLD="sha-$(git rev-parse --short=7 HEAD~2)"; NEW="sha-$(git rev-parse --short=7 HEAD)"; echo "old=$OLD new=$NEW"
gh workflow run deliver.yml --ref main -f tag="$OLD"
echo "Approve it, then: curl -s http://$PIP/health ; and afterwards: gh workflow run deliver.yml --ref main -f tag=$NEW (approve again)"
```

✅ **Checkpoint:** `/health` shows `$OLD`, then `$NEW` again; both `deliver` runs are green.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- No SSH at all: GitHub **OIDC** assumes an IAM role, which sends the deploy command through **SSM Run Command** (or CodeDeploy);
  the instance has no open port 22 and there is no key to leak.
- More than one server behind a **load balancer**, deployed one at a time (rolling) or as blue/green, so a bad release never
  takes the site down even briefly.
- Images are pulled by **digest**, signed, and verified before they run.
- Configuration lives in **one** place (environment files or a parameter store) used by every environment, so CI and production
  can't drift apart.
- Monitoring and alerts watch the release (Phase 8); automated rollback triggers on error rates, not only on `/health`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0510
cat > ~/codekerdos/labs/0510/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0510 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0510/verify-result.txt for submission.
# Read-only: it reads your AWS account, your server's web page and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0510; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
REPO="$GHUSER/ob-deals-api"
[ -f "$DIR/env.sh" ] && . "$DIR/env.sh"
HEAD7() { g "repos/$REPO/commits/main" --jq '.sha[0:7]'; }
c_server()   { [ "$(a ec2 describe-instances --instance-ids "${PID:-x}" --query 'Reservations[0].Instances[0].[State.Name,MetadataOptions.HttpTokens]' --output text | tr '\t' ' ')" = "running required" ]; }
c_sg()       { R=$(a ec2 describe-security-group-rules --filters Name=group-id,Values="${PSG:-x}" --query 'SecurityGroupRules[?!IsEgress].FromPort' --output text | tr '\t' '\n' | sort -n | tr '\n' ' '); [ "$R" = "22 80 " ]; }
c_live()     { curl -fsS --max-time 5 "http://${PIP:-x}/health" | grep -q "\"sha-$(HEAD7)\""; }
c_env()      { g "repos/$REPO/environments/production/secrets" --jq '.secrets[].name' | grep -qx EC2_SSH_KEY \
               && g "repos/$REPO/environments/production/variables/EC2_HOST" --jq .value | grep -qx "${PIP:-x}" \
               && g "repos/$REPO/environments/production/variables/EC2_KNOWN_HOSTS" --jq .value | grep -q "^${PIP:-x} ssh-ed25519 AAAA"; }
c_workflow() { F=$(raw "$REPO" .github/workflows/deliver.yml); for w in 'workflow_run' 'devsecops' 'environment:' 'production' 'StrictHostKeyChecking yes' 'known_hosts' 'deploy.sh'; do printf '%s' "$F" | grep -qF "$w" || return 1; done
               ! printf '%s' "$F" | grep -qiE 'StrictHostKeyChecking[ =]+no' && raw "$REPO" deploy/deploy.sh | grep -q 'rolled back'; }
c_deliver()  { [ "$(g "repos/$REPO/actions/workflows/deliver.yml/runs?per_page=1" --jq '.workflow_runs[0].conclusion')" = success ]; }
c_rollback() { C=$(g "repos/$REPO/actions/workflows/deliver.yml/runs?per_page=30" --jq '[.workflow_runs[].conclusion] | join(" ")'); printf '%s' "$C" | grep -q failure && printf '%s' "$C" | grep -q success; }
c_compose()  { C=$(raw "$REPO" deploy/compose.yaml); for w in 'DEALS_CURRENCY' 'read_only: true' 'ALL' 'no-new-privileges'; do printf '%s' "$C" | grep -q "$w" || return 1; done; }
c_incident() { incident "$DIR/incident.md"; }
c_report()   { filled "$DIR/mp4-report.md" && [ "$(grep -cE '^[A-Z][^:]+:[[:space:]]+[^[:space:]]' "$DIR/mp4-report.md")" -ge 8 ]; }
c_manual()   { [ -n "$(g "repos/$REPO/actions/workflows/deliver.yml/runs?event=workflow_dispatch&status=success&per_page=5" --jq '.workflow_runs[0].id // empty')" ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · AWS: $(aws sts get-caller-identity --query Arn --output text 2>/dev/null | sed 's#.*:##')"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "ob-deals-prod running, IMDSv2 required"          "Part A" c_server
check 5  core    "Security group: exactly ports 22 and 80"         "Part A" c_sg
check 15 core    "Site serves main's latest sha"                   "Parts D–F: approve the newest deliver run" c_live
check 10 core    "production: deploy key, host, pinned host key"   "Parts B–C" c_env
check 10 core    "deliver.yml: after devsecops, approval, pinning" "Part D" c_workflow
check 15 core    "Latest deliver run green"                        "Part F fix forward, then approve" c_deliver
check 10 core    "A failed (rolled back) and a green deliver run"  "Part F" c_rollback
check 5  core    "compose.yaml hardened, with DEALS_CURRENCY"      "Parts D and F" c_compose
check 15 core    "incident.md has Symptom, Cause and Fix"          "Part F: fill in all three lines" c_incident
check 10 core    "mp4-report.md filled in"                         "Part G" c_report
check 10 stretch "A manual (workflow_dispatch) deployment passed"  "Stretch" c_manual
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0510/verify.sh.tmp ~/codekerdos/labs/0510/verify.sh && chmod +x ~/codekerdos/labs/0510/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0510/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0510/verify.sh
```

| Check | Points |
|---|---|
| Server, network, secrets and pinning | 20 |
| The workflow, the live site and green delivery | 40 |
| Rollback evidence, compose, `incident.md` | 30 |
| `mp4-report.md` | 10 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0510/verify-result.txt`
2. `mp4-report.md` and `incident.md` from `~/codekerdos/labs/0510`
3. A screenshot of the site in your browser, and of the rolled-back `deliver` run's log

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| The console-output loop never ends | Console output isn't available yet (it can take 5 minutes) | Keep waiting; check the instance is `running` |
| `Host key verification failed` in `deliver` | `EC2_KNOWN_HOSTS` doesn't match the server (new instance, or a stopped/started one with a new IP) | Redo Part B and Part C for the current IP and key |
| `Permission denied (publickey)` | The secret isn't the private key that matches the server's `authorized_keys` | `gh secret set EC2_SSH_KEY --env production < ~/.ssh/ob-deploy-key` again |
| `deliver` didn't start after `devsecops` | `devsecops` failed, ran on a PR, or `deliver.yml` wasn't on `main` yet | `gh run list --workflow devsecops.yml --branch main`; the `if:` requires a successful **push** run |
| `deliver` waits forever | Nobody approved it | Actions → the run → **Review deployments** |
| `docker compose pull` says `unauthorized` / `denied` | The GHCR package is private | Lab 0508, Step 4: make it public |
| Deploy rolls back with `Bind for 0.0.0.0:80 failed: port is already allocated` | An old container from a manual test holds port 80 | `ssh -o UserKnownHostsFile=known_hosts.prod -i ~/.ssh/ob-deploy-key deploy@$PIP 'docker ps'`; remove the stray container |
| `curl` to `http://<IP>/` times out from your laptop | Port 80 rule missing, or the container isn't running | `aws ec2 describe-security-group-rules …`; `ssh … 'cd /opt/ob-deals && docker compose ps'` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh` and submitting. This ends Phase 5: remove the production server **and** the Jenkins server, the keys
and the deploy secret.

```bash
source ~/codekerdos/labs/0510/env.sh
aws ec2 terminate-instances --instance-ids "$PID" --query 'TerminatingInstances[0].CurrentState.Name' --output text
aws ec2 wait instance-terminated --instance-ids "$PID"
aws ec2 delete-security-group --group-id "$PSG"
gh secret delete EC2_SSH_KEY --repo "$REPO" --env production
rm -f ~/.ssh/ob-deploy-key ~/.ssh/ob-deploy-key.pub
aws ec2 describe-instances --filters Name=tag:Lab,Values=0510 --query 'Reservations[].Instances[].State.Name' --output text
```

Then delete the Jenkins server with the 🗑️ block in [lab 0501's Cleanup](../session-23-jenkins/0501-jenkins-on-ec2.md#-cleanup),
and revoke the tokens you no longer need: SonarQube Cloud (**My Account → Security**: `jenkins-ob-deals`) and Jenkins API tokens
die with the server. Keep the repository, its workflows and the GHCR image: they're your portfolio.

✅ The last line prints only `terminated`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A delivery pipeline **reuses** the CI gates (`workflow_run` on success) and deploys the **exact** image they approved, by tag.
- SSH deploys need four things: a **dedicated key**, a **dedicated user**, a **pinned host key** from a trusted channel, and the
  key scoped to an **approved environment**.
- Health-checked deploys with **automatic rollback** turn a broken release into a red pipeline instead of an outage.
- A manual rollback is just a deployment of an older tag.
- "Passes in CI, fails in production" usually means **configuration drift**: keep configuration in one place.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [The `workflow_run` event](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_run) · [Deployments and environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)
- [EC2: get console output](https://docs.aws.amazon.com/cli/latest/reference/ec2/get-console-output.html) · [OpenSSH `known_hosts` and `StrictHostKeyChecking`](https://man.openbsd.org/ssh_config#StrictHostKeyChecking)
- [Docker Compose file reference](https://docs.docker.com/reference/compose-file/services/) · [Configuring OIDC in AWS for GitHub Actions](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Phase 5 assignment: design a pipeline](assignment-phase-5-pipeline-design.md) · [Session 28 notes](notes-session-28.md) · [Session 28 quiz](quiz-session-28.md)
