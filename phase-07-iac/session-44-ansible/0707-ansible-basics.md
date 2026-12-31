# 0707 — Ansible Basics: Inventory, Ad-Hoc Commands, Playbooks

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 7 · Infrastructure as Code | 44 · Ansible | ⭐ Core 50 min · 🚀 Stretch 10 min | 🟢 About ₹2: two t3.micro servers for both Ansible labs (keep them for 0708) | Ansible 14.7.0 (ansible-core 2.21), `amazon.aws` 12.1, boto3, Terraform |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Terraform **creates** servers; something must **configure** them: packages, files, services, users. A boot script (the cloud-init
in lab 0703) runs **once**; when you change the page or a setting next month, it doesn't run again. **Ansible** connects over SSH,
compares each server with what you describe, and changes only what differs, as often as you like.

| Word | What it is | Here |
|---|---|---|
| **Control node** | Where Ansible runs: your laptop (nothing to install on the servers but Python and SSH) | WSL |
| **Inventory** | Which servers exist, in which groups | A static `.ini` file, then the **`aws_ec2` plugin** that asks AWS |
| **Module** | One unit of work with a desired state: `apt`, `template`, `service`, `copy`, `uri`… | `ansible.builtin.apt: name=nginx state=present` |
| **Ad-hoc command** | One module on many servers from the command line | `ansible lab_0707 -m ping` |
| **Playbook** | YAML: which hosts, which tasks, in order | `site.yml` |
| **Idempotence** | Running again changes nothing when nothing needs to change (`changed=0`) | The second run |
| **Handler** | A task that runs only when notified by a change, once, at the end | Test the nginx config, then reload |
| **Facts** | What Ansible discovers about each server (OS, IPs, hostname) | `ansible_facts['hostname']` in the page |
| **Template** | A Jinja2 file with variables, rendered per server | `index.html.j2` |

```text
 Terraform (0703 modules) ──► 2 × EC2, tags Project=orbit-bazaar Role=web Lab=0707
                                         ▲
 Ansible ── inventory/aws_ec2.yml ───────┘ asks EC2: groups role_web, lab_0707
    └─ ssh ubuntu@IP (key ~/.ssh/ob-iac, host keys pinned) ──► apt nginx · template the page · handler: nginx -t → reload
```

> 💡 **Analogy:** Terraform **builds the shop**; Ansible is the **store manager's checklist**: "lights on, shelves stocked, prices
> correct". The manager walks the checklist every morning and only fixes what's wrong.

![Ansible: on your laptop, the aws_ec2 inventory plugin asks AWS which servers carry the tags, groups them as role_web and lab_0707, and the playbook connects to each over SSH with host keys pinned from the EC2 console; tasks install nginx, render the page from a template and notify handlers that test the configuration and reload nginx; a second run reports changed=0](images/0707-ansible.svg)

### Your scenario

> 🎫 **Ticket OB-7071 · from Meera:** "Our servers are configured by a boot script nobody can re-run. Configure the web servers with
> Ansible instead: repeatable, reviewable, and safe to run every day. And never turn off SSH host key checking to make it 'work'."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Install Ansible with pinned versions, and pin the servers' SSH host keys from a trusted source
- Write a static inventory, then a dynamic `aws_ec2` inventory with groups from tags
- Run ad-hoc commands and read `changed`/`ok`/`failed`
- Write a playbook with modules, a template, facts and handlers, and prove it's idempotent
- Use `--check --diff` to preview a change, and fix a non-idempotent task

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0703](../session-42-terraform-modules/0703-modules-vpc-ec2.md) | `modules/network` and `modules/web-server` in `ob-infra` |
| `pipx` | `pipx --version` (else `sudo apt install -y pipx && pipx ensurepath`, then open a new terminal; 🍎 `brew install pipx`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

The block installs Ansible and ansible-lint with **pinned** versions, writes `pin-hostkeys.sh`, creates two plain Ubuntu servers
with **your modules** (no boot script: Ansible will configure them) and pins their host keys. It takes about 4 minutes.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0707
cat > ~/codekerdos/labs/0707/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0707 — Start here. Installs Ansible 14.7.0 + boto3 and ansible-lint (pinned), creates two servers with your modules,
# pins their SSH host keys. Safe to run again.
set -euo pipefail
LABS="$HOME/codekerdos/labs"; W="$LABS/0707"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
LABS="$HOME/codekerdos/labs"
command -v terraform >/dev/null 2>&1 || { echo "  ✖ terraform not found → lab 0701, Step 0 (then open a new terminal)"; exit 1; }
[ "$(terraform version 2>/dev/null | head -1)" = "Terraform v1.17.3" ] || { echo "  ✖ expected Terraform v1.17.3 → lab 0701, Step 0"; exit 1; }
[ -f "$LABS/tf-env.sh" ] || { echo "  ✖ $LABS/tf-env.sh not found → lab 0701, Step 0"; exit 1; }
. "$LABS/tf-env.sh" >/dev/null || { echo "  ✖ tf-env.sh failed → run:  aws login --remote   then paste this block again"; exit 1; }
ok "Terraform v1.17.3 · AWS …${ACCOUNT: -4} · admin IP $TF_VAR_admin_cidr"
INFRA="$LABS/ob-infra"
if [ -d "$INFRA/.git" ]; then git -C "$INFRA" switch -q main && git -C "$INFRA" pull -q --ff-only && ok "ob-infra updated"
else gh repo clone "$GHUSER/ob-infra" "$INFRA" -- -q && ok "cloned $GHUSER/ob-infra"; fi
command -v pipx >/dev/null || { echo "  ✖ pipx not found → sudo apt install -y pipx && pipx ensurepath   (then open a new terminal)"; exit 1; }
if ! "$HOME/.local/bin/ansible" --version 2>/dev/null | head -1 | grep -q 'core 2.21'; then
  pipx install --force --include-deps ansible==14.7.0 >/dev/null && pipx inject ansible boto3==1.45.9 >/dev/null
fi
ok "$("$HOME/.local/bin/ansible" --version | head -1) · amazon.aws $("$HOME/.local/bin/ansible-galaxy" collection list amazon.aws 2>/dev/null | awk '/amazon.aws/ {print $2}')"
if ! "$HOME/.local/bin/ansible-lint" --version 2>/dev/null | grep -q 'ansible-lint 26.11.1'; then pipx install --force ansible-lint==26.11.1 >/dev/null; fi
ok "ansible-lint 26.11.1"

cat > "$LABS/pin-hostkeys.sh.tmp" <<'PIN'
#!/usr/bin/env bash
# pin-hostkeys.sh <terraform dir> — reads each server's SSH host keys from its EC2 console output (cloud-init prints them at
# first boot; AWS delivers the console through its API, not over the network you're about to trust) and writes them to
# ~/codekerdos/labs/ob-iac_known_hosts. Ansible then connects with host key checking ON. Needs AWS credentials (tf-env.sh).
set -euo pipefail
D="${1:?usage: pin-hostkeys.sh <terraform dir>}"
KH="$HOME/codekerdos/labs/ob-iac_known_hosts"; touch "$KH"; chmod 600 "$KH"
IDS=$(terraform -chdir="$D" output -json instance_ids)
IPS=$(terraform -chdir="$D" output -json public_ips)
for NAME in $(printf '%s' "$IDS" | python3 -c 'import json,sys; print(" ".join(sorted(json.load(sys.stdin))))'); do
  ID=$(printf '%s' "$IDS" | python3 -c "import json,sys; print(json.load(sys.stdin)['$NAME'])")
  IP=$(printf '%s' "$IPS" | python3 -c "import json,sys; print(json.load(sys.stdin)['$NAME'])")
  KEYS=""
  for _ in $(seq 1 36); do
    KEYS=$(aws ec2 get-console-output --instance-id "$ID" --latest --query Output --output text 2>/dev/null | tr -d '\r' \
      | sed -n '/-----BEGIN SSH HOST KEY KEYS-----/,/-----END SSH HOST KEY KEYS-----/p' | grep -E '^(ssh-ed25519|ecdsa-sha2-nistp256) ' || true)
    [ -n "$KEYS" ] && break
    printf '  … waiting for %s to print its host keys\r' "$NAME"; sleep 10
  done
  [ -n "$KEYS" ] || { echo "✖ $NAME ($ID): no host keys in the console output after 6 minutes; run this again in a minute"; exit 1; }
  ssh-keygen -R "$IP" -f "$KH" >/dev/null 2>&1 || true
  printf '%s\n' "$KEYS" | awk -v ip="$IP" '{print ip, $1, $2}' >> "$KH"
  rm -f "$KH.old"
  echo "✔ $NAME ($IP): pinned $(printf '%s\n' "$KEYS" | awk '{print $1}' | paste -sd' ' -)"
done
PIN
mv "$LABS/pin-hostkeys.sh.tmp" "$LABS/pin-hostkeys.sh" && chmod +x "$LABS/pin-hostkeys.sh"
ok "pin-hostkeys.sh"

S="$INFRA/stacks/ansible-0707"; mkdir -p "$S"
[ -f "$S/main.tf" ] || {
cat > "$S/versions.tf" <<'EOF'
terraform {
  required_version = "~> 1.17.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.75.0"
    }
  }

  backend "s3" {
    key          = "stacks/ansible-0707/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}

provider "aws" {
  region = "ap-south-1"

  default_tags {
    tags = {
      Project   = "orbit-bazaar"
      Owner     = var.owner
      ManagedBy = "terraform"
      Lab       = "0707"
    }
  }
}
EOF
cat > "$S/variables.tf" <<'EOF'
variable "owner" {
  description = "Your GitHub username (tf-env.sh sets TF_VAR_owner)."
  type        = string
}

variable "admin_cidr" {
  description = "Your public IP as a /32 (tf-env.sh sets TF_VAR_admin_cidr)."
  type        = string
}

variable "ssh_public_key" {
  description = "Contents of ~/.ssh/ob-iac.pub (tf-env.sh sets TF_VAR_ssh_public_key)."
  type        = string
}
EOF
cat > "$S/main.tf" <<'EOF'
resource "aws_key_pair" "admin" {
  key_name_prefix = "ob-0707-"
  public_key      = var.ssh_public_key
}

module "network" {
  source = "../../modules/network"

  name           = "ob-0707"
  cidr           = "10.77.0.0/16"
  az_count       = 2
  enable_private = false
}

# No user_data: the servers boot as plain Ubuntu, and Ansible configures them.
module "web" {
  source = "../../modules/web-server"

  name       = "ob-0707"
  vpc_id     = module.network.vpc_id
  subnet_ids = module.network.public_subnet_ids
  servers = {
    web-a = 0
    web-b = 1
  }
  key_name   = aws_key_pair.admin.key_name
  admin_cidr = var.admin_cidr
}
EOF
cat > "$S/outputs.tf" <<'EOF'
output "public_ips" {
  value = module.web.public_ips
}

output "instance_ids" {
  value = module.web.instance_ids
}
EOF
}
echo "  … terraform apply stacks/ansible-0707 (about 2 minutes)"
terraform -chdir="$S" init -backend-config="bucket=$STATE_BUCKET" >/dev/null
terraform -chdir="$S" apply -auto-approve >/dev/null
ok "servers: $(terraform -chdir="$S" output -json public_ips | python3 -c 'import json,sys; print(", ".join(f"{k}={v}" for k, v in json.load(sys.stdin).items()))')"
"$LABS/pin-hostkeys.sh" "$S"
mkdir -p "$INFRA/ansible/inventory" "$INFRA/ansible/templates"
echo "READY — run: source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible"
START_SH
mv ~/codekerdos/labs/0707/start-lab.sh.tmp ~/codekerdos/labs/0707/start-lab.sh && chmod +x ~/codekerdos/labs/0707/start-lab.sh && ~/codekerdos/labs/0707/start-lab.sh
```

</details>

✅ **Checkpoint:** `ansible [core 2.21.7] · amazon.aws 11.5.1`, `ansible-lint 26.11.1`, `servers: web-a=…, web-b=…`, two
`✔ web-… pinned ecdsa-sha2-nistp256 ssh-ed25519` lines, `READY`.

**🔍 Why pin host keys this way?** The first SSH connection to a new server asks "are you sure?" because anyone between you and the
server could answer instead. Saying `yes` blindly (or setting `StrictHostKeyChecking=no`, or `host_key_checking = False`) trusts
whoever answers. Each server **prints its own host keys to the EC2 console at first boot**; you read the console through the **AWS
API** with your credentials, so the keys come from a channel you already trust. `pin-hostkeys.sh` writes them to
`~/codekerdos/labs/ob-iac_known_hosts`, and Ansible checks every connection against that file.

---

### ⭐ Step 1 — A Static Inventory and the First Ad-Hoc Commands

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
cat > ansible.cfg <<'EOF'
[defaults]
inventory = inventory/aws_ec2.yml
remote_user = ubuntu
private_key_file = ~/.ssh/ob-iac
host_key_checking = True
interpreter_python = auto_silent
forks = 10

[ssh_connection]
# Host keys come from the servers' console output (pin-hostkeys.sh), never from trusting the first connection.
ssh_args = -o UserKnownHostsFile=~/codekerdos/labs/ob-iac_known_hosts -o ControlMaster=auto -o ControlPersist=60s
pipelining = True
EOF
terraform -chdir=../stacks/ansible-0707 output -json public_ips \
  | python3 -c 'import json,sys; ips=json.load(sys.stdin); print("[role_web]"); [print(f"ob-0707-{k} ansible_host={v}") for k, v in sorted(ips.items())]' > inventory/static.ini
cat inventory/static.ini
ansible -i inventory/static.ini role_web -m ping
ansible -i inventory/static.ini role_web -m command -a 'uptime'
ansible -i inventory/static.ini role_web -m setup -a 'filter=ansible_distribution*'
```

| Part | Meaning |
|---|---|
| `[role_web]` + `name ansible_host=IP` | A group and its hosts; `ansible_host` is the address SSH uses |
| `ansible.cfg` | Defaults for every command run **in this folder**: user `ubuntu`, key `~/.ssh/ob-iac`, host key checking **on**, the pinned `known_hosts` file, SSH multiplexing and pipelining for speed |
| `-m ping` | Not ICMP: logs in over SSH and runs a tiny Python module; `pong` = SSH, key, host key and Python all work |
| `-m command -a 'uptime'` | Runs a command (no shell features such as pipes or redirection; that's `-m shell`) |
| `-m setup -a filter=…` | Shows facts: `Ubuntu`, `24.04`, `noble` |

✅ **Checkpoint:** two `SUCCESS => … "ping": "pong"`, two `uptime` lines, and `"ansible_distribution": "Ubuntu"` with
`"ansible_distribution_version": "24.04"`. No `Are you sure you want to continue connecting` question: the keys were already pinned.

---

### ⭐ Step 2 — A Dynamic Inventory from AWS Tags

A static file goes stale the moment Terraform replaces a server. The `aws_ec2` plugin asks EC2 every time:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
cat > inventory/aws_ec2.yml <<'EOF'
# Dynamic inventory: asks EC2 which servers exist right now (needs boto3 and AWS credentials from tf-env.sh).
plugin: amazon.aws.aws_ec2
regions:
  - ap-south-1
filters:
  instance-state-name: running
  tag:Project: orbit-bazaar
  tag:ManagedBy: terraform
hostnames:
  - tag:Name
keyed_groups:
  - key: tags.Role
    prefix: role
  - key: tags.Lab
    prefix: lab
compose:
  ansible_host: public_ip_address
EOF
ansible-inventory --graph
ansible lab_0707 -m ping -o
ansible lab_0707 -b -m apt -a 'name=tree state=present update_cache=true cache_valid_time=3600' -o | cut -c1-90
ansible lab_0707 -b -m apt -a 'name=tree state=present' -o | cut -c1-90
```

| Part | Meaning |
|---|---|
| `filters:` | Only running instances tagged `Project=orbit-bazaar`, `ManagedBy=terraform` (the tags your modules set) |
| `keyed_groups: tags.Role` / `tags.Lab` | Groups `role_web` and `lab_0707` built from tags: Terraform's tags drive Ansible's groups |
| `hostnames: tag:Name`, `compose: ansible_host: public_ip_address` | Friendly names (`ob-0707-web-a`); connect to the public IP |
| `ansible.cfg` → `inventory = inventory/aws_ec2.yml` | The default inventory, so you no longer type `-i` |
| `-b` (become) | Run as root through `sudo` (the `ubuntu` user may sudo without a password on EC2) |

✅ **Checkpoint:** the graph shows `@role_web` and `@lab_0707` each with `ob-0707-web-a` and `ob-0707-web-b`; the first `apt` run
prints `CHANGED`, the second `SUCCESS` (already installed: idempotent). If other labs' servers are running, they appear in other
groups: that's why every command here **limits** to `lab_0707`.

---

### ⭐ Step 3 — A Playbook: nginx, a Template, Handlers

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
cat > templates/index.html.j2 <<'EOF'
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>{{ shop_name }}</title>
</head>
<body>
  <h1>{{ shop_name }}</h1>
  <p>{{ banner }}</p>
  <p>Served by <b>{{ inventory_hostname }}</b> ({{ ansible_facts['hostname'] }}, {{ ansible_facts['default_ipv4']['address'] | default('no IPv4') }})</p>
</body>
</html>
EOF
cat > templates/ob-shop.conf.j2 <<'EOF'
# {{ ansible_managed }}
server {
    listen 80 default_server;
    server_name _;

    root /var/www/html;
    index index.html;

    location = /healthz {
        access_log off;
        default_type text/plain;
        return 200 "ok\n";
    }

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF
cat > site.yml <<'EOF'
---
- name: Configure the Orbit Bazaar web servers
  hosts: role_web
  become: true
  vars:
    shop_name: Orbit Bazaar
    banner: "Monsoon Sale: 20% off everything"
  tasks:
    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Remove the distribution's default site
      ansible.builtin.file:
        path: /etc/nginx/sites-enabled/default
        state: absent
      notify: Reload nginx

    - name: Site configuration
      ansible.builtin.template:
        src: ob-shop.conf.j2
        dest: /etc/nginx/conf.d/ob-shop.conf
        owner: root
        group: root
        mode: "0644"
      notify: Reload nginx

    - name: Home page
      ansible.builtin.template:
        src: index.html.j2
        dest: /var/www/html/index.html
        owner: root
        group: root
        mode: "0644"

    - name: Ensure nginx runs now and after a reboot
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: Check the nginx configuration
      ansible.builtin.command: nginx -t
      changed_when: false
      listen: Reload nginx

    - name: Reload the nginx service
      ansible.builtin.service:
        name: nginx
        state: reloaded
      listen: Reload nginx
EOF
ansible-playbook site.yml --limit lab_0707 --syntax-check
ansible-playbook site.yml --limit lab_0707
ansible-playbook site.yml --limit lab_0707 | tail -4
ansible-inventory --list | python3 -c 'import json,sys; h=json.load(sys.stdin)["_meta"]["hostvars"]; [print(v["ansible_host"]) for k, v in h.items() if k.startswith("ob-0707")]' \
  | xargs -I{} curl -s --max-time 5 http://{}/ | grep 'Served by'
```

| Piece | Why |
|---|---|
| `hosts: role_web` + `--limit lab_0707` | The play is for all web servers; the run is limited to this lab's two |
| `apt: … cache_valid_time: 3600` | Refresh the package list only if it's older than an hour (fast reruns) |
| `template:` | Renders `index.html.j2` with variables and **facts** for each server, uploads it only if the result differs |
| `notify: Reload nginx` | When the config changes, both handlers listening to `Reload nginx` run once at the end: `nginx -t` first, then reload |
| `changed_when: false` on `nginx -t` | A check never "changes" anything; without it every run would report a change |
| Removing `sites-enabled/default` | Ubuntu's default site also claims `default_server` on port 80 |

✅ **Checkpoint:** the first run ends with `changed=` 3 or more per host; the second with **`changed=0`** for both (idempotent);
curl prints `Served by ob-0707-web-a (ip-10-77-…)` and `Served by ob-0707-web-b (…)`.

---

### ⭐ Step 4 — Preview a Change with `--check --diff`, Then Commit

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
ansible-playbook site.yml --limit lab_0707 --check --diff -e 'banner="Weekend Sale: free delivery"' | grep -E '^[-+] |changed='
ansible-playbook site.yml --limit lab_0707 | tail -3
cd ~/codekerdos/labs/ob-infra && git status --short ansible
git add ansible && git commit -m "OB-7071: configure the web servers with Ansible (dynamic inventory, nginx, template)" && git push
```

✅ **Checkpoint:** `--check --diff` shows `-  <p>Monsoon Sale: 20% off everything</p>` / `+  <p>Weekend Sale: free delivery</p>` and
`changed=1` but changes **nothing** (the real run after it reports `changed=0`). `git status` doesn't list `inventory/static.ini`:
it's in `.gitignore` (IPs change; the dynamic inventory is the source of truth).

---

### 🚀 Step 5 — Variables Outside the Play: `group_vars` and `host_vars`  ·  *stretch*

Variables written in the play apply to every host and beat most other places. Move them to **`group_vars`** (per group), then
give one server its own value with **`host_vars`** (more specific, so it wins over the group):

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
python3 - <<'PY'
import pathlib
p = pathlib.Path("site.yml"); t = p.read_text()
t = t.replace('  vars:\n    shop_name: Orbit Bazaar\n    banner: "Monsoon Sale: 20% off everything"\n', "")
p.write_text(t)
PY
mkdir -p group_vars/role_web host_vars
printf -- '---\nshop_name: Orbit Bazaar\nbanner: "Monsoon Sale: 20%% off everything"\n' > group_vars/role_web/main.yml
printf -- '---\nbanner: "Canary: you are on web-a"\n' > host_vars/ob-0707-web-a.yml
ansible-playbook site.yml --limit lab_0707 --diff | grep -E '^[-+]  <p>|changed='
```

✅ **Checkpoint:** only `ob-0707-web-a` reports `changed=1`, with `+  <p>Canary: you are on web-a</p>`; web-b stays `changed=0`
(its value now comes from `group_vars`, and it's the same). Lab 0708 continues from `group_vars/role_web/`; remove `host_vars/`
before you commit (`rm -r host_vars`).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "nginx Broke on the Second Run"  ·  ~12 min

> 🎫 **Incident OB-7072 · from Ravi:** "Security asked us to hide the nginx version. I added one task and it worked. Today's routine
> run failed at the handler and nginx didn't reload. Nothing else changed."

Create the problem (Ravi's task), then run the playbook twice, as two days of routine runs:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
python3 - <<'PY'
import pathlib
p = pathlib.Path("site.yml"); t = p.read_text()
t = t.replace("    - name: Home page", """    - name: Hide the nginx version number
      ansible.builtin.shell: echo "server_tokens off;" >> /etc/nginx/conf.d/hardening.conf
      notify: Reload nginx

    - name: Home page""", 1)
p.write_text(t)
PY
ansible-playbook site.yml --limit lab_0707 | tail -3
ansible-playbook site.yml --limit lab_0707 2>&1 | grep -E 'FAILED|emerg|changed=' | head -6
```

Investigate, then answer:

1. What does the second run report, and what does `nginx -t` say exactly?
2. Why does this task break on the **second** run and not the first?
3. Fix it the idempotent way, prove two runs in a row give `changed=0` on the second, and commit.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. The handler `Check the nginx configuration` fails on both hosts: `nginx: [emerg] "server_tokens" directive is duplicate in
   /etc/nginx/conf.d/hardening.conf:2`, so `Reload the nginx service` never runs. nginx keeps serving the **old** configuration (a
   reload never happened), which is exactly why the handler tests first.
2. `shell: echo … >>` **appends every time**. Run 1 creates the file with one line (valid); run 2 adds a second identical line
   (invalid). The task also reports `changed` on every run, so it always notifies the handler. A shell command has no idea of
   "desired state"; Ansible modules do.
3. Describe the **file's content**, not an action: `copy` with `content:` writes the file only if it differs (and repairs the
   duplicated file on the next run):

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
python3 - <<'PY'
import pathlib
p = pathlib.Path("site.yml"); t = p.read_text()
t = t.replace("""      ansible.builtin.shell: echo "server_tokens off;" >> /etc/nginx/conf.d/hardening.conf""", """      ansible.builtin.copy:
        dest: /etc/nginx/conf.d/hardening.conf
        content: "server_tokens off;\\n"
        owner: root
        group: root
        mode: "0644\"""")
p.write_text(t)
PY
grep -n -A6 'Hide the nginx' site.yml
ansible-playbook site.yml --limit lab_0707 | tail -3
ansible-playbook site.yml --limit lab_0707 | tail -3
ansible lab_0707 -m command -a 'grep -c server_tokens /etc/nginx/conf.d/hardening.conf' -o
curl -sI "http://$(terraform -chdir=../stacks/ansible-0707 output -json public_ips | python3 -c 'import json,sys; print(json.load(sys.stdin)["web-a"])')/" | grep -i '^server'
cd ~/codekerdos/labs/ob-infra && git add ansible/site.yml && git commit -m "OB-7072: hide the nginx version idempotently (copy, not shell >>)" && git push
```

   First run: `changed=2` per host (the file rewritten, the reload); second run: **`changed=0`**. Each server's file has `1` line,
   and the `Server:` header is just `nginx` (no version).

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0707/incident.md <<'EOF'
Symptom: <what the second run reported>
Cause:   <why the task wasn't idempotent>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0707/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0707/incident.md <<'EOF'
Symptom: the second run failed at the handler "Check the nginx configuration": nginx [emerg] "server_tokens" directive is duplicate in /etc/nginx/conf.d/hardening.conf:2; no reload
Cause:   the task used shell: echo ... >> which appends a line on every run (always "changed"), so the second run created a duplicate directive
Fix:     replaced it with ansible.builtin.copy content "server_tokens off;"; two runs: changed=2 then changed=0; grep -c shows 1 line; Server header has no version
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0707/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Ansible runs from a pipeline or a controller (AWX / Red Hat Ansible Automation Platform) with credentials it fetches at run time,
  on a schedule as well as on change, so drift on servers is corrected like drift in Terraform.
- Inventories are dynamic (cloud plugins); groups come from tags that Terraform sets, so the two tools share one source of truth.
- Host keys are known in advance (console output, signed host certificates, or an SSH CA); `host_key_checking = False` fails review.
- Modules over `shell`/`command`; when a command is unavoidable, `creates:`, `changed_when:` and `failed_when:` make it honest.
- Immutable alternative: bake the configuration into an image (Packer + Ansible) and replace servers instead of changing them.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0707
cat > ~/codekerdos/labs/0707/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0707 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0707/verify-result.txt for submission.
# Read-only: it reads your Terraform state, your AWS account, your servers' web pages and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0707; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
command -v terraform >/dev/null 2>&1 || { echo "❌ terraform not found: lab 0701, Step 0 installs it (then open a new terminal)"; exit 1; }
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null)
STATE_BUCKET="ob-tfstate-$ACCOUNT-ap-south-1"; INFRA="$HOME/codekerdos/labs/ob-infra"
st()   { aws s3 cp "s3://$STATE_BUCKET/$1" - 2>/dev/null; }                 # st <key> → remote state JSON
res()  { python3 -c 'import json,sys; d=json.load(sys.stdin); [print((r["module"]+"." if r.get("module") else "")+r["type"]+"."+r["name"]+("" if "index_key" not in i else "[%s]" % json.dumps(i["index_key"]))) for r in d.get("resources",[]) if r["mode"]=="managed" for i in r["instances"]]' 2>/dev/null; }   # res < state → instance addresses
web()  { curl -fsS --max-time 8 "$@" 2>/dev/null; }
RP="$GHUSER/ob-infra"; AN="$INFRA/ansible"; S="$INFRA/stacks/ansible-0707"; export PATH="$HOME/.local/bin:$PATH"
eval "$(aws configure export-credentials --format env 2>/dev/null)" 2>/dev/null || true
IPS() { terraform -chdir="$S" output -json public_ips 2>/dev/null | python3 -c 'import json,sys; print(" ".join(json.load(sys.stdin).values()))'; }
A()   { (cd "$AN" && ansible "$@" 2>/dev/null); }
c_tools()   { ansible --version | head -1 | grep -q 'core 2.21' && ansible-galaxy collection list amazon.aws 2>/dev/null | grep -q 'amazon.aws' \
              && "$HOME/.local/share/pipx/venvs/ansible/bin/python" -c 'import boto3' 2>/dev/null; }
c_keys()    { for ip in $(IPS); do grep -q "^$ip ssh-ed25519 " "$HOME/codekerdos/labs/ob-iac_known_hosts" || return 1; done; grep -q '^host_key_checking = True' "$AN/ansible.cfg" \
              && ! grep -rqiE 'StrictHostKeyChecking=no|host_key_checking *= *False' "$AN"; }
c_inv()     { G=$(cd "$AN" && ansible-inventory --graph 2>/dev/null); printf '%s' "$G" | grep -q '@lab_0707' && [ "$(printf '%s\n' "$G" | grep -c 'ob-0707-web-')" -ge 4 ]; }
c_ping()    { [ "$(A lab_0707 -m ping -o | grep -c 'SUCCESS')" -eq 2 ]; }
c_nginx()   { n=0; for ip in $(IPS); do web "http://$ip/" | grep -q 'Served by' && [ "$(web "http://$ip/healthz")" = ok ] && n=$((n+1)); done; [ "$n" -eq 2 ]; }
c_idem()    { O=$(cd "$AN" && ansible-playbook site.yml --limit lab_0707 --check 2>/dev/null); [ "$(printf '%s\n' "$O" | grep -cE 'ob-0707-web-. +: ok=[0-9]+ +changed=0 +unreachable=0 +failed=0')" -eq 2 ]; }
c_git()     { raw "$RP" ansible/inventory/aws_ec2.yml | grep -q 'amazon.aws.aws_ec2' && raw "$RP" ansible/site.yml | grep -q 'notify: Reload nginx' \
              && raw "$RP" ansible/ansible.cfg | grep -q 'UserKnownHostsFile' && ! g "repos/$RP/git/trees/HEAD?recursive=1" --jq '.tree[].path' | grep -q 'static.ini'; }
c_fix()     { raw "$RP" ansible/site.yml | grep -q 'dest: /etc/nginx/conf.d/hardening.conf' && ! raw "$RP" ansible/site.yml | grep -q '>> /etc/nginx' \
              && [ "$(A lab_0707 -m command -a 'grep -c server_tokens /etc/nginx/conf.d/hardening.conf' -o | grep -c '(stdout) 1$')" -eq 2 ]; }
c_incident(){ incident "$DIR/incident.md"; }
c_hostvars(){ for ip in $(IPS); do web "http://$ip/"; done | grep -q 'Canary: you are on web-a' && [ -f "$AN/group_vars/role_web/main.yml" ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · AWS …${ACCOUNT: -4} · Terraform $(terraform version 2>/dev/null | head -1 | cut -d' ' -f2)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Ansible 2.21 + amazon.aws + boto3"                   "Step 0" c_tools
check 10 core    "Host keys pinned; checking stays on"                 "Step 0 (pin-hostkeys.sh); never disable checking" c_keys
check 10 core    "Dynamic inventory: lab_0707 and role_web"            "Step 2" c_inv
check 10 core    "Ansible reaches both servers"                        "Steps 1–2" c_ping
check 15 core    "Both servers serve the page and /healthz"            "Step 3" c_nginx
check 15 core    "Idempotent: --check reports changed=0"               "Steps 3–4 and the Fix-it" c_idem
check 10 core    "ansible/ in Git (no static.ini)"                     "Step 4: git add ansible && git push" c_git
check 5  core    "One server_tokens line, set with copy"               "Fix-it" c_fix
check 15 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 10 stretch "group_vars + host_vars: web-a shows the canary"      "Step 5" c_hostvars
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0707/verify.sh.tmp ~/codekerdos/labs/0707/verify.sh && chmod +x ~/codekerdos/labs/0707/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0707/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0707/verify.sh
```

| Check | Points |
|---|---|
| Tools, host keys, inventory, reachability | 40 |
| nginx and idempotence | 30 |
| In Git, the Fix-it and `incident.md` | 30 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0707/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0707`
3. The link to `ansible/` in your `ob-infra` repository

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Host key verification failed` | The server isn't in `ob-iac_known_hosts` (new server, new IP) | `~/codekerdos/labs/pin-hostkeys.sh ~/codekerdos/labs/ob-infra/stacks/ansible-0707`; **never** turn checking off |
| `UNREACHABLE … Connection timed out` | Your public IP changed: the security group allows SSH only from the old one | `source ~/codekerdos/labs/tf-env.sh`, then `terraform -chdir=../stacks/ansible-0707 apply` |
| `Permission denied (publickey)` | Wrong key or user | `ansible.cfg`: `remote_user = ubuntu`, `private_key_file = ~/.ssh/ob-iac` |
| `ansible-inventory` shows no hosts / `botocore … credentials` | `tf-env.sh` not sourced in this terminal (boto3 needs the credentials) | `source ~/codekerdos/labs/tf-env.sh` |
| `[WARNING]: Ansible is being run in a world writable directory … ignoring ansible.cfg` | The folder is under `/mnt/c` | Work under `~` (WSL home) |
| `Failed to import the required Python library (boto3)` | boto3 not injected into Ansible's venv | `pipx inject ansible boto3==1.45.9` |
| pin-hostkeys waits a long time | The console output appears 1–3 minutes after boot | Let it wait; it retries for 6 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. **Keep the two servers** if you continue with lab 0708 now (same session). Otherwise destroy them:

```bash
source ~/codekerdos/labs/tf-env.sh && terraform -chdir=~/codekerdos/labs/ob-infra/stacks/ansible-0707 destroy -auto-approve | tail -1
```

`Destroy complete! Resources: 15 destroyed.` Lab 0708's start block re-creates them (and pins the new keys) if they're gone.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Terraform creates servers; Ansible configures them over SSH, as often as needed, changing only what differs.
- The `aws_ec2` inventory builds groups from the tags Terraform sets; limit every run to the hosts you mean.
- Pin host keys from a trusted channel (the EC2 console via the AWS API); never disable host key checking.
- Modules describe a desired state and are idempotent; `shell` describes an action and usually isn't.
- Handlers run once, at the end, only after a change: test the configuration before you reload.
- `--check --diff` previews a run; a second run with `changed=0` is the proof of idempotence.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Roles, `group_vars`, Vault and linting (lab 0708)
- Ansible over AWS Systems Manager (no SSH port at all): the `aws_ssm` connection plugin
- AWX / Ansible Automation Platform; Packer images

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Getting started with Ansible](https://docs.ansible.com/ansible/latest/getting_started/index.html) · [Installing with pipx](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#installing-and-upgrading-ansible-with-pipx)
- [Inventory](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html) · [`amazon.aws.aws_ec2` inventory](https://docs.ansible.com/ansible/latest/collections/amazon/aws/aws_ec2_inventory.html) · [Ad-hoc commands](https://docs.ansible.com/ansible/latest/command_guide/intro_adhoc.html)
- [Playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html) · [Handlers](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_handlers.html) · [Check mode and diff](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0708 — Roles and Configuration Management](0708-ansible-roles.md)
