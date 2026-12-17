# 0313 — Backup and Disaster Recovery: AWS Backup and a DR Drill

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 15 · Backup & Disaster Recovery | ⭐ Core 60 min (≈15 of them waiting for backups) · 🚀 Stretch 15 min | 🟡 Credits: two `t3.micro` for about 2 hours + 8 GB snapshots for a day ≈ US$0.10 of credits | AWS Backup (vaults, plans, tag-based selection, backup jobs, copy jobs), EC2, IAM, Systems Manager |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

You've met three kinds of backup already: **S3 versioning** (0305), **RDS point-in-time restore** (0310) and **snapshots**.
In a real company there are dozens of servers, databases and volumes, and "did everything get backed up last night?"
must have a yes. **AWS Backup** answers it centrally: a **plan** says when and how long, a **selection** says what (by
**tag**), a **vault** holds the recovery points. Then comes the part most teams skip: a **disaster recovery drill**, where
you destroy the server and rebuild it from backup, against the clock.

| DR strategy | How it works | RPO | RTO | Cost |
|---|---|---|---|---|
| **Backup & restore** (today) | Restore from backups after the disaster | Hours (since the last backup) | Hours | 💰 |
| **Pilot light** | Core pieces (data) always copied to a second Region; servers started on demand | Minutes | Tens of minutes | 💰💰 |
| **Warm standby** | A small, running copy in another Region, scaled up when needed | Seconds–minutes | Minutes | 💰💰💰 |
| **Multi-site active/active** | Full copies serving traffic in two Regions | ~0 | ~0 | 💰💰💰💰 |

> 💡 **Analogy:** a backup plan is a **standing order** at the bank ("every night, copy everything tagged *daily* to the
> vault, keep each copy a week"). A DR drill is the **fire drill**: you don't wait for a real fire to find out the exit
> is locked.

![AWS Backup: the plan ob-daily runs every night at 20:00 UTC and keeps recovery points 7 days in the vault ob-vault; the selection picks every resource tagged Backup=daily; the DR drill takes an on-demand backup of ob-shop-prod, terminates it, and launches ob-shop-restored from the recovery point's AMI; RPO is the time since the backup, RTO the time to serve the page again](images/0313-backup-dr.svg)

### Your scenario

> 🎫 **Ticket OB-3131 · from the CTO:** "Every server tagged `Backup=daily` gets backed up every night and kept a week,
> without anyone remembering to do it. Then prove it works: delete the shop server and bring it back from backup. I want
> the numbers: how much data we lost and how long we were down."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain RPO, RTO and the four DR strategies, and pick one for a given budget
- Create a backup vault, a backup plan with a schedule and lifecycle, and a tag-based selection
- Run an on-demand backup job and read its recovery point
- Restore a server from a recovery point and measure RPO and RTO in a drill
- Diagnose a backup job that fails because of its IAM role

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0307](../session-12-vpc/0307-vpc-from-scratch.md) network | `ob-vpc` and `ob-web-sg` exist (Step 0 checks) |
| [0310](../session-13-rds/0310-rds-backup-restore.md) done | You know RPO, RTO and why restores need the right security group |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0313
cat > ~/codekerdos/labs/0313/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0313 — Start here. Finds ob-vpc and ob-web-sg, creates the AWS Backup service role and the shop server's
# role, writes env.sh, the user data and ssm-run.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0313"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "signed in: account …${ACCOUNT: -4} as $(aws sts get-caller-identity --query Arn --output text | sed 's#.*:##'), region $AWS_REGION"
VPC=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=ob-vpc --query 'Vpcs[0].VpcId' --output text)
[ "$VPC" != None ] || { echo "  ✖ ob-vpc not found → run lab 0307's build-vpc.sh first"; exit 1; }
WEBSG=$(aws ec2 describe-security-groups --filters Name=vpc-id,Values="$VPC" Name=group-name,Values=ob-web-sg --query 'SecurityGroups[0].GroupId' --output text)
if [ "$WEBSG" = None ]; then
  WEBSG=$(aws ec2 create-security-group --group-name ob-web-sg --description "Orbit Bazaar web tier: HTTP from the internet" --vpc-id "$VPC" \
    --tag-specifications 'ResourceType=security-group,Tags=[{Key=Name,Value=ob-web-sg},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0308}]' --query GroupId --output text)
  aws ec2 authorize-security-group-ingress --group-id "$WEBSG" --protocol tcp --port 80 --cidr 0.0.0.0/0 >/dev/null; ok "recreated ob-web-sg"
fi
role() {   # role <name> <service principal> <managed policy>...
  local name=$1 svc=$2; shift 2
  if ! aws iam get-role --role-name "$name" >/dev/null 2>&1; then
    aws iam create-role --role-name "$name" --tags Key=Project,Value=orbit-bazaar Key=Lab,Value=0313 \
      --assume-role-policy-document "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",\"Principal\":{\"Service\":\"$svc\"},\"Action\":\"sts:AssumeRole\"}]}" >/dev/null
    for p in "$@"; do aws iam attach-role-policy --role-name "$name" --policy-arn "$p"; done
  fi
}
role ob-backup-role backup.amazonaws.com \
  arn:aws:iam::aws:policy/service-role/AWSBackupServiceRolePolicyForBackup \
  arn:aws:iam::aws:policy/service-role/AWSBackupServiceRolePolicyForRestores
role ob-drill-role ec2.amazonaws.com arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
if ! aws iam get-instance-profile --instance-profile-name ob-drill-profile >/dev/null 2>&1; then
  aws iam create-instance-profile --instance-profile-name ob-drill-profile >/dev/null
  aws iam add-role-to-instance-profile --instance-profile-name ob-drill-profile --role-name ob-drill-role
  sleep 10
fi
ok "roles ob-backup-role (AWS Backup) and ob-drill-role (the server, via ob-drill-profile)"
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export ACCOUNT=$ACCOUNT VPC=$VPC WEBSG=$WEBSG
export PUBA=$(aws ec2 describe-subnets --filters Name=tag:Name,Values=ob-public-a --query 'Subnets[0].SubnetId' --output text)
export AMI=resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id
export BACKUP_ROLE=arn:aws:iam::$ACCOUNT:role/ob-backup-role
export PATH="$W:\$PATH"
EOF
cat > userdata.sh <<'UD'
#!/bin/bash
# ob-shop-prod: nginx serving today's orders from /var/www/orders.txt (the "data" this drill protects).
set -euxo pipefail
apt-get update -y && apt-get install -y nginx
printf 'ORD-1001 Shoe 42 x1\nORD-1002 Mug 7 x2\n' > /var/www/orders.txt
cat > /usr/local/bin/render.sh <<'EOF'
#!/bin/bash
# Rebuilds the shop page from the orders file.
{ echo '<!DOCTYPE html><html><head><meta charset="utf-8"><title>Orbit Bazaar</title></head><body>'
  echo "<h1>🛒 Orbit Bazaar orders</h1><p>served by $(hostname)</p><ul>"
  sed 's#.*#<li>&</li>#' /var/www/orders.txt
  echo '</ul></body></html>'; } > /var/www/html/index.html
EOF
chmod +x /usr/local/bin/render.sh && /usr/local/bin/render.sh
systemctl enable --now nginx
UD
cat > ssm-run.sh <<'EOF_SH'
#!/usr/bin/env bash
# ssm-run.sh "<command>" [instance-name]  — runs a shell command on a server through Systems Manager
# Run Command (as root, no SSH) and prints its output. Exit: the command's exit code.
set -euo pipefail
CMD=${1:?Usage: ssm-run.sh "<command>" [instance-name]}; NAME=${2:-ob-shop-prod}
ID=$(aws ec2 describe-instances --filters Name=tag:Name,Values="$NAME" Name=instance-state-name,Values=running \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)
[ "$ID" != None ] || { echo "ssm-run: no running instance named $NAME" >&2; exit 2; }
JSON=$(printf '{"commands":["%s"]}' "$(printf '%s' "$CMD" | sed 's/\\/\\\\/g; s/"/\\"/g')")
CID=$(aws ssm send-command --instance-ids "$ID" --document-name AWS-RunShellScript --comment "ssm-run.sh" \
  --parameters "$JSON" --query Command.CommandId --output text)
sleep 2
aws ssm wait command-executed --command-id "$CID" --instance-id "$ID" 2>/dev/null || true
aws ssm get-command-invocation --command-id "$CID" --instance-id "$ID" --query StandardOutputContent --output text
aws ssm get-command-invocation --command-id "$CID" --instance-id "$ID" --query StandardErrorContent --output text >&2
RC=$(aws ssm get-command-invocation --command-id "$CID" --instance-id "$ID" --query ResponseCode --output text)
exit "$RC"
EOF_SH
chmod +x ssm-run.sh
cat > dr-drill.md <<'EOF'
# DR drill — ob-shop-prod

Strategy:                     <…>
Backup taken (UTC):           <…>
Server destroyed (UTC):       <…>
Shop serving again (UTC):     <…>
RPO (data lost):              <…>
RTO (time down):              <…>
Orders lost:                  <…>
How to lower the RPO:         <…>
EOF
ok "env.sh, userdata.sh, ssm-run.sh, dr-drill.md"
echo "READY — run: source ~/codekerdos/labs/0313/env.sh"
START_SH
mv ~/codekerdos/labs/0313/start-lab.sh.tmp ~/codekerdos/labs/0313/start-lab.sh && chmod +x ~/codekerdos/labs/0313/start-lab.sh && ~/codekerdos/labs/0313/start-lab.sh
```

</details>

✅ **Checkpoint:** `roles ob-backup-role … ob-drill-role …`, `env.sh, userdata.sh, ssm-run.sh, dr-drill.md`, `READY`.

> 🔁 **New terminal?** `source ~/codekerdos/labs/0313/env.sh`.

---

### ⭐ Step 1 — The Production Server, Tagged for Backup

```bash
source ~/codekerdos/labs/0313/env.sh && cd ~/codekerdos/labs/0313
ID=$(aws ec2 run-instances --image-id "$AMI" --instance-type t3.micro --subnet-id "$PUBA" --security-group-ids "$WEBSG" \
  --iam-instance-profile Name=ob-drill-profile --user-data file://userdata.sh --metadata-options HttpTokens=required \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ob-shop-prod},{Key=Backup,Value=daily},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0313}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-running --instance-ids "$ID"
IP=$(aws ec2 describe-instances --instance-ids "$ID" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "export ID=$ID IP=$IP" >> env.sh
until curl -s --max-time 3 "http://$IP" | grep -q 'ORD-1002'; do echo "waiting for cloud-init…"; sleep 15; done
curl -s "http://$IP" | grep -oE '<li>[^<]*</li>'
aws ec2 describe-tags --filters Name=resource-id,Values="$ID" --query 'Tags[].[Key,Value]' --output text
```

✅ **Checkpoint:** two orders (`ORD-1001`, `ORD-1002`) and four tags, including **`Backup daily`** (capital `B`).

---

### ⭐ Step 2 — Vault, Plan and Selection: Backups Nobody Has to Remember

```bash
source ~/codekerdos/labs/0313/env.sh && cd ~/codekerdos/labs/0313
aws backup create-backup-vault --backup-vault-name ob-vault --backup-vault-tags Project=orbit-bazaar,Lab=0313 --query BackupVaultArn --output text
cat > plan.json <<'EOF'
{
  "BackupPlanName": "ob-daily",
  "Rules": [
    {
      "RuleName": "nightly-keep-7-days",
      "TargetBackupVaultName": "ob-vault",
      "ScheduleExpression": "cron(0 20 * * ? *)",
      "StartWindowMinutes": 60,
      "CompletionWindowMinutes": 240,
      "Lifecycle": { "DeleteAfterDays": 7 },
      "RecoveryPointTags": { "Project": "orbit-bazaar" }
    }
  ]
}
EOF
PLAN=$(aws backup create-backup-plan --backup-plan file://plan.json --backup-plan-tags Project=orbit-bazaar,Lab=0313 --query BackupPlanId --output text)
echo "export PLAN=$PLAN" >> env.sh
cat > selection.json <<EOF
{
  "SelectionName": "everything-tagged-daily",
  "IamRoleArn": "$BACKUP_ROLE",
  "ListOfTags": [ { "ConditionType": "STRINGEQUALS", "ConditionKey": "Backup", "ConditionValue": "daily" } ]
}
EOF
aws backup create-backup-selection --backup-plan-id "$PLAN" --backup-selection file://selection.json --query SelectionId --output text
aws backup get-backup-plan --backup-plan-id "$PLAN" --query 'BackupPlan.Rules[0].[RuleName,ScheduleExpression,Lifecycle.DeleteAfterDays,TargetBackupVaultName]' --output text
```

**🔍 The three pieces**

| Piece | Answers | Here |
|---|---|---|
| **Vault** | Where are recovery points kept (encrypted)? | `ob-vault` |
| **Plan rule** | When, and for how long? | Every night at 20:00 UTC (01:30 in India), start within 60 min, keep 7 days |
| **Selection** | What? | Every supported resource tagged **`Backup=daily`**: EC2, EBS, RDS, EFS, DynamoDB… |
| **Service role** | With whose permissions? | `ob-backup-role`, trusted by `backup.amazonaws.com` |

`cron(0 20 * * ? *)` is AWS's six-field cron: minute, hour, day-of-month, month, day-of-week, year (`?` = "any",
needed in one of the two day fields). Tags are **case-sensitive**: a selection on `backup=daily` would match nothing here.

✅ **Checkpoint:** a vault ARN, a selection ID, then `nightly-keep-7-days cron(0 20 * * ? *) 7 ob-vault`. From tonight the
shop server is backed up without anyone touching it.

---

### ⭐ Step 3 — Don't Wait for Tonight: an On-Demand Backup

```bash
source ~/codekerdos/labs/0313/env.sh && cd ~/codekerdos/labs/0313
JOB=$(aws backup start-backup-job --backup-vault-name ob-vault --resource-arn "arn:aws:ec2:$AWS_REGION:$ACCOUNT:instance/$ID" \
  --iam-role-arn "$BACKUP_ROLE" --lifecycle DeleteAfterDays=7 --query BackupJobId --output text)
echo "export JOB=$JOB" >> env.sh
until S=$(aws backup describe-backup-job --backup-job-id "$JOB" --query State --output text); [ "$S" = COMPLETED ] || [ "$S" = FAILED ] || [ "$S" = ABORTED ]; do
  echo "$(date +%H:%M:%S) backup job: $S $(aws backup describe-backup-job --backup-job-id "$JOB" --query PercentDone --output text)%"; sleep 30
done
aws backup describe-backup-job --backup-job-id "$JOB" --query '[State,RecoveryPointArn,CreationDate]' --output text
RP=$(aws backup describe-backup-job --backup-job-id "$JOB" --query RecoveryPointArn --output text)
echo "export RP=$RP RESTORE_AMI=${RP##*/}" >> env.sh
aws backup list-recovery-points-by-backup-vault --backup-vault-name ob-vault --query 'RecoveryPoints[].[ResourceType,Status,CreationDate]' --output text
```

**🔍 What a backup of an EC2 instance is:** AWS Backup snapshots every EBS volume and registers an **AMI** (machine image)
from them, plus the instance's settings. The recovery point's ARN ends in that AMI's ID (`…:image/ami-…`): a complete,
launchable copy of the server as it was at `CreationDate`.

✅ **Checkpoint:** `CREATED`/`RUNNING` lines for 5–10 minutes, then `COMPLETED arn:aws:ec2:…::image/ami-… <time>`, and the
vault lists one `EC2 COMPLETED` recovery point.

---

### ⭐ Step 4 — Life Goes On: an Order After the Backup

```bash
source ~/codekerdos/labs/0313/env.sh
ssm-run.sh "echo 'ORD-1003 Lamp 3 x1' >> /var/www/orders.txt && /usr/local/bin/render.sh && tail -1 /var/www/orders.txt"
curl -s "http://$IP" | grep -oE '<li>[^<]*</li>'
```

✅ **Checkpoint:** three orders on the page. `ORD-1003` exists **only** on the live server: the backup was taken before it.

---

### ⭐ Step 5 — The DR Drill: Destroy and Rebuild, Against the Clock

```bash
source ~/codekerdos/labs/0313/env.sh && cd ~/codekerdos/labs/0313
T_DOWN=$(date -u +%Y-%m-%dT%H:%M:%SZ); echo "export T_DOWN=$T_DOWN" >> env.sh
aws ec2 terminate-instances --instance-ids "$ID" --query 'TerminatingInstances[0].CurrentState.Name' --output text
echo "💥 $T_DOWN: ob-shop-prod is gone. Clock is running."
aws ec2 describe-images --image-ids "$RESTORE_AMI" --query 'Images[0].[ImageId,State,Name]' --output text
NEWID=$(aws ec2 run-instances --image-id "$RESTORE_AMI" --instance-type t3.micro --subnet-id "$PUBA" --security-group-ids "$WEBSG" \
  --iam-instance-profile Name=ob-drill-profile --metadata-options HttpTokens=required \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ob-shop-restored},{Key=Backup,Value=daily},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0313}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-running --instance-ids "$NEWID"
NEWIP=$(aws ec2 describe-instances --instance-ids "$NEWID" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
until curl -s --max-time 3 "http://$NEWIP" | grep -q 'ORD-1001'; do echo "waiting for the restored server…"; sleep 10; done
T_UP=$(date -u +%Y-%m-%dT%H:%M:%SZ)
echo "export NEWID=$NEWID NEWIP=$NEWIP T_UP=$T_UP" >> env.sh
echo "✅ $T_UP: the shop is back"
curl -s "http://$NEWIP" | grep -oE '<li>[^<]*</li>'
```

**🔍 What you see:** the restored server boots from the backup's AMI (no user data needed: nginx and the page are already
on its disk) and serves **two** orders. `ORD-1003` is gone: it was written after the backup. That gap is your **RPO**; the
time from `T_DOWN` to `T_UP` is your **RTO**. Fill in `dr-drill.md`.

<details>
<summary>✅ <b>Click to view</b> — answer: <code>dr-drill.md</code> filled in from your drill (paste the whole block into your terminal)</summary>

```bash
source ~/codekerdos/labs/0313/env.sh && cd ~/codekerdos/labs/0313
T_BACKUP=$(aws backup describe-recovery-point --backup-vault-name ob-vault --recovery-point-arn "$RP" --query CreationDate --output text | cut -c1-19 | sed 's/$/Z/')
secs() { python3 -c "from datetime import datetime as d; f='%Y-%m-%dT%H:%M:%SZ'; print(int((d.strptime('$2', f) - d.strptime('$1', f)).total_seconds()))"; }
RPO=$(secs "$T_BACKUP" "$T_DOWN"); RTO=$(secs "$T_DOWN" "$T_UP")
cat > dr-drill.md <<EOF
# DR drill — ob-shop-prod

Strategy:                     backup and restore (AWS Backup, plan ob-daily, vault ob-vault)
Backup taken (UTC):           $T_BACKUP
Server destroyed (UTC):       $T_DOWN
Shop serving again (UTC):     $T_UP
RPO (data lost):              $RPO seconds ($((RPO / 60)) min): everything written after the backup
RTO (time down):              $RTO seconds ($((RTO / 60)) min): launch from the recovery point's AMI until the page answered
Orders lost:                  ORD-1003 (written after the backup)
How to lower the RPO:         back up more often (hourly rule, continuous backup for RDS/S3), or keep the data off the server (RDS, S3) where PITR covers it
EOF
cat dr-drill.md
```

</details>

✅ **Checkpoint:** `💥` and `✅` lines a few minutes apart, two orders, and `dr-drill.md` filled in.

---

### 🚀 Step 6 — A Copy in Another Region  ·  *stretch*

> 🎫 **Ticket OB-3132 · from the CTO:** "A backup in the same Region doesn't survive a Region-wide problem."

```bash
source ~/codekerdos/labs/0313/env.sh && cd ~/codekerdos/labs/0313
DRVAULT=$(aws backup create-backup-vault --region ap-southeast-1 --backup-vault-name ob-vault-dr --backup-vault-tags Project=orbit-bazaar,Lab=0313 --query BackupVaultArn --output text)
COPY=$(aws backup start-copy-job --recovery-point-arn "$RP" --source-backup-vault-name ob-vault \
  --destination-backup-vault-arn "$DRVAULT" --iam-role-arn "$BACKUP_ROLE" --lifecycle DeleteAfterDays=7 --query CopyJobId --output text)
until S=$(aws backup describe-copy-job --copy-job-id "$COPY" --query CopyJob.State --output text); [ "$S" = COMPLETED ] || [ "$S" = FAILED ]; do echo "copy: $S"; sleep 30; done
aws backup list-recovery-points-by-backup-vault --region ap-southeast-1 --backup-vault-name ob-vault-dr --query 'RecoveryPoints[].[ResourceType,Status]' --output text
```

✅ **Checkpoint:** `copy: RUNNING…`, then a `EC2 COMPLETED` recovery point in **Singapore**. In production a plan rule's
`CopyActions` does this every night.

---

## 🧪 Fix-it: "Last Night's Backup of the Payments Server Failed"  ·  ~10 min

> 🎫 **Incident OB-3133:** "A teammate created `ob-backup-role-payments` for the payments team's backups. The backup report
> says last night's job **FAILED**. Nobody has a backup of the payments server."

Replay last night's job with the teammate's role (on the restored shop server, standing in for payments):

```bash
source ~/codekerdos/labs/0313/env.sh && cd ~/codekerdos/labs/0313
aws iam create-role --role-name ob-backup-role-payments --tags Key=Project,Value=orbit-bazaar Key=Lab,Value=0313 \
  --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}' \
  --query Role.Arn --output text
aws iam attach-role-policy --role-name ob-backup-role-payments --policy-arn arn:aws:iam::aws:policy/service-role/AWSBackupServiceRolePolicyForBackup
sleep 10
JOB2=$(aws backup start-backup-job --backup-vault-name ob-vault --resource-arn "arn:aws:ec2:$AWS_REGION:$ACCOUNT:instance/$NEWID" \
  --iam-role-arn "arn:aws:iam::$ACCOUNT:role/ob-backup-role-payments" --lifecycle DeleteAfterDays=7 --query BackupJobId --output text 2>&1)
echo "$JOB2"
sleep 60
aws backup describe-backup-job --backup-job-id "$JOB2" --query '[State,StatusMessage]' --output text 2>/dev/null
```

1. Read the error (from `start-backup-job` itself, or the job's `StatusMessage`). What couldn't AWS Backup do?
2. The role has the right **permissions** policy. Compare its **trust** policy with `ob-backup-role`'s:
   `aws iam get-role --role-name ob-backup-role-payments --query 'Role.AssumeRolePolicyDocument.Statement[0].Principal'`
   (and the same for `ob-backup-role`). What's wrong?
3. Fix the role (don't create a new one), run the backup again with it, and prove the job is `COMPLETED`.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. AWS Backup couldn't **assume** the role: the error or `StatusMessage` says the role can't be assumed, or doesn't have
   sufficient permissions / isn't authorised, for `backup.amazonaws.com`.
2. The payments role trusts **`ec2.amazonaws.com`**; `ob-backup-role` trusts **`backup.amazonaws.com`**. Permissions say
   what a role may do, but only the principals in its **trust policy** may become it. EC2 could use this role; AWS Backup can't.
3. ```bash
   source ~/codekerdos/labs/0313/env.sh
   aws iam update-assume-role-policy --role-name ob-backup-role-payments \
     --policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"backup.amazonaws.com"},"Action":"sts:AssumeRole"}]}'
   sleep 10
   JOB2=$(aws backup start-backup-job --backup-vault-name ob-vault --resource-arn "arn:aws:ec2:$AWS_REGION:$ACCOUNT:instance/$NEWID" \
     --iam-role-arn "arn:aws:iam::$ACCOUNT:role/ob-backup-role-payments" --lifecycle DeleteAfterDays=7 --query BackupJobId --output text)
   echo "export JOB2=$JOB2" >> ~/codekerdos/labs/0313/env.sh
   until S=$(aws backup describe-backup-job --backup-job-id "$JOB2" --query State --output text); [ "$S" = COMPLETED ] || [ "$S" = FAILED ]; do echo "backup job: $S"; sleep 30; done
   aws backup describe-backup-job --backup-job-id "$JOB2" --query '[State,IamRoleArn]' --output text
   ```
   `COMPLETED arn:aws:iam::<account>:role/ob-backup-role-payments`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0313/incident.md <<'EOF'
Symptom: <what the backup report and the job said>
Cause:   <what was wrong with the role>
Fix:     <the command, and the proof>
EOF
nano ~/codekerdos/labs/0313/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0313/incident.md <<'EOF'
Symptom: the backup job using ob-backup-role-payments failed: AWS Backup could not assume the role, so the payments server had no recovery point
Cause:   the role's trust policy allowed ec2.amazonaws.com instead of backup.amazonaws.com; its permissions policy was right, but AWS Backup wasn't allowed to become the role
Fix:     aws iam update-assume-role-policy on ob-backup-role-payments with Principal backup.amazonaws.com; the new backup job with that role is COMPLETED and its recovery point is in ob-vault
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0313/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Backup policies are set **organization-wide** (AWS Organizations backup policies) and enforced by tag; **Backup Audit
  Manager** reports which resources missed their backups.
- Vaults are locked (**Vault Lock**, write-once) and copies go to **another Region and another account**, so ransomware or a
  rogue admin can't delete every copy.
- Data lives where point-in-time recovery is built in (RDS, S3 versioning, DynamoDB PITR); servers are rebuilt from images
  and code rather than restored, which keeps the RPO tiny.
- DR drills are **scheduled** (AWS Backup **restore testing** automates them), timed, and the runbook improves after each.
  Untested backups are a hope.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0313
cat > ~/codekerdos/labs/0313/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0313 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0313/verify-result.txt for submission.
# Read-only: it only describes your AWS resources and never changes them. Run it BEFORE Cleanup.
# Works on Ubuntu (WSL2 or EC2), macOS and AWS CloudShell.
set -u
LAB=0313; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
PLAN=$(a backup list-backup-plans --query "BackupPlansList[?BackupPlanName=='ob-daily'].BackupPlanId | [0]")
c_vault()    { [ "$(a backup describe-backup-vault --backup-vault-name ob-vault --query BackupVaultName)" = ob-vault ]; }
c_plan()     { [ "$(a backup get-backup-plan --backup-plan-id "$PLAN" --query "BackupPlan.Rules[0].join(' ', [ScheduleExpression, to_string(Lifecycle.DeleteAfterDays), TargetBackupVaultName])")" = "cron(0 20 * * ? *) 7 ob-vault" ]; }
c_select()   { local s; s=$(a backup list-backup-selections --backup-plan-id "$PLAN" --query 'BackupSelectionsList[0].SelectionId')
               [ "$(a backup get-backup-selection --backup-plan-id "$PLAN" --selection-id "$s" --query "BackupSelection.join(' ', [ListOfTags[0].ConditionKey, ListOfTags[0].ConditionValue, IamRoleArn])")" = "Backup daily arn:aws:iam::$ACCOUNT:role/ob-backup-role" ]; }
c_job()      { a backup list-backup-jobs --by-backup-vault-name ob-vault --by-state COMPLETED --by-resource-type EC2 --query "BackupJobs[?IamRoleArn=='arn:aws:iam::$ACCOUNT:role/ob-backup-role'].RecoveryPointArn" | grep -q ':image/ami-'; }
c_restored() { local ami ip; ami=$(a ec2 describe-instances --filters Name=tag:Name,Values=ob-shop-restored Name=instance-state-name,Values=running --query 'Reservations[0].Instances[0].ImageId')
               ip=$(a ec2 describe-instances --filters Name=tag:Name,Values=ob-shop-restored Name=instance-state-name,Values=running --query 'Reservations[0].Instances[0].PublicIpAddress')
               a backup list-recovery-points-by-backup-vault --backup-vault-name ob-vault --query 'RecoveryPoints[].RecoveryPointArn' | grep -q "image/$ami" \
               && curl -fsS --max-time 5 "http://$ip" | grep -q 'ORD-1001'; }
c_payments() { a iam get-role --role-name ob-backup-role-payments --query 'Role.AssumeRolePolicyDocument.Statement[0].Principal.Service' | grep -qx backup.amazonaws.com \
               && [ "$(a backup list-backup-jobs --by-backup-vault-name ob-vault --by-state COMPLETED --query "length(BackupJobs[?IamRoleArn=='arn:aws:iam::$ACCOUNT:role/ob-backup-role-payments'])")" -ge 1 ]; }
c_drill()    { local F="$DIR/dr-drill.md"; filled "$F" && grep -qE '^RPO \(data lost\): +[0-9]+' "$F" && grep -qE '^RTO \(time down\): +[0-9]+' "$F" && grep -q 'ORD-1003' "$F"; }
c_incident() { incident "$DIR/incident.md"; }
c_drcopy()   { aws backup list-recovery-points-by-backup-vault --region ap-southeast-1 --backup-vault-name ob-vault-dr --query 'length(RecoveryPoints)' --output text 2>/dev/null | grep -qE '^[1-9]'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · account: …${ACCOUNT: -4} · $AWS_REGION"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Vault ob-vault"                                    "Step 2" c_vault
check 10 core    "Plan ob-daily: nightly cron, 7 days, ob-vault"     "Step 2: plan.json" c_plan
check 10 core    "Selection: tag Backup=daily, ob-backup-role"       "Step 2: selection.json (tags are case-sensitive)" c_select
check 15 core    "A completed EC2 backup in ob-vault"                "Step 3" c_job
check 15 core    "ob-shop-restored runs from the recovery point"     "Step 5" c_restored
check 10 core    "Fix-it: payments role trusts AWS Backup, job OK"   "Fix-it question 3" c_payments
check 15 core    "dr-drill.md: RPO, RTO and the lost order"          "Step 5: the dr-drill answer block" c_drill
check 15 core    "incident.md has Symptom, Cause and Fix"            "Fix-it: fill in all three lines" c_incident
check 5  stretch "Recovery point copied to ap-southeast-1"           "Step 6" c_drcopy
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0313/verify.sh.tmp ~/codekerdos/labs/0313/verify.sh && chmod +x ~/codekerdos/labs/0313/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0313/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0313/verify.sh
```

| Check | Points |
|---|---|
| Vault, plan, selection | 30 |
| Backup job and restored server | 30 |
| Fix-it | 10 |
| `dr-drill.md` and `incident.md` | 30 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0313/verify-result.txt`
2. `plan.json`, `selection.json`, `dr-drill.md` and `incident.md` from `~/codekerdos/labs/0313`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `AlreadyExistsException` for the vault or plan | You ran Step 2 twice | Fine; get the plan ID: `aws backup list-backup-plans --query "BackupPlansList[?BackupPlanName=='ob-daily'].BackupPlanId" --output text` |
| Backup job stays `CREATED` | On-demand jobs can take a few minutes to start | Keep waiting; the loop prints the state every 30 seconds |
| Job `FAILED` in Step 3 | `ob-backup-role` missing or not ready | Run Step 0 again; check `aws iam get-role --role-name ob-backup-role` |
| `InvalidAMIID.Unavailable` in Step 5 | The AMI is still being registered | `aws ec2 wait image-available --image-ids "$RESTORE_AMI"` |
| Restored server never answers | Wrong subnet or SG (no public IP, no port 80) | Launch it in `$PUBA` with `$WEBSG`, as in Step 5 |
| `$NEWID` empty in the Fix-it | New terminal | `source ~/codekerdos/labs/0313/env.sh` |
| `ResourceNotFoundException … ob-backup-role-payments` | IAM needs a few seconds | Wait 10 seconds and start the job again |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`. Recovery points hold EBS snapshots (billed per GB-month): delete them, then everything else.

```bash
source ~/codekerdos/labs/0313/env.sh
IDS=$(aws ec2 describe-instances --filters Name=tag:Lab,Values=0313 Name=instance-state-name,Values=pending,running,stopping,stopped --query 'Reservations[].Instances[].InstanceId' --output text)
aws ec2 terminate-instances --instance-ids $IDS --query 'TerminatingInstances[].CurrentState.Name' --output text
aws ec2 wait instance-terminated --instance-ids $IDS
for R in $(aws backup list-recovery-points-by-backup-vault --backup-vault-name ob-vault --query 'RecoveryPoints[].RecoveryPointArn' --output text); do
  aws backup delete-recovery-point --backup-vault-name ob-vault --recovery-point-arn "$R"; echo "deleted $R"; done
for R in $(aws backup list-recovery-points-by-backup-vault --region ap-southeast-1 --backup-vault-name ob-vault-dr --query 'RecoveryPoints[].RecoveryPointArn' --output text 2>/dev/null); do
  aws backup delete-recovery-point --region ap-southeast-1 --backup-vault-name ob-vault-dr --recovery-point-arn "$R"; echo "deleted $R"; done
SEL=$(aws backup list-backup-selections --backup-plan-id "$PLAN" --query 'BackupSelectionsList[0].SelectionId' --output text)
aws backup delete-backup-selection --backup-plan-id "$PLAN" --selection-id "$SEL"
aws backup delete-backup-plan --backup-plan-id "$PLAN" --query BackupPlanId --output text
sleep 60
aws backup delete-backup-vault --backup-vault-name ob-vault
aws backup delete-backup-vault --region ap-southeast-1 --backup-vault-name ob-vault-dr 2>/dev/null
aws iam remove-role-from-instance-profile --instance-profile-name ob-drill-profile --role-name ob-drill-role
aws iam delete-instance-profile --instance-profile-name ob-drill-profile
aws iam detach-role-policy --role-name ob-drill-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name ob-drill-role
aws iam detach-role-policy --role-name ob-backup-role-payments --policy-arn arn:aws:iam::aws:policy/service-role/AWSBackupServiceRolePolicyForBackup
aws iam delete-role --role-name ob-backup-role-payments
aws iam detach-role-policy --role-name ob-backup-role --policy-arn arn:aws:iam::aws:policy/service-role/AWSBackupServiceRolePolicyForBackup
aws iam detach-role-policy --role-name ob-backup-role --policy-arn arn:aws:iam::aws:policy/service-role/AWSBackupServiceRolePolicyForRestores
aws iam delete-role --role-name ob-backup-role
aws backup list-backup-vaults --query 'length(BackupVaultList[?starts_with(BackupVaultName, `ob-`)])'
```

The last line prints `0`. (If `delete-backup-vault` says the vault isn't empty, a recovery point is still being deleted:
wait a minute and run that line again.) The Singapore lines are silent if you skipped Step 6.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- **RPO** = data you can lose; **RTO** = time you can be down. The four DR strategies trade cost for both.
- AWS Backup: **vault** (where) + **plan rule** (when, how long) + **selection** (what, usually by **tag**) + a **service role**.
- An EC2 recovery point is an **AMI** of the instance's volumes: launch it to restore.
- Tags are **case-sensitive**; a role's **trust policy** decides who can use it, permissions decide what it can do.
- A backup isn't proven until you've **restored** it, timed it and written the numbers down.
- Copies in another Region (and account) protect against Region-wide problems and deletion.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- AWS Backup **restore jobs** with restore metadata, and **restore testing** (automated drills)
- **Vault Lock** (WORM) and legal holds; cross-account backup copies
- Continuous backups (PITR) for RDS and S3 through AWS Backup
- **AWS Elastic Disaster Recovery** (continuous replication of servers to another Region)
- Route 53 health checks and DNS failover for multi-Region setups

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [What is AWS Backup?](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)
- [Creating a backup plan](https://docs.aws.amazon.com/aws-backup/latest/devguide/creating-a-backup-plan.html) · [Assigning resources by tag](https://docs.aws.amazon.com/aws-backup/latest/devguide/assigning-resources.html)
- [Disaster recovery options in the cloud (whitepaper)](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html)
- [Creating backup copies across Regions](https://docs.aws.amazon.com/aws-backup/latest/devguide/cross-region-backup.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 16 — [0314 — Cost Optimization: Find the Waste, Then Clean the Account](../session-16-cost-optimization/0314-cost-audit.md)
