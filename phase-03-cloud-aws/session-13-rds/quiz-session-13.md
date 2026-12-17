# Quiz — Session 13: RDS

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What is a **DB subnet group**?

- **A.** A security group for databases
- **B.** The list of subnets (in at least two AZs) RDS may place the database in
- **C.** A group of database users
- **D.** A backup schedule

### Q2 · Recall

What does `--manage-master-user-password` do?

- **A.** RDS generates the master password and stores it in Secrets Manager
- **B.** It disables the master user
- **C.** It emails the password to the root user
- **D.** It sets the password to the account ID

### Q3 · Apply

Your app's role allows `secretsmanager:GetSecretValue` on `arn:aws:secretsmanager:ap-south-1:<acct>:secret:ob-db-*`. The app gets
`AccessDeniedException` reading the RDS-managed secret. Why?

- **A.** Secrets Manager is down
- **B.** The database is stopped
- **C.** RDS-managed secrets are named `rds!db-…`, so the pattern matches nothing; use the exact secret ARN
- **D.** The role needs `AdministratorAccess`

### Q4 · Recall

What does Multi-AZ protect you from?

- **A.** A failed server or Availability Zone (automatic failover to a standby)
- **B.** An accidental `DELETE FROM products;`
- **C.** A bad application release
- **D.** High costs

### Q5 · Apply

Someone deleted every product at 14:05:30. Automated backups are on. What do you do?

- **A.** Reboot the database
- **B.** Turn on Multi-AZ
- **C.** Delete the database and create a new empty one
- **D.** Restore to a point in time just before 14:05:30, as a **new** instance, and point the app at it

### Q6 · Analyse

After a point-in-time restore, the app times out connecting to the restored database. The original works. What's the most likely
cause?

- **A.** The restored DB has a different password
- **B.** The restore didn't copy the security groups: without `--vpc-security-group-ids` it got the VPC's default SG
- **C.** Restored databases can't be used for 24 hours
- **D.** The engine version changed

### Q7 · Recall

What is **RPO**?

- **A.** The time it takes to recover service
- **B.** The number of replicas
- **C.** The maximum amount of data (measured in time) you can afford to lose
- **D.** The backup retention period

### Q8 · Apply

Why do apps connect to an RDS **endpoint name** rather than an IP address?

- **A.** Endpoint names change on every connection
- **B.** IP addresses can't be used with PostgreSQL
- **C.** It's required for encryption
- **D.** The IP behind the endpoint can change (failover, maintenance), and restores create new endpoints you switch to by name

### Q9 · Analyse

Which settings make a database private, from the outside in?

- **A.** Private subnets with no internet route, `--no-publicly-accessible`, and a security group that allows only the web tier's SG
- **B.** A long password
- **C.** Multi-AZ
- **D.** Deletion protection

### Q10 · Apply

Why turn on `--deletion-protection`?

- **A.** It encrypts the backups
- **B.** `delete-db-instance` is refused until someone turns it off: protection against the worst typo
- **C.** It stops the database at night
- **D.** It makes snapshots free

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
