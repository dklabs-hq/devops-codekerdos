# 0311 — CloudWatch: Metrics, Logs, Alarms and a Dashboard

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 14 · CloudWatch & CloudTrail | ⭐ Core 60 min · 🚀 Stretch 10 min | 🟢 Within CloudWatch's always-free allowances (10 alarms, 10 custom metrics, 5 GB logs, 3 dashboards) · 🟡 a `t3.micro` ≈ US$0.03 of credits | Amazon CloudWatch (metrics, agent, Logs, Logs Insights, metric filters, alarms, dashboards), Amazon SNS, Systems Manager |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In Mini Project 1 you wrote `sysmon.sh`: it measured CPU, memory and disk and wrote alerts to a file. **CloudWatch** is
that idea as a service, for every server and AWS service at once: **metrics** (numbers over time), **logs** (text,
searchable), **alarms** (a rule on a metric) that notify **SNS** (email, SMS, chat), and **dashboards**. Today Orbit
Bazaar stops finding out about outages from customers.

| Piece | What it is | Today |
|---|---|---|
| **Metric** | A named number over time, with dimensions | `AWS/EC2 CPUUtilization` (free, every 5 min) |
| **CloudWatch agent** | A program on the server that sends what AWS can't see from outside | Memory %, disk %, nginx log files |
| **Log group / stream** | Where log lines go: one group per app, one stream per server | `/ob/nginx/access` |
| **Logs Insights** | A query language over log groups | Top paths and status codes |
| **Metric filter** | Turns matching log lines into a metric | Every 5xx response → `OrbitBazaar Http5xx` |
| **Alarm** | `OK` / `ALARM` / `INSUFFICIENT_DATA` for a metric and a threshold | CPU > 70 %, 5xx ≥ 5 a minute |
| **SNS topic** | A mailing list for machines: alarms publish, subscribers receive | `ob-alerts` → your email |
| **Dashboard** | Graphs and alarm states on one page | `ob-ops` |

> 💡 **Analogy:** metrics are the **dashboard gauges** of a car (speed, fuel, temperature), logs are the **trip
> recorder**, an alarm is the **warning light** wired to a gauge, and SNS is the light also **phoning you** when it
> turns red.

![CloudWatch for ob-mon: EC2 sends CPU metrics; the CloudWatch agent sends memory and disk metrics and the nginx access log to /ob/nginx/access; a metric filter turns 5xx lines into the Http5xx metric; alarms on CPU, 5xx and memory publish to the SNS topic ob-alerts, which emails you; the ob-ops dashboard shows it all](images/0311-cloudwatch-flow.svg)

### Your scenario

> 🎫 **Ticket OB-3111 · from the CTO:** "Our last outage was reported by a customer on Twitter. From now on: an email when
> a server's CPU is high and when the shop starts returning errors, the web logs searchable without SSH, and one
> dashboard on the office TV."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Read EC2 metrics and install the CloudWatch agent for memory, disk and log files
- Send alarm notifications through an SNS topic, and test the whole path
- Search logs with Logs Insights, and turn log lines into a metric with a metric filter
- Build a dashboard from the CLI
- Diagnose an alarm stuck in `INSUFFICIENT_DATA`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0307](../session-12-vpc/0307-vpc-from-scratch.md) / [0308](../session-12-vpc/0308-two-tier-network.md) network | `ob-vpc` and `ob-web-sg` exist (Step 0 checks) |
| [0209](../../phase-02-linux-mastery/session-08-automation-mini-project/0209-mini-project-1-system-monitor.md) (Phase 2) | You remember what `sysmon.sh` measured and why |
| Your email inbox open | You'll confirm an SNS subscription |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0311
cat > ~/codekerdos/labs/0311/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0311 — Start here. Finds ob-vpc and ob-web-sg, creates the monitored server's role
# (CloudWatch agent + Systems Manager), writes env.sh, the user data and ssm-run.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0311"; mkdir -p "$W" && cd "$W"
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
if ! aws iam get-instance-profile --instance-profile-name ob-cw-profile >/dev/null 2>&1; then
  aws iam create-role --role-name ob-cw-role --tags Key=Project,Value=orbit-bazaar Key=Lab,Value=0311 \
    --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}' >/dev/null
  aws iam attach-role-policy --role-name ob-cw-role --policy-arn arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy
  aws iam attach-role-policy --role-name ob-cw-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
  aws iam create-instance-profile --instance-profile-name ob-cw-profile >/dev/null
  aws iam add-role-to-instance-profile --instance-profile-name ob-cw-profile --role-name ob-cw-role
  sleep 10
fi
ok "instance profile ob-cw-profile (CloudWatchAgentServerPolicy + Systems Manager)"
cat > env.sh <<EOF
export AWS_REGION=$AWS_REGION AWS_PAGER=""
export ACCOUNT=$ACCOUNT VPC=$VPC WEBSG=$WEBSG
export PUBA=$(aws ec2 describe-subnets --filters Name=tag:Name,Values=ob-public-a --query 'Subnets[0].SubnetId' --output text)
export AMI=resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id
export PATH="$W:\$PATH"
EOF

cat > userdata.sh <<'UD'
#!/bin/bash
# ob-mon: nginx (with a /checkout that fails, like a broken payment provider) + the CloudWatch agent.
set -euxo pipefail
apt-get update -y && apt-get install -y nginx wget
printf '<!DOCTYPE html><html><head><meta charset="utf-8"><title>Orbit Bazaar</title></head><body><h1>🛒 Orbit Bazaar (monitored)</h1></body></html>\n' > /var/www/html/index.html
cat > /etc/nginx/sites-available/default <<'EOF'
server {
    listen 80 default_server;
    root /var/www/html;
    index index.html;
    location = /checkout { return 503 "payment provider unavailable\n"; }
    location / { try_files $uri $uri/ =404; }
}
EOF
systemctl restart nginx
wget -q -O /tmp/cwagent.deb https://amazoncloudwatch-agent.s3.amazonaws.com/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb
dpkg -i /tmp/cwagent.deb
cat > /opt/aws/amazon-cloudwatch-agent/etc/ob-agent.json <<'EOF'
{
  "agent": { "metrics_collection_interval": 60, "run_as_user": "root" },
  "metrics": {
    "namespace": "OrbitBazaar",
    "append_dimensions": { "InstanceId": "${aws:InstanceId}" },
    "aggregation_dimensions": [ ["InstanceId"] ],
    "metrics_collected": {
      "mem":  { "measurement": ["mem_used_percent"] },
      "disk": { "measurement": ["used_percent"], "resources": ["/"], "drop_device": true }
    }
  },
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          { "file_path": "/var/log/nginx/access.log", "log_group_name": "/ob/nginx/access", "log_stream_name": "{instance_id}", "retention_in_days": 7 },
          { "file_path": "/var/log/nginx/error.log",  "log_group_name": "/ob/nginx/error",  "log_stream_name": "{instance_id}", "retention_in_days": 7 }
        ]
      }
    }
  }
}
EOF
/opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/ob-agent.json
UD

cat > ssm-run.sh <<'EOF_SH'
#!/usr/bin/env bash
# ssm-run.sh "<command>" [instance-name]  — runs a shell command on a server through Systems Manager
# Run Command (as root, no SSH) and prints its output. Exit: the command's exit code.
set -euo pipefail
CMD=${1:?Usage: ssm-run.sh "<command>" [instance-name]}; NAME=${2:-ob-mon}
ID=$(aws ec2 describe-instances --filters Name=tag:Name,Values="$NAME" Name=instance-state-name,Values=running \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)
[ "$ID" != None ] || { echo "ssm-run: no running instance named $NAME" >&2; exit 2; }
JSON=$(printf '{"commands":["%s"]}' "$(printf '%s' "$CMD" | sed 's/\\/\\\\/g; s/"/\\"/g')")
CID=$(aws ssm send-command --instance-ids "$ID" --document-name AWS-RunShellScript --comment "ssm-run.sh" \
  --parameters "$JSON" --query Command.CommandId --output text)
sleep 2
aws ssm wait command-executed --command-id "$CID" --instance-id "$ID" 2>/dev/null || true
aws ssm get-command-invocation --command-id "$CID" --instance-id "$ID" --query StandardOutputContent --output text
aws ssm get-command-invocation --command-id "$CID" --instance-id "$ID" --query StandardErrorContent --output text >&2
RC=$(aws ssm get-command-invocation --command-id "$CID" --instance-id "$ID" --query ResponseCode --output text)
exit "$RC"
EOF_SH
chmod +x ssm-run.sh
ok "env.sh, userdata.sh (nginx + CloudWatch agent), ssm-run.sh"
echo "READY — run: source ~/codekerdos/labs/0311/env.sh"
START_SH
mv ~/codekerdos/labs/0311/start-lab.sh.tmp ~/codekerdos/labs/0311/start-lab.sh && chmod +x ~/codekerdos/labs/0311/start-lab.sh && ~/codekerdos/labs/0311/start-lab.sh
```

</details>

✅ **Checkpoint:** `instance profile ob-cw-profile …`, `env.sh, userdata.sh …`, `READY`.

> 🔁 **New terminal?** `source ~/codekerdos/labs/0311/env.sh`.

---

### ⭐ Step 1 — Launch the Monitored Server and Read Its First Metrics

```bash
source ~/codekerdos/labs/0311/env.sh && cd ~/codekerdos/labs/0311
ID=$(aws ec2 run-instances --image-id "$AMI" --instance-type t3.micro --subnet-id "$PUBA" --security-group-ids "$WEBSG" \
  --iam-instance-profile Name=ob-cw-profile --user-data file://userdata.sh --metadata-options HttpTokens=required \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ob-mon},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0311}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-running --instance-ids "$ID"
IP=$(aws ec2 describe-instances --instance-ids "$ID" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "export ID=$ID IP=$IP" >> env.sh
until curl -s --max-time 3 "http://$IP" | grep -q monitored; do echo "waiting for cloud-init…"; sleep 15; done
curl -s -o /dev/null -w 'home: %{http_code}\n' "http://$IP/"
curl -s -w 'checkout: %{http_code}\n' "http://$IP/checkout"
aws cloudwatch list-metrics --namespace AWS/EC2 --dimensions Name=InstanceId,Value="$ID" --query 'Metrics[].MetricName' --output text | tr '\t' '\n' | sort | head -8
```

**🔍 Two kinds of metrics**

| Source | Examples | How |
|---|---|---|
| **AWS sees from outside** (free) | `CPUUtilization`, `NetworkIn`, `StatusCheckFailed`, `EBSReadBytes` | Every EC2 instance, every 5 minutes (1 minute with paid *detailed monitoring*) |
| **Only the OS knows** | Memory used, disk used, log files | The **CloudWatch agent** on the server (next step) |

✅ **Checkpoint:** `home: 200`, `payment provider unavailable` + `checkout: 503`, and a list starting with
`CPUCreditBalance`, `CPUCreditUsage`, `CPUUtilization`… (metrics appear within a few minutes of launch).

---

### ⭐ Step 2 — The Agent: Memory, Disk and Logs

```bash
source ~/codekerdos/labs/0311/env.sh
until [ "$(aws ssm describe-instance-information --filters Key=InstanceIds,Values="$ID" --query 'InstanceInformationList[0].PingStatus' --output text)" = Online ]; do echo "waiting for SSM…"; sleep 10; done
ssm-run.sh "/opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status"
sleep 90
aws cloudwatch list-metrics --namespace OrbitBazaar --dimensions Name=InstanceId,Value="$ID" \
  --query 'Metrics[].[MetricName, join(`,`, Dimensions[].Name)]' --output text
aws logs describe-log-groups --log-group-name-prefix /ob/nginx --query 'logGroups[].[logGroupName,retentionInDays]' --output text
aws logs tail /ob/nginx/access --since 15m | tail -3
```

**🔍 The agent's config** (`/opt/aws/amazon-cloudwatch-agent/etc/ob-agent.json`, written by the user data)

| Part | Meaning |
|---|---|
| `"namespace": "OrbitBazaar"` | Our metrics' folder (the agent's default would be `CWAgent`) |
| `"mem": ["mem_used_percent"]`, `"disk": ["used_percent"]` for `/` | `sysmon.sh`'s memory and disk numbers, now every minute in CloudWatch |
| `"aggregation_dimensions": [["InstanceId"]]` | Also publish each metric with **only** `InstanceId` as dimension: simple to alarm on |
| `collect_list` | Ship `/var/log/nginx/access.log` to log group `/ob/nginx/access`, one stream per instance |
| `"retention_in_days": 7` | Delete log lines after 7 days (log groups keep everything **forever** by default, and that's billed) |

> 👀 **Console:** CloudWatch → **Metrics** → **All metrics** → `OrbitBazaar`; **Logs** → **Log groups** → `/ob/nginx/access`.

✅ **Checkpoint:** `"status": "running"`; `mem_used_percent InstanceId` and `disk_used_percent InstanceId` (plus
variants with more dimensions); both log groups with `7`; your earlier requests as log lines.

---

### ⭐ Step 3 — An SNS Topic That Emails You

```bash
source ~/codekerdos/labs/0311/env.sh && cd ~/codekerdos/labs/0311
EMAIL="you@example.com"        # ← your real email address
TOPIC=$(aws sns create-topic --name ob-alerts --tags Key=Project,Value=orbit-bazaar Key=Lab,Value=0311 --query TopicArn --output text)
echo "export TOPIC=$TOPIC" >> env.sh
aws sns subscribe --topic-arn "$TOPIC" --protocol email --notification-endpoint "$EMAIL" --query SubscriptionArn --output text
```

Open the email **"AWS Notification - Subscription Confirmation"** and click **Confirm subscription**. Then:

```bash
aws sns list-subscriptions-by-topic --topic-arn "$TOPIC" --query 'Subscriptions[].[Protocol,Endpoint,SubscriptionArn]' --output text
aws sns publish --topic-arn "$TOPIC" --subject "Orbit Bazaar test" --message "If you can read this, alerts reach you." --query MessageId --output text
```

✅ **Checkpoint:** first `pending confirmation`; after you click, the subscription shows a full ARN; the test email arrives.

---

### ⭐ Step 4 — Alarm 1: High CPU, Tested End to End

```bash
source ~/codekerdos/labs/0311/env.sh
aws cloudwatch put-metric-alarm --alarm-name ob-web-cpu-high \
  --alarm-description "ob-mon CPU above 70% for 5 minutes" \
  --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=InstanceId,Value="$ID" \
  --statistic Average --period 300 --evaluation-periods 1 --threshold 70 --comparison-operator GreaterThanThreshold \
  --treat-missing-data missing --alarm-actions "$TOPIC" --ok-actions "$TOPIC"
aws cloudwatch set-alarm-state --alarm-name ob-web-cpu-high --state-value ALARM --state-reason "Testing the alert path (lab 0311)"
sleep 5
aws cloudwatch describe-alarms --alarm-names ob-web-cpu-high --query 'MetricAlarms[0].[StateValue,StateReason]' --output text
```

**🔍 The alarm's rule**

| Option | Meaning |
|---|---|
| `--statistic Average --period 300` | Average CPU over each 5-minute window |
| `--evaluation-periods 1 --threshold 70 --comparison-operator GreaterThanThreshold` | One window above 70 % → `ALARM` |
| `--alarm-actions` / `--ok-actions` | Publish to `ob-alerts` when it goes to `ALARM`, and again when it recovers |
| `--treat-missing-data missing` | No data keeps the current state (alternatives: `breaching`, `notBreaching`, `ignore`) |
| `set-alarm-state` | Forces a state **once**, to test the notification path; the next real evaluation sets it back |

✅ **Checkpoint:** `ALARM Testing the alert path…`, and an email **"ALARM: ob-web-cpu-high"** within a minute. Within
5–10 minutes the alarm evaluates real data and goes back to `OK` (second email).

---

### ⭐ Step 5 — Logs Insights and a Metric Filter for Errors

```bash
source ~/codekerdos/labs/0311/env.sh && cd ~/codekerdos/labs/0311
seq 40 | xargs -I{} curl -s -o /dev/null "http://$IP/"
seq 12 | xargs -I{} curl -s -o /dev/null "http://$IP/checkout"
seq 5  | xargs -I{} curl -s -o /dev/null "http://$IP/no-such-page"
sleep 30
QID=$(aws logs start-query --log-group-name /ob/nginx/access \
  --start-time $(( $(date +%s) - 3600 )) --end-time $(( $(date +%s) + 60 )) \
  --query-string 'parse @message /"(?<method>\S+) (?<path>\S+) [^"]*" (?<status>\d{3})/ | stats count(*) as hits by path, status | sort hits desc | limit 5' \
  --query queryId --output text)
sleep 10
aws logs get-query-results --query-id "$QID" \
  --query "results[].[ [?field=='path'].value | [0], [?field=='status'].value | [0], [?field=='hits'].value | [0] ]" --output text | tee insights-top.txt
```

Now turn every 5xx line into a metric. Test the pattern first on two sample lines:

```bash
P='[ip, ident, user, timestamp, request, status_code=5*, bytes, referer, agent]'
aws logs test-metric-filter --filter-pattern "$P" --log-event-messages \
  '203.0.113.9 - - [20/Dec/2026:10:00:00 +0000] "GET /checkout HTTP/1.1" 503 29 "-" "curl/8.5.0"' \
  '203.0.113.9 - - [20/Dec/2026:10:00:01 +0000] "GET / HTTP/1.1" 200 135 "-" "curl/8.5.0"' \
  --query 'matches[].[eventNumber,extractedValues."$status_code"]' --output text
aws logs put-metric-filter --log-group-name /ob/nginx/access --filter-name ob-5xx --filter-pattern "$P" \
  --metric-transformations metricName=Http5xx,metricNamespace=OrbitBazaar,metricValue=1,defaultValue=0
aws cloudwatch put-metric-alarm --alarm-name ob-web-5xx --alarm-description "5 or more server errors in a minute" \
  --namespace OrbitBazaar --metric-name Http5xx --statistic Sum --period 60 --evaluation-periods 1 \
  --threshold 5 --comparison-operator GreaterThanOrEqualToThreshold --treat-missing-data notBreaching \
  --alarm-actions "$TOPIC" --ok-actions "$TOPIC"
seq 20 | xargs -I{} curl -s -o /dev/null "http://$IP/checkout"
echo "20 errors sent; the alarm needs 1–3 minutes"
until [ "$(aws cloudwatch describe-alarms --alarm-names ob-web-5xx --query 'MetricAlarms[0].StateValue' --output text)" = ALARM ]; do sleep 20; done
aws cloudwatch describe-alarms --alarm-names ob-web-5xx --query 'MetricAlarms[0].[StateValue,StateReason]' --output text
```

**🔍 The pieces**

| Piece | Meaning |
|---|---|
| `parse @message /…(?<status>\d{3})/` | Logs Insights: extract fields from each line with a regex |
| `stats count(*) … by path, status \| sort hits desc` | Group and count, like `sort \| uniq -c \| sort -rn` in Phase 2 |
| `[ip, ident, user, timestamp, request, status_code=5*, …]` | **Space-delimited** pattern: one name per field (`[…]` and `"…"` count as one field); `status_code=5*` matches 500–599 |
| `test-metric-filter` | Try a pattern on sample lines before you rely on it: line 1 matches, line 2 doesn't |
| `metricValue=1,defaultValue=0` | Each matching line adds 1; minutes with none report 0 |
| `--treat-missing-data notBreaching` | No data = no errors = fine |

✅ **Checkpoint:** `insights-top.txt` shows `/ 200 40+`, `/checkout 503 12`, `/no-such-page 404 5`; the test prints
`1 503` only; then `ALARM Threshold Crossed…` and an **"ALARM: ob-web-5xx"** email.

---

### ⭐ Step 6 — One Dashboard for the Office TV

```bash
source ~/codekerdos/labs/0311/env.sh && cd ~/codekerdos/labs/0311
CPUARN=$(aws cloudwatch describe-alarms --alarm-names ob-web-cpu-high --query 'MetricAlarms[0].AlarmArn' --output text)
ERRARN=$(aws cloudwatch describe-alarms --alarm-names ob-web-5xx --query 'MetricAlarms[0].AlarmArn' --output text)
cat > dashboard.json <<EOF
{
  "widgets": [
    { "type": "alarm",  "x": 0,  "y": 0, "width": 24, "height": 2,
      "properties": { "title": "Alarms", "alarms": ["$CPUARN", "$ERRARN"] } },
    { "type": "metric", "x": 0,  "y": 2, "width": 12, "height": 6,
      "properties": { "title": "CPU %", "region": "$AWS_REGION", "stat": "Average", "period": 300,
                      "metrics": [ ["AWS/EC2", "CPUUtilization", "InstanceId", "$ID"] ] } },
    { "type": "metric", "x": 12, "y": 2, "width": 12, "height": 6,
      "properties": { "title": "Memory and disk used %", "region": "$AWS_REGION", "stat": "Average", "period": 60,
                      "metrics": [ ["OrbitBazaar", "mem_used_percent", "InstanceId", "$ID"],
                                   ["OrbitBazaar", "disk_used_percent", "InstanceId", "$ID"] ] } },
    { "type": "metric", "x": 0,  "y": 8, "width": 24, "height": 6,
      "properties": { "title": "Server errors (5xx) per minute", "region": "$AWS_REGION", "stat": "Sum", "period": 60,
                      "metrics": [ ["OrbitBazaar", "Http5xx"] ] } }
  ]
}
EOF
python3 -m json.tool dashboard.json > /dev/null && echo "JSON OK"
aws cloudwatch put-dashboard --dashboard-name ob-ops --dashboard-body file://dashboard.json --query 'DashboardValidationMessages'
echo "https://$AWS_REGION.console.aws.amazon.com/cloudwatch/home?region=$AWS_REGION#dashboards/dashboard/ob-ops"
```

✅ **Checkpoint:** `JSON OK`, `[]` (no validation messages), and the link opens a dashboard with two alarm tiles, CPU,
memory and disk lines, and a spike in the 5xx graph.

---

### 🚀 Step 7 — A Disk Alarm, Tested for Real  ·  *stretch*

> 🎫 **Ticket OB-3112 · from the CTO:** "The 3 a.m. disk-full outage from Mini Project 1, never again."

```bash
source ~/codekerdos/labs/0311/env.sh
aws cloudwatch put-metric-alarm --alarm-name ob-web-disk-high --alarm-description "Root disk above 80%" \
  --namespace OrbitBazaar --metric-name disk_used_percent --dimensions Name=InstanceId,Value="$ID" \
  --statistic Maximum --period 60 --evaluation-periods 1 --threshold 80 --comparison-operator GreaterThanThreshold \
  --alarm-actions "$TOPIC" --ok-actions "$TOPIC"
ssm-run.sh "df -h / | tail -1; fallocate -l \$(( \$(df --output=avail -B1 / | tail -1) - 300000000 )) /var/tmp/fill.bin; df -h / | tail -1"
until [ "$(aws cloudwatch describe-alarms --alarm-names ob-web-disk-high --query 'MetricAlarms[0].StateValue' --output text)" = ALARM ]; do sleep 20; done
echo "disk alarm fired"; ssm-run.sh "rm -f /var/tmp/fill.bin; df -h / | tail -1"
```

✅ **Checkpoint:** the disk jumps to ~96 %, the alarm goes to `ALARM` (email), and after the `rm` it recovers to `OK`.

---

## 🧪 Fix-it: "The Memory Alarm Has Never Fired"  ·  ~10 min

> 🎫 **Incident OB-3113:** "A teammate set up `ob-web-mem-high` last week. The server ran out of memory yesterday, and no
> email came. The alarm's console page shows a grey state."

Replay the teammate's alarm:

```bash
source ~/codekerdos/labs/0311/env.sh
aws cloudwatch put-metric-alarm --alarm-name ob-web-mem-high --alarm-description "Memory above 85%" \
  --namespace CWAgent --metric-name mem_used_percent --dimensions Name=InstanceId,Value="$ID" \
  --statistic Average --period 60 --evaluation-periods 3 --threshold 85 --comparison-operator GreaterThanThreshold \
  --alarm-actions "$TOPIC"
sleep 120
aws cloudwatch describe-alarms --alarm-names ob-web-mem-high --query 'MetricAlarms[0].[StateValue,StateReason]' --output text
```

1. What does `INSUFFICIENT_DATA` mean, and why would this alarm **never** send an email while it stays there?
2. Find out what CloudWatch actually has for memory: compare the alarm's namespace with
   `aws cloudwatch list-metrics --metric-name mem_used_percent --dimensions Name=InstanceId,Value=$ID --query 'Metrics[].Namespace' --output text`.
3. Fix the alarm (keep its name and threshold), and prove it leaves `INSUFFICIENT_DATA`.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. `INSUFFICIENT_DATA` = the alarm has **no data** to evaluate. It isn't `OK` and it isn't `ALARM`, and it has no actions
   for this state, so it can never notify anyone: a broken alarm that looks harmless.
2. The metric exists, but in namespace **`OrbitBazaar`** (set in the agent's config). The teammate used **`CWAgent`**, the
   agent's default namespace. A metric is identified by namespace + name + dimensions: one wrong part = a metric that
   doesn't exist = no data.
3. `put-metric-alarm` with the same name **replaces** the alarm:

```bash
source ~/codekerdos/labs/0311/env.sh
aws cloudwatch put-metric-alarm --alarm-name ob-web-mem-high --alarm-description "Memory above 85%" \
  --namespace OrbitBazaar --metric-name mem_used_percent --dimensions Name=InstanceId,Value="$ID" \
  --statistic Average --period 60 --evaluation-periods 3 --threshold 85 --comparison-operator GreaterThanThreshold \
  --alarm-actions "$TOPIC"
until [ "$(aws cloudwatch describe-alarms --alarm-names ob-web-mem-high --query 'MetricAlarms[0].StateValue' --output text)" != INSUFFICIENT_DATA ]; do sleep 20; done
aws cloudwatch describe-alarms --alarm-names ob-web-mem-high --query 'MetricAlarms[0].[Namespace,StateValue]' --output text
```

`OrbitBazaar OK` within a few minutes (memory is around 20–30 %, below 85).

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0311/incident.md <<'EOF'
Symptom: <the alarm's state, and what didn't happen>
Cause:   <the difference between the alarm and the real metric>
Fix:     <the command, and the proof>
EOF
nano ~/codekerdos/labs/0311/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0311/incident.md <<'EOF'
Symptom: ob-web-mem-high stayed in INSUFFICIENT_DATA, so it never went to ALARM and sent no email when memory ran out
Cause:   the alarm watched namespace CWAgent (the agent's default), but our agent publishes mem_used_percent to namespace OrbitBazaar; that metric doesn't exist, so the alarm never had data
Fix:     put-metric-alarm ob-web-mem-high again with --namespace OrbitBazaar (same name, threshold 85); the alarm left INSUFFICIENT_DATA and shows OK
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0311/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Alarms go to an **on-call** tool (PagerDuty, Opsgenie) or a chat channel through SNS, not one person's inbox; every alarm
  links to a runbook.
- Teams alarm on **symptoms customers feel** (errors, latency) first, causes (CPU, memory) second, and review noisy alarms
  so people don't learn to ignore them.
- "Is the alarm itself broken?" is monitored too: alarms stuck in `INSUFFICIENT_DATA` are reviewed, and the agent config is
  part of the server image or Systems Manager, not typed by hand.
- Every log group has a **retention** setting, and logs are structured (JSON) so queries and metric filters stay simple.
  Phase 8 adds Prometheus, Grafana and centralised logging.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0311
cat > ~/codekerdos/labs/0311/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0311 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0311/verify-result.txt for submission.
# Read-only: it only describes your AWS resources and never changes them. Run it BEFORE Cleanup.
# Works on Ubuntu (WSL2 or EC2), macOS and AWS CloudShell.
set -u
LAB=0311; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
ID=$(a ec2 describe-instances --filters Name=tag:Name,Values=ob-mon Name=instance-state-name,Values=running --query 'Reservations[0].Instances[0].InstanceId')
TOPIC=$(a sns list-topics --query "Topics[?ends_with(TopicArn, ':ob-alerts')].TopicArn | [0]")
AL() { a cloudwatch describe-alarms --alarm-names "$1" --query "MetricAlarms[0].$2"; }
c_sns()      { a sns list-subscriptions-by-topic --topic-arn "$TOPIC" --query 'Subscriptions[?Protocol==`email`].SubscriptionArn' | grep -q "^$TOPIC:"; }
c_cpu()      { [ "$(AL ob-web-cpu-high "join(' ', [Namespace, MetricName, to_string(Threshold)])")" = "AWS/EC2 CPUUtilization 70.0" ] \
               && [ "$(AL ob-web-cpu-high 'Dimensions[0].Value')" = "$ID" ] && AL ob-web-cpu-high 'AlarmActions[0]' | grep -q ':ob-alerts$'; }
c_agent()    { local m; m=$(a cloudwatch list-metrics --namespace OrbitBazaar --dimensions Name=InstanceId,Value="$ID" --query 'Metrics[].MetricName')
               printf '%s' "$m" | grep -qw mem_used_percent && printf '%s' "$m" | grep -qw disk_used_percent; }
c_logs()     { [ "$(a logs describe-log-groups --log-group-name-prefix /ob/nginx/access --query 'logGroups[0].retentionInDays')" = 7 ] \
               && [ "$(a logs describe-log-streams --log-group-name /ob/nginx/access --query 'length(logStreams)')" -ge 1 ]; }
c_filter()   { [ "$(a logs describe-metric-filters --log-group-name /ob/nginx/access --filter-name-prefix ob-5xx --query "metricFilters[0].metricTransformations[0].join('/', [metricNamespace, metricName])")" = OrbitBazaar/Http5xx ]; }
c_errs()     { AL ob-web-5xx 'AlarmActions[0]' | grep -q ':ob-alerts$' \
               && a cloudwatch describe-alarm-history --alarm-name ob-web-5xx --history-item-type StateUpdate --query 'AlarmHistoryItems[].HistorySummary' | grep -q 'to ALARM'; }
c_dash()     { [ "$(a cloudwatch get-dashboard --dashboard-name ob-ops --query DashboardBody | python3 -c 'import json,sys; print(len(json.load(sys.stdin)["widgets"]))')" -ge 4 ]; }
c_insights() { grep -qE '^/checkout[[:space:]]+503[[:space:]]+[0-9]+' "$DIR/insights-top.txt"; }
c_mem()      { [ "$(AL ob-web-mem-high Namespace)" = OrbitBazaar ] && [ "$(AL ob-web-mem-high StateValue)" != INSUFFICIENT_DATA ]; }
c_incident() { incident "$DIR/incident.md"; }
c_disk()     { a cloudwatch describe-alarm-history --alarm-name ob-web-disk-high --history-item-type StateUpdate --query 'AlarmHistoryItems[].HistorySummary' | grep -q 'to ALARM'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · account: …${ACCOUNT: -4} · $AWS_REGION"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "SNS ob-alerts: email subscription confirmed"      "Step 3: click the link in the email" c_sns
check 10 core    "ob-web-cpu-high: CPU > 70 on ob-mon → ob-alerts"   "Step 4" c_cpu
check 10 core    "Agent: memory and disk metrics for ob-mon"        "Step 2: the agent runs from the user data" c_agent
check 10 core    "/ob/nginx/access: 7-day retention, has a stream"  "Step 2" c_logs
check 10 core    "Metric filter ob-5xx → OrbitBazaar/Http5xx"       "Step 5: put-metric-filter" c_filter
check 10 core    "ob-web-5xx alarm went to ALARM, notifies"         "Step 5: send the 20 errors" c_errs
check 10 core    "Dashboard ob-ops with 4+ widgets"                 "Step 6" c_dash
check 5  core    "insights-top.txt: the /checkout 503 row"          "Step 5: Logs Insights query" c_insights
check 10 core    "Fix-it: ob-web-mem-high has data (OrbitBazaar)"   "Fix-it question 3" c_mem
check 15 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 5  stretch "ob-web-disk-high went to ALARM"                   "Step 7" c_disk
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0311/verify.sh.tmp ~/codekerdos/labs/0311/verify.sh && chmod +x ~/codekerdos/labs/0311/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0311/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0311/verify.sh
```

| Check | Points |
|---|---|
| SNS, CPU alarm | 20 |
| Agent metrics and logs | 20 |
| Metric filter, 5xx alarm, Logs Insights | 25 |
| Dashboard | 10 |
| Fix-it and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0311/verify-result.txt`
2. `dashboard.json`, `insights-top.txt` and `incident.md` from `~/codekerdos/labs/0311`
3. A screenshot of the `ob-ops` dashboard, and of the **ALARM: ob-web-5xx** email (hide your email address)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| No `OrbitBazaar` metrics after 5 minutes | Agent not running, or the role lacks `CloudWatchAgentServerPolicy` | `ssm-run.sh "amazon-cloudwatch-agent-ctl -a status; tail -20 /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log"` |
| `ResourceNotFoundException` for `/ob/nginx/access` | The agent creates the group with the first log line | Make a request to the server, wait a minute |
| The log groups show `None` instead of `7` | The agent couldn't set retention | `aws logs put-retention-policy --log-group-name /ob/nginx/access --retention-in-days 7` (and the same for `/ob/nginx/error`) |
| Subscription stays `PendingConfirmation` | The confirmation email wasn't clicked (check spam) | Click it; or subscribe again and confirm |
| No alarm emails | Subscription not confirmed, or the alarm has no `--alarm-actions` | `list-subscriptions-by-topic`; `describe-alarms … AlarmActions` |
| Logs Insights results empty | The query ran before the lines arrived, or wrong time range | Wait 30 s and run `get-query-results` again (results are kept a while) |
| `ob-web-5xx` never fires | The metric filter was created **after** the errors (filters only count new lines) | Send the 20 errors again after `put-metric-filter` |
| `InvalidParameterInput` on `put-dashboard` | Dashboard JSON error | `python3 -m json.tool dashboard.json` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`. Keep the **SNS topic** `ob-alerts` (lab 0313 and Mini Project 2 reuse it); remove the
rest.

```bash
source ~/codekerdos/labs/0311/env.sh
aws ec2 terminate-instances --instance-ids "$ID" --query 'TerminatingInstances[0].CurrentState.Name' --output text
aws cloudwatch delete-alarms --alarm-names ob-web-cpu-high ob-web-5xx ob-web-mem-high ob-web-disk-high
aws cloudwatch delete-dashboards --dashboard-names ob-ops
aws logs delete-metric-filter --log-group-name /ob/nginx/access --filter-name ob-5xx
aws logs delete-log-group --log-group-name /ob/nginx/access
aws logs delete-log-group --log-group-name /ob/nginx/error
aws ec2 wait instance-terminated --instance-ids "$ID"
aws iam remove-role-from-instance-profile --instance-profile-name ob-cw-profile --role-name ob-cw-role
aws iam delete-instance-profile --instance-profile-name ob-cw-profile
aws iam detach-role-policy --role-name ob-cw-role --policy-arn arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy
aws iam detach-role-policy --role-name ob-cw-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name ob-cw-role
aws cloudwatch describe-alarms --alarm-name-prefix ob-web --query 'length(MetricAlarms)'
```

The last line prints `0`. (Custom metrics can't be deleted; they expire on their own after 15 months without new data,
and cost nothing once they stop receiving data.)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- **Metrics** (namespace + name + dimensions) are numbers over time; EC2 sends CPU/network for free, the **agent** adds
  memory, disk and log files.
- **Alarms**: statistic + period + threshold + evaluation periods → `OK` / `ALARM` / `INSUFFICIENT_DATA`; actions publish
  to **SNS**. Test the path with `set-alarm-state`.
- **Logs**: log groups (set retention!), Logs Insights for questions, **metric filters** to turn lines into metrics.
- `INSUFFICIENT_DATA` forever = the alarm watches a metric that doesn't exist (namespace, name or dimension wrong).
- Dashboards are JSON: version them like code.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Composite alarms, anomaly detection bands, metric math
- Detailed (1-minute) EC2 monitoring and high-resolution custom metrics
- Synthetics canaries, RUM, Application Signals, X-Ray tracing
- Logs subscription filters (stream logs to Lambda or another account)
- Prometheus and Grafana: Phase 8

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Using Amazon CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
- [The CloudWatch agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html)
- [CloudWatch Logs Insights query syntax](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax.html)
- [Filter pattern syntax](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/FilterAndPatternSyntax.html) · [Dashboard body structure](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/CloudWatch-Dashboard-Body-Structure.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0312 — CloudTrail: Who Did What, and When?](0312-cloudtrail-audit.md)
