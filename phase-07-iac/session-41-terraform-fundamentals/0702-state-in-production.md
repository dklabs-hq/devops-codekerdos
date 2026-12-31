# 0702 — State in Production: Remote State, Locking, Import and Drift

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 7 · Infrastructure as Code | 41 · Terraform Fundamentals | ⭐ Core 55 min · 🚀 Stretch 10 min | 🟢 Under ₹1: three small buckets; the state bucket stays for Phase 7 (a few paise a month) | Terraform 1.17.3, AWS CLI, two terminals |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In lab 0701 the state was a file, `terraform.tfstate`, on **your laptop**. That breaks the moment a second person, or a pipeline,
runs Terraform: they don't have your file, so Terraform thinks nothing exists. If the laptop dies, Terraform forgets everything it
manages. Production state lives in a **remote backend** that is shared, versioned, encrypted and **locked**.

| Idea | What it means | Here |
|---|---|---|
| **Remote backend** | State is stored in a shared place instead of a local file | The `s3` backend, bucket `ob-tfstate-<account>-ap-south-1` |
| **State locking** | Only one `plan`/`apply` may write a state at a time; others wait or fail | `use_lockfile = true`: a `.tflock` object next to the state (no DynamoDB table since Terraform 1.10) |
| **Bootstrap** | The state bucket can't keep its own state before it exists | Create it with local state, then **migrate** that state into it |
| **Partial backend config** | Backend blocks can't use variables; values are passed to `init` | `-backend-config="bucket=$STATE_BUCKET"` |
| **Import** | Bring an existing, hand-made resource under Terraform **without** recreating it | An `import` block (reviewable), plus `-generate-config-out` to draft the code |
| **Drift** | Reality changed outside Terraform (console, CLI, another tool) | `terraform plan -refresh-only` shows it |
| **`prevent_destroy`** | Terraform refuses any plan that would destroy this resource | On the state bucket |

```text
 you ─┐                         s3://ob-tfstate-<account>-ap-south-1/
      ├─ terraform apply ──►    ├── bootstrap/terraform.tfstate          (versions kept 90 days)
 CI ──┘     │                   ├── labs/0702/terraform.tfstate
            └─ lock ──────────► └── labs/0702/terraform.tfstate.tflock   (exists only while someone holds the lock)
```

> 💡 **Analogy:** a local state file is a **notebook in your bag**; remote state is the **shared site register in the office**,
> with a "being edited by Asha" sign (the lock) and every old page kept (versioning).

![Remote state: you and the pipeline both run Terraform against the same state object in a versioned, encrypted S3 bucket; a .tflock object next to the state blocks a second writer; import brings a hand-made bucket into the state; refresh-only plans show drift made in the console](images/0702-remote-state.svg)

### Your scenario

> 🎫 **Ticket OB-7021 · from Meera:** "Asha and the new pipeline must work on the same infrastructure as you, and nobody may
> overwrite anyone. Also: the monthly-reports bucket was made by hand years ago and nobody dares touch it. Bring it under
> Terraform without breaking it, and tell me when someone changes things in the console."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Bootstrap a secure state bucket and migrate local state into it
- Configure the S3 backend with native locking, and see a lock stop a second writer
- Inspect state safely, and explain why state is sensitive
- Import a hand-made resource with an `import` block and generated configuration
- Detect drift with `-refresh-only`, then choose: revert it or accept it
- Recover from a stale lock left by a crashed run

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0701](0701-first-infrastructure-as-code.md) | `terraform version` → `v1.17.3`; `source ~/codekerdos/labs/tf-env.sh` prints `✔ AWS …` |
| Two terminals | Step 3 uses both (Windows Terminal: **Ctrl+Shift+T** opens a new WSL tab) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

The block creates the "legacy" reports bucket **by hand** (with the AWS CLI, the way it was done years ago) so you can import it.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0702
cat > ~/codekerdos/labs/0702/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0702 — Start here. Checks Terraform and AWS, updates ob-infra, creates the hand-made "legacy" reports bucket.
# Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0702"; mkdir -p "$W" && cd "$W"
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
L="ob-legacy-reports-$ACCOUNT"
if aws s3api head-bucket --bucket "$L" 2>/dev/null; then ok "legacy bucket $L exists"
else
  aws s3api create-bucket --bucket "$L" --region ap-south-1 --create-bucket-configuration LocationConstraint=ap-south-1 >/dev/null
  aws s3api put-bucket-tagging --bucket "$L" --tagging 'TagSet=[{Key=Owner,Value=old-marketing-team}]'
  printf 'month,orders,revenue\n2025-11,8231,2911042\n' | aws s3 cp - "s3://$L/reports/2025-11.csv" >/dev/null
  ok "created the hand-made bucket $L (no versioning, one report)"
fi
mkdir -p "$INFRA/bootstrap" "$INFRA/labs/0702"
echo "READY — run: source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra"
START_SH
mv ~/codekerdos/labs/0702/start-lab.sh.tmp ~/codekerdos/labs/0702/start-lab.sh && chmod +x ~/codekerdos/labs/0702/start-lab.sh && ~/codekerdos/labs/0702/start-lab.sh
```

</details>

✅ **Checkpoint:** `Terraform v1.17.3 · AWS …`, `ob-infra updated`, `created the hand-made bucket ob-legacy-reports-…`, `READY`.

---

### ⭐ Step 1 — Bootstrap the State Bucket

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/bootstrap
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
      Lab       = "bootstrap"
    }
  }
}
EOF
cat > variables.tf <<'EOF'
variable "region" {
  description = "AWS Region of the state bucket."
  type        = string
  default     = "ap-south-1"
}

variable "owner" {
  description = "Your GitHub username (tf-env.sh sets TF_VAR_owner)."
  type        = string
}
EOF
cat > state.tf <<'EOF'
data "aws_caller_identity" "current" {}

# The bucket that holds the state of every other configuration in this repository.
resource "aws_s3_bucket" "state" {
  bucket = "ob-tfstate-${data.aws_caller_identity.current.account_id}-${var.region}"

  lifecycle {
    prevent_destroy = true # losing state means Terraform forgets everything it manages
  }
}

resource "aws_s3_bucket_ownership_controls" "state" {
  bucket = aws_s3_bucket.state.id

  rule {
    object_ownership = "BucketOwnerEnforced"
  }
}

resource "aws_s3_bucket_versioning" "state" {
  bucket = aws_s3_bucket.state.id

  versioning_configuration {
    status = "Enabled" # every state write is kept: you can go back to an older state
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "state" {
  bucket = aws_s3_bucket.state.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "state" {
  bucket = aws_s3_bucket.state.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

data "aws_iam_policy_document" "state_tls_only" {
  statement {
    sid       = "DenyInsecureTransport"
    effect    = "Deny"
    actions   = ["s3:*"]
    resources = [aws_s3_bucket.state.arn, "${aws_s3_bucket.state.arn}/*"]

    principals {
      type        = "*"
      identifiers = ["*"]
    }

    condition {
      test     = "Bool"
      variable = "aws:SecureTransport"
      values   = ["false"]
    }
  }
}

resource "aws_s3_bucket_policy" "state" {
  bucket = aws_s3_bucket.state.id
  policy = data.aws_iam_policy_document.state_tls_only.json

  depends_on = [aws_s3_bucket_public_access_block.state]
}

resource "aws_s3_bucket_lifecycle_configuration" "state" {
  bucket = aws_s3_bucket.state.id

  rule {
    id     = "expire-old-state-versions"
    status = "Enabled"

    filter {}

    noncurrent_version_expiration {
      noncurrent_days = 90
    }

    abort_incomplete_multipart_upload {
      days_after_initiation = 7
    }
  }

  depends_on = [aws_s3_bucket_versioning.state]
}
EOF
cat > outputs.tf <<'EOF'
output "state_bucket" {
  description = "Use it as -backend-config=\"bucket=…\" in every other configuration."
  value       = aws_s3_bucket.state.bucket
}
EOF
terraform init && terraform fmt -check && terraform apply
echo "$STATE_BUCKET" && terraform output -raw state_bucket; echo
```

| Setting | Why the **state** bucket needs it |
|---|---|
| `prevent_destroy = true` | Any plan that would delete this bucket fails. Losing state = Terraform forgets everything |
| Versioning + 90-day expiry of old versions | Every state write is kept: a bad apply or a corrupted state can be rolled back |
| Encryption + public access block | State contains resource IDs, IPs and sometimes **secrets** (passwords, keys) in plain text |
| `BucketOwnerEnforced` | No ACLs: access is decided only by IAM and the bucket policy |
| Policy `DenyInsecureTransport` | Refuses any request that isn't HTTPS |

✅ **Checkpoint:** `Plan: 7 to add`; after `yes`, `Apply complete! Resources: 7 added`; both names printed are the same
`ob-tfstate-<account>-ap-south-1`.

---

### ⭐ Step 2 — Migrate to the S3 Backend

The bootstrap's own state is still a **local** file. Move it into the bucket it just created, then use the bucket for a new
configuration.

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/bootstrap
cat > backend.tf <<'EOF'
# Added after the first apply (lab 0702, Step 2): the bootstrap's own state moves into the bucket it created.
# The bucket name comes from:  terraform init -backend-config="bucket=$STATE_BUCKET"
terraform {
  backend "s3" {
    key          = "bootstrap/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
EOF
terraform init -migrate-state -backend-config="bucket=$STATE_BUCKET"
aws s3 ls "s3://$STATE_BUCKET/bootstrap/"
terraform state list | head -3
rm -f terraform.tfstate terraform.tfstate.backup
```

Answer **`yes`** when Terraform asks to copy the existing state. Then the exports configuration, remote from the start:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0702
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
      Lab       = "0702"
    }
  }
}
EOF
cat > backend.tf <<'EOF'
terraform {
  backend "s3" {
    key          = "labs/0702/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
EOF
cat > variables.tf <<'EOF'
variable "region" {
  type    = string
  default = "ap-south-1"
}

variable "owner" {
  description = "Your GitHub username (tf-env.sh sets TF_VAR_owner)."
  type        = string
}
EOF
cat > main.tf <<'EOF'
data "aws_caller_identity" "current" {}

locals {
  account = data.aws_caller_identity.current.account_id
}

# Orders are exported here every night (a new bucket, managed from day one).
resource "aws_s3_bucket" "exports" {
  bucket        = "ob-dev-exports-${local.account}-0702"
  force_destroy = true
}

resource "aws_s3_bucket_versioning" "exports" {
  bucket = aws_s3_bucket.exports.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_public_access_block" "exports" {
  bucket = aws_s3_bucket.exports.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
EOF
cat > outputs.tf <<'EOF'
output "exports_bucket" {
  value = aws_s3_bucket.exports.bucket
}
EOF
terraform init -backend-config="bucket=$STATE_BUCKET"
terraform apply -auto-approve
ls
aws s3api list-object-versions --bucket "$STATE_BUCKET" --prefix labs/0702/ --query 'Versions[].[Key,VersionId,LastModified]' --output table
cd ~/codekerdos/labs/ob-infra && git add bootstrap labs/0702 && git commit -m "OB-7021: state bucket, S3 backend with locking" && git push
```

✅ **Checkpoint:** `Successfully configured the backend "s3"!`; `aws s3 ls` shows `terraform.tfstate` under `bootstrap/`;
`Apply complete! Resources: 3 added`; `ls` shows **no** `terraform.tfstate` in `labs/0702` (it's in S3); the version list shows one
version of `labs/0702/terraform.tfstate`.

---

### ⭐ Step 3 — See the Lock Stop a Second Writer

**Terminal 1** starts an apply and leaves it waiting at the question (that holds the lock):

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0702
terraform apply -replace=aws_s3_bucket_public_access_block.exports
```

Don't answer yet. **Terminal 2**, while terminal 1 waits:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0702
aws s3 ls "s3://$STATE_BUCKET/labs/0702/"
terraform plan -lock-timeout=10s
```

Now answer **`no`** in terminal 1, and run the plan in terminal 2 again.

| You see | Meaning |
|---|---|
| `terraform.tfstate.tflock` next to the state | Terraform 1.10+ locks with a conditional S3 write: only one process can create that object |
| `Error: Error acquiring the state lock` with `Lock Info: ID … Operation: OperationTypeApply … Who: you@host` | Terminal 2 waited 10 s and gave up: it can't overwrite a state someone else is changing |
| After `no`: the `.tflock` object is gone and the plan works | Locks are released when the command finishes |

✅ **Checkpoint:** terminal 2 printed `Error acquiring the state lock` and the lock's `ID`; after `no`, its plan says `No changes`.

---

### ⭐ Step 4 — Read the State (Carefully)

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0702
terraform state list
terraform state show aws_s3_bucket.exports | head -15
terraform show -json | python3 -c 'import json,sys; s=json.load(sys.stdin); print(len(s["values"]["root_module"]["resources"]), "resources in state")'
```

| Command | Use |
|---|---|
| `state list` / `state show <address>` | What Terraform owns, and everything it knows about one resource |
| `show -json` | Machine-readable state (scripts, policy checks) |
| `state mv` / `state rm` | Rename / forget an address. Prefer `moved` and `removed` blocks: they're reviewed in Git |
| ⚠️ never edit `terraform.tfstate` by hand | Use the commands; a broken state is restored from a bucket version |

✅ **Checkpoint:** 4 addresses listed (the data source included), `bucket = "ob-dev-exports-…-0702"`, `4 resources in state`.

---

### ⭐ Step 5 — Import the Hand-Made Bucket

First let Terraform **draft** the code from the real bucket:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0702
cat > legacy.tf <<'EOF'
import {
  to = aws_s3_bucket.legacy_reports
  id = "ob-legacy-reports-${local.account}"
}
EOF
terraform plan -generate-config-out=generated.tf | tail -3
cat generated.tf
```

`generated.tf` lists **every** attribute AWS returned: a draft, not something to commit as is. Replace both files with the tidy
version (the import block stays: it documents where the resource came from), plus versioning and a public access block it never had:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0702
rm generated.tf
cat > legacy.tf <<'EOF'
# The reports bucket was created by hand in the console years ago. Bring it under Terraform without re-creating it.
import {
  to = aws_s3_bucket.legacy_reports
  id = "ob-legacy-reports-${local.account}"
}

resource "aws_s3_bucket" "legacy_reports" {
  bucket        = "ob-legacy-reports-${local.account}"
  force_destroy = true # lab only, so Cleanup can delete it with its reports

  tags = {
    Purpose = "monthly-reports"
  }
}

resource "aws_s3_bucket_versioning" "legacy_reports" {
  bucket = aws_s3_bucket.legacy_reports.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_public_access_block" "legacy_reports" {
  bucket = aws_s3_bucket.legacy_reports.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
EOF
cat > outputs.tf <<'EOF'
output "exports_bucket" {
  value = aws_s3_bucket.exports.bucket
}

output "legacy_bucket" {
  value = aws_s3_bucket.legacy_reports.bucket
}
EOF
terraform plan | grep -E 'will be imported|will be created|will be updated|^Plan:'
terraform apply -auto-approve
aws s3 ls "s3://ob-legacy-reports-$ACCOUNT/reports/"
aws s3api get-bucket-versioning --bucket "ob-legacy-reports-$ACCOUNT"
cd ~/codekerdos/labs/ob-infra && git add labs/0702 && git commit -m "OB-7022: import the legacy reports bucket" && git push
```

✅ **Checkpoint:** `Plan: 1 to import, 2 to add, 1 to change, 0 to destroy.` (import the bucket; add versioning and the public access
block; update its tags to the standard ones). After apply, `2025-11.csv` is **still there** and versioning is `Enabled`.

---

### ⭐ Step 6 — Drift: Someone Clicked in the Console

Simulate a colleague "temporarily" suspending versioning on the exports bucket in the console:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0702
aws s3api put-bucket-versioning --bucket "$(terraform output -raw exports_bucket)" --versioning-configuration Status=Suspended
terraform plan -refresh-only
terraform plan | grep -E '~|^Plan:'
terraform apply -auto-approve
aws s3api get-bucket-versioning --bucket "$(terraform output -raw exports_bucket)" --query Status --output text
```

| Command | What it does |
|---|---|
| `plan -refresh-only` | "What changed **outside** Terraform?" Shows `Objects have changed outside of Terraform` and the old → new values; changes nothing |
| `apply -refresh-only` | **Accept** the drift: write reality into the state (then change the code to match, or the next plan reverts it) |
| `plan` / `apply` | **Revert** the drift: put reality back to what the code says |

✅ **Checkpoint:** the refresh-only plan shows `~ status = "Enabled" -> "Suspended"` under `Objects have changed outside of
Terraform`; the normal plan shows `~ status = "Suspended" -> "Enabled"` and `1 to change`; after apply, `Enabled`.

---

### 🚀 Step 7 — Stop Managing Something Without Deleting It  ·  *stretch*

The reports team takes over the legacy bucket's public access block. Hand it back with a `removed` block (Terraform 1.7+):

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0702
python3 - <<'PY'
import re, pathlib
p = pathlib.Path("legacy.tf"); t = p.read_text()
t = re.sub(r'\nresource "aws_s3_bucket_public_access_block" "legacy_reports" \{.*?\n\}\n', "\n", t, flags=re.S)
t += '\nremoved {\n  from = aws_s3_bucket_public_access_block.legacy_reports\n\n  lifecycle {\n    destroy = false\n  }\n}\n'
p.write_text(t)
PY
terraform fmt && terraform plan | grep -E 'no longer be managed|^Plan:'
terraform apply -auto-approve
aws s3api get-public-access-block --bucket "ob-legacy-reports-$ACCOUNT" --query PublicAccessBlockConfiguration.BlockPublicAcls
cd ~/codekerdos/labs/ob-infra && git add labs/0702 && git commit -m "OB-7023: hand the reports bucket's public access block to the reports team" && git push
```

✅ **Checkpoint:** the plan says `will no longer be managed by Terraform` and `0 to destroy`; AWS still answers `true`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The State Is Locked, and Nobody Is Running Anything"  ·  ~12 min

> 🎫 **Incident OB-7024 · from Asha:** "The pipeline runner ran out of memory and was killed in the middle of an apply. Since then
> every plan fails with a lock error. Nobody is running Terraform. Do I delete the state?"

Create the problem: Ravi's small change, applied by a "runner" that is killed while it holds the lock.

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0702
cat > schedule.tf <<'EOF'
resource "aws_ssm_parameter" "export_schedule" {
  name  = "/ob/0702/export-schedule"
  type  = "String"
  value = "02:00 IST"
}
EOF
( sleep 600 | terraform apply -no-color > ~/codekerdos/labs/0702/ci-apply.log 2>&1 & )
until aws s3api head-object --bucket "$STATE_BUCKET" --key labs/0702/terraform.tfstate.tflock >/dev/null 2>&1; do sleep 2; done
pkill -9 -f 'terraform apply -no-color'; pkill -9 -f terraform-provider-aws; sleep 2
echo "💥 the runner was killed while holding the lock"
terraform plan -lock-timeout=5s
```

Investigate, then answer:

1. What does the error say, and where exactly is the lock stored?
2. How do you make sure nobody is really running Terraform before you remove the lock?
3. Remove the lock safely and finish Ravi's change. (Never delete or edit the state file.)

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `Error acquiring the state lock`, with `Lock Info:` `ID` (a UUID), `Path: ob-tfstate-…/labs/0702/terraform.tfstate`,
   `Operation: OperationTypeApply`, `Who:` and `Created:`. The lock is the object `labs/0702/terraform.tfstate.tflock` in the state
   bucket: it was created when the apply started and never removed because the process was killed (`kill -9` gives it no chance
   to clean up).
2. Check that the `Who` and `Created` time match the crashed run, that no Terraform process exists here (`pgrep -fa terraform`
   prints nothing), and in a team, that no pipeline run is in progress. Removing a lock someone **is** using lets two writers corrupt
   the state.
3. Use the lock ID with `force-unlock` (it deletes only the `.tflock`), then plan and apply normally:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0702
pgrep -fa terraform || echo "no terraform process running"
aws s3 ls "s3://$STATE_BUCKET/labs/0702/"
LOCK_ID=$(terraform plan -lock-timeout=1s -no-color 2>&1 | awk '$1 == "ID:" {print $2; exit}')
echo "lock ID: $LOCK_ID"
terraform force-unlock -force "$LOCK_ID"
terraform plan | grep -E '^Plan:'
terraform apply -auto-approve
aws s3 ls "s3://$STATE_BUCKET/labs/0702/"
cd ~/codekerdos/labs/ob-infra && git add labs/0702 && git commit -m "OB-7024: export schedule parameter (after clearing a stale lock)" && git push
```

   `Terraform state has been successfully unlocked!`, then `Plan: 1 to add`, `Apply complete! Resources: 1 added`, and the bucket
   listing shows only `terraform.tfstate` (no `.tflock`). The state was never in danger: the killed apply hadn't written anything,
   and if it had, the bucket's versions would let you go back.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0702/incident.md <<'EOF'
Symptom: <the error, and what it showed>
Cause:   <why the lock was still there>
Fix:     <how you checked it was safe, the command, and the proof>
EOF
vim ~/codekerdos/labs/0702/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0702/incident.md <<'EOF'
Symptom: every plan failed with "Error acquiring the state lock" (Operation OperationTypeApply, created by the killed runner); nobody was running Terraform
Cause:   the apply was killed with SIGKILL while holding the lock, so labs/0702/terraform.tfstate.tflock was never deleted from the state bucket
Fix:     checked pgrep (no terraform running) and the lock's Who/Created; terraform force-unlock -force <ID>; plan 1 to add, applied; no .tflock left in the bucket
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0702/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- One state per **component and environment** (network, app, data × dev, prod): a mistake in one can't touch the others, and plans
  stay fast. Keys are named after folders (`envs/prod/network/terraform.tfstate`).
- The state bucket lives in a dedicated, locked-down account; encryption uses a customer-managed KMS key; access is logged.
- Pipelines, not people, write production state; humans get read-only access. `force-unlock` is an on-call action with a check-list.
- Drift detection runs on a schedule (lab 0706) and opens a ticket; the console is read-only for most people.
- Imports are done with `import` blocks in pull requests, often in bulk with generated configuration, then tidied.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0702
cat > ~/codekerdos/labs/0702/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0702 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0702/verify-result.txt for submission.
# Read-only: it reads your Terraform state, your AWS account, your servers' web pages and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0702; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
RP="$GHUSER/ob-infra"; EX="ob-dev-exports-$ACCOUNT-0702"; LG="ob-legacy-reports-$ACCOUNT"
c_bucket()  { [ "$(a s3api get-bucket-versioning --bucket "$STATE_BUCKET" --query Status --output text)" = Enabled ] && a s3api get-bucket-encryption --bucket "$STATE_BUCKET" | grep -q AES256 \
              && a s3api get-bucket-policy --bucket "$STATE_BUCKET" --query Policy --output text | grep -q DenyInsecureTransport \
              && a s3api get-bucket-lifecycle-configuration --bucket "$STATE_BUCKET" | grep -q expire-old-state-versions \
              && [ "$(a s3api get-public-access-block --bucket "$STATE_BUCKET" --query 'PublicAccessBlockConfiguration.RestrictPublicBuckets' --output text)" = True ]; }
c_boot()    { st bootstrap/terraform.tfstate | res | grep -qx 'aws_s3_bucket.state' && [ ! -f "$INFRA/bootstrap/terraform.tfstate" ]; }
c_prevent() { raw "$RP" bootstrap/state.tf | grep -q 'prevent_destroy = true'; }
c_remote()  { R=$(st labs/0702/terraform.tfstate | res); printf '%s\n' "$R" | grep -qx 'aws_s3_bucket.exports' && printf '%s\n' "$R" | grep -qx 'aws_s3_bucket.legacy_reports'; }
c_versions(){ [ "$(a s3api list-object-versions --bucket "$STATE_BUCKET" --prefix labs/0702/terraform.tfstate --query 'length(Versions[?Key==`labs/0702/terraform.tfstate`])' --output text)" -ge 3 ]; }
c_import()  { [ "$(a s3api get-bucket-versioning --bucket "$LG" --query Status --output text)" = Enabled ] && a s3api get-bucket-tagging --bucket "$LG" --output text | grep -qF "Purpose	monthly-reports" \
              && a s3 ls "s3://$LG/reports/2025-11.csv" >/dev/null; }
c_drift()   { [ "$(a s3api get-bucket-versioning --bucket "$EX" --query Status --output text)" = Enabled ]; }
c_nolock()  { ! a s3 ls "s3://$STATE_BUCKET/labs/0702/" | grep -q tflock && st labs/0702/terraform.tfstate | res | grep -qx 'aws_ssm_parameter.export_schedule'; }
c_git()     { raw "$RP" labs/0702/backend.tf | grep -q 'use_lockfile = true' && raw "$RP" labs/0702/legacy.tf | grep -q '^import {' && raw "$RP" bootstrap/backend.tf | grep -q 'key          = "bootstrap/terraform.tfstate"'; }
c_incident(){ incident "$DIR/incident.md"; }
c_removed() { raw "$RP" labs/0702/legacy.tf | grep -q '^removed {' && ! st labs/0702/terraform.tfstate | res | grep -q 'public_access_block.legacy_reports'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · AWS …${ACCOUNT: -4} · Terraform $(terraform version 2>/dev/null | head -1 | cut -d' ' -f2)"
line "──────────────────────────────────────────────────────────────────────"
check 15 core    "State bucket: versioned, encrypted, TLS-only, expiry" "Step 1" c_bucket
check 10 core    "Bootstrap state migrated into the bucket"             "Step 2: init -migrate-state, then rm the local file" c_boot
check 5  core    "prevent_destroy on the state bucket (in Git)"         "Step 1, then git push (Step 2)" c_prevent
check 10 core    "labs/0702 state in S3: exports + legacy"              "Steps 2 and 5" c_remote
check 5  core    "The state object has 3+ versions"                     "Steps 2, 5, 6: each apply writes a version" c_versions
check 15 core    "Legacy bucket imported: versioned, tagged, data kept" "Step 5" c_import
check 10 core    "Drift reverted: exports versioning Enabled"           "Step 6: terraform apply" c_drift
check 5  core    "No stale lock; Ravi's parameter applied"              "Fix-it" c_nolock
check 10 core    "Backend, import and bootstrap backend in Git"         "git add bootstrap labs/0702 && git push" c_git
check 15 core    "incident.md has Symptom, Cause and Fix"               "Fix-it: fill in all three lines" c_incident
check 10 stretch "removed block: public access block handed back"       "Step 7" c_removed
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0702/verify.sh.tmp ~/codekerdos/labs/0702/verify.sh && chmod +x ~/codekerdos/labs/0702/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0702/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0702/verify.sh
```

| Check | Points |
|---|---|
| State bucket and bootstrap | 30 |
| Remote state, versions, import, drift | 40 |
| Lock cleared, code in Git | 15 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0702/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0702`
3. The links to `bootstrap/` and `labs/0702/` in your `ob-infra` repository

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Error: Backend initialization required` | The backend changed and `init` wasn't run | `terraform init -backend-config="bucket=$STATE_BUCKET"` |
| `The "bucket" attribute is required` | `-backend-config` missing, or `$STATE_BUCKET` empty | `source ~/codekerdos/labs/tf-env.sh` first |
| `AccessDenied … PutObject … tflock` | Your role can read but not write the state prefix | Use your admin SSO session (tf-env.sh) |
| `Instance cannot be destroyed … prevent_destroy` | A plan would destroy the state bucket | That's the protection working: don't remove it unless you really mean to (end of Phase 7) |
| `-generate-config-out` errors: `file already exists` | `generated.tf` from an earlier try | `rm generated.tf` and plan again |
| Import plan wants to **create** the legacy bucket | The `id` in the import block doesn't match the bucket name | `aws s3 ls \| grep legacy` and compare |
| The Fix-it `until` loop never ends | The background apply had nothing to do (no change to wait on) | Ctrl+C; check `schedule.tf` exists and `terraform plan` shows `1 to add`; run the block again |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. Destroy the lab's buckets and parameter. **Keep the state bucket**: every other Phase 7 lab uses it.

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/labs/0702
terraform destroy -auto-approve
aws s3 ls | grep -E '0702|legacy' || echo "lab buckets gone"
aws s3 ls | grep tfstate
```

`Destroy complete!` (the legacy bucket is deleted with its report: it's managed now). The state bucket stays; Mini Project 6 says when
and how to remove it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Remote state (S3, versioned, encrypted, private) lets a team and a pipeline share one truth; `use_lockfile` stops two writers.
- Bootstrap the state bucket with local state, then migrate that state into it; protect it with `prevent_destroy`.
- State is sensitive: never commit it, never edit it by hand; use `state` commands or `moved`/`removed` blocks.
- `import` blocks bring hand-made resources under Terraform without recreating them; `-generate-config-out` drafts the code.
- `plan -refresh-only` reveals drift; then revert it (`apply`) or accept it (`apply -refresh-only` and update the code).
- A stale lock is removed with `force-unlock <ID>` only after proving nobody holds it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- `terraform_remote_state` and other ways for configurations to read each other's outputs (lab 0704, stretch)
- State encryption with a customer-managed KMS key, and cross-account state buckets
- HCP Terraform / Terraform Enterprise workspaces as a backend

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [S3 backend (and `use_lockfile`)](https://developer.hashicorp.com/terraform/language/backend/s3) · [State locking](https://developer.hashicorp.com/terraform/language/state/locking) · [`force-unlock`](https://developer.hashicorp.com/terraform/cli/commands/force-unlock)
- [Import blocks](https://developer.hashicorp.com/terraform/language/import) · [Generating configuration](https://developer.hashicorp.com/terraform/language/import/generating-configuration) · [`removed` blocks](https://developer.hashicorp.com/terraform/language/resources/syntax#removing-resources)
- [Refresh-only mode](https://developer.hashicorp.com/terraform/tutorials/state/refresh) · [`prevent_destroy`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0703 — Modules: a VPC and Web Servers](../session-42-terraform-modules/0703-modules-vpc-ec2.md)
