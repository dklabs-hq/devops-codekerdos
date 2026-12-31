# 0710 — The Image Pipeline: Built in CI, Released by ID, Rolled Out by Terraform

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 7 · Infrastructure as Code | 45 · Golden Images | ⭐ Core 55 min · 🚀 Stretch 10 min | 🟢 About ₹3: one image build in GitHub Actions (~10 minutes of t3.micro), the lab 0709 server for another hour, two snapshots until the cleanup | Packer 1.16.3, GitHub Actions (`hashicorp/setup-packer`), AWS IAM OIDC, SSM Parameter Store, Terraform 1.17.3 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Lab 0709's image was built on **your laptop**: nobody reviewed it, and "which commit is in that AMI?" says `local`. In production
images are built like software releases:

| Stage | What happens | Why |
|---|---|---|
| **Pull request** | `packer init`, `fmt -check`, `validate` | Broken templates never reach `main` |
| **Merge to `main`** (or the monthly schedule) | The build job waits for an approval, assumes a **build-only** role with OIDC, runs `packer build` | Reviewed code only; no AWS keys; a fresh image with the month's patches even when nobody changed anything |
| **Publish** | The new AMI ID goes into SSM Parameter Store: `/orbit/golden-ami/web` | One place says "this is the released image"; Terraform deploys **that**, not "whatever is newest" |
| **Retention** | Keep the newest 3 images, deregister older ones and delete their snapshots | Rollback targets stay; old snapshots stop costing money |
| **Roll out** | `terraform apply`: servers on the old image are **replaced** by servers on the new one | Immutable infrastructure: servers are never patched in place, they're replaced |

```text
 PR ──► validate ──► merge ──► build (environment golden-image, approval) ──► OIDC: ob-packer ──► packer build
                                                                         └─► ssm put-parameter /orbit/golden-ami/web = ami-NEW
 terraform apply (stacks/golden) ─► data.aws_ssm_parameter ─► ami_id changed ─► terraform_data.image updated
                                   ─► aws_instance replaced: create the new server first, then destroy the old one
```

![Image pipeline: a pull request runs packer validate; a merge to main or the monthly schedule runs the build job in the GitHub environment golden-image after an approval; it assumes the build-only role ob-packer with OIDC, runs packer build, writes the new AMI ID to the SSM parameter /orbit/golden-ami/web and deregisters all but the newest three images; Terraform reads the parameter, and because the AMI ID changed, replace_triggered_by replaces the server, creating the new one before destroying the old one](images/0710-image-pipeline.svg)

> 💡 **Analogy:** the SSM parameter is the **shop's price board**. The bakery (pipeline) can bake many batches, but the till
> (Terraform) only ever sells what's written on the board. Changing the board is the release; rolling back is writing the old batch
> number on it again.

### Your scenario

> 🎫 **Ticket OB-7101 · from Meera:** "Images from laptops won't pass the audit. Build them in the pipeline from `main`, with an
> approval, record the commit in every image, publish the released ID somewhere Terraform reads it, keep a few for rollback, and
> rebuild monthly for patches. When a new image is released, servers are **replaced**, not patched."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Create a least-privilege, environment-bound OIDC role for image builds
- Build a GitHub Actions workflow: validate on pull requests, approved builds on `main` and on a schedule, publish, prune
- Release an image by publishing its ID in SSM Parameter Store, and deploy it from Terraform
- Roll out a new image with `replace_triggered_by` and `create_before_destroy`, and explain why `ignore_changes` stopped it
- Read and decode an EC2 `UnauthorizedOperation` from a pipeline

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0709](0709-golden-image-packer.md) | `terraform -chdir=~/codekerdos/labs/ob-infra/stacks/golden output ami_id` prints an `ami-…` and the page answers |
| [0706](../session-43-terraform-production/0706-pipeline-oidc.md) | The OIDC provider exists and the repository variable `AWS_ACCOUNT_ID` is set (`gh variable list`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0710
cat > ~/codekerdos/labs/0710/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0710 — Start here. Checks Terraform, AWS, Packer, the OIDC provider, lab 0709's image and server; updates ob-infra.
# Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0710"; mkdir -p "$W" && cd "$W"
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
[ "$("$HOME/.local/bin/packer" version 2>/dev/null | head -1)" = "Packer v1.16.3" ] || { echo "  ✖ Packer 1.16.3 not found → lab 0709, Step 0"; exit 1; }
ok "Packer v1.16.3"
aws iam list-open-id-connect-providers --output text | grep -c token.actions.githubusercontent.com >/dev/null || { echo "  ✖ no GitHub OIDC provider → lab 0706, Step 1"; exit 1; }
ok "GitHub OIDC provider exists"
gh variable list --repo "$GHUSER/ob-infra" | grep -c '^AWS_ACCOUNT_ID' >/dev/null || { echo "  ✖ repository variable AWS_ACCOUNT_ID missing → lab 0706, Step 2"; exit 1; }
ok "repository variable AWS_ACCOUNT_ID"
N=$(aws ec2 describe-images --owners self --filters Name=tag:Golden,Values=true --query 'length(Images)' --output text)
[ "$N" -ge 1 ] || { echo "  ✖ no golden image → lab 0709, Step 2"; exit 1; }
ok "$N golden image(s) in the account"
if aws s3 cp "s3://$STATE_BUCKET/stacks/golden/terraform.tfstate" - 2>/dev/null | grep -c '"aws_instance"' >/dev/null; then ok "lab 0709's server is running"
else echo "  ⚠ lab 0709's server isn't running: Step 3 creates it again (about 2 minutes)"; fi
gh auth status 2>&1 | grep -c "workflow" >/dev/null || echo "  ⚠ your gh token may lack the 'workflow' scope: if pushing the workflow fails, run  gh auth refresh -s workflow"
echo "READY — run: source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra"
START_SH
mv ~/codekerdos/labs/0710/start-lab.sh.tmp ~/codekerdos/labs/0710/start-lab.sh && chmod +x ~/codekerdos/labs/0710/start-lab.sh && ~/codekerdos/labs/0710/start-lab.sh
```

</details>

✅ **Checkpoint:** `Packer v1.16.3`, `GitHub OIDC provider exists`, `repository variable AWS_ACCOUNT_ID`, `1 golden image(s)` (2 if you
did lab 0709's stretch), `lab 0709's server is running`, `READY`.

---

### ⭐ Step 1 — A Build-Only Role for the Pipeline

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/bootstrap
cat > packer.tf <<'EOF'
# Lab 0710: the golden-image pipeline builds AMIs with this role. Only a job in the GitHub environment golden-image may assume it.
data "aws_iam_policy_document" "packer_trust" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]

    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }

    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }

    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:sub"
      values   = ["repo:${local.repo}:environment:golden-image"]
    }
  }
}

resource "aws_iam_role" "packer" {
  name                 = "ob-packer"
  assume_role_policy   = data.aws_iam_policy_document.packer_trust.json
  max_session_duration = 3600
}

# Packer's documented minimal EC2 permissions for amazon-ebs, plus image deprecation; only in our Region.
data "aws_iam_policy_document" "packer" {
  statement {
    sid = "PackerBuildsInThisRegion"
    actions = [
      "ec2:AttachVolume", "ec2:AuthorizeSecurityGroupIngress", "ec2:CopyImage", "ec2:CreateImage", "ec2:CreateKeyPair",
      "ec2:CreateSecurityGroup", "ec2:CreateSnapshot", "ec2:CreateTags", "ec2:CreateVolume", "ec2:DeleteKeyPair",
      "ec2:DeleteSecurityGroup", "ec2:DeleteSnapshot", "ec2:DeleteVolume", "ec2:DeregisterImage", "ec2:DescribeImageAttribute",
      "ec2:DescribeImages", "ec2:DescribeInstances", "ec2:DescribeInstanceStatus", "ec2:DescribeRegions",
      "ec2:DescribeSecurityGroups", "ec2:DescribeSnapshots", "ec2:DescribeSubnets", "ec2:DescribeTags", "ec2:DescribeVolumes",
      "ec2:DescribeVpcs", "ec2:DetachVolume", "ec2:EnableImageDeprecation", "ec2:GetPasswordData", "ec2:ModifyImageAttribute",
      "ec2:ModifyInstanceAttribute", "ec2:ModifySnapshotAttribute", "ec2:RegisterImage", "ec2:RunInstances",
      "ec2:StopInstances", "ec2:TerminateInstances",
    ]
    resources = ["*"]

    condition {
      test     = "StringEquals"
      variable = "aws:RequestedRegion"
      values   = [var.region]
    }
  }

  statement {
    sid       = "PublishTheGoldenImageId"
    actions   = ["ssm:GetParameter", "ssm:PutParameter"]
    resources = ["arn:aws:ssm:${var.region}:${data.aws_caller_identity.current.account_id}:parameter/orbit/golden-ami/*"]
  }
}

resource "aws_iam_role_policy" "packer" {
  name   = "build-golden-images"
  role   = aws_iam_role.packer.id
  policy = data.aws_iam_policy_document.packer.json
}

output "packer_role_arn" {
  value = aws_iam_role.packer.arn
}
EOF
terraform init -backend-config="bucket=$STATE_BUCKET" >/dev/null
terraform apply
aws iam get-role --role-name ob-packer --query 'Role.AssumeRolePolicyDocument.Statement[0].Condition.StringEquals' --output json
cd ~/codekerdos/labs/ob-infra && git add bootstrap/packer.tf && git commit -m "OB-7101: ob-packer role for image builds (OIDC, environment golden-image)" && git push
```

| Piece | Why |
|---|---|
| Trust `sub` = `repo:<you>/ob-infra:environment:golden-image` | Only a job running **in** that environment (after its approval) can build images: the same pattern as lab 0706's apply role |
| EC2 actions from Packer's documented minimal list, `+ ec2:EnableImageDeprecation` | What `amazon-ebs` needs: a key pair, a security group, an instance, a snapshot, an image. `deprecate_at` needs the extra action |
| `aws:RequestedRegion = ap-south-1` | A stolen token couldn't build (or mine) anywhere else |
| `ssm:PutParameter` on `parameter/orbit/golden-ami/*` only | The pipeline may publish image IDs, and touch no other parameter |
| No IAM, no S3, no Terraform state | This role builds images. It can't change infrastructure |

✅ **Checkpoint:** `Plan: 2 to add, 0 to change, 0 to destroy.` (the role and its policy), then the condition shows
`"token.actions.githubusercontent.com:sub": "repo:<you>/ob-infra:environment:golden-image"`.

---

### ⭐ Step 2 — The Environment, and the First Release by Hand

The build job runs in a protected environment. Then publish lab 0709's image as the first release, so Terraform has something to read:

```bash
source ~/codekerdos/labs/tf-env.sh && R="$TF_VAR_owner/ob-infra"
MYID=$(gh api user --jq .id)
printf '{"reviewers":[{"type":"User","id":%s}],"prevent_self_review":false}' "$MYID" | gh api -X PUT "repos/$R/environments/golden-image" --input - >/dev/null
gh api "repos/$R/environments/golden-image" --jq '.protection_rules[].type'
AMI=$(terraform -chdir=~/codekerdos/labs/ob-infra/stacks/golden output -raw ami_id 2>/dev/null \
      || aws ec2 describe-images --owners self --filters Name=tag:Golden,Values=true --query 'sort_by(Images,&CreationDate)[-1].ImageId' --output text)
aws ssm put-parameter --name /orbit/golden-ami/web --type String --data-type aws:ec2:image --value "$AMI" --overwrite
aws ssm get-parameter --name /orbit/golden-ami/web --query 'Parameter.[Value,DataType,Version]' --output text
```

| Choice | Why |
|---|---|
| `--data-type aws:ec2:image` | Parameter Store checks the value is a real AMI in this Region before accepting it |
| One parameter per image role (`…/web`) | The release pointer. History comes free: every `put-parameter` is a new **version** (`get-parameter-history`) |

✅ **Checkpoint:** `required_reviewers`; then `ami-…  aws:ec2:image  1` (the same AMI lab 0709's server runs).

---

### ⭐ Step 3 — Terraform Deploys the Released Image

Replace the `aws_ami` search with the parameter:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/stacks/golden
cat > main.tf <<'EOF'
# The image the pipeline released last (lab 0710). Terraform doesn't search for "the newest image": it deploys what was published.
data "aws_ssm_parameter" "golden_ami" {
  name = "/orbit/golden-ami/web"
}

resource "aws_key_pair" "admin" {
  key_name_prefix = "ob-golden-"
  public_key      = var.ssh_public_key
}

module "network" {
  source = "../../modules/network"

  name           = "ob-golden"
  cidr           = "10.69.0.0/16"
  az_count       = 1
  enable_private = false
}

module "web" {
  source = "../../modules/web-server"

  name       = "ob-golden"
  vpc_id     = module.network.vpc_id
  subnet_ids = module.network.public_subnet_ids
  servers = {
    web-a = 0
  }
  ami_id     = data.aws_ssm_parameter.golden_ami.insecure_value
  key_name   = aws_key_pair.admin.key_name
  admin_cidr = var.admin_cidr
  user_data  = file("${path.module}/boot.sh")
}
EOF
terraform init -backend-config="bucket=$STATE_BUCKET" >/dev/null
terraform apply -auto-approve | tail -1
cd ~/codekerdos/labs/ob-infra && git add stacks/golden && git commit -m "OB-7101: stacks/golden deploys the released image (SSM parameter)" && git push
```

✅ **Checkpoint:** `Apply complete! Resources: 0 added, 0 changed, 0 destroyed.`: the parameter holds the AMI the server already runs.
(If lab 0709's server was destroyed, the apply creates it again.)

---

### ⭐ Step 4 — The Workflow, Then a Release Through a Pull Request

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra
cat > .github/workflows/packer.yml <<'EOF'
name: golden image

on:
  pull_request:
    paths: ["packer/**", "ansible/roles/**", ".github/workflows/packer.yml"]
  push:
    branches: [main]
    paths: ["packer/**", "ansible/roles/**", ".github/workflows/packer.yml"]
  schedule:
    - cron: "17 3 1 * *" # 08:47 IST on the 1st: a fresh image with the month's security patches, even without code changes
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: golden-image-web # one build at a time
  cancel-in-progress: false

env:
  PACKER_VERSION: "1.16.3"
  AWS_REGION: ap-south-1

defaults:
  run:
    working-directory: packer

jobs:
  validate:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v6

      - uses: hashicorp/setup-packer@v3.4.0
        with:
          version: ${{ env.PACKER_VERSION }}

      - name: Init, format check, validate (no AWS needed)
        run: |
          packer init .
          packer fmt -check -diff .
          packer validate -var "owner=${{ github.repository_owner }}" .

  build:
    if: github.event_name != 'pull_request'
    needs: validate
    runs-on: ubuntu-24.04
    environment: golden-image
    permissions:
      contents: read
      id-token: write # OIDC: assume ob-packer, no stored AWS keys
    steps:
      - uses: actions/checkout@v6

      - uses: hashicorp/setup-packer@v3.4.0
        with:
          version: ${{ env.PACKER_VERSION }}

      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::${{ vars.AWS_ACCOUNT_ID }}:role/ob-packer
          aws-region: ap-south-1

      - name: Build the image
        run: |
          packer init .
          packer build -color=false -var "owner=${{ github.repository_owner }}" -var "git_sha=${{ github.sha }}" .

      - name: Publish the new image ID for Terraform
        run: |
          AMI=$(python3 -c 'import json; print(json.load(open("manifest.json"))["builds"][-1]["artifact_id"].split(":")[1])')
          aws ssm put-parameter --name /orbit/golden-ami/web --type String --data-type aws:ec2:image --value "$AMI" --overwrite >/dev/null
          echo "AMI=$AMI" >> "$GITHUB_ENV"
          echo "### Golden image published: \`$AMI\` (commit ${GITHUB_SHA::7})" >> "$GITHUB_STEP_SUMMARY"

      - name: Keep the newest 3 images, deregister older ones (and their snapshots)
        run: |
          aws ec2 describe-images --owners self --filters Name=tag:Role,Values=web Name=tag:Golden,Values=true \
            --query 'sort_by(Images,&CreationDate)[].ImageId' --output text | tr '\t' '\n' | head -n -3 \
            | while read -r OLD; do
                [ "$OLD" = "$AMI" ] && continue
                SNAPS=$(aws ec2 describe-images --image-ids "$OLD" --query 'Images[0].BlockDeviceMappings[].Ebs.SnapshotId' --output text)
                echo "deregistering $OLD (snapshots: $SNAPS)"
                aws ec2 deregister-image --image-id "$OLD"
                tr '\t' '\n' <<< "$SNAPS" | xargs -r -n1 aws ec2 delete-snapshot --snapshot-id
              done

      - uses: actions/upload-artifact@v7
        with:
          name: packer-manifest
          path: packer/manifest.json
EOF
git add .github/workflows/packer.yml && git commit -m "OB-7101: build golden images in CI, publish the ID, keep 3" && git push
```

The push starts a run: approve its **build** job (**golden-image** → *Approve and deploy*) only if you want an extra image now;
otherwise *Reject*: the real release comes through a pull request. Bump the version on a branch:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra
git switch -c ob-7102-image-1.1.0
sed -i 's/^image_version = .*/image_version = "1.1.0"/' packer/image.auto.pkrvars.hcl
git commit -am "OB-7102: golden image 1.1.0 (monthly patches)" && git push -u origin ob-7102-image-1.1.0
gh pr create --fill
sleep 20 && gh pr checks --watch
gh pr merge --squash --delete-branch && git switch main && git pull -q
sleep 15 && gh run list --workflow packer.yml --limit 2
```

Approve the build job in the browser, then watch it (about 10 minutes):

```bash
source ~/codekerdos/labs/tf-env.sh
gh run watch "$(gh run list --workflow packer.yml --event push --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status
aws ssm get-parameter --name /orbit/golden-ami/web --query 'Parameter.[Value,Version]' --output text
NEW=$(aws ssm get-parameter --name /orbit/golden-ami/web --query Parameter.Value --output text)
aws ec2 describe-tags --filters Name=resource-id,Values="$NEW" Name=key,Values=ImageVersion,GitCommit --query 'Tags[].[Key,Value]' --output text
git log -1 --format='%H %s'
```

| Workflow detail | Why |
|---|---|
| `validate` needs no AWS | Runs on every PR, even from forks, with no credentials at all |
| `build`: `if: github.event_name != 'pull_request'`, `environment: golden-image` | Builds only from `main`, the schedule or a manual run, and only after the approval |
| `-var git_sha=${{ github.sha }}` | Every image is tagged with the exact commit it came from |
| `put-parameter --overwrite` | The release; the step summary shows the AMI ID in the run's page |
| `head -n -3` in the prune step | Everything except the newest 3; never the image just published |
| `cron: "17 3 1 * *"` | A patch rebuild on the 1st of every month (the approval still applies) |

✅ **Checkpoint:** the PR's `validate` check is green (no build ran for the PR); after the approval the run ends with `✓`; the
parameter now holds a **new** `ami-…` at version `2`; its tags are `ImageVersion 1.1.0` and `GitCommit <the hash git log prints>`.

---

### ⭐ Step 5 — Roll Out: Why Nothing Happens, and How to Make It Happen

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/stacks/golden
terraform plan | grep -E 'No changes|replaced|Plan:'
grep -n 'ignore_changes' ../../modules/web-server/main.tf
```

`Plan: 0 to add, 1 to change, 0 to destroy.`: only `terraform_data.image` notices the new ID. The server stays, because the module
**ignores** changes to `ami` (lab 0703 added that so Canonical's weekly AMI updates don't replace servers). For a golden image, a new
ID **is** a release: make that, and only that, replace the servers:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra
python3 - <<'PY'
import pathlib
p = pathlib.Path("modules/web-server/main.tf"); t = p.read_text()
old = "    ignore_changes = [ami] # a new Ubuntu AMI shouldn't replace running servers on the next plan: rebuild on purpose\n"
new = '''    ignore_changes        = [ami] # a new Canonical AMI alone never replaces running servers
    replace_triggered_by  = [terraform_data.image] # a new golden image (ami_id) does: that's a release
    create_before_destroy = true # the new server is up before the old one goes
'''
assert t.count(old) == 1, "the lifecycle block isn't as lab 0703 wrote it"
p.write_text(t.replace(old, new))
PY
terraform fmt -check modules/web-server && git diff --stat modules/web-server
cd stacks/golden && terraform plan | grep -E '#.*(must be replaced|will be updated)|Plan:'
terraform apply -auto-approve | grep -E 'Creating|Destroying|complete' | head -8
URL=$(terraform output -json web_urls | python3 -c 'import json,sys; print(json.load(sys.stdin)["web-a"])')
until curl -fsS --max-time 3 "$URL" 2>/dev/null | grep -q 'Image'; do sleep 3; done; curl -fsS "$URL" | grep Image
cd ~/codekerdos/labs/ob-infra && git add modules/web-server && git commit -m "OB-7102: a new golden image replaces the servers (create before destroy)" && git push
```

| Change | Effect |
|---|---|
| `terraform_data.image` (from lab 0709) | Changes whenever `ami_id` changes. For Canonical-AMI stacks `ami_id` is `null` forever, so it never changes |
| `replace_triggered_by = [terraform_data.image]` | When it changes, Terraform replaces the instance, even though `ami` itself is in `ignore_changes` |
| `create_before_destroy = true` | The new server is created and healthy (its postcondition passed) before the old one is destroyed |

✅ **Checkpoint:** the first plan only changes `terraform_data.image`; after the module change: `# terraform_data.image will be updated
in-place`, `# module.web.aws_instance.this["web-a"] must be replaced`, `Plan: 1 to add, 1 to change, 1 to destroy.`; the apply
shows `Creating…` for the new instance **before** `Destroying…` for the old one; the page shows `Image ob-web 1.1.0 (commit …)`.

> 💡 Without a load balancer the server's public IP changes with the replacement. In Phase 3's Auto Scaling lab the same idea
> (an *instance refresh* to a new launch template version) happens behind a load balancer, and users notice nothing.

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 6 — From a Running Server Back to the Pull Request  ·  *stretch*

An auditor points at the server and asks: "what's on it, and who approved it?"

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra
ID=$(terraform -chdir=stacks/golden output -json instance_ids | python3 -c 'import json,sys; print(json.load(sys.stdin)["web-a"])')
AMI=$(aws ec2 describe-instances --instance-ids "$ID" --query 'Reservations[0].Instances[0].ImageId' --output text)
SHA=$(aws ec2 describe-tags --filters Name=resource-id,Values="$AMI" Name=key,Values=GitCommit --query 'Tags[0].Value' --output text)
gh api "repos/$TF_VAR_owner/ob-infra/commits/$SHA/pulls" --jq '.[0] | "PR #\(.number): \(.title) · merged by \(.merged_by.login // "?")"' | tee ~/codekerdos/labs/0710/audit.txt
aws ssm get-parameter-history --name /orbit/golden-ami/web --query 'Parameters[].[Version,Value,LastModifiedUser]' --output text | tee -a ~/codekerdos/labs/0710/audit.txt
```

✅ **Checkpoint:** `PR #…: OB-7102: golden image 1.1.0 (monthly patches) · merged by <you>`, then two parameter versions: yours (by
hand, Step 2) and the pipeline's (`…assumed-role/ob-packer/…`). Instance → AMI → commit → PR → approver, all from AWS and GitHub.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "UnauthorizedOperation" in the Image Build  ·  ~12 min

> 🎫 **Incident OB-7103 · from Ravi:** "Security asked us to trim `ob-packer` to what it really needs. I removed `ec2:CreateTags`:
> why would a build tag anything? Now every build dies right after 'Launching a source AWS instance' with a long encoded message."

Create the problem (Ravi's change), then start a build:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/bootstrap
sed -i 's/"ec2:CreateSnapshot", "ec2:CreateTags", /"ec2:CreateSnapshot", /' packer.tf
grep -c 'ec2:CreateTags' packer.tf
terraform apply -auto-approve | tail -1
gh workflow run packer.yml && sleep 15
echo "approve 'golden-image' in the browser; the build fails within 2 minutes"
```

After the failure, investigate:

```bash
source ~/codekerdos/labs/tf-env.sh
RUN=$(gh run list --workflow packer.yml --event workflow_dispatch --limit 1 --json databaseId --jq '.[0].databaseId')
gh run view "$RUN" --log-failed | grep -E 'UnauthorizedOperation|Encoded' | head -3 | cut -c1-200
MSG=$(gh run view "$RUN" --log-failed | grep -o 'Encoded authorization failure message: [^ ]*' | head -1 | sed 's/.*: //')
aws sts decode-authorization-message --encoded-message "$MSG" --query DecodedMessage --output text \
  | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d["allowed"], d["context"]["action"], d["context"]["resource"])'
```

1. Which call failed, and what does the decoded message say?
2. Why does launching an instance need `ec2:CreateTags`?
3. Fix it in code, apply, prove a build gets past the launch, and keep the role trimmed elsewhere.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. Packer's `RunInstances` failed with `UnauthorizedOperation: You are not authorized to perform this operation. Encoded
   authorization failure message: …`. EC2 hides the details on purpose; `sts decode-authorization-message` (allowed for your admin
   session, not for the pipeline role) reveals `False ec2:CreateTags arn:aws:ec2:ap-south-1:…:instance/*`.
2. The template sets `run_tags`, so Packer launches the instance **with** tags (`TagSpecifications` in `RunInstances`). Tagging at
   launch is authorised as `ec2:CreateTags` on the new instance; without it the whole launch is refused. The AMI and snapshot tags
   need it too. "Least privilege" means the least the job **needs**, proven by running it, not the least that looks reasonable.
3. Restore the policy and re-run:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/bootstrap
git checkout packer.tf && grep -c 'ec2:CreateTags' packer.tf
terraform apply -auto-approve | tail -1
gh workflow run packer.yml && sleep 15 && echo "approve 'golden-image'; when the log shows 'Waiting for SSH to become available' the launch worked: you may cancel with  gh run cancel <id>  or let it finish (a 1.1.0 rebuild)"
```

   `1`, `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`, and the new run's log gets past `Launching a source AWS
   instance` to `Waiting for SSH`. (A cancelled build cleans up after itself; check with the `describe-instances` command from lab
   0709, Step 2.) `git status` is clean: the committed policy was right.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0710/incident.md <<'EOF'
Symptom: <which step failed, with which message>
Cause:   <what the decoded message said, and why the action is needed>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0710/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0710/incident.md <<'EOF'
Symptom: the CI image build failed at "Launching a source AWS instance": UnauthorizedOperation with an encoded authorization failure message
Cause:   decoded with sts decode-authorization-message: ec2:CreateTags denied on instance/*; Packer launches with run_tags (TagSpecifications), so RunInstances needs ec2:CreateTags, and someone had removed it from ob-packer
Fix:     restored ec2:CreateTags in bootstrap/packer.tf (git checkout, terraform apply); the next build got past the launch to "Waiting for SSH"
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0710/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- The image pipeline also **tests** the image (launch one, run smoke tests or InSpec/Goss) before publishing; only tested images
  reach the parameter.
- Promotion is explicit: `…/web/dev` gets every build, `…/web/prod` is updated after dev has run the image for a while. Rollback is
  writing the previous ID back.
- Servers sit in Auto Scaling groups whose launch template reads `resolve:ssm:/orbit/golden-ami/web`; an *instance refresh* replaces
  them in batches behind the load balancer, with health checks and automatic rollback.
- Scheduled rebuilds plus image deprecation keep the fleet patched; AWS Inspector or Trivy scans the images for CVEs.
- HCP Packer and EC2 Image Builder offer the registry, channels and pipelines as managed services.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Run it **before** the cleanup.

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0710
cat > ~/codekerdos/labs/0710/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0710 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0710/verify-result.txt for submission.
# Read-only: it reads your Terraform state, your AWS account, your servers' web pages and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0710; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
PARAM=$(a ssm get-parameter --name /orbit/golden-ami/web --query 'Parameter.[Value,Version]' --output text)
PAMI=$(printf '%s' "$PARAM" | cut -f1); PVER=$(printf '%s' "$PARAM" | cut -f2)
c_role()    { a iam get-role --role-name ob-packer --query 'Role.AssumeRolePolicyDocument' --output json | grep -q "repo:$GHUSER/ob-infra:environment:golden-image" \
              && a iam get-role-policy --role-name ob-packer --policy-name build-golden-images --output json | grep -q 'ec2:CreateTags'; }
c_env()     { g "repos/$RP/environments/golden-image" --jq '.protection_rules[].type' | grep -qx required_reviewers; }
c_wf()      { W=$(raw "$RP" .github/workflows/packer.yml); printf '%s' "$W" | grep -q 'id-token: write' && printf '%s' "$W" | grep -q 'environment: golden-image' \
              && printf '%s' "$W" | grep -q 'hashicorp/setup-packer@v3.4.0' && printf '%s' "$W" | grep -q 'put-parameter --name /orbit/golden-ami/web' \
              && ! printf '%s' "$W" | grep -qiE 'aws-access-key-id|aws-secret-access-key'; }
c_build()   { g "repos/$RP/actions/workflows/packer.yml/runs?status=success&per_page=10" --jq '.workflow_runs[].event' | grep -qE '^(push|schedule|workflow_dispatch)$'; }
c_release() { [ "${PVER:-0}" -ge 2 ] && T=$(a ec2 describe-tags --filters Name=resource-id,Values="$PAMI" --output json) \
              && printf '%s' "$T" | pj '{t["Key"]:t["Value"] for t in d["Tags"]}["ImageVersion"]' | grep -qx '1.1.0' \
              && SHA=$(printf '%s' "$T" | pj '{t["Key"]:t["Value"] for t in d["Tags"]}["GitCommit"]') && g "repos/$RP/commits/$SHA" --jq .sha | grep -qx "$SHA"; }
c_module()  { M=$(raw "$RP" modules/web-server/main.tf); printf '%s' "$M" | grep -q 'resource "terraform_data" "image"' && printf '%s' "$M" | grep -q 'replace_triggered_by  = \[terraform_data.image\]' \
              && printf '%s' "$M" | grep -q 'create_before_destroy = true # the new server'; }
c_rolled()  { S=$(st stacks/golden/terraform.tfstate); [ -n "$PAMI" ] && printf '%s' "$S" | pj '[i["attributes"]["ami"] for r in d["resources"] if r["type"]=="aws_instance" for i in r["instances"]][0]' | grep -qx "$PAMI" \
              && U=$(printf '%s' "$S" | pj 'd["outputs"]["web_urls"]["value"]["web-a"]') && web "$U" | grep -q 'Image ob-web 1\.1\.0'; }
c_stack()   { raw "$RP" stacks/golden/main.tf | grep -q 'name = "/orbit/golden-ami/web"'; }
c_incident(){ incident "$DIR/incident.md" && grep -q 'CreateTags' "$DIR/incident.md"; }
c_audit()   { grep -q '^PR #' "$DIR/audit.txt" && grep -q 'ob-packer' "$DIR/audit.txt"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · AWS …${ACCOUNT: -4} · Terraform $(terraform version 2>/dev/null | head -1 | cut -d' ' -f2)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "ob-packer: trust golden-image env; CreateTags back" "Step 1 (and the Fix-it, restored)" c_role
check 5  core    "Environment golden-image needs a reviewer"         "Step 2" c_env
check 15 core    "Workflow: OIDC, environment, pinned action, publish, no keys" "Step 4" c_wf
check 10 core    "A successful image build in GitHub Actions"        "Step 4: approve the build job" c_build
check 15 core    "Released 1.1.0: parameter v2+, tagged with a real commit" "Step 4" c_release
check 5  core    "stacks/golden reads the parameter"                 "Step 3" c_stack
check 10 core    "Module: replace_triggered_by + create_before_destroy" "Step 5" c_module
check 20 core    "The server was replaced and serves image 1.1.0"    "Step 5: terraform apply in stacks/golden" c_rolled
check 10 core    "incident.md has Symptom, Cause and Fix"            "Fix-it: fill in all three lines" c_incident
check 10 stretch "audit.txt: instance → PR, and the parameter history" "Step 6" c_audit
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0710/verify.sh.tmp ~/codekerdos/labs/0710/verify.sh && chmod +x ~/codekerdos/labs/0710/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0710/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0710/verify.sh
```

| Check | Points |
|---|---|
| Role, environment, workflow | 30 |
| A CI build, released by ID, read by Terraform | 30 |
| The rollout: module change and a replaced server | 30 |
| `incident.md` | 10 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0710/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0710`
3. The links to your merged PR and to the approved build run (its summary shows the published AMI)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `refusing to allow an OAuth App to create or update workflow` on push | Your `gh` token lacks the `workflow` scope | `gh auth refresh -s workflow`, then push again |
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | The environment name in the workflow and in the trust differ, or the job has no `environment` | Both say `golden-image`; Step 1 |
| `ParameterNotFound` in `terraform plan` | Step 2's `put-parameter` wasn't run | Step 2 |
| The PR shows no `validate` check | The PR didn't touch a watched path | Only `packer/**`, `ansible/roles/**` and the workflow trigger it |
| `Timeout waiting for SSH` in CI | A rare network hiccup on the runner | Re-run the failed job |
| `ValidationException … aws:ec2:image` on `put-parameter` | The AMI isn't `available` yet, or it's in another Region | Wait a minute; check the Region is `ap-south-1` |
| The plan wants to replace servers in `envs/dev` too | They were created with `ami_id = null`: only `terraform_data.image` (1 to add) is new there | Check the plan: `aws_instance` must not be replaced in `envs/dev` |
| Apply: `Error: … InvalidKeyPair.Duplicate` or quota errors during the replacement | Two servers exist for a minute with create-before-destroy | Re-run the apply; check your vCPU quota (`t3.micro` needs 2 vCPUs each) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. Then remove the server, every golden image with its snapshots, the parameter, and **disable the monthly
build** (it would build and bill an image every month). The `ob-packer` role stays (no cost).

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra
terraform -chdir=stacks/golden destroy -auto-approve | tail -1
aws ec2 describe-images --owners self --filters Name=tag:Golden,Values=true --query 'Images[].ImageId' --output text | tr '\t' '\n' > /tmp/golden-amis.txt
xargs -r -n1 aws ec2 deregister-image --delete-associated-snapshots --image-id < /tmp/golden-amis.txt
aws ec2 describe-snapshots --owner-ids self --filters Name=tag:Golden,Values=true --query 'length(Snapshots)'
aws ssm delete-parameter --name /orbit/golden-ami/web
gh workflow disable packer.yml && gh workflow list | grep 'golden image'
```

`Destroy complete!`, then `0` snapshots left, and `golden image  disabled_manually`. (`--delete-associated-snapshots` deregisters
the image and deletes its snapshots in one call.)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Build images in a pipeline: validate on PRs; build from `main` after approval and on a schedule; tag each image with its commit.
- Release by **publishing an ID** (SSM Parameter Store); Terraform deploys the published ID, not "the newest image".
- Immutable rollout: a new image ID replaces servers (`replace_triggered_by`, `create_before_destroy`); `ignore_changes` is for
  changes you **don't** want to roll out.
- Pipeline roles: OIDC, bound to an environment, Region-limited, only the actions the job really needs (proved by running it).
- Keep a few images for rollback, deregister the rest with their snapshots, and deprecate old ones automatically.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Testing the image in the pipeline before publishing it (launch, smoke test, terminate)
- dev → prod promotion channels and automated rollback
- Auto Scaling groups with `resolve:ssm:` launch templates and instance refresh (Phase 3's Auto Scaling lab shows the refresh)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [`hashicorp/setup-packer`](https://github.com/hashicorp/setup-packer) · [Packer in CI](https://developer.hashicorp.com/packer/guides/packer-on-cicd) · [Amazon plugin IAM permissions](https://developer.hashicorp.com/packer/integrations/hashicorp/amazon#iam-task-or-instance-role)
- [SSM parameters for AMI IDs (`aws:ec2:image`)](https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-store-ec2-aliases.html) · [`decode-authorization-message`](https://docs.aws.amazon.com/cli/latest/reference/sts/decode-authorization-message.html)
- [`replace_triggered_by`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle#replace_triggered_by) · [`terraform_data`](https://developer.hashicorp.com/terraform/language/resources/terraform-data) · [`create_before_destroy`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle#create_before_destroy)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0711 — Secrets From AWS: Secrets Manager, Parameter Store, Terraform Write-Only, Ansible Lookups](../session-46-secrets-testing/0711-secrets-manager-ssm.md)
