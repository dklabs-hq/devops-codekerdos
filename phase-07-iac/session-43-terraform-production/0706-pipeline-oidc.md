# 0706 — A Pipeline for Infrastructure: OIDC, Plan on PRs, Approved Applies, Drift

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 7 · Infrastructure as Code | 43 · Terraform in Production | ⭐ Core 55 min · 🚀 Stretch 10 min | 🟢 About ₹2: dev with one, then two t3.micro for under an hour; GitHub Actions minutes are free for public repositories | Terraform 1.17.3, GitHub Actions, `gh`, AWS IAM OIDC |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

So far **you** ran `terraform apply` from your laptop, with your admin session. In a team that means: nobody sees the plan you
applied, your laptop has production access, and "it worked on my machine" applies to infrastructure too. The production pattern:

| Stage | What happens | Protects against |
|---|---|---|
| **Pull request** | The pipeline runs fmt, tests, Trivy and `terraform plan`, and posts the plan as a PR comment | Unreviewed changes, broken modules, insecure settings |
| **Review** | A person reads the **plan**, not just the code | "Looked harmless" changes that destroy things |
| **Merge to `main`** | The apply job starts, in the GitHub **environment** `production`, and **waits for an approval** | Applies nobody agreed to |
| **Apply** | Plan again, apply exactly that plan, with a **short-lived** AWS role | Stale plans, long-lived keys |
| **Nightly** | A scheduled plan; changes nobody committed = **drift** → an issue | Console changes going unnoticed |

**No access keys anywhere.** GitHub Actions asks GitHub for an **OIDC token** (a signed statement: "this is a job in repository X,
for environment Y"), and AWS STS exchanges it for temporary credentials **only if** the role's trust policy matches the token.

```text
 job (environment: production) ──► GitHub OIDC token { aud: sts.amazonaws.com, sub: repo:<you>/ob-infra:environment:production }
                                         │
                                         ▼  AssumeRoleWithWebIdentity
 AWS IAM role ob-infra-apply: trust "token.actions.githubusercontent.com:sub == repo:<you>/ob-infra:environment:production"
                                         │ match → credentials for 1 hour        no match → AccessDenied
```

> 💡 **Analogy:** an access key is a **house key copied for the builder**: it works for anyone, forever, until you change the locks.
> OIDC is a **visitor pass printed at reception** for one named visitor, for one job, valid for an hour.

![Infrastructure pipeline: a pull request triggers the plan job (fmt, module tests, Trivy, plan with the read-only ob-infra-plan role via OIDC) which comments the plan on the PR; merging to main triggers the apply job in the GitHub environment production, which waits for a reviewer and then assumes ob-infra-apply via OIDC; a nightly schedule runs the plan job and opens an issue when it finds drift](images/0706-pipeline.svg)

### Your scenario

> 🎫 **Ticket OB-7061 · from Meera:** "From today nobody applies dev from a laptop. Changes come as pull requests with the plan in a
> comment; merges apply after an approval; and I want an issue in the morning when someone changed things by hand. No AWS keys in
> GitHub. HashiCorp's own advice after the December incident was to drop static keys for dynamic credentials."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Create a GitHub OIDC provider and two least-privilege roles with Terraform, and read their trust policies
- Configure repository variables, a secret and a protected environment with `gh`
- Build a workflow that plans on pull requests, applies after approval, and detects drift on a schedule
- Read an OIDC trust failure and match the token's `sub` claim to the trust policy

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0705](0705-guardrails-tests.md) | dev applied: `terraform -chdir=~/codekerdos/labs/ob-infra/envs/dev output public_ips` shows `web-a` |
| Phase 5 (GitHub Actions) | You've read workflow logs and approved an environment deployment before (lab 0507) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0706
cat > ~/codekerdos/labs/0706/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0706 — Start here. Checks Terraform, AWS, the bootstrap and dev; updates ob-infra.
# Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0706"; mkdir -p "$W" && cd "$W"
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
aws s3 ls "s3://$STATE_BUCKET/bootstrap/terraform.tfstate" >/dev/null || { echo "  ✖ bootstrap state not in the bucket → lab 0702, Step 2"; exit 1; }
ok "bootstrap state found"
if aws s3 cp "s3://$STATE_BUCKET/envs/dev/terraform.tfstate" - 2>/dev/null | grep -q '"aws_instance"'; then ok "dev is applied"
else echo "  ⚠ dev isn't applied: run  terraform -chdir=$INFRA/envs/dev apply  (about 2 minutes) before Step 3"; fi
gh auth status 2>&1 | grep -q "workflow" || echo "  ⚠ your gh token may lack the 'workflow' scope: if pushing the workflow fails, run  gh auth refresh -s workflow"
echo "READY — run: source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra"
START_SH
mv ~/codekerdos/labs/0706/start-lab.sh.tmp ~/codekerdos/labs/0706/start-lab.sh && chmod +x ~/codekerdos/labs/0706/start-lab.sh && ~/codekerdos/labs/0706/start-lab.sh
```

</details>

✅ **Checkpoint:** `bootstrap state found`, `dev is applied`, `READY`.

---

### ⭐ Step 1 — The OIDC Provider and Two Roles

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/bootstrap
cat > oidc.tf <<'EOF'
# Lab 0706: GitHub Actions signs in to AWS with short-lived OIDC tokens. No access keys anywhere.
locals {
  repo         = "${var.owner}/ob-infra"
  state_bucket = aws_s3_bucket.state.arn
}

resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
}

# ── Plan role: pull requests and the nightly drift check. Read-only, plus the state lock file.
data "aws_iam_policy_document" "plan_trust" {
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
      values   = ["repo:${local.repo}:pull_request", "repo:${local.repo}:ref:refs/heads/main"]
    }
  }
}

resource "aws_iam_role" "plan" {
  name                 = "ob-infra-plan"
  assume_role_policy   = data.aws_iam_policy_document.plan_trust.json
  max_session_duration = 3600
}

resource "aws_iam_role_policy_attachment" "plan_read" {
  role       = aws_iam_role.plan.name
  policy_arn = "arn:aws:iam::aws:policy/ReadOnlyAccess"
}

data "aws_iam_policy_document" "state_rw" {
  statement {
    sid       = "ListState"
    actions   = ["s3:ListBucket"]
    resources = [local.state_bucket]
  }

  statement {
    sid       = "ReadWriteDevStateAndLock"
    actions   = ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"]
    resources = ["${local.state_bucket}/envs/dev/*"]
  }
}

resource "aws_iam_role_policy" "plan_state" {
  name   = "state"
  role   = aws_iam_role.plan.id
  policy = data.aws_iam_policy_document.state_rw.json
}

# ── Apply role: only jobs that run in the GitHub environment "production" (after a reviewer approves).
data "aws_iam_policy_document" "apply_trust" {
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
      values   = ["repo:${local.repo}:environment:production"]
    }
  }
}

resource "aws_iam_role" "apply" {
  name                 = "ob-infra-apply"
  assume_role_policy   = data.aws_iam_policy_document.apply_trust.json
  max_session_duration = 3600
}

data "aws_iam_policy_document" "apply" {
  statement {
    sid       = "Ec2InThisRegion"
    actions   = ["ec2:*"]
    resources = ["*"]

    condition {
      test     = "StringEquals"
      variable = "aws:RequestedRegion"
      values   = [var.region]
    }
  }

  statement {
    sid       = "ReadEverything"
    actions   = ["iam:Get*", "iam:List*", "ssm:GetParameter", "ssm:GetParameters", "sts:GetCallerIdentity"]
    resources = ["*"]
  }

  statement {
    sid = "OwnRolesAndProfilesOnly"
    actions = [
      "iam:CreateRole", "iam:DeleteRole", "iam:TagRole", "iam:UntagRole", "iam:UpdateAssumeRolePolicy",
      "iam:AttachRolePolicy", "iam:DetachRolePolicy", "iam:PutRolePolicy", "iam:DeleteRolePolicy",
      "iam:CreateInstanceProfile", "iam:DeleteInstanceProfile", "iam:TagInstanceProfile",
      "iam:AddRoleToInstanceProfile", "iam:RemoveRoleFromInstanceProfile",
    ]
    resources = ["arn:aws:iam::*:role/ob-dev-*", "arn:aws:iam::*:instance-profile/ob-dev-*"]
  }

  statement {
    sid       = "PassOwnRolesToEc2"
    actions   = ["iam:PassRole"]
    resources = ["arn:aws:iam::*:role/ob-dev-*"]

    condition {
      test     = "StringEquals"
      variable = "iam:PassedToService"
      values   = ["ec2.amazonaws.com"]
    }
  }
}

resource "aws_iam_role_policy" "apply" {
  name   = "apply-envs-dev"
  role   = aws_iam_role.apply.id
  policy = data.aws_iam_policy_document.apply.json
}

resource "aws_iam_role_policy" "apply_state" {
  name   = "state"
  role   = aws_iam_role.apply.id
  policy = data.aws_iam_policy_document.state_rw.json
}
EOF
cat > outputs.tf <<'EOF'
output "state_bucket" {
  description = "Use it as -backend-config=\"bucket=…\" in every other configuration."
  value       = aws_s3_bucket.state.bucket
}

output "plan_role_arn" {
  value = aws_iam_role.plan.arn
}

output "apply_role_arn" {
  value = aws_iam_role.apply.arn
}
EOF
terraform init -backend-config="bucket=$STATE_BUCKET" >/dev/null
terraform apply
aws iam get-role --role-name ob-infra-apply --query 'Role.AssumeRolePolicyDocument.Statement[0].Condition' --output json
cd ~/codekerdos/labs/ob-infra && git add bootstrap && git commit -m "OB-7061: GitHub OIDC provider, plan and apply roles" && git push
```

| Piece | Why |
|---|---|
| `aws_iam_openid_connect_provider` | Tells AWS to trust tokens signed by GitHub's OIDC issuer, for the audience `sts.amazonaws.com` |
| Plan role trust `sub`: `…:pull_request`, `…:ref:refs/heads/main` | Pull requests and scheduled/manual runs on `main` may **plan** |
| Plan role permissions: `ReadOnlyAccess` + write to `envs/dev/*` in the state bucket | Plans read everything; they only write the **lock file** |
| Apply role trust `sub`: `…:environment:production` | Only a job that runs **in the environment** (after its approval) may apply |
| Apply role permissions: EC2 in `ap-south-1`; IAM only for `ob-dev-*` roles and profiles; `PassRole` only to EC2 | Least privilege: even a compromised workflow can't create admin users or touch other Regions |
| `max_session_duration = 3600` | Credentials expire after an hour |

✅ **Checkpoint:** `Plan: 7 to add` (provider, two roles, one attachment, three inline policies); the condition shows
`"token.actions.githubusercontent.com:sub": "repo:<you>/ob-infra:environment:production"` and the `aud` check.

---

### ⭐ Step 2 — Repository Settings: Variables, a Secret, a Protected Environment

```bash
source ~/codekerdos/labs/tf-env.sh && R="$TF_VAR_owner/ob-infra"
gh variable set AWS_ACCOUNT_ID --repo "$R" --body "$ACCOUNT"
gh variable set STATE_BUCKET --repo "$R" --body "$STATE_BUCKET"
gh variable set SSH_PUBLIC_KEY --repo "$R" --body "$TF_VAR_ssh_public_key"
printf '%s' "$TF_VAR_admin_cidr" | gh secret set ADMIN_CIDR --repo "$R"
MYID=$(gh api user --jq .id)
printf '{"reviewers":[{"type":"User","id":%s}],"prevent_self_review":false}' "$MYID" | gh api -X PUT "repos/$R/environments/production" --input - >/dev/null
gh variable list --repo "$R"; gh secret list --repo "$R"
gh api "repos/$R/environments/production" --jq '.protection_rules[].type'
```

| Setting | Kind | Why |
|---|---|---|
| `AWS_ACCOUNT_ID`, `STATE_BUCKET`, `SSH_PUBLIC_KEY` | **Variables** (visible) | Not secret: an account ID, a bucket name and a **public** key |
| `ADMIN_CIDR` | **Secret** | Your home IP isn't a password, but it's personal: keep it out of logs |
| Environment `production` with you as **required reviewer** | Protection rule | The apply job pauses until someone approves it in the Actions tab |
| *(nothing)* `AWS_ACCESS_KEY_ID` | — | There are **no** AWS keys to store |

✅ **Checkpoint:** three variables, one secret (`ADMIN_CIDR`, value hidden), and the protection rule type `required_reviewers`.

---

### ⭐ Step 3 — The Workflow, the First Approved Apply

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra && mkdir -p .github/workflows
cat > .github/workflows/terraform.yml <<'EOF'
name: terraform envs/dev

on:
  pull_request:
    paths: ["envs/dev/**", "modules/**", ".github/workflows/terraform.yml"]
  push:
    branches: [main]
    paths: ["envs/dev/**", "modules/**", ".github/workflows/terraform.yml"]
  schedule:
    - cron: "17 2 * * *" # 07:47 IST: the nightly drift check
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: terraform-envs-dev # one run at a time: never two applies against the same state
  cancel-in-progress: false

env:
  TF_IN_AUTOMATION: "true"
  TF_INPUT: "false"
  AWS_REGION: ap-south-1
  TF_VAR_owner: ${{ github.repository_owner }}
  TF_VAR_admin_cidr: ${{ secrets.ADMIN_CIDR }}
  TF_VAR_ssh_public_key: ${{ vars.SSH_PUBLIC_KEY }}

defaults:
  run:
    working-directory: envs/dev

jobs:
  plan:
    if: github.event_name != 'push'
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      id-token: write # lets the job ask GitHub for an OIDC token
      pull-requests: write # the plan as a PR comment
      issues: write # the drift issue
    steps:
      - uses: actions/checkout@v6

      - uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: 1.17.3
          terraform_wrapper: false

      - name: Install Trivy 0.75.0 (checksum verified)
        working-directory: ${{ runner.temp }}
        env:
          TRIVY_VERSION: "0.75.0"
        run: |
          curl -fsSLO "https://github.com/aquasecurity/trivy/releases/download/v${TRIVY_VERSION}/trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz"
          curl -fsSLO "https://github.com/aquasecurity/trivy/releases/download/v${TRIVY_VERSION}/trivy_${TRIVY_VERSION}_checksums.txt"
          grep " trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz\$" "trivy_${TRIVY_VERSION}_checksums.txt" | sha256sum -c -
          tar -xzf "trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz" trivy
          sudo install -m 0755 trivy /usr/local/bin/trivy

      - name: Misconfiguration scan (HIGH and CRITICAL fail the job)
        run: |
          trivy config --severity HIGH,CRITICAL --exit-code 1 ../../modules
          trivy config --severity HIGH,CRITICAL --exit-code 1 .

      - name: Format and module tests (no AWS needed)
        run: |
          terraform fmt -check -recursive ../..
          terraform -chdir=../../modules/network init -backend=false
          terraform -chdir=../../modules/network test

      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::${{ vars.AWS_ACCOUNT_ID }}:role/ob-infra-plan
          aws-region: ap-south-1

      - name: Init and validate
        run: |
          terraform init -backend-config="bucket=${{ vars.STATE_BUCKET }}"
          terraform validate

      - name: Plan
        id: plan
        run: |
          set +e
          terraform plan -no-color -lock-timeout=120s -detailed-exitcode -out=tfplan > plan.txt 2>&1
          code=$?
          set -e
          echo "exitcode=$code" >> "$GITHUB_OUTPUT"
          tail -n 40 plan.txt
          [ "$code" -ne 1 ] # 0 = no changes, 2 = changes, 1 = error

      - name: Plan as a PR comment
        if: github.event_name == 'pull_request'
        env:
          GH_TOKEN: ${{ github.token }}
          PR: ${{ github.event.pull_request.number }}
        run: |
          {
            echo "### terraform plan · envs/dev"
            echo '```'
            grep -E '^(Plan:|No changes|  # |Changes to Outputs)' plan.txt | head -n 60
            echo '```'
            echo "Full plan: [run ${{ github.run_id }}](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})"
          } > comment.md
          gh pr comment "$PR" --body-file comment.md

      - name: Open an issue on drift
        if: github.event_name != 'pull_request' && steps.plan.outputs.exitcode == '2'
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          gh issue create --title "Drift detected in envs/dev ($(date -u +%F))" \
            --body "The nightly plan found changes nobody committed. Run: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"

  apply:
    if: github.event_name == 'push'
    runs-on: ubuntu-24.04
    environment: production # waits for a required reviewer; the AWS role trusts only this environment
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v6

      - uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: 1.17.3
          terraform_wrapper: false

      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::${{ vars.AWS_ACCOUNT_ID }}:role/ob-infra-apply
          aws-region: ap-south-1

      - name: Init, plan, apply that plan
        run: |
          terraform init -backend-config="bucket=${{ vars.STATE_BUCKET }}"
          terraform plan -no-color -lock-timeout=120s -out=tfplan
          terraform apply -no-color -lock-timeout=120s tfplan
EOF
git add .github/workflows/terraform.yml && git commit -m "OB-7061: plan on PRs, approved applies, nightly drift check" && git push
sleep 10 && gh run list --workflow terraform.yml --limit 1
```

Open the run in the browser (`gh run view --web`), see **apply** waiting with *Review deployments*, approve it (**production** →
*Approve and deploy*), then watch it:

```bash
gh run watch "$(gh run list --workflow terraform.yml --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status
```

| Workflow detail | Why |
|---|---|
| `permissions: contents: read` at the top; more per job | Each job gets only what it needs (`id-token: write` to ask for the OIDC token) |
| `concurrency: terraform-envs-dev`, `cancel-in-progress: false` | Never two runs against the same state; a running apply is never cancelled halfway |
| `TF_VAR_owner: ${{ github.repository_owner }}` etc. | The same variables `tf-env.sh` sets on your laptop |
| `-detailed-exitcode` | `0` no changes, `2` changes, `1` error: lets the job tell drift from failure |
| `plan -out=tfplan` then `apply tfplan` in the apply job | It applies exactly what it planned, after the approval |

✅ **Checkpoint:** the run's **apply** job shows `Waiting` → after your approval `Apply complete! Resources: 0 added, 0 changed,
0 destroyed.` (dev already matches the code). The job log has `Assuming role with OIDC` and **no** secret values.

---

### ⭐ Step 4 — A Change Through a Pull Request

Product wants a second dev server. Make the change on a branch and open a PR:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra
git switch -c ob-7062-second-dev-server
sed -i 's/^  web-a = 0$/  web-a = 0\n  web-b = 1/' envs/dev/terraform.tfvars
cat envs/dev/terraform.tfvars
git commit -am "OB-7062: a second dev web server" && git push -u origin ob-7062-second-dev-server
gh pr create --fill
sleep 20 && gh pr checks --watch
gh pr view --comments | grep -A6 'terraform plan'
```

Read the plan comment, then merge, approve the apply, and check AWS:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra
gh pr merge --squash --delete-branch
git switch main && git pull -q
sleep 15 && gh run list --workflow terraform.yml --limit 2
```

After approving the apply in the browser:

```bash
source ~/codekerdos/labs/tf-env.sh
gh run watch "$(gh run list --workflow terraform.yml --event push --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status
aws ec2 describe-instances --filters Name=tag:Lab,Values=0704 Name=tag:Environment,Values=dev Name=instance-state-name,Values=running \
  --query 'Reservations[].Instances[].Tags[?Key==`Name`]|[].Value' --output text
```

✅ **Checkpoint:** the PR check `plan` is green and the comment shows `# module.web.aws_instance.this["web-b"] will be created` and
`Plan: 1 to add, 0 to change, 0 to destroy.`; after the approved apply, AWS lists `ob-dev-web-a` and `ob-dev-web-b`.

---

### ⭐ Step 5 — The Drift Check

Someone "fixes" a tag on a dev server by hand. Run the drift check now instead of waiting for the night:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra
ID=$(terraform -chdir=envs/dev output -json instance_ids | python3 -c 'import json,sys; print(json.load(sys.stdin)["web-a"])')
aws ec2 create-tags --resources "$ID" --tags Key=Owner,Value=someone-in-the-console
gh workflow run terraform.yml && sleep 20
gh run watch "$(gh run list --workflow terraform.yml --event workflow_dispatch --limit 1 --json databaseId --jq '.[0].databaseId')"
gh issue list --search "Drift detected" --limit 3
```

✅ **Checkpoint:** the run's plan shows `~ tags … "Owner" = "someone-in-the-console" -> "<you>"`, the job ends green, and
`gh issue list` shows `Drift detected in envs/dev (<date>)`. Close it after reverting the drift through the pipeline:
`gh workflow run` doesn't apply, so revert with a merge (any change to `envs/dev`) or from your laptop with `terraform apply`, and
`gh issue close <number> --comment "Reverted"`.

---

### 🚀 Step 6 — Require the Plan Before Merging  ·  *stretch*

A ruleset (lab 0404) makes the `plan` check **required**: a red plan blocks the merge button.

```bash
source ~/codekerdos/labs/tf-env.sh && R="$TF_VAR_owner/ob-infra"
cat > /tmp/ruleset.json <<'EOF'
{
  "name": "main needs a green plan",
  "target": "branch",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] } },
  "rules": [
    { "type": "pull_request", "parameters": { "required_approving_review_count": 0, "dismiss_stale_reviews_on_push": true, "require_code_owner_review": false, "require_last_push_approval": false, "required_review_thread_resolution": false } },
    { "type": "required_status_checks", "parameters": { "strict_required_status_checks_policy": true, "required_status_checks": [ { "context": "plan" } ] } }
  ]
}
EOF
gh api -X POST "repos/$R/rulesets" --input /tmp/ruleset.json --jq '.name'
```

✅ **Checkpoint:** `main needs a green plan`. From now on, changes to `main` go through a PR whose `plan` check passed (as a solo
learner you can still merge without a second reviewer: `required_approving_review_count: 0`).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "Not Authorized to AssumeRoleWithWebIdentity"  ·  ~12 min

> 🎫 **Incident OB-7063 · from Ravi:** "I tightened the apply role: it should only work from `main`, so I changed its trust to
> `ref:refs/heads/main`. Plans still work, but every apply now fails at the AWS step. The job **does** run on `main`!"

Create the problem (Ravi's change), then re-run the last successful apply:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/bootstrap
python3 - <<'PY'
import pathlib
p = pathlib.Path("oidc.tf"); t = p.read_text()
t = t.replace('values   = ["repo:${local.repo}:environment:production"]', 'values   = ["repo:${local.repo}:ref:refs/heads/main"]')
p.write_text(t)
PY
terraform apply -auto-approve | tail -1
RUN=$(gh run list --workflow terraform.yml --event push --status success --limit 1 --json databaseId --jq '.[0].databaseId')
gh run rerun "$RUN" && sleep 15
echo "approve 'production' in the browser, then:"; echo "gh run view $RUN --log-failed | grep -iE 'error|assume' | head"
```

Approve the deployment, wait for it to fail, then investigate:

```bash
source ~/codekerdos/labs/tf-env.sh
RUN=$(gh run list --workflow terraform.yml --event push --limit 1 --json databaseId --jq '.[0].databaseId')
gh run view "$RUN" --log-failed | grep -iE 'error|assume' | head -5
aws iam get-role --role-name ob-infra-apply --query 'Role.AssumeRolePolicyDocument.Statement[0].Condition.StringEquals' --output json
```

1. Which step fails, with which message?
2. The job runs on `main`. Why doesn't its token match `ref:refs/heads/main`?
3. Fix the trust (in code), apply it, re-run the job, and commit.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `aws-actions/configure-aws-credentials` fails: `Could not assume role with OIDC: Not authorized to perform
   sts:AssumeRoleWithWebIdentity`. The plan job (other role) still works, so OIDC itself is fine: the apply role's **trust** rejects
   the token.
2. GitHub builds the `sub` claim from the job's context. A job that declares **`environment: production`** gets
   `sub = repo:<you>/ob-infra:environment:production`, **not** `…:ref:refs/heads/main`. The trust compares the whole string, so it
   never matches. That's a feature: binding the role to the **environment** means "only after the environment's protection rules
   (the approval)", which is stronger than "from main". (To also restrict branches, add a *deployment branch* rule to the environment.)
3. Restore the environment-based trust, apply, re-run:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/bootstrap
git checkout oidc.tf
grep -n 'environment:production' oidc.tf
terraform apply -auto-approve | tail -1
RUN=$(gh run list --workflow terraform.yml --event push --limit 1 --json databaseId --jq '.[0].databaseId')
gh run rerun "$RUN" --failed && sleep 15 && echo "approve 'production' again, then:" && echo "gh run watch $RUN --exit-status"
```

   After the approval, `gh run watch … --exit-status` ends with `✓` and the apply log shows `Apply complete!`. `git status` is clean:
   the committed `oidc.tf` was right all along, so there's nothing to commit; the lesson goes in `incident.md`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0706/incident.md <<'EOF'
Symptom: <which step failed, with which message>
Cause:   <what the token's sub claim was, and what the trust expected>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0706/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0706/incident.md <<'EOF'
Symptom: the apply job failed at configure-aws-credentials: "Not authorized to perform sts:AssumeRoleWithWebIdentity"; plans still worked
Cause:   the job uses environment: production, so its OIDC sub is repo:<me>/ob-infra:environment:production, but the apply role's trust was changed to require ...:ref:refs/heads/main
Fix:     restored the trust to repo:<me>/ob-infra:environment:production (git checkout oidc.tf, terraform apply); re-ran the job, approved, Apply complete
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0706/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Separate roles per environment and per stage (plan/apply), in separate AWS accounts; trust policies pin the repository **and**
  the environment, and use `StringEquals`, never wildcards like `repo:*`.
- Plans are posted to PRs (and often stored as artifacts); applies run only from `main` after approval; `concurrency` serialises
  runs per state.
- Actions are pinned to **commit SHAs** (supply chain, Phase 5); workflow changes need extra review (`CODEOWNERS`).
- Drift checks run nightly and page or ticket someone; console access to production is read-only.
- Tools built around this flow: Atlantis, HCP Terraform (with dynamic provider credentials), Spacelift, env0.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0706
cat > ~/codekerdos/labs/0706/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0706 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0706/verify-result.txt for submission.
# Read-only: it reads your Terraform state, your AWS account, your servers' web pages and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0706; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
c_oidc()    { a iam list-open-id-connect-providers --output text | grep -q token.actions.githubusercontent.com \
              && a iam get-role --role-name ob-infra-apply --query 'Role.AssumeRolePolicyDocument' --output json | grep -q "repo:$GHUSER/ob-infra:environment:production" \
              && a iam get-role --role-name ob-infra-plan --query 'Role.AssumeRolePolicyDocument' --output json | grep -q "repo:$GHUSER/ob-infra:pull_request"; }
c_vars()    { V=$(g "repos/$RP/actions/variables" --jq '.variables[].name'); for x in AWS_ACCOUNT_ID STATE_BUCKET SSH_PUBLIC_KEY; do printf '%s\n' "$V" | grep -qx "$x" || return 1; done; \
              g "repos/$RP/actions/secrets" --jq '.secrets[].name' | grep -qx ADMIN_CIDR; }
c_env()     { g "repos/$RP/environments/production" --jq '.protection_rules[].type' | grep -qx required_reviewers; }
c_wf()      { W=$(raw "$RP" .github/workflows/terraform.yml); printf '%s' "$W" | grep -q 'id-token: write' && printf '%s' "$W" | grep -q 'environment: production' \
              && printf '%s' "$W" | grep -q 'configure-aws-credentials@v6' && ! printf '%s' "$W" | grep -qiE 'aws-access-key-id|aws-secret-access-key'; }
c_pr()      { N=$(g "repos/$RP/pulls?state=closed&per_page=20" --jq '[.[] | select(.merged_at != null)][0].number'); [ -n "$N" ] && g "repos/$RP/issues/$N/comments" --jq '.[].body' | grep -q 'terraform plan · envs/dev'; }
c_apply()   { g "repos/$RP/actions/workflows/terraform.yml/runs?event=push&status=success&per_page=5" --jq '.total_count' | grep -qv '^0$' \
              && st envs/dev/terraform.tfstate | res | grep -qF 'module.web.aws_instance.this["web-b"]'; }
c_drift()   { g "repos/$RP/issues?state=all&per_page=30" --jq '.[].title' | grep -q 'Drift detected in envs/dev'; }
c_nokeys()  { ! g "repos/$RP/actions/secrets" --jq '.secrets[].name' | grep -qiE 'AWS_(ACCESS|SECRET)'; }
c_incident(){ incident "$DIR/incident.md"; }
c_rules()   { g "repos/$RP/rulesets" --jq '.[].name' | grep -qx 'main needs a green plan'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · AWS …${ACCOUNT: -4} · Terraform $(terraform version 2>/dev/null | head -1 | cut -d' ' -f2)"
line "──────────────────────────────────────────────────────────────────────"
check 15 core    "OIDC provider; trust: PRs plan, environment applies" "Step 1 (and the Fix-it, restored)" c_oidc
check 10 core    "Repository variables and the ADMIN_CIDR secret"      "Step 2" c_vars
check 10 core    "Environment production needs a reviewer"            "Step 2" c_env
check 10 core    "Workflow: OIDC, environment, no keys"                "Step 3" c_wf
check 10 core    "A merged PR has the plan comment"                    "Step 4" c_pr
check 20 core    "Approved apply succeeded; dev has web-b"             "Step 4: approve the apply job" c_apply
check 5  core    "Drift issue opened"                                  "Step 5" c_drift
check 5  core    "No AWS keys stored in GitHub"                        "Delete any AWS_* secret: OIDC replaces them" c_nokeys
check 15 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 10 stretch "Ruleset: main needs a green plan"                    "Step 6" c_rules
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0706/verify.sh.tmp ~/codekerdos/labs/0706/verify.sh && chmod +x ~/codekerdos/labs/0706/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0706/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0706/verify.sh
```

| Check | Points |
|---|---|
| OIDC and roles | 15 |
| Repository settings and workflow | 30 |
| PR plan, approved apply, drift issue | 35 |
| No keys; `incident.md` | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0706/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0706`
3. The links to your merged PR (with the plan comment) and to the approved apply run

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `refusing to allow an OAuth App to create or update workflow` on push | Your `gh` token lacks the `workflow` scope | `gh auth refresh -s workflow`, then push again |
| `Credentials could not be loaded` / `No OpenIDConnect provider found` | `id-token: write` missing, or the OIDC provider wasn't applied | Check the job's `permissions`; Step 1 |
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | The trust's `sub` doesn't match the job (repo name, case, environment) | The Fix-it; `aws iam get-role --role-name …` |
| `AccessDenied … iam:CreateRole` in the apply log | The apply role only manages `ob-dev-*` names | Keep the `ob-dev-` prefix (it comes from `local.name`) |
| `Error acquiring the state lock` in a run | Another run or your laptop holds the lock | `concurrency` serialises runs; wait, or check for a stale lock (lab 0702) |
| Plan job: `No value for required variable "admin_cidr"` | The `ADMIN_CIDR` secret is missing | Step 2 |
| The apply job never starts after merging | The push didn't touch a watched path | Only `envs/dev/**`, `modules/**` and the workflow trigger it |
| The plan comment is missing | `pull-requests: write` missing, or the PR came from a fork | Check the plan job's `permissions` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. Then destroy dev **from your laptop** (the workflow has no destroy job, on purpose) and close the
drift issue. The OIDC roles stay (no cost) for the assignment's optional pipeline.

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/envs/dev
terraform destroy -auto-approve | tail -1
gh issue list --search "Drift detected" --json number --jq '.[].number' | xargs -r -n1 gh issue close --comment "Lab 0706 done: dev destroyed"
aws ec2 describe-instances --filters Name=tag:Lab,Values=0704 Name=instance-state-name,Values=pending,running,stopped --query 'length(Reservations)'
```

`Destroy complete!` and `0`. The nightly drift check will now report "everything would be **created**": disable it until you use
dev again with `gh workflow disable terraform.yml` (and `gh workflow enable terraform.yml` later).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Infrastructure changes go through pull requests with the **plan** posted; applies run after an approval, from the pipeline.
- OIDC replaces stored keys: GitHub signs a token describing the job; the IAM role's trust decides whether that job may assume it.
- Bind apply roles to the **environment** (`…:environment:production`): the role then works only after the environment's rules.
- Least privilege for pipeline roles: read-only for plans; scoped actions, names and Regions for applies.
- Scheduled plans with `-detailed-exitcode` turn drift into an issue in the morning, not a surprise during an outage.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Pinning actions to commit SHAs and `CODEOWNERS` for workflow files (Phase 5 practices, apply them here too)
- Atlantis, HCP Terraform and other dedicated Terraform automation tools
- Promoting a change dev → staging → prod in one pipeline

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [GitHub: OIDC in AWS](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services) · [OIDC claims (`sub`)](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect#example-subject-claims)
- [`aws-actions/configure-aws-credentials`](https://github.com/aws-actions/configure-aws-credentials) · [`hashicorp/setup-terraform`](https://github.com/hashicorp/setup-terraform) · [Terraform in automation](https://developer.hashicorp.com/terraform/tutorials/automation/automate-terraform)
- [Environments and required reviewers](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment) · [`plan -detailed-exitcode`](https://developer.hashicorp.com/terraform/cli/commands/plan#detailed-exitcode)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0707 — Ansible Basics](../session-44-ansible/0707-ansible-basics.md)
