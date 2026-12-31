# 0701 — Your First Infrastructure as Code

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 7 · Infrastructure as Code | 41 · Terraform Fundamentals | ⭐ Core 45 min · 🚀 Stretch 10 min | 🟢 Under ₹1: an S3 bucket and an IAM role, destroyed at the end | Terraform 1.17.3, AWS provider 6.75, AWS CLI, `gh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In Phase 3 you built AWS by clicking and by typing CLI commands. That works once. It doesn't tell anyone **what** exists, **why**,
or **how to build it again**, and nobody reviews a click. **Infrastructure as Code (IaC)** means the infrastructure is described
in text files, kept in Git, reviewed in pull requests and applied by a tool.

**Terraform** is the most widely used IaC tool. You write **what you want** in HCL (HashiCorp Configuration Language); Terraform
works out **what to change** and does it through the cloud's API.

| Word | What it is | In this lab |
|---|---|---|
| **Provider** | A plugin that talks to one API (AWS, GitHub, Kubernetes…), downloaded by `terraform init` | `hashicorp/aws` 6.75 |
| **Resource** | One thing Terraform creates and owns | `aws_s3_bucket.assets`, `aws_iam_role.assets_reader` |
| **Data source** | Something Terraform **reads** but doesn't own | `data.aws_caller_identity.current` (your account ID) |
| **Variable** | An input, with a type, a default and validation rules | `environment`, `owner` |
| **Local** | A named expression inside the configuration | `local.bucket_name` |
| **Output** | A value printed after apply, and readable by scripts and other configurations | `bucket_name` |
| **State** | Terraform's record of what it created: the map from `aws_s3_bucket.assets` to the real bucket | `terraform.tfstate` (lab 0702 moves it to S3) |
| **Plan** | The difference between your files, the state and reality, shown **before** anything changes | `+ create`, `~ update`, `-/+ replace`, `- destroy` |
| **Lock file** | `.terraform.lock.hcl`: the exact provider version **and its checksums**, committed to Git | Step 1 |

```text
 *.tf files (what you want) ──┐
                              ├─► terraform plan ──► "+ 5 to add" ──► you read it ──► terraform apply ──► AWS API
 terraform.tfstate (what      │        ▲                                                  │
   Terraform created) ────────┘        └──── refresh: what really exists now ◄────────────┘   state updated
```

> 💡 **Analogy:** the `.tf` files are an **architect's drawing**; the state is the **site register** ("wall 3 = the brick wall on
> the north side"); `plan` is the foreman comparing the drawing with the site and listing the work before anyone touches a brick.

![Terraform's workflow: you write .tf files and run init (downloads the provider, writes the lock file), plan (compares files, state and the real AWS account and shows + create, ~ update, -/+ replace, - destroy) and apply (calls the AWS API and records what it created in the state)](images/0701-first-iac.svg)

### Why the versions are pinned and checked

On 5 December 2026 HashiCorp found an attacker in its build (CI) systems: bulletin **HCSEC-2026-64**. HashiCorp checked its
releases and reported them authentic, and advised users to **commit the lock file**, **pause automatic upgrades** and download only
from `releases.hashicorp.com` and the Terraform Registry. That's exactly what this lab does: Terraform **1.17.3** (released
2 December, before the incident) is checked against HashiCorp's **signed** checksums, and the AWS provider is pinned by the lock file.

### Your scenario

> 🎫 **Ticket OB-7011 · from Meera:** "The marketing team needs a private bucket for product images, versioned and encrypted, and a
> role our web servers will use to read it. No more clicking: I want it in code, in Git, reviewed."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Install Terraform and verify the download with HashiCorp's signed checksums
- Pin Terraform and the AWS provider, and explain what the lock file protects
- Write providers, resources, data sources, variables (with validation), locals and outputs
- Read a plan: `+`, `~`, `-/+` and `-`, and know which changes destroy data
- Apply from a saved plan, read outputs, and destroy everything when done
- Rename a resource safely with a `moved` block

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| AWS CLI signed in (lab 0301) | `aws sts get-caller-identity` shows your account |
| GitHub CLI signed in (lab 0403) | `gh auth status` |
| `unzip`, `gpg`, `curl`, `git`, `python3` | `sudo apt install -y unzip gnupg curl git python3` (🍎 `brew install gnupg`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

The block installs **Terraform 1.17.3** into `~/.local/bin` (after checking HashiCorp's signature), creates an SSH key for Phase 7,
writes `~/codekerdos/labs/tf-env.sh` and creates your public repository **`ob-infra`**.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0701
cat > ~/codekerdos/labs/0701/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0701 — Start here. Installs Terraform 1.17.3 (signature-checked), writes tf-env.sh, creates the ob-infra repository.
# Safe to run again.
set -euo pipefail
LABS="$HOME/codekerdos/labs"; W="$LABS/0701"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
for c in unzip gpg curl git python3; do command -v "$c" >/dev/null || { echo "  ✖ $c missing → sudo apt install -y unzip gnupg curl git python3"; exit 1; }; done
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "AWS CLI signed in: account …${ACCOUNT: -4}, region $AWS_REGION"

# ── Terraform 1.17.3, verified with HashiCorp's signed SHA256SUMS
TFV=1.17.3
OS=$(uname -s | tr '[:upper:]' '[:lower:]'); case "$(uname -m)" in x86_64|amd64) ARCH=amd64 ;; arm64|aarch64) ARCH=arm64 ;; *) echo "  ✖ unsupported CPU $(uname -m)"; exit 1 ;; esac
mkdir -p "$HOME/.local/bin"
if [ "$("$HOME/.local/bin/terraform" version 2>/dev/null | head -1)" = "Terraform v$TFV" ]; then ok "Terraform v$TFV already installed"
else
  T=$(mktemp -d); B="https://releases.hashicorp.com/terraform/$TFV"; Z="terraform_${TFV}_${OS}_${ARCH}.zip"
  curl -fsSLo "$T/$Z" "$B/$Z"
  curl -fsSLo "$T/SHA256SUMS" "$B/terraform_${TFV}_SHA256SUMS"
  curl -fsSLo "$T/SHA256SUMS.sig" "$B/terraform_${TFV}_SHA256SUMS.72D7468F.sig"
  curl -fsSLo "$T/hashicorp.asc" https://www.hashicorp.com/.well-known/pgp-key.txt
  mkdir -m 700 "$T/gnupg"
  gpg --homedir "$T/gnupg" --quiet --import "$T/hashicorp.asc" 2>/dev/null
  FPR=$(gpg --homedir "$T/gnupg" --with-colons --fingerprint 2>/dev/null | awk -F: '/^fpr/ {print $10; exit}')
  [ "$FPR" = "C874011F0AB405110D02105534365D9472D7468F" ] || { echo "  ✖ unexpected HashiCorp key fingerprint: $FPR"; exit 1; }
  gpg --homedir "$T/gnupg" --verify "$T/SHA256SUMS.sig" "$T/SHA256SUMS" 2>/dev/null || { echo "  ✖ SHA256SUMS signature is NOT valid: stop and tell the trainer"; exit 1; }
  ok "SHA256SUMS signed by HashiCorp (key …72D7468F)"
  EXP=$(grep " $Z\$" "$T/SHA256SUMS" | cut -d' ' -f1)
  GOT=$( (sha256sum "$T/$Z" 2>/dev/null || shasum -a 256 "$T/$Z") | cut -d' ' -f1)
  [ -n "$EXP" ] && [ "$EXP" = "$GOT" ] || { echo "  ✖ checksum mismatch for $Z: stop and tell the trainer"; exit 1; }
  ok "$Z checksum matches"
  unzip -oq "$T/$Z" terraform -d "$HOME/.local/bin" && chmod 0755 "$HOME/.local/bin/terraform"
  rm -rf "$T"
  ok "installed $("$HOME/.local/bin/terraform" version | head -1) in ~/.local/bin"
fi
case ":$PATH:" in *":$HOME/.local/bin:"*) ;; *) grep -q 'HOME/.local/bin' "$HOME/.bashrc" 2>/dev/null || echo 'export PATH="$HOME/.local/bin:$PATH"' >> "$HOME/.bashrc"; echo "  ⚠ open a new terminal (or: export PATH=\"\$HOME/.local/bin:\$PATH\") so 'terraform' is found" ;; esac

# ── An SSH key for the Phase 7 servers (never leaves this machine; only the .pub goes to AWS)
if [ -f "$HOME/.ssh/ob-iac" ]; then ok "SSH key ~/.ssh/ob-iac exists"
else mkdir -p -m 700 "$HOME/.ssh"; ssh-keygen -q -t ed25519 -N '' -C "ob-iac-$GHUSER" -f "$HOME/.ssh/ob-iac"; ok "created SSH key ~/.ssh/ob-iac"; fi
chmod 600 "$HOME/.ssh/ob-iac"

# ── tf-env.sh: source it in every Phase 7 terminal
cat > "$LABS/tf-env.sh" <<'ENV'
# Phase 7 · source me in every terminal:  source ~/codekerdos/labs/tf-env.sh
# Temporary AWS credentials (from your SSO sign-in) and Terraform variables. No keys or secrets are stored in this file.
export AWS_REGION=ap-south-1 AWS_DEFAULT_REGION=ap-south-1 AWS_PAGER=""
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN AWS_CREDENTIAL_EXPIRATION
if ! aws sts get-caller-identity >/dev/null 2>&1; then
  echo "✖ The AWS CLI isn't signed in: run  aws login --remote  and source this file again"; return 1 2>/dev/null || exit 1
fi
eval "$(aws configure export-credentials --format env)"
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
export ACCOUNT STATE_BUCKET="ob-tfstate-$ACCOUNT-ap-south-1"
export TF_VAR_owner="$(gh api user --jq .login)"
export TF_VAR_admin_cidr="$(curl -fsS --max-time 10 https://checkip.amazonaws.com | tr -d '[:space:]')/32"
export TF_VAR_ssh_public_key="$(cat "$HOME/.ssh/ob-iac.pub")"
echo "✔ AWS …${ACCOUNT: -4} · credentials valid until ${AWS_CREDENTIAL_EXPIRATION:-the end of your SSO session} · admin IP $TF_VAR_admin_cidr"
ENV
chmod 600 "$LABS/tf-env.sh"
ok "tf-env.sh written"

# ── Your infrastructure repository (public: never put state, keys or IPs in it)
INFRA="$LABS/ob-infra"
if gh repo view "$GHUSER/ob-infra" >/dev/null 2>&1; then
  [ -d "$INFRA/.git" ] || gh repo clone "$GHUSER/ob-infra" "$INFRA" -- -q
  ok "repository $GHUSER/ob-infra exists"
else
  mkdir -p "$INFRA" && cd "$INFRA" && git init -q -b main
  cat > .gitignore <<'EOF'
# Terraform: never commit state, plans or provider binaries
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
tfplan
crash.log
crash.*.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
# Local-only variable files (your IP, keys)
*.auto.tfvars
local.tfvars
# Ansible
*.retry
ansible/inventory/static.ini
# Never commit these
secrets/
backups/
.vault-pass*
EOF
  printf '1.17.3\n' > .terraform-version
  cat > README.md <<'EOF'
# ob-infra — Orbit Bazaar infrastructure as code

Terraform and Ansible for Orbit Bazaar, built in Phase 7 of the CodeKerdos DevOps program.

| Folder | What it is | Lab |
|---|---|---|
| `labs/0701` | First configuration: an S3 bucket and an IAM role | 0701 |
| `bootstrap/` | The state bucket (and, from 0706, the GitHub OIDC roles; from 0710, the image build role) | 0702, 0706, 0710 |
| `labs/0702` | Remote state, import and drift | 0702 |
| `modules/network`, `modules/web-server` | Reusable modules: VPC and subnets; EC2 web servers | 0703 |
| `stacks/` | Small configurations that use the modules | 0703, 0704, 0707, 0709–0711 |
| `envs/dev`, `envs/prod` | One folder per environment, same modules, different `.tfvars` | 0704 |
| `.github/workflows/terraform.yml` | Plan on pull requests, apply after approval, nightly drift check | 0706 |
| `packer/`, `.github/workflows/packer.yml` | The golden web image, and its pipeline (build, publish, prune) | 0709, 0710 |
| `.github/workflows/ansible.yml` | ansible-lint and Molecule for every role | 0712 |
| `ansible/` | Inventory, roles (`nginx`, `hardening`, `shop_secrets`, `shop_content`) with Molecule tests, and playbooks | 0707, 0708, 0711, 0712, MP6 |
| `envs/mp6` | Mini Project 6 | 0714 |

Rules: no state files, plans, keys or IP addresses in Git (see `.gitignore`). Credentials come from `tf-env.sh`
(temporary SSO credentials) or, in the pipeline, from GitHub's OIDC token. Every resource is tagged
`Project=orbit-bazaar`, `ManagedBy=terraform`.
EOF
  git add -A && git commit -qm "OB-7011: start ob-infra (gitignore, Terraform version)"
  gh repo create "$GHUSER/ob-infra" --public --description "Orbit Bazaar infrastructure as code (CodeKerdos Phase 7)" --source "$INFRA" --push >/dev/null
  ok "created and pushed https://github.com/$GHUSER/ob-infra"
fi
mkdir -p "$INFRA/labs/0701"
echo "READY — run: source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0701"
START_SH
mv ~/codekerdos/labs/0701/start-lab.sh.tmp ~/codekerdos/labs/0701/start-lab.sh && chmod +x ~/codekerdos/labs/0701/start-lab.sh && ~/codekerdos/labs/0701/start-lab.sh
```

</details>

✅ **Checkpoint:** `SHA256SUMS signed by HashiCorp (key …72D7468F)`, `… checksum matches`, `installed Terraform v1.17.3`, `tf-env.sh
written`, `created and pushed https://github.com/<you>/ob-infra`, then `READY`. Open a **new terminal** if it printed the PATH warning.

> 🔁 **New terminal?** Always start with `source ~/codekerdos/labs/tf-env.sh`. It prints how long your temporary credentials last;
> when they expire (`ExpiredToken`), sign in again (`aws login --remote`) and source it again.

**🔍 What the start block did, and why:**

| Part | Why |
|---|---|
| `SHA256SUMS` + `.72D7468F.sig` + HashiCorp's public key | The signature proves HashiCorp published that list of checksums; the checksum proves your zip is the one in the list. A tampered mirror or a man in the middle fails one of the two |
| Fingerprint `C874 011F … 72D7 468F` | Importing "a key from the internet" isn't enough: the script checks it is **HashiCorp's** key before trusting it |
| `tf-env.sh` | `aws configure export-credentials` turns your SSO sign-in into **temporary** environment variables that Terraform's AWS provider reads. No access keys, ever |
| `TF_VAR_owner`, `TF_VAR_admin_cidr`, `TF_VAR_ssh_public_key` | Any `TF_VAR_<name>` variable fills the Terraform variable `<name>`: your GitHub name, your IP as a `/32`, your public key. They stay out of Git |
| `.gitignore` | State files hold resource IDs and sometimes secrets; plans and `.terraform/` hold binaries. None of it belongs in Git |

---

### ⭐ Step 1 — Pin Terraform and the Provider

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0701
terraform version
cat > versions.tf <<'EOF'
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
  region = var.region

  default_tags {
    tags = {
      Project   = "orbit-bazaar"
      Owner     = var.owner
      ManagedBy = "terraform"
      Lab       = "0701"
    }
  }
}
EOF
cat > variables.tf <<'EOF'
variable "region" {
  description = "AWS Region for every resource in this configuration."
  type        = string
  default     = "ap-south-1"
}

variable "owner" {
  description = "Your GitHub username, used in tags (tf-env.sh sets TF_VAR_owner)."
  type        = string

  validation {
    condition     = can(regex("^[A-Za-z0-9-]{1,39}$", var.owner))
    error_message = "owner must be a GitHub username: letters, digits and dashes, at most 39 characters."
  }
}

variable "environment" {
  description = "Which environment these resources belong to."
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "prod"], var.environment)
    error_message = "environment must be \"dev\" or \"prod\"."
  }
}
EOF
terraform init
cat .terraform.lock.hcl
terraform providers
```

| Line | What it does |
|---|---|
| `required_version = "~> 1.17.0"` | Only Terraform 1.17.x may run this configuration (`~>` allows the **last** number to grow) |
| `source = "hashicorp/aws"`, `version = "~> 6.75.0"` | Which provider, and which versions are acceptable: 6.75.x |
| `provider "aws" { region … default_tags … }` | How to reach AWS, and four tags added to **every** resource: no more untagged mystery resources |
| `variable … validation { … }` | Rejects bad input **before** anything is created |
| `terraform init` | Downloads the provider into `.terraform/` and writes `.terraform.lock.hcl` |
| `.terraform.lock.hcl` | The **exact** version chosen (`6.75.x`) and its `h1:`/`zh:` checksums. Commit it: everyone (and the pipeline) then gets the same, verified provider |

✅ **Checkpoint:** `Terraform has been successfully initialized!`; the lock file shows `provider "registry.terraform.io/hashicorp/aws"`,
`version = "6.75.…"`, `constraints = "~> 6.75.0"` and a list of `hashes`.

> 🔐 **Supply chain:** `terraform init -upgrade` would move to the newest allowed version and rewrite the lock file. Do that only on
> purpose, in a pull request, after reading the provider's changelog (HCSEC-2026-64 is why teams paused automatic upgrades).

---

### ⭐ Step 2 — Resources, Data Sources, Locals and Outputs

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0701
cat > main.tf <<'EOF'
data "aws_caller_identity" "current" {}

locals {
  name_prefix = "ob-${var.environment}"
  bucket_name = "${local.name_prefix}-assets-${data.aws_caller_identity.current.account_id}-0701"
}

resource "aws_s3_bucket" "assets" {
  bucket        = local.bucket_name
  force_destroy = true # lab only: lets terraform destroy delete a bucket that still holds objects

  tags = {
    Purpose = "product-images"
  }
}

resource "aws_s3_bucket_versioning" "assets" {
  bucket = aws_s3_bucket.assets.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "assets" {
  bucket = aws_s3_bucket.assets.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "assets" {
  bucket = aws_s3_bucket.assets.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_object" "welcome" {
  bucket       = aws_s3_bucket.assets.id
  key          = "banners/welcome.txt"
  content      = "Welcome to Orbit Bazaar (${var.environment})\n"
  content_type = "text/plain"
}
EOF
cat > iam.tf <<'EOF'
data "aws_iam_policy_document" "ec2_assume" {
  statement {
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "assets_reader" {
  name               = "${local.name_prefix}-assets-reader-0701"
  assume_role_policy = data.aws_iam_policy_document.ec2_assume.json
}

data "aws_iam_policy_document" "read_assets" {
  statement {
    sid       = "ListTheBucket"
    actions   = ["s3:ListBucket"]
    resources = [aws_s3_bucket.assets.arn]
  }

  statement {
    sid       = "ReadObjects"
    actions   = ["s3:GetObject"]
    resources = ["${aws_s3_bucket.assets.arn}/*"]
  }
}

resource "aws_iam_role_policy" "read_assets" {
  name   = "read-assets"
  role   = aws_iam_role.assets_reader.id
  policy = data.aws_iam_policy_document.read_assets.json
}
EOF
cat > outputs.tf <<'EOF'
output "bucket_name" {
  description = "The assets bucket."
  value       = aws_s3_bucket.assets.bucket
}

output "bucket_arn" {
  description = "ARN of the assets bucket."
  value       = aws_s3_bucket.assets.arn
}

output "reader_role_arn" {
  description = "Role that EC2 servers will use to read the bucket."
  value       = aws_iam_role.assets_reader.arn
}
EOF
terraform fmt
terraform validate
terraform plan
```

| Piece | What it shows |
|---|---|
| `data "aws_caller_identity" "current"` | Reads your account ID: bucket names are global, so the account ID makes yours unique |
| `locals { … }` | Names computed once and reused: `ob-dev-assets-<account>-0701` |
| `aws_s3_bucket` + `_versioning` + `_server_side_encryption_configuration` + `_public_access_block` | In AWS provider v4 and later, each bucket setting is **its own resource**: they can be changed and reviewed separately |
| `aws_s3_bucket.assets.id` | A **reference**: Terraform learns that versioning depends on the bucket, and orders the work (the dependency graph) |
| `data "aws_iam_policy_document"` | Builds IAM JSON from HCL, so a typo is a Terraform error, not a broken policy |
| `"${aws_s3_bucket.assets.arn}/*"` | String interpolation: objects in **this** bucket only (least privilege) |
| `terraform fmt` / `validate` | Formats the files the standard way; checks syntax, references and types without touching AWS |

In the plan, look for `# aws_s3_bucket.assets will be created`, `bucket = "ob-dev-assets-…-0701"`, `(known after apply)` for IDs
AWS assigns, and the last line.

✅ **Checkpoint:** `Success! The configuration is valid.` and `Plan: 7 to add, 0 to change, 0 to destroy.` (bucket, versioning,
encryption, public access block, object, role, role policy; the policy documents and the caller identity are data sources, read
not created).

---

### ⭐ Step 3 — Apply, Change, Read the Plan Symbols

Apply **exactly** the plan you reviewed: save it with `-out`, then apply that file.

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0701
terraform plan -out=tfplan
terraform apply tfplan
terraform output
aws s3api get-bucket-versioning --bucket "$(terraform output -raw bucket_name)"
aws s3api get-bucket-tagging --bucket "$(terraform output -raw bucket_name)" --output text
aws s3 cp "s3://$(terraform output -raw bucket_name)/banners/welcome.txt" -
```

Now three changes, **planned but not all applied**: an in-place update, a rejected value, and a replacement.

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0701
sed -i 's/Purpose = "product-images"/Purpose = "product-images"\n    Team    = "marketing"/' main.tf
terraform fmt && terraform plan
terraform plan -var environment=staging
terraform plan -var environment=prod | grep -E 'must be replaced|forces replacement|^Plan:'
```

| You see | Meaning | Data at risk? |
|---|---|---|
| `~ update in-place` | Changed through the API, the resource stays | No |
| `-/+ … must be replaced` + `# forces replacement` on one line | Destroy, then create a new one (the bucket **name** can't change) | **Yes**: the old bucket and its objects go |
| `+/-` (create before destroy) | The new one first, then the old one | Briefly two exist |
| `- destroy` | Gone | **Yes** |
| `Error: Invalid value for variable` | Your `validation` block stopped `staging` before any API call | — |

Apply the tag change only (the plain plan, without `-var`), and commit:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0701
terraform apply -auto-approve
cd ~/codekerdos/labs/ob-infra
git status --short
git add labs/0701 && git commit -m "OB-7011: assets bucket and reader role as code" && git push
```

> ⚠️ `-auto-approve` skips the "yes" question. It's fine here because you just read the plan; in a team, changes go through a
> reviewed plan in a pipeline (lab 0706).

✅ **Checkpoint:** outputs show `bucket_name`, `bucket_arn` and `reader_role_arn`; versioning `Enabled`; the tags include
`ManagedBy terraform` and `Owner <you>`; the object prints `Welcome to Orbit Bazaar (dev)`. The tag plan says `1 to change`; the
`staging` plan fails validation; the `prod` plan shows `forces replacement` on `bucket`. `git status` lists **no** `terraform.tfstate`,
`tfplan` or `.terraform/` (the `.gitignore` works), but **does** list `.terraform.lock.hcl`.

---

### 🚀 Step 4 — The Console and Functions  ·  *stretch*

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0701
terraform console <<'EOF'
local.bucket_name
upper(var.environment)
cidrsubnet("10.70.0.0/16", 8, 2)
[for n in ["web-a", "web-b"] : "ob-dev-${n}"]
aws_s3_bucket.assets.arn
EOF
```

Then add a lifecycle rule (old versions of images expire after 30 days, unfinished uploads after 7) and apply it:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0701
cat > lifecycle.tf <<'EOF'
resource "aws_s3_bucket_lifecycle_configuration" "assets" {
  bucket = aws_s3_bucket.assets.id

  rule {
    id     = "tidy-old-versions"
    status = "Enabled"

    filter {}

    noncurrent_version_expiration {
      noncurrent_days = 30
    }

    abort_incomplete_multipart_upload {
      days_after_initiation = 7
    }
  }

  depends_on = [aws_s3_bucket_versioning.assets]
}
EOF
terraform apply
```

✅ **Checkpoint:** the console prints the bucket name, `DEV`, `10.70.2.0/24`, the two names and the ARN; apply says `1 added`.
(If you did the Fix-it first, use `aws_s3_bucket.product_images` in both places.)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "Terraform Wants to Delete the Bucket"  ·  ~12 min

> 🎫 **Incident OB-7012 · from Ravi:** "I tidied the names: `assets` was vague, so I renamed the resource to `product_images`
> everywhere. It's only a name in our code, but the plan wants to destroy the bucket. Marketing has 4,000 images in it."

Create the problem (Ravi's rename):

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0701
sed -i 's/resource "aws_s3_bucket" "assets"/resource "aws_s3_bucket" "product_images"/; s/aws_s3_bucket\.assets\b/aws_s3_bucket.product_images/g' main.tf iam.tf outputs.tf
grep -n 'product_images' *.tf | head
terraform plan | grep -E '^  # |^Plan:'
```

Investigate, then answer:

1. Which resources does the plan destroy and create, and why does **renaming a resource in code** look like that to Terraform?
2. Why would `terraform apply` lose the objects even though `force_destroy` is only for labs?
3. Fix it so the plan changes nothing, apply it, and commit.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `aws_s3_bucket.assets will be destroyed`, `aws_s3_bucket.product_images will be created`, and the versioning, encryption, public
   access block and object attached to it `must be replaced`. Terraform tracks resources by **address** (`type.name`). The state
   says "`aws_s3_bucket.assets` = bucket ob-dev-assets-…"; the code no longer has that address (so: destroy) and has a new one with
   no state entry (so: create). It can't guess you meant the same thing.
2. Destroying a bucket deletes it; with `force_destroy = true` Terraform first empties it. Even without `force_destroy` the apply
   would destroy the settings and then fail on the non-empty bucket, half done. The new bucket would be empty either way.
3. Tell Terraform about the rename with a **`moved` block**: it moves the state entry instead of replacing the resource.

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0701
cat > moved.tf <<'EOF'
# OB-7012: the resource was renamed in code; move its state entry instead of destroying the bucket.
moved {
  from = aws_s3_bucket.assets
  to   = aws_s3_bucket.product_images
}
EOF
terraform plan | grep -E 'has moved|^Plan:|No changes'
terraform apply -auto-approve
terraform state list
cd ~/codekerdos/labs/ob-infra && git add labs/0701 && git commit -m "OB-7012: rename assets → product_images with a moved block" && git push
```

   The plan shows `# aws_s3_bucket.assets has moved to aws_s3_bucket.product_images` and `Plan: 0 to add, 0 to change, 0 to destroy.`
   (or `No changes`). After the apply, `terraform state list` shows `aws_s3_bucket.product_images` and no `aws_s3_bucket.assets`.
   `terraform state mv` does the same from the command line, but a `moved` block is **reviewed in a pull request** and works for
   everyone who runs the configuration, including the pipeline.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0701/incident.md <<'EOF'
Symptom: <what the plan wanted to do>
Cause:   <why a rename in code looks like that to Terraform>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0701/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0701/incident.md <<'EOF'
Symptom: after renaming aws_s3_bucket.assets to product_images, terraform plan wanted to destroy the assets bucket and create a new empty one (and replace its versioning, encryption, public access block and object)
Cause:   Terraform tracks resources by address; the state still had aws_s3_bucket.assets, the code only had product_images, so it planned destroy + create instead of a rename
Fix:     added moved { from = aws_s3_bucket.assets, to = aws_s3_bucket.product_images }; plan showed "has moved" and 0 to destroy; applied; state list shows product_images
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0701/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Every change goes through a **pull request with the plan attached**, and the plan applied is the one that was reviewed (lab 0706).
- Root configurations pin Terraform and providers tightly and **commit the lock file**; shared modules use loose constraints
  (`>= 6.0`). Upgrades are deliberate pull requests (`terraform init -upgrade`), not side effects.
- `default_tags` (or a tag policy) puts owner, cost centre and environment on everything; untagged resources are found and removed.
- Renames and refactors use `moved` blocks; `prevent_destroy` guards resources that must never go (lab 0702).
- HCP Terraform, Spacelift, Atlantis or env0 run plans and applies centrally with policies and audit logs. (HCP Terraform itself was
  suspended for a week in December 2026 after the same incident: another reason teams keep state in their **own** bucket.)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0701
cat > ~/codekerdos/labs/0701/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0701 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0701/verify-result.txt for submission.
# Read-only: it reads your Terraform state, your AWS account, your servers' web pages and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0701; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
B="ob-dev-assets-$ACCOUNT-0701"; RL="ob-dev-assets-reader-0701"; D="$INFRA/labs/0701"; RP="$GHUSER/ob-infra"
c_tools()   { [ "$(terraform version | head -1)" = "Terraform v1.17.3" ] && [ -f "$HOME/codekerdos/labs/tf-env.sh" ] && [ -f "$HOME/.ssh/ob-iac.pub" ] \
              && ! grep -qE 'AWS_SECRET_ACCESS_KEY=|aws_secret_access_key' "$HOME/codekerdos/labs/tf-env.sh"; }
c_repo()    { [ "$(g "repos/$RP" --jq .visibility)" = public ] && raw "$RP" .gitignore | grep -qF '*.tfstate'; }
c_lock()    { L=$(raw "$RP" labs/0701/.terraform.lock.hcl); printf '%s' "$L" | grep -q 'hashicorp/aws' && printf '%s' "$L" | grep -qE 'version += "6\.75\.' && printf '%s' "$L" | grep -q 'h1:'; }
c_pins()    { V=$(raw "$RP" labs/0701/versions.tf); printf '%s' "$V" | grep -q 'required_version = "~> 1.17.0"' && printf '%s' "$V" | grep -q 'version = "~> 6.75.0"'; }
c_bucket()  { [ "$(a s3api get-bucket-versioning --bucket "$B" --query Status --output text)" = Enabled ] \
              && a s3api get-bucket-encryption --bucket "$B" | grep -q AES256 \
              && [ "$(a s3api get-public-access-block --bucket "$B" --query 'PublicAccessBlockConfiguration.[BlockPublicAcls,BlockPublicPolicy,IgnorePublicAcls,RestrictPublicBuckets]' --output text)" = "True	True	True	True" ]; }
c_tags()    { T=$(a s3api get-bucket-tagging --bucket "$B" --output text); for x in "Project	orbit-bazaar" "ManagedBy	terraform" "Lab	0701" "Owner	$GHUSER" "Team	marketing"; do printf '%s' "$T" | grep -qF "$x" || return 1; done; }
c_role()    { P=$(a iam get-role-policy --role-name "$RL" --policy-name read-assets --query PolicyDocument --output json); printf '%s' "$P" | grep -q "arn:aws:s3:::$B/\*" \
              && ! printf '%s' "$P" | grep -qE '"s3:\*"|"\*"'; }
c_state()   { R=$(res < "$D/terraform.tfstate"); printf '%s\n' "$R" | grep -qx 'aws_s3_bucket.product_images' && ! printf '%s\n' "$R" | grep -qx 'aws_s3_bucket.assets'; }
c_nostate() { ! g "repos/$RP/git/trees/HEAD?recursive=1" --jq '.tree[].path' | grep -qE '\.tfstate|tfplan$|/\.terraform/'; }
c_moved()   { raw "$RP" labs/0701/moved.tf | grep -q 'to   = aws_s3_bucket.product_images' && raw "$RP" labs/0701/main.tf | grep -q '"aws_s3_bucket" "product_images"'; }
c_incident(){ incident "$DIR/incident.md"; }
c_life()    { a s3api get-bucket-lifecycle-configuration --bucket "$B" | grep -q tidy-old-versions; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · AWS …${ACCOUNT: -4} · Terraform $(terraform version 2>/dev/null | head -1 | cut -d' ' -f2)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "Terraform 1.17.3, tf-env.sh without keys, SSH key"   "Step 0" c_tools
check 5  core    "ob-infra is public and ignores *.tfstate"            "Step 0" c_repo
check 10 core    "Lock file in Git: aws 6.75.x with hashes"            "Steps 1 and 3: git add labs/0701 … git push" c_lock
check 5  core    "versions.tf pins Terraform and the provider"         "Step 1" c_pins
check 15 core    "Bucket: versioned, encrypted, public access blocked" "Step 3: terraform apply" c_bucket
check 10 core    "Bucket tags: default_tags + Team=marketing"          "Step 3: the tag change, applied" c_tags
check 10 core    "Reader role: only this bucket's objects"             "Step 2: iam.tf" c_role
check 10 core    "State: product_images, no assets"                    "Fix-it: the moved block, applied" c_state
check 5  core    "No state, plans or .terraform/ in Git"               "git rm --cached the file, keep .gitignore" c_nostate
check 10 core    "moved block committed"                               "Fix-it, question 3" c_moved
check 15 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 10 stretch "Lifecycle rule tidy-old-versions"                    "Step 4" c_life
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0701/verify.sh.tmp ~/codekerdos/labs/0701/verify.sh && chmod +x ~/codekerdos/labs/0701/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0701/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0701/verify.sh
```

| Check | Points |
|---|---|
| Tools and repository | 10 |
| Pins and lock file | 15 |
| Bucket, tags and role in AWS | 35 |
| State, `.gitignore`, `moved` block | 25 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0701/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0701`
3. The link to `labs/0701/` in your `ob-infra` repository

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `terraform: command not found` | `~/.local/bin` isn't in this terminal's `PATH` yet | Open a new terminal, or `export PATH="$HOME/.local/bin:$PATH"` |
| `gpg: Can't check signature: No public key` or a fingerprint error | The key download was blocked or changed | Don't skip the check: tell the trainer |
| `No valid credential sources found` / `ExpiredToken` | `tf-env.sh` not sourced, or the temporary credentials expired | `aws login --remote`, then `source ~/codekerdos/labs/tf-env.sh` |
| `BucketAlreadyExists` | Another account owns that name (bucket names are global) | Check `local.bucket_name` contains your account ID |
| `Error: Inconsistent dependency lock file` | Someone changed `required_providers` without `terraform init` | `terraform init` (add `-upgrade` only on purpose) |
| `Error acquiring the state lock` | Another Terraform command is running in this folder | Wait for it, or see lab 0702 |
| The tag change shows no `Team` line | The `sed` didn't match (file edited by hand) | Open `main.tf` in vim and add `Team = "marketing"` under `Purpose`, then `terraform fmt` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. Then destroy everything this lab created (it's all in this configuration's state):

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0701
terraform destroy
aws s3 ls | grep -c 0701
```

Type `yes` after reading the plan (`Plan: 0 to add, 0 to change, 8 to destroy.`, or 7 without the stretch). The last command prints
`0`. The code stays in Git: `terraform apply` would build it all again.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Infrastructure as code: the files say **what** should exist; `plan` shows the difference; `apply` makes it so; the state remembers
  what Terraform owns.
- Pin Terraform and providers, **verify downloads**, and commit the lock file: your supply chain is part of your infrastructure.
- Read every plan. `~` is an update; `-/+` and `-` destroy something, and `forces replacement` tells you which argument caused it.
- Variables with validation, locals, data sources and outputs make one configuration reusable and safe to run.
- Renaming in code is a destroy + create to Terraform unless you add a `moved` block.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Remote state, locking, import and drift (lab 0702)
- Modules, `for_each` and VPCs (lab 0703)
- Other IaC tools: OpenTofu (the open-source fork of Terraform), Pulumi, AWS CloudFormation and CDK

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Install Terraform](https://developer.hashicorp.com/terraform/install) · [Verifying HashiCorp binaries](https://www.hashicorp.com/en/trust/security) · [HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-11-2026/78844)
- [Terraform language](https://developer.hashicorp.com/terraform/language) · [Dependency lock file](https://developer.hashicorp.com/terraform/language/files/dependency-lock) · [Refactoring with moved blocks](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring)
- [AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) · [`default_tags`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs#default_tags-configuration-block)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0702 — State in Production](0702-state-in-production.md)
