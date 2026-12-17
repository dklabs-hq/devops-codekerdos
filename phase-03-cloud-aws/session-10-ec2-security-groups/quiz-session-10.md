# Quiz — Session 10: EC2 and Security Groups

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

When does EC2 user data run by default?

- **A.** Every time the instance boots
- **B.** Once, as root, on the instance's first boot
- **C.** Every hour, from cron
- **D.** Only when you SSH in

### Q2 · Analyse

An instance is `running` with green status checks, but the page never appears. `/var/lib/cloud/instance/user-data.txt` starts with
`set -euxo pipefail`. What's wrong?

- **A.** The instance type is too small
- **B.** The security group blocks port 80
- **C.** The user data has no `#!/bin/bash` first line, so cloud-init never ran it as a script
- **D.** IMDSv2 is enforced

### Q3 · Recall

What does `--metadata-options HttpTokens=required` do?

- **A.** Enforces IMDSv2: metadata requests need a session token
- **B.** Encrypts the root volume
- **C.** Requires MFA for SSH
- **D.** Turns off the metadata service

### Q4 · Apply

You stop an instance and start it again the next day. What changes?

- **A.** Nothing at all
- **B.** The instance ID changes
- **C.** The EBS root volume is wiped
- **D.** It gets a new public IP address (unless it has an Elastic IP)

### Q5 · Recall

Which statement about security groups is true?

- **A.** They have numbered allow and deny rules
- **B.** They're stateful and allow-only: replies to allowed traffic go out automatically
- **C.** They're attached to subnets
- **D.** They can only use IP addresses as sources

### Q6 · Analyse

`curl` to a web server fails after 5 seconds with exit code 28 (timeout). Another fails at once with exit code 7 (connection
refused). Which rungs do they point to?

- **A.** Timeout: reach or firewall (route, security group). Refused: port/process (nothing listening)
- **B.** Both are DNS problems
- **C.** Timeout: the app is slow. Refused: the security group
- **D.** Both mean the instance is stopped

### Q7 · Apply

The database must accept PostgreSQL connections only from web servers, whatever their IPs become. Which rule do you add to the
database's security group?

- **A.** tcp 5432 from `0.0.0.0/0`
- **B.** tcp 5432 from the VPC's CIDR
- **C.** All traffic from the web servers' current IPs
- **D.** tcp 5432 with the **web servers' security group** as the source

### Q8 · Recall

How does Systems Manager Session Manager reach an instance that has no port 22 open?

- **A.** It opens port 22 temporarily
- **B.** Through the serial console only
- **C.** The SSM agent on the instance connects **out** to Systems Manager; access is controlled by IAM
- **D.** It uses the key pair

### Q9 · Analyse

A teammate's change made the shop time out. `cloud-ladder.sh` reports `✖ 3 Firewall: no inbound rule for port 80 from 0.0.0.0/0
(sources: 203.0.113.0/24)`. What's the fix?

- **A.** Restart nginx
- **B.** Revoke port 80 from `203.0.113.0/24` and authorise port 80 from `0.0.0.0/0` on the shop's security group
- **C.** Reboot the instance
- **D.** Give the instance a new key pair

### Q10 · Apply

You launch an instance with `run-instances` but forget `--security-group-ids`. What happens?

- **A.** The instance gets the VPC's **default** security group
- **B.** The launch fails
- **C.** All ports are open
- **D.** AWS creates a new security group with port 22 open

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
