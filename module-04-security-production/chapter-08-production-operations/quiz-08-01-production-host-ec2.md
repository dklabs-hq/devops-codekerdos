# Quiz — Lab 08-01: A Production Docker Host on EC2

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

How does the lab host get AWS permissions?

- **A.** An IAM role attached through an instance profile
- **B.** Access keys in `~/.aws`
- **C.** The root account
- **D.** Environment variables in user data

### Q2 · Analyse

Why is the IMDS hop limit set to 1?

- **A.** Faster boots
- **B.** Containers are one hop further away and cannot reach the metadata service to steal role credentials
- **C.** SSM requires it
- **D.** To save cost

### Q3 · Recall

The security group has no inbound rules. How do admins get a shell?

- **A.** They cannot
- **B.** Telnet
- **C.** EC2 serial console only
- **D.** SSM Session Manager

### Q4 · Apply

Where should the production DB password come from on the host?

- **A.** A Parameter Store SecureString, written to a 600 file at deploy time
- **B.** The user data script in plain text
- **C.** The Docker image
- **D.** A Git repo

### Q5 · Recall

What do log rotation settings in `/etc/docker/daemon.json` prevent?

- **A.** Slow pulls
- **B.** OOM kills
- **C.** Container logs filling the disk
- **D.** Network loss

### Q6 · Analyse

`deploy.sh` refuses to deploy 1.3.1. The most likely reason in this lab:

- **A.** Docker is down
- **B.** S3 is slow
- **C.** One of the release digests is not signed with the trusted key
- **D.** The SG blocks it

### Q7 · Apply

Release 1.3.1 misbehaves. Rollback:

- **A.** `deploy.sh 1.3.0` — redeploy the previous, still-signed release
- **B.** Rebuild the server
- **C.** Restore an AMI
- **D.** Edit the containers by hand

### Q8 · Recall

What is EC2 user data used for in the lab?

- **A.** Storing customer data
- **B.** Logging
- **C.** DNS
- **D.** A first-boot script that installs and configures Docker reproducibly

### Q9 · Analyse

Why prove reboot survival?

- **A.** For fun
- **B.** Hosts reboot for patches and failures; services must come back without a human
- **C.** Docker needs it
- **D.** To clear logs

### Q10 · Apply

Run the same command on the host from your laptop, audited, without a shell session:

- **A.** `ssh host cmd`
- **B.** `docker -H tcp://host`
- **C.** `scp` a script
- **D.** `aws ssm send-command --document-name AWS-RunShellScript …`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ Your Answers

| Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 | Q9 | Q10 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

Submit this table to your trainer. Revise with the [session notes](notes-08-01-production-host-ec2.md) first if you are unsure.
