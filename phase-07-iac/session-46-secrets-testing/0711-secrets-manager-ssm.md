# 0711 — Secrets From AWS: Secrets Manager, Parameter Store, Write-Only Terraform, Ansible Lookups

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 7 · Infrastructure as Code | 46 · Secrets and Role Tests | ⭐ Core 60 min · 🚀 Stretch 10 min | 🟢 About ₹2: one t3.micro for about an hour; one secret (US$0.40 a month, billed by the hour) and two free parameters, deleted at the end | Terraform 1.17.3 (ephemeral resources, write-only arguments), AWS Secrets Manager, SSM Parameter Store, Ansible 14.7.0 (`amazon.aws` lookups) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In lab 0708 the status-page token lived in **Ansible Vault**: encrypted in Git, with the vault password on your laptop. That works
for a small team, but every person and pipeline that runs Ansible needs the vault password, rotating means re-encrypting and
committing, and nobody can tell **who read** the secret. AWS has two services for this:

| | Ansible Vault (lab 0708) | SSM Parameter Store `SecureString` | AWS Secrets Manager |
|---|---|---|---|
| Lives in | Git, encrypted | AWS, encrypted with KMS | AWS, encrypted with KMS |
| Who can read | Anyone with the vault password | IAM: per parameter or path | IAM: per secret (and resource policies) |
| Audit | None | CloudTrail | CloudTrail |
| Rotation | Re-encrypt, commit | New version (`put-parameter`) | Versions with labels (`AWSCURRENT`, `AWSPREVIOUS`), built-in rotation with Lambda |
| Cost | Free | Standard parameters free | US$0.40 per secret per month + API calls |
| Good for | Small values for Ansible-only setups | Config and simple secrets | Credentials that rotate, are shared, or cross accounts |

And **Terraform** often creates the secret in the first place: a database password must be generated somewhere. The trap: anything a
resource attribute holds ends up in the **state file**. Terraform 1.11+ fixes that with **ephemeral** values (exist only during the
run) and **write-only** arguments (`*_wo`: sent to AWS, never stored).

```text
 terraform apply ─► ephemeral random_password (only in memory) ─► secret_string_wo / value_wo ─► AWS (encrypted)
                     state keeps: the secret's ARN and secret_string_wo_version = 1        never the value
 ansible-playbook ─► lookup('amazon.aws.secretsmanager_secret') with YOUR session ─► /etc/orbit/shop.env (0600, no_log)
 server at run time ─► its IAM role: GetSecretValue on THIS secret's ARN only ─► AccessDenied for everything else
```

![Secrets from AWS: Terraform generates an ephemeral password and sends it through write-only arguments to an AWS Secrets Manager secret and an SSM SecureString parameter, so the state holds only ARNs and version numbers; Ansible reads the secret and the parameters with lookups at deploy time and writes a root-only environment file without logging it; the server's IAM role may read exactly that secret ARN and parameter path at run time, and is denied everything else; CloudTrail records every read; rotation is a version bump in a reviewed commit](images/0711-secrets.svg)

### Your scenario

> 🎫 **Ticket OB-7111 · from Asha:** "The new shop backend needs a database password, and the status token should stop living in
> our Git repository. I want: no secret in Git or in Terraform state, each server reads only its own secrets, rotation without
> editing files by hand, and a record of who read what."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Choose between Ansible Vault, SSM Parameter Store and Secrets Manager for a given secret
- Create secrets with Terraform using ephemeral resources and write-only arguments, and prove the state holds no value
- Grant a server's IAM role access to exactly one secret ARN and one parameter path
- Read secrets in Ansible with `amazon.aws` lookups, write them with `no_log`, and keep them off screens and logs
- Rotate a secret through a reviewed version bump, and debug an `AccessDenied` caused by a secret's ARN

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0708](../session-44-ansible/0708-ansible-roles.md) | The `hardening` and `nginx` roles in `ob-infra/ansible/roles`; `vault_password_file` in `ansible/ansible.cfg` |
| [0707](../session-44-ansible/0707-ansible-basics.md) | `~/codekerdos/labs/pin-hostkeys.sh` exists; `boto3` is in Ansible's environment |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0711
cat > ~/codekerdos/labs/0711/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0711 — Start here. Checks Terraform, AWS, Ansible (with boto3), the roles and pin-hostkeys.sh; updates ob-infra.
# Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0711"; mkdir -p "$W" && cd "$W"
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
command -v ansible-playbook >/dev/null || { echo "  ✖ Ansible not found → lab 0707, Step 0"; exit 1; }
"$HOME/.local/share/pipx/venvs/ansible/bin/python" -c 'import boto3' 2>/dev/null || { echo "  ✖ boto3 missing in Ansible's environment → pipx inject ansible boto3==1.45.9"; exit 1; }
ok "$(ansible --version | head -1) with boto3"
[ -x "$LABS/pin-hostkeys.sh" ] || { echo "  ✖ pin-hostkeys.sh not found → lab 0707, Step 0"; exit 1; }
[ -d "$INFRA/ansible/roles/nginx" ] || { echo "  ✖ the nginx role isn't in ob-infra → lab 0708"; exit 1; }
ok "pin-hostkeys.sh and the roles"
aws secretsmanager describe-secret --secret-id orbit/dev/shop-db >/dev/null 2>&1 && echo "  ℹ the secret orbit/dev/shop-db already exists (fine if you are repeating the lab)"
mkdir -p "$INFRA/stacks/secrets" "$INFRA/ansible/roles/shop_secrets"/{defaults,tasks,templates,files,meta}
echo "READY — run: source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/stacks/secrets"
START_SH
mv ~/codekerdos/labs/0711/start-lab.sh.tmp ~/codekerdos/labs/0711/start-lab.sh && chmod +x ~/codekerdos/labs/0711/start-lab.sh && ~/codekerdos/labs/0711/start-lab.sh
```

</details>

✅ **Checkpoint:** `ansible [core 2.21.7] with boto3`, `pin-hostkeys.sh and the roles`, `READY`.

---

### ⭐ Step 1 — Secrets Terraform Creates but Never Stores

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/stacks/secrets
cat > versions.tf <<'EOF'
terraform {
  required_version = "~> 1.17.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.75.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.9.1"
    }
  }

  backend "s3" {
    key          = "stacks/secrets/terraform.tfstate"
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
      Lab       = "0711"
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

variable "db_password_version" {
  description = "Bump it to rotate the database password: Terraform generates a new one and stores it in Secrets Manager."
  type        = number
  default     = 1
}

variable "status_token_version" {
  description = "Bump it to rotate the status-page token in Parameter Store."
  type        = number
  default     = 1
}

variable "banner" {
  description = "The shop banner: configuration, not a secret, so a plain String parameter."
  type        = string
  default     = "Monsoon Sale: 20% off everything"
}
EOF
cat > secrets.tf <<'EOF'
# Lab 0711: secrets that Terraform creates but never stores. The ephemeral passwords exist only during the run; the
# write-only arguments (*_wo) send them to AWS; the state keeps just their version numbers.
ephemeral "random_password" "db" {
  length  = 24
  special = false
}

ephemeral "random_password" "status_token" {
  length  = 32
  special = false
}

resource "aws_secretsmanager_secret" "db" {
  name                    = "orbit/dev/shop-db"
  description             = "Shop database credentials (lab 0711)"
  recovery_window_in_days = 0 # labs only: delete at once on destroy. Production: 7–30 days, so a mistake can be undone
}

locals {
  # Ephemeral too, because it uses an ephemeral value: it can feed a write-only argument, never an output or the state.
  db_credentials = {
    username = "shop"
    password = ephemeral.random_password.db.result
    host     = "db.dev.orbit.internal"
    port     = 5432
  }
}

resource "aws_secretsmanager_secret_version" "db" {
  secret_id                = aws_secretsmanager_secret.db.id
  secret_string_wo         = jsonencode(local.db_credentials)
  secret_string_wo_version = var.db_password_version
}

resource "aws_ssm_parameter" "status_token" {
  name             = "/orbit/dev/shop/status-token"
  description      = "Token for the nginx status page (lab 0711)"
  type             = "SecureString" # encrypted with the AWS-managed key aws/ssm
  value_wo         = ephemeral.random_password.status_token.result
  value_wo_version = var.status_token_version
}

resource "aws_ssm_parameter" "banner" {
  name        = "/orbit/dev/shop/banner"
  description = "Shop banner text (lab 0711)"
  type        = "String"
  value       = var.banner
}

# What the web server's own IAM role may read: this secret and this path, nothing else.
data "aws_iam_policy_document" "read_shop_config" {
  statement {
    sid       = "ReadTheShopDbSecret"
    actions   = ["secretsmanager:GetSecretValue", "secretsmanager:DescribeSecret"]
    resources = [aws_secretsmanager_secret.db.arn]
  }

  statement {
    sid     = "ReadTheShopParameters"
    actions = ["ssm:GetParameter", "ssm:GetParameters", "ssm:GetParametersByPath"]
    resources = [
      "arn:aws:ssm:ap-south-1:${data.aws_caller_identity.current.account_id}:parameter/orbit/dev/shop",
      "arn:aws:ssm:ap-south-1:${data.aws_caller_identity.current.account_id}:parameter/orbit/dev/shop/*",
    ]
  }
}

data "aws_caller_identity" "current" {}
EOF
cat > main.tf <<'EOF'
resource "aws_key_pair" "admin" {
  key_name_prefix = "ob-0711-"
  public_key      = var.ssh_public_key
}

module "network" {
  source = "../../modules/network"

  name           = "ob-0711"
  cidr           = "10.71.0.0/16"
  az_count       = 1
  enable_private = false
}

module "web" {
  source = "../../modules/web-server"

  name       = "ob-0711"
  vpc_id     = module.network.vpc_id
  subnet_ids = module.network.public_subnet_ids
  servers = {
    web-a = 0
  }
  key_name          = aws_key_pair.admin.key_name
  admin_cidr        = var.admin_cidr
  extra_policy_json = data.aws_iam_policy_document.read_shop_config.json
}
EOF
cat > outputs.tf <<'EOF'
output "secret_arn" {
  description = "The full ARN: note the random 6-character suffix Secrets Manager adds to the name."
  value       = aws_secretsmanager_secret.db.arn
}

output "web_urls" {
  value = { for name, ip in module.web.public_ips : name => "http://${ip}/" }
}

output "instance_ids" {
  value = module.web.instance_ids
}

output "public_ips" {
  description = "Public IPs by server name (pin-hostkeys.sh reads them)."
  value       = module.web.public_ips
}
EOF
terraform init -backend-config="bucket=$STATE_BUCKET" >/dev/null
terraform apply -auto-approve | tail -1
terraform output secret_arn
```

| Piece | Why |
|---|---|
| `ephemeral "random_password"` | Generated during the run, kept only in memory. It can feed write-only arguments, nothing that is stored |
| `locals { db_credentials = … }` | Uses an ephemeral value, so it's ephemeral too: Terraform refuses to put it in an output or the state |
| `secret_string_wo` + `secret_string_wo_version` | Write-only: sent to AWS, never saved. Terraform only stores the **version number**; bumping it sends a new value |
| `value_wo` on the `SecureString` parameter | The same for Parameter Store; `SecureString` is encrypted with the AWS-managed key `aws/ssm` |
| The banner as a plain `String` | Configuration, not a secret: readable values belong in plain parameters (or in Git) |
| `recovery_window_in_days = 0` | Labs only: delete the secret at once on `destroy`. Production keeps 7–30 days to undo a mistake |
| `read_shop_config` policy | The server's role may read **this** secret's ARN and the `/orbit/dev/shop/*` path, nothing else |

✅ **Checkpoint:** `Apply complete!`; the ARN ends in `secret:orbit/dev/shop-db-` followed by **6 random characters**.

---

### ⭐ Step 2 — Prove Nothing Secret Is in the State

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/stacks/secrets
terraform state list | grep -E 'secret|ssm|random'
terraform state show aws_secretsmanager_secret_version.db | grep -E 'secret_string|version'
terraform state pull | python3 -c 'import json,sys; s=json.load(sys.stdin); print([r["type"] for r in s["resources"] if "random" in r["type"]] or "no random_* resource in the state")'
aws secretsmanager get-secret-value --secret-id orbit/dev/shop-db --query SecretString --output text | python3 -c 'import json,sys; print(sorted(json.load(sys.stdin)))'
aws ssm get-parameter --name /orbit/dev/shop/status-token --query 'Parameter.[Type,Version]' --output text
```

| Output | Meaning |
|---|---|
| `random_password` isn't in `state list` | Ephemeral resources are never recorded. (The classic `resource "random_password"` **is**, with its `result`: anyone who can read the state bucket would see the password) |
| `secret_string = ""` (or `(sensitive value)` empty), `secret_string_wo_version = 1` | The state knows **that** version 1 was written, not **what** |
| `['host', 'password', 'port', 'username']` | AWS has the full secret. We print the **keys** only: never print the value, even in a lab |

✅ **Checkpoint:** `state list` shows the secret, its version, the two parameters and the policy document, but **no** `random_password`;
`no random_* resource in the state`; the four keys; `SecureString  1`.

---

### ⭐ Step 3 — Ansible Reads the Secrets; the Server Reads Its Own

The `shop_secrets` role writes the database credentials to a root-only file. A new playbook takes the status token and the banner
from Parameter Store instead of the vault:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
cat > roles/shop_secrets/defaults/main.yml <<'EOF'
---
shop_secrets_db_secret: orbit/dev/shop-db # the secret's name in Secrets Manager
shop_secrets_region: ap-south-1
shop_secrets_env_file: /etc/orbit/shop.env
EOF
cat > roles/shop_secrets/meta/main.yml <<'EOF'
---
galaxy_info:
  author: orbit-bazaar
  description: Writes the shop's database credentials from AWS Secrets Manager to a root-only file, and a self-check
  license: MIT
  min_ansible_version: "2.21"
  platforms:
    - name: Ubuntu
      versions:
        - noble
dependencies: []
EOF
cat > roles/shop_secrets/tasks/main.yml <<'EOF'
---
- name: Read the database secret (on the control node, with your AWS session; never printed)
  ansible.builtin.set_fact:
    shop_secrets_db: "{{ lookup('amazon.aws.secretsmanager_secret', shop_secrets_db_secret, region=shop_secrets_region) | from_json }}"
  no_log: true
  tags: [secrets]

- name: A folder for the shop's configuration
  ansible.builtin.file:
    path: "{{ shop_secrets_env_file | dirname }}"
    state: directory
    owner: root
    group: root
    mode: "0755"
  tags: [secrets]

- name: The app's environment file, readable by root only
  ansible.builtin.template:
    src: shop.env.j2
    dest: "{{ shop_secrets_env_file }}"
    owner: root
    group: root
    mode: "0600"
  no_log: true
  tags: [secrets]

- name: Install the AWS SDK for Python (the server can read its own secret at run time)
  ansible.builtin.apt:
    name: python3-boto3
    state: present
    update_cache: true
    cache_valid_time: 3600
  tags: [packages]

- name: A check the app team can run on the server
  ansible.builtin.copy:
    src: orbit-config-check.py
    dest: /usr/local/bin/orbit-config-check
    owner: root
    group: root
    mode: "0755"
  tags: [secrets]
EOF
cat > roles/shop_secrets/templates/shop.env.j2 <<'EOF'
# {{ ansible_managed }}
# Read by the shop app at start. Root only (0600). The values come from AWS Secrets Manager: never print, copy or commit this file.
SHOP_DB_HOST={{ shop_secrets_db.host }}
SHOP_DB_PORT={{ shop_secrets_db.port }}
SHOP_DB_USER={{ shop_secrets_db.username }}
SHOP_DB_PASSWORD={{ shop_secrets_db.password }}
EOF
cat > roles/shop_secrets/files/orbit-config-check.py <<'EOF'
#!/usr/bin/env python3
"""Can this server read its own configuration with its IAM role? Prints names, results and versions, never values (lab 0711)."""
import sys

import boto3
import botocore.exceptions

REGION = "ap-south-1"
secrets = boto3.client("secretsmanager", region_name=REGION)
ssm = boto3.client("ssm", region_name=REGION)
failures = 0


def check(label, read, should_work=True):
    """Run one read; report readable/denied and whether that is what the policy intends."""
    global failures
    try:
        detail, result = read(), "readable"
    except botocore.exceptions.ClientError as e:
        detail = e.response["Error"]["Code"]
        result = "denied" if "AccessDenied" in detail else "error"
    good = (result == "readable") if should_work else (result == "denied")
    failures += 0 if good else 1
    print("%s %s: %s (%s)" % ("✔" if good else "✖", label, result, detail))


check("secret orbit/dev/shop-db",
      lambda: "version " + secrets.get_secret_value(SecretId="orbit/dev/shop-db")["VersionId"][:8])
check("parameter /orbit/dev/shop/status-token",
      lambda: "version %d" % ssm.get_parameter(Name="/orbit/dev/shop/status-token", WithDecryption=True)["Parameter"]["Version"])
check("parameter /orbit/prod/shop/status-token, which must be denied",
      lambda: ssm.get_parameter(Name="/orbit/prod/shop/status-token")["Parameter"]["Name"], should_work=False)
sys.exit(1 if failures else 0)
EOF
cat > secrets.yml <<'EOF'
---
# Lab 0711: the same web roles, but the status token and the banner come from SSM Parameter Store and the database
# credentials from Secrets Manager. Play vars beat group_vars, so these replace the Ansible Vault token for this server.
- name: Configure the lab 0711 server with configuration and secrets from AWS
  hosts: lab_0711
  become: true
  vars:
    nginx_status_token: "{{ lookup('amazon.aws.ssm_parameter', '/orbit/dev/shop/status-token', region='ap-south-1') }}"
    nginx_banner: "{{ lookup('amazon.aws.ssm_parameter', '/orbit/dev/shop/banner', region='ap-south-1') }}"
  roles:
    - role: hardening
      tags: [hardening]
    - role: nginx
      tags: [nginx]
    - role: shop_secrets
      tags: [secrets]
EOF
ansible-lint roles/shop_secrets secrets.yml
~/codekerdos/labs/pin-hostkeys.sh ../stacks/secrets
ansible-inventory --graph lab_0711
ansible-playbook secrets.yml | grep -E 'TASK \[shop_secrets|changed:|^PLAY RECAP' -A1 | grep -vE '^--$' | head -20
```

Now check the result **without** printing a secret:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
ansible lab_0711 -b -m ansible.builtin.stat -a path=/etc/orbit/shop.env | grep -E '"mode"|"pw_name"'
ansible lab_0711 -b -m ansible.builtin.command -a 'grep -c ^SHOP_DB_ /etc/orbit/shop.env'
ansible lab_0711 -m ansible.builtin.command -a orbit-config-check | tee ~/codekerdos/labs/0711/config-check.txt
IP=$(terraform -chdir=../stacks/secrets output -json public_ips | python3 -c 'import json,sys; print(json.load(sys.stdin)["web-a"])')
TOKEN=$(aws ssm get-parameter --name /orbit/dev/shop/status-token --with-decryption --query Parameter.Value --output text)
curl -s -o /dev/null -w 'status page with the token: %{http_code}\n' -H "X-Status-Token: $TOKEN" "http://$IP/status"; unset TOKEN
curl -s -o /dev/null -w 'status page without it: %{http_code}\n' "http://$IP/status"
curl -fsS "http://$IP/" | grep -o 'Monsoon[^<]*'
```

| Pattern | Where the secret travels | Use it for |
|---|---|---|
| **Deploy time**: Ansible `lookup(...)` | AWS → your laptop (or the CI runner), in memory → the server's file (`0600`, `no_log`) | Apps that read config files; values that change rarely |
| **Run time**: the app asks AWS itself (`orbit-config-check` shows how) | AWS → the server, with **its own** role; no copy on your laptop or in a file | Rotated credentials; the more copies, the more leaks |

| Detail | Why |
|---|---|
| Play `vars:` with `lookup('amazon.aws.ssm_parameter', …)` | Play vars beat `group_vars`, so this server's token comes from AWS, not from the vault. Lookups run on the **control node**, with your AWS session |
| `no_log: true` on the lookup and the template | The values never appear in Ansible's output, in CI logs or in `-v` runs |
| `\| from_json` | Secrets Manager stores one JSON string; it becomes a dictionary (`shop_secrets_db.password`) |
| `X-Status-Token` read into a variable, used, `unset` | Even in a lab, the token goes from AWS to `curl` without being shown or stored in a file |

✅ **Checkpoint:** `ansible-lint` passes; one `✔ web-a … pinned` line; `@lab_0711` lists `ob-0711-web-a`; the play recap shows
`changed=` and `failed=0`; `"mode": "0600"` and `"pw_name": "root"`; `4`; `config-check.txt` has three `✔` lines (secret and parameter
`readable`, `/orbit/prod/…` `denied (AccessDeniedException)`); `status page with the token: 200`, `without it: 403`; the banner.

---

### ⭐ Step 4 — Rotate Through a Reviewed Commit

Rotation is a version bump, written down, so the next `apply` doesn't undo it:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/stacks/secrets
printf 'db_password_version  = 2 # OB-7112: rotated after the contractor left\nstatus_token_version = 1\n' > terraform.tfvars
terraform apply -auto-approve | grep -E 'will be updated|update|complete'
aws secretsmanager list-secret-version-ids --secret-id orbit/dev/shop-db --query 'Versions[].[VersionId,join(`,`,VersionStages)]' --output text
cd ../../ansible
ansible-playbook secrets.yml --tags secrets | grep -E 'shop.env|PLAY RECAP' -A1 | grep -E 'changed|ok=' | head -3
ansible lab_0711 -m ansible.builtin.command -a orbit-config-check | grep shop-db
cd ~/codekerdos/labs/ob-infra && git add stacks/secrets ansible/secrets.yml ansible/roles/shop_secrets && git commit -m "OB-7111: shop secrets in AWS (write-only Terraform, Ansible lookups); OB-7112: rotate the DB password" && git push
```

| Detail | Why |
|---|---|
| `terraform.tfvars` in Git with the version numbers | Versions aren't secret. A version passed with `-var` once would be **reverted** (and rotated again!) by the next plain `apply` |
| Two versions, `AWSCURRENT` and `AWSPREVIOUS` | Apps can fall back for a moment while every server picks up the new password |
| `--tags secrets` | Only the secret tasks run: `shop.env` changes on the server, nothing else |

✅ **Checkpoint:** `aws_secretsmanager_secret_version.db will be updated in-place` (`secret_string_wo_version: 1 -> 2`); two version IDs,
one `AWSCURRENT`, one `AWSPREVIOUS`; the play shows `changed: [ob-0711-web-a]` for the env file; `orbit-config-check` shows a **new**
version prefix; the push succeeds and `git show --stat HEAD` lists no file with a secret value.

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 5 — Who Read the Secret?  ·  *stretch*

CloudTrail records every `GetSecretValue`, with who and from where (events appear 5–15 minutes after the call):

```bash
source ~/codekerdos/labs/tf-env.sh
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=GetSecretValue --max-results 10 \
  --query 'Events[].[EventTime,Username]' --output text | tee ~/codekerdos/labs/0711/who-read.txt
```

✅ **Checkpoint:** lines with your SSO user (Ansible's lookups, your `get-secret-value`) and with the instance ID as the user name
(the server's role, from `orbit-config-check`). Ansible Vault can't tell you any of this.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "AccessDenied, but the Policy Names the Secret"  ·  ~10 min

> 🎫 **Incident OB-7113 · from Ravi:** "I tidied the policy: instead of a reference, it now spells out the secret's ARN, so it's
> readable in reviews. Since then the backend can't read its password: `AccessDeniedException`. The policy clearly says
> `secret:orbit/dev/shop-db`!"

Create the problem (Ravi's change), then check from the server:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/stacks/secrets
python3 - <<'PY'
import pathlib
p = pathlib.Path("secrets.tf"); t = p.read_text()
t = t.replace("resources = [aws_secretsmanager_secret.db.arn]",
              'resources = ["arn:aws:secretsmanager:ap-south-1:${data.aws_caller_identity.current.account_id}:secret:orbit/dev/shop-db"]')
p.write_text(t)
PY
terraform apply -auto-approve | tail -1
sleep 10 && cd ../../ansible && ansible lab_0711 -m ansible.builtin.command -a orbit-config-check
```

1. Which check fails, and which doesn't?
2. The policy's ARN and the secret's name match. Why is the request denied?
3. Fix it the robust way, prove it, and say what else would have worked.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `✖ secret orbit/dev/shop-db: denied (AccessDeniedException)`; the parameter checks still pass (their path didn't change), so the
   role, the network and the instance profile are fine: only the secret's `Resource` is wrong.
2. A secret's ARN isn't `…:secret:<name>`: Secrets Manager appends a **hyphen and 6 random characters**
   (`…:secret:orbit/dev/shop-db-AbC123`, see `terraform output secret_arn`). The policy names an ARN that doesn't exist, so nothing
   matches and the default deny applies. (The random suffix exists so a deleted-and-recreated secret with the same name doesn't
   inherit old permissions.)
3. Reference the resource, so Terraform fills in the real ARN:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/stacks/secrets
git checkout secrets.tf && grep -n 'resources = \[aws_secretsmanager_secret.db.arn\]' secrets.tf
terraform apply -auto-approve | tail -1
sleep 10 && cd ../../ansible && ansible lab_0711 -m ansible.builtin.command -a orbit-config-check
```

   `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` and three `✔` again. Also possible: `…:secret:orbit/dev/shop-db-??????`
   (exactly six characters; never `*`, which would also match `shop-db-old` or `shop-db-admin`).

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0711/incident.md <<'EOF'
Symptom: <which check failed, with which error>
Cause:   <what the policy's ARN was, and what the real ARN looks like>
Fix:     <the change, the proof, and the alternative>
EOF
vim ~/codekerdos/labs/0711/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0711/incident.md <<'EOF'
Symptom: orbit-config-check on the server: secret orbit/dev/shop-db denied (AccessDeniedException); the parameter checks still passed
Cause:   the policy spelled out arn:...:secret:orbit/dev/shop-db, but Secrets Manager ARNs end with a hyphen and 6 random characters (shop-db-XXXXXX), so the Resource matched nothing
Fix:     reference aws_secretsmanager_secret.db.arn again (git checkout secrets.tf, terraform apply); three checks pass; alternative: shop-db-?????? (six characters), never shop-db*
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0711/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Databases on RDS can manage their own master password in Secrets Manager (`manage_master_user_password = true`) with automatic
  rotation: no human ever sees it.
- Apps read secrets at run time with the SDK and a cache (or the Secrets Manager agent / Lambda extension), so rotation needs no
  redeploy; Kubernetes uses the External Secrets Operator (Phase 8, lab 0814) for the same.
- Customer-managed KMS keys add a second permission check (`kms:Decrypt`) and key policies per team or environment; resource
  policies share secrets across accounts.
- CI/CD reads secrets with OIDC roles, masks them in logs, and never echoes them; secret scanning (Phase 4, push protection) catches
  the ones that slip into Git.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Run it **before** the cleanup.

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0711
cat > ~/codekerdos/labs/0711/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0711 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0711/verify-result.txt for submission.
# Read-only: it reads your Terraform state, your AWS account, your servers' web pages and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0711; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
RP="$GHUSER/ob-infra"
S=$(st stacks/secrets/terraform.tfstate)
c_secret()  { a secretsmanager describe-secret --secret-id orbit/dev/shop-db --query ARN --output text | grep -qE ':secret:orbit/dev/shop-db-[A-Za-z0-9]{6}$' \
              && [ "$(a secretsmanager list-secret-version-ids --secret-id orbit/dev/shop-db --query 'length(Versions)' --output text)" -ge 2 ]; }
c_params()  { [ "$(a ssm get-parameter --name /orbit/dev/shop/status-token --query Parameter.Type --output text)" = SecureString ] \
              && [ "$(a ssm get-parameter --name /orbit/dev/shop/banner --query Parameter.Type --output text)" = String ]; }
c_state()   { printf '%s' "$S" | pj 'not [r for r in d["resources"] if r["type"].startswith("random_")] and all(i["attributes"].get("secret_string") in ("", None) and i["attributes"].get("secret_string_wo_version",0) >= 2 for r in d["resources"] if r["type"]=="aws_secretsmanager_secret_version" for i in r["instances"])' | grep -qx True; }
c_wo()      { T=$(raw "$RP" stacks/secrets/secrets.tf); printf '%s' "$T" | grep -q 'ephemeral "random_password" "db"' && printf '%s' "$T" | grep -q 'secret_string_wo ' \
              && printf '%s' "$T" | grep -q 'value_wo ' && printf '%s' "$T" | grep -q 'resources = \[aws_secretsmanager_secret.db.arn\]'; }
c_tfvars()  { raw "$RP" stacks/secrets/terraform.tfvars | grep -qE '^db_password_version += 2'; }
c_role()    { R=$(raw "$RP" ansible/roles/shop_secrets/tasks/main.yml); printf '%s' "$R" | grep -q "amazon.aws.secretsmanager_secret" && [ "$(printf '%s' "$R" | grep -c 'no_log: true')" -ge 2 ] \
              && raw "$RP" ansible/secrets.yml | grep -q "amazon.aws.ssm_parameter"; }
c_check()   { [ "$(grep -c '^ *✔\|✔ ' "$DIR/config-check.txt")" -ge 3 ] && grep -q 'denied (AccessDenied' "$DIR/config-check.txt" && ! grep -q '✖' "$DIR/config-check.txt"; }
c_status()  { U=$(printf '%s' "$S" | pj 'd["outputs"]["web_urls"]["value"]["web-a"]'); [ "$(curl -s -o /dev/null -w '%{http_code}' --max-time 8 "${U}status")" = 403 ] && web "$U" | grep -q 'Monsoon'; }
c_incident(){ incident "$DIR/incident.md" && grep -qiE 'suffix|random|6|six' "$DIR/incident.md"; }
c_who()     { grep -qE 'i-[0-9a-f]{8,}' "$DIR/who-read.txt"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · AWS …${ACCOUNT: -4} · Terraform $(terraform version 2>/dev/null | head -1 | cut -d' ' -f2)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Secret with its real ARN, rotated (2+ versions)"     "Steps 1 and 4" c_secret
check 5  core    "SecureString token and String banner"                "Step 1" c_params
check 20 core    "State: no random_*, no secret value, version 2"      "Steps 1, 2 and 4" c_state
check 10 core    "Code: ephemeral, write-only, policy by reference"    "Step 1 (and the Fix-it, restored)" c_wo
check 5  core    "Rotation version committed in terraform.tfvars"      "Step 4" c_tfvars
check 10 core    "Role and playbook: lookups with no_log"              "Step 3" c_role
check 15 core    "config-check.txt: 2 readable, prod denied"           "Step 3: orbit-config-check | tee" c_check
check 15 core    "Server: status page 403 without token; banner from SSM" "Step 3" c_status
check 10 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 10 stretch "who-read.txt: the server's own read in CloudTrail"   "Step 5 (wait 15 minutes)" c_who
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0711/verify.sh.tmp ~/codekerdos/labs/0711/verify.sh && chmod +x ~/codekerdos/labs/0711/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0711/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0711/verify.sh
```

| Check | Points |
|---|---|
| Secret, parameters, rotation | 15 |
| Nothing secret in state; write-only code; versions in Git | 35 |
| Ansible lookups; the server reads only what it may | 40 |
| `incident.md` | 10 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0711/verify-result.txt` and `config-check.txt`
2. `incident.md` from `~/codekerdos/labs/0711`
3. The link to `stacks/secrets/secrets.tf` in your `ob-infra` repository. **Never** submit, paste or screenshot a secret value, the
   status token, `shop.env` or the output of `get-secret-value`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Unsupported block type "ephemeral"` or `unsupported argument secret_string_wo` | Terraform older than 1.11 or AWS provider older than 6.x | `terraform version` must say 1.17.3; `terraform init -upgrade` |
| `InvalidRequestException: You can't create this secret because a secret with this name is already scheduled for deletion` | An earlier run deleted it with a recovery window | `aws secretsmanager delete-secret --secret-id orbit/dev/shop-db --force-delete-without-recovery`, wait a minute, apply again |
| Ansible: `Failed to import the required Python library (botocore or boto3)` | boto3 not in Ansible's environment | `pipx inject ansible boto3==1.45.9` |
| Ansible lookup: `ExpiredTokenException` | Your SSO session ended | `aws login --remote`, `source ~/codekerdos/labs/tf-env.sh` |
| `Host key verification failed` | The server is new since you pinned | `~/codekerdos/labs/pin-hostkeys.sh ../stacks/secrets` |
| `orbit-config-check: command not found` | The role's last task didn't run | `ansible-playbook secrets.yml --tags secrets` |
| A secret value appears in your terminal | A task without `no_log`, or `-v` with a `debug` task | Remove the output from the scroll-back, rotate the secret (Step 4), add `no_log: true` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. Then destroy everything (the secret goes at once: `recovery_window_in_days = 0`):

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/stacks/secrets
terraform destroy -auto-approve | tail -1
aws secretsmanager describe-secret --secret-id orbit/dev/shop-db 2>&1 | grep -c ResourceNotFoundException
aws ssm get-parameters-by-path --path /orbit/dev/shop --query 'length(Parameters)'
```

`Destroy complete!`, `1` and `0`. The role and the playbook stay in Git.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Secrets live in a secret store (Parameter Store `SecureString`, Secrets Manager), not in Git, state, images, user data or logs.
- Terraform creates secrets without storing them: `ephemeral` resources + write-only `*_wo` arguments; rotate by bumping the
  committed `*_wo_version`.
- Least privilege per server: the exact secret ARN (referenced, because of the random suffix) and one parameter path.
- Ansible reads with `amazon.aws` lookups and `no_log: true`; apps can also read at run time with their own role.
- CloudTrail answers "who read it?"; versions with `AWSCURRENT`/`AWSPREVIOUS` make rotation safe.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Automatic rotation with a Lambda function, and RDS-managed master passwords
- Customer-managed KMS keys and resource policies for cross-account access
- HashiCorp Vault and dynamic secrets (Phase 8, lab 0814 runs Vault with the External Secrets Operator)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Terraform: ephemeral values and write-only arguments](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/write-only) · [`aws_secretsmanager_secret_version`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/secretsmanager_secret_version) · [`aws_ssm_parameter`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ssm_parameter)
- [AWS Secrets Manager: ARNs and IAM](https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access.html) · [Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [`amazon.aws.secretsmanager_secret` lookup](https://docs.ansible.com/ansible/latest/collections/amazon/aws/secretsmanager_secret_lookup.html) · [`amazon.aws.ssm_parameter` lookup](https://docs.ansible.com/ansible/latest/collections/amazon/aws/ssm_parameter_lookup.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0712 — Testing Roles With Molecule: Converge, Idempotence, Verify, in CI](0712-molecule-role-tests.md)
