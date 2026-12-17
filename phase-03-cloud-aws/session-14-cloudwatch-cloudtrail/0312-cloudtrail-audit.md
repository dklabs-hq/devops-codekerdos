# 0312 — CloudTrail: Who Did What, and When?

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 14 · CloudWatch & CloudTrail | ⭐ Core 45 min · 🚀 Stretch 10 min | 🟢 Event history is free; the first trail of management events is free · 🟡 its S3 bucket: a few cents of credits a month | AWS CloudTrail (event history, trails, log file validation), Amazon S3, IAM, STS |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

CloudWatch tells you **what is happening** to your systems. **CloudTrail** tells you **who did what** to your account:
every API call, from the console, the CLI or a program, is recorded with the identity, the time, the source IP and the
parameters. It's the first place security looks after an incident, the evidence auditors ask for, and the answer to
"who deleted the database?".

| Piece | What it is | Today |
|---|---|---|
| **Event** | One API call: who, what, when, from where, with which parameters, and the result | `AuthorizeSecurityGroupIngress` by `ravi.contractor` |
| **Event history** | The last **90 days** of management events, per Region, free, always on | `aws cloudtrail lookup-events` |
| **Trail** | Delivers events to **S3** (and optionally CloudWatch Logs) to keep them as long as you like | `ob-trail`, all Regions |
| **Management events** | Calls that change or read the account's resources (create, delete, modify, describe) | Recorded by default |
| **Data events** | Calls on the data itself (S3 object reads, Lambda invokes); high volume, paid | Not today |
| **Log file validation** | Signed digest files that prove nobody edited or deleted the delivered logs | On |

> 💡 **Analogy:** CloudTrail is the **CCTV and visitor register** of the building: it doesn't stop anyone, but it records
> who used which key card on which door, at what time. Event history is the last 90 days of footage; a trail copies the
> footage to your own vault for as long as you need it.

![CloudTrail: every API call from the console, CLI or SDK becomes an event with identity, time, source IP and parameters; event history keeps 90 days and answers lookup-events; the trail ob-trail delivers all Regions' events to the S3 bucket ob-trail with digest files for validation](images/0312-cloudtrail.svg)

### Your scenario

> 🎫 **Ticket OB-3121 · from the security lead:** "Our scanner says port 22 on the web servers' security group was opened
> **to the whole internet** last night. Find out who did it, when and from where, close it, cut off whoever did it, and
> make sure this evidence is kept longer than 90 days from now on."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Search event history by event name, user and time, and read a full CloudTrail event
- Identify the real person behind an assumed-role session
- Create a multi-Region trail to S3 with log file validation, and read delivered log files
- Investigate and contain a security change: evidence, revert, revoke access
- Explain management vs data events, event history vs trails, and what CloudTrail doesn't do

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0302](../session-09-cloud-iam/0302-iam-least-privilege.md) done | You know roles, trust policies and `assume-role` |
| [0308](../session-12-vpc/0308-two-tier-network.md) network | `ob-vpc` with `ob-web-sg` (Step 0 recreates the SG if it's gone) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here (It Also Replays Last Night)

The block prepares the lab **and** replays the incident you'll investigate in the Fix-it: a contractor's role opens port
22 on `ob-web-sg`. CloudTrail needs a few minutes to show it, which is why it happens now.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0312
cat > ~/codekerdos/labs/0312/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0312 — Start here. Writes env.sh, creates a contractor's role, and replays last night's incident:
# the contractor's session opens port 22 to 0.0.0.0/0 on ob-web-sg. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0312"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "signed in: account …${ACCOUNT: -4} as $(aws sts get-caller-identity --query Arn --output text | sed 's#.*:##'), region $AWS_REGION"
VPC=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=ob-vpc --query 'Vpcs[0].VpcId' --output text)
[ "$VPC" != None ] || { echo "  ✖ ob-vpc not found → run lab 0307's build-vpc.sh first"; exit 1; }
WEBSG=$(aws ec2 describe-security-groups --filters Name=vpc-id,Values="$VPC" Name=group-name,Values=ob-web-sg --query 'SecurityGroups[0].GroupId' --output text)
if [ "$WEBSG" = None ]; then
  WEBSG=$(aws ec2 create-security-group --group-name ob-web-sg --description "Orbit Bazaar web tier: HTTP from the internet" --vpc-id "$VPC" \
    --tag-specifications 'ResourceType=security-group,Tags=[{Key=Name,Value=ob-web-sg},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0308}]' --query GroupId --output text)
  aws ec2 authorize-security-group-ingress --group-id "$WEBSG" --protocol tcp --port 80 --cidr 0.0.0.0/0 >/dev/null; ok "recreated ob-web-sg"
fi
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export ACCOUNT=$ACCOUNT VPC=$VPC WEBSG=$WEBSG
export TRAIL_BUCKET=ob-trail-$ACCOUNT
EOF
ok "env.sh: ob-web-sg $WEBSG, trail bucket ob-trail-$ACCOUNT"

if ! aws iam get-role --role-name ob-contractor >/dev/null 2>&1; then
  aws iam create-role --role-name ob-contractor --tags Key=Project,Value=orbit-bazaar Key=Lab,Value=0312 \
    --assume-role-policy-document "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",\"Principal\":{\"AWS\":\"arn:aws:iam::$ACCOUNT:root\"},\"Action\":\"sts:AssumeRole\"}]}" >/dev/null
  aws iam put-role-policy --role-name ob-contractor --policy-name ob-contractor-network \
    --policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":["ec2:Describe*","ec2:AuthorizeSecurityGroupIngress","ec2:RevokeSecurityGroupIngress"],"Resource":"*"}]}'
fi
ok "role ob-contractor (a contractor's network access)"
CREDS=""
for try in 1 2 3 4 5 6 7 8; do
  CREDS=$(aws sts assume-role --role-arn "arn:aws:iam::$ACCOUNT:role/ob-contractor" --role-session-name ravi.contractor \
    --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]' --output text 2>/dev/null) && break
  sleep 5
done
[ -n "$CREDS" ] || { echo "  ✖ couldn't assume ob-contractor yet: wait 30 seconds and run this block again"; exit 1; }
read -r AK SK ST <<< "$CREDS"
( export AWS_ACCESS_KEY_ID=$AK AWS_SECRET_ACCESS_KEY=$SK AWS_SESSION_TOKEN=$ST
  aws ec2 describe-security-groups --group-ids "$WEBSG" >/dev/null
  aws ec2 authorize-security-group-ingress --group-id "$WEBSG" --protocol tcp --port 22 --cidr 0.0.0.0/0 >/dev/null 2>&1 || true )
unset AK SK ST CREDS
ok "last night replayed (the Fix-it investigates it)"
cat > trail-notes.md <<'EOF'
# CloudTrail notes

Event history vs a trail:          <…>
Management vs data events:         <…>
Why IAM events are in us-east-1:   <…>
EOF
echo "READY — run: source ~/codekerdos/labs/0312/env.sh"
START_SH
mv ~/codekerdos/labs/0312/start-lab.sh.tmp ~/codekerdos/labs/0312/start-lab.sh && chmod +x ~/codekerdos/labs/0312/start-lab.sh && ~/codekerdos/labs/0312/start-lab.sh
```

</details>

✅ **Checkpoint:** `role ob-contractor …`, `last night replayed …`, `READY`. Don't look at the security group yet: the
Fix-it starts from the evidence, like a real investigation.

> 🔁 **New terminal?** `source ~/codekerdos/labs/0312/env.sh`.

---

### ⭐ Step 1 — Event History: Your Own Footprints

```bash
source ~/codekerdos/labs/0312/env.sh && cd ~/codekerdos/labs/0312
aws cloudtrail lookup-events --max-results 15 --query 'Events[].[EventTime,EventName,Username]' --output table
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=TerminateInstances \
  --max-results 5 --query 'Events[].[EventTime,Username,Resources[0].ResourceName]' --output text
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=RunInstances \
  --max-results 5 --query 'Events[].[EventTime,Username,Resources[?ResourceType==`AWS::EC2::Instance`].ResourceName | [0]]' --output text | tee events.txt
aws cloudtrail lookup-events --region us-east-1 --lookup-attributes AttributeKey=EventName,AttributeValue=CreateRole \
  --max-results 5 --query 'Events[].[EventTime,Username,Resources[0].ResourceName]' --output text
```

**🔍 Lookup attributes you can search by**

| `AttributeKey` | Example value |
|---|---|
| `EventName` | `RunInstances`, `DeleteDBInstance`, `ConsoleLogin`, `AuthorizeSecurityGroupIngress` |
| `Username` | `ob-admin`, or a role **session name** such as `ravi.contractor` |
| `ResourceName` | `i-0abc…`, `ob-db`, `sg-0abc…` |
| `EventSource` | `ec2.amazonaws.com`, `s3.amazonaws.com`, `iam.amazonaws.com` |
| `ReadOnly` | `false` = only calls that **changed** something |

| Fact | Why it matters |
|---|---|
| Event history is **per Region** | EC2 calls in Mumbai are in Mumbai's history |
| **Global** services (IAM, STS role creation, console sign-in) log in **`us-east-1`** | That's why `CreateRole` needed `--region us-east-1` |
| Events appear about **5 minutes** after the call (sometimes up to 15) | "Nothing found" right after an action is normal |

✅ **Checkpoint:** a table of recent calls (yours, as `ob-admin`), your `TerminateInstances` and `RunInstances` from
earlier labs in `events.txt`, and `CreateRole … ob-contractor` from `us-east-1`.

---

### ⭐ Step 2 — Read One Event, Field by Field

```bash
source ~/codekerdos/labs/0312/env.sh && cd ~/codekerdos/labs/0312
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=RunInstances --max-results 1 \
  --query 'Events[0].CloudTrailEvent' --output text | python3 -m json.tool > one-event.json
python3 -c "
import json; e = json.load(open('one-event.json'))
for k in ['eventTime', 'eventSource', 'eventName', 'awsRegion', 'sourceIPAddress', 'userAgent', 'eventID', 'readOnly']:
    print(f'{k:17} {e.get(k)}')
print(f'{\"userIdentity.arn\":17} {e[\"userIdentity\"][\"arn\"]}')
print(f'{\"instanceType\":17} {e[\"requestParameters\"][\"instanceType\"]}')
"
```

**🔍 The fields investigators read**

| Field | Answers |
|---|---|
| `userIdentity.arn` / `.type` | **Who**: an IAM user, an assumed role (`assumed-role/<role>/<session>`), root, or an AWS service |
| `eventTime` | **When** (UTC) |
| `sourceIPAddress`, `userAgent` | **From where, with what**: your IP and `aws-cli/2.x`, or `console.amazonaws.com` |
| `eventSource`, `eventName` | **What**: the service and the API call |
| `requestParameters` | **With which details**: instance type, port, CIDR… |
| `responseElements` / `errorCode` | **What happened**: the result, or `AccessDenied`, `Client.InvalidPermission.Duplicate`… |
| `eventID` | The event's unique ID: quote it in incident reports |

✅ **Checkpoint:** your `RunInstances` with `userIdentity.arn … user/ob-admin`, your public IP, `aws-cli/2.…`, and
`instanceType t3.micro`. Fill in `trail-notes.md` line 3 (`nano`).

---

### ⭐ Step 3 — A Trail: Keep the Evidence Longer Than 90 Days

```bash
source ~/codekerdos/labs/0312/env.sh && cd ~/codekerdos/labs/0312
aws s3api create-bucket --bucket "$TRAIL_BUCKET" --create-bucket-configuration LocationConstraint="$AWS_REGION" --query Location --output text
aws s3api put-bucket-tagging --bucket "$TRAIL_BUCKET" --tagging 'TagSet=[{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0312}]'
cat > trail-bucket-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "CloudTrailAclCheck", "Effect": "Allow", "Principal": { "Service": "cloudtrail.amazonaws.com" },
      "Action": "s3:GetBucketAcl", "Resource": "arn:aws:s3:::$TRAIL_BUCKET",
      "Condition": { "StringEquals": { "aws:SourceArn": "arn:aws:cloudtrail:$AWS_REGION:$ACCOUNT:trail/ob-trail" } } },
    { "Sid": "CloudTrailWrite", "Effect": "Allow", "Principal": { "Service": "cloudtrail.amazonaws.com" },
      "Action": "s3:PutObject", "Resource": "arn:aws:s3:::$TRAIL_BUCKET/AWSLogs/$ACCOUNT/*",
      "Condition": { "StringEquals": { "s3:x-amz-acl": "bucket-owner-full-control",
                                       "aws:SourceArn": "arn:aws:cloudtrail:$AWS_REGION:$ACCOUNT:trail/ob-trail" } } }
  ]
}
EOF
aws s3api put-bucket-policy --bucket "$TRAIL_BUCKET" --policy file://trail-bucket-policy.json
aws s3api put-bucket-lifecycle-configuration --bucket "$TRAIL_BUCKET" --lifecycle-configuration \
  '{"Rules":[{"ID":"keep-one-year","Status":"Enabled","Filter":{},"Expiration":{"Days":365}}]}'
aws cloudtrail create-trail --name ob-trail --s3-bucket-name "$TRAIL_BUCKET" \
  --is-multi-region-trail --include-global-service-events --enable-log-file-validation \
  --tags-list Key=Project,Value=orbit-bazaar Key=Lab,Value=0312 --query 'TrailARN' --output text
aws cloudtrail start-logging --name ob-trail
aws cloudtrail get-trail-status --name ob-trail --query '[IsLogging,LatestDeliveryTime]' --output text
```

**🔍 What you built**

| Setting | Why |
|---|---|
| Bucket policy for `cloudtrail.amazonaws.com` with `aws:SourceArn` | Only **this** trail may write, and only under `AWSLogs/<account>/` |
| `--is-multi-region-trail` | Events from **every** Region; attackers like to work in Regions nobody watches |
| `--include-global-service-events` | IAM, STS and console sign-in events too |
| `--enable-log-file-validation` | Hourly **digest** files, signed by AWS: prove logs weren't changed |
| Lifecycle `Expiration 365` | Keep a year; delete after (the bill stays tiny) |
| First trail of management events | **Free**: you only pay for the S3 storage |

✅ **Checkpoint:** a trail ARN; `True None` at first (nothing delivered yet). Within 5–15 minutes the delivery time fills
in (Step 4). Fill in `trail-notes.md` lines 1 and 2.

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>trail-notes.md</code></summary>

```bash
cat > ~/codekerdos/labs/0312/trail-notes.md <<'EOF'
# CloudTrail notes

Event history vs a trail:          event history = last 90 days, per Region, free, always on; a trail copies events to S3 (or CloudWatch Logs) for as long as you keep them
Management vs data events:         management = calls on resources (create, modify, delete, describe), on by default; data = calls on the data inside (S3 GetObject, Lambda Invoke), high volume, paid, off by default
Why IAM events are in us-east-1:   IAM, STS role management and console sign-in are global services, and CloudTrail records global service events in us-east-1
EOF
cat ~/codekerdos/labs/0312/trail-notes.md
```

</details>

---

### ⭐ Step 4 — Read the Delivered Log Files

```bash
source ~/codekerdos/labs/0312/env.sh && cd ~/codekerdos/labs/0312
until [ "$(aws cloudtrail get-trail-status --name ob-trail --query LatestDeliveryTime --output text)" != None ]; do echo "waiting for the first delivery…"; sleep 30; done
aws s3 ls "s3://$TRAIL_BUCKET/AWSLogs/$ACCOUNT/CloudTrail/" 
KEY=$(aws s3api list-objects-v2 --bucket "$TRAIL_BUCKET" --prefix "AWSLogs/$ACCOUNT/CloudTrail/$AWS_REGION/" --query 'sort_by(Contents, &LastModified)[-1].Key' --output text)
echo "$KEY"
aws s3 cp "s3://$TRAIL_BUCKET/$KEY" - | gunzip | python3 -c "
import json, sys
for r in json.load(sys.stdin)['Records'][:8]:
    print(r['eventTime'], r['eventName'].ljust(32), r['userIdentity'].get('arn', r['userIdentity'].get('type')))
"
```

**🔍 Where things land:** `AWSLogs/<account>/CloudTrail/<region>/<yyyy>/<mm>/<dd>/<file>.json.gz`, one folder per Region
(that's the multi-Region trail at work), each file a gzipped JSON list of `Records`: the same events as event history,
kept as long as your lifecycle rule says. Digest files go to `AWSLogs/<account>/CloudTrail-Digest/` once an hour.

✅ **Checkpoint:** several Region folders (`ap-south-1/`, `us-east-1/`, …), a `.json.gz` key, and up to 8 event lines
with times, names and identities.

---

### 🚀 Step 5 — Prove the Logs Weren't Touched  ·  *stretch*

Digest files arrive once an hour, so run this an hour or more after Step 3:

```bash
source ~/codekerdos/labs/0312/env.sh && cd ~/codekerdos/labs/0312
START=$(aws cloudtrail describe-trails --trail-name-list ob-trail --query 'trailList[0].TrailARN' --output text)
aws cloudtrail validate-logs --trail-arn "$START" \
  --start-time "$(date -u -d '-2 hours' +%Y-%m-%dT%H:%M:%SZ 2>/dev/null || date -u -v-2H +%Y-%m-%dT%H:%M:%SZ)" 2>&1 | tee validate.txt | tail -4
```

✅ **Checkpoint:** `validate.txt` ends with lines like `1/1 digest files valid` and `N/N log files valid`. If someone had
edited or deleted a log file in the bucket, it would say `INVALID` or `not found`.

---

## 🧪 Fix-it: "Who Opened Port 22 to the World?"  ·  ~15 min

> 🎫 **Incident OB-3122:** "The scanner found `tcp 22 0.0.0.0/0` on `ob-web-sg`. Nobody in the team admits to it. Find
> **who**, **when** and **from where**, then close it and cut off the access that did it."

1. Confirm the finding without changing anything:
   `aws ec2 describe-security-group-rules --filters Name=group-id,Values=$WEBSG --query 'SecurityGroupRules[?!IsEgress].[FromPort,CidrIpv4]' --output text`
2. Find the event: search event history for `AuthorizeSecurityGroupIngress` and read the one that opened port 22 to
   `0.0.0.0/0`. Who is the identity (the role **and** the session name), what time, which source IP, which event ID? Save the
   answer in `who-did-it.txt`.
3. Contain it: close the port, then make sure the contractor's role can't do it again. Prove both.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–2: <code>who-did-it.txt</code> from the evidence (paste the whole block into your terminal)</summary>

1. The rule list shows `22 0.0.0.0/0` next to `80 0.0.0.0/0`: the finding is real.
2. Search event history and pick the event that opened port 22 to `0.0.0.0/0`. Paste into your terminal:

```bash
source ~/codekerdos/labs/0312/env.sh && cd ~/codekerdos/labs/0312
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=AuthorizeSecurityGroupIngress \
  --max-results 20 --query 'Events[].CloudTrailEvent' --output json > sg-events.json
python3 - <<'EOF' | tee who-did-it.txt
import json
for raw in json.load(open("sg-events.json")):
    e = json.loads(raw)
    for perm in ((e.get("requestParameters") or {}).get("ipPermissions") or {}).get("items", []):
        cidrs = [r.get("cidrIp") for r in (perm.get("ipRanges") or {}).get("items", [])]
        if perm.get("fromPort") == 22 and "0.0.0.0/0" in cidrs:
            print("Who (identity):     ", e["userIdentity"]["arn"])
            print("Role behind it:     ", e["userIdentity"]["sessionContext"]["sessionIssuer"]["arn"])
            print("When (UTC):         ", e["eventTime"])
            print("From (source IP):   ", e["sourceIPAddress"])
            print("With (user agent):  ", e["userAgent"][:60])
            print("What:               ", e["eventName"], "on", e["requestParameters"]["groupId"], "tcp 22 from 0.0.0.0/0")
            print("Event ID:           ", e["eventID"])
            raise SystemExit
print("Not found yet: CloudTrail can take up to 15 minutes. Wait and run this block again.")
EOF
```

`Who (identity): arn:aws:sts::<account>:assumed-role/ob-contractor/ravi.contractor`, the role
`arn:aws:iam::<account>:role/ob-contractor`, the time Step 0 ran, the source IP (in this replay it's your own, because
you ran it), and the event ID. The **session name** is how you find the person behind a shared role: name sessions
after people, always.

</details>

<details>
<summary>✅ <b>Click to view</b> — answer to question 3: contain it, with the commands</summary>

```bash
source ~/codekerdos/labs/0312/env.sh && cd ~/codekerdos/labs/0312
aws ec2 revoke-security-group-ingress --group-id "$WEBSG" --protocol tcp --port 22 --cidr 0.0.0.0/0 --query Return
aws iam delete-role-policy --role-name ob-contractor --policy-name ob-contractor-network
aws iam delete-role --role-name ob-contractor
aws ec2 describe-security-group-rules --filters Name=group-id,Values="$WEBSG" --query 'SecurityGroupRules[?!IsEgress].[FromPort,CidrIpv4]' --output text
aws iam get-role --role-name ob-contractor 2>&1 | grep -o 'NoSuchEntity'
```

`True`; only `80 0.0.0.0/0` is left; `NoSuchEntity`: the role is gone. Credentials already handed out by `assume-role` stay
valid until they expire (at most an hour here) **unless** you revoke them, but the policy that allowed the change is gone,
so they can't change security groups any more. In production you'd also use the console's **Revoke active sessions**
button and tell the contractor's manager.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0312/incident.md <<'EOF'
Symptom: <what the scanner found>
Cause:   <who did it, when, from where, how you know (event ID)>
Fix:     <what you closed and cut off, and the proof>
EOF
nano ~/codekerdos/labs/0312/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cd ~/codekerdos/labs/0312
WHO=$(grep '^Who' who-did-it.txt | awk '{print $NF}'); WHEN=$(grep '^When' who-did-it.txt | awk '{print $NF}')
IP=$(grep '^From' who-did-it.txt | awk '{print $NF}'); EID=$(grep '^Event ID' who-did-it.txt | awk '{print $NF}')
cat > incident.md <<EOF
Symptom: ob-web-sg had an inbound rule tcp 22 from 0.0.0.0/0: SSH open to the whole internet on the web tier
Cause:   CloudTrail event $EID: AuthorizeSecurityGroupIngress by $WHO (role ob-contractor, session ravi.contractor) at $WHEN from $IP
Fix:     revoked tcp 22 0.0.0.0/0 (only port 80 remains), deleted the ob-contractor role and its policy (get-role: NoSuchEntity); the trail ob-trail now keeps events in S3 beyond 90 days
EOF
cat incident.md
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- An **organization trail** records every account into a separate, locked-down **log archive** account; nobody in the
  workload accounts can delete it.
- Trails also go to **CloudWatch Logs** with metric filters and alarms for the dangerous calls (root sign-in, security
  group changes, IAM policy changes, `StopLogging`): the CIS benchmark alarms. **GuardDuty** reads CloudTrail and flags
  suspicious behaviour automatically.
- Shared roles are assumed with **session names tied to people** (Identity Center does this for you), so "who" always
  has an answer.
- **CloudTrail Lake** or Athena queries the archive with SQL for investigations.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0312
cat > ~/codekerdos/labs/0312/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0312 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0312/verify-result.txt for submission.
# Read-only: it only describes your AWS resources and never changes them. Run it BEFORE Cleanup.
# Works on Ubuntu (WSL2 or EC2), macOS and AWS CloudShell.
set -u
LAB=0312; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
TB="ob-trail-$ACCOUNT"
VPC=$(a ec2 describe-vpcs --filters Name=tag:Name,Values=ob-vpc --query 'Vpcs[0].VpcId')
WEBSG=$(a ec2 describe-security-groups --filters Name=vpc-id,Values="$VPC" Name=group-name,Values=ob-web-sg --query 'SecurityGroups[0].GroupId')
c_trail()    { [ "$(a cloudtrail describe-trails --trail-name-list ob-trail --query "trailList[0].join(',', [to_string(IsMultiRegionTrail), to_string(LogFileValidationEnabled), to_string(IncludeGlobalServiceEvents), S3BucketName])")" = "true,true,true,$TB" ] \
               && [ "$(a cloudtrail get-trail-status --name ob-trail --query IsLogging)" = True ]; }
c_bucket()   { local p; p=$(a s3api get-bucket-policy --bucket "$TB" --query Policy | tr -d ' \n')
               printf '%s' "$p" | grep -q '"Service":"cloudtrail.amazonaws.com"' && printf '%s' "$p" | grep -q 'aws:SourceArn' \
               && a s3api get-bucket-lifecycle-configuration --bucket "$TB" --query 'Rules[0].Expiration.Days' | grep -q '^365$' \
               && [ "$(a s3api get-public-access-block --bucket "$TB" --query 'PublicAccessBlockConfiguration.BlockPublicPolicy')" = True ]; }
c_delivered(){ [ "$(a s3api list-objects-v2 --bucket "$TB" --prefix "AWSLogs/$ACCOUNT/CloudTrail/" --max-items 5 --query 'length(Contents)')" -ge 1 ]; }
c_events()   { grep -qE '[0-9]{4}-[0-9]{2}-[0-9]{2}.*(ob-admin|[a-z])' "$DIR/events.txt"; }
c_who()      { local F="$DIR/who-did-it.txt"; grep -q 'assumed-role/ob-contractor/ravi.contractor' "$F" \
               && grep -qE '^Event ID: +[0-9a-f]{8}-[0-9a-f]{4}-' "$F" && grep -qE '^When \(UTC\): +20[0-9]{2}-' "$F" && grep -qE '^From \(source IP\): +[0-9a-f.:]+' "$F"; }
c_closed()   { ! a ec2 describe-security-group-rules --filters Name=group-id,Values="$WEBSG" --query 'SecurityGroupRules[?!IsEgress].FromPort' | grep -qw 22; }
c_cutoff()   { ! aws iam get-role --role-name ob-contractor >/dev/null 2>&1 || [ "$(a iam list-role-policies --role-name ob-contractor --query 'length(PolicyNames)')" -eq 0 ]; }
c_notes()    { filled "$DIR/trail-notes.md" && [ "$(grep -cE '^[A-Za-z ].*:[[:space:]]+[a-z]' "$DIR/trail-notes.md")" -ge 3 ]; }
c_incident() { incident "$DIR/incident.md"; }
c_valid()    { grep -qE '[0-9]+/[0-9]+ digest files valid' "$DIR/validate.txt"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · account: …${ACCOUNT: -4} · $AWS_REGION"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "ob-trail: all Regions, validation, logging"       "Step 3" c_trail
check 10 core    "Trail bucket: CloudTrail-only policy, 365 days"   "Step 3: bucket policy and lifecycle" c_bucket
check 10 core    "Log files delivered to the bucket"                "Step 4: wait 5–15 minutes after Step 3" c_delivered
check 10 core    "events.txt: your RunInstances history"            "Step 1" c_events
check 15 core    "who-did-it.txt: identity, time, IP, event ID"     "Fix-it question 2" c_who
check 15 core    "Port 22 is closed on ob-web-sg"                   "Fix-it question 3: revoke-security-group-ingress" c_closed
check 10 core    "The contractor's access is cut off"               "Fix-it question 3: delete the role's policy and the role" c_cutoff
check 5  core    "trail-notes.md: three answers"                    "Steps 2–3" c_notes
check 15 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 5  stretch "validate.txt: digest files valid"                 "Step 5 (an hour after Step 3)" c_valid
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0312/verify.sh.tmp ~/codekerdos/labs/0312/verify.sh && chmod +x ~/codekerdos/labs/0312/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0312/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0312/verify.sh
```

| Check | Points |
|---|---|
| Trail, bucket, delivery | 30 |
| Event history and the investigation | 25 |
| Containment | 25 |
| `trail-notes.md` and `incident.md` | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0312/verify-result.txt`
2. `who-did-it.txt`, `trail-notes.md` and `incident.md` from `~/codekerdos/labs/0312`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `lookup-events` returns nothing for an action you just did | Delivery delay (about 5, up to 15 minutes) | Wait and search again |
| `CreateRole` / IAM events not found | Wrong Region: global services log in `us-east-1` | Add `--region us-east-1` |
| `InsufficientS3BucketPolicyException` | The bucket policy doesn't match the trail (name, Region or account) | Recreate `trail-bucket-policy.json` exactly as in Step 3; the trail name must be `ob-trail` |
| `TrailAlreadyExistsException` | You created it before | Fine: `aws cloudtrail start-logging --name ob-trail` |
| `LatestDeliveryTime` stays `None` | First delivery can take 15 minutes, or `start-logging` wasn't run | `get-trail-status`; run `start-logging` |
| `who-did-it.txt` says *Not found yet* | The replayed event hasn't reached event history | Wait 10 minutes, run the block again |
| Step 0: `couldn't assume ob-contractor yet` | A new role takes a few seconds to become usable | Wait 30 seconds and paste the block again |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**Keep `ob-trail` and its bucket** for now: it's your account's black box for the rest of Phase 3, and lab 0314 looks at
what it costs before deciding. The contractor role is already gone (Fix-it). Nothing else to remove.

```bash
source ~/codekerdos/labs/0312/env.sh
aws cloudtrail get-trail-status --name ob-trail --query IsLogging --output text
aws iam get-role --role-name ob-contractor 2>&1 | grep -c NoSuchEntity
```

`True`, then `1`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- CloudTrail records **who did what, when, from where** for every API call: console, CLI and SDK alike.
- **Event history**: 90 days, per Region, free; global services (IAM, sign-in) in `us-east-1`; ~5 minutes delay.
- A **trail** keeps events in S3 as long as you want: multi-Region, global events, **log file validation**, a locked-down bucket.
- Read `userIdentity.arn` (assumed-role/**role**/**session**), `eventTime`, `sourceIPAddress`, `requestParameters`, `eventID`.
- Incident order: **evidence → revert → cut off access → record**. Name role sessions after people.
- CloudTrail **records**; it doesn't **prevent** or **alert** by itself (add CloudWatch alarms or GuardDuty).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- **Data events** (S3 object-level, Lambda) and Insights events (unusual API volume)
- Trails to **CloudWatch Logs** with CIS metric filters and alarms
- Organization trails and a log archive account
- **CloudTrail Lake** and querying trails with Athena
- **GuardDuty** threat detection and **AWS Config** (resource configuration history)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [What is AWS CloudTrail?](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [Viewing events with event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)
- [CloudTrail record contents](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)
- [Amazon S3 bucket policy for CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/create-s3-bucket-policy-for-cloudtrail.html) · [Validating log file integrity](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 15 — [0313 — Backup and Disaster Recovery: AWS Backup and a DR Drill](../session-15-backup-dr/0313-backup-dr-drill.md)
