# 0310 — Snapshots and Point-in-Time Restore: Undo a Disaster

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 13 · RDS | ⭐ Core 50 min (≈15 of them waiting for the restore) · 🚀 Stretch 10 min | 🟡 Credits: a second `db.t4g.micro` for about 1 hour + snapshot storage ≈ US$0.05 of credits | Amazon RDS snapshots, automated backups, point-in-time restore, Systems Manager |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Backups only count if you've **restored** one. Today you cause the most common database disaster there is, a
`DELETE` without a `WHERE`, and undo it: RDS's automated backups let you restore the database **to any second** of the
retention window, as a **new** instance next to the damaged one. You'll measure how much data you'd lose (**RPO**) and
how long the shop was broken (**RTO**), and meet the restore gotcha that catches teams in real outages.

| Term | Meaning | Today |
|---|---|---|
| **Automated backups** | A daily snapshot + transaction logs every 5 minutes, kept for the retention period | 1 day (Free plan) |
| **Point-in-time restore (PITR)** | Build a **new** instance from the backups, as the database was at a chosen second | `ob-db-restored`, one minute before the mistake |
| **Manual snapshot** | A snapshot you take on purpose; kept until **you** delete it, even after the DB is gone | `ob-db-before-sale` |
| **RPO** (recovery point objective) | How much data you can afford to lose: the gap between the restore point and the failure | Seconds, with PITR |
| **RTO** (recovery time objective) | How long you can afford to be down: from failure to working again | Minutes, mostly the restore |

> 💡 **Analogy:** automated backups are a **CCTV recording** of your database: you can rewind to any second of the last
> day. A manual snapshot is a **photo** you keep in a drawer for as long as you like. A restore never rewinds the original
> tape; it builds a **second** shop, exactly as the first one was at that moment.

![Point-in-time restore timeline: ob-db holds 5 products at T_GOOD; at T_BAD a DELETE wipes the table; RDS restores ob-db-restored as of T_GOOD from the daily snapshot plus transaction logs; the app is switched to the restored endpoint; RPO is T_BAD minus T_GOOD, RTO is from T_BAD until the app is healthy](images/0310-pitr-timeline.svg)

### Your scenario

> 🎫 **Ticket OB-3101 · from the support lead, 14:06:** "I ran `DELETE FROM products;` in the wrong window. The shop is
> empty during the sale. Please tell me we can get it back."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Take and inspect a manual DB snapshot
- Find the latest restorable time, and restore a database to a point in time
- Point an application at a restored database and verify the data
- Explain why a restored instance doesn't keep the original's security groups, and fix it
- Measure and explain RPO and RTO

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0309](0309-rds-private-database.md) done, its resources still running | `curl -s http://<app IP>/health` says `"db": "ok", "products": 3` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0310
cat > ~/codekerdos/labs/0310/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0310 — Start here. Checks lab 0309's database and app are running and writes env.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0310"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "signed in: account …${ACCOUNT: -4} as $(aws sts get-caller-identity --query Arn --output text | sed 's#.*:##'), region $AWS_REGION"
[ -x "$HOME/codekerdos/labs/0309/ssm-run.sh" ] || { echo "  ✖ lab 0309's ssm-run.sh not found → do lab 0309 first"; exit 1; }
ST=$(aws rds describe-db-instances --db-instance-identifier ob-db --query 'DBInstances[0].DBInstanceStatus' --output text 2>/dev/null || echo missing)
[ "$ST" = available ] || { echo "  ✖ ob-db is '$ST' → lab 0309 must be done and its database running"; exit 1; }
VPC=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=ob-vpc --query 'Vpcs[0].VpcId' --output text)
APPID=$(aws ec2 describe-instances --filters Name=tag:Name,Values=ob-app Name=instance-state-name,Values=running --query 'Reservations[0].Instances[0].InstanceId' --output text)
[ "$APPID" != None ] || { echo "  ✖ the ob-app server isn't running → lab 0309, Step 2"; exit 1; }
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export ACCOUNT=$ACCOUNT VPC=$VPC
export DBSG=$(aws ec2 describe-security-groups --filters Name=vpc-id,Values="$VPC" Name=group-name,Values=ob-db-sg --query 'SecurityGroups[0].GroupId' --output text)
export APPID=$APPID
export APPIP=$(aws ec2 describe-instances --instance-ids "$APPID" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
export PATH="$HOME/codekerdos/labs/0309:\$PATH"
dbnow() { ssm-run.sh "/opt/ob/dbshell.sh -At -c \"SELECT to_char(now() AT TIME ZONE 'utc', 'YYYY-MM-DD HH24:MI:SS')\"" | tr -d '\r' | sed -n '1s/ /T/; 1s/\$/Z/p'; }
EOF
ok "env.sh: ob-db available, app $APPID; dbnow() prints the database's clock in UTC"
cat > dr-times.md <<'EOF'
# DR drill — ob-db

Restore point (T_GOOD, UTC):      <…>
Mistake (T_BAD, UTC):             <…>
App healthy again (UTC):          <…>
RPO (data at risk):               <…>
RTO (time to recover):            <…>
Products before / after:          <…>
What would make RTO shorter:      <…>
EOF
echo "READY — run: source ~/codekerdos/labs/0310/env.sh"
START_SH
mv ~/codekerdos/labs/0310/start-lab.sh.tmp ~/codekerdos/labs/0310/start-lab.sh && chmod +x ~/codekerdos/labs/0310/start-lab.sh && ~/codekerdos/labs/0310/start-lab.sh
```

</details>

✅ **Checkpoint:** `env.sh: ob-db available, app i-…` and `READY`.

> 🔁 **New terminal?** `source ~/codekerdos/labs/0310/env.sh`. Times in this lab come from the **database's** clock
> (`dbnow`), not your laptop's: WSL clocks can drift by minutes.

---

### ⭐ Step 1 — A Manual Snapshot Before the Sale

```bash
source ~/codekerdos/labs/0310/env.sh && cd ~/codekerdos/labs/0310
aws rds create-db-snapshot --db-instance-identifier ob-db --db-snapshot-identifier ob-db-before-sale \
  --tags Key=Project,Value=orbit-bazaar Key=Lab,Value=0310 --query 'DBSnapshot.[DBSnapshotIdentifier,Status]' --output text
aws rds describe-db-instances --db-instance-identifier ob-db \
  --query 'DBInstances[0].[BackupRetentionPeriod,PreferredBackupWindow,LatestRestorableTime]' --output text
aws rds describe-db-snapshots --db-instance-identifier ob-db --query 'DBSnapshots[].[DBSnapshotIdentifier,SnapshotType,Status]' --output text
```

**🔍 Two kinds of snapshots**

| | Automated (`rds:ob-db-…`) | Manual (`ob-db-before-sale`) |
|---|---|---|
| Taken | Daily, in the backup window, plus logs every 5 min | When you ask |
| Kept | For the retention period (1 day here), deleted with the DB unless you keep them | Until **you** delete it |
| Restores to | Any second in the window (PITR) | Exactly the moment it was taken |
| Use | "Undo the last few hours" | Before risky changes; long-term copies; other Regions |

✅ **Checkpoint:** `ob-db-before-sale creating`; retention `1`, a backup window like `18:00-18:30` (UTC), and a
`LatestRestorableTime` a few minutes ago. The snapshot becomes `available` in a few minutes; carry on.

---

### ⭐ Step 2 — The Sale Starts: New Products

```bash
source ~/codekerdos/labs/0310/env.sh && cd ~/codekerdos/labs/0310
ssm-run.sh "/opt/ob/dbshell.sh -c \"INSERT INTO products VALUES ('OB-1004', 'Bag 9', 1899), ('OB-1005', 'Diya set', 499);\""
curl -s "http://$APPIP/health"; echo
T_GOOD=$(dbnow); echo "export T_GOOD=$T_GOOD" >> env.sh; echo "T_GOOD=$T_GOOD"
sleep 60
```

✅ **Checkpoint:** `INSERT 0 2`, `"products": 5`, and a `T_GOOD` like `2026-12-20T08:41:07Z`. The one-minute wait puts
clear space between the good moment and the mistake.

---

### ⭐ Step 3 — The Mistake

```bash
source ~/codekerdos/labs/0310/env.sh && cd ~/codekerdos/labs/0310
ssm-run.sh "/opt/ob/dbshell.sh -c 'DELETE FROM products;'"
T_BAD=$(dbnow); echo "export T_BAD=$T_BAD" >> env.sh; echo "T_BAD=$T_BAD"
curl -s "http://$APPIP/health"; echo
```

✅ **Checkpoint:** `DELETE 5`, a `T_BAD` about a minute after `T_GOOD`, and `"products": 0`. The shop is empty: the clock
for your **RTO** is running.

> 🔐 In a real incident, **don't touch `ob-db`** now: it's the evidence, and it may hold writes made after the mistake
> that someone will want to recover.

---

### ⭐ Step 4 — Restore to One Second Before the Mistake

RDS can restore up to its **latest restorable time**, which trails "now" by up to 5 minutes. Wait until it has passed
`T_GOOD`, then start the restore with the team's runbook command:

```bash
source ~/codekerdos/labs/0310/env.sh && cd ~/codekerdos/labs/0310
LRT() { aws rds describe-db-instances --db-instance-identifier ob-db --query 'DBInstances[0].LatestRestorableTime' --output text | cut -c1-19; }
until [[ "$(LRT)" > "$(echo "$T_GOOD" | cut -c1-19)" ]]; do echo "latest restorable $(LRT), waiting to pass $T_GOOD…"; sleep 30; done
echo "latest restorable time $(LRT) is after T_GOOD: restoring to $T_GOOD"
aws rds restore-db-instance-to-point-in-time --source-db-instance-identifier ob-db \
  --target-db-instance-identifier ob-db-restored --restore-time "$T_GOOD" \
  --db-subnet-group-name ob-db-subnets --db-instance-class db.t4g.micro --no-publicly-accessible --no-multi-az \
  --tags Key=Name,Value=ob-db-restored Key=Project,Value=orbit-bazaar Key=Lab,Value=0310 \
  --query 'DBInstance.[DBInstanceIdentifier,DBInstanceStatus]' --output text
aws rds wait db-instance-available --db-instance-identifier ob-db-restored
aws rds describe-db-instances --db-instance-identifier ob-db-restored --query 'DBInstances[0].[DBInstanceStatus,Endpoint.Address]' --output text
```

While the restore runs (10–15 minutes), read on:

**🔍 How PITR works**

| Step | What RDS does |
|---|---|
| 1 | Takes the last **daily snapshot** before `T_GOOD` |
| 2 | Creates a **new** instance from it, with the settings you pass |
| 3 | Replays the **transaction logs** up to `T_GOOD`, to the second |
| 4 | Gives it a **new endpoint**: apps must be pointed at it |

| Strategy | RPO | RTO | Cost |
|---|---|---|---|
| Manual snapshots only, nightly | Up to 24 hours | Restore time | Lowest |
| **Automated backups + PITR** (today) | ~seconds to 5 minutes | 10–30 min restore | Included |
| Multi-AZ | 0 for hardware failure (not for a bad `DELETE`!) | ~1 minute failover | ~2× |
| Read replica in another Region | Seconds | Minutes (promote it) | Another full DB |

> Multi-AZ protects against a failed server or AZ, **not** against mistakes: the standby deletes the rows too, in the
> same millisecond. Only backups undo a bad change.

✅ **Checkpoint:** `ob-db-restored creating`, then (after the wait) `available ob-db-restored.xxxx…rds.amazonaws.com`.

---

### ⭐ Step 5 — Point the Shop at the Restored Database

```bash
source ~/codekerdos/labs/0310/env.sh && cd ~/codekerdos/labs/0310
ssm-run.sh "sed -i 's/^DB_ID=.*/DB_ID=ob-db-restored/' /etc/ob-app.env && systemctl restart ob-app && grep DB_ID /etc/ob-app.env"
sleep 5
curl -s --max-time 15 "http://$APPIP/health"; echo
```

The app now looks up `ob-db-restored`'s endpoint and logs in with the same secret (a restore keeps the data, users and
passwords as they were at `T_GOOD`).

✅ **Checkpoint:** `DB_ID=ob-db-restored` and … an error instead of 5 products. The runbook missed something: that's
the Fix-it.

---

### 🚀 Step 6 — A Copy in Another Region  ·  *stretch*

> 🎫 **Ticket OB-3102 · from the CTO:** "What if all of Mumbai is unavailable? Keep the pre-sale snapshot in Singapore too."

```bash
source ~/codekerdos/labs/0310/env.sh && cd ~/codekerdos/labs/0310
aws rds wait db-snapshot-available --db-snapshot-identifier ob-db-before-sale
ARN=$(aws rds describe-db-snapshots --db-snapshot-identifier ob-db-before-sale --query 'DBSnapshots[0].DBSnapshotArn' --output text)
aws rds copy-db-snapshot --region ap-southeast-1 --source-region "$AWS_REGION" \
  --source-db-snapshot-identifier "$ARN" --target-db-snapshot-identifier ob-db-before-sale-dr \
  --kms-key-id alias/aws/rds --copy-tags --query 'DBSnapshot.[DBSnapshotIdentifier,Status]' --output text
aws rds describe-db-snapshots --region ap-southeast-1 --db-snapshot-identifier ob-db-before-sale-dr \
  --query 'DBSnapshots[0].[DBSnapshotIdentifier,Status,PercentProgress]' --output text
```

**🔍 What happened:** the encrypted snapshot is copied to **Singapore** and re-encrypted with that Region's RDS key
(KMS keys never leave their Region). If Mumbai failed, you could restore from it there. AWS Backup (lab 0313) can do such
copies on a schedule.

✅ **Checkpoint:** `ob-db-before-sale-dr pending` (or `copying`/`available`) in `ap-southeast-1`.

---

## 🧪 Fix-it: "The Restored Database Is Unreachable"  ·  ~10 min

> 🎫 **Incident OB-3103:** "The restore finished, the app points at it, and now the shop shows a database timeout
> instead of an empty list. Every minute costs sales."

1. Read the `/health` error. Is the app being **refused** by the database, or not **reaching** it? Which rung?
2. Compare the security groups of the two databases:
   ```bash
   aws rds describe-db-instances --query "DBInstances[?starts_with(DBInstanceIdentifier, 'ob-db')].[DBInstanceIdentifier, join(',', VpcSecurityGroups[].VpcSecurityGroupId)]" --output text
   echo "ob-db-sg is $DBSG"
   ```
   Which group did `ob-db-restored` get, and why? (Look at the runbook command in Step 4.)
3. Fix it, prove the shop shows **5 products** again, and note the time the shop was healthy (`dbnow`).

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. `OperationalError … timeout expired`: the packets never got an answer, so it's **reach / firewall** (rungs 2–3), not
   a password or a missing table.
2. `ob-db-restored` has the VPC's **default** security group, not `ob-db-sg`. A restore creates a **new** instance and
   does **not** copy the source's security groups: if `--vpc-security-group-ids` isn't passed, it gets the default SG,
   which doesn't trust the app's `ob-web-sg`.
3. ```bash
   source ~/codekerdos/labs/0310/env.sh && cd ~/codekerdos/labs/0310
   aws rds modify-db-instance --db-instance-identifier ob-db-restored --vpc-security-group-ids "$DBSG" --apply-immediately \
     --query 'DBInstance.DBInstanceStatus' --output text
   aws rds wait db-instance-available --db-instance-identifier ob-db-restored
   curl -s --max-time 15 "http://$APPIP/health"; echo
   T_OK=$(dbnow); echo "export T_OK=$T_OK" >> env.sh; echo "T_OK=$T_OK"
   ```
   `available` (or `modifying`), then `{"db": "ok", "products": 5, "host": "ob-db-restored.…"}` and the time. Fix the runbook
   too: the restore command needs `--vpc-security-group-ids "$DBSG"`.

</details>

<details>
<summary>✅ <b>Click to view</b> — answer: <code>dr-times.md</code> filled in from your drill (paste the whole block into your terminal, after the fix)</summary>

```bash
source ~/codekerdos/labs/0310/env.sh && cd ~/codekerdos/labs/0310
secs() { python3 -c "from datetime import datetime as d; f='%Y-%m-%dT%H:%M:%SZ'; print(int((d.strptime('$2', f) - d.strptime('$1', f)).total_seconds()))"; }
RPO=$(secs "$T_GOOD" "$T_BAD"); RTO=$(secs "$T_BAD" "$T_OK")
cat > dr-times.md <<EOF
# DR drill — ob-db

Restore point (T_GOOD, UTC):      $T_GOOD
Mistake (T_BAD, UTC):             $T_BAD
App healthy again (UTC):          $T_OK
RPO (data at risk):               $RPO seconds: anything written between the restore point and the mistake would be lost
RTO (time to recover):            $RTO seconds ($((RTO / 60)) min), mostly the restore itself plus fixing the security group
Products before / after:          0 on ob-db after the DELETE, 5 on ob-db-restored
What would make RTO shorter:      a tested runbook (restore with --vpc-security-group-ids), the app config change scripted, and drills like this one
EOF
cat dr-times.md
```

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0310/incident.md <<'EOF'
Symptom: <what the shop showed after the switch>
Cause:   <which security group the restored DB had, and why>
Fix:     <the command, the proof, and the runbook change>
EOF
nano ~/codekerdos/labs/0310/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0310/incident.md <<'EOF'
Symptom: after pointing the app at ob-db-restored, /health showed OperationalError timeout expired instead of the 5 restored products
Cause:   a point-in-time restore creates a new instance and does not copy the source's security groups; the runbook command had no --vpc-security-group-ids, so ob-db-restored got the VPC default SG, which doesn't allow 5432 from ob-web-sg
Fix:     aws rds modify-db-instance --db-instance-identifier ob-db-restored --vpc-security-group-ids <ob-db-sg> --apply-immediately; /health shows db ok, 5 products on ob-db-restored; added --vpc-security-group-ids to the restore runbook
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0310/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Restores are **drilled** on a schedule (monthly or quarterly), timed, and the runbook is fixed after every drill, exactly
  as you just did. An untested backup is a hope, not a backup.
- Apps connect through a **DNS name you control** (a Route 53 record, or RDS Proxy), so a restore means changing one record,
  not every app's config.
- Production keeps backups 7–35 days, copies snapshots to **another Region and another account** (AWS Backup, lab 0313),
  and protects them from deletion (Backup Vault Lock).
- Risky changes (migrations, bulk deletes) start with a **manual snapshot** and run inside a transaction:
  `BEGIN; DELETE …; SELECT count(*) …; COMMIT;` (or `ROLLBACK;`).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0310
cat > ~/codekerdos/labs/0310/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0310 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0310/verify-result.txt for submission.
# Read-only: it only describes your AWS resources and never changes them. Run it BEFORE Cleanup.
# Works on Ubuntu (WSL2 or EC2), macOS and AWS CloudShell.
set -u
LAB=0310; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
R() { a rds describe-db-instances --db-instance-identifier ob-db-restored --query "DBInstances[0].$1"; }
VPC=$(a ec2 describe-vpcs --filters Name=tag:Name,Values=ob-vpc --query 'Vpcs[0].VpcId')
DBSG=$(a ec2 describe-security-groups --filters Name=vpc-id,Values="$VPC" Name=group-name,Values=ob-db-sg --query 'SecurityGroups[0].GroupId')
APPIP=$(a ec2 describe-instances --filters Name=tag:Name,Values=ob-app Name=instance-state-name,Values=running --query 'Reservations[0].Instances[0].PublicIpAddress')
F="$DIR/dr-times.md"
c_snap()     { [ "$(a rds describe-db-snapshots --db-snapshot-identifier ob-db-before-sale --query 'DBSnapshots[0].[Status,SnapshotType]' | tr '\t' ' ')" = "available manual" ]; }
c_restored() { [ "$(R "join(',', [DBInstanceStatus, to_string(PubliclyAccessible), to_string(StorageEncrypted), DBSubnetGroup.DBSubnetGroupName])")" = "available,false,true,ob-db-subnets" ]; }
c_sg()       { [ "$(R 'VpcSecurityGroups[].VpcSecurityGroupId' | tr '\t' ' ')" = "$DBSG" ]; }
c_app()      { local h; h=$(curl -fsS --max-time 15 "http://$APPIP/health") && printf '%s' "$h" | grep -q '"db": "ok"' \
               && printf '%s' "$h" | grep -q '"products": 5' && printf '%s' "$h" | grep -q '"host": "ob-db-restored\.'; }
c_evidence() { [ "$(a rds describe-db-instances --db-instance-identifier ob-db --query 'DBInstances[0].DBInstanceStatus')" = available ]; }
c_times()    { filled "$F" && grep -qE '^RPO \(data at risk\): +[0-9]+' "$F" && grep -qE '^RTO \(time to recover\): +[0-9]+' "$F" \
               && [ "$(grep -cE '^(Restore point|Mistake|App healthy).*: +20[0-9]{2}-[0-9]{2}-[0-9]{2}T' "$F")" -eq 3 ]; }
c_incident() { incident "$DIR/incident.md"; }
c_drcopy()   { aws rds describe-db-snapshots --region ap-southeast-1 --db-snapshot-identifier ob-db-before-sale-dr --query 'DBSnapshots[0].Status' --output text 2>/dev/null | grep -qE 'available|pending|copying|creating'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · account: …${ACCOUNT: -4} · $AWS_REGION"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Manual snapshot ob-db-before-sale available"       "Step 1 (it takes a few minutes)" c_snap
check 15 core    "ob-db-restored: available, private, encrypted"     "Step 4: restore-db-instance-to-point-in-time" c_restored
check 15 core    "ob-db-restored uses ob-db-sg"                      "Fix-it: modify-db-instance --vpc-security-group-ids" c_sg
check 20 core    "The shop shows 5 products from ob-db-restored"     "Step 5 and the Fix-it" c_app
check 10 core    "ob-db kept as evidence"                            "Don't delete ob-db before verify" c_evidence
check 15 core    "dr-times.md: times, RPO and RTO"                   "The dr-times answer block" c_times
check 15 core    "incident.md has Symptom, Cause and Fix"            "Fix-it: fill in all three lines" c_incident
check 5  stretch "Snapshot copy in ap-southeast-1"                   "Step 6" c_drcopy
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0310/verify.sh.tmp ~/codekerdos/labs/0310/verify.sh && chmod +x ~/codekerdos/labs/0310/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0310/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0310/verify.sh
```

| Check | Points |
|---|---|
| Snapshot and restored instance | 25 |
| Security group fixed, shop restored | 35 |
| Original kept | 10 |
| `dr-times.md` and `incident.md` | 30 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0310/verify-result.txt`
2. `dr-times.md` and `incident.md` from `~/codekerdos/labs/0310`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `dbnow` prints nothing | `ssm-run.sh` not on the `PATH`, or the app server isn't Online | `source ~/codekerdos/labs/0310/env.sh`; check 0309's app is running |
| `InvalidRestoreFault … restore time … not in the range` | `T_GOOD` is later than the latest restorable time, or empty | The `until` loop waits for it; `echo $T_GOOD` must print a time |
| `DBInstanceAlreadyExists: ob-db-restored` | You started the restore twice | Fine: `aws rds wait db-instance-available --db-instance-identifier ob-db-restored` |
| `Waiter DBInstanceAvailable failed: Max attempts exceeded` | Restores can take longer than the waiter's 30 minutes | Run the `wait` line again |
| `/health` still shows `ob-db` as host | The app wasn't restarted, or the `sed` didn't match | `ssm-run.sh "grep DB_ID /etc/ob-app.env; systemctl restart ob-app"` |
| Step 6: `KMSKeyNotAccessibleFault` / `InvalidParameter … KmsKeyId` | Encrypted copies across Regions need a key **in the destination** | Keep `--kms-key-id alias/aws/rds` and `--region ap-southeast-1` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`. This removes **everything from Session 13** (the app server, its role, both databases,
the snapshots, the subnet group). Databases use credits every hour: don't skip it. **Keep** `ob-vpc`, `ob-web-sg` and
`ob-db-sg` for the next labs.

```bash
source ~/codekerdos/labs/0310/env.sh
aws ec2 terminate-instances --instance-ids "$APPID" --query 'TerminatingInstances[0].CurrentState.Name' --output text
aws rds modify-db-instance --db-instance-identifier ob-db --no-deletion-protection --apply-immediately --query 'DBInstance.DBInstanceIdentifier' --output text
aws rds wait db-instance-available --db-instance-identifier ob-db
aws rds delete-db-instance --db-instance-identifier ob-db --skip-final-snapshot --delete-automated-backups --query 'DBInstance.DBInstanceStatus' --output text
aws rds delete-db-instance --db-instance-identifier ob-db-restored --skip-final-snapshot --delete-automated-backups --query 'DBInstance.DBInstanceStatus' --output text
aws rds delete-db-snapshot --db-snapshot-identifier ob-db-before-sale --query 'DBSnapshot.Status' --output text
aws rds delete-db-snapshot --region ap-southeast-1 --db-snapshot-identifier ob-db-before-sale-dr --query 'DBSnapshot.Status' --output text 2>/dev/null
aws ec2 wait instance-terminated --instance-ids "$APPID"
aws iam remove-role-from-instance-profile --instance-profile-name ob-app-profile --role-name ob-app-role
aws iam delete-instance-profile --instance-profile-name ob-app-profile
aws iam delete-role-policy --role-name ob-app-role --policy-name ob-app-db-access
aws iam detach-role-policy --role-name ob-app-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name ob-app-role
aws rds wait db-instance-deleted --db-instance-identifier ob-db
aws rds wait db-instance-deleted --db-instance-identifier ob-db-restored
aws rds delete-db-subnet-group --db-subnet-group-name ob-db-subnets
aws rds describe-db-instances --query 'length(DBInstances)'
```

The last line prints `0` (deleting a database takes a few minutes; the waits handle it). The managed secret is deleted
together with `ob-db`. The Singapore line is silent if you skipped Step 6.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- **Automated backups** = daily snapshot + logs → **PITR** to any second in the retention window.
- A restore always creates a **new instance with a new endpoint**; the damaged original stays (evidence).
- Restores don't copy security groups (or other settings you don't pass): **`--vpc-security-group-ids`**, subnet group,
  class, public access must be in the runbook.
- **RPO** = data you can lose (restore point → failure). **RTO** = downtime (failure → working).
- Multi-AZ survives hardware failure, not human error. Only backups undo a bad change.
- Test restores regularly, time them, and fix the runbook every time.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Restoring from a **snapshot** (`restore-db-instance-from-db-snapshot`): same idea, fixed moment
- Cross-Region **automated backup replication** and cross-Region read replicas
- Aurora **Backtrack** (rewind in place, no new instance)
- Exporting snapshots to S3 (Parquet) for analytics
- Blue/green deployments for RDS upgrades

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Introduction to backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html)
- [Restoring a DB instance to a specified time](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html)
- [Creating a DB snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CreateSnapshot.html) · [Copying a DB snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CopySnapshot.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 14 — [0311 — CloudWatch: Metrics, Logs, Alarms and a Dashboard](../session-14-cloudwatch-cloudtrail/0311-cloudwatch-monitoring.md)
