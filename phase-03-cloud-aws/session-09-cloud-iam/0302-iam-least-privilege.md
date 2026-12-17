# 0302 — IAM: Users, Groups, Policies and Roles, With Least Privilege

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 9 · Cloud Basics, a Secure Account & IAM | ⭐ Core 45 min · 🚀 Stretch 15 min | 🟢 Free (IAM costs nothing) | AWS CLI v2, IAM, IAM policy simulator, STS |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Every request to AWS asks one question: **is this identity allowed to do this action on this resource?**
IAM answers it with **policies**: JSON documents attached to users, groups and roles. Today you give a new
developer exactly what she needs and nothing more (**least privilege**), prove it **without signing in as
her**, and create a **role**: the way servers and programs get AWS access without any keys.

| IAM thing | What it is | Orbit Bazaar example |
|---|---|---|
| **User** | A person (or, in old setups, a program) with long-term sign-in | `ob-dev-priya` |
| **Group** | A set of users that share policies. Give permissions to groups, not to people | `ob-developers` |
| **Policy** | JSON: which **actions** on which **resources** are allowed or denied | `ob-assets-read`: read product images |
| **Role** | An identity **without** a password or keys; someone or something **assumes** it and gets temporary credentials | `ob-ec2-s3-reader`: our web servers read images |
| **Trust policy** | On a role: **who** may assume it | "the EC2 service" |

> 💡 **Analogy:** a **policy** is the list of doors a key card opens. A **group** is a department: everyone in
> *Developers* gets the same list. A **role** is a visitor badge at reception: you don't own it, you borrow it
> for a while, and reception (the trust policy) decides who may borrow it.

![IAM policy evaluation: every request starts denied; an explicit Deny anywhere wins; otherwise an Allow is needed; users get permissions from their groups; roles are assumed and give temporary credentials](images/0302-iam-evaluation.svg)

### Your scenario

> 🎫 **Ticket OB-3021 · from the platform lead:** "Priya joins on Monday. She must be able to browse and
> download product images in the assets bucket, nothing else: no uploads, no deletes, no other folders. And our
> web servers need to read the same images **without** access keys on them."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Read a policy: `Effect`, `Action`, `Resource`, `Condition`
- Explain policy evaluation: default deny, explicit allow, **explicit deny wins**
- Create a customer managed policy, a group and a user, and attach them correctly
- Prove permissions with the **IAM policy simulator** (`simulate-principal-policy`)
- Create a **role** with a trust policy and an instance profile; assume a role and read temporary credentials

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0301](0301-secure-aws-account.md) done | `aws sts get-caller-identity` shows `:user/ob-admin` |
| Signed in | If not: `aws login --remote` |

> The assets bucket gets created in lab 0305. IAM doesn't need it to exist: policies and the simulator work
> with its name alone.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0302
cat > ~/codekerdos/labs/0302/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0302 — Start here. Checks the CLI, writes env.sh with the names this lab uses,
# and the teammate's draft policy. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0302"; mkdir -p "$W/policies" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "signed in: account …${ACCOUNT: -4} as $(aws sts get-caller-identity --query Arn --output text | sed 's#.*:##'), region $AWS_REGION"
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export ACCOUNT=$ACCOUNT
export BUCKET=ob-assets-$ACCOUNT
export PRIYA_ARN=arn:aws:iam::$ACCOUNT:user/ob-dev-priya
export POLICY_ARN=arn:aws:iam::$ACCOUNT:policy/ob-assets-read
EOF
ok "env.sh written (run: source ~/codekerdos/labs/0302/env.sh in every new terminal)"
B="ob-assets-$ACCOUNT"
cat > policies/ob-assets-read.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadProductImages",
      "Effect": "Allow",
      "Action": ["s3:ListBucket", "s3:GetObject"],
      "Resource": "arn:aws:s3:::$B/images/*"
    }
  ]
}
EOF
ok "policies/ob-assets-read.json: the teammate's draft policy"
echo "READY — your files are in $W"
START_SH
mv ~/codekerdos/labs/0302/start-lab.sh.tmp ~/codekerdos/labs/0302/start-lab.sh && chmod +x ~/codekerdos/labs/0302/start-lab.sh && ~/codekerdos/labs/0302/start-lab.sh
```

</details>

```bash
source ~/codekerdos/labs/0302/env.sh && cd ~/codekerdos/labs/0302
cat > policy-notes.md <<'EOF'
# IAM policy notes

1. No statement allows the request. Result:               <…>
2. One policy allows s3:DeleteObject, another denies it:   <…>
3. Trust policy vs permissions policy:                     <…>
4. Why s3:ListBucket needs the bucket ARN, not bucket/*:   <…>
EOF
```

✅ **Checkpoint:** `signed in: … user/ob-admin`, `READY`. `echo $BUCKET` prints `ob-assets-` and your account ID.

---

### ⭐ Step 1 — Read a Policy

```bash
P=arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
V=$(aws iam get-policy --policy-arn "$P" --query Policy.DefaultVersionId --output text)
aws iam get-policy-version --policy-arn "$P" --version-id "$V" --query PolicyVersion.Document
cat policies/ob-assets-read.json
```

**🔍 Anatomy of a statement**

| Field | Meaning | Example |
|---|---|---|
| `Effect` | `Allow` or `Deny` | `Allow` |
| `Action` | `service:Operation`, wildcards allowed | `s3:GetObject`, `s3:Get*` |
| `Resource` | The **ARN** of what it applies to | `arn:aws:s3:::bucket/images/*` (objects) · `arn:aws:s3:::bucket` (the bucket itself) |
| `Condition` | Optional extra test | `"StringLike": {"s3:prefix": ["images/*"]}` |
| **ARN** | Amazon Resource Name: `arn:aws:<service>:<region>:<account>:<resource>` | S3 leaves Region and account empty: bucket names are global |

**🔍 How AWS decides**

| Rule | Meaning |
|---|---|
| 1. Default **deny** | Nothing is allowed unless a policy allows it |
| 2. Explicit **Deny** wins | A `Deny` anywhere beats every `Allow` |
| 3. Otherwise an **Allow** is needed | One matching `Allow` in any attached policy is enough |

> `AmazonS3ReadOnlyAccess` allows `s3:Get*` and `s3:List*` on **every** bucket (`"Resource": "*"`). Too wide for
> Priya: she'd see finance files too. That's why we write our own.

✅ **Checkpoint:** you can point at the Effect, Action and Resource of both policies. Write answers 1 and 2 in
`policy-notes.md` (`nano`).

---

### ⭐ Step 2 — A Policy and a Group

```bash
aws iam create-policy --policy-name ob-assets-read \
  --policy-document file://policies/ob-assets-read.json \
  --description "Read product images in the assets bucket" \
  --tags Key=Project,Value=orbit-bazaar Key=Lab,Value=0302 \
  --query 'Policy.[Arn,DefaultVersionId]' --output text
aws iam create-group --group-name ob-developers --query Group.Arn --output text
aws iam attach-group-policy --group-name ob-developers --policy-arn "$POLICY_ARN"
aws iam attach-group-policy --group-name ob-developers --policy-arn arn:aws:iam::aws:policy/SignInLocalDevelopmentAccess
aws iam list-attached-group-policies --group-name ob-developers --output table
```

**🔍 What the commands do**

| Command | Meaning |
|---|---|
| `create-policy … file://…` | A **customer managed** policy: yours, reusable, versioned (up to 5 versions) |
| `create-group` / `attach-group-policy` | Everyone in the group gets the policy |
| `SignInLocalDevelopmentAccess` | AWS managed policy that lets a user run `aws login` (you, as an admin, already have it through `AdministratorAccess`) |

✅ **Checkpoint:** the table lists `ob-assets-read` and `SignInLocalDevelopmentAccess`; the policy is at version `v1`.

---

### ⭐ Step 3 — Priya's User: No Keys, Permissions From the Group Only

```bash
aws iam create-user --user-name ob-dev-priya --tags Key=Project,Value=orbit-bazaar Key=Lab,Value=0302 --query User.Arn --output text
aws iam add-user-to-group --user-name ob-dev-priya --group-name ob-developers
aws iam list-groups-for-user --user-name ob-dev-priya --query 'Groups[].GroupName' --output text
aws iam list-attached-user-policies --user-name ob-dev-priya --query 'length(AttachedPolicies)'
aws iam list-access-keys --user-name ob-dev-priya --query 'length(AccessKeyMetadata)'
```

> In real life you'd also give her a console password with *must change at first sign-in* (`aws iam
> create-login-profile … --password-reset-required`), and she'd add her own MFA. We skip the password: you'll
> test her permissions with the simulator instead of signing in as her.

✅ **Checkpoint:** `ob-developers`, `0` policies directly on her, `0` access keys.

---

### ⭐ Step 4 — Prove It With the Policy Simulator

```bash
aws iam simulate-principal-policy --policy-source-arn "$PRIYA_ARN" \
  --action-names s3:GetObject s3:PutObject s3:DeleteObject \
  --resource-arns "arn:aws:s3:::$BUCKET/images/shoe-42.jpg" \
  --query 'EvaluationResults[].[EvalActionName,EvalDecision]' --output table
aws iam simulate-principal-policy --policy-source-arn "$PRIYA_ARN" \
  --action-names s3:GetObject --resource-arns "arn:aws:s3:::$BUCKET/finance/salaries.csv" \
  --query 'EvaluationResults[].[EvalActionName,EvalDecision]' --output text
aws iam simulate-principal-policy --policy-source-arn "$PRIYA_ARN" \
  --action-names ec2:TerminateInstances iam:CreateUser \
  --query 'EvaluationResults[].[EvalActionName,EvalDecision]' --output text
```

**🔍 Decisions**

| Decision | Meaning |
|---|---|
| `allowed` | An `Allow` matched and no `Deny` did |
| `implicitDeny` | Nothing allowed it: the default deny |
| `explicitDeny` | A `Deny` statement matched (always wins) |

✅ **Checkpoint:** `GetObject` on `images/…` → `allowed`; `PutObject` and `DeleteObject` → `implicitDeny`;
`finance/salaries.csv` → `implicitDeny`; EC2 and IAM actions → `implicitDeny`. Least privilege, proven
without signing in as her.

---

### ⭐ Step 5 — Explicit Deny Wins: a Guardrail

> 🎫 **Ticket OB-3022 · from security:** "Even if someone later gives a developer full S3 access by mistake,
> nobody in Developers may ever delete product images."

```bash
cat > policies/ob-deny-delete-images.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NeverDeleteProductImages",
      "Effect": "Deny",
      "Action": ["s3:DeleteObject", "s3:DeleteObjectVersion"],
      "Resource": "arn:aws:s3:::$BUCKET/images/*"
    }
  ]
}
EOF
aws iam put-group-policy --group-name ob-developers --policy-name ob-deny-delete-images \
  --policy-document file://policies/ob-deny-delete-images.json

# The "mistake": full S3 access attached straight to Priya
aws iam attach-user-policy --user-name ob-dev-priya --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess
aws iam simulate-principal-policy --policy-source-arn "$PRIYA_ARN" \
  --action-names s3:PutObject s3:DeleteObject --resource-arns "arn:aws:s3:::$BUCKET/images/shoe-42.jpg" \
  --query 'EvaluationResults[].[EvalActionName,EvalDecision]' --output text

# Undo the mistake
aws iam detach-user-policy --user-name ob-dev-priya --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess
aws iam list-attached-user-policies --user-name ob-dev-priya --query 'length(AttachedPolicies)'
```

**🔍 What happened**

| With `AmazonS3FullAccess` attached | Decision | Why |
|---|---|---|
| `s3:PutObject` | `allowed` | Full access allows it, nothing denies it |
| `s3:DeleteObject` | `explicitDeny` | The group's **Deny** beats the user's Allow |

`put-group-policy` creates an **inline** policy: it lives inside the group and is deleted with it. Use inline
policies for rules that belong to exactly one group; managed policies for anything reused.

✅ **Checkpoint:** `PutObject allowed`, `DeleteObject explicitDeny`, then `0` policies on Priya again.

---

### ⭐ Step 6 — A Role for the Web Servers: Access Without Keys

```bash
cat > policies/trust-ec2.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Principal": { "Service": "ec2.amazonaws.com" }, "Action": "sts:AssumeRole" }
  ]
}
EOF
aws iam create-role --role-name ob-ec2-s3-reader \
  --assume-role-policy-document file://policies/trust-ec2.json \
  --tags Key=Project,Value=orbit-bazaar Key=Lab,Value=0302 --query Role.Arn --output text
aws iam attach-role-policy --role-name ob-ec2-s3-reader --policy-arn "$POLICY_ARN"
aws iam create-instance-profile --instance-profile-name ob-ec2-s3-reader --query InstanceProfile.Arn --output text
aws iam add-role-to-instance-profile --instance-profile-name ob-ec2-s3-reader --role-name ob-ec2-s3-reader
aws iam get-instance-profile --instance-profile-name ob-ec2-s3-reader --query 'InstanceProfile.Roles[].RoleName' --output text
```

**🔍 Two policies on every role**

| Policy | Answers | Here |
|---|---|---|
| **Trust policy** (`assume-role-policy-document`) | **Who** may become this role? | The EC2 service |
| **Permissions policy** | What may the role **do**? | `ob-assets-read` |
| **Instance profile** | The container that attaches a role to an EC2 instance | Used in lab 0303 |

On the instance, programs get **temporary** credentials from the instance metadata service, rotated
automatically. Nothing to leak, nothing to rotate by hand. Write answer 3 in `policy-notes.md`.

✅ **Checkpoint:** the last command prints `ob-ec2-s3-reader`.

---

### 🚀 Step 7 — Assume a Role Yourself  ·  *stretch*

> 🎫 **Ticket OB-3023 · from audit:** "Auditors need read-only access for a short time, through a role, not a user."

```bash
cat > policies/trust-account.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Principal": { "AWS": "arn:aws:iam::$ACCOUNT:root" }, "Action": "sts:AssumeRole" }
  ]
}
EOF
aws iam create-role --role-name ob-auditor --assume-role-policy-document file://policies/trust-account.json \
  --max-session-duration 3600 --tags Key=Project,Value=orbit-bazaar Key=Lab,Value=0302 --query Role.Arn --output text
aws iam attach-role-policy --role-name ob-auditor --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
sleep 10
read -r AK SK ST <<< "$(aws sts assume-role --role-arn arn:aws:iam::$ACCOUNT:role/ob-auditor \
  --role-session-name audit-$(id -un) --duration-seconds 900 \
  --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]' --output text)"
( export AWS_ACCESS_KEY_ID=$AK AWS_SECRET_ACCESS_KEY=$SK AWS_SESSION_TOKEN=$ST
  aws sts get-caller-identity --query Arn --output text | tee ~/codekerdos/labs/0302/assumed.txt
  aws iam create-user --user-name should-fail 2>&1 | grep -o 'AccessDenied' )
unset AK SK ST
```

**🔍 What happened:** `"Principal": {"AWS": "arn:aws:iam::<account>:root"}` means "any identity in this account
whose own policies allow `sts:AssumeRole`" (it doesn't mean the root user). STS returned keys that expire in
**15 minutes**; inside the `( … )` subshell the CLI used them, so you were `assumed-role/ob-auditor/audit-…`
and couldn't create users. The subshell ends and the keys vanish with it.

✅ **Checkpoint:** `assumed.txt` holds an Arn with `assumed-role/ob-auditor/`, and `AccessDenied` printed.

---

## 🧪 Fix-it: "Priya Gets AccessDenied When She Opens the Folder"  ·  ~10 min

> 🎫 **Incident OB-3024:** "Priya can download an image if she knows its exact name, but `aws s3 ls
> s3://<bucket>/images/` says AccessDenied. She can't browse anything."

Reproduce it with the simulator (listing a folder is the `s3:ListBucket` action, with the folder as the
`s3:prefix`):

```bash
source ~/codekerdos/labs/0302/env.sh && cd ~/codekerdos/labs/0302
aws iam simulate-principal-policy --policy-source-arn "$PRIYA_ARN" \
  --action-names s3:ListBucket --resource-arns "arn:aws:s3:::$BUCKET" \
  --context-entries "ContextKeyName=s3:prefix,ContextKeyValues=images/,ContextKeyType=string" \
  --query 'EvaluationResults[].[EvalActionName,EvalDecision]' --output text
```

1. The draft policy *does* list `s3:ListBucket`. Why doesn't it match?
2. Write `policies/ob-assets-read-v2.json`: listing allowed **only** for the `images/` folder, downloads only
   from `images/`.
3. Make it the policy's new default **version**, and prove: listing `images/` allowed, listing `finance/`
   denied, `GetObject` on images still allowed. Write answer 4 in `policy-notes.md`.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. `s3:ListBucket` is an action on the **bucket** (`arn:aws:s3:::<bucket>`), but the draft only names
   **objects** (`arn:aws:s3:::<bucket>/images/*`). The resource never matches, so it's an `implicitDeny`.
2. and 3. Paste into your terminal:

```bash
source ~/codekerdos/labs/0302/env.sh && cd ~/codekerdos/labs/0302
cat > policies/ob-assets-read-v2.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListOnlyTheImagesFolder",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::$BUCKET",
      "Condition": { "StringLike": { "s3:prefix": ["images/", "images/*"] } }
    },
    {
      "Sid": "ReadProductImages",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::$BUCKET/images/*"
    }
  ]
}
EOF
aws iam create-policy-version --policy-arn "$POLICY_ARN" \
  --policy-document file://policies/ob-assets-read-v2.json --set-as-default --query PolicyVersion.VersionId --output text
aws iam simulate-principal-policy --policy-source-arn "$PRIYA_ARN" \
  --action-names s3:ListBucket --resource-arns "arn:aws:s3:::$BUCKET" \
  --context-entries "ContextKeyName=s3:prefix,ContextKeyValues=images/,ContextKeyType=string" \
  --query 'EvaluationResults[0].EvalDecision' --output text
aws iam simulate-principal-policy --policy-source-arn "$PRIYA_ARN" \
  --action-names s3:ListBucket --resource-arns "arn:aws:s3:::$BUCKET" \
  --context-entries "ContextKeyName=s3:prefix,ContextKeyValues=finance/,ContextKeyType=string" \
  --query 'EvaluationResults[0].EvalDecision' --output text
aws iam simulate-principal-policy --policy-source-arn "$PRIYA_ARN" \
  --action-names s3:GetObject --resource-arns "arn:aws:s3:::$BUCKET/images/shoe-42.jpg" \
  --query 'EvaluationResults[0].EvalDecision' --output text
```

Prints `v2`, then `allowed` (images/), `implicitDeny` (finance/), `allowed` (GetObject). The group and the
role pick up v2 at once: they point at the policy, not at a copy.

</details>

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>policy-notes.md</code></summary>

```bash
cat > ~/codekerdos/labs/0302/policy-notes.md <<'EOF'
# IAM policy notes

1. No statement allows the request. Result:               denied (implicitDeny): everything starts denied
2. One policy allows s3:DeleteObject, another denies it:   denied (explicitDeny): an explicit Deny always wins
3. Trust policy vs permissions policy:                     trust = who may assume the role; permissions = what the role may do
4. Why s3:ListBucket needs the bucket ARN, not bucket/*:   listing is an action on the bucket itself; bucket/* only matches objects
EOF
cat ~/codekerdos/labs/0302/policy-notes.md
```

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0302/incident.md <<'EOF'
Symptom: <what Priya could and couldn't do>
Cause:   <which part of the policy was wrong>
Fix:     <the new version, and how you proved it>
EOF
nano ~/codekerdos/labs/0302/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0302/incident.md <<'EOF'
Symptom: Priya could download images by exact name but listing s3://<bucket>/images/ gave AccessDenied (simulator: s3:ListBucket implicitDeny)
Cause:   the draft policy put s3:ListBucket on arn:aws:s3:::<bucket>/images/*, an object ARN; ListBucket acts on the bucket ARN, so it never matched
Fix:     policy version v2 (set as default): ListBucket on arn:aws:s3:::<bucket> with condition s3:prefix images/*, GetObject on <bucket>/images/*; simulator: list images/ allowed, list finance/ implicitDeny, GetObject allowed
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0302/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- People get access through **groups** (or Identity Center permission sets), never through policies attached to
  one person. Joiners, movers and leavers become a group change.
- Programs never use users: EC2 uses **instance profiles**, Lambda uses **execution roles**, CI/CD uses roles
  through OIDC (Phase 5). If you see an access key in a server's config, it's a finding.
- Teams review **unused permissions** (IAM Access Advisor, *last accessed*) and tighten policies over time.
- Policies are written as code and reviewed in pull requests (Terraform, Phase 7), and checked by the simulator
  or IAM Access Analyzer before they ship.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0302
cat > ~/codekerdos/labs/0302/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0302 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0302/verify-result.txt for submission.
# Read-only: it only describes your AWS resources and never changes them. Run it BEFORE Cleanup.
# Works on Ubuntu (WSL2 or EC2), macOS and AWS CloudShell.
set -u
LAB=0302; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
command -v aws >/dev/null 2>&1 || { echo "❌ AWS CLI not found: lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null) || ACCOUNT=""
[ -n "$ACCOUNT" ] || { echo "❌ The AWS CLI isn't signed in: run  aws login --remote  and then run verify.sh again"; exit 1; }
a()  { aws --region "$AWS_REGION" --output text "$@" 2>/dev/null; }     # a <service> <command> …  → text
aj() { aws --region "$AWS_REGION" --output json "$@" 2>/dev/null; }     # the same, as JSON
B="ob-assets-$ACCOUNT"; PRIYA="arn:aws:iam::$ACCOUNT:user/ob-dev-priya"; POL="arn:aws:iam::$ACCOUNT:policy/ob-assets-read"
sim() {   # sim <action> <resource> [prefix] → the decision
  if [ -n "${3:-}" ]; then a iam simulate-principal-policy --policy-source-arn "$PRIYA" --action-names "$1" --resource-arns "$2" \
      --context-entries "ContextKeyName=s3:prefix,ContextKeyValues=$3,ContextKeyType=string" --query 'EvaluationResults[0].EvalDecision'
  else a iam simulate-principal-policy --policy-source-arn "$PRIYA" --action-names "$1" --resource-arns "$2" --query 'EvaluationResults[0].EvalDecision'; fi
}
c_group()    { a iam list-attached-group-policies --group-name ob-developers --query 'AttachedPolicies[].PolicyName' | grep -qw ob-assets-read; }
c_user()     { a iam list-groups-for-user --user-name ob-dev-priya --query 'Groups[].GroupName' | grep -qw ob-developers \
               && [ "$(a iam list-access-keys --user-name ob-dev-priya --query 'length(AccessKeyMetadata)')" -eq 0 ]; }
c_read()     { [ "$(sim s3:GetObject "arn:aws:s3:::$B/images/x.jpg")" = allowed ] && [ "$(sim s3:PutObject "arn:aws:s3:::$B/images/x.jpg")" != allowed ]; }
c_list()     { [ "$(sim s3:ListBucket "arn:aws:s3:::$B" images/)" = allowed ] && [ "$(sim s3:ListBucket "arn:aws:s3:::$B" finance/)" != allowed ]; }
c_deny()     { [ "$(sim s3:DeleteObject "arn:aws:s3:::$B/images/x.jpg")" = explicitDeny ]; }
c_nodirect() { [ "$(a iam list-attached-user-policies --user-name ob-dev-priya --query 'length(AttachedPolicies)')" -eq 0 ]; }
c_role()     { a iam get-role --role-name ob-ec2-s3-reader --query 'Role.AssumeRolePolicyDocument.Statement[].Principal.Service' | grep -q ec2.amazonaws.com \
               && a iam list-attached-role-policies --role-name ob-ec2-s3-reader --query 'AttachedPolicies[].PolicyName' | grep -qw ob-assets-read \
               && a iam get-instance-profile --instance-profile-name ob-ec2-s3-reader --query 'InstanceProfile.Roles[].RoleName' | grep -qw ob-ec2-s3-reader; }
c_notes()    { filled "$DIR/policy-notes.md" && [ "$(grep -cE '^[1-4]\. .*:[[:space:]]+[^[:space:]]' "$DIR/policy-notes.md")" -eq 4 ]; }
c_incident() { incident "$DIR/incident.md"; }
c_assumed()  { grep -q 'assumed-role/ob-auditor/' "$DIR/assumed.txt"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · account: …${ACCOUNT: -4} · $AWS_REGION"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Group ob-developers has ob-assets-read"            "Step 2" c_group
check 10 core    "Priya is in the group and has no access keys"      "Step 3" c_user
check 15 core    "Priya may read images/, may not upload"            "Steps 2–4: GetObject on <bucket>/images/*" c_read
check 15 core    "Priya may list images/ but not finance/"           "Fix-it: ListBucket on the bucket ARN + s3:prefix condition" c_list
check 10 core    "Deleting images is explicitly denied"              "Step 5: inline Deny on the group" c_deny
check 10 core    "No policies attached directly to Priya"            "Step 5: detach AmazonS3FullAccess" c_nodirect
check 10 core    "Role ob-ec2-s3-reader: EC2 trust + instance profile" "Step 6" c_role
check 5  core    "policy-notes.md: four answers"                     "Steps 1, 6 and the Fix-it" c_notes
check 15 core    "incident.md has Symptom, Cause and Fix"            "Fix-it: fill in all three lines" c_incident
check 5  stretch "assumed.txt shows the ob-auditor role"             "Step 7" c_assumed
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0302/verify.sh.tmp ~/codekerdos/labs/0302/verify.sh && chmod +x ~/codekerdos/labs/0302/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0302/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0302/verify.sh
```

| Check | Points |
|---|---|
| Group, user, no keys, nothing attached to the user directly | 30 |
| Simulator: read, list, explicit deny | 40 |
| Role with EC2 trust and instance profile | 10 |
| `policy-notes.md` and `incident.md` | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0302/verify-result.txt`
2. `policy-notes.md`, `incident.md` and the `policies/` folder from `~/codekerdos/labs/0302`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `MalformedPolicyDocument` | JSON error (missing comma or quote), or a wrong ARN | `python3 -m json.tool policies/<file>.json` shows the line |
| `EntityAlreadyExists` | You ran a create command twice | Fine: carry on, or check with the matching `get-…` command |
| `LimitExceeded … versions` | A managed policy keeps at most 5 versions | `aws iam delete-policy-version --policy-arn "$POLICY_ARN" --version-id v1` |
| `$BUCKET` or `$PRIYA_ARN` is empty | New terminal | `source ~/codekerdos/labs/0302/env.sh` |
| Step 7: `AccessDenied … sts:AssumeRole` | The new role isn't visible yet (IAM takes a few seconds) | Wait 10 seconds and run the `read` line again |
| `DeleteConflict` during Cleanup | Something is still attached | Run the Cleanup block top to bottom; it detaches before it deletes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh` (`ob-admin`, the `admins` group and your budgets stay):

```bash
source ~/codekerdos/labs/0302/env.sh
aws iam remove-user-from-group --user-name ob-dev-priya --group-name ob-developers
aws iam delete-user --user-name ob-dev-priya
aws iam delete-group-policy --group-name ob-developers --policy-name ob-deny-delete-images
aws iam detach-group-policy --group-name ob-developers --policy-arn "$POLICY_ARN"
aws iam detach-group-policy --group-name ob-developers --policy-arn arn:aws:iam::aws:policy/SignInLocalDevelopmentAccess
aws iam delete-group --group-name ob-developers
aws iam remove-role-from-instance-profile --instance-profile-name ob-ec2-s3-reader --role-name ob-ec2-s3-reader
aws iam delete-instance-profile --instance-profile-name ob-ec2-s3-reader
aws iam detach-role-policy --role-name ob-ec2-s3-reader --policy-arn "$POLICY_ARN"
aws iam delete-role --role-name ob-ec2-s3-reader
aws iam delete-policy-version --policy-arn "$POLICY_ARN" --version-id v1
aws iam delete-policy --policy-arn "$POLICY_ARN"
aws iam detach-role-policy --role-name ob-auditor --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess 2>/dev/null
aws iam delete-role --role-name ob-auditor 2>/dev/null
aws iam list-users --query 'Users[].UserName' --output text
```

The last command lists only `ob-admin`. (The two `ob-auditor` lines are silent if you skipped Step 7.)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A policy statement = **Effect + Action + Resource** (+ optional **Condition**), on ARNs.
- Evaluation: **default deny → explicit Deny wins → otherwise an Allow is needed.**
- Least privilege: the exact actions on the exact resources. Prove it with `simulate-principal-policy`.
- Permissions go to **groups**; users join groups; nothing attached to a single person.
- Bucket-level actions (`s3:ListBucket`) use `arn:aws:s3:::bucket`; object actions use `arn:aws:s3:::bucket/*`.
- **Roles** have a trust policy (who) and permissions (what); they give **temporary** credentials. Servers use
  instance profiles: **no keys**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- **Permission boundaries** and **SCPs**: limits on what admins can grant
- **IAM Access Analyzer** (policy validation, unused access) and Access Advisor
- Resource-based policies in depth: S3 bucket policies come in lab 0306
- ABAC (tag-based access) and session tags
- Cross-account roles

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [IAM policies and permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)
- [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [Testing policies with the IAM policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)
- [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) · [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 10 — [0303 — EC2: Launch the Orbit Bazaar Web Server](../session-10-ec2-security-groups/0303-ec2-web-server.md)
