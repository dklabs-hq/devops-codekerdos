# Session Notes — Session 10: EC2 and Security Groups

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 10 of 18 (2 of 10 in Phase 3) | [0303](0303-ec2-web-server.md) · [0304](0304-security-groups-cloud-ladder.md) · [AWS cheat sheet](../session-09-cloud-iam/cheatsheet-aws.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

An EC2 server is an AMI, a size, a network, a firewall, a role and a first-boot script, all chosen in one `run-instances`
command; security groups decide who may knock on which port, Systems Manager replaces SSH, and the cloud "site is down" ladder
tells you which of those pieces broke.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:05 | One slide: what's inside `run-instances` |
| 0:05–1:00 | Lab [0303](0303-ec2-web-server.md): key pair, SG, role, user data, SSH, IMDSv2, the missing-shebang Fix-it |
| 1:00–1:55 | Lab [0304](0304-security-groups-cloud-ladder.md): a server without SSH, `ssm-run.sh`, `cloud-ladder.sh`, SG-to-SG rules, three outages |
| 1:55–2:00 | Wrap-up and **cleanup check**; the [quiz](quiz-session-10.md) is homework |

> 💰 Terminate every instance before you leave (both labs' Cleanup). Stretch steps, unfinished tickets and the quiz are homework;
> you can relaunch in two minutes from your scripts.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### EC2

| Concept | What it means | Remember |
|---|---|---|
| **AMI** | The image a server boots from | `resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/…` = latest Ubuntu |
| **Instance type** | vCPU + memory | `t3.micro` / `t4g.micro`: Free plan list |
| **Key pair** | SSH: AWS keeps the public key, you the private one | `chmod 400`; never in Git or `/mnt/c` |
| **User data** | Runs **once, as root, at first boot** (cloud-init) | Needs `#!/bin/bash`; logs in `/var/log/cloud-init-output.log` |
| **EBS** | Network disk; survives stop/start | Encrypt; `DeleteOnTermination` |
| **IMDSv2** | Metadata at `169.254.169.254` with a session token | `HttpTokens=required` |
| **Instance profile** | A role on the server | Temporary credentials, no keys |
| **Lifecycle** | `running` → `stopped` → `terminated` | Stopped still pays for disks; public IP changes on start |

![Launching ob-web](images/0303-ec2-launch.svg)

### Security groups and the cloud ladder

| Concept | What it means | Remember |
|---|---|---|
| **Security group** | Instance firewall: allow-only, stateful | Fewest ports, narrowest sources (`/32`) |
| **SG reference** | A rule's source is another SG | "Anything wearing `ob-shop-sg`": scales, no IPs |
| **Network ACL** | Subnet firewall: allow/deny, numbered, stateless | Rarely changed; replies need ephemeral ports |
| **Systems Manager** | Agent connects **out**; Run Command and Session Manager | No port 22, no keys, IAM-controlled, logged |
| **Timeout vs refused** | Dropped (SG/route) vs "nothing listens" | Exit 28 → rungs 2–3; exit 7 → rung 4 |
| **Cloud ladder** | Instance → reach → firewall → port/process → HTTP → logs | Diagnose before changing anything |

![The cloud troubleshooting ladder](images/0304-cloud-ladder.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `aws ec2 create-key-pair --key-type ed25519 --query KeyMaterial --output text > ~/.ssh/k.pem` | A key pair (save the private key once) |
| `aws ec2 create-security-group` · `authorize-security-group-ingress --port 22 --cidr <ip>/32` | A firewall and its rules |
| `aws ec2 authorize-security-group-ingress --source-group <sg>` | Allow from instances wearing another SG |
| `aws ec2 run-instances --image-id … --instance-type … --user-data file://… --metadata-options HttpTokens=required` | Launch |
| `aws ec2 wait instance-running` · `describe-instances --query '…PublicIpAddress'` | Wait · read facts |
| `aws ec2 stop-instances` · `start-instances` · `terminate-instances` | Lifecycle |
| `aws ec2 modify-instance-attribute --groups <sg>` | Replace a running instance's SGs |
| `aws ssm send-command --document-name AWS-RunShellScript` · `get-command-invocation` | Run a command without SSH |
| `aws ssm describe-instance-information` | Is the agent `Online`? |
| `aws ec2 get-console-output --latest` | Boot log without logging in |
| `cloud-init status` · `/var/log/cloud-init-output.log` (on the server) | Did user data run? |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Port 22 open to `0.0.0.0/0` | Bots try passwords within minutes | Your `/32`, or better: no port 22 (SSM) |
| User data without `#!/bin/bash` | Silently never runs | First line `#!/bin/bash`; check `cloud-init status` |
| Editing user data and rebooting | Still doesn't run (once per instance) | Replace the instance |
| Leaving instances stopped "for later" | Disks and IPs keep costing | Terminate; relaunch from script |
| Launching without `--security-group-ids` | The VPC's default SG | Always pass the SG |
| Private key in `/mnt/c` | `UNPROTECTED PRIVATE KEY FILE` | Keep it in `~/.ssh`, `chmod 400` |
| Restarting before diagnosing | The evidence disappears | Climb the ladder first |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Servers are **cattle**: launch templates, Auto Scaling groups, images built by pipelines; broken ones are replaced.
- Session Manager with logging replaces bastions and SSH keys; IAM tags decide who may connect where.
- Load balancers take public traffic; servers allow port 80 **from the load balancer's SG only**.
- IMDSv2 and EBS encryption are enforced account-wide; CloudTrail records every SG change (lab 0312).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** let AI **write** user data, then let **cloud-init** prove whether it works.

**Try it:** ask an AI tool:

```text
Write EC2 user data for Ubuntu 24.04 that installs nginx and writes an index.html showing the instance ID and Availability
Zone. The instance enforces IMDSv2.
```

**Prove it:** save it as `ai-userdata.sh`, launch a `t3.micro` with it exactly like lab 0303 Step 4 (then terminate it), and check:
the page appears, and `cloud-init status` says `done`.

**What to look for:** AI often fetches metadata **without a token** (IMDSv1 style): with `HttpTokens=required` the page shows empty
values or `401`. Some answers forget the shebang, or use `yum` (Amazon Linux) on Ubuntu.

**Takeaway:** the server's own logs (`cloud-init-output.log`) are the verdict, not the AI's confidence.

> Follow the [AI guidelines](../../ai-guidelines.md).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What do you need to launch an EC2 instance? Walk me through the options.
2. What is user data, when does it run, and how do you debug it?
3. What's the difference between stopping and terminating an instance? What does each cost?
4. What is IMDSv2 and why enforce it?
5. Security group vs network ACL: what are the differences?
6. What does it mean that security groups are stateful?
7. How do you let only web servers reach a database, without using IP addresses?
8. A site on EC2 times out. Another one says connection refused. How do you troubleshoot each?
9. How do you get a shell on an instance without SSH or port 22?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Run commands at launch (user data)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html) · [Use IMDSv2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)
- [Security group rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) · [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 11 — S3: private, encrypted, versioned storage with lifecycle rules, then a public static website and
presigned links for private files.
