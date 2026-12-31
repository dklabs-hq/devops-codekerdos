# 0501 — Jenkins on EC2: Install, Secure, and Run Your First Job

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 5 · CI/CD Pipelines | 23 · Jenkins Fundamentals | ⭐ Core 60 min · 🚀 Stretch 10 min | 🟡 Credits: one `c7i-flex.large` ≈ US$0.09 per hour **while running** + a 30 GiB disk ≈ US$0.09 per day while it exists. Stop it after every session | Jenkins LTS, EC2, security groups, SSH tunnel, `gh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In lab 0103 a Git hook ran your tests on every commit: a "CI server" made of ten lines of Bash. Real teams use a **CI server**
that watches the repository, runs the build on a separate machine, keeps the history of every run, and shows everyone the result.
**Jenkins** is the oldest and still one of the most used: free, open source, self-hosted, and extended by about 2,000 plugins.

Today you install Jenkins on its own EC2 instance, **without opening it to the internet**, and run your first job against a
GitHub repository.

| Piece | What it is | Today |
|---|---|---|
| **Controller** | The Jenkins server: web UI, configuration, job history, scheduling | Jenkins LTS on `ob-jenkins` (`c7i-flex.large`, Ubuntu 24.04) |
| **Job** (project) | A configured task Jenkins can run: where the code is, what to run, when | `ob-deals-freestyle` |
| **Build** | One run of a job, numbered `#1`, `#2`, … with its console log and result | ✅ `SUCCESS` · ❌ `FAILURE` · 🟡 `UNSTABLE` |
| **Workspace** | The folder where a build checks out the code and runs | `/var/lib/jenkins/workspace/<job>` |
| **Plugin** | An add-on: Git support, pipelines, test reports, colours, … | Suggested plugins + **AnsiColor** |
| **Executor** | A slot that runs one build at a time | 2 on the built-in node |
| **API token** | A revocable password for scripts and the REST API | Saved in `jenkins.env` (`chmod 600`), never in Git |

> 💡 **Analogy:** Jenkins is a **factory foreman**. Each **job** is a work order pinned on the wall, each **build** is one time the
> order was carried out (with a written report), the **workspace** is the workbench, and **plugins** are the extra tools the
> foreman has learned to use.

![Jenkins on EC2: your laptop opens an SSH tunnel to ob-jenkins through a security group that allows only port 22 from your IP; Jenkins listens on 127.0.0.1:8080 inside the server, so the browser on your laptop reaches it as localhost:8080; Jenkins clones ob-deals-api from GitHub over HTTPS and runs the tests in its workspace](images/0501-jenkins-on-ec2.svg)

### Your scenario

> 🎫 **Ticket OB-5011 · from Meera:** "The deals service is getting real traffic and changes every day. 'Run the tests on your
> laptop' isn't enough any more. Set up a Jenkins server for the team on AWS. It must **not** be reachable from the internet: a
> public Jenkins is one of the most attacked things on the web. Then make it test `ob-deals-api` on demand."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain what a CI server does that a Git hook can't
- Install Jenkins LTS on EC2 with user data (Java 21, the Jenkins apt repository and its signing key)
- Reach a private web UI through an **SSH tunnel** instead of opening a port to the internet
- Unlock Jenkins, install plugins, and create an admin user and an **API token**
- Create a freestyle job that clones a GitHub repository and runs its tests, and read its console output
- Use the Jenkins REST API from the terminal

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Phase 3, especially [0303](../../phase-03-cloud-aws/session-10-ec2-security-groups/0303-ec2-web-server.md) | `aws sts get-caller-identity` shows `:user/ob-admin` (sign in with `aws login --remote`) |
| Phase 4, especially [0403](../../phase-04-git/session-20-github-collaboration/0403-github-remotes-push-pull.md) | `gh auth status` says *Logged in to github.com* |
| Credits | Billing → **Credits** shows a balance; your budget alert from 0301 is still on |

> 🧭 **Where you run things:** every command runs in your **WSL Ubuntu** (or Mac) terminal. The only things you do in the browser
> are the Jenkins pages at `http://localhost:8080`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.
> 💰 The Jenkins server is used again in labs 0502 to 0505 and 0509. At the end of each session **stop** it (Cleanup); at the start of the
> next one, start it again with one command.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0501
cat > ~/codekerdos/labs/0501/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0501 — Start here. Checks the AWS and GitHub CLIs, finds the default VPC and your public IP, publishes the
# ob-deals-api repository to your GitHub account, and writes Jenkins' user data and the jenkins-up/down helpers.
# Safe to run again: it never overwrites the repository or a running server.
set -euo pipefail
W="$HOME/codekerdos/labs/0501"; L="$HOME/codekerdos/labs"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "AWS CLI signed in: account …${ACCOUNT: -4}, region $AWS_REGION"
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
command -v python3 >/dev/null || { echo "  ✖ python3 is missing → sudo apt install -y python3"; exit 1; }
VPC=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true --query 'Vpcs[0].VpcId' --output text)
if [ "$VPC" = None ]; then VPC=$(aws ec2 create-default-vpc --query Vpc.VpcId --output text); ok "default VPC re-created"; fi
SUBNET=$(aws ec2 describe-subnets --filters Name=vpc-id,Values="$VPC" Name=availability-zone,Values="${AWS_REGION}a" --query 'Subnets[0].SubnetId' --output text)
MYIP=$(curl -s --max-time 5 https://checkip.amazonaws.com)
[ -n "$MYIP" ] || { echo "  ✖ couldn't read your public IP (checkip.amazonaws.com)"; exit 1; }
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export VPC=$VPC SUBNET=$SUBNET MYIP=$MYIP/32
export AMI=resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id
export REPO=$GHUSER/ob-deals-api GHUSER=$GHUSER
EOF
ok "default VPC $VPC, subnet $SUBNET (${AWS_REGION}a), your IP $MYIP"

# ── The ob-deals-api repository (Orbit Bazaar's deals service) ──────────────────────────────────────────────────
if gh repo view "$GHUSER/ob-deals-api" --json name >/dev/null 2>&1; then
  ok "github.com/$GHUSER/ob-deals-api already exists: not touched"
else
  rm -rf "$W/seed" && mkdir -p "$W/seed/app" "$W/seed/tests" && cd "$W/seed"
  touch app/__init__.py tests/__init__.py
  cat > app/deals.py <<'EOF_PY'
"""Orbit Bazaar deals. All prices are whole rupees."""

FREE_DELIVERY_FROM = 999   # orders of ₹999 or more ship free
DELIVERY_FEE = 49

DEALS = [
    {"sku": "OB-BOTTLE", "name": "Space-grade water bottle", "price": 549, "discount": 10},
    {"sku": "OB-COFFEE", "name": "Moon-dust coffee, 250 g", "price": 349, "discount": 0},
    {"sku": "OB-PILLOW", "name": "Zero-gravity pillow", "price": 949, "discount": 15},
]


def sale_price(price, discount):
    """Price after a percentage discount, rounded to the nearest rupee (a half rupee rounds up)."""
    if not 0 <= discount <= 90:
        raise ValueError("discount must be between 0 and 90 percent")
    return (price * (100 - discount) + 50) // 100


def delivery_fee(total):
    """Delivery is free from FREE_DELIVERY_FROM upwards."""
    return 0 if total >= FREE_DELIVERY_FROM else DELIVERY_FEE


def catalogue():
    """Every deal with its sale price added."""
    return [dict(d, sale_price=sale_price(d["price"], d["discount"])) for d in DEALS]
EOF_PY
  cat > app/server.py <<'EOF_PY'
"""The Orbit Bazaar deals service: a tiny web server with no dependencies outside Python's standard library.

GET /        a small HTML page      GET /deals   the deals as JSON      GET /health  {"status": "ok", "version": …}
Settings come from environment variables: PORT (default 8000) and APP_VERSION (default "dev").
"""
import html
import json
import os
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

from app.deals import catalogue

VERSION = os.environ.get("APP_VERSION", "dev")
PORT = int(os.environ.get("PORT", "8000"))


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/health":
            self._send(200, "application/json", json.dumps({"status": "ok", "version": VERSION}))
        elif self.path == "/deals":
            self._send(200, "application/json", json.dumps(catalogue()))
        elif self.path == "/":
            rows = "".join(f"<li>{html.escape(d['name'])} — <s>₹{d['price']}</s> <b>₹{d['sale_price']}</b></li>"
                           for d in catalogue())
            page = (f"<!DOCTYPE html><html><head><meta charset='utf-8'><title>Orbit Bazaar deals</title></head>"
                    f"<body style='font-family: sans-serif'><h1>🛒 Orbit Bazaar deals</h1><ul>{rows}</ul>"
                    f"<p><small>version {html.escape(VERSION)}</small></p></body></html>")
            self._send(200, "text/html; charset=utf-8", page)
        else:
            self._send(404, "application/json", json.dumps({"error": "not found"}))

    def _send(self, status, content_type, body):
        data = body.encode()
        self.send_response(status)
        self.send_header("Content-Type", content_type)
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)


def main():
    print(f"ob-deals {VERSION} listening on port {PORT}", flush=True)
    ThreadingHTTPServer(("0.0.0.0", PORT), Handler).serve_forever()


if __name__ == "__main__":
    main()
EOF_PY
  cat > tests/test_deals.py <<'EOF_PY'
import unittest

from app.deals import catalogue, delivery_fee, sale_price


class SalePriceTest(unittest.TestCase):
    def test_no_discount(self):
        self.assertEqual(sale_price(349, 0), 349)

    def test_rounds_down_below_half(self):
        self.assertEqual(sale_price(549, 10), 494)      # 494.10

    def test_rounds_up_from_half(self):
        self.assertEqual(sale_price(949, 15), 807)      # 806.65

    def test_rejects_silly_discounts(self):
        with self.assertRaises(ValueError):
            sale_price(100, 95)


class DeliveryTest(unittest.TestCase):
    def test_fee_below_threshold(self):
        self.assertEqual(delivery_fee(998), 49)

    def test_free_from_threshold(self):
        self.assertEqual(delivery_fee(999), 0)


class CatalogueTest(unittest.TestCase):
    def test_every_deal_has_a_sale_price(self):
        self.assertTrue(all("sale_price" in d for d in catalogue()))
EOF_PY
  cat > tests/test_server.py <<'EOF_PY'
import json
import threading
import unittest
import urllib.request
from http.server import ThreadingHTTPServer

from app.server import Handler


class ServerTest(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        cls.httpd = ThreadingHTTPServer(("127.0.0.1", 0), Handler)      # port 0: any free port
        cls.base = f"http://127.0.0.1:{cls.httpd.server_address[1]}"
        threading.Thread(target=cls.httpd.serve_forever, daemon=True).start()

    @classmethod
    def tearDownClass(cls):
        cls.httpd.shutdown()

    def get(self, path):
        with urllib.request.urlopen(self.base + path) as r:
            return r.status, r.read().decode()

    def test_health(self):
        status, body = self.get("/health")
        self.assertEqual(status, 200)
        self.assertEqual(json.loads(body)["status"], "ok")

    def test_deals_json(self):
        status, body = self.get("/deals")
        self.assertEqual(status, 200)
        self.assertEqual(len(json.loads(body)), 3)

    def test_home_page(self):
        status, body = self.get("/")
        self.assertIn("Orbit Bazaar deals", body)
EOF_PY
  printf 'pytest==9.2.0\n' > requirements-dev.txt
  printf '.venv/\n__pycache__/\n*.pyc\nreports/\ndist/\n.pytest_cache/\n' > .gitignore
  cat > README.md <<'EOF_MD'
# ob-deals-api

Orbit Bazaar's deals service. Python standard library only.

    python3 -m app.server                    # http://localhost:8000  (/, /deals, /health)
    python3 -m unittest discover -s tests    # the tests, no installs needed
EOF_MD
  python3 -m unittest discover -s tests -q 2>&1 | tail -1
  git init -q -b main && git add -A && git -c commit.gpgsign=false commit -q -m "OB-5010: deals service with tests"
  gh repo create "ob-deals-api" --public --description "Orbit Bazaar deals service (CodeKerdos Phase 5)" --source . --remote origin --push >/dev/null
  cd "$W" && rm -rf "$W/seed"
  ok "github.com/$GHUSER/ob-deals-api published (public)"
fi

# ── Jenkins: the server's first-boot script ──────────────────────────────────────────────────────────────────
cat > userdata-jenkins.sh <<'UD'
#!/bin/bash
# Jenkins controller for Orbit Bazaar. cloud-init runs this ONCE, as root, on the first boot.
set -euxo pipefail
apt-get update -y
apt-get install -y fontconfig openjdk-21-jre git python3-venv curl
install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key -o /etc/apt/keyrings/jenkins-keyring.asc
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" > /etc/apt/sources.list.d/jenkins.list
apt-get update -y
apt-get install -y jenkins
# Listen on localhost only: even if someone opens port 8080 in the security group, Jenkins won't answer from outside.
mkdir -p /etc/systemd/system/jenkins.service.d
printf '[Service]\nEnvironment="JENKINS_LISTEN_ADDRESS=127.0.0.1"\n' > /etc/systemd/system/jenkins.service.d/override.conf
systemctl daemon-reload
systemctl enable jenkins
systemctl restart jenkins
UD
ok "userdata-jenkins.sh (Java 21 + Jenkins LTS, listening on localhost only)"

# ── Helpers shared by the Jenkins labs (0501–0505, 0509) ───────────────────────────────────────────────────────────────
cat > "$L/jenkins-up.sh" <<'UP'
#!/usr/bin/env bash
# jenkins-up.sh — start ob-jenkins if it's stopped, allow SSH from your current IP only, and open the tunnel:
#   http://localhost:8080 → Jenkins      http://localhost:8000 → the ob-deals service (lab 0502)
set -euo pipefail
L="$HOME/codekerdos/labs"; . "$L/jenkins.env"
export AWS_PAGER=""
STATE=$(aws ec2 describe-instances --instance-ids "$JID" --query 'Reservations[0].Instances[0].State.Name' --output text)
[ "$STATE" = stopping ] && aws ec2 wait instance-stopped --instance-ids "$JID"
[ "$STATE" = running ] || { aws ec2 start-instances --instance-ids "$JID" >/dev/null; echo "▶ starting $JID …"; }
aws ec2 wait instance-running --instance-ids "$JID"
NEWIP=$(aws ec2 describe-instances --instance-ids "$JID" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
grep -v '^export JIP=' "$L/jenkins.env" > "$L/jenkins.env.tmp"; echo "export JIP=$NEWIP" >> "$L/jenkins.env.tmp"
cat "$L/jenkins.env.tmp" > "$L/jenkins.env"; rm -f "$L/jenkins.env.tmp"
sed "s/^  HostName .*/  HostName $NEWIP/" "$L/ssh_config" > "$L/ssh_config.tmp" && cat "$L/ssh_config.tmp" > "$L/ssh_config" && rm -f "$L/ssh_config.tmp"
MYIP="$(curl -s --max-time 5 https://checkip.amazonaws.com)/32"
for OLD in $(aws ec2 describe-security-group-rules --filters Name=group-id,Values="$JSG" \
             --query 'SecurityGroupRules[?!IsEgress && FromPort==`22`].CidrIpv4' --output text); do
  [ "$OLD" = "$MYIP" ] || { aws ec2 revoke-security-group-ingress --group-id "$JSG" --protocol tcp --port 22 --cidr "$OLD" >/dev/null; echo "✖ removed old SSH rule for $OLD"; }
done
aws ec2 describe-security-group-rules --filters Name=group-id,Values="$JSG" --query 'SecurityGroupRules[?!IsEgress].CidrIpv4' --output text | grep -qF "$MYIP" \
  || { aws ec2 authorize-security-group-ingress --group-id "$JSG" --protocol tcp --port 22 --cidr "$MYIP" >/dev/null; echo "✔ SSH allowed from your IP $MYIP"; }
pkill -f 'ssh .*ob-jenkins-tunnel' 2>/dev/null || true
until ssh -F "$L/ssh_config" -o ConnectTimeout=5 ob-jenkins true 2>/dev/null; do echo "… waiting for SSH on $NEWIP"; sleep 5; done
ssh -F "$L/ssh_config" -fN -o ExitOnForwardFailure=yes -L 8080:localhost:8080 -L 8000:localhost:8000 ob-jenkins-tunnel
until curl -s -o /dev/null --max-time 3 http://localhost:8080/login; do echo "… waiting for Jenkins to start"; sleep 5; done
echo "✅ ob-jenkins is up at $NEWIP · Jenkins: http://localhost:8080 · deals service: http://localhost:8000"
UP
cat > "$L/jenkins-down.sh" <<'DOWN'
#!/usr/bin/env bash
# jenkins-down.sh — close the tunnel and STOP ob-jenkins (its disk and settings stay; credits stop for the instance).
set -euo pipefail
L="$HOME/codekerdos/labs"; . "$L/jenkins.env"; export AWS_PAGER=""
pkill -f 'ssh .*ob-jenkins-tunnel' 2>/dev/null || true
aws ec2 stop-instances --instance-ids "$JID" --query 'StoppingInstances[0].CurrentState.Name' --output text
aws ec2 wait instance-stopped --instance-ids "$JID"
echo "⏹ ob-jenkins stopped. Start it again with: ~/codekerdos/labs/jenkins-up.sh"
DOWN
chmod +x "$L/jenkins-up.sh" "$L/jenkins-down.sh"
ok "~/codekerdos/labs/jenkins-up.sh and jenkins-down.sh (start/stop + tunnel)"
echo "READY — run: source ~/codekerdos/labs/0501/env.sh"
START_SH
mv ~/codekerdos/labs/0501/start-lab.sh.tmp ~/codekerdos/labs/0501/start-lab.sh && chmod +x ~/codekerdos/labs/0501/start-lab.sh && ~/codekerdos/labs/0501/start-lab.sh
```

</details>

```bash
source ~/codekerdos/labs/0501/env.sh && cd ~/codekerdos/labs/0501
gh repo view "$REPO" --web
cat userdata-jenkins.sh
```

**🔍 What you have:** `ob-deals-api` is the Orbit Bazaar **deals service**: a small Python web server (`/`, `/deals`, `/health`)
with 10 tests. It's in **your** GitHub account, public, and it's the project every lab in this phase builds, tests and deploys.

✅ **Checkpoint:** `READY`, and your browser shows `github.com/<you>/ob-deals-api` with `app/`, `tests/` and one commit.

> 🔁 **New terminal?** Always start with `source ~/codekerdos/labs/0501/env.sh`.

---

### ⭐ Step 1 — The Front Door: a Key and One Port

```bash
source ~/codekerdos/labs/0501/env.sh && cd ~/codekerdos/labs/0501
mkdir -p ~/.ssh && chmod 700 ~/.ssh
aws ec2 create-key-pair --key-name ob-jenkins-key --key-type ed25519 \
  --tag-specifications 'ResourceType=key-pair,Tags=[{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0501}]' \
  --query KeyMaterial --output text > ~/.ssh/ob-jenkins-key.pem
chmod 400 ~/.ssh/ob-jenkins-key.pem
JSG=$(aws ec2 create-security-group --group-name ob-jenkins-sg --description "Jenkins: SSH from my IP only, no web port" \
  --vpc-id "$VPC" --tag-specifications 'ResourceType=security-group,Tags=[{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0501}]' \
  --query GroupId --output text)
echo "export JSG=$JSG" >> env.sh
aws ec2 authorize-security-group-ingress --group-id "$JSG" --protocol tcp --port 22 --cidr "$MYIP" --query 'Return'
aws ec2 describe-security-group-rules --filters Name=group-id,Values="$JSG" \
  --query 'SecurityGroupRules[?!IsEgress].[IpProtocol,FromPort,CidrIpv4]' --output table
```

**🔍 Why there's no rule for port 8080:** Jenkins' web UI runs on port 8080. Internet-wide scanners look for open Jenkins servers
all day, because a Jenkins with a weak password or an old plugin hands an attacker a machine that holds your source code,
credentials and deployment access. So the only way in is **SSH from your IP**, and you'll reach the web UI **through** that SSH
connection (Step 3).

✅ **Checkpoint:** exactly one inbound rule: `tcp 22 <your IP>/32`.

---

### ⭐ Step 2 — Launch the Jenkins Server

```bash
source ~/codekerdos/labs/0501/env.sh && cd ~/codekerdos/labs/0501
JID=$(aws ec2 run-instances --image-id "$AMI" --instance-type c7i-flex.large \
  --key-name ob-jenkins-key --security-group-ids "$JSG" --subnet-id "$SUBNET" --associate-public-ip-address \
  --user-data file://userdata-jenkins.sh --metadata-options HttpTokens=required,HttpEndpoint=enabled \
  --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=30,VolumeType=gp3,Encrypted=true,DeleteOnTermination=true}' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ob-jenkins},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0501}]' \
                       'ResourceType=volume,Tags=[{Key=Name,Value=ob-jenkins-root},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0501}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-running --instance-ids "$JID"
JIP=$(aws ec2 describe-instances --instance-ids "$JID" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "$JID $JIP"
```

Save the server's details where every Phase 5 lab can find them, and an SSH config for it:

```bash
source ~/codekerdos/labs/0501/env.sh && cd ~/codekerdos/labs
printf 'export AWS_REGION=%s AWS_PAGER=""\nexport JID=%s JSG=%s\nexport JIP=%s\n' "$AWS_REGION" "$JID" "$JSG" "$JIP" > jenkins.env
printf 'jssh() { ssh -F "$HOME/codekerdos/labs/ssh_config" ob-jenkins "$@"; }\n' >> jenkins.env
chmod 600 jenkins.env
printf 'Host ob-jenkins ob-jenkins-tunnel\n  HostName %s\n  User ubuntu\n  IdentityFile ~/.ssh/ob-jenkins-key.pem\n  HostKeyAlias ob-jenkins\n  StrictHostKeyChecking accept-new\n  UserKnownHostsFile ~/.ssh/ob_known_hosts\n  ServerAliveInterval 30\n' "$JIP" > ssh_config
cat ssh_config
source ~/codekerdos/labs/jenkins.env
until jssh 'test -f /var/lib/jenkins/secrets/initialAdminPassword' 2>/dev/null; do echo "… cloud-init is installing Java and Jenkins"; sleep 15; done
jssh 'cloud-init status; java -version 2>&1 | head -1; systemctl is-active jenkins; sudo ss -ltnp | grep 8080'
```

**🔍 What you set up**

| Thing | Why |
|---|---|
| `c7i-flex.large` (2 vCPU, 4 GiB) | Jenkins is a Java program: it needs more memory than a `t3.micro` has. Still on the Free plan list |
| 30 GiB encrypted disk | Jenkins keeps every build's log, workspace and artifacts in `/var/lib/jenkins`; Docker images (lab 0505) need room too |
| `jenkins.env` (`chmod 600`) | The server's ID, IP and (Step 4) your API token: readable by you only, outside any Git repository |
| `HostKeyAlias ob-jenkins` | SSH remembers the server's key under a **name**, not its IP. Stopping and starting gives it a new IP; the key stays trusted |
| `jssh` | Short for `ssh -F ~/codekerdos/labs/ssh_config ob-jenkins`: runs a command on the server |
| `127.0.0.1:8080` in `ss` | Jenkins listens on **localhost only** (the user data set `JENKINS_LISTEN_ADDRESS`): a second lock behind the security group |

✅ **Checkpoint:** `status: done`, `openjdk version "21…`, `active`, and `LISTEN … 127.0.0.1:8080 … java` (Java may write it as
`[::ffff:127.0.0.1]:8080`: the same address). cloud-init takes 3 to 5 minutes.

---

### ⭐ Step 3 — Through the Tunnel: Unlock Jenkins

```bash
~/codekerdos/labs/jenkins-up.sh
source ~/codekerdos/labs/jenkins.env
jssh 'sudo cat /var/lib/jenkins/secrets/initialAdminPassword'
```

**🔍 The SSH tunnel:** `jenkins-up.sh` runs `ssh -fN -L 8080:localhost:8080 …`: SSH listens on port 8080 **on your laptop** and
carries anything sent there, encrypted, to `localhost:8080` **on the server**. Your browser talks to `localhost`; nothing on the
internet can.

Now in your browser, open **http://localhost:8080**:

1. **Unlock Jenkins:** paste the password that `jssh` printed → **Continue**.
2. **Customize Jenkins:** **Install suggested plugins** (2 to 3 minutes).
3. **Create First Admin User:** a username (lowercase, for example your GitHub username), a strong password, your name and email →
   **Save and Continue**.
4. **Instance Configuration:** keep `http://localhost:8080/` → **Save and Finish** → **Start using Jenkins**.

✅ **Checkpoint:** the Jenkins dashboard says **Welcome to Jenkins!**, with your name at the top right.

---

### ⭐ Step 4 — An API Token for the Terminal

Scripts (and `verify.sh`) shouldn't use your password. Create a **token** you can revoke at any time:

1. Click your **name** (top right) → **Security** → **API Token** → **Add new Token**.
2. Name it `cli-0501` → **Generate** → **copy** the token. Jenkins shows it **once**.

Save it without it appearing on screen or in your shell history (`stty -echo` hides what you paste):

```bash
cd ~/codekerdos/labs
printf 'Jenkins username: '; read -r JU
printf 'Paste the API token (hidden): '; stty -echo; read -r JT; stty echo; echo
printf 'export JUSER=%s JTOKEN=%s\n' "$JU" "$JT" >> jenkins.env
unset JU JT
chmod 600 jenkins.env && ls -l jenkins.env
source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" http://localhost:8080/whoAmI/api/json | python3 -m json.tool | grep -E '"(name|authenticated)"'
curl -s -o /dev/null -w 'without the token: HTTP %{http_code}\n' http://localhost:8080/api/json
```

**🔍 What you see:** with the token, Jenkins knows who you are (`"authenticated": true`, your username). Without it, **HTTP 403**:
anonymous visitors can't see anything. Everything you click in the UI also has a REST API at `…/api/json`.

✅ **Checkpoint:** `-rw------- … jenkins.env`, your username with `"authenticated": true`, and `without the token: HTTP 403`.

> 🔐 The token is as powerful as your password. It lives only in `jenkins.env`: never in Git, screenshots, chats or AI tools. If it
> leaks: **Security → API Token → Revoke**, then make a new one.

---

### ⭐ Step 5 — Plugins: What Jenkins Can Do

In the browser: **Manage Jenkins** → **Plugins** → **Installed plugins**. Search for each of these:

| Plugin | What it adds |
|---|---|
| **Git** | Clone and poll Git repositories |
| **Pipeline** | Jobs written as code in a `Jenkinsfile` (lab 0502) |
| **Pipeline Graph View** | The stage-by-stage picture of a pipeline run |
| **Credentials Binding** | Hands secrets to a build as masked variables (lab 0502) |
| **JUnit** | Reads test reports: counts, trends, failed tests |
| **Timestamper** | A time on every console line |

Now **Available plugins** → search **AnsiColor** → tick it → **Install**. (It shows coloured test output; lab 0502 uses it.)

Check from the terminal:

```bash
source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" 'http://localhost:8080/pluginManager/api/json?depth=1&tree=plugins[shortName,version]' \
  | python3 -c 'import json,sys; p={x["shortName"]: x["version"] for x in json.load(sys.stdin)["plugins"]}; print(len(p), "plugins"); [print(" ", k, p.get(k, "MISSING")) for k in ("git", "workflow-aggregator", "pipeline-graph-view", "credentials-binding", "junit", "timestamper", "ansicolor")]'
```

✅ **Checkpoint:** about 90 plugins, and a version number (not `MISSING`) for all seven.

> 💡 **Plugins are code that runs inside Jenkins with full access.** Install only what you need, keep them updated (**Manage
> Jenkins** shows a warning when a plugin has a security fix), and remove the ones you stop using.

---

### ⭐ Step 6 — Your First Job

> 🎫 **Ticket OB-5012:** "Make Jenkins run the `ob-deals-api` tests on demand."

In the browser: **+ New Item** (or **New Item** on the left):

1. Name: `ob-deals-freestyle` → **Freestyle project** → **OK**.
2. **Source Code Management** → **Git** → Repository URL: `https://github.com/<your-username>/ob-deals-api.git` (no credentials
   needed: the repository is public) → **Branch Specifier:** `*/main`.
3. **Build Steps** → **Add build step** → **Execute shell** → Command:
   `python3 -m unittest discover -s tests -v`
4. **Save** → **Build Now** (left). Click build **#1** → **Console Output**.

Trigger build #2 from the terminal and read the result through the API:

```bash
source ~/codekerdos/labs/jenkins.env
curl -s -X POST -u "$JUSER:$JTOKEN" http://localhost:8080/job/ob-deals-freestyle/build -w 'queued: HTTP %{http_code}\n'
sleep 20
curl -s -u "$JUSER:$JTOKEN" 'http://localhost:8080/job/ob-deals-freestyle/lastBuild/api/json?tree=number,result,duration' ; echo
jssh 'sudo ls /var/lib/jenkins/workspace/ob-deals-freestyle'
```

**🔍 What a build does**

| Console line | Meaning |
|---|---|
| `Started by user …` / `Started by remote host` | Who or what triggered it: you, the API, a schedule, a Git change |
| `Building in workspace /var/lib/jenkins/workspace/ob-deals-freestyle` | The job's workbench on the server |
| `> git fetch … https://github.com/…` · `Checking out Revision 1a2b3c… (refs/remotes/origin/main)` | Clones or updates the code, then checks out the newest commit on `main` |
| `+ python3 -m unittest …` | Your build step (Jenkins runs it with `sh -xe`: shows each command, stops at the first error) |
| `Ran 10 tests … OK` · `Finished: SUCCESS` | Exit code 0 → **SUCCESS**; any other exit code → **FAILURE** |

✅ **Checkpoint:** builds #1 and #2 are green; the API prints `{"_class":…,"duration":…,"number":2,"result":"SUCCESS"}`, and the
workspace has `app`, `tests` and `README.md`.

---

### 🚀 Step 7 — The Job Is Just XML  ·  *stretch*

Every click-configured job is stored as a `config.xml` file on the server. Back it up, then add a schedule:

```bash
source ~/codekerdos/labs/jenkins.env && cd ~/codekerdos/labs/0501
curl -s -u "$JUSER:$JTOKEN" http://localhost:8080/job/ob-deals-freestyle/config.xml > ob-deals-freestyle.config.xml
grep -E '<url>|<name>|<command>' ob-deals-freestyle.config.xml
```

In the UI: `ob-deals-freestyle` → **Configure** → **Triggers** → **Build periodically** → Schedule `H 3 * * *` → **Save**. (`H`
spreads jobs: Jenkins picks a fixed minute for this job, so all nightly jobs don't start at 03:00 sharp.)

**🔍 The problem with clicking:** nobody reviews a click. This XML lives on the server, not in Git: no history, no pull request,
no way to see who changed the branch last week. Lab 0502 moves the job **into the repository** as a `Jenkinsfile`.

✅ **Checkpoint:** `ob-deals-freestyle.config.xml` shows your GitHub URL, `*/main` and the `unittest` command.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The Nightly Job Never Passes"  ·  ~10 min

> 🎫 **Incident OB-5014 · from Ravi:** "I copied our old nightly job from the previous Jenkins with its `config.xml`. It fails
> every time, and the tests pass on my laptop!"

Create the problem (Ravi's job, imported through the API):

```bash
source ~/codekerdos/labs/0501/env.sh && source ~/codekerdos/labs/jenkins.env && cd ~/codekerdos/labs/0501
cat > nightly.config.xml <<EOF
<?xml version='1.1' encoding='UTF-8'?>
<project>
  <description>Nightly test run of ob-deals-api (imported by Ravi)</description>
  <scm class="hudson.plugins.git.GitSCM">
    <configVersion>2</configVersion>
    <userRemoteConfigs><hudson.plugins.git.UserRemoteConfig><url>https://github.com/$REPO.git</url></hudson.plugins.git.UserRemoteConfig></userRemoteConfigs>
    <branches><hudson.plugins.git.BranchSpec><name>*/master</name></hudson.plugins.git.BranchSpec></branches>
  </scm>
  <triggers><hudson.triggers.TimerTrigger><spec>H 2 * * *</spec></hudson.triggers.TimerTrigger></triggers>
  <builders><hudson.tasks.Shell><command>python3 -m unittest discover -s tests -v</command></hudson.tasks.Shell></builders>
</project>
EOF
curl -s -u "$JUSER:$JTOKEN" -X POST -H 'Content-Type: application/xml' --data-binary @nightly.config.xml \
  'http://localhost:8080/createItem?name=ob-deals-nightly' -w 'created: HTTP %{http_code}\n'
curl -s -u "$JUSER:$JTOKEN" -X POST http://localhost:8080/job/ob-deals-nightly/build -w 'queued: HTTP %{http_code}\n'
```

Wait 20 seconds, then open `ob-deals-nightly` → build **#1** → **Console Output**.

1. What does the last `ERROR:` line say? Did Jenkins even run the tests?
2. Compare the job with yours. What is different, and why does it matter for this repository?
3. Fix the job and prove it with a green build.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `ERROR: Couldn't find any revision to build. Verify the repository and branch configuration for this job.` and
   `Finished: FAILURE`. The tests never ran: the build failed at checkout.
2. The **Branch Specifier** is `*/master`. The old repository's default branch was `master`; `ob-deals-api` (like every repository
   GitHub creates today) uses **`main`**, so there's no `master` branch to build. The tests "pass on Ravi's laptop" because his
   laptop has the right branch checked out.
3. In the UI: `ob-deals-nightly` → **Configure** → **Source Code Management** → Branch Specifier `*/main` → **Save** → **Build
   Now**. Or the same change through the API:

```bash
source ~/codekerdos/labs/jenkins.env && cd ~/codekerdos/labs/0501
curl -s -u "$JUSER:$JTOKEN" http://localhost:8080/job/ob-deals-nightly/config.xml | sed 's|<name>\*/master</name>|<name>*/main</name>|' > nightly-fixed.config.xml
grep '<name>' nightly-fixed.config.xml
curl -s -u "$JUSER:$JTOKEN" -X POST -H 'Content-Type: application/xml' --data-binary @nightly-fixed.config.xml \
  http://localhost:8080/job/ob-deals-nightly/config.xml -w 'updated: HTTP %{http_code}\n'
curl -s -u "$JUSER:$JTOKEN" -X POST http://localhost:8080/job/ob-deals-nightly/build -w 'queued: HTTP %{http_code}\n'
sleep 20
curl -s -u "$JUSER:$JTOKEN" 'http://localhost:8080/job/ob-deals-nightly/lastBuild/api/json?tree=number,result'; echo
```

   `<name>*/main</name>`, `updated: HTTP 200`, then `"number":2,"result":"SUCCESS"`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0501/incident.md <<'EOF'
Symptom: <what the console said, and where the build stopped>
Cause:   <the setting, and why it's wrong for this repository>
Fix:     <what you changed, and the proof>
EOF
vim ~/codekerdos/labs/0501/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix the job first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0501/incident.md <<'EOF'
Symptom: ob-deals-nightly build #1 failed at checkout with "ERROR: Couldn't find any revision to build. Verify the repository and branch configuration"; the tests never ran
Cause:   the imported config.xml had Branch Specifier */master, but ob-deals-api's only branch is main, so Jenkins had nothing to check out
Fix:     changed the Branch Specifier to */main (Configure, or POST of the fixed config.xml) and ran Build Now; build #2 is SUCCESS with "Ran 10 tests … OK"
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0501/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Jenkins is reached through a **VPN**, a private network, or a login proxy with company single sign-on and HTTPS, never as an
  open port with a password.
- Builds run on separate **agents** (other machines or containers), not on the controller: a bad build can't damage Jenkins
  itself, and teams can add capacity. The built-in node gets 0 executors.
- Jenkins' own setup is code too: **Configuration as Code (JCasC)** in a YAML file, plugins pinned in a list, and
  `/var/lib/jenkins` backed up (AWS Backup from lab 0313 works).
- GitHub **webhooks** tell Jenkins about a push immediately. Our Jenkins isn't reachable from GitHub, so lab 0502 uses polling.
- Many teams now pick a hosted CI (GitHub Actions, GitLab CI) for new projects; Jenkins stays strong where builds need special
  hardware, private networks or very custom workflows. You'll use both in this phase.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Keep the tunnel open (`~/codekerdos/labs/jenkins-up.sh`), then:

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0501
cat > ~/codekerdos/labs/0501/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0501 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0501/verify-result.txt for submission.
# Read-only: it reads your AWS account, your Jenkins (through the SSH tunnel) and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0501; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
ENVF="$HOME/codekerdos/labs/jenkins.env"
[ -f "$ENVF" ] && . "$ENVF"
jget() { curl -fsS --max-time 10 -u "${JUSER:-x}:${JTOKEN:-x}" "http://localhost:8080/$1" 2>/dev/null; }   # jget <path>  (Jenkins API, GET)
jssh() { ssh -F "$HOME/codekerdos/labs/ssh_config" -o BatchMode=yes -o ConnectTimeout=8 ob-jenkins "$@" 2>/dev/null; }
c_envfile()   { [ -f "$ENVF" ] && [ "$(stat -c %a "$ENVF" 2>/dev/null || stat -f %Lp "$ENVF")" = 600 ] && [ -n "${JTOKEN:-}" ]; }
c_instance()  { [ "$(a ec2 describe-instances --instance-ids "$JID" --query 'Reservations[0].Instances[0].[State.Name,MetadataOptions.HttpTokens]' --output text | tr '\t' ' ')" = "running required" ]; }
c_sg()        { R=$(a ec2 describe-security-group-rules --filters Name=group-id,Values="$JSG" --query 'SecurityGroupRules[?!IsEgress].[FromPort,ToPort,CidrIpv4]' --output text)
                [ -n "$R" ] && ! printf '%s\n' "$R" | awk '!($1 == 22 && $2 == 22 && $3 ~ /\/32$/)' | grep -q .; }
c_local()     { S=$(jssh 'ss -ltn'); printf '%s' "$S" | grep -qE '127\.0\.0\.1\]?:8080' && ! printf '%s' "$S" | grep -qE '(0\.0\.0\.0|\*|\[::\]):8080'; }
c_api()       { [ "$(jget whoAmI/api/json | pj 'd["authenticated"] and d["name"] != "anonymous"')" = True ]; }
c_ansicolor() { jget 'pluginManager/api/json?depth=1&tree=plugins[shortName,active]' | pj '[p["shortName"] for p in d["plugins"] if p["active"]]' | grep -q "'ansicolor'"; }
c_freestyle() { C=$(jget job/ob-deals-freestyle/config.xml); printf '%s' "$C" | grep -qi "github.com/$GHUSER/ob-deals-api" && printf '%s' "$C" | grep -q '<name>\*/main</name>' \
                && [ "$(jget job/ob-deals-freestyle/lastSuccessfulBuild/api/json | pj 'd["result"]')" = SUCCESS ]; }
c_nightly()   { jget job/ob-deals-nightly/config.xml | grep -q '<name>\*/main</name>' && [ "$(jget job/ob-deals-nightly/lastBuild/api/json | pj 'd["result"]')" = SUCCESS ]; }
c_incident()  { incident "$DIR/incident.md"; }
c_stretch()   { [ -s "$DIR/ob-deals-freestyle.config.xml" ] && jget job/ob-deals-freestyle/config.xml | grep -q 'TimerTrigger'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · Jenkins user: ${JUSER:-?}"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "jenkins.env holds your token, chmod 600"         "Step 4: save the token, then chmod 600 ~/codekerdos/labs/jenkins.env" c_envfile
check 10 core    "ob-jenkins running, IMDSv2 required"            "Step 2; if stopped: ~/codekerdos/labs/jenkins-up.sh" c_instance
check 15 core    "Security group: only SSH, only from /32"        "Step 1: no 8080 rule, no 0.0.0.0/0" c_sg
check 5  core    "Jenkins listens on 127.0.0.1:8080 only"         "Step 2: the user data's JENKINS_LISTEN_ADDRESS" c_local
check 10 core    "Jenkins API answers with your token"            "Step 3–4: tunnel open (jenkins-up.sh) and a valid token" c_api
check 10 core    "AnsiColor plugin installed"                     "Step 5: Manage Jenkins → Plugins → Available → AnsiColor" c_ansicolor
check 20 core    "ob-deals-freestyle: your repo, */main, green"   "Step 6: Git URL, */main, Execute shell, Build Now" c_freestyle
check 10 core    "ob-deals-nightly fixed and green"               "Fix-it: Branch Specifier */main, then Build Now" c_nightly
check 15 core    "incident.md has Symptom, Cause and Fix"         "Fix-it: fill in all three lines" c_incident
check 10 stretch "config.xml backed up, nightly schedule set"     "Step 7: save config.xml; Build periodically H 3 * * *" c_stretch
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0501/verify.sh.tmp ~/codekerdos/labs/0501/verify.sh && chmod +x ~/codekerdos/labs/0501/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0501/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0501/verify.sh
```

| Check | Points |
|---|---|
| The server: token file, instance, security group, localhost-only | 35 |
| Jenkins: API, plugin, your freestyle job | 40 |
| The Fix-it job and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0501/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0501`
3. A screenshot of `ob-deals-freestyle` build #1's **Console Output** (the end, with `Finished: SUCCESS`)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `InvalidParameterCombination … not eligible for Free Tier` on `run-instances` | Your account's Free plan list differs | `aws ec2 describe-instance-types --filters Name=free-tier-eligible,Values=true --query 'InstanceTypes[].InstanceType'`; use `m7i-flex.large` (or `t3.small`, slower) |
| The `until jssh …` loop runs for more than 8 minutes | cloud-init failed (often a typo in user data, or the apt key) | `jssh 'sudo tail -30 /var/log/cloud-init-output.log'` |
| `ssh: connect to host … port 22: Connection timed out` | Your public IP changed (new Wi-Fi, mobile hotspot) | `~/codekerdos/labs/jenkins-up.sh` updates the rule for your current IP |
| `bind [127.0.0.1]:8080: Address already in use` | Something on your laptop uses 8080 (an old tunnel, or another app) | `pkill -f ob-jenkins-tunnel`, then `jenkins-up.sh` again; check with `ss -ltnp \| grep 8080` |
| The browser can't open `localhost:8080` (WSL) | The tunnel isn't running, or Windows localhost forwarding is off | Run `jenkins-up.sh`; `curl -sI http://localhost:8080/login` in WSL must answer. If WSL answers but Windows doesn't, restart WSL with `wsl --shutdown` in PowerShell |
| `HTTP 401` from the API | Wrong username or token, or `jenkins.env` not sourced | `source ~/codekerdos/labs/jenkins.env`; make a new token (Step 4) and replace the `JUSER/JTOKEN` line with `vim ~/codekerdos/labs/jenkins.env` |
| `createItem` returns `HTTP 400 … A job already exists with the name` | You ran the Fix-it block twice | Fine: the job is there |
| Plugin installation hangs or fails | The server can't reach the update site (rare) | **Manage Jenkins → Plugins → Advanced settings → Check now**; `jssh 'curl -sI https://updates.jenkins.io'` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`, **stop** the server. Its disk keeps Jenkins exactly as you left it for lab 0502:

```bash
~/codekerdos/labs/jenkins-down.sh
```

Next session, `~/codekerdos/labs/jenkins-up.sh` starts it, updates the SSH rule if your IP changed, and opens the tunnel.

<details>
<summary>🗑️ <b>Click to view</b> — delete the Jenkins server completely (only when you've finished Phase 5)</summary>

```bash
source ~/codekerdos/labs/jenkins.env
pkill -f ob-jenkins-tunnel 2>/dev/null; true
aws ec2 terminate-instances --instance-ids "$JID" --query 'TerminatingInstances[0].CurrentState.Name' --output text
aws ec2 wait instance-terminated --instance-ids "$JID"
aws ec2 delete-security-group --group-id "$JSG"
aws ec2 delete-key-pair --key-name ob-jenkins-key
rm -f ~/.ssh/ob-jenkins-key.pem
aws ec2 describe-instances --filters Name=tag:Lab,Values=0501 --query 'Reservations[].Instances[].State.Name' --output text
```

The last line prints only `terminated`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A **CI server** runs builds on a separate machine, on demand or automatically, and keeps every run's log and result.
- Jenkins: **controller**, **jobs**, numbered **builds**, a **workspace** per job, **plugins** for nearly everything.
- Never expose Jenkins to the internet. Here: no port in the security group, Jenkins on `127.0.0.1`, and an **SSH tunnel**.
- Scripts use **API tokens** (revocable), kept in a `chmod 600` file outside Git.
- A build is green when every step exits with **0**. Read the console from the first `ERROR`.
- Click-configured jobs are XML on the server with no review or history: next lab, the job moves into Git.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Build agents (SSH, cloud and Kubernetes agents)
- HTTPS, reverse proxies and single sign-on in front of Jenkins
- Configuration as Code (JCasC) and plugin version pinning
- Folders, views and role-based permissions for big teams

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Installing Jenkins on Linux](https://www.jenkins.io/doc/book/installing/linux/) · [Java support policy](https://www.jenkins.io/doc/book/platform-information/support-policy-java/)
- [Managing Jenkins with systemd](https://www.jenkins.io/doc/book/system-administration/systemd-services/) · [Securing Jenkins](https://www.jenkins.io/doc/book/security/)
- [Remote access API](https://www.jenkins.io/doc/book/using/remote-access-api/) · [Managing plugins](https://www.jenkins.io/doc/book/managing/plugins/)
- [Freestyle projects](https://www.jenkins.io/doc/book/using/working-with-projects/) · [ssh `-L` local forwarding (man page)](https://man.openbsd.org/ssh#L)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0502 — Pipelines as Code: the Jenkinsfile](0502-jenkinsfile-pipeline.md)
