# Quiz — Session 15: Backup and Disaster Recovery

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What is **RTO**?

- **A.** The amount of data you can afford to lose
- **B.** The maximum time a system may be down before it must work again
- **C.** The number of backups kept
- **D.** The Region a backup is copied to

### Q2 · Apply

A server is backed up every night at 01:30 and fails at 18:00. Everything written since the backup is lost. What's the data loss (the
real RPO) in this case?

- **A.** About 16.5 hours
- **B.** Zero
- **C.** 24 hours exactly
- **D.** 30 minutes

### Q3 · Recall

Which DR strategy keeps a **small, running** copy of the system in another Region, scaled up during a disaster?

- **A.** Backup and restore
- **B.** Pilot light
- **C.** Warm standby
- **D.** Multi-site active/active

### Q4 · Recall

In AWS Backup, what decides **which** resources a plan backs up?

- **A.** The vault
- **B.** The rule's schedule
- **C.** The recovery point
- **D.** The selection (for example: every resource tagged `Backup=daily`)

### Q5 · Analyse

A plan's selection is tag `backup` = `daily`. The servers are tagged `Backup` = `daily`. After a week there are no recovery points.
Why?

- **A.** Tag keys are case-sensitive: `backup` doesn't match `Backup`
- **B.** Plans only run on weekends
- **C.** Servers can't be backed up by AWS Backup
- **D.** The vault is full

### Q6 · Apply

A backup job fails because AWS Backup can't assume its IAM role. The role has `AWSBackupServiceRolePolicyForBackup` attached. What do
you check?

- **A.** The instance type
- **B.** The role's **trust** policy: it must allow `backup.amazonaws.com`
- **C.** The vault's name
- **D.** The schedule expression

### Q7 · Recall

What is a recovery point of an EC2 instance in AWS Backup?

- **A.** A copy of the instance's user data
- **B.** A CSV export
- **C.** An AMI made from snapshots of the instance's volumes, which you can launch
- **D.** A CloudTrail log

### Q8 · Analyse

Why copy backups to another Region **and** another account?

- **A.** It's required for backups to work
- **B.** It makes backups faster
- **C.** It lowers the cost
- **D.** So a Region-wide problem, or someone with admin rights in the main account, can't destroy every copy

### Q9 · Apply

How do you lower the RPO for orders that today live only in a file on the web server, backed up nightly?

- **A.** Keep orders in RDS (point-in-time restore) or S3 with versioning, instead of on the server's disk
- **B.** Use a bigger instance
- **C.** Back up once a week
- **D.** Turn off the server at night

### Q10 · Analyse

The team has had nightly backups for a year but has never restored one. What's the biggest risk?

- **A.** The backups cost too much
- **B.** Nobody knows if a restore works or how long it takes; the gaps (permissions, network, steps) appear during the real outage
- **C.** Backups expire after a year
- **D.** There is no risk

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
