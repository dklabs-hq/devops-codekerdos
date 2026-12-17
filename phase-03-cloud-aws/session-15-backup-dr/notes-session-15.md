# Session Notes — Session 15: Backup and Disaster Recovery

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 15 of 18 (7 of 10 in Phase 3) | [0313](0313-backup-dr-drill.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Disaster recovery is a business decision about how much data you may lose (RPO) and how long you may be down (RTO); AWS Backup turns
"back up everything tagged `Backup=daily`, keep a week" into a plan nobody has to remember, and only a timed restore drill proves it
works.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:20 | RPO, RTO and the four DR strategies; what Orbit Bazaar already has (S3 versioning, RDS PITR, snapshots) |
| 0:20–1:30 | Lab [0313](0313-backup-dr-drill.md): vault, plan, tag selection, on-demand backup, the destroy-and-rebuild drill |
| 1:30–1:50 | Lab 0313 Fix-it (the payments role), drill results compared across the class: who had the lowest RTO, and why? |
| 1:50–2:00 | Cleanup (recovery points first); the [quiz](quiz-session-15.md) is homework |

> ⏱️ Backups take 5–10 minutes: start Step 3 before you explain the DR table in detail.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **RPO** | Data you can afford to lose (time since the last good copy) | Backups every 24 h → RPO up to 24 h |
| **RTO** | Time you can afford to be down | Restore + switch + verify |
| **Backup & restore** | Restore after the disaster | Cheapest, hours of RPO/RTO |
| **Pilot light** | Data copied to another Region; servers started on demand | Minutes–tens of minutes |
| **Warm standby** | A small running copy elsewhere, scaled up on failover | Minutes |
| **Multi-site** | Active/active in two Regions | ~0, most expensive |
| **Backup vault** | Where recovery points live, encrypted | Vault Lock makes them undeletable |
| **Backup plan / rule** | Schedule (`cron(0 20 * * ? *)`), windows, lifecycle | Keep N days; copy to another Region |
| **Selection** | What to back up, usually by **tag** | Tags are case-sensitive |
| **Service role** | AWS Backup acts through it | Trust `backup.amazonaws.com` |
| **EC2 recovery point** | An AMI of all the instance's volumes | Launch it to restore |

![AWS Backup and the DR drill](images/0313-backup-dr.svg)

### What protects what at Orbit Bazaar

| Data | Protection | Restores to |
|---|---|---|
| S3 objects | Versioning + lifecycle (0305) | Any earlier version |
| PostgreSQL | Automated backups + PITR, manual snapshots (0310) | Any second in the retention window |
| Servers | AWS Backup plan by tag (0313), or rebuild from scripts (user data, images) | The last backup, or a fresh build |
| Everything | Copies in another Region (0310 and 0313 stretches) | Survives a Region-wide problem |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `aws backup create-backup-vault --backup-vault-name ob-vault` | A vault |
| `aws backup create-backup-plan --backup-plan file://plan.json` | Schedule + lifecycle |
| `aws backup create-backup-selection --backup-plan-id … --backup-selection file://selection.json` | What, by tag |
| `aws backup start-backup-job --resource-arn … --iam-role-arn …` | Back up now |
| `aws backup describe-backup-job` · `list-backup-jobs --by-state FAILED` | Job status · the morning check |
| `aws backup list-recovery-points-by-backup-vault` | What you can restore |
| `aws backup start-copy-job --destination-backup-vault-arn …` | A copy in another Region |
| `aws ec2 run-instances --image-id <ami from the recovery point>` | Restore an EC2 server |
| `aws backup delete-recovery-point` | Remove a recovery point (and its snapshots) |
| `aws iam update-assume-role-policy` | Fix who may use a role |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Never restoring a backup | The restore fails during the real outage | Drill regularly; time it; fix the runbook |
| Selection tag `backup=daily`, resources tagged `Backup=daily` | The plan silently protects nothing | Copy tag keys exactly; check `list-backup-jobs` after the first night |
| A role trusting `ec2.amazonaws.com` for AWS Backup | Jobs fail: Backup can't assume it | Trust `backup.amazonaws.com` |
| All copies in one Region and one account | One incident, or one admin, can delete everything | Cross-Region, cross-account copies, Vault Lock |
| Keeping data only on servers | RPO = time since the last nightly backup | Data in RDS/S3, where PITR and versioning apply |
| Recovery points without lifecycle | Snapshots billed forever | `DeleteAfterDays` in every rule |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Backup policies are set organization-wide; **Backup Audit Manager** reports resources that missed their backup.
- Vault Lock (WORM), cross-account copies and separate credentials protect backups from ransomware and insiders.
- **Restore testing** in AWS Backup runs drills automatically and reports restore times.
- Critical systems use pilot light or warm standby in a second Region, with Route 53 health checks and DNS failover.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** let AI **draft** a DR runbook, then let your **drill** correct it.

**Try it:**

```text
Write a step-by-step disaster recovery runbook for restoring an EC2 web server from an AWS Backup recovery point in ap-south-1,
with the AWS CLI commands, including how to verify the site works afterwards.
```

**Prove it:** compare every step with what you actually ran in lab 0313 Step 5, and with your `dr-drill.md` times.

**What to look for:** AI runbooks usually miss the details that cost you time in the drill: the **security group** and **subnet** of the
restored server, the instance profile, waiting for the AMI, and a real check that the page answers. Some use `start-restore-job` with
metadata keys that don't match your setup.

**Takeaway:** a runbook is only as good as the last drill that used it. Add your drill's timings and gotchas to it.

> Follow the [AI guidelines](../../ai-guidelines.md).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What are RPO and RTO? Give an example of each for an online shop.
2. Describe the four DR strategies on AWS and their trade-offs.
3. How would you make sure every production server is backed up without relying on people?
4. How do you restore an EC2 instance from AWS Backup?
5. How do you protect backups from ransomware or a rogue administrator?
6. A backup job failed overnight. What do you check?
7. Why are backup drills necessary? What do you measure?
8. How would you lower the RPO of a server that stores orders on its disk?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [What is AWS Backup?](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html) · [Assigning resources by tag](https://docs.aws.amazon.com/aws-backup/latest/devguide/assigning-resources.html)
- [Disaster recovery options in the cloud](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 16 — Cost optimization: where your credits went, a waste-finder script for every Monday, and tearing down
Phase 3's network.
