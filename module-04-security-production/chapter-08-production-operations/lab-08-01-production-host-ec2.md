# Lab 08-01 — A Production Docker Host on AWS EC2

| Module | Chapter | Lecture | Duration | Cost | Tools |
|---|---|---|---|---|---|
| 4 · Security & Production | 8 · Production Operations | L15 | 120 min (15 demo · 75 lab · 20 break-it · 10 recap) | 🟡 Low-cost · about US$0.10–0.20 per session (t3.medium + 20 GB gp3 in ap-south-1) — **stop the instance after class** | WSL2, AWS CLI v2, Session Manager plugin, EC2, IAM, S3, SSM Parameter Store, ECR, Cosign, Docker Compose |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: "It works on my laptop" is not a production plan

Orbit Bazaar's images are hardened, scanned, signed and stored in ECR. Now they need a **home**: a server
that anyone can rebuild from scripts, that nobody can reach from the internet except through the front
door, that holds **no passwords or keys on disk it did not fetch itself**, that comes back by itself after
a reboot — and that refuses to run any image the platform team did not sign.

| Restaurant | Production host | What it means |
|---|---|---|
| A kitchen built from the same blueprint in every city | **User data** script | The server installs and configures Docker itself at first boot — no hand-made servers |
| Staff badges that open only the doors they need | **IAM instance profile** | The server gets short-lived AWS credentials to *read* ECR, S3 and one secret path — nothing else |
| No back door to the street | **Security Group with no inbound rules** + **Session Manager** | No SSH port, no key pairs; admins get in through AWS, and every session is logged |
| The safe's combination is fetched, never written on the wall | **SSM Parameter Store** (SecureString) | The database password lives in AWS, encrypted; the server fetches it at deploy time |
| The head chef checks the seal on every delivery | **`deploy.sh`** with `cosign verify` | Unsigned or tampered images are refused **before** anything starts |
| Yesterday's menu is kept until today's is proven | **Releases by digest** + `current` link | Rollback = deploy the previous release again — same bytes, seconds |

![A production Docker host: the laptop builds, signs and uploads a release bundle to S3 and stores the database password in Parameter Store; an EC2 instance in the default VPC has a security group with no inbound rules, an instance profile with ECR read-only, SSM core and an inline policy for one S3 prefix and one parameter path; Docker is installed by user data; deploy.sh verifies signatures, pins digests and starts the Compose stack; admins connect through Session Manager and port forwarding](images/lab-08-01-production-host.svg)

> **🤔 Quick check — there is no SSH port. How do you get a shell on the server?**
>
> With **AWS Systems Manager Session Manager**. The SSM agent on the server opens an *outbound*
> connection to AWS; your `aws ssm start-session` rides on that. Access is controlled by IAM, sessions
> can be logged, and there is no port 22 for the internet to attack and no private key to lose.

### Naming

| Resource | Name |
|---|---|
| Lab folder (laptop) | `~/labs/lab-08-01` |
| IAM | role `ob-docker-host-role`, instance profile `ob-docker-host-profile`, inline policy `ob-release-read` |
| Security Group | `ob-docker-host-sg` (no inbound rules) |
| EC2 instance | tag `Name=ob-docker-host`, `t3.medium`, Ubuntu 24.04, 20 GB gp3 encrypted |
| S3 bucket | `ob-releases-<account>-ap-south-1` → `bootstrap/`, `releases/<version>.tar.gz` |
| Parameter | `/orbit-bazaar/prod/db_password` (SecureString) |
| Server layout | `/opt/orbit-bazaar/{bin,secrets,releases/<v>,current → releases/<v>}`, `cosign.pub`, `deploy.log` |

### Your Scenario

***Orbit Bazaar*** (a fictional company) launches its Diwali sale in four weeks. Until now the stack has only
run on laptops. You are building the first production server — and the scripts that make the second one
boring.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Create an IAM role and instance profile with least-privilege access to ECR, S3 and Parameter Store
- Launch an EC2 instance with IMDSv2, an encrypted disk, no inbound ports and Docker installed by user data
- Configure the Docker daemon for production (`daemon.json`) and pull from ECR without stored passwords
- Connect with Session Manager and reach a private port with SSM port forwarding
- Ship a release as a bundle, verify every image signature on the server, and deploy by digest
- Prove reboot survival, update to a new release and roll back

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- Lab 07-01 and Lab 07-02 completed: ECR repositories with `1.3.0` images, `cosign.key`, `cosign.pub`,
  `cosign.password` in `~/labs/lab-07-02`, and `~/labs/orbit-bazaar` with `compose.secure.yaml`
- AWS CLI v2 with permissions for EC2, IAM, S3, SSM and ECR in your training account

```bash
aws sts get-caller-identity --query Arn --output text
ls ~/labs/lab-07-02/cosign.{key,pub,password} ~/labs/orbit-bazaar/compose.{yaml,prod.yaml,secure.yaml}
aws ecr describe-images --region ap-south-1 --repository-name ob/catalog-api --image-ids imageTag=1.3.0 --query 'imageDetails[0].imageDigest' --output text
```

✅ **Checkpoint:** your ARN, six files listed, and a `sha256:…` digest.

### Install the Session Manager plugin (once, in WSL)

```bash
curl -fsSL -o /tmp/session-manager-plugin.deb "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb"
sudo dpkg -i /tmp/session-manager-plugin.deb && session-manager-plugin --version
```

✅ **Checkpoint:** a version number such as `1.2.x`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
Laptop (WSL2)                                  AWS · ap-south-1 · default VPC
─────────────                                  ─────────────────────────────────────────────────────────
make-release.sh 1.3.0 ──► S3 ob-releases-…/releases/1.3.0.tar.gz        ECR ob/* (signed digests)
put-parameter       ──► SSM /orbit-bazaar/prod/db_password                   ▲ pull (ecr-login helper)
aws ssm start-session ─────────────────────────┐                             │
                                               ▼                             │
                         EC2 ob-docker-host  (t3.medium · Ubuntu 24.04 · IMDSv2 hop 1 · gp3 encrypted)
                           SG ob-docker-host-sg: inbound NONE · outbound default (all)
                           role: AmazonSSMManagedInstanceCore + AmazonEC2ContainerRegistryReadOnly + ob-release-read
                           user data → Docker Engine + daemon.json + ecr-login + cosign + aws-cli
                           /opt/orbit-bazaar/bin/deploy.sh <v>: fetch → verify all signatures → pull → up --wait → current
                           orbit-bazaar-prod: postgres · redis · catalog-api · orders-api · notifier-worker · storefront 127.0.0.1:9080
Browser  http://localhost:19080  ◄── SSM port forwarding ──► 127.0.0.1:9080 on the host
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

### Step 0 — Variables

```bash
export WORK=~/labs/lab-08-01
export APP=~/labs/orbit-bazaar
export AWS_REGION=ap-south-1
export ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
export ECR="$ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com"
export BUCKET="ob-releases-$ACCOUNT-$AWS_REGION"
export COSIGN_PASSWORD=$(cat ~/labs/lab-07-02/cosign.password)
mkdir -p "$WORK" && cd "$WORK"
printf 'ECR=%s\nBUCKET=%s\n' "$ECR" "$BUCKET"
aws ecr get-login-password --region "$AWS_REGION" | docker login --username AWS --password-stdin "$ECR"
```

✅ **Checkpoint:** both names printed with your 12-digit account ID, and `Login Succeeded` (Cosign uses
this login to store signatures in ECR).

---

## Part A — The Server's Identity and Front Door  ·  ~20 min

> 🎫 **Ticket DKR-801 · from the security team:** "The production server gets no SSH, no stored AWS
> keys and no inbound ports. It may read our images, our release bundles and one secret — nothing more."

### Step 1 — Release Bucket and the Secret

```bash
aws s3api create-bucket --bucket "$BUCKET" --region "$AWS_REGION" \
  --create-bucket-configuration LocationConstraint="$AWS_REGION" --query Location --output text
aws s3api put-public-access-block --bucket "$BUCKET" --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3api put-bucket-tagging --bucket "$BUCKET" --tagging 'TagSet=[{Key=Application,Value=orbit-bazaar}]'

aws ssm put-parameter --region "$AWS_REGION" --name /orbit-bazaar/prod/db_password --type SecureString \
  --value "$(openssl rand -hex 16)" --tags Key=Application,Value=orbit-bazaar --query Version --output text
aws ssm get-parameter --region "$AWS_REGION" --name /orbit-bazaar/prod/db_password --query 'Parameter.[Type,Version]' --output text
```

**🔍 What the commands do:** the bucket holds release bundles (compose files, never secrets); public
access is blocked explicitly. The **production** database password is new — it never existed on a
laptop — and is stored as a `SecureString`, encrypted with the AWS-managed KMS key.

### Step 2 — Role, Policies and Instance Profile

```bash
cat > trust.json <<'EOF'
{ "Version": "2012-10-17",
  "Statement": [ { "Effect": "Allow", "Principal": { "Service": "ec2.amazonaws.com" }, "Action": "sts:AssumeRole" } ] }
EOF
cat > release-read.json <<EOF
{ "Version": "2012-10-17",
  "Statement": [
    { "Sid": "ReadReleaseBundles", "Effect": "Allow", "Action": "s3:GetObject",
      "Resource": ["arn:aws:s3:::$BUCKET/releases/*", "arn:aws:s3:::$BUCKET/bootstrap/*"] },
    { "Sid": "ReadProdSecrets", "Effect": "Allow", "Action": ["ssm:GetParameter", "ssm:GetParameters"],
      "Resource": "arn:aws:ssm:$AWS_REGION:$ACCOUNT:parameter/orbit-bazaar/prod/*" } ] }
EOF
aws iam create-role --role-name ob-docker-host-role --assume-role-policy-document file://trust.json \
  --tags Key=Application,Value=orbit-bazaar --query Role.Arn --output text
aws iam attach-role-policy --role-name ob-docker-host-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam attach-role-policy --role-name ob-docker-host-role --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly
aws iam put-role-policy --role-name ob-docker-host-role --policy-name ob-release-read --policy-document file://release-read.json
aws iam create-instance-profile --instance-profile-name ob-docker-host-profile --query InstanceProfile.Arn --output text
aws iam add-role-to-instance-profile --instance-profile-name ob-docker-host-profile --role-name ob-docker-host-role
aws iam list-attached-role-policies --role-name ob-docker-host-role --query 'AttachedPolicies[].PolicyName' --output text
```

**🔍 What the commands do**

- The **trust policy** says *who may wear* the role: only the EC2 service, on behalf of an instance.
- Two AWS-managed policies: **SSM core** (Session Manager and Run Command work) and **ECR read-only**
  (pull, never push or delete). The inline policy allows exactly two S3 prefixes and one parameter path.
- An **instance profile** is the container that attaches a role to an instance. The server receives
  credentials that rotate automatically — nothing is ever written in a file.

### Step 3 — A Security Group With No Way In

```bash
export VPC=$(aws ec2 describe-vpcs --region "$AWS_REGION" --filters Name=is-default,Values=true --query 'Vpcs[0].VpcId' --output text)
export SUBNET=$(aws ec2 describe-subnets --region "$AWS_REGION" --filters Name=vpc-id,Values="$VPC" Name=default-for-az,Values=true --query 'Subnets[0].SubnetId' --output text)
export SG=$(aws ec2 create-security-group --region "$AWS_REGION" --group-name ob-docker-host-sg --vpc-id "$VPC" \
  --description "Orbit Bazaar Docker host - no inbound, admin via SSM" \
  --tag-specifications 'ResourceType=security-group,Tags=[{Key=Application,Value=orbit-bazaar}]' --query GroupId --output text)
aws ec2 describe-security-groups --region "$AWS_REGION" --group-ids "$SG" \
  --query 'SecurityGroups[0].{inbound:length(IpPermissions), outbound:IpPermissionsEgress[0].IpRanges[0].CidrIp}' --output table
printf 'VPC=%s SUBNET=%s SG=%s\n' "$VPC" "$SUBNET" "$SG" | tee network.txt
```

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Bucket | Step 1 | `http://ob-releases-…s3.amazonaws.com/` and public access blocked |
| Secret | Step 1 | `SecureString  1` |
| Role | Step 2 | `AmazonSSMManagedInstanceCore  AmazonEC2ContainerRegistryReadOnly` |
| Front door | Step 3 | `inbound 0`, `outbound 0.0.0.0/0` |

> 🏢 **Production note:** a real host would sit in a **private subnet** behind a load balancer, with VPC
> endpoints for ECR, S3 and SSM instead of internet egress. The default VPC keeps this lab short — the
> Architect Extension discusses the full picture.

Ticket DKR-801 is done.

---

## Part B — A Server Built by Script  ·  ~25 min

> 🎫 **Ticket DKR-802 · from the platform lead:** "If this server dies at 2 a.m., the on-call engineer
> must get an identical one with one command. No hand-installed anything."

### Step 4 — The User Data Script

<details>
<summary>👉 <b>Click to view</b> — create <code>user-data.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/user-data.sh" <<'USERDATA'
#!/bin/bash
# Orbit Bazaar Docker host — first-boot setup (runs once, as root). Log: /var/log/cloud-init-output.log
set -euxo pipefail
export DEBIAN_FRONTEND=noninteractive

# 1. Docker's daemon configuration — written BEFORE Docker is installed so the first start uses it
mkdir -p /etc/docker
cat > /etc/docker/daemon.json <<'JSON'
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" },
  "live-restore": true,
  "no-new-privileges": true
}
JSON

# 2. Docker Engine from Docker's own repository
apt-get update
apt-get install -y ca-certificates curl amazon-ecr-credential-helper
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  > /etc/apt/sources.list.d/docker.list
apt-get update
apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl enable --now docker
usermod -aG docker ubuntu

# 3. Tools: AWS CLI, Cosign (same version as the laptop that signs)
snap install aws-cli --classic
curl -fsSL -o /usr/local/bin/cosign "https://github.com/sigstore/cosign/releases/download/__COSIGN_VERSION__/cosign-linux-amd64"
chmod 755 /usr/local/bin/cosign

# 4. ECR without passwords: Docker asks the credential helper, which uses the instance role
install -d -o ubuntu -g ubuntu -m 700 /home/ubuntu/.docker
echo '{ "credHelpers": { "__ECR__": "ecr-login" } }' > /home/ubuntu/.docker/config.json
chown ubuntu:ubuntu /home/ubuntu/.docker/config.json

# 5. Application layout
install -d -o ubuntu -g ubuntu -m 750 /opt/orbit-bazaar /opt/orbit-bazaar/bin /opt/orbit-bazaar/releases
install -d -o ubuntu -g ubuntu -m 700 /opt/orbit-bazaar/secrets
echo "bootstrap complete $(date -Is)" > /var/log/ob-bootstrap.done
USERDATA

COSIGN_VERSION=$(cosign version 2>/dev/null | awk '/GitVersion/{print $2}')
sed -i "s|__COSIGN_VERSION__|$COSIGN_VERSION|; s|__ECR__|$ECR|" "$WORK/user-data.sh"
grep -nE 'releases/download|credHelpers' "$WORK/user-data.sh"
```

</details>

**🔍 What the script does**

| Setting | Why |
|---|---|
| `log-opts max-size 10m, max-file 3` | Container logs can never fill the disk (30 MB per container at most) |
| `live-restore: true` | Containers keep running while the Docker daemon restarts or is upgraded |
| `no-new-privileges: true` | The Lab 07-01 setuid protection becomes the default for **every** container |
| `amazon-ecr-credential-helper` + `credHelpers` | `docker pull` from ECR asks the helper, which uses the instance role — no `docker login`, no token in a file |
| Cosign pinned to the laptop's version | Signing and verifying use the same tool version |

### Step 5 — Launch the Instance

```bash
AMI=$(aws ssm get-parameter --region "$AWS_REGION" \
  --name /aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id --query Parameter.Value --output text)
echo "AMI: $AMI"
sleep 10   # a new instance profile takes a few seconds to become usable
export IID=$(aws ec2 run-instances --region "$AWS_REGION" --image-id "$AMI" --instance-type t3.medium \
  --subnet-id "$SUBNET" --security-group-ids "$SG" --iam-instance-profile Name=ob-docker-host-profile \
  --metadata-options HttpTokens=required,HttpPutResponseHopLimit=1,HttpEndpoint=enabled \
  --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=20,VolumeType=gp3,Encrypted=true,DeleteOnTermination=true}' \
  --user-data file://user-data.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ob-docker-host},{Key=Application,Value=orbit-bazaar},{Key=Environment,Value=prod-training}]' \
                       'ResourceType=volume,Tags=[{Key=Application,Value=orbit-bazaar}]' \
  --query 'Instances[0].InstanceId' --output text)
echo "$IID" | tee instance-id.txt
aws ec2 wait instance-status-ok --region "$AWS_REGION" --instance-ids "$IID" && echo "instance healthy"
aws ssm describe-instance-information --region "$AWS_REGION" --filters Key=InstanceIds,Values="$IID" \
  --query 'InstanceInformationList[0].[PingStatus,PlatformName,PlatformVersion]' --output text
```

**🔍 What the command does**

- The AMI ID comes from Canonical's **public SSM parameter** — always the current patched Ubuntu 24.04,
  never a hard-coded ID that goes stale.
- `HttpTokens=required` enforces **IMDSv2** (session tokens for the metadata service — blocks a whole
  class of SSRF credential theft). `HttpPutResponseHopLimit=1` means the token answer cannot travel
  one network hop further — **into a container**. Your containers cannot borrow the server's role.
- The root disk is **encrypted** and deleted with the instance. Tags make cost and ownership visible.
- `instance-status-ok` takes 2–4 minutes. The SSM line says `Online` once the agent has registered.

✅ **Checkpoint:** an instance ID `i-…`, `instance healthy`, and `Online  Ubuntu  24.04`.

### Step 6 — Get In Without SSH

```bash
aws ssm start-session --region "$AWS_REGION" --target "$IID"
```

You are now in a shell **on the server** (as `ssm-user`). Run:

```bash
sudo -iu ubuntu
cloud-init status --wait; cat /var/log/ob-bootstrap.done
docker version --format 'client {{.Client.Version}} · server {{.Server.Version}}'
docker info --format 'live-restore={{.LiveRestoreEnabled}} logging={{.LoggingDriver}} storage={{.Driver}}'
cat /etc/docker/daemon.json; cosign version | grep GitVersion; aws --version
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 60')
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/; echo
```

**🔍 What the commands do**

- `cloud-init status --wait` blocks until user data finished; `ob-bootstrap.done` proves it ran to the end.
- The host gets an IMDSv2 token and sees its role `ob-docker-host-role`. Whether a **container** can do
  the same is tested in Step 10, once the stack runs.

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| Bootstrap | `status: done` and `bootstrap complete …` |
| Docker | Client and server `29.x`; `live-restore=true logging=json-file` |
| Host IMDS | `ob-docker-host-role` |

Type `exit` twice to leave. Ticket DKR-802 is done.

---

## Part C — A Release the Server Can Trust  ·  ~25 min

> 🎫 **Ticket DKR-803 · from the security team:** "The server must check every image's signature itself
> — with a public key it already trusts, not one that came in the same package."

### Step 7 — `deploy.sh` and the Trust Anchor

<details>
<summary>👉 <b>Click to view</b> — create <code>deploy.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/deploy.sh" <<'DEPLOY_SH'
#!/usr/bin/env bash
# Orbit Bazaar — deploy a release on this host:   deploy.sh <version>
#   1 fetch the bundle from S3 (once)   2 every image pinned by digest AND signed   3 pull   4 up --wait   5 current → release
set -euo pipefail
V="${1:?usage: deploy.sh <version>}"
BASE=/opt/orbit-bazaar; REL="$BASE/releases/$V"; REGION="${AWS_REGION:-ap-south-1}"
ACCOUNT=$(aws sts get-caller-identity --query Account --output text); BUCKET="ob-releases-$ACCOUNT-$REGION"

if [ ! -f "$REL/compose.digests.yaml" ]; then
  mkdir -p "$REL"
  aws s3 cp --region "$REGION" --only-show-errors "s3://$BUCKET/releases/$V.tar.gz" - | tar -xz -C "$REL"
fi
cd "$REL"

FAIL=0
N_IMG=$(grep -cE '^[[:space:]]+image:' compose.digests.yaml || true)
N_PIN=$(grep -cE '^[[:space:]]+image: [^ ]+@sha256:[0-9a-f]{64}$' compose.digests.yaml || true)
if [ "$N_IMG" -eq 0 ] || [ "$N_IMG" -ne "$N_PIN" ]; then echo "REJECTED  $((N_IMG - N_PIN)) image(s) not pinned by digest"; FAIL=1; fi
for REF in $(grep -oE '[^ ]+@sha256:[0-9a-f]{64}' compose.digests.yaml); do
  if cosign verify --key "$BASE/cosign.pub" "$REF" >/dev/null 2>&1; then echo "VERIFIED  $REF"
  else echo "REJECTED  $REF"; FAIL=1; fi
done
if [ "$FAIL" -ne 0 ]; then echo "DEPLOY ABORTED — release $V was not started"; exit 1; fi

ln -sfn "$BASE/secrets" "$REL/secrets"
C="docker compose -p orbit-bazaar-prod --env-file prod.env -f compose.yaml -f compose.prod.yaml -f compose.secure.yaml -f compose.digests.yaml"
$C pull --quiet
$C up -d --remove-orphans --wait --wait-timeout 240
ln -sfn "$REL" "$BASE/current"
echo "$(date -Is) deployed $V by ${SUDO_USER:-$(id -un)}" >> "$BASE/deploy.log"
$C ps --format 'table {{.Service}}\t{{.Image}}\t{{.Status}}'
DEPLOY_SH
chmod +x "$WORK/deploy.sh" && bash -n "$WORK/deploy.sh" && echo "syntax ok"
```

</details>

```bash
tar -czf "$WORK/bootstrap.tar.gz" -C "$WORK" deploy.sh -C ~/labs/lab-07-02 cosign.pub
aws s3 cp --only-show-errors "$WORK/bootstrap.tar.gz" "s3://$BUCKET/bootstrap/bootstrap.tar.gz" && echo uploaded
```

**🔍 What the script does**

- **Pinned:** every `image:` in `compose.digests.yaml` must end in `@sha256:<64 hex>` — a tag alone is refused.
- **Signed:** each reference is verified with `/opt/orbit-bazaar/cosign.pub`, which is installed **once**
  on the server (the *trust anchor*), not shipped inside the bundle it is supposed to check.
- Only if **all** pass: pull, `up --wait` (returns only when every service is healthy, or fails), and
  then the `current` link moves. A failed start leaves `current` on the last good release.
- The project name `orbit-bazaar-prod` stays the same for every release, so the Postgres volume survives.

### Step 8 — The Release Bundle

<details>
<summary>👉 <b>Click to view</b> — create <code>make-release.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/make-release.sh" <<'RELEASE_SH'
#!/usr/bin/env bash
# Build a release bundle and upload it:   make-release.sh <release> [service=tag ...]
#   default: every service uses tag <release>;   e.g. make-release.sh 1.3.1 catalog-api=1.3.1 orders-api=1.3.0 …
set -euo pipefail
: "${WORK:?}" "${APP:?}" "${ECR:?}" "${BUCKET:?}" "${AWS_REGION:?}"
REL="${1:?usage: make-release.sh <release> [service=tag ...]}"; shift
SERVICES="catalog-api orders-api notifier-worker storefront"
declare -A TAGS; for s in $SERVICES; do TAGS[$s]="$REL"; done
for kv in "$@"; do TAGS[${kv%%=*}]="${kv#*=}"; done

D="$WORK/release-$REL"; rm -rf "$D"; mkdir -p "$D"
cp "$APP/compose.yaml" "$APP/compose.prod.yaml" "$APP/compose.secure.yaml" "$D/"
printf 'TAG=%s\nREGISTRY=%s/ob\nHOST_UID=1000\nHOST_GID=1000\n' "$REL" "$ECR" > "$D/prod.env"
echo "# Release $REL — generated $(date -Is). Every image pinned by digest." > "$D/compose.digests.yaml"
echo "services:" >> "$D/compose.digests.yaml"
for s in $SERVICES; do
  t="${TAGS[$s]}"
  d=$(aws ecr describe-images --region "$AWS_REGION" --repository-name "ob/$s" --image-ids imageTag="$t" \
        --query 'imageDetails[0].imageDigest' --output text)
  printf '  %s:\n    image: %s/ob/%s:%s@%s\n' "$s" "$ECR" "$s" "$t" "$d" >> "$D/compose.digests.yaml"
done
tar -czf "$WORK/$REL.tar.gz" -C "$D" .
aws s3 cp --only-show-errors "$WORK/$REL.tar.gz" "s3://$BUCKET/releases/$REL.tar.gz"
echo "Release $REL uploaded to s3://$BUCKET/releases/$REL.tar.gz"; grep 'image:' "$D/compose.digests.yaml"
RELEASE_SH
chmod +x "$WORK/make-release.sh"
```

</details>

```bash
cd "$WORK" && ./make-release.sh 1.3.0
tar -tzf 1.3.0.tar.gz
```

**🔍 What the script does:** the bundle is the three compose files you already use, a server `prod.env`
(the server's user ID is `1000` — the `ubuntu` user), and `compose.digests.yaml`, which overrides each
`image:` with `repository:tag@sha256:…`. With both a tag and a digest, Docker uses the **digest**; the
tag is only for humans. **No secret is in the bundle.**

✅ **Checkpoint:** four `image:` lines ending in `@sha256:…`; the tarball lists 5 files and no `secrets/`.

### Step 9 — Install, Fetch the Secret, and Try to Deploy

```bash
aws ssm start-session --region "$AWS_REGION" --target "$IID"
```

On the server:

```bash
sudo -iu ubuntu
export AWS_REGION=ap-south-1
B="ob-releases-$(aws sts get-caller-identity --query Account --output text)-$AWS_REGION"
aws s3 cp --region "$AWS_REGION" --only-show-errors "s3://$B/bootstrap/bootstrap.tar.gz" - | tar -xz -C /opt/orbit-bazaar
mv /opt/orbit-bazaar/deploy.sh /opt/orbit-bazaar/bin/ && chmod 755 /opt/orbit-bazaar/bin/deploy.sh && chmod 444 /opt/orbit-bazaar/cosign.pub
P=$(aws ssm get-parameter --region "$AWS_REGION" --name /orbit-bazaar/prod/db_password --with-decryption --query Parameter.Value --output text)
( umask 077; printf '%s\n' "$P" > /opt/orbit-bazaar/secrets/db_password
  printf 'postgresql://catalog:%s@postgres:5432/catalog\n' "$P" > /opt/orbit-bazaar/secrets/db_url ); unset P
ls -l /opt/orbit-bazaar /opt/orbit-bazaar/secrets
/opt/orbit-bazaar/bin/deploy.sh 1.3.0 2>&1 | tee ~/refused.txt
```

**🔍 What happens:** in Lab 07-02 you signed only **catalog-api**. The other three digests have no
signature, so `deploy.sh` prints one `VERIFIED` and three `REJECTED` lines, and `DEPLOY ABORTED`. Nothing
was started — exactly what the security team asked for. Leave the session open.

✅ **Checkpoint:** `VERIFIED …catalog-api…`, three `REJECTED`, `DEPLOY ABORTED`; secrets are `-rw-------` owned by `ubuntu`.

### Step 10 — Approve the Release, Deploy Again

In a **second terminal on your laptop** (run the Step 0 block again first), sign the three digests — this is
the platform team's approval:

```bash
for s in orders-api notifier-worker storefront; do
  d=$(aws ecr describe-images --region "$AWS_REGION" --repository-name "ob/$s" --image-ids imageTag=1.3.0 --query 'imageDetails[0].imageDigest' --output text)
  cosign sign --yes --key ~/labs/lab-07-02/cosign.key "$ECR/ob/$s@$d" 2>&1 | tail -1
done
```

Back **on the server**:

```bash
/opt/orbit-bazaar/bin/deploy.sh 1.3.0
readlink /opt/orbit-bazaar/current; cat /opt/orbit-bazaar/deploy.log
curl -s http://127.0.0.1:9080/api/catalog/version; echo
curl -s http://127.0.0.1:9080/api/catalog/products | head -c 200; echo

# Can a container borrow the server's AWS role?
docker exec "$(docker ps -q --filter label=com.docker.compose.service=catalog-api)" python -c "
import urllib.request
r = urllib.request.Request('http://169.254.169.254/latest/api/token', method='PUT', headers={'X-aws-ec2-metadata-token-ttl-seconds': '60'})
try: print('container got a token:', urllib.request.urlopen(r, timeout=3).read()[:8])
except Exception as e: print('container: no IMDS token ->', type(e).__name__)"
```

**🔍 The last command:** the same token request the host made in Step 6, from inside catalog-api. The
answer leaves the metadata service with a hop limit of 1 and dies at the container's extra network hop,
so the request times out. A compromised app cannot read the server's role credentials.

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| Signatures | Four `VERIFIED` lines |
| Start | `up --wait` returns; six services `Up … (healthy)`, images shown with `@sha256` |
| Release | `current → /opt/orbit-bazaar/releases/1.3.0`, one line in `deploy.log` |
| App | `"version":"1.3.0"` and products from Postgres |
| Container IMDS | `container: no IMDS token -> …` (a timeout) |

### Step 11 — See It From Your Browser

On the **laptop**:

```bash
aws ssm start-session --region "$AWS_REGION" --target "$IID" \
  --document-name AWS-StartPortForwardingSession --parameters '{"portNumber":["9080"],"localPortNumber":["19080"]}'
```

Open **http://localhost:19080** in your Windows browser and place an order. Stop forwarding with `Ctrl+C`.

**🔍 What it does:** the storefront listens on `127.0.0.1:9080` **on the server** — not reachable from any
network. Port forwarding tunnels it through Session Manager to your laptop. In production a load balancer
would be the only public entry.

Ticket DKR-803 is done.

---

## Part D — Day-2: Reboot, Update, Roll Back  ·  ~15 min

> 🎫 **Ticket DKR-804 · from the on-call lead:** "Prove three things before the sale: the server comes
> back by itself after a reboot, we can ship a fix, and we can undo it in under a minute."

### Step 12 — Reboot Survival

On the server: `sudo reboot`. On the laptop, wait about a minute, then:

```bash
aws ssm start-session --region "$AWS_REGION" --target "$IID"
```

```bash
sudo -iu ubuntu
uptime -p; journalctl --list-boots --no-pager | tail -2
docker ps --format 'table {{.Names}}\t{{.Status}}'
curl -s http://127.0.0.1:9080/api/orders/orders | head -c 300; echo
```

**🔍 What happens:** `systemctl enable docker` starts Docker at boot; `restart: unless-stopped` brings the
containers back; the named volume keeps Postgres data. Orders were stored in orders-api's memory, so
the list is empty after a restart — a design limitation to raise, not a Docker problem.

✅ **Checkpoint:** two boots listed, six containers `Up … (healthy)` within about 90 seconds.

### Step 13 — Ship 1.3.1, Then Roll It Back

On the **laptop**: build, push and sign a new catalog-api, and make release `1.3.1`:

```bash
cd "$APP"
REGISTRY="$ECR/ob" TAG=1.3.1 docker compose build catalog-api
REGISTRY="$ECR/ob" TAG=1.3.1 docker compose push catalog-api
d=$(aws ecr describe-images --region "$AWS_REGION" --repository-name ob/catalog-api --image-ids imageTag=1.3.1 --query 'imageDetails[0].imageDigest' --output text)
cosign sign --yes --key ~/labs/lab-07-02/cosign.key "$ECR/ob/catalog-api@$d" 2>&1 | tail -1
cd "$WORK" && ./make-release.sh 1.3.1 catalog-api=1.3.1 orders-api=1.3.0 notifier-worker=1.3.0 storefront=1.3.0
```

On the **server**:

```bash
/opt/orbit-bazaar/bin/deploy.sh 1.3.1 | tail -8
curl -s http://127.0.0.1:9080/api/catalog/version; echo
# "1.3.1 has a bug!" — roll back:
time /opt/orbit-bazaar/bin/deploy.sh 1.3.0 | tail -3
curl -s http://127.0.0.1:9080/api/catalog/version; echo
readlink /opt/orbit-bazaar/current; cat /opt/orbit-bazaar/deploy.log
```

**🔍 What happens:** the compose files of `1.3.1` differ from `1.3.0` only in the catalog-api digest, so
Compose **recreates only catalog-api**; the others are untouched. The rollback re-verifies the old release
(already on disk, images already pulled) and recreates one container — typically 15–30 seconds, most of
it waiting for the health check.

✅ **Checkpoint:** version `1.3.1`, then `1.3.0`; `deploy.log` has three lines (1.3.0, 1.3.1, 1.3.0). Ticket DKR-804 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it  ·  20 min

`break.sh` runs on your **laptop** and changes the server through AWS (Run Command) — the way an
automation mistake or a careless colleague would.

<details>
<summary>👉 <b>Click to view</b> — create <code>break.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/break.sh" <<'BREAK_SH'
#!/usr/bin/env bash
# Lab 08-01 — Break it & Fix it.   ./break.sh  |  ./break.sh reset
set -u
WORK="${WORK:-$HOME/labs/lab-08-01}"; AWS_REGION="${AWS_REGION:-ap-south-1}"
IID=$(cat "$WORK/instance-id.txt"); SG=$(aws ec2 describe-instances --region "$AWS_REGION" --instance-ids "$IID" --query 'Reservations[0].Instances[0].SecurityGroups[0].GroupId' --output text)
remote() {   # run a shell snippet on the server as root and print its output
  local id; id=$(aws ssm send-command --region "$AWS_REGION" --instance-ids "$IID" --document-name AWS-RunShellScript \
    --parameters "$(python3 -c 'import json,sys; print(json.dumps({"commands":[sys.argv[1]]}))' "$1")" --query Command.CommandId --output text) || return 1
  aws ssm wait command-executed --region "$AWS_REGION" --command-id "$id" --instance-id "$IID" 2>/dev/null
  aws ssm get-command-invocation --region "$AWS_REGION" --command-id "$id" --instance-id "$IID" --query StandardOutputContent --output text
}
if [ "${1:-}" = "reset" ]; then
  aws ec2 revoke-security-group-ingress --region "$AWS_REGION" --group-id "$SG" --protocol tcp --port 22 --cidr 0.0.0.0/0 >/dev/null 2>&1
  remote 'B=/opt/orbit-bazaar; [ -f /root/ob-break/cosign.pub ] && install -o ubuntu -g ubuntu -m 444 /root/ob-break/cosign.pub $B/cosign.pub
          [ -f /root/ob-break/config.json ] && install -o ubuntu -g ubuntu -m 600 /root/ob-break/config.json /home/ubuntu/.docker/config.json
          chown ubuntu:ubuntu $B/secrets/db_url && chmod 600 $B/secrets/db_url
          rm -rf /root/ob-break; echo reset done on server'
  echo "Now: on the server run  /opt/orbit-bazaar/bin/deploy.sh 1.3.0"; exit 0
fi
aws ec2 authorize-security-group-ingress --region "$AWS_REGION" --group-id "$SG" --protocol tcp --port 22 --cidr 0.0.0.0/0 >/dev/null
remote 'set -e; B=/opt/orbit-bazaar; mkdir -p /root/ob-break; cp $B/cosign.pub /home/ubuntu/.docker/config.json /root/ob-break/
        cd /root/ob-break && COSIGN_PASSWORD=x cosign generate-key-pair --output-key-prefix other >/dev/null 2>&1
        install -o ubuntu -g ubuntu -m 444 /root/ob-break/other.pub $B/cosign.pub
        echo "{}" > /home/ubuntu/.docker/config.json
        chown root:root $B/secrets/db_url
        docker restart $(docker ps -q --filter label=com.docker.compose.service=catalog-api) >/dev/null; echo broken'
cat <<'EOF'
Four incidents (the server is ob-docker-host):
  INC-1 "AWS Security Hub: ob-docker-host-sg allows 0.0.0.0/0 on port 22. Was the server exposed? Close it and explain how you know."
  INC-2 "The storefront shows 502 for catalog requests since a minute ago. Nobody deployed anything."
  INC-3 "On the server, 'docker pull <your ECR>/ob/catalog-api:1.3.0' says 'no basic auth credentials'. It worked yesterday."
  INC-4 "Deploying 1.3.0 again (deploy.sh 1.3.0) now says REJECTED for every image. Has ECR been hacked?"
Write incidents.md (evidence, cause, fix, how to prevent). When done: ./break.sh reset
EOF
BREAK_SH
chmod +x "$WORK/break.sh"
```

</details>

```bash
cd "$WORK" && ./break.sh
```

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- INC-1: `aws ec2 describe-security-groups` shows the rule. Was anything *listening* on 22? (`sudo ss -tlnp` on the
  server — Ubuntu runs sshd, but there is no key pair on this instance.) Who changed the group? CloudTrail
  `AuthorizeSecurityGroupIngress` events answer that in a real account.
- INC-2: `docker compose -p orbit-bazaar-prod ps`, then `logs catalog-api`. Who owns `secrets/db_url`, and
  which user does catalog-api run as (`compose.secure.yaml`)?
- INC-3: which file tells Docker to use the ECR credential helper? `cat ~/.docker/config.json`.
- INC-4: compare `sha256sum /opt/orbit-bazaar/cosign.pub` with `~/labs/lab-07-02/cosign.pub` on the laptop.
  A signature is only checked against the key you trust.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Run on your **laptop** — it inspects AWS and asks the server through Run Command.

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/verify.sh" <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 08-01 — auto-checks (100 points). Saves $WORK/verify-result.txt
set -u
WORK="${WORK:-$HOME/labs/lab-08-01}"; AWS_REGION="${AWS_REGION:-ap-south-1}"
IID=$(cat "$WORK/instance-id.txt" 2>/dev/null)
SCORE=0; MAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; MAX=$((MAX + pts))
  if "$fn" >/dev/null 2>&1; then SCORE=$((SCORE + pts)); line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
remote() {
  local id; id=$(aws ssm send-command --region "$AWS_REGION" --instance-ids "$IID" --document-name AWS-RunShellScript \
    --parameters "$(python3 -c 'import json,sys; print(json.dumps({"commands":[sys.argv[1]]}))' "$1")" --query Command.CommandId --output text) || return 1
  aws ssm wait command-executed --region "$AWS_REGION" --command-id "$id" --instance-id "$IID" 2>/dev/null
  aws ssm get-command-invocation --region "$AWS_REGION" --command-id "$id" --instance-id "$IID" --query StandardOutputContent --output text
}
I() { aws ec2 describe-instances --region "$AWS_REGION" --instance-ids "$IID" --query "Reservations[0].Instances[0].$1" --output text; }
P="docker ps --filter label=com.docker.compose.project=orbit-bazaar-prod"
c_imds()  { [ "$(I State.Name)" = running ] && [ "$(I MetadataOptions.HttpTokens)" = required ] && [ "$(I MetadataOptions.HttpPutResponseHopLimit)" = 1 ]; }
c_disk()  { [ "$(aws ec2 describe-volumes --region "$AWS_REGION" --filters Name=attachment.instance-id,Values="$IID" --query 'Volumes[0].Encrypted' --output text)" = True ]; }
c_sg()    { sg=$(I 'SecurityGroups[0].GroupId'); [ "$(aws ec2 describe-security-groups --region "$AWS_REGION" --group-ids "$sg" --query 'length(SecurityGroups[0].IpPermissions)' --output text)" = 0 ]; }
c_role()  { p=$(aws iam list-attached-role-policies --role-name ob-docker-host-role --query 'AttachedPolicies[].PolicyName' --output text)
            echo "$p" | grep -q AmazonSSMManagedInstanceCore && echo "$p" | grep -q AmazonEC2ContainerRegistryReadOnly && ! echo "$p" | grep -Eq 'AdministratorAccess|PowerUser|FullAccess'; }
c_ssm()   { [ "$(aws ssm describe-instance-information --region "$AWS_REGION" --filters Key=InstanceIds,Values="$IID" --query 'InstanceInformationList[0].PingStatus' --output text)" = Online ]; }
c_daemon(){ r=$(remote "docker info --format '{{.LiveRestoreEnabled}} {{.LoggingDriver}}'; grep -c max-size /etc/docker/daemon.json"); echo "$r" | grep -q 'true json-file' && echo "$r" | grep -qx 1; }
c_stack() { [ "$(remote "$P --format '{{.Status}}' | grep -c '(healthy)'")" -ge 6 ]; }
c_digest(){ r=$(remote "for s in catalog-api orders-api notifier-worker storefront; do docker inspect --format '{{.Config.Image}}' \$($P -q --filter label=com.docker.compose.service=\$s); done"); [ "$(echo "$r" | grep -c '@sha256:')" = 4 ]; }
c_app()   { r=$(remote "readlink /opt/orbit-bazaar/current; curl -s http://127.0.0.1:9080/api/catalog/version"); echo "$r" | grep -q 'releases/1.3' && echo "$r" | grep -q '"version":"1.3'; }
c_roll()  { r=$(remote "cat /opt/orbit-bazaar/deploy.log"); [ "$(echo "$r" | grep -c deployed)" -ge 3 ] && echo "$r" | grep -q 'deployed 1.3.1' && echo "$r" | grep 'deployed' | tail -1 | grep -q 'deployed 1.3.0'; }
c_boot()  { [ "$(remote "journalctl --list-boots --no-pager | grep -c '^ *-\\?[0-9]'")" -ge 2 ]; }
c_inc()   { f="$WORK/incidents.md"; [ -s "$f" ] && [ "$(grep -c 'INC-' "$f")" -ge 4 ]; }

line "Lab 08-01 · verify.sh · $(date '+%Y-%m-%d %H:%M') · user: ${USER:-$(id -un)} · instance: ${IID:-none}"
line "──────────────────────────────────────────────────────────────────────"
check 10 "Instance running, IMDSv2 required, hop limit 1"     "Step 5 --metadata-options" c_imds
check 5  "Root volume encrypted"                               "Step 5 block device mapping" c_disk
check 10 "Security group has no inbound rules"                 "Step 3 / INC-1" c_sg
check 10 "Role: SSM core + ECR read-only, no broad policies"   "Step 2" c_role
check 5  "SSM agent online"                                    "Step 5" c_ssm
check 10 "daemon.json: live-restore and log rotation"          "Step 4 user data" c_daemon
check 15 "Six orbit-bazaar-prod containers healthy"            "Step 10 / break.sh reset + deploy" c_stack
check 10 "All four app containers run digest-pinned images"    "compose.digests.yaml" c_digest
check 10 "current → a 1.3.x release, catalog answers"          "Step 10" c_app
check 5  "Rolled out 1.3.1 and rolled back to 1.3.0"           "Step 13" c_roll
check 5  "Survived a reboot"                                   "Step 12" c_boot
check 5  "incidents.md covers INC-1 to INC-4"                  "Break it & Fix it" c_inc
line "──────────────────────────────────────────────────────────────────────"
line "Score: $SCORE/$MAX"
if [ "$SCORE" -ge 70 ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
printf '%s' "$OUT" > "$WORK/verify-result.txt"; echo "Saved to $WORK/verify-result.txt"
VERIFY_SH
chmod +x "$WORK/verify.sh"
```

</details>

```bash
cd "$WORK" && ./verify.sh
```

| Check | Points |
|---|---|
| Instance, disk, network, identity | 40 |
| Docker host configuration | 10 |
| Running stack, digests, release | 35 |
| Day-2 (reboot, rollback) and break-it | 15 |
| **Pass mark** | **70 / 100** |

The script takes about a minute: each server check is a Run Command round-trip.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

`verify-result.txt`, `incidents.md`, `user-data.sh`, `release-read.json`, `deploy.sh`, `make-release.sh`,
`refused.txt` (copy its text from the server), and `evidence.md` with: the container IMDS result, the
port-forwarded storefront screenshot, the rollback `time` output and the post-reboot `docker ps`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~20 min)

### E1 — The Production Network You Would Really Build

Draw it: two private subnets in two AZs; an **Application Load Balancer** in public subnets as the only
entry (HTTPS with an ACM certificate) forwarding to port 9080 on the hosts (bind to the private IP instead
of `127.0.0.1`, SG allows the ALB's SG only); **VPC endpoints** for `ecr.api`, `ecr.dkr`, `s3` (gateway),
`ssm`, `ssmmessages`, `ec2messages` and `logs`, so the hosts need **no internet access at all**. Where does
Postgres go — a container with an EBS volume, or Amazon RDS? List three reasons for each.

### E2 — Immutable Hosts

Instead of updating servers, bake an AMI with Docker already installed (EC2 Image Builder or Packer), put
it in an **Auto Scaling group** with a launch template whose user data only runs `deploy.sh <version>`. A
release then becomes "start new hosts, drain old ones". What does this change for rollbacks, for patching
the OS, and for where Postgres can live?

### E3 — Pin and Verify the Third-Party Images Too

`postgres` and `redis` come from Docker Hub by tag. Add their digests to `compose.digests.yaml`, pull them
through the ECR pull-through cache (Lab 07-02 E1), and decide: should `deploy.sh` require a signature from
*you* for those as well (sign after your own scan), or is a pinned digest enough?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `run-instances`: `Invalid IAM Instance Profile name` | The profile is a few seconds old | Wait 10–20 s and run again |
| `TargetNotConnected` from `start-session` | Agent not registered yet, or no outbound internet | Wait for `Online` (Step 5); the default subnet must assign public IPs |
| `SessionManagerPlugin is not found` | Plugin not installed in WSL | Prerequisites — install the `.deb` |
| `cloud-init status` shows `error` | A user data command failed | `sudo tail -50 /var/log/cloud-init-output.log`; fix `user-data.sh`, terminate, launch again |
| `docker: permission denied` as ubuntu | Group change needs a new login | `exit` and `sudo -iu ubuntu` again |
| `no basic auth credentials` pulling from ECR | `~/.docker/config.json` lacks `credHelpers`, or you ran as `ssm-user`/root | Run as `ubuntu`; check the file (INC-3) |
| `AccessDenied` on `s3 cp` or `get-parameter` | Path differs from the inline policy | Bucket name and `/orbit-bazaar/prod/` must match `release-read.json` |
| `deploy.sh`: all `REJECTED` | Images not signed, wrong `cosign.pub`, or cosign cannot reach ECR | `cosign verify --key /opt/orbit-bazaar/cosign.pub <ref>` without `>/dev/null` shows the reason |
| `up --wait` fails: `catalog-api is unhealthy` | Secret not readable by uid 1000, or Postgres not ready | `docker compose … logs catalog-api postgres`; check `ls -l /opt/orbit-bazaar/secrets` |
| Port forwarding: `localhost:19080` refuses | Session ended or wrong port | Keep the forwarding terminal open; `portNumber` is the **server** port 9080 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**Keep everything for Lab 08-02** — but stop paying for compute between sessions:

```bash
aws ec2 stop-instances --region "$AWS_REGION" --instance-ids "$IID" --query 'StoppingInstances[0].CurrentState.Name' --output text
# next session:
aws ec2 start-instances --region "$AWS_REGION" --instance-ids "$IID" --query 'StartingInstances[0].CurrentState.Name' --output text
```

The stack starts by itself when the instance starts (Step 12). The full teardown of every AWS resource is
at the end of Lab 08-02.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A production host is built by script (user data), never by hand — so the next one is identical.
- No inbound ports, no SSH keys: Session Manager for shells, port forwarding for private ports.
- The instance role replaces stored credentials; the ECR credential helper turns it into `docker pull`.
- IMDSv2 with hop limit 1 keeps the server's credentials away from its containers.
- `daemon.json` sets production defaults for every container: log rotation, live-restore, no-new-privileges.
- Deploy by digest, verify signatures with a trust anchor on the host, move `current` only after healthy.
- Rollback is just deploying the previous release again.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

- Private subnets, a load balancer in front, VPC endpoints instead of internet egress.
- Least-privilege instance roles scoped to exact buckets, prefixes and parameter paths.
- Secrets in Parameter Store or Secrets Manager, fetched at deploy time, files mode 600.
- Keep the trust anchor (`cosign.pub`) and the deploy script under change control — not in the bundle.
- Patch by replacing hosts (new AMI) rather than upgrading in place; keep N releases on disk for rollback.
- Log every deploy (who, what, when) — `deploy.log` here; a central log or CloudTrail in real life.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| Load balancer + HTTPS (ALB, ACM) | Public entry with TLS and health checks | Extra cost, AWS networking topic | Architect Extension E1 |
| Terraform / CloudFormation | Infrastructure as code with state and review | Separate IaC course | — |
| Auto Scaling and immutable AMIs | Replace hosts instead of changing them | AWS-focused | Architect Extension E2 |
| Amazon RDS | Managed Postgres with backups and failover | Database topic | Capstone discussion |
| Orchestrators (ECS, Kubernetes) | Many hosts, scheduling, self-healing | Separate program | Kubernetes program |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/) · [Daemon configuration file](https://docs.docker.com/reference/cli/dockerd/#daemon-configuration-file) · [Live restore](https://docs.docker.com/engine/daemon/live-restore/)
- [IAM roles for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) · [Configure the instance metadata options (IMDSv2)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-options.html)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) · [Port forwarding](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-sessions-start.html#sessions-remote-port-forwarding)
- [Find an Ubuntu AMI with SSM parameters](https://documentation.ubuntu.com/aws/aws-how-to/instances/find-ubuntu-images/)
- [Amazon ECR Docker Credential Helper](https://github.com/awslabs/amazon-ecr-credential-helper)
- [SSM Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [`docker compose up --wait`](https://docs.docker.com/reference/cli/docker/compose/up/)
