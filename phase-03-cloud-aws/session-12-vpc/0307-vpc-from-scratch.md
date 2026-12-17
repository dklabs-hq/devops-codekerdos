# 0307 — Build a VPC From Scratch: Subnets, Route Tables and an Internet Gateway

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 12 · VPC | ⭐ Core 55 min · 🚀 Stretch 10 min | 🟢 The network is free (VPC, subnets, route tables, internet gateway, S3 gateway endpoint) · 🟡 test servers ≈ US$0.05 of credits | Amazon VPC, subnets, route tables, internet gateway, VPC endpoints, EC2 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

So far your servers lived in the **default VPC** AWS creates for you: every subnet public, everything reachable.
Real companies build their own **VPC** (Virtual Private Cloud): a private network with an address plan, **public
subnets** for things the internet must reach, and **private subnets** for databases that it must never reach.
Today you build Orbit Bazaar's network by hand, one piece at a time, so the diagram on every architecture
whiteboard makes sense forever after.

| Piece | What it is | Orbit Bazaar network |
|---|---|---|
| **VPC** | Your private network in one Region, with an IP range (CIDR) | `ob-vpc` · `10.30.0.0/16` (65,536 addresses) |
| **Subnet** | A slice of the VPC's range, in **one** Availability Zone | 2 public + 2 private, in `ap-south-1a` and `1b` |
| **Internet gateway (IGW)** | The VPC's door to the internet | `ob-igw` |
| **Route table** | Rules for where packets go; each subnet uses exactly one | Public: `0.0.0.0/0 → IGW`. Private: only `local` |
| **Public subnet** | A subnet whose route table sends `0.0.0.0/0` to an IGW | Web servers, load balancers |
| **Private subnet** | No route to an IGW: unreachable from the internet | Databases (lab 0309) |
| **Gateway endpoint** | A free private path from the VPC to S3 (or DynamoDB), no internet needed | Stretch |

> 💡 **Analogy:** the VPC is a **gated housing society** with its own street numbering (`10.30.x.x`). Subnets are
> **blocks** inside it. The internet gateway is the **main gate**. A route table is the **signboard** at each
> block's exit: public blocks have a sign "outside world → main gate"; private blocks have no such sign, so
> nobody gets out (or in) that way.

![The ob-vpc network 10.30.0.0/16 in ap-south-1: public subnets 10.30.1.0/24 (1a) and 10.30.2.0/24 (1b) use ob-public-rt with 0.0.0.0/0 to the internet gateway; private subnets 10.30.11.0/24 and 10.30.12.0/24 use ob-private-rt with only the local route](images/0307-vpc-layout.svg)

### Your scenario

> 🎫 **Ticket OB-3071 · from the platform lead:** "The default VPC is fine for experiments, not for customer
> data. Build our own network: two AZs, public subnets for the web tier, private subnets for the database,
> and a plan that leaves room to grow. Keep it: the next labs build on it."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Plan a VPC's address space with CIDR blocks and non-overlapping subnets
- Create a VPC, subnets in two Availability Zones, an internet gateway and route tables from the CLI
- Explain what makes a subnet **public** or **private** (its route table, plus public IPs)
- Launch a server into your own VPC and prove the internet can reach it
- Diagnose a subnet that isn't public when it should be

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0303](../session-10-ec2-security-groups/0303-ec2-web-server.md) and [0304](../session-10-ec2-security-groups/0304-security-groups-cloud-ladder.md) done | You can launch an instance with user data and check it with `curl` |
| The [VPC & CIDR cheat sheet](cheatsheet-vpc-cidr.md) open | CIDR sizes at a glance |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.
> 🏗️ **This network stays** until lab 0314's teardown: labs 0308–0313 build on it. It costs nothing while no
> servers run in it.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0307
cat > ~/codekerdos/labs/0307/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0307 — Start here. Checks the CLI, writes env.sh and the test server's user data. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0307"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "signed in: account …${ACCOUNT: -4} as $(aws sts get-caller-identity --query Arn --output text | sed 's#.*:##'), region $AWS_REGION"
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export ACCOUNT=$ACCOUNT
export AMI=resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id
EOF
cat > userdata.sh <<'UD'
#!/bin/bash
set -euxo pipefail
apt-get update -y && apt-get install -y nginx
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 300')
SUBNET=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/network/interfaces/macs/$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/mac)/subnet-id)
printf '<!DOCTYPE html><html><head><meta charset="utf-8"><title>Orbit Bazaar</title></head><body><h1>🛒 Orbit Bazaar in ob-vpc</h1><p>subnet %s</p></body></html>\n' "$SUBNET" > /var/www/html/index.html
systemctl enable --now nginx
UD
cat > vpc-plan.md <<'EOF'
# ob-vpc plan

| Name         | ID     | CIDR           | AZ          | Route table |
|--------------|--------|----------------|-------------|-------------|
| ob-vpc       | <…>    | 10.30.0.0/16   | —           | —           |
| ob-public-a  | <…>    | 10.30.1.0/24   | ap-south-1a | <…>         |
| ob-public-b  | <…>    | 10.30.2.0/24   | ap-south-1b | <…>         |
| ob-private-a | <…>    | 10.30.11.0/24  | ap-south-1a | <…>         |
| ob-private-b | <…>    | 10.30.12.0/24  | ap-south-1b | <…>         |
| ob-igw       | <…>    | —              | —           | —           |

Usable addresses in a /24 subnet: <…>
Room left in the VPC for more /24 subnets: <…>
EOF
ok "env.sh, userdata.sh, vpc-plan.md"
echo "READY — run: source ~/codekerdos/labs/0307/env.sh"
START_SH
mv ~/codekerdos/labs/0307/start-lab.sh.tmp ~/codekerdos/labs/0307/start-lab.sh && chmod +x ~/codekerdos/labs/0307/start-lab.sh && ~/codekerdos/labs/0307/start-lab.sh
```

</details>

✅ **Checkpoint:** `env.sh, userdata.sh, vpc-plan.md` and `READY`.

> 🔁 **New terminal?** `source ~/codekerdos/labs/0307/env.sh`. Every step below adds its IDs to `env.sh`.

---

### ⭐ Step 1 — Plan the Addresses (CIDR)

```bash
python3 -c "import ipaddress as i; n=i.ip_network('10.30.0.0/16'); print(n, n.num_addresses, 'addresses')"
python3 -c "import ipaddress as i; s=i.ip_network('10.30.1.0/24'); print(s, s.num_addresses, 'addresses, first', s[0], 'last', s[-1])"
python3 -c "import ipaddress as i; print(len(list(i.ip_network('10.30.0.0/16').subnets(new_prefix=24))), 'possible /24 subnets')"
```

**🔍 CIDR in one table**

| CIDR | Addresses | AWS keeps | Usable |
|---|---|---|---|
| `/16` | 65,536 | — | The whole VPC |
| `/24` | 256 | **5** (network, VPC router `.1`, DNS `.2`, reserved `.3`, broadcast `.255`) | **251** |
| `/28` | 16 | 5 | 11 (the smallest subnet AWS allows) |

| Rule | Why |
|---|---|
| Use a private range: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Never collides with the internet |
| Don't overlap other networks you'll connect (office, other VPCs) | Overlapping VPCs can't be peered |
| Leave gaps: public `10.30.1–9.x`, private `10.30.11–19.x` | Room for more AZs and tiers |

✅ **Checkpoint:** `65536 addresses`, `256 addresses, first 10.30.1.0 last 10.30.1.255`, `256 possible /24 subnets`.
Fill in the last two lines of `vpc-plan.md` (`nano`).

---

### ⭐ Step 2 — The VPC

```bash
source ~/codekerdos/labs/0307/env.sh && cd ~/codekerdos/labs/0307
VPC=$(aws ec2 create-vpc --cidr-block 10.30.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=ob-vpc},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0307}]' \
  --query Vpc.VpcId --output text)
aws ec2 wait vpc-available --vpc-ids "$VPC"
aws ec2 modify-vpc-attribute --vpc-id "$VPC" --enable-dns-hostnames '{"Value":true}'
echo "export VPC=$VPC" >> env.sh
aws ec2 describe-vpcs --vpc-ids "$VPC" --query 'Vpcs[0].[VpcId,CidrBlock,State,IsDefault]' --output text
aws ec2 describe-route-tables --filters Name=vpc-id,Values="$VPC" --query 'RouteTables[].Routes[].[DestinationCidrBlock,GatewayId]' --output text
```

**🔍 What came with it:** a new VPC already has a **main route table** with one route, `10.30.0.0/16 → local`
(everything inside the VPC can talk to everything else inside it), a default security group, and a default network
ACL that allows all traffic. `--enable-dns-hostnames` gives instances DNS names like `ec2-…amazonaws.com`.

✅ **Checkpoint:** `vpc-… 10.30.0.0/16 available False` and `10.30.0.0/16 local`.

---

### ⭐ Step 3 — Four Subnets in Two AZs

```bash
T='{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0307}'
PUBA=$(aws ec2 create-subnet --vpc-id "$VPC" --cidr-block 10.30.1.0/24 --availability-zone "${AWS_REGION}a" \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=ob-public-a},$T]" --query Subnet.SubnetId --output text)
PUBB=$(aws ec2 create-subnet --vpc-id "$VPC" --cidr-block 10.30.2.0/24 --availability-zone "${AWS_REGION}b" \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=ob-public-b},$T]" --query Subnet.SubnetId --output text)
PRIVA=$(aws ec2 create-subnet --vpc-id "$VPC" --cidr-block 10.30.11.0/24 --availability-zone "${AWS_REGION}a" \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=ob-private-a},$T]" --query Subnet.SubnetId --output text)
PRIVB=$(aws ec2 create-subnet --vpc-id "$VPC" --cidr-block 10.30.12.0/24 --availability-zone "${AWS_REGION}b" \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=ob-private-b},$T]" --query Subnet.SubnetId --output text)
aws ec2 modify-subnet-attribute --subnet-id "$PUBA" --map-public-ip-on-launch
aws ec2 modify-subnet-attribute --subnet-id "$PUBB" --map-public-ip-on-launch
echo "export PUBA=$PUBA PUBB=$PUBB PRIVA=$PRIVA PRIVB=$PRIVB" >> env.sh
aws ec2 describe-subnets --filters Name=vpc-id,Values="$VPC" \
  --query 'Subnets[].[Tags[?Key==`Name`]|[0].Value,CidrBlock,AvailabilityZone,MapPublicIpOnLaunch,AvailableIpAddressCount]' --output table
```

**🔍 What the table shows**

| Column | Meaning |
|---|---|
| `AvailabilityZone` | Each subnet lives in **one** AZ; two of each type = survives an AZ failure |
| `MapPublicIpOnLaunch` | `True`: instances launched here get a public IPv4 address automatically |
| `AvailableIpAddressCount` | `251`: 256 minus the 5 AWS keeps |

> Right now **all four are private**: none has a route to the internet yet. A subnet name like "public" changes
> nothing; the route table decides.

✅ **Checkpoint:** four rows, `True` for the two public subnets, `False` for the private ones, `251` free in each.

---

### ⭐ Step 4 — The Door and the Signs: IGW and Route Tables

```bash
IGW=$(aws ec2 create-internet-gateway \
  --tag-specifications "ResourceType=internet-gateway,Tags=[{Key=Name,Value=ob-igw},$T]" \
  --query InternetGateway.InternetGatewayId --output text)
aws ec2 attach-internet-gateway --internet-gateway-id "$IGW" --vpc-id "$VPC"
PUBRT=$(aws ec2 create-route-table --vpc-id "$VPC" \
  --tag-specifications "ResourceType=route-table,Tags=[{Key=Name,Value=ob-public-rt},$T]" --query RouteTable.RouteTableId --output text)
aws ec2 create-route --route-table-id "$PUBRT" --destination-cidr-block 0.0.0.0/0 --gateway-id "$IGW" --query Return
aws ec2 associate-route-table --route-table-id "$PUBRT" --subnet-id "$PUBA" --query AssociationState.State --output text
aws ec2 associate-route-table --route-table-id "$PUBRT" --subnet-id "$PUBB" --query AssociationState.State --output text
PRIVRT=$(aws ec2 create-route-table --vpc-id "$VPC" \
  --tag-specifications "ResourceType=route-table,Tags=[{Key=Name,Value=ob-private-rt},$T]" --query RouteTable.RouteTableId --output text)
aws ec2 associate-route-table --route-table-id "$PRIVRT" --subnet-id "$PRIVA" --query AssociationState.State --output text
aws ec2 associate-route-table --route-table-id "$PRIVRT" --subnet-id "$PRIVB" --query AssociationState.State --output text
echo "export IGW=$IGW PUBRT=$PUBRT PRIVRT=$PRIVRT" >> env.sh
aws ec2 describe-route-tables --route-table-ids "$PUBRT" "$PRIVRT" \
  --query "RouteTables[].[Tags[?Key=='Name']|[0].Value, join(', ', Routes[].join(' → ', [DestinationCidrBlock, GatewayId]))]" --output text
```

**🔍 Routes**

| Route table | Routes | Means |
|---|---|---|
| `ob-public-rt` | `10.30.0.0/16 → local`, `0.0.0.0/0 → igw-…` | Inside the VPC: direct. Everything else: out through the internet gateway |
| `ob-private-rt` | `10.30.0.0/16 → local` | Only inside the VPC. No way out, no way in from the internet |

Routing picks the **most specific** matching route: a packet to `10.30.11.7` matches `/16 local` (more specific than
`/0`), so it stays inside the VPC.

> 👀 **Console:** VPC → **Your VPCs** → `ob-vpc` → **Resource map**: subnets, route tables and the IGW, drawn for you.

✅ **Checkpoint:** four `associated` lines, then `ob-public-rt … 0.0.0.0/0 → igw-…` and `ob-private-rt 10.30.0.0/16 → local`.
Fill in the table in `vpc-plan.md`.

<details>
<summary>✅ <b>Click to view</b> — answer: <code>vpc-plan.md</code> filled in from your VPC (paste the whole block into your terminal)</summary>

```bash
source ~/codekerdos/labs/0307/env.sh && cd ~/codekerdos/labs/0307
cat > vpc-plan.md <<EOF
# ob-vpc plan

| Name         | ID     | CIDR           | AZ          | Route table |
|--------------|--------|----------------|-------------|-------------|
| ob-vpc       | $VPC | 10.30.0.0/16   | —           | —           |
| ob-public-a  | $PUBA | 10.30.1.0/24   | ${AWS_REGION}a | ob-public-rt ($PUBRT) |
| ob-public-b  | $PUBB | 10.30.2.0/24   | ${AWS_REGION}b | ob-public-rt ($PUBRT) |
| ob-private-a | $PRIVA | 10.30.11.0/24  | ${AWS_REGION}a | ob-private-rt ($PRIVRT) |
| ob-private-b | $PRIVB | 10.30.12.0/24  | ${AWS_REGION}b | ob-private-rt ($PRIVRT) |
| ob-igw       | $IGW | —              | —           | —           |

Usable addresses in a /24 subnet: 251 (256 minus the 5 AWS reserves)
Room left in the VPC for more /24 subnets: 252 (256 possible, 4 used)
EOF
cat vpc-plan.md
```

</details>

---

### ⭐ Step 5 — Prove It: a Server in Your Own Public Subnet

```bash
source ~/codekerdos/labs/0307/env.sh && cd ~/codekerdos/labs/0307
SG=$(aws ec2 create-security-group --group-name ob-vpc-test-sg --description "0307 test: HTTP from all" --vpc-id "$VPC" \
  --tag-specifications "ResourceType=security-group,Tags=[{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0307}]" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$SG" --protocol tcp --port 80 --cidr 0.0.0.0/0 --query Return
echo "export SG=$SG" >> env.sh
ID=$(aws ec2 run-instances --image-id "$AMI" --instance-type t3.micro --subnet-id "$PUBA" --security-group-ids "$SG" \
  --user-data file://userdata.sh --metadata-options HttpTokens=required \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=ob-vpc-test-a},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0307}]" \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-running --instance-ids "$ID"
IP=$(aws ec2 describe-instances --instance-ids "$ID" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "export ID=$ID IP=$IP" >> env.sh
until curl -s --max-time 3 "http://$IP" | grep -q 'ob-vpc'; do echo "waiting for cloud-init…"; sleep 15; done
curl -s "http://$IP" | grep -o '<h1>.*</p>'
```

**🔍 Why it works:** the subnet hands out a public IP (`MapPublicIpOnLaunch`), the route table sends replies to
the internet gateway, and the security group allows port 80. Remove **any one** of those three and the page
times out. Notice there's no `--associate-public-ip-address` this time: the subnet decides.

✅ **Checkpoint:** `<h1>🛒 Orbit Bazaar in ob-vpc</h1><p>subnet subnet-…</p>` with your `ob-public-a` ID.

<details>
<summary>✅ <b>Click to view</b> — answer: <code>build-vpc.sh</code>, the whole network in one script (paste into your terminal: rebuilds or completes <code>ob-vpc</code> any time, safe to run again)</summary>

Labs 0308–0313 need this network. If you deleted it, or a step above went wrong, this script builds whatever is
missing, without duplicating what exists, and rewrites `env.sh`.

```bash
cat > ~/codekerdos/labs/0307/build-vpc.sh.tmp <<'BUILD_SH'
#!/usr/bin/env bash
# build-vpc.sh — builds (or completes) the Orbit Bazaar network from lab 0307. Safe to run again.
set -euo pipefail
export AWS_PAGER=""
R=$(aws configure get region 2>/dev/null || true); R=${AWS_REGION:-${R:-ap-south-1}}
W="$HOME/codekerdos/labs/0307"; mkdir -p "$W"
T='{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0307}'
find_id() { aws ec2 "describe-$1" --region "$R" --filters "Name=tag:Name,Values=$2" --query "$3" --output text; }

VPC=$(find_id vpcs ob-vpc 'Vpcs[0].VpcId')
if [ "$VPC" = None ]; then
  VPC=$(aws ec2 create-vpc --region "$R" --cidr-block 10.30.0.0/16 --tag-specifications "ResourceType=vpc,Tags=[{Key=Name,Value=ob-vpc},$T]" --query Vpc.VpcId --output text)
  aws ec2 wait vpc-available --region "$R" --vpc-ids "$VPC"
fi
aws ec2 modify-vpc-attribute --region "$R" --vpc-id "$VPC" --enable-dns-hostnames '{"Value":true}'

subnet() {   # subnet <name> <cidr> <az letter> <public: yes|no>  → prints the subnet ID
  local id; id=$(find_id subnets "$1" 'Subnets[0].SubnetId')
  if [ "$id" = None ]; then
    id=$(aws ec2 create-subnet --region "$R" --vpc-id "$VPC" --cidr-block "$2" --availability-zone "$R$3" \
      --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=$1},$T]" --query Subnet.SubnetId --output text)
  fi
  if [ "$4" = yes ]; then aws ec2 modify-subnet-attribute --region "$R" --subnet-id "$id" --map-public-ip-on-launch; fi
  echo "$id"
}
PUBA=$(subnet ob-public-a 10.30.1.0/24 a yes);   PUBB=$(subnet ob-public-b 10.30.2.0/24 b yes)
PRIVA=$(subnet ob-private-a 10.30.11.0/24 a no); PRIVB=$(subnet ob-private-b 10.30.12.0/24 b no)

IGW=$(find_id internet-gateways ob-igw 'InternetGateways[0].InternetGatewayId')
if [ "$IGW" = None ]; then
  IGW=$(aws ec2 create-internet-gateway --region "$R" --tag-specifications "ResourceType=internet-gateway,Tags=[{Key=Name,Value=ob-igw},$T]" --query InternetGateway.InternetGatewayId --output text)
fi
if [ "$(aws ec2 describe-internet-gateways --region "$R" --internet-gateway-ids "$IGW" --query 'InternetGateways[0].Attachments[0].VpcId' --output text)" != "$VPC" ]; then
  aws ec2 attach-internet-gateway --region "$R" --internet-gateway-id "$IGW" --vpc-id "$VPC"
fi

rtable() {   # rtable <name> → prints the route table ID
  local id; id=$(find_id route-tables "$1" 'RouteTables[0].RouteTableId')
  if [ "$id" = None ]; then
    id=$(aws ec2 create-route-table --region "$R" --vpc-id "$VPC" --tag-specifications "ResourceType=route-table,Tags=[{Key=Name,Value=$1},$T]" --query RouteTable.RouteTableId --output text)
  fi
  echo "$id"
}
PUBRT=$(rtable ob-public-rt); PRIVRT=$(rtable ob-private-rt)
aws ec2 create-route --region "$R" --route-table-id "$PUBRT" --destination-cidr-block 0.0.0.0/0 --gateway-id "$IGW" >/dev/null 2>&1 \
  || aws ec2 replace-route --region "$R" --route-table-id "$PUBRT" --destination-cidr-block 0.0.0.0/0 --gateway-id "$IGW"

use_rt() {   # use_rt <route table> <subnet>: associate, or move the subnet's association
  local assoc; assoc=$(aws ec2 describe-route-tables --region "$R" --filters "Name=association.subnet-id,Values=$2" \
    --query "RouteTables[0].Associations[?SubnetId=='$2'].RouteTableAssociationId | [0]" --output text)
  if [ "$assoc" = None ] || [ -z "$assoc" ]; then aws ec2 associate-route-table --region "$R" --route-table-id "$1" --subnet-id "$2" >/dev/null
  else aws ec2 replace-route-table-association --region "$R" --association-id "$assoc" --route-table-id "$1" >/dev/null; fi
}
use_rt "$PUBRT" "$PUBA"; use_rt "$PUBRT" "$PUBB"; use_rt "$PRIVRT" "$PRIVA"; use_rt "$PRIVRT" "$PRIVB"

cat > "$W/env.sh" <<EOF
export AWS_REGION=$R AWS_PAGER=""
export ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
export AMI=resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id
export VPC=$VPC
export PUBA=$PUBA PUBB=$PUBB PRIVA=$PRIVA PRIVB=$PRIVB
export IGW=$IGW PUBRT=$PUBRT PRIVRT=$PRIVRT
EOF
echo "✔ ob-vpc ready: $VPC · public $PUBA $PUBB · private $PRIVA $PRIVB · $IGW · $PUBRT / $PRIVRT"
BUILD_SH
mv ~/codekerdos/labs/0307/build-vpc.sh.tmp ~/codekerdos/labs/0307/build-vpc.sh && chmod +x ~/codekerdos/labs/0307/build-vpc.sh
~/codekerdos/labs/0307/build-vpc.sh
```

Running it after Steps 2–4 changes nothing and prints your IDs. (It rewrites `env.sh` without `SG`, `ID` and `IP`; add
them back with the `echo "export …" >> env.sh` lines of Step 5 if you need them.)

</details>

---

### 🚀 Step 6 — A Free Private Road to S3  ·  *stretch*

> 🎫 **Ticket OB-3072 · from the database team:** "Database backups in the private subnets must reach S3 without
> any internet access."

```bash
source ~/codekerdos/labs/0307/env.sh
aws ec2 create-vpc-endpoint --vpc-id "$VPC" --vpc-endpoint-type Gateway \
  --service-name "com.amazonaws.$AWS_REGION.s3" --route-table-ids "$PRIVRT" \
  --tag-specifications "ResourceType=vpc-endpoint,Tags=[{Key=Name,Value=ob-s3-endpoint},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0307}]" \
  --query 'VpcEndpoint.[VpcEndpointId,State]' --output text
sleep 5
aws ec2 describe-route-tables --route-table-ids "$PRIVRT" --query 'RouteTables[0].Routes[].[DestinationPrefixListId || DestinationCidrBlock,GatewayId]' --output text
```

**🔍 What happened:** the private route table got a route to a **prefix list** (`pl-…`: S3's address ranges in this
Region) through the endpoint (`vpce-…`). Instances in private subnets can now reach S3 over AWS's network, with no
internet gateway and no NAT gateway. **Gateway endpoints (S3, DynamoDB) are free**; other services need
*interface* endpoints, which are charged by the hour.

✅ **Checkpoint:** `vpce-… available`, and the private route table shows `pl-… vpce-…` next to `10.30.0.0/16 local`.

---

## 🧪 Fix-it: "The New Web Server in AZ c Is Unreachable"  ·  ~10 min

> 🎫 **Incident OB-3073:** "To spread across three AZs, a teammate added `ob-public-c` (10.30.3.0/24, AZ c) and
> launched `ob-web-c` into it with the same user data and security group. It's `running`, but nobody can open it."

Replay the teammate's work:

```bash
source ~/codekerdos/labs/0307/env.sh && cd ~/codekerdos/labs/0307
PUBC=$(aws ec2 create-subnet --vpc-id "$VPC" --cidr-block 10.30.3.0/24 --availability-zone "${AWS_REGION}c" \
  --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=ob-public-c},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0307}]" \
  --query Subnet.SubnetId --output text)
IDC=$(aws ec2 run-instances --image-id "$AMI" --instance-type t3.micro --subnet-id "$PUBC" --security-group-ids "$SG" \
  --user-data file://userdata.sh --metadata-options HttpTokens=required \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=ob-web-c},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0307}]" \
  --query 'Instances[0].InstanceId' --output text)
echo "export PUBC=$PUBC IDC=$IDC" >> env.sh
aws ec2 wait instance-running --instance-ids "$IDC"
aws ec2 describe-instances --instance-ids "$IDC" --query 'Reservations[0].Instances[0].[State.Name,PrivateIpAddress,PublicIpAddress]' --output text
```

1. The last line shows `running`, a private IP and **`None`**. What's the first problem, and which subnet
   setting causes it?
2. Even with a public IP it would still time out. Which route table does `ob-public-c` use? (Hint:
   `aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=$PUBC` prints nothing, so it uses
   the VPC's **main** route table. What routes does that one have?)
3. Fix the **subnet** for good (both problems), then get `ob-web-c` serving. Does fixing the subnet give the
   running instance a public IP?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. No public IP: `ob-public-c` has `MapPublicIpOnLaunch = False` (the default for new subnets), so the instance
   only got a private address. Nobody on the internet can even try to reach it.
2. With no explicit association, a subnet uses the VPC's **main** route table, which only has `10.30.0.0/16 →
   local`: no route to the internet gateway. A name with "public" in it doesn't make a subnet public.
3. The subnet setting only applies **at launch**, so the running instance keeps having no public IP: replace it.

```bash
source ~/codekerdos/labs/0307/env.sh && cd ~/codekerdos/labs/0307
aws ec2 describe-subnets --subnet-ids "$PUBC" --query 'Subnets[0].MapPublicIpOnLaunch'
aws ec2 describe-route-tables --filters Name=vpc-id,Values="$VPC" Name=association.main,Values=true --query 'RouteTables[0].Routes[].[DestinationCidrBlock,GatewayId]' --output text
aws ec2 associate-route-table --route-table-id "$PUBRT" --subnet-id "$PUBC" --query AssociationState.State --output text
aws ec2 modify-subnet-attribute --subnet-id "$PUBC" --map-public-ip-on-launch
aws ec2 terminate-instances --instance-ids "$IDC" --query 'TerminatingInstances[0].CurrentState.Name' --output text
IDC=$(aws ec2 run-instances --image-id "$AMI" --instance-type t3.micro --subnet-id "$PUBC" --security-group-ids "$SG" \
  --user-data file://userdata.sh --metadata-options HttpTokens=required \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=ob-web-c},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0307}]" \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-running --instance-ids "$IDC"
IPC=$(aws ec2 describe-instances --instance-ids "$IDC" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "export IDC=$IDC IPC=$IPC" >> env.sh
until curl -s --max-time 3 "http://$IPC" | grep -q 'ob-vpc'; do echo "waiting for cloud-init…"; sleep 15; done
curl -s "http://$IPC" | grep -o '<p>.*</p>'
```

`False`; the main table shows only `10.30.0.0/16 local`; `associated`; the new `ob-web-c` gets a public IP and
answers with `<p>subnet subnet-…</p>` (your `ob-public-c` ID).

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0307/incident.md <<'EOF'
Symptom: <what the instance looked like, and what users saw>
Cause:   <the two subnet problems>
Fix:     <what you changed on the subnet, why the instance had to be replaced, and the proof>
EOF
nano ~/codekerdos/labs/0307/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0307/incident.md <<'EOF'
Symptom: ob-web-c in the new subnet ob-public-c was running but had no public IP (None), so nobody could reach it
Cause:   ob-public-c had MapPublicIpOnLaunch=False and no route table association, so it used the main route table (only 10.30.0.0/16 local, no route to ob-igw): a private subnet with a public name
Fix:     associated ob-public-c with ob-public-rt (0.0.0.0/0 to the IGW) and enabled map-public-ip-on-launch; the setting only applies at launch, so I replaced ob-web-c; the new instance has a public IP and curl shows the page
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0307/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- VPCs are built from code (Terraform, Phase 7) from an **IP address plan** the whole company shares, so VPCs,
  offices and data centres never overlap.
- Private subnets usually reach the internet **outbound** through a **NAT gateway** in each AZ (for updates and
  external APIs). It costs about US$0.06 per hour per AZ plus data, which is why we skip it in this course and use
  free gateway endpoints for S3 instead.
- Three tiers are common: public (load balancers), private-app (servers) and private-data (databases).
- **VPC Flow Logs** record accepted and rejected traffic for security and troubleshooting (lab 0308 stretch).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0307
cat > ~/codekerdos/labs/0307/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0307 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0307/verify-result.txt for submission.
# Read-only: it only describes your AWS resources and never changes them. Run it BEFORE Cleanup.
# Works on Ubuntu (WSL2 or EC2), macOS and AWS CloudShell.
set -u
LAB=0307; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
sub()  { a ec2 describe-subnets --filters Name=tag:Name,Values="$1" Name=vpc-id,Values="$VPC" --query "Subnets[0].$2"; }
rtof() { a ec2 describe-route-tables --filters Name=association.subnet-id,Values="$(sub "$1" SubnetId)" --query 'RouteTables[0].Tags[?Key==`Name`]|[0].Value'; }
igwrt(){ a ec2 describe-route-tables --filters Name=tag:Name,Values="$1" --query 'RouteTables[0].Routes[?DestinationCidrBlock==`0.0.0.0/0`].GatewayId' | grep -q '^igw-'; }
web()  { a ec2 describe-instances --filters Name=tag:Name,Values="$1" Name=instance-state-name,Values=running --query 'Reservations[0].Instances[0].PublicIpAddress'; }
c_vpc()      { [ "$(a ec2 describe-vpcs --vpc-ids "$VPC" --query 'Vpcs[0].CidrBlock')" = 10.30.0.0/16 ] && [ "$(a ec2 describe-vpc-attribute --vpc-id "$VPC" --attribute enableDnsHostnames --query EnableDnsHostnames.Value)" = True ]; }
J="join(' ', [CidrBlock, AvailabilityZone, to_string(MapPublicIpOnLaunch)])"
c_subnets()  { [ "$(sub ob-public-a "$J")" = "10.30.1.0/24 ${AWS_REGION}a true" ] \
               && [ "$(sub ob-public-b "$J")" = "10.30.2.0/24 ${AWS_REGION}b true" ] \
               && [ "$(sub ob-private-a "$J")" = "10.30.11.0/24 ${AWS_REGION}a false" ] \
               && [ "$(sub ob-private-b "$J")" = "10.30.12.0/24 ${AWS_REGION}b false" ]; }
c_igw()      { [ "$(a ec2 describe-internet-gateways --filters Name=attachment.vpc-id,Values="$VPC" --query 'InternetGateways[0].Attachments[0].State')" = available ]; }
c_pubrt()    { igwrt ob-public-rt && [ "$(rtof ob-public-a)" = ob-public-rt ] && [ "$(rtof ob-public-b)" = ob-public-rt ]; }
c_privrt()   { ! igwrt ob-private-rt && [ "$(rtof ob-private-a)" = ob-private-rt ] && [ "$(rtof ob-private-b)" = ob-private-rt ]; }
c_test()     { local ip; ip=$(web ob-vpc-test-a); [ -n "$ip" ] && [ "$ip" != None ] && curl -fsS --max-time 5 "http://$ip" | grep -q "$(sub ob-public-a SubnetId)"; }
c_fixit()    { local ip; [ "$(rtof ob-public-c)" = ob-public-rt ] && [ "$(sub ob-public-c MapPublicIpOnLaunch)" = True ] \
               && ip=$(web ob-web-c) && [ "$ip" != None ] && curl -fsS --max-time 5 "http://$ip" | grep -q 'ob-vpc'; }
c_plan()     { filled "$DIR/vpc-plan.md" && grep -q 'vpc-' "$DIR/vpc-plan.md" && [ "$(grep -c 'subnet-' "$DIR/vpc-plan.md")" -ge 4 ]; }
c_incident() { incident "$DIR/incident.md"; }
c_endpoint() { [ "$(a ec2 describe-vpc-endpoints --filters Name=vpc-id,Values="$VPC" Name=service-name,Values="com.amazonaws.$AWS_REGION.s3" --query 'VpcEndpoints[0].State')" = available ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · account: …${ACCOUNT: -4} · $AWS_REGION"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "ob-vpc: 10.30.0.0/16 with DNS hostnames"           "Step 2" c_vpc
check 15 core    "Four subnets: CIDRs, AZs a/b, public IPs on public" "Step 3" c_subnets
check 10 core    "ob-igw attached to ob-vpc"                         "Step 4" c_igw
check 15 core    "ob-public-rt: 0.0.0.0/0 → IGW, public-a/b use it"   "Step 4" c_pubrt
check 10 core    "ob-private-rt: no internet route, private-a/b"     "Step 4" c_privrt
check 10 core    "Test server in ob-public-a serves the page"        "Step 5 (run verify before Cleanup)" c_test
check 10 core    "Fix-it: ob-public-c is public, ob-web-c answers"   "Fix-it question 3" c_fixit
check 5  core    "vpc-plan.md filled in"                             "Step 4: the answer block fills it in" c_plan
check 15 core    "incident.md has Symptom, Cause and Fix"            "Fix-it: fill in all three lines" c_incident
check 5  stretch "S3 gateway endpoint in ob-vpc"                     "Step 6" c_endpoint
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0307/verify.sh.tmp ~/codekerdos/labs/0307/verify.sh && chmod +x ~/codekerdos/labs/0307/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0307/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0307/verify.sh
```

| Check | Points |
|---|---|
| VPC, subnets, internet gateway | 35 |
| Route tables and associations | 25 |
| Test server and the Fix-it server answer | 20 |
| `vpc-plan.md` and `incident.md` | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0307/verify-result.txt`
2. `vpc-plan.md` and `incident.md` from `~/codekerdos/labs/0307`
3. A screenshot of the console's **Resource map** for `ob-vpc`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `InvalidSubnet.Conflict` | That CIDR already exists in the VPC (you ran the line twice) | Find it: `aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC`; or run `build-vpc.sh` |
| `InvalidParameterValue … availability zone` | Typo in the AZ | `${AWS_REGION}a` → `ap-south-1a` |
| `Resource.AlreadyAssociated` | The IGW is already attached, or the subnet already has a route table | Fine; check with the `describe-…` commands |
| Two VPCs called `ob-vpc` | Step 2 ran twice | Delete the empty one: `aws ec2 delete-vpc --vpc-id <id>`; keep the one in `env.sh` |
| Variables empty (`$VPC`, `$PUBA`…) | New terminal | `source ~/codekerdos/labs/0307/env.sh`, or run `build-vpc.sh` to rewrite it |
| Test page times out | One of public IP, route, SG missing | Climb the 0304 ladder: public IP? `0.0.0.0/0 → igw`? port 80 rule? |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`. Remove the servers and the Fix-it subnet; **keep `ob-vpc`** (subnets, route tables,
IGW, endpoint) for labs 0308–0313. It's free while empty.

```bash
source ~/codekerdos/labs/0307/env.sh
IDS=$(aws ec2 describe-instances --filters Name=tag:Lab,Values=0307 Name=instance-state-name,Values=pending,running,stopping,stopped --query 'Reservations[].Instances[].InstanceId' --output text)
echo "terminating: $IDS"
aws ec2 terminate-instances --instance-ids $IDS --query 'TerminatingInstances[].CurrentState.Name' --output text
aws ec2 wait instance-terminated --instance-ids $IDS
aws ec2 delete-security-group --group-id "$SG"
aws ec2 delete-subnet --subnet-id "$PUBC"
aws ec2 describe-subnets --filters Name=vpc-id,Values="$VPC" --query 'length(Subnets)'
```

The last line prints `4`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A **VPC** is your private network in a Region; **subnets** are slices of it, one AZ each.
- Plan CIDRs first: private ranges, no overlaps, room to grow. A `/24` gives **251** usable addresses.
- **Public subnet** = its route table has `0.0.0.0/0 → internet gateway` (+ instances need public IPs).
  **Private** = no such route. Names don't matter; routes do.
- A subnet without an explicit association uses the VPC's **main** route table.
- `MapPublicIpOnLaunch` applies only at launch.
- Gateway endpoints give private subnets free access to S3; NAT gateways give outbound internet (paid).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- **NAT gateways** (outbound internet for private subnets; about US$45 a month each)
- **IPv6** in VPCs (and egress-only internet gateways)
- VPC peering, Transit Gateway, Site-to-Site VPN, Direct Connect
- Interface endpoints (PrivateLink) for services other than S3/DynamoDB
- Elastic IPs and bring-your-own IP

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [How Amazon VPC works](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html)
- [Subnet CIDR blocks](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html)
- [Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) · [Internet gateways](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)
- [Gateway endpoints for S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0308 — A Two-Tier Network: Public Web, Private Data](0308-two-tier-network.md)
