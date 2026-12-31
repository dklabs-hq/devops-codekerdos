# 0703 — Modules: a VPC and Web Servers

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 7 · Infrastructure as Code | 42 · Terraform Modules | ⭐ Core 60 min · 🚀 Stretch 10 min | 🟢 About ₹2: two t3.micro servers and two public IPs for about an hour (Free plan types), then destroyed | Terraform 1.17.3, AWS CLI, `curl` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Copy-pasting 200 lines of VPC code into every project means 20 copies to fix when one is wrong. A **module** is a folder of `.tf`
files with **inputs** (variables) and **outputs**: write the network once, review it once, and call it from every configuration.

| Idea | What it means | Here |
|---|---|---|
| **Root module** | The folder you run `terraform` in | `stacks/web-0703` |
| **Child module** | A folder the root calls with `module "…" { source = … }` | `modules/network`, `modules/web-server` |
| **Interface** | A module's variables (with types, defaults, validation) and outputs: everything a caller may know | `cidr`, `servers` → `vpc_id`, `public_ips` |
| **`for_each`** | One resource per key of a map or set; each instance is addressed by its **key** | `aws_subnet.public["ap-south-1a"]`, `aws_instance.this["web-a"]` |
| **`count`** | N copies addressed by **index** `[0]`, `[1]`…; fine for "0 or 1", risky for lists (the Fix-it) | `aws_route_table.private[0]` |
| **`dynamic` block** | Repeats a nested block from a list | One `ingress` rule per web port |
| **Conditional** | `condition ? a : b` | Private subnets only when `enable_private = true` |

```text
 stacks/web-0703 (root) ──► module "network"     ──► VPC 10.73.0.0/16, IGW, 2 public + 2 private /24 subnets in 2 AZs
                        └─► module "web"         ──► security group, IAM role + profile, 2 × EC2 (IMDSv2, encrypted disk)
                              ▲ inputs: vpc_id = module.network.vpc_id, subnet_ids = module.network.public_subnet_ids
```

> 💡 **Analogy:** a module is a **flat-pack furniture design**: the factory (module author) decides how the parts fit; you (the
> caller) only pick the size and colour (variables) and get the finished cupboard with its handles where you expect them (outputs).

![Modules: the root configuration stacks/web-0703 calls the network module (VPC, internet gateway, public and private subnets in two Availability Zones, route tables, a locked default security group) and passes its outputs vpc_id and public_subnet_ids into the web-server module (security group open to your IP for SSH and to everyone on port 80, IAM role and instance profile, two EC2 instances keyed web-a and web-b)](images/0703-modules.svg)

### Your scenario

> 🎫 **Ticket OB-7031 · from Meera:** "Every team is building its own VPC by hand, all slightly different. Write one network
> module and one web-server module, secure by default, and prove them with two web servers in two Availability Zones."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Design a module interface: typed variables with validation and defaults, and outputs
- Build a VPC with public and private subnets across Availability Zones using `for_each` and `cidrsubnet`
- Build hardened EC2 servers: IMDSv2 only, encrypted disks, SSH from your IP only, an instance profile, an AMI from SSM
- Call modules from a root configuration and wire one module's outputs into another's inputs
- Explain why `for_each` with keys is safer than `count` with a list, and migrate with `moved` blocks

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0702](../session-41-terraform-fundamentals/0702-state-in-production.md) | `aws s3 ls \| grep tfstate` shows your state bucket |
| Public IP known | `source ~/codekerdos/labs/tf-env.sh` prints `admin IP x.x.x.x/32` (it changes when you change networks: source it again) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0703
cat > ~/codekerdos/labs/0703/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0703 — Start here. Checks Terraform, AWS and the state bucket, updates ob-infra, creates the module folders.
# Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0703"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
LABS="$HOME/codekerdos/labs"
command -v terraform >/dev/null 2>&1 || { echo "  ✖ terraform not found → lab 0701, Step 0 (then open a new terminal)"; exit 1; }
[ "$(terraform version 2>/dev/null | head -1)" = "Terraform v1.17.3" ] || { echo "  ✖ expected Terraform v1.17.3 → lab 0701, Step 0"; exit 1; }
[ -f "$LABS/tf-env.sh" ] || { echo "  ✖ $LABS/tf-env.sh not found → lab 0701, Step 0"; exit 1; }
. "$LABS/tf-env.sh" >/dev/null || { echo "  ✖ tf-env.sh failed → run:  aws login --remote   then paste this block again"; exit 1; }
ok "Terraform v1.17.3 · AWS …${ACCOUNT: -4} · admin IP $TF_VAR_admin_cidr"
INFRA="$LABS/ob-infra"
if [ -d "$INFRA/.git" ]; then git -C "$INFRA" switch -q main && git -C "$INFRA" pull -q --ff-only && ok "ob-infra updated"
else gh repo clone "$GHUSER/ob-infra" "$INFRA" -- -q && ok "cloned $GHUSER/ob-infra"; fi
aws s3api head-bucket --bucket "$STATE_BUCKET" 2>/dev/null || { echo "  ✖ state bucket $STATE_BUCKET not found → lab 0702, Step 1"; exit 1; }
ok "state bucket $STATE_BUCKET"
mkdir -p "$INFRA/modules/network/tests" "$INFRA/modules/web-server" "$INFRA/stacks/web-0703" "$INFRA/stacks/teams-ravi"
ok "folders modules/network, modules/web-server, stacks/web-0703"
echo "READY — run: source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra"
START_SH
mv ~/codekerdos/labs/0703/start-lab.sh.tmp ~/codekerdos/labs/0703/start-lab.sh && chmod +x ~/codekerdos/labs/0703/start-lab.sh && ~/codekerdos/labs/0703/start-lab.sh
```

</details>

✅ **Checkpoint:** `state bucket ob-tfstate-…`, `folders …`, `READY`.

---

### ⭐ Step 1 — The Network Module

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/modules/network
cat > versions.tf <<'EOF'
terraform {
  required_version = ">= 1.9"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 6.0"
    }
  }
}
EOF
cat > variables.tf <<'EOF'
variable "name" {
  description = "Prefix for every resource name, for example \"ob-dev\"."
  type        = string
}

variable "cidr" {
  description = "IPv4 range of the VPC, a /16 such as 10.70.0.0/16."
  type        = string

  validation {
    condition     = can(cidrnetmask(var.cidr)) && endswith(var.cidr, "/16")
    error_message = "cidr must be a valid IPv4 /16, for example 10.70.0.0/16."
  }
}

variable "az_count" {
  description = "How many Availability Zones to spread the subnets over."
  type        = number
  default     = 2

  validation {
    condition     = var.az_count >= 1 && var.az_count <= 3
    error_message = "az_count must be 1, 2 or 3."
  }
}

variable "enable_private" {
  description = "Also create private subnets (no internet route) for databases and internal services."
  type        = bool
  default     = true
}

variable "tags" {
  description = "Extra tags for every resource (on top of the provider's default_tags)."
  type        = map(string)
  default     = {}
}
EOF
cat > main.tf <<'EOF'
data "aws_availability_zones" "available" {
  state = "available"
}

locals {
  azs = slice(sort(data.aws_availability_zones.available.names), 0, var.az_count)

  # One /24 per Availability Zone: public 10.x.0-2.0/24, private 10.x.10-12.0/24
  public_subnets  = { for i, az in local.azs : az => cidrsubnet(var.cidr, 8, i) }
  private_subnets = var.enable_private ? { for i, az in local.azs : az => cidrsubnet(var.cidr, 8, i + 10) } : {}
}

resource "aws_vpc" "this" {
  cidr_block           = var.cidr
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = merge(var.tags, { Name = var.name })
}

# The default security group allows all traffic between its members: remove every rule from it.
resource "aws_default_security_group" "this" {
  vpc_id = aws_vpc.this.id

  tags = merge(var.tags, { Name = "${var.name}-default-locked" })
}

resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id

  tags = merge(var.tags, { Name = var.name })
}

# Accepted risk (Trivy AVD-AWS-0164): public web subnets by design; the servers need public IPs (no load balancer or NAT here).
#trivy:ignore:AVD-AWS-0164
resource "aws_subnet" "public" {
  for_each = local.public_subnets

  vpc_id                  = aws_vpc.this.id
  cidr_block              = each.value
  availability_zone       = each.key
  map_public_ip_on_launch = true

  tags = merge(var.tags, { Name = "${var.name}-public-${each.key}", Tier = "public" })
}

resource "aws_subnet" "private" {
  for_each = local.private_subnets

  vpc_id                  = aws_vpc.this.id
  cidr_block              = each.value
  availability_zone       = each.key
  map_public_ip_on_launch = false

  tags = merge(var.tags, { Name = "${var.name}-private-${each.key}", Tier = "private" })
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.this.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.this.id
  }

  tags = merge(var.tags, { Name = "${var.name}-public" })
}

resource "aws_route_table_association" "public" {
  for_each = aws_subnet.public

  subnet_id      = each.value.id
  route_table_id = aws_route_table.public.id
}

# Private subnets get a route table with no internet route. A NAT gateway would add one (about $0.06/hour + data).
resource "aws_route_table" "private" {
  count = var.enable_private ? 1 : 0

  vpc_id = aws_vpc.this.id

  tags = merge(var.tags, { Name = "${var.name}-private" })
}

resource "aws_route_table_association" "private" {
  for_each = aws_subnet.private

  subnet_id      = each.value.id
  route_table_id = aws_route_table.private[0].id
}
EOF
cat > outputs.tf <<'EOF'
output "vpc_id" {
  description = "ID of the VPC."
  value       = aws_vpc.this.id
}

output "azs" {
  description = "The Availability Zones used, in order."
  value       = local.azs
}

output "public_subnet_ids" {
  description = "Public subnet IDs, in Availability Zone order."
  value       = [for az in local.azs : aws_subnet.public[az].id]
}

output "private_subnet_ids" {
  description = "Private subnet IDs, in Availability Zone order (empty when enable_private = false)."
  value       = [for az in sort(keys(aws_subnet.private)) : aws_subnet.private[az].id]
}

output "public_subnet_cidrs" {
  description = "Public subnet ranges by Availability Zone."
  value       = { for az, s in aws_subnet.public : az => s.cidr_block }
}
EOF
terraform fmt -check && terraform init -backend=false >/dev/null && terraform validate
```

| Piece | Why |
|---|---|
| `version = ">= 6.0"` (a **lower** bound only) | A shared module shouldn't force one exact provider: the **root** pins it (and its lock file) |
| `validation` on `cidr` and `az_count` | A wrong input fails at `plan` with a clear message, not halfway through an apply |
| `slice(sort(…names), 0, var.az_count)` | The first N Availability Zones, in a stable order |
| `{ for i, az in local.azs : az => cidrsubnet(var.cidr, 8, i) }` | A map `ap-south-1a => 10.73.0.0/24`, `ap-south-1b => 10.73.1.0/24`: `cidrsubnet` carves a /24 out of the /16 |
| `for_each = local.public_subnets` | One subnet per AZ, addressed `aws_subnet.public["ap-south-1a"]` |
| `aws_default_security_group` with no rules | Every VPC has a default group that allows its members to talk freely; this **removes** those rules |
| `count = var.enable_private ? 1 : 0` | The classic "optional resource": 1 or 0 copies |
| Private route table with **no** internet route | Private subnets are for databases later; a NAT gateway would cost about $0.06/hour + data |

✅ **Checkpoint:** `Success! The configuration is valid.`

---

### ⭐ Step 2 — The Web-Server Module

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/modules/web-server
cat > versions.tf <<'EOF'
terraform {
  required_version = ">= 1.9"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 6.0"
    }
  }
}
EOF
cat > variables.tf <<'EOF'
variable "name" {
  description = "Prefix for every resource name, for example \"ob-dev\"."
  type        = string
}

variable "vpc_id" {
  description = "VPC to put the servers in."
  type        = string
}

variable "subnet_ids" {
  description = "Subnets to spread the servers over (round robin)."
  type        = list(string)

  validation {
    condition     = length(var.subnet_ids) > 0
    error_message = "Give at least one subnet."
  }
}

variable "servers" {
  description = "Servers to run: name => index of the subnet to put it in, for example { web-a = 0, web-b = 1 }."
  type        = map(number)
}

variable "instance_type" {
  description = "EC2 instance type (x86_64 only: the AMI is amd64)."
  type        = string
  default     = "t3.micro"

  validation {
    condition     = contains(["t3.micro", "t3.small", "t3.medium"], var.instance_type)
    error_message = "instance_type must be t3.micro, t3.small or t3.medium (Free plan and budget friendly)."
  }
}

variable "key_name" {
  description = "Name of the EC2 key pair for SSH."
  type        = string
}

variable "admin_cidr" {
  description = "The only range allowed to SSH in: your public IP as a /32 (tf-env.sh sets TF_VAR_admin_cidr)."
  type        = string

  validation {
    condition     = can(cidrnetmask(var.admin_cidr)) && var.admin_cidr != "0.0.0.0/0"
    error_message = "admin_cidr must be a valid range and never 0.0.0.0/0, for example 203.0.113.7/32."
  }
}

variable "web_ports" {
  description = "TCP ports open for web traffic."
  type        = list(number)
  default     = [80]
}

variable "web_cidrs" {
  description = "Who may reach the web ports."
  type        = list(string)
  default     = ["0.0.0.0/0"]
}

variable "user_data" {
  description = "Boot script (cloud-init). null = none: Ansible configures the servers."
  type        = string
  default     = null
}

variable "root_volume_size" {
  description = "Root disk size in GiB (gp3, encrypted)."
  type        = number
  default     = 10
}

variable "termination_protection" {
  description = "Turn on EC2 termination protection (use it in production)."
  type        = bool
  default     = false
}

variable "extra_policy_json" {
  description = "Optional IAM policy (JSON) added to the servers' role, for example read access to a bucket."
  type        = string
  default     = null
}

variable "tags" {
  description = "Extra tags for every resource."
  type        = map(string)
  default     = {}
}
EOF
cat > main.tf <<'EOF'
# Canonical publishes the current Ubuntu 24.04 AMI ID for every Region in this public SSM parameter.
data "aws_ssm_parameter" "ubuntu" {
  name = "/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id"
}

data "aws_ec2_instance_type" "this" {
  instance_type = var.instance_type
}

# Accepted risks, reviewed in lab 0705:
# - AVD-AWS-0107: a public web shop, so the web ports are open to the internet (web_cidrs can narrow it).
# - AVD-AWS-0104: servers need apt mirrors and AWS APIs; production would use VPC endpoints and an egress proxy.
#trivy:ignore:AVD-AWS-0107
#trivy:ignore:AVD-AWS-0104
resource "aws_security_group" "web" {
  name_prefix = "${var.name}-web-"
  description = "Web servers: SSH from the admin IP, web ports from web_cidrs"
  vpc_id      = var.vpc_id

  ingress {
    description = "SSH from the admin IP only"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.admin_cidr]
  }

  dynamic "ingress" {
    for_each = var.web_ports

    content {
      description = "Web traffic on ${ingress.value}"
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = var.web_cidrs
    }
  }

  egress {
    description = "Outbound: package updates and AWS APIs"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = merge(var.tags, { Name = "${var.name}-web" })

  lifecycle {
    create_before_destroy = true # a replacement group exists before the old one goes, so servers are never without one
  }
}

data "aws_iam_policy_document" "ec2_assume" {
  statement {
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "web" {
  name_prefix        = "${var.name}-web-"
  assume_role_policy = data.aws_iam_policy_document.ec2_assume.json

  tags = var.tags
}

# Session Manager as a break-glass way in, without opening more ports.
resource "aws_iam_role_policy_attachment" "ssm" {
  role       = aws_iam_role.web.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_role_policy" "extra" {
  count = var.extra_policy_json == null ? 0 : 1

  name   = "extra"
  role   = aws_iam_role.web.id
  policy = var.extra_policy_json
}

resource "aws_iam_instance_profile" "web" {
  name_prefix = "${var.name}-web-"
  role        = aws_iam_role.web.name
}

resource "aws_instance" "this" {
  for_each = var.servers

  ami                         = data.aws_ssm_parameter.ubuntu.insecure_value
  instance_type               = var.instance_type
  subnet_id                   = var.subnet_ids[each.value % length(var.subnet_ids)]
  vpc_security_group_ids      = [aws_security_group.web.id]
  key_name                    = var.key_name
  iam_instance_profile        = aws_iam_instance_profile.web.name
  user_data                   = var.user_data
  user_data_replace_on_change = true
  disable_api_termination     = var.termination_protection

  metadata_options {
    http_endpoint               = "enabled"
    http_tokens                 = "required" # IMDSv2 only
    http_put_response_hop_limit = 1
  }

  root_block_device {
    volume_type = "gp3"
    volume_size = var.root_volume_size
    encrypted   = true
  }

  credit_specification {
    cpu_credits = "standard" # no surprise charges for CPU bursts
  }

  tags = merge(var.tags, { Name = "${var.name}-${each.key}", Role = "web" })

  lifecycle {
    ignore_changes = [ami] # a new Ubuntu AMI shouldn't replace running servers on the next plan: rebuild on purpose

    precondition {
      condition     = contains(data.aws_ec2_instance_type.this.supported_architectures, "x86_64")
      error_message = "${var.instance_type} is not x86_64, but the Ubuntu AMI is amd64."
    }

    postcondition {
      condition     = self.public_ip != ""
      error_message = "${each.key} got no public IP: put it in a public subnet."
    }
  }
}
EOF
cat > outputs.tf <<'EOF'
output "instance_ids" {
  description = "Instance IDs by server name."
  value       = { for k, i in aws_instance.this : k => i.id }
}

output "public_ips" {
  description = "Public IPv4 addresses by server name."
  value       = { for k, i in aws_instance.this : k => i.public_ip }
}

output "private_ips" {
  description = "Private IPv4 addresses by server name."
  value       = { for k, i in aws_instance.this : k => i.private_ip }
}

output "security_group_id" {
  description = "The web servers' security group."
  value       = aws_security_group.web.id
}

output "role_name" {
  description = "The IAM role the servers run as."
  value       = aws_iam_role.web.name
}
EOF
terraform fmt -check && terraform init -backend=false >/dev/null && terraform validate
```

| Secure default | What it prevents |
|---|---|
| `admin_cidr` validation rejects `0.0.0.0/0` | SSH open to the whole internet (bots try passwords on port 22 within minutes) |
| AMI from Canonical's **SSM parameter** | Hard-coded AMI IDs differ per Region and go stale; this is always the current Ubuntu 24.04 |
| `http_tokens = "required"` (IMDSv2) | A server-side request forgery bug reading the role's credentials from the metadata service with a simple GET |
| `encrypted = true` on the root disk | Snapshots and disks readable without KMS permissions |
| `cpu_credits = "standard"` | T3 "unlimited" burst charges you didn't plan for |
| `create_before_destroy` on the security group | Servers are never left without a group during a replacement |
| `ignore_changes = [ami]` | A new Ubuntu release would otherwise **replace** every server on the next plan; rebuild on purpose instead |
| `precondition` / `postcondition` | Refuses an ARM type with an amd64 AMI before apply; fails if a server got no public IP |
| `#trivy:ignore:…` comments | Findings that are accepted on purpose, with the reason next to them (lab 0705 explains) |

✅ **Checkpoint:** `Success! The configuration is valid.`

---

### ⭐ Step 3 — Call Both Modules: Two Servers in Two AZs

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/stacks/web-0703
cat > versions.tf <<'EOF'
terraform {
  required_version = "~> 1.17.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.75.0"
    }
  }

  backend "s3" {
    key          = "stacks/web-0703/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}

provider "aws" {
  region = "ap-south-1"

  default_tags {
    tags = {
      Project   = "orbit-bazaar"
      Owner     = var.owner
      ManagedBy = "terraform"
      Lab       = "0703"
    }
  }
}
EOF
cat > variables.tf <<'EOF'
variable "owner" {
  description = "Your GitHub username (tf-env.sh sets TF_VAR_owner)."
  type        = string
}

variable "admin_cidr" {
  description = "Your public IP as a /32 (tf-env.sh sets TF_VAR_admin_cidr)."
  type        = string
}

variable "ssh_public_key" {
  description = "Contents of ~/.ssh/ob-iac.pub (tf-env.sh sets TF_VAR_ssh_public_key)."
  type        = string
}
EOF
cat > main.tf <<'EOF'
resource "aws_key_pair" "admin" {
  key_name_prefix = "ob-0703-"
  public_key      = var.ssh_public_key
}

module "network" {
  source = "../../modules/network"

  name           = "ob-0703"
  cidr           = "10.73.0.0/16"
  az_count       = 2
  enable_private = true
}

module "web" {
  source = "../../modules/web-server"

  name       = "ob-0703"
  vpc_id     = module.network.vpc_id
  subnet_ids = module.network.public_subnet_ids
  servers = {
    web-a = 0
    web-b = 1
  }
  key_name   = aws_key_pair.admin.key_name
  admin_cidr = var.admin_cidr
  user_data  = file("${path.module}/cloud-init.sh")
}
EOF
cat > outputs.tf <<'EOF'
output "vpc_id" {
  value = module.network.vpc_id
}

output "public_subnet_cidrs" {
  value = module.network.public_subnet_cidrs
}

output "web_urls" {
  description = "One URL per server."
  value       = { for name, ip in module.web.public_ips : name => "http://${ip}/" }
}

output "instance_ids" {
  value = module.web.instance_ids
}
EOF
cat > cloud-init.sh <<'EOF'
#!/bin/bash
# Runs once, as root, on first boot (cloud-init). Labs 0707+ replace this with Ansible.
set -eu
apt-get update -q
DEBIAN_FRONTEND=noninteractive apt-get install -y -q nginx
TOKEN=$(curl -sS -X PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 60')
md() { curl -sS -H "X-aws-ec2-metadata-token: $TOKEN" "http://169.254.169.254/latest/meta-data/$1"; }
cat > /var/www/html/index.html <<HTML
<!doctype html>
<title>Orbit Bazaar</title>
<h1>Orbit Bazaar</h1>
<p>Served by $(hostname) · $(md instance-id) · $(md placement/availability-zone)</p>
HTML
EOF
terraform init -backend-config="bucket=$STATE_BUCKET"
terraform plan -out=tfplan | grep -E '^  # |^Plan:'
terraform apply tfplan
```

Apply takes about 2–3 minutes. Then look at what you built:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/stacks/web-0703
terraform output
terraform state list | grep -E 'subnet|instance'
aws ec2 describe-instances --filters Name=tag:Lab,Values=0703 Name=instance-state-name,Values=running \
  --query 'Reservations[].Instances[].[Tags[?Key==`Name`]|[0].Value,Placement.AvailabilityZone,MetadataOptions.HttpTokens,PublicIpAddress]' --output table
sleep 60
terraform output -json web_urls | python3 -c 'import json,sys; [print(u) for u in json.load(sys.stdin).values()]' | xargs -n1 curl -s --max-time 5 | grep 'Served by'
cd ~/codekerdos/labs/ob-infra && git add modules stacks/web-0703 && git commit -m "OB-7031: network and web-server modules, two servers in two AZs" && git push
```

| You see | It means |
|---|---|
| `module.network.aws_subnet.public["ap-south-1a"]` | Module path + resource address + the `for_each` **key** |
| `module.web.aws_instance.this["web-b"]` | The server's identity is its name, not a position in a list |
| `ap-south-1a` / `ap-south-1b`, `required` | Spread over two AZs (`each.value % length(subnets)`), IMDSv2 enforced |
| Two `Served by ip-10-73-…` lines | cloud-init installed nginx on first boot (labs 0707+ use Ansible instead) |

✅ **Checkpoint:** `Plan: 20 to add, 0 to change, 0 to destroy.` (key pair; VPC, default SG, IGW, 4 subnets, 2 route tables,
4 associations; SG, role, policy attachment, instance profile, 2 instances); two servers, two AZs, `required`; two `Served by` lines.
If curl prints nothing yet, wait another minute (cloud-init is still installing nginx) and run the last two lines again.

---

### ⭐ Step 4 — Why Keys Beat Positions

Plan two changes and **don't apply** them: add a server, then remove `web-a`.

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/stacks/web-0703
sed -i 's/    web-b = 1/    web-b = 1\n    web-c = 0/' main.tf && terraform plan | grep -E '^  # |^Plan:'
sed -i '/    web-a = 0/d' main.tf && terraform plan | grep -E '^  # |^Plan:'
git checkout main.tf && terraform plan | grep -E '^Plan:|No changes'
```

✅ **Checkpoint:** adding `web-c` → `# module.web.aws_instance.this["web-c"] will be created`, `Plan: 1 to add`; then also removing
`web-a` → `web-a will be destroyed` and `web-c` created, **nothing happens to `web-b`**; after `git checkout`, `No changes`.

---

### 🚀 Step 5 — Version the Module with a Git Tag  ·  *stretch*

Teams that share modules pin a **version**, so a change to the module never surprises a caller.

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra
git tag -a network-v1.0.0 -m "network module 1.0.0" && git push origin network-v1.0.0
cd stacks/web-0703
sed -i "s#source = \"../../modules/network\"#source = \"git::https://github.com/$TF_VAR_owner/ob-infra.git//modules/network?ref=network-v1.0.0\"#" main.tf
terraform init -backend-config="bucket=$STATE_BUCKET" | grep -i 'module\|initialized'
terraform plan | grep -E '^Plan:|No changes'
git add main.tf && git commit -m "OB-7032: web-0703 uses network v1.0.0" && git push
```

✅ **Checkpoint:** `init` downloads `network` from GitHub; the plan says `No changes` (same code, now pinned to a tag). Public registry
modules (for example `terraform-aws-modules/vpc/aws`) work the same way with `version = "…"`: read their code before you trust them.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "Removing One Team Rebuilt the Others"  ·  ~15 min

> 🎫 **Incident OB-7033 · from Ravi:** "Each team has an on-call parameter in SSM. Asha's team was merged into Meera's, so I removed
> `asha` from the list. The plan wants to delete Meera's and my parameters and recreate them, and our alerting reads those at 3 a.m."

Create the problem (Ravi's stack, with `count`):

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/stacks/teams-ravi
cat > versions.tf <<'EOF'
terraform {
  required_version = "~> 1.17.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.75.0"
    }
  }

  backend "s3" {
    key          = "stacks/teams-ravi/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}

provider "aws" {
  region = "ap-south-1"

  default_tags {
    tags = {
      Project   = "orbit-bazaar"
      ManagedBy = "terraform"
      Lab       = "0703"
    }
  }
}
EOF
cat > main.tf <<'EOF'
variable "teams" {
  description = "Teams that need an on-call contact parameter."
  type        = list(string)
  default     = ["asha", "meera", "ravi"]
}

resource "aws_ssm_parameter" "oncall" {
  count = length(var.teams)

  name  = "/ob/0703/oncall/${var.teams[count.index]}"
  type  = "String"
  value = "${var.teams[count.index]}@orbitbazaar.example"
}
EOF
terraform init -backend-config="bucket=$STATE_BUCKET" >/dev/null && terraform apply -auto-approve | tail -1
sed -i 's/default     = \["asha", "meera", "ravi"\]/default     = ["meera", "ravi"]/' main.tf
terraform plan | grep -E '^  # |^Plan:'
```

Investigate, then answer:

1. Which parameters does the plan destroy, replace or create, and why does removing the **first** item affect the others?
2. Why would `for_each` not have this problem?
3. Fix it without touching Meera's and Ravi's parameters: switch to `for_each`, move the state, then remove Asha. Commit.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `aws_ssm_parameter.oncall[0]` (asha) and `[1]` (meera) `must be replaced`, `[2]` (ravi) `will be destroyed`:
   `Plan: 2 to add, 0 to change, 3 to destroy.` With `count`, the address is the **position**. Removing `asha` shifts everyone:
   `[0]` becomes meera and `[1]` becomes ravi, and the parameter **name** can't change in place, so each is deleted and recreated.
   For a few seconds the alerting would find no parameter, and its version history would be gone.
2. `for_each` addresses instances by **key** (`oncall["meera"]`). Removing a key touches only that key.
3. Put the list back, switch to `for_each`, and tell Terraform which index is which key with `moved` blocks; apply (only moves);
   then remove Asha and her `moved` block:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/stacks/teams-ravi
cat > main.tf <<'EOF'
variable "teams" {
  description = "Teams that need an on-call contact parameter."
  type        = list(string)
  default     = ["asha", "meera", "ravi"]
}

resource "aws_ssm_parameter" "oncall" {
  for_each = toset(var.teams)

  name  = "/ob/0703/oncall/${each.key}"
  type  = "String"
  value = "${each.key}@orbitbazaar.example"
}

moved {
  from = aws_ssm_parameter.oncall[0]
  to   = aws_ssm_parameter.oncall["asha"]
}

moved {
  from = aws_ssm_parameter.oncall[1]
  to   = aws_ssm_parameter.oncall["meera"]
}

moved {
  from = aws_ssm_parameter.oncall[2]
  to   = aws_ssm_parameter.oncall["ravi"]
}
EOF
terraform plan | grep -E 'has moved|^Plan:|No changes'
terraform apply -auto-approve | tail -1
cat > main.tf <<'EOF'
variable "teams" {
  description = "Teams that need an on-call contact parameter."
  type        = list(string)
  default     = ["meera", "ravi"]
}

resource "aws_ssm_parameter" "oncall" {
  for_each = toset(var.teams)

  name  = "/ob/0703/oncall/${each.key}"
  type  = "String"
  value = "${each.key}@orbitbazaar.example"
}

# Recorded once when switching from count to for_each (state addresses [1], [2] → keys). Safe to delete after everyone applied.
moved {
  from = aws_ssm_parameter.oncall[1]
  to   = aws_ssm_parameter.oncall["meera"]
}

moved {
  from = aws_ssm_parameter.oncall[2]
  to   = aws_ssm_parameter.oncall["ravi"]
}
EOF
terraform plan | grep -E '^  # |^Plan:'
terraform apply -auto-approve | tail -1
aws ssm get-parameters-by-path --path /ob/0703/oncall --query 'Parameters[].[Name,Version]' --output text
cd ~/codekerdos/labs/ob-infra && git add stacks/teams-ravi && git commit -m "OB-7033: on-call parameters keyed by team (for_each + moved)" && git push
```

   First plan: three `has moved` lines and `0 to add, 0 to change, 0 to destroy`. After removing Asha:
   `# aws_ssm_parameter.oncall["asha"] will be destroyed`, `Plan: 0 to add, 0 to change, 1 to destroy.` The last command lists
   meera and ravi with **Version 1**: never recreated.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0703/incident.md <<'EOF'
Symptom: <what the plan wanted to do>
Cause:   <why removing one item affected the others>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0703/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0703/incident.md <<'EOF'
Symptom: removing "asha" from the teams list made the plan replace oncall[0] and oncall[1] (meera and ravi) and destroy oncall[2]: 2 to add, 3 to destroy
Cause:   count addresses instances by position; removing the first item shifted every index, and the parameter name forces replacement
Fix:     switched to for_each = toset(var.teams) with moved blocks [0]→"asha", [1]→"meera", [2]→"ravi" (apply: moves only), then removed asha: 1 to destroy; meera and ravi still version 1
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0703/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Modules live in their own repositories (or a monorepo folder) with **semantic version tags**, a README, examples and tests (lab
  0705); callers pin versions and upgrade in pull requests.
- Well-known registry modules (`terraform-aws-modules/vpc/aws`, `…/ec2-instance/aws`) save time, but they're third-party code: pin
  the version, read what they create, and check the module's own supply chain.
- A good module is **opinionated about security** (encryption, IMDSv2, no 0.0.0.0/0 SSH) and flexible about sizes.
- `count` is used only for "0 or 1"; lists of things use `for_each` with stable keys; refactors ship with `moved` blocks.
- Real networks add NAT gateways (or VPC endpoints), flow logs, and network ACLs; real web tiers sit behind a load balancer.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0703
cat > ~/codekerdos/labs/0703/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0703 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0703/verify-result.txt for submission.
# Read-only: it reads your Terraform state, your AWS account, your servers' web pages and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0703; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line()  { OUT="$OUT$1"$'\n'; printf '%s\n' "$1"; }
check() {   # check <points> <core|stretch> <description> <hint> <function>
  local pts=$1 kind=$2 desc=$3 hint=$4 fn=$5
  if [ "$kind" = stretch ]; then SMAX=$((SMAX + pts)); desc="🚀 $desc"; else MAX=$((MAX + pts)); fi
  if "$fn" >/dev/null 2>&1; then
    if [ "$kind" = stretch ]; then SSCORE=$((SSCORE + pts)); else SCORE=$((SCORE + pts)); fi
    line "$(printf '✅ %-54s %3s/%-3s' "$desc" "$pts" "$pts")"
  else
    line "$(printf '❌ %-54s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"
  fi
}
sha()      { if command -v sha256sum >/dev/null 2>&1; then sha256sum; else shasum -a 256; fi; }
filled()   { [ -s "$1" ] && ! grep -q '<[^>]*>' "$1"; }     # file exists and no <placeholders> are left
incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$1")" -eq 3 ]; }
subj()     { git -C "$1" log --format=%s "${2:-HEAD}" 2>/dev/null; }       # subj <repo> [rev] → commit subjects
has()      { subj "$1" "${3:-HEAD}" | grep -qE "$2"; }                     # has <repo> <regex> [rev]
command -v git >/dev/null 2>&1 || { echo "❌ git not found: sudo apt install -y git"; exit 1; }
command -v gh >/dev/null 2>&1 || { echo "❌ GitHub CLI (gh) not found: lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null) || GHUSER=""
[ -n "$GHUSER" ] || { echo "❌ gh isn't signed in: run  gh auth login --hostname github.com --git-protocol https --web  and then run verify.sh again"; exit 1; }
g()   { gh api "$@" 2>/dev/null; }                                          # g <endpoint> [--jq …]   (GET only)
raw() { gh api -H 'Accept: application/vnd.github.raw' "repos/$1/contents/$2${3:+?ref=$3}" 2>/dev/null; }   # raw <owner/repo> <path> [ref]
command -v aws >/dev/null 2>&1 || { echo "❌ AWS CLI not found: lab 0301, Step 3 installs it"; exit 1; }
export AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || echo ap-south-1)}" AWS_PAGER=""
aws sts get-caller-identity >/dev/null 2>&1 || { echo "❌ The AWS CLI isn't signed in: run  aws login --remote  and then run verify.sh again"; exit 1; }
a()   { aws "$@" 2>/dev/null; }                                             # a <aws args…>   (read-only calls)
pj()  { python3 -c 'import json,sys; d=json.load(sys.stdin); print(eval(sys.argv[1]))' "$1" 2>/dev/null; }   # pj '<python expr on d>' < json
command -v terraform >/dev/null 2>&1 || { echo "❌ terraform not found: lab 0701, Step 0 installs it (then open a new terminal)"; exit 1; }
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null)
STATE_BUCKET="ob-tfstate-$ACCOUNT-ap-south-1"; INFRA="$HOME/codekerdos/labs/ob-infra"
st()   { aws s3 cp "s3://$STATE_BUCKET/$1" - 2>/dev/null; }                 # st <key> → remote state JSON
res()  { python3 -c 'import json,sys; d=json.load(sys.stdin); [print((r["module"]+"." if r.get("module") else "")+r["type"]+"."+r["name"]+("" if "index_key" not in i else "[%s]" % json.dumps(i["index_key"]))) for r in d.get("resources",[]) if r["mode"]=="managed" for i in r["instances"]]' 2>/dev/null; }   # res < state → instance addresses
web()  { curl -fsS --max-time 8 "$@" 2>/dev/null; }
RP="$GHUSER/ob-infra"
I() { a ec2 describe-instances --filters Name=tag:Lab,Values=0703 Name=instance-state-name,Values=running "$@"; }
c_modules() { for f in network/main.tf network/variables.tf network/outputs.tf web-server/main.tf web-server/variables.tf web-server/outputs.tf; do raw "$RP" "modules/$f" | grep -q . || return 1; done; }
c_stack()   { R=$(st stacks/web-0703/terraform.tfstate | res); [ "$(printf '%s\n' "$R" | grep -c '^module.network.aws_subnet.p')" -eq 4 ] \
              && printf '%s\n' "$R" | grep -qF 'module.web.aws_instance.this["web-b"]' && printf '%s\n' "$R" | grep -qx 'module.network.aws_vpc.this'; }
c_vpc()     { V=$(a ec2 describe-vpcs --filters Name=tag:Lab,Values=0703 --query 'Vpcs[0].[VpcId,CidrBlock]' --output text); [ "$(echo "$V" | cut -f2)" = 10.73.0.0/16 ] \
              && [ "$(a ec2 describe-security-groups --filters Name=vpc-id,Values="$(echo "$V" | cut -f1)" Name=group-name,Values=default --query 'length(SecurityGroups[0].IpPermissions)' --output text)" = 0 ]; }
c_ec2()     { [ "$(I --query 'length(Reservations[].Instances[?MetadataOptions.HttpTokens==`required` && IamInstanceProfile!=`null`][])' --output text)" = 2 ] \
              && [ "$(I --query 'Reservations[].Instances[].Placement.AvailabilityZone' --output text | tr '\t' '\n' | sort -u | wc -l)" -eq 2 ] \
              && IDS=$(I --query 'Reservations[].Instances[].InstanceId' --output text | tr '\t' ',') \
              && [ "$(a ec2 describe-volumes --filters Name=attachment.instance-id,Values="$IDS" --query 'length(Volumes[?Encrypted==`false`])' --output text)" = 0 ]; }
c_sg()      { P=$(a ec2 describe-security-groups --filters Name=tag:Lab,Values=0703 Name=group-name,Values='ob-0703-web-*' --query 'SecurityGroups[0].IpPermissions' --output json); \
              printf '%s' "$P" | python3 -c 'import json,sys; p=json.load(sys.stdin); s=[r for r in p if r["FromPort"]==22]; w=[r for r in p if r["FromPort"]==80]; assert s and w and all(c["CidrIp"].endswith("/32") for c in s[0]["IpRanges"])'; }
c_web()     { n=0; for ip in $(I --query 'Reservations[].Instances[].PublicIpAddress' --output text); do web "http://$ip/" | grep -q 'Orbit Bazaar' && n=$((n+1)); done; [ "$n" -eq 2 ]; }
c_ravi()    { R=$(st stacks/teams-ravi/terraform.tfstate); printf '%s' "$R" | grep -q '"index_key": "meera"' && printf '%s' "$R" | grep -q '"index_key": "ravi"' \
              && ! printf '%s' "$R" | grep -qE '"index_key": ("asha"|[0-9])' && raw "$RP" stacks/teams-ravi/main.tf | grep -q 'for_each = toset(var.teams)' \
              && [ "$(a ssm get-parameter --name /ob/0703/oncall/meera --query Parameter.Version --output text)" = 1 ]; }
c_incident(){ incident "$DIR/incident.md"; }
c_tag()     { g "repos/$RP/git/refs/tags/network-v1.0.0" --jq .ref | grep -q network-v1.0.0 && raw "$RP" stacks/web-0703/main.tf | grep -q 'ref=network-v1.0.0'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · AWS …${ACCOUNT: -4} · Terraform $(terraform version 2>/dev/null | head -1 | cut -d' ' -f2)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Both modules in Git"                                 "Steps 1–2, then git push (Step 3)" c_modules
check 15 core    "web-0703 state: VPC, 4 subnets, instances (modules)" "Step 3" c_stack
check 10 core    "VPC 10.73.0.0/16, default security group locked"     "Step 1: aws_default_security_group" c_vpc
check 15 core    "2 servers in 2 AZs: IMDSv2, profile, encrypted disks" "Steps 2–3" c_ec2
check 10 core    "Security group: SSH only from a /32, HTTP 80"        "Step 2: admin_cidr" c_sg
check 10 core    "Both servers answer with the Orbit Bazaar page"      "Step 3: wait for cloud-init, then curl" c_web
check 15 core    "teams-ravi: for_each keys, Asha gone, Meera v1"      "Fix-it" c_ravi
check 15 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 10 stretch "network-v1.0.0 tag used by web-0703"                 "Step 5" c_tag
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0703/verify.sh.tmp ~/codekerdos/labs/0703/verify.sh && chmod +x ~/codekerdos/labs/0703/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0703/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0703/verify.sh
```

| Check | Points |
|---|---|
| Modules in Git, state through modules | 25 |
| VPC, servers and security group in AWS | 35 |
| Both servers serve the page | 10 |
| Fix-it: `teams-ravi` and `incident.md` | 30 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0703/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0703`
3. The links to `modules/` and `stacks/web-0703/` in your `ob-infra` repository

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Error: Module not installed` | A module was added or its source changed | `terraform init -backend-config="bucket=$STATE_BUCKET"` |
| `Unsupported argument` in a module call | The argument isn't a variable of that module (a typo, or an old copy) | Compare with the module's `variables.tf` |
| `Invalid value for variable … admin_cidr` | `TF_VAR_admin_cidr` is empty or `0.0.0.0/0` | `source ~/codekerdos/labs/tf-env.sh` |
| `VcpuLimitExceeded` / `InstanceLimitExceeded` | A new account's limits, or leftovers from another lab | Destroy old stacks; EC2 → Limits |
| `Unsupported instance type t3.micro in ap-south-1…` (rare, one AZ) | Not every type is in every AZ | Change `az_count` or the subnet index in `servers` |
| curl times out | cloud-init still running, or your IP changed (SG allows port 80 from anywhere, so it's usually cloud-init) | Wait 1–2 minutes; `aws ec2 get-console-output --instance-id <id> --latest --output text \| tail` |
| Step 5: `could not download module` | The tag wasn't pushed, or the repo name differs | `git ls-remote --tags origin` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. Then destroy both stacks (the servers cost money every hour):

```bash
source ~/codekerdos/labs/tf-env.sh
cd ~/codekerdos/labs/ob-infra/stacks/web-0703 && terraform destroy -auto-approve | tail -1
cd ~/codekerdos/labs/ob-infra/stacks/teams-ravi && terraform destroy -auto-approve | tail -1
aws ec2 describe-instances --filters Name=tag:Lab,Values=0703 Name=instance-state-name,Values=pending,running,stopped --query 'length(Reservations)'
```

`Destroy complete! Resources: 20 destroyed.` and `… 2 destroyed.`; the last command prints `0`. The modules stay in Git for every
later lab.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A module is a folder with an interface: typed, validated variables in; outputs out. Roots call modules and wire outputs to inputs.
- Shared modules set a provider **lower bound**; root configurations pin exact versions and commit the lock file.
- Secure defaults belong in the module: IMDSv2, encrypted disks, SSH from one IP, locked default security group, no hard-coded AMIs.
- `for_each` with stable keys keeps unrelated instances untouched; `count` with a list shifts indexes and replaces things.
- Version shared modules with tags, and move state with `moved` blocks when you refactor.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- NAT gateways, VPC endpoints and flow logs; load balancers and Auto Scaling groups
- Publishing modules to a private registry
- Module composition patterns (one root per component, `terraform_remote_state`: lab 0704 stretch)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Modules](https://developer.hashicorp.com/terraform/language/modules) · [Module sources (Git, registry)](https://developer.hashicorp.com/terraform/language/modules/sources) · [Module best practices](https://developer.hashicorp.com/terraform/language/modules/develop)
- [`for_each`](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each) · [`count`](https://developer.hashicorp.com/terraform/language/meta-arguments/count) · [`dynamic` blocks](https://developer.hashicorp.com/terraform/language/expressions/dynamic-blocks) · [`cidrsubnet`](https://developer.hashicorp.com/terraform/language/functions/cidrsubnet)
- [Custom conditions (pre/postconditions)](https://developer.hashicorp.com/terraform/language/expressions/custom-conditions) · [Ubuntu AMIs in SSM](https://documentation.ubuntu.com/aws/aws-how-to/instances/find-ubuntu-images/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0704 — Environments and Workspaces](0704-environments-workspaces.md)
