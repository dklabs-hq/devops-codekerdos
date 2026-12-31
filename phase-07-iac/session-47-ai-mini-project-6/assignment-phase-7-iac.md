# Assignment Phase 7 — Infrastructure as Code for Kirana Express: Build It, Configure It, Destroy It

| Phase | Covers | Effort | Cost | Tools |
|---|---|---|---|---|
| 7 · Infrastructure as Code | Sessions 41–47 · Labs 0701–0714 | 5–6 hours at home (code, tests, design) + one build window of about 2 hours on AWS | 🟢 About ₹10: two t3.micro servers, two public IPs and a small bucket for about 2–3 hours, then destroyed | Terraform 1.17.3, Trivy, Ansible 14.7.0, ansible-lint, AWS CLI, GitHub CLI |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

"Here are the requirements: write the infrastructure as code, prove it's secure, configure the servers, and hand it over" is the
everyday work of a platform engineer. In this assignment you build a production-shaped environment for a client **from requirements**,
in your own repository: Terraform for what exists, Ansible for what's on the servers, quality gates on every change, and a design
document that explains your decisions. You apply it on **real AWS**, prove it works, then **destroy** it and prove that too.

| Deliverable | What you prove | Points |
|---|---|---|
| Repository **`kirana-iac`**: `modules/`, `envs/prod/`, `ansible/`, tests | You turn requirements into reusable, tested, secure Terraform and Ansible | Auto |
| The environment running, checked by `check.sh` | Your code builds a working, secure environment | Auto (60) |
| The environment destroyed, checked by `check.sh --destroyed` | You leave nothing behind | Auto (10) |
| `DESIGN.md` | You can explain and defend your design | Auto + trainer (30) |

### The client

> 🎫 **Ticket KE-701 · from Orbit Bazaar's consulting arm:** "Kirana Express wants their storefront on AWS, built the way we build ours:
> everything from Git, nothing clicked in the console, and an environment they can rebuild or delete in minutes. Their IT person is
> one engineer, so it must be simple to run and hard to get wrong."

**Kirana Express requirements**

| # | Requirement |
|---|---|
| K1 | **Remote state** in your state bucket (`ob-tfstate-<account>-ap-south-1`, from lab 0702), key **`kirana/prod/terraform.tfstate`**, with **S3 locking** (`use_lockfile = true`) and encryption |
| K2 | **Pinned** versions: Terraform `~> 1.17.0`, the AWS provider `~> 6.75.0`; the **lock file** committed; **no** state, plans, `.terraform/` or IP addresses in Git |
| K3 | Your own module **`modules/kirana-web`** for the servers (security group, IAM role and instance profile, instances), with at least **two `validation` blocks** and the outputs **`instance_ids`** and **`public_ips`** (maps by server name). The root calls it with `source = "../../modules/kirana-web"` |
| K4 | A VPC **`10.80.0.0/16`** with **two public subnets in two Availability Zones** (your `modules/network` from lab 0703 is copied in for you) |
| K5 | **Two** servers **`kirana-web-a`** and **`kirana-web-b`**, t3.micro, Ubuntu 24.04 (from the SSM parameter), one per AZ, tag **`Role = web`**, **IMDSv2 required**, **encrypted** root disks, an instance profile |
| K6 | **SSH only from your IP as a `/32`**; HTTP (80) from anywhere; nothing else in |
| K7 | A backups bucket **`kirana-backups-<account>`**: all four public access blocks on, **versioning**, encryption, and a **lifecycle**: objects under `nightly/` expire after **90 days**, old versions after **30 days** |
| K8 | **Least privilege**: the servers' role may only list the backups bucket and read and write objects under **`nightly/`**: no `*` action, no `*` resource, no other bucket, no managed policies |
| K9 | **`default_tags`** on every resource: `Project = kirana-express`, `Environment = prod`, `Owner = <your GitHub user>`, `ManagedBy = terraform` |
| K10 | **Quality gates pass**: `terraform fmt -check -recursive`, `terraform validate`, **`terraform test`** for `modules/kirana-web` (at least **two runs**, one with **`expect_failures`**), and `trivy config` with **no HIGH or CRITICAL** findings (fix them, or record an accepted risk with a `#trivy:ignore:` comment and its reason) |
| K11 | An Ansible role **`roles/kirana_web`** run by `ansible/site.yml` on the group `role_web`: nginx serving a page with **`Kirana Express`** and the **server's name**, **`/healthz`** returning `ok`, the nginx version hidden, and the site config **backed up** to `s3://<backups>/nightly/<server name>/` with the server's role. Variables prefixed `kirana_web_` (the bucket in **`kirana_web_backup_bucket`**). **Idempotent** (`--check` → `changed=0`), **`ansible-lint --profile production`** passes |
| K12 | Ansible finds the servers with the **`aws_ec2`** inventory plugin filtered on `Project = kirana-express`, with **host key checking on** (keys pinned from the EC2 console); and **`DESIGN.md`** documents everything (template provided) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start (at home)

The block creates the repository **`kirana-iac`** on your GitHub account: a `.gitignore` that keeps state, plans and secrets out, your
`modules/network` copied from `ob-infra`, empty folders for the rest and the `DESIGN.md` template. It's safe to run again: it never
overwrites the repository once it exists.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/assignment-p7
cat > ~/codekerdos/labs/assignment-p7/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Assignment Phase 7 — Start here. Creates and publishes kirana-iac (.gitignore, modules/network, folders, DESIGN.md template).
# Never overwrites a repository that already exists.
set -euo pipefail
W="$HOME/codekerdos/labs/assignment-p7"; mkdir -p "$W" && cd "$W"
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
[ -f "$INFRA/modules/network/main.tf" ] || { echo "  ✖ $INFRA/modules/network missing → lab 0703"; exit 1; }
[ -x "$LABS/pin-hostkeys.sh" ] || { echo "  ✖ $LABS/pin-hostkeys.sh missing → lab 0707, Step 1"; exit 1; }
[ -x "$HOME/.local/bin/trivy" ] || { echo "  ✖ Trivy missing → lab 0705, Step 0"; exit 1; }
"$HOME/.local/bin/ansible-lint" --version >/dev/null 2>&1 || { echo "  ✖ ansible-lint missing → lab 0708, Step 4"; exit 1; }
ok "network module, pin-hostkeys.sh, Trivy and ansible-lint found"
REPO="$GHUSER/kirana-iac"
if gh repo view "$REPO" --json name >/dev/null 2>&1; then
  [ -d kirana-iac/.git ] || gh repo clone "$REPO" kirana-iac -- -q
  ok "$REPO already exists (kept)"
else
  rm -rf kirana-iac && mkdir -p kirana-iac && cd kirana-iac
  mkdir -p modules envs/prod modules/kirana-web/tests ansible/inventory ansible/roles evidence
  cp -r "$INFRA/modules/network" modules/
  cp "$INFRA/.gitignore" "$INFRA/.terraform-version" .
  touch envs/prod/.gitkeep modules/kirana-web/tests/.gitkeep ansible/inventory/.gitkeep ansible/roles/.gitkeep evidence/.gitkeep
cat > DESIGN.md <<'DESIGN_MD'
# Kirana Express on AWS — Infrastructure as Code Design

> Assignment Phase 7. Replace every `<…>` line with your own words. Keep the headings.

## 1. Context and requirements
<who the client is, what they need, and the requirements K1–K12 in one paragraph>

## 2. Architecture
<a mermaid flowchart: the VPC, subnets and AZs, the two servers, the security group, the IAM role, the backups bucket, the state bucket, and where Terraform and Ansible act; then two or three sentences explaining it>

## 3. Terraform layout
<a table: Folder or file | What it holds | Why — then: why a module for the servers, how state and locking work, what the lock file pins>

## 4. Security
<each control and the risk it removes: SSH /32, IMDSv2, encrypted disks, the private bucket, least-privilege IAM, no keys anywhere, pinned host keys; then each accepted Trivy risk and why you accepted it>

## 5. Configuration with Ansible
<the role's tasks and handlers, what makes it idempotent, how the inventory finds the servers, how the backup reaches S3 without keys>

## 6. Quality gates
<fmt, validate, terraform test (what each run proves), trivy config, ansible-lint; what any of them caught while you worked>

## 7. Build, change and destroy
<the exact commands, in order, to build from a fresh clone, configure, change the page, and destroy; how long each took>

## 8. Production gaps and cost
<at least four things you would change for real production (load balancer and HTTPS, private subnets, pipeline with OIDC, separate accounts, monitoring, KMS), and what the build window cost>
DESIGN_MD
cat > README.md <<'README_MD'
# kirana-iac

Infrastructure as code for **Kirana Express** (Assignment Phase 7). Design: [DESIGN.md](DESIGN.md).

| Folder | What |
|---|---|
| `modules/network` | VPC, public subnets in two AZs, internet gateway |
| `modules/kirana-web` | Security group, IAM role and instance profile, web servers |
| `envs/prod` | The production root: backend, providers, backups bucket, the modules |
| `ansible/` | Inventory (aws_ec2), `site.yml`, role `kirana_web` |
| `evidence/` | `check.sh` results (live and destroyed) |

State lives in S3 with locking; credentials are temporary (SSO); nothing secret is committed.
README_MD
  git init -q -b main && git add -A
  GIT_AUTHOR_NAME="Kirana Express" GIT_AUTHOR_EMAIL="it@kirana.example" GIT_COMMITTER_NAME="Kirana Express" \
    GIT_COMMITTER_EMAIL="it@kirana.example" git -c commit.gpgsign=false commit -qm "KE-701: repository layout, network module and design template"
  gh repo create "$REPO" --public --source . --push --description "Kirana Express infrastructure as code — Assignment Phase 7" >/dev/null
  cd "$W"; ok "published https://github.com/$REPO"
fi
echo "READY — work in ~/codekerdos/labs/assignment-p7/kirana-iac"
START_SH
mv ~/codekerdos/labs/assignment-p7/start-lab.sh.tmp ~/codekerdos/labs/assignment-p7/start-lab.sh && chmod +x ~/codekerdos/labs/assignment-p7/start-lab.sh && ~/codekerdos/labs/assignment-p7/start-lab.sh
```

</details>

✅ **Checkpoint:** `network module, pin-hostkeys.sh, Trivy and ansible-lint found`, `published https://github.com/<you>/kirana-iac`, then
`READY`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📐 The Specification

### Part 1 · Terraform (at home, no AWS cost)

Write `modules/kirana-web/` (`versions.tf`, `variables.tf`, `main.tf`, `outputs.tf`, `tests/*.tftest.hcl`) and `envs/prod/`
(`versions.tf` with the backend and provider, `variables.tf`, `main.tf`, `outputs.tf`). Rules:

- `envs/prod` takes `owner`, `admin_cidr` and `ssh_public_key` as variables: `tf-env.sh` fills them (`TF_VAR_…`). No `.tfvars` with your IP.
- `envs/prod/outputs.tf` has **`instance_ids`** and **`public_ips`** (maps by server name, for `pin-hostkeys.sh`) and **`backup_bucket`**.
- The bucket name comes from `data "aws_caller_identity"`, not typed in.
- The servers get **no `user_data`**: Ansible configures them (Part 2).
- Run the gates **before** you apply (K10). In each folder, `init -backend=false` downloads the providers without touching state:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/assignment-p7/kirana-iac
terraform fmt -check -recursive
terraform -chdir=modules/kirana-web init -backend=false >/dev/null && terraform -chdir=modules/kirana-web test
terraform -chdir=envs/prod init -backend=false >/dev/null && terraform -chdir=envs/prod validate
~/.local/bin/trivy config --severity HIGH,CRITICAL --exit-code 1 .
```

> 💡 You've written every piece of this in labs 0701–0706 and 0714. Reuse them; the job is to put them together **from requirements**,
> correctly, and to explain why. Copying `modules/web-server` as a starting point for `kirana-web` is fine: then make it fit K3–K8.

### Part 2 · Ansible (at home)

Write `ansible/ansible.cfg`, `ansible/inventory/aws_ec2.yml`, `ansible/site.yml` and the role `ansible/roles/kirana_web/` (start with
`ansible-galaxy role init --init-path roles kirana_web`, then delete what you don't use). Rules:

- `ansible.cfg` like `ob-infra`'s: user `ubuntu`, key `~/.ssh/ob-iac`, **`host_key_checking = True`**, known hosts
  `~/codekerdos/labs/ob-iac_known_hosts`.
- The backup task uses `amazon.aws.s3_object` with `mode: put`, `overwrite: different` and **`permission: []`** (the bucket enforces
  owner-only access, so no ACL is sent and the role needs no `s3:PutObjectAcl`).
- Lint before you have servers: `cd ansible && ansible-lint --profile production site.yml roles`.

Commit and push Parts 1 and 2, then **`git add envs/prod/.terraform.lock.hcl`** once `init` has created it:

```bash
cd ~/codekerdos/labs/assignment-p7/kirana-iac
git add -A && git status --short
git commit -m "KE-701: Kirana Express Terraform and Ansible" && git push
```

> ⚠️ Read `git status --short` before you commit: if you see a `.tfstate`, `tfplan`, `.terraform/` or a file with your IP, stop and fix
> `.gitignore` first (K2).

### Part 3 · The build window (real AWS, about 2 hours)

Do this in one sitting: the clock (and the cost) starts at `apply`.

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/assignment-p7/kirana-iac/envs/prod
terraform init -backend-config="bucket=$STATE_BUCKET" -migrate-state
terraform plan -out=tfplan | grep -E '^Plan:'
terraform apply tfplan | tail -3
~/codekerdos/labs/pin-hostkeys.sh .
cd ../../ansible
ansible-inventory --graph role_web
ansible-playbook site.yml -e "kirana_web_backup_bucket=$(terraform -chdir=../envs/prod output -raw backup_bucket)"
ansible-playbook site.yml -e "kirana_web_backup_bucket=$(terraform -chdir=../envs/prod output -raw backup_bucket)" --check
```

Then:

1. Open both URLs (`terraform -chdir=../envs/prod output urls`): each page names its own server.
2. Run `check.sh` (see *Check Your Work*). Fix anything ❌ **in code**, push, apply or run the playbook again, check again.
3. Copy the result into the repository: `cp ~/codekerdos/labs/assignment-p7/assignment-result.txt ~/codekerdos/labs/assignment-p7/kirana-iac/evidence/live-result.txt`.

### Part 4 · Destroy (the same day)

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/assignment-p7/kirana-iac/envs/prod
terraform destroy -auto-approve | tail -1
~/codekerdos/labs/assignment-p7/check.sh --destroyed
cp ~/codekerdos/labs/assignment-p7/destroyed/assignment-result.txt ../../evidence/destroyed-result.txt
cd ../.. && git add evidence && git commit -m "KE-701: evidence (live and destroyed)" && git push
```

### Part 5 · Document it: `DESIGN.md`

Fill in all **8 sections** of the template (no `<…>` line left), **at least 700 words**, with a ` ```mermaid ` **`flowchart`** in
section 2 and every requirement K1–K12 visibly addressed. Push it before you submit.

### Stretch goals

| # | Goal |
|---|---|
| S1 | A **`check` block** in `envs/prod` that asks a server for `/healthz` after every plan and apply (lab 0705), with the `http` provider pinned |
| S2 | A **rolling** play: `serial: 1` and `max_fail_percentage: 0` in `site.yml`, so a bad change stops at the first server (lab 0708) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Check Your Work

Run it **twice**: with the environment running (Part 3), and after `destroy` with `--destroyed` (Part 4). It reads your repository on
GitHub, your state, your AWS account and your servers' pages; the gates and the Ansible check run on a fresh clone and your local copy.

<details>
<summary>👉 <b>Click to view</b> — create <code>check.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/assignment-p7
cat > ~/codekerdos/labs/assignment-p7/check.sh.tmp <<'CHECK_SH'
#!/usr/bin/env bash
# Assignment Phase 7 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/assignment-p7/assignment-result.txt for submission.
# Read-only: it reads your assignment repository, its Terraform state, your AWS account and your servers' web pages; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=assignment-p7; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
MODE=live; [ "${1:-}" = "--destroyed" ] && MODE=destroyed
[ "$MODE" = destroyed ] && DIR="$DIR/destroyed" && mkdir -p "$DIR"
export PATH="$HOME/.local/bin:$PATH"
eval "$(aws configure export-credentials --format env 2>/dev/null)" 2>/dev/null || true
RP="$GHUSER/kirana-iac"; K="$HOME/codekerdos/labs/assignment-p7/kirana-iac"; BK="kirana-backups-$ACCOUNT"; P=kirana-express
S=$(st kirana/prod/terraform.tfstate); R=$(printf '%s' "$S" | res)
TMPD=$(mktemp -d); trap 'rm -rf "$TMPD"' EXIT; CL="$TMPD/kirana-iac"
[ "$MODE" = live ] && { gh repo clone "$RP" "$CL" -- -q --depth 1 >/dev/null 2>&1 || mkdir -p "$CL"; }
IJ=$(a ec2 describe-instances --filters Name=tag:Project,Values=$P Name=instance-state-name,Values=running --output json)
ij() { printf '%s' "$IJ" | pj "$1"; }    # ij '<python on d>' → from the running Kirana servers
IDS=$(ij '" ".join(i["InstanceId"] for r in d["Reservations"] for i in r["Instances"])')
c_state()   { [ -n "$S" ] && [ "$(printf '%s\n' "$R" | grep -c .)" -ge 15 ] && grep -qE 'use_lockfile *= *true' "$CL/envs/prod/versions.tf" \
              && grep -q 'kirana/prod/terraform.tfstate' "$CL/envs/prod/versions.tf" && grep -qE 'encrypt *= *true' "$CL/envs/prod/versions.tf"; }
c_pins()    { grep -qE 'required_version *= *"~> ?1\.17' "$CL/envs/prod/versions.tf" && grep -qE 'version *= *"~> ?6\.75' "$CL/envs/prod/versions.tf" \
              && grep -q 'hashicorp/aws' "$CL/envs/prod/.terraform.lock.hcl" \
              && [ -z "$(cd "$CL" && git ls-files | grep -E '\.tfstate|(^|/)\.terraform/|tfplan|\.tfvars$')" ] \
              && ! { [ -n "$IDS" ] && grep -rqF -e "$(ij '"\n".join(i.get("PublicIpAddress","999.999.999.999") for r in d["Reservations"] for i in r["Instances"])')" "$CL" --exclude-dir=.git; }; }
c_module()  { M="$CL/modules/kirana-web"; [ "$(cat "$M"/*.tf | grep -c 'validation {')" -ge 2 ] && grep -q 'output "public_ips"' "$M/outputs.tf" \
              && grep -q 'output "instance_ids"' "$M/outputs.tf" && grep -qE 'source *= *"\.\./\.\./modules/kirana-web"' "$CL"/envs/prod/*.tf \
              && printf '%s\n' "$R" | grep -qE '^module\.[A-Za-z0-9_-]+\.aws_instance\.'; }
c_network() { V=$(a ec2 describe-vpcs --filters Name=tag:Project,Values=$P --query 'Vpcs[?CidrBlock==`10.80.0.0/16`].VpcId' --output text); [ -n "$V" ] \
              && [ "$(a ec2 describe-subnets --filters Name=vpc-id,Values="$V" --query 'Subnets[?MapPublicIpOnLaunch].AvailabilityZone' --output text | tr '\t' '\n' | sort -u | grep -c .)" -ge 2 ] \
              && [ -n "$(a ec2 describe-internet-gateways --filters Name=attachment.vpc-id,Values="$V" --query 'InternetGateways[].InternetGatewayId' --output text)" ]; }
c_servers() { [ "$(ij 'sorted(t["Value"] for r in d["Reservations"] for i in r["Instances"] for t in i.get("Tags",[]) if t["Key"]=="Name")')" = "['kirana-web-a', 'kirana-web-b']" ] \
              && [ "$(ij 'sum(1 for r in d["Reservations"] for i in r["Instances"] if i["InstanceType"]=="t3.micro" and i["MetadataOptions"]["HttpTokens"]=="required" and i.get("IamInstanceProfile") and {"Key":"Role","Value":"web"} in i.get("Tags",[]))')" = 2 ] \
              && [ "$(ij 'len({i["Placement"]["AvailabilityZone"] for r in d["Reservations"] for i in r["Instances"]})')" = 2 ] \
              && [ "$(a ec2 describe-volumes --filters Name=attachment.instance-id,Values="${IDS// /,}" --query 'length(Volumes[?!Encrypted])' --output text)" = 0 ]; }
c_ssh()     { G=$(ij '" ".join(sorted({g["GroupId"] for r in d["Reservations"] for i in r["Instances"] for g in i["SecurityGroups"]}))'); [ -n "$G" ] \
              && a ec2 describe-security-groups --group-ids $G --output json | pj 'all(all(rg["CidrIp"].endswith("/32") for rg in p.get("IpRanges",[])) and not p.get("Ipv6Ranges") and p.get("FromPort")==22 or p.get("FromPort")==80 and p.get("ToPort")==80 for s in d["SecurityGroups"] for p in s["IpPermissions"]) and any(p.get("FromPort")==22 for s in d["SecurityGroups"] for p in s["IpPermissions"])' | grep -qx True; }
c_bucket()  { [ "$(a s3api get-public-access-block --bucket "$BK" --query 'PublicAccessBlockConfiguration.[BlockPublicAcls,BlockPublicPolicy,IgnorePublicAcls,RestrictPublicBuckets]' --output text)" = "True	True	True	True" ] \
              && [ "$(a s3api get-bucket-versioning --bucket "$BK" --query Status --output text)" = Enabled ] && a s3api get-bucket-encryption --bucket "$BK" >/dev/null \
              && a s3api get-bucket-lifecycle-configuration --bucket "$BK" --output json | pj 'any(r["Status"]=="Enabled" and r.get("Filter",{}).get("Prefix")=="nightly/" and r.get("Expiration",{}).get("Days")==90 for r in d["Rules"]) and any(r["Status"]=="Enabled" and r.get("NoncurrentVersionExpiration",{}).get("NoncurrentDays")==30 for r in d["Rules"])' | grep -qx True; }
c_iam()     { PR=$(ij '[i["IamInstanceProfile"]["Arn"].split("/")[-1] for r in d["Reservations"] for i in r["Instances"]][0]'); ROLE=$(a iam get-instance-profile --instance-profile-name "$PR" --query 'InstanceProfile.Roles[0].RoleName' --output text); \
              [ -n "$ROLE" ] && [ "$(a iam list-attached-role-policies --role-name "$ROLE" --query 'length(AttachedPolicies)' --output text)" = 0 ] && N=0 && \
              for PN in $(a iam list-role-policies --role-name "$ROLE" --query 'PolicyNames' --output text); do \
                a iam get-role-policy --role-name "$ROLE" --policy-name "$PN" --query PolicyDocument --output json | pj 'all(s["Effect"]=="Allow" and not [x for x in ([s["Action"]] if isinstance(s["Action"],str) else s["Action"]) if not x in ("s3:ListBucket","s3:GetObject","s3:PutObject")] and all(r.startswith("arn:aws:s3:::'"$BK"'") and (r.endswith("'"$BK"'") or "/nightly/" in r) for r in ([s["Resource"]] if isinstance(s["Resource"],str) else s["Resource"])) for s in d["Statement"])' | grep -qx True || return 1; N=$((N+1)); done; [ "$N" -ge 1 ]; }
c_tags()    { [ "$(a resourcegroupstaggingapi get-resources --tag-filters Key=Project,Values=$P Key=ManagedBy,Values=terraform Key=Environment,Values=prod Key=Owner,Values="$GHUSER" --query 'length(ResourceTagMappingList)' --output text)" -ge 10 ]; }
c_gates()   { [ -d "$CL/modules" ] && (cd "$CL" && terraform fmt -check -recursive >/dev/null) \
              && [ "$(cat "$CL"/modules/kirana-web/tests/*.tftest.hcl | grep -c '^run "')" -ge 2 ] && grep -q 'expect_failures' "$CL"/modules/kirana-web/tests/*.tftest.hcl \
              && terraform -chdir="$CL/modules/kirana-web" init -backend=false -input=false >/dev/null && terraform -chdir="$CL/modules/kirana-web" test >/dev/null \
              && terraform -chdir="$CL/envs/prod" init -backend=false -input=false >/dev/null && terraform -chdir="$CL/envs/prod" validate >/dev/null \
              && trivy config --quiet --severity HIGH,CRITICAL --exit-code 1 "$CL" >/dev/null; }
c_site()    { n=0; for NM in kirana-web-a kirana-web-b; do IP=$(ij '[i.get("PublicIpAddress","") for r in d["Reservations"] for i in r["Instances"] if {"Key":"Name","Value":"'"$NM"'"} in i.get("Tags",[])][0]'); \
              P1=$(web "http://$IP/") && printf '%s' "$P1" | grep -q 'Kirana Express' && printf '%s' "$P1" | grep -q "$NM" && [ "$(web "http://$IP/healthz" | tr -d '[:space:]')" = ok ] \
              && curl -sI --max-time 8 "http://$IP/" | grep -qiE '^server: nginx[[:space:]]*$' && [ "$(a s3api list-objects-v2 --bucket "$BK" --prefix "nightly/$NM/" --query KeyCount --output text)" -ge 1 ] && n=$((n+1)); done; [ "$n" -eq 2 ]; }
c_idem()    { [ "$(git -C "$K" rev-parse HEAD 2>/dev/null)" = "$(g "repos/$RP/commits/main" --jq .sha)" ] \
              && O=$(cd "$K/ansible" && ansible-playbook site.yml -e "kirana_web_backup_bucket=$BK" --check 2>/dev/null) \
              && [ "$(printf '%s\n' "$O" | grep -cE '^kirana-web-[ab] +: ok=[0-9]+ +changed=0 +unreachable=0 +failed=0')" -eq 2 ] \
              && (cd "$CL/ansible" && ansible-lint --profile production site.yml roles >/dev/null 2>&1) && grep -rq 'kirana_web_backup_bucket' "$CL/ansible/roles/kirana_web/defaults"; }
c_inventory(){ grep -q 'plugin: amazon.aws.aws_ec2' "$CL/ansible/inventory/aws_ec2.yml" && grep -q "$P" "$CL/ansible/inventory/aws_ec2.yml" \
              && grep -qiE '^host_key_checking *= *true' "$CL/ansible/ansible.cfg" && ! grep -rqiE 'StrictHostKeyChecking=no|host_key_checking *= *false' "$CL" --exclude-dir=.git; }
c_design()  { M="$CL/DESIGN.md"; [ "$(grep -c '^## [1-8]\. ' "$M")" -ge 8 ] && [ "$(wc -w < "$M")" -ge 700 ] && grep -q '```mermaid' "$M" && grep -q 'flowchart' "$M" && ! grep -qE '^<.*>$' "$M"; }
c_s1()      { grep -qE '^check "' "$CL"/envs/prod/*.tf && grep -q 'hashicorp/http' "$CL/envs/prod/.terraform.lock.hcl"; }
c_s2()      { grep -qE '^ *serial: *1' "$CL/ansible/site.yml" && grep -qE '^ *max_fail_percentage: *0' "$CL/ansible/site.yml"; }
d_state()   { [ -n "$S" ] && [ -z "$R" ]; }
d_aws()     { [ "$(a ec2 describe-instances --filters Name=tag:Project,Values=$P Name=instance-state-name,Values=pending,running,stopping,stopped --query 'length(Reservations[].Instances[])' --output text)" = 0 ] \
              && [ "$(a ec2 describe-vpcs --filters Name=tag:Project,Values=$P --query 'length(Vpcs)' --output text)" = 0 ]; }
d_bucket()  { ! aws s3api head-bucket --bucket "$BK" >/dev/null 2>&1 && [ "$(a ec2 describe-key-pairs --filters Name=key-name,Values='kirana-*' --query 'length(KeyPairs)' --output text)" = 0 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Assignment Phase 7 · check.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · AWS …${ACCOUNT: -4}"
line "──────────────────────────────────────────────────────────────────────"
line "Mode: $MODE"
if [ "$MODE" = live ]; then
check 5  core    "K1 remote state, S3 locking, encrypted"            "K1: backend in envs/prod/versions.tf; terraform init -backend-config=…" c_state
check 5  core    "K2 pins, lock file in Git, no state/plans/IPs"     "K2: git add envs/prod/.terraform.lock.hcl; .gitignore" c_pins
check 5  core    "K3 module kirana-web: 2+ validations, outputs"     "K3" c_module
check 4  core    "K4 VPC 10.80.0.0/16, public subnets in 2 AZs"      "K4" c_network
check 5  core    "K5 2 servers: names, t3.micro, IMDSv2, encrypted"  "K5" c_servers
check 3  core    "K6 SSH only from a /32, HTTP 80, nothing else"     "K6" c_ssh
check 5  core    "K7 backups bucket: private, versioned, lifecycle"  "K7: nightly/ 90 days, old versions 30 days" c_bucket
check 5  core    "K8 servers' role: least privilege on nightly/"     "K8: no *, no managed policies" c_iam
check 3  core    "K9 default_tags on 10+ resources"                  "K9" c_tags
check 5  core    "K10 gates: fmt, test, validate, trivy"             "K10: run the Part 1 gate commands" c_gates
check 5  core    "K11 both pages, /healthz, version hidden, backups" "K11: run site.yml with kirana_web_backup_bucket" c_site
check 5  core    "K11 idempotent (--check) and lint, code pushed"    "K11: git push; ansible-playbook … --check" c_idem
check 3  core    "K12 aws_ec2 inventory, host key checking on"       "K12" c_inventory
check 2  core    "K12 DESIGN.md: 8 sections, 700+ words, flowchart"  "Part 5" c_design
check 5  stretch "S1 check block with the http provider pinned"      "S1" c_s1
check 5  stretch "S2 rolling play: serial 1, max_fail_percentage 0"  "S2" c_s2
else
check 4  core    "State kept, and empty (everything destroyed)"      "Part 4: terraform destroy in envs/prod" d_state
check 3  core    "No Kirana servers or VPC left"                     "Part 4" d_aws
check 3  core    "Backups bucket and key pair gone"                  "Part 4 (force_destroy, or empty the bucket first)" d_bucket
fi
line "──────────────────────────────────────────────────────────────────────"
line "Automatic checks: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX   ·   The trainer marks the rest (see Rubric)"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/assignment-result.txt"; echo "Saved to $DIR/assignment-result.txt"
CHECK_SH
mv ~/codekerdos/labs/assignment-p7/check.sh.tmp ~/codekerdos/labs/assignment-p7/check.sh && chmod +x ~/codekerdos/labs/assignment-p7/check.sh
echo "✔ check.sh created. Run it with: ~/codekerdos/labs/assignment-p7/check.sh"
```

</details>

```bash
~/codekerdos/labs/assignment-p7/check.sh
```

The live result is saved in `~/codekerdos/labs/assignment-p7/assignment-result.txt`, the destroyed one in
`~/codekerdos/labs/assignment-p7/destroyed/assignment-result.txt`. Both go into `evidence/` in your repository.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📊 Rubric (100 points)

| Area | Points | Full marks look like |
|---|---|---|
| Automatic checks, live | 60 | Every core line of `check.sh` is ✅ |
| Automatic checks, destroyed | 10 | Every core line of `check.sh --destroyed` is ✅ |
| Design reasoning | 15 | Each resource and setting tied to a requirement (K1–K12); honest trade-offs (public subnets, no load balancer, SSE-S3 instead of KMS, one environment) |
| Security thinking | 10 | Every control explained with the risk it removes; accepted Trivy risks justified; how credentials work end to end without a single key |
| Clarity | 5 | The diagram matches the code; section 7 lets someone else build and destroy it from a fresh clone |

> **Pass mark:** 60 / 100.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📤 Submission

1. The link to your repository `kirana-iac` (code, `DESIGN.md`, `evidence/live-result.txt`, `evidence/destroyed-result.txt`)
2. Screenshots of both `check.sh` results and of one storefront page
3. Stretch: S1 and S2 in the same repository

Submit before **Phase 8** starts. With Mini Project 6 this is a strong portfolio pair: "I build tested, secure AWS environments from
requirements with Terraform and Ansible, and I can rebuild or remove them in minutes."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Error acquiring the state lock` | An earlier run was interrupted | Lab 0702's Fix-it: make sure nothing runs, then `terraform force-unlock <ID>` |
| `Backend configuration changed` on `init` | You ran `init -backend=false` for the gates first | `terraform init -backend-config="bucket=$STATE_BUCKET" -migrate-state` (Part 3 does this) |
| `Invalid value for variable … admin_cidr` | Your IP changed, or `tf-env.sh` wasn't sourced | `source ~/codekerdos/labs/tf-env.sh` |
| Trivy reports HIGH findings you accept | Every public web server has some | Fix what you can; record the rest with `#trivy:ignore:<ID>` above the resource, the reason on the line before (lab 0705) |
| `Host key verification failed` | Servers rebuilt since you pinned | `~/codekerdos/labs/pin-hostkeys.sh ../envs/prod` |
| `AccessDenied` on the backup task | The policy grants the bucket ARN for object actions, or `permission: []` is missing (an ACL needs `s3:PutObjectAcl`) | Objects are `arn:aws:s3:::bucket/nightly/*` (lab 0714's Fix-it); add `permission: []` |
| `boto3 < 1.38.23 is not supported or tested` | Ubuntu's `python3-boto3` is older | A warning; `s3_object put` works |
| `check.sh`: K11 idempotent ❌, `changed=1` on the backup | The config was changed by hand on a server, or the template changes on every run | Run the playbook again; never edit servers by hand; no timestamps in templates |
| `check.sh`: K2 ❌ | The lock file isn't committed, or an IP address is in a committed file | `git add envs/prod/.terraform.lock.hcl`; move IPs to `TF_VAR_…` |
| `destroy` fails: `BucketNotEmpty` | The backups bucket has objects and no `force_destroy` | Add `force_destroy = true`, `apply`, then `destroy` (or empty all versions first) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup — End of Phase 7

When the assignment is marked, remove what's left of Phase 7: the state bucket and the GitHub OIDC roles in `bootstrap/`. First
make sure **every** configuration whose state is in the bucket has been destroyed:

<details>
<summary>👉 <b>Click to view</b> — create <code>phase7-leftovers.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > ~/codekerdos/labs/phase7-leftovers.sh.tmp <<'LEFT_SH'
#!/usr/bin/env bash
# phase7-leftovers.sh — lists every state file in your state bucket with how many resources it still manages. Read-only.
set -euo pipefail
. "$HOME/codekerdos/labs/tf-env.sh" >/dev/null
for KEY in $(aws s3api list-objects-v2 --bucket "$STATE_BUCKET" --query 'Contents[?ends_with(Key, `.tfstate`)].Key' --output text); do
  N=$(aws s3 cp "s3://$STATE_BUCKET/$KEY" - | python3 -c 'import json,sys; print(sum(len(r["instances"]) for r in json.load(sys.stdin).get("resources",[]) if r["mode"]=="managed"))')
  printf '%4s resources  %s\n' "$N" "$KEY"
done
LEFT_SH
mv ~/codekerdos/labs/phase7-leftovers.sh.tmp ~/codekerdos/labs/phase7-leftovers.sh && chmod +x ~/codekerdos/labs/phase7-leftovers.sh && echo "✔ phase7-leftovers.sh created"
```

</details>

```bash
~/codekerdos/labs/phase7-leftovers.sh
```

Every line must show **`0 resources`** except `bootstrap/terraform.tfstate`. For any other line, `cd` to that folder in `ob-infra`
(the key shows it, for example `envs/dev`), `source ~/codekerdos/labs/tf-env.sh`, and run `terraform destroy`. For workspace keys
(`env:/<workspace>/…`), select the workspace first.

Then remove the bootstrap: move its state back to your laptop (the bucket can't hold the state of its own deletion), allow the bucket to
be deleted, and destroy:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/bootstrap
git rm -q backend.tf
terraform init -migrate-state -force-copy | grep -E 'Successfully|local'
sed -i 's/prevent_destroy = true/prevent_destroy = false/' state.tf
sed -i 's/^  bucket = "ob-tfstate-/  force_destroy = true\n  bucket        = "ob-tfstate-/' state.tf
terraform fmt state.tf && terraform apply -auto-approve | grep -E 'force_destroy|Apply complete'
terraform destroy -auto-approve | tail -1
aws s3api head-bucket --bucket "$STATE_BUCKET" 2>&1 | grep -q 'Not Found' && echo "✔ state bucket gone"
rm -f terraform.tfstate terraform.tfstate.backup
cd .. && git add -A bootstrap && git commit -m "OB-7199: end of Phase 7: bootstrap destroyed" && git push
```

✅ **Checkpoint:** `Successfully migrated` to `local`; `force_destroy` changed, `Apply complete! … 1 changed`; `Destroy complete!`;
`✔ state bucket gone`. The OIDC provider and both roles went with it. Keep the repositories: they're your portfolio, and a fresh
`bootstrap` apply recreates everything when you need it.

> ⚠️ Delete the local state files **only after** `Destroy complete!`: until then they are the only record of what exists.
