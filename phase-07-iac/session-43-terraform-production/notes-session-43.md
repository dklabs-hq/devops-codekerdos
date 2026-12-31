# Session Notes — Session 43: Terraform in Production

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 7 · Infrastructure as Code | 43 of 47 (3 of 7 in Phase 7) | [0705](0705-guardrails-tests.md) · [0706](0706-pipeline-oidc.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Production Terraform has **guard rails** at every stage (formatting, validation, **unit tests with mocked providers**, a **security
scan** with recorded decisions, conditions, and **check blocks** that test the running service), and changes go through a **pipeline**:
a plan on every pull request, an **approved** apply from `main`, a nightly **drift** check, all with **OIDC** credentials and no keys.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Quiz 42 recap; "it passed `validate`" is not "it's correct": the layers of guard rails |
| 0:10–0:35 | 0705 Steps 0–3: Trivy installed and verified, fmt and validate, module tests, scan and triage |
| 0:35–0:45 | 0705 Step 4: validation stops bad input; a check block on dev |
| 0:45–0:55 | 0705 Fix-it: a one-character refactor that only the tests catch |
| 0:55–1:15 | 0706 Steps 1–2: the OIDC provider and two roles; variables, a secret, a protected environment |
| 1:15–1:40 | 0706 Steps 3–5: the first approved apply, a change through a pull request, the drift check |
| 1:40–1:52 | 0706 Fix-it: `Not authorized to perform sts:AssumeRoleWithWebIdentity` |
| 1:52–2:00 | Both `verify.sh`; destroy dev from your laptop. Stretch steps at home |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Guard rails

| Layer | Catches | Needs AWS? |
|---|---|---|
| `terraform fmt -check` · `validate` | Style; syntax, types, references | No |
| `terraform test` + `mock_provider` | Wrong logic: subnet sizes, IMDSv2 off, a validation that doesn't fire (`expect_failures`) | No |
| `trivy config` | Insecure settings: open SSH, public buckets, unencrypted disks, wildcard IAM | No |
| `validation` | Bad input values, before anything else | No |
| `precondition` / `postcondition` | Wrong assumptions about a resource (architecture, public IP) | Yes (plan/apply) |
| `check` block | The running service is broken (HTTP status) | Yes: **warning only** |

> **Accepting a risk is a decision, not a silence.** A `#trivy:ignore:<ID>` goes above the resource with the reason on the line
> before, so the decision is reviewed in the same pull request as the code.

![Guard rails](images/0705-guardrails.svg)

### The pipeline

| Concept | What it means | Remember |
|---|---|---|
| **OIDC** | GitHub issues a signed token per job; AWS exchanges it for temporary credentials | No AWS keys in GitHub at all |
| **Trust policy `sub`** | Which repository and context may assume the role | `pull_request`, `ref:refs/heads/main`, or `environment:production` (a job with `environment:` sends **that**) |
| **Plan role vs apply role** | Read-only + state for PRs; write for approved jobs | A PR's code never gets write access |
| **Environment `production`** | Required reviewers before the apply job runs | Human approval of a saved plan |
| **`plan -detailed-exitcode`** | `0` no changes, `1` error, `2` changes | Exit 2 on a schedule = drift → an issue |
| **Concurrency group** | One run per environment at a time | Plus the state lock |

![Pipeline with OIDC](images/0706-pipeline.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `terraform fmt -check -recursive` | Fail if anything isn't formatted |
| `terraform test` (in a module folder) | Run `tests/*.tftest.hcl` |
| `trivy config --severity HIGH,CRITICAL --exit-code 1 <dir>` | Scan; fail on open findings |
| `trivy config --show-suppressed <dir>` | List accepted risks |
| `gh variable set …` · `gh secret set ADMIN_CIDR` | Repository settings without the web UI |
| `gh run watch` · `gh run view --log-failed` | Follow a workflow · its failing step |
| `terraform plan -detailed-exitcode` | Machine-readable "are there changes?" |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Trusting `validate` alone | A one-character change rebuilds the network | Unit tests with assertions |
| Ignoring scanner findings without a reason | Nobody knows if it was a decision or an accident | `#trivy:ignore` + reason, reviewed |
| AWS access keys as GitHub secrets | A leaked key works until someone notices | OIDC roles with tight `sub` conditions |
| A trust policy with `repo:O/R:*` | Any branch, fork PR or workflow can assume the role | Exact `sub` values per role |
| Apply from a PR branch | Unreviewed code with write credentials | Apply only from `main`, in a protected environment |
| A destroy job in the pipeline | One click deletes production | Destroy from a laptop, on purpose |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Policy as code on the plan (OPA/Conftest, Sentinel) for rules a scanner doesn't know: allowed Regions, instance sizes, required tags.
- Plans attached to the pull request as an artifact; the apply uses **that** plan, so what was reviewed is what runs.
- Separate apply roles per environment and account; the production role is assumable only from the production environment.
- Drift is a signal: someone has console access they shouldn't need. Fix the access, not just the drift.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Triage Scanner Findings

```bash
cd ~/codekerdos/labs/ob-infra && trivy config --severity HIGH,CRITICAL --format json . > /tmp/trivy.json
python3 -c 'import json; d=json.load(open("/tmp/trivy.json")); [print(m["ID"], r["Target"], m["Title"]) for r in d.get("Results",[]) for m in r.get("Misconfigurations",[])]' | sort -u > /tmp/findings.txt
```

```text
These are Terraform misconfiguration findings (ID, file, title) for a small public web shop on AWS. For each, say whether you would fix it or accept it for a training environment, with one sentence of reasoning. Mark which ones must never be accepted in production.
```

**Prove it:** for every "fix", make the change and rerun Trivy; for every "accept", write the reason above the resource. Paste only
`/tmp/findings.txt` (IDs, file names, titles), never the code with your IP or the full JSON.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. How do you test Terraform code? What does a mocked provider let you test, and what not?
2. Validation, precondition, postcondition, check block: when do you use each?
3. How does GitHub Actions get AWS credentials without storing keys? What's in the trust policy?
4. Design a Terraform pipeline: what runs on a pull request, what on merge, who approves, how do you detect drift?
5. A scanner flags something you need (port 80 open to the world). What do you do?
6. Why should the plan and apply roles be different?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Tests](https://developer.hashicorp.com/terraform/language/tests) · [Mocks](https://developer.hashicorp.com/terraform/language/tests/mocking) · [Custom conditions and checks](https://developer.hashicorp.com/terraform/language/validate) · [Trivy misconfiguration scanning](https://trivy.dev/latest/docs/scanner/misconfiguration/)
- [GitHub OIDC in AWS](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services) · [`setup-terraform`](https://github.com/hashicorp/setup-terraform) · [`configure-aws-credentials`](https://github.com/aws-actions/configure-aws-credentials)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 44 — **Ansible**: inventories, playbooks, roles and Vault on the servers Terraform builds.
