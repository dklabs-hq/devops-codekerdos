# 🏗️ Infrastructure as Code (Phase 7, Weeks 19–21)

> **Version 1.0-rc · December 2026.** Environment: **WSL2** on the learner's laptop with Terraform, Trivy, Ansible and the AWS and
> GitHub CLIs; real **AWS** resources in `ap-south-1`, created and destroyed in every lab. Becomes **1.0** after the first batch has run
> every session.

Learners stop clicking and start declaring. Terraform builds Orbit Bazaar's AWS infrastructure from code (S3, IAM, a VPC, EC2) with
remote state and locking, their own modules, separate environments, tests, a security scan and a GitHub Actions pipeline that uses OIDC
instead of keys. Ansible then configures the servers Terraform built: inventories from AWS tags, idempotent playbooks, roles, Vault.
Packer bakes those roles into golden AMIs that a pipeline builds, releases by ID and Terraform rolls out; secrets come from AWS Secrets
Manager and Parameter Store without ever entering Git or Terraform state; and Molecule tests every role in CI.
Every lab is a ticket from **Orbit Bazaar**; the phase ends with **Mini Project 6** (the shop built by Terraform and configured by
Ansible, then destroyed) and an assignment for the client **Kirana Express** on real AWS, applied, checked and destroyed.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗺️ The Sessions

| # | Session | Time | Labs and deliverables |
|---|---|---|---|
| 41 | [Terraform fundamentals](session-41-terraform-fundamentals/notes-session-41.md) | 2 h | [0701](session-41-terraform-fundamentals/0701-first-infrastructure-as-code.md) · [0702](session-41-terraform-fundamentals/0702-state-in-production.md) · [Terraform & Ansible cheat sheet](session-41-terraform-fundamentals/cheatsheet-terraform-ansible.md) |
| 42 | [Modules and environments](session-42-terraform-modules/notes-session-42.md) | 2 h | [0703](session-42-terraform-modules/0703-modules-vpc-ec2.md) · [0704](session-42-terraform-modules/0704-environments-workspaces.md) |
| 43 | [Terraform in production](session-43-terraform-production/notes-session-43.md) | 2 h | [0705](session-43-terraform-production/0705-guardrails-tests.md) · [0706](session-43-terraform-production/0706-pipeline-oidc.md) |
| 44 | [Ansible](session-44-ansible/notes-session-44.md) | 2 h | [0707](session-44-ansible/0707-ansible-basics.md) · [0708](session-44-ansible/0708-ansible-roles.md) |
| 45 | [Golden images](session-45-golden-images/notes-session-45.md) | 2 h | [0709](session-45-golden-images/0709-golden-image-packer.md) · [0710](session-45-golden-images/0710-image-pipeline.md) |
| 46 | [Secrets and role tests](session-46-secrets-testing/notes-session-46.md) | 2 h | [0711](session-46-secrets-testing/0711-secrets-manager-ssm.md) · [0712](session-46-secrets-testing/0712-molecule-role-tests.md) |
| 47 | [🤖 AI Insight + Mini Project 6](session-47-ai-mini-project-6/notes-session-47.md) | 2 h | [0713](session-47-ai-mini-project-6/0713-ai-terraform-ansible.md) · 🏗️ [0714 — Terraform builds it, Ansible configures it](session-47-ai-mini-project-6/0714-mini-project-6-terraform-ansible.md) · 📝 [Assignment Phase 7](session-47-ai-mini-project-6/assignment-phase-7-iac.md) |

Every session folder also has `notes-session-NN.md` and `quiz-session-NN.md` (10 questions, 15 minutes). Each session is **2 hours**:
two compact core labs (or one AI lab and the mini project, built live); stretch steps and the assignment are homework.

| Lab | What learners build | Fix-it |
|---|---|---|
| 0701 | Verified Terraform install, pins and lock file; an S3 bucket and an IAM role; plan symbols | A rename that would delete the bucket → `moved` |
| 0702 | The state bucket (bootstrap), S3 backend with locking, `import`, drift, state commands | A stale lock → `force-unlock` |
| 0703 | `modules/network` and `modules/web-server`; two hardened servers in two AZs | `count` removes the wrong server → `for_each` + `moved` |
| 0704 | `envs/dev` and `envs/prod` from the same modules; workspaces | prod's backend key copied from dev |
| 0705 | fmt, validate, `terraform test` with mocks, Trivy triage, conditions, a check block | A one-character refactor only tests catch |
| 0706 | GitHub OIDC roles; PR plan, approved apply, nightly drift issue | `AssumeRoleWithWebIdentity` denied: the `sub` claim |
| 0707 | Ansible with pinned host keys, static then `aws_ec2` inventory, a playbook with handlers | `shell >>` breaks nginx on the second run |
| 0708 | Roles, `group_vars`, Vault, tags, `ansible-lint`; hardening and rolling runs (stretch) | Role `vars/` beats `group_vars` |
| 0709 | Packer installed verified; a golden AMI from the hardening and nginx roles (IMDSv2, encrypted, expiring, no secrets); a server launched from it in seconds | A fixed `ami_name`: "is used by an existing AMI" |
| 0710 | The image pipeline: OIDC build role, approved builds on `main` and monthly, release by SSM parameter, retention; a rolling replacement with `replace_triggered_by` | `UnauthorizedOperation` decoded: `ec2:CreateTags` |
| 0711 | Secrets Manager and Parameter Store from Terraform (ephemeral, write-only, nothing in state); Ansible lookups with `no_log`; a server reading only its own secret; rotation | The secret ARN's random suffix → `AccessDenied` |
| 0712 | Molecule with Docker: converge, idempotence, verify; a test-first role change; ansible-lint and Molecule in CI | A reload task breaks idempotence |
| 0713 | Guarded prompts; an AI Terraform draft broken with tools; an AI playbook timed and fixed | The AI says to turn off host key checking |
| 0714 | 🏗️ Mini Project 6: VPC, servers, private site bucket, IAM; roles; a rolling change; destroy | `GetObject` on the bucket ARN |

> 🤖 **AI in every session.** Each session's notes end with an **AI Insight** (explain a plan, draft validations, triage scanner
> findings, explain an Ansible failure), and Session 47 is about reviewing AI-written Terraform and playbooks with tools. Rules: the
> program's [**AI guidelines**](../ai-guidelines.md). Never paste state, plans, credentials, account IDs, IPs or vault files into an AI
> tool; lab 0713's `ai-safe.sh` refuses them.

> **Syllabus fit:** Terraform providers, resources, modules, workspaces S41–S42 · provision AWS infra (VPC, EC2, S3, IAM) S41–S42, S47 ·
> Ansible playbooks, roles, configuration management S44, S46–S47 · AI Insight: generate Terraform and optimise playbooks with AI S47 ·
> advanced Terraform for production (remote state and locking, import, drift, `moved`/`removed`, tests, scanning, conditions and checks,
> OIDC pipelines, ephemeral values and write-only secrets, `replace_triggered_by`) S41, S43, S45–S46 · golden images with Packer built in
> CI S45 · secrets from AWS and Molecule role tests S46 · Mini Project 6: AWS infrastructure + Nginx configured by Ansible S47.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ☁️ What Runs on AWS, and What It Costs

| Part | Choice |
|---|---|
| Region | `ap-south-1` (Mumbai) |
| State | One private, versioned, encrypted bucket `ob-tfstate-<account>-ap-south-1` with a TLS-only policy and `prevent_destroy`, created in lab 0702 and kept until the end of the phase; S3 locking (`use_lockfile = true`) |
| Servers | t3.micro, Ubuntu 24.04 (AMI from Canonical's SSM parameter), IMDSv2 required, encrypted gp3, `cpu_credits = standard`, SSH from **your IP as a /32** only |
| Credentials | **No access keys**: `tf-env.sh` turns your SSO sign-in into temporary credentials (`aws configure export-credentials`); the pipeline uses **GitHub OIDC** roles; servers use **instance roles** |
| Pipeline | GitHub Actions on your public `ob-infra` repository; apply only after approval in the `production` environment |

Each lab costs **under ₹5** (a bucket, or one or two t3.micro servers for under an hour) and **destroys what it created** in its
Cleanup. Labs 0709–0710 add two image builds (about 10 minutes of t3.micro each) and a few snapshots until 0710's cleanup deregisters
them and disables the monthly build; lab 0711's secret costs US$0.40 a month, billed by the hour, and is deleted at the end. Mini Project 6 runs two servers for about 90 minutes (about ₹4); the assignment's build window about 2–3 hours (about ₹10).
The state bucket costs a few paise a month. The assignment's Cleanup removes it and the OIDC roles at the end of the phase.

> ⚠️ **AWS rules (unchanged from Phase 3):** card and phone verified, root MFA, a budget alert, no access keys anywhere, clean up after
> every lab. If a key leaks: deactivate it in IAM and tell the trainer.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 How Every Lab Works

| Part | What it is |
|---|---|
| 🏁 **Start here** | One block that checks the tools and `tf-env.sh`, updates `ob-infra` and prepares the lab folder; safe to run again |
| 🎫 **Ticket** | A short request from an Orbit Bazaar team: why this lab matters |
| ⭐ **Core steps** | Finished in class, each with a ✅ *checkpoint* showing the **expected output** (plan counts, outputs, `changed=0`) |
| 🚀 **Stretch steps** | For fast finishers, or homework |
| 🧪 **Fix-it** | A small, real incident; learners record **Symptom / Cause / Fix** in `incident.md` |
| 🏢 **In production** | How real teams do it |
| 🔎 **`verify.sh`** | Checks the learner's **real** state, AWS account, servers and GitHub repository: ✅/❌, a score and a **proof code** |
| 🧹 **Cleanup** | `terraform destroy` (and a check that nothing is left); the state bucket stays |

**Pass mark:** 70 % of the core points. **Lab folders:** `~/codekerdos/labs/<lab number>`. All infrastructure code lives in one public
repository, **`ob-infra`** (created by lab 0701, cloned to `~/codekerdos/labs/ob-infra`):

```text
ob-infra/
├── bootstrap/            state bucket, OIDC provider, plan and apply roles (0702, 0706)
├── labs/0701  labs/0702  the first configurations
├── modules/network       VPC, subnets, routes, tests (0703, 0705)
├── modules/web-server    security group, IAM role, servers, tests (0703, 0705)
├── packer/               golden web image: web.pkr.hcl, golden.yml (0709–0710)
├── stacks/…              short-lived stacks for single labs (stacks/golden 0709–0710, stacks/secrets 0711)
├── envs/dev  envs/prod   environments (0704–0706) · envs/mp6 (0714)
├── ansible/              ansible.cfg, aws_ec2 inventory, playbooks, group_vars, roles + Molecule scenarios (0707–0714)
└── .github/workflows/    terraform.yml (0706) · packer.yml (0710) · ansible.yml (0712)
```

The assignment uses a second repository, **`kirana-iac`**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📁 Layout

```text
phase-07-iac/
├── README.md
├── session-41-terraform-fundamentals/ … session-47-ai-mini-project-6/   notes, quiz, labs, cheat sheet, images/
└── answer-keys/             TRAINERS ONLY: quiz keys, Mini Project 6 key, assignment key
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📮 Submissions and the Proof Code

Learners submit `verify-result.txt`, `incident.md` and any file the lab lists. The proof code on the last line is a fingerprint of the
result above it:

```bash
head -n -1 verify-result.txt | sha256sum | cut -c1-12   # must equal the proof code
```

Never accept `terraform.tfstate` files, `tfplan` files, `.terraform/` folders, AWS credentials, private keys (`~/.ssh/ob-iac`), the vault
password (`~/.ansible/ob-vault-pass`), the plain status token, any Secrets Manager or Parameter Store value, `/etc/orbit/shop.env`,
Packer's `manifest.json` together with account details, or `secrets/` or `backups/` folders in submissions.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔐 Supply Chain

HashiCorp reported a compromise of its build infrastructure in December 2026 (bulletin HCSEC-2026-64) and confirmed the released
Terraform binaries and HashiCorp providers authentic. The labs follow its advice and good practice anyway: Terraform and Packer are installed from
`releases.hashicorp.com` with its **SHA256SUMS verified against HashiCorp's PGP signature** (key fingerprint
`C874 011F 0AB4 0511 0D02 1055 3436 5D94 72D7 468F`), providers are pinned and the **lock file is committed**, Trivy is checksum-verified,
and every credential is short-lived.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Versions Used (December 2026)

| Tool | Version |
|---|---|
| Terraform | 1.17.3 (signature-verified zip from `releases.hashicorp.com`) |
| Packer | 1.16.3 (signature-verified, same key) · plugins `amazon` 1.8.4, `ansible` 1.1.6 (pinned exactly) |
| AWS provider · http provider · random provider | `~> 6.75.0` (6.75.0) · `~> 3.6.0` · `~> 3.9.1` (ephemeral `random_password`) |
| Trivy | 0.75.0 (checksum-verified release) |
| Ansible | community package 14.7.0 (ansible-core 2.21.7, amazon.aws 11.5.1) in pipx, with boto3 1.45.9 · ansible-lint 26.11.1 · Molecule 26.12.0 with molecule-plugins[docker] 26.11.0 |
| GitHub Actions | `actions/checkout@v6`, `hashicorp/setup-terraform@v4`, `hashicorp/setup-packer@v3.4.0`, `aws-actions/configure-aws-credentials@v6`, `actions/setup-python@v6`, `actions/upload-artifact@v7` |
| Servers | Ubuntu 24.04 LTS (noble), t3.micro, nginx from Ubuntu's archive |

> **Why Ansible 14.7.0 and not 15?** Ansible 15 (ansible-core 2.22) needs Python 3.13. Ubuntu 24.04, the Packer build instance and
> GitHub's `ubuntu-24.04` runners have Python 3.12, so the labs pin the newest Ansible that runs there: 14.7.0 (ansible-core 2.21.7).

Pin new versions deliberately: update them here and in the labs, run the affected labs end to end, then release.
