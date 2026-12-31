# 0812 — AWS Security Services: GuardDuty, Security Hub and Alerts by Email

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 8 · Monitoring, Logging & Security | 51 · Security scanning and AWS security services | ⭐ Core 55 min (findings arrive while you work) · 🚀 Stretch 10 min | 🟡 GuardDuty and Security Hub CSPM: 30-day free trials (per account and Region). AWS Config: about US$0.003 per recorded change, so cents. **Everything is switched off at the end of this lab** | Amazon GuardDuty, AWS Security Hub CSPM, AWS Config, Amazon EventBridge, Amazon SNS, AWS CLI |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Trivy checks what **you** build. AWS has its own security services that watch the **account**: who calls which API from where,
what your instances talk to, and whether your resources follow best practice. They need no agents on the kops nodes.

| Service | Watches | Gives you | Here |
|---|---|---|---|
| **GuardDuty** | CloudTrail management events, VPC flow logs, DNS queries (read by AWS, nothing for you to enable or store) | **Threat findings**: crypto-mining, contact with known command-and-control domains, port scans, credential misuse | Sample findings + one real finding from a pod |
| **Security Hub CSPM** | AWS Config's record of your resources | **Posture findings** against standards (AWS Foundational Security Best Practices): open security groups, unencrypted volumes… | FSBP on 3 resource types |
| **AWS Config** | Resource configurations and their changes | The inventory Security Hub's controls evaluate | A recorder limited to security groups, volumes, buckets |
| **EventBridge** | Every finding as an event | Routing by **pattern** | High-severity GuardDuty findings → SNS |
| **SNS** | Messages to subscribers | An email per high finding | Topic `ob-security-alerts` |

```text
 pod in shop ─ DNS query to a known C2 domain ─► VPC resolver ─► GuardDuty ─► finding (severity 8) ─┬─► Security Hub CSPM
 CloudTrail / VPC flow logs ──────────────────────────────────►   (threats)                        │      + FSBP control results
                                                                                                    │        ▲ AWS Config (3 types)
                                                                                                    └─► EventBridge rule
                                                                                                        severity >= 7 ─► SNS ─► email
```

![AWS security services around the cluster: GuardDuty reads CloudTrail, VPC flow logs and DNS queries without agents and raises threat findings, such as a pod resolving a known command-and-control test domain; Security Hub CSPM collects GuardDuty findings and evaluates AWS Foundational Security Best Practices controls from an AWS Config recorder limited to three resource types; an EventBridge rule matches GuardDuty findings with numeric severity 7 or higher and sends them to an SNS topic that emails you; everything is disabled at the end of the lab to stay inside the free trials](images/0812-aws-security.svg)

> 💰 **Credit guard for this lab.** Both trials are free for 30 days from the first time you enable them in a Region; after that
> they bill per event and per check. The cleanup disables GuardDuty, Security Hub CSPM and the Config recorder, and the verify
> script's last check reminds you. Mini Project 7 and the assignment may enable them again **within** those 30 days.

### Your scenario

> 🎫 **Ticket OB-8101 · from Meera:** "The customer's questionnaire continues: do we detect threats in the AWS account, do we check
> configuration against a standard, and does someone get told when it's serious? Show me evidence, then switch it off until we
> sign a production budget."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Enable GuardDuty with only the protections you need, generate sample findings and trigger a real one safely
- Read a finding: type, severity, resource, evidence
- Enable Security Hub CSPM with one standard on a cost-limited AWS Config recorder, and read control results
- Route high-severity findings to email with an EventBridge pattern and SNS
- Check trial status and switch security services off cleanly

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Lab 0801 | Cluster running (`kubectl get nodes`), AWS CLI signed in (`aws sts get-caller-identity`) |
| An email address you can read now | For the SNS subscription confirmation |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0812
cat > ~/codekerdos/labs/0812/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0812 — Start here. Checks AWS, the cluster and credits; reports whether GuardDuty / Security Hub CSPM / Config are already on;
# writes ~/codekerdos/labs/0812/env.sh. Changes nothing in AWS. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0812"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "AWS CLI signed in: account …${ACCOUNT: -4}, region $AWS_REGION"
LABS="$HOME/codekerdos/labs"
[ -f "$LABS/k8s.env" ] || { echo "  ✖ $LABS/k8s.env not found → lab 0801, Step 0"; exit 1; }
. "$LABS/k8s.env"
command -v kubectl >/dev/null 2>&1 || { echo "  ✖ kubectl not found → lab 0801, Step 0"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "  ✖ kubectl can't reach the cluster → run ~/codekerdos/labs/k8s-login.sh (k8s-myip.sh if your IP changed)"; exit 1; }
ok "cluster reachable: $(kubectl get nodes --no-headers 2>/dev/null | grep -c ' Ready ') nodes Ready ($(kubectl version -o json 2>/dev/null | python3 -c 'import json,sys; print(json.load(sys.stdin)["serverVersion"]["gitVersion"])' 2>/dev/null))"
OWNER=$(echo "$GHUSER" | tr '[:upper:]' '[:lower:]'); IMG="ghcr.io/$OWNER/ob-shop-api"
R="$LABS/ob-shop-k8s"
if [ -d "$R/.git" ]; then git -C "$R" switch -q main && git -C "$R" pull -q --ff-only && ok "ob-shop-k8s updated"
else gh repo clone "$GHUSER/ob-shop-k8s" "$R" -- -q && ok "cloned $GHUSER/ob-shop-k8s"; fi
aws freetier get-account-plan-state --region us-east-1 --query '[accountPlanType, accountPlanStatus, accountPlanRemainingCredits.amount]' --output text 2>/dev/null \
  | { read -r T S C || true; ok "account plan: ${T:-?} ${S:-?}, credits left: US\$${C:-?}"; }
D=$(aws guardduty list-detectors --query 'DetectorIds[0]' --output text 2>/dev/null || true)
[ "$D" = None ] || [ -z "$D" ] && ok "GuardDuty: off in $AWS_REGION" || echo "  ⚠ GuardDuty already on in $AWS_REGION (detector $D): the steps reuse it"
aws securityhub describe-hub >/dev/null 2>&1 && echo "  ⚠ Security Hub CSPM already on in $AWS_REGION: the steps reuse it" || ok "Security Hub CSPM: off in $AWS_REGION"
R=$(aws configservice describe-configuration-recorders --query 'ConfigurationRecorders[0].name' --output text 2>/dev/null || true)
[ "$R" = None ] || [ -z "$R" ] && ok "AWS Config: no recorder" || echo "  ⚠ AWS Config recorder '$R' exists: Step 4 checks what it records"
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER="" ACCOUNT=$ACCOUNT
export TOPIC_ARN=arn:aws:sns:$AWS_REGION:$ACCOUNT:ob-security-alerts
export CONFIG_BUCKET=ob-config-$ACCOUNT-$AWS_REGION
cd $W
EOF
ok "env.sh (AWS_REGION, ACCOUNT, TOPIC_ARN, CONFIG_BUCKET)"
echo "READY — run: source ~/codekerdos/labs/0812/env.sh"
START_SH
mv ~/codekerdos/labs/0812/start-lab.sh.tmp ~/codekerdos/labs/0812/start-lab.sh && chmod +x ~/codekerdos/labs/0812/start-lab.sh && ~/codekerdos/labs/0812/start-lab.sh
```

</details>

✅ **Checkpoint:** the plan line, three `off` / `no recorder` lines (or `⚠` if a service is already on), `env.sh`, `READY`.

---

### ⭐ Step 1 — The Alert Path First: SNS and EventBridge

Build the notification path before the findings, so you don't miss them:

```bash
source ~/codekerdos/labs/0812/env.sh
read -r -p "Email for security alerts: " EMAIL
aws sns create-topic --name ob-security-alerts --tags Key=project,Value=ob-k8s Key=phase,Value=8 --query TopicArn --output text
aws sns set-topic-attributes --topic-arn "$TOPIC_ARN" --attribute-name Policy --attribute-value "$(python3 -c '
import json, sys
print(json.dumps({"Version": "2012-10-17", "Statement": [{"Sid": "EventBridgePublishesFindings", "Effect": "Allow",
  "Principal": {"Service": "events.amazonaws.com"}, "Action": "sns:Publish", "Resource": sys.argv[1],
  "Condition": {"ArnEquals": {"aws:SourceArn": "arn:aws:events:" + sys.argv[2] + ":" + sys.argv[3] + ":rule/ob-guardduty-high"}}}]}))' "$TOPIC_ARN" "$AWS_REGION" "$ACCOUNT")"
aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol email --notification-endpoint "$EMAIL"
cat > guardduty-high.json <<'EOF'
{
  "source": ["aws.guardduty"],
  "detail-type": ["GuardDuty Finding"],
  "detail": { "severity": [{ "numeric": [">=", 7] }] }
}
EOF
aws events put-rule --name ob-guardduty-high --event-pattern file://guardduty-high.json \
  --description "OB-8101: GuardDuty findings with severity 7 or higher (High, Critical) to email" --tags Key=project,Value=ob-k8s
aws events put-targets --rule ob-guardduty-high --targets "Id=email,Arn=$TOPIC_ARN"
```

Open the email from **AWS Notifications** and click **Confirm subscription**. Then:

```bash
source ~/codekerdos/labs/0812/env.sh
aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN" --query 'Subscriptions[].SubscriptionArn' --output text
aws events test-event-pattern --event-pattern file://guardduty-high.json \
  --event '{"id":"1","account":"'"$ACCOUNT"'","source":"aws.guardduty","time":"2026-12-29T10:00:00Z","region":"'"$AWS_REGION"'","resources":[],"detail-type":"GuardDuty Finding","detail":{"severity":8}}'
aws events test-event-pattern --event-pattern file://guardduty-high.json \
  --event '{"id":"1","account":"'"$ACCOUNT"'","source":"aws.guardduty","time":"2026-12-29T10:00:00Z","region":"'"$AWS_REGION"'","resources":[],"detail-type":"GuardDuty Finding","detail":{"severity":2}}'
```

| Piece | Why |
|---|---|
| `numeric: [">=", 7]` | GuardDuty's `severity` is a **number**: 1–3.9 Low, 4–6.9 Medium, 7–8.9 High, 9–10 Critical |
| Topic policy: only `events.amazonaws.com`, only from **this rule** (`aws:SourceArn`) | Least privilege: nobody else can publish fake alerts to your inbox |
| `test-event-pattern` | Test the pattern locally, before any finding exists (like `amtool routes test`) |

✅ **Checkpoint:** after confirming, the subscription is an ARN (not `PendingConfirmation`); the first test prints
`"Result": true`, the second `"Result": false`.

---

### ⭐ Step 2 — GuardDuty: Only What You Need

```bash
source ~/codekerdos/labs/0812/env.sh
D=$(aws guardduty list-detectors --query 'DetectorIds[0]' --output text)
[ "$D" != None ] || D=$(aws guardduty create-detector --enable --finding-publishing-frequency FIFTEEN_MINUTES \
  --features Name=S3_DATA_EVENTS,Status=DISABLED Name=EKS_AUDIT_LOGS,Status=DISABLED Name=EBS_MALWARE_PROTECTION,Status=DISABLED \
             Name=RDS_LOGIN_EVENTS,Status=DISABLED Name=LAMBDA_NETWORK_LOGS,Status=DISABLED Name=RUNTIME_MONITORING,Status=DISABLED \
  --tags project=ob-k8s,phase=8 --query DetectorId --output text)
echo "DETECTOR=$D" | tee -a env.sh
aws guardduty get-detector --detector-id "$D" --query '{status: Status, frequency: FindingPublishingFrequency, features: Features[].[Name, Status]}' --output json
aws guardduty get-remaining-free-trial-days --detector-id "$D" --account-ids "$ACCOUNT" \
  --query 'Accounts[0].{account: AccountId, foundational: DataSources.CloudTrail.FreeTrialDaysRemaining, features: Features[].[Name, FreeTrialDaysRemaining]}' --output json
```

| Choice | Why |
|---|---|
| Foundational detection only (CloudTrail, VPC flow logs, DNS) | Always on with a detector; no agents, nothing stored by you |
| S3 data events, malware scans, runtime monitoring, RDS, Lambda, EKS: **disabled** | Not used here (kops, not EKS; no RDS), or billed per GB; runtime monitoring would need agents on nodes |
| `FIFTEEN_MINUTES` publishing | Updates to existing findings reach EventBridge every 15 min (new findings go out within about 5 min regardless) |

✅ **Checkpoint:** status `ENABLED`; the six optional features `DISABLED` (`CLOUD_TRAIL`, `DNS_LOGS`, `FLOW_LOGS` show
`ENABLED`: that's foundational detection); free-trial days around `30`. Write the number down: the
assignment needs it.

---

### ⭐ Step 3 — Findings: Samples, Then a Real One

**Samples** show every finding type's shape without any risk:

```bash
source ~/codekerdos/labs/0812/env.sh
aws guardduty create-sample-findings --detector-id "$DETECTOR" \
  --finding-types 'Backdoor:EC2/C&CActivity.B!DNS' 'Recon:EC2/PortProbeUnprotectedPort' 'UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS'
sleep 30
aws guardduty list-findings --detector-id "$DETECTOR" --query 'FindingIds' --output text | tr '\t' '\n' | head -20 > finding-ids.txt
aws guardduty get-findings --detector-id "$DETECTOR" --finding-ids $(cat finding-ids.txt) \
  --query 'Findings[].[Severity, Type, Resource.ResourceType, Service.AdditionalInfo.Sample]' --output table
```

Now a **real** one. GuardDuty publishes harmless **test domains** that trigger findings on purpose. A pod resolving one looks, to
GuardDuty, like a worker node contacting a command-and-control server:

```bash
kubectl run c2-test -n default --image=busybox:1.37 --restart=Never --rm -i \
  --overrides='{"spec":{"securityContext":{"runAsNonRoot":true,"runAsUser":65534,"seccompProfile":{"type":"RuntimeDefault"}},"containers":[{"name":"c2-test","image":"busybox:1.37","command":["sh","-c","nslookup guarddutyc2activityb.com || true"],"securityContext":{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]}}}]}}'
date +%H:%M | tee c2-test-time.txt
```

While you wait (real findings take 5–20 minutes), read one sample in full:

```bash
source ~/codekerdos/labs/0812/env.sh
aws guardduty get-findings --detector-id "$DETECTOR" --finding-ids $(cat finding-ids.txt) \
  --query 'Findings[?Type==`Backdoor:EC2/C&CActivity.B!DNS`] | [0].{title: Title, severity: Severity, instance: Resource.InstanceDetails.InstanceId, domain: Service.Action.DnsRequestAction.Domain, first: Service.EventFirstSeen, count: Service.Count}' --output json
```

```bash
cat > ~/codekerdos/labs/0812/findings.md <<'EOF'
# GuardDuty findings (lab 0812)
1. Sample finding types and their severities: <answer>
2. Which of them would the EventBridge rule email, and why? <answer>
3. Real finding from the test domain: type, severity, instance ID, minutes after the test: <answer>
4. Which pod made the query? Can GuardDuty tell you? How would you find out? <answer>
5. Free-trial days left (Step 2): <answer>
EOF
vim ~/codekerdos/labs/0812/findings.md
```

Check for the real finding (repeat until it's there, then fill in line 3):

```bash
source ~/codekerdos/labs/0812/env.sh
aws guardduty list-findings --detector-id "$DETECTOR" \
  --finding-criteria '{"Criterion":{"service.additionalInfo.sample":{"Eq":["false"]}}}' --query FindingIds --output text \
  | xargs -r aws guardduty get-findings --detector-id "$DETECTOR" --query 'Findings[].[Type, Severity, Resource.InstanceDetails.InstanceId, CreatedAt]' --output table --finding-ids
```

✅ **Checkpoint:** three samples (severities 8, 2 and 8 or similar), marked `Sample: true`; one email arrives for each sample with
severity ≥ 7 (the port probe isn't emailed); within about 20 minutes a **non-sample** `Backdoor:EC2/C&CActivity.B!DNS` (severity 8)
appears for one of your **worker** instances, and you get an email for it.

<details>
<summary>✅ <b>Click to view</b> — answer: line 4 of <code>findings.md</code></summary>

```text
4. GuardDuty sees the EC2 instance (the worker node) because the DNS query left that node; it can't see pods. To find the pod: the time window from the finding, then Kubernetes-side evidence - DNS logs from CoreDNS (with the log plugin) or Cilium/Hubble flow logs, the pods scheduled on that node at that time (kubectl get pods -A -o wide --field-selector spec.nodeName=...), and our central logs in Kibana filtered by kubernetes.node.name. GuardDuty Runtime Monitoring (an agent) or EKS add-ons would attribute it to the container directly.
```

</details>

---

### ⭐ Step 4 — Security Hub CSPM on a Limited Config Recorder

Security Hub's controls read **AWS Config**. Config by default records **every** resource type, and each recorded change costs
money; record only three types:

```bash
source ~/codekerdos/labs/0812/env.sh
aws iam create-service-linked-role --aws-service-name config.amazonaws.com >/dev/null 2>&1 || true
aws s3api create-bucket --bucket "$CONFIG_BUCKET" --create-bucket-configuration LocationConstraint="$AWS_REGION" >/dev/null
aws s3api put-public-access-block --bucket "$CONFIG_BUCKET" --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3api put-bucket-policy --bucket "$CONFIG_BUCKET" --policy "$(python3 -c '
import json, sys
b, a = sys.argv[1], sys.argv[2]
c = {"StringEquals": {"AWS:SourceAccount": a}}
print(json.dumps({"Version": "2012-10-17", "Statement": [
  {"Sid": "ConfigAclCheck", "Effect": "Allow", "Principal": {"Service": "config.amazonaws.com"}, "Action": ["s3:GetBucketAcl", "s3:ListBucket"], "Resource": "arn:aws:s3:::" + b, "Condition": c},
  {"Sid": "ConfigWrite", "Effect": "Allow", "Principal": {"Service": "config.amazonaws.com"}, "Action": "s3:PutObject", "Resource": "arn:aws:s3:::" + b + "/AWSLogs/" + a + "/Config/*",
   "Condition": {"StringEquals": {"AWS:SourceAccount": a, "s3:x-amz-acl": "bucket-owner-full-control"}}},
  {"Sid": "TlsOnly", "Effect": "Deny", "Principal": "*", "Action": "s3:*", "Resource": ["arn:aws:s3:::" + b, "arn:aws:s3:::" + b + "/*"], "Condition": {"Bool": {"aws:SecureTransport": "false"}}}]}))' "$CONFIG_BUCKET" "$ACCOUNT")"
aws configservice put-configuration-recorder --configuration-recorder \
  "name=default,roleARN=arn:aws:iam::$ACCOUNT:role/aws-service-role/config.amazonaws.com/AWSServiceRoleForConfig" \
  --recording-group 'allSupported=false,includeGlobalResourceTypes=false,resourceTypes=AWS::EC2::SecurityGroup,AWS::EC2::Volume,AWS::S3::Bucket'
aws configservice put-delivery-channel --delivery-channel "name=default,s3BucketName=$CONFIG_BUCKET"
aws configservice start-configuration-recorder --configuration-recorder-name default
aws configservice describe-configuration-recorder-status --query 'ConfigurationRecordersStatus[0].[recording, lastStatus]' --output text
```

Now Security Hub CSPM with one standard, **AWS Foundational Security Best Practices**:

```bash
source ~/codekerdos/labs/0812/env.sh
aws securityhub describe-hub >/dev/null 2>&1 || aws securityhub enable-security-hub --no-enable-default-standards --tags project=ob-k8s,phase=8
aws securityhub batch-enable-standards --standards-subscription-requests \
  "StandardsArn=arn:aws:securityhub:$AWS_REGION::standards/aws-foundational-security-best-practices/v/1.0.0"
sleep 20
aws securityhub get-enabled-standards --query 'StandardsSubscriptions[].[StandardsArn, StandardsStatus]' --output text
```

Control results appear over the next 15–60 minutes. Meanwhile do Step 5, then come back:

```bash
source ~/codekerdos/labs/0812/env.sh
aws securityhub get-findings --max-items 50 --filters '{"ComplianceStatus":[{"Value":"FAILED","Comparison":"EQUALS"}],"RecordState":[{"Value":"ACTIVE","Comparison":"EQUALS"}],"ProductName":[{"Value":"Security Hub","Comparison":"EQUALS"}]}' \
  --query 'Findings[].[Compliance.SecurityControlId, Severity.Label, Resources[0].Type, Resources[0].Id]' --output text | sort | uniq | head -20
aws securityhub get-findings --max-items 5 --filters '{"ProductName":[{"Value":"GuardDuty","Comparison":"EQUALS"}]}' --query 'Findings[].[Severity.Label, Types[0]]' --output text
```

```bash
cat > ~/codekerdos/labs/0812/securityhub.md <<'EOF'
# Security Hub CSPM, FSBP (lab 0812)
Three FAILED controls, what each means for ob-k8s, and the fix:
1. <control ID> on <resource>: <what it means> · fix: <answer>
2. <control ID> on <resource>: <what it means> · fix: <answer>
3. <control ID> on <resource>: <what it means> · fix: <answer>
Did the GuardDuty findings show up in Security Hub too? <answer>
EOF
vim ~/codekerdos/labs/0812/securityhub.md
```

✅ **Checkpoint:** the recorder `True SUCCESS`; standard `…/aws-foundational-security-best-practices/v/1.0.0 READY`; later, a
list of FAILED controls such as `EC2.2` (the VPC default security group allows traffic), `EC2.18`/`EC2.19` (security group rules
open to more than your IP), `S3.5` (bucket policy doesn't require TLS, often on the kops state bucket), `EC2.7` (EBS default
encryption off); GuardDuty findings appear in Security Hub too (its integration is on by default).

---

### ⭐ Step 5 — Triage Like a Security Engineer

Every finding gets one of four answers. Decide for the real GuardDuty finding and for one Security Hub control:

| Answer | When | Then |
|---|---|---|
| **Fix** | Real problem you own | Change it in code (Terraform, kops, chart) and verify |
| **Accept** | Real, but the risk is acceptable for now | Record why and until when (like `.trivyignore.yaml`); suppress the finding with a note |
| **False positive / expected** | Your own test, a known benign pattern | Archive it; for recurring cases, a suppression rule |
| **Escalate** | Possible incident | Incident process (lab 0806): contain, investigate, postmortem |

Archive your **expected** findings with a reason, so the list keeps meaning something:

```bash
source ~/codekerdos/labs/0812/env.sh
aws guardduty list-findings --detector-id "$DETECTOR" --finding-criteria '{"Criterion":{"service.additionalInfo.sample":{"Eq":["true"]}}}' --query FindingIds --output text \
  | xargs -r aws guardduty archive-findings --detector-id "$DETECTOR" --finding-ids
aws guardduty create-filter --detector-id "$DETECTOR" --name ob-gameday-test-domains --action ARCHIVE --rank 1 \
  --description "OB-8102: GuardDuty test domains used in game days (expected)" \
  --finding-criteria '{"Criterion":{"service.action.dnsRequestAction.domain":{"Eq":["guarddutyc2activityb.com"]}}}'
aws guardduty list-filters --detector-id "$DETECTOR"
```

✅ **Checkpoint:** the samples are archived (no longer in the default **Current** view in the console); filter
`ob-gameday-test-domains` exists: future test-domain findings are archived automatically (but still generated and still visible
under **Archived**).

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 6 — Fix One Control in Code  ·  *stretch*

Pick the simplest FAILED control from Step 4 that you own, fix it **where it's defined** (not by clicking), and prove it passes.
`EC2.7` is a good one: EBS encryption by default for the Region.

```bash
source ~/codekerdos/labs/0812/env.sh
aws ec2 get-ebs-encryption-by-default
aws ec2 enable-ebs-encryption-by-default
aws securityhub get-findings --filters '{"ComplianceSecurityControlId":[{"Value":"EC2.7","Comparison":"EQUALS"}]}' --query 'Findings[0].Compliance.Status' --output text
```

Write `fix-one.md`: the control, the change, where it should live permanently (Phase 7: Terraform `aws_ebs_encryption_by_default`),
and the status before and after (the periodic check can take up to 12 hours; note when you checked).

✅ **Checkpoint:** `"EbsEncryptionByDefault": true`; the control goes from `FAILED` to `PASSED` on its next evaluation.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The Security Inbox Is Silent"  ·  ~10 min

> 🎫 **Incident OB-8103 · from Asha:** "Ravi rewrote the EventBridge rule 'to be more readable'. Since then: no emails, but the
> console shows new High findings."

Create the problem (Ravi's rule, with a sample finding to prove the point):

```bash
source ~/codekerdos/labs/0812/env.sh
cat > guardduty-high-ravi.json <<'EOF'
{
  "source": ["aws.guardduty"],
  "detail-type": ["GuardDuty Finding"],
  "detail": { "severity": ["HIGH", "CRITICAL"] }
}
EOF
aws events put-rule --name ob-guardduty-high --event-pattern file://guardduty-high-ravi.json
aws guardduty create-sample-findings --detector-id "$DETECTOR" --finding-types 'CryptoCurrency:EC2/BitcoinTool.B!DNS'
date +%H:%M
```

Investigate (wait 5 minutes for the sample to be published):

```bash
source ~/codekerdos/labs/0812/env.sh
aws events describe-rule --name ob-guardduty-high --query EventPattern --output text
aws cloudwatch get-metric-statistics --namespace AWS/Events --metric-name MatchedEvents --dimensions Name=RuleName,Value=ob-guardduty-high \
  --start-time "$(date -u -d '-30 min' +%FT%TZ)" --end-time "$(date -u +%FT%TZ)" --period 300 --statistics Sum --query 'Datapoints[].[Timestamp, Sum]' --output text
aws guardduty list-findings --detector-id "$DETECTOR" --finding-criteria '{"Criterion":{"type":{"Eq":["CryptoCurrency:EC2/BitcoinTool.B!DNS"]}}}' --query FindingIds --output text \
  | xargs -r aws guardduty get-findings --detector-id "$DETECTOR" --query 'Findings[].Severity' --output text --finding-ids
aws events test-event-pattern --event-pattern file://guardduty-high-ravi.json \
  --event '{"id":"1","account":"'"$ACCOUNT"'","source":"aws.guardduty","time":"2026-12-29T10:00:00Z","region":"'"$AWS_REGION"'","resources":[],"detail-type":"GuardDuty Finding","detail":{"severity":8}}'
```

1. Why does the rule never match?
2. Fix it and prove it, without waiting for a real finding.
3. How do you make sure this can't silently break again?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. In the event, `detail.severity` is a **number** (`8`), never the string `"HIGH"`. EventBridge matches values exactly by type, so
   `["HIGH", "CRITICAL"]` matches nothing: `MatchedEvents` has no data points and the test prints `"Result": false`. Labels like
   "High" exist only in the console (and in Security Hub's `Severity.Label`).
2. Put back the numeric pattern and test it, then send one more sample:

```bash
source ~/codekerdos/labs/0812/env.sh
aws events put-rule --name ob-guardduty-high --event-pattern file://guardduty-high.json
aws events describe-rule --name ob-guardduty-high --query EventPattern --output text
aws events test-event-pattern --event-pattern file://guardduty-high.json \
  --event '{"id":"1","account":"'"$ACCOUNT"'","source":"aws.guardduty","time":"2026-12-29T10:00:00Z","region":"'"$AWS_REGION"'","resources":[],"detail-type":"GuardDuty Finding","detail":{"severity":8}}'
aws guardduty create-sample-findings --detector-id "$DETECTOR" --finding-types 'CryptoCurrency:EC2/BitcoinTool.B!DNS'
```

   The pattern shows `"numeric":[">=",7]`, the test prints `"Result": true`, and an email arrives within about 5 minutes
   (`MatchedEvents` shows a data point).
3. Keep the rule in code (Terraform from Phase 7) with a test in CI that runs `test-event-pattern` against a saved sample event, and
   alarm on the alerting path itself: a CloudWatch alarm when `FailedInvocations` > 0, plus a periodic sample finding (a heartbeat,
   like Alertmanager's `Watchdog`) whose email someone expects.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0812/incident.md <<'EOF'
Symptom: <what was missing, and what still worked>
Cause:   <why the rule never matched>
Fix:     <the change, the proof, and the safeguard>
EOF
vim ~/codekerdos/labs/0812/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0812/incident.md <<'EOF'
Symptom: no security emails after Ravi's rule change, while GuardDuty kept creating High findings (severity 8) and MatchedEvents for the rule had no data points
Cause:   the pattern matched detail.severity against the strings "HIGH"/"CRITICAL", but GuardDuty events carry severity as a number, so EventBridge never matched
Fix:     restored {"numeric": [">=", 7]}, test-event-pattern returns true, a new sample finding emailed within 5 minutes; safeguard: rule in Terraform with a test-event-pattern check in CI and an alarm/heartbeat on the alert path
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0812/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Enable GuardDuty and Security Hub in **every** Region and account (AWS Organizations with a delegated administrator account), so
  an attacker can't hide in an unused Region; aggregate findings into one Region.
- Turn on the protections that match what you run: EKS protection and Runtime Monitoring for clusters, Malware Protection, RDS
  login monitoring.
- Findings go to the incident tool (PagerDuty, Jira) and a SIEM, not only email; Security Hub automation rules set owners and
  suppress known-benign cases centrally.
- AWS Config records everything relevant (with conformance packs) in production accounts; cost is part of the security budget.
- Response playbooks (isolate an instance's security group, revoke a role session) are automated with Step Functions or Lambda.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Run it **before** the cleanup: it checks what you built. Its last line reminds you to switch everything off.

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0812
cat > ~/codekerdos/labs/0812/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0812 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0812/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0812; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
LABS="$HOME/codekerdos/labs"
[ -f "$LABS/k8s.env" ] || { echo "❌ $LABS/k8s.env not found: lab 0801, Step 0"; exit 1; }
. "$LABS/k8s.env"
command -v kubectl >/dev/null 2>&1 || { echo "❌ kubectl not found: lab 0801, Step 0"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "❌ kubectl can't reach the cluster: run ~/codekerdos/labs/k8s-login.sh (or k8s-myip.sh if your IP changed)"; exit 1; }
k()   { kubectl "$@" 2>/dev/null; }                                         # k <kubectl args…>   (read-only calls)
enc() { python3 -c 'import sys, urllib.parse; print(urllib.parse.quote(sys.argv[1], safe=""))' "$1"; }
pq()  { kubectl get --raw "/api/v1/namespaces/monitoring/services/kps-prometheus:http-web/proxy/api/v1/query?query=$(enc "$1")" 2>/dev/null; }   # pq '<PromQL>' → JSON
pv()  { pq "$1" | pj 'd["data"]["result"][0]["value"][1] if d["data"]["result"] else ""'; }   # pv '<PromQL>' → the first value
E="$DIR/env.sh"; [ -f "$E" ] && . "$E" >/dev/null 2>&1; cd "$DIR"
c_topic()   { a sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN" --query 'Subscriptions[?Protocol==`email`].SubscriptionArn' --output text | grep -q "^arn:aws:sns:"; }
c_policy()  { a sns get-topic-attributes --topic-arn "$TOPIC_ARN" --query Attributes.Policy --output text | grep -q 'rule/ob-guardduty-high'; }
c_rule()    { a events describe-rule --name ob-guardduty-high --query EventPattern --output text | python3 -c 'import json, sys; p=json.load(sys.stdin); sys.exit(0 if p["detail"]["severity"] == [{"numeric": [">=", 7]}] else 1)' \
              && [ "$(a events list-targets-by-rule --rule ob-guardduty-high --query 'Targets[0].Arn' --output text)" = "$TOPIC_ARN" ]; }
c_matched() { [ "$(a cloudwatch get-metric-statistics --namespace AWS/Events --metric-name Invocations --dimensions Name=RuleName,Value=ob-guardduty-high \
                --start-time "$(date -u -d '-24 hours' +%FT%TZ)" --end-time "$(date -u +%FT%TZ)" --period 86400 --statistics Sum --query 'Datapoints[0].Sum' --output text | cut -d. -f1)" -ge 2 ] 2>/dev/null; }
c_gd()      { [ -n "${DETECTOR:-}" ] && [ "$(a guardduty get-detector --detector-id "$DETECTOR" --query Status --output text)" = ENABLED ] \
              && [ "$(a guardduty get-detector --detector-id "$DETECTOR" --query "length(Features[?Status=='ENABLED' && contains(['S3_DATA_EVENTS','EKS_AUDIT_LOGS','EBS_MALWARE_PROTECTION','RDS_LOGIN_EVENTS','LAMBDA_NETWORK_LOGS','RUNTIME_MONITORING'], Name)])" --output text)" = 0 ]; }
c_real()    { [ "$(a guardduty list-findings --detector-id "$DETECTOR" --finding-criteria '{"Criterion":{"service.additionalInfo.sample":{"Eq":["false"]},"type":{"Eq":["Backdoor:EC2/C&CActivity.B!DNS"]}}}' --query 'length(FindingIds)' --output text)" -ge 1 ]; }
c_filter()  { a guardduty list-filters --detector-id "$DETECTOR" --query FilterNames --output text | grep -qw ob-gameday-test-domains; }
c_findings(){ filled "$DIR/findings.md" && [ "$(grep -cE '^[1-5]\. .+\? .+|^[1-5]\. .+: .+' "$DIR/findings.md")" -ge 5 ]; }
c_config()  { a configservice describe-configuration-recorders --query 'ConfigurationRecorders[0].recordingGroup' --output json | python3 -c 'import json, sys; g=json.load(sys.stdin); sys.exit(0 if not g["allSupported"] and 0 < len(g["resourceTypes"]) <= 5 else 1)'; }
c_shub()    { a securityhub get-enabled-standards --query 'StandardsSubscriptions[].StandardsArn' --output text | grep -q 'aws-foundational-security-best-practices'; }
c_shubmd()  { filled "$DIR/securityhub.md" && [ "$(grep -cE '^[1-3]\. [A-Z0-9]+\.[0-9]+ ' "$DIR/securityhub.md")" -eq 3 ]; }
c_incident(){ incident "$DIR/incident.md"; }
c_fixone()  { filled "$DIR/fix-one.md" && [ "$(a ec2 get-ebs-encryption-by-default --query EbsEncryptionByDefault --output text)" = True ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "SNS email subscription confirmed"                   "Step 1: click the link in the email" c_topic
check 5  core    "Topic policy: only this EventBridge rule"           "Step 1" c_policy
check 10 core    "Rule ob-guardduty-high: numeric >= 7 → SNS"         "Step 1 / Fix-it" c_rule
check 10 core    "The rule delivered findings (2+ invocations)"       "Steps 3 and Fix-it" c_matched
check 10 core    "GuardDuty on, extra protections all off"            "Step 2" c_gd
check 10 core    "A real (non-sample) C2 test finding"                "Step 3: wait up to 20 minutes" c_real
check 5  core    "Archive filter for the test domain"                 "Step 5" c_filter
check 10 core    "findings.md: five answers"                          "Step 3" c_findings
check 5  core    "Config recorder limited to a few types"             "Step 4" c_config
check 5  core    "Security Hub CSPM with FSBP"                        "Step 4" c_shub
check 10 core    "securityhub.md: three controls explained"           "Step 4" c_shubmd
check 15 core    "incident.md has Symptom, Cause and Fix"             "Fix-it: fill in all three lines" c_incident
check 5  stretch "EBS encryption by default + fix-one.md"             "Step 6" c_fixone
line "⚠ Now run the Cleanup section: GuardDuty, Security Hub CSPM and AWS Config stay billable after their trials."
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0812/verify.sh.tmp ~/codekerdos/labs/0812/verify.sh && chmod +x ~/codekerdos/labs/0812/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0812/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0812/verify.sh
```

| Check | Points |
|---|---|
| The alert path: SNS, policy, rule, deliveries | 30 |
| GuardDuty: configuration, real finding, triage, answers | 35 |
| Config and Security Hub CSPM | 20 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0812/verify-result.txt`
2. `findings.md`, `securityhub.md` and `incident.md` from `~/codekerdos/labs/0812`
3. A screenshot of the GuardDuty finding email (hide your email address and account ID)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No confirmation email | Spam folder, or a typo in the address | `aws sns list-subscriptions-by-topic`; delete the pending one, subscribe again |
| `create-detector`: `The request is rejected because a detector already exists` | GuardDuty was already on | Step 2 reuses it: `aws guardduty list-detectors` |
| Real finding never appears | DNS didn't go through the VPC resolver, or still processing | Wait up to 20 minutes; `kubectl run` must have printed an answer from the VPC DNS (`169.254.169.253` or `10.x.0.2`) |
| `put-delivery-channel`: `InsufficientDeliveryPolicyException` | Bucket policy missing or wrong account | Re-run the `put-bucket-policy` line; check `$CONFIG_BUCKET` |
| `enable-security-hub`: `AccessDenied` for Config | Service-linked role missing | `aws iam create-service-linked-role --aws-service-name securityhub.amazonaws.com` |
| No Security Hub control results after an hour | Recorder not recording | `aws configservice describe-configuration-recorder-status` must say `True SUCCESS` |
| Emails for the port probe too | Pattern edited to `>= 1` | Use `guardduty-high.json` from Step 1 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**Do this today.** It switches off everything that could bill after the trials. The SNS topic and rule cost nothing and stay for
Mini Project 7.

```bash
source ~/codekerdos/labs/0812/env.sh
aws securityhub disable-security-hub
aws configservice stop-configuration-recorder --configuration-recorder-name default
aws configservice delete-delivery-channel --delivery-channel-name default
aws configservice delete-configuration-recorder --configuration-recorder-name default
aws s3 rm "s3://$CONFIG_BUCKET" --recursive --quiet && aws s3api delete-bucket --bucket "$CONFIG_BUCKET"
aws guardduty delete-detector --detector-id "$DETECTOR"
aws guardduty list-detectors --query DetectorIds --output text; aws securityhub describe-hub 2>&1 | tail -1
aws configservice describe-configuration-recorders --query 'ConfigurationRecorders[].name' --output text
rm -f ~/codekerdos/labs/0812/start-lab.sh
~/codekerdos/labs/k8s-pause.sh
```

✅ **Checkpoint:** no detector ID; `describe-hub` answers `… is not subscribed to AWS Security Hub`; no recorder name. (If you
enabled EBS encryption by default in Step 6, keep it: it's free and good.)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- GuardDuty detects threats from CloudTrail, VPC flow logs and DNS, without agents; enable only the protections you use.
- Security Hub CSPM checks posture against standards using AWS Config; limit what Config records to control cost.
- Severity in GuardDuty events is numeric: EventBridge patterns use `numeric` matching. Test patterns with `test-event-pattern`.
- Triage every finding: fix, accept (with a date), expected (archive with a reason), or escalate.
- Free trials end: know the date (`get-remaining-free-trial-days`) and switch services off when the lab ends.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Amazon Inspector (agent-based vulnerability scanning of EC2/ECR/Lambda) and Amazon Detective
- Multi-account setup with AWS Organizations and a delegated administrator
- Automated response (Step Functions, Lambda) and the new Security Hub (unified, with exposure findings)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [GuardDuty: getting started](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_settingup.html) · [Sample findings](https://docs.aws.amazon.com/guardduty/latest/ug/sample_findings.html) · [Finding types](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-active.html) · [Severity levels](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings-severity.html)
- [Security Hub CSPM](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html) · [FSBP controls](https://docs.aws.amazon.com/securityhub/latest/userguide/fsbp-standard.html) · [AWS Config recording](https://docs.aws.amazon.com/config/latest/developerguide/select-resources.html)
- [EventBridge event patterns: numeric matching](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-pattern-operators.html) · [GuardDuty with EventBridge](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings_eventbridge.html)
- Pricing: [GuardDuty](https://aws.amazon.com/guardduty/pricing/) · [Security Hub CSPM](https://aws.amazon.com/security-hub/cspm/pricing/) · [AWS Config](https://aws.amazon.com/config/pricing/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0813 — Signed Images Only: cosign Keyless Signing and Kyverno Admission](../session-52-supply-chain-secrets/0813-cosign-kyverno.md)
