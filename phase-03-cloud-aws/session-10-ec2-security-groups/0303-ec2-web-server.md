# 0303 — EC2: Launch the Orbit Bazaar Web Server

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 10 · EC2 & Security Groups | ⭐ Core 55 min · 🚀 Stretch 15 min | 🟡 Credits: two `t3.micro` for about 2 hours ≈ US$0.10 of credits | EC2, EBS, key pairs, security groups, IAM instance profile, IMDSv2, user data (cloud-init), SSH, SSM |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

**EC2** rents you a virtual server by the second. You choose an operating system image, a size, a
firewall, how you log in, and a script that sets it up on first boot. Today Orbit Bazaar's shop page leaves
your laptop and runs on a real server in Mumbai, set up entirely by script.

| Piece | What it is | Today |
|---|---|---|
| **AMI** | The disk image the server starts from | Ubuntu 24.04, looked up by name from AWS's public parameter store |
| **Instance type** | Size: vCPUs and memory | `t3.micro` (2 vCPU, 1 GiB): on the Free plan list |
| **Key pair** | SSH login: AWS keeps the public key, **you** keep the private key | `ob-key` (ed25519) |
| **Security group (SG)** | A firewall around the instance: which ports, from where | `ob-web-sg`: SSH from your IP only, HTTP from everyone |
| **User data** | A script that runs **once, as root, on first boot** (cloud-init) | Installs nginx and writes the page |
| **EBS volume** | The server's disk, network-attached, survives stop/start | 8 GiB gp3, encrypted |
| **Instance profile** | Attaches an **IAM role** to the server (lab 0302) | `ob-web-role`: Systems Manager access, no keys on the box |
| **IMDS** | Instance metadata service at `169.254.169.254`: "who am I, where am I" | **IMDSv2** (token required) only |

> 💡 **Analogy:** an EC2 instance is a **hotel room**. The AMI is how the room is furnished when you check in, the
> instance type is the room size, the security group is the front desk deciding who may knock on which door,
> the key pair is your room key, and user data is the list of things housekeeping sets up before you arrive.

![Launching ob-web: the AMI, instance type, key pair, security group, instance profile and user data go into run-instances; the instance boots in a subnet of the default VPC with a public IP; cloud-init runs the user data once; customers reach port 80, you reach port 22 from your IP only](images/0303-ec2-launch.svg)

### Your scenario

> 🎫 **Ticket OB-3031 · from the platform lead:** "Put the shop page on AWS: one Ubuntu server in Mumbai,
> nginx, a page that says which server answered. SSH only from your own IP. Everything set up by script, so we
> can rebuild it in minutes."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Launch an instance from the CLI with an AMI, type, key pair, security group, role and user data
- Write user data that configures a server on first boot, and read cloud-init's logs when it doesn't
- Open only the ports you need, from only the addresses that need them
- Log in with SSH, read instance metadata with IMDSv2, and see the role's temporary credentials
- Explain the instance lifecycle (pending, running, stopped, terminated) and what each state costs

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0301](../session-09-cloud-iam/0301-secure-aws-account.md) and [0302](../session-09-cloud-iam/0302-iam-least-privilege.md) done | `aws sts get-caller-identity` shows `:user/ob-admin` |
| `ssh` and `curl` | Built into Ubuntu and macOS |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.
> 💰 Instances use credits while they **run**. Do the Cleanup at the end of the session, even if you finish the
> rest at home (you can relaunch in two minutes: that's the point of user data).

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0303
cat > ~/codekerdos/labs/0303/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0303 — Start here. Checks the CLI, finds the default VPC and your public IP, writes env.sh,
# the server's user data, and the teammate's v2 user data for the Fix-it. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0303"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "signed in: account …${ACCOUNT: -4} as $(aws sts get-caller-identity --query Arn --output text | sed 's#.*:##'), region $AWS_REGION"
VPC=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true --query 'Vpcs[0].VpcId' --output text)
if [ "$VPC" = None ]; then VPC=$(aws ec2 create-default-vpc --query Vpc.VpcId --output text); ok "default VPC re-created"; fi
SUBNET=$(aws ec2 describe-subnets --filters Name=vpc-id,Values="$VPC" Name=availability-zone,Values="${AWS_REGION}a" --query 'Subnets[0].SubnetId' --output text)
MYIP=$(curl -s --max-time 5 https://checkip.amazonaws.com)
[ -n "$MYIP" ] || { echo "  ✖ couldn't read your public IP (checkip.amazonaws.com)"; exit 1; }
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export ACCOUNT=$ACCOUNT
export VPC=$VPC SUBNET=$SUBNET
export MYIP=$MYIP/32
export AMI=resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id
EOF
ok "default VPC $VPC, subnet $SUBNET (${AWS_REGION}a), your IP $MYIP"

cat > userdata.sh <<'UD'
#!/bin/bash
# Orbit Bazaar web server. cloud-init runs this ONCE, as root, on the first boot.
set -euxo pipefail
apt-get update -y
apt-get install -y nginx
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 300')
md() { curl -s -H "X-aws-ec2-metadata-token: $TOKEN" "http://169.254.169.254/latest/meta-data/$1"; }
cat > /var/www/html/index.html <<EOF
<!DOCTYPE html><html><head><meta charset="utf-8"><title>Orbit Bazaar</title></head>
<body><h1>🛒 Orbit Bazaar</h1>
<p>Served by <b>$(md instance-id)</b> in <b>$(md placement/availability-zone)</b> · type $(md instance-type)</p>
</body></html>
EOF
systemctl enable --now nginx
UD
sed -e '1,2d' -e 's/🛒 Orbit Bazaar</🛒 Orbit Bazaar v2</' userdata.sh > userdata-v2.sh
ok "userdata.sh (the server's setup) and userdata-v2.sh (the teammate's v2, for the Fix-it)"
echo "READY — run: source ~/codekerdos/labs/0303/env.sh"
START_SH
mv ~/codekerdos/labs/0303/start-lab.sh.tmp ~/codekerdos/labs/0303/start-lab.sh && chmod +x ~/codekerdos/labs/0303/start-lab.sh && ~/codekerdos/labs/0303/start-lab.sh
```

</details>

```bash
source ~/codekerdos/labs/0303/env.sh && cd ~/codekerdos/labs/0303
cat userdata.sh
cat > ec2-facts.md <<'EOF'
# EC2 facts — ob-web

Instance ID:        <…>
AMI:                <…>
Instance type:      <…>
Availability Zone:  <…>
Public IP:          <…>
Private IP:         <…>
Root volume:        <size, type, encrypted>
Role on the box:    <…>
IMDSv2 required:    <…>
EOF
```

✅ **Checkpoint:** `READY`; `echo $VPC $SUBNET $MYIP` prints a `vpc-…`, a `subnet-…` and your IP with `/32`.

> 🔁 **New terminal?** Always start with `source ~/codekerdos/labs/0303/env.sh`.

---

### ⭐ Step 1 — A Key Pair for SSH

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
aws ec2 create-key-pair --key-name ob-key --key-type ed25519 \
  --tag-specifications 'ResourceType=key-pair,Tags=[{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0303}]' \
  --query KeyMaterial --output text > ~/.ssh/ob-key.pem
chmod 400 ~/.ssh/ob-key.pem
ls -l ~/.ssh/ob-key.pem
aws ec2 describe-key-pairs --key-names ob-key --query 'KeyPairs[0].[KeyName,KeyType]' --output text
```

**🔍 What happened:** AWS generated the pair, kept the **public** half, and gave you the **private** half
**once**. It's on your laptop only; `chmod 400` (read-only for you) is required by `ssh`. Never put it in Git,
`/mnt/c`, chats or AI tools.

✅ **Checkpoint:** `-r-------- … ob-key.pem` and `ob-key ed25519`.

---

### ⭐ Step 2 — A Security Group: Only What's Needed

```bash
SG=$(aws ec2 create-security-group --group-name ob-web-sg --description "Orbit Bazaar web: HTTP from all, SSH from my IP" \
  --vpc-id "$VPC" --tag-specifications 'ResourceType=security-group,Tags=[{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0303}]' \
  --query GroupId --output text)
echo "export SG=$SG" >> env.sh
aws ec2 authorize-security-group-ingress --group-id "$SG" --protocol tcp --port 22 --cidr "$MYIP" --query 'Return'
aws ec2 authorize-security-group-ingress --group-id "$SG" --protocol tcp --port 80 --cidr 0.0.0.0/0 --query 'Return'
aws ec2 describe-security-group-rules --filters Name=group-id,Values="$SG" \
  --query 'SecurityGroupRules[?!IsEgress].[IpProtocol,FromPort,CidrIpv4]' --output table
```

**🔍 Security group rules**

| Rule | Meaning |
|---|---|
| Inbound `tcp 22` from `<your IP>/32` | SSH only from **one** address (`/32` = exactly one IP) |
| Inbound `tcp 80` from `0.0.0.0/0` | HTTP from anywhere on the internet |
| Outbound: all (the default) | The server may reach the internet (to install nginx) |
| Everything else | **Denied**: SGs only have allow rules |
| **Stateful** | Replies to allowed traffic go back out automatically |

✅ **Checkpoint:** two inbound rules: `tcp 22 <your IP>/32` and `tcp 80 0.0.0.0/0`.

---

### ⭐ Step 3 — A Role for the Server (No Keys on the Box)

```bash
cat > trust-ec2.json <<'EOF'
{ "Version": "2012-10-17",
  "Statement": [ { "Effect": "Allow", "Principal": { "Service": "ec2.amazonaws.com" }, "Action": "sts:AssumeRole" } ] }
EOF
aws iam create-role --role-name ob-web-role --assume-role-policy-document file://trust-ec2.json \
  --tags Key=Project,Value=orbit-bazaar Key=Lab,Value=0303 --query Role.Arn --output text
aws iam attach-role-policy --role-name ob-web-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam create-instance-profile --instance-profile-name ob-web-profile --query InstanceProfile.Arn --output text
aws iam add-role-to-instance-profile --instance-profile-name ob-web-profile --role-name ob-web-role
sleep 10
```

`AmazonSSMManagedInstanceCore` lets the server register with **AWS Systems Manager**, so you can open a
shell from the console without SSH (Step 5 and lab 0304). The `sleep` gives IAM a few seconds to publish the
new profile.

✅ **Checkpoint:** a role Arn and an instance profile Arn printed, no errors.

---

### ⭐ Step 4 — Launch, With User Data

```bash
ID=$(aws ec2 run-instances --image-id "$AMI" --instance-type t3.micro \
  --key-name ob-key --security-group-ids "$SG" --subnet-id "$SUBNET" --associate-public-ip-address \
  --iam-instance-profile Name=ob-web-profile --user-data file://userdata.sh \
  --metadata-options HttpTokens=required,HttpEndpoint=enabled \
  --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=8,VolumeType=gp3,Encrypted=true,DeleteOnTermination=true}' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ob-web},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0303}]' \
                       'ResourceType=volume,Tags=[{Key=Name,Value=ob-web-root},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0303}]' \
  --query 'Instances[0].InstanceId' --output text)
echo "export ID=$ID" >> env.sh && echo "$ID"
aws ec2 wait instance-running --instance-ids "$ID"
IP=$(aws ec2 describe-instances --instance-ids "$ID" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "export IP=$IP" >> env.sh && echo "$IP"
until curl -s --max-time 3 "http://$IP" | grep -q 'Orbit Bazaar'; do echo "waiting for cloud-init…"; sleep 15; done
curl -s "http://$IP"
```

**🔍 The launch options**

| Option | Meaning |
|---|---|
| `--image-id resolve:ssm:/aws/service/canonical/…` | Always the **latest** Ubuntu 24.04 AMI for this Region, without copying an `ami-…` ID |
| `--associate-public-ip-address` | A public IPv4 address, so the internet can reach it |
| `--metadata-options HttpTokens=required` | **IMDSv2 only**: metadata needs a session token (blocks a classic SSRF attack) |
| `--block-device-mappings …Encrypted=true` | An 8 GiB gp3 root disk, encrypted, deleted with the instance |
| `--tag-specifications` | Tags on the instance **and** its volume: names, cost reports, cleanup |
| `aws ec2 wait instance-running` | Blocks until the state is `running` |

> 👀 **Console:** EC2 → **Instances** → `ob-web`. Look at the **Details**, **Security**, **Storage** and
> **Monitoring** tabs. Open `http://<public IP>` in your browser.

✅ **Checkpoint:** the page says **🛒 Orbit Bazaar**, served by your `i-…` ID in `ap-south-1a`, type `t3.micro`
(cloud-init takes 1 to 3 minutes).

---

### ⭐ Step 5 — Inside the Server: SSH, cloud-init and Metadata

```bash
ssh -i ~/.ssh/ob-key.pem -o StrictHostKeyChecking=accept-new ubuntu@"$IP"
```

On the server:

```bash
cloud-init status
sudo tail -3 /var/log/cloud-init-output.log
curl -s -o /dev/null -w 'IMDSv1: %{http_code}\n' http://169.254.169.254/latest/meta-data/instance-id
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 60')
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/; echo
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/ob-web-role | grep -E '"(Type|Expiration)"'
lsblk; df -h /
exit
```

**🔍 What you see**

| Output | Meaning |
|---|---|
| `status: done` | cloud-init finished the user data |
| `IMDSv1: 401` | Requests without a token are refused: IMDSv2 is enforced |
| `ob-web-role` | The role from the instance profile |
| `"Type" : "AWS-HMAC"`, `"Expiration"` | Temporary credentials AWS rotates automatically. This is how software on the box gets AWS access without keys |
| `nvme0n1 … 8G` | The EBS root volume |

Back on your laptop, open a shell **without SSH**: console → EC2 → `ob-web` → **Connect** → **Session
Manager** → **Connect**. (`whoami` says `ssm-user`.) Then check it from the CLI:

```bash
aws ssm describe-instance-information --filters Key=InstanceIds,Values="$ID" --query 'InstanceInformationList[0].[PingStatus,PlatformName]' --output text
```

✅ **Checkpoint:** `status: done`, `IMDSv1: 401`, the role name, and `Online Ubuntu`. Fill in
`ec2-facts.md` (or use the answer block).

<details>
<summary>✅ <b>Click to view</b> — answer: <code>ec2-facts.md</code> filled in from your instance (paste the whole block into your terminal)</summary>

```bash
source ~/codekerdos/labs/0303/env.sh && cd ~/codekerdos/labs/0303
Q() { aws ec2 describe-instances --instance-ids "$ID" --query "Reservations[0].Instances[0].$1" --output text; }
VOL=$(Q 'BlockDeviceMappings[0].Ebs.VolumeId')
cat > ec2-facts.md <<EOF
# EC2 facts — ob-web

Instance ID:        $ID
AMI:                $(Q ImageId)
Instance type:      $(Q InstanceType)
Availability Zone:  $(Q Placement.AvailabilityZone)
Public IP:          $(Q PublicIpAddress)
Private IP:         $(Q PrivateIpAddress)
Root volume:        $(aws ec2 describe-volumes --volume-ids "$VOL" --query 'Volumes[0].[Size,VolumeType,Encrypted]' --output text | awk '{print $1" GiB, "$2", encrypted: "$3}')
Role on the box:    $(Q IamInstanceProfile.Arn | sed 's#.*/##') (role ob-web-role)
IMDSv2 required:    $(Q MetadataOptions.HttpTokens)
EOF
cat ec2-facts.md
```

</details>

---

### 🚀 Step 6 — Stop, Start, and a New Address  ·  *stretch*

```bash
source ~/codekerdos/labs/0303/env.sh
echo "before: $IP" > ip-change.txt
aws ec2 stop-instances --instance-ids "$ID" --query 'StoppingInstances[0].CurrentState.Name' --output text
aws ec2 wait instance-stopped --instance-ids "$ID"
aws ec2 start-instances --instance-ids "$ID" --query 'StartingInstances[0].CurrentState.Name' --output text
aws ec2 wait instance-running --instance-ids "$ID"
NEWIP=$(aws ec2 describe-instances --instance-ids "$ID" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "after:  $NEWIP" >> ip-change.txt && cat ip-change.txt
sed -i.bak "s/^export IP=.*/export IP=$NEWIP/" env.sh && rm -f env.sh.bak && source env.sh
sleep 20; curl -s "http://$IP" | grep -o 'Served by <b>i-[0-9a-f]*'
```

**🔍 The lifecycle**

| State | Billed for | Notes |
|---|---|---|
| `running` | Compute **and** disk **and** public IP | |
| `stopped` | Disk only | RAM is lost; the **public IP is released** and a new one comes at start |
| `terminated` | Nothing | Gone; the disk too (`DeleteOnTermination`) |

The page still works after start (nginx is `enabled`), but the address changed. Fixed addresses come from
**Elastic IPs** or, better, a load balancer or DNS name in front.

✅ **Checkpoint:** two different IPs in `ip-change.txt`, and the page answers on the new one.

---

## 🧪 Fix-it: "The v2 Server Came Up Empty"  ·  ~15 min

> 🎫 **Incident OB-3032:** "A teammate launched `ob-web-v2` with his new user data. The instance is
> `running` and the checks are green, but the page doesn't load. 'AWS is broken', he says."

Launch it exactly the way he did:

```bash
source ~/codekerdos/labs/0303/env.sh && cd ~/codekerdos/labs/0303
ID2=$(aws ec2 run-instances --image-id "$AMI" --instance-type t3.micro --key-name ob-key \
  --security-group-ids "$SG" --subnet-id "$SUBNET" --associate-public-ip-address \
  --iam-instance-profile Name=ob-web-profile --user-data file://userdata-v2.sh \
  --metadata-options HttpTokens=required,HttpEndpoint=enabled \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ob-web-v2},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0303}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-running --instance-ids "$ID2"
IP2=$(aws ec2 describe-instances --instance-ids "$ID2" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "export ID2=$ID2 IP2=$IP2" >> env.sh
sleep 90; curl -sS --max-time 5 "http://$IP2"; echo "curl exit: $?"
```

1. `curl` fails with exit `7` (connection refused). Which rung of the ladder does that point to, and why isn't
   it the security group? (Same SG as `ob-web`.)
2. SSH into `ob-web-v2` and find out why nginx isn't there. Look at `cloud-init status`, the user data cloud-init
   received (`sudo cat /var/lib/cloud/instance/user-data.txt`), and `sudo grep -i unhandled /var/log/cloud-init.log`.
   Compare the first line with `userdata.sh`.
3. Fix it the cloud way, and prove the page shows **Orbit Bazaar v2**. Why can't you just edit the user data of the
   running instance and reboot?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. **Refused** means the machine answered but nothing listens on port 80: the **port/process** rung. A security
   group problem gives a **timeout** (packets dropped), and `ob-web` with the same SG works.
2. ```bash
   ssh -i ~/.ssh/ob-key.pem -o StrictHostKeyChecking=accept-new ubuntu@"$IP2"
   ```
   On the server: `systemctl status nginx` says *Unit nginx.service could not be found*; `user-data.txt` starts
   with `set -euxo pipefail`, there's **no `#!/bin/bash` line**; `cloud-init.log` has an *Unhandled
   non-multipart … userdata* warning. Without a shebang (or `#cloud-config`), cloud-init doesn't know the text
   is a script, so it never runs it. Type `exit` to leave.
3. User data runs **once, on the first boot**. Editing it on a running instance needs a stop, and cloud-init still
   won't run it again. The cloud way is to **replace** the server: fix the script, terminate the broken
   instance, launch a new one.

```bash
source ~/codekerdos/labs/0303/env.sh && cd ~/codekerdos/labs/0303
{ echo '#!/bin/bash'; cat userdata-v2.sh; } > userdata-v2-fixed.sh
head -2 userdata-v2-fixed.sh
aws ec2 terminate-instances --instance-ids "$ID2" --query 'TerminatingInstances[0].CurrentState.Name' --output text
ID2=$(aws ec2 run-instances --image-id "$AMI" --instance-type t3.micro --key-name ob-key \
  --security-group-ids "$SG" --subnet-id "$SUBNET" --associate-public-ip-address \
  --iam-instance-profile Name=ob-web-profile --user-data file://userdata-v2-fixed.sh \
  --metadata-options HttpTokens=required,HttpEndpoint=enabled \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ob-web-v2},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0303}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-running --instance-ids "$ID2"
IP2=$(aws ec2 describe-instances --instance-ids "$ID2" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "export ID2=$ID2 IP2=$IP2" >> env.sh
until curl -s --max-time 3 "http://$IP2" | grep -q 'Orbit Bazaar v2'; do echo "waiting for cloud-init…"; sleep 15; done
curl -s "http://$IP2" | grep '<h1>'
```

`head -2` shows `#!/bin/bash` then `set -euxo pipefail`, and the page says `<h1>🛒 Orbit Bazaar v2</h1>`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0303/incident.md <<'EOF'
Symptom: <what the instance looked like, and what curl said>
Cause:   <what cloud-init did with the user data, and why>
Fix:     <what you changed, how you replaced the server, and the proof>
EOF
nano ~/codekerdos/labs/0303/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0303/incident.md <<'EOF'
Symptom: ob-web-v2 was running with status checks OK, but curl to port 80 failed with exit 7 (connection refused); the same security group worked for ob-web
Cause:   the v2 user data had no #!/bin/bash first line, so cloud-init logged "Unhandled non-multipart userdata" and never ran it: nginx was never installed
Fix:     added #!/bin/bash (userdata-v2-fixed.sh), terminated the broken instance and launched a new ob-web-v2 with the fixed script; curl shows Orbit Bazaar v2
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0303/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Servers are **cattle, not pets**: built by script (user data, then images and Terraform in Phase 7), replaced
  rather than repaired. If a server can't be rebuilt in minutes, that's the incident.
- Nobody SSHes in with shared keys: **Systems Manager Session Manager** (IAM-controlled, logged) replaces port 22
  entirely (lab 0304).
- IMDSv2 is enforced account-wide, disks are encrypted by default (an EC2 account setting), and every resource
  is tagged for cost and ownership.
- Web servers sit in **Auto Scaling groups** behind a **load balancer**, across at least two AZs.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0303
cat > ~/codekerdos/labs/0303/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0303 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0303/verify-result.txt for submission.
# Read-only: it only describes your AWS resources and never changes them. Run it BEFORE Cleanup.
# Works on Ubuntu (WSL2 or EC2), macOS and AWS CloudShell.
set -u
LAB=0303; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
running() { a ec2 describe-instances --filters Name=tag:Name,Values="$1" Name=instance-state-name,Values=running --query "Reservations[0].Instances[0].$2"; }
SGID=$(a ec2 describe-security-groups --filters Name=group-name,Values=ob-web-sg --query 'SecurityGroups[0].GroupId')
ID=$(running ob-web InstanceId); IP=$(running ob-web PublicIpAddress); IP2=$(running ob-web-v2 PublicIpAddress)
c_key()      { local m; m=$(stat -c %a "$HOME/.ssh/ob-key.pem" 2>/dev/null || stat -f %Lp "$HOME/.ssh/ob-key.pem" 2>/dev/null)
               [ "$(a ec2 describe-key-pairs --key-names ob-key --query 'KeyPairs[0].KeyType')" = ed25519 ] && { [ "$m" = 400 ] || [ "$m" = 600 ]; }; }
c_sg()       { local r; r=$(a ec2 describe-security-group-rules --filters Name=group-id,Values="$SGID" --query 'SecurityGroupRules[?!IsEgress].[FromPort,CidrIpv4]' | sort)
               [ "$(printf '%s\n' "$r" | wc -l | tr -d ' ')" -eq 2 ] && printf '%s\n' "$r" | grep -qE '^22[[:space:]]+[0-9.]+/32$' && printf '%s\n' "$r" | grep -qE '^80[[:space:]]+0\.0\.0\.0/0$'; }
c_inst()     { [ "$(running ob-web InstanceType)" = t3.micro ] && [ "$(running ob-web MetadataOptions.HttpTokens)" = required ] \
               && running ob-web IamInstanceProfile.Arn | grep -q 'instance-profile/ob-web-profile$'; }
c_http()     { local p; [ -n "$IP" ] && [ "$IP" != None ] && p=$(curl -fsS --max-time 5 "http://$IP") && printf '%s' "$p" | grep -q 'Orbit Bazaar' && printf '%s' "$p" | grep -q "$ID"; }
c_ssm()      { [ "$(a ssm describe-instance-information --filters Key=InstanceIds,Values="$ID" --query 'InstanceInformationList[0].PingStatus')" = Online ]; }
c_volume()   { [ "$(a ec2 describe-volumes --filters Name=attachment.instance-id,Values="$ID" --query 'Volumes[0].[VolumeType,Encrypted]' | tr '\t' ' ')" = "gp3 True" ]; }
c_v2()       { [ -n "$IP2" ] && [ "$IP2" != None ] && curl -fsS --max-time 5 "http://$IP2" | grep -q 'Orbit Bazaar v2'; }
c_facts()    { filled "$DIR/ec2-facts.md" && grep -q "^Instance ID: *i-" "$DIR/ec2-facts.md" && [ "$(grep -cE '^[A-Za-z0-9 ]+:[[:space:]]+[^[:space:]]' "$DIR/ec2-facts.md")" -ge 9 ]; }
c_incident() { incident "$DIR/incident.md"; }
c_ipchange() { [ "$(grep -cE '^(before|after): +[0-9.]+$' "$DIR/ip-change.txt")" -eq 2 ] && [ "$(awk '{print $2}' "$DIR/ip-change.txt" | sort -u | wc -l | tr -d ' ')" -eq 2 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · account: …${ACCOUNT: -4} · $AWS_REGION"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Key pair ob-key (ed25519); private key is 400"      "Step 1: create-key-pair, chmod 400" c_key
check 15 core    "ob-web-sg: only 22 from a /32 and 80 from all"      "Step 2: two inbound rules, nothing else" c_sg
check 15 core    "ob-web: t3.micro, IMDSv2 required, ob-web-profile"  "Step 4: the run-instances options" c_inst
check 15 core    "ob-web serves the page with its instance ID"        "Step 4: wait for cloud-init, then curl http://\$IP" c_http
check 5  core    "ob-web is Online in Systems Manager"                "Step 3: AmazonSSMManagedInstanceCore on ob-web-role" c_ssm
check 5  core    "Root volume is gp3 and encrypted"                   "Step 4: --block-device-mappings" c_volume
check 10 core    "ob-web-v2 serves the v2 page"                       "Fix-it question 3: relaunch with #!/bin/bash" c_v2
check 10 core    "ec2-facts.md: nine lines, no <blanks>"              "Step 5: the answer block fills it in" c_facts
check 15 core    "incident.md has Symptom, Cause and Fix"             "Fix-it: fill in all three lines" c_incident
check 5  stretch "ip-change.txt shows two different IPs"              "Step 6" c_ipchange
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0303/verify.sh.tmp ~/codekerdos/labs/0303/verify.sh && chmod +x ~/codekerdos/labs/0303/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0303/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0303/verify.sh
```

| Check | Points |
|---|---|
| Key pair, security group | 25 |
| Instance settings, page served, SSM, encrypted volume | 40 |
| Fix-it: v2 page | 10 |
| `ec2-facts.md` and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0303/verify-result.txt`
2. `ec2-facts.md`, `incident.md` and `userdata-v2-fixed.sh` from `~/codekerdos/labs/0303`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `Invalid IAM Instance Profile name` | The profile is seconds old | Wait 10 seconds, run `run-instances` again |
| `… instance type is not eligible for Free Tier` | Free plan accounts may only launch eligible types | Use `t3.micro` (or `t3.small`, `t4g.micro`, `t4g.small`) |
| `ssh: … Connection timed out` | Your public IP changed since Step 0 (home internet does that), so rule 22 no longer matches | `MYIP=$(curl -s https://checkip.amazonaws.com)/32`, then `authorize-security-group-ingress … --port 22 --cidr "$MYIP"` and revoke the old rule |
| `Permission denied (publickey)` | Wrong user or wrong key | User is `ubuntu`; `-i ~/.ssh/ob-key.pem` |
| `UNPROTECTED PRIVATE KEY FILE` | Key permissions too open (often on `/mnt/c`) | Keep it in `~/.ssh` and `chmod 400 ~/.ssh/ob-key.pem` |
| `curl` refused for the first minutes | cloud-init is still installing nginx | Wait; on the server `cloud-init status --wait` |
| SSM shows nothing or `ConnectionLost` | The agent needs a minute after boot, or the role is missing | Wait 2 minutes; check the instance profile on the instance |
| `$ID` or `$SG` empty | New terminal | `source ~/codekerdos/labs/0303/env.sh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`. Terminated instances cost nothing; everything else here is free but clutters the
account.

```bash
source ~/codekerdos/labs/0303/env.sh
IDS=$(aws ec2 describe-instances --filters Name=tag:Lab,Values=0303 Name=instance-state-name,Values=pending,running,stopping,stopped --query 'Reservations[].Instances[].InstanceId' --output text)
echo "terminating: $IDS"
aws ec2 terminate-instances --instance-ids $IDS --query 'TerminatingInstances[].CurrentState.Name' --output text
aws ec2 wait instance-terminated --instance-ids $IDS
aws ec2 delete-security-group --group-id "$SG"
aws ec2 delete-key-pair --key-name ob-key
rm -f ~/.ssh/ob-key.pem
aws iam remove-role-from-instance-profile --instance-profile-name ob-web-profile --role-name ob-web-role
aws iam delete-instance-profile --instance-profile-name ob-web-profile
aws iam detach-role-policy --role-name ob-web-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name ob-web-role
aws ec2 describe-instances --filters Name=tag:Lab,Values=0303 --query 'Reservations[].Instances[].State.Name' --output text
```

The last line prints only `terminated` (terminated instances stay listed for about an hour, then vanish).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- An instance = **AMI + type + network (subnet, SG) + login (key pair or SSM) + role + user data + EBS**.
- **User data** runs **once, as root, at first boot**, and needs a `#!` first line. Debug it in
  `/var/log/cloud-init-output.log` and `/var/log/cloud-init.log`.
- Security groups: **allow-only**, **stateful**; open the fewest ports, to the fewest addresses (`/32`).
- **IMDSv2** (token) only; the role's credentials come from metadata and rotate by themselves: no keys.
- Stopped instances still pay for disks; the public IP changes on stop/start; terminate when done.
- Fix broken servers by **replacing** them from a fixed script, not by hand.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Launch templates, Auto Scaling groups and load balancers
- Custom AMIs (lab 0313 makes one through AWS Backup) and EC2 Image Builder
- Spot instances and Savings Plans: lab 0314
- Elastic IPs: they're charged like any public IPv4 address; DNS names and load balancers are better
- Placement groups and dedicated hosts

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Launch an instance with the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-services-ec2-instances.html)
- [Run commands at launch (user data)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)
- [Use IMDSv2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)
- [Security groups](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html) · [Instance lifecycle](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)
- [Find Ubuntu AMIs with SSM parameters (Canonical)](https://documentation.ubuntu.com/aws/aws-how-to/instances/find-ubuntu-images/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0304 — Security Groups and the Cloud "Site Down" Ladder](0304-security-groups-cloud-ladder.md)
