# Session Notes — Session 15: A Production Docker Host on EC2

| Level | Session | Lab | Read time |
|---|---|---|---|
| 3 · Advanced | 15 · Production Host on EC2 | [Lab 0028](0028-production-host-ec2.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Build the host from code, not by hand: **user data** installs Docker, an **instance role** replaces keys, **Session Manager** replaces SSH, secrets come from **Parameter Store**, and `deploy.sh` deploys only **signed digests** — and rolls back in one command.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **User data** | Script that runs once at first boot | Reproducible hosts: install Docker, daemon.json, folders |
| **Instance profile / role** | Gives the EC2 instance short-lived AWS credentials | No access keys on servers |
| **IMDSv2, hop limit 1** | Token-based metadata service, unreachable from containers | Stops containers stealing the role |
| **Security group with no inbound rules** | Nothing can connect in | Access through SSM Session Manager |
| **SSM Session Manager / Run Command** | Shell and remote commands over the SSM agent, audited in CloudTrail | No SSH keys, no port 22 |
| **Parameter Store SecureString** | Encrypted secrets fetched at deploy time | Written to 600 files for `*_FILE` |
| **`daemon.json`** | Engine defaults: log rotation, live-restore | Safe defaults for every container |
| **Release bundle** | compose files + release manifest of digests in S3 | Same bundle → same deployment |
| **Trust anchor** | `cosign.pub` on the host; deploy refuses unsigned digests | Supply chain enforced at the server |
| **Reboot survival & rollback** | `restart: unless-stopped`, Docker enabled; previous release kept | `deploy.sh <previous>` |

![EC2 host with role, SSM, Parameter Store, S3 release bundle and ECR, and the deploy flow](images/lab-08-01-production-host.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `aws ec2 run-instances … --iam-instance-profile Name=ob-host --metadata-options HttpTokens=required,HttpPutResponseHopLimit=1 --user-data file://user-data.sh` | Launch a reproducible host |
| `aws ssm start-session --target $IID` | Shell without SSH |
| `aws ssm send-command --document-name AWS-RunShellScript --instance-ids $IID --parameters commands='…'` | Run a command remotely |
| `aws ssm put-parameter --name /orbit-bazaar/prod/db_password --type SecureString --value …` | Store a secret |
| `aws ssm get-parameter --name … --with-decryption --query Parameter.Value --output text` | Read it on the host |
| `cat /etc/docker/daemon.json` | Log rotation and live-restore defaults |
| `sudo /opt/orbit-bazaar/bin/deploy.sh 1.3.0` | Verify signatures and deploy a release |
| `sudo reboot  →  docker ps` | Prove the stack survives a reboot |
| `sudo /opt/orbit-bazaar/bin/deploy.sh 1.3.0   # after 1.3.1` | Roll back |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes to Avoid

- Opening port 22 to the world and copying SSH keys around.
- Putting AWS access keys on the server instead of using an instance role.
- IMDS hop limit 2 — containers can then read the instance's credentials.
- Hand-configuring a server nobody can rebuild.
- No log rotation: the disk fills with JSON logs.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Golden AMIs or user data under version control; replace hosts rather than patch them by hand.
- Private subnets, ALB in front, SSM for access, CloudTrail for audit.
- Deploys only by signed digest; keep N previous releases for instant rollback.

━━━━━━━━━━━━━━━━━━━━━━━━━━


## 🤖 AI Insight (10 min)

**Goal:** least privilege for AI-written IAM policies and user data.

**Try it:** ask: *"Write an IAM policy for an EC2 instance that pulls images from ECR and reads one SSM
parameter."*

**Prove it:**

```bash
aws accessanalyzer validate-policy --policy-type IDENTITY_POLICY --policy-document file://policy.json
```

Compare the actions and resources with today's instance profile.

**What to look for:** `"Resource": "*"` where a specific ARN works, `ssm:*` or `ecr:*`, permission to **push**
images from a server that only pulls, and long-lived access keys in user data.

**Takeaway:** every `*` in a policy needs a reason. Usually there isn't one.

> Follow the [AI guidelines](../../../../ai-guidelines.md): never paste secrets, `.env` files or full `docker inspect` output into an online AI tool.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Interview Questions

Answer out loud first, then open the model answer.

<details>
<summary><b>1. How do you give an EC2 server access to ECR and S3 without keys?</b></summary>

Attach an IAM role through an instance profile with least-privilege policies; the SDK/CLI fetch short-lived credentials from IMDS.

</details>

<details>
<summary><b>2. Why set the IMDS hop limit to 1?</b></summary>

So containers (one extra network hop) cannot reach the metadata service and steal the instance role's credentials.

</details>

<details>
<summary><b>3. How do you access a server with no inbound ports?</b></summary>

AWS Systems Manager Session Manager — the agent connects outbound; access is IAM-controlled and logged.

</details>

<details>
<summary><b>4. What makes a deployment reproducible?</b></summary>

A versioned bundle (compose files + manifest of image digests), secrets fetched from a store, and a script that applies it the same way every time.

</details>

<details>
<summary><b>5. How does your host refuse untrusted images?</b></summary>

The deploy script verifies each digest with Cosign against a public key on the host before `docker compose up`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Go Deeper

- [EC2 user data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)
- [Use IMDSv2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)
- [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Docker daemon configuration](https://docs.docker.com/engine/daemon/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** take the [session quiz](quiz-session-15.md) · revise with the [Sessions 15–16 cheat sheet](cheatsheet-sessions-15-16.md)
