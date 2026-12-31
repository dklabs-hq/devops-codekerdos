# 0705 — Guard Rails and Tests

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 7 · Infrastructure as Code | 43 · Terraform in Production | ⭐ Core 45 min · 🚀 Stretch 10 min | 🟢 About ₹1: the dev environment (one t3.micro), kept running for lab 0706 | Terraform 1.17.3 (`fmt`, `validate`, `test`), Trivy 0.75.0 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

A plan shows **what** will change; it doesn't tell you whether the change is **safe**, **secure** or **what you meant**. Teams put
guard rails at every layer, cheapest first:

| Layer | Catches | Runs | Tool |
|---|---|---|---|
| Format | Style noise in reviews | Seconds, no AWS | `terraform fmt -check -recursive` |
| Validate | Syntax, wrong types, unknown arguments, broken references | Seconds, no AWS | `terraform validate` |
| **Unit tests** | A module that no longer does what it promises (sizes, counts, secure defaults) | Seconds, **no AWS** (mock provider) | `terraform test` |
| **Misconfiguration scan** | Insecure settings: open SSH, public buckets, unencrypted disks, wildcard IAM | Seconds, no AWS | `trivy config` (from Phase 5) |
| Input validation, pre/postconditions | Bad values; assumptions that don't hold (ARM type with an amd64 AMI) | At plan/apply | `validation`, `precondition`, `postcondition` |
| **Check blocks** | The infrastructure exists but the service doesn't work | After every plan/apply | `check { assert … }` |
| Policy as code | Organisation rules ("no public buckets in prod") | In the pipeline | OPA/Conftest, Sentinel, Terraform Policy (not in this course) |

> 💡 **Analogy:** building inspection. A **spell-check** on the drawing (fmt/validate), a **scale model** that must pass tests
> (terraform test), a **safety inspector** with a checklist (Trivy), **sensors** that refuse impossible orders (conditions), and a
> **smoke alarm** that keeps checking after people move in (check blocks).

![Guard rails: from left to right, fmt and validate, terraform test with a mock provider, trivy config with accepted risks recorded next to the code, variable validation and pre/postconditions at plan time, and check blocks that test the running service after apply; the first four need no AWS account and run on every pull request](images/0705-guardrails.svg)

### Accepting a risk is a decision, not a silence

Some findings are true but **acceptable**: a public web shop must open port 80 to the internet. The professional answer is to
record the decision **next to the code**, with the reason, so a reviewer sees it:

```hcl
# Accepted risk (Trivy AVD-AWS-0164): public web subnets by design; the servers need public IPs.
#trivy:ignore:AVD-AWS-0164
resource "aws_subnet" "public" {
```

Your modules from lab 0703 already carry three of these. Today you check them, find the rest, and decide.

### Your scenario

> 🎫 **Ticket OB-7051 · from Meera:** "Before infrastructure changes go through a pipeline, I want proof the modules do what they
> promise, a security scan with every finding either fixed or justified, and a check that tells us when a server stops answering."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Run format, validation and misconfiguration checks that need no AWS account
- Write `terraform test` files with a mock provider, assertions and expected failures
- Triage Trivy findings: fix them, or accept them with a recorded reason
- Use variable validation, preconditions and postconditions, and explain when each runs
- Add a `check` block that tests the running service after every apply

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0704](../session-42-terraform-modules/0704-environments-workspaces.md) | `envs/dev` in your repository (destroyed at the end of 0704: you apply it again today) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

The block installs **Trivy 0.75.0** into `~/.local/bin` (checksum-verified, like Terraform).

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0705
cat > ~/codekerdos/labs/0705/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0705 — Start here. Checks Terraform and AWS, installs Trivy 0.75.0 (checksum-verified), updates ob-infra.
# Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0705"; mkdir -p "$W" && cd "$W"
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
[ -f "$INFRA/envs/dev/main.tf" ] || { echo "  ✖ envs/dev missing → lab 0704, Step 1"; exit 1; }
TRV=0.75.0
case "$(uname -s)-$(uname -m)" in
  Linux-x86_64) PKG="trivy_${TRV}_Linux-64bit.tar.gz" ;; Linux-aarch64) PKG="trivy_${TRV}_Linux-ARM64.tar.gz" ;;
  Darwin-arm64) PKG="trivy_${TRV}_macOS-ARM64.tar.gz" ;; Darwin-x86_64) PKG="trivy_${TRV}_macOS-64bit.tar.gz" ;;
  *) echo "  ✖ unsupported system $(uname -sm)"; exit 1 ;;
esac
if [ "$("$HOME/.local/bin/trivy" --version 2>/dev/null | head -1)" = "Version: $TRV" ]; then ok "Trivy $TRV already installed"
else
  T=$(mktemp -d); B="https://github.com/aquasecurity/trivy/releases/download/v$TRV"
  curl -fsSLo "$T/$PKG" "$B/$PKG" && curl -fsSLo "$T/checksums.txt" "$B/trivy_${TRV}_checksums.txt"
  EXP=$(grep " $PKG\$" "$T/checksums.txt" | cut -d' ' -f1); GOT=$( (sha256sum "$T/$PKG" 2>/dev/null || shasum -a 256 "$T/$PKG") | cut -d' ' -f1)
  [ -n "$EXP" ] && [ "$EXP" = "$GOT" ] || { echo "  ✖ checksum mismatch for $PKG: stop and tell the trainer"; exit 1; }
  tar -xzf "$T/$PKG" -C "$HOME/.local/bin" trivy && rm -rf "$T"
  ok "installed $("$HOME/.local/bin/trivy" --version | head -1) (checksum matches)"
fi
echo "READY — run: source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra"
START_SH
mv ~/codekerdos/labs/0705/start-lab.sh.tmp ~/codekerdos/labs/0705/start-lab.sh && chmod +x ~/codekerdos/labs/0705/start-lab.sh && ~/codekerdos/labs/0705/start-lab.sh
```

</details>

✅ **Checkpoint:** `installed Version: 0.75.0 (checksum matches)`, `READY`.

---

### ⭐ Step 1 — Format and Validate Everything

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra
terraform fmt -check -recursive -diff && echo "fmt: clean"
terraform -chdir=envs/dev init -backend-config="bucket=$STATE_BUCKET" >/dev/null && terraform -chdir=envs/dev validate
terraform -chdir=modules/network init -backend=false >/dev/null && terraform -chdir=modules/network validate
```

| Flag | Meaning |
|---|---|
| `fmt -check -recursive -diff` | Don't rewrite; exit 1 and show the diff if any file isn't formatted (CI mode) |
| `-chdir=DIR` | Run as if you `cd`'d there (handy in scripts and pipelines) |
| `init -backend=false` | Download providers for a module that has no backend of its own |

✅ **Checkpoint:** `fmt: clean` and two `Success! The configuration is valid.` (If `fmt` prints a diff, run `terraform fmt -recursive`,
look at what changed, and commit it.)

---

### ⭐ Step 2 — Unit Tests for the Network Module

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/modules/network
cat > tests/network.tftest.hcl <<'EOF'
# Unit tests: no AWS account needed. mock_provider fakes the AWS provider; command = plan never creates anything.
mock_provider "aws" {
  mock_data "aws_availability_zones" {
    defaults = {
      names = ["ap-south-1a", "ap-south-1b", "ap-south-1c"]
    }
  }
}

variables {
  name = "test"
  cidr = "10.99.0.0/16"
}

run "two_azs_by_default" {
  command = plan

  assert {
    condition     = length(aws_subnet.public) == 2 && length(aws_subnet.private) == 2
    error_message = "Expected 2 public and 2 private subnets by default."
  }

  assert {
    condition     = alltrue([for s in aws_subnet.public : endswith(s.cidr_block, "/24")])
    error_message = "Every public subnet must be a /24."
  }

  assert {
    condition     = aws_subnet.public["ap-south-1a"].cidr_block == "10.99.0.0/24" && aws_subnet.private["ap-south-1a"].cidr_block == "10.99.10.0/24"
    error_message = "Subnet ranges changed: public must start at 10.x.0.0/24 and private at 10.x.10.0/24."
  }
}

run "no_private_subnets" {
  command = plan

  variables {
    enable_private = false
  }

  assert {
    condition     = length(aws_subnet.private) == 0 && length(aws_route_table.private) == 0
    error_message = "enable_private = false must create no private subnets and no private route table."
  }
}

run "rejects_a_bad_cidr" {
  command = plan

  variables {
    cidr = "10.99.0.0/24"
  }

  expect_failures = [var.cidr]
}
EOF
terraform test
```

| Piece | What it does |
|---|---|
| `mock_provider "aws"` | A fake AWS provider: no credentials, no API calls; computed values are invented. `mock_data` gives a data source the values you choose (three AZs) |
| `variables { … }` | Inputs for every `run`; a `run` can override them |
| `run "…" { command = plan }` | Plans the module and evaluates the assertions against the plan |
| `assert { condition … error_message … }` | Fails the test with your message when the condition is false |
| `expect_failures = [var.cidr]` | This run **passes only if** the `cidr` validation rejects the input: tests the guard itself |

✅ **Checkpoint:** `tests/network.tftest.hcl... pass` with `run "two_azs_by_default"... pass`, `run "no_private_subnets"... pass`,
`run "rejects_a_bad_cidr"... pass`, and `Success! 3 passed, 0 failed.`

---

### ⭐ Step 3 — Scan and Triage

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra
trivy config --severity HIGH,CRITICAL --exit-code 1 modules && echo "modules: no open HIGH/CRITICAL findings"
trivy config --severity HIGH,CRITICAL --show-suppressed modules | grep -iE 'AVD-|suppressed|ignored' | head
trivy config --severity HIGH,CRITICAL . 2>/dev/null | grep -E '^(AVD|AWS)-|^[a-z].*\.tf \(terraform\)' | sort | uniq -c | head -20
```

The modules pass, and `--show-suppressed` lists the three **accepted** risks. The whole repository has more: the lab configurations
and the bootstrap (for example buckets encrypted with AWS's key instead of a customer-managed KMS key). Decide each one, and record
the decision in `triage.md`, one finding per line:

```bash
cat > ~/codekerdos/labs/0705/triage.md <<'EOF'
<ID> · <file> · <fix | accept> · <the reason, in one sentence>
<ID> · <file> · <fix | accept> · <the reason, in one sentence>
<ID> · <file> · <fix | accept> · <the reason, in one sentence>
EOF
vim ~/codekerdos/labs/0705/triage.md
```

<details>
<summary>✅ <b>Click to view</b> — example <code>triage.md</code> (use the IDs <b>your</b> output shows)</summary>

```text
AVD-AWS-0107 · modules/web-server/main.tf · accept · a public shop must accept HTTP from anyone; web_cidrs can narrow it per environment
AVD-AWS-0104 · modules/web-server/main.tf · accept · servers need apt and AWS APIs; production would add VPC endpoints and an egress proxy
AVD-AWS-0164 · modules/network/main.tf · accept · public subnets are only for the web tier; databases go in the private subnets
AVD-AWS-0132 · bootstrap/state.tf · accept · a customer-managed KMS key costs about $1 a month; production state buckets use one
AVD-AWS-0132 · labs/0701/main.tf · accept · a short-lived lab bucket; destroyed after the lab
```

</details>

✅ **Checkpoint:** `modules: no open HIGH/CRITICAL findings`; the suppressed list shows `AVD-AWS-0104`, `AVD-AWS-0107` and
`AVD-AWS-0164`; `triage.md` has at least three decided lines.

---

### ⭐ Step 4 — Conditions and a Check Block on dev

**Validation** runs on input, before anything else:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/envs/dev
terraform plan -var admin_cidr=0.0.0.0/0 2>&1 | grep -A2 'Invalid value'
terraform plan -var instance_type=t4g.micro 2>&1 | grep -A2 'Invalid value'
```

A **check block** keeps testing the result after every plan and apply. Add the HTTP provider and the check, then apply dev:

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
    http = {
      source  = "hashicorp/http"
      version = "~> 3.6.0"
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
cat > checks.tf <<'EOF'
# Continuous validation: after every plan and apply, Terraform requests the first web server's home page.
# A failed check is a warning, not an error: the infrastructure exists, but the site doesn't answer (yet).
check "web_server_answers" {
  data "http" "home" {
    url                = "http://${values(module.web.public_ips)[0]}/"
    request_timeout_ms = 5000
  }

  assert {
    condition     = data.http.home.status_code == 200
    error_message = "The first web server did not answer HTTP 200 on /. Expected until Ansible installs nginx (lab 0707)."
  }
}
EOF
terraform init -backend-config="bucket=$STATE_BUCKET" | grep -i 'hashicorp/http'
terraform apply -auto-approve 2>&1 | grep -E 'Warning: Check block|web_server_answers|did not answer|Apply complete'
cp versions.tf checks.tf ../prod/
cd ~/codekerdos/labs/ob-infra && git add modules envs && git commit -m "OB-7051: module tests, check block on the web servers" && git push
```

| Rule | Runs | Fails |
|---|---|---|
| `validation` (on a variable) | First, on the value alone | The plan stops: `Invalid value for variable` |
| `precondition` (in a resource's `lifecycle`) | Before that resource is planned | The plan stops: `Resource precondition failed` |
| `postcondition` | After the resource is created or read | The apply stops at that resource |
| `check { assert }` | At the end of every plan and apply | **Warning only**: the infrastructure is kept, you're told the service is broken |

✅ **Checkpoint:** both invalid plans stop at `Invalid value for variable`; `init` installs `hashicorp/http v3.6.x`; the apply ends
with `Apply complete! Resources: 14 added` and a `Warning: Check block assertion failed` (or a connection error) for
`web_server_answers`: correct, nothing serves HTTP on the dev server yet (Ansible does that in lab 0707). Keep dev running for lab 0706.

---

### 🚀 Step 5 — Test the Secure Defaults of the Web-Server Module  ·  *stretch*

```bash
source ~/codekerdos/labs/tf-env.sh && mkdir -p ~/codekerdos/labs/ob-infra/modules/web-server/tests && cd ~/codekerdos/labs/ob-infra/modules/web-server
cat > tests/web_server.tftest.hcl <<'EOF'
# Unit tests for the secure defaults. No AWS account needed: the provider and its data sources are mocked.
mock_provider "aws" {
  mock_data "aws_ssm_parameter" {
    defaults = {
      insecure_value = "ami-0123456789abcdef0"
    }
  }

  mock_data "aws_ec2_instance_type" {
    defaults = {
      supported_architectures = ["x86_64"]
    }
  }

  mock_data "aws_iam_policy_document" {
    defaults = {
      json = "{\"Version\":\"2012-10-17\",\"Statement\":[]}"
    }
  }
}

variables {
  name       = "test"
  vpc_id     = "vpc-0123456789abcdef0"
  subnet_ids = ["subnet-0aaaaaaaaaaaaaaaa", "subnet-0bbbbbbbbbbbbbbbb"]
  servers = {
    web-a = 0
    web-b = 1
  }
  key_name   = "test-key"
  admin_cidr = "203.0.113.7/32"
}

run "secure_defaults" {
  command = plan

  assert {
    condition     = alltrue([for i in aws_instance.this : i.metadata_options[0].http_tokens == "required"])
    error_message = "Every server must require IMDSv2 (http_tokens = required)."
  }

  assert {
    condition     = alltrue([for i in aws_instance.this : i.root_block_device[0].encrypted])
    error_message = "Every root disk must be encrypted."
  }

  assert {
    condition     = aws_instance.this["web-a"].subnet_id != aws_instance.this["web-b"].subnet_id
    error_message = "web-a and web-b must be in different subnets (different AZs)."
  }
}

run "rejects_ssh_from_everywhere" {
  command = plan

  variables {
    admin_cidr = "0.0.0.0/0"
  }

  expect_failures = [var.admin_cidr]
}
EOF
terraform init -backend=false >/dev/null && terraform test
cd ~/codekerdos/labs/ob-infra && git add modules/web-server/tests && git commit -m "OB-7052: tests for the web-server secure defaults" && git push
```

✅ **Checkpoint:** `Success! 2 passed, 0 failed.` Change `http_tokens = "required"` to `"optional"` in `main.tf` and run
`terraform test` again: the first run fails with your message. Put it back.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "A Harmless Refactor"  ·  ~12 min

> 🎫 **Incident OB-7053 · from Ravi:** "I made the subnets bigger so we never run out of IPs: one character in the network module.
> It validates, it's formatted, and the plan looks fine to me. Can I merge?"

Create the problem (Ravi's change):

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/modules/network
sed -i 's/cidrsubnet(var.cidr, 8, i)/cidrsubnet(var.cidr, 4, i)/' main.tf
git diff --stat
terraform fmt -check && terraform validate
terraform test
terraform -chdir=../../envs/dev plan 2>/dev/null | grep -E 'forces replacement|must be replaced|^Plan:' | head -8
```

Investigate, then answer:

1. What did `fmt` and `validate` say, and what did `terraform test` say?
2. What would merging and applying have done to the dev environment?
3. Fix it, prove the tests pass and the dev plan is clean, and record it.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `fmt` and `validate` pass: the code is valid HCL with correct types. `terraform test` fails `run "two_azs_by_default"` with
   **`Every public subnet must be a /24.`** and **`Subnet ranges changed: public must start at 10.x.0.0/24 …`**
   (`Success!` is replaced by `Failure! 2 passed, 1 failed.`). Only a test knows what the module **promises**.
2. A subnet's CIDR can't change in place: the plan shows `cidr_block … forces replacement` on both public subnets, so every server
   in them would be **destroyed and recreated** (new IPs, downtime), and the /20s would no longer match the documented ranges.
3. Revert the change, and run the guard rails again:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/modules/network
git checkout main.tf
terraform test
terraform -chdir=../../envs/dev plan 2>/dev/null | grep -E '^Plan:|No changes'
```

   `Success! 3 passed, 0 failed.` and dev shows `No changes.` (In lab 0706 the pipeline runs these tests on every pull request, so
   Ravi's PR would have been red before anyone reviewed it.)

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0705/incident.md <<'EOF'
Symptom: <what the checks said>
Cause:   <what the change really did>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0705/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0705/incident.md <<'EOF'
Symptom: fmt and validate passed, but terraform test failed two_azs_by_default ("Every public subnet must be a /24", "Subnet ranges changed"); the dev plan showed cidr_block forces replacement
Cause:   cidrsubnet(var.cidr, 4, i) makes /20 subnets instead of /24; a subnet CIDR can't change in place, so the subnets and their servers would be replaced
Fix:     reverted to cidrsubnet(var.cidr, 8, i) (git checkout main.tf); terraform test 3 passed 0 failed; dev plan No changes
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0705/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- The same checks run on every pull request (lab 0706): fmt, validate, tests, a scanner (Trivy, Checkov, tfsec) and often a linter
  (**TFLint** with the AWS ruleset finds invalid instance types and deprecated arguments that `validate` misses).
- Accepted risks are recorded next to the code with a reason and often an **expiry date** (`#trivy:ignore:<id>:exp:2027-06-30`), and
  reviewed regularly.
- Organisation rules are **policy as code** (OPA/Conftest, Sentinel, Terraform Policy): "prod buckets must use a KMS key",
  "only these instance types".
- Integration tests (`terraform test` with `command = apply`, or Terratest) build real infrastructure in a sandbox account and
  destroy it, nightly.
- Check blocks (or external monitoring) watch the running service; cost tools (Infracost) comment the price change on each PR.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0705
cat > ~/codekerdos/labs/0705/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0705 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0705/verify-result.txt for submission.
# Read-only: it reads your Terraform state, your AWS account, your servers' web pages and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0705; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
RP="$GHUSER/ob-infra"; TRIVY="$HOME/.local/bin/trivy"
c_trivy()   { [ "$("$TRIVY" --version 2>/dev/null | head -1)" = "Version: 0.75.0" ]; }
c_fmt()     { terraform fmt -check -recursive "$INFRA" >/dev/null; }
c_test()    { terraform -chdir="$INFRA/modules/network" init -backend=false >/dev/null 2>&1; terraform -chdir="$INFRA/modules/network" test -no-color 2>/dev/null | grep -q '3 passed, 0 failed'; }
c_scan()    { "$TRIVY" config --quiet --severity HIGH,CRITICAL --exit-code 1 "$INFRA/modules" >/dev/null 2>&1; }
c_triage()  { [ "$(grep -ciE '^(AVD|AWS)-[A-Z]*-?[0-9]+ .*(fix|accept)' "$DIR/triage.md")" -ge 3 ] && ! grep -q '<' "$DIR/triage.md"; }
c_check()   { raw "$RP" envs/dev/checks.tf | grep -q 'check "web_server_answers"' && raw "$RP" envs/dev/.terraform.lock.hcl | grep -q 'hashicorp/http'; }
c_dev()     { st envs/dev/terraform.tfstate | res | grep -qF 'module.web.aws_instance.this["web-a"]'; }
c_tests()   { raw "$RP" modules/network/tests/network.tftest.hcl | grep -q 'expect_failures = \[var.cidr\]'; }
c_revert()  { raw "$RP" modules/network/main.tf | grep -q 'cidrsubnet(var.cidr, 8, i)'; }
c_incident(){ incident "$DIR/incident.md"; }
c_webtest() { terraform -chdir="$INFRA/modules/web-server" init -backend=false >/dev/null 2>&1; terraform -chdir="$INFRA/modules/web-server" test -no-color 2>/dev/null | grep -q '2 passed, 0 failed'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · AWS …${ACCOUNT: -4} · Terraform $(terraform version 2>/dev/null | head -1 | cut -d' ' -f2)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "Trivy 0.75.0 installed"                              "Step 0" c_trivy
check 5  core    "terraform fmt: whole repository clean"               "Step 1: terraform fmt -recursive, commit" c_fmt
check 15 core    "Network module tests: 3 passed"                      "Step 2" c_test
check 10 core    "trivy config: modules have no open HIGH/CRITICAL"    "Step 3" c_scan
check 10 core    "triage.md: 3+ findings with a decision"              "Step 3" c_triage
check 10 core    "Check block and http provider lock in Git"           "Step 4, then git push" c_check
check 10 core    "dev applied (for lab 0706)"                          "Step 4: terraform apply" c_dev
check 10 core    "Test file committed"                                 "Step 4: git add modules envs && git push" c_tests
check 10 core    "Network module reverted to /24 subnets"              "Fix-it" c_revert
check 15 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 10 stretch "Web-server module tests: 2 passed"                   "Step 5" c_webtest
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0705/verify.sh.tmp ~/codekerdos/labs/0705/verify.sh && chmod +x ~/codekerdos/labs/0705/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0705/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0705/verify.sh
```

| Check | Points |
|---|---|
| Tools, format, tests | 25 |
| Scan and triage | 20 |
| Check block, dev applied, tests in Git | 30 |
| Fix-it: reverted and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0705/verify-result.txt`
2. `incident.md` and `triage.md` from `~/codekerdos/labs/0705`
3. The link to `modules/network/tests/` in your `ob-infra` repository

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `terraform test`: `Provider requirements cannot be satisfied` | The module wasn't initialised | `terraform init -backend=false` in the module folder |
| A test fails with `Invalid reference` to `aws_subnet.public[…]` | Keys are AZ names (`"ap-south-1a"`), not numbers | Use the keys from the mock: `ap-south-1a` |
| Trivy prints nothing and exits 0 instantly | Wrong folder (no `.tf` files) | Run it from `~/codekerdos/labs/ob-infra` |
| Trivy shows IDs like `AWS-0107` instead of `AVD-AWS-0107` | A different ID style in your output | Use exactly the IDs your Trivy prints, in comments and in `triage.md` |
| `Error: Failed to query available provider packages … http` | `init` not re-run after adding the provider | `terraform init -backend-config="bucket=$STATE_BUCKET"` |
| The check block shows no warning | The server answered (someone installed nginx), or the plan didn't run the check | Fine either way; `terraform plan` shows the check result each time |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. **Keep dev running**: lab 0706 (same session) plans and applies it through the pipeline, and destroys
it at the end. If you're stopping here for the day, destroy it now and lab 0706's start block will tell you to apply it again:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/envs/dev && terraform destroy -auto-approve | tail -1
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Guard rails go cheapest first: fmt → validate → tests → scan → conditions → checks. The first four need no AWS account.
- `terraform test` with a mock provider proves what a module promises, in seconds; `expect_failures` tests the guards themselves.
- Every scanner finding gets a decision: fix it, or accept it next to the code with a reason. Silence is not a decision.
- Validation guards inputs; pre/postconditions guard assumptions; check blocks warn when the running service is broken.
- "It validates and the plan looks fine" isn't a review: only tests know the intent.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- TFLint and its AWS ruleset; Checkov; policy as code (OPA/Conftest, Sentinel, Terraform Policy)
- Integration tests that apply real infrastructure (`command = apply`, Terratest)
- Infracost and other cost estimates on pull requests

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [`terraform test`](https://developer.hashicorp.com/terraform/language/tests) · [Mocks](https://developer.hashicorp.com/terraform/language/tests/mocking) · [`terraform validate`](https://developer.hashicorp.com/terraform/cli/commands/validate) · [`terraform fmt`](https://developer.hashicorp.com/terraform/cli/commands/fmt)
- [Custom conditions](https://developer.hashicorp.com/terraform/language/expressions/custom-conditions) · [Checks](https://developer.hashicorp.com/terraform/language/checks)
- [Trivy: misconfiguration scanning](https://trivy.dev/latest/docs/scanner/misconfiguration/) · [Trivy: ignoring findings](https://trivy.dev/latest/docs/configuration/filtering/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0706 — A Pipeline for Infrastructure](0706-pipeline-oidc.md)
