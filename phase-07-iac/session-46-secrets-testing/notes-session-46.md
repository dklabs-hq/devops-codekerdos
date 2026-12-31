# Session Notes — Session 46: Secrets and Role Tests

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 7 · Infrastructure as Code | 46 of 47 (6 of 7 in Phase 7) | [0711](0711-secrets-manager-ssm.md) · [0712](0712-molecule-role-tests.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Secrets belong in a **secret store** that Terraform fills **without keeping a copy** (ephemeral values, write-only arguments),
that Ansible and the servers read with **least-privilege** access and **no logging**, and that you rotate with a reviewed version bump;
and roles get **tests**: Molecule applies them in a throwaway container, twice, checks the result, and runs on every pull request.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:05 | Quiz 45 recap; where secrets leak: Git, state, images, user data, logs, screenshots |
| 0:05–0:25 | 0711 Steps 0–2: Vault vs Parameter Store vs Secrets Manager; the stack; prove the state holds no value |
| 0:25–0:45 | 0711 Step 3: Ansible lookups with `no_log`; the server reads its own secret, and is denied another |
| 0:45–1:00 | 0711 Step 4 and Fix-it: rotation through `terraform.tfvars`; the ARN's random suffix |
| 1:00–1:20 | 0712 Steps 0–2: Molecule with Docker; the scenario; `molecule test` stage by stage |
| 1:20–1:40 | 0712 Step 3: a failing test first (security headers), then the role change, the development loop |
| 1:40–1:52 | 0712 Step 4 and Fix-it: CI through a PR; the idempotence failure |
| 1:52–2:00 | Both `verify.sh`; destroy the secrets stack. Stretch (CloudTrail, the hardening scenario) at home |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Secrets from AWS (0711)

| Concept | What it means | Remember |
|---|---|---|
| **Parameter Store** | `String` for config, `SecureString` (KMS) for simple secrets; paths and versions | Standard parameters are free |
| **Secrets Manager** | Secrets with versions and labels (`AWSCURRENT`, `AWSPREVIOUS`), rotation, resource policies | US$0.40 per secret per month |
| **Ephemeral resource** | Exists only during the Terraform run, never in state or plan files | `ephemeral "random_password"` |
| **Write-only argument** | Sent to the provider, never stored; a `*_wo_version` triggers a new value | `secret_string_wo`, `value_wo` (Terraform ≥ 1.11) |
| **Secret ARN suffix** | Secrets Manager adds `-` + 6 random characters to the name | Reference `aws_secretsmanager_secret.x.arn`, or `-??????` |
| **Deploy-time read** | Ansible `lookup('amazon.aws.secretsmanager_secret' / 'ssm_parameter')` on the control node | `no_log: true`; files `0600` |
| **Run-time read** | The app asks AWS with the server's own role | Fewer copies; rotation without redeploys |
| **Rotation** | Bump the committed `*_wo_version`; re-run Ansible (or let apps re-read) | Never `-var` once: the next apply reverts it |
| **CloudTrail** | Records every `GetSecretValue`, with who and when | "Who read it?" has an answer |

![Secrets from AWS](images/0711-secrets.svg)

### Testing roles (0712)

| Concept | What it means | Remember |
|---|---|---|
| **Molecule scenario** | `molecule/default/`: `molecule.yml`, `prepare.yml`, `converge.yml`, `verify.yml` | One per role (or more) |
| **Docker driver** | Throwaway Ubuntu 24.04 containers: seconds, free, no AWS | A container isn't a VM: no systemd, minimal packages |
| **Test sequence** | destroy → syntax → create → prepare → converge → idempotence → verify → destroy | `molecule test` |
| **Idempotence check** | A second converge with any `changed` task fails | `command`/`shell` need `changed_when`/`creates`; reloads go in handlers |
| **`verify.yml`** | What "works" means, as Ansible tasks (`uri`, `command`, `assert`) | Write the failing check first, then change the role |
| **Dev loop** | `molecule converge` · `verify` · `login` · `destroy` | `molecule test` before pushing |
| **CI** | ansible-lint + Molecule per role in a matrix, on every PR | No secrets or AWS needed: safe for forks |

![Molecule](images/0712-molecule.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

The full list is in the [Terraform and Ansible cheat sheet](../session-41-terraform-fundamentals/cheatsheet-terraform-ansible.md).

| Command | What it does |
|---|---|
| `terraform state show aws_secretsmanager_secret_version.db` | The state holds the version, not the value |
| `aws secretsmanager list-secret-version-ids --secret-id <name>` | Versions and their labels |
| `aws ssm get-parameter --name <p> --with-decryption --query Parameter.Value --output text` | Read a `SecureString` (into a variable, never onto the screen) |
| `aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=GetSecretValue` | Who read secrets |
| `pipx inject --include-apps ansible molecule==26.12.0 'molecule-plugins[docker]==26.11.0'` | Install Molecule next to Ansible |
| `molecule test` · `converge` · `verify` · `login` · `destroy` · `list` | The full test · the dev loop |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| `resource "random_password"` + `secret_string` | The password is in the state file, readable from the bucket | `ephemeral` + `secret_string_wo` |
| Policy `Resource` spelled `…:secret:name` | `AccessDenied`: the real ARN has a random suffix | Reference the resource's `.arn` |
| `Resource: …:secret:name*` | Also matches `name-old`, `name-admin` | `name-??????` or the exact ARN |
| `-var db_password_version=2` once | The next apply sets it back to 1 and rotates again | Commit it in `terraform.tfvars` |
| A secret task without `no_log` | The value appears in the output and in CI logs | `no_log: true` on lookups and templates |
| `command: nginx -s reload` in a role | Always "changed": restarts for nothing, idempotence fails | Handlers |
| Testing only by running against servers | Slow, costly, skipped for "small" changes | Molecule on every PR |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- RDS can own its master password in Secrets Manager with automatic rotation; apps read secrets with the SDK and a cache.
- Customer-managed KMS keys, resource policies for cross-account access, and the External Secrets Operator on Kubernetes (lab 0814).
- Roles carry Molecule scenarios for every supported OS; branch rules make the tests required; images are built only after the role
  tests pass.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Generate Test Cases, Then Prove Them

```bash
cd ~/codekerdos/labs/ob-infra/ansible/roles/nginx && cat tasks/main.yml defaults/main.yml templates/ob-shop.conf.j2 > /tmp/role.txt
```

```text
Here is an Ansible role for nginx (tasks, defaults, a template). Write Ansible tasks for a Molecule verify.yml that check its
behaviour from inside the container: configuration valid, health check, status page refused without the token, headers, no version
in the Server header. Use only ansible.builtin modules; no shell pipes; register variables prefixed nginx_verify_.
```

**Prove it:** add the tasks, run `molecule verify`, then **break** the role on purpose (for example, remove the `add_header` lines) and
check that the AI's tests fail. A test that passes on a broken role tests nothing. The role contains no secrets; never paste
`host_vars` with real tokens, `shop.env`, or Secrets Manager output.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Ansible Vault, Parameter Store or Secrets Manager: how do you choose?
2. How can Terraform create a database password without the password ending up in the state?
3. A server gets `AccessDenied` reading a secret its policy names. What do you check?
4. How do you rotate a secret safely, and how do servers pick up the new value?
5. What does Molecule test that ansible-lint doesn't?
6. Why does idempotence matter, and how do you fix a task that's always "changed"?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Terraform: write-only arguments](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/write-only) · [Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) · [Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [Molecule](https://docs.ansible.com/projects/molecule/) · [`amazon.aws` lookups](https://docs.ansible.com/ansible/latest/collections/amazon/aws/index.html#lookup-plugins)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 47 — **AI Insight and Mini Project 6**: review AI-written Terraform and Ansible with tools, then build the shop.
