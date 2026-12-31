# Quiz — Session 47: AI Insight and Mini Project 6

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Which of these is safe to paste into an online AI assistant?

- **A.** Your `terraform.tfstate`, so it understands what exists
- **B.** A module's `variables.tf` and `main.tf`, with no values, IPs, account IDs or credentials in them
- **C.** The output of `aws configure export-credentials`
- **D.** Your `group_vars/role_web/vault.yml` and the vault password

### Q2 · Apply

An AI draft has `access_key = "AKIA…"` and `secret_key = "…"` in the provider block, with real-looking values. What do you do?

- **A.** Keep them: they make the code work on any machine
- **B.** Move them to `terraform.tfvars` and commit that
- **C.** Replace them with your own keys
- **D.** Remove them: credentials come from temporary environment variables (`tf-env.sh`); if a real key ever appears, deactivate it in IAM and tell the trainer

### Q3 · Analyse

The AI's Terraform passes `terraform validate`. Is it ready to apply?

- **A.** Yes: validate checks security too
- **B.** Yes, if the plan has no errors
- **C.** No: validate only checks syntax, types and references; it still needs Trivy, tests and a careful read of the plan (open ports, public buckets, IMDSv2, encryption)
- **D.** No: AI code can never be used

### Q4 · Recall

Ansible stops with `REMOTE HOST IDENTIFICATION HAS CHANGED` and the AI suggests `host_key_checking = False`. What's right?

- **A.** Refuse: compare the key the server offers with the key in its EC2 console output; re-pin only if they match (and investigate if not)
- **B.** Do it, but only for this run
- **C.** Delete `known_hosts`
- **D.** Use `StrictHostKeyChecking=accept-new`

### Q5 · Apply

The AI's playbook takes about 40 seconds and reports changes on every run. Which change makes it both faster and idempotent?

- **A.** Add `ignore_errors: true`
- **B.** One `apt` task with a package list and `cache_valid_time`, `copy`/`template` instead of `shell: echo >`, and a handler instead of a restart task
- **C.** Run it with `-vvv`
- **D.** Increase `forks`

### Q6 · Recall

In Mini Project 6, how do the servers download the site from the private bucket?

- **A.** With an access key that Ansible copies to `~/.aws/credentials`
- **B.** The bucket is public
- **C.** With the instance role: boto3 on the server gets temporary credentials through IMDSv2
- **D.** Through your laptop

### Q7 · Analyse

After Ravi's "tidy-up", listing the site bucket works, but every download fails with `AccessDenied`. The policy grants `s3:GetObject`
on `arn:aws:s3:::ob-mp6-site-<account>`. Why?

- **A.** IMDSv2 blocks downloads
- **B.** `GetObject` needs `ListBucket` on `*`
- **C.** The bucket's versioning hides the objects
- **D.** Object actions apply to object ARNs (`arn:aws:s3:::ob-mp6-site-<account>/*`); the bucket ARN matches no object

### Q8 · Apply

Marketing changes the banner in `envs/mp6/site/products.json`. What rolls it out with no downtime?

- **A.** Commit, `terraform apply` (the S3 object is updated), then `ansible-playbook mp6.yml -e rolling_batch=1 --tags content`
- **B.** SSH into each server and edit the file
- **C.** `terraform destroy` and `apply`
- **D.** Upload the file in the S3 console, then reboot the servers

### Q9 · Recall

In Mini Project 6, which split is right?

- **A.** Ansible creates the VPC; Terraform installs nginx
- **B.** Terraform owns the VPC, servers, bucket and IAM; Ansible owns packages, nginx config, hardening and the files on the servers
- **C.** Terraform does everything with `user_data`
- **D.** Ansible does everything with the `amazon.aws` modules

### Q10 · Analyse

Why does Mini Project 6 end with `terraform destroy`, while the state bucket stays until the end of the phase?

- **A.** The state bucket can't be deleted
- **B.** Destroying is optional
- **C.** Terraform requires the bucket for a month
- **D.** Servers and public IPs bill by the hour; the state bucket costs almost nothing and the assignment still needs it
