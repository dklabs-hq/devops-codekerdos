# 0816 — Mini Project 7: Observe and Secure the Shop

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 8 · Monitoring, Logging & Security | 53 · AI Insight and Mini Project 7 | 🏗️ **Built live in class, solo** ~110 min · 🚀 Stretch 10 min | 🟡 Credits: the cluster for this session. **Part H deletes the cluster and everything Phase 8 created** | Everything from 0801–0815: kube-prometheus-stack, Alertmanager + Slack, Grafana, ECK (Elasticsearch, Kibana, Filebeat), Trivy, GitHub Actions |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Phase 8's mini project: **dashboards, central logs, security scans**, delivered as one platform you can rebuild from Git, prove to
a customer, and operate through a real incident. You've built every part in the labs; today it becomes a **baseline**: what every
new service at Orbit Bazaar gets on day one.

```text
                     ┌──────────────────────── ob-shop-k8s (Git) ────────────────────────┐
                     │ observability/install.sh · values · rules + tests · dashboards    │
                     │ logging/*.yaml · runbooks/ · security/EVIDENCE.md · CI workflows   │
                     └──────────────┬─────────────────────────────────────────────────────┘
                                    │ one command (secrets created by hand, never in Git)
  shop ─metrics─► Prometheus ─rules─► Alertmanager ─► Slack #shop-oncall / #platform-alerts
    │                  │
    └─logs─► Filebeat ─► Elasticsearch ─► Kibana         Grafana "Overview": SLO + alerts + traffic (Prometheus)
                                │                                 + error log lines (Elasticsearch, read-only user)
                                └──────────────────────────────────┘
  Trivy: PR gate + SARIF · image gate + SBOM per release · trivy k8s → security/EVIDENCE.md
```

> 🏗️ **How this project works:** everyone builds **their own** baseline on **their own** cluster, live in class, with the trainer.
> Absent? Follow the same steps at home: it's graded the same way. The **assignment** (Kirana Express's VMs) is separate: see Session
> 51's assignment.

### What you deliver

| # | Requirement |
|---|---|
| R1 | `observability/install.sh`: the whole observability and logging stack from Git in one idempotent command, pinned versions, tests first, no secrets |
| R2 | Logs next to metrics: Grafana reads Elasticsearch with a **read-only** user whose password exists only in a Secret; the **Overview** dashboard as code |
| R3 | Alerting that reaches the right Slack channel, with rules and routes tested in CI (from labs 0805, 0815) |
| R4 | `security/EVIDENCE.md`: the customer questionnaire answered with command output, safe to share |
| R5 | The drill: an unannounced failure detected by an alert, diagnosed through central logs, fixed |
| R6 | A postmortem of the drill with impact in numbers |
| R7 | `mp7-report.md`: your platform and decisions, in your own words |

### Your scenario

> 🎫 **Ticket OB-8121 · from Meera:** "Kirana Express wants to buy our platform. Before they sign: show them we can rebuild
> monitoring from Git, see metrics and logs in one place, prove our security practices with evidence, and handle an incident
> properly. Then shut the whole thing down until the contract is signed."

![Mini Project 7: the ob-shop-k8s repository holds install.sh, the Helm values, tested rules and routes, dashboard generators, the ECK manifests, runbooks and the security evidence; one command rebuilds kube-prometheus-stack, the blackbox probe, Alertmanager routing to two Slack channels, Elasticsearch, Kibana and Filebeat with 3-day retention; Grafana's Overview dashboard shows the SLO, firing alerts and traffic from Prometheus next to error log lines from Elasticsearch read by a read-only user; Trivy gates pull requests and images and feeds the evidence file; a drill breaks the database login and is traced from a Slack alert to PostgreSQL's log line](images/0816-mini-project-7.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Turn a collection of labs into a reproducible platform baseline with one entry point
- Correlate metrics and logs in one view with least-privilege access between systems
- Produce security evidence that answers real customer questions, and check it's safe to share
- Respond to an unannounced incident end to end: alert, triage, diagnosis in logs, mitigation, postmortem
- Tear down a complete platform and prove nothing is left running

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Labs 0801–0815 | All verified; `#shop-oncall` gets alerts; the shop runs the signed 4.1.2; Vault unsealed (`~/codekerdos/labs/vault-unseal.sh` after every resume) |
| Cluster running | `~/codekerdos/labs/k8s-resume.sh` (if paused), `kubectl get nodes`: 3 `Ready` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Project Steps

### Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0816
cat > ~/codekerdos/labs/0816/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Mini Project 7 — Start here. Checks the labs' results and writes the project's files into ob-shop-k8s:
# observability/install.sh, observability/grafana-es-values.yaml, observability/dashboards/build-overview.py, security/evidence.sh.
# Existing files are kept. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0816"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
command -v aws >/dev/null 2>&1 || { echo "  ✖ AWS CLI not found → lab 0301, Step 3 installs it"; exit 1; }
AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || true)}"; export AWS_REGION="${AWS_REGION:-ap-south-1}" AWS_PAGER=""
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null || true)
[ -n "$ACCOUNT" ] || { echo "  ✖ The AWS CLI isn't signed in → run:  aws login --remote   then paste this block again"; exit 1; }
ok "AWS CLI signed in: account …${ACCOUNT: -4}, region $AWS_REGION"
LABS="$HOME/codekerdos/labs"
[ -f "$LABS/k8s.env" ] || { echo "  ✖ $LABS/k8s.env not found → lab 0801, Step 0"; exit 1; }
. "$LABS/k8s.env"
command -v kubectl >/dev/null 2>&1 || { echo "  ✖ kubectl not found → lab 0801, Step 0"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "  ✖ kubectl can't reach the cluster → run ~/codekerdos/labs/k8s-login.sh (k8s-myip.sh if your IP changed)"; exit 1; }
ok "cluster reachable: $(kubectl get nodes --no-headers 2>/dev/null | grep -c ' Ready ') nodes Ready ($(kubectl version -o json 2>/dev/null | python3 -c 'import json,sys; print(json.load(sys.stdin)["serverVersion"]["gitVersion"])' 2>/dev/null))"
OWNER=$(echo "$GHUSER" | tr '[:upper:]' '[:lower:]'); IMG="ghcr.io/$OWNER/ob-shop-api"
R="$LABS/ob-shop-k8s"
if [ -d "$R/.git" ]; then git -C "$R" switch -q main && git -C "$R" pull -q --ff-only && ok "ob-shop-k8s updated"
else gh repo clone "$GHUSER/ob-shop-k8s" "$R" -- -q && ok "cloned $GHUSER/ob-shop-k8s"; fi
L="$HOME/codekerdos/labs"
for s in es.sh kibana.sh grafana-api.sh promq.sh obs-ui.sh; do [ -x "$L/$s" ] || { echo "  ✖ $s missing → labs 0802–0808"; exit 1; }; done
for f in observability/rules-test.sh observability/am-test.sh observability/runbook-lint.sh ai/ai-safe.sh observability/logging/ilm-filebeat.json; do
  [ -f "$R/$f" ] || { echo "  ✖ $f missing in ob-shop-k8s → labs 0805–0815"; exit 1; }
done
ok "helpers and repository files from labs 0802–0815"
for s in grafana-admin slack-webhook; do kubectl get secret "$s" -n monitoring >/dev/null 2>&1 || { echo "  ✖ Secret monitoring/$s missing → labs 0802, 0805"; exit 1; }; done
ok "Secrets grafana-admin and slack-webhook"
cd "$R"
[ -f observability/install.sh ] || cat > observability/install.sh <<'EOF'
#!/usr/bin/env bash
# install.sh — (re)builds the observability and logging stack of ob-k8s from this repository (Mini Project 7).
# Idempotent: run it on a fresh cluster or on the running one. Pinned versions only. It never creates secrets: grafana-admin,
# slack-webhook (and grafana-es for logs in Grafana) are made by hand with kubectl, so nothing secret lives in Git.
set -euo pipefail
cd "$(dirname "$0")/.."
L="$HOME/codekerdos/labs"
step() { printf '\n▶ %s\n' "$*"; }
need() { kubectl get secret "$1" -n "$2" >/dev/null 2>&1 || { echo "✖ Secret $2/$1 is missing: create it by hand first (labs 0802, 0805, MP7 Part B)"; exit 1; }; }
wait_for() { timeout 600 sh -c "until [ \"\$(kubectl get $1 -n $2 -o jsonpath='{.status.health}' 2>/dev/null)\" = green ]; do sleep 10; done" || { echo "✖ $1 not green after 10 minutes"; exit 1; }; }

step "Namespaces (privileged only where node access is needed: node-exporter, Filebeat)"
for ns in monitoring logging; do
  kubectl create namespace "$ns" --dry-run=client -o yaml | kubectl apply -f - >/dev/null
  kubectl label namespace "$ns" pod-security.kubernetes.io/enforce=privileged pod-security.kubernetes.io/warn=baseline \
    app.kubernetes.io/part-of=observability --overwrite >/dev/null
done
need grafana-admin monitoring
need slack-webhook monitoring

step "Helm repositories"
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts >/dev/null 2>&1 || true
helm repo add elastic https://helm.elastic.co >/dev/null 2>&1 || true
helm repo update prometheus-community elastic >/dev/null

step "Rules and routes are tested before anything is deployed"
observability/rules-test.sh >/dev/null && echo "  ✔ promtool: rules and unit tests"
observability/am-test.sh | tail -1

step "ECK operator 3.6.0, Elasticsearch and Kibana 9.6.0"
helm upgrade --install elastic-operator elastic/eck-operator --version 3.6.0 -n elastic-system --create-namespace --wait >/dev/null
kubectl apply -f observability/logging/elasticsearch.yaml -f observability/logging/kibana.yaml >/dev/null
wait_for elasticsearch/logs logging && echo "  ✔ Elasticsearch green"
wait_for kibana/logs logging && echo "  ✔ Kibana green"

step "kube-prometheus-stack 96.9.5 (+ Slack routing, + logs in Grafana when the grafana-es Secret exists)"
VALUES=(-f observability/kps-values.yaml -f observability/alertmanager-values.yaml)
if kubectl get secret grafana-es -n monitoring >/dev/null 2>&1; then VALUES+=(-f observability/grafana-es-values.yaml); fi
helm upgrade --install kps prometheus-community/kube-prometheus-stack --version 96.9.5 -n monitoring "${VALUES[@]}" --wait --timeout 10m >/dev/null
echo "  ✔ kps with ${#VALUES[@]} values arguments"

step "Blackbox exporter 11.15.1 and the storefront probe"
helm upgrade --install blackbox prometheus-community/prometheus-blackbox-exporter --version 11.15.1 -n monitoring \
  -f observability/blackbox-values.yaml --wait >/dev/null
kubectl apply -f observability/probe-storefront.yaml >/dev/null

step "Recording and alerting rules"
kubectl apply -f observability/rules/ >/dev/null && echo "  ✔ $(ls observability/rules/*.yaml | wc -l) PrometheusRule files"

step "Dashboards (generated JSON → labelled ConfigMaps; hand-made exports are not provisioned)"
for f in observability/dashboards/*.json; do
  n=$(basename "$f" .json); [ "$n" = first-dashboard ] && continue
  kubectl create configmap "dashboard-$n" -n monitoring --from-file="$f" --dry-run=client -o yaml \
    | kubectl label --local -f - grafana_dashboard=1 -o yaml | kubectl apply -f - >/dev/null && echo "  ✔ dashboard-$n"
done

step "Filebeat and 3-day retention"
kubectl apply -f observability/logging/filebeat.yaml >/dev/null
"$L/es.sh" PUT /_ilm/policy/filebeat "$(cat observability/logging/ilm-filebeat.json)" | grep -q '"acknowledged":true' && echo "  ✔ ILM policy filebeat"

step "Kibana data view"
"$L/kibana.sh" POST /api/data_views/data_view '{"override": true, "data_view": {"id": "cluster-logs", "name": "Cluster logs", "title": "filebeat-*", "timeFieldName": "@timestamp"}}' \
  | grep -q '"id":"cluster-logs"' && echo "  ✔ data view cluster-logs (import observability/logging/kibana-shop-logs.ndjson in Stack Management → Saved objects)"

step "Done"
helm list -A --filter 'kps|blackbox|elastic-operator' -o table
kubectl get elasticsearch,kibana,beat -n logging
EOF
[ -f observability/grafana-es-values.yaml ] || cat > observability/grafana-es-values.yaml <<'EOF'
# Grafana's Elasticsearch data source (Mini Project 7): logs next to metrics in one place. Applied together with kps-values.yaml.
# No secret in this file: ES_PASSWORD (the read-only "grafana" user) and ES_CA (ECK's CA certificate) come from the Secret
# grafana-es in monitoring, created by hand, and Grafana fills them in when it provisions the data source.
grafana:
  envFromSecret: grafana-es
  additionalDataSources:
    - name: Elasticsearch (logs)
      uid: elasticsearch
      type: elasticsearch
      access: proxy
      url: https://logs-es-http.logging.svc:9200
      basicAuth: true
      basicAuthUser: grafana
      editable: false
      jsonData:
        index: "filebeat-*"
        timeField: "@timestamp"
        logMessageField: message
        logLevelField: shop.level
        tlsAuthWithCACert: true
      secureJsonData:
        basicAuthPassword: $ES_PASSWORD
        tlsCACert: $ES_CA
EOF
[ -f observability/dashboards/build-overview.py ] || cat > observability/dashboards/build-overview.py <<'EOF'
#!/usr/bin/env python3
"""Mini Project 7: writes overview.json, the one-screen view of the shop: SLO, alerts, traffic from Prometheus, and error log
lines from Elasticsearch, side by side. Edit this file, run it, commit both, reload the ConfigMap."""
import json, pathlib

PROM = {"type": "prometheus", "uid": "prometheus"}
ES = {"type": "elasticsearch", "uid": "elasticsearch"}
ERRORS = 'kubernetes.namespace:shop AND (shop.level:error OR message:(FATAL OR ERROR))'


def stat(pid, title, expr, x, unit, steps, w=6):
    return {"id": pid, "type": "stat", "title": title, "datasource": PROM, "gridPos": {"x": x, "y": 0, "w": w, "h": 5},
            "fieldConfig": {"defaults": {"unit": unit, "decimals": 2, "thresholds": {"mode": "absolute", "steps": steps}}, "overrides": []},
            "options": {"reduceOptions": {"calcs": ["lastNotNull"], "fields": "", "values": False}, "colorMode": "background", "graphMode": "none"},
            "targets": [{"refId": "A", "datasource": PROM, "expr": expr}]}


def steps(*pairs):
    return [{"color": c, "value": v} for c, v in pairs]


panels = [
    stat(1, "Availability (1 h, SLO 99.5 %)", "1 - shop:sli_errors:ratio_rate1h", 0, "percentunit",
         steps(("red", None), ("orange", 0.99), ("green", 0.995))),
    stat(2, "Error budget left (6 h)", "1 - (shop:sli_errors:ratio_rate6h / 0.005)", 6, "percentunit",
         steps(("red", None), ("orange", 0.25), ("green", 0.5))),
    stat(3, "Storefront check", 'min(probe_success{job="probe/shop/shop-storefront"})', 12, "bool",
         steps(("red", None), ("green", 1))),
    stat(4, "Alerts firing", 'count(ALERTS{alertstate="firing", alertname!~"Watchdog|InfoInhibitor"}) or vector(0)', 18, "none",
         steps(("green", None), ("orange", 1), ("red", 3))),
    {"id": 5, "type": "timeseries", "title": "Shop requests per second by route and status (Prometheus)", "datasource": PROM,
     "gridPos": {"x": 0, "y": 5, "w": 12, "h": 8}, "fieldConfig": {"defaults": {"unit": "reqps"}, "overrides": []},
     "targets": [{"refId": "A", "datasource": PROM, "legendFormat": "{{route}} {{status}}",
                  "expr": 'sum by (route, status) (rate(http_requests_total{namespace="shop", job="shop-api"}[$__rate_interval]))'}]},
    {"id": 6, "type": "timeseries", "title": "Shop error log lines per minute by container (Elasticsearch)", "datasource": ES,
     "gridPos": {"x": 12, "y": 5, "w": 12, "h": 8}, "fieldConfig": {"defaults": {"unit": "short", "custom": {"drawStyle": "bars"}}, "overrides": []},
     "targets": [{"refId": "A", "datasource": ES, "query": ERRORS, "timeField": "@timestamp", "metrics": [{"id": "1", "type": "count"}],
                  "bucketAggs": [{"id": "3", "type": "terms", "field": "kubernetes.container.name", "settings": {"size": "5", "order": "desc", "orderBy": "_count", "min_doc_count": "1"}},
                                 {"id": "2", "type": "date_histogram", "field": "@timestamp", "settings": {"interval": "1m"}}]}]},
    {"id": 7, "type": "logs", "title": "Latest shop error lines (Elasticsearch)", "datasource": ES, "gridPos": {"x": 0, "y": 13, "w": 24, "h": 10},
     "options": {"showTime": True, "wrapLogMessage": True, "sortOrder": "Descending", "enableLogDetails": True},
     "targets": [{"refId": "A", "datasource": ES, "query": ERRORS, "timeField": "@timestamp", "metrics": [{"id": "1", "type": "logs", "settings": {"limit": "50"}}], "bucketAggs": []}]},
    {"id": 8, "type": "timeseries", "title": "Node memory available (USE)", "datasource": PROM, "gridPos": {"x": 0, "y": 23, "w": 12, "h": 7},
     "fieldConfig": {"defaults": {"unit": "percentunit", "min": 0, "max": 1}, "overrides": []},
     "targets": [{"refId": "A", "datasource": PROM, "legendFormat": "{{instance}}", "expr": "node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes"}]},
    {"id": 9, "type": "timeseries", "title": "Pods not ready, by namespace", "datasource": PROM, "gridPos": {"x": 12, "y": 23, "w": 12, "h": 7},
     "fieldConfig": {"defaults": {"unit": "none"}, "overrides": []},
     "targets": [{"refId": "A", "datasource": PROM, "legendFormat": "{{namespace}}",
                  "expr": 'sum by (namespace) (kube_pod_status_ready{condition="false"})'}]},
]
dashboard = {"uid": "ob-overview", "title": "Orbit Bazaar · Overview (metrics + logs)", "tags": ["orbit-bazaar", "overview"],
             "timezone": "browser", "schemaVersion": 41, "version": 1, "editable": True, "refresh": "30s",
             "time": {"from": "now-1h", "to": "now"}, "panels": panels, "templating": {"list": []}, "annotations": {"list": []},
             "links": [{"title": "Shop SLO and RED", "type": "link", "url": "/d/ob-shop-red", "targetBlank": False},
                       {"title": "Kibana Discover", "type": "link", "url": "https://localhost:5601/app/discover", "targetBlank": True}]}
out = pathlib.Path(__file__).with_name("overview.json")
out.write_text(json.dumps(dashboard, indent=1, ensure_ascii=False) + "\n")
print(f"wrote {out.name}: {len(panels)} panels")
EOF
mkdir -p security
[ -f security/evidence.sh ] || cat > security/evidence.sh <<'EOF'
#!/usr/bin/env bash
# evidence.sh — writes security/EVIDENCE.md: answers to a customer's security questionnaire, each backed by a command's output
# (Mini Project 7). Safe to share: it contains no account IDs, IPs or secrets (ai/ai-safe.sh checks it at the end).
set -euo pipefail
cd "$(dirname "$0")/.."
OWNER=$(gh repo view --json owner --jq .owner.login); REPO="$OWNER/ob-shop-k8s"
OUT=security/EVIDENCE.md
TRIVY=$(trivy --version | head -1)
{
echo "# Security evidence: ob-shop (generated $(date -u '+%Y-%m-%d %H:%M UTC'))"
echo
echo "Repository: https://github.com/$REPO · Scanner: Trivy ${TRIVY#Version: }"
echo
echo "## 1. Is there an SBOM for every release?"
echo
echo "| Release | SBOM attached |"
echo "|---|---|"
gh api "repos/$REPO/releases?per_page=10" --jq '.[] | "| \(.tag_name) | \(if ([.assets[].name] | index("sbom.cdx.json")) then "yes: sbom.cdx.json (CycloneDX)" else "no (released before lab 0811)" end) |"'
echo
echo "## 2. Are dependencies, secrets and misconfigurations scanned before merge?"
echo
echo "- Workflow \`security.yml\` runs Trivy on every pull request and push to main; a fixable HIGH/CRITICAL finding fails it."
echo "- Last 5 runs on main: $(gh api "repos/$REPO/actions/workflows/security.yml/runs?branch=main&per_page=5" --jq '[.workflow_runs[].conclusion] | join(", ")')"
echo "- Open code scanning alerts by severity: $(gh api "repos/$REPO/code-scanning/alerts?state=open&per_page=100" --jq '[.[].rule.security_severity_level // "none"] | group_by(.) | map("\(.[0]): \(length)") | join(", ")' 2>/dev/null || echo "n/a")"
echo "- Images are scanned before they're pushed (\`image.yml\`): a fixable CRITICAL vulnerability blocks the release."
echo
echo "## 3. What runs in production, and with which vulnerabilities? (namespace shop, HIGH and CRITICAL)"
echo
echo '```text'
trivy k8s --include-namespaces shop --disable-node-collector --scanners vuln --severity HIGH,CRITICAL --report summary --quiet 2>/dev/null | sed 's/[[:space:]]*$//' | grep -v '^$' | head -30
echo '```'
echo
echo "## 4. How are accepted risks tracked?"
echo
echo "| ID | Why accepted | Review by |"
echo "|---|---|---|"
python3 -c '
import yaml
d = yaml.safe_load(open(".trivyignore.yaml")) or {}
for kind in ("vulnerabilities", "misconfigurations", "secrets"):
    for x in d.get(kind) or []:
        print("| %s | %s | %s |" % (x.get("id"), x.get("statement", "").replace("|", "/"), x.get("expired_at")))'
echo
echo "## 5. Are threats in the AWS account detected?"
echo
D=$(aws guardduty list-detectors --query 'DetectorIds[0]' --output text 2>/dev/null || echo None)
if [ "$D" != None ] && [ -n "$D" ]; then echo "- GuardDuty: enabled in this Region; high-severity findings (numeric severity >= 7) are emailed via EventBridge and SNS."
else echo "- GuardDuty: evaluated in lab 0812 (sample and real test-domain findings, EventBridge → SNS email in about 5 minutes); switched off until a production budget is approved."; fi
echo "- Posture: Security Hub CSPM with AWS Foundational Security Best Practices evaluated in lab 0812; findings triaged in securityhub.md."
} > "$OUT"
ai/ai-safe.sh "$OUT"
echo "✔ wrote $OUT"
EOF
chmod +x observability/install.sh observability/dashboards/build-overview.py security/evidence.sh
ok "install.sh, grafana-es-values.yaml, build-overview.py, evidence.sh"
echo "READY — next: Part A"
START_SH
mv ~/codekerdos/labs/0816/start-lab.sh.tmp ~/codekerdos/labs/0816/start-lab.sh && chmod +x ~/codekerdos/labs/0816/start-lab.sh && ~/codekerdos/labs/0816/start-lab.sh
```

</details>

✅ **Checkpoint:** GitHub, AWS and the cluster `✔`; the helpers and repository files; both Secrets; the four project files; `READY`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part A — One Command, From Git  ·  ~15 min  (R1)

Read the installer before you run it: it's the summary of the whole phase.

```bash
source ~/codekerdos/labs/p8-env.sh
less observability/install.sh
```

| Section | From | Design choice |
|---|---|---|
| Secrets checked, never created | 0802, 0805 | Git holds no secret; a missing Secret stops the install with a clear message |
| Tests first: `rules-test.sh`, `am-test.sh` | 0805, 0815 | A broken rule or route never reaches the cluster |
| ECK before kube-prometheus-stack | 0807 | Elasticsearch must exist before Grafana's data source points at it |
| `helm upgrade --install … --version` | everywhere | Idempotent and pinned: the same command creates or updates |
| Dashboards from `*.json`, except hand-made exports | 0804 | Only generated dashboards are provisioned |
| ILM and the Kibana data view through the APIs | 0807, 0808 | Settings that live in Elasticsearch and Kibana are code too |

Run it twice. The second run must change nothing that matters and end the same way:

```bash
source ~/codekerdos/labs/p8-env.sh
time observability/install.sh
observability/install.sh 2>&1 | tail -8
helm history kps -n monitoring --max 3
git add observability security && git commit -qm "OB-8121: one-command observability baseline (install.sh)" && git push -q
```

✅ **Checkpoint:** every section ends with `✔` lines; the final summary lists `kps`, `blackbox` and `elastic-operator` as
`deployed` and Elasticsearch, Kibana and Filebeat `green`; the second run prints the same; a new `kps` revision per run, with the same
chart `kube-prometheus-stack-96.9.5`.

> 🧠 **Idempotent** means "run it as often as you like, the result is the same". It's what lets you rebuild after a disaster, or
> onboard a second cluster, without a checklist.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part B — Logs Next to Metrics, With Least Privilege  ·  ~25 min  (R2)

During the game day you switched between Grafana and Kibana. Put the most important logs **into** the Grafana overview. Grafana gets
its **own** Elasticsearch user that can only **read** `filebeat-*`, not the `elastic` superuser.

```bash
source ~/codekerdos/labs/p8-env.sh
~/codekerdos/labs/es.sh PUT /_security/role/grafana_logs_reader '{"indices": [{"names": ["filebeat-*"], "privileges": ["read", "view_index_metadata"]}]}'
GPW=$(openssl rand -base64 24 | tr -d '/+=')
~/codekerdos/labs/es.sh PUT /_security/user/grafana "{\"password\": \"$GPW\", \"roles\": [\"grafana_logs_reader\"], \"full_name\": \"Grafana (read-only logs)\"}"
kubectl get secret logs-es-http-certs-public -n logging -o jsonpath='{.data.ca\.crt}' | base64 -d > /tmp/es-ca.crt
kubectl create secret generic grafana-es -n monitoring --from-literal=ES_PASSWORD="$GPW" --from-file=ES_CA=/tmp/es-ca.crt \
  --dry-run=client -o yaml | kubectl apply -f -
unset GPW; rm -f /tmp/es-ca.crt
~/codekerdos/labs/es.sh GET /_security/user/grafana | python3 -c 'import json, sys; u=json.load(sys.stdin)["grafana"]; print(u["username"], u["roles"])'
```

Read the data source values (no secret inside: `$ES_PASSWORD` and `$ES_CA` are filled in by Grafana from the Secret), generate the
overview, and let the installer apply both:

```bash
source ~/codekerdos/labs/p8-env.sh
cat observability/grafana-es-values.yaml
python3 observability/dashboards/build-overview.py
observability/install.sh 2>&1 | grep -E 'kps with|dashboard-|✖'
sleep 30
~/codekerdos/labs/grafana-api.sh /api/datasources/uid/elasticsearch/health; echo
~/codekerdos/labs/grafana-api.sh /api/dashboards/uid/ob-overview | python3 -c 'import json, sys; d=json.load(sys.stdin)["dashboard"]; print(d["title"], len(d["panels"]), "panels")'
git add observability && git commit -qm "OB-8122: Grafana reads logs with a read-only user; Overview dashboard (metrics + logs)" && git push -q
```

Open http://localhost:3000/d/ob-overview (`obs-ui.sh start`).

| Least privilege, three times | |
|---|---|
| Grafana → Elasticsearch | A `grafana` user with only `read` + `view_index_metadata` on `filebeat-*`: it can't write, delete or see other indices |
| The password | Generated, put in a Secret, removed from your shell; Grafana gets it as an environment variable |
| TLS | Grafana verifies Elasticsearch's certificate with ECK's CA (`tlsAuthWithCACert`), not "skip verify" |

✅ **Checkpoint:** the user prints `grafana ['grafana_logs_reader']`; the installer line says `kps with 6 values arguments` and lists
`dashboard-overview`; the health check answers `"status":"OK"` (message like *Elasticsearch data source is healthy*); the
dashboard has `9 panels`: availability, budget, storefront check and firing alerts on top, requests (Prometheus) beside error log
lines per minute (Elasticsearch), the latest error lines below, node memory and not-ready pods at the bottom.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part C — The Evidence Pack  ·  ~15 min  (R3, R4)

First confirm alerting still holds (R3): CI green, routes tested, a test alert in the right channel.

```bash
source ~/codekerdos/labs/p8-env.sh
gh run list --workflow observability.yml --limit 1 --json conclusion,headBranch --jq '.[0]'
amtool alert add --alertmanager.url=http://localhost:9093 alertname=MP7Check team=shop severity=warning namespace=shop \
  --annotation=summary="Mini Project 7: routing check" --annotation=description="Expected in #shop-oncall."
```

Then generate the evidence for Kirana Express's questionnaire, read it as **they** would, and publish it:

```bash
source ~/codekerdos/labs/p8-env.sh
security/evidence.sh
less security/EVIDENCE.md
git add security && git commit -qm "OB-8123: security evidence for the customer questionnaire" && git push -q
```

| Question | Answered by |
|---|---|
| 1. SBOM per release? | The GitHub releases and their `sbom.cdx.json` assets (0811) |
| 2. Scanning before merge? | `security.yml` runs and open code-scanning alerts (0811) |
| 3. What runs, with which CVEs? | `trivy k8s` of namespace `shop` (0811) |
| 4. Accepted risks? | `.trivyignore.yaml`: ID, reason, review date (0811) |
| 5. Threat detection? | GuardDuty + Security Hub CSPM, evaluated and switched off (0812) |

✅ **Checkpoint:** the last observability run is `success`; `MP7Check` arrives in `#shop-oncall`; `EVIDENCE.md` has five numbered
sections with real data (releases, run results, a summary table, your accepted risk, GuardDuty's status) and ends with `✔ … no
identifiers or secrets found`: you could email it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part D — The Drill  ·  ~25 min  (R5)

Something will break. You don't know what. Open Grafana's **Overview**, Kibana, and Slack, write the start time, then run the
drill **without reading it** (or let the trainer run it for you):

<details>
<summary>🎬 <b>Click to view</b> — the drill (don't read it: paste it, then close this block)</summary>

```bash
date +%H:%M:%S | tee ~/codekerdos/labs/0816/drill-start.txt
kubectl exec -n shop shop-db-0 -c postgres -- sh -c 'printf "ALTER USER %s PASSWORD '\''%s'\'';\n" "$POSTGRES_USER" "rotated-$(date +%s)" | psql -q -U "$POSTGRES_USER" -d "$POSTGRES_DB"' \
  && echo "drill started"
```

</details>

Respond as the on-call engineer: **wait for Slack**, then use the runbook the alert links to, the Overview dashboard and the logs.
Keep a timeline:

```bash
cat > ~/codekerdos/labs/0816/timeline.md <<'EOF'
# Drill timeline (IST)
<hh:mm:ss> drill started
<hh:mm:ss> first alert in Slack: <alert name, channel>
<hh:mm:ss> what the Overview dashboard showed: <answer>
<hh:mm:ss> the log line that explained it (where you found it): <answer>
<hh:mm:ss> mitigation: <what you did>
<hh:mm:ss> storefront check green again
EOF
vim ~/codekerdos/labs/0816/timeline.md
```

✅ **Checkpoint:** within about 3 minutes a critical alert reaches `#shop-oncall` (`ShopStorefrontProbeFailing`, or `ShopApiDown`
which then mutes the shop's other alerts); the Overview shows the storefront check red, `/api/products` traffic gone, api pods
**not ready**, and **error log lines from the `postgres` container**; you find the cause, fix it without losing data, and the
check is green again.

<details>
<summary>✅ <b>Click to view</b> — answer: diagnosis and mitigation</summary>

What you see: `/` still works (static nginx), `/api/products` gives `502` (no ready api pod behind `shop-api`), the api pods are
`0/1 Ready` but not restarting. The api's own logs say little: its readiness probe fails quietly. The **database's** logs say it
all, and that's where central logging earns its keep:

```bash
kubectl get pods -n shop
kubectl logs -n shop shop-db-0 --tail=5
~/codekerdos/labs/es.sh GET '/filebeat-*/_count' '{"query":{"bool":{"filter":[{"term":{"kubernetes.container.name":"postgres"}},{"match_phrase":{"message":"password authentication failed"}},{"range":{"@timestamp":{"gte":"now-30m"}}}]}}}'
```

`FATAL:  password authentication failed for user "shop"`, again and again: the database user's password no longer matches the
`db-credentials` Secret. Someone rotated it **in the database only** (a manual "rotation" without updating the Secret). The Secret
is the source of truth, so set the database password back to the Secret's value, from inside the pod (the value never appears in
your terminal or history):

```bash
kubectl exec -n shop shop-db-0 -c postgres -- sh -c 'printf "ALTER USER %s PASSWORD '\''%s'\'';\n" "$POSTGRES_USER" "$POSTGRES_PASSWORD" | psql -q -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
kubectl wait --for=condition=Ready pod -n shop -l app.kubernetes.io/component=api --timeout=120s
source ~/codekerdos/labs/p8-env.sh; shop /api/products | head -c 120; echo
```

Pods `Ready` within one or two readiness periods; products load; the probe and alerts resolve within a few minutes. No data was
lost: only the login changed. A real rotation updates the Secret **and** the database together (a secrets manager with rotation,
or a two-user switch-over), then restarts the clients.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part E — Postmortem and Report  ·  ~20 min  (R6, R7)

Measure the impact (adjust the window to cover the drill), then write the postmortem **in the repository**:

```bash
P=~/codekerdos/labs/promq.sh
$P 'count_over_time((min(probe_success{job="probe/shop/shop-storefront"}) < 1)[60m:30s]) * 30 / 60'
$P 'max_over_time(ALERTS{alertstate="firing", team="shop"}[60m])'
~/codekerdos/labs/es.sh GET '/filebeat-*/_count' '{"query":{"bool":{"filter":[{"term":{"kubernetes.container.name":"postgres"}},{"match_phrase":{"message":"password authentication failed"}},{"range":{"@timestamp":{"gte":"now-60m"}}}]}}}'
~/codekerdos/labs/es.sh GET '/filebeat-*/_count' '{"query":{"bool":{"filter":[{"term":{"kubernetes.container.name":"web"}},{"match":{"message":"502"}},{"match_phrase":{"message":"/api/products"}},{"range":{"@timestamp":{"gte":"now-60m"}}}]}}}'
```

| Query | Impact figure |
|---|---|
| 1 | Minutes the storefront check failed |
| 2 | Shop alerts that fired (1 = at least one) |
| 3 | Failed database logins (the cause, in numbers) |
| 4 | Customer product requests answered `502` by nginx (the API never saw them, so its metrics can't count them) |

```bash
source ~/codekerdos/labs/p8-env.sh
mkdir -p postmortems
cp ~/codekerdos/labs/0806/postmortem.md postmortems/mp7-db-login.md 2>/dev/null || touch postmortems/mp7-db-login.md
vim postmortems/mp7-db-login.md
```

Use the structure from lab 0806 (Summary, Impact in numbers, Timeline, Root cause, Detection, What went well, What went wrong,
Action items with type, owner, date), rewritten for this drill. At least three action items, one of them about how the readiness
probe hid the cause from the api's logs.

Then the project report, in your own words:

````bash
source ~/codekerdos/labs/p8-env.sh
cat > mp7-report.md <<'EOF'
# Mini Project 7: the Orbit Bazaar observability and security baseline

## Architecture
<what runs where: metrics, logs, alerts, security; draw it as a text diagram if you like>

## Signals and SLO
<which signals you collect, the SLO and why 99.5 %, how alerts use burn rates>

## Alerting and on-call
<who gets what in Slack, how routes and rules are tested, what the drill showed>

## Logging
<what Filebeat ships, what's parsed, retention and its cost>

## Security
<the scans, the gates, the SBOM, accepted risks, AWS services, what you share with AI tools>

## What I'd change for real production
<at least four concrete changes, with reasons>
EOF
vim mp7-report.md
git add postmortems mp7-report.md && git commit -qm "OB-8124: drill postmortem and Mini Project 7 report" && git push -q
````

✅ **Checkpoint:** the postmortem has no `<placeholder>` left, real numbers (minutes with the storefront failing, alerts, failed
logins), and three owned actions; `mp7-report.md` has six sections and at least 300 words of your own; both pushed.

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Stretch — A Log Alert for Failed Database Logins

Metrics only saw the symptom. Add the Kibana rule that would have pointed at the cause in the first minute (the method is lab
0808, Step 5): an Elasticsearch query rule tagged `OB-8125` that fires when `postgres` logs more than 5 `password authentication
failed` lines in 5 minutes, writing to `ob-log-alerts`. Then add a short paragraph to your postmortem's *Detection* section.

✅ **Checkpoint:** the rule exists with the tag `OB-8125` and its query matches the drill's lines (test it by widening the time
window to cover the drill).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- The baseline is a **platform product**: a Helm umbrella chart or Terraform module per cluster, managed by GitOps (Argo CD, Flux),
  with the same alerts, dashboards and log pipeline for every service.
- Secrets come from a secrets manager (AWS Secrets Manager, Vault) through the External Secrets Operator, with automated rotation
  that updates the database and the clients together.
- Evidence for customers and auditors is generated continuously (compliance automation), not once before a sale.
- Drills are regular, scheduled and sometimes unannounced, with the postmortem's action items tracked to done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

> ⚠️ Run it **before** Part H (deleting everything).

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0816
cat > ~/codekerdos/labs/0816/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0816 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0816/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0816; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
LABS="$HOME/codekerdos/labs"
[ -f "$LABS/k8s.env" ] || { echo "❌ $LABS/k8s.env not found: lab 0801, Step 0"; exit 1; }
. "$LABS/k8s.env"
command -v kubectl >/dev/null 2>&1 || { echo "❌ kubectl not found: lab 0801, Step 0"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "❌ kubectl can't reach the cluster: run ~/codekerdos/labs/k8s-login.sh (or k8s-myip.sh if your IP changed)"; exit 1; }
k()   { kubectl "$@" 2>/dev/null; }                                         # k <kubectl args…>   (read-only calls)
enc() { python3 -c 'import sys, urllib.parse; print(urllib.parse.quote(sys.argv[1], safe=""))' "$1"; }
pq()  { kubectl get --raw "/api/v1/namespaces/monitoring/services/kps-prometheus:http-web/proxy/api/v1/query?query=$(enc "$1")" 2>/dev/null; }   # pq '<PromQL>' → JSON
pv()  { pq "$1" | pj 'd["data"]["result"][0]["value"][1] if d["data"]["result"] else ""'; }   # pv '<PromQL>' → the first value
REPO="$LABS/ob-shop-k8s"
es()   { "$LABS/es.sh" "$@" 2>/dev/null; }
gapi() { "$LABS/grafana-api.sh" "$1" 2>/dev/null; }
LB=$(k get svc traefik -n traefik -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
c_install() { raw "$GHUSER/ob-shop-k8s" observability/install.sh | grep -q 'helm upgrade --install kps' \
              && [ "$(git -C "$REPO" ls-files -s observability/install.sh | cut -c1-6)" = 100755 ] \
              && ! raw "$GHUSER/ob-shop-k8s" observability/install.sh | grep -qE 'create secret|--from-literal'; }
c_healthy() { [ "$(helm list -A -o json 2>/dev/null | pj 'sorted(r["name"] for r in d if r["status"] == "deployed" and r["name"] in ("kps", "blackbox", "elastic-operator"))')" = "['blackbox', 'elastic-operator', 'kps']" ] \
              && [ "$(k get elasticsearch,kibana,beat -n logging -o jsonpath='{range .items[*]}{.status.health}{"\n"}{end}' | grep -c '^green$')" -eq 3 ]; }
c_esuser()  { [ "$(es GET /_security/user/grafana | pj 'd["grafana"]["roles"]')" = "['grafana_logs_reader']" ] \
              && [ "$(es GET /_security/role/grafana_logs_reader | pj 'sorted(d["grafana_logs_reader"]["indices"][0]["privileges"])')" = "['read', 'view_index_metadata']" ]; }
c_ds()      { gapi /api/datasources/uid/elasticsearch/health | grep -q '"status": *"OK"'; }
c_nopw()    { PW=$(k get secret grafana-es -n monitoring -o jsonpath='{.data.ES_PASSWORD}' | base64 -d); [ -n "$PW" ] \
              && ! git -C "$REPO" log -p --all 2>/dev/null | grep -qF "$PW" && raw "$GHUSER/ob-shop-k8s" observability/grafana-es-values.yaml | grep -q 'ES_PASSWORD'; }
c_overview(){ [ "$(gapi /api/dashboards/uid/ob-overview | pj 'len(d["dashboard"]["panels"])')" -ge 9 ] && raw "$GHUSER/ob-shop-k8s" observability/dashboards/build-overview.py | grep -q ob-overview; }
c_alerting(){ [ "$(g "repos/$GHUSER/ob-shop-k8s/actions/workflows/observability.yml/runs?branch=main&per_page=1" --jq '.workflow_runs[0].conclusion')" = success ] \
              && [ "$(pv 'sum(alertmanager_notifications_total{integration="slack"}) - sum(alertmanager_notifications_failed_total{integration="slack"})' | cut -d. -f1)" -ge 1 ]; }
c_evidence(){ raw "$GHUSER/ob-shop-k8s" security/EVIDENCE.md > "$DIR/.ev.md" && [ "$(grep -cE '^## [1-5]\. ' "$DIR/.ev.md")" -eq 5 ] \
              && "$REPO/ai/ai-safe.sh" "$DIR/.ev.md" >/dev/null 2>&1; }
c_drill()   { [ "$(pv 'max_over_time(ALERTS{alertname=~"ShopStorefrontProbeFailing|ShopApiDown", alertstate="firing"}[24h])')" = 1 ] \
              && [ "$(es GET '/filebeat-*/_count' '{"query":{"bool":{"filter":[{"term":{"kubernetes.container.name":"postgres"}},{"match_phrase":{"message":"password authentication failed"}},{"range":{"@timestamp":{"gte":"now-24h"}}}]}}}' | pj 'd["count"]')" -ge 1 ]; }
c_fixed()   { [ "$(k get deploy shop-api -n shop -o jsonpath='{.status.readyReplicas}')" -ge 2 ] && curl -fsS --max-time 8 "http://$LB/api/products" | grep -q '"products"' \
              && [ "$(pv 'min(probe_success{job="probe/shop/shop-storefront"})')" = 1 ]; }
c_timeline(){ filled "$DIR/timeline.md" && [ "$(grep -cE '^[0-2][0-9]:[0-5][0-9]:[0-5][0-9] ' "$DIR/timeline.md")" -ge 6 ]; }
c_pm()      { raw "$GHUSER/ob-shop-k8s" postmortems/mp7-db-login.md > "$DIR/.pm.md" && ! grep -qE '<[a-z][^>]*>' "$DIR/.pm.md" \
              && grep -qi 'password' "$DIR/.pm.md" && [ "$(sed -n '/^## Action items/,$p' "$DIR/.pm.md" | grep -cE '^\| .*(prevent|detect|mitigate)')" -ge 3 ]; }
c_report()  { R=$(raw "$GHUSER/ob-shop-k8s" mp7-report.md); [ "$(printf '%s' "$R" | grep -c '^## ')" -ge 6 ] && ! printf '%s' "$R" | grep -qE '<[a-z][^>]*>' \
              && [ "$(printf '%s' "$R" | wc -w)" -ge 300 ]; }
c_logrule() { "$LABS/kibana.sh" GET '/api/alerting/rules/_find?search=OB-8125&search_fields=tags' 2>/dev/null | pj 'len(d["data"])' | grep -qv '^0$'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "R1 install.sh in Git: executable, pinned, no secrets" "Part A" c_install
check 10 core    "R1 stack healthy: kps, blackbox, ECK; ES/Kibana/Filebeat green" "Part A" c_healthy
check 5  core    "R2 Elasticsearch user grafana: read-only role"      "Part B" c_esuser
check 10 core    "R2 Grafana's Elasticsearch data source healthy"     "Part B" c_ds
check 5  core    "R2 the grafana password is not in Git"              "Part B" c_nopw
check 10 core    "R2 Overview dashboard as code (9+ panels)"          "Part B" c_overview
check 5  core    "R3 observability CI green, Slack delivered"         "Part C" c_alerting
check 10 core    "R4 EVIDENCE.md: five answers, safe to share"        "Part C" c_evidence
check 10 core    "R5 the drill paged and its cause is in the logs"    "Part D" c_drill
check 10 core    "R5 fixed: api ready, products load, probe green"    "Part D" c_fixed
check 5  core    "R5 timeline.md: six timed events"                   "Part D" c_timeline
check 5  core    "R6 postmortem in Git, complete, 3 actions"          "Part E" c_pm
check 5  core    "R7 mp7-report.md: 6 sections, 300+ words"           "Part E" c_report
check 5  stretch "Kibana rule OB-8125 for failed logins"              "Stretch" c_logrule
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0816/verify.sh.tmp ~/codekerdos/labs/0816/verify.sh && chmod +x ~/codekerdos/labs/0816/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0816/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0816/verify.sh
```

| Check | Points |
|---|---|
| R1 one command from Git | 20 |
| R2 logs next to metrics, least privilege | 30 |
| R3–R4 alerting and evidence | 15 |
| R5 the drill | 25 |
| R6–R7 postmortem and report | 10 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0816/verify-result.txt`
2. `timeline.md` from `~/codekerdos/labs/0816`
3. The link to your `ob-shop-k8s` repository (`observability/install.sh`, `security/EVIDENCE.md`, `postmortems/mp7-db-login.md`,
   `mp7-report.md`)
4. A screenshot of the **Overview** dashboard during the drill

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `install.sh`: `✖ Secret monitoring/… is missing` | A Secret from an earlier lab is gone | Create it as in lab 0802 (`grafana-admin`) or 0805 (`slack-webhook`) |
| `install.sh` stops at `am-test.sh` or `rules-test.sh` | A rule or route fails its test | Run the script alone, read the `✖` line; fix in Git first |
| Data source health: `x509: certificate signed by unknown authority` | `ES_CA` missing or wrong in the Secret | Recreate `grafana-es` with the CA from `logs-es-http-certs-public`, then `kubectl rollout restart deploy/kps-grafana -n monitoring` |
| Data source health: `401 Unauthorized` | Password in the Secret differs from the user's | Run Part B's user and Secret commands again (same new password for both), restart Grafana |
| Overview: Elasticsearch panels *No data* | Data source UID differs | It must be `elasticsearch` (from `grafana-es-values.yaml`) |
| Drill: no Slack alert after 5 minutes | Customers stopped, or Alertmanager routes changed | `kubectl get deploy customers -n loadgen`; `observability/am-test.sh` |
| `ALTER USER` fix: `role "…" does not exist` | Typing the command by hand | Copy the fix block exactly: it reads the user and password from the pod's own environment |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Part H — Delete Everything (End of Phase 8)  ·  ~20 min

> ⚠️ Do this only when **all** of these are done: `verify.sh` for every lab 0801–0816 submitted, the trainer has confirmed, and
> you've noted GuardDuty's remaining trial days (lab 0812) if the assignment needs it. The **assignment runs on its own VMs**: it
> doesn't need this cluster.

Remove the workloads first (their load balancers and volumes are then deleted cleanly), then the cluster:

```bash
~/codekerdos/labs/obs-ui.sh stop
helm uninstall kyverno -n kyverno
helm uninstall external-secrets -n external-secrets
helm uninstall vault -n vault
helm uninstall alloy loki tempo -n monitoring
helm uninstall kps blackbox -n monitoring
kubectl delete -f ~/codekerdos/labs/ob-shop-k8s/observability/logging/filebeat.yaml --ignore-not-found
kubectl delete elasticsearch,kibana --all -n logging
helm uninstall elastic-operator -n elastic-system
helm uninstall shop -n shop
helm uninstall traefik -n traefik
kubectl delete namespace monitoring logging elastic-system loadgen shop traefik vault external-secrets kyverno --wait=true
sleep 60
source ~/codekerdos/labs/k8s-env.sh
kops delete cluster
kops delete cluster --yes
~/codekerdos/labs/k8s-autopause.sh off
```

Prove nothing is left (each command should print nothing):

```bash
source ~/codekerdos/labs/k8s-env.sh
aws ec2 describe-instances --filters "Name=tag:KubernetesCluster,Values=$KOPS_CLUSTER_NAME" "Name=instance-state-name,Values=pending,running,stopping,stopped" --query 'Reservations[].Instances[].InstanceId' --output text
aws ec2 describe-volumes --filters "Name=tag-key,Values=kubernetes.io/cluster/$KOPS_CLUSTER_NAME" --query 'Volumes[].VolumeId' --output text
aws ec2 describe-volumes --filters "Name=tag:KubernetesCluster,Values=$KOPS_CLUSTER_NAME" --query 'Volumes[].VolumeId' --output text
aws elbv2 describe-load-balancers --query 'LoadBalancers[].LoadBalancerName' --output text
aws autoscaling describe-auto-scaling-groups --query "AutoScalingGroups[?contains(AutoScalingGroupName,'ob-k8s')].AutoScalingGroupName" --output text
aws scheduler list-schedules --name-prefix ob-k8s-nightly-pause --query 'Schedules[].Name' --output text
aws guardduty list-detectors --query DetectorIds --output text
```

Empty and delete the state store (versioned: every old version too), and the alert path from lab 0812:

```bash
source ~/codekerdos/labs/k8s-env.sh
B=${KOPS_STATE_STORE#s3://}
aws s3api list-object-versions --bucket "$B" --output json --query '{Objects: [Versions, DeleteMarkers][][].{Key: Key, VersionId: VersionId}}' > /tmp/versions.json
python3 - "$B" <<'PY'
import json, subprocess, sys
objs = json.load(open("/tmp/versions.json"))["Objects"] or []
print(len(objs), "object versions to delete")
for i in range(0, len(objs), 1000):
    json.dump({"Objects": objs[i:i + 1000], "Quiet": True}, open("/tmp/batch.json", "w"))
    subprocess.run(["aws", "s3api", "delete-objects", "--bucket", sys.argv[1], "--delete", "file:///tmp/batch.json"], check=True)
PY
aws s3api delete-bucket --bucket "$B" && echo "✔ state store deleted"
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
aws events remove-targets --rule ob-guardduty-high --ids email && aws events delete-rule --name ob-guardduty-high
aws sns delete-topic --topic-arn "arn:aws:sns:$AWS_REGION:$ACCOUNT:ob-security-alerts" && echo "✔ alert path removed"
aws freetier get-account-plan-state --region us-east-1 --query '[accountPlanType, accountPlanRemainingCredits.amount]' --output text
rm -f /tmp/versions.json /tmp/batch.json
```

✅ **Checkpoint:** the seven checks print nothing; `✔ state store deleted`; `✔ alert path removed`; your remaining credits. Keep
the budget `ob-phase8` until next month's bill arrives (budgets are free), then delete it in **Billing → Budgets**. Keep your
`ob-shop-k8s` repository: `install.sh` and the chart rebuild everything when Kirana Express signs.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A platform baseline is code: one idempotent entry point, pinned versions, tests first, secrets outside Git.
- Metrics find the symptom, logs explain it: put them side by side, with least-privilege access between systems.
- Evidence beats promises: generate answers to security questions from tools, and check them before sharing.
- In an incident: wait for the page, follow the runbook, look beyond the failing service (here: the database's logs), restore from
  the source of truth, measure, write it up.
- Deleting is part of the job: workloads first, then the cluster, the state, the schedules, the alert path; prove it's all gone.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack) · [Grafana: Elasticsearch data source](https://grafana.com/docs/grafana/latest/datasources/elasticsearch/) · [Provisioning with environment variables](https://grafana.com/docs/grafana/latest/administration/provisioning/#using-environment-variables)
- [Elasticsearch: create users and roles](https://www.elastic.co/docs/deploy-manage/users-roles/cluster-or-deployment-auth/native) · [ECK](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s)
- [kops delete cluster](https://kops.sigs.k8s.io/cli/kops_delete_cluster/) · [Google SRE: postmortem culture](https://sre.google/sre-book/postmortem-culture/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Assignment — Phase 8: Kirana Express, Observed and Secured](assignment-phase-8-observability.md)
