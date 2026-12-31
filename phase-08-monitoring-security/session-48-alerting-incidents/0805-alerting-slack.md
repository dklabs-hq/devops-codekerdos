# 0805 — Alerts That Matter, Routed to Slack

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 8 · Monitoring, Logging & Security | 48 · Alerting and incidents | ⭐ Core 65 min (about 8 of them waiting for an alert) · 🚀 Stretch 15 min | 🟢 Nothing extra (Slack's free plan) | PrometheusRule, promtool 3.17.0, Alertmanager, amtool 0.35.1, Slack incoming webhooks, GitHub Actions |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

A dashboard needs someone looking at it. An **alert** looks for you, and wakes a human only when users are hurting or about to be.
The craft is in what you **don't** send: an on-call engineer who gets 40 pings a night stops reading them, and then misses the one
that matters.

| Piece | Job | Here |
|---|---|---|
| **Alerting rule** (Prometheus) | A PromQL condition + `for:` duration → an alert with labels (`severity`, `team`) and annotations (`summary`, `runbook_url`) | `PrometheusRule shop-alerts` |
| **Unit tests** | Feed fake series to the rules and assert what fires | `promtool test rules` |
| **Alertmanager** | **Routes** alerts by labels to receivers; **groups** them; **inhibits** noise; honours **silences**; repeats and resolves | `alertmanager-values.yaml` |
| **Routing tests** | "Where would this alert go?" before it ever fires | `amtool config routes test` |
| **Receivers** | Slack channels through incoming webhooks; the URL is a **secret** | `#shop-oncall`, `#platform-alerts` |

```text
 Prometheus ── rules every 30 s ── pending ──(for: 2m)── firing ──► Alertmanager
                                                                    │ route by labels:
                                                                    │   alertname=Watchdog ─────────► null (dropped)
                                                                    │   team="shop" ────────────────► slack-shop  ─► #shop-oncall
                                                                    │   severity=critical|warning ──► slack-platform ─► #platform-alerts
                                                                    │   anything else ──────────────► null
                                                                    │ group_by, group_wait 30 s (10 s critical), repeat 4 h (1 h critical)
                                                                    │ inhibit: ShopApiDown mutes the shop's other alerts
                                                                    └ silences: planned work, known issues
```

![Alerting path: Prometheus evaluates the shop's PrometheusRule every 30 seconds; a condition that holds for its for-duration becomes a firing alert sent to Alertmanager; the routing tree drops Watchdog, sends team=shop alerts to the slack-shop receiver for the #shop-oncall channel and other critical or warning alerts to #platform-alerts; grouping, inhibition and silences cut noise; the Slack webhook URLs come from a Kubernetes Secret mounted into Alertmanager, never from Git; promtool and amtool tests run in CI](images/0805-alerting-slack.svg)

| Rule of thumb | Why |
|---|---|
| Alert on **symptoms** (users fail, users wait), not causes (CPU 90 %) | High CPU with happy users needs no human at night |
| Every alert has a **runbook** and an **owner** (`team`) | A page without "what to do" is stress, not information |
| `critical` = act now, `warning` = act today | Severities decide channels and repeat intervals |
| SLO alerts use **burn rate over two windows** | Fast burn (14.4× over 1 h and 5 m) pages quickly; slow burn (6× over 6 h and 30 m) catches leaks; short blips page no one |

### Your scenario

> 🎫 **Ticket OB-8051 · from Meera:** "The shop team gets its alerts in #shop-oncall, the platform team in #platform-alerts. Every
> alert must be tested before it ships, and a broken route must fail CI. The webhook URLs never go into Git."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Write symptom-based and burn-rate alerts with severities, owners and runbook links
- Unit-test alerting rules with `promtool` and routing with `amtool`, locally and in CI
- Connect Alertmanager to Slack with webhooks kept in a Kubernetes Secret
- Use grouping, inhibition and silences to keep alerts few and useful
- Follow a real alert from pending to firing to resolved

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Lab 0804 | `~/codekerdos/labs/promq.sh 'shop:sli_errors:ratio_rate5m'` returns a value |
| A Slack account | Any email address; the free plan is enough |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

The block installs `promtool` and `amtool` (pinned, checksum-verified) and puts the alert rules, their tests, the routing values and
the two test scripts into your repository.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0805
cat > ~/codekerdos/labs/0805/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0805 — Start here. promtool 3.17.0 + amtool 0.35.1 (checksum-verified) into /usr/local/bin, python3-yaml, and the alerting
# files into ob-shop-k8s (existing files are kept). Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0805"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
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
PROM=3.17.0; PROM_SHA=9a73a05033c76ccec9dba2285eabdd897d347186908fa79417356f915fdb9427
AM=0.35.1;   AM_SHA=626bb9ae4486e14044705a6d6a0394f2ad8e3bf40df918f18f15b3d3775aa069
if ! promtool --version 2>/dev/null | grep -q "version $PROM"; then
  P="prometheus-$PROM.linux-amd64"
  curl -fsSLO "https://github.com/prometheus/prometheus/releases/download/v$PROM/$P.tar.gz"
  echo "$PROM_SHA  $P.tar.gz" | sha256sum -c - >/dev/null
  tar -xzf "$P.tar.gz" "$P/promtool" && sudo install -m 0755 "$P/promtool" /usr/local/bin/promtool && rm -rf "$P" "$P.tar.gz"
fi
ok "$(promtool --version | head -1 | cut -d' ' -f1-3)"
if ! amtool --version 2>&1 | grep -q "version $AM"; then
  A="alertmanager-$AM.linux-amd64"
  curl -fsSLO "https://github.com/prometheus/alertmanager/releases/download/v$AM/$A.tar.gz"
  echo "$AM_SHA  $A.tar.gz" | sha256sum -c - >/dev/null
  tar -xzf "$A.tar.gz" "$A/amtool" && sudo install -m 0755 "$A/amtool" /usr/local/bin/amtool && rm -rf "$A" "$A.tar.gz"
fi
ok "$(amtool --version 2>&1 | head -1 | cut -d' ' -f1-3)"
python3 -c 'import yaml' 2>/dev/null || sudo apt-get install -y -qq python3-yaml >/dev/null
ok "python3-yaml"
cd "$R"; mkdir -p observability/rules observability/tests .github/workflows
put() { [ -f "$1" ] && return 0; cat > "$1"; }
put observability/rules/shop-alerts.yaml <<'EOF'
# Alerts for the shop (lab 0805). Symptoms users feel, SLO burn rates, a runbook for every alert.
# SLO: 99.5 % of /api/products requests succeed (error budget 0.5 %). Burn-rate thresholds from the Google SRE workbook.
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: shop-alerts
  namespace: shop
  labels:
    release: kps
spec:
  groups:
    - name: shop.alerts
      rules:
        - alert: ShopApiDown
          expr: sum(up{namespace="shop", job="shop-api"}) == 0 or absent(up{namespace="shop", job="shop-api"})
          for: 2m
          labels:
            severity: critical
            team: shop
          annotations:
            summary: No shop-api pod can be scraped
            description: Prometheus has had no healthy shop-api target for 2 minutes. Customers can't load products.
            runbook_url: https://github.com/OWNER/ob-shop-k8s/blob/main/runbooks/ShopApiDown.md
        - alert: ShopErrorBudgetBurnFast
          expr: shop:sli_errors:ratio_rate5m > (14.4 * 0.005) and shop:sli_errors:ratio_rate1h > (14.4 * 0.005)   # $value = the 5-minute ratio
          for: 2m
          labels:
            severity: critical
            team: shop
          annotations:
            summary: The shop is burning its monthly error budget 14× too fast
            description: '{{ $value | humanizePercentage }} of /api/products requests fail (last 5 minutes). At this rate 2 % of the month''s budget is gone in an hour.'
            runbook_url: https://github.com/OWNER/ob-shop-k8s/blob/main/runbooks/ShopErrorBudgetBurn.md
        - alert: ShopErrorBudgetBurnSlow
          expr: shop:sli_errors:ratio_rate30m > (6 * 0.005) and shop:sli_errors:ratio_rate6h > (6 * 0.005)    # $value = the 30-minute ratio
          for: 15m
          labels:
            severity: warning
            team: shop
          annotations:
            summary: The shop is burning its error budget 6× too fast
            description: '{{ $value | humanizePercentage }} of /api/products requests failed over the last 30 minutes.'
            runbook_url: https://github.com/OWNER/ob-shop-k8s/blob/main/runbooks/ShopErrorBudgetBurn.md
        - alert: ShopLatencyHigh
          expr: shop:http_request_duration_seconds:p95_5m > 0.5
          for: 10m
          labels:
            severity: warning
            team: shop
          annotations:
            summary: Product pages are slow
            description: 95 % of /api/products requests take up to {{ $value | humanizeDuration }} (objective 500 ms).
            runbook_url: https://github.com/OWNER/ob-shop-k8s/blob/main/runbooks/ShopLatencyHigh.md
        - alert: ShopStorefrontProbeFailing
          expr: probe_success{job="probe/shop/shop-storefront"} == 0
          for: 2m
          labels:
            severity: critical
            team: shop
          annotations:
            summary: The storefront check from inside the cluster fails
            description: The blackbox exporter can't load {{ $labels.instance }} for 2 minutes.
            runbook_url: https://github.com/OWNER/ob-shop-k8s/blob/main/runbooks/ShopApiDown.md
EOF
put observability/tests/shop-rules-test.yaml <<'EOF'
# Unit tests for the shop's recording rules and alerts (lab 0805). Run: observability/rules-test.sh
# Series are written as start+increment x count: "0+100x90" means 0, 100, 200 … one value per evaluation interval (1 minute).
rule_files:
  - .gen/shop-slo.rules.yaml
  - .gen/shop-alerts.rules.yaml
evaluation_interval: 1m
tests:
  - name: healthy shop, no alerts
    interval: 1m
    input_series:
      - series: 'up{namespace="shop", job="shop-api", pod="api-1"}'
        values: '1x90'
      - series: 'http_requests_total{namespace="shop", job="shop-api", route="/api/products", status="200"}'
        values: '0+600x90'
      - series: 'http_requests_total{namespace="shop", job="shop-api", route="/api/products", status="500"}'
        values: '0x90'
    alert_rule_test:
      - eval_time: 80m
        alertname: ShopErrorBudgetBurnFast
        exp_alerts: []
      - eval_time: 80m
        alertname: ShopApiDown
        exp_alerts: []
    promql_expr_test:
      - expr: shop:sli_errors:ratio_rate5m
        eval_time: 80m
        exp_samples:
          - labels: 'shop:sli_errors:ratio_rate5m'
            value: 0

  - name: half of the requests fail, the fast burn alert fires
    interval: 1m
    input_series:
      - series: 'up{namespace="shop", job="shop-api", pod="api-1"}'
        values: '1x90'
      - series: 'http_requests_total{namespace="shop", job="shop-api", route="/api/products", status="200"}'
        values: '0+300x90'
      - series: 'http_requests_total{namespace="shop", job="shop-api", route="/api/products", status="500"}'
        values: '0+300x90'
    alert_rule_test:
      - eval_time: 80m
        alertname: ShopErrorBudgetBurnFast
        exp_alerts:
          - exp_labels:
              severity: critical
              team: shop
            exp_annotations:
              summary: The shop is burning its monthly error budget 14× too fast
              description: '50% of /api/products requests fail (last 5 minutes). At this rate 2 % of the month''s budget is gone in an hour.'
              runbook_url: https://github.com/OWNER/ob-shop-k8s/blob/main/runbooks/ShopErrorBudgetBurn.md

  - name: no target can be scraped, ShopApiDown fires after 2 minutes
    interval: 1m
    input_series:
      - series: 'up{namespace="shop", job="shop-api", pod="api-1"}'
        values: '1 1 1 0 0 0 0 0 0 0'
    alert_rule_test:
      - eval_time: 4m
        alertname: ShopApiDown
        exp_alerts: []
      - eval_time: 6m
        alertname: ShopApiDown
        exp_alerts:
          - exp_labels:
              severity: critical
              team: shop
            exp_annotations:
              summary: No shop-api pod can be scraped
              description: Prometheus has had no healthy shop-api target for 2 minutes. Customers can't load products.
              runbook_url: https://github.com/OWNER/ob-shop-k8s/blob/main/runbooks/ShopApiDown.md

  - name: slow requests, the latency alert fires after 10 minutes
    interval: 1m
    input_series:
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/products", le="0.5"}'
        values: '0+10x30'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/products", le="1"}'
        values: '0+100x30'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/products", le="+Inf"}'
        values: '0+100x30'
    alert_rule_test:
      - eval_time: 25m
        alertname: ShopLatencyHigh
        exp_alerts:
          - exp_labels:
              severity: warning
              team: shop
            exp_annotations:
              summary: Product pages are slow
              description: 95 % of /api/products requests take up to 972.2ms (objective 500 ms).
              runbook_url: https://github.com/OWNER/ob-shop-k8s/blob/main/runbooks/ShopLatencyHigh.md

  - name: no 5xx has ever happened, the error ratio is 0 (not empty)
    interval: 1m
    input_series:
      - series: 'http_requests_total{namespace="shop", job="shop-api", route="/api/products", status="200"}'
        values: '0+600x90'
    promql_expr_test:
      - expr: shop:sli_errors:ratio_rate1h
        eval_time: 80m
        exp_samples:
          - labels: 'shop:sli_errors:ratio_rate1h'
            value: 0
EOF
put observability/tests/.gitignore <<'EOF'
.gen/
EOF
put observability/rules-test.sh <<'EOF'
#!/usr/bin/env bash
# rules-test.sh — checks and unit-tests the shop's Prometheus rules (labs 0805, 0815). Needs promtool and python3-yaml.
# PrometheusRule objects wrap ordinary Prometheus rule groups in .spec; this extracts each rules/*.yaml for promtool,
# then runs every tests/*-test.yaml.
set -euo pipefail
cd "$(dirname "$0")"
mkdir -p tests/.gen
for f in rules/*.yaml; do
  n=$(basename "$f" .yaml)
  python3 -c 'import sys, yaml; print(yaml.safe_dump(yaml.safe_load(open(sys.argv[1]))["spec"], sort_keys=False))' "$f" > "tests/.gen/$n.rules.yaml"
done
promtool check rules tests/.gen/*.rules.yaml
promtool test rules tests/*-test.yaml
EOF
put observability/alertmanager-values.yaml <<'EOF'
# Alert routing for the ob-k8s cluster (lab 0805): applied together with kps-values.yaml.
# Slack webhook URLs are secrets: they live only in the Kubernetes Secret "slack-webhook" (keys shop and platform), mounted
# into Alertmanager. Two channels: #shop-oncall for the shop team, #platform-alerts for everything else.
alertmanager:
  alertmanagerSpec:
    secrets:
      - slack-webhook              # mounted at /etc/alertmanager/secrets/slack-webhook/{shop,platform}
  config:
    global:
      resolve_timeout: 5m
    route:
      receiver: "null"             # anything no route claims is dropped: every alert we care about has a route
      group_by: [alertname, namespace]
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 4h
      routes:
        - receiver: "null"
          matchers: ['alertname = "Watchdog"']        # the "is alerting alive?" heartbeat: belongs to a dead man's switch, not Slack
        - receiver: "null"
          matchers: ['alertname = "InfoInhibitor"']
        - receiver: slack-shop
          matchers: ['team = "shop"']
          group_by: [alertname]
          routes:
            - receiver: slack-shop
              matchers: ['severity = "critical"']
              group_wait: 10s
              repeat_interval: 1h
        - receiver: slack-platform
          matchers: ['severity =~ "critical|warning"']
    inhibit_rules:
      - source_matchers: ['alertname = "ShopApiDown"']   # when the API is down, its other alerts are noise
        target_matchers: ['team = "shop"', 'alertname != "ShopApiDown"']
        equal: [team]
    receivers:
      - name: "null"
      - name: slack-shop                                 # #shop-oncall
        slack_configs:
          - api_url_file: /etc/alertmanager/secrets/slack-webhook/shop
            send_resolved: true
            title: '{{ template "ob.slack.title" . }}'
            text: '{{ template "ob.slack.text" . }}'
      - name: slack-platform                             # #platform-alerts
        slack_configs:
          - api_url_file: /etc/alertmanager/secrets/slack-webhook/platform
            send_resolved: true
            title: '[platform] {{ template "ob.slack.title" . }}'
            text: '{{ template "ob.slack.text" . }}'
    templates:
      - /etc/alertmanager/config/*.tmpl
  templateFiles:
    ob-slack.tmpl: |-
      {{ define "ob.slack.title" }}{{ if eq .Status "firing" }}🔥{{ else }}✅{{ end }} {{ .CommonLabels.alertname }} ({{ .CommonLabels.severity }}) · {{ .Alerts.Firing | len }} firing{{ end }}
      {{ define "ob.slack.text" }}{{ range .Alerts }}*{{ .Annotations.summary }}*
      {{ .Annotations.description }}
      Runbook: {{ .Annotations.runbook_url }}
      {{ end }}{{ end }}
EOF
put observability/am-test.sh <<'EOF'
#!/usr/bin/env bash
# am-test.sh — checks the Alertmanager config in alertmanager-values.yaml and tests where alerts are routed (lab 0805).
# Needs amtool and python3-yaml. A routing mistake fails here, before it fails at 3 a.m.
set -euo pipefail
cd "$(dirname "$0")"
mkdir -p tests/.gen
python3 - <<'PY'
import yaml
v = yaml.safe_load(open("alertmanager-values.yaml"))["alertmanager"]
cfg = v["config"]
cfg["templates"] = ["tests/.gen/*.tmpl"]
for name, body in v.get("templateFiles", {}).items():
    open(f"tests/.gen/{name}", "w").write(body)
yaml.safe_dump(cfg, open("tests/.gen/alertmanager.yml", "w"), sort_keys=False)
PY
C=tests/.gen/alertmanager.yml
amtool check-config "$C"
route() { want=$1; shift; got=$(amtool config routes test --config.file="$C" "$@" 2>/dev/null); \
  if [ "$got" = "$want" ]; then echo "✔ $* → $got"; else echo "✖ $* → $got (expected $want)"; return 1; fi; }
route slack-shop     alertname=ShopApiDown team=shop severity=critical
route slack-shop     alertname=ShopLatencyHigh team=shop severity=warning
route slack-platform alertname=KubePodCrashLooping namespace=kube-system severity=warning
route null           alertname=Watchdog severity=none
echo "✔ all routes as expected"
EOF
put .github/workflows/observability.yml <<'EOF'
name: observability
# Tests alert rules (promtool) and alert routing (amtool) on every change to observability/ (lab 0805).
# A wrong matcher or a broken rule fails the pull request instead of silencing the pager.
on:
  pull_request:
    paths: ["observability/**", ".github/workflows/observability.yml"]
  push:
    branches: [main]
    paths: ["observability/**", ".github/workflows/observability.yml"]
  workflow_dispatch:
permissions:
  contents: read
jobs:
  rules-and-routes:
    runs-on: ubuntu-24.04
    env:
      PROM_VERSION: "3.17.0"
      PROM_SHA256: "9a73a05033c76ccec9dba2285eabdd897d347186908fa79417356f915fdb9427"
      AM_VERSION: "0.35.1"
      AM_SHA256: "626bb9ae4486e14044705a6d6a0394f2ad8e3bf40df918f18f15b3d3775aa069"
    steps:
      - uses: actions/checkout@v6
      - name: Install promtool and amtool (pinned, checksum-verified)
        run: |
          P="prometheus-${PROM_VERSION}.linux-amd64"; A="alertmanager-${AM_VERSION}.linux-amd64"
          curl -fsSLO "https://github.com/prometheus/prometheus/releases/download/v${PROM_VERSION}/${P}.tar.gz"
          curl -fsSLO "https://github.com/prometheus/alertmanager/releases/download/v${AM_VERSION}/${A}.tar.gz"
          echo "${PROM_SHA256}  ${P}.tar.gz" | sha256sum -c -
          echo "${AM_SHA256}  ${A}.tar.gz" | sha256sum -c -
          tar -xzf "${P}.tar.gz" "${P}/promtool" && tar -xzf "${A}.tar.gz" "${A}/amtool"
          sudo install -m 0755 "${P}/promtool" "${A}/amtool" /usr/local/bin/
          sudo apt-get install -y -qq python3-yaml >/dev/null
          promtool --version | head -1; amtool --version 2>&1 | head -1
      - name: Unit-test the alert rules
        run: observability/rules-test.sh
      - name: Test the Alertmanager routes
        run: observability/am-test.sh
EOF
chmod +x observability/rules-test.sh observability/am-test.sh
sed -i "s#github.com/OWNER/#github.com/$GHUSER/#" observability/rules/shop-alerts.yaml observability/tests/shop-rules-test.yaml
ok "alert rules, tests, routing values, scripts and the CI workflow in ob-shop-k8s"
echo "READY — next: Step 1"
START_SH
mv ~/codekerdos/labs/0805/start-lab.sh.tmp ~/codekerdos/labs/0805/start-lab.sh && chmod +x ~/codekerdos/labs/0805/start-lab.sh && ~/codekerdos/labs/0805/start-lab.sh
```

</details>

✅ **Checkpoint:** `promtool, version 3.17.0`, `amtool, version 0.35.1`, `python3-yaml`, the files line, `READY`.

---

### ⭐ Step 1 — Slack: a Workspace, Two Channels, Two Webhooks

Do this in the browser:

1. Create a free workspace at https://slack.com/get-started#/createnew (name it `orbit-<your name>`), or use one you own.
2. Create two channels: `#shop-oncall` and `#platform-alerts`.
3. Open https://api.slack.com/apps → **Create New App** → **From scratch** → name `Orbit Alerts`, pick your workspace →
   **Create App**.
4. In the app: **Incoming Webhooks** → switch **Activate Incoming Webhooks** on → **Add New Webhook** → choose `#shop-oncall` →
   **Allow**. Copy the URL (it starts with `https://hooks.slack.com/services/`).
5. **Add New Webhook** again for `#platform-alerts`, and copy that URL too.

> 🔐 **A webhook URL is a password.** Anyone who has it can post into your channel, as your app. Never paste it into a file in Git, a
> chat, a screenshot or an AI tool. If one leaks: the app's **Incoming Webhooks** page → remove that webhook, then create a new one.

Paste the URLs at the hidden prompts (nothing is echoed, nothing goes into your history), test them, then store them in a Secret:

```bash
read -rsp "Webhook URL for #shop-oncall: " SHOP_HOOK; echo
read -rsp "Webhook URL for #platform-alerts: " PLATFORM_HOOK; echo
case "$SHOP_HOOK$PLATFORM_HOOK" in https://hooks.slack.com/services/*https://hooks.slack.com/services/*) echo "✔ both look like webhooks";; *) echo "✖ paste the full URLs";; esac
curl -fsS -X POST -H 'Content-type: application/json' --data '{"text":"Lab 0805: test message for the shop team"}' "$SHOP_HOOK"; echo
curl -fsS -X POST -H 'Content-type: application/json' --data '{"text":"Lab 0805: test message for the platform team"}' "$PLATFORM_HOOK"; echo
kubectl create secret generic slack-webhook -n monitoring --from-literal=shop="$SHOP_HOOK" --from-literal=platform="$PLATFORM_HOOK" \
  --dry-run=client -o yaml | kubectl apply -f -
unset SHOP_HOOK PLATFORM_HOOK
kubectl get secret slack-webhook -n monitoring -o jsonpath='{.data}' | python3 -c 'import json, sys; print(sorted(json.load(sys.stdin)))'
```

✅ **Checkpoint:** `✔ both look like webhooks`; each `curl` prints `ok` and the message appears in its channel; the Secret has
`['platform', 'shop']`.

---

### ⭐ Step 2 — Alert Rules, Tested Before They Ship

```bash
source ~/codekerdos/labs/p8-env.sh
less observability/rules/shop-alerts.yaml
less observability/tests/shop-rules-test.yaml
observability/rules-test.sh
```

| Alert | Fires when | Severity | Why this one |
|---|---|---|---|
| `ShopApiDown` | No api pod can be scraped for 2 min (or the series vanished: `absent()`) | critical | Nothing else can measure while it's down |
| `ShopErrorBudgetBurnFast` | Error ratio > 7.2 % (14.4 × 0.5 %) over **1 h and** 5 m, for 2 m | critical | 2 % of the month's budget per hour: page now |
| `ShopErrorBudgetBurnSlow` | Error ratio > 3 % (6 × 0.5 %) over **6 h and** 30 m, for 15 m | warning | A slow leak: fix today |
| `ShopLatencyHigh` | p95 > 500 ms for 10 min | warning | Slow is the new down |
| `ShopStorefrontProbeFailing` | The blackbox check fails for 2 min | critical | What customers see, measured from outside the app |

| In the test file | Means |
|---|---|
| `values: '0+600x90'` | A counter starting at 0, +600 each minute, 90 times: 10 requests per second |
| `alert_rule_test` with `exp_alerts: []` | "At minute 80, this alert must **not** fire" |
| `exp_labels`, `exp_annotations` | The exact labels and text the on-call engineer will read |
| `promql_expr_test` | Checks a recording rule's value |

Now break a rule on purpose to see a test catch it, then put it back:

```bash
source ~/codekerdos/labs/p8-env.sh
cp observability/rules/shop-alerts.yaml /tmp/shop-alerts.good
sed -i 's/ratio_rate5m > (14.4 \* 0.005)/ratio_rate5m > (150 * 0.005)/' observability/rules/shop-alerts.yaml
observability/rules-test.sh 2>&1 | grep -E 'FAILED|alertname' | head -4
cp /tmp/shop-alerts.good observability/rules/shop-alerts.yaml
observability/rules-test.sh | grep SUCCESS | tail -1
kubectl apply -f observability/rules/shop-alerts.yaml
```

✅ **Checkpoint:** the first run ends `SUCCESS`; the broken rule (threshold 75 % instead of 7.2 %) makes the test print `FAILED` for
`ShopErrorBudgetBurnFast` (50 % errors no longer exceed it); after restoring, `SUCCESS` again. In Prometheus (`obs-ui.sh start`, then
http://localhost:9090/alerts) group `shop.alerts` lists five alerts, all **Inactive**.

---

### ⭐ Step 3 — Routing, Tested, Then Deployed

```bash
source ~/codekerdos/labs/p8-env.sh
less observability/alertmanager-values.yaml
observability/am-test.sh
```

| Setting | Effect |
|---|---|
| Root `receiver: "null"` | Anything no route claims is dropped, on purpose: every alert we want has a route |
| `Watchdog` → `null` | The "alerting works" heartbeat; in production it feeds a dead man's switch service |
| `team = "shop"` → `slack-shop`, grouped by `alertname` | Matchers are **exact and case-sensitive** |
| Critical sub-route: `group_wait: 10s`, `repeat_interval: 1h` | Critical alerts leave faster and repeat more often |
| `severity =~ "critical\|warning"` → `slack-platform` | Everyone else's important alerts (kube-prometheus-stack's rules carry no `team`) |
| `inhibit_rules`: `ShopApiDown` mutes the shop's other alerts | When the API is down, "error budget burning" and "probe failing" add nothing |
| `api_url_file: /etc/alertmanager/secrets/slack-webhook/shop` | The URL is read from the mounted Secret: the values file holds no secret |
| `templateFiles` → `ob.slack.title`, `ob.slack.text` | Status emoji, alert name, severity, count; each alert's summary, description and runbook link |

Deploy it as part of the stack, with **both** values files, and look at the live configuration:

```bash
source ~/codekerdos/labs/p8-env.sh
helm upgrade kps prometheus-community/kube-prometheus-stack --version 96.9.5 -n monitoring \
  -f observability/kps-values.yaml -f observability/alertmanager-values.yaml --wait --timeout 10m
sleep 30
~/codekerdos/labs/obs-ui.sh start
amtool config routes --alertmanager.url=http://localhost:9093
kubectl exec -n monitoring alertmanager-kps-alertmanager-0 -c alertmanager -- ls /etc/alertmanager/secrets/slack-webhook
git add observability .github/workflows/observability.yml
git commit -qm "OB-8051: shop alerts, Slack routing, rule and route tests in CI" && git push -q
sleep 10; gh run watch "$(gh run list --workflow observability.yml --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status
```

✅ **Checkpoint:** am-test prints four `✔` lines and `✔ all routes as expected`; the routes tree shows `null`, `slack-shop` (with
its critical child) and `slack-platform`; the Secret's mount shows `platform` and `shop`; the `observability` workflow ends `✓`.

---

### ⭐ Step 4 — Fire Test Alerts by Hand

`amtool alert add` posts an alert straight to Alertmanager, so you can test the Slack side without breaking anything:

```bash
amtool alert add --alertmanager.url=http://localhost:9093 alertname=LabTestShop team=shop severity=critical namespace=shop \
  --annotation=summary="Test alert for the shop team (lab 0805)" --annotation=description="Sent with amtool; ignore." \
  --annotation=runbook_url="https://github.com/$GHUSER/ob-shop-k8s"
amtool alert add --alertmanager.url=http://localhost:9093 alertname=LabTestPlatform severity=warning namespace=kube-system \
  --annotation=summary="Test alert for the platform team (lab 0805)" --annotation=description="Sent with amtool; ignore."
amtool alert query --alertmanager.url=http://localhost:9093
```

✅ **Checkpoint:** within about 10 s, `#shop-oncall` gets `🔥 LabTestShop (critical) · 1 firing` with the summary, description and
runbook link; within about 30 s, `#platform-alerts` gets `[platform] 🔥 LabTestPlatform (warning) · 1 firing`. After about 5
minutes (they're never re-sent, so `resolve_timeout` ends them) both channels get a `✅` resolved message.

---

### ⭐ Step 5 — A Real Alert, End to End

Break the product list completely (as a bad deploy would) and watch the alert's life cycle:

```bash
kubectl create configmap shop-chaos -n shop --from-literal=FAULT_PERCENT=100 --dry-run=client -o yaml | kubectl apply -f -
date +%H:%M:%S
```

While you wait (about 7 minutes), keep the Prometheus **Alerts** page open and answer in a file:

```bash
cat > ~/codekerdos/labs/0805/alert-timeline.md <<'EOF'
# ShopErrorBudgetBurnFast timeline (lab 0805)
Fault on at:                 <hh:mm:ss>
Alert pending at:            <hh:mm:ss>
Alert firing at:             <hh:mm:ss>
Slack message in #shop-oncall at: <hh:mm:ss>
Other alerts that fired, and where they went: <answer>
Why did it take minutes and not seconds? <answer>
EOF
vim ~/codekerdos/labs/0805/alert-timeline.md
```

Meanwhile, practise a **silence** (in production: before planned work, or for a known issue someone already owns):

```bash
amtool silence add --alertmanager.url=http://localhost:9093 alertname=ShopLatencyHigh --duration=2h \
  --author="$GHUSER" --comment="OB-8052: load test this afternoon, latency alerts expected"
amtool silence query --alertmanager.url=http://localhost:9093
```

When `ShopErrorBudgetBurnFast` has reached Slack, end the fault and watch it resolve:

```bash
kubectl delete configmap shop-chaos -n shop
amtool silence expire --alertmanager.url=http://localhost:9093 $(amtool silence query --alertmanager.url=http://localhost:9093 -q alertname=ShopLatencyHigh)
```

✅ **Checkpoint:** the alert goes **Pending** a few minutes after the fault (the 1-hour ratio must pass 7.2 %), **Firing** 2 minutes
later; `#shop-oncall` gets `🔥 ShopErrorBudgetBurnFast (critical)` with "100% of /api/products requests fail". Within about 2
minutes after deleting the ConfigMap it's inactive in Prometheus, and the `✅` resolved message follows (on the next group
interval, up to 5 minutes).

<details>
<summary>✅ <b>Click to view</b> — answer: what the last two lines of <code>alert-timeline.md</code> should say</summary>

```text
Other alerts that fired, and where they went: none page; ShopStorefrontProbeFailing would also fire if the probe's /api/products check failed 2 minutes in a row - it did, and went to #shop-oncall as a separate group (group_by alertname). Nothing went to #platform-alerts: every shop alert has team=shop.
Why did it take minutes and not seconds? The fast-burn alert needs the 1-hour error ratio above 7.2 % (about 4-5 minutes of 100 % errors after a clean hour), then the condition must hold for 2 minutes (for: 2m), plus rule evaluation (30 s) and group_wait (10 s for critical). That delay is deliberate: a 30-second blip spends almost no budget and wakes nobody.
```

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 6 — The Same in Grafana Alerting  ·  *stretch*

Grafana has its own alerting (rules on any data source, contact points, notification policies). Many teams on VMs use it instead of
Alertmanager. Try it once to compare:

1. Grafana → **Alerting → Contact points → + Add contact point**: name `slack-shop-grafana`, integration **Slack**, **Webhook URL**:
   paste your `#shop-oncall` URL → **Test** → **Save**.
2. **Alerting → Alert rules → + New alert rule**: name `Grafana: shop error ratio`, query
   `shop:sli_errors:ratio_rate5m`, condition **IS ABOVE** `0.02`, folder `Orbit Bazaar`, evaluation group `shop` every `1m`, pending
   period `2m`, contact point `slack-shop-grafana` → **Save rule and exit**.
3. Trigger it with `FAULT_PERCENT=5` for 5 minutes (as in Step 5), then delete the ConfigMap.

| | Prometheus + Alertmanager | Grafana Alerting |
|---|---|---|
| Rules live in | `PrometheusRule` objects in Git, unit-tested | Grafana's database (exportable, provisionable as code) |
| Survives Grafana being rebuilt | Yes | Only if provisioned; here Grafana has no disk, so **it's gone after a restart** |
| Data sources | Prometheus | Any: Prometheus, Elasticsearch, CloudWatch, SQL… |
| Where the webhook lives | A Kubernetes Secret | Grafana's database |

✅ **Checkpoint:** **Test** posts a test message; the rule goes Normal → Pending → Firing; `#shop-oncall` gets Grafana's message.
Delete the rule and the contact point afterwards so you have one alerting system, not two.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The Shop Team Never Got Paged"  ·  ~12 min

> 🎫 **Incident OB-8053 · from Asha:** "Last night the API was down for 20 minutes. Nothing in #shop-oncall. The platform team saw
> `[platform] ShopApiDown` in their channel and pinged us an hour later." **Ravi:** "I only tidied the matchers yesterday. Capital
> letters for team names look nicer."

Create the problem (Ravi's change, deployed):

```bash
source ~/codekerdos/labs/p8-env.sh
sed -i '0,/team = "shop"/s//team = "Shop"/' observability/alertmanager-values.yaml
git commit -qam "Ravi: tidy matchers" && git push -q
helm upgrade kps prometheus-community/kube-prometheus-stack --version 96.9.5 -n monitoring \
  -f observability/kps-values.yaml -f observability/alertmanager-values.yaml --wait --timeout 10m
sleep 30
amtool alert add --alertmanager.url=http://localhost:9093 alertname=LabTestShopRouting team=shop severity=critical namespace=shop \
  --annotation=summary="Routing test after Ravi's change"
```

Investigate:

```bash
source ~/codekerdos/labs/p8-env.sh
amtool config routes test --alertmanager.url=http://localhost:9093 alertname=ShopApiDown team=shop severity=critical
amtool config routes test --alertmanager.url=http://localhost:9093 --verify.receivers=slack-shop alertname=ShopApiDown team=shop severity=critical
observability/am-test.sh
gh run list --workflow observability.yml --limit 2
```

1. Where did the test alert go, and why?
2. Which safety nets caught it, and which one should have stopped it before deployment?
3. Fix it, deploy, and prove the shop's alerts reach `#shop-oncall` again.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. To `#platform-alerts` (with the `[platform]` prefix). Matchers are **case-sensitive**: `team = "Shop"` doesn't match the label
   `team="shop"` that every shop alert carries, so the routing tree falls through to the next route, `severity =~ "critical|warning"`
   → `slack-platform`. `routes test` prints `slack-platform`; with `--verify.receivers=slack-shop` it fails.
2. `am-test.sh` fails (`✖ … → slack-platform (expected slack-shop)`), and so did the `observability` workflow on Ravi's push (a red
   ✗ in `gh run list`). But he pushed straight to `main` and deployed by hand without looking. The workflow should run on a **pull
   request**, with branch protection requiring it to pass before merge, and deployment should only happen from a green `main`.
3. Revert the matcher, test, deploy, commit:

```bash
source ~/codekerdos/labs/p8-env.sh
sed -i 's/team = "Shop"/team = "shop"/' observability/alertmanager-values.yaml
observability/am-test.sh | tail -1
helm upgrade kps prometheus-community/kube-prometheus-stack --version 96.9.5 -n monitoring \
  -f observability/kps-values.yaml -f observability/alertmanager-values.yaml --wait --timeout 10m
sleep 30
amtool config routes test --alertmanager.url=http://localhost:9093 alertname=ShopApiDown team=shop severity=critical
amtool alert add --alertmanager.url=http://localhost:9093 alertname=LabTestShopRouting2 team=shop severity=critical namespace=shop \
  --annotation=summary="Routing test after the fix"
git commit -qam "OB-8053: matchers are case-sensitive: team=shop routes to #shop-oncall again" && git push -q
sleep 10; gh run watch "$(gh run list --workflow observability.yml --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status
```

   `✔ all routes as expected`; the live route test prints `slack-shop`; `LabTestShopRouting2` arrives in `#shop-oncall`; the
   workflow is green.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0805/incident.md <<'EOF'
Symptom: <what happened to the shop's alerts>
Cause:   <why>
Fix:     <the change, the proof, and what would have prevented it>
EOF
vim ~/codekerdos/labs/0805/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0805/incident.md <<'EOF'
Symptom: shop alerts (ShopApiDown, the test alert) went to #platform-alerts with the [platform] prefix; #shop-oncall got nothing
Cause:   Ravi changed the route matcher to team = "Shop"; Alertmanager matchers are case-sensitive, the alerts carry team="shop", so they fell through to the severity route (slack-platform)
Fix:     matcher back to team = "shop", am-test.sh and the live routes test say slack-shop, test alert arrived in #shop-oncall, observability workflow green; prevention: run the workflow on pull requests and require it before merging and deploying
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0805/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Critical alerts go to a **paging** tool (PagerDuty, Opsgenie, incident.io, Grafana OnCall) with schedules and escalation; Slack is
  for awareness, not for waking people.
- `Watchdog` goes to a **dead man's switch** (e.g. Healthchecks.io, PagerDuty's heartbeat): silence from it means alerting is broken.
- Alertmanager runs as a cluster of 3 replicas; notifications are de-duplicated between them.
- Alert quality is reviewed: count pages per week, delete or fix alerts that nobody acted on.
- Rules and routes go through pull requests with `promtool`/`amtool` checks and branch protection.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0805
cat > ~/codekerdos/labs/0805/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0805 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0805/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0805; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
am() { k get --raw "/api/v1/namespaces/monitoring/services/kps-alertmanager:http-web/proxy/api/v2/$1" 2>/dev/null; }
c_tools()   { promtool --version 2>/dev/null | grep -q 'version 3.17.0' && amtool --version 2>&1 | grep -q 'version 0.35.1'; }
c_secret()  { [ "$(k get secret slack-webhook -n monitoring -o jsonpath='{.data}' | pj 'sorted(d)')" = "['platform', 'shop']" ] \
              && ! git -C "$REPO" log -p --all 2>/dev/null | grep -q 'hooks.slack.com/services/T'; }
c_rules()   { [ "$(k get prometheusrule shop-alerts -n shop -o jsonpath='{.metadata.labels.release}')" = kps ] \
              && ! k get prometheusrule shop-alerts -n shop -o yaml | grep -q 'github.com/OWNER/' \
              && [ "$(k get --raw /api/v1/namespaces/monitoring/services/kps-prometheus:http-web/proxy/api/v1/rules?type=alert | pj 'sum(1 for g in d["data"]["groups"] if g["name"] == "shop.alerts" for r in g["rules"])')" -eq 5 ]; }
c_tests()   { (cd "$REPO" && observability/rules-test.sh >/dev/null 2>&1); }
c_routes()  { am status | pj 'd["config"]["original"]' > "$DIR/.live-am.yml" && grep -q 'api_url_file: /etc/alertmanager/secrets/slack-webhook/shop' "$DIR/.live-am.yml" \
              && [ "$(amtool config routes test --config.file="$DIR/.live-am.yml" alertname=ShopApiDown team=shop severity=critical 2>/dev/null)" = slack-shop ] \
              && [ "$(amtool config routes test --config.file="$DIR/.live-am.yml" alertname=KubePodCrashLooping severity=warning 2>/dev/null)" = slack-platform ] \
              && [ "$(amtool config routes test --config.file="$DIR/.live-am.yml" alertname=Watchdog severity=none 2>/dev/null)" = null ]; }
c_slack()   { [ "$(pv 'sum(alertmanager_notifications_total{integration="slack"})' | cut -d. -f1)" -ge 3 ] \
              && [ "$(pv 'sum(alertmanager_notifications_total{integration="slack"}) - sum(alertmanager_notifications_failed_total{integration="slack"})' | cut -d. -f1)" -ge 3 ]; }
c_fired()   { [ "$(pv 'max_over_time(ALERTS{alertname="ShopErrorBudgetBurnFast", alertstate="firing"}[24h])')" = 1 ] && ! k get configmap shop-chaos -n shop >/dev/null 2>&1; }
c_timeline(){ filled "$DIR/alert-timeline.md" && [ "$(grep -cE '[0-2][0-9]:[0-5][0-9]:[0-5][0-9]' "$DIR/alert-timeline.md")" -ge 4 ]; }
c_silence() { am silences | pj 'sum(1 for s in d if s["comment"].startswith("OB-8052"))' | grep -qv '^0$'; }
c_ci()      { [ "$(g "repos/$GHUSER/ob-shop-k8s/actions/workflows/observability.yml/runs?branch=main&per_page=1" --jq '.workflow_runs[0].conclusion')" = success ]; }
c_fixed()   { grep -q "matchers: \['team = \"shop\"'\]" "$REPO/observability/alertmanager-values.yaml" && (cd "$REPO" && observability/am-test.sh >/dev/null 2>&1) \
              && [ -z "$(git -C "$REPO" status --porcelain observability)" ]; }
c_incident(){ incident "$DIR/incident.md"; }
c_grafana() { "$LABS/grafana-api.sh" /api/v1/provisioning/contact-points 2>/dev/null | grep -q '"type": *"slack"' \
              || "$LABS/grafana-api.sh" /api/v1/provisioning/contact-points 2>/dev/null | grep -q '"type":"slack"'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "promtool 3.17.0 and amtool 0.35.1"                     "Step 0" c_tools
check 10 core    "Secret slack-webhook (shop, platform); no URL in Git"  "Step 1" c_secret
check 10 core    "Five shop alerts loaded, runbook links filled in"      "Step 2: kubectl apply" c_rules
check 5  core    "Rule unit tests pass"                                  "Step 2: observability/rules-test.sh" c_tests
check 15 core    "Live Alertmanager routes: shop, platform, null"        "Step 3: helm upgrade with both values files" c_routes
check 10 core    "3+ Slack notifications delivered"                      "Steps 4 and 5" c_slack
check 10 core    "ShopErrorBudgetBurnFast fired; fault removed"          "Step 5" c_fired
check 5  core    "alert-timeline.md filled in"                           "Step 5" c_timeline
check 5  core    "Silence OB-8052 created"                               "Step 5" c_silence
check 5  core    "observability workflow green on main"                  "Step 3 / Fix-it" c_ci
check 5  core    "Matcher fixed, routes test clean, committed"           "Fix-it, question 3" c_fixed
check 15 core    "incident.md has Symptom, Cause and Fix"                "Fix-it: fill in all three lines" c_incident
check 5  stretch "Grafana Slack contact point"                           "Step 6 (delete it afterwards: the check reads it before)" c_grafana
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0805/verify.sh.tmp ~/codekerdos/labs/0805/verify.sh && chmod +x ~/codekerdos/labs/0805/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0805/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0805/verify.sh
```

| Check | Points |
|---|---|
| Tools, Secret, rules and their tests | 30 |
| Live routing and Slack delivery | 25 |
| The real alert, timeline and silence | 20 |
| CI, Fix-it and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0805/verify-result.txt`
2. `alert-timeline.md` and `incident.md` from `~/codekerdos/labs/0805`
3. A screenshot of `#shop-oncall` showing the `ShopErrorBudgetBurnFast` firing and resolved messages (crop out anything else in
   your workspace)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `curl` to the webhook: `invalid_token` or 404 | URL cut off when pasting, or the webhook was removed | Copy it again from the app's **Incoming Webhooks** page |
| Alertmanager pod `CrashLoopBackOff` after the upgrade | Config error (bad YAML, a template that doesn't parse) | `kubectl logs -n monitoring alertmanager-kps-alertmanager-0 -c alertmanager`; run `am-test.sh` first, always |
| Alerts fire but Slack stays quiet | Secret missing or key names wrong | `kubectl exec … -- ls /etc/alertmanager/secrets/slack-webhook` must list `platform` and `shop`; `alertmanager_notifications_failed_total` rises |
| `promtool`: `could not find rule file` | Ran it outside `observability/` | Use the script: `observability/rules-test.sh` |
| `amtool …: connection refused` | Port-forward not running | `~/codekerdos/labs/obs-ui.sh start` |
| The fast-burn alert never fires | Fault not active, or traffic stopped | `promq.sh 'shop_fault_percent'` must be 100; `kubectl get deploy customers -n loadgen` |
| Workflow: `sha256sum: WARNING: 1 computed checksum did NOT match` | Download corrupted | Re-run the job; never remove the check |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep the rules, routing and Secret: the game day in the next lab uses them.

```bash
kubectl delete configmap shop-chaos -n shop --ignore-not-found
~/codekerdos/labs/obs-ui.sh stop
rm -f ~/codekerdos/labs/0805/start-lab.sh ~/codekerdos/labs/0805/.live-am.yml /tmp/shop-alerts.good
~/codekerdos/labs/k8s-pause.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Alert on symptoms and SLO burn rate; every alert has a severity, an owner and a runbook.
- Test rules with `promtool test rules` and routes with `amtool config routes test`, locally and in CI.
- Alertmanager routes by **exact, case-sensitive** label matchers; groups, inhibits and silences keep alerts few.
- Webhook URLs are secrets: a Kubernetes Secret mounted as `api_url_file`, never in values or Git.
- Delays are designed: `for:`, burn-rate windows and `group_wait` trade seconds of speed for far fewer false pages.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- `AlertmanagerConfig` objects (per-namespace routing owned by app teams)
- Paging tools, on-call schedules and escalation policies
- Alertmanager high availability and the dead man's switch service

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) · [Unit testing rules](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/) · [Alerting best practices](https://prometheus.io/docs/practices/alerting/)
- [Alertmanager configuration](https://prometheus.io/docs/alerting/latest/configuration/) · [Notification templates](https://prometheus.io/docs/alerting/latest/notifications/) · [amtool](https://github.com/prometheus/alertmanager#amtool)
- [Slack: sending messages using incoming webhooks](https://api.slack.com/messaging/webhooks) · [Grafana Alerting](https://grafana.com/docs/grafana/latest/alerting/)
- [Google SRE workbook: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0806 — Game Day: Break It, Get Paged, Write the Postmortem](0806-game-day.md)
