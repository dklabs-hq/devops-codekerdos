# Assignment Phase 8 — Kirana Express, Observed and Secured

| Phase | Covers | Effort | Cost | Tools |
|---|---|---|---|---|
| 8 · Monitoring, Logging & Security | Sessions 46–53 · Labs 0801–0816 | 6–8 hours at home (code, tests, design) + one build window of about 3 hours on AWS | 🟡 About US$0.60 of credits: two t3.micro and one m7i-flex.large server, three public IPs, a 30 GiB disk for about 3 hours; GuardDuty within its trial (or cents). **Destroyed the same day** | Terraform 1.17.3, Ansible 15.1.0, ansible-lint 26.11.1, Prometheus 3.17.0, node_exporter 1.13.1, blackbox exporter 0.30.0, Alertmanager 0.35.1, Grafana, Elasticsearch / Kibana / Filebeat 9.6.0, Trivy 0.76.2, Slack, AWS CLI |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Phase 8 ran on Kubernetes, where Helm charts and operators did much of the wiring. Most companies still run plenty of **virtual
machines**, and Kirana Express is one of them: two web servers you built with Terraform and Ansible in Phase 7. In this assignment
you give them what the shop got in Phase 8, **by hand-written code, without operators**: metrics with service discovery, alerts in
Slack, dashboards, central logs and security checks, then you prove it, and destroy it.

| Deliverable | What you prove | Points |
|---|---|---|
| Repository **`kirana-iac`** (from Phase 7) with the monitoring server, the new roles, tests and CI | You can build an observability stack on VMs from requirements, as code | Auto |
| The environment running, checked by `check.sh` | It works end to end: metrics, alerts, dashboards, logs, security | Auto (60) |
| The environment destroyed, checked by `check.sh --destroyed` | You leave nothing behind | Auto (10) |
| `OBSERVABILITY.md` | You can explain and defend your design | Auto + trainer (30) |

### The client

> 🎫 **Ticket KE-801 · from Orbit Bazaar's consulting arm:** "Kirana Express had a Sunday outage: one web server died, nobody
> noticed for six hours, and when they did, the logs were gone with the server. They want what we have: they find out first, from
> Slack, with the logs in one place, and security that doesn't depend on someone remembering. One engineer runs it, so it must be
> boring to operate."

**Requirements**

| # | Requirement |
|---|---|
| O1 | Everything from Phase 7 still holds (K1–K12: remote state `kirana/prod/terraform.tfstate` with locking, pins, the two web servers, least privilege, quality gates, `aws_ec2` inventory, host keys pinned). If Phase 7's cleanup deleted your state bucket, the Start-here block re-creates it |
| O2 | A monitoring server **`kirana-mon`** from Terraform: **m7i-flex.large**, Ubuntu 24.04 (SSM parameter), **30 GiB** encrypted gp3, **IMDSv2 required**, tags `Name = kirana-mon`, **`Role = monitoring`**, in a public subnet; it appears in the `instance_ids` and `public_ips` outputs |
| O3 | Network: the monitoring server's security group allows **only** SSH from your `/32` and **9200 from the web servers' security group**; the web servers' group gains **9100 from the monitoring group only** (a new `modules/kirana-web` variable with a `validation`). **No UI port** (9090, 9093, 3000, 5601) is open anywhere: you reach them through an SSH tunnel |
| O4 | The monitoring server's IAM role allows **only** `ec2:DescribeInstances` and `ec2:DescribeAvailabilityZones` (for service discovery); no managed policies |
| O5 | Ansible role **`node_exporter`**: version **1.13.1** from the official release, **checksum-verified**, a dedicated system user, a systemd service on **all three** servers |
| O6 | Ansible role **`prometheus`** on `kirana-mon`: Prometheus **3.17.0** (checksum-verified) on **127.0.0.1:9090**, retention **7 days**, targets from **`ec2_sd_configs`** filtered on `Project = kirana-express` (no IP addresses written anywhere), relabelled so `instance` = the **Name** tag and `role` = the **Role** tag; the **blackbox exporter 0.30.0** probes each web server's `/healthz` (job `storefront`, also from `ec2_sd_configs`); configuration validated by `promtool` before it's used |
| O7 | Alert rules in `ansible/roles/prometheus/files/kirana-alerts.yml`: at least **`KiranaSiteDown`** and **`KiranaNodeDown`** (critical, after 2 minutes) and **one warning** on resources (disk or memory), every rule with `severity`, `team: kirana`, `summary` and `description`; **unit tests** in `ansible/tests/kirana-alerts-test.yml` that pass with `promtool test rules` |
| O8 | Ansible role **`alertmanager`**: **0.35.1** on **127.0.0.1:9093**, routing `team = "kirana"` alerts to Slack **`#kirana-alerts`**; the webhook **only** in Ansible Vault (`ansible/group_vars/all/vault.yml`) and on the server in a file Alertmanager reads with `api_url_file` (mode `0640`, group `alertmanager`); configuration checked by `amtool check-config` before use; `KiranaNodeDown` **inhibits** `KiranaSiteDown` for the same instance |
| O9 | Ansible role **`grafana`**: from **apt.grafana.com**, a **pinned** release line, the package **held**, on **127.0.0.1:3000**, admin password from Vault, the Prometheus data source and a dashboard (uid **`kirana-nodes`**) **provisioned from files**; the role takes **`grafana_state: absent`** to uninstall cleanly, and you prove uninstall **and** reinstall |
| O10 | Logs: role **`elastic`** installs **Elasticsearch and Kibana 9.6.0** on `kirana-mon` (single node, **security and TLS on**, Kibana on **127.0.0.1:5601**, **7-day** ILM for Filebeat's data); role **`filebeat`** installs **Filebeat 9.6.0** on the web servers with the **nginx module** (access and error logs), shipping over **verified TLS** as a dedicated **`filebeat_writer`** user whose password comes from Vault into the **Filebeat keystore** (never into `filebeat.yml`) |
| O11 | Security: **GuardDuty** in Terraform (optional protections disabled), an **EventBridge** rule with `numeric >= 7` → SNS topic **`kirana-security`** → your email (subscription confirmed), proven with a sample finding; workflow **`.github/workflows/quality.yml`** green on `main`: `terraform fmt`, `terraform test`, `validate`, **Trivy** config (HIGH/CRITICAL) and **secret** scans, **promtool** rule tests, **ansible-lint** production |
| O12 | `OBSERVABILITY.md` (template provided): 8 sections, at least **700 words**, a ` ```mermaid ` **flowchart**; `evidence/` holds the live and destroyed results and the Grafana uninstall output; everything **destroyed the same day** |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start (at home)

The block checks your Phase 7 tools and repository, re-creates the state bucket if Phase 7's cleanup removed it, clones
`kirana-iac` into `~/codekerdos/labs/assignment-p8`, creates your Ansible Vault key **outside** the repository, and adds the
`OBSERVABILITY.md` template. It never overwrites your work.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/assignment-p8
cat > ~/codekerdos/labs/assignment-p8/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Assignment Phase 8 — Start here. Checks tools, re-creates the Terraform state bucket if needed (private, versioned,
# encrypted), clones kirana-iac, creates ~/.ansible/kirana-vault-pass (chmod 600, never in Git), adds OBSERVABILITY.md.
set -euo pipefail
W="$HOME/codekerdos/labs/assignment-p8"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
[ -f "$HOME/codekerdos/labs/tf-env.sh" ] || { echo "  ✖ tf-env.sh missing → Phase 7, lab 0701"; exit 1; }
. "$HOME/codekerdos/labs/tf-env.sh" >/dev/null
export PATH="$HOME/.local/bin:$PATH"
for t in terraform ansible-playbook ansible-lint trivy promtool amtool; do command -v "$t" >/dev/null || { echo "  ✖ $t missing (Phase 7 labs 0701/0707/0708, lab 0805, lab 0811)"; exit 1; }; done
[ -x "$HOME/codekerdos/labs/pin-hostkeys.sh" ] || { echo "  ✖ pin-hostkeys.sh missing → lab 0707"; exit 1; }
ok "terraform, ansible, ansible-lint, trivy, promtool, amtool, pin-hostkeys.sh"
if ! aws s3api head-bucket --bucket "$STATE_BUCKET" 2>/dev/null; then
  aws s3api create-bucket --bucket "$STATE_BUCKET" --region ap-south-1 --create-bucket-configuration LocationConstraint=ap-south-1 >/dev/null
  aws s3api put-public-access-block --bucket "$STATE_BUCKET" --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
  aws s3api put-bucket-versioning --bucket "$STATE_BUCKET" --versioning-configuration Status=Enabled
  aws s3api put-bucket-encryption --bucket "$STATE_BUCKET" --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
  ok "state bucket re-created: $STATE_BUCKET (private, versioned, encrypted)"
else ok "state bucket $STATE_BUCKET exists"; fi
REPO="$GHUSER/kirana-iac"
gh repo view "$REPO" --json name >/dev/null 2>&1 || { echo "  ✖ $REPO not found → Assignment Phase 7"; exit 1; }
[ -d kirana-iac/.git ] || gh repo clone "$REPO" kirana-iac -- -q
ok "kirana-iac in $W/kirana-iac"
mkdir -p "$HOME/.ansible"
[ -s "$HOME/.ansible/kirana-vault-pass" ] || ( umask 077; openssl rand -base64 32 > "$HOME/.ansible/kirana-vault-pass" )
chmod 600 "$HOME/.ansible/kirana-vault-pass"; ok "vault key ~/.ansible/kirana-vault-pass (600, outside the repository: back it up somewhere safe)"
cd kirana-iac; mkdir -p evidence ansible/tests ansible/group_vars/all
[ -f OBSERVABILITY.md ] || cat > OBSERVABILITY.md <<'DOC_MD'
# Kirana Express — Observability and Security Design

> Assignment Phase 8. Replace every `<…>` line with your own words. Keep the headings.

## 1. The problem and the requirements
<the Sunday outage, what Kirana needs, and O1–O12 in one paragraph>

## 2. Architecture
<a mermaid flowchart: the three servers, their security groups, what scrapes what, where logs flow, Slack, GuardDuty → EventBridge → SNS, the SSH tunnel; then two or three sentences>

## 3. Metrics and service discovery
<node_exporter and blackbox, ec2_sd_configs and the relabelling, retention, why no IP addresses are written anywhere>

## 4. Alerts and routing
<each rule and why it's a symptom worth waking someone for, the tests, the routes, the inhibition, what the drill showed>

## 5. Dashboards
<what the provisioned dashboard shows and why; provisioning vs clicking; the uninstall/reinstall proof and what survived it>

## 6. Logs
<Filebeat's nginx module, TLS and the CA, the filebeat_writer user and its privileges, the keystore, retention and its cost>

## 7. Security
<network (no UI ports, 9100/9200 between groups only), IAM for discovery and why Resource "*" is unavoidable there, Vault and where its key lives, pinned and checksum-verified downloads, GuardDuty and the email path, the CI gates, accepted Trivy risks>

## 8. Operating it, production gaps and cost
<build, configure, drill, destroy commands in order; at least four production changes (HA, managed services, private subnets, SSO for Grafana, a paging tool, long-term storage); what the build window cost>
DOC_MD
ok "OBSERVABILITY.md template"
echo "READY — work in ~/codekerdos/labs/assignment-p8/kirana-iac"
START_SH
mv ~/codekerdos/labs/assignment-p8/start-lab.sh.tmp ~/codekerdos/labs/assignment-p8/start-lab.sh && chmod +x ~/codekerdos/labs/assignment-p8/start-lab.sh && ~/codekerdos/labs/assignment-p8/start-lab.sh
```

</details>

✅ **Checkpoint:** the tools line, the state bucket line, `kirana-iac in …`, the vault key line, the template, `READY`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📐 The Specification

### Part 1 · Terraform (at home, no AWS cost)

Add to `envs/prod/` (for example `monitoring.tf` and `security.tf`) and to `modules/kirana-web/`:

- The monitoring server, its security group and IAM role (O2–O4). The web group refers to the monitoring group and the monitoring
  group to the web group: write the monitoring group's rules as **separate** `aws_vpc_security_group_ingress_rule` resources, or
  Terraform reports a cycle.
- The web module's new variable for the 9100 source (a list of security group IDs, `validation` that each starts with `sg-`), used
  in a `dynamic "ingress"` block. Mixing inline rules and rule resources on the **same** group makes Terraform fight itself: keep the
  web group inline, the monitoring group as resources.
- GuardDuty with each optional protection off (`aws_guardduty_detector_feature`), the SNS topic, its **policy** (only
  `events.amazonaws.com`, only from your rule's ARN), the email subscription (`TF_VAR_alert_email`), the EventBridge rule and target
  (O11).
- A `tunnel` output with the SSH command that forwards 9090, 9093, 3000 and 5601 to `127.0.0.1` on the monitoring server.

Run the gates before you apply:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/assignment-p8/kirana-iac
terraform fmt -check -recursive
terraform -chdir=modules/kirana-web init -backend=false >/dev/null && terraform -chdir=modules/kirana-web test
terraform -chdir=envs/prod init -backend=false >/dev/null && terraform -chdir=envs/prod validate
trivy config --severity HIGH,CRITICAL --exit-code 1 .
```

> 💡 Add at least one `terraform test` run for the new variable's validation (`expect_failures = [var.metrics_source_sg_ids]`).
> Trivy may report a finding on a **different** resource than you expect (for example on the bucket's encryption configuration):
> put the `#trivy:ignore:<ID>` comment, with its reason, above the resource Trivy names.

### Part 2 · Ansible (at home)

Create the six roles (`ansible-galaxy role init --init-path ansible/roles <name>`, delete what you don't use) and extend `site.yml`:
web storefront (Phase 7) → `node_exporter` on `role_web:role_monitoring` → `prometheus`, `alertmanager`, `grafana`, `elastic` on
`role_monitoring` → `filebeat` on `role_web`. Rules:

- Variables prefixed with the role name; versions and **SHA-256 checksums** in `defaults/` (`get_url … checksum: "sha256:…"`). The
  checksums are on the [Prometheus download page](https://prometheus.io/download/) and in each release's `sha256sums.txt`.
- Secrets come from Vault, encrypted **per value** (as in lab 0708), in `ansible/group_vars/all/vault.yml`:
  `vault_kirana_slack_webhook`, `vault_kirana_grafana_admin_password`, `vault_kirana_filebeat_password`. Add
  `vault_password_file = ~/.ansible/kirana-vault-pass` to `ansible.cfg`. Tasks that handle secrets get `no_log: true`.
- Validate before replacing: `template … validate: promtool check config --syntax-only %s`, `amtool check-config %s`, `promtool
  check rules %s`.
- Every service listens on **127.0.0.1** except node_exporter (9100) and Elasticsearch (9200), which the security groups restrict.
- Elasticsearch's package turns security on and creates certificates at install; keep those settings when you template
  `elasticsearch.yml`. Set the `elastic` password **once** with `elasticsearch-reset-password -u elastic -b -s` into a root-only file
  on the server (`creates:` makes it idempotent), give Kibana its `kibana_system` password through the **Kibana keystore**, and
  create `filebeat_writer` with the security API (`ansible.builtin.uri`, `ca_path` = the generated `http_ca.crt`).
- Filebeat trusts that CA (copied from the monitoring server) and connects to its **private** IP.
- The play must be **idempotent**: a second run and `--check` report `changed=0`.

```bash
cd ~/codekerdos/labs/assignment-p8/kirana-iac/ansible
printf '%s' 'https://hooks.slack.com/services/…' | ansible-vault encrypt_string --stdin-name vault_kirana_slack_webhook > group_vars/all/vault.yml
ansible-lint --profile production site.yml roles
promtool test rules tests/kirana-alerts-test.yml
```

> ⚠️ Type the real webhook only into that `printf` at your own terminal (or use `read -rs` as in lab 0805); the vault file is safe
> to commit, the webhook in plain text never is. Create a **new** Slack channel `#kirana-alerts` and a new webhook for it.

### Part 3 · CI (at home)

Write `.github/workflows/quality.yml` that runs on pull requests and pushes to `main`: `hashicorp/setup-terraform@v4` (1.17.3),
`terraform fmt -check -recursive`, the module test, `validate`; Trivy 0.76.2 **checksum-verified** with `trivy config` (HIGH,
CRITICAL) and `trivy fs --scanners secret`; promtool 3.17.0 checksum-verified with `promtool test rules`; `ansible-lint
--profile production` (install it **into** the `ansible` pipx environment with `pipx inject --include-apps`, so it sees the
collections). Push and make it green **before** the build window.

### Part 4 · The build window (real AWS, about 3 hours)

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/assignment-p8/kirana-iac/envs/prod
export TF_VAR_alert_email="you@example.com"     # your real address
terraform init -backend-config="bucket=$STATE_BUCKET"
terraform plan -out=tfplan | grep -E '^Plan:'
terraform apply tfplan | tail -3
~/codekerdos/labs/pin-hostkeys.sh .
cd ../../ansible
ansible-inventory --graph
ansible-playbook site.yml -e "kirana_web_backup_bucket=$(terraform -chdir=../envs/prod output -raw backup_bucket)"
ansible-playbook site.yml -e "kirana_web_backup_bucket=$(terraform -chdir=../envs/prod output -raw backup_bucket)" --check | tail -5
```

Confirm the SNS subscription email. Then open the tunnel in a second terminal (`terraform -chdir=../envs/prod output -raw tunnel`)
and check http://localhost:9090/targets (3 node targets, 2 storefront probes, all **up**, named by server), Grafana on :3000, Kibana
on :5601 (log in as `elastic`: `ssh … sudo cat /root/.kirana-elastic-password`; create a data view `filebeat-*`).

### Part 5 · Prove it

1. **The drill:** stop nginx on one web server for 4 minutes, then start it again. `KiranaSiteDown` must reach `#kirana-alerts`,
   then resolve. Write the times down for `OBSERVABILITY.md` section 4.
   `ssh -i ~/.ssh/ob-iac -o UserKnownHostsFile=~/codekerdos/labs/ob-iac_known_hosts ubuntu@<web-a IP> sudo systemctl stop nginx`
2. **Logs:** in Kibana, find the nginx error lines and the gap in access lines from the drill.
3. **Security email:** `aws guardduty create-sample-findings --detector-id "$(aws guardduty list-detectors --query 'DetectorIds[0]' --output text)" --finding-types 'Backdoor:EC2/C&CActivity.B!DNS'` → an email within minutes.
4. **Grafana uninstall and reinstall:** run the play with `--tags grafana -e grafana_state=absent`, save its output as
   `evidence/grafana-uninstall.txt`, check Grafana is gone (`curl -s localhost:3000` through the tunnel fails), then run `--tags
   grafana` again: the provisioned data source and dashboard come back by themselves. That's the point of provisioning.
5. Run `check.sh` (below), fix anything ❌ **in code**, push, re-run; copy the result to `evidence/live-result.txt`.

### Part 6 · Destroy (the same day)

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/assignment-p8/kirana-iac/envs/prod
export TF_VAR_alert_email="you@example.com"
terraform destroy -auto-approve | tail -1
~/codekerdos/labs/assignment-p8/check.sh --destroyed
cp ~/codekerdos/labs/assignment-p8/destroyed/assignment-result.txt ../../evidence/destroyed-result.txt
cd ../.. && git add evidence && git commit -m "KE-801: evidence (live and destroyed)" && git push
```

### Part 7 · Document it: `OBSERVABILITY.md`

All **8 sections** (no `<…>` line left), at least **700 words**, a ` ```mermaid ` **`flowchart`** in section 2, every requirement
O1–O12 visibly addressed, the drill's times in section 4.

### Stretch goals

| # | Goal |
|---|---|
| S1 | A **Grafana dashboard for logs**: provision an Elasticsearch data source (a second read-only user, as in Mini Project 7) and a panel of nginx 5xx per server |
| S2 | **Alertmanager routing tests in CI**: render `alertmanager.yml.j2` with dummy values in the workflow and run `amtool config routes test` for a critical and a warning alert |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Check Your Work

Run it **twice**: with everything running (Part 5), and after `destroy` with `--destroyed` (Part 6). It reads your repository on
GitHub, your Terraform state, your AWS account, and your servers over SSH (host keys pinned); it never needs your passwords: it
uses the root-only file on the monitoring server through `sudo`.

<details>
<summary>👉 <b>Click to view</b> — create <code>check.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/assignment-p8
cat > ~/codekerdos/labs/assignment-p8/check.sh.tmp <<'CHECK_SH'
#!/usr/bin/env bash
# Assignment Phase 8 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/assignment-p8/assignment-result.txt for submission.
# Read-only: it reads your assignment repository on GitHub, your Terraform state, your AWS account and your servers (over SSH); it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=assignment-p8; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
MODE=live; [ "${1:-}" = "--destroyed" ] && MODE=destroyed
[ "$MODE" = destroyed ] && DIR="$DIR/destroyed" && mkdir -p "$DIR"
export PATH="$HOME/.local/bin:$PATH"
. "$HOME/codekerdos/labs/tf-env.sh" >/dev/null 2>&1 || true
RP="$GHUSER/kirana-iac"; K="$HOME/codekerdos/labs/assignment-p8/kirana-iac"; P=kirana-express; KH="$HOME/codekerdos/labs/ob-iac_known_hosts"
S=$(aws s3 cp "s3://${STATE_BUCKET:-none}/kirana/prod/terraform.tfstate" - 2>/dev/null)
R=$(printf '%s' "$S" | python3 -c 'import json,sys
try: d=json.load(sys.stdin)
except Exception: sys.exit()
for r in d.get("resources",[]):
    if r["mode"]=="managed":
        for i in r["instances"]: print((r.get("module","")+"." if r.get("module") else "")+r["type"]+"."+r["name"])' 2>/dev/null)
IJ=$(a ec2 describe-instances --filters Name=tag:Project,Values=$P Name=instance-state-name,Values=running --output json)
ij() { printf '%s' "$IJ" | pj "$1"; }
ipof() { ij '[i.get("PublicIpAddress","") for r in d["Reservations"] for i in r["Instances"] if {"Key":"Name","Value":"'"$1"'"} in i.get("Tags",[])][0]' 2>/dev/null; }
MON=$(ipof kirana-mon)
rsh() { ssh -n -o BatchMode=yes -o ConnectTimeout=10 -o StrictHostKeyChecking=yes -o UserKnownHostsFile="$KH" -i "$HOME/.ssh/ob-iac" "ubuntu@$1" "$2" 2>/dev/null; }
mon() { [ -n "$MON" ] && rsh "$MON" "$1"; }
pq()  { B=$(printf '%s' "$1" | base64 -w0); mon "curl -s --data-urlencode query=\"\$(echo $B | base64 -d)\" http://127.0.0.1:9090/api/v1/query"; }
pv()  { pq "$1" | pj 'd["data"]["result"][0]["value"][1] if d["data"]["result"] else ""'; }
esq() { BODY=${3:-}; [ -n "$BODY" ] || BODY='{}'; B=$(printf '%s' "$BODY" | base64 -w0); mon "echo $B | base64 -d | sudo sh -c 'curl -s --cacert /etc/elasticsearch/certs/http_ca.crt -u \"elastic:\$(cat /root/.kirana-elastic-password)\" -H \"Content-Type: application/json\" -X $1 \"https://localhost:9200$2\" --data-binary @-'"; }
TMPD=$(mktemp -d); trap 'rm -rf "$TMPD"' EXIT; CL="$TMPD/kirana-iac"
[ "$MODE" = live ] && { gh repo clone "$RP" "$CL" -- -q --depth 1 >/dev/null 2>&1 || mkdir -p "$CL"; }
c_base()    { [ "$(printf '%s\n' "$R" | grep -c .)" -ge 30 ] && grep -qE 'use_lockfile *= *true' "$CL/envs/prod/versions.tf" \
              && [ "$(ij 'sorted(t["Value"] for r in d["Reservations"] for i in r["Instances"] for t in i.get("Tags",[]) if t["Key"]=="Name")')" = "['kirana-mon', 'kirana-web-a', 'kirana-web-b']" ]; }
c_mon()     { [ "$(ij 'sum(1 for r in d["Reservations"] for i in r["Instances"] if i["InstanceType"]=="m7i-flex.large" and i["MetadataOptions"]["HttpTokens"]=="required" and {"Key":"Role","Value":"monitoring"} in i.get("Tags",[]))')" = 1 ] \
              && MID=$(ij '[i["InstanceId"] for r in d["Reservations"] for i in r["Instances"] if {"Key":"Name","Value":"kirana-mon"} in i.get("Tags",[])][0]') \
              && [ "$(a ec2 describe-volumes --filters Name=attachment.instance-id,Values="$MID" --query 'Volumes[0].[Size,Encrypted]' --output text)" = "30	True" ]; }
c_sg()      { MSG=$(ij '[g["GroupId"] for r in d["Reservations"] for i in r["Instances"] if {"Key":"Name","Value":"kirana-mon"} in i.get("Tags",[]) for g in i["SecurityGroups"]][0]'); \
              WSG=$(ij '[g["GroupId"] for r in d["Reservations"] for i in r["Instances"] if {"Key":"Role","Value":"web"} in i.get("Tags",[]) for g in i["SecurityGroups"]][0]'); \
              a ec2 describe-security-groups --group-ids "$MSG" "$WSG" --output json | python3 -c '
import json, sys
m, w = sys.argv[1], sys.argv[2]
g = {s["GroupId"]: s["IpPermissions"] for s in json.load(sys.stdin)["SecurityGroups"]}
ok_m = all((p.get("FromPort") == 22 and all(r["CidrIp"].endswith("/32") for r in p.get("IpRanges", [])) and not p.get("UserIdGroupPairs"))
           or (p.get("FromPort") == 9200 and not p.get("IpRanges") and [u["GroupId"] for u in p.get("UserIdGroupPairs", [])] == [w]) for p in g[m])
ok_w = any(p.get("FromPort") == 9100 and not p.get("IpRanges") and [u["GroupId"] for u in p.get("UserIdGroupPairs", [])] == [m] for p in g[w]) \
       and not any(p.get("FromPort") in (9090, 9093, 3000, 5601, 9200) for p in g[w])
sys.exit(0 if ok_m and ok_w else 1)' "$MSG" "$WSG"; }
c_iam()     { PR=$(ij '[i["IamInstanceProfile"]["Arn"].split("/")[-1] for r in d["Reservations"] for i in r["Instances"] if {"Key":"Name","Value":"kirana-mon"} in i.get("Tags",[])][0]'); \
              ROLE=$(a iam get-instance-profile --instance-profile-name "$PR" --query 'InstanceProfile.Roles[0].RoleName' --output text); [ -n "$ROLE" ] \
              && [ "$(a iam list-attached-role-policies --role-name "$ROLE" --query 'length(AttachedPolicies)' --output text)" = 0 ] \
              && PN=$(a iam list-role-policies --role-name "$ROLE" --query 'PolicyNames' --output text) && [ -n "$PN" ] \
              && for N in $PN; do a iam get-role-policy --role-name "$ROLE" --policy-name "$N" --query PolicyDocument --output json | pj 'all(set([s["Action"]] if isinstance(s["Action"],str) else s["Action"]) <= {"ec2:DescribeInstances","ec2:DescribeAvailabilityZones"} for s in d["Statement"])' | grep -qx True || return 1; done; }
c_nodes()   { [ "$(pv 'count(up{job="node"} == 1)')" = 3 ] && [ "$(pq 'up{job="node"}' | pj 'sorted(r["metric"].get("instance") for r in d["data"]["result"])')" = "['kirana-mon', 'kirana-web-a', 'kirana-web-b']" ] \
              && [ "$(pq 'up{job="node"}' | pj 'sorted(set(r["metric"].get("role","") for r in d["data"]["result"]))')" = "['monitoring', 'web']" ]; }
c_probes()  { [ "$(pv 'count(probe_success{job="storefront"} == 1)')" = 2 ] && ! grep -rqE '([0-9]{1,3}\.){3}[0-9]{1,3}:9100' "$CL/ansible" --include='*.j2' --include='*.yml'; }
c_pins()    { mon "/usr/local/bin/prometheus --version 2>&1 | head -1; /usr/local/bin/node_exporter --version 2>&1 | head -1; /usr/local/bin/alertmanager --version 2>&1 | head -1" > "$TMPD/v" \
              && grep -q 'version 3.17.0' "$TMPD/v" && grep -q 'version 1.13.1' "$TMPD/v" && grep -q 'version 0.35.1' "$TMPD/v" \
              && grep -rq 'checksum: "sha256:' "$CL/ansible/roles/node_exporter/tasks" "$CL/ansible/roles/prometheus/tasks" "$CL/ansible/roles/alertmanager/tasks"; }
c_local()   { L=$(mon "ss -ltnH | awk '{print \$4}'"); for p in 9090 9093 3000 5601; do printf '%s\n' "$L" | grep -qx "127.0.0.1:$p" || return 1; printf '%s\n' "$L" | grep -qE "^(0\.0\.0\.0|\*|\[::\]):$p\$" && return 1; done; return 0; }
c_rules()   { mon "curl -s http://127.0.0.1:9090/api/v1/rules?type=alert" | pj 'sorted(r["name"] for g in d["data"]["groups"] for r in g["rules"])' > "$TMPD/r" \
              && grep -q KiranaSiteDown "$TMPD/r" && grep -q KiranaNodeDown "$TMPD/r" \
              && (cd "$CL/ansible" && promtool test rules tests/kirana-alerts-test.yml >/dev/null 2>&1); }
c_am()      { mon "curl -s http://127.0.0.1:9093/api/v2/status" | pj 'd["config"]["original"]' > "$TMPD/am" && grep -q 'api_url_file' "$TMPD/am" && ! grep -q 'hooks.slack.com' "$TMPD/am" \
              && grep -q 'KiranaNodeDown' "$TMPD/am" && [ "$(mon 'stat -c "%a %G" /etc/alertmanager/slack-webhook')" = "640 alertmanager" ]; }
c_vault()   { head -c 400 "$CL/ansible/group_vars/all/vault.yml" | grep -q 'ANSIBLE_VAULT' && ! git -C "$CL" log -p 2>/dev/null | grep -q 'hooks.slack.com/services/T' \
              && ! (cd "$CL" && git ls-files | grep -qiE 'vault-pass|\.vault_pass'); }
c_drill()   { [ "$(pv 'max_over_time(ALERTS{alertname="KiranaSiteDown", alertstate="firing"}[24h])')" = 1 ] \
              && [ "$(mon 'curl -s http://127.0.0.1:9093/metrics' | awk '/^alertmanager_notifications_total\{integration="slack"/{s+=$2} /^alertmanager_notifications_failed_total\{integration="slack"/{f+=$2} END{print int(s-f)}')" -ge 2 ]; }
c_grafana() { mon 'curl -s http://127.0.0.1:3000/api/health' | grep -q '"database": *"ok"' && [ "$(mon 'dpkg --get-selections grafana')" != "" ] && mon 'dpkg --get-selections grafana' | grep -q hold \
              && mon 'grep -q "url: http://127.0.0.1:9090" /etc/grafana/provisioning/datasources/*.yml && grep -q "\"uid\": *\"kirana-nodes\"" /var/lib/grafana/dashboards/*.json' \
              && grep -qiE 'grafana' "$CL/evidence/grafana-uninstall.txt" && grep -q 'changed=' "$CL/evidence/grafana-uninstall.txt"; }
c_es()      { [ "$(esq GET /_cluster/health | pj 'd["status"]')" != red ] && [ -n "$(esq GET /_cluster/health | pj 'd["status"]')" ] \
              && [ "$(esq GET /_ilm/policy/filebeat | pj 'd["filebeat"]["policy"]["phases"]["delete"]["min_age"]')" = 7d ] \
              && [ "$(esq GET /_security/user/filebeat_writer | pj 'd["filebeat_writer"]["roles"]')" = "['filebeat_writer']" ] \
              && mon 'curl -s http://127.0.0.1:5601/api/status' | grep -q '"level":"available"'; }
c_logs()    { [ "$(esq GET '/filebeat-*/_search?size=0' '{"query":{"bool":{"filter":[{"term":{"event.dataset":"nginx.access"}},{"range":{"@timestamp":{"gte":"now-24h"}}}]}},"aggs":{"h":{"terms":{"field":"host.name"}}}}' | pj 'len(d["aggregations"]["h"]["buckets"])')" -ge 2 ] \
              && W=$(ipof kirana-web-a) && [ "$(rsh "$W" 'sudo grep -c "ES_PWD" /etc/filebeat/filebeat.yml')" -ge 1 ] && rsh "$W" 'sudo filebeat keystore list' | grep -qx ES_PWD; }
c_guard()   { D=$(a guardduty list-detectors --query 'DetectorIds[0]' --output text); [ -n "$D" ] && [ "$D" != None ] && [ "$(a guardduty get-detector --detector-id "$D" --query Status --output text)" = ENABLED ] \
              && a events describe-rule --name kirana-guardduty-high --query EventPattern --output text | grep -q '"numeric"' \
              && TA=$(a sns list-topics --query "Topics[?ends_with(TopicArn, ':kirana-security')].TopicArn" --output text) && [ -n "$TA" ] \
              && a sns list-subscriptions-by-topic --topic-arn "$TA" --query 'Subscriptions[?Protocol==`email`].SubscriptionArn' --output text | grep -q '^arn:' \
              && [ "$(a cloudwatch get-metric-statistics --namespace AWS/Events --metric-name Invocations --dimensions Name=RuleName,Value=kirana-guardduty-high --start-time "$(date -u -d '-24 hours' +%FT%TZ)" --end-time "$(date -u +%FT%TZ)" --period 86400 --statistics Sum --query 'Datapoints[0].Sum' --output text | cut -d. -f1)" -ge 1 ] 2>/dev/null; }
c_ci()      { [ "$(g "repos/$RP/actions/workflows/quality.yml/runs?branch=main&per_page=1" --jq '.workflow_runs[0].conclusion')" = success ] \
              && W=$(cat "$CL/.github/workflows/quality.yml") && for t in 'terraform test' 'trivy config' 'scanners secret' 'promtool test rules' 'ansible-lint --profile production' 'sha256sum -c'; do printf '%s' "$W" | grep -q "$t" || return 1; done; }
c_idem()    { [ "$(git -C "$K" rev-parse HEAD 2>/dev/null)" = "$(g "repos/$RP/commits/main" --jq .sha)" ] && BK=$(printf '%s' "$S" | pj 'd["outputs"]["backup_bucket"]["value"]') \
              && O=$(cd "$K/ansible" && ansible-playbook site.yml -e "kirana_web_backup_bucket=$BK" --check 2>/dev/null) \
              && [ "$(printf '%s\n' "$O" | grep -cE '^kirana-(web-[ab]|mon) +: ok=[0-9]+ +changed=0 +unreachable=0 +failed=0')" -eq 3 ]; }
c_design()  { M="$CL/OBSERVABILITY.md"; [ "$(grep -c '^## [1-8]\. ' "$M")" -ge 8 ] && [ "$(wc -w < "$M")" -ge 700 ] && grep -q '```mermaid' "$M" && grep -q 'flowchart' "$M" && ! grep -qE '^<.*>$' "$M"; }
c_s1()      { mon 'grep -lq "type: elasticsearch" /etc/grafana/provisioning/datasources/*.yml'; }
c_s2()      { grep -q 'amtool config routes test' "$CL/.github/workflows/quality.yml"; }
d_state()   { [ -n "$S" ] && [ -z "$R" ]; }
d_aws()     { [ "$(a ec2 describe-instances --filters Name=tag:Project,Values=$P Name=instance-state-name,Values=pending,running,stopping,stopped --query 'length(Reservations[].Instances[])' --output text)" = 0 ] \
              && [ "$(a ec2 describe-vpcs --filters Name=tag:Project,Values=$P --query 'length(Vpcs)' --output text)" = 0 ]; }
d_sec()     { [ "$(a guardduty list-detectors --query 'length(DetectorIds)' --output text)" = 0 ] && [ -z "$(a sns list-topics --query "Topics[?ends_with(TopicArn, ':kirana-security')].TopicArn" --output text)" ] \
              && ! a events describe-rule --name kirana-guardduty-high >/dev/null 2>&1; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Assignment Phase 8 · check.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · AWS: $(aws sts get-caller-identity --query Arn --output text 2>/dev/null | sed 's#.*:##')"
line "──────────────────────────────────────────────────────────────────────"
line "Mode: $MODE"
if [ "$MODE" = live ]; then
check 4  core    "O1 state with locking, three Kirana servers"        "O1: terraform apply from envs/prod" c_base
check 4  core    "O2 kirana-mon: m7i-flex.large, IMDSv2, 30 GiB encrypted" "O2" c_mon
check 4  core    "O3 security groups: no UI ports, 9100/9200 between groups" "O3" c_sg
check 3  core    "O4 monitoring role: two Describe actions only"      "O4" c_iam
check 5  core    "O5–O6 three node targets up, named by Name/Role tags" "O6: ec2_sd_configs + relabel_configs" c_nodes
check 3  core    "O6 both storefront probes succeed; no IPs in configs" "O6: blackbox via ec2_sd_configs" c_probes
check 3  core    "O5–O8 pinned versions, checksums in the roles"      "O5–O8" c_pins
check 3  core    "O6–O10 UIs listen on 127.0.0.1 only"                "web.listen-address, http_addr, server.host" c_local
check 3  core    "O7 rules loaded, unit tests pass"                   "O7" c_rules
check 3  core    "O8 Alertmanager: api_url_file, inhibition, 0640 file" "O8" c_am
check 3  core    "O8 webhook only in Vault; no vault key in Git"      "Part 2" c_vault
check 3  core    "Drill: KiranaSiteDown fired, Slack delivered"       "Part 5, step 1" c_drill
check 3  core    "O9 Grafana provisioned, held; uninstall evidence"   "O9, Part 5 step 4" c_grafana
check 3  core    "O10 Elasticsearch, 7-day ILM, filebeat_writer, Kibana" "O10" c_es
check 3  core    "O10 nginx logs from both web servers; password in keystore" "O10" c_logs
check 3  core    "O11 GuardDuty → EventBridge (numeric) → SNS email, used" "O11, Part 5 step 3" c_guard
check 3  core    "O11 quality.yml green with every gate"              "Part 3" c_ci
check 2  core    "Ansible idempotent (--check), code pushed"          "Part 2: git push" c_idem
check 2  core    "O12 OBSERVABILITY.md: 8 sections, 700+ words, flowchart" "Part 7" c_design
check 5  stretch "S1 Elasticsearch data source in Grafana"            "S1" c_s1
check 5  stretch "S2 Alertmanager route tests in CI"                  "S2" c_s2
else
check 4  core    "State kept, and empty (everything destroyed)"       "Part 6: terraform destroy" d_state
check 3  core    "No Kirana servers or VPC left"                      "Part 6" d_aws
check 3  core    "No detector, topic or rule left"                    "Part 6 (they're in Terraform)" d_sec
fi
line "──────────────────────────────────────────────────────────────────────"
line "Automatic checks: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX   ·   The trainer marks the rest (see Rubric)"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/assignment-result.txt"; echo "Saved to $DIR/assignment-result.txt"
CHECK_SH
mv ~/codekerdos/labs/assignment-p8/check.sh.tmp ~/codekerdos/labs/assignment-p8/check.sh && chmod +x ~/codekerdos/labs/assignment-p8/check.sh
echo "✔ check.sh created. Run it with: ~/codekerdos/labs/assignment-p8/check.sh"
```

</details>

```bash
~/codekerdos/labs/assignment-p8/check.sh
```

The live result is saved in `~/codekerdos/labs/assignment-p8/assignment-result.txt`, the destroyed one in
`~/codekerdos/labs/assignment-p8/destroyed/assignment-result.txt`. Both go into `evidence/`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📊 Rubric (100 points)

| Area | Points | Full marks look like |
|---|---|---|
| Automatic checks, live | 60 | Every core line of `check.sh` is ✅ |
| Automatic checks, destroyed | 10 | Every core line of `check.sh --destroyed` is ✅ |
| Design reasoning | 15 | Every component tied to the outage and to O1–O12; honest trade-offs (one monitoring server is a single point of failure; self-run Elasticsearch vs a managed service; 7 days of logs) |
| Security thinking | 10 | Each control with the risk it removes: tunnel-only UIs, group-to-group rules, the Describe-only role, Vault, checksums, TLS for logs, the keystore, the email path |
| Clarity | 5 | The diagram matches the code; section 8 lets someone else build, drill and destroy it |

> **Pass mark:** 60 / 100.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📤 Submission

1. The link to `kirana-iac` (code, `OBSERVABILITY.md`, `evidence/live-result.txt`, `evidence/destroyed-result.txt`,
   `evidence/grafana-uninstall.txt`)
2. Screenshots: both `check.sh` results, Prometheus **Targets**, the `KiranaSiteDown` message in Slack, the Grafana dashboard,
   Kibana Discover with nginx logs (hide account IDs, IPs and email addresses)
3. Stretch: S1 and S2 in the same repository

With Mini Project 7 this is the portfolio pair for Phase 8: "I make systems observable and secure, on Kubernetes and on plain
VMs, as code."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Cycle: aws_security_group.mon, module.web…` | Both groups refer to each other with inline rules | Monitoring group rules as `aws_vpc_security_group_ingress_rule` resources (Part 1) |
| Prometheus targets: `no such host` / none found | The monitoring role lacks `ec2:DescribeInstances`, or the filter tag is wrong | `journalctl -u prometheus \| grep ec2`; the role from O4; `tag:Project` |
| Node targets `context deadline exceeded` | 9100 not open from the monitoring group | O3: the web module's new variable |
| `validate` fails on `prometheus.yml` | YAML or a relabel error | Run `promtool check config` on the server against the rendered file; read the line |
| Elasticsearch won't start: `max virtual memory areas vm.max_map_count [65530] is too low` | Listening beyond localhost enables bootstrap checks | `ansible.posix.sysctl` `vm.max_map_count=262144` before starting |
| Filebeat: `x509: certificate signed by unknown authority` | Wrong CA, or connecting by a name not in the certificate | Copy `http_ca.crt` from the monitoring server; connect to its **private IP** (it's in the certificate) |
| Filebeat: `401 Unauthorized` | Keystore password differs from the user's | Change the vault value, run the play: the hash marker updates the keystore |
| Grafana uninstall leaves `/var/lib/grafana` | Only the package was removed | Remove data, config, the APT source and key too (O9) |
| `--check` shows `changed` on a `shell` task | No `creates:`, or it isn't skipped in check mode | `creates:`, or turn it into a handler |
| `check.sh`: SSH checks ❌ | Host keys not pinned for the new server, or your IP changed | `~/codekerdos/labs/pin-hostkeys.sh envs/prod`; `source tf-env.sh` and `terraform apply` (admin CIDR) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup — End of Phase 8

After the assignment is marked: the destroy in Part 6 removed everything this assignment created. If you re-created the state
bucket in the Start-here block and have nothing else in it, remove it as at the end of Phase 7 (`phase7-leftovers.sh` must show
**0 resources** for every key first). Delete the Slack app's webhooks you no longer need (**api.slack.com/apps → Orbit Alerts →
Incoming Webhooks**), and keep `~/.ansible/kirana-vault-pass` only as long as the vault file exists.
