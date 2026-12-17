# 0301 — Day One on AWS: Lock the Account, Stop Using Root, Sign In the CLI, Watch the Money

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 9 · Cloud Basics, a Secure Account & IAM | ⭐ Core 55 min · 🚀 Stretch 10 min | 🟢 Free (IAM and Budgets cost nothing) | AWS console, AWS CLI v2 (2.32 or newer), IAM, AWS Budgets, CloudShell |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Orbit Bazaar is moving from one rented server to **AWS**. Before anyone launches anything, every
professional team does the same four things on day one: **protect the root user**, create a **named admin**
for daily work, give the command line **short-lived** access (no access keys), and set **alarms on money**.
Skipping them is how accounts get hacked or run up surprise bills.

| Cloud word | Meaning | Orbit Bazaar example |
|---|---|---|
| **Region** | A geographic area with its own data centres, e.g. `ap-south-1` (Mumbai) | We run everything in Mumbai, close to our customers |
| **Availability Zone (AZ)** | One or more separate data centres inside a Region: `ap-south-1a`, `1b`, `1c` | Two copies of the shop in two AZs survive one data-centre failure |
| **Root user** | The email address that created the account. Can do **everything**, including closing it | Locked away with MFA; used only for the few tasks that need it |
| **IAM user** | A named identity you create, with only the permissions you give it | `ob-admin`: your daily login |
| **MFA** | A second factor: a 6-digit code from your phone | A stolen password alone can't get in |
| **Shared responsibility** | AWS secures the cloud (buildings, hardware, network); **you** secure what you put in it (users, data, firewalls) | Leaving a port open is our fault, not AWS's |

> 💡 **Analogy:** the **root user** is the building owner's master key: it goes in the safe. The **IAM admin**
> is your personal key card, which can be switched off. **MFA** is the second lock on the door. A **budget**
> is the smoke alarm: it doesn't stop the fire, it makes sure you hear about it.

![Day one on AWS: the root user is locked with MFA and kept in the safe; you sign in daily as the IAM user ob-admin with MFA; the CLI gets 15-minute credentials from aws login instead of access keys; two budgets email you when credits are being used](images/0301-account-day-one.svg)

### 💳 Your account: the Free plan

You use the **Free plan**: AWS gives new accounts **US$100 of credits** (and up to US$100 more for completing
activities on the console home page). For **6 months**, or until the credits run out, you **can't be
charged**. Every lab in Phase 3 fits inside these credits **if you clean up after each lab**. Credits are
your runway: the budgets you set today tell you when something is eating them.

### Your scenario

> 🎫 **Ticket OB-3011 · from the CTO:** "We're moving to AWS. Before anyone builds anything: lock the root
> user, give everyone a named admin with MFA, no access keys on any laptop, and make sure we get an email
> the moment the account starts spending."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain Regions, Availability Zones, the root user and the shared responsibility model
- Protect the root user with MFA and create an IAM admin user (with MFA) for daily work
- Install AWS CLI v2 and sign it in with `aws login`: short-lived credentials, no access keys
- Create cost budgets with email alerts from the CLI
- Fix a broken CLI configuration: a wrong profile and a mistyped Region

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Phase 2 done | You're comfortable in the terminal, with `nano`, and reading error messages |
| Ubuntu in WSL2 (or macOS) | `uname -a` works in your terminal |
| An **email address** you can open now | AWS and your budgets send mail to it |
| A **phone** with an authenticator app | Google Authenticator, Microsoft Authenticator or similar |
| A **debit or credit card** | AWS verifies it at sign-up; the Free plan doesn't charge it |

> 🍎 **Mac:** everything works in the **Terminal** app; 🍎 notes show the differences.
> ☁️ **No laptop for a day?** **AWS CloudShell** (Step 6) is a browser terminal with the AWS CLI already signed in.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.
> 🔐 **Rule for the whole phase:** never create **access keys** for any user, and never paste a password, MFA
> code or account ID into chats, screenshots or AI tools.

### ⭐ Step 0 — Create the Account (Skip if You Already Have One)

1. Go to **aws.amazon.com** → **Create an AWS account**.
2. On the sign-up choice, pick **Sign up for AWS (advanced)**, not *(new)*. The *(new)* path has no root user,
   limited IAM, and puts accounts from India in **Sydney** instead of Mumbai; this course needs Mumbai and full IAM.
3. Enter your email and an account name such as `orbit-bazaar-<yourname>`, verify the email, set a **strong
   root password** (store it in a password manager).
4. When asked for a plan, choose the **Free plan**. Add your card and phone, and finish the verification.
5. Sign in to the console **as the root user** (the email address).

✅ **Checkpoint:** the console home page shows your **Free plan**, the credits you have left, and the days remaining.

```bash
mkdir -p ~/codekerdos/labs/0301 && cd ~/codekerdos/labs/0301
cat > account-facts.md <<'EOF'
# AWS account facts

Account alias:       <…>
Account (last 4):    <…>
Sign-in URL:         <…>
Region:              <…>
Plan and credits:    <…>
Root MFA:            <…>
Admin user:          <name, group, MFA>
CLI version:         <…>
CLI identity (Arn):  <…>
Budgets:             <…>
EOF
```

---

### ⭐ Step 1 — Lock the Root User (Console, as Root)

1. **Region first:** top-right Region menu → **Asia Pacific (Mumbai) ap-south-1**.
2. Account menu (top right, your account name) → **Security credentials**.
3. **Multi-factor authentication (MFA)** → **Assign MFA device** → name `root-phone` → **Authenticator app** →
   scan the QR code with your phone → type **two consecutive** codes → **Add MFA**.
4. On the same page, **Access keys** must say *No access keys*. Never create one for root.
5. Account menu → **Account** → **IAM user and role access to Billing information** → **Edit** → tick
   **Activate IAM Access** → **Update**. Without this, your admin user can't see costs or create budgets.

**🔍 What you just did**

| Setting | Why |
|---|---|
| Root MFA | A leaked root password alone can't open the account |
| No root access keys | Root keys can't be limited by any policy; a leaked one is a lost account |
| IAM access to billing | Lets IAM users with permission use Budgets, Cost Explorer and the Billing pages |

✅ **Checkpoint:** *Security credentials* lists one MFA device for root and no access keys.

---

### ⭐ Step 2 — Your Daily Login: an IAM Admin With MFA

Still as root, open **IAM** (search bar → IAM).

1. **User groups** → **Create group** → name `admins` → attach the policy **AdministratorAccess** → **Create**.
2. **Users** → **Create user** → name `ob-admin` → tick **Provide user access to the AWS Management Console** →
   **I want to create an IAM user** → **Custom password** (a new strong one, in your password manager) → untick
   *Users must create a new password at next sign-in* → **Next** → **Add user to group**: `admins` → **Create user**.
3. **IAM dashboard** → **AWS Account** box → **Account Alias** → **Create** → `ob-<yourname>-<4 random digits>`
   (lowercase, globally unique). Your sign-in URL becomes `https://<alias>.signin.aws.amazon.com/console`.
4. **Sign out of root.** Open the sign-in URL, sign in as **`ob-admin`**.
5. As `ob-admin`: account menu → **Security credentials** → **Assign MFA device** → `ob-admin-phone` → Authenticator app.

**🔍 Root vs IAM admin**

| | Root user | `ob-admin` |
|---|---|---|
| Signs in with | Email address | Account alias + user name |
| Can be limited by policies | ❌ never | ✅ yes |
| Can be disabled if leaked | ❌ only by changing the password | ✅ by any other admin, in seconds |
| Use it for | Closing the account, changing the plan, a few billing settings | Everything else |

✅ **Checkpoint:** the top-right menu shows **`ob-admin @ <alias>`**, and IAM → Users → `ob-admin` shows
*MFA: Virtual* and *Access key: None*.

---

### ⭐ Step 3 — Install the AWS CLI and Sign It In Without Keys

```bash
aws --version 2>/dev/null || echo "AWS CLI not installed yet"
sudo apt update && sudo apt install -y unzip curl
cd /tmp && curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-$(uname -m).zip" -o awscliv2.zip
unzip -q -o awscliv2.zip && sudo ./aws/install --update && rm -rf aws awscliv2.zip
cd ~ && aws --version
```

> 🍎 **Mac:** `curl -fsSL https://awscli.amazonaws.com/AWSCLIV2.pkg -o /tmp/AWSCLIV2.pkg && sudo installer -pkg /tmp/AWSCLIV2.pkg -target /`

Now give the CLI a default Region and sign in with your **console** login:

```bash
aws configure set region ap-south-1
aws configure set output json
aws login --remote
```

`aws login --remote` prints a link. Open it in your browser (on Windows: Ctrl+click), choose your `ob-admin`
session or sign in with your MFA code, and the page shows a **code**. Paste the code into the terminal.

```bash
aws sts get-caller-identity
cat ~/.aws/config
ls ~/.aws/credentials 2>/dev/null || echo "no credentials file: good, no keys on this laptop"
```

**🔍 What the commands do**

| Command | Meaning |
|---|---|
| `aws configure set region ap-south-1` | Writes `region = ap-south-1` into `~/.aws/config` for the default profile |
| `aws login --remote` | Turns your console sign-in into **temporary** credentials, rotated every 15 minutes. `--remote` works without a browser on this machine (WSL, servers) |
| `aws sts get-caller-identity` | "Who am I?": account, user ID and **Arn** of the identity the CLI uses |
| `aws logout` | Ends the session (use it at the end of the day, or on a shared machine) |

> 🔐 **Why not access keys?** An access key is a password that never expires. Keys leak from laptops, Git
> repositories and screenshots, and bots find them in minutes. `aws login` gives the CLI the same access as
> your console session, for a short time, with your MFA.

✅ **Checkpoint:** `aws --version` says `aws-cli/2.32` or newer; `get-caller-identity` shows an Arn ending in
**`:user/ob-admin`** (not `:root`); there's no `~/.aws/credentials` file.

---

### ⭐ Step 4 — Look Around From the CLI

```bash
aws ec2 describe-availability-zones --query 'AvailabilityZones[].ZoneName' --output text
aws ec2 describe-regions --query 'length(Regions)'
aws iam get-account-summary --query 'SummaryMap.{RootMFA:AccountMFAEnabled,RootKeys:AccountAccessKeysPresent,Users:Users,Groups:Groups}'
aws iam list-mfa-devices --user-name ob-admin --query 'MFADevices[].SerialNumber' --output text
aws iam list-access-keys --user-name ob-admin --query 'length(AccessKeyMetadata)'
aws iam list-account-aliases --query 'AccountAliases[0]' --output text
aws freetier get-account-plan-state --region us-east-1
```

**🔍 Reading the output**

| Output | Meaning |
|---|---|
| `ap-south-1a ap-south-1b ap-south-1c` | Mumbai's three Availability Zones |
| `RootMFA: 1`, `RootKeys: 0` | Root has MFA and no access keys: exactly what you want |
| `--query '…'` | A **JMESPath** filter: picks fields from the JSON answer, like `awk` for JSON |
| `--output text` | Plain values, easy to use in scripts |
| `accountPlanType: FREE`, `accountPlanRemainingCredits` | Your plan and the credits left |

✅ **Checkpoint:** 3 AZs, `RootMFA: 1`, `RootKeys: 0`, one MFA device and `0` access keys for `ob-admin`,
your alias, and `FREE` with your credits. Fill in the first eight lines of `account-facts.md` with `nano`.

---

### ⭐ Step 5 — Two Budgets That Email You

> 🎫 **Ticket OB-3012 · from finance:** "Email us when the account uses its first cent of credits, and again
> before a month reaches US$5."

```bash
cd ~/codekerdos/labs/0301
EMAIL="you@example.com"        # ← your real email address
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
cat > budget-zero.json <<'EOF'
{ "BudgetName": "ob-zero-spend", "BudgetType": "COST", "TimeUnit": "MONTHLY",
  "BudgetLimit": { "Amount": "0.01", "Unit": "USD" },
  "CostTypes": { "IncludeCredit": false, "IncludeRefund": false } }
EOF
cat > budget-5usd.json <<'EOF'
{ "BudgetName": "ob-monthly-5usd", "BudgetType": "COST", "TimeUnit": "MONTHLY",
  "BudgetLimit": { "Amount": "5", "Unit": "USD" },
  "CostTypes": { "IncludeCredit": false, "IncludeRefund": false } }
EOF
aws budgets create-budget --account-id "$ACCOUNT" --budget file://budget-zero.json \
  --notifications-with-subscribers '[{"Notification":{"NotificationType":"ACTUAL","ComparisonOperator":"GREATER_THAN","Threshold":100,"ThresholdType":"PERCENTAGE"},"Subscribers":[{"SubscriptionType":"EMAIL","Address":"'"$EMAIL"'"}]}]'
aws budgets create-budget --account-id "$ACCOUNT" --budget file://budget-5usd.json \
  --notifications-with-subscribers '[{"Notification":{"NotificationType":"ACTUAL","ComparisonOperator":"GREATER_THAN","Threshold":80,"ThresholdType":"PERCENTAGE"},"Subscribers":[{"SubscriptionType":"EMAIL","Address":"'"$EMAIL"'"}]},{"Notification":{"NotificationType":"FORECASTED","ComparisonOperator":"GREATER_THAN","Threshold":100,"ThresholdType":"PERCENTAGE"},"Subscribers":[{"SubscriptionType":"EMAIL","Address":"'"$EMAIL"'"}]}]'
aws budgets describe-budgets --account-id "$ACCOUNT" --query 'Budgets[].[BudgetName,BudgetLimit.Amount]' --output table
```

**🔍 What the settings mean**

| Setting | Meaning |
|---|---|
| `"IncludeCredit": false` | Count usage **before** credits. On the Free plan the bill is always $0, so without this the budget would never fire; with it, the budget watches your **credits** being used |
| `ACTUAL … 100 %` of `0.01` | Mail as soon as more than one cent of usage happens this month |
| `ACTUAL 80 %` / `FORECASTED 100 %` of `5` | Mail at US$4 used, and as soon as AWS predicts the month will pass US$5 |
| `'"$EMAIL"'` | Closes the single quotes, inserts the variable, reopens them: a shell trick to put a variable inside a single-quoted JSON string |

✅ **Checkpoint:** the table lists `ob-zero-spend 0.01` and `ob-monthly-5usd 5.0`. In the console:
**Billing and Cost Management → Budgets** shows both. Fill in the CLI and budget lines of `account-facts.md`.

<details>
<summary>✅ <b>Click to view</b> — answer: <code>account-facts.md</code> filled in from your account (paste the whole block into your terminal, after Step 5)</summary>

```bash
cd ~/codekerdos/labs/0301
ARN=$(aws sts get-caller-identity --query Arn --output text)
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
ALIAS=$(aws iam list-account-aliases --query 'AccountAliases[0]' --output text)
U=${ARN##*/}
G=$(aws iam list-groups-for-user --user-name "$U" --query 'Groups[].GroupName' --output text)
MFA=$(aws iam list-mfa-devices --user-name "$U" --query 'length(MFADevices)')
ROOTMFA=$(aws iam get-account-summary --query 'SummaryMap.AccountMFAEnabled')
PLAN=$(aws freetier get-account-plan-state --region us-east-1 --query '[accountPlanType,accountPlanRemainingCredits.amount,accountPlanRemainingCredits.unit]' --output text 2>/dev/null)
BUDGETS=$(aws budgets describe-budgets --account-id "$ACCOUNT" --query 'Budgets[].BudgetName' --output text)
cat > account-facts.md <<EOF
# AWS account facts

Account alias:       $ALIAS
Account (last 4):    ${ACCOUNT: -4}
Sign-in URL:         https://$ALIAS.signin.aws.amazon.com/console
Region:              $(aws configure get region)
Plan and credits:    ${PLAN:-FREE (see the console home page)}
Root MFA:            $([ "$ROOTMFA" = 1 ] && echo yes || echo NO)
Admin user:          $U, group $G, MFA devices: $MFA
CLI version:         $(aws --version 2>&1 | cut -d' ' -f1)
CLI identity (Arn):  arn:aws:iam::…${ACCOUNT: -4}:user/$U
Budgets:             $BUDGETS
EOF
cat account-facts.md
```

The Arn line hides most of the account ID on purpose: you'll submit this file.

</details>

---

### 🚀 Step 6 — CloudShell: a Terminal in the Browser  ·  *stretch*

In the console (as `ob-admin`), click the **CloudShell** icon (`>_`, top bar), with the Region set to Mumbai.

```bash
aws sts get-caller-identity --query Arn --output text
aws --version
df -h ~ | tail -1
```

**🔍 CloudShell facts:** already signed in as **you** (no `aws login` needed), free, 1 GB of persistent home
storage **per Region**, and it times out after about 20 minutes without input. Good for quick checks and
for days your laptop is away; your labs stay in WSL.

✅ **Checkpoint:** the same `:user/ob-admin` Arn as on your laptop.

---

## 🧪 Fix-it: "The CLI Works on My Laptop, Not on the Release Laptop"  ·  ~10 min

> 🎫 **Incident OB-3013:** "We copied a teammate's AWS settings to the release laptop. Every `aws` command
> fails. Nobody touched AWS itself."

Create the teammate's settings (they only change your **shell**, not your account):

```bash
cd ~/codekerdos/labs/0301 && mkdir -p teammate
if [ -f ~/.aws/config ]; then cp ~/.aws/config teammate/config; else printf '[default]\nregion = ap-south-1\n' > teammate/config; fi
sed -i.bak 's/^region *=.*/region = ap-south1/' teammate/config && rm -f teammate/config.bak
cat > teammate/env.sh <<'EOF'
# Release-laptop settings, copied from a teammate's ~/.bashrc
export AWS_CONFIG_FILE="$HOME/codekerdos/labs/0301/teammate/config"
export AWS_PROFILE=prod
EOF
source teammate/env.sh
aws sts get-caller-identity
```

1. Read the first error. What does the CLI look for, and why isn't it there?
2. Get past it **for this shell only**, run the command again, and read the **second** error. Which line of
   `teammate/config` causes it?
3. Fix both for good (the config **and** `env.sh`), and prove it with `aws sts get-caller-identity` and
   `aws ec2 describe-availability-zones --query 'AvailabilityZones[].ZoneName' --output text`.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. `The config profile (prod) could not be found`: `AWS_PROFILE=prod` tells the CLI to use a profile named
   `prod`, but the config file only has `[default]`.
2. ```bash
   unset AWS_PROFILE
   aws sts get-caller-identity
   ```
   Now it says `Could not connect to the endpoint URL: "https://sts.ap-south1.amazonaws.com/"`: the line
   `region = ap-south1` is missing the dash, so the CLI builds the address of a Region that doesn't exist.
3. ```bash
   cd ~/codekerdos/labs/0301
   aws configure set region ap-south-1
   sed -i.bak '/AWS_PROFILE/d' teammate/env.sh && rm -f teammate/env.sh.bak
   grep region teammate/config
   cat teammate/env.sh
   aws sts get-caller-identity --query Arn --output text
   aws ec2 describe-availability-zones --query 'AvailabilityZones[].ZoneName' --output text
   unset AWS_CONFIG_FILE
   ```
   `aws configure set` writes to the file in `AWS_CONFIG_FILE`, so it fixes `teammate/config` (`region =
   ap-south-1`). `env.sh` keeps only the `AWS_CONFIG_FILE` line. The Arn ends in `:user/ob-admin` and the
   three AZs print. The last line puts your shell back on your own `~/.aws/config`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0301/incident.md <<'EOF'
Symptom: <the two errors, in order>
Cause:   <the two settings behind them>
Fix:     <what you changed, and how you proved it>
EOF
nano ~/codekerdos/labs/0301/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0301/incident.md <<'EOF'
Symptom: every aws command failed: first "The config profile (prod) could not be found", then "Could not connect to the endpoint URL: https://sts.ap-south1.amazonaws.com/"
Cause:   env.sh exported AWS_PROFILE=prod but the config only has a [default] profile, and teammate/config had region = ap-south1 (missing dash), a Region that doesn't exist
Fix:     unset AWS_PROFILE and deleted it from env.sh; aws configure set region ap-south-1 fixed the config; get-caller-identity shows user/ob-admin and describe-availability-zones lists ap-south-1a, 1b, 1c
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0301/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Companies use **AWS Organizations** with one account per environment (dev, staging, prod) and sign people in
  through **IAM Identity Center** (single sign-on), not IAM users. The ideas are the same: no root use, MFA,
  short-lived credentials. (The Free plan can't join an Organization; that's a Paid-plan feature.)
- The root user's email is a shared, monitored mailbox, its MFA device is in a safe, and root sign-ins raise
  an alert (lab 0312 shows how to find them).
- Budgets go to a team mailbox or chat channel, with several thresholds, per account and per project tag.
- CI/CD systems never use people's credentials: they assume **IAM roles** (lab 0302).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0301
cat > ~/codekerdos/labs/0301/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0301 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0301/verify-result.txt for submission.
# Read-only: it only describes your AWS resources and never changes them. Run it BEFORE Cleanup.
# Works on Ubuntu (WSL2 or EC2), macOS and AWS CloudShell.
set -u
LAB=0301; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
ARN=$(aws sts get-caller-identity --query Arn --output text 2>/dev/null); ME=${ARN##*/}
c_notroot()  { printf '%s' "$ARN" | grep -q ':user/'; }
c_rootmfa()  { [ "$(a iam get-account-summary --query 'SummaryMap.AccountMFAEnabled')" = 1 ] && [ "$(a iam get-account-summary --query 'SummaryMap.AccountAccessKeysPresent')" = 0 ]; }
c_usermfa()  { [ "$(a iam list-mfa-devices --user-name "$ME" --query 'length(MFADevices)')" -ge 1 ] && [ "$(a iam list-access-keys --user-name "$ME" --query 'length(AccessKeyMetadata)')" -eq 0 ]; }
c_admins()   { local g; for g in $(a iam list-groups-for-user --user-name "$ME" --query 'Groups[].GroupName'); do
                 a iam list-attached-group-policies --group-name "$g" --query 'AttachedPolicies[].PolicyName' | grep -qw AdministratorAccess && return 0; done; return 1; }
c_budgets()  { local b; for b in ob-zero-spend ob-monthly-5usd; do
                 [ "$(a budgets describe-notifications-for-budget --account-id "$ACCOUNT" --budget-name "$b" --query 'length(Notifications)')" -ge 1 ] || return 1; done; }
c_cli()      { local v; v=$(aws --version 2>&1 | sed -E 's#^aws-cli/([0-9]+)\.([0-9]+).*#\1 \2#'); set -- $v
               { [ "$1" -gt 2 ] || { [ "$1" -eq 2 ] && [ "$2" -ge 32 ]; }; } && [ "$AWS_REGION" = ap-south-1 ]; }
c_facts()    { filled "$DIR/account-facts.md" && [ "$(grep -cE '^[A-Za-z() 0-9]+:[[:space:]]+[^[:space:]]' "$DIR/account-facts.md")" -ge 10 ]; }
c_teammate() { grep -qE '^region *= *ap-south-1$' "$DIR/teammate/config" && ! grep -q 'AWS_PROFILE' "$DIR/teammate/env.sh"; }
c_incident() { incident "$DIR/incident.md"; }
c_alias()    { [ "$(a iam list-account-aliases --query 'length(AccountAliases)')" -ge 1 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · account: …${ACCOUNT: -4} · $AWS_REGION"
line "──────────────────────────────────────────────────────────────────────"
check 15 core    "The CLI signs in as an IAM user, not root"         "Step 3: aws login --remote as ob-admin" c_notroot
check 15 core    "Root has MFA and no access keys"                    "Step 1: assign MFA to root" c_rootmfa
check 15 core    "Your user has MFA and no access keys"               "Step 2.5: assign MFA; never create access keys" c_usermfa
check 10 core    "Your user is in a group with AdministratorAccess"   "Step 2.1–2.2: group admins" c_admins
check 15 core    "Budgets ob-zero-spend and ob-monthly-5usd alert"    "Step 5: create both budgets with email alerts" c_budgets
check 5  core    "AWS CLI 2.32+ and Region ap-south-1"                "Step 3: install --update; aws configure set region ap-south-1" c_cli
check 10 core    "account-facts.md: ten lines, no <blanks>"           "Step 5: the answer block fills it in" c_facts
check 5  core    "Fix-it: teammate config and env.sh fixed"           "Fix-it question 3" c_teammate
check 10 core    "incident.md has Symptom, Cause and Fix"             "Fix-it: fill in all three lines" c_incident
check 5  stretch "Account alias set"                                  "Step 2.3: create an account alias" c_alias
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0301/verify.sh.tmp ~/codekerdos/labs/0301/verify.sh && chmod +x ~/codekerdos/labs/0301/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0301/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0301/verify.sh
```

| Check | Points |
|---|---|
| CLI as IAM user; root and user MFA, no access keys | 45 |
| Admin group | 10 |
| Two budgets with alerts | 15 |
| CLI version, Region, `account-facts.md` | 15 |
| Fix-it and `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0301/verify-result.txt`
2. `account-facts.md` and `incident.md` from `~/codekerdos/labs/0301`

> 🔐 Never submit screenshots that show your full account ID, an MFA QR code, or a password.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `aws: error: argument command: Invalid choice … 'login'` | CLI older than 2.32 | Run the Step 3 install again (`--update` upgrades it) |
| `Unable to locate credentials` | Not signed in, or the session ended | `aws login --remote` |
| `Your session has expired` / `ExpiredToken` | The console session behind `aws login` ended | `aws login --remote` again |
| `AccessDenied … budgets:` or Billing pages say *you need permissions* | IAM access to billing isn't activated | Step 1.5, signed in as **root** |
| `The config profile (x) could not be found` | `AWS_PROFILE` points to a profile you don't have | `unset AWS_PROFILE`; remove it from `~/.bashrc` |
| `Could not connect to the endpoint URL` | Region typo, or no internet | `aws configure get region` must be `ap-south-1` |
| MFA codes are rejected | Phone clock out of sync | Turn on automatic date and time on the phone, try two fresh codes |
| `create-budget` says `DuplicateRecordException` | The budget already exists | Fine: check with `describe-budgets` |
| No budget email | Nothing has used credits yet, or it's in spam | Budgets mail only when a threshold is passed; check spam and the address |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Nothing to delete: the user, MFA devices and budgets **stay** for the whole course. At the end of each day:

```bash
aws logout
rm -rf ~/codekerdos/labs/0301/teammate
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- **Region** = a geographic area (`ap-south-1`); **AZ** = separate data centres inside it. Spread across AZs to
  survive a failure.
- **Shared responsibility:** AWS secures the cloud; you secure your users, data and firewall rules.
- **Root:** MFA, no access keys, kept in the safe. Daily work happens as a named **IAM user** with MFA (in
  companies: Identity Center).
- **`aws login`** = short-lived CLI credentials from your console sign-in. **No access keys on laptops.**
- **Budgets** with `IncludeCredit: false` watch your credits; alerts for actual **and** forecast.
- CLI config lives in `~/.aws/config`; `AWS_PROFILE`, `AWS_REGION` and `AWS_CONFIG_FILE` override it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- **AWS Organizations**, **IAM Identity Center** (SSO) and **Service Control Policies**: multi-account setups
  (Paid plan)
- **AWS Control Tower** and landing zones
- Hardware MFA keys (FIDO2 security keys): even stronger than an authenticator app
- Cost anomaly detection: lab 0314 touches on it

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [AWS Free Tier](https://aws.amazon.com/free/) · [Free Tier FAQs](https://aws.amazon.com/free/free-tier-faqs/)
- [Root user best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html)
- [Login with console credentials (`aws login`)](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)
- [Installing the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [Managing costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0302 — IAM: Users, Groups, Policies and Roles, With Least Privilege](0302-iam-least-privilege.md)
