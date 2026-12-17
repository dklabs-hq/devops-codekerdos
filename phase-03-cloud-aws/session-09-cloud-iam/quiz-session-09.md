# Quiz — Session 9: Cloud Basics, a Secure Account and IAM

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Under the shared responsibility model, which of these is **your** responsibility, not AWS's?

- **A.** The physical security of the data centres
- **B.** Replacing failed hard drives in AWS's servers
- **C.** The security group rules and IAM users in your account
- **D.** The hypervisor that runs your EC2 instances

### Q2 · Recall

What is the recommended way to give the AWS CLI on your laptop access to your account?

- **A.** Create an access key for the root user and store it in `~/.aws/credentials`
- **B.** `aws login`, which turns your console sign-in into short-lived credentials
- **C.** Create an access key for `ob-admin` and paste it into your `.bashrc`
- **D.** Share a teammate's access key

### Q3 · Apply

You're on the Free plan. A budget of US$5 with default settings never sends an email, even though you've used US$4.50 of
credits this month. Why?

- **A.** Budgets only work on the Paid plan
- **B.** Budget emails need an SNS topic
- **C.** Budgets update only once a year
- **D.** By default budgets include credits, so the cost after credits is $0; set `IncludeCredit: false` to watch credit use

### Q4 · Analyse

`aws sts get-caller-identity` fails with `The config profile (prod) could not be found`. Nothing changed in AWS. What's the
most likely cause?

- **A.** The `AWS_PROFILE` environment variable is set to `prod`, but your config has no `prod` profile
- **B.** Your IAM user was deleted
- **C.** The Region is down
- **D.** Your MFA device expired

### Q5 · Recall

In IAM policy evaluation, what happens when one attached policy **allows** `s3:DeleteObject` and another **denies** it?

- **A.** The request is allowed: the first policy wins
- **B.** The request is allowed: allows always win
- **C.** The request is denied: an explicit Deny always wins
- **D.** AWS asks the administrator

### Q6 · Apply

Priya's policy allows `s3:ListBucket` and `s3:GetObject` on `arn:aws:s3:::ob-assets/images/*`. She can download
`images/shoe.svg` but `aws s3 ls s3://ob-assets/images/` gives AccessDenied. What fixes the listing?

- **A.** Add `s3:*` on `*`
- **B.** Allow `s3:ListBucket` on `arn:aws:s3:::ob-assets` (the bucket ARN), with an `s3:prefix` condition for `images/`
- **C.** Attach the policy to a group instead of the user
- **D.** Enable MFA for Priya

### Q7 · Recall

What does a role's **trust policy** define?

- **A.** Who (which principal) is allowed to assume the role
- **B.** Which actions the role may perform
- **C.** How long the role exists
- **D.** Which Region the role works in

### Q8 · Analyse

An application on an EC2 instance needs to read one S3 bucket. What's the right way to give it access?

- **A.** Put an IAM user's access key in the application's config file
- **B.** Hard-code the root user's password
- **C.** Make the bucket public
- **D.** Attach an IAM role with a policy for that bucket through an instance profile; the app gets temporary credentials automatically

### Q9 · Apply

How do you prove what `ob-dev-priya` can do **without** signing in as her?

- **A.** Ask her to try every command
- **B.** Read the policy and guess
- **C.** `aws iam simulate-principal-policy` with her ARN, the actions and the resources
- **D.** `aws sts get-caller-identity`

### Q10 · Analyse

Security wants a guarantee that nobody in the Developers group can ever delete product images, **even if** someone later attaches
`AmazonS3FullAccess` to a developer by mistake. What do you add?

- **A.** An explicit **Deny** on `s3:DeleteObject` for the images, attached to the group
- **B.** Nothing: `AmazonS3FullAccess` doesn't include deletes
- **C.** A budget alert
- **D.** An Allow statement for `s3:GetObject` only

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
