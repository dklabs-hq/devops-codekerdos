# 0704 — Environments and Workspaces

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 7 · Infrastructure as Code | 42 · Terraform Modules | ⭐ Core 40 min · 🚀 Stretch 10 min | 🟢 About ₹1: one t3.micro for under an hour, an SSM parameter | Terraform 1.17.3, AWS CLI |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Every real system has at least two copies: **dev**, where changes are tried, and **prod**, where customers are. They should be built
from the **same code** (so dev really tests prod), differ only in **size and settings**, and have **separate state** (so a mistake in
dev can't touch prod). Terraform offers two ways:

| | Folder per environment (`envs/dev`, `envs/prod`) | Workspaces (`terraform workspace new …`) |
|---|---|---|
| What differs | Each folder has its own `backend.tf` (state key) and `terraform.tfvars` | One folder; the state key gets `env:/<workspace>/`; code reads `terraform.workspace` |
| Visible in Git | ✅ A reviewer sees "this PR changes prod" from the path | ❌ Which workspace was used isn't in the code |
| Different providers/accounts per env | ✅ Easy | ⚠️ Awkward |
| Risk | Copies drift if someone edits one `main.tf` (keep logic in modules) | Running in the **wrong workspace** |
| Best for | **Long-lived environments** (dev, staging, prod) | **Short-lived copies** of the same thing (a feature preview, a test) |

```text
 modules/network, modules/web-server   ◄── the logic, written once
      ▲                     ▲
 envs/dev                envs/prod            same main.tf, variables.tf, outputs.tf
 ├ terraform.tfvars      ├ terraform.tfvars   dev: 1 server, no private subnets   prod: 2 servers, private subnets, protection
 └ backend.tf ──► s3://…/envs/dev/…   └ backend.tf ──► s3://…/envs/prod/…   (separate states)
```

> 💡 **Analogy:** folders are **two restaurants built from one blueprint**, each with its own address and keys. Workspaces are
> **pop-up stalls**: same kit, unpacked for a day under a different name, then folded away.

![Environments: envs/dev and envs/prod contain the same main.tf calling the network and web-server modules; only terraform.tfvars (size, CIDR, termination protection) and backend.tf (state key envs/dev or envs/prod) differ; separately, the ws-demo stack uses workspaces default and feature-checkout, whose states live under env:/feature-checkout/ in the same bucket](images/0704-environments.svg)

### Your scenario

> 🎫 **Ticket OB-7041 · from Meera:** "We need dev and prod from the same modules: dev small and cheap, prod with two servers, private
> subnets for the database we'll add, and protection against accidental deletion. Product also wants throw-away previews of the
> checkout banner."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Lay out environments as folders that share modules and differ only in `.tfvars` and backend keys
- Use workspaces for short-lived copies, and see where their state goes
- Choose between folders and workspaces, and explain the risks of each
- Use `lifecycle` rules and termination protection to protect production
- Diagnose a plan that touches the wrong environment's state

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0703](0703-modules-vpc-ec2.md) | `modules/network` and `modules/web-server` in your `ob-infra` repository |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0704
cat > ~/codekerdos/labs/0704/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0704 — Start here. Checks Terraform, AWS and the modules, updates ob-infra, creates the environment folders.
# Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0704"; mkdir -p "$W" && cd "$W"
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
[ -f "$INFRA/modules/network/main.tf" ] && [ -f "$INFRA/modules/web-server/main.tf" ] || { echo "  ✖ modules missing → lab 0703, Steps 1–2"; exit 1; }
ok "modules found"
mkdir -p "$INFRA/envs/dev" "$INFRA/envs/prod" "$INFRA/stacks/ws-demo"
ok "folders envs/dev, envs/prod, stacks/ws-demo"
echo "READY — run: source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra"
START_SH
mv ~/codekerdos/labs/0704/start-lab.sh.tmp ~/codekerdos/labs/0704/start-lab.sh && chmod +x ~/codekerdos/labs/0704/start-lab.sh && ~/codekerdos/labs/0704/start-lab.sh
```

</details>

✅ **Checkpoint:** `modules found`, `folders …`, `READY`.

---

### ⭐ Step 1 — The dev Environment

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/envs/dev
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
  region = "ap-south-1"

  default_tags {
    tags = {
      Project     = "orbit-bazaar"
      Owner       = var.owner
      ManagedBy   = "terraform"
      Environment = var.environment
      Lab         = "0704"
    }
  }
}
EOF
cat > variables.tf <<'EOF'
variable "environment" {
  description = "dev or prod: set in terraform.tfvars."
  type        = string

  validation {
    condition     = contains(["dev", "prod"], var.environment)
    error_message = "environment must be dev or prod."
  }
}

variable "cidr" {
  description = "VPC range for this environment."
  type        = string
}

variable "servers" {
  description = "Web servers: name => subnet index."
  type        = map(number)
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}

variable "termination_protection" {
  type    = bool
  default = false
}

variable "owner" {
  description = "Your GitHub username (tf-env.sh / the pipeline sets TF_VAR_owner)."
  type        = string
}

variable "admin_cidr" {
  description = "Your public IP as a /32 (tf-env.sh / the pipeline sets TF_VAR_admin_cidr)."
  type        = string
}

variable "ssh_public_key" {
  description = "Contents of ~/.ssh/ob-iac.pub (tf-env.sh / the pipeline sets TF_VAR_ssh_public_key)."
  type        = string
}
EOF
cat > main.tf <<'EOF'
locals {
  name = "ob-${var.environment}"
}

resource "aws_key_pair" "admin" {
  key_name_prefix = "${local.name}-"
  public_key      = var.ssh_public_key
}

module "network" {
  source = "../../modules/network"

  name           = local.name
  cidr           = var.cidr
  az_count       = 2
  enable_private = var.environment == "prod"
}

module "web" {
  source = "../../modules/web-server"

  name                   = local.name
  vpc_id                 = module.network.vpc_id
  subnet_ids             = module.network.public_subnet_ids
  servers                = var.servers
  instance_type          = var.instance_type
  key_name               = aws_key_pair.admin.key_name
  admin_cidr             = var.admin_cidr
  termination_protection = var.termination_protection
}
EOF
cat > outputs.tf <<'EOF'
output "environment" {
  value = var.environment
}

output "vpc_id" {
  value = module.network.vpc_id
}

output "public_ips" {
  value = module.web.public_ips
}

output "instance_ids" {
  value = module.web.instance_ids
}
EOF
cat > backend.tf <<'EOF'
terraform {
  backend "s3" {
    key          = "envs/dev/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
EOF
cat > terraform.tfvars <<'EOF'
environment = "dev"
cidr        = "10.74.0.0/16"
servers = {
  web-a = 0
}
instance_type          = "t3.micro"
termination_protection = false
EOF
terraform init -backend-config="bucket=$STATE_BUCKET" >/dev/null
terraform apply -auto-approve | tail -8
```

| File | Role |
|---|---|
| `main.tf` | Calls the modules; **identical** in every environment. `enable_private = var.environment == "prod"` |
| `variables.tf` | What may differ between environments, with validation |
| `terraform.tfvars` | The values for **this** environment; loaded automatically by `plan`/`apply` |
| `backend.tf` | **This** environment's state key: `envs/dev/terraform.tfstate` |
| `Environment = var.environment` in `default_tags` | Every resource says which environment it belongs to (cost reports, policies, "is this prod?") |

✅ **Checkpoint:** `Apply complete! Resources: 14 added` (no private subnets in dev); outputs show `environment = "dev"` and one
public IP for `web-a`.

---

### ⭐ Step 2 — prod: Same Code, Different Values

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/envs
cp dev/versions.tf dev/variables.tf dev/main.tf dev/outputs.tf prod/
cat > prod/backend.tf <<'EOF'
terraform {
  backend "s3" {
    key          = "envs/prod/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
EOF
cat > prod/terraform.tfvars <<'EOF'
environment = "prod"
cidr        = "10.75.0.0/16"
servers = {
  web-a = 0
  web-b = 1
}
instance_type          = "t3.micro"
termination_protection = true
EOF
diff -r dev prod -x .terraform -x .terraform.lock.hcl
cd prod && terraform init -backend-config="bucket=$STATE_BUCKET" >/dev/null
terraform plan | grep -E 'disable_api_termination|cidr_block += "10.75|aws_instance.this|aws_subnet.private|^Plan:'
cd ~/codekerdos/labs/ob-infra && git add envs && git commit -m "OB-7041: dev and prod environments from the same modules" && git push
```

Don't apply prod (it's identical code, just bigger; the stretch step applies it).

| prod difference | Why |
|---|---|
| `cidr = "10.75.0.0/16"` | Non-overlapping ranges, so environments could be connected (peering, VPN) later |
| Two servers in two AZs | One AZ failure doesn't take the shop down |
| Private subnets (`enable_private`) | Ready for the database (Phase 9 design) |
| `termination_protection = true` → `disable_api_termination` | AWS itself refuses to terminate the servers, even if a `terraform destroy` asks (stretch) |

✅ **Checkpoint:** `diff` shows only `backend.tf` (the key) and `terraform.tfvars`; the prod plan shows `10.75.0.0/16`, two
`aws_instance.this` (`web-a`, `web-b`), two `aws_subnet.private`, `disable_api_termination = true`, and `Plan: 20 to add`.

---

### ⭐ Step 3 — Workspaces for Throw-Away Copies

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/stacks/ws-demo
cat > main.tf <<'EOF'
terraform {
  required_version = "~> 1.17.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.75.0"
    }
  }

  backend "s3" {
    key          = "stacks/ws-demo/terraform.tfstate"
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
      ManagedBy = "terraform"
      Lab       = "0704"
      Workspace = terraform.workspace
    }
  }
}

locals {
  # One configuration, one state per workspace: names must include the workspace, or they collide.
  banner = terraform.workspace == "default" ? "Welcome to Orbit Bazaar" : "Preview: ${terraform.workspace}"
}

resource "aws_ssm_parameter" "banner" {
  name  = "/ob/${terraform.workspace}/banner"
  type  = "String"
  value = local.banner
}

output "parameter" {
  value = aws_ssm_parameter.banner.name
}
EOF
terraform init -backend-config="bucket=$STATE_BUCKET" >/dev/null
terraform apply -auto-approve | tail -2
terraform workspace new feature-checkout
terraform apply -auto-approve | tail -2
terraform workspace list | tee ~/codekerdos/labs/0704/workspaces.txt
aws s3 ls "s3://$STATE_BUCKET/" --recursive | grep ws-demo
aws ssm get-parameters-by-path --path /ob --recursive --query 'Parameters[?contains(Name, `banner`)].[Name,Value]' --output text
```

Fold the preview away, and go back to `default`:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/stacks/ws-demo
terraform workspace show
terraform destroy -auto-approve | tail -1
terraform workspace select default
terraform workspace delete feature-checkout
terraform workspace list
cd ~/codekerdos/labs/ob-infra && git add stacks/ws-demo && git commit -m "OB-7042: banner previews with workspaces" && git push
```

✅ **Checkpoint:** two states in S3: `stacks/ws-demo/terraform.tfstate` and `env:/feature-checkout/stacks/ws-demo/terraform.tfstate`;
two parameters, `/ob/default/banner` and `/ob/feature-checkout/banner`; `workspaces.txt` lists `default` and `* feature-checkout`;
after the destroy and delete, only `* default` is left.

> ⚠️ `terraform workspace show` before every destroy: the same command in the wrong workspace destroys the wrong copy. That's why
> long-lived environments use **folders**.

---

### 🚀 Step 4 — One Configuration Reads Another's Outputs  ·  *stretch*

Big systems split into several states (network, app, data). A later layer can **read** an earlier one's outputs:

```bash
source ~/codekerdos/labs/tf-env.sh && mkdir -p ~/codekerdos/labs/ob-infra/stacks/reader-0704 && cd ~/codekerdos/labs/ob-infra/stacks/reader-0704
cat > main.tf <<'EOF'
terraform {
  required_version = "~> 1.17.0"
}

variable "state_bucket" {
  type = string
}

data "terraform_remote_state" "dev" {
  backend = "s3"

  config = {
    bucket = var.state_bucket
    key    = "envs/dev/terraform.tfstate"
    region = "ap-south-1"
  }
}

output "dev_vpc_id" {
  value = data.terraform_remote_state.dev.outputs.vpc_id
}
EOF
terraform init >/dev/null && terraform apply -auto-approve -var "state_bucket=$STATE_BUCKET" | tail -3
terraform output -raw dev_vpc_id > ~/codekerdos/labs/0704/dev-vpc.txt
cat ~/codekerdos/labs/0704/dev-vpc.txt; echo
```

✅ **Checkpoint:** the output is the same `vpc-…` as `terraform -chdir=../../envs/dev output -raw vpc_id`. The reader needs read
access to the **whole** dev state (it may contain secrets), which is why many teams publish shared values to SSM parameters instead.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The prod Plan Wants to Rebuild dev"  ·  ~12 min

> 🎫 **Incident OB-7043 · from Ravi:** "I set up prod on my laptop. The plan doesn't create anything; it wants to **change and
> replace** existing servers and a VPC, with `Environment` going from `dev` to `prod`. I haven't applied. What is it looking at?"

Create the problem (Ravi's copy of `backend.tf`):

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/envs/prod
sed -i 's#key          = "envs/prod/terraform.tfstate"#key          = "envs/dev/terraform.tfstate"#' backend.tf
terraform init -reconfigure -backend-config="bucket=$STATE_BUCKET" >/dev/null
terraform plan | grep -E 'must be replaced|will be updated|will be created|Environment|^Plan:' | head -20
```

Investigate, then answer:

1. Why does a prod plan show `~` and `-/+` on existing resources, and whose resources are they?
2. What would `terraform apply` here have done?
3. Fix it, prove the prod plan only **creates**, and prove dev is untouched. (Don't apply prod.)

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `backend.tf` in prod points at `envs/dev/terraform.tfstate`: Terraform loaded **dev's state** and compared it with prod's values.
   So it plans to turn dev into prod: `~` tags `Environment: "dev" -> "prod"`, `disable_api_termination` on, `-/+` the VPC
   (`10.74.0.0/16 -> 10.75.0.0/16` forces replacement, and with it every subnet), `+` the second server and the private subnets.
2. It would have destroyed and rebuilt dev's network and server under the name prod, and dev's state would then describe "prod".
   One state, two environments: exactly what separate keys are for.
3. Put the key back and **re-initialise without migrating** (`-reconfigure`; `-migrate-state` would copy dev's state into prod's
   key and make it worse):

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/envs/prod
sed -i 's#key          = "envs/dev/terraform.tfstate"#key          = "envs/prod/terraform.tfstate"#' backend.tf
grep key backend.tf
terraform init -reconfigure -backend-config="bucket=$STATE_BUCKET" >/dev/null
terraform plan | grep -E 'must be replaced|will be updated|^Plan:'
cd ../dev && terraform plan | grep -E '^Plan:|No changes'
git -C ~/codekerdos/labs/ob-infra status --short envs
```

   Prod: `Plan: 20 to add, 0 to change, 0 to destroy.` with no `replaced`/`updated` lines. Dev: `No changes.` `git status` shows
   nothing for `envs/prod/backend.tf` (it matches the committed file again). A one-line guard helps too: CI checks that every
   `envs/<name>/backend.tf` key starts with `envs/<name>/`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0704/incident.md <<'EOF'
Symptom: <what the prod plan showed>
Cause:   <why prod saw those resources>
Fix:     <the change, the init flag you used, and the proof>
EOF
vim ~/codekerdos/labs/0704/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0704/incident.md <<'EOF'
Symptom: the prod plan updated and replaced existing resources (Environment dev -> prod, VPC 10.74 -> 10.75 forces replacement) instead of creating prod
Cause:   envs/prod/backend.tf was copied from dev with key envs/dev/terraform.tfstate, so prod read dev's state and planned to turn dev into prod
Fix:     key back to envs/prod/terraform.tfstate, terraform init -reconfigure (not -migrate-state); prod plan 20 to add 0 to change 0 to destroy; dev plan No changes
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0704/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Environments are separate **AWS accounts** (AWS Organizations), not just separate states: a dev credential can't touch prod at all.
- Logic lives in versioned modules; environment folders are thin (one `main.tf`, a `.tfvars`, a backend). Tools like Terragrunt
  generate the repetitive parts.
- Changes flow **dev → staging → prod** through the same pull request or by promoting a module version.
- Prod has termination protection, `prevent_destroy` on data stores, deletion protection on databases, and backups (Phase 3).
- Workspaces (or HCP Terraform workspaces) power short-lived previews per pull request, created and destroyed by the pipeline.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0704
cat > ~/codekerdos/labs/0704/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0704 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0704/verify-result.txt for submission.
# Read-only: it reads your Terraform state, your AWS account, your servers' web pages and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0704; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
I() { a ec2 describe-instances --filters Name=tag:Lab,Values=0704 Name=instance-state-name,Values=running "$@"; }
c_files()   { [ "$(raw "$RP" envs/dev/main.tf | sha)" = "$(raw "$RP" envs/prod/main.tf | sha)" ] && raw "$RP" envs/dev/backend.tf | grep -q '"envs/dev/terraform.tfstate"' \
              && raw "$RP" envs/prod/backend.tf | grep -q '"envs/prod/terraform.tfstate"' && raw "$RP" envs/prod/terraform.tfvars | grep -q 'termination_protection = true'; }
c_dev()     { R=$(st envs/dev/terraform.tfstate | res); printf '%s\n' "$R" | grep -qF 'module.web.aws_instance.this["web-a"]' && ! printf '%s\n' "$R" | grep -q 'aws_subnet.private'; }
c_devaws()  { [ "$(I --filters Name=tag:Environment,Values=dev --query 'Reservations[].Instances[].InstanceType' --output text)" = t3.micro ] \
              && [ "$(a ec2 describe-vpcs --filters Name=tag:Lab,Values=0704 Name=tag:Environment,Values=dev --query 'Vpcs[0].CidrBlock' --output text)" = 10.74.0.0/16 ]; }
c_tags()    { T=$(I --query 'Reservations[0].Instances[0].Tags' --output text); for x in "Environment	dev" "Lab	0704" "ManagedBy	terraform" "Role	web"; do printf '%s' "$T" | grep -qF "$x" || return 1; done; }
c_prod()    { ! st envs/prod/terraform.tfstate | res | grep -q aws_instance && [ -z "$(a ec2 describe-vpcs --filters Name=tag:Environment,Values=prod Name=tag:Lab,Values=0704 --query 'Vpcs[].VpcId' --output text)" ] \
              || [ "$(a ec2 describe-vpcs --filters Name=tag:Environment,Values=prod --query 'Vpcs[0].CidrBlock' --output text)" = 10.75.0.0/16 ]; }
c_ws()      { grep -q 'default' "$DIR/workspaces.txt" && grep -q 'feature-checkout' "$DIR/workspaces.txt" && a ssm get-parameter --name /ob/default/banner >/dev/null \
              && ! a ssm get-parameter --name /ob/feature-checkout/banner >/dev/null && ! a s3 ls "s3://$STATE_BUCKET/env:/feature-checkout/" | grep -q tfstate; }
c_git()     { raw "$RP" stacks/ws-demo/main.tf | grep -q 'terraform.workspace'; }
c_incident(){ incident "$DIR/incident.md"; }
c_remote()  { [ -s "$DIR/dev-vpc.txt" ] && [ "$(cat "$DIR/dev-vpc.txt")" = "$(a ec2 describe-vpcs --filters Name=tag:Lab,Values=0704 Name=tag:Environment,Values=dev --query 'Vpcs[0].VpcId' --output text)" ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · AWS …${ACCOUNT: -4} · Terraform $(terraform version 2>/dev/null | head -1 | cut -d' ' -f2)"
line "──────────────────────────────────────────────────────────────────────"
check 15 core    "envs/dev and envs/prod: same main.tf, own keys"      "Steps 1–2, then git push" c_files
check 15 core    "dev state: web-a, no private subnets"                "Step 1" c_dev
check 10 core    "dev in AWS: t3.micro, VPC 10.74.0.0/16"              "Step 1" c_devaws
check 10 core    "dev server tagged Environment=dev, Lab, Role"        "Step 1: default_tags" c_tags
check 10 core    "prod: planned, not applied by mistake"              "Step 2: plan only (or the stretch, applied correctly)" c_prod
check 15 core    "Workspaces: both listed, preview destroyed"          "Step 3" c_ws
check 10 core    "ws-demo in Git"                                      "Step 3: git push" c_git
check 15 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 10 stretch "terraform_remote_state read dev's VPC ID"            "Step 4" c_remote
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0704/verify.sh.tmp ~/codekerdos/labs/0704/verify.sh && chmod +x ~/codekerdos/labs/0704/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0704/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0704/verify.sh
```

| Check | Points |
|---|---|
| Environment folders in Git | 15 |
| dev in state and AWS, tagged | 35 |
| prod planned safely | 10 |
| Workspaces and `ws-demo` | 25 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0704/verify-result.txt`
2. `incident.md` and `workspaces.txt` from `~/codekerdos/labs/0704`
3. The link to `envs/` in your `ob-infra` repository

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Backend configuration changed` | The key or bucket changed since `init` | `terraform init -reconfigure -backend-config=…` (or `-migrate-state` only when you **mean** to move state) |
| `No value for required variable "environment"` | `terraform.tfvars` missing in this folder | Steps 1–2 create one per environment |
| `Workspace "feature-checkout" is your active workspace` | You can't delete the workspace you're in | `terraform workspace select default` first |
| `Workspace is not empty` | Its state still has resources | `terraform destroy` in that workspace first |
| prod plan shows `0 to add` and many changes | You're reading dev's state | The Fix-it |
| Stretch: `Unable to find remote state` | dev not applied, or a different key | `terraform -chdir=../../envs/dev output` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. Destroy dev and the demo (prod was never applied; if you applied it in the stretch, see the note):

```bash
source ~/codekerdos/labs/tf-env.sh
cd ~/codekerdos/labs/ob-infra/envs/dev && terraform destroy -auto-approve | tail -1
cd ~/codekerdos/labs/ob-infra/stacks/ws-demo && terraform workspace select default && terraform destroy -auto-approve | tail -1
aws ec2 describe-instances --filters Name=tag:Lab,Values=0704 Name=instance-state-name,Values=pending,running,stopped --query 'length(Reservations)'
```

`… 14 destroyed.`, `… 1 destroyed.`, then `0`. Keep the files: labs 0705 and 0706 use `envs/dev` again.

> 🛡️ **Applied prod in the stretch?** `terraform destroy` fails with `OperationNotPermitted … disableApiTermination`: termination
> protection works. Set `termination_protection = false` in `envs/prod/terraform.tfvars`, `terraform apply`, then `terraform destroy`,
> and put `true` back before you commit.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Same code, different values, separate state: environment folders share modules and differ only in `.tfvars` and backend keys.
- Workspaces give one configuration several states (`env:/<name>/…`); good for short-lived copies, risky for real environments.
- Always know **which state** you're planning against: the backend key and the workspace decide what Terraform will change.
- Protect production in layers: separate state (ideally separate accounts), termination protection, `prevent_destroy`, reviews.
- `terraform_remote_state` lets one configuration read another's outputs, at the cost of read access to its whole state.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- One AWS account per environment with AWS Organizations and cross-account roles
- Terragrunt and other wrappers that keep environment folders DRY
- Preview environments per pull request (the pipeline in lab 0706 could create and destroy them)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Workspaces](https://developer.hashicorp.com/terraform/language/state/workspaces) · [`terraform workspace`](https://developer.hashicorp.com/terraform/cli/commands/workspace) · [When to use multiple workspaces](https://developer.hashicorp.com/terraform/cli/workspaces#use-cases)
- [Variable definitions files (`.tfvars`)](https://developer.hashicorp.com/terraform/language/values/variables#variable-definitions-tfvars-files) · [`terraform_remote_state`](https://developer.hashicorp.com/terraform/language/state/remote-state-data)
- [`lifecycle`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle) · [EC2 termination protection](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_ChangingDisableAPITermination.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0705 — Guard Rails and Tests](../session-43-terraform-production/0705-guardrails-tests.md)
