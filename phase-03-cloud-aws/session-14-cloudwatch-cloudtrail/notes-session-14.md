# Session Notes — Session 14: Monitoring With CloudWatch and CloudTrail

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 14 of 18 (6 of 10 in Phase 3) | [0311](0311-cloudwatch-monitoring.md) · [0312](0312-cloudtrail-audit.md) · [AWS cheat sheet](../session-09-cloud-iam/cheatsheet-aws.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

CloudWatch watches **your systems** (metrics, logs, alarms that email you, dashboards); CloudTrail watches **your account** (who
called which API, when, from where): together they turn "a customer told us" into "the alarm told us, and the trail shows why".

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:05 | Paste lab 0312's **Start here** now (CloudTrail needs time to show its replay), then open lab 0311 |
| 0:05–1:05 | Lab [0311](0311-cloudwatch-monitoring.md): the agent, SNS, CPU alarm, Logs Insights, the 5xx metric filter, the dashboard, the namespace Fix-it |
| 1:05–1:55 | Lab [0312](0312-cloudtrail-audit.md): event history, reading an event, the trail, delivered logs, the port-22 investigation |
| 1:55–2:00 | Cleanup (keep `ob-alerts` and `ob-trail`); the [quiz](quiz-session-14.md) is homework |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### CloudWatch

| Concept | What it means | Remember |
|---|---|---|
| **Metric** | Namespace + name + dimensions, values over time | One wrong part = a different (missing) metric |
| **CloudWatch agent** | Sends memory, disk and log files from the OS | EC2 alone can't see inside the server |
| **Log group / stream** | Per app / per source | Always set retention |
| **Logs Insights** | Query language: `parse`, `filter`, `stats … by`, `sort` | `sort \| uniq -c` for the cloud |
| **Metric filter** | Log pattern → metric | Only counts lines arriving **after** it exists |
| **Alarm** | `OK` / `ALARM` / `INSUFFICIENT_DATA` | Test the path with `set-alarm-state` |
| **SNS** | Topic → subscribers (email, SMS, Lambda) | Email subscriptions must be confirmed |
| **Dashboard** | JSON widgets | Version it like code |

![CloudWatch flow](images/0311-cloudwatch-flow.svg)

### CloudTrail

| Concept | What it means | Remember |
|---|---|---|
| **Event** | One API call: who, what, when, where, parameters, result | `userIdentity.arn`, `eventTime`, `sourceIPAddress`, `eventID` |
| **Event history** | 90 days, per Region, free | Global services (IAM, sign-in) in `us-east-1`; ~5 min delay |
| **Trail** | Copies events to S3 (and CloudWatch Logs) | Multi-Region, global events, log file validation |
| **Management vs data events** | Calls on resources vs on the data inside | Data events are high-volume and paid |
| **Assumed-role identity** | `assumed-role/<role>/<session>` | Session names tie shared roles to people |

![CloudTrail](images/0312-cloudtrail.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `aws cloudwatch list-metrics --namespace … --dimensions Name=InstanceId,Value=…` | Which metrics exist |
| `aws cloudwatch get-metric-statistics …` | Metric values |
| `aws cloudwatch put-metric-alarm …` · `describe-alarms` · `set-alarm-state` | Alarms |
| `aws sns create-topic` · `subscribe --protocol email` · `publish` | Notifications |
| `aws logs tail <group> --since 15m` | Follow logs from the terminal |
| `aws logs start-query` · `get-query-results` | Logs Insights from the CLI |
| `aws logs test-metric-filter` · `put-metric-filter` | Try, then create a log → metric filter |
| `aws logs put-retention-policy --retention-in-days 7` | Stop keeping logs forever |
| `aws cloudwatch put-dashboard --dashboard-body file://…` | A dashboard from JSON |
| `aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=…` | Search event history |
| `aws cloudtrail create-trail --is-multi-region-trail --enable-log-file-validation` · `start-logging` | A trail |
| `aws cloudtrail validate-logs` | Prove log files weren't changed |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Alarm on the wrong namespace or dimension | Stuck in `INSUFFICIENT_DATA`: never fires | `list-metrics` first; copy the exact names |
| Unconfirmed SNS email subscription | Alarms fire into the void | Click the link; `list-subscriptions-by-topic` |
| Never testing the alert path | The first real alarm finds the broken link | `set-alarm-state` once after every change |
| Log groups without retention | Logs, and their bill, grow forever | 7–30 days unless an audit needs more |
| Searching event history in the wrong Region | "No events" for IAM changes | `--region us-east-1` for global services |
| Expecting CloudTrail to **stop** attacks | It only records | Alarms on dangerous calls, GuardDuty |
| Shared roles with meaningless session names | "Who did it?" has no answer | Session names = people |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Alarms page an on-call rota through SNS (PagerDuty, Opsgenie, chat) and link to runbooks; noisy alarms are tuned or removed.
- Alarms watch what customers feel first (errors, latency), then causes (CPU, memory, disk).
- An organization trail writes every account into a locked log archive; trails also feed CloudWatch alarms for root sign-ins,
  security group and IAM changes, and `StopLogging`.
- Phase 8 adds Prometheus, Grafana and centralised logging on top of these ideas.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** let AI **write** a log query and a metric filter, then let **AWS test** them.

**Try it:** paste two **made-up** nginx log lines (no real IPs or users) with this prompt:

```text
Here are two nginx access log lines. Write (1) a CloudWatch Logs Insights query that counts requests by path and status code,
(2) a CloudWatch Logs metric filter pattern that matches only 5xx responses.
```

**Prove it:** run the query with `start-query` (lab 0311 Step 5), and test the pattern with `aws logs test-metric-filter` on a `503`
line and a `200` line. Only the `503` may match.

**What to look for:** AI often mixes up the two languages (regex in the metric filter, filter-pattern syntax in Logs Insights), or
writes a space-delimited pattern with the wrong number of fields, which silently matches nothing.

**Takeaway:** `test-metric-filter` costs nothing and catches a broken alert before production does.

> Follow the [AI guidelines](../../ai-guidelines.md): never paste real customer IPs, emails or tokens from logs into AI tools.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Which EC2 metrics does CloudWatch get for free, and what needs the agent?
2. Explain an alarm's states. What does `INSUFFICIENT_DATA` usually mean?
3. How would you get an email when a website starts returning 5xx errors?
4. What is a metric filter? What's its limitation for past logs?
5. Why set log retention?
6. CloudWatch vs CloudTrail: what's the difference?
7. Someone opened port 22 to the world last night. How do you find who did it?
8. What does log file validation prove?
9. What's an assumed-role identity, and how do you find the real person behind it?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) · [Logs Insights syntax](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax.html)
- [CloudTrail event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) · [Record contents](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 15 — Backup and disaster recovery: an AWS Backup plan that needs nobody to remember it, then a timed drill
that destroys and rebuilds the shop server.
