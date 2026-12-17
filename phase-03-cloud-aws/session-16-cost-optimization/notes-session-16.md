# Session Notes — Session 16: Cost Optimization

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 16 of 18 (8 of 10 in Phase 3) | [0314](0314-cost-audit.md) · [VPC & CIDR cheat sheet](../session-12-vpc/cheatsheet-vpc-cidr.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Cloud bills grow from forgotten things, so you **see** where money goes (Cost Explorer, credits, budgets, tags), **find** idle
resources with a read-only report, **act** with the right lever (delete, right-size, schedule, Savings Plans or Spot, storage class,
architecture) and **prevent** it next time.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:15 | How AWS bills: per hour/second, per GB-month, per request, per GB out; what the Free plan's credits cover |
| 0:15–1:25 | Lab [0314](0314-cost-audit.md): credits and costs by service, tags, `waste-finder.sh`, removing the planted waste |
| 1:25–1:50 | Lab 0314: the Phase 3 teardown and the `DependencyViolation` Fix-it; `savings.md` |
| 1:50–2:00 | Everyone runs `waste-finder.sh` → `CLEAN`; the [quiz](quiz-session-16.md) is homework |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Pay-as-you-go** | Compute per second/hour, storage per GB-month, requests, data transfer out | Idle ≠ free |
| **Free plan credits** | US$100–200 for 6 months; usage draws them down | `freetier get-account-plan-state` |
| **Cost Explorer** | Spend by service, usage type, tag; forecasts | API: US$0.01 per request |
| **Cost allocation tags** | Tags activated for billing | `Project`, `Team`, `Environment` |
| **Right-sizing** | Match size to measured use | CloudWatch first, Compute Optimizer next |
| **Scheduling** | Stop non-production outside office hours | ~65 % less for 9-to-6 systems |
| **Savings Plans / Reserved** | Commit 1–3 years for up to ~72 % off | For steady baseline load |
| **Spot** | Spare capacity, up to ~90 % off, can be interrupted | Batch jobs, CI runners, stateless workers |
| **Hidden costs** | Unattached EBS, snapshots, Elastic IPs, public IPv4, NAT gateways, logs forever, idle databases | `waste-finder.sh` every Monday |
| **Cost Anomaly Detection** | Learns normal spend, alerts on unusual jumps | Free; complements budgets |

![Cost optimization levers](images/0314-cost-levers.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `aws freetier get-account-plan-state --region us-east-1` | Plan, credits left, expiry |
| `aws ce get-cost-and-usage --group-by Type=DIMENSION,Key=SERVICE …` | Month-to-date spend by service |
| `aws budgets describe-budgets --account-id …` | Budgets with actual and forecast spend |
| `aws resourcegroupstaggingapi get-resources --tag-filters Key=Project,Values=…` | Everything one project owns |
| `aws ce update-cost-allocation-tags-status` | Activate a tag for billing |
| `aws ec2 describe-volumes --filters Name=status,Values=available` | Unattached volumes |
| `aws ec2 describe-addresses --query 'Addresses[?AssociationId==null]'` | Unused Elastic IPs |
| `aws ec2 describe-network-interfaces --filters Name=status,Values=available` | Orphan network interfaces |
| `aws logs describe-log-groups --query 'logGroups[?retentionInDays==null]'` | Logs kept forever |
| `aws ce create-anomaly-monitor` · `create-anomaly-subscription` | Anomaly alerts |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| "Stopped is free" | Disks and Elastic IPs keep billing | Terminate; rebuild from scripts |
| Deleting instances, forgetting snapshots and volumes | Storage bills for years | `DeleteOnTermination`; lifecycle policies; weekly report |
| A NAT gateway for S3 traffic | Hourly + per-GB charges | S3 gateway endpoint (free) |
| Buying Savings Plans before right-sizing | You commit to waste for 1–3 years | Right-size first, then commit to the steady baseline |
| No tags | Nobody knows whose cost it is | Mandatory tags; resources without owners get flagged |
| A cleanup script that deletes automatically | One bug deletes production | Read-only reports; humans approve deletes |
| Deleting a VPC "top down" | `DependencyViolation` everywhere | Inside out: interfaces → SGs → subnets → RTs → IGW → VPC |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- **FinOps**: engineering, finance and product share cost dashboards per team (tags), review them weekly, and own their spend.
- Architecture reviews include a cost estimate (**AWS Pricing Calculator**) and the cost pillar of the Well-Architected Framework.
- Non-production accounts have schedules and budgets with **actions** (for example, stop instances at 100 %).
- Savings Plans coverage and utilisation are tracked; Spot is the default for anything interruptible.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** let AI **analyse** a cost table, then **recompute** the numbers yourself.

**Try it:** paste your `cost-by-service.txt` (service names and amounts only, nothing else) with this prompt:

```text
Here is one month of AWS usage by service for a small learning account. Which three services cost the most, what percentage of the
total is each, and what is one concrete way to reduce each?
```

**Prove it:** recompute the percentages:

```bash
awk -F'\t' 'NR > 1 && $2 ~ /^[0-9.]+$/ { s[$1] = $2; t += $2 } END { for (k in s) printf "%-40s %6.1f%%\n", k, 100 * s[k] / t }' \
  ~/codekerdos/labs/0314/cost-by-service.txt | sort -k2 -rn | head -3
```

**What to look for:** AI is good at suggesting levers (and often right about public IPv4 and NAT gateways), but it regularly gets the
**arithmetic** wrong on tables, and invents savings figures. Its advice is generic until you match it to your usage types.

**Takeaway:** AI for ideas, `awk` for numbers. Never forward an AI's cost figures to finance unchecked.

> Follow the [AI guidelines](../../ai-guidelines.md): never paste account IDs, invoices with addresses, or billing exports with
> customer data.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. How do you find out what's driving an AWS bill?
2. Name five resources that cost money while doing nothing.
3. Savings Plans vs Reserved Instances vs Spot: when do you use each?
4. How would you cut the cost of a dev environment by more than half?
5. Why tag resources, and which tags would you make mandatory?
6. What's the cost trap with NAT gateways, and how do you avoid it for S3?
7. Deleting a VPC fails with `DependencyViolation`. How do you find what's blocking it?
8. Budgets vs Cost Anomaly Detection?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Cost optimization pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html) · [AWS Pricing Calculator](https://calculator.aws/)
- [Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) · [Savings Plans](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 17 — Serverless and AI: a Lambda + API Gateway API, then AWS's AI services (Comprehend, Rekognition, Polly,
Bedrock) on Orbit Bazaar's own data.
