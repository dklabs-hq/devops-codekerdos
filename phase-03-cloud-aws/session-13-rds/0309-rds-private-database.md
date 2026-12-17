# 0309 — RDS: A Private Database for Orbit Bazaar

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 13 · RDS | ⭐ Core 60 min (≈10 of them waiting for the database) · 🚀 Stretch 10 min | 🟡 Credits: `db.t4g.micro` + a `t3.micro` + one secret for about 2.5 hours ≈ US$0.15 of credits | Amazon RDS for PostgreSQL, DB subnet groups, Secrets Manager, IAM roles, EC2, Systems Manager |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Running PostgreSQL yourself means installing it, patching it, backing it up, watching its disk and replacing the
server when it dies. **Amazon RDS** does all of that for you: you choose the engine, the size and the network; AWS
runs it, backs it up every day, and lets you restore to any second of the last few days (lab 0310). Today the real
database replaces lab 0308's stand-in: **private**, **encrypted**, its password **generated and kept by Secrets
Manager**, and reachable only from the web tier.

| Piece | What it is | Today |
|---|---|---|
| **DB instance** | A managed database server | `ob-db`: PostgreSQL, `db.t4g.micro`, 20 GB, single-AZ |
| **DB subnet group** | Which subnets RDS may place the database in (at least two AZs) | `ob-db-subnets`: `ob-private-a` and `ob-private-b` |
| **Endpoint** | The DNS name apps connect to (never an IP: it can change) | `ob-db.xxxx.ap-south-1.rds.amazonaws.com:5432` |
| **Managed master password** | RDS generates the password and stores it in **Secrets Manager**; nobody types or sees it | Secret `rds!db-…` |
| **Automated backups** | Daily snapshot + transaction logs: restore to any second (lab 0310) | Kept 1 day (the Free plan's maximum) |
| **App role** | The app server's IAM role reads that one secret: no password on disk | `ob-app-role` |

> 💡 **Analogy:** RDS is a **serviced apartment** for your data: you choose the size and the floor (private
> subnet); housekeeping (AWS) patches, backs up and fixes the plumbing. The password is in a **locker** (Secrets
> Manager) only the right key card (the app's role) can open.

![Two-tier with RDS: the internet reaches the ob-app server in a public subnet; ob-app reads the database password from Secrets Manager with its role, then connects to ob-db in the private subnets (DB subnet group across ap-south-1a and 1b) on port 5432, allowed by ob-db-sg from ob-web-sg](images/0309-rds-two-tier.svg)

### Your scenario

> 🎫 **Ticket OB-3091 · from the CTO:** "Move the product catalogue to a managed PostgreSQL. Private subnets only,
> encrypted, backed up, and **nobody** knows the database password: the app gets it at runtime. The shop page must
> list the products from the database."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Create a DB subnet group and a private, encrypted RDS PostgreSQL instance from the CLI
- Let RDS manage the master password in Secrets Manager, and read it from an app through an IAM role
- Connect to RDS from inside the VPC, create a table and load data
- Read RDS facts: endpoint, engine version, storage, backups, Multi-AZ, deletion protection
- Diagnose an app that can't get its database credentials

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0307](../session-12-vpc/0307-vpc-from-scratch.md) and [0308](../session-12-vpc/0308-two-tier-network.md) done | `ob-vpc` with its subnets, and `ob-web-sg` + `ob-db-sg` in it (Step 0 recreates the SGs if they're gone) |
| Lab 0304's `ssm-run.sh` idea | Step 0 writes a copy for this lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.
> ⏱️ Creating a database takes 5–10 minutes: Step 1 starts it, Step 2 builds the app server while you wait.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0309
cat > ~/codekerdos/labs/0309/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0309 — Start here. Finds ob-vpc and its security groups (recreating ob-web-sg / ob-db-sg if missing),
# writes env.sh, the app server's user data template and ssm-run.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0309"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "signed in: account …${ACCOUNT: -4} as $(aws sts get-caller-identity --query Arn --output text | sed 's#.*:##'), region $AWS_REGION"
f() { aws ec2 "describe-$1" --filters "Name=tag:Name,Values=$2" --query "$3" --output text; }
VPC=$(f vpcs ob-vpc 'Vpcs[0].VpcId')
[ "$VPC" != None ] || { echo "  ✖ ob-vpc not found → run lab 0307's build-vpc.sh first"; exit 1; }
sg() { aws ec2 describe-security-groups --filters Name=vpc-id,Values="$VPC" Name=group-name,Values="$1" --query 'SecurityGroups[0].GroupId' --output text; }
T='{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0308}'
WEBSG=$(sg ob-web-sg); DBSG=$(sg ob-db-sg)
if [ "$WEBSG" = None ]; then
  WEBSG=$(aws ec2 create-security-group --group-name ob-web-sg --description "Orbit Bazaar web tier: HTTP from the internet" --vpc-id "$VPC" \
    --tag-specifications "ResourceType=security-group,Tags=[{Key=Name,Value=ob-web-sg},$T]" --query GroupId --output text)
  aws ec2 authorize-security-group-ingress --group-id "$WEBSG" --protocol tcp --port 80 --cidr 0.0.0.0/0 >/dev/null; ok "recreated ob-web-sg"
fi
if [ "$DBSG" = None ]; then
  DBSG=$(aws ec2 create-security-group --group-name ob-db-sg --description "Orbit Bazaar data tier: PostgreSQL from the web tier only" --vpc-id "$VPC" \
    --tag-specifications "ResourceType=security-group,Tags=[{Key=Name,Value=ob-db-sg},$T]" --query GroupId --output text)
  aws ec2 authorize-security-group-ingress --group-id "$DBSG" --protocol tcp --port 5432 --source-group "$WEBSG" >/dev/null; ok "recreated ob-db-sg"
fi
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export ACCOUNT=$ACCOUNT VPC=$VPC
export PUBA=$(f subnets ob-public-a 'Subnets[0].SubnetId')
export PRIVA=$(f subnets ob-private-a 'Subnets[0].SubnetId') PRIVB=$(f subnets ob-private-b 'Subnets[0].SubnetId')
export WEBSG=$WEBSG DBSG=$DBSG
export AMI=resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id
export PATH="$W:\$PATH"
EOF
ok "env.sh: ob-vpc $VPC, ob-web-sg $WEBSG, ob-db-sg $DBSG"

cat > userdata-app.tpl <<'UD'
#!/bin/bash
# Orbit Bazaar shop app on port 80. It finds the database with rds:DescribeDBInstances and reads the password
# from Secrets Manager with its instance role: no password on disk, in code or in this script.
set -euxo pipefail
apt-get update -y
apt-get install -y python3-boto3 python3-psycopg2 postgresql-client
mkdir -p /opt/ob
cat > /etc/ob-app.env <<'EOF'
AWS_REGION=__REGION__
DB_ID=ob-db
DB_SECRET_ARN=__SECRET_ARN__
EOF
cat > /opt/ob/db.py <<'EOF'
import json, os, boto3
REGION = os.environ["AWS_REGION"]
def settings():
    """Endpoint from RDS, user and password from Secrets Manager (asked every time: rotation-safe)."""
    db = boto3.client("rds", region_name=REGION).describe_db_instances(DBInstanceIdentifier=os.environ["DB_ID"])["DBInstances"][0]
    s = json.loads(boto3.client("secretsmanager", region_name=REGION).get_secret_value(SecretId=os.environ["DB_SECRET_ARN"])["SecretString"])
    return {"host": db["Endpoint"]["Address"], "port": db["Endpoint"]["Port"], "dbname": "orbit",
            "user": s["username"], "password": s["password"]}
EOF
cat > /opt/ob/app.py <<'EOF'
#!/usr/bin/env python3
"""Orbit Bazaar shop: lists products from PostgreSQL on RDS.  /health → JSON for checks."""
import json, psycopg2
from http.server import BaseHTTPRequestHandler, HTTPServer
from db import settings

class Shop(BaseHTTPRequestHandler):
    def reply(self, code, body, ctype="application/json"):
        data = body.encode()
        self.send_response(code); self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(data))); self.end_headers(); self.wfile.write(data)
    def do_GET(self):
        try:
            cfg = settings()
            conn = psycopg2.connect(connect_timeout=5, sslmode="require", **cfg)
            try:
                cur = conn.cursor(); cur.execute("SELECT sku, name, price_inr FROM products ORDER BY sku"); rows = cur.fetchall()
            finally:
                conn.close()
        except Exception as e:
            return self.reply(500, json.dumps({"db": "error", "error": f"{type(e).__name__}: {e}"[:400]}))
        if self.path.startswith("/health"):
            return self.reply(200, json.dumps({"db": "ok", "products": len(rows), "host": cfg["host"]}))
        items = "".join(f"<li>{sku} · {name} · ₹{price}</li>" for sku, name, price in rows)
        self.reply(200, "<!DOCTYPE html><html><head><meta charset='utf-8'><title>Orbit Bazaar</title></head>"
                        f"<body><h1>🛒 Orbit Bazaar</h1><ul>{items}</ul></body></html>", "text/html; charset=utf-8")
    def log_message(self, *args):
        pass

HTTPServer(("0.0.0.0", 80), Shop).serve_forever()
EOF
cat > /opt/ob/dbshell.sh <<'EOF'
#!/bin/bash
# dbshell.sh [psql options] — psql to the database, with the password fetched from Secrets Manager.
set -euo pipefail
set -a; . /etc/ob-app.env; set +a
eval "$(cd /opt/ob && python3 -c 'import db, shlex; c = db.settings(); print("export PGHOST=%s PGPORT=%s PGDATABASE=%s PGUSER=%s PGPASSWORD=%s PGSSLMODE=require" % tuple(shlex.quote(str(c[k])) for k in ("host", "port", "dbname", "user", "password")))')"
exec psql "$@"
EOF
cat > /opt/ob/seed.sql <<'EOF'
CREATE TABLE IF NOT EXISTS products (sku text PRIMARY KEY, name text NOT NULL, price_inr integer NOT NULL);
INSERT INTO products VALUES ('OB-1001', 'Shoe 42', 2199), ('OB-1002', 'Mug 7', 399), ('OB-1003', 'Lamp 3', 1299)
  ON CONFLICT (sku) DO NOTHING;
EOF
chmod +x /opt/ob/app.py /opt/ob/dbshell.sh
cat > /etc/systemd/system/ob-app.service <<'EOF'
[Unit]
Description=Orbit Bazaar shop app
After=network-online.target
[Service]
EnvironmentFile=/etc/ob-app.env
WorkingDirectory=/opt/ob
ExecStart=/usr/bin/python3 /opt/ob/app.py
Restart=always
[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload && systemctl enable --now ob-app
UD

cat > ssm-run.sh <<'EOF_SH'
#!/usr/bin/env bash
# ssm-run.sh "<command>" [instance-name]  — runs a shell command on a server through Systems Manager
# Run Command (as root, no SSH) and prints its output. Exit: the command's exit code.
set -euo pipefail
CMD=${1:?Usage: ssm-run.sh "<command>" [instance-name]}; NAME=${2:-ob-app}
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
ok "userdata-app.tpl and ssm-run.sh"
echo "READY — run: source ~/codekerdos/labs/0309/env.sh"
START_SH
mv ~/codekerdos/labs/0309/start-lab.sh.tmp ~/codekerdos/labs/0309/start-lab.sh && chmod +x ~/codekerdos/labs/0309/start-lab.sh && ~/codekerdos/labs/0309/start-lab.sh
```

</details>

```bash
source ~/codekerdos/labs/0309/env.sh && cd ~/codekerdos/labs/0309
cat > rds-facts.md <<'EOF'
# RDS facts — ob-db

Endpoint:            <…>
Port:                <…>
Engine and version:  <…>
Instance class:      <…>
Storage:             <size, type, encrypted>
Subnet group:        <name, subnets>
Publicly accessible: <…>
Multi-AZ:            <…>
Backup retention:    <days>
Master password:     <where it lives>
EOF
```

✅ **Checkpoint:** `env.sh: ob-vpc vpc-…, ob-web-sg sg-…, ob-db-sg sg-…` and `READY`.

> 🔁 **New terminal?** `source ~/codekerdos/labs/0309/env.sh`.

---

### ⭐ Step 1 — A Subnet Group and the Database (Start It Now)

```bash
source ~/codekerdos/labs/0309/env.sh && cd ~/codekerdos/labs/0309
aws rds create-db-subnet-group --db-subnet-group-name ob-db-subnets \
  --db-subnet-group-description "Orbit Bazaar private subnets for RDS" --subnet-ids "$PRIVA" "$PRIVB" \
  --tags Key=Project,Value=orbit-bazaar Key=Lab,Value=0309 --query 'DBSubnetGroup.Subnets[].SubnetAvailabilityZone.Name' --output text
SECRET=$(aws rds create-db-instance --db-instance-identifier ob-db \
  --engine postgres --db-instance-class db.t4g.micro \
  --allocated-storage 20 --storage-type gp3 --storage-encrypted \
  --db-name orbit --master-username obadmin --manage-master-user-password \
  --db-subnet-group-name ob-db-subnets --vpc-security-group-ids "$DBSG" --no-publicly-accessible \
  --no-multi-az --backup-retention-period 1 --deletion-protection --copy-tags-to-snapshot \
  --tags Key=Name,Value=ob-db Key=Project,Value=orbit-bazaar Key=Lab,Value=0309 \
  --query 'DBInstance.MasterUserSecret.SecretArn' --output text)
echo "export SECRET=$SECRET" >> env.sh && echo "$SECRET"
aws rds describe-db-instances --db-instance-identifier ob-db --query 'DBInstances[0].[DBInstanceStatus,EngineVersion]' --output text
```

**🔍 The options that matter**

| Option | Meaning |
|---|---|
| `--db-instance-class db.t4g.micro` | 2 vCPU (Graviton), 1 GiB: on the Free plan's list |
| `--allocated-storage 20 --storage-type gp3 --storage-encrypted` | 20 GB SSD, encrypted at rest with AWS's managed KMS key |
| `--manage-master-user-password` | RDS **generates** the password and stores it in **Secrets Manager** (and can rotate it). You never see it |
| `--db-subnet-group-name ob-db-subnets` | Only our private subnets |
| `--no-publicly-accessible` | No public DNS answer, no public IP: even a wide-open SG couldn't expose it |
| `--backup-retention-period 1` | Daily automated backups + logs for point-in-time restore (the Free plan allows 1 day; production uses 7–35) |
| `--deletion-protection` | `delete-db-instance` is refused until you turn it off: protection against the worst typo |
| `--no-multi-az` | One copy. **Multi-AZ** keeps a standby in another AZ with automatic failover (production, Paid plan) |

✅ **Checkpoint:** two AZs (`ap-south-1a ap-south-1b`), a secret ARN containing `rds!db-`, then `creating` and a
version such as `17.x`. Go straight on to Step 2: don't wait.

---

### ⭐ Step 2 — The App Server and Its Role (While the Database Builds)

```bash
source ~/codekerdos/labs/0309/env.sh && cd ~/codekerdos/labs/0309
cat > trust-ec2.json <<'EOF'
{ "Version": "2012-10-17",
  "Statement": [ { "Effect": "Allow", "Principal": { "Service": "ec2.amazonaws.com" }, "Action": "sts:AssumeRole" } ] }
EOF
cat > app-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "FindTheDatabase", "Effect": "Allow", "Action": "rds:DescribeDBInstances",
      "Resource": "arn:aws:rds:$AWS_REGION:$ACCOUNT:db:ob-db*" },
    { "Sid": "ReadTheDatabasePassword", "Effect": "Allow", "Action": "secretsmanager:GetSecretValue",
      "Resource": "$SECRET" }
  ]
}
EOF
aws iam create-role --role-name ob-app-role --assume-role-policy-document file://trust-ec2.json \
  --tags Key=Project,Value=orbit-bazaar Key=Lab,Value=0309 --query Role.Arn --output text
aws iam put-role-policy --role-name ob-app-role --policy-name ob-app-db-access --policy-document file://app-policy.json
aws iam attach-role-policy --role-name ob-app-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam create-instance-profile --instance-profile-name ob-app-profile --query InstanceProfile.Arn --output text
aws iam add-role-to-instance-profile --instance-profile-name ob-app-profile --role-name ob-app-role
sleep 10
sed -e "s#__REGION__#$AWS_REGION#" -e "s#__SECRET_ARN__#$SECRET#" userdata-app.tpl > userdata-app.sh
grep -E '^(AWS_REGION|DB_ID|DB_SECRET_ARN)=' userdata-app.sh
APPID=$(aws ec2 run-instances --image-id "$AMI" --instance-type t3.micro --subnet-id "$PUBA" --security-group-ids "$WEBSG" \
  --iam-instance-profile Name=ob-app-profile --user-data file://userdata-app.sh --metadata-options HttpTokens=required \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ob-app},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0309}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-running --instance-ids "$APPID"
APPIP=$(aws ec2 describe-instances --instance-ids "$APPID" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "export APPID=$APPID APPIP=$APPIP" >> env.sh && echo "$APPIP"
```

**🔍 What the app is allowed to do**

| Statement | Why exactly this |
|---|---|
| `rds:DescribeDBInstances` on `db:ob-db*` | Find the endpoint at runtime: no hard-coded hostname |
| `secretsmanager:GetSecretValue` on **this one secret** | Read the password, and no other secret in the account |
| `AmazonSSMManagedInstanceCore` | You manage the server with `ssm-run.sh`, no SSH |

The app server wears **`ob-web-sg`**, which is exactly what `ob-db-sg` trusts (lab 0308).

✅ **Checkpoint:** a role and a profile ARN; the three `AWS_REGION=… DB_ID=ob-db DB_SECRET_ARN=arn:…` lines; the
app server's public IP.

---

### ⭐ Step 3 — Database Ready? Connect and Load the Catalogue

```bash
source ~/codekerdos/labs/0309/env.sh && cd ~/codekerdos/labs/0309
aws rds wait db-instance-available --db-instance-identifier ob-db
aws rds describe-db-instances --db-instance-identifier ob-db \
  --query 'DBInstances[0].[DBInstanceStatus,Endpoint.Address,Endpoint.Port,PubliclyAccessible]' --output text
until [ "$(aws ssm describe-instance-information --filters Key=InstanceIds,Values="$APPID" --query 'InstanceInformationList[0].PingStatus' --output text)" = Online ]; do echo "waiting for SSM…"; sleep 10; done
until ssm-run.sh "test -x /opt/ob/dbshell.sh" 2>/dev/null; do echo "waiting for cloud-init…"; sleep 15; done
curl -s --max-time 10 "http://$APPIP/health"; echo
ssm-run.sh "/opt/ob/dbshell.sh -v ON_ERROR_STOP=1 -f /opt/ob/seed.sql"
ssm-run.sh "/opt/ob/dbshell.sh -c 'SELECT version();' -t" | head -1
ssm-run.sh "/opt/ob/dbshell.sh -c 'SELECT * FROM products;'"
curl -s "http://$APPIP/health"; echo
curl -s "http://$APPIP/" | grep -o '<li>[^<]*</li>'
```

**🔍 What happened**

| Output | Meaning |
|---|---|
| `available … ob-db.xxxx.ap-south-1.rds.amazonaws.com 5432 False` | Ready, at a private endpoint, not public |
| First `/health`: `"db": "error" … relation "products" does not exist` | The app reached the database and logged in: the table just isn't there yet |
| `CREATE TABLE`, `INSERT 0 3` | `dbshell.sh` fetched the password from Secrets Manager and ran the SQL with `psql` |
| `PostgreSQL 17.x on aarch64…` | A Graviton (ARM) server running the engine version RDS chose |
| `{"db": "ok", "products": 3, …}` | The whole chain works: web tier → role → secret → private database |

> 👀 **Console:** RDS → **Databases** → `ob-db`: **Connectivity & security** (endpoint, subnets, SG), **Monitoring**
> (CPU, connections), **Maintenance & backups**. Secrets Manager → `rds!db-…` (don't click *Retrieve secret value*:
> nobody needs to see it).

✅ **Checkpoint:** `{"db": "ok", "products": 3, "host": "ob-db.…"}` and three `<li>` lines with the products. Fill in
`rds-facts.md`.

<details>
<summary>✅ <b>Click to view</b> — answer: <code>rds-facts.md</code> filled in from your database (paste the whole block into your terminal)</summary>

```bash
source ~/codekerdos/labs/0309/env.sh && cd ~/codekerdos/labs/0309
D() { aws rds describe-db-instances --db-instance-identifier ob-db --query "DBInstances[0].$1" --output text; }
cat > rds-facts.md <<EOF
# RDS facts — ob-db

Endpoint:            $(D Endpoint.Address)
Port:                $(D Endpoint.Port)
Engine and version:  $(D Engine) $(D EngineVersion)
Instance class:      $(D DBInstanceClass)
Storage:             $(D AllocatedStorage) GB, $(D StorageType), encrypted: $(D StorageEncrypted)
Subnet group:        $(D DBSubnetGroup.DBSubnetGroupName) ($(D 'DBSubnetGroup.Subnets[].SubnetIdentifier' | tr '\t' ' '))
Publicly accessible: $(D PubliclyAccessible)
Multi-AZ:            $(D MultiAZ)
Backup retention:    $(D BackupRetentionPeriod) day(s)
Master password:     Secrets Manager, secret $(D MasterUserSecret.SecretArn | sed 's#.*:secret:##')
EOF
cat rds-facts.md
```

</details>

---

### 🚀 Step 4 — What Is the Database Doing? Metrics  ·  *stretch*

```bash
source ~/codekerdos/labs/0309/env.sh && cd ~/codekerdos/labs/0309
START=$(date -u -d '-30 min' +%Y-%m-%dT%H:%M:%SZ 2>/dev/null || date -u -v-30M +%Y-%m-%dT%H:%M:%SZ)
END=$(date -u +%Y-%m-%dT%H:%M:%SZ)
M() { printf '%-22s %s\n' "$1" "$(aws cloudwatch get-metric-statistics --namespace AWS/RDS --metric-name "$1" \
  --dimensions Name=DBInstanceIdentifier,Value=ob-db --start-time "$START" --end-time "$END" \
  --period 300 --statistics Maximum --query 'max_by(Datapoints, &Timestamp).Maximum' --output text)"; }
M CPUUtilization       | tee db-metrics.txt
M DatabaseConnections  | tee -a db-metrics.txt
M FreeStorageSpace     | tee -a db-metrics.txt
```

**🔍 Reading it:** RDS sends metrics to **CloudWatch** every minute for free: CPU in %, open connections, free disk
in bytes (about 19 GB free of 20). Session 14 turns metrics like these into alarms.

✅ **Checkpoint:** `db-metrics.txt` has three lines with numbers (CPU a few %, a few connections, ~2.0e10 bytes free).

---

## 🧪 Fix-it: "The Shop Says It Can't Get Its Database Password"  ·  ~10 min

> 🎫 **Incident OB-3092:** "Security tidied up IAM policies this morning and made them 'generic'. Since then the shop
> shows an error page. The database is `available` and the security groups didn't change."

Replay the tidy-up:

```bash
source ~/codekerdos/labs/0309/env.sh && cd ~/codekerdos/labs/0309
cat > app-policy-generic.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "FindTheDatabase", "Effect": "Allow", "Action": "rds:DescribeDBInstances",
      "Resource": "arn:aws:rds:$AWS_REGION:$ACCOUNT:db:ob-db*" },
    { "Sid": "ReadDatabaseSecrets", "Effect": "Allow", "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:$AWS_REGION:$ACCOUNT:secret:ob-db-*" }
  ]
}
EOF
aws iam put-role-policy --role-name ob-app-role --policy-name ob-app-db-access --policy-document file://app-policy-generic.json
sleep 15
curl -s "http://$APPIP/health" | python3 -m json.tool
```

1. Read the error in `/health`. Which AWS call fails, for which identity, and why?
2. Compare the policy's secret pattern with the real secret's ARN (`echo $SECRET`). Why doesn't it match?
3. Fix it with **least privilege**, and prove `/health` is `ok` again.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. `AccessDeniedException … GetSecretValue`: the role `assumed-role/ob-app-role/i-…` (the app server) isn't allowed
   to read the secret: *no identity-based policy allows the secretsmanager:GetSecretValue action*. The network and
   the database are fine; the app never got as far as connecting.
2. The pattern assumes secrets are named `ob-db-…`, but RDS names managed secrets **`rds!db-<id>`**, so
   `secret:ob-db-*` matches nothing.
3. Put back the policy that names **the exact secret ARN** (least privilege: this one secret, nothing else):

```bash
source ~/codekerdos/labs/0309/env.sh && cd ~/codekerdos/labs/0309
grep -o '"Resource": "[^"]*secret[^"]*"' app-policy.json
aws iam put-role-policy --role-name ob-app-role --policy-name ob-app-db-access --policy-document file://app-policy.json
sleep 15
curl -s "http://$APPIP/health"; echo
```

The `Resource` is your `arn:…:secret:rds!db-…` ARN, and `/health` says `{"db": "ok", "products": 3, …}`. (A wildcard
like `secret:rds!db-*` would also work, but it would let the app read **every** RDS database's password.)

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0309/incident.md <<'EOF'
Symptom: <what the shop and /health showed, and what was still fine>
Cause:   <the policy change, and why it matched nothing>
Fix:     <what you put back, and the proof>
EOF
nano ~/codekerdos/labs/0309/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0309/incident.md <<'EOF'
Symptom: the shop showed an error; /health returned db error AccessDeniedException on secretsmanager:GetSecretValue for assumed-role/ob-app-role; the database was available and the security groups unchanged
Cause:   the "generic" policy allowed GetSecretValue only on secret:ob-db-*, but RDS-managed secrets are named rds!db-<id>, so no statement matched and the default deny applied
Fix:     put-role-policy ob-app-db-access with app-policy.json again, allowing GetSecretValue on the exact secret ARN only; /health shows db ok with 3 products
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0309/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Databases run **Multi-AZ** (a synchronous standby in another AZ, automatic failover in about a minute), with
  backups kept 7–35 days, deletion protection on, and **read replicas** for read-heavy traffic.
- Apps connect as their **own database user** with only the rights they need, never as the master user. The master
  password is managed by Secrets Manager and **rotated** automatically.
- Connections are encrypted (`sslmode=require` or `verify-full`; RDS for PostgreSQL 15+ forces SSL by default).
- Engine upgrades and parameter changes happen in a **maintenance window**, tested first on a copy restored from a
  snapshot (lab 0310).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0309
cat > ~/codekerdos/labs/0309/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0309 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0309/verify-result.txt for submission.
# Read-only: it only describes your AWS resources and never changes them. Run it BEFORE Cleanup.
# Works on Ubuntu (WSL2 or EC2), macOS and AWS CloudShell.
set -u
LAB=0309; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
D() { a rds describe-db-instances --db-instance-identifier ob-db --query "DBInstances[0].$1"; }
VPC=$(a ec2 describe-vpcs --filters Name=tag:Name,Values=ob-vpc --query 'Vpcs[0].VpcId')
sgid() { a ec2 describe-security-groups --filters Name=vpc-id,Values="$VPC" Name=group-name,Values="$1" --query 'SecurityGroups[0].GroupId'; }
WEBSG=$(sgid ob-web-sg); DBSG=$(sgid ob-db-sg)
APPIP=$(a ec2 describe-instances --filters Name=tag:Name,Values=ob-app Name=instance-state-name,Values=running --query 'Reservations[0].Instances[0].PublicIpAddress')
c_subnets()  { local s; s=$(a rds describe-db-subnet-groups --db-subnet-group-name ob-db-subnets --query 'DBSubnetGroups[0].Subnets[].SubnetIdentifier')
               for n in ob-private-a ob-private-b; do printf '%s' "$s" | grep -q "$(a ec2 describe-subnets --filters Name=tag:Name,Values=$n --query 'Subnets[0].SubnetId')" || return 1; done; }
c_db()       { [ "$(D "join(',', [DBInstanceStatus, Engine, DBInstanceClass, to_string(PubliclyAccessible), to_string(StorageEncrypted), to_string(MultiAZ)])")" = "available,postgres,db.t4g.micro,false,true,false" ]; }
c_sg()       { [ "$(D 'VpcSecurityGroups[].VpcSecurityGroupId' | tr '\t' ' ')" = "$DBSG" ] \
               && [ "$(a ec2 describe-security-group-rules --filters Name=group-id,Values="$DBSG" --query 'SecurityGroupRules[?!IsEgress].[FromPort,ReferencedGroupInfo.GroupId]' | tr '\t' ' ')" = "5432 $WEBSG" ]; }
c_secret()   { D MasterUserSecret.SecretArn | grep -q ':secret:rds!db-'; }
c_backup()   { [ "$(D BackupRetentionPeriod)" -ge 1 ] && [ "$(D DeletionProtection)" = True ]; }
c_app()      { local h; h=$(curl -fsS --max-time 10 "http://$APPIP/health") && printf '%s' "$h" | grep -q '"db": "ok"' && printf '%s' "$h" | grep -q '"products": 3'; }
c_policy()   { local p; p=$(aj iam get-role-policy --role-name ob-app-role --policy-name ob-app-db-access --query PolicyDocument)
               printf '%s' "$p" | grep -q "\"Resource\": \"$(D MasterUserSecret.SecretArn)\"" && ! printf '%s' "$p" | grep -qE '"(secretsmanager:\*|\*)"'; }
c_facts()    { filled "$DIR/rds-facts.md" && grep -q '^Endpoint: *ob-db\.' "$DIR/rds-facts.md" && [ "$(grep -cE '^[A-Za-z -]+:[[:space:]]+[^[:space:]]' "$DIR/rds-facts.md")" -ge 10 ]; }
c_incident() { incident "$DIR/incident.md"; }
c_metrics()  { [ "$(grep -cE '^(CPUUtilization|DatabaseConnections|FreeStorageSpace) +[0-9]' "$DIR/db-metrics.txt")" -eq 3 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · account: …${ACCOUNT: -4} · $AWS_REGION"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "ob-db-subnets: the two private subnets"           "Step 1: create-db-subnet-group" c_subnets
check 15 core    "ob-db: available, PostgreSQL, micro, private, encrypted" "Step 1: create-db-instance options" c_db
check 10 core    "ob-db uses ob-db-sg: 5432 from ob-web-sg only"    "Step 1 and lab 0308" c_sg
check 10 core    "Master password managed by Secrets Manager"       "Step 1: --manage-master-user-password" c_secret
check 10 core    "Automated backups on, deletion protection on"     "Step 1: --backup-retention-period 1 --deletion-protection" c_backup
check 15 core    "The app lists 3 products from RDS (/health ok)"   "Step 3: seed.sql through dbshell.sh" c_app
check 10 core    "App role reads exactly the DB secret"             "Fix-it: put back app-policy.json" c_policy
check 5  core    "rds-facts.md: ten lines, no <blanks>"             "Step 3: the answer block fills it in" c_facts
check 15 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 5  stretch "db-metrics.txt: three RDS metrics"                "Step 4" c_metrics
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0309/verify.sh.tmp ~/codekerdos/labs/0309/verify.sh && chmod +x ~/codekerdos/labs/0309/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0309/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0309/verify.sh
```

| Check | Points |
|---|---|
| Subnet group, database settings, security group | 35 |
| Managed password, backups, deletion protection | 20 |
| App works end to end, least-privilege role | 25 |
| `rds-facts.md` and `incident.md` | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0309/verify-result.txt`
2. `rds-facts.md`, `app-policy.json` and `incident.md` from `~/codekerdos/labs/0309`
3. A browser screenshot of `http://<app IP>/` listing the three products

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `DBSubnetGroupDoesNotCoverEnoughAZs` | The subnet group needs subnets in two AZs | Both `$PRIVA` and `$PRIVB` (1a and 1b) |
| `InvalidParameterCombination … instance class` or *not eligible for the free plan* | Class or option not allowed on the Free plan | `db.t4g.micro` (or `db.t3.micro`), single-AZ, 20 GB, retention 1 |
| `DBInstanceAlreadyExists` | You ran Step 1 twice | Fine; get the secret: `SECRET=$(aws rds describe-db-instances --db-instance-identifier ob-db --query 'DBInstances[0].MasterUserSecret.SecretArn' --output text)` and add it to `env.sh` |
| `/health`: `OperationalError … timeout expired` | Network: `ob-db-sg` doesn't trust the app's SG, or the app doesn't wear `ob-web-sg` | `describe-security-group-rules` for `$DBSG`; the instance's SGs |
| `/health`: `AccessDeniedException` | The role can't read the secret (the Fix-it) | `app-policy.json` with the exact ARN |
| `/health`: `relation "products" does not exist` | Not seeded yet | Run the `seed.sql` line of Step 3 |
| `curl … /health` refused | cloud-init still installing packages | Wait; the `until … dbshell.sh` line waits for it |
| `waiting for SSM…` never ends | Wrong instance profile, or the role isn't ready | `describe-instances … IamInstanceProfile`; wait a minute |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**Keep everything for lab 0310** (same session): it restores this database. 0310's Cleanup removes all of Session 13.
Stopping here? Run **0310's Cleanup block** now: a database left running uses credits every hour.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- RDS = managed database: you pick engine, class, storage, network; AWS patches, backs up and replaces hardware.
- A **DB subnet group** (private subnets, two AZs) + `--no-publicly-accessible` + a data-tier SG = a private database.
- `--manage-master-user-password`: Secrets Manager holds the password; apps read it through an **IAM role**, at runtime.
- Connect to the **endpoint** name, never an IP. Encryption at rest is one flag; use SSL in transit.
- Production: Multi-AZ, longer backup retention, deletion protection, per-app DB users, rotation.
- `AccessDenied` from inside an app is an IAM problem, not a network one: read the full error.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- **Multi-AZ** deployments and failover tests; **read replicas**
- **Aurora** (AWS's cloud-native MySQL/PostgreSQL) and Aurora Serverless
- Parameter groups, option groups, Performance Insights, Enhanced Monitoring
- IAM database authentication and RDS Proxy (connection pooling for Lambda)
- Secrets rotation schedules and per-app database users

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Creating an Amazon RDS DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CreateDBInstance.html)
- [Working with a DB instance in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html)
- [Password management with Amazon RDS and Secrets Manager](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-secrets-manager.html)
- [Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0310 — Snapshots and Point-in-Time Restore: Undo a Disaster](0310-rds-backup-restore.md)
