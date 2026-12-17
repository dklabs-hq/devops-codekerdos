# 0314 — Cost Optimization: Find the Waste, Then Clean the Account

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 16 · Cost Optimization | ⭐ Core 60 min · 🚀 Stretch 10 min | 🟡 Credits: the planted waste runs for about an hour (≈ US$0.02); each Cost Explorer API call costs US$0.01 (you make three) | AWS Billing and Cost Management, Cost Explorer, Free Tier API, AWS Budgets, EC2/EBS, CloudWatch Logs, VPC, Bash |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

The cloud's superpower (rent anything in seconds) is also its trap: anything you forget keeps costing. Most cloud bills
are not one big mistake but many small ones: a disk nobody attached, an IP address nobody uses, logs kept forever, a
server stopped "for now" six months ago. Today you find out where your credits went, hunt down planted waste with a
script you'll keep, learn the levers companies use to cut bills by 30–70 %, and tear down everything Phase 3 left running.

| Lever | Typical saving | Orbit Bazaar example |
|---|---|---|
| **Delete idle resources** | 100 % of what they cost | Unattached EBS volumes, unused Elastic IPs, old snapshots |
| **Right-size** | 20–50 % | A `t3.large` running at 5 % CPU → `t3.small` |
| **Turn it off** | ~65 % for office-hours-only systems | Test servers stopped at night and weekends |
| **Pricing model** | Savings Plans / Reserved up to ~72 %, Spot up to ~90 % | Steady web tier on a Savings Plan; batch jobs on Spot |
| **Storage class & type** | 20–80 % | S3 lifecycle (0305), gp2 → gp3 disks, log retention |
| **Architecture** | Varies | No NAT gateway when an S3 gateway endpoint will do (0307); serverless for spiky traffic (0315) |

> 💡 **Analogy:** a cloud bill is an **electricity bill** in a big house. You save by switching off lights in empty rooms
> (idle resources), using the right bulb (right-sizing), a cheaper tariff for what's always on (Savings Plans), and
> finding the heater someone left on in the basement (waste you can't see from the living room).

![Cost optimization: see where the money goes (Cost Explorer, Free Tier credits, budgets, tags), find waste (waste-finder.sh: unattached volumes, unused Elastic IPs, stopped instances, snapshots, orphan network interfaces, NAT gateways, databases, logs without retention), act (delete, right-size, schedule, Savings Plans or Spot, lifecycle), then prevent (budgets, tags, cleanup, reviews)](images/0314-cost-levers.svg)

### Your scenario

> 🎫 **Ticket OB-3141 · from finance:** "Our AWS credits are going down faster than the team's work explains. Find what's
> costing, remove the waste, give us a script we can run every week, and tell us how we'd save money in production."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Read your Free plan credits and month-to-date usage by service, from the CLI
- Name the main cost levers and match each to a real situation
- Write a read-only script that finds idle and forgotten resources
- Remove waste safely, and tear down a VPC in the right order
- Diagnose `DependencyViolation` errors when deleting network resources

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Labs 0301–0313 | Your account has `ob-vpc` (0307) and the trail `ob-trail` (0312); Step 0 copes if some are gone |
| Budgets from [0301](../session-09-cloud-iam/0301-secure-aws-account.md) | `aws budgets describe-budgets --account-id <id>` lists two budgets |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here (It Plants the Waste)

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0314
cat > ~/codekerdos/labs/0314/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0314 — Start here. Writes env.sh with every Phase 3 resource still around, and plants the kind of waste real
# accounts collect: an unattached volume, its snapshot, an unused Elastic IP, a stopped server, a log group with no
# retention, and an orphan network interface. Safe to run again (it doesn't plant twice).
set -euo pipefail
W="$HOME/codekerdos/labs/0314"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "signed in: account …${ACCOUNT: -4} as $(aws sts get-caller-identity --query Arn --output text | sed 's#.*:##'), region $AWS_REGION"
f() { aws ec2 "describe-$1" --filters "Name=tag:Name,Values=$2" --query "$3" --output text; }
T='{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0314}'
VPC=$(f vpcs ob-vpc 'Vpcs[0].VpcId')
sg() { aws ec2 describe-security-groups --filters Name=vpc-id,Values="$VPC" Name=group-name,Values="$1" --query 'SecurityGroups[0].GroupId' --output text; }
if [ "$VPC" = None ]; then echo "  ✖ ob-vpc not found → run lab 0307's build-vpc.sh first (this lab tears it down at the end)"; exit 1; fi
PUBA=$(f subnets ob-public-a 'Subnets[0].SubnetId'); PRIVB=$(f subnets ob-private-b 'Subnets[0].SubnetId')
DBSG=$(sg ob-db-sg); [ "$DBSG" != None ] || DBSG=$(sg default)

if [ "$(f volumes ob-old-data 'length(Volumes)')" = 0 ]; then
  VOL=$(aws ec2 create-volume --availability-zone "${AWS_REGION}a" --size 1 --volume-type gp3 \
    --tag-specifications "ResourceType=volume,Tags=[{Key=Name,Value=ob-old-data},$T]" --query VolumeId --output text)
  aws ec2 wait volume-available --volume-ids "$VOL"
  aws ec2 create-snapshot --volume-id "$VOL" --description "old data, 2025" \
    --tag-specifications "ResourceType=snapshot,Tags=[{Key=Name,Value=ob-old-snap},$T]" >/dev/null
fi
ok "unattached volume ob-old-data and snapshot ob-old-snap"
if [ "$(aws ec2 describe-addresses --filters Name=tag:Name,Values=ob-forgotten-eip --query 'length(Addresses)' --output text)" = 0 ]; then
  aws ec2 allocate-address --domain vpc --tag-specifications "ResourceType=elastic-ip,Tags=[{Key=Name,Value=ob-forgotten-eip},$T]" >/dev/null
fi
ok "Elastic IP ob-forgotten-eip (not attached to anything)"
aws logs create-log-group --log-group-name /ob/debug --tags Project=orbit-bazaar,Lab=0314 2>/dev/null || true
ok "log group /ob/debug (no retention: keeps logs forever)"
if [ "$(f network-interfaces ob-orphan-eni 'length(NetworkInterfaces)')" = 0 ]; then
  aws ec2 create-network-interface --subnet-id "$PRIVB" --groups "$DBSG" --description "left behind by a deleted service" \
    --tag-specifications "ResourceType=network-interface,Tags=[{Key=Name,Value=ob-orphan-eni},$T]" >/dev/null
fi
ok "network interface ob-orphan-eni"
if [ "$(aws ec2 describe-instances --filters Name=tag:Name,Values=ob-forgotten-server Name=instance-state-name,Values=pending,running,stopping,stopped --query 'length(Reservations)' --output text)" = 0 ]; then
  SID=$(aws ec2 run-instances --image-id resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id \
    --instance-type t3.micro --subnet-id "$PUBA" --metadata-options HttpTokens=required \
    --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=ob-forgotten-server},$T]" --query 'Instances[0].InstanceId' --output text)
  aws ec2 wait instance-running --instance-ids "$SID"
  aws ec2 stop-instances --instance-ids "$SID" >/dev/null && aws ec2 wait instance-stopped --instance-ids "$SID"
fi
ok "stopped instance ob-forgotten-server (stopped 'for now')"

S3EP=$(aws ec2 describe-vpc-endpoints --filters Name=vpc-id,Values="$VPC" --query 'VpcEndpoints[0].VpcEndpointId' --output text)
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export ACCOUNT=$ACCOUNT VPC=$VPC S3EP=$S3EP
export PUBA=$PUBA PUBB=$(f subnets ob-public-b 'Subnets[0].SubnetId') PRIVA=$(f subnets ob-private-a 'Subnets[0].SubnetId') PRIVB=$PRIVB
export PUBRT=$(f route-tables ob-public-rt 'RouteTables[0].RouteTableId') PRIVRT=$(f route-tables ob-private-rt 'RouteTables[0].RouteTableId')
export IGW=$(f internet-gateways ob-igw 'InternetGateways[0].InternetGatewayId')
export WEBSG=$(sg ob-web-sg) DBSG=$(sg ob-db-sg)
export PATH="$W:\$PATH"
EOF
cat > savings.md <<'EOF'
# Saving money on Orbit Bazaar in production

Delete idle:      <…>
Right-size:       <…>
Turn it off:      <…>
Pricing model:    <…>
Storage:          <…>
Network:          <…>
EOF
ok "env.sh and savings.md"
echo "READY — run: source ~/codekerdos/labs/0314/env.sh"
START_SH
mv ~/codekerdos/labs/0314/start-lab.sh.tmp ~/codekerdos/labs/0314/start-lab.sh && chmod +x ~/codekerdos/labs/0314/start-lab.sh && ~/codekerdos/labs/0314/start-lab.sh
```

</details>

✅ **Checkpoint:** six `✔` lines (volume and snapshot, Elastic IP, log group, network interface, stopped instance,
env.sh) and `READY`. Don't clean anything yet: first you'll **find** it, as you would in an account you don't know.

> 🔁 **New terminal?** `source ~/codekerdos/labs/0314/env.sh`.

---

### ⭐ Step 1 — Where Did the Credits Go?

```bash
source ~/codekerdos/labs/0314/env.sh && cd ~/codekerdos/labs/0314
aws freetier get-account-plan-state --region us-east-1 \
  --query '[accountPlanType,accountPlanStatus,accountPlanRemainingCredits.amount,accountPlanExpirationDate]' --output text | tee cost-by-service.txt
START=$(date -u +%Y-%m-01); END=$(date -u -d tomorrow +%Y-%m-%d 2>/dev/null || date -u -v+1d +%Y-%m-%d)
aws ce get-cost-and-usage --time-period Start="$START",End="$END" --granularity MONTHLY --metrics UnblendedCost \
  --filter '{"Not":{"Dimensions":{"Key":"RECORD_TYPE","Values":["Credit"]}}}' --group-by Type=DIMENSION,Key=SERVICE \
  --query 'ResultsByTime[0].Groups[].[Keys[0], Metrics.UnblendedCost.Amount]' --output text \
  | sort -t$'\t' -k2 -rn | head -10 | tee -a cost-by-service.txt
aws budgets describe-budgets --account-id "$ACCOUNT" \
  --query 'Budgets[].[BudgetName, BudgetLimit.Amount, CalculatedSpend.ActualSpend.Amount, CalculatedSpend.ForecastedSpend.Amount]' --output table
```

**🔍 What you see**

| Output | Meaning |
|---|---|
| `FREE ACTIVE <credits> <date>` | Your plan, the credits left, and when the Free plan ends |
| Services sorted by cost | This month's usage **before** credits (the `RECORD_TYPE` filter removes the credit lines). EC2, RDS, VPC (public IPv4 addresses) are usually on top |
| Budgets table | Your 0301 budgets with the actual and forecast spend they track |
| Cost Explorer API | **US$0.01 per request**: use the console for browsing, the API in scripts that run rarely |

> 👀 **Console:** **Billing and Cost Management** → **Cost Explorer** (group by *Service*, then by *Usage type*), and **Free
> Tier** (what you've used of each always-free offer).

✅ **Checkpoint:** `cost-by-service.txt` starts with `FREE ACTIVE …` followed by up to 10 `service amount` lines.

---

### ⭐ Step 2 — Tags: Who Spent It?

```bash
source ~/codekerdos/labs/0314/env.sh
aws resourcegroupstaggingapi get-resources --tag-filters Key=Project,Values=orbit-bazaar \
  --query 'ResourceTagMappingList[].ResourceARN' --output text | tr '\t' '\n' | awk -F: '{print $3}' | sort | uniq -c | sort -rn
aws ce update-cost-allocation-tags-status --cost-allocation-tags-status TagKey=Project,Status=Active 2>&1 | tail -1
```

**🔍 Why every lab tagged everything:** `Project=orbit-bazaar` and `Lab=03xx` let you list everything one project owns
(the first command counts it by service). Once **activated as a cost allocation tag**, Cost Explorer can split the bill by
`Project` too (it takes up to 24 hours to appear; if the tag isn't offered yet, the second command says so; try again
tomorrow). Companies make tags like `Project`, `Team`, `Environment` mandatory.

✅ **Checkpoint:** counts per service (`ec2`, `logs`, `sns`…), and an empty answer (activated) or a message that the tag
key isn't available yet.

---

### ⭐ Step 3 — `waste-finder.sh`: a Weekly Waste Report

> 🎫 **Ticket OB-3142 · from finance:** "A script we can run every Monday that lists everything idle. Read-only: it must
> never delete anything."

Type it in with `nano ~/codekerdos/labs/0314/waste-finder.sh` (or use the answer block below):

```bash
#!/usr/bin/env bash
# waste-finder.sh — lists resources in this Region that cost money while doing nothing. Read-only.
# Usage:  waste-finder.sh            Exit: 0 clean · 1 waste found
set -uo pipefail
export AWS_PAGER=""
REGION=${AWS_REGION:-$(aws configure get region)}
FOUND=0

section() {   # section <title> <aws command…>: runs the command, prints and counts what it finds
  local title=$1; shift
  local out; out=$("$@" --region "$REGION" --output text 2>/dev/null | grep -v '^None$' | sed '/^[[:space:]]*$/d')
  if [ -n "$out" ]; then
    printf '✖ %s\n' "$title"; printf '%s\n' "$out" | sed 's/^/    /'
    FOUND=$((FOUND + $(printf '%s\n' "$out" | wc -l)))
  else
    printf '✔ %s: none\n' "$title"
  fi
}

section "Unattached EBS volumes (billed per GB-month)" \
  aws ec2 describe-volumes --filters Name=status,Values=available --query 'Volumes[].[VolumeId,Size,Tags[?Key==`Name`]|[0].Value]'
section "Elastic IPs not attached (billed per hour)" \
  aws ec2 describe-addresses --query 'Addresses[?AssociationId==null].[PublicIp,AllocationId,Tags[?Key==`Name`]|[0].Value]'
section "Stopped instances (their disks are still billed)" \
  aws ec2 describe-instances --filters Name=instance-state-name,Values=stopped --query 'Reservations[].Instances[].[InstanceId,InstanceType,Tags[?Key==`Name`]|[0].Value]'
section "EBS snapshots you own (billed per GB-month)" \
  aws ec2 describe-snapshots --owner-ids self --query 'Snapshots[].[SnapshotId,VolumeSize,StartTime,Tags[?Key==`Name`]|[0].Value]'
section "Network interfaces attached to nothing" \
  aws ec2 describe-network-interfaces --filters Name=status,Values=available --query 'NetworkInterfaces[].[NetworkInterfaceId,VpcId,Description]'
section "NAT gateways (about US\$0.06 per hour each)" \
  aws ec2 describe-nat-gateways --filter Name=state,Values=available --query 'NatGateways[].[NatGatewayId,VpcId]'
section "RDS databases" \
  aws rds describe-db-instances --query 'DBInstances[].[DBInstanceIdentifier,DBInstanceClass,DBInstanceStatus]'
section "Log groups that keep logs forever" \
  aws logs describe-log-groups --query 'logGroups[?retentionInDays==null].[logGroupName,storedBytes]'

echo
if [ "$FOUND" -eq 0 ]; then echo "CLEAN: nothing idle found in $REGION"; exit 0; fi
echo "WASTE: $FOUND item(s) to review in $REGION"; exit 1
```

```bash
cd ~/codekerdos/labs/0314
chmod +x waste-finder.sh && bash -n waste-finder.sh
waste-finder.sh | tee waste-before.txt; echo "exit: ${PIPESTATUS[0]}"
```

<details>
<summary>✅ <b>Click to view</b> — answer: create <code>waste-finder.sh</code> for you (paste the whole block into your terminal, if your typed version won't work)</summary>

```bash
cat > ~/codekerdos/labs/0314/waste-finder.sh.tmp <<'WASTE_SH'
#!/usr/bin/env bash
# waste-finder.sh — lists resources in this Region that cost money while doing nothing. Read-only.
# Usage:  waste-finder.sh            Exit: 0 clean · 1 waste found
set -uo pipefail
export AWS_PAGER=""
REGION=${AWS_REGION:-$(aws configure get region)}
FOUND=0

section() {   # section <title> <aws command…>: runs the command, prints and counts what it finds
  local title=$1; shift
  local out; out=$("$@" --region "$REGION" --output text 2>/dev/null | grep -v '^None$' | sed '/^[[:space:]]*$/d')
  if [ -n "$out" ]; then
    printf '✖ %s\n' "$title"; printf '%s\n' "$out" | sed 's/^/    /'
    FOUND=$((FOUND + $(printf '%s\n' "$out" | wc -l)))
  else
    printf '✔ %s: none\n' "$title"
  fi
}

section "Unattached EBS volumes (billed per GB-month)" \
  aws ec2 describe-volumes --filters Name=status,Values=available --query 'Volumes[].[VolumeId,Size,Tags[?Key==`Name`]|[0].Value]'
section "Elastic IPs not attached (billed per hour)" \
  aws ec2 describe-addresses --query 'Addresses[?AssociationId==null].[PublicIp,AllocationId,Tags[?Key==`Name`]|[0].Value]'
section "Stopped instances (their disks are still billed)" \
  aws ec2 describe-instances --filters Name=instance-state-name,Values=stopped --query 'Reservations[].Instances[].[InstanceId,InstanceType,Tags[?Key==`Name`]|[0].Value]'
section "EBS snapshots you own (billed per GB-month)" \
  aws ec2 describe-snapshots --owner-ids self --query 'Snapshots[].[SnapshotId,VolumeSize,StartTime,Tags[?Key==`Name`]|[0].Value]'
section "Network interfaces attached to nothing" \
  aws ec2 describe-network-interfaces --filters Name=status,Values=available --query 'NetworkInterfaces[].[NetworkInterfaceId,VpcId,Description]'
section "NAT gateways (about US\$0.06 per hour each)" \
  aws ec2 describe-nat-gateways --filter Name=state,Values=available --query 'NatGateways[].[NatGatewayId,VpcId]'
section "RDS databases" \
  aws rds describe-db-instances --query 'DBInstances[].[DBInstanceIdentifier,DBInstanceClass,DBInstanceStatus]'
section "Log groups that keep logs forever" \
  aws logs describe-log-groups --query 'logGroups[?retentionInDays==null].[logGroupName,storedBytes]'

echo
if [ "$FOUND" -eq 0 ]; then echo "CLEAN: nothing idle found in $REGION"; exit 0; fi
echo "WASTE: $FOUND item(s) to review in $REGION"; exit 1
WASTE_SH
mv ~/codekerdos/labs/0314/waste-finder.sh.tmp ~/codekerdos/labs/0314/waste-finder.sh && chmod +x ~/codekerdos/labs/0314/waste-finder.sh
echo "✔ waste-finder.sh created"
```

</details>

**🔍 How it works**

| Part | Meaning |
|---|---|
| `section "<title>" aws …` | One function, eight checks: each check is just an AWS CLI query |
| `Addresses[?AssociationId==null]` | Elastic IPs not attached to anything (charged by the hour either way) |
| `Name=status,Values=available` | For volumes and network interfaces, `available` means **attached to nothing** |
| `grep -v '^None$'` | Text output prints `None` for empty answers; drop it |
| Exit `1` when something's found | So a scheduled job or a pipeline can alert on it (Phase 2's lesson) |

✅ **Checkpoint:** `✖` sections listing `ob-old-data`, `ob-forgotten-eip`, `ob-forgotten-server`, `ob-old-snap`,
`ob-orphan-eni` and `/ob/debug` (plus anything you forgot in earlier labs), then `WASTE: 6 item(s)` or more and `exit: 1`.

---

### ⭐ Step 4 — Remove the Waste (Carefully)

Each line removes one finding. Read before you run: deleting is permanent.

```bash
source ~/codekerdos/labs/0314/env.sh && cd ~/codekerdos/labs/0314
VOL=$(aws ec2 describe-volumes --filters Name=tag:Name,Values=ob-old-data --query 'Volumes[0].VolumeId' --output text)
SNAP=$(aws ec2 describe-snapshots --owner-ids self --filters Name=tag:Name,Values=ob-old-snap --query 'Snapshots[0].SnapshotId' --output text)
EIP=$(aws ec2 describe-addresses --filters Name=tag:Name,Values=ob-forgotten-eip --query 'Addresses[0].AllocationId' --output text)
SID=$(aws ec2 describe-instances --filters Name=tag:Name,Values=ob-forgotten-server Name=instance-state-name,Values=stopped --query 'Reservations[0].Instances[0].InstanceId' --output text)
echo "volume $VOL · snapshot $SNAP · elastic IP $EIP · instance $SID"
aws ec2 delete-volume --volume-id "$VOL"
aws ec2 delete-snapshot --snapshot-id "$SNAP"
aws ec2 release-address --allocation-id "$EIP"
aws ec2 terminate-instances --instance-ids "$SID" --query 'TerminatingInstances[0].CurrentState.Name' --output text
aws logs put-retention-policy --log-group-name /ob/debug --retention-in-days 7
aws ec2 wait instance-terminated --instance-ids "$SID"
waste-finder.sh; echo "exit: $?"
```

**🔍 Why each was waste**

| Finding | Why it costs | Prevention |
|---|---|---|
| Unattached volume | EBS bills per GB-month, attached or not | `DeleteOnTermination=true` (0303); weekly waste report |
| Old snapshot | Same: per GB-month, forever | Lifecycle policies (AWS Backup, Data Lifecycle Manager) |
| Unattached Elastic IP | Every public IPv4 address is billed by the hour | Release with the server; use DNS names |
| Stopped instance | No compute charge, but its disks and any Elastic IP still bill | Terminate what you don't need; tag with an owner and an expiry |
| Log group without retention | Logs are stored, and billed, forever | Always set retention (0311) |

✅ **Checkpoint:** no errors; the report now shows only `ob-orphan-eni` in *Network interfaces attached to nothing*
(you'll meet it again in the teardown), `WASTE: 1 item(s)`, `exit: 1`.

---

### ⭐ Step 5 — Tear Down Phase 3's Network and Trail

`ob-vpc` and `ob-trail` served labs 0307–0313. Remove them in dependency order: things **inside** the VPC first, the VPC
last.

```bash
source ~/codekerdos/labs/0314/env.sh && cd ~/codekerdos/labs/0314
aws ec2 describe-instances --filters Name=vpc-id,Values="$VPC" Name=instance-state-name,Values=pending,running,stopping,stopped --query 'length(Reservations)'
[ "$S3EP" != None ] && aws ec2 delete-vpc-endpoints --vpc-endpoint-ids "$S3EP" --query 'Unsuccessful' --output text
aws ec2 delete-security-group --group-id "$DBSG"
aws ec2 delete-security-group --group-id "$WEBSG"
aws ec2 delete-subnet --subnet-id "$PUBA"
aws ec2 delete-subnet --subnet-id "$PUBB"
aws ec2 delete-subnet --subnet-id "$PRIVA"
aws ec2 delete-subnet --subnet-id "$PRIVB"
aws ec2 delete-route-table --route-table-id "$PUBRT"
aws ec2 delete-route-table --route-table-id "$PRIVRT"
aws ec2 detach-internet-gateway --internet-gateway-id "$IGW" --vpc-id "$VPC"
aws ec2 delete-internet-gateway --internet-gateway-id "$IGW"
aws ec2 delete-vpc --vpc-id "$VPC"
```

**🔍 The order, and why**

| Order | Delete | Because |
|---|---|---|
| 1 | Instances, endpoints, network interfaces | They live **in** subnets and wear security groups |
| 2 | `ob-db-sg`, then `ob-web-sg` | `ob-db-sg`'s rule references `ob-web-sg` |
| 3 | Subnets | Must be empty |
| 4 | Route tables | Their associations go with the subnets |
| 5 | Detach and delete the internet gateway | Attached gateways block VPC deletion |
| 6 | The VPC | Last; its main route table, default SG and default ACL go with it |

✅ **Checkpoint:** the first line prints `0` (no servers left)… and then some commands fail with **`DependencyViolation`**.
That's the Fix-it. Come back to the trail below once the VPC is gone.

Then the trail and its bucket (on a learner account, Phase 8 covers long-term logging; companies keep organization trails
forever):

```bash
source ~/codekerdos/labs/0314/env.sh
aws cloudtrail delete-trail --name ob-trail 2>/dev/null && echo "trail deleted"
aws s3 rb "s3://ob-trail-$ACCOUNT" --force 2>/dev/null | tail -1
aws cloudtrail describe-trails --query 'length(trailList)'
```

✅ **Checkpoint:** `trail deleted`, `remove_bucket: ob-trail-…`, `0` (event history's 90 days stay available, free).

---

### 🚀 Step 6 — Let AWS Watch for Surprises  ·  *stretch*

```bash
source ~/codekerdos/labs/0314/env.sh
EMAIL="you@example.com"        # ← your real email address
MON=$(aws ce create-anomaly-monitor --anomaly-monitor '{"MonitorName":"ob-services","MonitorType":"DIMENSIONAL","MonitorDimension":"SERVICE"}' --query MonitorArn --output text)
aws ce create-anomaly-subscription --anomaly-subscription "{\"SubscriptionName\":\"ob-daily-anomalies\",\"MonitorArnList\":[\"$MON\"],\"Subscribers\":[{\"Type\":\"EMAIL\",\"Address\":\"$EMAIL\"}],\"Frequency\":\"DAILY\",\"ThresholdExpression\":{\"Dimensions\":{\"Key\":\"ANOMALY_TOTAL_IMPACT_ABSOLUTE\",\"Values\":[\"1\"],\"MatchOptions\":[\"GREATER_THAN_OR_EQUAL\"]}}}" --query SubscriptionArn --output text
aws ce get-anomaly-monitors --query 'AnomalyMonitors[].[MonitorName,MonitorType,MonitorDimension]' --output text
```

**🔍 What it does:** **Cost Anomaly Detection** (free) learns each service's normal daily spend and emails you when one
jumps by more than US$1: a budget catches **how much**, anomaly detection catches **unusual**.

✅ **Checkpoint:** a subscription ARN and `ob-services DIMENSIONAL SERVICE`.

---

## 🧪 Fix-it: "The VPC Won't Delete"  ·  ~10 min

> 🎫 **Incident OB-3143:** "The teardown script stops with `DependencyViolation` on a security group, a subnet and the VPC.
> No servers are left in the VPC, so what is still using it?"

1. Which three commands failed, and which object is the **first** cause? (The other failures follow from it.)
2. Find what's still inside the VPC:
   `aws ec2 describe-network-interfaces --filters Name=vpc-id,Values=$VPC --query 'NetworkInterfaces[].[NetworkInterfaceId,Status,Description,Groups[0].GroupName]' --output text`.
   What is it, and which earlier step should have reported it?
3. Remove it, finish the teardown, and prove `ob-vpc` is gone and `waste-finder.sh` says `CLEAN`.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. `delete-security-group` for `ob-db-sg` (still in use), then `ob-web-sg` (still referenced by `ob-db-sg`'s rule), then
   `delete-subnet` for `ob-private-b` (not empty), and `delete-vpc` (still has those). First cause: something wears
   `ob-db-sg` and sits in `ob-private-b`.
2. `ob-orphan-eni`: a network interface, `available` (attached to nothing), description *left behind by a deleted service*,
   group `ob-db-sg`. Lambda functions in VPCs, load balancers, RDS and endpoints all create network interfaces, and one left
   behind blocks every delete above it. `waste-finder.sh` listed it in Step 4 (*Network interfaces attached to nothing*).
3. ```bash
   source ~/codekerdos/labs/0314/env.sh && cd ~/codekerdos/labs/0314
   ENI=$(aws ec2 describe-network-interfaces --filters Name=vpc-id,Values="$VPC" Name=status,Values=available --query 'NetworkInterfaces[0].NetworkInterfaceId' --output text)
   aws ec2 delete-network-interface --network-interface-id "$ENI"
   aws ec2 delete-security-group --group-id "$DBSG"
   aws ec2 delete-security-group --group-id "$WEBSG"
   aws ec2 delete-subnet --subnet-id "$PRIVB"
   aws ec2 delete-route-table --route-table-id "$PRIVRT" 2>/dev/null
   aws ec2 detach-internet-gateway --internet-gateway-id "$IGW" --vpc-id "$VPC" 2>/dev/null
   aws ec2 delete-internet-gateway --internet-gateway-id "$IGW" 2>/dev/null
   aws ec2 delete-vpc --vpc-id "$VPC"
   aws ec2 describe-vpcs --filters Name=tag:Name,Values=ob-vpc --query 'length(Vpcs)'
   waste-finder.sh | tee waste-after.txt; echo "exit: ${PIPESTATUS[0]}"
   ```
   No errors (the `2>/dev/null` lines may already be done), `0` VPCs named `ob-vpc`, then every section `none`,
   `CLEAN: nothing idle found in ap-south-1` and `exit: 0`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0314/incident.md <<'EOF'
Symptom: <which deletes failed, with which error>
Cause:   <what was still in the VPC, and why it blocked the rest>
Fix:     <what you deleted, in which order, and the proof>
EOF
nano ~/codekerdos/labs/0314/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0314/incident.md <<'EOF'
Symptom: the teardown failed with DependencyViolation on delete-security-group ob-db-sg (and ob-web-sg), delete-subnet ob-private-b and delete-vpc, although no instances were left
Cause:   an orphan network interface (ob-orphan-eni, status available, left behind by a deleted service) sat in ob-private-b wearing ob-db-sg; ob-db-sg's rule referenced ob-web-sg, so each blocked the next
Fix:     deleted the network interface, then ob-db-sg, ob-web-sg, the subnet, the route table, the internet gateway and the VPC; describe-vpcs finds no ob-vpc and waste-finder.sh prints CLEAN (exit 0)
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0314/incident.md
```

The last command must print `3`.

</details>

### ⭐ Step 7 — Advise Finance: Production Savings

Write `savings.md`: one concrete action per lever for Orbit Bazaar once it runs for real (two web servers, one database,
S3, logs). Use the Overview table and what you built in Phase 3.

<details>
<summary>✅ <b>Click to view</b> — answer: a completed <code>savings.md</code></summary>

```bash
cat > ~/codekerdos/labs/0314/savings.md <<'EOF'
# Saving money on Orbit Bazaar in production

Delete idle:      run waste-finder.sh every Monday; delete unattached volumes, old snapshots, unused Elastic IPs and orphan network interfaces; DeleteOnTermination on every disk
Right-size:       watch CPU and memory in CloudWatch for two weeks; move web servers from t3.medium to t3.small if they stay under 20% CPU; Compute Optimizer recommendations
Turn it off:      stop dev and test servers at 20:00 and weekends (about 65% less); delete lab resources the same day
Pricing model:    a 1-year Compute Savings Plan for the two always-on web servers and a Reserved Instance for the database; Spot for batch jobs and CI runners
Storage:          S3 lifecycle to Standard-IA and Glacier Instant Retrieval for logs and old images; gp3 instead of gp2 disks; 7-30 day log retention
Network:          S3 gateway endpoint instead of NAT for S3 traffic; one NAT gateway only where truly needed; CloudFront to cut data transfer out
EOF
cat ~/codekerdos/labs/0314/savings.md
```

</details>

✅ **Checkpoint:** six filled lines, each an action, not a slogan.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Companies practise **FinOps**: engineers see the cost of what they build (dashboards per team via tags), finance sees
  forecasts, and a weekly review acts on waste and right-sizing.
- Tags are enforced (tag policies, or Terraform modules that add them) and resources without an owner are flagged, then
  stopped, then deleted.
- Savings Plans cover the steady baseline; Spot covers anything that can be interrupted; Auto Scaling follows real traffic.
- Every new architecture comes with a cost estimate (the **AWS Pricing Calculator**: your Phase 3 assignment uses it).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0314
cat > ~/codekerdos/labs/0314/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0314 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0314/verify-result.txt for submission.
# Read-only: it only describes your AWS resources and never changes them. Run it BEFORE Cleanup.
# Works on Ubuntu (WSL2 or EC2), macOS and AWS CloudShell.
set -u
LAB=0314; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
command -v aws >/dev/null 2>&1 || { echo "❌ AWS CLI not found: lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null) || ACCOUNT=""
[ -n "$ACCOUNT" ] || { echo "❌ The AWS CLI isn't signed in: run  aws login --remote  and then run verify.sh again"; exit 1; }
a()  { aws --region "$AWS_REGION" --output text "$@" 2>/dev/null; }     # a <service> <command> …  → text
aj() { aws --region "$AWS_REGION" --output json "$@" 2>/dev/null; }     # the same, as JSON
c_cost()     { grep -qE '^(FREE|PAID)[[:space:]]' "$DIR/cost-by-service.txt" && [ "$(grep -cE '[[:space:]][0-9]+\.[0-9]+$' "$DIR/cost-by-service.txt")" -ge 1 ]; }
c_finder()   { local F="$DIR/waste-finder.sh"; [ -x "$F" ] && bash -n "$F" && "$F" | grep -q '^CLEAN' && grep -q 'Elastic IPs' "$F" && grep -q 'describe-network-interfaces' "$F"; }
c_volumes()  { [ "$(a ec2 describe-volumes --filters Name=status,Values=available --query 'length(Volumes)')" -eq 0 ] \
               && [ "$(a ec2 describe-addresses --query 'length(Addresses[?AssociationId==null])')" -eq 0 ]; }
c_snap()     { [ "$(a ec2 describe-snapshots --owner-ids self --filters Name=tag:Name,Values=ob-old-snap --query 'length(Snapshots)')" -eq 0 ]; }
c_logs()     { [ "$(a logs describe-log-groups --log-group-name-prefix /ob/debug --query 'logGroups[0].retentionInDays')" != None ]; }
c_stopped()  { [ "$(a ec2 describe-instances --filters Name=instance-state-name,Values=stopped Name=tag:Project,Values=orbit-bazaar --query 'length(Reservations)')" -eq 0 ]; }
c_vpc()      { [ "$(a ec2 describe-vpcs --filters Name=tag:Name,Values=ob-vpc --query 'length(Vpcs)')" -eq 0 ] \
               && [ "$(a ec2 describe-network-interfaces --filters Name=tag:Name,Values=ob-orphan-eni --query 'length(NetworkInterfaces)')" -eq 0 ]; }
c_trail()    { [ "$(a cloudtrail describe-trails --trail-name-list ob-trail --query 'length(trailList)')" -eq 0 ] && ! aws s3api head-bucket --bucket "ob-trail-$ACCOUNT" 2>/dev/null; }
c_savings()  { filled "$DIR/savings.md" && [ "$(grep -cE '^[A-Za-z -]+:[[:space:]]+[a-z0-9].{20,}' "$DIR/savings.md")" -ge 6 ]; }
c_incident() { incident "$DIR/incident.md"; }
c_anomaly()  { a ce get-anomaly-monitors --query 'AnomalyMonitors[].MonitorName' | grep -qw ob-services; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · account: …${ACCOUNT: -4} · $AWS_REGION"
line "──────────────────────────────────────────────────────────────────────"
check 15 core    "cost-by-service.txt: plan and services"            "Step 1" c_cost
check 15 core    "waste-finder.sh works and now says CLEAN"          "Steps 3–5 and the Fix-it" c_finder
check 10 core    "No unattached volumes or Elastic IPs"              "Step 4" c_volumes
check 5  core    "Old snapshot deleted"                              "Step 4" c_snap
check 5  core    "/ob/debug has a retention period"                  "Step 4: put-retention-policy" c_logs
check 10 core    "No stopped Orbit Bazaar instances"                 "Step 4: terminate ob-forgotten-server" c_stopped
check 15 core    "ob-vpc and the orphan interface are gone"          "Step 5 and the Fix-it" c_vpc
check 5  core    "ob-trail and its bucket removed"                   "Step 5, the trail block" c_trail
check 5  core    "savings.md: six concrete actions"                  "Step 7" c_savings
check 15 core    "incident.md has Symptom, Cause and Fix"            "Fix-it: fill in all three lines" c_incident
check 5  stretch "Cost anomaly monitor ob-services"                  "Step 6" c_anomaly
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0314/verify.sh.tmp ~/codekerdos/labs/0314/verify.sh && chmod +x ~/codekerdos/labs/0314/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0314/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0314/verify.sh
```

| Check | Points |
|---|---|
| Cost report | 15 |
| `waste-finder.sh` | 15 |
| Waste removed | 30 |
| Teardown (VPC, trail) | 20 |
| `savings.md` and `incident.md` | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

> This lab's `verify.sh` runs **after** the cleanup (the cleanup **is** the lab).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0314/verify-result.txt`
2. `waste-finder.sh`, `waste-before.txt`, `waste-after.txt`, `savings.md` and `incident.md` from `~/codekerdos/labs/0314`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `AccessDeniedException` from `ce` or `freetier` | IAM access to billing isn't activated | Lab 0301, Step 1.5 (as root) |
| `get-cost-and-usage` shows nothing | No usage yet this month (early on the 1st) or data still processing (up to 24 h) | Use the console's Cost Explorer for the last 30 days |
| `waste-finder.sh` lists things from other labs | You forgot a cleanup (that's what it's for) | Go back to that lab's Cleanup, or delete the item here |
| `InvalidVolume.NotFound` / `InvalidAllocationID.NotFound` | Already deleted, or the variable is `None` | Fine; check with `waste-finder.sh` |
| `DependencyViolation` | Something still uses the resource | The Fix-it: find network interfaces, instances, endpoints or SG references in the VPC |
| `delete-vpc` fails on a `ob-public-c` subnet | Lab 0307's Fix-it subnet wasn't cleaned | `aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC`; delete every subnet listed |
| `rb … BucketNotEmpty` | Objects were still being delivered when the trail stopped | Run the `rb --force` line again |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

This lab **was** the cleanup. After `verify.sh`, the account holds only what Phase 3 keeps on purpose: `ob-admin`, the
budgets, and the SNS topic `ob-alerts` (Mini Project 2 uses it). Remove the stretch's anomaly monitor only if you don't
want the emails:

```bash
aws ce delete-anomaly-subscription --subscription-arn "$(aws ce get-anomaly-subscriptions --query "AnomalySubscriptions[?SubscriptionName=='ob-daily-anomalies'].SubscriptionArn | [0]" --output text)" 2>/dev/null
aws ce delete-anomaly-monitor --monitor-arn "$(aws ce get-anomaly-monitors --query "AnomalyMonitors[?MonitorName=='ob-services'].MonitorArn | [0]" --output text)" 2>/dev/null
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- See (Cost Explorer, Free Tier credits, budgets, **tags**) → find (waste reports) → act (delete, right-size, schedule,
  pricing model, storage class) → prevent (budgets, tags, cleanup habits).
- Idle things still cost: unattached volumes, snapshots, Elastic IPs, stopped instances' disks, logs without retention, NAT
  gateways, forgotten databases.
- **Savings Plans / Reserved** for steady load, **Spot** for interruptible work, **On-Demand** for the rest.
- Delete a VPC from the inside out; `DependencyViolation` means "something still uses this": look for network interfaces first.
- A read-only report with a meaningful exit code is the safest automation: humans decide what to delete.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- **AWS Compute Optimizer** and Trusted Advisor checks (need data over days, or a support plan)
- Cost and Usage Reports (CUR) in S3, queried with Athena
- Savings Plans purchase and Reserved Instance planning in practice
- Instance Scheduler and Auto Scaling schedules
- Data transfer pricing in depth (between AZs, Regions and the internet)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- [Cost optimization pillar (Well-Architected)](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)
- [Using cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)
- [Deleting a VPC](https://docs.aws.amazon.com/vpc/latest/userguide/delete-vpc.html) · [AWS Cost Anomaly Detection](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 17 — [0315 — Lambda and API Gateway: Orbit Bazaar's First Serverless API](../session-17-serverless-ai/0315-lambda-api-gateway.md)
