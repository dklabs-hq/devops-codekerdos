# Cheat Sheet — Terraform and Ansible

> Phase 7 · Infrastructure as Code. Terraform 1.17.3, AWS provider 6.75, Packer 1.16.3, Ansible 14.7.0 (ansible-core 2.21), Molecule
> 26.12, as used in labs 0701–0714.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧱 Terraform: The Workflow

| Command | What it does |
|---|---|
| `source ~/codekerdos/labs/tf-env.sh` | Temporary AWS credentials, `STATE_BUCKET`, `TF_VAR_owner`, `TF_VAR_admin_cidr`, `TF_VAR_ssh_public_key` |
| `terraform init -backend-config="bucket=$STATE_BUCKET"` | Providers + backend (once per folder, again after changes) |
| `terraform init -upgrade` | Allow newer providers within the constraints (updates the lock file: review it) |
| `terraform init -migrate-state` | Move state to a new backend |
| `terraform fmt [-check] [-recursive]` | Format (or fail if not formatted) |
| `terraform validate` | Syntax, types, references |
| `terraform plan [-out=tfplan] [-var-file=prod.tfvars] [-var k=v]` | Show changes (save them) |
| `terraform apply [tfplan] [-auto-approve]` | Make the changes |
| `terraform destroy [-auto-approve]` | Remove everything in this state |
| `terraform output [-raw name] [-json name]` | Read outputs |
| `terraform console` | Try expressions: `cidrsubnet("10.70.0.0/16", 8, 1)` |
| `terraform test [-filter=tests/x.tftest.hcl]` | Run tests |
| `terraform -chdir=envs/dev plan` | Run in another folder |

### Plan symbols

| Symbol | Meaning |
|---|---|
| `+` | create |
| `~` | update in place |
| `-/+` · `+/-` | replace (destroy first · create first) — look for `# forces replacement` |
| `-` | destroy |
| `<=` | read a data source during apply |
| `has moved to` | a `moved` block at work |

## 🗄️ Terraform: State

| Command | What it does |
|---|---|
| `terraform state list` · `terraform state show <addr>` | Managed addresses · one resource |
| `terraform show -json` | State as JSON |
| `terraform plan -refresh-only` · `terraform apply -refresh-only` | Show drift · accept it into state |
| `terraform plan -generate-config-out=generated.tf` | Write code for `import` blocks |
| `terraform force-unlock <LOCK_ID>` | Remove a stale lock (only when nothing runs) |
| `terraform workspace new\|select\|list\|show\|delete <ws>` | Workspaces |
| `terraform state mv` · `terraform state rm` | Prefer `moved` / `removed` blocks (reviewed in Git) |

## ✍️ Terraform: The Language

````hcl
terraform {
  required_version = "~> 1.17.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.75.0" }
  }
  backend "s3" {                          # bucket from -backend-config
    key          = "envs/dev/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true                   # <key>.tflock next to the state
  }
}

provider "aws" {
  region = "ap-south-1"
  default_tags { tags = { Project = "orbit-bazaar", ManagedBy = "terraform" } }
}

variable "admin_cidr" {
  type = string
  validation {
    condition     = can(cidrnetmask(var.admin_cidr)) && var.admin_cidr != "0.0.0.0/0"
    error_message = "Never 0.0.0.0/0."
  }
}

locals { name = "ob-${var.environment}" }

data "aws_caller_identity" "current" {}

resource "aws_instance" "this" {
  for_each = var.servers                  # address: aws_instance.this["web-a"]
  # …
  lifecycle {
    ignore_changes = [ami]
    precondition { condition = …, error_message = "…" }
  }
}

module "network" {
  source = "../../modules/network"        # or git::https://…//modules/network?ref=network-v1.0.0
  cidr   = "10.74.0.0/16"
}

output "public_ips" { value = module.web.public_ips }
````

| Block | Arguments | Use |
|---|---|---|
| `moved` | `from`, `to` | Rename or re-key without recreating |
| `import` | `to` (an address), `id` (the real ID) | Adopt an existing resource |
| `removed` | `from`, and `lifecycle { destroy = false }` inside | Stop managing without deleting |
| `check "<name>"` | a scoped `data` block, one or more `assert` | Test the result after every plan/apply (warning only) |
| `dynamic "<block>"` | `for_each`, `content { … }` | Repeat nested blocks |
| `lifecycle` | `prevent_destroy`, `create_before_destroy`, `ignore_changes`, `replace_triggered_by`, conditions | Guard rails per resource; `replace_triggered_by = [terraform_data.image]` rolls out a new golden image (0710) |
| `ephemeral "<type>" "<name>"` | e.g. `random_password` | A value that exists only during the run: never in state or plans (0711) |
| write-only `*_wo` + `*_wo_version` | `secret_string_wo`, `value_wo`, `password_wo` | Send a secret to AWS without storing it; bump the version (committed) to rotate |

### Useful functions

| Function | Example |
|---|---|
| `cidrsubnet` | `cidrsubnet("10.73.0.0/16", 8, 10)` → `10.73.10.0/24` |
| `fileset` · `filemd5` · `file` | Upload every file in a folder; detect changes |
| `lookup` · `merge` · `keys` · `values` · `sort` · `slice` | Maps and lists |
| `can` · `try` · `startswith` · `endswith` · `contains` | Validations |
| `jsonencode` / `jsondecode` | Policies, HTTP responses |

### Tests (`tests/*.tftest.hcl`)

````hcl
mock_provider "aws" {}
variables { name = "test" }
run "secure_defaults" {
  command = plan
  assert {
    condition     = aws_instance.this["web-a"].metadata_options[0].http_tokens == "required"
    error_message = "IMDSv2 must be required."
  }
}
run "rejects_ssh_from_everywhere" {
  command         = plan
  variables { admin_cidr = "0.0.0.0/0" }
  expect_failures = [var.admin_cidr]
}
````

### Repository layout (`ob-infra`)

```text
bootstrap/            state bucket, OIDC provider, plan and apply roles
modules/network/      VPC, subnets, routes (+ tests/)
modules/web-server/   security group, IAM role, instances (+ tests/)
envs/dev  envs/prod  envs/mp6   one root per environment: backend key, tfvars, main.tf
ansible/              ansible.cfg, inventory/aws_ec2.yml, site.yml, mp6.yml, group_vars/, roles/
.github/workflows/terraform.yml
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔧 Ansible: Commands

| Command | What it does |
|---|---|
| `ansible-inventory --graph [group]` · `--host <name>` | Groups and hosts · one host's variables |
| `ansible <pattern> -m ping -o` | SSH + Python + key + host key all work |
| `ansible <pattern> -b -m command -a 'uptime'` | Ad-hoc command (as root with `-b`) |
| `ansible <pattern> -m setup -a 'filter=ansible_distribution*'` | Facts |
| `ansible-playbook site.yml [--limit lab_0707]` | Run a playbook |
| `… --check --diff` | Preview |
| `… --tags config` · `--skip-tags packages` · `--list-tasks` · `--list-hosts` | Select · list |
| `… -e var=value` | Extra vars (highest precedence) |
| `… --syntax-check` | Parse only |
| `ansible-galaxy role init --init-path roles <name>` | Role skeleton |
| `ansible-vault encrypt_string --name <var>` | Encrypted value for YAML |
| `ansible-vault view\|edit\|encrypt\|decrypt <file>` | Encrypted files |
| `ansible-lint --profile production site.yml roles` | Best-practice checks |
| `~/codekerdos/labs/pin-hostkeys.sh <terraform dir>` | Pin host keys from the EC2 console |
| `lookup('amazon.aws.ssm_parameter', '/path')` · `lookup('amazon.aws.secretsmanager_secret', 'name') \| from_json` | Read AWS config and secrets on the control node (with `no_log: true`) |
| `molecule test` · `converge` · `verify` · `login` · `destroy` | Test a role in a container: full run · dev loop (0712) |

## 📦 Packer: Golden Images (0709–0710)

| Command | What it does |
|---|---|
| `packer init .` | Download the pinned plugins (`required_plugins`) |
| `packer fmt -check -diff .` · `packer validate -var owner=… .` | Format check · validate |
| `packer build -var owner=… .` | Build the AMI; writes `manifest.json` |
| `aws ec2 describe-images --owners self --filters Name=tag:Golden,Values=true` | Your golden images |
| `aws ssm put-parameter --name /orbit/golden-ami/web --type String --data-type aws:ec2:image --value ami-… --overwrite` | Release an image (Terraform reads the parameter) |
| `aws ec2 deregister-image --image-id ami-… --delete-associated-snapshots` | Remove an image and its snapshots |

| Template part | Remember |
|---|---|
| `source_ami_filter` | Name pattern **and** `owners` (Canonical `099720109477`) |
| Build instance | `temporary_security_group_source_public_ip`, IMDSv2, `encrypted = true` |
| Provisioners | patch → `ansible-local` with your roles → generalise (`cloud-init clean --machine-id`) |
| Image | unique `ami_name` with a timestamp; tags (`Role`, `Golden`, `ImageVersion`, `GitCommit`); `deprecate_at`; **no secrets** |

## 📜 Ansible: Playbook and Role

````yaml
- name: Web servers
  hosts: role_web
  become: true
  serial: "{{ rolling_batch | default('100%') }}"
  roles:
    - role: nginx
      tags: [nginx]
  post_tasks:
    - name: The site answers
      ansible.builtin.uri:
        url: "http://{{ ansible_host }}/healthz"
      delegate_to: localhost
      become: false
````

````yaml
# roles/nginx/tasks/main.yml
- name: Site configuration
  ansible.builtin.template:
    src: ob-shop.conf.j2
    dest: /etc/nginx/sites-available/ob-shop.conf
    mode: "0644"
  notify: Reload nginx

# roles/nginx/handlers/main.yml
- name: Check the nginx configuration
  ansible.builtin.command: nginx -t
  changed_when: false
  listen: Reload nginx
- name: Reload the nginx service
  ansible.builtin.service:
    name: nginx
    state: reloaded
  listen: Reload nginx
````

```text
roles/nginx/
├── defaults/main.yml    knobs (lowest precedence): nginx_port, nginx_banner
├── vars/main.yml        internals (high precedence): not for knobs
├── tasks/main.yml
├── handlers/main.yml
├── templates/*.j2
└── meta/main.yml
```

### Variable precedence (low → high, the parts we use)

`role defaults` < `group_vars/all` < `group_vars/<group>` < `host_vars/<host>` < facts < play `vars` < role `vars` < task `vars` <
`-e` extra vars

### Modules we use

| Module | For |
|---|---|
| `ansible.builtin.apt` | Packages (`cache_valid_time: 3600`) |
| `ansible.builtin.template` · `copy` · `file` · `lineinfile` | Files |
| `ansible.builtin.service` | Start, enable, reload |
| `ansible.builtin.uri` | HTTP checks |
| `ansible.builtin.assert` | Fail early with a clear message |
| `amazon.aws.s3_object` · `amazon.aws.s3_object_info` | S3 with the instance role |
| `ansible.builtin.command` / `shell` | Last resort, with `changed_when` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔐 Never

- Access keys in code, `.tfvars`, GitHub secrets, servers, screenshots or AI chats (temporary credentials and OIDC only).
- State, `tfplan`, `.terraform/`, your IP or the vault password in Git (commit the **lock file**).
- `host_key_checking = False` or `StrictHostKeyChecking=no`.
- `force-unlock` while someone is applying.
- A secret in an image, in Terraform state (`resource "random_password"` + `secret_string`), in user data or in a log.
- Printing a secret value: read it into a variable, use it, `unset` it.
- Leaving servers running after a lab: `terraform destroy`, then check with the tag search.
