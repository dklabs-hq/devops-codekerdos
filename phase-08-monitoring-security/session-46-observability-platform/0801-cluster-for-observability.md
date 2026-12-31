# 0801 — A Cluster Sized for Observability, and a Guard on the Credits

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 8 · Monitoring, Logging & Security | 46 · Observability and the platform | ⭐ Core 55 min (15 of them waiting for AWS) · 🚀 Stretch 10 min | 🟡 Credits: about **US$0.34 an hour while the cluster runs**, about **US$0.80 a day paused**. The whole of Phase 8 (8 sessions) is budgeted at **about US$27–30**, with a hard stop at US$35 | kops 1.37, kubectl 1.37, Helm 4.3, AWS CLI (Budgets, EventBridge Scheduler, Free Tier API) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

For the next six sessions you'll **watch** the shop: metrics, dashboards, alerts, central logs, security scans. All of that is
software too, and it runs on the same cluster as the shop. Prometheus, Grafana, Elasticsearch and Kibana need about **8–10 GiB of
memory** between them, so the Phase 6 cluster (two 2 GiB workers) can't hold them. Today you rebuild it with bigger workers, from
the same recipe, and put a **guard on your AWS credits** before anything else runs.

| Piece | Phase 6 | Phase 8 | Why |
|---|---|---|---|
| Control plane | 1 × `c7i-flex.large` (2 vCPU, 4 GiB) | same | etcd and the API server are unchanged |
| Workers | 2 × `t3.small` (2 vCPU, 2 GiB) | **2 × `m7i-flex.large` (2 vCPU, 8 GiB)** | Observability tools are memory-hungry; `m7i-flex` is Free-plan-eligible |
| Worker disks | 20 GiB | 30 GiB | Container images for Elasticsearch and Kibana are large |
| Cost guard | budget alert from Phase 3 | + a **US$35 budget** on gross usage, + an **automatic nightly pause** at 23:30 IST, + a **credit check** before the build | Credits are money: they must last |

```text
 your laptop (WSL)                             AWS ap-south-1 (your account)
 ┌─────────────────────┐  443 (your IP only)  ┌───────────────────────────────────────────────────────────┐
 │ kubectl, kops, helm ├─────────────────────►│ NLB ──► control plane c7i-flex.large                      │
 │ k8s-cost.sh         │                      │ node 1 m7i-flex.large 8 GiB   node 2 m7i-flex.large 8 GiB  │
 └─────────┬───────────┘                      │   traefik · shop (web, api, db) · room for monitoring     │
           │                                  └───────────────────────────────────────────────────────────┘
           │   AWS Budgets "ob-phase8" (US$35, gross)  ·  EventBridge Scheduler: pause every night 23:30 IST
           └── Free Tier API: credits left, plan expiry
```

![The Phase 8 cluster: kops builds the same ob-k8s cluster as Phase 6 with a c7i-flex.large control plane and two m7i-flex.large workers with 8 GiB each; Traefik and the shop return from your repository; an AWS budget of 35 US dollars on gross usage emails you at 50, 80 and 100 percent; EventBridge Scheduler scales both Auto Scaling groups to zero every night at 23:30 IST; the start block refuses to build when less than 40 dollars of credits are left](images/0801-observability-cluster.svg)

> 💸 **About the credits, honestly.** By Phase 8 your AWS account is more than six months old, so it's on the **Paid plan**: unused
> credits still pay your bill until they expire (12 months after sign-up), but **anything beyond the credits is charged to your
> card**. The start block reads your remaining credits and refuses to build the cluster with less than US$40 left. Pause the
> cluster at the end of **every** session (`k8s-pause.sh`); the nightly schedule is the safety net, not the plan.

### Your scenario

> 🎫 **Ticket OB-8011 · from Meera:** "Peak season is coming and we're blind: when the shop slows down, we find out from customers.
> Bring the cluster back with room for proper monitoring and logging, and make sure a forgotten cluster can never eat the budget."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Check your AWS credits and plan from the command line before spending anything
- Rebuild the kops cluster with workers sized for an observability stack
- Put a cost guard in place: a budget on gross usage and an automatic nightly pause with EventBridge Scheduler
- Bring the platform (Gateway API, Traefik) and the shop back from your repository with Helm
- Read a node's capacity, allocatable memory and requests, and fix a pod that can never be scheduled

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Phase 6 Kubernetes track | You built and deleted the `ob-k8s` cluster (labs [0601](../../phase-06-containers-orchestration/kubernetes/session-29-kops-cluster/0601-kops-cluster-on-aws.md), [0613](../../phase-06-containers-orchestration/kubernetes/session-40-mini-project-5b/0613-mini-project-5b-shop-on-kubernetes.md)); `ob-shop-k8s` on GitHub with `charts/ob-shop` and `platform/traefik-values.yaml` |
| AWS | Paid plan (or a Free plan account younger than six months), AWS CLI v2 signed in: `aws login --remote` |
| Tools | `kops`, `kubectl`, `helm` from Phase 6 (Step 1 checks and updates them), `openssl`, `curl`, `python3` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here (and check the credits)

The block checks your sign-ins, **reads your remaining credits**, writes the cluster settings and the helper scripts for Phase 8,
and makes sure `ob-shop-k8s` is cloned.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0801
cat > ~/codekerdos/labs/0801/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0801 — Start here. Checks AWS, GitHub and your credits; writes k8s.env, the helper scripts and p8-env.sh; clones
# ob-shop-k8s. Safe to run again. Set OB_CREDITS_OK=1 only if the trainer checked your credits in the console with you.
set -euo pipefail
L="$HOME/codekerdos/labs"; W="$L/0801"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
for t in curl python3 git ssh-keygen openssl; do command -v "$t" >/dev/null 2>&1 || { echo "  ✖ $t missing → sudo apt install -y curl python3 git openssh-client openssl"; exit 1; }; done
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "AWS CLI signed in: account …${ACCOUNT: -4}, region $AWS_REGION"
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
# ── Credits: never build what you can't pay for
PLAN=$(aws freetier get-account-plan-state --region us-east-1 --output json 2>/dev/null || true)
if [ -n "$PLAN" ]; then
  printf '%s' "$PLAN" | python3 -c 'import json,sys; d=json.load(sys.stdin); c=d.get("accountPlanRemainingCredits") or {}
print("plan=%s status=%s credits=%s %s expires=%s" % (d.get("accountPlanType"), d.get("accountPlanStatus"), c.get("amount", "?"), c.get("unit", ""), d.get("accountPlanExpirationDate", "-")))' | tee "$W/credits.txt"
  LEFT=$(printf '%s' "$PLAN" | python3 -c 'import json,sys; print(int(float((json.load(sys.stdin).get("accountPlanRemainingCredits") or {}).get("amount", 0))))')
  STATUS=$(printf '%s' "$PLAN" | python3 -c 'import json,sys; print(json.load(sys.stdin).get("accountPlanStatus", ""))')
  [ "$STATUS" != EXPIRED ] || { echo "  ✖ Your Free plan has expired: upgrade to the Paid plan (Billing → Upgrade plan), then run this again"; exit 1; }
  if [ "$LEFT" -lt 40 ] && [ "${OB_CREDITS_OK:-0}" != 1 ]; then
    echo "  ✖ Only US\$$LEFT of credits left; Phase 8 needs about US\$30 (40 with a margin). Talk to the trainer before you build"; exit 1; fi
  ok "credits: US\$$LEFT left (saved in $W/credits.txt)"
else
  echo "  ⚠ The Free Tier API didn't answer. Open Billing and Cost Management → Credits in the console and check you have US\$40 or more."
  [ "${OB_CREDITS_OK:-0}" = 1 ] || { echo "    Then run:  OB_CREDITS_OK=1 ~/codekerdos/labs/0801/start-lab.sh"; exit 1; }
  echo "plan=unknown credits=checked-in-console" > "$W/credits.txt"
fi
cat > "$L/k8s.env" <<EOF
# Kubernetes settings (lab 0801, Phase 8). Loaded by k8s-env.sh, k8s-login.sh and every verify.sh.
export AWS_REGION=ap-south-1
export KOPS_CLUSTER_NAME=ob-k8s.k8s.local
export KOPS_STATE_STORE=s3://ob-kops-$ACCOUNT-ap-south-1
export GHUSER=$GHUSER
EOF
cat > "$L/k8s-env.sh" <<'EOF'
# source ~/codekerdos/labs/k8s-env.sh — loads k8s.env and SHORT-LIVED AWS credentials for kops into THIS shell only.
. "$HOME/codekerdos/labs/k8s.env"
if CREDS=$(aws configure export-credentials --format env 2>/dev/null); then eval "$CREDS"; unset CREDS
  echo "✔ kops can use your AWS session ($(aws sts get-caller-identity --query Arn --output text | sed 's#.*/##')) until it expires"
else echo "✖ The AWS CLI isn't signed in: run  aws login --remote  then source this file again"; fi
EOF
cat > "$L/k8s-login.sh" <<'EOF'
#!/usr/bin/env bash
# k8s-login.sh — start of every session: fresh AWS credentials for kops, a fresh 24-hour admin certificate for kubectl.
set -eo pipefail
. "$HOME/codekerdos/labs/k8s-env.sh"
kops export kubeconfig --admin=24h
kubectl get nodes
EOF
cat > "$L/k8s-myip.sh" <<'EOF'
#!/usr/bin/env bash
# k8s-myip.sh — your public IP changed? Allow ONLY the new one to reach the API, SSH and the Traefik load balancer.
set -eo pipefail
. "$HOME/codekerdos/labs/k8s-env.sh"
IP=$(curl -fsS https://checkip.amazonaws.com | tr -d '[:space:]')
kops edit cluster --unset spec.kubernetesApiAccess --unset spec.sshAccess --set spec.kubernetesApiAccess="$IP/32" --set spec.sshAccess="$IP/32"
kops update cluster --yes --admin=24h
if kubectl get svc traefik -n traefik >/dev/null 2>&1; then
  kubectl patch svc traefik -n traefik --type merge -p "{\"spec\":{\"loadBalancerSourceRanges\":[\"$IP/32\"]}}"
  sed -i "s#- [0-9.]*/32#- $IP/32#" "$HOME/codekerdos/labs/ob-shop-k8s/platform/traefik-values.yaml"
fi
echo "✔ The API, SSH and Traefik now accept only $IP/32 (give the load balancers a few seconds)"
EOF
cat > "$L/k8s-pause.sh" <<'EOF'
#!/usr/bin/env bash
# k8s-pause.sh — end of EVERY session: stop all cluster servers. Disks, the API load balancer and the state store stay,
# so everything (Prometheus data, Elasticsearch indices, the shop's database) comes back on resume. About US$0.80 a day.
set -eo pipefail
. "$HOME/codekerdos/labs/k8s-env.sh"
kops edit instancegroup nodes-ap-south-1a --set spec.minSize=0 --set spec.maxSize=0
kops edit instancegroup control-plane-ap-south-1a --set spec.minSize=0 --set spec.maxSize=0
kops update cluster --yes --create-kube-config=false
echo "✔ Paused. Servers stop within a minute or two. Resume with ~/codekerdos/labs/k8s-resume.sh"
EOF
cat > "$L/k8s-resume.sh" <<'EOF'
#!/usr/bin/env bash
# k8s-resume.sh — start of a session: start the cluster again (after k8s-pause.sh or the nightly auto-pause) and wait.
set -eo pipefail
. "$HOME/codekerdos/labs/k8s-env.sh"
kops edit instancegroup control-plane-ap-south-1a --set spec.minSize=1 --set spec.maxSize=1
kops edit instancegroup nodes-ap-south-1a --set spec.minSize=2 --set spec.maxSize=2
kops update cluster --yes --admin=24h
kops validate cluster --wait 20m
EOF
cat > "$L/k8s-cost.sh" <<'EOF'
#!/usr/bin/env bash
# k8s-cost.sh — what is running, what it costs, how many credits are left. Read-only; run it whenever you wonder.
set -u
. "$HOME/codekerdos/labs/k8s.env"; export AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null) || { echo "✖ aws login --remote first"; exit 1; }
echo "── Servers of $KOPS_CLUSTER_NAME"
aws ec2 describe-instances --region ap-south-1 --filters "Name=tag:KubernetesCluster,Values=$KOPS_CLUSTER_NAME" "Name=instance-state-name,Values=pending,running" \
  --query 'Reservations[].Instances[].[InstanceType,State.Name]' --output text | sort | uniq -c | sed 's/^/   /'
N=$(aws ec2 describe-instances --region ap-south-1 --filters "Name=tag:KubernetesCluster,Values=$KOPS_CLUSTER_NAME" "Name=instance-state-name,Values=pending,running" --query 'length(Reservations[].Instances[])' --output text)
[ "$N" = 0 ] && echo "   none running: paused (about US\$0.80 a day for disks and the API load balancer)" || echo "   $N running: about US\$0.34 an hour"
echo "── Budget ob-phase8 (gross usage this month, before credits)"
aws budgets describe-budget --account-id "$ACCOUNT" --budget-name ob-phase8 \
  --query '[Budget.CalculatedSpend.ActualSpend.Amount, Budget.CalculatedSpend.ForecastedSpend.Amount, Budget.BudgetLimit.Amount]' \
  --output text 2>/dev/null | awk '{printf "   spent US$%.2f · forecast US$%.2f · limit US$%.0f\n", $1, $2, $3}' || echo "   no budget yet (lab 0801, Step 3)"
echo "── Credits"
aws freetier get-account-plan-state --region us-east-1 --query '[accountPlanType, accountPlanRemainingCredits.amount]' --output text 2>/dev/null \
  | awk '{printf "   %s plan · US$%.2f of credits left\n", $1, $2}' || echo "   Free Tier API unavailable: check Billing → Credits in the console"
echo "── Nightly auto-pause"
aws scheduler list-schedules --region ap-south-1 --name-prefix ob-k8s-nightly-pause --query 'Schedules[].[Name,State]' --output text 2>/dev/null | sed 's/^/   /'
EOF
chmod +x "$L/k8s-login.sh" "$L/k8s-myip.sh" "$L/k8s-pause.sh" "$L/k8s-resume.sh" "$L/k8s-cost.sh"
ok "k8s.env and k8s-env/login/myip/pause/resume/cost scripts"
if [ -f "$HOME/.ssh/ob-k8s" ]; then ok "SSH key ~/.ssh/ob-k8s kept"
else mkdir -p "$HOME/.ssh" && chmod 700 "$HOME/.ssh" && ssh-keygen -q -t ed25519 -N '' -C "ob-k8s nodes" -f "$HOME/.ssh/ob-k8s" && ok "SSH key ~/.ssh/ob-k8s created"; fi
R="$L/ob-shop-k8s"
if [ -d "$R/.git" ]; then git -C "$R" switch -q main && git -C "$R" pull -q --ff-only && ok "ob-shop-k8s updated"
else gh repo clone "$GHUSER/ob-shop-k8s" "$R" -- -q && ok "cloned $GHUSER/ob-shop-k8s"; fi
[ -f "$R/charts/ob-shop/Chart.yaml" ] && [ -f "$R/platform/traefik-values.yaml" ] || { echo "  ✖ charts/ob-shop or platform/traefik-values.yaml missing in ob-shop-k8s → labs 0606 and 0613"; exit 1; }
ok "chart $(grep '^version:' "$R/charts/ob-shop/Chart.yaml" | cut -d' ' -f2) and Traefik values found"
cat > "$L/p8-env.sh" <<'EOF'
# source ~/codekerdos/labs/p8-env.sh — Phase 8 shell settings: repo path, image name, the storefront's address, helpers.
. "$HOME/codekerdos/labs/k8s.env"
export R="$HOME/codekerdos/labs/ob-shop-k8s" OWNER; OWNER=$(echo "$GHUSER" | tr '[:upper:]' '[:lower:]')
export IMG="ghcr.io/$OWNER/ob-shop-api"
LB=$(kubectl get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].hostname}' 2>/dev/null || true); export LB
shop() { curl -s --max-time 5 "http://$LB$1"; echo; }
cd "$R" 2>/dev/null || true
EOF
ok "p8-env.sh (source it at the start of every Phase 8 lab)"
echo "READY — next: Step 1"
START_SH
mv ~/codekerdos/labs/0801/start-lab.sh.tmp ~/codekerdos/labs/0801/start-lab.sh && chmod +x ~/codekerdos/labs/0801/start-lab.sh && ~/codekerdos/labs/0801/start-lab.sh
```

</details>

✅ **Checkpoint:** a line like `plan=PAID status=ACTIVE credits=148.37 USD expires=…`, then `✔` lines for AWS, GitHub, the credits, the
scripts, the SSH key, `ob-shop-k8s` and `p8-env.sh`, then `READY`.

| New in `~/codekerdos/labs` | What it's for |
|---|---|
| `k8s-pause.sh` / `k8s-resume.sh` | End and start of **every** session from now on. Paused, the cluster costs about US$0.80 a day instead of US$8 |
| `k8s-cost.sh` | What's running, what this month has cost before credits, how many credits are left, whether the auto-pause is on |
| `p8-env.sh` | `source` it at the start of every Phase 8 lab: repository path, image name, the storefront's address, `shop /api/…` |
| `k8s-myip.sh` | Now also updates Traefik's load balancer, not just the API |

> 🔍 `aws freetier get-account-plan-state` is the API behind the console's **Cost and Usage** widget: plan type, status, remaining
> credits, expiry. It's free to call.

---

### ⭐ Step 1 — Tools at the Right Versions

```bash
kops version 2>/dev/null; kubectl version --client 2>/dev/null | head -1; helm version --short 2>/dev/null
```

You need **kops 1.37.0**, **kubectl 1.37.x** and **Helm 4.3.x**. If kubectl still says 1.36 (Phase 6 started there), or anything is
missing, install the exact versions with their checksums:

```bash
cd /tmp
OS=$(uname -s | tr '[:upper:]' '[:lower:]'); ARCH=$(uname -m); [ "$ARCH" = x86_64 ] && ARCH=amd64; [ "$ARCH" = aarch64 ] && ARCH=arm64
curl -fsSLO "https://dl.k8s.io/release/v1.37.4/bin/$OS/$ARCH/kubectl"
curl -fsSLO "https://dl.k8s.io/release/v1.37.4/bin/$OS/$ARCH/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
sudo install -m 0755 kubectl /usr/local/bin/ && rm kubectl kubectl.sha256
command -v kops >/dev/null || { curl -fsSLo kops "https://github.com/kubernetes/kops/releases/download/v1.37.0/kops-$OS-$ARCH" \
  && curl -fsSLo kops.sha256 "https://github.com/kubernetes/kops/releases/download/v1.37.0/kops-$OS-$ARCH.sha256" \
  && echo "$(cat kops.sha256)  kops" | sha256sum --check && sudo install -m 0755 kops /usr/local/bin/ && rm kops kops.sha256; }
kubectl version --client | head -1
kops version
helm version --short
```

🍎 **Mac:** `shasum -a 256 --check`. **Helm missing?** Lab [0607](../../phase-06-containers-orchestration/kubernetes/session-35-helm/0607-helm-package-deploy.md), Step 1 installs 4.3.3.

✅ **Checkpoint:** `kubectl: OK`, then `Client Version: v1.37.4`, `Client version: 1.37.0`, `v4.3.3+…`.

---

### ⭐ Step 2 — State Store and the Bigger Cluster

Same recipe as lab 0601, with two changes: Kubernetes **1.37.4** from the start, and **m7i-flex.large** workers with 30 GiB disks.

```bash
source ~/codekerdos/labs/k8s-env.sh
B=${KOPS_STATE_STORE#s3://}
aws s3api create-bucket --bucket "$B" --region ap-south-1 --create-bucket-configuration LocationConstraint=ap-south-1 2>/dev/null || echo "(bucket exists)"
aws s3api put-public-access-block --bucket "$B" \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3api put-bucket-versioning --bucket "$B" --versioning-configuration Status=Enabled
aws s3api put-bucket-encryption --bucket "$B" \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"},"BucketKeyEnabled":true}]}'
aws s3api put-bucket-tagging --bucket "$B" --tagging 'TagSet=[{Key=project,Value=ob-k8s},{Key=lab,Value=0801}]'
MYIP=$(curl -fsS https://checkip.amazonaws.com | tr -d '[:space:]'); echo "Your public IP: $MYIP"
kops create cluster \
  --cloud aws --zones ap-south-1a \
  --kubernetes-version 1.37.4 \
  --networking cilium \
  --control-plane-size c7i-flex.large --control-plane-volume-size 20 \
  --node-size m7i-flex.large --node-count 2 --node-volume-size 30 \
  --dns none \
  --admin-access "$MYIP/32" \
  --ssh-public-key ~/.ssh/ob-k8s.pub \
  --cloud-labels "project=ob-k8s,phase=8" \
  --set spec.metricsServer.enabled=true
kops get instancegroups
kops update cluster --yes --admin=24h
kops validate cluster --wait 20m
```

| Change from 0601 | Why |
|---|---|
| `--kubernetes-version 1.37.4` | No upgrade lab this time: start on the newest version kops 1.37 supports |
| `--node-size m7i-flex.large` | 8 GiB each: room for the shop **and** Prometheus, Grafana, Elasticsearch, Kibana, Filebeat |
| `--node-volume-size 30` | The Elastic images alone are about 1.5 GB per node |
| `--cloud-labels "…,phase=8"` | The tag makes this phase's spend easy to find in Cost Explorer |
| No `cpuCredits` edit | That setting is for burstable `t3` instances; `m7i-flex` has no CPU credits to overspend |

`kops validate` takes **10–15 minutes**. Do Step 3 in a **second terminal** while you wait.

✅ **Checkpoint:** `nodes-ap-south-1a  Node  m7i-flex.large  2  2`; `kops validate` ends with `Your cluster ob-k8s.k8s.local is ready`.

---

### ⭐ Step 3 — The Cost Guard (while the cluster builds)

> 🎫 **Ticket OB-8012 · from Asha:** "Last term someone left a cluster running over the holidays. Two guards, please: an email long
> before the money runs out, and something that stops the servers even when nobody remembers."

**1. A budget on gross usage.** Credits make your bill look like US$0, so a normal budget never warns you. This one ignores
credits and measures what you're **using up**:

```bash
read -r -p "Email for budget alerts: " EMAIL
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
aws budgets create-budget --account-id "$ACCOUNT" \
  --budget '{"BudgetName":"ob-phase8","BudgetLimit":{"Amount":"35","Unit":"USD"},"TimeUnit":"MONTHLY","BudgetType":"COST",
             "CostTypes":{"IncludeCredit":false,"IncludeRefund":false}}' \
  --notifications-with-subscribers "$(python3 -c 'import json,sys; print(json.dumps([{"Notification":{"NotificationType":"ACTUAL","ComparisonOperator":"GREATER_THAN","Threshold":t,"ThresholdType":"PERCENTAGE"},"Subscribers":[{"SubscriptionType":"EMAIL","Address":sys.argv[1]}]} for t in (50,80,100)]))' "$EMAIL")"
aws budgets describe-budget --account-id "$ACCOUNT" --budget-name ob-phase8 --query 'Budget.[BudgetName,BudgetLimit.Amount,CostTypes.IncludeCredit]' --output text
```

| Setting | Why |
|---|---|
| `"IncludeCredit": false` | Measure usage **before** credits: the number that drains your credits |
| `35` USD, `MONTHLY` | The whole phase (8 sessions over about 3 weeks) is budgeted at about US$27–30 |
| Notifications at 50 / 80 / 100 % | Three emails: notice, act, stop |

**2. An automatic nightly pause.** EventBridge Scheduler calls the Auto Scaling API at 23:30 IST every night and sets both of the
cluster's groups to **0** servers. It uses a role that may do exactly that and nothing else:

<details>
<summary>👉 <b>Click to view</b> — create <code>k8s-autopause.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > ~/codekerdos/labs/k8s-autopause.sh.tmp <<'AUTOPAUSE_SH'
#!/usr/bin/env bash
# k8s-autopause.sh on|off — every night at 23:30 IST, scale the cluster's Auto Scaling groups to 0 (k8s-resume.sh brings them back).
# Creates (on) or removes (off) an IAM role that may only update these groups, and one schedule per group.
set -euo pipefail
. "$HOME/codekerdos/labs/k8s.env"; export AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
ROLE=ob-k8s-autopause
ASGS=$(aws autoscaling describe-auto-scaling-groups --region ap-south-1 \
  --filters "Name=tag:KubernetesCluster,Values=$KOPS_CLUSTER_NAME" --query 'AutoScalingGroups[].AutoScalingGroupName' --output text)
case "${1:-on}" in
on)
  [ -n "$ASGS" ] || { echo "✖ No Auto Scaling groups for $KOPS_CLUSTER_NAME yet: run this after kops update cluster --yes"; exit 1; }
  TRUST='{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"scheduler.amazonaws.com"},"Action":"sts:AssumeRole",
          "Condition":{"StringEquals":{"aws:SourceAccount":"'"$ACCOUNT"'"}}}]}'
  aws iam get-role --role-name "$ROLE" >/dev/null 2>&1 || aws iam create-role --role-name "$ROLE" --assume-role-policy-document "$TRUST" \
    --description "EventBridge Scheduler: pause the ob-k8s cluster at night" >/dev/null
  POLICY='{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"autoscaling:UpdateAutoScalingGroup",
           "Resource":"arn:aws:autoscaling:ap-south-1:'"$ACCOUNT"':autoScalingGroup:*:autoScalingGroupName/*'"$KOPS_CLUSTER_NAME"'",
           "Condition":{"StringEquals":{"aws:ResourceTag/KubernetesCluster":"'"$KOPS_CLUSTER_NAME"'"}}}]}'
  aws iam put-role-policy --role-name "$ROLE" --policy-name pause-ob-k8s --policy-document "$POLICY"
  sleep 10   # IAM changes take a few seconds to reach the Scheduler
  i=0
  for G in $ASGS; do
    i=$((i + 1)); NAME="ob-k8s-nightly-pause-$i"
    INPUT=$(python3 -c 'import json,sys; print(json.dumps({"AutoScalingGroupName": sys.argv[1], "MinSize": 0, "MaxSize": 0, "DesiredCapacity": 0}))' "$G")
    TARGET=$(python3 -c 'import json,sys; print(json.dumps({"Arn": "arn:aws:scheduler:::aws-sdk:autoscaling:updateAutoScalingGroup", "RoleArn": sys.argv[1], "Input": sys.argv[2]}))' \
      "arn:aws:iam::$ACCOUNT:role/$ROLE" "$INPUT")
    aws scheduler delete-schedule --region ap-south-1 --name "$NAME" >/dev/null 2>&1 || true
    aws scheduler create-schedule --region ap-south-1 --name "$NAME" --schedule-expression 'cron(30 23 * * ? *)' \
      --schedule-expression-timezone Asia/Kolkata --flexible-time-window Mode=OFF --target "$TARGET" \
      --description "Pause $G every night" >/dev/null
    echo "✔ $NAME: $G → 0 servers every night at 23:30 IST"
  done ;;
off)
  for N in $(aws scheduler list-schedules --region ap-south-1 --name-prefix ob-k8s-nightly-pause --query 'Schedules[].Name' --output text); do
    aws scheduler delete-schedule --region ap-south-1 --name "$N" && echo "✔ removed $N"; done
  aws iam delete-role-policy --role-name "$ROLE" --policy-name pause-ob-k8s 2>/dev/null || true
  aws iam delete-role --role-name "$ROLE" 2>/dev/null && echo "✔ removed role $ROLE" || true ;;
*) echo "usage: k8s-autopause.sh on|off"; exit 1 ;;
esac
AUTOPAUSE_SH
mv ~/codekerdos/labs/k8s-autopause.sh.tmp ~/codekerdos/labs/k8s-autopause.sh && chmod +x ~/codekerdos/labs/k8s-autopause.sh && echo "✔ k8s-autopause.sh created"
```

</details>

Once `kops update cluster --yes` has run (the Auto Scaling groups exist), switch it on and look at your cost report:

```bash
source ~/codekerdos/labs/k8s-env.sh
~/codekerdos/labs/k8s-autopause.sh on
aws scheduler get-schedule --region ap-south-1 --name ob-k8s-nightly-pause-1 --query '[ScheduleExpression,ScheduleExpressionTimezone,State,Target.Arn]' --output text
~/codekerdos/labs/k8s-cost.sh
```

| Piece | What it does |
|---|---|
| `aws-sdk:autoscaling:updateAutoScalingGroup` | A Scheduler **universal target**: it can call almost any AWS API directly, no Lambda function needed |
| `cron(30 23 * * ? *)` + `Asia/Kolkata` | 23:30 in India every day; the Scheduler handles the time zone |
| The role's policy | `UpdateAutoScalingGroup` only, only on groups named `…ob-k8s.k8s.local` **and** tagged with the cluster: the schedule can't touch anything else |
| `k8s-resume.sh` | `kops update` puts the groups back to the instance-group sizes (1 and 2) |

✅ **Checkpoint:** `ob-phase8  30.0  False`; two `✔ ob-k8s-nightly-pause-…` lines; the schedule shows `cron(30 23 * * ? *)
Asia/Kolkata ENABLED arn:aws:scheduler:::aws-sdk:autoscaling:updateAutoScalingGroup`; `k8s-cost.sh` lists 3 servers running,
your budget and credits, and two `ENABLED` schedules.

> ⏰ **Working past 23:30?** The cluster will stop under you. Run `~/codekerdos/labs/k8s-resume.sh` and carry on: it's a safety net,
> not a curfew.

---

### ⭐ Step 4 — The Platform and the Shop, Back from Git

Everything the cluster ran in Phase 6 is in your repository. Reinstall it: the Gateway API CRDs, Traefik (with your **current** IP),
the namespace, the database password, and the shop release.

```bash
source ~/codekerdos/labs/p8-env.sh
MYIP=$(curl -fsS https://checkip.amazonaws.com | tr -d '[:space:]')
sed -i "s#- [0-9.]*/32#- $MYIP/32#" platform/traefik-values.yaml && grep -A1 loadBalancerSourceRanges platform/traefik-values.yaml
kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.1/standard-install.yaml
helm repo add traefik https://traefik.github.io/charts 2>/dev/null; helm repo update traefik
helm upgrade --install traefik traefik/traefik --version 43.4.0 --namespace traefik --create-namespace \
  --values platform/traefik-values.yaml --wait
kubectl create namespace shop --dry-run=client -o yaml | kubectl apply -f -
kubectl label namespace shop pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/enforce-version=latest \
  pod-security.kubernetes.io/warn=restricted app.kubernetes.io/part-of=orbit-bazaar --overwrite
kubectl get secret db-credentials -n shop >/dev/null 2>&1 || kubectl create secret generic db-credentials -n shop \
  --from-literal=POSTGRES_USER=shop --from-literal=POSTGRES_DB=shop --from-literal=POSTGRES_PASSWORD="$(openssl rand -base64 24)"
helm upgrade --install shop charts/ob-shop -n shop -f charts/values-shop.yaml --rollback-on-failure --timeout 5m
kubectl get pods -n shop
source ~/codekerdos/labs/p8-env.sh
echo "$LB"; sleep 60; shop /api/info
git add platform/traefik-values.yaml && git commit -qm "OB-8013: Traefik open to my current IP" && git push -q || true
```

✅ **Checkpoint:** Traefik `deployed`; pods `shop-api-…` ×2, `shop-web-…` ×2, `shop-db-0`, all `1/1 Running`; `/api/info` shows
`"version": "3.0.0"` and `"mode": "postgres"`. (A new NLB needs a minute or two before it answers.)

---

### ⭐ Step 5 — Read the Room: Capacity, Allocatable, Requests

The scheduler places pods by their **requests** (what they reserve), not by what they actually use. Before you install anything
else, look at how much room is left:

```bash
kubectl get nodes -l node-role.kubernetes.io/node -o custom-columns='NODE:.metadata.name,CAPACITY:.status.capacity.memory,ALLOCATABLE:.status.allocatable.memory,CPU:.status.allocatable.cpu'
kubectl describe nodes -l node-role.kubernetes.io/node | grep -A8 'Allocated resources'
kubectl top nodes
kubectl top pods -A --sort-by=memory | head -12
```

| Number | Means |
|---|---|
| **Capacity** | The whole machine: about 7.6 GiB of an 8 GiB `m7i-flex.large` is visible to Linux |
| **Allocatable** | Capacity minus what kops reserves for the kubelet, the OS and eviction headroom: what pods may **request** |
| **Allocated (requests)** | The sum of the requests of the pods on the node: the scheduler's view of "full" |
| **`kubectl top`** | Real use right now, from metrics-server: usually far below the requests |

Plan the next labs against it:

| Coming in | Requests about | Lab |
|---|---|---|
| kube-prometheus-stack (Prometheus, Grafana, Alertmanager, exporters, operator) | 1.2 GiB | 0802 |
| Elasticsearch + Kibana + Filebeat ×2 + ECK operator | 3.6 GiB | 0807 |
| Shop, Traefik, Cilium, CoreDNS, CSI (already running) | 1.4 GiB | now |

✅ **Checkpoint:** each worker shows about **7 GiB allocatable**; requests are well under half of it; `kubectl top` shows real use.

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 6 — Test the Safety Net  ·  *stretch*

Don't trust a guard you've never seen work. Point a **one-time** schedule at the nodes group three minutes from now, watch the
servers stop, then resume:

```bash
source ~/codekerdos/labs/k8s-env.sh
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
G=$(aws autoscaling describe-auto-scaling-groups --filters "Name=tag:KubernetesCluster,Values=$KOPS_CLUSTER_NAME" \
  --query 'AutoScalingGroups[?starts_with(AutoScalingGroupName,`nodes`)].AutoScalingGroupName' --output text)
AT=$(TZ=Asia/Kolkata date -d '+3 minutes' '+%Y-%m-%dT%H:%M:00')
TARGET=$(python3 -c 'import json,sys; print(json.dumps({"Arn": "arn:aws:scheduler:::aws-sdk:autoscaling:updateAutoScalingGroup", "RoleArn": sys.argv[1], "Input": json.dumps({"AutoScalingGroupName": sys.argv[2], "MinSize": 0, "MaxSize": 0, "DesiredCapacity": 0})}))' "arn:aws:iam::$ACCOUNT:role/ob-k8s-autopause" "$G")
aws scheduler create-schedule --name ob-k8s-pause-test --schedule-expression "at($AT)" --schedule-expression-timezone Asia/Kolkata \
  --flexible-time-window Mode=OFF --action-after-completion DELETE --target "$TARGET"
echo "fires at $AT IST"; sleep 240
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names "$G" --query 'AutoScalingGroups[0].[MinSize,MaxSize,DesiredCapacity]' --output text
kubectl get nodes
~/codekerdos/labs/k8s-resume.sh
```

✅ **Checkpoint:** after four minutes the group shows `0 0 0` and the two worker nodes go `NotReady` (the control plane stays);
`k8s-resume.sh` brings them back, and `kubectl get pods -n shop` is all `Running` again a few minutes later.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The Log Archiver Has Been Pending for an Hour"  ·  ~10 min

> 🎫 **Incident OB-8014 · from Ravi:** "I deployed the log archiver for next week's logging work. It's been `Pending` for an hour.
> The nodes have 8 GiB each and the cluster is nearly empty. Is Kubernetes broken?"

Create the problem (Ravi's Deployment):

```bash
kubectl create namespace ob-0801 --dry-run=client -o yaml | kubectl apply -f -
cat > /tmp/log-archiver.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: log-archiver
  namespace: ob-0801
spec:
  replicas: 1
  selector:
    matchLabels:
      app: log-archiver
  template:
    metadata:
      labels:
        app: log-archiver
    spec:
      containers:
        - name: archiver
          image: busybox:1.37
          command: ["sh", "-c", "while true; do date; sleep 30; done"]
          resources:
            requests:
              cpu: 50m
              memory: 9Gi        # "the nodes have 8 GiB, so 9 is plenty with the extra" — Ravi
            limits:
              memory: 9Gi
EOF
kubectl apply -f /tmp/log-archiver.yaml
sleep 20; kubectl get pods -n ob-0801
```

Investigate, then answer:

1. What does `kubectl describe pod` say under **Events**, word for word?
2. Why can this pod **never** be scheduled, even on an empty cluster?
3. Fix it properly and prove the pod runs. What does it really use?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `kubectl describe pod -n ob-0801 -l app=log-archiver` shows `FailedScheduling … 0/3 nodes are available: 1 node(s) had
   untolerated taint {node-role.kubernetes.io/control-plane: }, 2 Insufficient memory. preemption: 0/3 nodes are available: …`.
2. The scheduler compares **requests** with each node's **allocatable** memory (about 7 GiB on an `m7i-flex.large`), not with what's
   free right now. 9 GiB doesn't fit on any node, ever: adding pods or waiting changes nothing. Only a bigger node, or an honest
   request, would.
3. Requests should be what the container **needs** (measured), limits a little above. Set them, apply, and measure:

```bash
sed -i -e 's/memory: 9Gi        # .*/memory: 32Mi/' -e 's/memory: 9Gi$/memory: 64Mi/' /tmp/log-archiver.yaml
grep -n 'memory' /tmp/log-archiver.yaml
kubectl apply -f /tmp/log-archiver.yaml
kubectl rollout status deployment/log-archiver -n ob-0801 --timeout=90s
sleep 60; kubectl top pod -n ob-0801
```

   The pod is `Running`; `kubectl top` shows it using about **1 MiB**. Reserving 9 GiB for it would have wasted more than a whole node.
   In production, set requests from **measured** use (this lab's `kubectl top`, or Prometheus from lab 0802), and let a
   `LimitRange` give sane defaults so nobody can ask for more than a node holds.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0801/incident.md <<'EOF'
Symptom: <what the pod and its events showed>
Cause:   <why the scheduler can never place it>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0801/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0801/incident.md <<'EOF'
Symptom: log-archiver stayed Pending; events: FailedScheduling, 0/3 nodes are available: 1 untolerated control-plane taint, 2 Insufficient memory
Cause:   the pod requested 9Gi of memory but each worker has only about 7Gi allocatable; the scheduler places pods by requests vs allocatable, so it could never fit
Fix:     set requests to 32Mi and the limit to 64Mi (measured need), kubectl apply; the pod is Running and kubectl top shows about 1Mi in use
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0801/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- **Observability gets its own capacity.** Many teams run monitoring and logging on dedicated nodes (a node group with a taint, and
  tolerations on the observability pods) or a separate cluster, so a noisy app can never starve the tools you need to debug it.
- **FinOps is a daily habit:** cost-allocation tags (`phase=8` here), budgets with alerts per team, AWS Cost Anomaly Detection,
  and scheduled scale-down of non-production environments outside working hours, exactly like this lab's nightly pause.
- **Guards that act, not just warn:** AWS Budgets **actions** can apply a deny policy or stop instances automatically when a budget
  is exceeded; organisations use Service Control Policies to forbid expensive instance types in sandbox accounts.
- **Capacity planning** uses requests (what's promised) and real use (what's consumed). Tools like the Vertical Pod Autoscaler in
  recommend-only mode suggest right-sized requests.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0801
cat > ~/codekerdos/labs/0801/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0801 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0801/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0801; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
B=${KOPS_STATE_STORE#s3://}; ACCOUNT=$(a sts get-caller-identity --query Account --output text)
SPEC() { aws s3 cp "$KOPS_STATE_STORE/$KOPS_CLUSTER_NAME/config" - 2>/dev/null; }
IG()   { aws s3 cp "$KOPS_STATE_STORE/$KOPS_CLUSTER_NAME/instancegroup/$1" - 2>/dev/null; }
MYIP=$(curl -fsS --max-time 8 https://checkip.amazonaws.com | tr -d '[:space:]')
c_credits() { [ -s "$DIR/credits.txt" ] && grep -qE 'credits=([0-9]|checked)' "$DIR/credits.txt"; }
c_tools()   { kubectl version --client 2>/dev/null | grep -q 'v1\.37\.' && kops version 2>/dev/null | grep -q '1\.37\.' && helm version --short 2>/dev/null | grep -q '^v4\.'; }
c_bucket()  { [ "$(a s3api get-bucket-versioning --bucket "$B" --query Status --output text)" = Enabled ] \
              && [ "$(a s3api get-public-access-block --bucket "$B" --query 'PublicAccessBlockConfiguration.[BlockPublicAcls,IgnorePublicAcls,BlockPublicPolicy,RestrictPublicBuckets]' --output text | tr -s '\t ' ' ')" = "True True True True" ]; }
c_spec()    { S=$(SPEC); printf '%s' "$S" | grep -q 'kubernetesVersion: 1.37.4' && printf '%s' "$S" | grep -q cilium \
              && ! printf '%s' "$S" | grep -A3 'kubernetesApiAccess:' | grep -q '0\.0\.0\.0/0'; }
c_ig()      { IG nodes-ap-south-1a | grep -q 'machineType: m7i-flex.large' && IG nodes-ap-south-1a | grep -qE 'rootVolumeSize: 30|^ *size: 30' \
              && IG control-plane-ap-south-1a | grep -q 'c7i-flex.large'; }
c_nodes()   { [ "$(k get nodes --no-headers | grep -c ' Ready ')" -eq 3 ]; }
c_budget()  { [ "$(a budgets describe-budget --account-id "$ACCOUNT" --budget-name ob-phase8 --query 'Budget.[BudgetLimit.Amount,CostTypes.IncludeCredit]' --output text | tr -s '\t ' ' ')" = "35.0 False" ] \
              && [ "$(a budgets describe-notifications-for-budget --account-id "$ACCOUNT" --budget-name ob-phase8 --query 'length(Notifications)' --output text)" -ge 3 ]; }
c_pause()   { [ "$(a scheduler list-schedules --region ap-south-1 --name-prefix ob-k8s-nightly-pause --query 'length(Schedules[?State==`ENABLED`])' --output text)" -eq 2 ] \
              && a scheduler get-schedule --region ap-south-1 --name ob-k8s-nightly-pause-1 --query 'ScheduleExpressionTimezone' --output text | grep -q Asia/Kolkata \
              && [ "$(a iam list-role-policies --role-name ob-k8s-autopause --query 'length(PolicyNames)' --output text)" = 1 ]; }
c_traefik() { [ "$(k get svc traefik -n traefik -o jsonpath='{.spec.loadBalancerSourceRanges[*]}')" = "$MYIP/32" ] \
              && [ "$(k get deploy traefik -n traefik -o jsonpath='{.status.readyReplicas}')" -ge 1 ]; }
c_shop()    { [ "$(k get pods -n shop --no-headers | grep -c ' 1/1 *Running ')" -ge 5 ] \
              && curl -s --max-time 8 "http://$(k get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')/api/info" | grep -q '"mode": "postgres"'; }
c_psa()     { [ "$(k get ns shop -o jsonpath='{.metadata.labels.pod-security\.kubernetes\.io/enforce}')" = restricted ]; }
c_fixed()   { [ "$(k get pods -n ob-0801 -l app=log-archiver --no-headers | grep -c ' Running ')" -ge 1 ] \
              && [ "$(k get deploy log-archiver -n ob-0801 -o jsonpath='{.spec.template.spec.containers[0].resources.requests.memory}')" != 9Gi ]; }
c_incident(){ incident "$DIR/incident.md"; }
c_cost()    { [ -x "$LABS/k8s-cost.sh" ] && [ -x "$LABS/k8s-pause.sh" ] && [ -x "$LABS/k8s-resume.sh" ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "Credits checked before the build"                  "Step 0: start-lab.sh" c_credits
check 5  core    "kubectl 1.37, kops 1.37, Helm 4"                   "Step 1" c_tools
check 5  core    "State store: versioned, public access blocked"     "Step 2" c_bucket
check 10 core    "Spec: 1.37.4, cilium, API not open to the world"   "Step 2" c_spec
check 10 core    "Workers m7i-flex.large 30 GiB, CP c7i-flex.large"  "Step 2: kops create cluster flags" c_ig
check 10 core    "3 nodes Ready"                                     "Step 2: kops validate cluster --wait 20m" c_nodes
check 10 core    "Budget ob-phase8: US\$35, no credits, 3 alerts"    "Step 3.1" c_budget
check 10 core    "Nightly auto-pause: 2 schedules, Asia/Kolkata"     "Step 3.2: k8s-autopause.sh on" c_pause
check 5  core    "Traefik running, open to your IP only"             "Step 4 (or k8s-myip.sh)" c_traefik
check 10 core    "Shop running from PostgreSQL"                      "Step 4" c_shop
check 5  core    "Namespace shop enforces Pod Security restricted"   "Step 4" c_psa
check 5  core    "log-archiver right-sized and Running"              "Fix-it, question 3" c_fixed
check 10 core    "incident.md has Symptom, Cause and Fix"            "Fix-it: fill in all three lines" c_incident
check 5  stretch "Pause, resume and cost scripts in place"           "Step 0" c_cost
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0801/verify.sh.tmp ~/codekerdos/labs/0801/verify.sh && chmod +x ~/codekerdos/labs/0801/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0801/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0801/verify.sh
```

| Check | Points |
|---|---|
| Credits, tools, state store, cluster spec | 30 |
| A healthy cluster with the right nodes | 10 |
| The cost guard: budget and auto-pause | 20 |
| Platform and shop back | 20 |
| Fix-it and `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0801/verify-result.txt`
2. `incident.md` and `credits.txt` from `~/codekerdos/labs/0801`
3. A screenshot of `k8s-cost.sh` output (no account ID or email in the picture)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Start block: `Only US$… of credits left` | Not enough credits for the phase | Talk to the trainer **before** building anything |
| `get-account-plan-state`: `AccessDeniedException` | Your SSO role can't read the Free Tier API | Check **Billing → Credits** in the console, then `OB_CREDITS_OK=1 …/start-lab.sh` |
| `kops create cluster`: `cluster "ob-k8s.k8s.local" already exists` | A definition is left over from Phase 6 | `kops get cluster`; if nothing is built: `kops delete cluster --yes`, then Step 2 again |
| `InsufficientInstanceCapacity` for `m7i-flex.large` | The zone is short of that type right now | Wait 10 minutes and `kops update cluster --yes` again; or ask the trainer about `c7i-flex.large` ×3 |
| `create-budget`: `DuplicateRecordException` | The budget exists already | Fine: `describe-budget` shows it |
| `create-schedule`: `ValidationException … role` | IAM hasn't reached the Scheduler yet | Run `k8s-autopause.sh on` again after a minute |
| `helm upgrade traefik`: `no matches for kind "Gateway"` | CRDs not installed yet | Run the `kubectl apply --server-side …standard-install.yaml` line, then the Traefik line again |
| `shop /api/info` prints nothing | The NLB isn't ready, or your IP changed | Wait two minutes; `~/codekerdos/labs/k8s-myip.sh` |
| Nodes `NotReady` the next morning | The nightly auto-pause did its job | `~/codekerdos/labs/k8s-resume.sh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep the cluster, the budget and the auto-pause: Phase 8 uses them until Mini Project 7 (lab 0816), which deletes the cluster.

```bash
kubectl delete namespace ob-0801
rm -f ~/codekerdos/labs/0801/start-lab.sh /tmp/log-archiver.yaml
~/codekerdos/labs/k8s-pause.sh
```

> 💸 **Every session ends with `k8s-pause.sh`** and starts with `k8s-resume.sh` and `k8s-login.sh`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Observability tools are workloads with real memory needs: size the cluster for them **before** installing them.
- Credits hide costs: budget on **gross** usage (`IncludeCredit=false`) to see what's draining them.
- A guard you never tested isn't a guard: a scheduled, least-privilege pause stops forgotten clusters.
- The scheduler places pods by **requests vs allocatable**; a request no node can hold leaves a pod `Pending` forever.
- Everything the cluster runs comes back from Git: Gateway API, Traefik values, the chart and its values.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Dedicated, tainted node groups for observability (Production)
- AWS Budgets actions and Cost Anomaly Detection
- Spot instances for workers (cheaper, can be taken back with two minutes' notice)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Free Tier API: GetAccountPlanState](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_freetier_GetAccountPlanState.html) · [AWS Budgets: cost types](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html)
- [EventBridge Scheduler: universal targets](https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-targets-universal.html) · [Schedule types (cron, at)](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html)
- [Resource management for pods](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) · [Reserve compute resources](https://kubernetes.io/docs/tasks/administer-cluster/reserve-compute-resources/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0802 — Prometheus, Grafana and Alertmanager with kube-prometheus-stack](0802-prometheus-stack.md)
