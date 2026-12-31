# Session Notes — Session 41: Terraform Fundamentals

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 7 · Infrastructure as Code | 41 of 47 (1 of 7 in Phase 7) | [0701](0701-first-infrastructure-as-code.md) · [0702](0702-state-in-production.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

**Terraform** turns `.tf` files into real AWS resources by comparing **code**, **state** and **reality**, showing you a **plan** before
it changes anything; in production the state lives in a **private, versioned S3 bucket with locking**, and you import, move and
reconcile resources through Terraform, never by hand.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Why infrastructure as code: clicks vs code, declarative vs imperative; the supply-chain story (HCSEC-2026-64) |
| 0:10–0:40 | 0701 Steps 0–3: install and verify Terraform, pin it, resources, data sources, locals, outputs, plan symbols |
| 0:40–0:50 | 0701 Fix-it: a rename that would delete the bucket → `moved` |
| 0:50–1:10 | 0702 Steps 1–2: bootstrap the state bucket, migrate to the S3 backend |
| 1:10–1:40 | 0702 Steps 3–6: the lock in two terminals, state commands, `import`, drift with `-refresh-only` |
| 1:40–1:52 | 0702 Fix-it: a stale lock → `force-unlock` |
| 1:52–2:00 | Both `verify.sh`; 0701's Cleanup. Stretch steps (console, `removed`) at home |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### The language and the workflow

| Concept | What it means | Remember |
|---|---|---|
| **Provider** | A plugin that talks to an API (`hashicorp/aws`) | Pinned with `~> 6.75.0`; checksums in `.terraform.lock.hcl` (commit it) |
| **Resource** | Something Terraform creates and owns | Address `type.name`, for example `aws_s3_bucket.assets` |
| **Data source** | Something Terraform only **reads** | `data.aws_caller_identity.current.account_id` |
| **Variable / validation** | An input, checked before any API call | `TF_VAR_<name>` fills it from the environment |
| **Local / output** | A named expression / a value printed and shared | Outputs feed scripts, other configurations, Ansible |
| **`default_tags`** | Tags on every resource from the provider block | Owner, Project, ManagedBy: who to ask and what to clean up |
| **Plan symbols** | `+` create, `~` update, `-/+` replace, `-` destroy | `# forces replacement` = data at risk |
| **`moved` block** | "This address is now that address" | A rename without destroy, reviewed in Git |

![The first infrastructure as code](images/0701-first-iac.svg)

### State in production

| Concept | What it means | Remember |
|---|---|---|
| **State** | Terraform's map from addresses to real resource IDs | It can hold sensitive values: private, encrypted, never in Git |
| **S3 backend** | State in a bucket, read and written by every run | Partial config: `-backend-config="bucket=$STATE_BUCKET"` |
| **Locking** | `use_lockfile = true` writes `<key>.tflock` next to the state | A second writer gets `Error acquiring the state lock` |
| **Bootstrap** | The bucket is made by a configuration whose state moves into it | `prevent_destroy`, versioning, TLS-only policy, lifecycle on old versions |
| **`import` block + `-generate-config-out`** | Adopt a hand-made resource without recreating it | Review the generated code; the plan says `1 to import` |
| **Drift** | Reality changed outside Terraform | `plan -refresh-only` shows it; fix in code or accept into state |
| **`force-unlock`** | Release a lock that no process holds | Only after you're **sure** nothing is running |
| **`removed` block** | Forget a resource without deleting it | `lifecycle { destroy = false }` |

![Remote state with locking](images/0702-remote-state.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

The full list is in the [Terraform and Ansible cheat sheet](cheatsheet-terraform-ansible.md).

| Command | What it does |
|---|---|
| `terraform init [-backend-config=…] [-migrate-state]` | Download providers, configure (or move) the backend |
| `terraform fmt` · `terraform validate` | Canonical formatting · syntax and types |
| `terraform plan -out=tfplan` · `terraform apply tfplan` | Save a plan · apply exactly that plan |
| `terraform output [-raw name]` | Read outputs |
| `terraform state list` · `terraform state show <addr>` | What's managed · one resource's attributes |
| `terraform plan -generate-config-out=generated.tf` | Write code for `import` blocks |
| `terraform plan -refresh-only` · `apply -refresh-only` | Show drift · accept it into state |
| `terraform force-unlock <LOCK_ID>` | Remove a stale lock |
| `terraform console` | Try expressions and functions |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Renaming a resource label | Plan destroys and recreates it | A `moved` block |
| Committing `terraform.tfstate` or `.terraform/` | Secrets and IDs in Git; conflicting copies | `.gitignore` from lab 0701; state in S3 |
| Not committing `.terraform.lock.hcl` | Each machine may pick a different provider build | Commit it; upgrade on purpose with `init -upgrade` |
| Long-lived access keys for Terraform | A key that leaks works for years | `aws login --remote` + `tf-env.sh` (temporary credentials) |
| `force-unlock` while someone is applying | Two writers corrupt state | Check who holds the lock first (the error shows `Who` and `Created`) |
| Fixing drift in the console | Code and reality disagree again | Change the code, or `apply -refresh-only` on purpose |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- One state per environment and component (network, data, apps), small enough that a plan is quick and a mistake is contained.
- State buckets in a separate, locked-down account; versioning plus a lifecycle on old versions; access logged.
- Supply chain: install Terraform from HashiCorp's releases with signature checks, pin providers, commit the lock file, and pause automatic
  upgrades when a vendor reports an incident (HashiCorp's December 2026 bulletin said exactly that).
- Imports happen in reviewed pull requests with `import` blocks, not with one-off `terraform import` commands on a laptop.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Explain This Plan

```bash
cd ~/codekerdos/labs/ob-infra/labs/0701 && terraform plan -no-color | grep -E '^  # |forces replacement|^Plan:' > /tmp/plan-summary.txt
```

```text
Here is a summarised Terraform plan. In plain words: which resources change, which are replaced, and which data could be lost? Do not invent resources that are not in the text.
```

**Prove it:** every resource the AI names must appear in `/tmp/plan-summary.txt`, and it must flag each `forces replacement` line.
Paste only the summary, never full plan output or state: those can contain account IDs, ARNs and secret values.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What problem does Terraform state solve, and why must it be remote and locked in a team?
2. What is in `.terraform.lock.hcl`, and why do you commit it?
3. Walk through `-/+` in a plan. How do you avoid replacing a resource you only renamed?
4. How do you bring an existing, hand-made resource under Terraform without downtime?
5. What is drift? How do you find it and what are your two options?
6. A colleague says "the state is locked". What do you check before running `force-unlock`?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Terraform language](https://developer.hashicorp.com/terraform/language) · [Dependency lock file](https://developer.hashicorp.com/terraform/language/files/dependency-lock) · [Refactoring with `moved`](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring)
- [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3) · [`import` blocks](https://developer.hashicorp.com/terraform/language/import) · [Drift with `-refresh-only`](https://developer.hashicorp.com/terraform/tutorials/state/refresh)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 42 — **Modules and environments**: a VPC and EC2 servers from your own modules, dev and prod, workspaces.
