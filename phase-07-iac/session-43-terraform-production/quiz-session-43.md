# Quiz — Session 43: Terraform in Production

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What does `mock_provider "aws"` give a `terraform test` run?

- **A.** A free AWS account for the test
- **B.** Faster API calls to AWS
- **C.** A copy of production's state
- **D.** A fake AWS provider, so plans run without credentials, cost or real resources

### Q2 · Apply

Trivy reports `AVD-AWS-0107` on the web servers' security group: port 80 is open to `0.0.0.0/0`. It's a public shop. What do you do?

- **A.** Turn off Trivy for the whole module
- **B.** Accept the risk with a `#trivy:ignore:AVD-AWS-0107` comment above the resource and the reason on the line before, reviewed in the PR
- **C.** Close port 80
- **D.** Lower the scan to `--severity LOW`

### Q3 · Analyse

Ravi changes `cidrsubnet(var.cidr, 8, i)` to `cidrsubnet(var.cidr, 4, i)` in the network module. Which guard rail catches it **before**
anything reaches AWS?

- **A.** `terraform fmt -check`
- **B.** `terraform validate`
- **C.** `terraform test`: an assertion on the subnet CIDRs fails
- **D.** The check block on dev

### Q4 · Recall

Which statement is correct?

- **A.** `validation` checks a variable's value first; a `postcondition` checks a resource once it's created or read; a `check` block only warns
- **B.** A `check` block stops the apply when it fails
- **C.** A `precondition` runs after the apply
- **D.** `validation` can read data sources

### Q5 · Apply

After an apply, Terraform prints `Warning: Check block assertion failed` for `web_server_answers`. What happened to the infrastructure?

- **A.** Terraform rolled the apply back
- **B.** The servers were destroyed
- **C.** The state was locked until you fix it
- **D.** The apply succeeded and everything was kept: you're told the service doesn't answer yet

### Q6 · Recall

How does the GitHub Actions job get AWS credentials in lab 0706?

- **A.** GitHub issues a short-lived OIDC token for the job; AWS trusts GitHub's OIDC provider and the role's trust policy, and returns temporary credentials
- **B.** From `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` repository secrets
- **C.** From your laptop's `~/.aws` folder
- **D.** From the state bucket

### Q7 · Analyse

The apply job has `environment: production`. It fails with `Not authorized to perform sts:AssumeRoleWithWebIdentity`. The apply role
trusts `repo:<you>/ob-infra:ref:refs/heads/main`. Why?

- **A.** The OIDC provider's thumbprint expired
- **B.** The plan role is attached instead
- **C.** A job with an `environment` sends `sub = repo:<you>/ob-infra:environment:production`, which the trust policy doesn't allow
- **D.** Pushes to `main` can't use OIDC

### Q8 · Apply

How is the production apply gated so a human reviews it first?

- **A.** By the state lock
- **B.** The `production` environment has required reviewers, so the apply job waits for an approval
- **C.** By `terraform fmt`
- **D.** By the concurrency group

### Q9 · Recall

The nightly drift job runs `terraform plan -detailed-exitcode`. What does exit code `2` mean?

- **A.** The plan failed
- **B.** Two resources changed
- **C.** The state is locked
- **D.** The plan succeeded and there are changes: reality and code differ

### Q10 · Analyse

Why does lab 0706 use **two** roles, `ob-infra-plan` and `ob-infra-apply`?

- **A.** AWS allows only one session per role
- **B.** Pull requests (code nobody approved yet) only get read-only plan access; write access is only for approved jobs from `main`
- **C.** Plans and applies need different Regions
- **D.** To halve the cost
