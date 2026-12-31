# 0713 — AI Insight: Terraform and Playbooks from AI, Proved or Broken

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 7 · Infrastructure as Code | 47 · AI Insight + Mini Project 6 | ⭐ Core 35 min · 🚀 Stretch 10 min | 🟢 Under ₹1: one t3.micro for about 40 minutes; the AI's Terraform is only **planned**, never applied | Terraform, Trivy, Ansible, ansible-lint, any AI assistant |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

AI assistants write Terraform and Ansible in seconds, and they're trained on years of public code: old provider versions, static
keys in examples, `0.0.0.0/0` "just to make it work", playbooks full of `shell`. The output usually **runs**. That's the danger: it
looks done.

The rule from Phase 5 holds: **guard the input, verify the output.**

| Step | Question | Tool |
|---|---|---|
| Guard the prompt | Is there anything in it an AI provider shouldn't see? | `ai-safe.sh` (keys, state, account IDs, IPs) |
| Does it parse? | Syntax, types, references | `terraform fmt`, `terraform validate` |
| Is it secure? | Open ports, public buckets, IMDSv1, unencrypted disks | `trivy config` |
| Does it follow **our** rules? | Pinned versions, no keys, modules, `for_each`, tags, no hard-coded AMIs | `tf-ai-check.py` + **your review** |
| What would it do? | The actual changes | `terraform plan` (never apply AI code before reading its plan) |
| Is the playbook better? | Same result, idempotent, faster | two runs (`changed=0`), `profile_tasks` timings, ansible-lint |

> 💡 **Analogy:** an AI is a **very fast junior engineer** who read every Stack Overflow answer from 2015 onwards. Brilliant first
> drafts; you'd never let their first draft into production without a review and the tests.

![AI review loop: a prompt passes ai-safe.sh before it reaches the AI; the AI's Terraform goes through fmt, validate, trivy, tf-ai-check and a human review, then is rewritten with our modules and only planned; the AI's playbook is timed and run twice against a lab server, and accepted only if the second run reports changed=0 and lint passes](images/0713-ai-review.svg)

### Your scenario

> 🎫 **Ticket OB-7131 · from Meera:** "The team wants to use AI for infrastructure code. Fine, but show me how we check it. Take a
> Terraform draft and a playbook from an AI, find everything wrong, and show me the fixed versions with evidence."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Write prompts that are safe to share, and check them before pasting
- Review AI-generated Terraform with validate, Trivy, a rule checker and your own judgement; list each finding with its fix
- Rewrite AI Terraform onto your own modules and prove it with a plan
- Optimise an AI-suggested playbook and prove it's faster **and** idempotent
- Reject an AI "fix" that removes a safety control

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0705](../session-43-terraform-production/0705-guardrails-tests.md), [0708](../session-44-ansible/0708-ansible-roles.md) | `trivy --version` → 0.75.0; `ansible-lint --version` → 26.11.1 |
| Any AI assistant (optional) | Claude, ChatGPT, Copilot, Gemini… The lab provides a sample AI answer if you don't use one |
| The [AI guidelines](../../ai-guidelines.md) | Never paste state, `.tfvars` with secrets, keys, vault files or account IDs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

The block writes the review tools, the prompts and a **sample AI answer**, and starts creating one lab server **in the background**
for Step 3 (you review Terraform meanwhile).

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0713
cat > ~/codekerdos/labs/0713/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0713 — Start here. Writes ai-safe.sh, tf-ai-check.py, prompts and a sample AI answer; creates one server in the background.
# Safe to run again.
set -euo pipefail
LABS="$HOME/codekerdos/labs"; W="$LABS/0713"; A="$W/ai"; mkdir -p "$A/tf-draft" && cd "$W"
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
for t in trivy ansible ansible-lint; do [ -x "$HOME/.local/bin/$t" ] || { echo "  ✖ $t missing → labs 0705 (trivy) and 0707 (ansible, ansible-lint)"; exit 1; }; done
cat > "$A/ai-safe.sh" <<'EOF'
#!/usr/bin/env bash
# ai-safe.sh <file> … — refuses to bless a prompt or file for an online AI tool if it contains credentials, keys,
# Terraform state, AWS account IDs or IP addresses. Exit 0 = safe to paste; exit 1 = remove what it lists first.
set -u
bad=0
for f in "$@"; do
  hits=$(grep -nE 'AKIA[0-9A-Z]{16}|ASIA[0-9A-Z]{16}|aws_secret_access_key|-----BEGIN [A-Z ]*PRIVATE KEY-----|\$ANSIBLE_VAULT|"serial": *[0-9]+|"lineage":|tfstate|(^|[^0-9])[0-9]{12}([^0-9]|$)|([0-9]{1,3}\.){3}[0-9]{1,3}' "$f" \
         | grep -vE '0\.0\.0\.0/0|10\.[0-9]+\.[0-9]+\.[0-9]+/(16|24)|203\.0\.113\.[0-9]+|AKIAIOSFODNN7EXAMPLE')
  if [ -n "$hits" ]; then echo "✖ $f: remove these before pasting into an AI tool:"; printf '%s\n' "$hits" | sed 's/^/    /'; bad=1
  else echo "✔ $f: no credentials, state, account IDs or IPs found"; fi
done
exit $bad
EOF
cat > "$A/tf-ai-check.py" <<'EOF'
#!/usr/bin/env python3
"""tf-ai-check.py <file.tf|dir> … — reviews Terraform (often AI-written) for the mistakes AI drafts make most.
Prints one line per finding and exits 1 if there are any. It complements, not replaces, terraform validate and trivy config."""
import pathlib, re, sys

files = []
for a in sys.argv[1:]:
    p = pathlib.Path(a)
    files += sorted(p.glob("*.tf")) if p.is_dir() else [p]
if not files:
    sys.exit("usage: tf-ai-check.py <file.tf|dir> …")


def blocks(text, kind):
    """yield (name, body) of top-level `resource "<kind>" "<name>" { … }` blocks (brace matching)"""
    for m in re.finditer(r'^resource\s+"%s"\s+"([\w-]+)"\s*\{' % re.escape(kind), text, re.M):
        i, depth = m.end(), 1
        while depth and i < len(text):
            depth += {"{": 1, "}": -1}.get(text[i], 0); i += 1
        yield m.group(1), text[m.end():i - 1]


findings = []
for f in files:
    t = f.read_text()
    add = lambda msg: findings.append(f"{f.name}: {msg}")
    if re.search(r"^provider\s+\"aws\"", t, re.M) and not re.search(r"required_providers\s*\{[^}]*aws\s*=\s*\{[^}]*version\s*=", t, re.S):
        add("provider not pinned: add terraform { required_version … required_providers { aws = { version = \"~> 6.75.0\" } } } and commit the lock file")
    if re.search(r"\b(access_key|secret_key)\s*=", t) or re.search(r"AKIA[0-9A-Z]{16}", t):
        add("static AWS credentials in code: remove them; use tf-env.sh (SSO) locally and OIDC in pipelines")
    for name, body in blocks(t, "aws_security_group"):
        for rule in re.findall(r"ingress\s*\{(.*?)\}", body, re.S):
            if re.search(r"from_port\s*=\s*22\b", rule) and "0.0.0.0/0" in rule:
                add(f"aws_security_group.{name}: SSH (22) open to 0.0.0.0/0: allow only var.admin_cidr (/32)")
    for name, body in blocks(t, "aws_s3_bucket"):
        if re.search(r'acl\s*=\s*"public-read', body):
            add(f"aws_s3_bucket.{name}: public ACL: buckets stay private (ACLs are disabled by default since 2023)")
        if not re.search(r'resource\s+"aws_s3_bucket_public_access_block"[^{]*\{[^}]*aws_s3_bucket\.%s\.' % re.escape(name), t, re.S):
            add(f"aws_s3_bucket.{name}: no aws_s3_bucket_public_access_block")
        if not re.search(r'aws_s3_bucket_server_side_encryption_configuration[^{]*\{[^}]*aws_s3_bucket\.%s\.' % re.escape(name), t, re.S):
            add(f"aws_s3_bucket.{name}: no explicit encryption configuration")
    for name, body in blocks(t, "aws_instance"):
        if not re.search(r'http_tokens\s*=\s*"required"', body):
            add(f"aws_instance.{name}: IMDSv1 allowed: metadata_options {{ http_tokens = \"required\" }}")
        if not re.search(r"encrypted\s*=\s*true", body):
            add(f"aws_instance.{name}: root disk not encrypted: root_block_device {{ encrypted = true }}")
        if re.search(r'ami\s*=\s*"ami-[0-9a-f]+"', body):
            add(f"aws_instance.{name}: hard-coded AMI ID (Region-specific, goes stale): read Canonical's SSM parameter")
        if re.search(r'instance_type\s*=\s*"t2\.', body):
            add(f"aws_instance.{name}: t2 is previous generation (and not a Free plan type): use t3.micro")
        if re.search(r"\bsecurity_groups\s*=", body):
            add(f"aws_instance.{name}: security_groups (names) means the default VPC: set subnet_id and vpc_security_group_ids")
        if re.search(r"^\s*count\s*=", body, re.M):
            add(f"aws_instance.{name}: count for named servers: use for_each with stable keys (lab 0703)")
        if re.search(r"(?i)(passw(or)?d|secret|token)\S*\s*[:=]|:[^\s\"']*Passw", body):
            add(f"aws_instance.{name}: a secret in user_data (readable by anyone with ec2:DescribeInstanceAttribute)")
    if re.search(r'^resource\s+"aws_', t, re.M) and "default_tags" not in t and not re.search(r"\btags\s*=", t):
        add("no tags: add default_tags (Project, Owner, ManagedBy) to the provider")

for line in findings:
    print("✖ " + line)
print(f"{len(findings)} finding(s) in {len(files)} file(s)")
sys.exit(1 if findings else 0)
EOF
chmod +x "$A/ai-safe.sh" "$A/tf-ai-check.py"
cat > "$A/prompt-terraform.txt" <<'EOF'
Write Terraform for an online shop on AWS in ap-south-1: a VPC with two public subnets in two Availability Zones, two Ubuntu 24.04
web servers that accept SSH only from an admin IP passed as a variable and HTTP from anywhere, and a private S3 bucket for the site
files. Use the AWS provider 6.x and follow security best practices.
EOF
cat > "$A/prompt-playbook.txt" <<'EOF'
This Ansible playbook is slow and reports "changed" on every run. Rewrite it to be faster and idempotent without changing what it
does, using ansible.builtin modules with fully qualified names. Explain each change in one line.
EOF
cat > "$A/tf-draft/main.tf" <<'TF'
# AI answer to: "Write Terraform for two web servers and a bucket for the site on AWS in Mumbai."
provider "aws" {
  region     = "ap-south-1"
  access_key = "AKIAIOSFODNN7EXAMPLE"
  secret_key = "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
}

resource "aws_s3_bucket" "site" {
  bucket = "orbit-bazaar-site"
  acl    = "public-read"
}

resource "aws_security_group" "web" {
  name        = "web-sg"
  description = "Allow web and SSH"

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "web" {
  count                       = 2
  ami                         = "ami-0f5ee92e2d63afc18"
  instance_type               = "t2.micro"
  security_groups             = [aws_security_group.web.name]
  associate_public_ip_address = true

  user_data = <<-EOF
    #!/bin/bash
    apt-get update && apt-get install -y nginx
    echo "admin:Passw0rd!" > /root/site-admin.txt
  EOF

  tags = {
    Name = "web-${count.index}"
  }
}

output "ips" {
  value = aws_instance.web[*].public_ip
}
TF
cat > "$A/slow.yml" <<'EOF'
---
- hosts: role_web
  become: true
  gather_facts: true
  tasks:
    - name: install packages
      ansible.builtin.apt:
        name: "{{ item }}"
        update_cache: true
      loop: [nginx, curl, jq, unzip, tree]

    - name: create page
      ansible.builtin.shell: echo "<h1>Orbit Bazaar</h1>" > /var/www/html/index.html

    - name: restart nginx
      ansible.builtin.command: systemctl restart nginx

    - name: check nginx
      ansible.builtin.shell: curl -s localhost | grep Orbit
EOF
ok "ai/: ai-safe.sh, tf-ai-check.py, two prompts, tf-draft/main.tf (sample AI answer), slow.yml"
S="$INFRA/stacks/ai-0713"; mkdir -p "$S"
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
    key          = "stacks/ai-0713/terraform.tfstate"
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
      Lab       = "0713"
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
  key_name_prefix = "ob-0713-"
  public_key      = var.ssh_public_key
}

module "network" {
  source = "../../modules/network"

  name           = "ob-0713"
  cidr           = "10.79.0.0/16"
  az_count       = 2
  enable_private = false
}

# No user_data: the servers boot as plain Ubuntu, and Ansible configures them.
module "web" {
  source = "../../modules/web-server"

  name       = "ob-0713"
  vpc_id     = module.network.vpc_id
  subnet_ids = module.network.public_subnet_ids
  servers = {
    web-a = 0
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
terraform -chdir="$S" init -backend-config="bucket=$STATE_BUCKET" >/dev/null
nohup sh -c "terraform -chdir='$S' apply -auto-approve -no-color > '$W/server.log' 2>&1 && '$LABS/pin-hostkeys.sh' '$S' >> '$W/server.log' 2>&1" >/dev/null 2>&1 &
ok "creating the lab server in the background (log: ~/codekerdos/labs/0713/server.log)"
echo "READY — run: source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/0713/ai"
START_SH
mv ~/codekerdos/labs/0713/start-lab.sh.tmp ~/codekerdos/labs/0713/start-lab.sh && chmod +x ~/codekerdos/labs/0713/start-lab.sh && ~/codekerdos/labs/0713/start-lab.sh
```

</details>

✅ **Checkpoint:** `ai/: …`, `creating the lab server in the background`, `READY`.

---

### ⭐ Step 1 — Guard the Prompt, Get a Draft

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/0713/ai
cat prompt-terraform.txt
./ai-safe.sh prompt-terraform.txt prompt-playbook.txt
printf 'Also, my account is %s and my IP is %s\n' "$ACCOUNT" "${TF_VAR_admin_cidr%/32}" > /tmp/bad-prompt.txt
./ai-safe.sh /tmp/bad-prompt.txt; rm /tmp/bad-prompt.txt
```

Paste `prompt-terraform.txt` into your AI assistant and save its answer as `my-ai.tf` (stretch: you'll review it too). The core
steps use `tf-draft/main.tf`, a real-world-style AI answer to the same prompt.

✅ **Checkpoint:** both prompts `✔ … no credentials, state, account IDs or IPs found`; the bad prompt is refused with its line shown.
Why it matters: an account ID plus an IP tells an attacker where to knock; state files contain resource IDs and sometimes secrets.

---

### ⭐ Step 2 — Prove or Break the Terraform Draft

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/0713/ai/tf-draft
terraform fmt -check -diff
terraform init -backend=false >/dev/null && terraform validate
trivy config --severity HIGH,CRITICAL . 2>/dev/null | grep -E '^(AVD|AWS)-|^Failures' | sort -u
../tf-ai-check.py main.tf
```

`validate` **passes** (maybe with deprecation warnings): valid isn't safe. Now write the review, one finding per line, in the form
`Finding: … · Why: … · Fix: …`:

```bash
cat > ~/codekerdos/labs/0713/ai-review.md <<'EOF'
Finding: <what is wrong> · Why: <the risk> · Fix: <what you change>
EOF
vim ~/codekerdos/labs/0713/ai-review.md
```

<details>
<summary>✅ <b>Click to view</b> — example <code>ai-review.md</code> (13 findings)</summary>

```text
Finding: no terraform/required_providers block · Why: any provider version (and any future breaking one) can be used; no lock file discipline · Fix: required_version ~> 1.17.0, aws ~> 6.75.0, commit .terraform.lock.hcl
Finding: access_key/secret_key in the provider block · Why: keys in code end up in Git, logs and AI prompts, and never expire · Fix: delete them; tf-env.sh (SSO) locally, OIDC in the pipeline
Finding: SSH 22 open to 0.0.0.0/0 · Why: the whole internet can try to log in · Fix: cidr_blocks = [var.admin_cidr] with a /32 and validation that rejects 0.0.0.0/0
Finding: acl = "public-read" on the bucket · Why: site files (and anything uploaded by mistake) become public; ACLs are disabled by default and the apply fails anyway · Fix: no ACL; a public access block with all four settings true
Finding: no public access block on the bucket · Why: nothing stops a later policy or ACL from making it public · Fix: aws_s3_bucket_public_access_block
Finding: no encryption configuration on the bucket · Why: encryption isn't visible or reviewable in code · Fix: aws_s3_bucket_server_side_encryption_configuration (AES256 or KMS)
Finding: no metadata_options · Why: IMDSv1 lets an SSRF bug steal the instance role's credentials · Fix: http_tokens = "required"
Finding: root disk not encrypted · Why: snapshots and volumes readable without KMS permissions · Fix: root_block_device { encrypted = true }
Finding: hard-coded AMI ami-0f5ee92e2d63afc18 · Why: AMI IDs are per Region and go stale (unpatched images) · Fix: Canonical's SSM parameter for Ubuntu 24.04
Finding: instance_type t2.micro · Why: previous generation, not a Free plan type on new accounts · Fix: t3.micro (module validation lists the allowed types)
Finding: security_groups = [name], no subnet_id · Why: lands in the default VPC, outside our network design · Fix: subnet_id + vpc_security_group_ids from our modules
Finding: count = 2 with names web-0/web-1 · Why: removing one renumbers the others and replaces them · Fix: for_each with names (web-a, web-b)
Finding: a password written to /root in user_data · Why: user_data is readable by anyone with ec2:DescribeInstanceAttribute and in the console · Fix: no secrets in user_data; a secrets manager or Ansible Vault
```

</details>

Then rewrite it **our** way: our modules, our rules. Only plan it:

```bash
source ~/codekerdos/labs/tf-env.sh && mkdir -p ~/codekerdos/labs/ob-infra/stacks/ai-fixed && cd ~/codekerdos/labs/ob-infra/stacks/ai-fixed
cat > main.tf <<'EOF'
# The AI draft (lab 0713), rewritten with our modules and rules: pinned, no keys, SSH from one IP, IMDSv2,
# encrypted disks, AMI from SSM, named servers, a private bucket, tags everywhere.
terraform {
  required_version = "~> 1.17.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.75.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1" # credentials come from tf-env.sh or the pipeline's OIDC role: never from this file

  default_tags {
    tags = {
      Project   = "orbit-bazaar"
      Owner     = var.owner
      ManagedBy = "terraform"
      Lab       = "0713"
    }
  }
}

variable "owner" {
  type = string
}

variable "admin_cidr" {
  type = string
}

variable "ssh_public_key" {
  type = string
}

data "aws_caller_identity" "current" {}

resource "aws_key_pair" "admin" {
  key_name_prefix = "ob-ai-"
  public_key      = var.ssh_public_key
}

module "network" {
  source = "../../modules/network"

  name           = "ob-ai"
  cidr           = "10.78.0.0/16"
  enable_private = false
}

module "web" {
  source = "../../modules/web-server"

  name       = "ob-ai"
  vpc_id     = module.network.vpc_id
  subnet_ids = module.network.public_subnet_ids
  servers = {
    web-a = 0
    web-b = 1
  }
  key_name   = aws_key_pair.admin.key_name
  admin_cidr = var.admin_cidr
}

resource "aws_s3_bucket" "site" {
  bucket = "ob-ai-site-${data.aws_caller_identity.current.account_id}"
}

resource "aws_s3_bucket_public_access_block" "site" {
  bucket = aws_s3_bucket.site.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_server_side_encryption_configuration" "site" {
  bucket = aws_s3_bucket.site.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

output "public_ips" {
  value = module.web.public_ips
}
EOF
~/codekerdos/labs/0713/ai/tf-ai-check.py main.tf
terraform init -backend=false >/dev/null && terraform validate && terraform plan | grep -E '^Plan:'
cd ~/codekerdos/labs/ob-infra && git add stacks/ai-fixed && git commit -m "OB-7131: the AI draft, rewritten with our modules" && git push
```

✅ **Checkpoint:** the draft: `validate` passes; Trivy lists several HIGH/CRITICAL IDs (open SSH, open egress, no IMDSv2, unencrypted
disk, public bucket settings); `tf-ai-check.py` prints `13 finding(s)`. `ai-review.md` has at least 8 `Finding:` lines. The rewrite:
`0 finding(s)`, valid, and `Plan: 18 to add, 0 to change, 0 to destroy.` **Not applied**: a plan is the evidence.

---

### ⭐ Step 3 — Optimise a Playbook, With Numbers

The lab server should be ready now (`tail -3 ~/codekerdos/labs/0713/server.log` shows `✔ web-a … pinned`). Time the "AI-style"
playbook, twice:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
tail -2 ~/codekerdos/labs/0713/server.log
export ANSIBLE_CALLBACKS_ENABLED=ansible.posix.profile_tasks
S=$SECONDS; ansible-playbook ~/codekerdos/labs/0713/ai/slow.yml --limit lab_0709 | tail -12; echo "slow run 1: $((SECONDS - S)) s"
S=$SECONDS; ansible-playbook ~/codekerdos/labs/0713/ai/slow.yml --limit lab_0709 | grep -E 'changed='; SLOW=$((SECONDS - S)); echo "slow run 2: $SLOW s"
```

Ask your AI to optimise it (`prompt-playbook.txt` + the contents of `slow.yml`: both pass `ai-safe.sh`), save its answer as
`~/codekerdos/labs/0713/ai/fast.yml`, and prove it:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
export ANSIBLE_CALLBACKS_ENABLED=ansible.posix.profile_tasks
ansible-lint --profile production ~/codekerdos/labs/0713/ai/fast.yml | tail -1
ansible-playbook ~/codekerdos/labs/0713/ai/fast.yml --limit lab_0709 | grep -E 'changed='
S=$SECONDS; ansible-playbook ~/codekerdos/labs/0713/ai/fast.yml --limit lab_0709 | grep -E 'changed='; FAST=$((SECONDS - S)); echo "fast run 2: $FAST s"
printf 'slow: %s s\nfast: %s s\n' "$SLOW" "$FAST" | tee ~/codekerdos/labs/0713/timings.txt
```

<details>
<summary>✅ <b>Click to view</b> — a reviewed <code>fast.yml</code> (if your AI's version fails lint or isn't idempotent)</summary>

```bash
cat > ~/codekerdos/labs/0713/ai/fast.yml <<'EOF'
---
- name: Base packages and the home page (optimised and idempotent)
  hosts: role_web
  become: true
  gather_facts: false  # nothing below uses facts
  tasks:
    - name: Install the packages in one transaction
      ansible.builtin.apt:
        name: [nginx, curl, jq, unzip, tree]
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Home page
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        content: "<h1>Orbit Bazaar</h1>\n"
        owner: root
        group: root
        mode: "0644"
      notify: Reload nginx

    - name: Ensure nginx runs
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: The page answers
      ansible.builtin.uri:
        url: http://localhost/
        return_content: true
      register: home
      failed_when: "'Orbit' not in home.content"

  handlers:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
EOF
```

| Change | Why it's faster or correct |
|---|---|
| One `apt` with a **list**, `cache_valid_time: 3600` | One package transaction and one cache refresh (at most hourly) instead of five |
| `copy` with `content:` instead of `shell: echo >` | Writes only when the content differs: `changed=0` on reruns |
| A handler instead of `command: systemctl restart` | Reloads only after a change, never on a quiet run |
| `uri` instead of `shell: curl \| grep` | A real check that fails properly, never reports "changed" |
| `gather_facts: false` | Nothing uses facts: one less round trip |
| Names on the play and tasks, FQCNs | ansible-lint's production profile, and readable output |

</details>

✅ **Checkpoint:** `slow.yml` reports `changed=` 3 or more on **every** run; `fast.yml` passes lint, its second run says
**`changed=0`**, and `timings.txt` shows fast well below slow (for example `slow: 38 s`, `fast: 9 s`). Faster **and** idempotent:
an optimisation that breaks idempotence isn't one.

---

### 🚀 Step 4 — Review Your Own AI's Terraform  ·  *stretch*

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/0713/ai
mkdir -p mine && cp my-ai.tf mine/main.tf && cd mine
terraform fmt -check; terraform init -backend=false >/dev/null && terraform validate
trivy config --severity HIGH,CRITICAL . 2>/dev/null | grep -E '^(AVD|AWS)-' | sort -u
../tf-ai-check.py main.tf
cat > ~/codekerdos/labs/0713/my-ai-review.md <<'EOF'
Finding: <…> · Why: <…> · Fix: <…>
EOF
vim ~/codekerdos/labs/0713/my-ai-review.md
```

✅ **Checkpoint:** at least three `Finding:` lines about **your** AI's answer (or "Finding: none" lines that say what you checked, if
it really was clean: rare). Compare: modern assistants often pin providers and add IMDSv2, then still open SSH to the world or skip
the public access block.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The AI Says to Turn Off Host Key Checking"  ·  ~10 min

> 🎫 **Incident OB-7132 · from Ravi:** "Ansible stopped working on the lab server: `REMOTE HOST IDENTIFICATION HAS CHANGED`. I asked
> an AI. It said: *add `host_key_checking = False` to ansible.cfg, it's a common issue.* Should I commit that?"

Create the problem (the known host key for the server no longer matches):

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
IP=$(terraform -chdir=../stacks/ai-0713 output -json public_ips | python3 -c 'import json,sys; print(json.load(sys.stdin)["web-a"])')
KH=~/codekerdos/labs/ob-iac_known_hosts
ssh-keygen -R "$IP" -f "$KH" >/dev/null 2>&1; rm -f /tmp/fake && ssh-keygen -q -t ed25519 -N '' -f /tmp/fake && echo "$IP $(cut -d' ' -f1,2 /tmp/fake.pub)" >> "$KH"; rm -f /tmp/fake /tmp/fake.pub "$KH.old"
ansible lab_0709 -m ping 2>&1 | grep -E 'UNREACHABLE|IDENTIFICATION|verification' | head -3
```

Investigate, then answer:

1. What does SSH refuse, and what are the **two** possible explanations for a changed host key?
2. Why is the AI's suggestion the wrong fix, even though it would make the error go away?
3. Find out which explanation is true **from a trusted source**, fix it, and prove Ansible works with checking still on.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `Host key verification failed` / `REMOTE HOST IDENTIFICATION HAS CHANGED`: the key the server presents isn't the one pinned for
   that IP. Either the server was **legitimately replaced** (a new instance got the same IP, or the host was rebuilt), or someone is
   **in the middle** answering for it. SSH can't tell which; it refuses, as it should.
2. `host_key_checking = False` (or `StrictHostKeyChecking=no`) doesn't fix anything: it makes Ansible trust **whoever answers**,
   from now on, for every server, and send them your commands, files and vault-decrypted secrets. It turns a safety alarm into
   silence. An AI "fix" that disables a control is a new problem, not a fix (same lesson as Phase 5).
3. Ask the trusted channel: the server's own console output, through the AWS API. If the console's keys differ from the pinned ones,
   re-pin from the console; if the console's keys **match what the network presents**, the server changed legitimately; if they
   don't, stop and investigate:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
IP=$(terraform -chdir=../stacks/ai-0713 output -json public_ips | python3 -c 'import json,sys; print(json.load(sys.stdin)["web-a"])')
ID=$(terraform -chdir=../stacks/ai-0713 output -json instance_ids | python3 -c 'import json,sys; print(json.load(sys.stdin)["web-a"])')
aws ec2 get-console-output --instance-id "$ID" --latest --query Output --output text | tr -d '\r' | grep -A3 'BEGIN SSH HOST KEY KEYS' | grep ssh-ed25519 | cut -d' ' -f2 > /tmp/console.key
ssh-keyscan -t ed25519 "$IP" 2>/dev/null | cut -d' ' -f3 > /tmp/network.key
diff /tmp/console.key /tmp/network.key && echo "the server presents the key its console shows: re-pin from the console"
~/codekerdos/labs/pin-hostkeys.sh ../stacks/ai-0713
ansible lab_0709 -m ping -o
grep -n host_key_checking ansible.cfg
```

   `diff` prints nothing and the message (the network key matches the console: the pinned entry was wrong, not the server);
   `pin-hostkeys.sh` re-pins from the console; `ansible … ping` → `SUCCESS`; `ansible.cfg` still says `host_key_checking = True`.
   (`ssh-keyscan` alone would be trusting the network again: it's only used here to **compare** with the console.)

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0713/incident.md <<'EOF'
Symptom: <what SSH/Ansible refused>
Cause:   <why the key didn't match, and why the AI's fix was wrong>
Fix:     <how you checked against a trusted source, the fix, and the proof>
EOF
vim ~/codekerdos/labs/0713/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0713/incident.md <<'EOF'
Symptom: ansible to lab_0709 failed with Host key verification failed / REMOTE HOST IDENTIFICATION HAS CHANGED; the AI suggested host_key_checking = False
Cause:   the pinned known_hosts entry for the server's IP didn't match the key it presents; disabling checking would trust any responder (a man in the middle) instead of finding out why
Fix:     compared the key in the EC2 console output (AWS API) with the key the server presents: identical, so re-pinned with pin-hostkeys.sh; ansible ping SUCCESS; host_key_checking stays True
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0713/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- AI suggestions go through the **same** pull request, pipeline and review as human code: fmt, validate, tests, Trivy, plan, lint.
- Teams give assistants **context instead of secrets**: the module catalogue, the rules ("always pin", "no 0.0.0.0/0 on 22"),
  example code. Repository rule files (for example `CLAUDE.md`, Copilot instructions) carry these rules to every prompt.
- Enterprise AI tools are configured not to train on your code; nothing from state, `.tfvars` or vaults is ever pasted.
- AI is good at explaining a plan, drafting tests, converting `count` to `for_each`, summarising a long apply log. It's not an
  authority on security controls.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0713
cat > ~/codekerdos/labs/0713/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0713 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0713/verify-result.txt for submission.
# Read-only: it reads your Terraform state, your AWS account, your servers' web pages and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0713; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
RP="$GHUSER/ob-infra"; AI="$DIR/ai"; AN="$INFRA/ansible"; S="$INFRA/stacks/ai-0713"; export PATH="$HOME/.local/bin:$PATH"
eval "$(aws configure export-credentials --format env 2>/dev/null)" 2>/dev/null || true
c_tools()   { [ -x "$AI/ai-safe.sh" ] && [ -x "$AI/tf-ai-check.py" ] && "$AI/ai-safe.sh" "$AI/prompt-terraform.txt" "$AI/prompt-playbook.txt" >/dev/null; }
c_review()  { [ "$(grep -cE '^Finding: [^<].* · Why: [^<].* · Fix: [^<]' "$DIR/ai-review.md")" -ge 8 ]; }
c_draft()   { ! "$AI/tf-ai-check.py" "$AI/tf-draft/main.tf" >/dev/null && [ "$("$AI/tf-ai-check.py" "$AI/tf-draft/main.tf" | grep -c '^✖')" -ge 8 ]; }
c_fixed()   { T=$(mktemp -d); raw "$RP" stacks/ai-fixed/main.tf > "$T/main.tf"; grep -q 'source = "../../modules/web-server"' "$T/main.tf" && grep -q 'required_version = "~> 1.17.0"' "$T/main.tf" \
              && "$AI/tf-ai-check.py" "$T/main.tf" >/dev/null; R=$?; rm -rf "$T"; [ $R -eq 0 ] && terraform -chdir="$INFRA/stacks/ai-fixed" validate -no-color >/dev/null 2>&1; }
c_fast()    { [ -s "$AI/fast.yml" ] && (cd "$AN" && ansible-lint --profile production "$AI/fast.yml" >/dev/null 2>&1) \
              && (cd "$AN" && ansible-playbook "$AI/fast.yml" --limit lab_0709 --check 2>/dev/null) | grep -qE 'ob-0713-web-a +: ok=[0-9]+ +changed=0 +unreachable=0 +failed=0'; }
c_times()   { SL=$(sed -n 's/^slow: \([0-9]*\) s$/\1/p' "$DIR/timings.txt"); FA=$(sed -n 's/^fast: \([0-9]*\) s$/\1/p' "$DIR/timings.txt"); [ -n "$SL" ] && [ -n "$FA" ] && [ "$FA" -lt "$SL" ]; }
c_keys()    { IP=$(terraform -chdir="$S" output -json public_ips 2>/dev/null | python3 -c 'import json,sys; print(json.load(sys.stdin)["web-a"])'); \
              ID=$(terraform -chdir="$S" output -json instance_ids 2>/dev/null | python3 -c 'import json,sys; print(json.load(sys.stdin)["web-a"])'); \
              K=$(a ec2 get-console-output --instance-id "$ID" --latest --query Output --output text | tr -d '\r' | grep -A3 'BEGIN SSH HOST KEY KEYS' | grep ssh-ed25519 | cut -d' ' -f2); \
              [ -n "$K" ] && grep -q "^$IP ssh-ed25519 $K" "$HOME/codekerdos/labs/ob-iac_known_hosts" && grep -q '^host_key_checking = True' "$AN/ansible.cfg"; }
c_incident(){ incident "$DIR/incident.md"; }
c_mine()    { [ "$(grep -cE '^Finding: [^<]' "$DIR/my-ai-review.md" 2>/dev/null)" -ge 3 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · AWS …${ACCOUNT: -4} · Terraform $(terraform version 2>/dev/null | head -1 | cut -d' ' -f2)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Review tools; prompts pass ai-safe.sh"               "Step 0–1" c_tools
check 15 core    "ai-review.md: 8+ findings with why and fix"          "Step 2" c_review
check 5  core    "tf-ai-check flags the draft (8+)"                    "Step 0 (don't edit tf-draft/main.tf)" c_draft
check 20 core    "ai-fixed in Git: modules, pinned, clean, valid"      "Step 2" c_fixed
check 15 core    "fast.yml: lint passes, idempotent"                   "Step 3" c_fast
check 10 core    "timings.txt: fast is faster"                         "Step 3" c_times
check 10 core    "Host key re-pinned from the console; checking on"    "Fix-it" c_keys
check 15 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 10 stretch "my-ai-review.md: 3+ findings on your AI's answer"    "Step 4" c_mine
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0713/verify.sh.tmp ~/codekerdos/labs/0713/verify.sh && chmod +x ~/codekerdos/labs/0713/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0713/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0713/verify.sh
```

| Check | Points |
|---|---|
| Prompt guard and the Terraform review | 30 |
| The rewrite | 20 |
| The playbook: idempotent, linted, faster | 25 |
| Fix-it: host keys and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0713/verify-result.txt`
2. `ai-review.md`, `timings.txt`, `incident.md` and `ai/fast.yml` from `~/codekerdos/labs/0713`
3. The link to `stacks/ai-fixed/` in your `ob-infra` repository

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `server.log` ends with an error | The background apply failed (expired credentials, IP changed) | `source ~/codekerdos/labs/tf-env.sh`, then `terraform -chdir=~/codekerdos/labs/ob-infra/stacks/ai-0713 apply` and `pin-hostkeys.sh` |
| `ansible … lab_0709`: no hosts matched | The server isn't running yet, or `tf-env.sh` isn't sourced | `tail ~/codekerdos/labs/0713/server.log`; source tf-env.sh |
| `validate` fails on the draft with `Unsupported argument` | Your provider version removed a deprecated argument | That's a finding too: write it in `ai-review.md` |
| The AI refuses or asks for your account/IP | It's being careful | Give placeholders (`var.admin_cidr`), never real values |
| `fast.yml` lint: `name[play]`, `fqcn` | The AI skipped names or used short module names | Add a play name; use `ansible.builtin.*` |
| `fast.yml` second run still `changed=1` | A task isn't idempotent (shell/command without `changed_when`) | Replace it with a module, or add `changed_when: false` to read-only commands |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. Destroy the lab server; `ai-fixed` was never applied (nothing to destroy):

```bash
source ~/codekerdos/labs/tf-env.sh && terraform -chdir=~/codekerdos/labs/ob-infra/stacks/ai-0713 destroy -auto-approve | tail -1
```

`Destroy complete! Resources: 14 destroyed.`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Guard the input (no keys, state, account IDs, IPs in prompts) and verify the output (validate, Trivy, rules, review, plan).
- "It validates" and "it runs" aren't reviews: AI drafts carry old, insecure habits that only scanners and people catch.
- Rewrite AI drafts onto your own modules: your secure defaults then apply automatically.
- A playbook "optimisation" counts only if it's faster **and** still idempotent and linted, measured, not assumed.
- An AI fix that disables a control (host key checking, a scan gate, least privilege) is a new incident.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- AI-generated `terraform test` files and Molecule tests (a good use: drafting tests you then read)
- Coding assistants with repository rule files and MCP access to your cloud (useful, and a reason to keep credentials short-lived)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [CodeKerdos AI guidelines](../../ai-guidelines.md) · [Trivy misconfiguration checks for Terraform](https://trivy.dev/latest/docs/coverage/iac/terraform/)
- [Ansible: `profile_tasks` callback](https://docs.ansible.com/ansible/latest/collections/ansible/posix/profile_tasks_callback.html) · [Playbook performance tips](https://docs.ansible.com/ansible/latest/tips_tricks/ansible_tips_tricks.html)
- [AWS: IMDSv2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-IMDS-existing-instances.html) · [S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0714 — Mini Project 6: Terraform Builds It, Ansible Configures It](0714-mini-project-6-terraform-ansible.md)
