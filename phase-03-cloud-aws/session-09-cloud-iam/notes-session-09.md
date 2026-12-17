# Session Notes — Session 9: Cloud Basics, a Secure Account and IAM

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 9 of 18 (1 of 10 in Phase 3) | [0301](0301-secure-aws-account.md) · [0302](0302-iam-least-privilege.md) · [AWS cheat sheet](cheatsheet-aws.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Before building anything on AWS you lock the root user, work as a named IAM user with MFA, give the CLI short-lived
credentials with `aws login`, watch your credits with budgets, and grant every person and program **exactly** the
permissions they need, proven with the policy simulator.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | What the cloud is: Regions, AZs, shared responsibility, the Free plan and credits |
| 0:10–1:05 | Lab [0301](0301-secure-aws-account.md): root MFA, `ob-admin`, AWS CLI + `aws login`, budgets, the broken-config Fix-it |
| 1:05–1:55 | Lab [0302](0302-iam-least-privilege.md): policies, groups, the simulator, explicit deny, roles, the `ListBucket` Fix-it |
| 1:55–2:00 | Wrap-up; the [quiz](quiz-session-09.md) is homework |

> 🚀 Stretch steps, any unfinished Fix-it and the quiz are **homework**. Submit both `verify-result.txt` files before
> Session 10. Arrive at Session 10 able to run `aws sts get-caller-identity` without help.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### The cloud and your account

| Concept | What it means | Remember |
|---|---|---|
| **Region / AZ** | A geographic area / separate data centres inside it | We use `ap-south-1` (Mumbai): `1a`, `1b`, `1c` |
| **Shared responsibility** | AWS secures the cloud; you secure what's in it | Users, data, SG rules, patches on your servers are **yours** |
| **Free plan** | US$100 (+100) credits, 6 months, can't be charged | Credits pay for usage; clean up after every lab |
| **Root user** | The sign-up email; can do everything | MFA, no access keys, kept in the safe |
| **IAM user** | A named identity with chosen permissions | `ob-admin` with MFA for daily work |
| **`aws login`** | Console sign-in → short-lived CLI credentials (CLI ≥ 2.32) | **No access keys on laptops** |
| **Budget** | An email when spend (or credit use) passes a threshold | `IncludeCredit: false` to watch credits on the Free plan |

![Day one on AWS](images/0301-account-day-one.svg)

### IAM

| Concept | What it means | Remember |
|---|---|---|
| **Policy statement** | Effect + Action + Resource (+ Condition) | JSON; ARNs identify resources |
| **Evaluation** | Default deny → explicit Deny wins → else need an Allow | One Deny beats every Allow |
| **Group** | Users sharing policies | Permissions go to groups, never to one person |
| **Role** | No password or keys; assumed for temporary credentials | Trust policy (who) + permissions (what) |
| **Instance profile** | How an EC2 server gets a role | Programs on servers never use keys |
| **Policy simulator** | `simulate-principal-policy` | Prove access without signing in as the user |
| **Bucket vs object ARN** | `arn:aws:s3:::b` vs `arn:aws:s3:::b/*` | `ListBucket` → bucket; `GetObject` → objects |

![IAM policy evaluation](images/0302-iam-evaluation.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `aws configure set region ap-south-1` | Default Region in `~/.aws/config` |
| `aws login --remote` · `aws logout` | Sign the CLI in with your console login · end the session |
| `aws sts get-caller-identity` | Who am I? (account, Arn) |
| `aws iam get-account-summary` | `AccountMFAEnabled`, `AccountAccessKeysPresent`, counts |
| `aws freetier get-account-plan-state --region us-east-1` | Plan, credits left, expiry |
| `aws budgets create-budget --account-id … --budget file://… --notifications-with-subscribers …` | A budget with email alerts |
| `aws iam create-policy` · `create-policy-version --set-as-default` | A managed policy · a new version of it |
| `aws iam create-group` · `attach-group-policy` · `add-user-to-group` | Group-based permissions |
| `aws iam simulate-principal-policy --policy-source-arn … --action-names … --resource-arns …` | Test what an identity may do |
| `aws iam create-role --assume-role-policy-document …` · `create-instance-profile` | Roles for services |
| `aws sts assume-role --role-arn … --role-session-name …` | Temporary credentials for a role |
| `--query '…' --output text` | Pick fields from the JSON answer (JMESPath) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Daily work as root | One leaked password = the whole account | `ob-admin` with MFA; root in the safe |
| Creating access keys "just for the CLI" | Keys leak from laptops, Git, screenshots | `aws login`; roles for programs |
| Budget without `IncludeCredit: false` on the Free plan | Never fires: the bill after credits is always $0 | Count usage before credits |
| `s3:ListBucket` on `bucket/*` | `AccessDenied` when listing | Bucket ARN + `s3:prefix` condition |
| Attaching policies to one user | Nobody knows who has what; leavers keep access | Groups (or Identity Center permission sets) |
| `AWS_PROFILE` left in `~/.bashrc` | "profile could not be found" everywhere | `unset AWS_PROFILE`; remove the line |
| `"Resource": "*"` because it's easier | Far more access than needed | Name the resources; simulate |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Companies use **AWS Organizations** (one account per environment) and **IAM Identity Center** (single sign-on with groups) instead of
  IAM users; root users of member accounts are locked away entirely.
- Policies are code (Terraform, Phase 7), reviewed in pull requests and validated by IAM Access Analyzer before they ship.
- CI/CD systems assume roles through OIDC (Phase 5): no stored keys anywhere.
- Unused permissions are found with *last accessed* data and removed on a schedule.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** let AI **explain** an IAM policy, then let the **simulator** decide whether it's right.

**Try it:** paste the teammate's draft `policies/ob-assets-read.json` from lab 0302 (bucket names are fine; never paste account IDs
with keys, or real secrets) with this prompt:

```text
Explain this AWS IAM policy line by line. Can a user with only this policy list the objects in the images/ folder
(aws s3 ls s3://<bucket>/images/)? Answer yes or no, and why.
```

**Prove it:** run the Fix-it's `simulate-principal-policy` with `s3:ListBucket` and `s3:prefix=images/`. The simulator's
`implicitDeny` is the ground truth.

**What to look for:** AI often answers "yes, `s3:ListBucket` is in the Action list" and misses that the **Resource** is an object ARN.
Explaining policies is AI's strength; deciding them is the simulator's job.

**Takeaway:** in security, "the AI says it's fine" is never evidence. A tool that evaluates the real policy is.

> Follow the [AI guidelines](../../ai-guidelines.md).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What is the shared responsibility model? Give two things AWS secures and two things you secure.
2. Why shouldn't you use the root user? What are the first things you do in a new account?
3. How do you give the AWS CLI access without long-lived access keys?
4. Explain IAM policy evaluation. What happens when one policy allows an action and another denies it?
5. What's the difference between an IAM user, a group and a role?
6. What are a role's trust policy and permissions policy?
7. How does an application on EC2 get AWS credentials safely?
8. Why does `s3:ListBucket` need a different `Resource` than `s3:GetObject`?
9. How do you check what a user can do without signing in as them?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [AWS Free Tier](https://aws.amazon.com/free/) · [Root user best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html)
- [Login with console credentials](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html) · [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 10 — EC2 and security groups: launch the Orbit Bazaar web server from script, then close port 22 for
good and climb the cloud "site is down" ladder.
