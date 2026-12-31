# 0709 — Golden Images With Packer: Bake Once, Launch in Seconds

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 7 · Infrastructure as Code | 45 · Golden Images | ⭐ Core 55 min · 🚀 Stretch 15 min | 🟢 About ₹3: a t3.micro build instance for ~10 minutes, one t3.micro server, and an 8 GiB image snapshot until lab 0710's cleanup | Packer 1.16.3 (amazon plugin 1.8.4, ansible plugin 1.1.6), Terraform 1.17.3, Ansible roles from lab 0708 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Until now every new server started as plain Ubuntu, and then cloud-init or Ansible **installed** nginx and configured it. That's
called **frying**: each server is cooked at boot. It works, but every boot depends on apt mirrors being up, takes minutes, and two
servers started a week apart can end up with different package versions.

A **golden image** is the other way round: **bake** everything generic into an AMI **once**, test it, and launch servers from it.
Packer starts a temporary instance, runs your provisioners (the same Ansible roles), turns the disk into an AMI and cleans up.

| | Frying (cloud-init / Ansible at boot) | Baking (golden image) |
|---|---|---|
| Boot to healthy | Minutes: `apt-get update`, install, configure | Seconds: it's already installed |
| Depends at boot on | apt mirrors, PyPI, GitHub… | Only AWS |
| Two servers a week apart | May differ (new package versions) | Identical, from the same image |
| A change | Re-run on every server | Build a new image, **replace** servers (lab 0710) |
| What stays per server | Everything | Only identity: hostname, the page with its instance ID, secrets |

```text
 packer build ─► temporary t3.micro from Canonical's Ubuntu 24.04 (SSH from your IP only, IMDSv2, encrypted disk)
                  ├─ shell: cloud-init done · apt upgrade · a throwaway Ansible in /tmp
                  ├─ ansible-local: roles hardening + nginx (no secrets, nothing per server)
                  └─ shell: remove the build tools · apt clean · cloud-init clean (new identity at every launch)
              ─► stop, snapshot, register AMI "ob-web-1.0.0-<time>" with tags · terminate the instance · manifest.json
 terraform apply ─► server from the newest golden AMI + a 10-line boot.sh that writes the per-server page
```

![Golden image with Packer: packer build launches a temporary instance from Canonical's Ubuntu 24.04 AMI with SSH allowed only from your IP, patches it, runs the hardening and nginx Ansible roles on the instance itself, removes the build tools and the machine identity, then stops it and registers an encrypted, tagged AMI that expires in 90 days; Terraform finds the newest image tagged Golden=true and launches a server from it, whose boot script only writes the per-server page, so it answers within seconds](images/0709-golden-image.svg)

> 💡 **Analogy:** frying is a chef cooking every meal from raw ingredients when the order comes in. Baking is a bakery: the bread
> is made in the morning, tested, and every customer gets the same loaf in seconds. Only the name on the box is written at the till.

### Your scenario

> 🎫 **Ticket OB-7091 · from Meera:** "During last month's sale a new server took six minutes to serve its first page, and the day
> the apt mirror was slow, two new servers came up without nginx at all. Build a tested image with nginx and our hardening already
> on it, version it, and launch from it. Nothing secret goes into the image."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain baking vs frying, and what belongs in an image (packages, configuration) and what doesn't (secrets, identity)
- Install Packer the verified way and write an HCL template: pinned plugins, a source AMI filter, a secure build instance
- Reuse your Ansible roles inside the image build, then generalise the image (`cloud-init clean`)
- Tag, encrypt and expire images; read Packer's manifest
- Launch a server from the newest golden image with Terraform and measure the difference

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0708](../session-44-ansible/0708-ansible-roles.md) | `ls ~/codekerdos/labs/ob-infra/ansible/roles` shows `hardening` and `nginx` |
| A default VPC in `ap-south-1` (Packer launches the build instance there) | `aws ec2 describe-vpcs --filters Name=isDefault,Values=true --query 'Vpcs[].VpcId' --output text` prints a `vpc-…` (if empty: `aws ec2 create-default-vpc`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0709
cat > ~/codekerdos/labs/0709/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0709 — Start here. Checks Terraform, AWS, the roles and the default VPC; installs Packer 1.16.3 (signature-checked).
# Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0709"; mkdir -p "$W" && cd "$W"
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
[ -d "$INFRA/ansible/roles/hardening" ] && [ -d "$INFRA/ansible/roles/nginx" ] || { echo "  ✖ the hardening and nginx roles aren't in ob-infra → lab 0708"; exit 1; }
ok "roles hardening and nginx found"
VPC=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true --query 'Vpcs[0].VpcId' --output text 2>/dev/null || true)
case "$VPC" in vpc-*) ok "default VPC $VPC (Packer's build instance runs there)" ;; *) echo "  ✖ no default VPC in ap-south-1 → run:  aws ec2 create-default-vpc   then paste this block again"; exit 1 ;; esac

# ── Packer 1.16.3, verified with HashiCorp's signed SHA256SUMS (the same check as Terraform in lab 0701)
PKV=1.16.3
OS=$(uname -s | tr '[:upper:]' '[:lower:]'); case "$(uname -m)" in x86_64|amd64) ARCH=amd64 ;; arm64|aarch64) ARCH=arm64 ;; *) echo "  ✖ unsupported CPU $(uname -m)"; exit 1 ;; esac
if [ "$("$HOME/.local/bin/packer" version 2>/dev/null | head -1)" = "Packer v$PKV" ]; then ok "Packer v$PKV already installed"
else
  T=$(mktemp -d); B="https://releases.hashicorp.com/packer/$PKV"; Z="packer_${PKV}_${OS}_${ARCH}.zip"
  curl -fsSLo "$T/$Z" "$B/$Z"
  curl -fsSLo "$T/SHA256SUMS" "$B/packer_${PKV}_SHA256SUMS"
  curl -fsSLo "$T/SHA256SUMS.sig" "$B/packer_${PKV}_SHA256SUMS.72D7468F.sig"
  curl -fsSLo "$T/hashicorp.asc" https://www.hashicorp.com/.well-known/pgp-key.txt
  mkdir -m 700 "$T/gnupg"
  gpg --homedir "$T/gnupg" --quiet --import "$T/hashicorp.asc" 2>/dev/null
  FPR=$(gpg --homedir "$T/gnupg" --with-colons --fingerprint 2>/dev/null | awk -F: '/^fpr/ {print $10; exit}')
  [ "$FPR" = "C874011F0AB405110D02105534365D9472D7468F" ] || { echo "  ✖ unexpected HashiCorp key fingerprint: $FPR"; exit 1; }
  gpg --homedir "$T/gnupg" --verify "$T/SHA256SUMS.sig" "$T/SHA256SUMS" 2>/dev/null || { echo "  ✖ SHA256SUMS signature is NOT valid: stop and tell the trainer"; exit 1; }
  ok "SHA256SUMS signed by HashiCorp (key …72D7468F)"
  EXP=$(grep " $Z\$" "$T/SHA256SUMS" | cut -d' ' -f1)
  GOT=$( (sha256sum "$T/$Z" 2>/dev/null || shasum -a 256 "$T/$Z") | cut -d' ' -f1)
  [ -n "$EXP" ] && [ "$EXP" = "$GOT" ] || { echo "  ✖ checksum mismatch for $Z: stop and tell the trainer"; exit 1; }
  ok "$Z checksum matches"
  unzip -oq "$T/$Z" packer -d "$HOME/.local/bin" && chmod 0755 "$HOME/.local/bin/packer"
  rm -rf "$T"
  ok "installed $("$HOME/.local/bin/packer" version | head -1) in ~/.local/bin"
fi
mkdir -p "$INFRA/packer" "$INFRA/stacks/golden"
grep -q 'packer/manifest.json' "$INFRA/.gitignore" || printf '# Packer: build output and plugin cache\npacker/manifest.json\npacker_cache/\n' >> "$INFRA/.gitignore"
ok ".gitignore ignores packer/manifest.json"
echo "READY — run: source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/packer"
START_SH
mv ~/codekerdos/labs/0709/start-lab.sh.tmp ~/codekerdos/labs/0709/start-lab.sh && chmod +x ~/codekerdos/labs/0709/start-lab.sh && ~/codekerdos/labs/0709/start-lab.sh
```

</details>

✅ **Checkpoint:** `roles hardening and nginx found`, `default VPC vpc-…`, `SHA256SUMS signed by HashiCorp`, `installed Packer v1.16.3`
(or `already installed`), `READY`.

---

### ⭐ Step 1 — The Template

Three files: the Packer template, the image's version, and the playbook Packer runs on the build instance.

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/packer
cat > web.pkr.hcl <<'EOF'
# Orbit Bazaar golden web image (labs 0709–0710): Ubuntu 24.04 + our hardening and nginx roles, baked once, launched many times.
packer {
  required_version = "~> 1.16.3"

  required_plugins {
    amazon = {
      source  = "github.com/hashicorp/amazon"
      version = "= 1.8.4"
    }
    ansible = {
      source  = "github.com/hashicorp/ansible"
      version = "= 1.1.6"
    }
  }
}

variable "owner" {
  description = "Your GitHub username, for the Owner tag (pass it with -var owner=...)."
  type        = string
}

variable "image_version" {
  description = "Our version of the image. Bump it in image.auto.pkrvars.hcl when the roles change."
  type        = string
  default     = "1.0.0"
}

variable "git_sha" {
  description = "The commit the image was built from (the pipeline passes github.sha)."
  type        = string
  default     = "local"
}

variable "region" {
  type    = string
  default = "ap-south-1"
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}

locals {
  stamp = formatdate("YYYYMMDD-hhmmss", timestamp())
  tags = {
    Project      = "orbit-bazaar"
    Owner        = var.owner
    ManagedBy    = "packer"
    Role         = "web"
    Golden       = "true"
    ImageVersion = var.image_version
    GitCommit    = var.git_sha
  }
}

source "amazon-ebs" "web" {
  region          = var.region
  instance_type   = var.instance_type
  ami_name        = "ob-web-${var.image_version}-${local.stamp}"
  ami_description = "Orbit Bazaar web: Ubuntu 24.04, hardening, nginx (image ${var.image_version})"

  source_ami_filter {
    filters = {
      name                = "ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"
      root-device-type    = "ebs"
      virtualization-type = "hvm"
    }
    owners      = ["099720109477"] # Canonical
    most_recent = true
  }

  ssh_username                              = "ubuntu"
  temporary_security_group_source_public_ip = true # the build instance accepts SSH from your IP only

  metadata_options {
    http_endpoint               = "enabled"
    http_tokens                 = "required"
    http_put_response_hop_limit = 1
  }
  imds_support = "v2.0" # servers launched from this image use IMDSv2 by default

  launch_block_device_mappings {
    device_name           = "/dev/sda1"
    volume_size           = 8
    volume_type           = "gp3"
    encrypted             = true
    delete_on_termination = true
  }

  deprecate_at  = timeadd(timestamp(), "2160h") # 90 days: an old image disappears from launch wizards and searches
  tags          = merge(local.tags, { Name = "ob-web-${var.image_version}", BaseAMI = "{{ .SourceAMI }}", BaseAMIName = "{{ .SourceAMIName }}" })
  snapshot_tags = local.tags
  run_tags      = merge(local.tags, { Name = "packer-build-ob-web" })
}

build {
  name    = "ob-web"
  sources = ["source.amazon-ebs.web"]

  # 1 · Today's patches, and a private Ansible just for the build
  provisioner "shell" {
    inline = [
      "cloud-init status --wait > /dev/null",
      "sudo apt-get update -q",
      "sudo DEBIAN_FRONTEND=noninteractive apt-get -y -q -o Dpkg::Options::=--force-confold upgrade",
      "sudo DEBIAN_FRONTEND=noninteractive apt-get -y -q install python3-venv",
      "python3 -m venv /tmp/ansible && /tmp/ansible/bin/pip install -q ansible-core==2.21.7",
    ]
  }

  # 2 · The same roles as the running servers, applied on the build instance itself
  provisioner "ansible-local" {
    command         = "/tmp/ansible/bin/ansible-playbook"
    playbook_file   = "golden.yml"
    role_paths      = ["../ansible/roles/hardening", "../ansible/roles/nginx"]
    extra_arguments = ["--extra-vars", "image_version=${var.image_version} git_sha=${var.git_sha}"]
  }

  # 3 · Generalise: no build tools, caches or machine identity left in the image
  provisioner "shell" {
    inline = [
      "rm -rf /tmp/ansible",
      "sudo DEBIAN_FRONTEND=noninteractive apt-get -y -q purge python3-venv && sudo apt-get -y -q autoremove --purge",
      "sudo apt-get clean",
      "sudo cloud-init clean --logs --machine-id",
    ]
  }

  post-processor "manifest" {
    output     = "manifest.json"
    strip_path = true
    custom_data = {
      image_version = var.image_version
      git_sha       = var.git_sha
    }
  }
}
EOF
cat > image.auto.pkrvars.hcl <<'EOF'
# The image's version: bump it (and commit) when the roles or the build change. Packer loads *.auto.pkrvars.hcl by itself.
image_version = "1.0.0"
EOF
cat > golden.yml <<'EOF'
---
# Packer runs this ON the build instance (ansible-local): the servers' own roles, minus anything secret or per-server.
- name: Bake the Orbit Bazaar web image
  hosts: all
  connection: local
  become: true
  vars:
    nginx_home_page: false # the page is per server (hostname, AZ): boot.sh writes it at launch
    nginx_status_token: "" # never bake a secret into an image: it would be in every copy, forever
    image_version: "0.0.0"
    git_sha: local
  roles:
    - role: hardening
    - role: nginx
  post_tasks:
    - name: A folder for the image's own facts
      ansible.builtin.file:
        path: /etc/orbit
        state: directory
        owner: root
        group: root
        mode: "0755"

    - name: Record what this image is
      ansible.builtin.copy:
        dest: /etc/orbit/image-release
        content: |
          ORBIT_IMAGE=ob-web
          ORBIT_IMAGE_VERSION={{ image_version }}
          ORBIT_GIT_SHA={{ git_sha }}
        owner: root
        group: root
        mode: "0644"
EOF
ls
```

**🔍 The template, block by block**

| Part | Why |
|---|---|
| `required_plugins` with `version = "= 1.8.4"` | Packer's builders are plugins downloaded by `packer init`: pin them exactly, like Terraform providers (supply chain, lab 0701) |
| `source_ami_filter`, owner `099720109477`, `most_recent` | Always start from **Canonical's** newest Ubuntu 24.04 image. The owner ID matters: anyone can publish an AMI called "ubuntu" |
| `temporary_security_group_source_public_ip = true` | Packer creates a temporary security group that allows SSH from **your** IP only (from the runner's IP in CI) |
| `metadata_options` + `imds_support = "v2.0"` | IMDSv2 for the build instance, and as the default for every server launched from the image |
| `launch_block_device_mappings`, `encrypted = true` | The image's snapshot is encrypted (with the account's default EBS key) |
| `ami_name = "ob-web-<version>-<time>"` | AMI names are unique per account and Region: the timestamp makes each build's name new (the Fix-it shows why) |
| `deprecate_at` 90 days | Old images vanish from searches and launch wizards: nobody launches a 2-year-old, unpatched image by accident |
| `tags`, `snapshot_tags`, `run_tags` | How Terraform and people find images (`Role`, `Golden`, `ImageVersion`, `GitCommit`, the base AMI) |
| Provisioner 1 (`shell`) | Wait for cloud-init, patch, and install a **private** Ansible in `/tmp` for the build only |
| Provisioner 2 (`ansible-local`) | Copies `golden.yml` and the two roles to the instance and runs them **there**: the same roles your servers get |
| Provisioner 3 (`shell`) | Generalise: remove the build tools and caches; `cloud-init clean --machine-id` gives every server launched from the image its own machine ID and SSH host keys |
| `post-processor "manifest"` | Writes `manifest.json`: which AMI this build produced (the pipeline reads it in lab 0710) |

**🔍 `golden.yml`:** `nginx_home_page: false` because the page shows the server's hostname and AZ, which don't exist yet at build
time; `nginx_status_token: ""` because **a secret baked into an image is in every copy, forever**, readable by anyone who can launch
it. Secrets arrive at deploy time (Ansible Vault in lab 0708, AWS Secrets Manager in lab 0711). The image records its own version in
`/etc/orbit/image-release`.

> 🔐 **Host keys and Packer.** Packer's own SSH connection to its build instance doesn't pin a host key: it connects to an instance it
> launched seconds earlier, in your account, through a security group open to your IP only, with a key pair it created for this build
> and deletes afterwards. That's why we use `ansible-local` (Ansible runs **on** the instance, no second SSH connection) instead of
> turning host key checking off for Ansible.

✅ **Checkpoint:** `golden.yml  image.auto.pkrvars.hcl  web.pkr.hcl`.

---

### ⭐ Step 2 — Init, Validate, Build

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/packer
packer init .
packer fmt -check -diff . && echo "✔ formatted"
packer validate -var "owner=$TF_VAR_owner" .
time packer build -var "owner=$TF_VAR_owner" . | tee ~/codekerdos/labs/0709/build.log
```

The build takes **8–12 minutes**. While it runs, open a second terminal and look at the temporary instance and security group:

```bash
source ~/codekerdos/labs/tf-env.sh
aws ec2 describe-instances --filters Name=tag:Name,Values=packer-build-ob-web Name=instance-state-name,Values=pending,running,stopping,stopped \
  --query 'Reservations[].Instances[].[InstanceId,State.Name,ImageId,MetadataOptions.HttpTokens]' --output table
aws ec2 describe-security-groups --filters Name=group-name,Values='packer_*' \
  --query 'SecurityGroups[].IpPermissions[].IpRanges[].CidrIp' --output text
```

| Build log line | Meaning |
|---|---|
| `Found Image ID: ami-…` | The Canonical AMI `source_ami_filter` picked |
| `Creating temporary security group…` / `Authorizing access to port 22 from [<your IP>/32]` | SSH only from you |
| `Provisioning with Ansible…` then the play recap | Your roles, running on the build instance |
| `Stopping the source instance…` / `Creating AMI ob-web-1.0.0-…` / `AMI: ami-…` | The disk becomes an image |
| `Terminating the source AWS instance…` / `Deleting temporary security group…` | Packer cleans up after itself |

✅ **Checkpoint:** `✔ formatted`, `The configuration is valid.`; the second terminal shows one instance with `HttpTokens required` and
the security group's only range is your `/32`; the build ends with `--> ob-web.amazon-ebs.web: AMIs were created:` and
`ap-south-1: ami-…`; `manifest.json` now exists in `packer/`.

---

### ⭐ Step 3 — Inspect the Image

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/packer
AMI=$(python3 -c 'import json; print(json.load(open("manifest.json"))["builds"][-1]["artifact_id"].split(":")[1])'); echo "$AMI"
aws ec2 describe-images --image-ids "$AMI" \
  --query 'Images[0].{Name:Name,Imds:ImdsSupport,Deprecates:DeprecationTime,Snapshot:BlockDeviceMappings[0].Ebs.SnapshotId,Encrypted:BlockDeviceMappings[0].Ebs.Encrypted}' --output table
aws ec2 describe-tags --filters Name=resource-id,Values="$AMI" --query 'Tags[].[Key,Value]' --output text | sort
grep -cE 'nginx_status_token: ""' golden.yml
```

✅ **Checkpoint:** `Imds v2.0`, `Encrypted True`, a `Deprecates` date 90 days ahead; tags `Golden true`, `ImageVersion 1.0.0`,
`ManagedBy packer`, `GitCommit local` (CI fills in the real commit in lab 0710) and `BaseAMI ami-…` (Canonical's image); `1`.

---

### ⭐ Step 4 — Launch From the Golden Image

The web-server module learns one new input, `ami_id`: `null` keeps today's behaviour (Canonical's Ubuntu), an AMI ID launches that
image. Three small changes, then the stack:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra
cat >> modules/web-server/variables.tf <<'EOF'

variable "ami_id" {
  description = "AMI to launch. null = Canonical's current Ubuntu 24.04; set it to deploy a golden image (lab 0709)."
  type        = string
  default     = null

  validation {
    condition     = var.ami_id == null || can(regex("^ami-[0-9a-f]{8,17}$", var.ami_id))
    error_message = "ami_id must look like ami-0123456789abcdef0, or be null."
  }
}
EOF
cat >> modules/web-server/outputs.tf <<'EOF'

output "ami_ids" {
  description = "The AMI each server was launched from."
  value       = { for k, i in aws_instance.this : k => i.ami }
}
EOF
python3 - <<'PY'
import pathlib
p = pathlib.Path("modules/web-server/main.tf"); t = p.read_text()
old = "  ami                         = data.aws_ssm_parameter.ubuntu.insecure_value\n"
assert t.count(old) == 1, "the ami line isn't as lab 0703 wrote it"
t = t.replace(old, "  ami                         = coalesce(var.ami_id, data.aws_ssm_parameter.ubuntu.insecure_value)\n")
old = 'resource "aws_instance" "this" {'
new = '''# Records which golden image the servers should run (null for Canonical's AMI). Lab 0710 rolls servers out when it changes.
resource "terraform_data" "image" {
  input = var.ami_id
}

resource "aws_instance" "this" {'''
assert t.count(old) == 1
p.write_text(t.replace(old, new))
PY
git diff --stat modules/web-server
cd ~/codekerdos/labs/ob-infra/stacks/golden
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
    key          = "stacks/golden/terraform.tfstate"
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
      Lab       = "0709"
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
# The newest golden web image Packer built in this account (lab 0709).
data "aws_ami" "golden" {
  owners      = ["self"]
  most_recent = true

  filter {
    name   = "tag:Role"
    values = ["web"]
  }

  filter {
    name   = "tag:Golden"
    values = ["true"]
  }

  filter {
    name   = "state"
    values = ["available"]
  }
}

resource "aws_key_pair" "admin" {
  key_name_prefix = "ob-golden-"
  public_key      = var.ssh_public_key
}

module "network" {
  source = "../../modules/network"

  name           = "ob-golden"
  cidr           = "10.69.0.0/16"
  az_count       = 1
  enable_private = false
}

module "web" {
  source = "../../modules/web-server"

  name       = "ob-golden"
  vpc_id     = module.network.vpc_id
  subnet_ids = module.network.public_subnet_ids
  servers = {
    web-a = 0
  }
  ami_id     = data.aws_ami.golden.id
  key_name   = aws_key_pair.admin.key_name
  admin_cidr = var.admin_cidr
  user_data  = file("${path.module}/boot.sh")
}
EOF
cat > outputs.tf <<'EOF'
output "ami_id" {
  description = "The image the server runs."
  value       = module.web.ami_ids["web-a"]
}

output "web_urls" {
  description = "One URL per server."
  value       = { for name, ip in module.web.public_ips : name => "http://${ip}/" }
}

output "instance_ids" {
  value = module.web.instance_ids
}

output "public_ips" {
  description = "Public IPs by server name (pin-hostkeys.sh reads them)."
  value       = module.web.public_ips
}
EOF
cat > boot.sh <<'EOF'
#!/bin/bash
# Golden image: nginx is already installed and configured. At boot only the per-server page is written (seconds, no apt).
set -eu
. /etc/orbit/image-release
TOKEN=$(curl -sS -X PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 60')
md() { curl -sS -H "X-aws-ec2-metadata-token: $TOKEN" "http://169.254.169.254/latest/meta-data/$1"; }
cat > /var/www/html/index.html <<HTML
<!doctype html>
<title>Orbit Bazaar</title>
<h1>Orbit Bazaar</h1>
<p>Image ${ORBIT_IMAGE} ${ORBIT_IMAGE_VERSION} (commit ${ORBIT_GIT_SHA:0:7}) · $(md ami-id)</p>
<p>Served by $(hostname) · $(md instance-id) · $(md placement/availability-zone)</p>
HTML
EOF
terraform init -backend-config="bucket=$STATE_BUCKET" >/dev/null
terraform apply -auto-approve | tail -1
URL=$(terraform output -json web_urls | python3 -c 'import json,sys; print(json.load(sys.stdin)["web-a"])')
SECONDS=0; until curl -fsS --max-time 3 "${URL}healthz" >/dev/null 2>&1; do sleep 2; done; echo "healthy ${SECONDS}s after apply"
curl -fsS "$URL" | grep -E 'Image|Served'
terraform output ami_id
```

| Piece | Why |
|---|---|
| `coalesce(var.ami_id, …)` | The first non-null value: the golden image if given, otherwise Canonical's |
| `terraform_data "image"` | A tiny built-in resource that only stores `ami_id`. It does nothing yet; lab 0710 uses it to roll out new images |
| `data "aws_ami" "golden"`: `owners = ["self"]`, tags `Role=web`, `Golden=true`, `most_recent` | Find **our** newest golden web image by its tags, never by name |
| `boot.sh` | The only per-server work: read `/etc/orbit/image-release` and the instance metadata, write the page. No `apt`, no network installs |

When it answers, commit everything:

```bash
cd ~/codekerdos/labs/ob-infra && git add .gitignore packer modules/web-server stacks/golden
git status --short | grep -c manifest.json
git commit -m "OB-7091: golden web image with Packer; web-server module takes ami_id" && git push
```

> ⚠️ If the `terraform envs/dev` workflow from lab 0706 is still enabled, this push starts it (it watches `modules/**`): reject its
> apply in the browser, or disable it with `gh workflow disable terraform.yml`.

✅ **Checkpoint:** `3 files changed`; `Apply complete!`; `healthy 3…40s after apply` (most of that is the instance
booting; lab 0703's server needed **minutes**, because it installed nginx first); the page shows `Image ob-web 1.0.0 (commit local)
· ami-…` and the instance ID; `ami_id` is the AMI from Step 3; `0` (the manifest is ignored by Git).

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 5 — A Second Build, and a Plan That Does Nothing  ·  *stretch*

Build version 1.0.1, then ask Terraform what it would change:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/packer
sed -i 's/^image_version = "1.0.0"/image_version = "1.0.1"/' image.auto.pkrvars.hcl
packer build -var "owner=$TF_VAR_owner" . | tail -2
aws ec2 describe-images --owners self --filters Name=tag:Golden,Values=true --query 'sort_by(Images,&CreationDate)[].[Name,ImageId]' --output text
terraform -chdir=../stacks/golden plan | grep -E 'No changes|must be replaced|Plan:'
git checkout image.auto.pkrvars.hcl
```

✅ **Checkpoint:** two images (`ob-web-1.0.0-…`, `ob-web-1.0.1-…`), yet the plan only says `Plan: 0 to add, 1 to change, 0 to
destroy.` (`terraform_data.image` records the new ID): the data source found the new image, but the server keeps running the old one. Why? Look at the `lifecycle` block of `aws_instance` in the module (lab 0703
put `ignore_changes = [ami]` there). Lab 0710 turns "a new image" into "a rolling replacement", on purpose.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "AMI Name Is Used by an Existing AMI"  ·  ~8 min

> 🎫 **Incident OB-7092 · from Ravi:** "Terraform should find our image by a fixed name, so I gave the AMI one: I copied the name of
> today's image from the console into `ami_name`. Now every build fails after a few seconds. Should I add `force_deregister = true`?"

Create the problem (Ravi's change), then build:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/packer
NAME=$(aws ec2 describe-images --owners self --filters Name=tag:Golden,Values=true --query 'sort_by(Images,&CreationDate)[-1].Name' --output text)
sed -i "s|^  ami_name        = .*|  ami_name        = \"$NAME\"|" web.pkr.hcl
grep -n 'ami_name ' web.pkr.hcl
packer build -var "owner=$TF_VAR_owner" . 2>&1 | tail -4
```

1. What exactly does Packer say, and at which point of the build?
2. Why is `force_deregister = true` the wrong fix here?
3. How do Terraform and people find "our image" without a fixed name? Fix it and prove the template is valid again.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `Error: AMI Name: 'ob-web-1.0.0-…' is used by an existing AMI: ami-…`, during **pre-validation**: before Packer launches anything
   (so it costs nothing). AMI names are unique per account and Region; a fixed name can only ever be built once.
2. `force_deregister` would **delete** the existing image before registering the new one. Servers keep running, but anything that
   still launches that AMI (an Auto Scaling group, a rollback, a teammate's Terraform) suddenly fails, and you can't roll back to the
   previous image: it's gone. Images are immutable releases: a new build gets a **new** name.
3. By **tags** (`Role=web`, `Golden=true`, `most_recent = true` in the `aws_ami` data source, Step 4) or, better, by a **published
   ID** (lab 0710 puts the released AMI ID in SSM Parameter Store). Put the timestamp back:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/packer
git checkout web.pkr.hcl
grep -n 'ami_name ' web.pkr.hcl
packer validate -var "owner=$TF_VAR_owner" .
```

   The name is `"ob-web-${var.image_version}-${local.stamp}"` again and `The configuration is valid.` `git status` is clean: the
   committed template was right; the lesson goes in `incident.md`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0709/incident.md <<'EOF'
Symptom: <what Packer printed, and when>
Cause:   <why the name collided>
Fix:     <what you changed, why not force_deregister, and how images are found instead>
EOF
vim ~/codekerdos/labs/0709/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0709/incident.md <<'EOF'
Symptom: packer build failed during pre-validation, before launching anything: "AMI Name: 'ob-web-1.0.0-...' is used by an existing AMI"
Cause:   ami_name was a fixed name copied from the console; AMI names are unique per account and Region, so the name can only be built once
Fix:     restored "ob-web-${var.image_version}-${local.stamp}" (git checkout web.pkr.hcl), packer validate OK; not force_deregister, which deletes the old image (no rollback, broken launches); images are found by tags (Role, Golden, most_recent) or a published ID
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0709/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Images are built **in a pipeline** from reviewed code, never on a laptop, and rebuilt on a schedule so every image carries recent
  patches (lab 0710). Every image records the commit it came from.
- Images are **tested** before release: a smoke test launches one and checks it (or InSpec/Goss/Molecule run during the build).
- Teams publish the released image ID (SSM Parameter Store, HCP Packer channels) and deploy **that**, never "whatever is newest";
  old images are deprecated, then deregistered with their snapshots.
- Many teams use a "base" image (OS + hardening, owned by security) and "app" images built on top of it; AWS EC2 Image Builder is
  the managed alternative to Packer.
- Containers apply the same idea: a Docker image is a golden image for one process (Phase 6).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Run it **before** the cleanup (lab 0710 keeps using this server and image).

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0709
cat > ~/codekerdos/labs/0709/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0709 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0709/verify-result.txt for submission.
# Read-only: it reads your Terraform state, your AWS account, your servers' web pages and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0709; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
GA=$(a ec2 describe-images --owners self --filters Name=tag:Golden,Values=true Name=tag:Role,Values=web --output json)
c_packer()  { "$HOME/.local/bin/packer" version 2>/dev/null | head -1 | grep -qx 'Packer v1.16.3'; }
c_tmpl()    { T=$(raw "$RP" packer/web.pkr.hcl); printf '%s' "$T" | grep -q 'version = "= 1.8.4"' && printf '%s' "$T" | grep -q 'owners      = \["099720109477"\]' \
              && printf '%s' "$T" | grep -q 'temporary_security_group_source_public_ip = true' && printf '%s' "$T" | grep -q 'http_tokens                 = "required"' \
              && printf '%s' "$T" | grep -q 'encrypted             = true' && printf '%s' "$T" | grep -qF '${local.stamp}' && printf '%s' "$T" | grep -q 'cloud-init clean'; }
c_nosecret(){ raw "$RP" packer/golden.yml | grep -q 'nginx_status_token: ""' && ! raw "$RP" packer/golden.yml | grep -qi 'vault'; }
c_image()   { printf '%s' "$GA" | pj 'any(i["ImdsSupport"]=="v2.0" and i.get("DeprecationTime") and i["BlockDeviceMappings"][0]["Ebs"]["Encrypted"] and {t["Key"]:t["Value"] for t in i.get("Tags",[])}.get("ImageVersion") for i in d["Images"])' | grep -qx True; }
c_manifest(){ python3 -c 'import json,sys; m=json.load(open(sys.argv[1])); assert m["builds"][-1]["artifact_id"].startswith("ap-south-1:ami-")' "$INFRA/packer/manifest.json" 2>/dev/null \
              && ! g "repos/$RP/git/trees/HEAD?recursive=1" --jq '.tree[].path' | grep -q 'manifest.json'; }
c_module()  { raw "$RP" modules/web-server/variables.tf | grep -q 'variable "ami_id"' && raw "$RP" modules/web-server/main.tf | grep -qF 'coalesce(var.ami_id,'; }
c_launch()  { S=$(st stacks/golden/terraform.tfstate); AMI=$(printf '%s' "$S" | pj '[i["attributes"]["ami"] for r in d["resources"] if r["type"]=="aws_instance" for i in r["instances"]][0]'); \
              [ -n "$AMI" ] && printf '%s' "$GA" | grep -q "\"$AMI\"" && U=$(printf '%s' "$S" | pj 'd["outputs"]["web_urls"]["value"]["web-a"]') && web "$U" | grep -q 'Image ob-web 1\.0\.'; }
c_incident(){ incident "$DIR/incident.md" && grep -qi 'force_deregister' "$DIR/incident.md"; }
c_two()     { [ "$(printf '%s' "$GA" | pj 'len(d["Images"])')" -ge 2 ] 2>/dev/null; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · AWS …${ACCOUNT: -4} · Terraform $(terraform version 2>/dev/null | head -1 | cut -d' ' -f2)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "Packer 1.16.3 installed (signature-checked)"        "Step 0" c_packer
check 20 core    "Template: pinned plugin, Canonical, your IP, IMDSv2, encrypted, unique name, cloud-init clean" "Step 1: compare web.pkr.hcl with the block" c_tmpl
check 10 core    "golden.yml bakes no secret"                          "Step 1: nginx_status_token: \"\"" c_nosecret
check 20 core    "A golden AMI: IMDSv2, encrypted, expires, versioned" "Step 2: packer build" c_image
check 5  core    "manifest.json here, not in Git"                      "Steps 0 and 2" c_manifest
check 10 core    "Module takes ami_id"                                 "Step 4: the three module changes, committed" c_module
check 20 core    "A server runs the golden AMI and serves its page"    "Step 4: terraform apply in stacks/golden" c_launch
check 10 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 10 stretch "Two golden images built"                             "Step 5" c_two
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0709/verify.sh.tmp ~/codekerdos/labs/0709/verify.sh && chmod +x ~/codekerdos/labs/0709/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0709/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0709/verify.sh
```

| Check | Points |
|---|---|
| Packer installed; the template's security settings; no secret in the image | 35 |
| The image itself and its manifest | 25 |
| Module input and a server launched from the image | 30 |
| `incident.md` | 10 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0709/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0709`
3. The last 15 lines of `~/codekerdos/labs/0709/build.log`, and the link to `packer/web.pkr.hcl` in your `ob-infra` repository

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `VPCIdNotSpecified` / `No default VPC for this user` | The default VPC was deleted (Phase 3 cleanups sometimes do) | `aws ec2 create-default-vpc` |
| `Timeout waiting for SSH` | Your public IP changed during the build, or a VPN routes traffic differently from `checkip` | Re-run `source tf-env.sh` and the build; switch the VPN off for the build |
| `UnauthorizedOperation` early in the build | Your SSO session expired (they last a few hours) | `aws login --remote`, `source ~/codekerdos/labs/tf-env.sh`, build again |
| `Failed to initialize build "ob-web.amazon-ebs.web": … plugin … not installed` | `packer init .` wasn't run in this folder | `packer init .` |
| The Ansible step fails: `the role 'nginx' was not found` | `role_paths` doesn't point at the roles (run Packer from `packer/`) | `cd ~/codekerdos/labs/ob-infra/packer` and build from there |
| `Error: AMI Name: '…' is used by an existing AMI` | A fixed `ami_name` | The Fix-it: keep the timestamp |
| `terraform apply`: `Your query returned no results` (aws_ami) | No image with the tags yet, or it isn't `available` yet | Wait for the build to finish; check the tags in Step 3 |
| The page answers but `/` shows 404 for a few seconds | `boot.sh` runs after nginx starts | Wait 10 seconds; `/healthz` answers first |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Lab 0710 continues **in the same session** with this server and image: keep both. If you stop here for the day, destroy only the
server (the image costs about ₹2 a month until lab 0710's cleanup removes it):

```bash
source ~/codekerdos/labs/tf-env.sh && terraform -chdir=~/codekerdos/labs/ob-infra/stacks/golden destroy -auto-approve | tail -1
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Bake the generic, slow parts into an image; at boot, only write what's unique to the server. Never bake secrets.
- Packer: pinned plugins, a source filter with the publisher's owner ID, a build instance as locked down as a server, provisioners,
  and a manifest. The same Ansible roles configure images and running servers.
- Generalise images (`cloud-init clean`): every server gets its own identity and host keys.
- Find images by tags or a published ID; AMI names are unique, images are immutable releases that expire.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Building for several Regions or architectures in one run (`ami_regions`, `arm64` sources) and sharing images across accounts
- HCP Packer (image registry and channels), EC2 Image Builder, and Packer's SLSA provenance attestations (new in 1.16)
- Testing the image itself during the build (Goss, InSpec) before it's registered

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Packer: HCL templates](https://developer.hashicorp.com/packer/docs/templates/hcl_templates) · [Amazon EBS builder](https://developer.hashicorp.com/packer/integrations/hashicorp/amazon/latest/components/builder/ebs) · [Ansible Local provisioner](https://developer.hashicorp.com/packer/integrations/hashicorp/ansible/latest/components/provisioner/ansible-local)
- [`packer init`](https://developer.hashicorp.com/packer/docs/commands/init) · [Manifest post-processor](https://developer.hashicorp.com/packer/docs/post-processors/manifest) · [AMI deprecation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ami-deprecate.html)
- [Terraform `aws_ami` data source](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/ami) · [`coalesce`](https://developer.hashicorp.com/terraform/language/functions/coalesce)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0710 — The Image Pipeline: Built in CI, Released by ID, Rolled Out by Terraform](0710-image-pipeline.md)
