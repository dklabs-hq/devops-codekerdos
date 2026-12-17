# Session Notes — Session 13: RDS

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 13 of 18 (5 of 10 in Phase 3) | [0309](0309-rds-private-database.md) · [0310](0310-rds-backup-restore.md) · [VPC & CIDR cheat sheet](../session-12-vpc/cheatsheet-vpc-cidr.md) | 11 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

RDS runs PostgreSQL for you in private subnets, encrypted, backed up, with a password generated and kept by Secrets Manager that the
app reads through its IAM role; when someone deletes the data, point-in-time restore builds a new database as it was one second
before, and the drill measures your RPO and RTO.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:05 | Start `create-db-instance` **first** (it takes 5–10 minutes) |
| 0:05–1:00 | Lab [0309](0309-rds-private-database.md): subnet group, the app server and its role, seeding, the shop page, the AccessDenied Fix-it |
| 1:00–1:55 | Lab [0310](0310-rds-backup-restore.md): snapshot, the `DELETE`, PITR, switching the app, the default-SG Fix-it, RPO/RTO |
| 1:55–2:00 | **Cleanup of everything from Session 13** (databases bill by the hour); the [quiz](quiz-session-13.md) is homework |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **RDS** | Managed database: AWS patches, backs up, replaces hardware | You choose engine, class, storage, network |
| **DB subnet group** | Subnets RDS may use (two AZs) | Private subnets only |
| **Endpoint** | DNS name to connect to | Never an IP; it changes on restore and failover |
| **`--no-publicly-accessible`** | No public DNS answer or IP | Defence in depth with the SG |
| **Managed master password** | Secrets Manager generates and stores it | Apps read it via an IAM role; rotation possible |
| **Multi-AZ** | Synchronous standby in another AZ, automatic failover | Hardware/AZ failure, **not** human error |
| **Automated backups** | Daily snapshot + logs every 5 min | PITR to any second in the retention window |
| **Manual snapshot** | Kept until you delete it | Before risky changes; copy to other Regions |
| **PITR** | Restores to a **new** instance | Pass SG, subnet group, class; new endpoint |
| **RPO / RTO** | Data you can lose / time you can be down | Measure them in drills |

![RDS in a two-tier VPC](images/0309-rds-two-tier.svg)

![Point-in-time restore](images/0310-pitr-timeline.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `aws rds create-db-subnet-group --subnet-ids <a> <b>` | Where RDS may live |
| `aws rds create-db-instance … --manage-master-user-password --no-publicly-accessible --storage-encrypted --deletion-protection` | A private, encrypted DB |
| `aws rds wait db-instance-available` · `describe-db-instances --query 'DBInstances[0].Endpoint'` | Wait · endpoint |
| `aws rds create-db-snapshot` · `describe-db-snapshots` | Manual snapshots |
| `aws rds restore-db-instance-to-point-in-time --restore-time … --vpc-security-group-ids …` | PITR |
| `aws rds modify-db-instance --vpc-security-group-ids … --apply-immediately` | Fix settings on a running DB |
| `aws rds copy-db-snapshot --region <dest> --source-region <src> --kms-key-id alias/aws/rds` | A copy in another Region |
| `aws rds delete-db-instance --skip-final-snapshot --delete-automated-backups` | Delete (after `--no-deletion-protection`) |
| `aws secretsmanager get-secret-value` (from the app's role) | Read the DB password at runtime |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| A password in code, user data or `.env` | It ends up in Git and screenshots | Managed password + IAM role |
| A policy guessing secret names (`secret:ob-db-*`) | `AccessDenied`: RDS names them `rds!db-…` | Use the exact ARN from `MasterUserSecret` |
| Restoring without `--vpc-security-group-ids` | The default SG: the app times out | Put every setting in the restore runbook |
| Believing Multi-AZ is a backup | A bad `DELETE` is replicated instantly | Backups + PITR for human error |
| Connecting to an IP address | Breaks after restore or failover | Always the endpoint name |
| Leaving a test database running | Billed every hour | Delete it with the rest of the lab |
| Never testing a restore | You learn the gotchas during the outage | Drill, time it, fix the runbook |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Multi-AZ, 7–35 days of backups, deletion protection, snapshots copied to another Region **and** account.
- Each app has its own database user with minimal rights; the master password is rotated by Secrets Manager.
- Apps connect through a DNS name you control or RDS Proxy, so restores and failovers are a one-record change.
- Restore drills are scheduled and timed; RPO and RTO targets are agreed with the business, then proven.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** let AI **draft** a risky SQL change, then make it **safe** before it touches data.

**Try it:**

```text
Write a PostgreSQL statement that deletes discontinued products (stock 0) from a table products(sku, name, price_inr, stock).
```

**Prove it:** never run AI SQL straight on a real database. Wrap it, check the count, and only then commit:

```sql
BEGIN;
DELETE FROM products WHERE stock = 0;      -- the AI's statement
SELECT count(*) FROM products;             -- is the result what you expected?
ROLLBACK;                                  -- or COMMIT; once you're sure
```

**What to look for:** AI SQL is usually syntactically fine; the danger is the **WHERE** clause (missing, too broad, the wrong column)
and running it without a transaction or a snapshot. Lab 0310's disaster was one missing `WHERE`.

**Takeaway:** AI writes the statement; a snapshot, a transaction and a count make it safe.

> Follow the [AI guidelines](../../ai-guidelines.md): never paste real customer data or connection strings into AI tools.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Why use RDS instead of PostgreSQL on an EC2 instance? What do you give up?
2. How do you keep an RDS database private? Name three layers.
3. How should an application get its database password?
4. Multi-AZ vs read replicas: what does each solve?
5. Explain automated backups vs manual snapshots. What is point-in-time restore?
6. Someone ran `DELETE` without `WHERE` at 14:05. Walk me through the recovery.
7. What are RPO and RTO? How do you measure them?
8. What settings does a restored database **not** inherit, and why does that matter?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Creating a DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CreateDBInstance.html) · [Secrets Manager integration](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-secrets-manager.html)
- [Point-in-time restore](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html) · [Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 14 — CloudWatch and CloudTrail: metrics, logs, alarms that email you and a dashboard, then finding out who
opened a port to the whole internet.
