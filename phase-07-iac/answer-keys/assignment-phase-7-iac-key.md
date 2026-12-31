# Answer Key — Assignment Phase 7: Infrastructure as Code for Kirana Express

> 🔒 Trainer and grader use only. `check.sh` gives the automatic 70 points (60 live, 10 destroyed); this key covers the expected
> design, the 30 trainer-marked points, common mistakes, and a **reference solution** you can publish, build and destroy to
> demonstrate or compare.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## The expected design

| Requirement | What a strong answer does |
|---|---|
| K1 · state | `backend "s3"` with `key = "kirana/prod/terraform.tfstate"`, `encrypt = true`, `use_lockfile = true`, the bucket from `-backend-config` (not hard-coded with the account ID) |
| K2 · pins | `required_version = "~> 1.17.0"`, `version = "~> 6.75.0"` in the root (modules use lower bounds only), `.terraform.lock.hcl` committed, `.gitignore` from `ob-infra`, IPs only in `TF_VAR_…` |
| K3 · module | `modules/kirana-web` with validations on `admin_cidr` (a `/32`), `subnet_ids` (two or more), the instance type and the bucket ARN; outputs as maps keyed by server name |
| K4 · network | `modules/network` with `cidr = "10.80.0.0/16"`, `az_count = 2`, `enable_private = false` |
| K5 · servers | `for_each` over `{ web-a = 0, web-b = 1 }`, `Name = "kirana-${each.key}"`, `Role = "web"`, SSM AMI with `ignore_changes`, `http_tokens = "required"`, encrypted gp3, an instance profile, `cpu_credits = "standard"` |
| K6 · access | SSH from `var.admin_cidr` only, port 80 from anywhere, no other ingress, egress open with an accepted-risk note |
| K7 · backups | Bucket name from `aws_caller_identity`; public access block (4 × true), versioning, SSE, a lifecycle with `nightly/` → 90 days and noncurrent → 30 days (plus abort-multipart); `force_destroy = true` with a comment that production wouldn't |
| K8 · IAM | One inline policy: `s3:ListBucket` on the bucket ARN, `s3:GetObject` + `s3:PutObject` on `…/nightly/*`; no managed policies (no SSM either: not asked for) |
| K9 · tags | `default_tags` with the four tags in the provider block |
| K10 · gates | All four pass; tests with at least one `expect_failures`; Trivy ignores above the resources, each with a reason |
| K11 · role | `kirana_web` with `kirana_web_*` defaults, templates, one handler name for test + reload, `s3_object put` with `overwrite: different` and `permission: []`, `/healthz` in the nginx config |
| K12 · inventory + design | `aws_ec2` filtered on `Project` and `ManagedBy`, `keyed_groups` on `Role`, `host_key_checking = True`; `DESIGN.md` complete with a flowchart that matches the code |

Equivalent choices get full marks: a learner may write their own network module instead of the copy, use `count` for the two
subnets inside the module (not for the servers), or split the bucket into its own module. They lose points when the result breaks a
K-line (for example servers named `web-a` instead of `kirana-web-a`, or an SSM policy attached "for convenience": K8).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Marking the 30 trainer points

| Area | Full marks | Typical deductions |
|---|---|---|
| Design reasoning (15) | Every resource and key setting tied to a K-number; honest trade-offs (public subnets, no load balancer or HTTPS, SSE-S3 instead of KMS, one environment, state bucket shared with Orbit Bazaar) and what they'd do instead | −5 generic text ("Terraform is declarative"); −4 no trade-offs; −3 the layout table misses folders or reasons |
| Security thinking (10) | Each control with the risk it removes; every accepted Trivy risk justified; the credential story end to end (SSO for Terraform, instance role for the servers, no ACL, pinned host keys) | −4 "it's secure" without risks; −3 Trivy ignores without reasons; −3 no explanation of how the backup reaches S3 without keys |
| Clarity (5) | The flowchart matches the code; section 7 is an exact, ordered command list from a fresh clone, including destroy | −2 diagram shows things that don't exist (a load balancer, a NAT gateway); −2 section 7 without commands |

**Fast grading:** open `evidence/live-result.txt` and `evidence/destroyed-result.txt` first (both must show `Result: PASS` and a proof
code; ask for a rerun if the screenshot's proof code differs), then `DESIGN.md` sections 2 and 4 side by side with
`modules/kirana-web/main.tf`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Common mistakes (and the `check.sh` line that catches them)

| Mistake | Caught by |
|---|---|
| Backend key `prod/terraform.tfstate` or `envs/prod/…` (copied from `ob-infra`) | *K1 remote state, S3 locking, encrypted* |
| `.terraform.lock.hcl` not committed, or `terraform.tfstate` committed by `git add -A` without the `.gitignore` | *K2 pins, lock file in Git, no state/plans/IPs* |
| The admin IP in `terraform.tfvars` and committed | *K2* (the servers' IPs and committed `.tfvars` are refused) |
| Validations only on `instance_type`; outputs as lists | *K3 module kirana-web: 2+ validations, outputs* (and `pin-hostkeys.sh` fails on lists) |
| `az_count = 1`, or the private subnets left on with `enable_private = true` but no public second zone | *K4 VPC 10.80.0.0/16, public subnets in 2 AZs* |
| `Name = "web-a"`, a third server, or `t3.small` | *K5 2 servers: names, t3.micro, IMDSv2, encrypted* |
| SSH from `0.0.0.0/0` "for testing", or an extra port (443 with no listener, 8080) | *K6 SSH only from a /32, HTTP 80, nothing else* |
| Lifecycle as one rule with both actions but no `nightly/` filter, or 30 and 90 swapped | *K7 backups bucket: private, versioned, lifecycle* |
| `s3:*`, `Resource: "*"`, `AmazonS3FullAccess`, or `AmazonSSMManagedInstanceCore` attached | *K8 servers' role: least privilege on nightly/* |
| `Owner` hard-coded instead of `var.owner` (from `TF_VAR_owner`, the GitHub login) | *K9 default_tags on 10+ resources* |
| Tests that only assert, with no `expect_failures`; Trivy findings neither fixed nor ignored | *K10 gates: fmt, test, validate, trivy* |
| Backup with `permission` left at the default (`AccessDenied` on `PutObjectAcl`), or GetObject on the bucket ARN | *K11 both pages, /healthz, version hidden, backups* |
| A timestamp in the page template (`{{ ansible_date_time.iso8601 }}`): every run changes the file | *K11 idempotent (--check) and lint, code pushed* |
| `host_key_checking = False` in `ansible.cfg`, or `ansible_ssh_common_args: -o StrictHostKeyChecking=no` in `group_vars` | *K12 aws_ec2 inventory, host key checking on* |
| `terraform destroy` run, but the state object deleted by hand "to clean up" | *State kept, and empty (everything destroyed)* |
| Bucket not empty and no `force_destroy`: destroy stopped halfway | *Backups bucket and key pair gone* |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Reference solution

Run on your laptop **after** the assignment's Start-here block (in your own trainer account). It writes the reference code and
`DESIGN.md` into `kirana-iac`, runs the gates, and pushes. Then do Parts 3 and 4 of the brief with it (plan: **20 to add**). Expected:
**60/60** live, S1 and S2 ✅, then **10/10** with `--destroyed`.

<details>
<summary>🔑 <b>Click to view</b> — <code>build-reference.sh</code> (trainer only)</summary>

````bash
cat > ~/codekerdos/labs/assignment-p7/build-reference.sh.tmp <<'BUILD_REF'
#!/usr/bin/env bash
# Trainer only: writes the Assignment Phase 7 reference solution into kirana-iac, runs the gates, commits and pushes.
set -euo pipefail
. "$HOME/codekerdos/labs/tf-env.sh" >/dev/null
export PATH="$HOME/.local/bin:$PATH"
R="$HOME/codekerdos/labs/assignment-p7/kirana-iac"
[ -d "$R/.git" ] && [ -f "$R/modules/network/main.tf" ] || { echo "kirana-iac missing: run the Start-here block first"; exit 1; }
mkdir -p "$R/modules/kirana-web/tests" "$R/envs/prod" "$R/ansible/inventory" "$R/ansible/roles/kirana_web/defaults" \
  "$R/ansible/roles/kirana_web/tasks" "$R/ansible/roles/kirana_web/handlers" "$R/ansible/roles/kirana_web/templates" "$R/ansible/roles/kirana_web/meta"
rm -f "$R/envs/prod/.gitkeep" "$R/modules/kirana-web/tests/.gitkeep" "$R/ansible/inventory/.gitkeep" "$R/ansible/roles/.gitkeep"
cat > "$R/modules/kirana-web/versions.tf" <<'REF'
terraform {
  required_version = ">= 1.9"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 6.0"
    }
  }
}
REF
cat > "$R/modules/kirana-web/variables.tf" <<'REF'
variable "name" {
  description = "Prefix for every resource name, for example \"kirana\"."
  type        = string
}

variable "vpc_id" {
  description = "VPC to put the servers in."
  type        = string
}

variable "subnet_ids" {
  description = "Public subnets to spread the servers over (round robin)."
  type        = list(string)

  validation {
    condition     = length(var.subnet_ids) >= 2
    error_message = "Give at least two subnets, so the servers can sit in two Availability Zones."
  }
}

variable "servers" {
  description = "Servers to run: name => index of the subnet, for example { web-a = 0, web-b = 1 }."
  type        = map(number)

  validation {
    condition     = length(var.servers) >= 1 && length(var.servers) <= 4
    error_message = "Run between 1 and 4 servers."
  }
}

variable "instance_type" {
  description = "EC2 instance type (x86_64)."
  type        = string
  default     = "t3.micro"

  validation {
    condition     = contains(["t3.micro", "t3.small"], var.instance_type)
    error_message = "instance_type must be t3.micro or t3.small."
  }
}

variable "key_name" {
  description = "EC2 key pair for SSH."
  type        = string
}

variable "admin_cidr" {
  description = "The one address allowed to SSH in, as a /32."
  type        = string

  validation {
    condition     = can(cidrnetmask(var.admin_cidr)) && endswith(var.admin_cidr, "/32")
    error_message = "admin_cidr must be a single address as a /32, for example 203.0.113.7/32."
  }
}

variable "backup_bucket_arn" {
  description = "ARN of the backups bucket; the servers may write only under nightly/."
  type        = string

  validation {
    condition     = startswith(var.backup_bucket_arn, "arn:aws:s3:::")
    error_message = "backup_bucket_arn must be an S3 bucket ARN (arn:aws:s3:::name)."
  }
}
REF
cat > "$R/modules/kirana-web/main.tf" <<'REF'
data "aws_ssm_parameter" "ubuntu" {
  name = "/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id"
}

# Accepted risks (Trivy): AVD-AWS-0107 a public storefront, so port 80 is open to the internet;
# AVD-AWS-0104 the servers need apt mirrors and the S3 API (production: VPC endpoints and an egress proxy).
#trivy:ignore:AVD-AWS-0107
#trivy:ignore:AVD-AWS-0104
resource "aws_security_group" "web" {
  name_prefix = "${var.name}-web-"
  description = "Kirana web: SSH from the admin /32, HTTP from anywhere"
  vpc_id      = var.vpc_id

  ingress {
    description = "SSH from the admin address only"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.admin_cidr]
  }

  ingress {
    description = "HTTP storefront"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    description = "Outbound: package updates and the S3 API"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = { Name = "${var.name}-web" }

  lifecycle {
    create_before_destroy = true
  }
}

data "aws_iam_policy_document" "assume" {
  statement {
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

# Least privilege: list the backups bucket, read and write objects under nightly/ only. No delete, no other bucket.
data "aws_iam_policy_document" "backup" {
  statement {
    sid       = "ListBackups"
    actions   = ["s3:ListBucket"]
    resources = [var.backup_bucket_arn]
  }

  statement {
    sid       = "WriteNightly"
    actions   = ["s3:GetObject", "s3:PutObject"]
    resources = ["${var.backup_bucket_arn}/nightly/*"]
  }
}

resource "aws_iam_role" "web" {
  name_prefix        = "${var.name}-web-"
  assume_role_policy = data.aws_iam_policy_document.assume.json
}

resource "aws_iam_role_policy" "backup" {
  name   = "nightly-backups"
  role   = aws_iam_role.web.id
  policy = data.aws_iam_policy_document.backup.json
}

resource "aws_iam_instance_profile" "web" {
  name_prefix = "${var.name}-web-"
  role        = aws_iam_role.web.name
}

resource "aws_instance" "this" {
  for_each = var.servers

  ami                    = data.aws_ssm_parameter.ubuntu.insecure_value
  instance_type          = var.instance_type
  subnet_id              = var.subnet_ids[each.value % length(var.subnet_ids)]
  vpc_security_group_ids = [aws_security_group.web.id]
  key_name               = var.key_name
  iam_instance_profile   = aws_iam_instance_profile.web.name

  metadata_options {
    http_endpoint               = "enabled"
    http_tokens                 = "required"
    http_put_response_hop_limit = 1
  }

  root_block_device {
    volume_type = "gp3"
    volume_size = 10
    encrypted   = true
  }

  credit_specification {
    cpu_credits = "standard"
  }

  tags = { Name = "${var.name}-${each.key}", Role = "web" }

  lifecycle {
    ignore_changes = [ami]

    postcondition {
      condition     = self.public_ip != ""
      error_message = "${each.key} got no public IP: use a public subnet."
    }
  }
}
REF
cat > "$R/modules/kirana-web/outputs.tf" <<'REF'
output "instance_ids" {
  description = "Instance IDs by server name."
  value       = { for k, i in aws_instance.this : k => i.id }
}

output "public_ips" {
  description = "Public IPv4 addresses by server name."
  value       = { for k, i in aws_instance.this : k => i.public_ip }
}

output "security_group_id" {
  description = "The servers' security group."
  value       = aws_security_group.web.id
}

output "role_name" {
  description = "The IAM role the servers run as."
  value       = aws_iam_role.web.name
}
REF
cat > "$R/modules/kirana-web/tests/kirana_web.tftest.hcl" <<'REF'
# No AWS needed: the provider and its data sources are mocked.
mock_provider "aws" {
  mock_data "aws_ssm_parameter" {
    defaults = {
      insecure_value = "ami-0123456789abcdef0"
    }
  }

  mock_data "aws_iam_policy_document" {
    defaults = {
      json = "{\"Version\":\"2012-10-17\",\"Statement\":[]}"
    }
  }
}

variables {
  name       = "test"
  vpc_id     = "vpc-0123456789abcdef0"
  subnet_ids = ["subnet-0aaaaaaaaaaaaaaaa", "subnet-0bbbbbbbbbbbbbbbb"]
  servers = {
    web-a = 0
    web-b = 1
  }
  key_name          = "test-key"
  admin_cidr        = "203.0.113.7/32"
  backup_bucket_arn = "arn:aws:s3:::kirana-backups-test"
}

run "secure_servers" {
  command = plan

  assert {
    condition     = alltrue([for i in aws_instance.this : i.metadata_options[0].http_tokens == "required" && i.root_block_device[0].encrypted])
    error_message = "Every server must require IMDSv2 and have an encrypted root disk."
  }

  assert {
    condition     = aws_instance.this["web-a"].subnet_id != aws_instance.this["web-b"].subnet_id
    error_message = "web-a and web-b must be in different subnets."
  }

  assert {
    condition     = aws_instance.this["web-a"].tags["Name"] == "test-web-a"
    error_message = "Servers must be named <name>-<server>."
  }
}

run "rejects_wide_ssh" {
  command = plan

  variables {
    admin_cidr = "10.0.0.0/8"
  }

  expect_failures = [var.admin_cidr]
}

run "rejects_one_subnet" {
  command = plan

  variables {
    subnet_ids = ["subnet-0aaaaaaaaaaaaaaaa"]
  }

  expect_failures = [var.subnet_ids]
}
REF
cat > "$R/envs/prod/versions.tf" <<'REF'
terraform {
  required_version = "~> 1.17.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.75.0"
    }
    http = {
      source  = "hashicorp/http"
      version = "~> 3.6.0"
    }
  }

  # bucket comes from: terraform init -backend-config="bucket=$STATE_BUCKET"
  backend "s3" {
    key          = "kirana/prod/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}

provider "aws" {
  region = "ap-south-1"

  default_tags {
    tags = {
      Project     = "kirana-express"
      Environment = "prod"
      Owner       = var.owner
      ManagedBy   = "terraform"
    }
  }
}
REF
cat > "$R/envs/prod/variables.tf" <<'REF'
variable "owner" {
  description = "Your GitHub user name (tf-env.sh sets TF_VAR_owner)."
  type        = string
}

variable "admin_cidr" {
  description = "Your public IP as a /32 (tf-env.sh sets TF_VAR_admin_cidr)."
  type        = string
}

variable "ssh_public_key" {
  description = "Public half of ~/.ssh/ob-iac (tf-env.sh sets TF_VAR_ssh_public_key)."
  type        = string
}
REF
cat > "$R/envs/prod/main.tf" <<'REF'
data "aws_caller_identity" "current" {}

locals {
  name = "kirana"
}

resource "aws_key_pair" "admin" {
  key_name_prefix = "${local.name}-"
  public_key      = var.ssh_public_key
}

module "network" {
  source = "../../modules/network"

  name           = local.name
  cidr           = "10.80.0.0/16"
  az_count       = 2
  enable_private = false
}

# ── Backups: private, versioned, encrypted, with a lifecycle so old copies don't pile up.
# Accepted risk (Trivy AVD-AWS-0132): SSE-S3 (AES256) instead of a customer-managed KMS key, to stay at zero cost.
#trivy:ignore:AVD-AWS-0132
resource "aws_s3_bucket" "backups" {
  bucket        = "${local.name}-backups-${data.aws_caller_identity.current.account_id}"
  force_destroy = true # assignment only: production would keep backups (and use prevent_destroy)
}

resource "aws_s3_bucket_public_access_block" "backups" {
  bucket = aws_s3_bucket.backups.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_versioning" "backups" {
  bucket = aws_s3_bucket.backups.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "backups" {
  bucket = aws_s3_bucket.backups.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_s3_bucket_lifecycle_configuration" "backups" {
  bucket = aws_s3_bucket.backups.id

  rule {
    id     = "nightly-90-days"
    status = "Enabled"

    filter {
      prefix = "nightly/"
    }

    expiration {
      days = 90
    }
  }

  rule {
    id     = "old-versions-30-days"
    status = "Enabled"

    filter {}

    noncurrent_version_expiration {
      noncurrent_days = 30
    }

    abort_incomplete_multipart_upload {
      days_after_initiation = 7
    }
  }

  depends_on = [aws_s3_bucket_versioning.backups]
}

module "web" {
  source = "../../modules/kirana-web"

  name       = local.name
  vpc_id     = module.network.vpc_id
  subnet_ids = module.network.public_subnet_ids
  servers = {
    web-a = 0
    web-b = 1
  }
  key_name          = aws_key_pair.admin.key_name
  admin_cidr        = var.admin_cidr
  backup_bucket_arn = aws_s3_bucket.backups.arn
}
REF
cat > "$R/envs/prod/outputs.tf" <<'REF'
output "backup_bucket" {
  description = "The backups bucket (Ansible's kirana_web role writes under nightly/)."
  value       = aws_s3_bucket.backups.bucket
}

output "instance_ids" {
  value = module.web.instance_ids
}

output "public_ips" {
  value = module.web.public_ips
}

output "urls" {
  value = [for ip in values(module.web.public_ips) : "http://${ip}/"]
}
REF
cat > "$R/envs/prod/checks.tf" <<'REF'
# Stretch S1: after every plan and apply, Terraform asks web-a for its health page.
check "storefront_answers" {
  data "http" "health" {
    url                = "http://${module.web.public_ips["web-a"]}/healthz"
    request_timeout_ms = 5000
  }

  assert {
    condition     = data.http.health.status_code == 200
    error_message = "web-a doesn't answer /healthz: run the Ansible playbook (Part 3)."
  }
}
REF
cat > "$R/ansible/ansible.cfg" <<'REF'
[defaults]
inventory = inventory/aws_ec2.yml
remote_user = ubuntu
private_key_file = ~/.ssh/ob-iac
host_key_checking = True
interpreter_python = auto_silent
forks = 10

[ssh_connection]
# Host keys come from the EC2 console output (pin-hostkeys.sh), never from trusting the first connection.
ssh_args = -o UserKnownHostsFile=~/codekerdos/labs/ob-iac_known_hosts -o ControlMaster=auto -o ControlPersist=60s
pipelining = True
REF
cat > "$R/ansible/inventory/aws_ec2.yml" <<'REF'
# Dynamic inventory: Kirana Express servers that are running right now (boto3 + AWS credentials from tf-env.sh).
plugin: amazon.aws.aws_ec2
regions:
  - ap-south-1
filters:
  instance-state-name: running
  tag:Project: kirana-express
  tag:ManagedBy: terraform
hostnames:
  - tag:Name
keyed_groups:
  - key: tags.Role
    prefix: role
compose:
  ansible_host: public_ip_address
REF
cat > "$R/ansible/site.yml" <<'REF'
---
- name: Kirana Express storefront
  hosts: role_web
  become: true
  serial: 1                # stretch S2: one server at a time
  max_fail_percentage: 0   # stop the rollout at the first failed server
  roles:
    - role: kirana_web
  post_tasks:
    - name: The storefront answers on this server
      ansible.builtin.uri:
        url: "http://{{ ansible_host }}:{{ kirana_web_port }}/healthz"
        return_content: true
      delegate_to: localhost
      become: false
      register: kirana_health
      failed_when: kirana_health.content | trim != 'ok'
REF
cat > "$R/ansible/roles/kirana_web/defaults/main.yml" <<'REF'
---
kirana_web_shop_name: Kirana Express
kirana_web_port: 80
kirana_web_root: /var/www/kirana
kirana_web_backup_bucket: ""  # from: terraform -chdir=../envs/prod output -raw backup_bucket
kirana_web_backup_region: ap-south-1
REF
cat > "$R/ansible/roles/kirana_web/tasks/main.yml" <<'REF'
---
- name: The backups bucket is known
  ansible.builtin.assert:
    that: kirana_web_backup_bucket | length > 0
    fail_msg: "Set kirana_web_backup_bucket, for example -e kirana_web_backup_bucket=$(terraform -chdir=../envs/prod output -raw backup_bucket)"
    quiet: true
  tags: [backup]

- name: Install nginx and boto3
  ansible.builtin.apt:
    name: [nginx, python3-boto3]
    state: present
    update_cache: true
    cache_valid_time: 3600

- name: Remove the default site
  ansible.builtin.file:
    path: /etc/nginx/sites-enabled/default
    state: absent
  notify: Reload nginx

- name: Hide the nginx version
  ansible.builtin.copy:
    dest: /etc/nginx/conf.d/kirana-hardening.conf
    content: "server_tokens off;\n"
    owner: root
    group: root
    mode: "0644"
  notify: Reload nginx

- name: Site configuration
  ansible.builtin.template:
    src: kirana.conf.j2
    dest: /etc/nginx/sites-available/kirana.conf
    owner: root
    group: root
    mode: "0644"
  notify: Reload nginx

- name: Enable the site
  ansible.builtin.file:
    src: /etc/nginx/sites-available/kirana.conf
    dest: /etc/nginx/sites-enabled/kirana.conf
    state: link
  notify: Reload nginx

- name: Web root
  ansible.builtin.file:
    path: "{{ kirana_web_root }}"
    state: directory
    owner: root
    group: root
    mode: "0755"

- name: Storefront page
  ansible.builtin.template:
    src: index.html.j2
    dest: "{{ kirana_web_root }}/index.html"
    owner: root
    group: root
    mode: "0644"

- name: Nginx is running and starts at boot
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true

- name: Apply configuration changes now
  ansible.builtin.meta: flush_handlers

- name: Back up the site configuration to S3 (with the server's IAM role)
  amazon.aws.s3_object:
    bucket: "{{ kirana_web_backup_bucket }}"
    object: "nightly/{{ inventory_hostname }}/kirana.conf"
    src: /etc/nginx/sites-available/kirana.conf
    mode: put
    overwrite: different
    permission: []  # no ACL: the bucket enforces owner-only access, and the role has no s3:PutObjectAcl
    region: "{{ kirana_web_backup_region }}"
  tags: [backup]
REF
cat > "$R/ansible/roles/kirana_web/handlers/main.yml" <<'REF'
---
- name: Check the nginx configuration
  ansible.builtin.command: nginx -t
  changed_when: false
  listen: Reload nginx

- name: Reload the nginx service
  ansible.builtin.service:
    name: nginx
    state: reloaded
  listen: Reload nginx
REF
cat > "$R/ansible/roles/kirana_web/templates/kirana.conf.j2" <<'REF'
# {{ ansible_managed }}
server {
    listen {{ kirana_web_port }} default_server;
    root {{ kirana_web_root }};
    index index.html;

    location = /healthz {
        default_type text/plain;
        return 200 "ok\n";
    }
}
REF
cat > "$R/ansible/roles/kirana_web/templates/index.html.j2" <<'REF'
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>{{ kirana_web_shop_name }}</title></head>
<body>
<h1>{{ kirana_web_shop_name }}</h1>
<p>Fresh groceries, delivered in 30 minutes.</p>
<p><small>Served by {{ inventory_hostname }}</small></p>
</body>
</html>
REF
cat > "$R/ansible/roles/kirana_web/meta/main.yml" <<'REF'
---
galaxy_info:
  author: kirana-express
  description: Kirana Express storefront on nginx, with configuration backups to S3
  license: MIT
  min_ansible_version: "2.21"
  platforms:
    - name: Ubuntu
      versions:
        - noble
dependencies: []
REF
cat > "$R/DESIGN.md" <<'REF'
# Kirana Express on AWS — Infrastructure as Code Design

> Assignment Phase 7. Reference answer (trainer copy).

## 1. Context and requirements
Kirana Express is a neighbourhood grocery chain launching an online storefront. Their IT team is one engineer, so the environment
must be rebuilt or removed from Git in minutes and be hard to get wrong. Terraform builds the infrastructure and Ansible configures the
servers. The requirements are: remote, locked, encrypted state under `kirana/prod/` (K1); pinned Terraform and provider versions with
the lock file committed and nothing sensitive in Git (K2); our own `kirana-web` module with validations and outputs (K3); a VPC
`10.80.0.0/16` with public subnets in two zones (K4); two hardened t3.micro servers, one per zone (K5); SSH only from the admin's
`/32` (K6); a private, versioned, encrypted backups bucket with a lifecycle (K7); a least-privilege role for the servers (K8); default
tags on every resource (K9); formatting, validation, tests and a security scan that pass (K10); an idempotent, lint-clean Ansible role
that serves the page and backs up its configuration (K11); a tag-based inventory with host key checking on, and this document (K12).

## 2. Architecture
```mermaid
flowchart LR
  admin[Admin laptop: Terraform + Ansible] -->|SSO temporary credentials| aws[AWS APIs]
  admin -->|SSH from /32, pinned host keys| a
  admin -->|SSH from /32, pinned host keys| b
  aws --> state[(State bucket kirana/prod + lock)]
  subgraph vpc[VPC 10.80.0.0/16]
    subgraph az1[ap-south-1a public subnet]
      a[kirana-web-a nginx]
    end
    subgraph az2[ap-south-1b public subnet]
      b[kirana-web-b nginx]
    end
  end
  users[Customers] -->|HTTP 80| a
  users -->|HTTP 80| b
  a -->|instance role, PutObject nightly/| backups[(kirana-backups bucket)]
  b -->|instance role, PutObject nightly/| backups
```

Terraform, run from the admin laptop with temporary SSO credentials, creates everything inside the VPC plus the backups bucket and
keeps its state in the shared state bucket with a lock file. Ansible connects to the two servers over SSH from the same `/32` the
security group allows, with host keys pinned from the EC2 console. Each server writes its configuration backup to the bucket through
its own IAM role, so no key exists anywhere.

## 3. Terraform layout
| Folder or file | What it holds | Why |
|---|---|---|
| `modules/network` | VPC, default security group locked down, internet gateway, public subnets per AZ, routes | Reused from Orbit Bazaar, already tested |
| `modules/kirana-web` | Security group, IAM role, inline policy, instance profile, instances | One place for the server's security rules; validations stop unsafe input |
| `modules/kirana-web/tests` | Three `terraform test` runs with a mocked provider | Prove IMDSv2, encryption, two subnets, and that wide SSH and one subnet are rejected |
| `envs/prod/versions.tf` | Version pins, S3 backend with `use_lockfile`, provider with `default_tags` | One state per environment; consistent tags |
| `envs/prod/main.tf` | Key pair, network and web modules, backups bucket and its settings | The environment's composition |
| `envs/prod/.terraform.lock.hcl` | Exact provider versions and checksums | Every machine installs the same, verified providers |

The servers are a module because their security settings belong together and must be the same in every environment. The state key
`kirana/prod/terraform.tfstate` keeps Kirana's state apart from Orbit Bazaar's in the same bucket; the lock file `.tflock` beside it
stops two applies at once.

## 4. Security
SSH is open only to the admin's `/32`, and the module refuses anything wider, so password-guessing bots never reach port 22. IMDSv2 is
required, which blocks the server-side request forgery attacks that steal instance credentials through IMDSv1. Root disks are
encrypted, so a snapshot or a disposed disk reveals nothing. The backups bucket blocks every form of public access, is versioned (a bad
write can be undone) and encrypted, and its lifecycle deletes old copies so costs and exposure don't grow. The servers' role can only
list the bucket and read or write under `nightly/`; it cannot delete, read other prefixes or touch any other service, so a compromised
server can't wipe the backups or spread. There are no access keys anywhere: Terraform uses SSO session credentials, the servers use
their instance role, and the backup task sends no ACL. Host keys are pinned from the console, so a man-in-the-middle can't impersonate
a server. Accepted Trivy risks: AVD-AWS-0107 (port 80 open to the world: it's a public shop), AVD-AWS-0104 (unrestricted egress:
the servers need apt and the S3 API; production would use VPC endpoints), AVD-AWS-0164 (public subnets: there's no load balancer
yet), and AVD-AWS-0132 (SSE-S3 instead of a customer-managed KMS key, to stay at zero cost). Each is recorded above its resource.

## 5. Configuration with Ansible
The role `kirana_web` installs nginx and boto3 in one apt task with a one-hour cache, removes the default site, hides the nginx
version, renders the site configuration and the page from templates, enables the site with a link, and makes sure nginx runs. Every
file task notifies one handler name that first tests the configuration with `nginx -t` and then reloads, so a bad template never
reaches a running server and nothing restarts on a quiet run. The backup uses `amazon.aws.s3_object` in `put` mode with
`overwrite: different`, so it uploads only when the configuration changed: together with the templates, that keeps a second run at
`changed=0`. The `aws_ec2` inventory asks AWS for running instances tagged `Project=kirana-express` and builds the group `role_web`
from the `Role` tag, so new servers are found without typing IPs. boto3 on the server gets temporary credentials from the instance role
through IMDSv2.

## 6. Quality gates
`terraform fmt -check -recursive` keeps diffs readable. `terraform validate` checks references and types in both modules and the root.
`terraform test` runs three plans against a mocked provider: secure defaults, a rejected `10.0.0.0/8` admin range and a rejected single
subnet; a refactor that weakened either validation would fail here before any plan reached AWS. `trivy config --severity HIGH,CRITICAL` found the
four risks listed in section 4; I accepted them with reasons. `ansible-lint --profile production` asked me to prefix role variables
and to name every task.

## 7. Build, change and destroy
From a fresh clone: `source ~/codekerdos/labs/tf-env.sh`; in `envs/prod`, `terraform init -backend-config="bucket=$STATE_BUCKET"`,
`terraform plan -out=tfplan` (20 to add), `terraform apply tfplan` (about 2 minutes); `~/codekerdos/labs/pin-hostkeys.sh .`; in
`ansible`, `ansible-playbook site.yml -e kirana_web_backup_bucket=$(terraform -chdir=../envs/prod output -raw backup_bucket)` (about 3
minutes), then again with `--check` to prove `changed=0`. To change the page, edit `index.html.j2`, commit, and run the playbook: the
play goes one server at a time. To remove everything: `terraform destroy` in `envs/prod` (about 2 minutes) and
`check.sh --destroyed`.

## 8. Production gaps and cost
For real production I would add an Application Load Balancer with an ACM certificate for HTTPS and move the servers into private
subnets behind it, with VPC endpoints for S3; build the servers from an image with an Auto Scaling group across both zones; run plan
and apply from GitHub Actions with OIDC roles and an approved environment; put prod in its own AWS account; use a customer-managed KMS
key for the bucket and enable access logging; and add CloudWatch alarms on the health check. The build window ran two t3.micro
servers and two public IPv4 addresses for about two and a half hours, roughly ₹8, plus a few paise for S3; everything was destroyed the
same day.
REF
cd "$R"
terraform fmt -check -recursive && echo "✔ fmt"
terraform -chdir=modules/kirana-web init -backend=false >/dev/null && terraform -chdir=modules/kirana-web test | tail -1
terraform -chdir=envs/prod init -backend-config="bucket=$STATE_BUCKET" >/dev/null && terraform -chdir=envs/prod validate
~/.local/bin/trivy config --quiet --severity HIGH,CRITICAL --exit-code 1 . && echo "✔ trivy: no open HIGH/CRITICAL"
(cd ansible && ansible-lint --profile production site.yml roles | tail -1)
git add -A && git status --short
git commit -qm "KE-701: reference solution" && git push -q && echo "✔ pushed"
BUILD_REF
mv ~/codekerdos/labs/assignment-p7/build-reference.sh.tmp ~/codekerdos/labs/assignment-p7/build-reference.sh && chmod +x ~/codekerdos/labs/assignment-p7/build-reference.sh && echo "✔ build-reference.sh created"
~/codekerdos/labs/assignment-p7/build-reference.sh
````

</details>

✅ **Checkpoint:** `✔ fmt`; `Success! 3 passed, 0 failed.`; `Success! The configuration is valid.`; `✔ trivy`; lint `passed`; the
commit includes `envs/prod/.terraform.lock.hcl`; `✔ pushed`.

> 💡 If Trivy reports an ID that isn't ignored in the reference (rule sets change), check whether it's a real problem or an accepted
> risk, add the ignore with a reason, and tell the learners which ID to expect.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Stretch: what good looks like

| # | Full marks (5 each) | Don't award |
|---|---|---|
| S1 | A `check` block with a scoped `data "http"` on `/healthz`, the `http` provider pinned `~> 3.6.0` and in the lock file; the learner shows the warning when nginx is stopped | A `data "http"` outside a `check` block (a failure would break every plan) |
| S2 | `serial: 1` and `max_fail_percentage: 0` with the post-task health check | `serial` without a health check (a broken server isn't detected) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Discussion questions for the review

1. Kirana asks for a staging environment tomorrow. What do you copy, what do you change, and what must never be shared with prod?
   (Expected: a new root `envs/staging` with its own backend key and CIDR; ideally another account.)
2. Your laptop is lost. What does an attacker get, and what do you do? (Expected: an SSO session that expires; revoke sessions in IAM
   Identity Center; rotate the SSH key with a new key pair and `terraform apply`; the vault password if they kept one.)
3. A teammate wants SSM Session Manager instead of SSH. What changes in Terraform and Ansible? (The SSM managed policy on the role, no
   port 22, the `amazon.aws.aws_ssm` connection plugin, and an S3 bucket for its file transfers.)
4. Why does `check.sh --destroyed` require the state file to still exist? (It's the proof that Terraform destroyed what it created;
   deleting state hides leftovers instead of removing them.)
