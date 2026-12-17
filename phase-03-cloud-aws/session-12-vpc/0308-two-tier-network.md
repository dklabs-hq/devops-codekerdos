# 0308 — A Two-Tier Network: Public Web, Private Data

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 12 · VPC | ⭐ Core 45 min · 🚀 Stretch 15 min | 🟡 Credits: three `t3.micro` for about 1.5 hours ≈ US$0.08 of credits | Amazon VPC, security groups, network ACLs, EC2, Systems Manager |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

The classic cloud architecture is **two tiers**: a **web tier** the internet can reach, and a **data tier** only
the web tier can reach. Today you build it inside `ob-vpc`: web servers in a **public** subnet, a stand-in database
in a **private** subnet with no public address, and **security groups chained** so the database accepts
connections from web servers only. In lab 0309 a real RDS database takes the stand-in's place.

| Tier | Subnet | Security group | Reachable from |
|---|---|---|---|
| **Web** | `ob-public-a` (public) | `ob-web-sg`: port 80 from `0.0.0.0/0` | The internet |
| **Data** | `ob-private-a` (private) | `ob-db-sg`: port 5432 **from `ob-web-sg`** | Web servers only |

> 💡 **Analogy:** a restaurant. The **dining room** (web tier) has a door to the street. The **kitchen** (data
> tier) has no street door at all, and the kitchen's rule is "orders only from waiters wearing the waiter
> badge" (the security group reference), not "orders from table 12" (an IP address). New waiters get the badge
> and can order at once.

![Two tiers in ob-vpc: the internet reaches ob-web-1 in public subnet 10.30.1.0/24 on port 80 through ob-web-sg; ob-web-1 reaches the database stand-in in private subnet 10.30.11.0/24 on port 5432 because ob-db-sg allows 5432 from ob-web-sg; the database has no public IP and the internet has no route to it](images/0308-two-tier.svg)

### Your scenario

> 🎫 **Ticket OB-3081 · from the security lead:** "The database must be reachable **only** by the web servers:
> not from the internet, not from other servers in the VPC, not on any port except PostgreSQL's 5432. And it must
> keep working when we add web servers."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Place each tier in the right subnet type and explain why
- Chain security groups (web → data) and test every allowed and blocked path
- Prove a private instance has no internet path in or out
- Change a running instance's security groups
- Explain network ACLs (stateless, subnet-level) vs security groups (stateful, instance-level)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0307](0307-vpc-from-scratch.md) done | `ob-vpc` exists: `aws ec2 describe-vpcs --filters Name=tag:Name,Values=ob-vpc --query 'Vpcs[0].VpcId' --output text` prints a `vpc-…` (if `None`: run 0307's `build-vpc.sh`) |
| [0304](../session-10-ec2-security-groups/0304-security-groups-cloud-ladder.md) done | You've used `ssm-run.sh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0308
cat > ~/codekerdos/labs/0308/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0308 — Start here. Finds ob-vpc, writes env.sh, both user data scripts, the instance role
# (Systems Manager only) and ssm-run.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0308"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "signed in: account …${ACCOUNT: -4} as $(aws sts get-caller-identity --query Arn --output text | sed 's#.*:##'), region $AWS_REGION"
f() { aws ec2 "describe-$1" --filters "Name=tag:Name,Values=$2" --query "$3" --output text; }
VPC=$(f vpcs ob-vpc 'Vpcs[0].VpcId')
[ "$VPC" != None ] || { echo "  ✖ ob-vpc not found → run lab 0307's build-vpc.sh first"; exit 1; }
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export ACCOUNT=$ACCOUNT VPC=$VPC
export PUBA=$(f subnets ob-public-a 'Subnets[0].SubnetId') PUBB=$(f subnets ob-public-b 'Subnets[0].SubnetId')
export PRIVA=$(f subnets ob-private-a 'Subnets[0].SubnetId') PRIVB=$(f subnets ob-private-b 'Subnets[0].SubnetId')
export AMI=resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id
export PATH="$W:\$PATH"
EOF
ok "env.sh: ob-vpc $VPC and its four subnets"

if ! aws iam get-instance-profile --instance-profile-name ob-tier-profile >/dev/null 2>&1; then
  aws iam create-role --role-name ob-tier-role --tags Key=Project,Value=orbit-bazaar Key=Lab,Value=0308 \
    --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}' >/dev/null
  aws iam attach-role-policy --role-name ob-tier-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
  aws iam create-instance-profile --instance-profile-name ob-tier-profile >/dev/null
  aws iam add-role-to-instance-profile --instance-profile-name ob-tier-profile --role-name ob-tier-role
  sleep 10
fi
ok "instance profile ob-tier-profile"

cat > userdata-web.sh <<'UD'
#!/bin/bash
set -euxo pipefail
apt-get update -y && apt-get install -y nginx
printf '<!DOCTYPE html><html><head><meta charset="utf-8"><title>Orbit Bazaar</title></head><body><h1>🛒 Orbit Bazaar web tier</h1></body></html>\n' > /var/www/html/index.html
systemctl enable --now nginx
UD
cat > userdata-db.sh <<'UD'
#!/bin/bash
# A stand-in for the database: answers on port 5432 with one line of text. No internet needed:
# Python 3 is already on the Ubuntu image. Lab 0309 replaces it with real PostgreSQL on RDS.
set -euxo pipefail
mkdir -p /srv/db && echo "orbit-db stand-in: PostgreSQL would answer here" > /srv/db/index.html
cat > /etc/systemd/system/db-standin.service <<'EOF'
[Unit]
Description=Orbit Bazaar database stand-in on port 5432
After=network-online.target
[Service]
ExecStart=/usr/bin/python3 -m http.server 5432 --directory /srv/db
Restart=always
[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload && systemctl enable --now db-standin
UD

cat > ssm-run.sh <<'EOF_SH'
#!/usr/bin/env bash
# ssm-run.sh "<command>" [instance-name]  — runs a shell command on a server through Systems Manager
# Run Command (as root, no SSH) and prints its output. Exit: the command's exit code.
set -euo pipefail
CMD=${1:?Usage: ssm-run.sh "<command>" [instance-name]}; NAME=${2:-ob-web-1}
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
ok "userdata-web.sh, userdata-db.sh, ssm-run.sh"
echo "READY — run: source ~/codekerdos/labs/0308/env.sh"
START_SH
mv ~/codekerdos/labs/0308/start-lab.sh.tmp ~/codekerdos/labs/0308/start-lab.sh && chmod +x ~/codekerdos/labs/0308/start-lab.sh && ~/codekerdos/labs/0308/start-lab.sh
```

</details>

✅ **Checkpoint:** `env.sh: ob-vpc vpc-… and its four subnets`, `READY`.

> 🔁 **New terminal?** `source ~/codekerdos/labs/0308/env.sh`.

---

### ⭐ Step 1 — Two Security Groups, Chained

```bash
source ~/codekerdos/labs/0308/env.sh && cd ~/codekerdos/labs/0308
T='{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0308}'
WEBSG=$(aws ec2 create-security-group --group-name ob-web-sg --description "Orbit Bazaar web tier: HTTP from the internet" \
  --vpc-id "$VPC" --tag-specifications "ResourceType=security-group,Tags=[{Key=Name,Value=ob-web-sg},$T]" --query GroupId --output text)
DBSG=$(aws ec2 create-security-group --group-name ob-db-sg --description "Orbit Bazaar data tier: PostgreSQL from the web tier only" \
  --vpc-id "$VPC" --tag-specifications "ResourceType=security-group,Tags=[{Key=Name,Value=ob-db-sg},$T]" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$WEBSG" --protocol tcp --port 80 --cidr 0.0.0.0/0 --query Return
aws ec2 authorize-security-group-ingress --group-id "$DBSG" --protocol tcp --port 5432 --source-group "$WEBSG" --query Return
echo "export WEBSG=$WEBSG DBSG=$DBSG" >> env.sh
aws ec2 describe-security-group-rules --filters Name=group-id,Values="$WEBSG","$DBSG" \
  --query 'SecurityGroupRules[?!IsEgress].[GroupId,FromPort,CidrIpv4,ReferencedGroupInfo.GroupId]' --output table
```

✅ **Checkpoint:** two rules: `ob-web-sg 80 0.0.0.0/0 None` and `ob-db-sg 5432 None <ob-web-sg's ID>`. These two
security groups **stay** after this lab: RDS uses `ob-db-sg` in lab 0309.

---

### ⭐ Step 2 — The Data Tier: Private, No Public Address

```bash
DBID=$(aws ec2 run-instances --image-id "$AMI" --instance-type t3.micro --subnet-id "$PRIVA" --security-group-ids "$DBSG" \
  --user-data file://userdata-db.sh --metadata-options HttpTokens=required \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=ob-db-standin},$T]" \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-running --instance-ids "$DBID"
DBIP=$(aws ec2 describe-instances --instance-ids "$DBID" --query 'Reservations[0].Instances[0].PrivateIpAddress' --output text)
echo "export DBID=$DBID DBIP=$DBIP" >> env.sh
aws ec2 describe-instances --instance-ids "$DBID" --query 'Reservations[0].Instances[0].[SubnetId,PrivateIpAddress,PublicIpAddress]' --output text
```

**🔍 What you see:** the private subnet ID, a private IP `10.30.11.x`, and **`None`** for the public IP: the subnet
doesn't hand them out, and its route table has no way to the internet anyway. The user data needs no internet:
Python is already on the image.

✅ **Checkpoint:** `subnet-… 10.30.11.x None`.

---

### ⭐ Step 3 — The Web Tier: Public

```bash
WEBID=$(aws ec2 run-instances --image-id "$AMI" --instance-type t3.micro --subnet-id "$PUBA" --security-group-ids "$WEBSG" \
  --iam-instance-profile Name=ob-tier-profile --user-data file://userdata-web.sh --metadata-options HttpTokens=required \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=ob-web-1},$T]" \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-running --instance-ids "$WEBID"
WEBIP=$(aws ec2 describe-instances --instance-ids "$WEBID" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "export WEBID=$WEBID WEBIP=$WEBIP" >> env.sh
until curl -s --max-time 3 "http://$WEBIP" | grep -q 'web tier'; do echo "waiting for cloud-init…"; sleep 15; done
curl -s "http://$WEBIP" | grep -o '<h1>.*</h1>'
```

✅ **Checkpoint:** `<h1>🛒 Orbit Bazaar web tier</h1>`.

---

### ⭐ Step 4 — Test Every Path (Allowed and Blocked)

Give Systems Manager a minute to see `ob-web-1`, then test from the web server and from your laptop:

```bash
source ~/codekerdos/labs/0308/env.sh && cd ~/codekerdos/labs/0308
until [ "$(aws ssm describe-instance-information --filters Key=InstanceIds,Values="$WEBID" --query 'InstanceInformationList[0].PingStatus' --output text)" = Online ]; do echo "waiting for SSM…"; sleep 10; done
ssm-run.sh "curl -s --max-time 5 http://$DBIP:5432/"
ssm-run.sh "nc -zv -w 5 $DBIP 22 2>&1 || echo BLOCKED"
curl -s -o /dev/null -w 'laptop → web: %{http_code}\n' --max-time 5 "http://$WEBIP"
aws ec2 describe-instances --instance-ids "$DBID" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text
```

**🔍 The four paths**

| Path | Result | Because |
|---|---|---|
| Web → DB `:5432` | ✅ `orbit-db stand-in…` | `ob-db-sg` allows 5432 from anything wearing `ob-web-sg` |
| Web → DB `:22` | ❌ timeout, `BLOCKED` | No rule for 22; SGs drop everything not allowed |
| Laptop → Web `:80` | ✅ `200` | Public subnet, public IP, `ob-web-sg` |
| Laptop → DB | ❌ impossible | No public IP, and the private route table has no internet route |

Record the results:

```bash
cat > ~/codekerdos/labs/0308/tier-tests.txt <<'EOF'
web -> db:5432:   <OK or BLOCKED, with the evidence>
web -> db:22:     <…>
laptop -> web:80: <…>
laptop -> db:     <…>
EOF
nano ~/codekerdos/labs/0308/tier-tests.txt
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>tier-tests.txt</code></summary>

```bash
cat > ~/codekerdos/labs/0308/tier-tests.txt <<'EOF'
web -> db:5432:   OK (curl from ob-web-1 printed "orbit-db stand-in: PostgreSQL would answer here")
web -> db:22:     BLOCKED (nc timed out: ob-db-sg has no rule for port 22)
laptop -> web:80: OK (HTTP 200 from the web tier's public IP)
laptop -> db:     BLOCKED (no public IP: None; the private route table has no internet route)
EOF
cat ~/codekerdos/labs/0308/tier-tests.txt
```

</details>

✅ **Checkpoint:** the stand-in's line, `BLOCKED`, `laptop → web: 200`, `None`; `tier-tests.txt` filled in.

---

### ⭐ Step 5 — The Other Firewall: Network ACLs

```bash
source ~/codekerdos/labs/0308/env.sh
aws ec2 describe-network-acls --filters Name=vpc-id,Values="$VPC" Name=default,Values=true \
  --query 'NetworkAcls[0].Entries[].[Egress,RuleNumber,Protocol,CidrBlock,RuleAction]' --output table
```

**🔍 Network ACLs vs security groups**

| | Network ACL | Security group |
|---|---|---|
| Protects | A whole **subnet** | One instance's network interface |
| Rules | Numbered, **allow and deny**, lowest number first, then `*` deny | Allow only |
| State | **Stateless**: replies need their own rule (ephemeral ports `1024–65535`) | **Stateful** |
| Default | VPC's default ACL: rule `100` allows all, `*` denies the rest | Default SG: only members talk to each other |
| Used for | Coarse guard rails: block a bad IP range for a subnet | The everyday firewall |

✅ **Checkpoint:** four rows: `False 100 -1 0.0.0.0/0 allow`, `False 32767 … deny`, and the same for `True`
(egress). Protocol `-1` means all.

---

### 🚀 Step 6 — Stateless in Action: a Custom ACL  ·  *stretch*

> 🎫 **Ticket OB-3082 · from security:** "Add a subnet-level guard on the private subnet: only PostgreSQL from
> inside the VPC."

```bash
source ~/codekerdos/labs/0308/env.sh && cd ~/codekerdos/labs/0308
NACL=$(aws ec2 create-network-acl --vpc-id "$VPC" \
  --tag-specifications 'ResourceType=network-acl,Tags=[{Key=Name,Value=ob-private-nacl},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0308}]' \
  --query NetworkAcl.NetworkAclId --output text)
echo "export NACL=$NACL" >> env.sh
aws ec2 create-network-acl-entry --network-acl-id "$NACL" --ingress --rule-number 100 --protocol 6 \
  --port-range From=5432,To=5432 --cidr-block 10.30.0.0/16 --rule-action allow
OLD=$(aws ec2 describe-network-acls --filters Name=association.subnet-id,Values="$PRIVA" \
  --query "NetworkAcls[0].Associations[?SubnetId=='$PRIVA'].NetworkAclAssociationId | [0]" --output text)
aws ec2 replace-network-acl-association --association-id "$OLD" --network-acl-id "$NACL" --query NewAssociationId --output text
echo "inbound only:      $(ssm-run.sh "curl -s --max-time 5 http://$DBIP:5432/ || echo TIMEOUT" | tail -1)" | tee nacl-test.txt
aws ec2 create-network-acl-entry --network-acl-id "$NACL" --egress --rule-number 100 --protocol 6 \
  --port-range From=1024,To=65535 --cidr-block 10.30.0.0/16 --rule-action allow
sleep 5
echo "with return rule:  $(ssm-run.sh "curl -s --max-time 5 http://$DBIP:5432/ || echo TIMEOUT" | tail -1)" | tee -a nacl-test.txt
```

**🔍 What happened:** with only the inbound rule, the request **reached** the database, but its **reply** (from port
5432 to the web server's random ephemeral port) hit the ACL's outbound `*` deny: `TIMEOUT`. The outbound rule for
ports `1024–65535` lets replies out. Security groups never need that: they're stateful.

✅ **Checkpoint:** `nacl-test.txt`: `inbound only: TIMEOUT`, then `with return rule: orbit-db stand-in…`.

---

## 🧪 Fix-it: "The Second Web Server Can't Reach the Database"  ·  ~10 min

> 🎫 **Incident OB-3083:** "For the sale we added `ob-web-2`, same image, same subnet. Its database checks time out,
> and the load-balancer health check can't reach it either. `ob-web-1` is fine."

Replay how the teammate launched it:

```bash
source ~/codekerdos/labs/0308/env.sh && cd ~/codekerdos/labs/0308
WEB2=$(aws ec2 run-instances --image-id "$AMI" --instance-type t3.micro --subnet-id "$PUBA" \
  --iam-instance-profile Name=ob-tier-profile --user-data file://userdata-web.sh --metadata-options HttpTokens=required \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=ob-web-2},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0308}]" \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-running --instance-ids "$WEB2"
WEB2IP=$(aws ec2 describe-instances --instance-ids "$WEB2" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "export WEB2=$WEB2 WEB2IP=$WEB2IP" >> env.sh
until [ "$(aws ssm describe-instance-information --filters Key=InstanceIds,Values="$WEB2" --query 'InstanceInformationList[0].PingStatus' --output text)" = Online ]; do echo "waiting for SSM…"; sleep 10; done
ssm-run.sh "curl -s --max-time 5 http://$DBIP:5432/ || echo TIMEOUT" ob-web-2
curl -s -o /dev/null -w 'laptop → web-2: %{http_code}\n' --max-time 5 "http://$WEB2IP" || true
```

1. Both checks fail with a **timeout**, not a refusal. Which rung does that point to?
2. Compare the security groups of `ob-web-1` and `ob-web-2` with the command below. What did the launch command
   forget, and what did the instance get instead?
   ```bash
   aws ec2 describe-instances --filters Name=tag:Name,Values=ob-web-1,ob-web-2 Name=instance-state-name,Values=running \
     --query "Reservations[].Instances[].[Tags[?Key=='Name']|[0].Value, join(',', SecurityGroups[].GroupName)]" --output text
   ```
3. Fix it **without** relaunching, and prove both paths work.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. Timeouts mean packets are dropped on the way: **rungs 2–3**, reach or firewall. The process is fine (same image as
   `ob-web-1`).
2. `ob-web-1 ob-web-sg`, `ob-web-2 default`. The launch had no `--security-group-ids`, so the instance got the VPC's
   **default** security group. `ob-db-sg` only trusts instances **wearing `ob-web-sg`**, and the default SG doesn't
   allow port 80 from the internet either.
3. Unlike user data, security groups can be changed on a running instance:

```bash
source ~/codekerdos/labs/0308/env.sh
aws ec2 modify-instance-attribute --instance-id "$WEB2" --groups "$WEBSG"
aws ec2 describe-instances --instance-ids "$WEB2" --query 'Reservations[0].Instances[0].SecurityGroups[].GroupName' --output text
ssm-run.sh "curl -s --max-time 5 http://$DBIP:5432/ || echo TIMEOUT" ob-web-2
until curl -s --max-time 3 "http://$WEB2IP" | grep -q 'web tier'; do sleep 10; done
curl -s -o /dev/null -w 'laptop → web-2: %{http_code}\n' "http://$WEB2IP"
```

`ob-web-sg`; the stand-in's line; `laptop → web-2: 200`. (`--groups` **replaces** the instance's list of security
groups: list every group it should keep.)

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0308/incident.md <<'EOF'
Symptom: <what timed out, and what still worked>
Cause:   <which security group ob-web-2 had, and why that matters to ob-db-sg>
Fix:     <the command, and the proof>
EOF
nano ~/codekerdos/labs/0308/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0308/incident.md <<'EOF'
Symptom: ob-web-2 timed out connecting to the database on 5432, and HTTP from the internet to ob-web-2 timed out too; ob-web-1 worked
Cause:   ob-web-2 was launched without --security-group-ids, so it got the VPC's default security group; ob-db-sg only allows 5432 from instances wearing ob-web-sg, and the default SG doesn't allow port 80
Fix:     aws ec2 modify-instance-attribute --instance-id <ob-web-2> --groups <ob-web-sg>; from ob-web-2 the database answers and the laptop gets HTTP 200
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0308/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Web servers usually sit in private subnets too, behind a public **Application Load Balancer**; the chain becomes
  internet → `alb-sg` → `web-sg` → `db-sg`.
- Launch templates (and Terraform) pin the security groups, so nobody launches a server "by hand" with the default SG.
  Many teams strip all rules from the default SG so mistakes fail closed.
- Network ACLs are left mostly at the default and used for rare, broad blocks; security groups do the real work.
- **VPC Flow Logs** show every `ACCEPT` and `REJECT`, which turns "it times out" into evidence.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0308
cat > ~/codekerdos/labs/0308/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0308 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0308/verify-result.txt for submission.
# Read-only: it only describes your AWS resources and never changes them. Run it BEFORE Cleanup.
# Works on Ubuntu (WSL2 or EC2), macOS and AWS CloudShell.
set -u
LAB=0308; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
VPC=$(a ec2 describe-vpcs --filters Name=tag:Name,Values=ob-vpc --query 'Vpcs[0].VpcId')
sgid() { a ec2 describe-security-groups --filters Name=vpc-id,Values="$VPC" Name=group-name,Values="$1" --query 'SecurityGroups[0].GroupId'; }
WEBSG=$(sgid ob-web-sg); DBSG=$(sgid ob-db-sg)
rules() { a ec2 describe-security-group-rules --filters Name=group-id,Values="$1" --query 'SecurityGroupRules[?!IsEgress].[FromPort,ToPort,CidrIpv4,ReferencedGroupInfo.GroupId]'; }
inst()  { a ec2 describe-instances --filters Name=tag:Name,Values="$1" Name=instance-state-name,Values=running --query "Reservations[0].Instances[0].$2"; }
subname() { a ec2 describe-subnets --subnet-ids "$1" --query 'Subnets[0].Tags[?Key==`Name`]|[0].Value'; }
c_websg()    { local r; r=$(rules "$WEBSG"); [ "$(printf '%s\n' "$r" | grep -c .)" -eq 1 ] && printf '%s\n' "$r" | grep -qE '^80[[:space:]]+80[[:space:]]+0\.0\.0\.0/0'; }
c_dbsg()     { local r; r=$(rules "$DBSG"); [ "$(printf '%s\n' "$r" | grep -c .)" -eq 1 ] && printf '%s\n' "$r" | grep -qE "^5432[[:space:]]+5432[[:space:]]+None[[:space:]]+$WEBSG$"; }
c_db()       { [ "$(inst ob-db-standin PublicIpAddress)" = None ] && subname "$(inst ob-db-standin SubnetId)" | grep -q '^ob-private-' \
               && [ "$(inst ob-db-standin 'SecurityGroups[0].GroupId')" = "$DBSG" ]; }
c_web()      { local ip; ip=$(inst ob-web-1 PublicIpAddress); subname "$(inst ob-web-1 SubnetId)" | grep -q '^ob-public-' && curl -fsS --max-time 5 "http://$ip" | grep -q 'web tier'; }
c_tests()    { local F="$DIR/tier-tests.txt"; filled "$F" && grep -qE '^web -> db:5432: +OK' "$F" && grep -qE '^web -> db:22: +BLOCKED' "$F" \
               && grep -qE '^laptop -> web:80: +OK' "$F" && grep -qE '^laptop -> db: +BLOCKED' "$F"; }
c_web2()     { local ip; [ "$(inst ob-web-2 'SecurityGroups[].GroupName' | tr '\t' ' ')" = ob-web-sg ] && ip=$(inst ob-web-2 PublicIpAddress) && curl -fsS --max-time 5 "http://$ip" | grep -q 'web tier'; }
c_hygiene()  { [ "$(inst ob-web-1 MetadataOptions.HttpTokens)" = required ] && [ "$(inst ob-db-standin MetadataOptions.HttpTokens)" = required ] \
               && inst ob-web-1 IamInstanceProfile.Arn | grep -q 'ob-tier-profile$'; }
c_incident() { incident "$DIR/incident.md"; }
c_nacl()     { grep -q '^inbound only: *TIMEOUT' "$DIR/nacl-test.txt" && grep -q '^with return rule: *orbit-db' "$DIR/nacl-test.txt"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · account: …${ACCOUNT: -4} · $AWS_REGION"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "ob-web-sg: only port 80 from all"                  "Step 1" c_websg
check 15 core    "ob-db-sg: only 5432 from ob-web-sg"                "Step 1: --source-group" c_dbsg
check 10 core    "DB stand-in: private subnet, no public IP, db SG"  "Step 2" c_db
check 10 core    "ob-web-1: public subnet, serves the page"          "Step 3" c_web
check 15 core    "tier-tests.txt: four paths tested"                 "Step 4" c_tests
check 15 core    "ob-web-2 wears ob-web-sg and answers"              "Fix-it: modify-instance-attribute --groups" c_web2
check 10 core    "IMDSv2 on both tiers; web has ob-tier-profile"     "Steps 2–3: run-instances options" c_hygiene
check 15 core    "incident.md has Symptom, Cause and Fix"            "Fix-it: fill in all three lines" c_incident
check 5  stretch "nacl-test.txt shows stateless ACL behaviour"       "Step 6" c_nacl
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0308/verify.sh.tmp ~/codekerdos/labs/0308/verify.sh && chmod +x ~/codekerdos/labs/0308/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0308/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0308/verify.sh
```

| Check | Points |
|---|---|
| Security groups | 25 |
| Instances in the right tiers, hygiene | 30 |
| `tier-tests.txt` | 15 |
| Fix-it and `incident.md` | 30 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0308/verify-result.txt`
2. `tier-tests.txt` and `incident.md` from `~/codekerdos/labs/0308`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `ob-vpc not found` | Lab 0307's network is gone | Run 0307's `build-vpc.sh` answer block, then Step 0 again |
| `InvalidGroup.Duplicate` for `ob-web-sg` | It exists in `ob-vpc` from an earlier try | `WEBSG=$(aws ec2 describe-security-groups --filters Name=vpc-id,Values=$VPC Name=group-name,Values=ob-web-sg --query 'SecurityGroups[0].GroupId' --output text)`, same for `ob-db-sg`; add both to `env.sh` |
| Web → DB `:5432` times out from `ob-web-1` | `ob-db-sg` rule missing or pointing at another SG | `describe-security-group-rules` for `$DBSG` |
| Web → DB says `Connection refused` | The stand-in service isn't up yet | Wait a minute after launch; it starts at boot |
| `ssm-run.sh` waits forever / `InvalidInstanceId` | Agent not registered yet | The `until … Online` line waits for it |
| `waiting for cloud-init…` never ends | No public IP or no route (0307's Fix-it) | `describe-instances … PublicIpAddress`; `ob-public-a` must use `ob-public-rt` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`. Remove the three servers, the instance role and the stretch ACL. **Keep** `ob-web-sg`
and `ob-db-sg`: lab 0309 uses them.

```bash
source ~/codekerdos/labs/0308/env.sh
IDS=$(aws ec2 describe-instances --filters Name=tag:Lab,Values=0308 Name=instance-state-name,Values=pending,running,stopping,stopped --query 'Reservations[].Instances[].InstanceId' --output text)
echo "terminating: $IDS"
aws ec2 terminate-instances --instance-ids $IDS --query 'TerminatingInstances[].CurrentState.Name' --output text
aws ec2 wait instance-terminated --instance-ids $IDS
aws iam remove-role-from-instance-profile --instance-profile-name ob-tier-profile --role-name ob-tier-role
aws iam delete-instance-profile --instance-profile-name ob-tier-profile
aws iam detach-role-policy --role-name ob-tier-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name ob-tier-role
aws ec2 describe-security-groups --filters Name=vpc-id,Values="$VPC" Name=group-name,Values=ob-web-sg,ob-db-sg --query 'SecurityGroups[].GroupName' --output text
```

The last line prints `ob-web-sg ob-db-sg` (or the other way round). **Only if you did Step 6**, put `ob-private-a` back
on the default ACL and delete the custom one:

```bash
source ~/codekerdos/labs/0308/env.sh
DEFAULT=$(aws ec2 describe-network-acls --filters Name=vpc-id,Values="$VPC" Name=default,Values=true --query 'NetworkAcls[0].NetworkAclId' --output text)
CUR=$(aws ec2 describe-network-acls --filters Name=association.subnet-id,Values="$PRIVA" --query "NetworkAcls[0].Associations[?SubnetId=='$PRIVA'].NetworkAclAssociationId | [0]" --output text)
aws ec2 replace-network-acl-association --association-id "$CUR" --network-acl-id "$DEFAULT" --query NewAssociationId --output text
aws ec2 delete-network-acl --network-acl-id "$NACL"
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Two tiers: **web in public subnets**, **data in private subnets** with no public IP and no internet route.
- Chain security groups: the data SG allows its port **from the web SG**, not from IP ranges. Scales with no changes.
- Test allowed **and** blocked paths; write the evidence down.
- An instance launched without `--security-group-ids` gets the VPC's **default** SG. SGs can be changed on running
  instances (`--groups` replaces the list).
- Network ACLs: subnet-level, numbered, allow/deny, **stateless** (return traffic needs ephemeral ports).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Application Load Balancers and target groups (the usual front door of the web tier)
- NAT gateways for outbound internet from private subnets
- **VPC Flow Logs** to CloudWatch Logs or S3
- Bastion hosts (replaced by Session Manager in modern setups)
- Three-tier designs with a separate private app tier

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Security group rules for different use cases](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html)
- [Control subnet traffic with network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [VPC with servers in private subnets](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html)
- [Compare security groups and network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 13 — [0309 — RDS: A Private Database for Orbit Bazaar](../session-13-rds/0309-rds-private-database.md)
