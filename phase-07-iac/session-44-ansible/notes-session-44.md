# Session Notes — Session 44: Ansible

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 7 · Infrastructure as Code | 44 of 47 (4 of 7 in Phase 7) | [0707](0707-ansible-basics.md) · [0708](0708-ansible-roles.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Terraform builds the servers; **Ansible** configures them over SSH, without agents: an **inventory** (from AWS tags) says which servers,
a **playbook** of **idempotent** modules says what state they should be in, **handlers** react to changes, and **roles**,
**`group_vars`** and **Vault** make it reusable, configurable and safe to keep in Git.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Quiz 43 recap; Terraform vs Ansible: what exists vs what's on it; push over SSH, no agents |
| 0:10–0:30 | 0707 Steps 0–2: Ansible in pipx, host keys pinned from the console, two servers, static inventory, `aws_ec2` inventory |
| 0:30–0:50 | 0707 Steps 3–4: a playbook with a template and handlers; idempotence; `--check --diff` |
| 0:50–1:00 | 0707 Fix-it: `shell >>` breaks nginx on the second run |
| 1:00–1:25 | 0708 Steps 1–2: the nginx role, `group_vars`, a short playbook |
| 1:25–1:40 | 0708 Steps 3–4: a secret with Vault; tags; `ansible-lint --profile production` |
| 1:40–1:52 | 0708 Fix-it: role `vars/` beats `group_vars` |
| 1:52–2:00 | Both `verify.sh`; destroy the stack. Stretch steps (`host_vars`, hardening, `serial`) at home |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Playbooks

| Concept | What it means | Remember |
|---|---|---|
| **Control node** | Where Ansible runs (your laptop) | The servers need only SSH and Python |
| **Inventory** | Hosts and groups | `aws_ec2` plugin: `keyed_groups` turn tags into groups (`role_web`, `lab_0707`) |
| **Module** | One unit of desired state | `apt`, `template`, `copy`, `service`, `uri`; `shell` only when nothing else fits |
| **Idempotence** | A second run reports `changed=0` | The proof that the playbook describes a state, not steps |
| **Handler** | Runs once, at the end, only if notified by a change | `nginx -t`, then reload (both `listen: Reload nginx`) |
| **Facts** | What Ansible discovers about each host | `ansible_facts['hostname']` in a template |
| **`--check --diff`** | Show what would change, change nothing | Review before you run |
| **Pinned host keys** | Keys read from the EC2 console output into `known_hosts` | `host_key_checking = True`, always |

![Ansible](images/0707-ansible.svg)

### Roles, variables and secrets

| Concept | What it means | Remember |
|---|---|---|
| **Role** | `tasks/`, `handlers/`, `templates/`, `defaults/`, `vars/`, `meta/` | `ansible-galaxy role init --init-path roles nginx` |
| **`defaults/main.yml`** | The role's knobs, **lowest** precedence | Anything callers should change goes here, prefixed (`nginx_port`) |
| **`vars/main.yml`** | Role internals, **high** precedence | Beats `group_vars` and `host_vars`: don't put knobs here |
| **`group_vars/<group>/`** | Values for a group (from the inventory) | Next to the playbook or the inventory |
| **Precedence (short)** | role defaults < group_vars < host_vars < play vars < role vars < `-e` extra vars | Extra vars always win |
| **Vault** | AES-encrypted values or files in Git | `ansible-vault encrypt_string`; password file outside the repo, `0600` |
| **`no_log: true`** | Hide a task's values from output and logs | On any task that handles a secret |
| **Tags** | Run part of a playbook | `--tags config`, `--skip-tags packages` |
| **`serial`** | Hosts per batch | `serial: 1` = rolling; a failed batch stops the rest |

![Roles](images/0708-roles.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

The full list is in the [Terraform and Ansible cheat sheet](../session-41-terraform-fundamentals/cheatsheet-terraform-ansible.md).

| Command | What it does |
|---|---|
| `ansible-inventory --graph` | Groups and hosts the inventory finds |
| `ansible <group> -m ping -o` · `-m setup -a filter=ansible_distribution*` | Connectivity · facts |
| `ansible-playbook site.yml [--limit <group>]` | Run a playbook |
| `ansible-playbook site.yml --check --diff` | Preview changes |
| `ansible-playbook site.yml --tags config` · `--list-tasks` | Part of a playbook · what would run |
| `ansible-vault encrypt_string --name <var>` · `ansible-vault view <file>` | Encrypt a value · read an encrypted file |
| `ansible-lint --profile production` | Best-practice checks |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| `shell: echo … >> file` | Appends again on every run: duplicates, broken config | `template`, `copy` or `lineinfile` |
| `host_key_checking = False` | Anyone in the middle can impersonate your server | Pin keys from the EC2 console |
| Knobs in a role's `vars/` | `group_vars` and `host_vars` are ignored | `defaults/` |
| A secret in plain YAML, or printed by `debug` | It's in Git history and CI logs | Vault + `no_log` |
| Restarting nginx on every run | Downtime on every deploy | A handler, notified only on change, after `nginx -t` |
| `command`/`shell` without `changed_when` | Always "changed": idempotence can't be checked | `changed_when:` / `creates:` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Run playbooks from a pipeline (or AWX/Ansible Automation Platform) with credentials from a vault, not from laptops.
- Bake what rarely changes into images (Packer) and use Ansible for what changes per deploy: faster scaling, fewer moving parts.
- Rolling updates behind a load balancer: `serial`, `max_fail_percentage`, and taking each host out of the pool while it changes.
- Molecule tests roles in containers before they reach servers.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Explain an Ansible Failure

```bash
cd ~/codekerdos/labs/ob-infra/ansible && ansible-playbook site.yml --limit lab_0707 2>&1 | grep -A6 'fatal:' | sed -E 's/[0-9]{1,3}(\.[0-9]{1,3}){3}/<IP>/g' > /tmp/ansible-error.txt
```

```text
An Ansible task failed with the output below (IP addresses removed). Explain the cause in one sentence and give the smallest fix. Do not suggest disabling host key checking, become, or validation.
```

**Prove it:** apply the fix, run the playbook twice, and show `changed=0` on the second run. The `sed` removes IP addresses; never paste
vault files, the vault password or `debug` output of secret variables.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Terraform and Ansible both "configure infrastructure". Where do you draw the line between them?
2. What does idempotent mean for a playbook? How do you prove it?
3. How does Ansible find servers in AWS? How do Terraform's tags help?
4. How do handlers work? Why not restart nginx in a normal task?
5. Explain variable precedence with an example where a value is "ignored".
6. How do you keep secrets in an Ansible repository?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/index.html) · [Handlers](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_handlers.html) · [`aws_ec2` inventory](https://docs.ansible.com/ansible/latest/collections/amazon/aws/aws_ec2_inventory.html)
- [Roles](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html) · [Variable precedence](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_variables.html#understanding-variable-precedence) · [Vault](https://docs.ansible.com/ansible/latest/vault_guide/index.html) · [ansible-lint](https://ansible.readthedocs.io/projects/lint/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 45 — **Golden Images**: bake the hardening and nginx roles into an AMI with Packer, then build it in the
pipeline, release it by ID and roll servers out by replacing them.
