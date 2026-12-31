# 0714 — Mini Project 6: Terraform Builds It, Ansible Configures It

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 7 · Infrastructure as Code | 47 · AI Insight + Mini Project 6 | 🏗️ 75 min, built live with the trainer · 🚀 Stretch 10 min | 🟢 About ₹4: two t3.micro servers, two public IPs and a small bucket for about 90 minutes, then destroyed | Terraform 1.17.3, Ansible 14.7.0, your modules and roles, AWS CLI |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Everything from Phase 7 in one delivery. **Terraform** builds the infrastructure from your modules: a VPC, two hardened web servers
in two AZs, a **private** S3 bucket with the shop's files, and an IAM role that lets the servers read that bucket (and nothing
else). **Ansible** configures the servers with your roles: baseline hardening, nginx, and a new `shop_content` role that downloads
the site from S3 **using the server's own role**: no keys on any server, anywhere.

```text
 envs/mp6 (Terraform)                                          ansible/mp6.yml (Ansible)
 ├─ module network      VPC 10.76.0.0/16, 2 public subnets      ├─ role hardening    SSH keys only, security updates
 ├─ module web-server   2 × t3.micro, IMDSv2, encrypted,        ├─ role nginx        config, health check, status page (Vault token)
 │                      SSH from your /32, instance profile ──┐ └─ role shop_content s3_object_info + s3_object get, with the
 ├─ S3 bucket (private, versioned, encrypted) ◄── read-only ───┘                     instance role's temporary credentials
 └─ aws_s3_object × site/*  (index.html, products.json)
```

| Requirement | How you prove it |
|---|---|
| **R1** Everything from code in Git, state in the S3 backend | `envs/mp6`, `ansible/` in `ob-infra`; `terraform state list` |
| **R2** Reuse: the network and web-server **modules**, the nginx and hardening **roles** | No copy-paste of their code |
| **R3** Secure by default: SSH from one IP, IMDSv2, encrypted disks, private bucket, least-privilege role | AWS CLI checks, an anonymous request that fails |
| **R4** No credentials on servers or in Git; host keys pinned; Vault for the one secret | `ls ~/.aws` on the servers; `ansible.cfg` |
| **R5** Idempotent: a second run changes nothing | `--check` → `changed=0` |
| **R6** A content change flows Git → Terraform → S3 → Ansible, one server at a time | A rolling run while the site keeps answering |
| **R7** Destroyed at the end | `terraform destroy`, nothing left tagged `Lab=mp6` |

> 🎫 **Ticket OB-7141 · from Meera:** "Launch the Diwali storefront on infrastructure we can rebuild from Git in ten minutes. Content
> must come from a private bucket, servers must never hold keys, and a banner change must roll out without anyone logging in."

![Mini Project 6: Terraform's envs/mp6 calls the network and web-server modules and creates a private, versioned bucket with the site files and a read-only IAM policy attached to the servers' role; Ansible's mp6.yml runs the hardening, nginx and shop_content roles over SSH with pinned host keys; shop_content downloads the site from S3 with the instance role's temporary credentials; a banner change goes Git → terraform apply (new S3 object) → ansible rolling run, one server at a time](images/0714-mini-project-6.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Compose a complete environment from your own modules, with a bucket, objects and a least-privilege IAM policy
- Configure the servers with your roles and a new role that uses the instance's IAM role
- Roll out a content change through Git, Terraform and Ansible without downtime
- Prove every requirement with evidence, and destroy everything

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Labs 0701–0713 | `ob-infra` has `modules/`, `ansible/roles/nginx` (and `hardening`, the 0708 stretch; if you skipped it, the block adds it) |
| The vault from lab 0708 | `ls ~/.ansible/ob-vault-pass ~/.ansible/ob-status-token` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗺️ The Session (75 minutes, built live)

| Time | Part |
|---|---|
| 0:00–0:05 | Part 0 — Start here |
| 0:05–0:20 | Part A — The infrastructure (Terraform) |
| 0:20–0:25 | Part B — Pin, inventory, ping |
| 0:25–0:40 | Part C — The `shop_content` role and the first run |
| 0:40–0:50 | Part D — A banner change, rolled out |
| 0:50–0:55 | Part E — Prove the security requirements |
| 0:55–1:05 | Part F — Fix-it |
| 1:05–1:15 | Part G — Report, verify; Part H — destroy |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Build It

### ⭐ Part 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0714
cat > ~/codekerdos/labs/0714/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0714 (Mini Project 6) — Start here. Checks tools, modules, roles and the vault; adds the hardening role if missing.
# Safe to run again.
set -euo pipefail
LABS="$HOME/codekerdos/labs"; W="$LABS/0714"; mkdir -p "$W" && cd "$W"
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
"$HOME/.local/bin/ansible" --version 2>/dev/null | head -1 | grep -q 'core 2.21' || { echo "  ✖ Ansible not found → lab 0707, Step 0"; exit 1; }
for f in modules/network/main.tf modules/web-server/main.tf ansible/roles/nginx/tasks/main.yml ansible/group_vars/role_web/vault.yml; do
  [ -f "$INFRA/$f" ] || { echo "  ✖ $f missing → labs 0703 and 0708"; exit 1; }
done
[ -f "$HOME/.ansible/ob-vault-pass" ] || { echo "  ✖ ~/.ansible/ob-vault-pass missing → lab 0708, Step 3"; exit 1; }
ok "modules, nginx role and vault found"
H="$INFRA/ansible/roles/hardening"
if [ ! -f "$H/tasks/main.yml" ]; then
  mkdir -p "$H/defaults" "$H/tasks" "$H/handlers" "$H/templates" "$H/meta"
cat > "$H/defaults/main.yml" <<'EOF'
---
hardening_ssh_password_auth: false
hardening_ssh_root_login: false
EOF
cat > "$H/tasks/main.yml" <<'EOF'
---
- name: SSH accepts keys only, and no root login
  ansible.builtin.template:
    src: 10-ob-hardening.conf.j2
    dest: /etc/ssh/sshd_config.d/10-ob-hardening.conf
    owner: root
    group: root
    mode: "0644"
    validate: /usr/sbin/sshd -t -f %s
  notify: Restart ssh

- name: Install unattended-upgrades for security patches
  ansible.builtin.apt:
    name: unattended-upgrades
    state: present
    update_cache: true
    cache_valid_time: 3600

- name: Turn on daily security upgrades
  ansible.builtin.copy:
    dest: /etc/apt/apt.conf.d/20auto-upgrades
    content: |
      APT::Periodic::Update-Package-Lists "1";
      APT::Periodic::Unattended-Upgrade "1";
    owner: root
    group: root
    mode: "0644"
EOF
cat > "$H/handlers/main.yml" <<'EOF'
---
- name: Restart ssh
  ansible.builtin.service:
    name: ssh
    state: restarted
EOF
cat > "$H/templates/10-ob-hardening.conf.j2" <<'EOF'
# {{ ansible_managed }}
PasswordAuthentication {{ 'yes' if hardening_ssh_password_auth else 'no' }}
KbdInteractiveAuthentication no
PermitRootLogin {{ 'yes' if hardening_ssh_root_login else 'no' }}
EOF
cat > "$H/meta/main.yml" <<'EOF'
---
galaxy_info:
  author: orbit-bazaar
  description: Baseline hardening for the Orbit Bazaar servers (SSH keys only, automatic security updates)
  license: MIT
  min_ansible_version: "2.21"
  platforms:
    - name: Ubuntu
      versions:
        - noble
dependencies: []
EOF
  ok "added the hardening role (lab 0708, Step 5)"
else ok "hardening role found"; fi
cat > "$W/watch-rollout.sh" <<'EOF'
#!/usr/bin/env bash
# Prints one line per second: the banner word each server returns (DOWN if it doesn't answer). Stop it with kill.
URLS=$(terraform -chdir="$HOME/codekerdos/labs/ob-infra/envs/mp6" output -json urls | python3 -c 'import json,sys; print(" ".join(json.load(sys.stdin)))')
while true; do
  LINE=""
  for u in $URLS; do
    WORD=$(curl -s --max-time 2 "${u}products.json" | grep -o 'Monsoon\|Diwali' | head -1)
    LINE="$LINE ${WORD:-DOWN}"
  done
  echo "$LINE"
  sleep 1
done
EOF
chmod +x "$W/watch-rollout.sh"; ok "watch-rollout.sh ready (Part D)"
mkdir -p "$INFRA/envs/mp6/site" "$INFRA/ansible/roles/shop_content/defaults" "$INFRA/ansible/roles/shop_content/tasks" "$INFRA/ansible/roles/shop_content/meta"
echo "READY — run: source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra"
START_SH
mv ~/codekerdos/labs/0714/start-lab.sh.tmp ~/codekerdos/labs/0714/start-lab.sh && chmod +x ~/codekerdos/labs/0714/start-lab.sh && ~/codekerdos/labs/0714/start-lab.sh
```

</details>

✅ **Checkpoint:** `modules, nginx role and vault found`, `hardening role found` (or `added`), `READY`.

---

### ⭐ Part A — The Infrastructure

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/envs/mp6
cat > versions.tf <<'EOF'
terraform {
  required_version = "~> 1.17.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.75.0"
    }
    http = {
      source  = "hashicorp/http"
      version = "~> 3.6.0"
    }
  }

  backend "s3" {
    key          = "envs/mp6/terraform.tfstate"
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
      Lab       = "mp6"
    }
  }
}
EOF
cat > variables.tf <<'EOF'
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
cat > main.tf <<'EOF'
data "aws_caller_identity" "current" {}

locals {
  name = "ob-mp6"
}

resource "aws_key_pair" "admin" {
  key_name_prefix = "${local.name}-"
  public_key      = var.ssh_public_key
}

module "network" {
  source = "../../modules/network"

  name           = local.name
  cidr           = "10.76.0.0/16"
  az_count       = 2
  enable_private = false
}

# ── The shop's static files live in a private bucket; the servers read it with their IAM role (no keys on servers).
resource "aws_s3_bucket" "site" {
  bucket        = "${local.name}-site-${data.aws_caller_identity.current.account_id}"
  force_destroy = true # lab only
}

resource "aws_s3_bucket_public_access_block" "site" {
  bucket = aws_s3_bucket.site.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_versioning" "site" {
  bucket = aws_s3_bucket.site.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "site" {
  bucket = aws_s3_bucket.site.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_s3_object" "site" {
  for_each = fileset("${path.module}/site", "**")

  bucket       = aws_s3_bucket.site.id
  key          = each.value
  source       = "${path.module}/site/${each.value}"
  source_hash  = filemd5("${path.module}/site/${each.value}")
  content_type = lookup({ html = "text/html", json = "application/json", css = "text/css", js = "text/javascript" }, reverse(split(".", each.value))[0], "application/octet-stream")
}

data "aws_iam_policy_document" "read_site" {
  statement {
    sid       = "ListSite"
    actions   = ["s3:ListBucket"]
    resources = [aws_s3_bucket.site.arn]
  }

  statement {
    sid       = "ReadSite"
    actions   = ["s3:GetObject"]
    resources = ["${aws_s3_bucket.site.arn}/*"]
  }
}

module "web" {
  source = "../../modules/web-server"

  name       = local.name
  vpc_id     = module.network.vpc_id
  subnet_ids = module.network.public_subnet_ids
  servers = {
    web-a = 0
    web-b = 1
  }
  key_name          = aws_key_pair.admin.key_name
  admin_cidr        = var.admin_cidr
  extra_policy_json = data.aws_iam_policy_document.read_site.json
}
EOF
cat > outputs.tf <<'EOF'
output "site_bucket" {
  description = "Ansible's shop_content role reads the site from here."
  value       = aws_s3_bucket.site.bucket
}

output "public_ips" {
  value = module.web.public_ips
}

output "instance_ids" {
  value = module.web.instance_ids
}

output "urls" {
  value = [for ip in values(module.web.public_ips) : "http://${ip}/"]
}
EOF
cat > site/index.html <<'EOF'
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Orbit Bazaar</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 46rem; margin: 2rem auto; padding: 0 1rem; color: #1f2937 }
    .banner { background: #fde68a; padding: .6rem 1rem; border-radius: .5rem }
    ul { list-style: none; padding: 0; display: grid; grid-template-columns: repeat(auto-fill, minmax(12rem, 1fr)); gap: .8rem }
    li { border: 1px solid #e5e7eb; border-radius: .6rem; padding: .8rem }
    .price { font-weight: 700 }
  </style>
</head>
<body>
  <h1>Orbit Bazaar</h1>
  <p class="banner" id="banner">Loading…</p>
  <ul id="products"></ul>
  <p><small>Infrastructure by Terraform · configured by Ansible · content from S3</small></p>
  <script>
    fetch("products.json").then(r => r.json()).then(d => {
      document.getElementById("banner").textContent = d.banner;
      document.getElementById("products").innerHTML = d.products
        .map(p => `<li>${p.name}<br><span class="price">₹${p.price}</span></li>`).join("");
    });
  </script>
</body>
</html>
EOF
cat > site/products.json <<'EOF'
{
  "banner": "Monsoon Sale: 20% off everything",
  "products": [
    { "name": "Masala chai, 250 g", "price": 180 },
    { "name": "Basmati rice, 5 kg", "price": 620 },
    { "name": "Cold-pressed groundnut oil, 1 L", "price": 290 },
    { "name": "Steel tiffin box", "price": 450 }
  ]
}
EOF
terraform fmt -check && terraform init -backend-config="bucket=$STATE_BUCKET" >/dev/null && terraform validate
terraform plan -out=tfplan | grep -E 'aws_s3_object|extra|^Plan:'
terraform apply tfplan | tail -3
terraform output
```

| Piece | Why |
|---|---|
| `for_each = fileset("${path.module}/site", "**")` | One S3 object per file in `site/`; adding a file adds an object |
| `source_hash = filemd5(…)` | A changed file means a changed hash, so Terraform uploads the new version |
| `content_type = lookup(…)` | Browsers need `text/html` and `application/json` (S3 stores what you send) |
| `data "aws_iam_policy_document" "read_site"` → `extra_policy_json` | The module's optional input attaches **only** `ListBucket` on the bucket and `GetObject` on its objects |
| No `user_data` | The servers boot plain; configuration is Ansible's job |

✅ **Checkpoint:** the plan lists `aws_s3_object.site["index.html"]`, `["products.json"]` and `aws_iam_role_policy.extra[0]` inside
`module.web`; `Plan: 22 to add`; `Apply complete! Resources: 22 added`; outputs show `site_bucket`, two `public_ips` and two `urls`.

---

### ⭐ Part B — Pin, Inventory, Ping

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
~/codekerdos/labs/pin-hostkeys.sh ../envs/mp6
ansible-inventory --graph lab_mp6
ansible lab_mp6 -m ping -o
```

✅ **Checkpoint:** two `✔ … pinned` lines; `@lab_mp6` with `ob-mp6-web-a` and `ob-mp6-web-b`; two `SUCCESS`.

---

### ⭐ Part C — The `shop_content` Role and the First Run

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
cat > roles/shop_content/defaults/main.yml <<'EOF'
---
shop_content_bucket: ""  # the site bucket: set from `terraform output -raw site_bucket`
shop_content_dest: /var/www/html
shop_content_region: ap-south-1
EOF
cat > roles/shop_content/tasks/main.yml <<'EOF'
---
- name: The S3 bucket is known
  ansible.builtin.assert:
    that: shop_content_bucket | length > 0
    fail_msg: "Set shop_content_bucket, for example -e shop_content_bucket=$(terraform -chdir=../envs/mp6 output -raw site_bucket)"
    quiet: true

- name: Install boto3 (the AWS SDK the S3 module uses on the server)
  ansible.builtin.apt:
    name: python3-boto3
    state: present
    update_cache: true
    cache_valid_time: 3600
  tags: [packages]

- name: List the site's files (credentials come from the server's IAM role)
  amazon.aws.s3_object_info:
    bucket_name: "{{ shop_content_bucket }}"
    region: "{{ shop_content_region }}"
  register: shop_content_list
  tags: [content]

- name: Download each file only when it changed
  amazon.aws.s3_object:
    bucket: "{{ shop_content_bucket }}"
    object: "{{ item }}"
    dest: "{{ shop_content_dest }}/{{ item }}"
    mode: get
    overwrite: different
    region: "{{ shop_content_region }}"
  loop: "{{ shop_content_list.s3_keys }}"
  tags: [content]
EOF
cat > roles/shop_content/meta/main.yml <<'EOF'
---
galaxy_info:
  author: orbit-bazaar
  description: Downloads the shop's static site from S3 with the server's IAM role
  license: MIT
  min_ansible_version: "2.21"
  platforms:
    - name: Ubuntu
      versions:
        - noble
dependencies: []
EOF
cat > mp6.yml <<'EOF'
---
- name: Mini Project 6 · the shop from S3, served by nginx
  hosts: lab_mp6
  become: true
  serial: "{{ rolling_batch | default('100%') }}"
  vars:
    nginx_home_page: false  # the site comes from S3
  roles:
    - role: hardening
      tags: [hardening]
    - role: nginx
      tags: [nginx]
    - role: shop_content
      tags: [content]
  post_tasks:
    - name: The shop answers on this server
      ansible.builtin.uri:
        url: "http://{{ ansible_host }}/products.json"
        return_content: true
      delegate_to: localhost
      become: false
      register: shop_page
      failed_when: "'products' not in shop_page.content"
      tags: [content]
EOF
BUCKET=$(terraform -chdir=../envs/mp6 output -raw site_bucket)
ansible-lint --profile production mp6.yml roles | tail -1
ansible-playbook mp6.yml -e "shop_content_bucket=$BUCKET" | grep -E '^PLAY RECAP' -A3
ansible-playbook mp6.yml -e "shop_content_bucket=$BUCKET" | grep -E 'ob-mp6-web-. +:'
terraform -chdir=../envs/mp6 output -json urls | python3 -c 'import json,sys; [print(u + "products.json") for u in json.load(sys.stdin)]' | xargs -n1 curl -s --max-time 5 | grep -o '"banner": "[^"]*"'
```

| Piece | Why |
|---|---|
| `hosts: lab_mp6` | Only this project's servers (the play's groups come from Terraform's tags) |
| `nginx_home_page: false` | The nginx role skips its own page: the site comes from S3 |
| `assert` | Fails early with a clear message if you forget the bucket name |
| `python3-boto3` on the server | The AWS SDK the `amazon.aws` modules use **on the target**; Ubuntu's package is older than the collection's tested minimum, so you'll see a `boto3 < 1.38.23 is not supported or tested` warning: the two calls used here work |
| `amazon.aws.s3_object_info` → `s3_keys` | Lists the site's files (the module's old `mode: list` is deprecated) |
| `s3_object … mode: get, overwrite: different` | Downloads a file only when its content differs: idempotent |
| No credentials anywhere | boto3 on the server finds the **instance role's** temporary credentials through IMDSv2 |

✅ **Checkpoint:** lint `passed`; the first run finishes with no failures (and the boto3 warning); the second shows **`changed=0`** for
both servers; both servers return `"banner": "Monsoon Sale: 20% off everything"`. Open a URL in your browser: the storefront with four
products.

```bash
cd ~/codekerdos/labs/ob-infra && git add envs/mp6 ansible && git commit -m "OB-7141: Mini Project 6: storefront from S3, configured by Ansible" && git push
```

---

### ⭐ Part D — A Banner Change, Rolled Out One Server at a Time

Marketing switches to the Diwali sale. The change goes through Git → Terraform (new S3 object) → Ansible (rolling download):

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra
sed -i 's/"banner": "Monsoon Sale: 20% off everything"/"banner": "Diwali Sale: 30% off sweets and gifts"/' envs/mp6/site/products.json
git diff --stat
terraform -chdir=envs/mp6 apply -auto-approve | grep -E 'aws_s3_object|Apply complete'
~/codekerdos/labs/0714/watch-rollout.sh > ~/codekerdos/labs/0714/rollout.log &
WATCH=$!
cd ansible && ansible-playbook mp6.yml -e "shop_content_bucket=$(terraform -chdir=../envs/mp6 output -raw site_bucket)" -e rolling_batch=1 --tags content | grep -E '^PLAY|changed='
sleep 3; kill "$WATCH"; uniq -c ~/codekerdos/labs/0714/rollout.log
cd ~/codekerdos/labs/ob-infra && git add envs/mp6/site && git commit -m "OB-7142: Diwali banner" && git push
```

✅ **Checkpoint:** Terraform: `aws_s3_object.site["products.json"] will be updated in-place`, `1 changed`. Ansible: two `PLAY`
batches (one server each), `changed=1` per server. `rollout.log` shows `Monsoon Monsoon`, then `Diwali Monsoon` (web-a done, web-b
still old), then `Diwali Diwali`, and never `DOWN`: both servers kept answering.

---

### ⭐ Part E — Prove the Security Requirements

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
BUCKET=$(terraform -chdir=../envs/mp6 output -raw site_bucket)
curl -s -o /dev/null -w 'anonymous GET of the bucket object: %{http_code}\n' "https://$BUCKET.s3.ap-south-1.amazonaws.com/products.json"
ansible lab_mp6 -b -m shell -a 'ls -d /root/.aws /home/ubuntu/.aws 2>&1 | head -1' -o
ansible lab_mp6 -m shell -a 'T=$(curl -sX PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60"); curl -s -H "X-aws-ec2-metadata-token: $T" http://169.254.169.254/latest/meta-data/iam/security-credentials/; echo; curl -s -o /dev/null -w "IMDSv1: %{http_code}" http://169.254.169.254/latest/meta-data/' -o
aws ec2 describe-instances --filters Name=tag:Lab,Values=mp6 Name=instance-state-name,Values=running --query 'Reservations[].Instances[].[MetadataOptions.HttpTokens]' --output text
aws ec2 describe-security-groups --filters Name=tag:Lab,Values=mp6 Name=group-name,Values='ob-mp6-web-*' --query 'SecurityGroups[0].IpPermissions[?FromPort==`22`].IpRanges[].CidrIp' --output text
ansible-playbook mp6.yml -e "shop_content_bucket=$BUCKET" --check | grep -E 'ob-mp6-web-. +:'
```

✅ **Checkpoint:** anonymous GET `403`; both servers: `No such file or directory` for `.aws` (no keys); IMDS lists the role name
`ob-mp6-web-…` and **`IMDSv1: 401`** (token required); `required required`; SSH allowed only from your `x.x.x.x/32`; `--check`
`changed=0` for both.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Part F — Fix-it: "AccessDenied, but the Role Has the Bucket"  ·  ~10 min

> 🎫 **Incident OB-7143 · from Ravi:** "I tidied the IAM policy: one ARN per statement is cleaner. Since then the content role fails
> with AccessDenied on download, but listing the bucket works. The bucket ARN is right there in the policy!"

Create the problem (Ravi's tidy-up), apply it, run the content role:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra
sed -i 's#resources = \["${aws_s3_bucket.site.arn}/\*"\]#resources = [aws_s3_bucket.site.arn]#' envs/mp6/main.tf
git diff envs/mp6/main.tf
terraform -chdir=envs/mp6 apply -auto-approve | grep -E 'extra|Apply complete'
aws s3 cp "s3://$(terraform -chdir=envs/mp6 output -raw site_bucket)/index.html" /dev/null --quiet && echo "your admin session can still read it"
cd ansible && ansible lab_mp6 -b -m file -a 'path=/var/www/html/products.json state=absent' -o | cut -c1-60
ansible-playbook mp6.yml -e "shop_content_bucket=$(terraform -chdir=../envs/mp6 output -raw site_bucket)" --tags content 2>&1 | grep -iE 'fatal|forbidden|denied|403' | head -4
```

Investigate, then answer:

1. Which call works and which fails, and what does the error say?
2. Why does `GetObject` on the bucket's ARN not cover the objects?
3. Fix it in code, prove the site is back on both servers, and commit.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `s3_object_info` (list) works; `s3_object … mode: get` fails on both servers with `403`/`Forbidden` or `AccessDenied` for
   `products.json`. Your laptop can still read the object (your admin session), so the bucket and object are fine: the **servers'
   role** isn't allowed.
2. S3 has two kinds of resources: the **bucket** (`arn:aws:s3:::name`) for bucket actions like `ListBucket`, and **objects**
   (`arn:aws:s3:::name/*`, or `/key`) for object actions like `GetObject`. Ravi's statement grants `GetObject` on the bucket ARN,
   which matches no object, so IAM denies every download. (The list still works: `ListBucket` was granted on the bucket ARN, correctly.)
3. Put the `/*` back (objects of **this** bucket only: still least privilege), apply, run the content tag again:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra
git checkout envs/mp6/main.tf
grep -n 'arn}/\*' envs/mp6/main.tf
terraform -chdir=envs/mp6 apply -auto-approve | grep -E 'extra|Apply complete'
cd ansible && ansible-playbook mp6.yml -e "shop_content_bucket=$(terraform -chdir=../envs/mp6 output -raw site_bucket)" --tags content | grep -E 'ob-mp6-web-. +:'
terraform -chdir=../envs/mp6 output -json urls | python3 -c 'import json,sys; [print(u + "products.json") for u in json.load(sys.stdin)]' | xargs -n1 curl -s --max-time 5 | grep -o '"banner": "[^"]*"'
```

   Terraform updates `module.web.aws_iam_role_policy.extra[0]` in place (`1 changed`); the content run has `changed=1` per server
   (`products.json` downloaded again) and no failures; both servers return the Diwali banner. `git checkout` restored the committed
   (correct) policy, so there's nothing to commit.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0714/incident.md <<'EOF'
Symptom: <what worked, what failed, the error>
Cause:   <why the policy didn't cover the objects>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0714/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0714/incident.md <<'EOF'
Symptom: the shop_content role listed the bucket fine but every s3_object get failed with 403 Forbidden / AccessDenied on both servers; my admin session could read the objects
Cause:   the servers' policy granted s3:GetObject on the bucket ARN (arn:aws:s3:::bucket) instead of the objects (arn:aws:s3:::bucket/*), so no object matched
Fix:     restored resources = ["${aws_s3_bucket.site.arn}/*"] for GetObject (git checkout, terraform apply: policy updated); content run changed=1 per server; both serve the Diwali banner
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0714/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📝 Part G — The Report

```bash
cat > ~/codekerdos/labs/0714/mp6-report.md <<'EOF'
# Mini Project 6 — Orbit Bazaar storefront

## 1. What Terraform does and what Ansible does
<in your words: which tool owns which part, and why the split is there>

## 2. Security decisions
<at least four, each with the risk it removes: SSH /32, IMDSv2, private bucket, instance role instead of keys, pinned host keys, Vault…>

## 3. The change flow
<how the banner went from Git to both servers, and how you know there was no downtime>

## 4. The incident
<one paragraph: what broke, how you found it, the lesson about IAM resources>

## 5. Before production I would
<at least three concrete changes: load balancer, HTTPS, separate accounts, pipeline for Ansible, monitoring…>

## 6. Cost
<what ran, for how long, roughly what it cost, and what you destroyed>
EOF
vim ~/codekerdos/labs/0714/mp6-report.md
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Stretch — Terraform Checks the Shop Too

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/envs/mp6
cat > checks.tf <<'EOF'
# Stretch (Mini Project 6): Terraform checks every server's shop page after each plan and apply.
check "shop_answers" {
  data "http" "products" {
    url                = "http://${values(module.web.public_ips)[0]}/products.json"
    request_timeout_ms = 5000
  }

  assert {
    condition     = data.http.products.status_code == 200 && can(jsondecode(data.http.products.response_body).products)
    error_message = "The first server doesn't serve products.json yet: run the mp6.yml playbook (Part C)."
  }
}
EOF
terraform plan 2>&1 | grep -E 'Warning: Check|shop_answers|No changes'
cd ~/codekerdos/labs/ob-infra && git add envs/mp6/checks.tf && git commit -m "OB-7144: check block for the shop" && git push
```

✅ **Checkpoint:** `No changes.` and **no** check warning (the shop answers). Stop nginx on web-a (`ansible ob-mp6-web-a -b -m service
-a 'name=nginx state=stopped'`) and plan again: `Warning: Check block assertion failed`. Start it again with `state=started`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0714
cat > ~/codekerdos/labs/0714/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0714 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0714/verify-result.txt for submission.
# Read-only: it reads your Terraform state, your AWS account, your servers' web pages and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0714; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
RP="$GHUSER/ob-infra"; AN="$INFRA/ansible"; E="$INFRA/envs/mp6"; export PATH="$HOME/.local/bin:$PATH"
eval "$(aws configure export-credentials --format env 2>/dev/null)" 2>/dev/null || true
B=$(terraform -chdir="$E" output -raw site_bucket 2>/dev/null)
URLS() { terraform -chdir="$E" output -json urls 2>/dev/null | python3 -c 'import json,sys; print(" ".join(json.load(sys.stdin)))'; }
A()   { (cd "$AN" && ansible "$@" 2>/dev/null); }
c_tf()      { R=$(st envs/mp6/terraform.tfstate | res); [ "$(printf '%s\n' "$R" | grep -c '^module.web.aws_instance.this\[')" -eq 2 ] && printf '%s\n' "$R" | grep -qF 'aws_s3_object.site["products.json"]' \
              && printf '%s\n' "$R" | grep -qF 'module.web.aws_iam_role_policy.extra[0]'; }
c_git()     { raw "$RP" envs/mp6/main.tf | grep -q 'source = "../../modules/web-server"' && raw "$RP" ansible/mp6.yml | grep -q 'role: shop_content' \
              && raw "$RP" ansible/roles/shop_content/tasks/main.yml | grep -q 'amazon.aws.s3_object_info'; }
c_site()    { W=$(raw "$RP" envs/mp6/site/products.json | python3 -c 'import json,sys; print(json.load(sys.stdin)["banner"])'); [ -n "$W" ] && n=0 && for u in $(URLS); do \
              [ "$(web "${u}products.json" | python3 -c 'import json,sys; print(json.load(sys.stdin)["banner"])' 2>/dev/null)" = "$W" ] && n=$((n+1)); done; [ "$n" -eq 2 ] && [ "$W" != "Monsoon Sale: 20% off everything" ]; }
c_idem()    { O=$(cd "$AN" && ansible-playbook mp6.yml -e "shop_content_bucket=$B" --check 2>/dev/null); [ "$(printf '%s\n' "$O" | grep -cE 'ob-mp6-web-. +: ok=[0-9]+ +changed=0 +unreachable=0 +failed=0')" -eq 2 ]; }
c_private() { [ "$(a s3api get-public-access-block --bucket "$B" --query 'PublicAccessBlockConfiguration.[BlockPublicAcls,BlockPublicPolicy,IgnorePublicAcls,RestrictPublicBuckets]' --output text)" = "True	True	True	True" ] \
              && [ "$(curl -s -o /dev/null -w '%{http_code}' --max-time 8 "https://$B.s3.ap-south-1.amazonaws.com/products.json")" = 403 ]; }
c_nokeys()  { [ "$(A lab_mp6 -b -m shell -a 'test ! -e /root/.aws && test ! -e /home/ubuntu/.aws && echo none' -o | grep -c '(stdout) none$')" -eq 2 ] \
              && [ "$(a ec2 describe-instances --filters Name=tag:Lab,Values=mp6 Name=instance-state-name,Values=running --query 'length(Reservations[].Instances[?IamInstanceProfile!=`null` && MetadataOptions.HttpTokens==`required`][])' --output text)" = 2 ]; }
c_harden()  { [ "$(A lab_mp6 -b -m shell -a 'sshd -T | grep -c "^passwordauthentication no"' -o | grep -c '(stdout) 1$')" -eq 2 ]; }
c_policy()  { raw "$RP" envs/mp6/main.tf | grep -qF 'resources = ["${aws_s3_bucket.site.arn}/*"]'; }
c_report()  { filled "$DIR/mp6-report.md" && [ "$(wc -w < "$DIR/mp6-report.md")" -ge 250 ]; }
c_incident(){ incident "$DIR/incident.md"; }
c_check()   { raw "$RP" envs/mp6/checks.tf | grep -q 'check "shop_answers"' && raw "$RP" envs/mp6/.terraform.lock.hcl | grep -q 'hashicorp/http'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · AWS …${ACCOUNT: -4} · Terraform $(terraform version 2>/dev/null | head -1 | cut -d' ' -f2)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "mp6 state: 2 servers, site objects, read policy"     "Part A" c_tf
check 10 core    "envs/mp6, mp6.yml and shop_content in Git"           "Part C: git push" c_git
check 15 core    "Both servers serve the banner from Git (changed)"    "Part D" c_site
check 10 core    "Idempotent: --check reports changed=0"               "Parts C–E" c_idem
check 10 core    "Bucket private: blocked, anonymous GET 403"          "Part A" c_private
check 10 core    "No keys on servers; instance profile; IMDSv2"        "Part E" c_nokeys
check 5  core    "Hardening: SSH password login off"                   "Part C (hardening role)" c_harden
check 5  core    "GetObject on the objects (…/*) in Git"               "Part F" c_policy
check 10 core    "mp6-report.md complete (250+ words)"                 "Part G" c_report
check 15 core    "incident.md has Symptom, Cause and Fix"              "Part F: fill in all three lines" c_incident
check 10 stretch "Check block for the shop"                            "Stretch" c_check
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0714/verify.sh.tmp ~/codekerdos/labs/0714/verify.sh && chmod +x ~/codekerdos/labs/0714/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0714/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0714/verify.sh
```

| Check | Points |
|---|---|
| Infrastructure, code in Git | 20 |
| The site, the rollout, idempotence | 25 |
| Security requirements | 30 |
| Report and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0714/verify-result.txt`
2. `mp6-report.md`, `incident.md` and `rollout.log` from `~/codekerdos/labs/0714`
3. The links to `envs/mp6/` and `ansible/` in your `ob-infra` repository, and a screenshot of the storefront

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `The S3 bucket is known` fails | `-e shop_content_bucket=…` missing or empty | `terraform -chdir=../envs/mp6 output -raw site_bucket` |
| `boto3 < 1.38.23 is not supported or tested` | Ubuntu 24.04's `python3-boto3` is older than the collection's tested minimum | A warning; the list and get calls used here work |
| `Unable to locate credentials` on the servers | The instance profile isn't attached, or IMDS hop limit/tokens misconfigured | `aws ec2 describe-instances … IamInstanceProfile`; the module sets both |
| `Host key verification failed` | New servers since you pinned | `~/codekerdos/labs/pin-hostkeys.sh ../envs/mp6` |
| Part D: `rollout.log` empty or all `DOWN` | `terraform output` failed inside the watcher (expired credentials) | `source ~/codekerdos/labs/tf-env.sh`, then run the watcher line again, then the playbook |
| `AccessDenied` on `PutObject … tflock` | Expired credentials | `aws login --remote`, source tf-env.sh |
| `vault_nginx_status_token is undefined` | The servers are in `role_web`, so the vault is needed | Lab 0708, Step 3 created it; check `group_vars/role_web/vault.yml` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Part H — Destroy

Run `verify.sh` **first**, then destroy the project and check nothing is left:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/envs/mp6
terraform destroy -auto-approve | tail -1
aws resourcegroupstaggingapi get-resources --tag-filters Key=Lab,Values=mp6 --query 'length(ResourceTagMappingList)'
aws ec2 describe-instances --filters Name=tag:Project,Values=orbit-bazaar Name=instance-state-name,Values=pending,running,stopped --query 'Reservations[].Instances[].Tags[?Key==`Lab`]|[].Value' --output text
```

`Destroy complete! Resources: 22 destroyed.`; the tag search prints `0` (it can
take a few minutes to forget deleted resources); the last command prints nothing: no Phase 7 server is running anywhere.

> 🗄️ **The state bucket stays** until you finish the Phase 7 assignment. The assignment's Cleanup shows how to remove it (and the
> OIDC roles) at the very end of the phase.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Terraform owns what exists (network, servers, bucket, IAM); Ansible owns what's on the servers. Tags connect them.
- Modules and roles you wrote once built a production-shaped environment in minutes, with their secure defaults included.
- Servers never hold keys: an instance role, read through IMDSv2, scoped to one bucket's objects.
- A change flows through Git, a plan, an apply and a rolling run; evidence (logs, curl, `--check`) proves each requirement.
- In S3 policies, bucket actions need the bucket ARN and object actions need `bucket/*`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [`fileset`](https://developer.hashicorp.com/terraform/language/functions/fileset) · [`aws_s3_object`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_object) · [IAM policies for S3 (bucket vs object ARNs)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security_iam_service-with-iam.html)
- [`amazon.aws.s3_object`](https://docs.ansible.com/ansible/latest/collections/amazon/aws/s3_object_module.html) · [`amazon.aws.s3_object_info`](https://docs.ansible.com/ansible/latest/collections/amazon/aws/s3_object_info_module.html) · [Rolling updates](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_strategies.html#setting-the-batch-size-with-serial)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** the [Phase 7 assignment](assignment-phase-7-iac.md), then Phase 8.
