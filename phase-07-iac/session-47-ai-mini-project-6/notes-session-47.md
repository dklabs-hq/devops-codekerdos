# Session Notes — Session 47: AI Insight and Mini Project 6

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 7 · Infrastructure as Code | 47 of 47 (7 of 7 in Phase 7) | [0713](0713-ai-terraform-ansible.md) · [0714 🏗️](0714-mini-project-6-terraform-ansible.md) · [Assignment](assignment-phase-7-iac.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

AI writes Terraform and playbooks fast, but **plausible is not correct**: you guard what goes into the prompt, then **prove** every line
with the same tools you use on your own code (validate, plan, Trivy, tests, lint, timings); and in **Mini Project 6** you build the
whole shop from your modules and roles, roll a change out one server at a time, and destroy it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:05 | Quiz 46 recap |
| 0:05–0:15 | 0713 Steps 0–1: the review tools; guard the prompt (`ai-safe.sh`) |
| 0:15–0:30 | 0713 Steps 2–3: break the AI's Terraform draft with tools; the AI's playbook vs a fast one, with timings |
| 0:30–0:40 | 0713 Fix-it: the AI says to turn off host key checking |
| 0:40–1:55 | 🏗️ 0714 Mini Project 6, built live: Terraform (A), pin and ping (B), the `shop_content` role (C), a rolling banner change (D), security proofs (E), Fix-it (F), report and verify (G), **destroy** (H) |
| 1:55–2:00 | The Phase 7 assignment: what's due, the build window, `check.sh` live and `--destroyed` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Reviewing AI-written infrastructure

| What AI often gets wrong | How you catch it |
|---|---|
| Unpinned or invented providers and arguments, removed attributes | `terraform init`, `validate`, the provider docs |
| Static access keys in the provider block | Trivy, `ai-safe.sh`, your eyes: and never paste real ones |
| SSH from `0.0.0.0/0`, public buckets, no IMDSv2, unencrypted disks | Trivy, your module's tests and validations |
| `shell` and `command` everywhere, restarts on every run | `ansible-lint`, a second run with `changed=0`, timings |
| "Turn off host key checking" | Never: compare the console key with the offered key, re-pin |

| Rule | Why |
|---|---|
| **Guard the prompt** | No credentials, state, account IDs, IPs, vault files or full plan output in an online AI tool |
| **Prove, don't trust** | Every suggestion goes through the same gates as your own code |
| **Measure** | "Faster" means a timing before and after, and `changed=0` on reruns |

![Reviewing AI output](images/0713-ai-review.svg)

### Mini Project 6

| Piece | Owner | Remember |
|---|---|---|
| VPC, subnets, servers, security group | Terraform (your modules) | SSH from your `/32`, IMDSv2, encrypted disks |
| Private site bucket and its objects | Terraform (`fileset`, `aws_s3_object`) | A changed file → a changed hash → a new object |
| The servers' role: `ListBucket` on the bucket, `GetObject` on `bucket/*` | Terraform (`extra_policy_json`) | Bucket actions → bucket ARN; object actions → `bucket/*` |
| Packages, nginx config, hardening, the site files on disk | Ansible (your roles + `shop_content`) | Credentials from the instance role through IMDSv2, no keys |
| The connection between them | Tags and outputs | `lab_mp6` group from the `Lab` tag; `-e shop_content_bucket=$(terraform output -raw site_bucket)` |
| A change | Git → `terraform apply` → `ansible-playbook -e rolling_batch=1 --tags content` | The other server keeps serving |

![Mini Project 6](images/0714-mini-project-6.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `./ai-safe.sh <files>` | Refuse a prompt that contains credentials, state, account IDs or IPs |
| `~/codekerdos/labs/0713/ai/tf-ai-check.py main.tf` | List the problems in a Terraform draft against our rules |
| `S=$SECONDS; ansible-playbook …; echo $((SECONDS - S)) s` | Time a run |
| `terraform -chdir=envs/mp6 output -raw site_bucket` | Pass Terraform's output to Ansible |
| `ansible-playbook mp6.yml -e rolling_batch=1 --tags content` | Roll out content one server at a time |
| `aws resourcegroupstaggingapi get-resources --tag-filters Key=Lab,Values=mp6` | What's left after destroy |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Pasting a plan, state or `.env` into an AI chat | Account IDs, IPs, ARNs and secrets leave your control | Summaries with `grep`, redacted with `sed`; `ai-safe.sh` |
| Accepting an AI draft because `validate` passed | Insecure, but valid, infrastructure | Trivy, tests, a plan you read line by line |
| `GetObject` on the bucket ARN | `AccessDenied` on every download | `arn:aws:s3:::bucket/*` |
| Keys on the servers to read S3 | A key on every disk and every backup | An instance profile |
| Forgetting `destroy` after the project | Servers and public IPs bill by the hour | Part H, and the tag search that prints `0` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Put AI suggestions through the same pull request, pipeline and reviewers as human code: the pipeline doesn't care who wrote it.
- Organisation-approved AI tools with data-retention controls; a written rule on what may be pasted.
- For the shop itself: a load balancer with HTTPS in front, servers in private subnets, an Auto Scaling group built from an image, the
  site on S3 + CloudFront, and Ansible (or image baking) for what's left.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: This Whole Session

The AI part **is** lab 0713. One more exercise for home: ask your AI to "improve" your `modules/web-server` (paste only its
`variables.tf` and `main.tf`, which contain no values), then run `terraform test`, Trivy and a dev plan on the result. Keep only what
the tools prove better, and write one line per change in your commit message.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. How do you use AI for infrastructure code safely? What do you never paste, and how do you check what it gives you?
2. Terraform built the servers; how does Ansible know which servers to configure?
3. How do servers read from S3 without access keys? What does the policy look like?
4. Walk through a content change from Git to production with no downtime.
5. Why `bucket/*` for `GetObject` but the bucket ARN for `ListBucket`?
6. How do you prove an environment is completely gone after `destroy`?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Terraform: `fileset`](https://developer.hashicorp.com/terraform/language/functions/fileset) · [`aws_s3_object`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_object) · [IAM roles for EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html)
- [`amazon.aws.s3_object`](https://docs.ansible.com/ansible/latest/collections/amazon/aws/s3_object_module.html) · [Rolling updates with `serial`](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_strategies.html#setting-the-batch-size-with-serial)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** the [Phase 7 assignment](assignment-phase-7-iac.md) for Kirana Express, then **Phase 8**.
