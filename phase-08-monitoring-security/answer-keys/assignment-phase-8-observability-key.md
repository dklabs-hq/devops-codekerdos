# Answer Key — Assignment Phase 8: Kirana Express, Observed and Secured

> 🔒 Trainer and grader use only. `check.sh` gives the automatic 70 points (60 live, 10 destroyed); this key covers the expected
> design, the 30 trainer-marked points, common mistakes, and a **reference solution** you can publish, build, drill and destroy to
> demonstrate or compare.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## The expected design

| Requirement | What a strong answer does |
|---|---|
| O1 · base | Phase 7's code untouched except the web module's new variable; the same backend key; a re-created state bucket only if the old one is gone |
| O2 · server | `aws_instance.mon` (m7i-flex.large, SSM AMI with `ignore_changes`, IMDSv2, 30 GiB encrypted gp3, `Role = monitoring`), merged into `instance_ids` / `public_ips` |
| O3 · network | Web group: inline rules plus a `dynamic "ingress"` for 9100 from `var.metrics_source_sg_ids` (validated `sg-…`); monitoring group: no inline rules, `aws_vpc_security_group_ingress_rule` for SSH (admin /32) and 9200 (`referenced_security_group_id` = web group), one egress rule |
| O4 · IAM | One inline policy: `ec2:DescribeInstances`, `ec2:DescribeAvailabilityZones` on `*` with a comment why; no managed policy (no SSM either) |
| O5 · node_exporter | `get_url` with `checksum: sha256:…`, a system user, a hardened unit (`NoNewPrivileges`, `ProtectSystem`), on `role_web:role_monitoring` |
| O6 · Prometheus | `ec2_sd_configs` with `tag:Project` and `instance-state-name` filters; `relabel_configs` for `instance`, `role` (and `az`); the blackbox job rewriting `__address__` to `127.0.0.1:9115` and `__param_target` to `http://<ip>/healthz`; `validate: promtool check config --syntax-only %s`; `--web.listen-address=127.0.0.1:9090`, 7d retention |
| O7 · rules | Symptoms (site down, node down) as critical, resources as warnings; tests with a healthy case and failing cases including annotations |
| O8 · Alertmanager | `api_url_file` pointing at a 0640 file written from Vault with `no_log`; routes on `team` + `severity`; the inhibition with `equal: [instance]`; `validate: amtool check-config %s`; `--cluster.listen-address=` (single node) |
| O9 · Grafana | Key in `/etc/apt/keyrings`, `signed-by`, `grafana=<line>.*`, `dpkg_selections: hold`, `grafana.ini` with `http_addr = 127.0.0.1`, provisioning files; an `absent` branch that stops, unholds, purges and removes source, key, config and data |
| O10 · logs | The install's security settings kept; `vm.max_map_count`; heap 2g; `elastic` password set once (`creates:`), `kibana_system` via the Kibana keystore; `filebeat_writer` via `uri` with `ca_path`; ILM `delete` at 7d; Filebeat: nginx module, `ssl.certificate_authorities`, private IP, `${ES_PWD}` from the keystore (updated by a handler when the vault value's hash changes) |
| O11 · security + CI | GuardDuty with six `aws_guardduty_detector_feature` set `DISABLED`; topic policy limited to the rule's ARN; `numeric >= 7`; the workflow with every gate and pinned, checksum-verified tools |
| O12 · docs | 8 sections in their words, a flowchart that matches the code, the drill's real times, an honest production list |

Equivalent choices get full marks: Grafana and Prometheus in one role, a separate `blackbox` role, `community.general.ini_file`
instead of a full `grafana.ini` template, API keys instead of a `filebeat_writer` password, Terraform `aws_security_group_rule`
instead of the VPC rule resources (as long as there's no cycle and no inline/resource mix on the same group).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Marking the 30 trainer points

| Area | Full marks | Typical deductions |
|---|---|---|
| Design reasoning (15) | Each component tied to the Sunday outage (who would have been told, when, with which evidence); trade-offs named: one monitoring server is a single point of failure, self-run Elasticsearch vs a managed service, 7 days of logs, public subnets | −5 generic text ("Prometheus is a monitoring tool"); −4 no trade-offs; −3 the drill's times missing or invented |
| Security thinking (10) | Every control with the risk it removes; why `Resource: "*"` is acceptable for Describe calls; where the vault key lives and what happens if it leaks; TLS and the CA for logs; the email path and its numeric pattern | −4 "it's secure"; −3 no word on the vault key; −3 UIs exposed "temporarily" and not mentioned |
| Clarity (5) | The diagram matches the code (ports, directions); section 8 is an ordered, runnable list including the drill and destroy | −2 the diagram shows open UI ports or a load balancer; −2 no commands |

**Fast grading:** `evidence/live-result.txt` and `evidence/destroyed-result.txt` first (both `Result: PASS` with a proof code), then
`evidence/grafana-uninstall.txt` (a recap with `changed=` on `kirana-mon`), then `OBSERVABILITY.md` sections 2, 4 and 7 next to
`envs/prod/monitoring.tf` and `ansible/roles/prometheus/templates/prometheus.yml.j2`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Common mistakes (and the `check.sh` line that catches them)

| Mistake | Caught by |
|---|---|
| UI ports (3000, 5601, 9090) opened "to test", or 9100 opened to `0.0.0.0/0` | *O3 security groups* |
| `AmazonEC2ReadOnlyAccess` attached for discovery | *O4 monitoring role* |
| Static targets (`targets: ["10.80.1.23:9100"]`) instead of `ec2_sd_configs`, or no relabelling (instances named by IP) | *O5–O6 three node targets up, named by Name/Role tags*, *O6 … no IPs in configs* |
| Blackbox probing the public IPs (works, but leaves the VPC and needs port 80 from the internet for the monitoring server's address) | Not caught: −2 under security thinking |
| `--web.listen-address=:9090` (all interfaces) | *O6–O10 UIs listen on 127.0.0.1 only* |
| The webhook in `alertmanager.yml` (`api_url:`) or in plain `group_vars` | *O8 Alertmanager* and *O8 webhook only in Vault* |
| `grafana_state: absent` that only removes the package (data and source stay), or no evidence file | *O9 Grafana … uninstall evidence* (and the trainer reads the recap) |
| Overwriting `elasticsearch.yml` without the `xpack.security.*` lines: Elasticsearch won't start (the keystore expects TLS) | *O10 Elasticsearch* |
| The `elastic` password in Vault or in Git, or `filebeat.yml` with the plain password | *O8 … no vault key in Git*, *O10 … password in keystore* |
| Filebeat with `ssl.verification_mode: none` | Not caught automatically: −3 under security thinking |
| `shell: elasticsearch-reset-password` without `creates:` (a new password every run, Kibana and scripts break; `--check` noise) | *Ansible idempotent (--check)* |
| EventBridge pattern with `"HIGH"` (lab 0812's Fix-it) | *O11 GuardDuty → EventBridge (numeric)* |
| `ansible-lint` installed in its own pipx venv in CI: `couldn't resolve module/action 'amazon.aws.s3_object'` | *O11 quality.yml green* |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Reference solution

Run on your laptop **after** the assignment's Start-here block (in your own trainer account, with `kirana-iac` holding the Phase 7
reference). It writes the Phase 8 code, creates the vault values (it asks for a Slack webhook; the two passwords are generated),
runs the gates, and pushes. Then do Parts 4–6 of the brief with it (plan: about **15 to add, 2 to change**). Expected: **60/60**
live, then **10/10** with `--destroyed`.

<details>
<summary>🔑 <b>Click to view</b> — <code>build-reference.sh</code> (trainer only)</summary>

````bash
cat > ~/codekerdos/labs/assignment-p8/build-reference.sh.tmp <<'BUILD_REF'
#!/usr/bin/env bash
# Trainer only: writes the Assignment Phase 8 reference solution into kirana-iac, creates the vault values, runs the gates, pushes.
set -euo pipefail
. "$HOME/codekerdos/labs/tf-env.sh" >/dev/null
export PATH="$HOME/.local/bin:$PATH"
R="$HOME/codekerdos/labs/assignment-p8/kirana-iac"
[ -d "$R/.git" ] && [ -f "$R/modules/kirana-web/main.tf" ] || { echo "kirana-iac (Phase 7) missing: run the Start-here block first"; exit 1; }
mkdir -p "$R/.github/workflows" "$R/ansible" "$R/ansible/roles/alertmanager/defaults" "$R/ansible/roles/alertmanager/handlers" "$R/ansible/roles/alertmanager/meta" "$R/ansible/roles/alertmanager/tasks" "$R/ansible/roles/alertmanager/templates" "$R/ansible/roles/elastic/defaults" "$R/ansible/roles/elastic/handlers" "$R/ansible/roles/elastic/meta" "$R/ansible/roles/elastic/tasks" "$R/ansible/roles/elastic/templates" "$R/ansible/roles/filebeat/defaults" "$R/ansible/roles/filebeat/handlers" "$R/ansible/roles/filebeat/meta" "$R/ansible/roles/filebeat/tasks" "$R/ansible/roles/filebeat/templates" "$R/ansible/roles/grafana/defaults" "$R/ansible/roles/grafana/files" "$R/ansible/roles/grafana/handlers" "$R/ansible/roles/grafana/meta" "$R/ansible/roles/grafana/tasks" "$R/ansible/roles/grafana/templates" "$R/ansible/roles/node_exporter/defaults" "$R/ansible/roles/node_exporter/handlers" "$R/ansible/roles/node_exporter/meta" "$R/ansible/roles/node_exporter/tasks" "$R/ansible/roles/node_exporter/templates" "$R/ansible/roles/prometheus/defaults" "$R/ansible/roles/prometheus/files" "$R/ansible/roles/prometheus/handlers" "$R/ansible/roles/prometheus/meta" "$R/ansible/roles/prometheus/tasks" "$R/ansible/roles/prometheus/templates" "$R/ansible/tests" "$R/envs/prod" "$R/modules/kirana-web" "$R/modules/kirana-web/tests"
cat > "$R/.github/workflows/quality.yml" <<'REF'
name: quality
# Kirana Express (Assignment Phase 8): every change is checked before it can reach AWS or the servers.
on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: read
jobs:
  gates:
    runs-on: ubuntu-24.04
    env:
      TRIVY_VERSION: "0.76.2"
      PROM_VERSION: "3.17.0"
      PROM_SHA256: "9a73a05033c76ccec9dba2285eabdd897d347186908fa79417356f915fdb9427"
    steps:
      - uses: actions/checkout@v6

      - uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: 1.17.3
          terraform_wrapper: false

      - name: Terraform format, module tests, validate (no AWS needed)
        run: |
          terraform fmt -check -recursive
          terraform -chdir=modules/kirana-web init -backend=false -input=false >/dev/null
          terraform -chdir=modules/kirana-web test
          terraform -chdir=envs/prod init -backend=false -input=false >/dev/null
          terraform -chdir=envs/prod validate

      - name: Install Trivy and promtool (pinned, checksum-verified)
        working-directory: ${{ runner.temp }}
        run: |
          curl -fsSLO "https://github.com/aquasecurity/trivy/releases/download/v${TRIVY_VERSION}/trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz"
          curl -fsSLO "https://github.com/aquasecurity/trivy/releases/download/v${TRIVY_VERSION}/trivy_${TRIVY_VERSION}_checksums.txt"
          grep " trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz\$" "trivy_${TRIVY_VERSION}_checksums.txt" | sha256sum -c -
          tar -xzf "trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz" trivy
          P="prometheus-${PROM_VERSION}.linux-amd64"
          curl -fsSLO "https://github.com/prometheus/prometheus/releases/download/v${PROM_VERSION}/${P}.tar.gz"
          echo "${PROM_SHA256}  ${P}.tar.gz" | sha256sum -c -
          tar -xzf "${P}.tar.gz" "${P}/promtool"
          sudo install -m 0755 trivy "${P}/promtool" /usr/local/bin/

      - name: Misconfigurations and secrets (HIGH and CRITICAL fail the job)
        run: |
          trivy config --severity HIGH,CRITICAL --exit-code 1 .
          trivy fs --scanners secret --exit-code 1 .

      - name: Alert rules unit tests
        working-directory: ansible
        run: |
          promtool check rules roles/prometheus/files/kirana-alerts.yml
          promtool test rules tests/kirana-alerts-test.yml

      - name: ansible-lint (production profile)
        working-directory: ansible
        run: |
          pipx install --include-deps ansible==15.1.0 >/dev/null
          pipx inject --include-apps ansible ansible-lint==26.11.1 >/dev/null   # same venv: lint sees amazon.aws, ansible.posix
          ansible-lint --profile production site.yml roles
REF
cat > "$R/OBSERVABILITY.md" <<'REF'
# Kirana Express — Observability and Security Design

> Assignment Phase 8 · reference solution (trainer's build). Times and numbers are from the reference build window.

## 1. The problem and the requirements
On a Sunday one of Kirana's two web servers died. Customers on that server saw errors for six hours because nobody was told, and
when the team looked, the logs had disappeared with the server. Kirana wants to find out first, from Slack, with every server's
logs kept in one place for a week, and with security checks that don't depend on someone remembering. The environment stays
everything-as-code from Phase 7 (O1): Terraform adds one monitoring server, its network rules and IAM role, and the security
services (O2–O4, O11); Ansible adds six roles (O5–O10); a CI workflow gates every change (O11); this document and the evidence
folder close the loop (O12).

## 2. Architecture
```mermaid
flowchart LR
  subgraph VPC["VPC 10.80.0.0/16 · two public subnets"]
    WA["kirana-web-a · nginx · node_exporter · Filebeat"]
    WB["kirana-web-b · nginx · node_exporter · Filebeat"]
    MON["kirana-mon · Prometheus · blackbox · Alertmanager · Grafana · Elasticsearch · Kibana"]
  end
  MON -- "scrape :9100 (web SG allows only mon SG)" --> WA & WB
  MON -- "GET /healthz (blackbox)" --> WA & WB
  WA & WB -- "nginx logs, TLS :9200 (mon SG allows only web SG)" --> MON
  MON -- "ec2:DescribeInstances (service discovery)" --> EC2API["EC2 API"]
  MON -- "webhook from Vault" --> SLACK["Slack #kirana-alerts"]
  ADMIN["Engineer (your /32)"] -- "SSH tunnel: 9090 9093 3000 5601" --> MON
  GD["GuardDuty"] --> EB["EventBridge: severity >= 7"] --> SNS["SNS kirana-security"] --> MAIL["Email"]
```
Three servers in the Phase 7 VPC. The monitoring server pulls metrics and probes the storefronts, receives logs, and sends alerts
to Slack. No dashboard or API port is open to the internet: the only way in is SSH from one address, which also carries the tunnel.

## 3. Metrics and service discovery
node_exporter 1.13.1 runs on all three servers as a systemd service under its own user. Prometheus 3.17.0 finds them with
`ec2_sd_configs` filtered on `Project = kirana-express`, so a rebuilt server is scraped within a minute and a terminated one
disappears; no IP address is written in any file. Relabelling turns the `Name` tag into `instance` and the `Role` tag into `role`,
so alerts and dashboards say `kirana-web-b`, not `10.80.1.23:9100`. The blackbox exporter probes each web server's `/healthz`,
also discovered from EC2 (only `Role = web`). Retention is 7 days on the 30 GiB disk; Prometheus listens on 127.0.0.1 only.

## 4. Alerts and routing
Two critical symptoms: `KiranaSiteDown` (the storefront check fails for 2 minutes: customers see errors) and `KiranaNodeDown` (no
metrics for 2 minutes: the server or its network is gone). Two warnings on resources: the root disk full within 24 hours at the
current rate, memory below 10 % for 10 minutes. Every rule carries `severity` and `team: kirana`; promtool unit tests in CI prove
the healthy case stays silent and the failing cases fire with the exact text. Alertmanager sends critical alerts after 10 seconds
and repeats them hourly, warnings grouped every 5 minutes; `KiranaNodeDown` inhibits `KiranaSiteDown` for the same instance so a
dead server pages once. The drill: nginx stopped on kirana-web-a at 14:02:10, `KiranaSiteDown` pending at 14:02:40, firing and in
Slack at 14:04:45, nginx started at 14:06:15, resolved message at 14:10:50 (next group interval).

## 5. Dashboards
Grafana comes from Grafana's APT repository, a pinned release line, held so `apt upgrade` can't surprise anyone, listening on
127.0.0.1. The Prometheus data source and the "Servers and storefronts" dashboard (uid `kirana-nodes`: servers up, storefronts OK,
alerts firing, probe latency, CPU, memory, disk, network) are provisioned from files in the role. The uninstall run purged the
package, the APT source, `/etc/grafana` and `/var/lib/grafana`; the reinstall brought back the data source and dashboard by
itself, exactly as provisioned, which is the proof that nothing important lived only in Grafana's database.

## 6. Logs
Elasticsearch and Kibana 9.6.0 run on the monitoring server with security and TLS as the package configured them. The `elastic`
password is set once into a root-only file on the server; Kibana uses `kibana_system` from its keystore. Filebeat 9.6.0 on the web
servers uses the nginx module (access and error logs, parsed into ECS fields by its ingest pipelines) and ships to the monitoring
server's private IP over TLS, verifying the CA copied from the monitoring server. It authenticates as `filebeat_writer`, a user
that can set up and write `filebeat-*` and nothing else; its password comes from Vault into the Filebeat keystore. An ILM policy
deletes indices after 7 days, which keeps the volume under a gigabyte at Kirana's traffic.

## 7. Security
Network: the web group allows 9100 only from the monitoring group, the monitoring group allows 9200 only from the web group, and
SSH only from my /32; no UI port is open anywhere. IAM: the monitoring role can call `ec2:DescribeInstances` and
`ec2:DescribeAvailabilityZones` only; they don't support resource-level permissions, so `Resource: "*"` is the narrowest possible,
accepted and documented. Secrets: the Slack webhook, Grafana's admin password and Filebeat's password are encrypted per value
with Ansible Vault; the vault key lives in `~/.ansible/kirana-vault-pass` (0600), never in Git; on the server the webhook is a
0640 file read with `api_url_file`. Supply chain: every binary is pinned and checksum-verified; packages come from signed APT
repositories and are held. Detection: GuardDuty with only foundational detection; findings with numeric severity 7 or more go
through EventBridge to SNS and my email (a sample finding arrived in 3 minutes). CI: Terraform fmt, tests and validate, Trivy
config and secret scans, promtool tests and ansible-lint production on every push. Accepted Trivy risks: SSE-S3 instead of KMS for
backups and SNS (zero cost), open egress for packages and APIs.

## 8. Operating it, production gaps and cost
Build: `source tf-env.sh`, `terraform init/plan/apply` in `envs/prod` (34 resources), `pin-hostkeys.sh`, `ansible-playbook
site.yml` (about 9 minutes, mostly Elasticsearch and Kibana), `--check` shows `changed=0`. Drill: stop and start nginx on one
server. Destroy: `terraform destroy`, then `check.sh --destroyed`. Production would change: two monitoring servers (or Amazon
Managed Service for Prometheus and Amazon Managed Grafana) instead of a single point of failure; Amazon OpenSearch Service or Elastic
Cloud instead of a self-run single node; private subnets with VPC endpoints and Session Manager instead of public IPs and SSH;
single sign-on for Grafana and Kibana; a paging tool and a dead man's switch instead of Slack only; snapshots of the log indices;
Security Hub and AWS Config on. The build window (3 h 10 min) cost about US$0.55 of credits; GuardDuty stayed within its trial.
REF
cat > "$R/ansible/ansible.cfg" <<'REF'
[defaults]
# The vault key lives outside the repository (chmod 600); in CI it would come from a secret.
vault_password_file = ~/.ansible/kirana-vault-pass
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
cat > "$R/ansible/roles/alertmanager/defaults/main.yml" <<'REF'
---
alertmanager_version: "0.35.1"
alertmanager_sha256: "626bb9ae4486e14044705a6d6a0394f2ad8e3bf40df918f18f15b3d3775aa069"
alertmanager_slack_channel: "#kirana-alerts"
alertmanager_slack_webhook: "{{ vault_kirana_slack_webhook }}"   # from group_vars/all/vault.yml (Ansible Vault)
REF
cat > "$R/ansible/roles/alertmanager/handlers/main.yml" <<'REF'
---
- name: Restart alertmanager
  ansible.builtin.systemd_service:
    name: alertmanager
    state: restarted
    daemon_reload: true

- name: Reload alertmanager
  ansible.builtin.systemd_service:
    name: alertmanager
    state: reloaded
REF
cat > "$R/ansible/roles/alertmanager/meta/main.yml" <<'REF'
---
galaxy_info:
  author: kirana-express
  description: Alertmanager routing Kirana alerts to Slack, the webhook from Ansible Vault
  license: MIT
  min_ansible_version: "2.22"
  platforms:
    - name: Ubuntu
      versions:
        - noble
dependencies: []
REF
cat > "$R/ansible/roles/alertmanager/tasks/main.yml" <<'REF'
---
- name: System user for Alertmanager
  ansible.builtin.user:
    name: alertmanager
    system: true
    shell: /usr/sbin/nologin
    create_home: false

- name: Directories
  ansible.builtin.file:
    path: "{{ item.path }}"
    state: directory
    owner: "{{ item.owner }}"
    group: alertmanager
    mode: "{{ item.mode }}"
  loop:
    - { path: /etc/alertmanager, owner: root, mode: "0750" }
    - { path: /var/lib/alertmanager, owner: alertmanager, mode: "0750" }

- name: Download Alertmanager (pinned, checksum-verified)
  ansible.builtin.get_url:
    url: "https://github.com/prometheus/alertmanager/releases/download/v{{ alertmanager_version }}/alertmanager-{{ alertmanager_version }}.linux-amd64.tar.gz"
    dest: "/opt/alertmanager-{{ alertmanager_version }}.tar.gz"
    checksum: "sha256:{{ alertmanager_sha256 }}"
    mode: "0644"

- name: Unpack Alertmanager
  ansible.builtin.unarchive:
    src: "/opt/alertmanager-{{ alertmanager_version }}.tar.gz"
    dest: /opt
    remote_src: true
    creates: "/opt/alertmanager-{{ alertmanager_version }}.linux-amd64/alertmanager"

- name: Install the binaries
  ansible.builtin.copy:
    src: "/opt/alertmanager-{{ alertmanager_version }}.linux-amd64/{{ item }}"
    dest: "/usr/local/bin/{{ item }}"
    remote_src: true
    owner: root
    group: root
    mode: "0755"
  loop: [alertmanager, amtool]
  notify: Restart alertmanager

- name: The Slack webhook, readable only by Alertmanager (never in the config, never in Git unencrypted)
  ansible.builtin.copy:
    dest: /etc/alertmanager/slack-webhook
    content: "{{ alertmanager_slack_webhook }}"
    owner: root
    group: alertmanager
    mode: "0640"
  no_log: true
  notify: Reload alertmanager

- name: Alertmanager configuration (checked by amtool before it's used)
  ansible.builtin.template:
    src: alertmanager.yml.j2
    dest: /etc/alertmanager/alertmanager.yml
    owner: root
    group: alertmanager
    mode: "0640"
    validate: /usr/local/bin/amtool check-config %s
  notify: Reload alertmanager

- name: Systemd unit
  ansible.builtin.template:
    src: alertmanager.service.j2
    dest: /etc/systemd/system/alertmanager.service
    owner: root
    group: root
    mode: "0644"
  notify: Restart alertmanager

- name: Running and enabled
  ansible.builtin.systemd_service:
    name: alertmanager
    state: started
    enabled: true
    daemon_reload: true
REF
cat > "$R/ansible/roles/alertmanager/templates/alertmanager.service.j2" <<'REF'
# {{ ansible_managed }}
[Unit]
Description=Prometheus Alertmanager {{ alertmanager_version }}
After=network-online.target

[Service]
User=alertmanager
Group=alertmanager
ExecStart=/usr/local/bin/alertmanager \
  --config.file=/etc/alertmanager/alertmanager.yml \
  --storage.path=/var/lib/alertmanager \
  --web.listen-address=127.0.0.1:9093 \
  --cluster.listen-address=
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/var/lib/alertmanager

[Install]
WantedBy=multi-user.target
REF
cat > "$R/ansible/roles/alertmanager/templates/alertmanager.yml.j2" <<'REF'
# {{ ansible_managed }}
# Kirana Express alert routing (Assignment Phase 8): critical alerts fast and often, warnings grouped, nothing else.
route:
  receiver: "null"
  group_by: [alertname, instance]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - receiver: slack
      matchers: ['team = "kirana"', 'severity = "critical"']
      group_wait: 10s
      repeat_interval: 1h
    - receiver: slack
      matchers: ['team = "kirana"', 'severity = "warning"']
inhibit_rules:
  - source_matchers: ['alertname = "KiranaNodeDown"']   # a dead server explains its failing storefront check
    target_matchers: ['alertname = "KiranaSiteDown"']
    equal: [instance]
receivers:
  - name: "null"
  - name: slack
    slack_configs:
      - api_url_file: /etc/alertmanager/slack-webhook
        channel: "{{ alertmanager_slack_channel }}"
        send_resolved: true
        title: '{{ "{{" }} if eq .Status "firing" {{ "}}" }}🔥{{ "{{" }} else {{ "}}" }}✅{{ "{{" }} end {{ "}}" }} {{ "{{" }} .CommonLabels.alertname {{ "}}" }} ({{ "{{" }} .CommonLabels.severity {{ "}}" }})'
        text: '{{ "{{" }} range .Alerts {{ "}}" }}*{{ "{{" }} .Annotations.summary {{ "}}" }}* {{ "{{" }} .Annotations.description {{ "}}" }} {{ "{{" }} end {{ "}}" }}'
REF
cat > "$R/ansible/roles/elastic/defaults/main.yml" <<'REF'
---
elastic_version: "9.6.0"
elastic_heap: 2g                         # half of what Elasticsearch may use; the server has 8 GiB
elastic_retention: 7d                    # Filebeat's indices are deleted after this
elastic_filebeat_password: "{{ vault_kirana_filebeat_password }}"
elastic_ca: /etc/elasticsearch/certs/http_ca.crt
REF
cat > "$R/ansible/roles/elastic/handlers/main.yml" <<'REF'
---
- name: Restart elasticsearch
  ansible.builtin.systemd_service:
    name: elasticsearch
    state: restarted

- name: Restart kibana
  ansible.builtin.systemd_service:
    name: kibana
    state: restarted
REF
cat > "$R/ansible/roles/elastic/meta/main.yml" <<'REF'
---
galaxy_info:
  author: kirana-express
  description: Single-node Elasticsearch and Kibana from the Elastic APT repository, security on
  license: MIT
  min_ansible_version: "2.22"
  platforms:
    - name: Ubuntu
      versions:
        - noble
dependencies: []
REF
cat > "$R/ansible/roles/elastic/tasks/main.yml" <<'REF'
---
- name: Elastic's signing key
  ansible.builtin.get_url:
    url: https://artifacts.elastic.co/GPG-KEY-elasticsearch
    dest: /etc/apt/keyrings/elastic.asc
    mode: "0644"

- name: Elastic's APT repository (9.x)
  ansible.builtin.apt_repository:
    repo: "deb [signed-by=/etc/apt/keyrings/elastic.asc] https://artifacts.elastic.co/packages/9.x/apt stable main"
    filename: elastic-9.x
    state: present

- name: Elasticsearch and Kibana (pinned; the install generates TLS certificates and turns security on)
  ansible.builtin.apt:
    name: ["elasticsearch={{ elastic_version }}", "kibana={{ elastic_version }}"]
    state: present
    update_cache: true
    cache_valid_time: 3600

- name: Hold both packages
  ansible.builtin.dpkg_selections:
    name: "{{ item }}"
    selection: hold
  loop: [elasticsearch, kibana]

- name: Kernel setting Elasticsearch requires when it listens beyond localhost
  ansible.posix.sysctl:
    name: vm.max_map_count
    value: "262144"
    sysctl_file: /etc/sysctl.d/90-elasticsearch.conf

- name: JVM heap
  ansible.builtin.copy:
    dest: /etc/elasticsearch/jvm.options.d/heap.options
    content: "-Xms{{ elastic_heap }}\n-Xmx{{ elastic_heap }}\n"
    owner: root
    group: elasticsearch
    mode: "0640"
  notify: Restart elasticsearch

- name: Elasticsearch configuration (single node, security and TLS from the install kept)
  ansible.builtin.template:
    src: elasticsearch.yml.j2
    dest: /etc/elasticsearch/elasticsearch.yml
    owner: root
    group: elasticsearch
    mode: "0660"
  notify: Restart elasticsearch

- name: Elasticsearch running
  ansible.builtin.systemd_service:
    name: elasticsearch
    state: started
    enabled: true

- name: Apply a pending restart before using the API
  ansible.builtin.meta: flush_handlers

- name: Wait for the HTTPS port
  ansible.builtin.wait_for:
    host: 127.0.0.1
    port: 9200
    timeout: 180

- name: Set the elastic password once; keep it root-only on this server (never in Git)
  ansible.builtin.shell: |
    set -o pipefail
    umask 077
    /usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic -b -s | tr -d '\n' > /root/.kirana-elastic-password
  args:
    executable: /bin/bash
    creates: /root/.kirana-elastic-password
  no_log: true

- name: Read the elastic password
  ansible.builtin.slurp:
    src: /root/.kirana-elastic-password
  register: elastic_pw_file
  no_log: true

- name: Kibana's own service password, into Kibana's keystore (once)
  ansible.builtin.shell: |
    set -o pipefail
    test -f /etc/kibana/kibana.keystore || /usr/share/kibana/bin/kibana-keystore create
    /usr/share/elasticsearch/bin/elasticsearch-reset-password -u kibana_system -b -s | tr -d '\n' \
      | /usr/share/kibana/bin/kibana-keystore add elasticsearch.password --stdin --force
    chown root:kibana /etc/kibana/kibana.keystore && chmod 0660 /etc/kibana/kibana.keystore
    touch /etc/kibana/.kirana-kibana-system
  args:
    executable: /bin/bash
    creates: /etc/kibana/.kirana-kibana-system
  no_log: true
  notify: Restart kibana

- name: Kibana trusts Elasticsearch's CA
  ansible.builtin.copy:
    src: "{{ elastic_ca }}"
    dest: /etc/kibana/http_ca.crt
    remote_src: true
    owner: root
    group: kibana
    mode: "0640"
  notify: Restart kibana

- name: Kibana configuration (localhost only)
  ansible.builtin.template:
    src: kibana.yml.j2
    dest: /etc/kibana/kibana.yml
    owner: root
    group: kibana
    mode: "0660"
  notify: Restart kibana

- name: Kibana running
  ansible.builtin.systemd_service:
    name: kibana
    state: started
    enabled: true

- name: A role that may only set up and write Filebeat's data
  ansible.builtin.uri:
    url: https://localhost:9200/_security/role/filebeat_writer
    method: PUT
    ca_path: "{{ elastic_ca }}"
    url_username: elastic
    url_password: "{{ elastic_pw_file.content | b64decode }}"
    force_basic_auth: true
    body_format: json
    body:
      cluster: [monitor, read_ilm, read_pipeline, manage_ilm, manage_index_templates, manage_ingest_pipelines]
      indices:
        - names: ["filebeat-*"]
          privileges: [create_doc, auto_configure, view_index_metadata, manage]
  register: elastic_role
  changed_when: elastic_role.json.role.created | default(false)
  no_log: true

- name: The filebeat_writer user (password from Ansible Vault)
  ansible.builtin.uri:
    url: https://localhost:9200/_security/user/filebeat_writer
    method: PUT
    ca_path: "{{ elastic_ca }}"
    url_username: elastic
    url_password: "{{ elastic_pw_file.content | b64decode }}"
    force_basic_auth: true
    body_format: json
    body:
      password: "{{ elastic_filebeat_password }}"
      roles: [filebeat_writer]
      full_name: Filebeat on the Kirana web servers
  register: elastic_user
  changed_when: elastic_user.json.created | default(false)
  no_log: true

- name: Retention (ILM policy Filebeat uses; Filebeat doesn't overwrite an existing one)
  ansible.builtin.uri:
    url: https://localhost:9200/_ilm/policy/filebeat
    method: PUT
    ca_path: "{{ elastic_ca }}"
    url_username: elastic
    url_password: "{{ elastic_pw_file.content | b64decode }}"
    force_basic_auth: true
    body_format: json
    body:
      policy:
        phases:
          hot: { actions: { rollover: { max_age: 1d, max_primary_shard_size: 2gb } } }
          delete: { min_age: "{{ elastic_retention }}", actions: { delete: {} } }
  changed_when: false
  no_log: true
REF
cat > "$R/ansible/roles/elastic/templates/elasticsearch.yml.j2" <<'REF'
# {{ ansible_managed }}
cluster.name: kirana-logs
node.name: {{ inventory_hostname }}
path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch
# localhost for Kibana and you (SSH tunnel), the private address for Filebeat (the security group allows only the web servers)
network.host: ["127.0.0.1", "{{ ansible_default_ipv4.address }}"]
discovery.type: single-node

# Security and TLS, as the package installation configured them (certificates in /etc/elasticsearch/certs)
xpack.security.enabled: true
xpack.security.enrollment.enabled: true
xpack.security.http.ssl:
  enabled: true
  keystore.path: certs/http.p12
xpack.security.transport.ssl:
  enabled: true
  verification_mode: certificate
  keystore.path: certs/transport.p12
  truststore.path: certs/transport.p12
REF
cat > "$R/ansible/roles/elastic/templates/kibana.yml.j2" <<'REF'
# {{ ansible_managed }}
server.host: "127.0.0.1"
server.port: 5601
server.publicBaseUrl: "http://localhost:5601"
elasticsearch.hosts: ["https://localhost:9200"]
elasticsearch.username: "kibana_system"
# elasticsearch.password is in the Kibana keystore
elasticsearch.ssl.certificateAuthorities: ["/etc/kibana/http_ca.crt"]
telemetry.optIn: false
logging.appenders.file:
  type: file
  fileName: /var/log/kibana/kibana.log
  layout:
    type: json
logging.root:
  appenders: [default, file]
REF
cat > "$R/ansible/roles/filebeat/defaults/main.yml" <<'REF'
---
filebeat_version: "9.6.0"
filebeat_password: "{{ vault_kirana_filebeat_password }}"
filebeat_es_host: "{{ hostvars[groups['role_monitoring'][0]]['private_ip_address'] }}"
REF
cat > "$R/ansible/roles/filebeat/handlers/main.yml" <<'REF'
---
- name: Store the Elasticsearch password in the keystore
  ansible.builtin.shell: |
    set -o pipefail
    printf '%s' "$ES_PWD" | filebeat keystore add ES_PWD --stdin --force
  args:
    executable: /bin/bash
  environment:
    ES_PWD: "{{ filebeat_password }}"
  changed_when: true
  no_log: true
  notify: Restart filebeat

- name: Restart filebeat
  ansible.builtin.systemd_service:
    name: filebeat
    state: restarted
REF
cat > "$R/ansible/roles/filebeat/meta/main.yml" <<'REF'
---
galaxy_info:
  author: kirana-express
  description: Filebeat shipping nginx logs to Kirana's Elasticsearch over TLS
  license: MIT
  min_ansible_version: "2.22"
  platforms:
    - name: Ubuntu
      versions:
        - noble
dependencies: []
REF
cat > "$R/ansible/roles/filebeat/tasks/main.yml" <<'REF'
---
- name: Elastic's signing key
  ansible.builtin.get_url:
    url: https://artifacts.elastic.co/GPG-KEY-elasticsearch
    dest: /etc/apt/keyrings/elastic.asc
    mode: "0644"

- name: Elastic's APT repository (9.x)
  ansible.builtin.apt_repository:
    repo: "deb [signed-by=/etc/apt/keyrings/elastic.asc] https://artifacts.elastic.co/packages/9.x/apt stable main"
    filename: elastic-9.x
    state: present

- name: Filebeat (pinned)
  ansible.builtin.apt:
    name: "filebeat={{ filebeat_version }}"
    state: present
    update_cache: true
    cache_valid_time: 3600

- name: Hold the package
  ansible.builtin.dpkg_selections:
    name: filebeat
    selection: hold

- name: Fetch Elasticsearch's CA from the monitoring server
  ansible.builtin.slurp:
    src: /etc/elasticsearch/certs/http_ca.crt
  delegate_to: "{{ groups['role_monitoring'][0] }}"
  run_once: true
  register: filebeat_ca

- name: Trust it
  ansible.builtin.copy:
    dest: /etc/filebeat/kirana-ca.crt
    content: "{{ filebeat_ca.content | b64decode }}"
    owner: root
    group: root
    mode: "0644"
  notify: Restart filebeat

- name: Keystore
  ansible.builtin.command: filebeat keystore create
  args:
    creates: /var/lib/filebeat/filebeat.keystore

- name: Remember which password the keystore holds (a hash, so a changed vault value updates it)
  ansible.builtin.copy:
    dest: /etc/filebeat/.es_pwd.sha256
    content: "{{ filebeat_password | hash('sha256') }}\n"
    owner: root
    group: root
    mode: "0600"
  no_log: true
  notify: Store the Elasticsearch password in the keystore

- name: Filebeat configuration (nginx module, TLS verified)
  ansible.builtin.template:
    src: filebeat.yml.j2
    dest: /etc/filebeat/filebeat.yml
    owner: root
    group: root
    mode: "0600"
  notify: Restart filebeat

- name: Running and enabled
  ansible.builtin.systemd_service:
    name: filebeat
    state: started
    enabled: true
REF
cat > "$R/ansible/roles/filebeat/templates/filebeat.yml.j2" <<'REF'
# {{ ansible_managed }}
filebeat.modules:
  - module: nginx
    access:
      enabled: true
      var.paths: ["/var/log/nginx/access.log*"]
    error:
      enabled: true
      var.paths: ["/var/log/nginx/error.log*"]

processors:
  - add_host_metadata: ~
  - add_cloud_metadata: ~

output.elasticsearch:
  hosts: ["https://{{ filebeat_es_host }}:9200"]
  username: "filebeat_writer"
  password: "${ES_PWD}"
  ssl.certificate_authorities: ["/etc/filebeat/kirana-ca.crt"]

setup.template.settings:
  index.number_of_shards: 1
  index.number_of_replicas: 0
setup.ilm.overwrite: false
REF
cat > "$R/ansible/roles/grafana/defaults/main.yml" <<'REF'
---
grafana_state: present              # absent: stop, purge the package, the APT source and Grafana's data (labs: install / uninstall)
grafana_version: "13.4.*"           # a pinned release line from apt.grafana.com; record the exact version you got
grafana_admin_password: "{{ vault_kirana_grafana_admin_password }}"
REF
cat > "$R/ansible/roles/grafana/files/dashboards-provider.yml" <<'REF'
apiVersion: 1
providers:
  - name: kirana
    folder: Kirana Express
    type: file
    disableDeletion: true
    allowUiUpdates: false
    options:
      path: /var/lib/grafana/dashboards
REF
cat > "$R/ansible/roles/grafana/files/datasource-prometheus.yml" <<'REF'
apiVersion: 1
datasources:
  - name: Prometheus
    uid: prometheus
    type: prometheus
    access: proxy
    url: http://127.0.0.1:9090
    isDefault: true
    editable: false
REF
cat > "$R/ansible/roles/grafana/files/kirana-nodes.json" <<'REF'
{
 "uid": "kirana-nodes",
 "title": "Kirana Express \u00b7 Servers and storefronts",
 "tags": [
  "kirana"
 ],
 "timezone": "browser",
 "schemaVersion": 41,
 "version": 1,
 "refresh": "30s",
 "time": {
  "from": "now-1h",
  "to": "now"
 },
 "panels": [
  {
   "id": 1,
   "type": "stat",
   "title": "Servers up",
   "datasource": {
    "type": "prometheus",
    "uid": "prometheus"
   },
   "gridPos": {
    "x": 0,
    "y": 0,
    "w": 6,
    "h": 4
   },
   "fieldConfig": {
    "defaults": {
     "unit": "none",
     "thresholds": {
      "mode": "absolute",
      "steps": [
       {
        "color": "red",
        "value": null
       },
       {
        "color": "orange",
        "value": 2
       },
       {
        "color": "green",
        "value": 3
       }
      ]
     }
    },
    "overrides": []
   },
   "options": {
    "colorMode": "background",
    "reduceOptions": {
     "calcs": [
      "lastNotNull"
     ],
     "fields": "",
     "values": false
    }
   },
   "targets": [
    {
     "refId": "A",
     "datasource": {
      "type": "prometheus",
      "uid": "prometheus"
     },
     "expr": "sum(up{job=\"node\"})"
    }
   ]
  },
  {
   "id": 2,
   "type": "stat",
   "title": "Storefronts OK",
   "datasource": {
    "type": "prometheus",
    "uid": "prometheus"
   },
   "gridPos": {
    "x": 6,
    "y": 0,
    "w": 6,
    "h": 4
   },
   "fieldConfig": {
    "defaults": {
     "unit": "none",
     "thresholds": {
      "mode": "absolute",
      "steps": [
       {
        "color": "red",
        "value": null
       },
       {
        "color": "orange",
        "value": 1
       },
       {
        "color": "green",
        "value": 2
       }
      ]
     }
    },
    "overrides": []
   },
   "options": {
    "colorMode": "background",
    "reduceOptions": {
     "calcs": [
      "lastNotNull"
     ],
     "fields": "",
     "values": false
    }
   },
   "targets": [
    {
     "refId": "A",
     "datasource": {
      "type": "prometheus",
      "uid": "prometheus"
     },
     "expr": "sum(probe_success{job=\"storefront\"})"
    }
   ]
  },
  {
   "id": 3,
   "type": "stat",
   "title": "Alerts firing",
   "datasource": {
    "type": "prometheus",
    "uid": "prometheus"
   },
   "gridPos": {
    "x": 12,
    "y": 0,
    "w": 6,
    "h": 4
   },
   "fieldConfig": {
    "defaults": {
     "unit": "none",
     "thresholds": {
      "mode": "absolute",
      "steps": [
       {
        "color": "green",
        "value": null
       },
       {
        "color": "red",
        "value": 1
       }
      ]
     }
    },
    "overrides": []
   },
   "options": {
    "colorMode": "background",
    "reduceOptions": {
     "calcs": [
      "lastNotNull"
     ],
     "fields": "",
     "values": false
    }
   },
   "targets": [
    {
     "refId": "A",
     "datasource": {
      "type": "prometheus",
      "uid": "prometheus"
     },
     "expr": "count(ALERTS{alertstate=\"firing\"}) or vector(0)"
    }
   ]
  },
  {
   "id": 4,
   "type": "stat",
   "title": "Storefront latency (max)",
   "datasource": {
    "type": "prometheus",
    "uid": "prometheus"
   },
   "gridPos": {
    "x": 18,
    "y": 0,
    "w": 6,
    "h": 4
   },
   "fieldConfig": {
    "defaults": {
     "unit": "s",
     "thresholds": {
      "mode": "absolute",
      "steps": [
       {
        "color": "green",
        "value": null
       },
       {
        "color": "orange",
        "value": 0.5
       },
       {
        "color": "red",
        "value": 1
       }
      ]
     }
    },
    "overrides": []
   },
   "options": {
    "colorMode": "background",
    "reduceOptions": {
     "calcs": [
      "lastNotNull"
     ],
     "fields": "",
     "values": false
    }
   },
   "targets": [
    {
     "refId": "A",
     "datasource": {
      "type": "prometheus",
      "uid": "prometheus"
     },
     "expr": "max(probe_duration_seconds{job=\"storefront\"})"
    }
   ]
  },
  {
   "id": 5,
   "type": "timeseries",
   "title": "CPU busy",
   "datasource": {
    "type": "prometheus",
    "uid": "prometheus"
   },
   "gridPos": {
    "x": 0,
    "y": 4,
    "w": 12,
    "h": 8
   },
   "fieldConfig": {
    "defaults": {
     "unit": "percentunit"
    },
    "overrides": []
   },
   "targets": [
    {
     "refId": "A",
     "datasource": {
      "type": "prometheus",
      "uid": "prometheus"
     },
     "expr": "1 - avg by (instance) (rate(node_cpu_seconds_total{job=\"node\", mode=\"idle\"}[$__rate_interval]))",
     "legendFormat": "{{instance}}"
    }
   ]
  },
  {
   "id": 6,
   "type": "timeseries",
   "title": "Memory available",
   "datasource": {
    "type": "prometheus",
    "uid": "prometheus"
   },
   "gridPos": {
    "x": 12,
    "y": 4,
    "w": 12,
    "h": 8
   },
   "fieldConfig": {
    "defaults": {
     "unit": "percentunit"
    },
    "overrides": []
   },
   "targets": [
    {
     "refId": "A",
     "datasource": {
      "type": "prometheus",
      "uid": "prometheus"
     },
     "expr": "node_memory_MemAvailable_bytes{job=\"node\"} / node_memory_MemTotal_bytes{job=\"node\"}",
     "legendFormat": "{{instance}}"
    }
   ]
  },
  {
   "id": 7,
   "type": "timeseries",
   "title": "Root disk free",
   "datasource": {
    "type": "prometheus",
    "uid": "prometheus"
   },
   "gridPos": {
    "x": 0,
    "y": 12,
    "w": 12,
    "h": 8
   },
   "fieldConfig": {
    "defaults": {
     "unit": "percentunit"
    },
    "overrides": []
   },
   "targets": [
    {
     "refId": "A",
     "datasource": {
      "type": "prometheus",
      "uid": "prometheus"
     },
     "expr": "node_filesystem_avail_bytes{job=\"node\", mountpoint=\"/\"} / node_filesystem_size_bytes{job=\"node\", mountpoint=\"/\"}",
     "legendFormat": "{{instance}}"
    }
   ]
  },
  {
   "id": 8,
   "type": "timeseries",
   "title": "Network received",
   "datasource": {
    "type": "prometheus",
    "uid": "prometheus"
   },
   "gridPos": {
    "x": 12,
    "y": 12,
    "w": 12,
    "h": 8
   },
   "fieldConfig": {
    "defaults": {
     "unit": "Bps"
    },
    "overrides": []
   },
   "targets": [
    {
     "refId": "A",
     "datasource": {
      "type": "prometheus",
      "uid": "prometheus"
     },
     "expr": "rate(node_network_receive_bytes_total{job=\"node\", device!=\"lo\"}[$__rate_interval])",
     "legendFormat": "{{instance}} {{device}}"
    }
   ]
  }
 ],
 "templating": {
  "list": []
 },
 "annotations": {
  "list": []
 }
}
REF
cat > "$R/ansible/roles/grafana/handlers/main.yml" <<'REF'
---
- name: Restart grafana
  ansible.builtin.systemd_service:
    name: grafana-server
    state: restarted
REF
cat > "$R/ansible/roles/grafana/meta/main.yml" <<'REF'
---
galaxy_info:
  author: kirana-express
  description: Grafana from the Grafana APT repository, provisioned as code; state present or absent
  license: MIT
  min_ansible_version: "2.22"
  platforms:
    - name: Ubuntu
      versions:
        - noble
dependencies: []
REF
cat > "$R/ansible/roles/grafana/tasks/main.yml" <<'REF'
---
- name: Install Grafana
  when: grafana_state == "present"
  block:
    - name: Grafana's signing key
      ansible.builtin.get_url:
        url: https://apt.grafana.com/gpg.key
        dest: /etc/apt/keyrings/grafana.asc
        mode: "0644"

    - name: Grafana's APT repository
      ansible.builtin.apt_repository:
        repo: "deb [signed-by=/etc/apt/keyrings/grafana.asc] https://apt.grafana.com stable main"
        filename: grafana
        state: present

    - name: Grafana package (pinned line)
      ansible.builtin.apt:
        name: "grafana={{ grafana_version }}"
        state: present
        update_cache: true
        cache_valid_time: 3600
      notify: Restart grafana

    - name: Hold the package (no surprise upgrades from apt upgrade)
      ansible.builtin.dpkg_selections:
        name: grafana
        selection: hold

    - name: Settings (listen on localhost only, no sign-up, no analytics)
      ansible.builtin.template:
        src: grafana.ini.j2
        dest: /etc/grafana/grafana.ini
        owner: root
        group: grafana
        mode: "0640"
      no_log: true
      notify: Restart grafana

    - name: Provisioned data source and dashboard provider
      ansible.builtin.copy:
        src: "{{ item.src }}"
        dest: "/etc/grafana/provisioning/{{ item.dest }}"
        owner: root
        group: grafana
        mode: "0644"
      loop:
        - { src: datasource-prometheus.yml, dest: datasources/kirana.yml }
        - { src: dashboards-provider.yml, dest: dashboards/kirana.yml }
      notify: Restart grafana

    - name: Dashboards folder
      ansible.builtin.file:
        path: /var/lib/grafana/dashboards
        state: directory
        owner: root
        group: grafana
        mode: "0755"

    - name: Kirana dashboard (as code)
      ansible.builtin.copy:
        src: kirana-nodes.json
        dest: /var/lib/grafana/dashboards/kirana-nodes.json
        owner: root
        group: grafana
        mode: "0644"

    - name: Running and enabled
      ansible.builtin.systemd_service:
        name: grafana-server
        state: started
        enabled: true

- name: Uninstall Grafana
  when: grafana_state == "absent"
  block:
    - name: Stop Grafana
      ansible.builtin.systemd_service:
        name: grafana-server
        state: stopped
        enabled: false
      failed_when: false

    - name: Release the hold
      ansible.builtin.dpkg_selections:
        name: grafana
        selection: install
      failed_when: false

    - name: Purge the package
      ansible.builtin.apt:
        name: grafana
        state: absent
        purge: true

    - name: Remove the APT source, key, configuration and data
      ansible.builtin.file:
        path: "{{ item }}"
        state: absent
      loop:
        - /etc/apt/sources.list.d/grafana.list
        - /etc/apt/keyrings/grafana.asc
        - /etc/grafana
        - /var/lib/grafana
REF
cat > "$R/ansible/roles/grafana/templates/grafana.ini.j2" <<'REF'
; {{ ansible_managed }}
[server]
http_addr = 127.0.0.1
http_port = 3000

[security]
admin_user = admin
admin_password = {{ grafana_admin_password }}
disable_gravatar = true

[users]
allow_sign_up = false

[auth.anonymous]
enabled = false

[analytics]
reporting_enabled = false
check_for_updates = false
check_for_plugin_updates = false

[paths]
provisioning = /etc/grafana/provisioning
REF
cat > "$R/ansible/roles/node_exporter/defaults/main.yml" <<'REF'
---
node_exporter_version: "1.13.1"
node_exporter_sha256: "5c00c5234f1ee45900b25539a5a0ab82146a098c15c16a4ec3bc855b597a6477"
node_exporter_listen: ":9100"   # the security groups allow 9100 only from the monitoring server
node_exporter_url: >-
  https://github.com/prometheus/node_exporter/releases/download/v{{ node_exporter_version }}/node_exporter-{{ node_exporter_version }}.linux-amd64.tar.gz
REF
cat > "$R/ansible/roles/node_exporter/handlers/main.yml" <<'REF'
---
- name: Restart node_exporter
  ansible.builtin.systemd_service:
    name: node_exporter
    state: restarted
    daemon_reload: true
REF
cat > "$R/ansible/roles/node_exporter/meta/main.yml" <<'REF'
---
galaxy_info:
  author: kirana-express
  description: node_exporter from the pinned, checksum-verified release, as a systemd service
  license: MIT
  min_ansible_version: "2.22"
  platforms:
    - name: Ubuntu
      versions:
        - noble
dependencies: []
REF
cat > "$R/ansible/roles/node_exporter/tasks/main.yml" <<'REF'
---
- name: System user for node_exporter
  ansible.builtin.user:
    name: node_exporter
    system: true
    shell: /usr/sbin/nologin
    create_home: false

- name: Download node_exporter (pinned, checksum-verified)
  ansible.builtin.get_url:
    url: "{{ node_exporter_url }}"
    dest: "/opt/node_exporter-{{ node_exporter_version }}.tar.gz"
    checksum: "sha256:{{ node_exporter_sha256 }}"
    mode: "0644"

- name: Unpack node_exporter
  ansible.builtin.unarchive:
    src: "/opt/node_exporter-{{ node_exporter_version }}.tar.gz"
    dest: /opt
    remote_src: true
    creates: "/opt/node_exporter-{{ node_exporter_version }}.linux-amd64/node_exporter"

- name: Install the binary
  ansible.builtin.copy:
    src: "/opt/node_exporter-{{ node_exporter_version }}.linux-amd64/node_exporter"
    dest: /usr/local/bin/node_exporter
    remote_src: true
    owner: root
    group: root
    mode: "0755"
  notify: Restart node_exporter

- name: Systemd unit
  ansible.builtin.template:
    src: node_exporter.service.j2
    dest: /etc/systemd/system/node_exporter.service
    owner: root
    group: root
    mode: "0644"
  notify: Restart node_exporter

- name: Running and enabled
  ansible.builtin.systemd_service:
    name: node_exporter
    state: started
    enabled: true
    daemon_reload: true
REF
cat > "$R/ansible/roles/node_exporter/templates/node_exporter.service.j2" <<'REF'
# {{ ansible_managed }}
[Unit]
Description=Prometheus node_exporter {{ node_exporter_version }}
After=network-online.target
Wants=network-online.target

[Service]
User=node_exporter
Group=node_exporter
ExecStart=/usr/local/bin/node_exporter --web.listen-address={{ node_exporter_listen }} --collector.systemd
Restart=on-failure
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true

[Install]
WantedBy=multi-user.target
REF
cat > "$R/ansible/roles/prometheus/defaults/main.yml" <<'REF'
---
prometheus_version: "3.17.0"
prometheus_sha256: "9a73a05033c76ccec9dba2285eabdd897d347186908fa79417356f915fdb9427"
prometheus_retention: 7d
prometheus_region: ap-south-1
prometheus_project_tag: kirana-express
prometheus_blackbox_version: "0.30.0"
prometheus_blackbox_sha256: "91a606bba48670aa51ec451180758c9ceaf64beacfc4fc7b717b74a25338845c"
prometheus_url: >-
  https://github.com/prometheus/prometheus/releases/download/v{{ prometheus_version }}/prometheus-{{ prometheus_version }}.linux-amd64.tar.gz
prometheus_blackbox_release: "blackbox_exporter-{{ prometheus_blackbox_version }}.linux-amd64"
prometheus_blackbox_url: >-
  https://github.com/prometheus/blackbox_exporter/releases/download/v{{ prometheus_blackbox_version }}/{{ prometheus_blackbox_release }}.tar.gz
REF
cat > "$R/ansible/roles/prometheus/files/kirana-alerts.yml" <<'REF'
# Kirana Express alert rules (Assignment Phase 8). Unit tests: tests/kirana-alerts-test.yml (promtool test rules, in CI).
groups:
  - name: kirana.alerts
    rules:
      - alert: KiranaSiteDown
        expr: probe_success{job="storefront"} == 0
        for: 2m
        labels:
          severity: critical
          team: kirana
        annotations:
          summary: "{{ $labels.instance }}: the storefront check fails"
          description: "GET /healthz on {{ $labels.instance }} has failed for 2 minutes. Customers on this server see errors."

      - alert: KiranaNodeDown
        expr: up{job="node"} == 0
        for: 2m
        labels:
          severity: critical
          team: kirana
        annotations:
          summary: "{{ $labels.instance }}: node_exporter can't be scraped"
          description: "No metrics from {{ $labels.instance }} for 2 minutes: the server, its exporter or the network path is down."

      - alert: KiranaDiskFillingUp
        expr: predict_linear(node_filesystem_avail_bytes{job="node", mountpoint="/"}[1h], 24 * 3600) < 0
        for: 15m
        labels:
          severity: warning
          team: kirana
        annotations:
          summary: "{{ $labels.instance }}: the root disk fills up within 24 hours"
          description: "At the rate of the last hour, / on {{ $labels.instance }} is full within a day."

      - alert: KiranaMemoryLow
        expr: node_memory_MemAvailable_bytes{job="node"} / node_memory_MemTotal_bytes{job="node"} < 0.10
        for: 10m
        labels:
          severity: warning
          team: kirana
        annotations:
          summary: "{{ $labels.instance }}: less than 10 % memory available"
          description: "{{ $value | humanizePercentage }} of memory available on {{ $labels.instance }} for 10 minutes."
REF
cat > "$R/ansible/roles/prometheus/handlers/main.yml" <<'REF'
---
- name: Restart prometheus
  ansible.builtin.systemd_service:
    name: prometheus
    state: restarted
    daemon_reload: true

- name: Reload prometheus
  ansible.builtin.systemd_service:
    name: prometheus
    state: reloaded

- name: Restart blackbox
  ansible.builtin.systemd_service:
    name: blackbox
    state: restarted
    daemon_reload: true
REF
cat > "$R/ansible/roles/prometheus/meta/main.yml" <<'REF'
---
galaxy_info:
  author: kirana-express
  description: Prometheus with EC2 service discovery, the blackbox exporter and tested alert rules
  license: MIT
  min_ansible_version: "2.22"
  platforms:
    - name: Ubuntu
      versions:
        - noble
dependencies: []
REF
cat > "$R/ansible/roles/prometheus/tasks/main.yml" <<'REF'
---
- name: System users
  ansible.builtin.user:
    name: "{{ item }}"
    system: true
    shell: /usr/sbin/nologin
    create_home: false
  loop: [prometheus, blackbox]

- name: Directories
  ansible.builtin.file:
    path: "{{ item.path }}"
    state: directory
    owner: "{{ item.owner }}"
    group: "{{ item.owner }}"
    mode: "0755"
  loop:
    - { path: /etc/prometheus, owner: root }
    - { path: /etc/prometheus/rules, owner: root }
    - { path: /var/lib/prometheus, owner: prometheus }
    - { path: /etc/blackbox, owner: root }

- name: Download Prometheus and the blackbox exporter (pinned, checksum-verified)
  ansible.builtin.get_url:
    url: "{{ item.url }}"
    dest: "/opt/{{ item.url | basename }}"
    checksum: "sha256:{{ item.sha }}"
    mode: "0644"
  loop:
    - { url: "{{ prometheus_url }}", sha: "{{ prometheus_sha256 }}" }
    - { url: "{{ prometheus_blackbox_url }}", sha: "{{ prometheus_blackbox_sha256 }}" }
  loop_control:
    label: "{{ item.url | basename }}"

- name: Unpack them
  ansible.builtin.unarchive:
    src: "/opt/{{ item }}.tar.gz"
    dest: /opt
    remote_src: true
    creates: "/opt/{{ item }}/LICENSE"
  loop:
    - "prometheus-{{ prometheus_version }}.linux-amd64"
    - "blackbox_exporter-{{ prometheus_blackbox_version }}.linux-amd64"

- name: Install the binaries
  ansible.builtin.copy:
    src: "/opt/{{ item.dir }}/{{ item.bin }}"
    dest: "/usr/local/bin/{{ item.bin }}"
    remote_src: true
    owner: root
    group: root
    mode: "0755"
  loop:
    - { dir: "prometheus-{{ prometheus_version }}.linux-amd64", bin: prometheus }
    - { dir: "prometheus-{{ prometheus_version }}.linux-amd64", bin: promtool }
    - { dir: "blackbox_exporter-{{ prometheus_blackbox_version }}.linux-amd64", bin: blackbox_exporter }
  notify: [Restart prometheus, Restart blackbox]

- name: Alert rules (unit-tested in CI before they get here)
  ansible.builtin.copy:
    src: kirana-alerts.yml
    dest: /etc/prometheus/rules/kirana-alerts.yml
    owner: root
    group: root
    mode: "0644"
    validate: /usr/local/bin/promtool check rules %s
  notify: Reload prometheus

- name: Prometheus configuration (validated before it replaces the old one)
  ansible.builtin.template:
    src: prometheus.yml.j2
    dest: /etc/prometheus/prometheus.yml
    owner: root
    group: root
    mode: "0644"
    validate: /usr/local/bin/promtool check config --syntax-only %s
  notify: Reload prometheus

- name: Blackbox exporter configuration
  ansible.builtin.copy:
    dest: /etc/blackbox/blackbox.yml
    content: |
      modules:
        http_2xx:
          prober: http
          timeout: 5s
          http:
            valid_status_codes: [200]
            fail_if_body_not_matches_regexp: ["^ok"]
    owner: root
    group: root
    mode: "0644"
  notify: Restart blackbox

- name: Systemd units
  ansible.builtin.template:
    src: "{{ item }}.service.j2"
    dest: "/etc/systemd/system/{{ item }}.service"
    owner: root
    group: root
    mode: "0644"
  loop: [prometheus, blackbox]
  notify: ["Restart {{ item }}"]

- name: Running and enabled
  ansible.builtin.systemd_service:
    name: "{{ item }}"
    state: started
    enabled: true
    daemon_reload: true
  loop: [prometheus, blackbox]
REF
cat > "$R/ansible/roles/prometheus/templates/blackbox.service.j2" <<'REF'
# {{ ansible_managed }}
[Unit]
Description=Prometheus blackbox exporter {{ prometheus_blackbox_version }}
After=network-online.target

[Service]
User=blackbox
Group=blackbox
ExecStart=/usr/local/bin/blackbox_exporter --config.file=/etc/blackbox/blackbox.yml --web.listen-address=127.0.0.1:9115
Restart=on-failure
NoNewPrivileges=true
ProtectSystem=strict

[Install]
WantedBy=multi-user.target
REF
cat > "$R/ansible/roles/prometheus/templates/prometheus.service.j2" <<'REF'
# {{ ansible_managed }}
[Unit]
Description=Prometheus {{ prometheus_version }}
After=network-online.target
Wants=network-online.target

[Service]
User=prometheus
Group=prometheus
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus \
  --storage.tsdb.retention.time={{ prometheus_retention }} \
  --web.listen-address=127.0.0.1:9090
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/var/lib/prometheus

[Install]
WantedBy=multi-user.target
REF
cat > "$R/ansible/roles/prometheus/templates/prometheus.yml.j2" <<'REF'
# {{ ansible_managed }}
# Kirana Express monitoring (Assignment Phase 8). Targets come from the EC2 API: a new server tagged
# Project={{ prometheus_project_tag }} is scraped within a minute, a terminated one disappears. No hand-written IP lists.
global:
  scrape_interval: 30s
  evaluation_interval: 30s
  external_labels:
    environment: prod

rule_files:
  - /etc/prometheus/rules/*.yml

alerting:
  alertmanagers:
    - static_configs:
        - targets: ["127.0.0.1:9093"]

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["127.0.0.1:9090"]

  - job_name: node
    ec2_sd_configs:
      - region: {{ prometheus_region }}
        port: 9100
        filters:
          - name: tag:Project
            values: ["{{ prometheus_project_tag }}"]
          - name: instance-state-name
            values: ["running"]
    relabel_configs:
      - source_labels: [__meta_ec2_tag_Name]
        target_label: instance
      - source_labels: [__meta_ec2_tag_Role]
        target_label: role
      - source_labels: [__meta_ec2_availability_zone]
        target_label: az

  - job_name: storefront
    metrics_path: /probe
    params:
      module: [http_2xx]
    ec2_sd_configs:
      - region: {{ prometheus_region }}
        port: 80
        filters:
          - name: tag:Project
            values: ["{{ prometheus_project_tag }}"]
          - name: tag:Role
            values: ["web"]
          - name: instance-state-name
            values: ["running"]
    relabel_configs:
      - source_labels: [__address__]
        regex: "(.+):80"
        replacement: "http://${1}/healthz"
        target_label: __param_target
      - source_labels: [__meta_ec2_tag_Name]
        target_label: instance
      - target_label: __address__
        replacement: 127.0.0.1:9115
REF
cat > "$R/ansible/site.yml" <<'REF'
---
- name: Kirana Express storefront
  hosts: role_web
  become: true
  serial: 1                # one server at a time (Phase 7, S2)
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

- name: Metrics from every server (Assignment Phase 8)
  hosts: role_web:role_monitoring
  become: true
  roles:
    - role: node_exporter
      tags: [node_exporter]

- name: The monitoring server
  hosts: role_monitoring
  become: true
  roles:
    - role: prometheus
      tags: [prometheus]
    - role: alertmanager
      tags: [alertmanager]
    - role: grafana
      tags: [grafana]
    - role: elastic
      tags: [elastic]

- name: Logs from the web servers
  hosts: role_web
  become: true
  roles:
    - role: filebeat
      tags: [filebeat]
REF
cat > "$R/ansible/tests/kirana-alerts-test.yml" <<'REF'
# promtool test rules tests/kirana-alerts-test.yml (from the ansible folder)
rule_files:
  - ../roles/prometheus/files/kirana-alerts.yml
evaluation_interval: 1m
tests:
  - name: a healthy server, nothing fires
    interval: 1m
    input_series:
      - series: 'probe_success{job="storefront", instance="kirana-web-a"}'
        values: '1x20'
      - series: 'up{job="node", instance="kirana-web-a"}'
        values: '1x20'
    alert_rule_test:
      - eval_time: 10m
        alertname: KiranaSiteDown
        exp_alerts: []
      - eval_time: 10m
        alertname: KiranaNodeDown
        exp_alerts: []

  - name: the storefront check fails for 2 minutes
    interval: 1m
    input_series:
      - series: 'probe_success{job="storefront", instance="kirana-web-b"}'
        values: '1 1 0 0 0 0 0'
    alert_rule_test:
      - eval_time: 3m
        alertname: KiranaSiteDown
        exp_alerts: []
      - eval_time: 5m
        alertname: KiranaSiteDown
        exp_alerts:
          - exp_labels: { severity: critical, team: kirana, job: storefront, instance: kirana-web-b }
            exp_annotations:
              summary: "kirana-web-b: the storefront check fails"
              description: "GET /healthz on kirana-web-b has failed for 2 minutes. Customers on this server see errors."

  - name: memory below 10 % for 10 minutes
    interval: 1m
    input_series:
      - series: 'node_memory_MemAvailable_bytes{job="node", instance="kirana-mon"}'
        values: '500x20'
      - series: 'node_memory_MemTotal_bytes{job="node", instance="kirana-mon"}'
        values: '8000x20'
    alert_rule_test:
      - eval_time: 15m
        alertname: KiranaMemoryLow
        exp_alerts:
          - exp_labels: { severity: warning, team: kirana, job: node, instance: kirana-mon }
            exp_annotations:
              summary: "kirana-mon: less than 10 % memory available"
              description: "6.25% of memory available on kirana-mon for 10 minutes."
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

# Accepted risk (Trivy AWS-0132, reported on this resource): SSE-S3 instead of a customer-managed KMS key (zero cost).
#trivy:ignore:AWS-0132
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

  metrics_source_sg_ids = [aws_security_group.mon.id]
}
REF
cat > "$R/envs/prod/monitoring.tf" <<'REF'
# ── Assignment Phase 8: the monitoring server (Prometheus, Alertmanager, Grafana, Elasticsearch, Kibana).
# Its UIs listen on 127.0.0.1 and are reached through an SSH tunnel: no UI port is open in any security group.

resource "aws_security_group" "mon" {
  name_prefix = "${local.name}-mon-"
  description = "Kirana monitoring: SSH from the admin /32, Elasticsearch from the web servers only"
  vpc_id      = module.network.vpc_id
  tags        = { Name = "${local.name}-mon" }

  lifecycle {
    create_before_destroy = true
  }
}

# Rules as separate resources: the web group refers to this group and this group to the web group,
# which inline rules can't express without a cycle.
resource "aws_vpc_security_group_ingress_rule" "mon_ssh" {
  security_group_id = aws_security_group.mon.id
  description       = "SSH (and SSH tunnels to the UIs) from the admin address only"
  ip_protocol       = "tcp"
  from_port         = 22
  to_port           = 22
  cidr_ipv4         = var.admin_cidr
}

resource "aws_vpc_security_group_ingress_rule" "mon_es_from_web" {
  security_group_id            = aws_security_group.mon.id
  description                  = "Elasticsearch (HTTPS) from Filebeat on the web servers"
  ip_protocol                  = "tcp"
  from_port                    = 9200
  to_port                      = 9200
  referenced_security_group_id = module.web.security_group_id
}

# Accepted risk (Trivy AVD-AWS-0104): outbound to anywhere for apt, release downloads, the EC2 API and Slack.
#trivy:ignore:AVD-AWS-0104
resource "aws_vpc_security_group_egress_rule" "mon_out" {
  security_group_id = aws_security_group.mon.id
  description       = "Outbound: packages, releases, EC2 API (service discovery), Slack, scraping the web servers"
  ip_protocol       = "-1"
  cidr_ipv4         = "0.0.0.0/0"
}

data "aws_iam_policy_document" "mon_assume" {
  statement {
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

# Least privilege for Prometheus' ec2_sd_configs: two read-only calls. They don't support resource-level permissions,
# so Resource "*" is the narrowest possible (accepted, documented in OBSERVABILITY.md).
data "aws_iam_policy_document" "mon_discovery" {
  statement {
    sid       = "Ec2ServiceDiscovery"
    actions   = ["ec2:DescribeInstances", "ec2:DescribeAvailabilityZones"]
    resources = ["*"]
  }
}

resource "aws_iam_role" "mon" {
  name_prefix        = "${local.name}-mon-"
  assume_role_policy = data.aws_iam_policy_document.mon_assume.json
}

resource "aws_iam_role_policy" "mon_discovery" {
  name   = "ec2-service-discovery"
  role   = aws_iam_role.mon.id
  policy = data.aws_iam_policy_document.mon_discovery.json
}

resource "aws_iam_instance_profile" "mon" {
  name_prefix = "${local.name}-mon-"
  role        = aws_iam_role.mon.name
}

data "aws_ssm_parameter" "ubuntu" {
  name = "/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id"
}

resource "aws_instance" "mon" {
  ami                    = data.aws_ssm_parameter.ubuntu.insecure_value
  instance_type          = "m7i-flex.large" # 2 vCPU, 8 GiB: Elasticsearch (2 GiB heap) + Kibana + Prometheus + Grafana
  subnet_id              = module.network.public_subnet_ids[0]
  vpc_security_group_ids = [aws_security_group.mon.id]
  key_name               = aws_key_pair.admin.key_name
  iam_instance_profile   = aws_iam_instance_profile.mon.name

  metadata_options {
    http_endpoint               = "enabled"
    http_tokens                 = "required"
    http_put_response_hop_limit = 1
  }

  root_block_device {
    volume_type = "gp3"
    volume_size = 30
    encrypted   = true
  }

  tags = { Name = "${local.name}-mon", Role = "monitoring" }

  lifecycle {
    ignore_changes = [ami]
  }
}
REF
cat > "$R/envs/prod/outputs.tf" <<'REF'
output "backup_bucket" {
  description = "The backups bucket (Ansible's kirana_web role writes under nightly/)."
  value       = aws_s3_bucket.backups.bucket
}

output "instance_ids" {
  description = "Instance IDs by server name (pin-hostkeys.sh reads this)."
  value       = merge(module.web.instance_ids, { mon = aws_instance.mon.id })
}

output "public_ips" {
  description = "Public IPv4 addresses by server name (pin-hostkeys.sh reads this)."
  value       = merge(module.web.public_ips, { mon = aws_instance.mon.public_ip })
}

output "tunnel" {
  description = "The SSH tunnel to the monitoring UIs (Prometheus 9090, Alertmanager 9093, Grafana 3000, Kibana 5601)."
  value       = "ssh -i ~/.ssh/ob-iac -o UserKnownHostsFile=~/codekerdos/labs/ob-iac_known_hosts -N -L 9090:127.0.0.1:9090 -L 9093:127.0.0.1:9093 -L 3000:127.0.0.1:3000 -L 5601:127.0.0.1:5601 ubuntu@${aws_instance.mon.public_ip}"
}

output "security_topic_arn" {
  value = aws_sns_topic.security.arn
}

output "urls" {
  value = [for ip in values(module.web.public_ips) : "http://${ip}/"]
}
REF
cat > "$R/envs/prod/security.tf" <<'REF'
# ── Assignment Phase 8: threat detection with an email path for what matters (GuardDuty → EventBridge → SNS).

resource "aws_guardduty_detector" "this" {
  enable                       = true
  finding_publishing_frequency = "FIFTEEN_MINUTES"
}

# Only foundational detection (CloudTrail, VPC flow logs, DNS): every optional protection off (cost, and not used here).
resource "aws_guardduty_detector_feature" "off" {
  for_each = toset(["S3_DATA_EVENTS", "EKS_AUDIT_LOGS", "EBS_MALWARE_PROTECTION", "RDS_LOGIN_EVENTS", "LAMBDA_NETWORK_LOGS", "RUNTIME_MONITORING"])

  detector_id = aws_guardduty_detector.this.id
  name        = each.key
  status      = "DISABLED"
}

# Accepted risk (Trivy AVD-AWS-0095/0136): the topic uses SNS-managed encryption, not a customer KMS key (zero cost).
#trivy:ignore:AVD-AWS-0095
#trivy:ignore:AVD-AWS-0136
resource "aws_sns_topic" "security" {
  name = "${local.name}-security"
}

data "aws_iam_policy_document" "security_topic" {
  statement {
    sid       = "EventBridgePublishesFindings"
    actions   = ["sns:Publish"]
    resources = [aws_sns_topic.security.arn]

    principals {
      type        = "Service"
      identifiers = ["events.amazonaws.com"]
    }

    condition {
      test     = "ArnEquals"
      variable = "aws:SourceArn"
      values   = [aws_cloudwatch_event_rule.guardduty_high.arn]
    }
  }
}

resource "aws_sns_topic_policy" "security" {
  arn    = aws_sns_topic.security.arn
  policy = data.aws_iam_policy_document.security_topic.json
}

resource "aws_sns_topic_subscription" "email" {
  topic_arn = aws_sns_topic.security.arn
  protocol  = "email"
  endpoint  = var.alert_email
}

locals {
  # GuardDuty's severity is a number (7-8.9 High, 9-10 Critical): match it numerically, never as "HIGH" (lab 0812).
  guardduty_high_pattern = {
    source        = ["aws.guardduty"]
    "detail-type" = ["GuardDuty Finding"]
    detail        = { severity = [{ numeric = [">=", 7] }] }
  }
}

resource "aws_cloudwatch_event_rule" "guardduty_high" {
  name          = "${local.name}-guardduty-high"
  description   = "GuardDuty findings with severity 7 or higher"
  event_pattern = jsonencode(local.guardduty_high_pattern)
}

resource "aws_cloudwatch_event_target" "email" {
  rule = aws_cloudwatch_event_rule.guardduty_high.name
  arn  = aws_sns_topic.security.arn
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

variable "alert_email" {
  description = "Where high-severity security findings are emailed (export TF_VAR_alert_email=…; confirm the subscription)."
  type        = string

  validation {
    condition     = can(regex("^[^@ ]+@[^@ ]+\\.[^@ ]+$", var.alert_email))
    error_message = "alert_email must be an email address."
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

  dynamic "ingress" {
    for_each = length(var.metrics_source_sg_ids) > 0 ? [1] : []

    content {
      description     = "node_exporter, from the monitoring server only"
      from_port       = 9100
      to_port         = 9100
      protocol        = "tcp"
      security_groups = var.metrics_source_sg_ids
    }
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

run "metrics_only_from_security_groups" {
  command = plan

  variables {
    metrics_source_sg_ids = ["sg-0123456789abcdef0"]
  }

  assert {
    condition     = anytrue([for r in aws_security_group.web.ingress : r.from_port == 9100 && length(coalesce(r.cidr_blocks, [])) == 0 && contains(coalesce(r.security_groups, []), "sg-0123456789abcdef0")])
    error_message = "9100 must be open only to the given security groups, never to a CIDR."
  }
}

run "rejects_a_cidr_as_metrics_source" {
  command = plan

  variables {
    metrics_source_sg_ids = ["10.0.0.0/8"]
  }

  expect_failures = [var.metrics_source_sg_ids]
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

variable "metrics_source_sg_ids" {
  description = "Security groups allowed to scrape node_exporter (9100) on the servers, for example the monitoring server's."
  type        = list(string)
  default     = []

  validation {
    condition     = alltrue([for id in var.metrics_source_sg_ids : startswith(id, "sg-")])
    error_message = "metrics_source_sg_ids must be security group IDs (sg-…)."
  }
}
REF
cd "$R/ansible"
mkdir -p group_vars/all
if [ ! -s group_vars/all/vault.yml ]; then
  read -rsp "Slack webhook URL for #kirana-alerts: " HOOK; echo
  {
    printf '%s' "$HOOK" | ansible-vault encrypt_string --stdin-name vault_kirana_slack_webhook
    openssl rand -base64 18 | tr -d '\n/+=' | ansible-vault encrypt_string --stdin-name vault_kirana_grafana_admin_password
    openssl rand -base64 24 | tr -d '\n/+=' | ansible-vault encrypt_string --stdin-name vault_kirana_filebeat_password
  } > group_vars/all/vault.yml
  unset HOOK
fi
head -c 120 group_vars/all/vault.yml | grep -q 'ANSIBLE_VAULT' && echo "✔ vault.yml encrypted"
ansible-lint --profile production site.yml roles | tail -1
promtool test rules tests/kirana-alerts-test.yml | tail -1
cd "$R"
terraform fmt -check -recursive && echo "✔ fmt"
terraform -chdir=modules/kirana-web init -backend=false >/dev/null && terraform -chdir=modules/kirana-web test | tail -1
terraform -chdir=envs/prod init -backend-config="bucket=$STATE_BUCKET" >/dev/null && terraform -chdir=envs/prod validate
trivy config --quiet --severity HIGH,CRITICAL --exit-code 1 . && echo "✔ trivy config: no open HIGH/CRITICAL"
trivy fs --quiet --scanners secret --exit-code 1 . && echo "✔ trivy: no secrets"
git add -A && git status --short
git commit -qm "KE-801: reference solution (observability and security)" && git push -q && echo "✔ pushed"
BUILD_REF
mv ~/codekerdos/labs/assignment-p8/build-reference.sh.tmp ~/codekerdos/labs/assignment-p8/build-reference.sh && chmod +x ~/codekerdos/labs/assignment-p8/build-reference.sh && echo "✔ build-reference.sh created"
~/codekerdos/labs/assignment-p8/build-reference.sh
````

</details>

✅ **Checkpoint:** `✔ vault.yml encrypted`; lint `passed`; promtool `SUCCESS`; `✔ fmt`; `Success! 5 passed, 0 failed.`;
`Success! The configuration is valid.`; both Trivy lines; `✔ pushed`. Then `git log -1 --stat` shows `vault.yml` but no file
with a webhook in plain text.

> 💡 Grafana's APT line: before class, run `apt-cache madison grafana` on any Ubuntu 24.04 machine with the repository added, and
> set `grafana_version` to the newest line (for example `13.4.*`) if it moved; record it for learners. If Trivy's rule set reports
> a new ID, decide (fix or accepted risk with a reason) and tell learners which ID to expect.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Stretch: what good looks like

| # | Full marks (5 each) | Don't award |
|---|---|---|
| S1 | A second Elasticsearch user with `read` on `filebeat-*` only, its password from Vault, a provisioned data source with `tlsAuthWithCACert`, a panel of nginx 5xx per `host.name` | `elastic` as Grafana's user; `tlsSkipVerify: true` |
| S2 | The workflow renders the template with dummy values (python `jinja2` or `ansible -m template` locally) and runs `amtool check-config` plus `amtool config routes test` for one critical and one warning alert, asserting the receiver | Only `check-config` (it doesn't test routing) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Discussion questions for the review

1. The monitoring server dies on a Sunday. Who finds out, and how? (Expected: nobody, with this design: Alertmanager died with it.
   Fixes: a dead man's switch fed by a `Watchdog`-style always-firing alert, or CloudWatch alarms on the instance's status checks
   sending to the same SNS topic.)
2. Kirana adds a third web server. What do you change? (Expected: `servers = { web-a = 0, web-b = 1, web-c = 0 }` in Terraform,
   pin host keys, run the play. Prometheus finds it by itself; Filebeat comes with the play. No monitoring config changes.)
3. Why is Elasticsearch on the monitoring server a risk, and what would you do with a budget? (Expected: one disk, one heap, one
   failure takes metrics and logs down together; split them, or use Amazon OpenSearch Service with snapshots.)
4. Your vault key is on your laptop only. What's the plan for a second engineer, and for CI? (Expected: share it through a password
   manager, rotate with `ansible-vault rekey`; in CI as an encrypted secret written to a 0600 file at run time.)
