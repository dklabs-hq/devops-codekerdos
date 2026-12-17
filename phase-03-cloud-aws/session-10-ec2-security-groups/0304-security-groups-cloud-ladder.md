# 0304 — Security Groups and the Cloud "Site Down" Ladder

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 10 · EC2 & Security Groups | ⭐ Core 50 min · 🚀 Stretch 10 min | 🟡 Credits: one `t3.micro` for about 2 hours ≈ US$0.05 of credits | EC2, security groups, Systems Manager (Run Command, Session Manager), `curl`, Bash |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In lab 0206 you climbed a ladder for "the site is down": name, reach, port, process, HTTP, logs. On AWS the
ladder gets new rungs: is the **instance** running, does it have a **public IP**, does the **security group**
let the traffic in? Today you build a server with **no SSH at all** (port 22 closed, no key pair), manage it
through **Systems Manager**, write a script that climbs the cloud ladder for you, and use it on three outages.

| Rung | Question | Evidence | A failure looks like |
|---|---|---|---|
| **1 · Instance** | Is it running? | `describe-instances` → `State.Name` | `stopped`, `terminated` |
| **2 · Reach** | Does it have a public address (and a route to the internet)? | `PublicIpAddress`; subnet route table (lab 0307) | No IP, or a **timeout** |
| **3 · Firewall** | Does a security group rule allow **this port** from **this source**? | `describe-security-group-rules` | A **timeout**: SGs drop packets silently |
| **4 · Port / process** | Is something listening on the port? | Systems Manager: `ss -tlnp`, `systemctl is-active` | Connection **refused** (curl exit 7) |
| **5 · HTTP** | Does the app answer correctly? | `curl -w '%{http_code}'` | `500`, `502`, `503` |
| **6 · Logs** | What did the app or system say? | SSM: `journalctl`, nginx logs; `get-console-output` | The cause, in words |

> 💡 **Analogy:** **timeout** is knocking on a door and hearing nothing: the guard at the gate (security group)
> turned you away, or the street doesn't lead there. **Refused** is someone shouting "nobody by that name
> lives here": you reached the building, but no program is home on that port.

![The cloud troubleshooting ladder: instance running, public IP and route, security group rule for the port and source, something listening, HTTP status, logs; a timeout points to rungs 2–3, connection refused to rung 4, a 5xx status to rungs 5–6](images/0304-cloud-ladder.svg)

### Your scenario

> 🎫 **Ticket OB-3041 · from security:** "Port 22 is closed on every server from today. No more SSH keys
> on laptops: use Systems Manager. And on-call needs a script that says **which rung** is broken when the
> shop is down, so they stop guessing."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Launch and manage a server with **no key pair and no port 22**, through Systems Manager
- Run commands on instances with **Run Command** and open a shell with **Session Manager**
- Explain security groups: allow-only, stateful, rules that reference **other security groups**
- Tell a timeout from a refusal and map each to a rung of the cloud ladder
- Script the ladder (`cloud-ladder.sh`) and use it to diagnose three outages

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0303](0303-ec2-web-server.md) done | You launched an instance with user data and an instance profile |
| [0206](../../phase-02-linux-mastery/session-07-networking-scripting/0206-site-down-troubleshooting.md) (Phase 2) | You remember the ladder and curl exit codes 6, 7, 28 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0304
cat > ~/codekerdos/labs/0304/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0304 — Start here. Writes env.sh, the user data, the instance role (Systems Manager only),
# and two helpers: ssm-run.sh (run a command on a server without SSH) and break.sh (the Fix-it).
# Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0304"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "signed in: account …${ACCOUNT: -4} as $(aws sts get-caller-identity --query Arn --output text | sed 's#.*:##'), region $AWS_REGION"
VPC=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true --query 'Vpcs[0].VpcId' --output text)
if [ "$VPC" = None ]; then VPC=$(aws ec2 create-default-vpc --query Vpc.VpcId --output text); fi
SUBNET=$(aws ec2 describe-subnets --filters Name=vpc-id,Values="$VPC" Name=availability-zone,Values="${AWS_REGION}a" --query 'Subnets[0].SubnetId' --output text)
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export ACCOUNT=$ACCOUNT VPC=$VPC SUBNET=$SUBNET
export AMI=resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id
export PATH="$W:\$PATH"
EOF
ok "env.sh: default VPC $VPC, subnet $SUBNET"

if ! aws iam get-instance-profile --instance-profile-name ob-ssm-profile >/dev/null 2>&1; then
  aws iam create-role --role-name ob-ssm-role --tags Key=Project,Value=orbit-bazaar Key=Lab,Value=0304 \
    --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}' >/dev/null
  aws iam attach-role-policy --role-name ob-ssm-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
  aws iam create-instance-profile --instance-profile-name ob-ssm-profile >/dev/null
  aws iam add-role-to-instance-profile --instance-profile-name ob-ssm-profile --role-name ob-ssm-role
  sleep 10
fi
ok "instance profile ob-ssm-profile (role ob-ssm-role: Systems Manager only)"

cat > userdata.sh <<'UD'
#!/bin/bash
set -euxo pipefail
apt-get update -y && apt-get install -y nginx
printf '<!DOCTYPE html><html><head><meta charset="utf-8"><title>Orbit Bazaar</title></head><body><h1>🛒 Orbit Bazaar shop</h1></body></html>\n' > /var/www/html/index.html
systemctl enable --now nginx
UD

cat > ssm-run.sh <<'EOF_SH'
#!/usr/bin/env bash
# ssm-run.sh "<command>" [instance-name]  — runs a shell command on a server through Systems Manager
# Run Command (as root, no SSH, no port 22) and prints its output. Exit: the command's exit code.
set -euo pipefail
CMD=${1:?Usage: ssm-run.sh "<command>" [instance-name]}; NAME=${2:-ob-shop}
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

cat > break.sh <<'EOF_SH'
#!/usr/bin/env bash
# break.sh <1|2|3> — replays a teammate's "small change". It first restores the healthy shop,
# then breaks ONE thing. Don't read on: diagnose it with cloud-ladder.sh like on-call would.
set -euo pipefail
W="$(cd "$(dirname "$0")" && pwd)"; source "$W/env.sh"
N=${1:?Usage: ./break.sh 1|2|3}
SG=$(aws ec2 describe-security-groups --filters Name=group-name,Values=ob-shop-sg --query 'SecurityGroups[0].GroupId' --output text)
R() { aws ec2 revoke-security-group-ingress --group-id "$SG" --protocol tcp --port 80 --cidr "$1" >/dev/null 2>&1 || true; }
A() { aws ec2 authorize-security-group-ingress --group-id "$SG" --protocol tcp --port 80 --cidr "$1" >/dev/null 2>&1 || true; }
R 203.0.113.0/24; A 0.0.0.0/0; "$W/ssm-run.sh" "systemctl start nginx" >/dev/null 2>&1 || true
case "$N" in
  1) R 0.0.0.0/0 ;;
  2) "$W/ssm-run.sh" "systemctl stop nginx" >/dev/null ;;
  3) R 0.0.0.0/0; A 203.0.113.0/24 ;;
  *) echo "Usage: ./break.sh 1|2|3"; exit 2 ;;
esac
echo "🎫 Ticket $N is live: \"The shop is down!\"  Start with: cloud-ladder.sh ob-shop"
EOF_SH
chmod +x ssm-run.sh break.sh
ok "ssm-run.sh and break.sh"
echo "READY — run: source ~/codekerdos/labs/0304/env.sh"
START_SH
mv ~/codekerdos/labs/0304/start-lab.sh.tmp ~/codekerdos/labs/0304/start-lab.sh && chmod +x ~/codekerdos/labs/0304/start-lab.sh && ~/codekerdos/labs/0304/start-lab.sh
```

</details>

✅ **Checkpoint:** `instance profile ob-ssm-profile`, `ssm-run.sh and break.sh`, `READY`.

> 🔁 **New terminal?** `source ~/codekerdos/labs/0304/env.sh` (it also puts the lab's scripts on your `PATH`).

---

### ⭐ Step 1 — A Server With No Door for SSH

```bash
source ~/codekerdos/labs/0304/env.sh && cd ~/codekerdos/labs/0304
SG=$(aws ec2 create-security-group --group-name ob-shop-sg --description "Orbit Bazaar shop: HTTP only, no SSH" \
  --vpc-id "$VPC" --tag-specifications 'ResourceType=security-group,Tags=[{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0304}]' \
  --query GroupId --output text)
echo "export SG=$SG" >> env.sh
aws ec2 authorize-security-group-ingress --group-id "$SG" --protocol tcp --port 80 --cidr 0.0.0.0/0 --query Return
ID=$(aws ec2 run-instances --image-id "$AMI" --instance-type t3.micro \
  --security-group-ids "$SG" --subnet-id "$SUBNET" --associate-public-ip-address \
  --iam-instance-profile Name=ob-ssm-profile --user-data file://userdata.sh \
  --metadata-options HttpTokens=required,HttpEndpoint=enabled \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ob-shop},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0304}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-running --instance-ids "$ID"
IP=$(aws ec2 describe-instances --instance-ids "$ID" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "export ID=$ID IP=$IP" >> env.sh
aws ec2 describe-instances --instance-ids "$ID" --query 'Reservations[0].Instances[0].[KeyName,PublicIpAddress]' --output text
until curl -s --max-time 3 "http://$IP" | grep -q 'Orbit Bazaar'; do echo "waiting for cloud-init…"; sleep 15; done
curl -s "http://$IP" | grep '<h1>'
```

**🔍 What's different from 0303:** no `--key-name` (the `KeyName` column says `None`) and no port 22 rule. Nobody
can SSH in, with or without a key. Access comes from **IAM** instead: whoever may use Systems Manager on this
instance can open a shell, and every session is logged.

✅ **Checkpoint:** `None <public IP>`, then `<h1>🛒 Orbit Bazaar shop</h1>`.

---

### ⭐ Step 2 — Systems Manager: Commands and a Shell Without SSH

```bash
aws ssm describe-instance-information --filters Key=InstanceIds,Values="$ID" \
  --query 'InstanceInformationList[0].[PingStatus,AgentVersion,PlatformName]' --output text
cat ssm-run.sh
ssm-run.sh "systemctl is-active nginx; ss -tlnp | grep ':80 '"
ssm-run.sh "tail -3 /var/log/nginx/access.log"
ssm-run.sh "whoami; hostname -I"
```

Now a real shell: console → **EC2** → `ob-shop` → **Connect** → **Session Manager** → **Connect**. Type
`sudo ss -tlnp | grep :80`, then `exit`. (Console → **Systems Manager** → **Session Manager** → **Session
history** lists your session.)

**🔍 What `ssm-run.sh` does**

| Line | Meaning |
|---|---|
| `aws ssm send-command --document-name AWS-RunShellScript` | **Run Command**: the SSM agent on the server fetches the command over HTTPS and runs it **as root** |
| `--parameters '{"commands":["…"]}'` | The shell command(s) to run |
| `aws ssm wait command-executed` | Waits until the command finished |
| `get-command-invocation … StandardOutputContent` | The command's output |
| No inbound port needed | The **agent** connects **out** to Systems Manager; nothing connects in |

✅ **Checkpoint:** `Online … Ubuntu`; `active` and a line with `0.0.0.0:80 … nginx`; `whoami` says `root`;
the console session worked.

---

### ⭐ Step 3 — Script the Ladder: `cloud-ladder.sh`

> 🎫 **Ticket OB-3042 · from on-call:** "One command that tells me which rung is broken."

Create it with `nano ~/codekerdos/labs/0304/cloud-ladder.sh` and type it in: it's the Phase 2 scripting you
know, plus three AWS CLI queries.

```bash
#!/usr/bin/env bash
# cloud-ladder.sh — climbs the "site is down" ladder for one EC2 web server, bottom-up.
# Usage:  cloud-ladder.sh <instance-name> [port]       Exit: 0 healthy · 1 a rung failed · 2 usage
set -uo pipefail
NAME=${1:-}; PORT=${2:-80}
[ -n "$NAME" ] || { echo "Usage: $(basename "$0") <instance-name> [port]" >&2; exit 2; }
ok()   { printf '  ✔ %s\n' "$*"; }
fail() { printf '  ✖ %s\n' "$*"; echo "BROKEN"; exit 1; }
q() { aws ec2 describe-instances --filters "Name=tag:Name,Values=$NAME" \
        "Name=instance-state-name,Values=pending,running,stopping,stopped" \
        --query "Reservations[0].Instances[0].$1" --output text; }

ID=$(q InstanceId)
[ "$ID" != None ] || fail "1 Instance: no instance named $NAME"
STATE=$(q State.Name)
[ "$STATE" = running ] || fail "1 Instance: $ID is $STATE"
ok "1 Instance: $ID is running"

IP=$(q PublicIpAddress)
[ "$IP" != None ] || fail "2 Reach: $ID has no public IP"
ok "2 Reach: public IP $IP"

SGS=$(q 'SecurityGroups[].GroupId' | tr '\t' ',')
SRC=$(aws ec2 describe-security-group-rules --filters "Name=group-id,Values=$SGS" \
  --query "SecurityGroupRules[?!IsEgress && FromPort<=\`$PORT\` && ToPort>=\`$PORT\`].CidrIpv4" --output text)
echo "$SRC" | grep -qw '0.0.0.0/0' || fail "3 Firewall: no inbound rule for port $PORT from 0.0.0.0/0 (sources: ${SRC:-none})"
ok "3 Firewall: port $PORT open to 0.0.0.0/0"

CODE=$(curl -s -o /dev/null -w '%{http_code}' --max-time 5 "http://$IP:$PORT"); RC=$?
case $RC in
  0)  ok "4 Port/process: something answers on $PORT" ;;
  7)  fail "4 Port/process: connection refused, nothing listens on $PORT: check the service (ssm-run.sh)" ;;
  28) fail "2–3 Reach/firewall: timeout, packets are dropped on the way (route, network ACL)" ;;
  *)  fail "4 Port/process: curl exit $RC" ;;
esac

[ "$CODE" = 200 ] || fail "5 HTTP: status $CODE: read the app's logs (rung 6)"
ok "5 HTTP: 200"
echo "HEALTHY"
```

```bash
cd ~/codekerdos/labs/0304
chmod +x cloud-ladder.sh && bash -n cloud-ladder.sh
cloud-ladder.sh ob-shop; echo "exit: $?"
cloud-ladder.sh no-such-server; echo "exit: $?"
```

**🔍 The new parts**

| Part | Meaning |
|---|---|
| `--filters "Name=tag:Name,Values=$NAME"` | Find the instance by its **Name tag**, not by ID |
| `\`$PORT\`` inside `--query` | JMESPath needs numbers in backticks; `\`` stops bash from treating them as a command |
| `FromPort<=… && ToPort>=…` | Rules can open port **ranges**; this finds every rule covering our port |
| `CODE=$(curl …); RC=$?` | The status code **and** curl's exit code (7 refused, 28 timeout) |

<details>
<summary>✅ <b>Click to view</b> — answer: create <code>cloud-ladder.sh</code> for you (paste the whole block into your terminal, if your typed version won't work)</summary>

```bash
cat > ~/codekerdos/labs/0304/cloud-ladder.sh.tmp <<'LADDER'
#!/usr/bin/env bash
# cloud-ladder.sh — climbs the "site is down" ladder for one EC2 web server, bottom-up.
# Usage:  cloud-ladder.sh <instance-name> [port]       Exit: 0 healthy · 1 a rung failed · 2 usage
set -uo pipefail
NAME=${1:-}; PORT=${2:-80}
[ -n "$NAME" ] || { echo "Usage: $(basename "$0") <instance-name> [port]" >&2; exit 2; }
ok()   { printf '  ✔ %s\n' "$*"; }
fail() { printf '  ✖ %s\n' "$*"; echo "BROKEN"; exit 1; }
q() { aws ec2 describe-instances --filters "Name=tag:Name,Values=$NAME" \
        "Name=instance-state-name,Values=pending,running,stopping,stopped" \
        --query "Reservations[0].Instances[0].$1" --output text; }

ID=$(q InstanceId)
[ "$ID" != None ] || fail "1 Instance: no instance named $NAME"
STATE=$(q State.Name)
[ "$STATE" = running ] || fail "1 Instance: $ID is $STATE"
ok "1 Instance: $ID is running"

IP=$(q PublicIpAddress)
[ "$IP" != None ] || fail "2 Reach: $ID has no public IP"
ok "2 Reach: public IP $IP"

SGS=$(q 'SecurityGroups[].GroupId' | tr '\t' ',')
SRC=$(aws ec2 describe-security-group-rules --filters "Name=group-id,Values=$SGS" \
  --query "SecurityGroupRules[?!IsEgress && FromPort<=\`$PORT\` && ToPort>=\`$PORT\`].CidrIpv4" --output text)
echo "$SRC" | grep -qw '0.0.0.0/0' || fail "3 Firewall: no inbound rule for port $PORT from 0.0.0.0/0 (sources: ${SRC:-none})"
ok "3 Firewall: port $PORT open to 0.0.0.0/0"

CODE=$(curl -s -o /dev/null -w '%{http_code}' --max-time 5 "http://$IP:$PORT"); RC=$?
case $RC in
  0)  ok "4 Port/process: something answers on $PORT" ;;
  7)  fail "4 Port/process: connection refused, nothing listens on $PORT: check the service (ssm-run.sh)" ;;
  28) fail "2–3 Reach/firewall: timeout, packets are dropped on the way (route, network ACL)" ;;
  *)  fail "4 Port/process: curl exit $RC" ;;
esac

[ "$CODE" = 200 ] || fail "5 HTTP: status $CODE: read the app's logs (rung 6)"
ok "5 HTTP: 200"
echo "HEALTHY"
LADDER
mv ~/codekerdos/labs/0304/cloud-ladder.sh.tmp ~/codekerdos/labs/0304/cloud-ladder.sh && chmod +x ~/codekerdos/labs/0304/cloud-ladder.sh
echo "✔ cloud-ladder.sh created"
```

</details>

✅ **Checkpoint:** five `✔` lines, `HEALTHY`, `exit: 0`; for `no-such-server`: `✖ 1 Instance: no instance named
no-such-server`, `BROKEN`, `exit: 1`.

---

### ⭐ Step 4 — Security Groups That Point at Security Groups

> 🎫 **Ticket OB-3043 · from the database team:** "The future database must accept connections from the shop
> servers only, whatever their IP addresses become."

```bash
source ~/codekerdos/labs/0304/env.sh
DBSG=$(aws ec2 create-security-group --group-name ob-db-sg --description "Orbit Bazaar DB: PostgreSQL from shop servers only" \
  --vpc-id "$VPC" --tag-specifications 'ResourceType=security-group,Tags=[{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0304}]' \
  --query GroupId --output text)
echo "export DBSG=$DBSG" >> ~/codekerdos/labs/0304/env.sh
aws ec2 authorize-security-group-ingress --group-id "$DBSG" --protocol tcp --port 5432 --source-group "$SG" --query Return
aws ec2 describe-security-group-rules --filters Name=group-id,Values="$DBSG" \
  --query 'SecurityGroupRules[?!IsEgress].[FromPort,ReferencedGroupInfo.GroupId,CidrIpv4]' --output text
```

**🔍 Security groups vs network ACLs**

| | Security group | Network ACL (lab 0308) |
|---|---|---|
| Attached to | Instances (network interfaces) | Subnets |
| Rules | **Allow** only | Allow **and** deny, numbered, first match wins |
| State | **Stateful**: replies go back out by themselves | **Stateless**: replies need their own rule |
| Source can be | A CIDR **or another security group** | A CIDR only |

`--source-group "$SG"` means "any instance that **wears** `ob-shop-sg`", whatever its IP, in any number. Add
servers, change IPs: the rule still holds. You'll use this in lab 0308 and with RDS in 0309.

✅ **Checkpoint:** one rule: `5432 sg-… None`: the source is your shop SG's ID, not an IP range.

---

### 🚀 Step 5 — Read a Server's Console Without Logging In  ·  *stretch*

```bash
source ~/codekerdos/labs/0304/env.sh
aws ec2 get-console-output --instance-id "$ID" --latest --output text > ~/codekerdos/labs/0304/console.txt
grep -m3 -E 'cloud-init|Cloud-init' ~/codekerdos/labs/0304/console.txt
```

The **serial console output** is what the server printed while booting: kernel messages and cloud-init's
summary. When a server doesn't boot at all (and SSM can't connect), this is often your only evidence.

✅ **Checkpoint:** `console.txt` contains `cloud-init` lines with the boot's finish time.

---

## 🧪 Fix-it: Three Outages, One Ladder  ·  ~20 min

> 🎫 **Incidents OB-3044, OB-3045, OB-3046:** "The shop is down" × 3. Each time a teammate made "a small
> change". On-call's rule: **climb the ladder before you touch anything.**

Create the ticket log first:

```bash
cat > ~/codekerdos/labs/0304/tickets.md <<'EOF'
# Outage tickets

Ticket 1: rung=<n · name> | evidence=<what you saw> | fix=<what you ran>
Ticket 2: rung=<n · name> | evidence=<what you saw> | fix=<what you ran>
Ticket 3: rung=<n · name> | evidence=<what you saw> | fix=<what you ran>
EOF
```

For **each** ticket: run `break.sh <n>`, then `cloud-ladder.sh ob-shop` (and `ssm-run.sh` or
`describe-security-group-rules` when the ladder points there), find the cause, fix it, prove it with
`cloud-ladder.sh ob-shop` → `HEALTHY`, and fill in its line in `tickets.md`.

```bash
source ~/codekerdos/labs/0304/env.sh && cd ~/codekerdos/labs/0304
break.sh 1
cloud-ladder.sh ob-shop
```

Then `break.sh 2` and `break.sh 3`, the same way.

<details>
<summary>✅ <b>Click to view</b> — answer: Ticket 1</summary>

The ladder stops at `✖ 3 Firewall: no inbound rule for port 80 from 0.0.0.0/0 (sources: none)`. A browser would
**time out**: the security group drops the packets.

```bash
source ~/codekerdos/labs/0304/env.sh
aws ec2 describe-security-group-rules --filters Name=group-id,Values="$SG" --query 'SecurityGroupRules[?!IsEgress].[FromPort,CidrIpv4]' --output text
aws ec2 authorize-security-group-ingress --group-id "$SG" --protocol tcp --port 80 --cidr 0.0.0.0/0 --query Return
cloud-ladder.sh ob-shop
```

The first command prints nothing (no inbound rules); after the fix: `HEALTHY`.

</details>

<details>
<summary>✅ <b>Click to view</b> — answer: Ticket 2</summary>

The ladder passes rungs 1–3 and stops at `✖ 4 Port/process: connection refused, nothing listens on 80`. The
firewall is fine; the program isn't running.

```bash
source ~/codekerdos/labs/0304/env.sh
ssm-run.sh "systemctl is-active nginx; journalctl -u nginx --no-pager -n 3"
ssm-run.sh "systemctl start nginx && systemctl is-active nginx"
cloud-ladder.sh ob-shop
```

`inactive` and a `Stopped nginx` journal line, then `active`, then `HEALTHY`.

</details>

<details>
<summary>✅ <b>Click to view</b> — answer: Ticket 3</summary>

The ladder stops at `✖ 3 Firewall: no inbound rule for port 80 from 0.0.0.0/0 (sources: 203.0.113.0/24)`.
There **is** a rule for port 80, but only for one office network: everyone else times out.

```bash
source ~/codekerdos/labs/0304/env.sh
aws ec2 revoke-security-group-ingress --group-id "$SG" --protocol tcp --port 80 --cidr 203.0.113.0/24 --query Return
aws ec2 authorize-security-group-ingress --group-id "$SG" --protocol tcp --port 80 --cidr 0.0.0.0/0 --query Return
cloud-ladder.sh ob-shop
```

`True`, `True`, `HEALTHY`.

</details>

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>tickets.md</code> — ⚠️ fix each ticket above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0304/tickets.md <<'EOF'
# Outage tickets

Ticket 1: rung=3 · firewall | evidence=cloud-ladder: no inbound rule for port 80 (sources: none); browsers time out | fix=authorize-security-group-ingress tcp 80 from 0.0.0.0/0 on ob-shop-sg
Ticket 2: rung=4 · port/process | evidence=rungs 1-3 OK, curl exit 7 connection refused; ssm-run: nginx inactive | fix=ssm-run.sh "systemctl start nginx"
Ticket 3: rung=3 · firewall | evidence=port 80 rule existed but only from 203.0.113.0/24; everyone else times out | fix=revoked 203.0.113.0/24, authorized 0.0.0.0/0 on port 80
EOF
grep -cE '^Ticket [1-3]: rung=[1-6] .*\| evidence=[^<].*\| fix=[^<]' ~/codekerdos/labs/0304/tickets.md
```

The last command must print `3`.

</details>

Record Ticket 3, the sneakiest, as the incident:

```bash
cat > ~/codekerdos/labs/0304/incident.md <<'EOF'
Symptom: <what customers saw, and what the ladder said>
Cause:   <the change to the security group>
Fix:     <the two commands, and the proof>
EOF
nano ~/codekerdos/labs/0304/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0304/incident.md <<'EOF'
Symptom: the shop timed out for customers although the instance was running; cloud-ladder.sh stopped at rung 3: no port 80 rule from 0.0.0.0/0 (sources: 203.0.113.0/24)
Cause:   a teammate replaced the port 80 rule's source 0.0.0.0/0 with one office network (203.0.113.0/24), so the security group dropped everyone else's packets
Fix:     revoked tcp 80 from 203.0.113.0/24 and authorized tcp 80 from 0.0.0.0/0 on ob-shop-sg; cloud-ladder.sh ob-shop prints HEALTHY
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0304/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Port 22 is closed company-wide; engineers use **Session Manager**, with sessions logged to S3 or CloudWatch,
  and IAM deciding who may connect to which servers (by tag).
- Security group changes go through code review (Terraform, Phase 7), and **CloudTrail** records every manual
  change with who and when (lab 0312: you'll find out who opened a port).
- Web servers usually don't take traffic directly: a **load balancer** has the public SG, and the servers' SG
  allows port 80 **from the load balancer's SG only**: the SG-to-SG pattern from Step 4.
- Synthetic checks (like your ladder) run every minute from outside, and page on-call when a rung fails.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0304
cat > ~/codekerdos/labs/0304/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0304 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0304/verify-result.txt for submission.
# Read-only: it only describes your AWS resources and never changes them. Run it BEFORE Cleanup.
# Works on Ubuntu (WSL2 or EC2), macOS and AWS CloudShell.
set -u
LAB=0304; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
running() { a ec2 describe-instances --filters Name=tag:Name,Values=ob-shop Name=instance-state-name,Values=running --query "Reservations[0].Instances[0].$1"; }
SGID=$(a ec2 describe-security-groups --filters Name=group-name,Values=ob-shop-sg --query 'SecurityGroups[0].GroupId')
DBSGID=$(a ec2 describe-security-groups --filters Name=group-name,Values=ob-db-sg --query 'SecurityGroups[0].GroupId')
ID=$(running InstanceId); IP=$(running PublicIpAddress)
rules() { a ec2 describe-security-group-rules --filters Name=group-id,Values="$1" --query 'SecurityGroupRules[?!IsEgress].[FromPort,ToPort,CidrIpv4,ReferencedGroupInfo.GroupId]'; }
c_nokey()    { [ -n "$ID" ] && [ "$ID" != None ] && [ "$(running KeyName)" = None ]; }
c_sg()       { local r; r=$(rules "$SGID"); [ "$(printf '%s\n' "$r" | grep -c .)" -eq 1 ] && printf '%s\n' "$r" | grep -qE '^80[[:space:]]+80[[:space:]]+0\.0\.0\.0/0'; }
c_http()     { [ -n "$IP" ] && [ "$IP" != None ] && curl -fsS --max-time 5 "http://$IP" | grep -q 'Orbit Bazaar shop'; }
c_ssm()      { [ "$(a ssm describe-instance-information --filters Key=InstanceIds,Values="$ID" --query 'InstanceInformationList[0].PingStatus')" = Online ]; }
c_ladder()   { local L="$DIR/cloud-ladder.sh"; [ -x "$L" ] && bash -n "$L" && "$L" ob-shop | grep -q HEALTHY && { "$L" no-such-server-xyz >/dev/null; [ $? -eq 1 ]; }; }
c_dbsg()     { local r; r=$(rules "$DBSGID"); [ "$(printf '%s\n' "$r" | grep -c .)" -eq 1 ] && printf '%s\n' "$r" | grep -qE "^5432[[:space:]]+5432[[:space:]]+None[[:space:]]+$SGID$"; }
c_tickets()  { filled "$DIR/tickets.md" && [ "$(grep -cE '^Ticket [1-3]: rung=[1-6].*\| evidence=[^<].*\| fix=[^<]' "$DIR/tickets.md")" -eq 3 ]; }
c_incident() { incident "$DIR/incident.md"; }
c_console()  { grep -qi 'cloud-init' "$DIR/console.txt"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · account: …${ACCOUNT: -4} · $AWS_REGION"
line "──────────────────────────────────────────────────────────────────────"
check 15 core    "ob-shop runs with no key pair"                      "Step 1: run-instances without --key-name" c_nokey
check 15 core    "ob-shop-sg: exactly one rule, port 80 from all"     "Step 1 and the Fix-it: no port 22, no office-only rule" c_sg
check 15 core    "The shop answers on its public IP"                  "Fix-it: every ticket fixed (break.sh leaves it broken)" c_http
check 10 core    "ob-shop is Online in Systems Manager"               "Step 2: wait 2 minutes after launch; ob-ssm-profile" c_ssm
check 10 core    "cloud-ladder.sh: HEALTHY now, exit 1 for no server" "Step 3" c_ladder
check 10 core    "ob-db-sg: 5432 from ob-shop-sg only"                "Step 4: --source-group" c_dbsg
check 10 core    "tickets.md: three tickets diagnosed"               "Fix-it: one line per ticket" c_tickets
check 15 core    "incident.md has Symptom, Cause and Fix"             "Fix-it: fill in all three lines" c_incident
check 5  stretch "console.txt has the boot log"                       "Step 5" c_console
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0304/verify.sh.tmp ~/codekerdos/labs/0304/verify.sh && chmod +x ~/codekerdos/labs/0304/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0304/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0304/verify.sh
```

| Check | Points |
|---|---|
| No key pair, one SG rule, shop answers, SSM online | 55 |
| `cloud-ladder.sh` | 10 |
| SG-to-SG rule | 10 |
| `tickets.md` and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0304/verify-result.txt`
2. `cloud-ladder.sh`, `tickets.md` and `incident.md` from `~/codekerdos/labs/0304`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `InvalidInstanceId … not in a valid state` from `ssm-run.sh` | The SSM agent hasn't registered yet | Wait 1–2 minutes after launch; `describe-instance-information` must say `Online` |
| `ssm-run.sh: command not found` | New terminal, `PATH` not set | `source ~/codekerdos/labs/0304/env.sh` |
| Session Manager button is greyed out | The instance isn't registered (role missing, or no outbound internet) | Check the instance profile is `ob-ssm-profile`; wait |
| `InvalidGroup.Duplicate` | The SG already exists from an earlier try | `SG=$(aws ec2 describe-security-groups --filters Name=group-name,Values=ob-shop-sg --query 'SecurityGroups[0].GroupId' --output text)` |
| `InvalidPermission.Duplicate` | The rule already exists | Fine: nothing to add |
| `cloud-ladder.sh` says `BROKEN` at rung 3 after you fixed it | The SG still has the wrong rule as well | `describe-security-group-rules`; revoke what shouldn't be there |
| `DependencyViolation` deleting `ob-shop-sg` | `ob-db-sg` still references it, or the instance isn't terminated yet | Delete `ob-db-sg` first; wait for `instance-terminated` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`:

```bash
source ~/codekerdos/labs/0304/env.sh
aws ec2 terminate-instances --instance-ids "$ID" --query 'TerminatingInstances[0].CurrentState.Name' --output text
aws ec2 wait instance-terminated --instance-ids "$ID"
aws ec2 delete-security-group --group-id "$DBSG"
aws ec2 delete-security-group --group-id "$SG"
aws iam remove-role-from-instance-profile --instance-profile-name ob-ssm-profile --role-name ob-ssm-role
aws iam delete-instance-profile --instance-profile-name ob-ssm-profile
aws iam detach-role-policy --role-name ob-ssm-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name ob-ssm-role
aws ec2 describe-security-groups --filters Name=tag:Lab,Values=0304 --query 'length(SecurityGroups)'
```

The last line prints `0`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Cloud ladder: **instance → reach (public IP, route) → firewall (SG) → port/process → HTTP → logs.**
- **Timeout** = packets dropped (SG, route, ACL). **Refused** = you arrived, nothing listens. **5xx** = the app.
- Security groups are **allow-only** and **stateful**; a rule's source can be a CIDR or **another SG**.
- **Systems Manager** replaces SSH: no port 22, no keys; access by IAM, every session logged.
  `send-command` runs commands as root; Session Manager gives a shell.
- Diagnose **before** you change anything, and record the rung, the evidence and the fix.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Session Manager **port forwarding** and the local `session-manager-plugin` (`aws ssm start-session`)
- Prefix lists and security group sharing across accounts
- **VPC Reachability Analyzer** (an automated ladder; charged per analysis)
- AWS WAF and Shield in front of public sites

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Security group rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html)
- [AWS Systems Manager Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html) · [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Troubleshoot connecting to an instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html)
- [Get console output](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/troubleshoot-unreachable-instance.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 11 — [0305 — S3: Buckets, Versioning, Lifecycle and Encryption](../session-11-s3/0305-s3-versioning-lifecycle.md)
