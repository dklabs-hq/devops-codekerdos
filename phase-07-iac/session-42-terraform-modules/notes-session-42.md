# Session Notes — Session 42: Modules and Environments

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 7 · Infrastructure as Code | 42 of 47 (2 of 7 in Phase 7) | [0703](0703-modules-vpc-ec2.md) · [0704](0704-environments-workspaces.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

A **module** is a folder of Terraform with inputs and outputs; you write a **network** module (VPC, subnets in two AZs) and a
**web-server** module (hardened EC2 servers) once, call them from small **environment roots** (`envs/dev`, `envs/prod`) with their own
state and values, and use **`for_each` with keys** so adding or removing one thing never rebuilds the others.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Quiz 41 recap; what makes code reusable: inputs, outputs, no hard-coded names |
| 0:10–0:35 | 0703 Steps 1–2: the network module (`cidrsubnet`, `for_each`, AZs) and the web-server module (IMDSv2, encryption, instance profile) |
| 0:35–0:55 | 0703 Steps 3–4: two servers in two AZs from one call; keys vs positions |
| 0:55–1:10 | 0703 Fix-it: `count` → `for_each` with `moved` blocks; destroy the stack |
| 1:10–1:35 | 0704 Steps 1–2: `envs/dev` applied, `envs/prod` planned: same code, different values and state |
| 1:35–1:45 | 0704 Step 3: workspaces for throw-away copies |
| 1:45–1:55 | 0704 Fix-it: prod's backend key copied from dev |
| 1:55–2:00 | Both `verify.sh`; Cleanups (destroy dev and the workspace demo). Stretch steps at home |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Modules

| Concept | What it means | Remember |
|---|---|---|
| **Module** | A folder of `.tf` files called with a `module` block | `source = "../../modules/network"` (or a Git tag, or the registry) |
| **Inputs / outputs** | `variable` blocks in / `output` blocks out | `module.network.public_subnet_ids` → `subnet_ids` |
| **`for_each`** | One instance per **key** of a map or set | Address `aws_instance.this["web-a"]`: stable |
| **`count`** | One instance per **position** | Removing item 0 shifts the rest: replacements |
| **`dynamic` block** | Repeat a nested block from a collection | `dynamic "ingress"` from `web_ports` |
| **`cidrsubnet(cidr, newbits, n)`** | Carve subnets out of a range | `cidrsubnet("10.73.0.0/16", 8, 1)` = `10.73.1.0/24` |
| **SSM AMI + `ignore_changes`** | Current Ubuntu at create time; no surprise rebuilds later | Rebuild on purpose when you want a new AMI |
| **Module versions** | Pin a module source to a tag | `git::https://github.com/<you>/ob-infra.git//modules/network?ref=network-v1.0.0` |

![Modules](images/0703-modules.svg)

### Environments

| Concept | What it means | Remember |
|---|---|---|
| **Environment root** | A folder per environment calling the same modules | Own backend **key**, own `.tfvars`, own blast radius |
| **`.tfvars`** | Values per environment | dev: 1 server, no protection; prod: 2 servers, termination protection |
| **Workspace** | Several states for one folder and backend | Key `env:/<workspace>/<key>`; `terraform.workspace` in code |
| **When workspaces** | Short-lived copies of the **same** environment | Not for dev vs prod: same credentials, same backend, easy to apply to the wrong one |
| **`terraform_remote_state`** | Read another configuration's outputs | Couples them: prefer passing IDs or SSM parameters in production |
| **`lifecycle`** | `prevent_destroy`, `create_before_destroy`, `ignore_changes` | Guard rails per resource |

![Environments](images/0704-environments.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `terraform init -backend-config="bucket=$STATE_BUCKET"` | Each environment root once |
| `terraform plan -var-file=prod.tfvars` | Plan with an environment's values |
| `terraform state list \| grep module.web` | Addresses inside a module |
| `terraform workspace new\|select\|list\|delete <ws>` | Workspaces |
| `terraform output -json public_ips` | A map output for scripts |
| `git tag network-v1.0.0 && git push --tags` | Version a module |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| `count` over a list of names | Removing one name replaces the ones after it | `for_each` over a map or set, `moved` blocks to switch |
| Copying an environment folder without changing the backend key | Two environments share one state: prod's plan changes dev | One key per environment, checked in review |
| Hard-coded AZ names or AMI IDs | Breaks in another Region; stale images | `data "aws_availability_zones"`, the SSM parameter |
| Workspaces for dev and prod | One `terraform apply` in the wrong workspace hits prod | Separate roots (and accounts in production) |
| A module that creates its own provider block | Can't be reused across Regions or accounts | Providers in the root only |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Separate AWS **accounts** per environment (AWS Organizations), each with its own state bucket and roles: the strongest isolation.
- Shared modules in their own repository with semantic version tags, tests, a changelog and a `README` of inputs and outputs.
- Small roots per component (network, data, apps) to keep plans fast and failures contained.
- Registry modules (`terraform-aws-modules/vpc/aws`) save time: pin their version and read what they create.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Draft Validations for a Module

```text
Here are the variable blocks of a Terraform module (no values, no credentials). Suggest validation blocks that reject unsafe or impossible inputs, each with a clear error message. Only use functions that exist in Terraform 1.17.
```

Paste only `modules/web-server/variables.tf`. **Prove it:** add the suggestions, run `terraform validate`, then plan with a bad value
(`admin_cidr = "0.0.0.0/0"`) and a good one. Typical AI errors: functions that don't exist (`is_cidr`), conditions that reference other
variables in older syntax, or a validation that rejects your real `/32`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What makes a good Terraform module? What should never be inside one?
2. `count` vs `for_each`: when does `count` hurt you, and how do you migrate without recreating resources?
3. How do you structure dev, staging and prod? Workspaces or folders, and why?
4. How do you pass outputs from one configuration to another?
5. How do you version and roll out a change to a module used by ten teams?
6. What does `create_before_destroy` do, and when do you need it?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Modules](https://developer.hashicorp.com/terraform/language/modules) · [`for_each`](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each) · [`dynamic` blocks](https://developer.hashicorp.com/terraform/language/expressions/dynamic-blocks) · [`cidrsubnet`](https://developer.hashicorp.com/terraform/language/functions/cidrsubnet)
- [Workspaces](https://developer.hashicorp.com/terraform/language/state/workspaces) · [`terraform_remote_state`](https://developer.hashicorp.com/terraform/language/state/remote-state-data) · [`lifecycle`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 43 — **Terraform in production**: tests, scanning, conditions, and a GitHub Actions pipeline with OIDC.
