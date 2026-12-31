# 0815 — AI Insight: AI for Observability and Security, Proved by Tools

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 8 · Monitoring, Logging & Security | 53 · AI Insight and Mini Project 7 | ⭐ Core 50 min · 🚀 Stretch 10 min | 🟢 Nothing extra; any AI chat tool (optional: sample answers are provided) | An AI assistant with guardrails, promtool, amtool, Elasticsearch field caps, Kibana, a runbook linter |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

AI assistants are good at the boilerplate of observability: PromQL, alert rules, Alertmanager routes, KQL, runbooks. They're also
confidently wrong in very specific ways: they invent metric names and labels that "usually" exist, put routes in the wrong order,
use fields from someone else's logs, and suggest the fastest fix, which can be the most destructive. The rule for this whole lab:

> **AI writes, tools prove.** Nothing an assistant produced ships until a tool, not a feeling, has shown it's correct, and nothing
> secret or identifying goes into the prompt.

| AI drafts | Typical mistake | The proof |
|---|---|---|
| A PromQL alert | A `quantile` label on a histogram; no `sum by (le)` | `promtool test rules` with your series; the query on the real Prometheus returns data |
| An Alertmanager route | Added at the end, after a catch-all: never reached | `amtool config routes test` cases written **before** the change |
| A KQL query | A field that doesn't exist (`shop.duration_ms`); SQL-style pipes | Elasticsearch `_field_caps`; the count matches a DSL query |
| A runbook | "Delete the index" as step one | A linter that refuses unmarked destructive commands, in CI |
| CVE triage | A CVE ID or fixed version that isn't in your scan | Every claim checked against Trivy's JSON |

```text
 ai-context.sh ──► context.md (schema only: metric names, types, labels, fields, routes) ──► ai-safe.sh ✔ ──► AI assistant
                                                                                                             │ draft
                       promtool test · amtool routes test · _field_caps · runbook-lint · trivy JSON ◄────────┘
                                  │ pass                                         │ fail
                                  ▼                                              ▼
                            commit + ai-log.md (prompt, proof, verdict)     fix it yourself, or ask again with the error
```

![AI writes, tools prove: ai-context.sh exports only the schema of the observability data (metric names and types, label names, recording rules, log fields, alert routes) into context.md, ai-safe.sh refuses any file with account IDs, IP addresses, ARNs, emails, webhooks or tokens, the assistant drafts a rule, route, query or runbook, and each draft must pass a tool before it is committed: promtool unit tests, amtool route tests, Elasticsearch field caps, the runbook linter in CI, or the Trivy scan JSON; every attempt is recorded in ai-log.md with its verdict](images/0815-ai-proved.svg)

### Your scenario

> 🎫 **Ticket OB-8111 · from Meera:** "The team uses AI to write alerts and runbooks now. Fine, but last week an AI runbook almost
> deleted our logs. Set the rules: what we may share with an AI, and how every AI-written artefact gets proven before it merges."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Give an AI assistant the **schema** of your data instead of the data, and check a prompt is safe to share
- Prove an AI-written alert with unit tests and a live query; spot hallucinated labels
- Test-drive an AI-written Alertmanager route with `amtool`
- Verify an AI-written KQL query against the real field list
- Stop destructive AI runbook steps with a linter in CI
- Keep an audit trail of AI use: prompt, proof, verdict

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Labs 0802–0808 | Prometheus, Alertmanager (Slack), Elasticsearch and Kibana running; `promtool`, `amtool` installed (0805) |
| The program's [AI guidelines](../../ai-guidelines.md) | What never goes into an online AI tool |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

The block writes the two guard scripts and the runbook linter into your repository, and the sample AI answers (what an assistant
actually answered to these prompts, used when you have no AI tool, and to compare with yours).

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

````bash
mkdir -p ~/codekerdos/labs/0815
cat > ~/codekerdos/labs/0815/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0815 — Start here. Writes ai/ai-context.sh, ai/ai-safe.sh and observability/runbook-lint.sh into ob-shop-k8s, the sample AI
# answers into ~/codekerdos/labs/0815/samples, and an empty ai-log.md. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0815"; mkdir -p "$W/samples" && cd "$W"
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
command -v promtool >/dev/null && command -v amtool >/dev/null || { echo "  ✖ promtool/amtool missing → lab 0805, Step 0"; exit 1; }
[ -x "$HOME/codekerdos/labs/es.sh" ] || { echo "  ✖ es.sh missing → lab 0807, Step 0"; exit 1; }
ok "promtool, amtool, es.sh"
mkdir -p "$R/ai"
cat > "$R/ai/ai-context.sh" <<'EOF'
#!/usr/bin/env bash
# ai-context.sh [file] — writes the SCHEMA of our observability data for an AI assistant (lab 0815): metric names, types and
# labels, recording rules, log fields, alert receivers. Never the data itself, never URLs, IPs, account IDs or secrets.
# An assistant that sees the real names stops inventing them.
set -euo pipefail
OUT=${1:-context.md}
P="/api/v1/namespaces/monitoring/services/kps-prometheus:http-web/proxy/api/v1"
enc() { python3 -c 'import sys, urllib.parse; print(urllib.parse.quote(sys.argv[1], safe=""))' "$1"; }
{
  echo "# Observability context for ob-shop (schema only, generated $(date -u +%F))"
  echo
  echo "## Prometheus: the shop API's metrics (name, type, help)"
  kubectl get --raw "$P/metadata" | python3 -c '
import json, sys
d = json.load(sys.stdin)["data"]
for n in sorted(d):
    if n.startswith(("http_request", "shop_")):
        print("- %s (%s): %s" % (n, d[n][0]["type"], d[n][0]["help"]))'
  echo
  echo "## Labels on http_requests_total and http_request_duration_seconds_bucket"
  kubectl get --raw "$P/labels?match%5B%5D=$(enc 'http_request_duration_seconds_bucket{namespace="shop"}')" | python3 -c 'import json, sys; print("- " + ", ".join(json.load(sys.stdin)["data"]))'
  printf -- '- route values: '; kubectl get --raw "$P/label/route/values?match%5B%5D=$(enc 'http_requests_total{namespace="shop"}')" | python3 -c 'import json, sys; print(", ".join(json.load(sys.stdin)["data"]))'
  echo "- scrape: job=\"shop-api\", namespace=\"shop\", every 15 s; histogram buckets (le) 0.005 … 5 seconds"
  echo
  echo "## Recording rules already available"
  kubectl get --raw "$P/rules?type=record" | python3 -c '
import json, sys
for g in json.load(sys.stdin)["data"]["groups"]:
    for r in g["rules"]:
        if r["name"].startswith("shop:"):
            print("- %s = %s" % (r["name"], " ".join(r["query"].split())))'
  echo
  echo "## Elasticsearch / Kibana: log fields (data view \"Cluster logs\" on filebeat-*)"
  "$HOME/codekerdos/labs/es.sh" GET '/filebeat-*/_field_caps?fields=shop.*,kubernetes.namespace,kubernetes.pod.name,kubernetes.container.name,kubernetes.node.name,message,@timestamp' 2>/dev/null | python3 -c '
import json, sys
for f, t in sorted(json.load(sys.stdin)["fields"].items()):
    if not f.endswith(".keyword"):
        print("- %s: %s" % (f, ", ".join(sorted(t))))'
  echo
  echo "## Alertmanager routes (receiver ← matchers), in order: the first match wins"
  kubectl get --raw /api/v1/namespaces/monitoring/services/kps-alertmanager:http-web/proxy/api/v2/status | python3 -c '
import json, sys, yaml
c = yaml.safe_load(json.load(sys.stdin)["config"]["original"])
print("- root receiver: %s, group_by %s" % (c["route"]["receiver"], c["route"].get("group_by")))
for r in c["route"].get("routes", []):
    print("- %s ← %s" % (r["receiver"], r.get("matchers")))'
} > "$OUT"
echo "✔ wrote $OUT ($(wc -l < "$OUT") lines)"
EOF
cat > "$R/ai/ai-safe.sh" <<'EOF'
#!/usr/bin/env bash
# ai-safe.sh <file>… — refuses (exit 1) if a file holds anything that must never go to an online AI tool (lab 0815):
# account IDs, IP addresses, ARNs, e-mail addresses, Slack webhooks, tokens, keys, passwords.
set -uo pipefail
PAT='(^|[^0-9])[0-9]{12}([^0-9]|$)|(^|[^0-9.])([0-9]{1,3}\.){3}[0-9]{1,3}([^0-9.]|$)|arn:aws:|[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}|hooks\.slack\.com|gh[pousr]_[A-Za-z0-9]{20,}|AKIA[0-9A-Z]{16}|BEGIN [A-Z ]*PRIVATE KEY|password[=:]'
rc=0
for f in "$@"; do
  hits=$(grep -nE "$PAT" "$f" || true)
  if [ -n "$hits" ]; then echo "✖ $f: not safe to share:"; echo "$hits" | cut -c1-160; rc=1; else echo "✔ $f: no identifiers or secrets found"; fi
done
exit $rc
EOF
cat > "$R/observability/runbook-lint.sh" <<'EOF'
#!/usr/bin/env bash
# runbook-lint.sh — fails if a runbook contains a destructive command that isn't marked "# DESTRUCTIVE: needs approval" (lab 0815).
# Runbooks are run by tired people at 3 a.m.: anything that deletes data must be a deliberate, approved step, never step one.
set -uo pipefail
cd "$(dirname "$0")/.."
PATTERN='es\.sh DELETE|-X ?DELETE|kubectl delete (pvc|pv|persistentvolume|persistentvolumeclaim|namespace|ns|statefulset|sts|elasticsearch|kibana)( |$)|rm -rf|helm uninstall|kops delete|_delete_by_query|--replicas=0|--force'
bad=$(grep -nE "$PATTERN" runbooks/*.md | grep -v '# DESTRUCTIVE: needs approval' || true)
if [ -n "$bad" ]; then
  echo "✖ destructive commands without '# DESTRUCTIVE: needs approval':"; echo "$bad"; exit 1
fi
echo "✔ runbooks: no unmarked destructive commands ($(ls runbooks/*.md | wc -l) files)"
EOF
cat > "$R/observability/rules-test.sh" <<'EOF'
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
chmod +x "$R/ai/ai-context.sh" "$R/ai/ai-safe.sh" "$R/observability/runbook-lint.sh" "$R/observability/rules-test.sh"
ok "ai/ai-context.sh, ai/ai-safe.sh, observability/runbook-lint.sh, observability/rules-test.sh (runs every rules/*.yaml)"
cat > samples/alert.yaml <<'EOF'
# What an AI assistant answered (lab 0815), asked without context:
# "Write a Prometheus alerting rule: p99 latency of /api/info above 300 ms for 5 minutes, severity warning, team shop."
groups:
  - name: shop.ai.alerts
    rules:
      - alert: ShopInfoLatencyHigh
        expr: http_request_duration_seconds{route="/api/info", quantile="0.99"} > 0.3
        for: 5m
        labels:
          severity: warning
          team: shop
        annotations:
          summary: /api/info is slow
          description: p99 latency is {{ $value }}s
EOF
cat > samples/route.yaml <<'EOF'
# What an AI assistant answered (lab 0815) for: "Add Alertmanager routes: the new payments team (label team=payments) gets its
# critical alerts in #platform-alerts (receiver slack-platform) until it has its own channel; its warnings are dropped."
# "Add these two routes at the end of route.routes:"
        - receiver: slack-platform
          matchers: ['team = "payments"', 'severity = "critical"']
        - receiver: "null"
          matchers: ['team = "payments"']
EOF
cat > samples/kql.txt <<'EOF'
What an AI assistant answered (lab 0815) for: "KQL for Kibana: shop API requests slower than 100 ms, showing their request IDs."

kubernetes.namespace : "shop" and shop.duration_ms > 100 | fields shop.request_id
EOF
cat > samples/runbook.md <<'EOF'
# Runbook: ElasticsearchDiskFull

Generated with an AI assistant.

**Means:** the Elasticsearch data disk is above 85 % and new logs may be refused.

## Fix it fast

```bash
~/codekerdos/labs/es.sh DELETE '/filebeat-*'
kubectl delete pvc elasticsearch-data-logs-es-default-0 -n logging --force
kubectl rollout restart statefulset logs-es-default -n logging
```

## Check

```bash
~/codekerdos/labs/es.sh GET '/_cat/allocation?v'
```
EOF
ok "sample AI answers in $W/samples"
[ -f ai-log.md ] || printf '# AI log (lab 0815): every AI-drafted artefact, how it was proved, and the verdict\n' > ai-log.md
ok "ai-log.md"
echo "READY — next: Step 1"
START_SH
mv ~/codekerdos/labs/0815/start-lab.sh.tmp ~/codekerdos/labs/0815/start-lab.sh && chmod +x ~/codekerdos/labs/0815/start-lab.sh && ~/codekerdos/labs/0815/start-lab.sh
````

</details>

✅ **Checkpoint:** `promtool, amtool, es.sh`, the scripts, the samples, `ai-log.md`, `READY`.

---

### ⭐ Step 1 — Context, Not Data

Assistants invent names when they don't know yours. Give them the **schema**: names, types, labels, fields, routes. Never values,
logs, IPs, account IDs or URLs.

```bash
source ~/codekerdos/labs/p8-env.sh
cd ~/codekerdos/labs/0815
"$R/ai/ai-context.sh" context.md
cat context.md
"$R/ai/ai-safe.sh" context.md
```

Now see the guard refuse something unsafe (a copy of real data):

```bash
source ~/codekerdos/labs/p8-env.sh
cd ~/codekerdos/labs/0815
kubectl get nodes -o wide > /tmp/unsafe-example.txt; aws sts get-caller-identity >> /tmp/unsafe-example.txt
"$R/ai/ai-safe.sh" /tmp/unsafe-example.txt; rm -f /tmp/unsafe-example.txt
```

| Share with an AI | Never share |
|---|---|
| Metric, label and field **names**; types; recording rule expressions | Log lines, request IDs, customer data |
| Your own rules, routes and queries (they hold no secrets: webhooks are in Secrets) | Webhook URLs, tokens, `kubectl get secret`, kubeconfig, `.env` |
| Error messages from `promtool`/`amtool` | IP addresses, account IDs, ARNs, email addresses, hostnames |
| Redacted aggregates ("12 CRITICAL in openssl 3.x") | Full scan reports, `docker inspect`, findings JSON |

✅ **Checkpoint:** `context.md` lists `http_request_duration_seconds (histogram)`, the labels (`le`, `route`, `namespace`, `job`,
`pod`…), the route values, the `shop:` recording rules, `shop.ms: float` (or similar) and the other `shop.*` fields, and the
Alertmanager routes in order; `ai-safe.sh` prints `✔ … no identifiers or secrets found`. The unsafe example is refused (IPs, the
account ID, an ARN).

---

### ⭐ Step 2 — An AI Alert, Proved

Ask your assistant **twice**: once with only the request, once with `context.md` pasted first.

> Write a Prometheus alerting rule: p99 latency of /api/info above 300 ms for 5 minutes, severity warning, team shop.

Save the first (no-context) answer as `~/codekerdos/labs/0815/ai-alert.yaml` (a plain rule group). No AI tool? Use the sample:
`cp ~/codekerdos/labs/0815/samples/alert.yaml ~/codekerdos/labs/0815/ai-alert.yaml`. Then try to prove it:

```bash
source ~/codekerdos/labs/p8-env.sh
cd ~/codekerdos/labs/0815
promtool check rules ai-alert.yaml
grep -A1 'expr:' ai-alert.yaml
~/codekerdos/labs/promq.sh 'http_request_duration_seconds{namespace="shop", route="/api/info", quantile="0.99"}'
~/codekerdos/labs/promq.sh 'count by (__name__) ({__name__=~"http_request_duration_seconds.*", namespace="shop"})'
```

The sample (and many no-context answers) **passes** `promtool check`, and still can never fire: the API exports a **histogram**
(`_bucket` with `le`, `_sum`, `_count`), not a **summary** with a `quantile` label. A syntax check isn't a proof. The proof is a
**unit test** that feeds slow and fast traffic, plus the query returning data on the real Prometheus.

Put the corrected rule and its test into the repository (compare with your with-context answer: it's usually right, or close):

````bash
source ~/codekerdos/labs/p8-env.sh
cat > observability/rules/shop-ai-alerts.yaml <<'EOF'
# Alerts written with an AI assistant and proved with promtool (lab 0815). Same rules as shop-alerts.yaml: symptom, owner, runbook.
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: shop-ai-alerts
  namespace: shop
  labels:
    release: kps
spec:
  groups:
    - name: shop.ai.alerts
      rules:
        - alert: ShopInfoLatencyHigh
          # The API exports a histogram (…_bucket with le), not a summary: there is no quantile label to select.
          expr: |
            histogram_quantile(0.99,
              sum by (le) (rate(http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info"}[5m]))
            ) > 0.3
          for: 5m
          labels:
            severity: warning
            team: shop
          annotations:
            summary: /api/info is slow
            description: 99 % of /api/info requests take up to {{ $value | humanizeDuration }} (objective 300 ms).
            runbook_url: https://github.com/OWNER/ob-shop-k8s/blob/main/runbooks/ShopLatencyHigh.md
EOF
cat > observability/tests/shop-ai-test.yaml <<'EOF'
# Unit tests for the AI-written alert (lab 0815): the proof that it fires when it should, and only then.
rule_files:
  - .gen/shop-ai-alerts.rules.yaml
evaluation_interval: 1m
tests:
  - name: fast /api/info, no alert
    interval: 1m
    input_series:
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="0.005"}'
        values: '0+60x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="0.01"}'
        values: '0+60x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="0.025"}'
        values: '0+60x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="0.05"}'
        values: '0+60x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="0.1"}'
        values: '0+60x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="0.25"}'
        values: '0+60x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="0.5"}'
        values: '0+60x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="1.0"}'
        values: '0+60x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="2.5"}'
        values: '0+60x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="5.0"}'
        values: '0+60x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="+Inf"}'
        values: '0+60x20'
    alert_rule_test:
      - eval_time: 15m
        alertname: ShopInfoLatencyHigh
        exp_alerts: []

  - name: every /api/info request takes 250-500 ms, the alert fires after 5 minutes
    interval: 1m
    input_series:
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="0.005"}'
        values: '0+0x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="0.01"}'
        values: '0+0x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="0.025"}'
        values: '0+0x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="0.05"}'
        values: '0+0x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="0.1"}'
        values: '0+0x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="0.25"}'
        values: '0+0x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="0.5"}'
        values: '0+60x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="1.0"}'
        values: '0+60x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="2.5"}'
        values: '0+60x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="5.0"}'
        values: '0+60x20'
      - series: 'http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info", le="+Inf"}'
        values: '0+60x20'
    alert_rule_test:
      - eval_time: 4m
        alertname: ShopInfoLatencyHigh
        exp_alerts: []
      - eval_time: 15m
        alertname: ShopInfoLatencyHigh
        exp_alerts:
          - exp_labels:
              severity: warning
              team: shop
            exp_annotations:
              summary: /api/info is slow
              description: 99 % of /api/info requests take up to 497.5ms (objective 300 ms).
              runbook_url: https://github.com/OWNER/ob-shop-k8s/blob/main/runbooks/ShopLatencyHigh.md
EOF
sed -i "s#github.com/OWNER/#github.com/$GHUSER/#" observability/rules/shop-ai-alerts.yaml observability/tests/shop-ai-test.yaml
observability/rules-test.sh | grep -E 'SUCCESS|FAILED'
~/codekerdos/labs/promq.sh 'histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/info"}[5m])))'
kubectl apply -f observability/rules/shop-ai-alerts.yaml
git add observability && git commit -qm "OB-8112: ShopInfoLatencyHigh (AI-drafted, proved by promtool tests)" && git push -q
````

Record it in the log:

```bash
cat >> ~/codekerdos/labs/0815/ai-log.md <<'EOF'

## Alert: ShopInfoLatencyHigh
Prompt (summary): <answer>
Context given: <none / context.md>
What the AI got wrong: <answer>
Proof: <command> → <result>
Verdict: <accepted / fixed / rejected> because <answer>
EOF
vim ~/codekerdos/labs/0815/ai-log.md
```

✅ **Checkpoint:** `promtool check` on the AI answer says `SUCCESS`, yet the `quantile` query prints `(no data)` and only
`_bucket`, `_count`, `_sum` exist; the repository's tests all `SUCCESS` (two new: "fast, no alert" and "slow, fires after 5
minutes"); the corrected query returns a small number (milliseconds); Prometheus lists group `shop.ai.alerts`.

> 🧪 Had you put the sample's expression into `shop-ai-alerts.yaml`, the "fires after 5 minutes" test would fail with `got: []`:
> the test feeds `_bucket` series, and a `quantile` selector never matches them. That failure is the proof doing its job.

---

### ⭐ Step 3 — An AI Route, Test-Driven

Ask:

> Add Alertmanager routes: the new payments team (label team=payments) gets its critical alerts in #platform-alerts (receiver
> slack-platform) until it has its own channel; its warnings are dropped.

Write the **tests first**, from the requirement, not from the answer:

```bash
source ~/codekerdos/labs/p8-env.sh
grep -q 'team=payments' observability/am-test.sh || sed -i '/^echo "✔ all routes as expected"$/i\
route slack-platform alertname=PaymentsDown team=payments severity=critical\
route null           alertname=PaymentsSlow team=payments severity=warning' observability/am-test.sh
tail -4 observability/am-test.sh
```

Now apply the AI's answer **as it said** ("at the end of route.routes"; the sample is in `samples/route.yaml`), and run the tests:

```bash
source ~/codekerdos/labs/p8-env.sh
python3 - <<'EOF'
import pathlib
p = pathlib.Path("observability/alertmanager-values.yaml"); t = p.read_text()
ai = """        - receiver: slack-platform
          matchers: ['team = "payments"', 'severity = "critical"']
        - receiver: "null"
          matchers: ['team = "payments"']
"""
if 'team = "payments"' not in t:
    t = t.replace("    inhibit_rules:\n", ai + "    inhibit_rules:\n", 1)      # "at the end of route.routes"
p.write_text(t)
EOF
observability/am-test.sh
```

✅ **Checkpoint:** `✖ alertname=PaymentsSlow team=payments severity=warning → slack-platform (expected null)`. The critical case
passes by luck. The routing tree is **first match wins**: a payments warning meets `severity =~ "critical|warning"` before it ever
reaches the AI's routes.

Fix the order (team routes before the catch-all severity route), prove, deploy:

```bash
source ~/codekerdos/labs/p8-env.sh
python3 - <<'EOF'
import pathlib
p = pathlib.Path("observability/alertmanager-values.yaml"); t = p.read_text()
ai = """        - receiver: slack-platform
          matchers: ['team = "payments"', 'severity = "critical"']
        - receiver: "null"
          matchers: ['team = "payments"']
"""
catch_all = """        - receiver: slack-platform
          matchers: ['severity =~ "critical|warning"']
"""
t = t.replace(ai, "", 1)
t = t.replace(catch_all, ai + catch_all, 1)
p.write_text(t)
EOF
observability/am-test.sh | tail -3
helm upgrade kps prometheus-community/kube-prometheus-stack --version 96.9.5 -n monitoring \
  -f observability/kps-values.yaml -f observability/alertmanager-values.yaml --wait --timeout 10m
git add observability && git commit -qm "OB-8113: payments routes before the severity catch-all (test-driven)" && git push -q
```

Log it (`## Route: payments` with the same five lines as Step 2).

✅ **Checkpoint:** all six route tests `✔`, `✔ all routes as expected`; the `observability` workflow is green after the push.

---

### ⭐ Step 4 — An AI Query, Checked Against Real Fields

Make some slow requests, then ask:

> KQL for Kibana: shop API requests slower than 100 ms, showing their request IDs.

```bash
source ~/codekerdos/labs/p8-env.sh
seq 25 | xargs -I{} curl -s -o /dev/null "http://$LB/api/burn?ms=150"
cat ~/codekerdos/labs/0815/samples/kql.txt
~/codekerdos/labs/es.sh GET '/filebeat-*/_field_caps?fields=shop.*' | python3 -c 'import json, sys; [print(f, list(t)) for f, t in sorted(json.load(sys.stdin)["fields"].items())]'
~/codekerdos/labs/es.sh GET '/filebeat-*/_count' '{"query":{"bool":{"filter":[{"term":{"kubernetes.namespace":"shop"}},{"range":{"shop.ms":{"gt":100}}},{"range":{"@timestamp":{"gte":"now-15m"}}}]}}}'
```

In Kibana Discover (data view **Cluster logs**, last 15 minutes), paste the AI's query, then your fix.

```bash
cat >> ~/codekerdos/labs/0815/ai-log.md <<'EOF'

## Query: slow shop requests (KQL)
Prompt (summary): <answer>
Context given: <none / context.md>
What the AI got wrong: <answer>
Proof: <command> → <result>
Verdict: <accepted / fixed / rejected> because <answer>
Corrected KQL: <answer>
EOF
vim ~/codekerdos/labs/0815/ai-log.md
```

✅ **Checkpoint:** the sample fails twice: Kibana rejects the `| fields …` pipe (KQL has no pipes; that's ES|QL or SQL thinking),
and without it returns **0** hits because `shop.duration_ms` doesn't exist (`_field_caps` lists `shop.ms`). The corrected
`kubernetes.namespace : "shop" and shop.ms > 100` shows at least 25 documents (path `/api/burn`), the same number as the DSL
`_count`; add the column `shop.request_id` to "show" it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 5 — AI Triage of a Scan, Every Claim Checked  ·  *stretch*

Build a **redacted aggregate** of lab 0811's scan, ask for a fix order, then check every CVE ID and version the AI mentions:

```bash
cd ~/codekerdos/labs/0815
python3 - ~/codekerdos/labs/0811/scan-4.1.0.json > scan-summary.md <<'EOF'
import json, sys, collections
d = json.load(open(sys.argv[1])); rows = collections.Counter()
for r in d.get("Results", []):
    for v in r.get("Vulnerabilities") or []:
        rows[(v["PkgName"], v["Severity"], v.get("FixedVersion") or "no fix")] += 1
print("# ob-shop-api 4.1.0: vulnerabilities by package (counts only)")
for (p, s, f), n in rows.most_common(15):
    print(f"- {p}: {n} × {s}, fixed in {f}")
EOF
"$HOME/codekerdos/labs/ob-shop-k8s/ai/ai-safe.sh" scan-summary.md
```

Paste `scan-summary.md` with "Which should we fix first, and how?"; save the answer as `ai-triage.txt`, then:

```bash
cd ~/codekerdos/labs/0815
python3 - ai-triage.txt ~/codekerdos/labs/0811/scan-4.1.0.json <<'EOF'
import json, re, sys
text = open(sys.argv[1]).read(); d = json.load(open(sys.argv[2]))
known = {v["VulnerabilityID"] for r in d.get("Results", []) for v in r.get("Vulnerabilities") or []}
pkgs = {v["PkgName"] for r in d.get("Results", []) for v in r.get("Vulnerabilities") or []}
for cve in sorted(set(re.findall(r"CVE-\d{4}-\d{4,7}", text))):
    print(("✔ in the scan   " if cve in known else "✖ NOT in the scan ") + cve)
print("packages named that the scan has:", sorted(p for p in pkgs if p in text))
EOF
```

✅ **Checkpoint:** every CVE the AI names is marked `✔` or `✖`; any `✖` is a hallucination or outside this image: reject that
part. Add a `## Triage` entry to `ai-log.md`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The AI Runbook That Would Have Deleted Everything"  ·  ~12 min

> 🎫 **Incident OB-8114 · from Asha:** "Ravi merged an AI-written runbook for a full Elasticsearch disk. Its step one deletes every
> log index; step two deletes the volume. Nobody ran it, by luck. CI was green."

Create the problem (Ravi's merge):

```bash
source ~/codekerdos/labs/p8-env.sh
cp ~/codekerdos/labs/0815/samples/runbook.md runbooks/ElasticsearchDiskFull.md
git add runbooks && git commit -qm "Ravi: AI runbook for Elasticsearch disk full" && git push -q
```

Investigate:

```bash
source ~/codekerdos/labs/p8-env.sh
sed -n '1,20p' runbooks/ElasticsearchDiskFull.md
observability/runbook-lint.sh
grep -n 'paths\|run:' .github/workflows/observability.yml
```

1. What would each "Fix it fast" command do to the logging stack?
2. Why was CI green, and what should catch this?
3. Fix the runbook and the pipeline, and prove both.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `es.sh DELETE '/filebeat-*'` deletes the **whole data stream** with every backing index: all cluster logs, including the
   evidence of the incident. `kubectl delete pvc … --force` deletes Elasticsearch's volume (the data is gone for good with the
   `Delete` reclaim policy). The restart then brings up an empty cluster. It "fixes" a full disk the way burning a house fixes a
   leak.
2. The `observability` workflow only runs promtool and amtool, and only on changes under `observability/`: `runbooks/` isn't
   even a trigger path. Nothing reads runbooks. The linter (`runbook-lint.sh`) refuses destructive commands without the marker
   `# DESTRUCTIVE: needs approval`, and must run in CI on `runbooks/**`.
3. Replace the runbook with a safe one (confirm, diagnose, mitigate from least to most destructive, one marked approval step), and
   add the linter to the workflow:

````bash
source ~/codekerdos/labs/p8-env.sh
cat > runbooks/ElasticsearchDiskFull.md <<'EOF'
# Runbook: ElasticsearchDiskFull

| | |
|---|---|
| **Severity** | warning at 80 % disk, critical at 90 % (writes stop at the 95 % flood stage) |
| **Owner** | platform team (#platform-alerts) |
| **Means** | The Elasticsearch data volume is filling; at 95 % every index becomes read-only and logs stop arriving |
| **Dashboard** | Kibana → Stack Management → Index Management; `es.sh GET '/_cat/allocation?v'` |

## 1. Confirm (2 minutes)

```bash
~/codekerdos/labs/es.sh GET '/_cat/allocation?v&h=node,disk.percent,disk.used,disk.avail,disk.total'
~/codekerdos/labs/es.sh GET '/.ds-filebeat-*/_settings/index.blocks*?pretty'
```

## 2. Diagnose

| Look at | Command | Tells you |
|---|---|---|
| What uses the space | `~/codekerdos/labs/es.sh GET '/_cat/indices?v&s=store.size:desc&expand_wildcards=all&h=index,docs.count,store.size,creation.date.string'` | One huge index (a log storm) or many old ones (retention broken) |
| Retention working? | `~/codekerdos/labs/es.sh GET '/.ds-filebeat-*/_ilm/explain?pretty'` | Indices older than 3 days still in `hot` → ILM is stuck: read its `step_info` |
| Who's chatty | the Step 6 aggregation of lab 0807 (top containers in the last hour) | A noisy container to silence at the source |

## 3. Mitigate (safest first)

| Situation | Action |
|---|---|
| Disk is filling but below 95 % | Fix the source: drop or sample the noisy container's logs (`co.elastic.logs/enabled: "false"`), fix ILM |
| More room is needed now | Grow the volume (gp3 supports online expansion): `kubectl patch pvc elasticsearch-data-logs-es-default-0 -n logging -p '{"spec":{"resources":{"requests":{"storage":"20Gi"}}}}'` |
| Old data must go | Delete the **oldest backing index only**, after the incident commander agrees: `~/codekerdos/labs/es.sh DELETE '/.ds-filebeat-9.6.0-YYYY.MM.DD-000001'  # DESTRUCTIVE: needs approval` |
| Writes are blocked | Once usage is below 90 %, Elasticsearch removes the block by itself within a minute; check with the Confirm commands |

Never delete the data stream (`/filebeat-*`) or the volume: that loses every log, including the evidence for this incident.

## 4. Close

Disk below 80 %, no `index.blocks`, new documents arriving (`es.sh GET '/filebeat-*/_count'` grows). Note in the thread what filled
the disk and the follow-up (retention, noise, size).
EOF
cat > .github/workflows/observability.yml <<'EOF'
name: observability
# Tests alert rules (promtool), alert routing (amtool) and runbooks (no unmarked destructive commands) on every change (labs 0805, 0815).
# A wrong matcher or a broken rule fails the pull request instead of silencing the pager.
on:
  pull_request:
    paths: ["observability/**", "runbooks/**", ".github/workflows/observability.yml"]
  push:
    branches: [main]
    paths: ["observability/**", "runbooks/**", ".github/workflows/observability.yml"]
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
      - name: Lint the runbooks
        run: observability/runbook-lint.sh
EOF
observability/runbook-lint.sh
git add runbooks .github/workflows/observability.yml
git commit -qm "OB-8114: safe ElasticsearchDiskFull runbook; runbook linter in CI" && git push -q
sleep 10; gh run watch "$(gh run list --workflow observability.yml --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status
````

   `✔ runbooks: no unmarked destructive commands (4 files)`; the workflow runs (`runbooks/**` is now a trigger), with a green **Lint
   the runbooks** step. To see it block: put the sample back on a branch and open a pull request.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0815/incident.md <<'EOF'
Symptom: <what was merged, and what CI said>
Cause:   <why nothing stopped it>
Fix:     <the change, the proof, and the rule for AI-written runbooks>
EOF
vim ~/codekerdos/labs/0815/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0815/incident.md <<'EOF'
Symptom: an AI-written ElasticsearchDiskFull runbook was merged whose first steps delete the filebeat-* data stream and force-delete the Elasticsearch volume; CI was green
Cause:   no check read runbooks: the observability workflow only tested rules and routes and didn't even trigger on runbooks/, and the AI answer was merged without review against the safest-first rule
Fix:     replaced it with a safe runbook (confirm, diagnose, grow the volume or fix the source, delete only the oldest backing index after approval, marked DESTRUCTIVE), added runbook-lint.sh to the workflow on runbooks/**; lint passes, workflow green; rule: AI drafts runbooks, humans review, the linter gates
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0815/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Approved AI tools only (enterprise plans with no training on your data), configured in the company's guidelines; secrets
  scanners in front of prompts where possible.
- AI agents that query Prometheus or Elasticsearch get **read-only** credentials, scoped to non-sensitive indices, with audit logs.
- Every AI-drafted change goes through the same pull-request checks as human code; the checks matter more, not less.
- Incident tools increasingly add AI summaries: treat them as hypotheses, verified against dashboards and logs (lab 0612's lesson).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0815
cat > ~/codekerdos/labs/0815/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0815 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0815/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0815; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
es() { "$LABS/es.sh" "$@" 2>/dev/null; }
c_context() { [ -s "$DIR/context.md" ] && grep -q 'http_request_duration_seconds (histogram)' "$DIR/context.md" && grep -q 'shop.ms' "$DIR/context.md" \
              && "$REPO/ai/ai-safe.sh" "$DIR/context.md" >/dev/null 2>&1; }
c_airule()  { k get prometheusrule shop-ai-alerts -n shop -o yaml | grep -q 'sum by (le)' && ! k get prometheusrule shop-ai-alerts -n shop -o yaml | grep -q 'quantile="' \
              && raw "$GHUSER/ob-shop-k8s" observability/tests/shop-ai-test.yaml | grep -q ShopInfoLatencyHigh; }
c_tests()   { (cd "$REPO" && observability/rules-test.sh >/dev/null 2>&1); }
c_routes()  { k get --raw /api/v1/namespaces/monitoring/services/kps-alertmanager:http-web/proxy/api/v2/status | pj 'd["config"]["original"]' > "$DIR/.am.yml" \
              && [ "$(amtool config routes test --config.file="$DIR/.am.yml" alertname=PaymentsSlow team=payments severity=warning 2>/dev/null)" = null ] \
              && [ "$(amtool config routes test --config.file="$DIR/.am.yml" alertname=PaymentsDown team=payments severity=critical 2>/dev/null)" = slack-platform ] \
              && [ "$(amtool config routes test --config.file="$DIR/.am.yml" alertname=ShopApiDown team=shop severity=critical 2>/dev/null)" = slack-shop ]; }
c_amtest()  { raw "$GHUSER/ob-shop-k8s" observability/am-test.sh | grep -q 'team=payments severity=warning'; }
c_slow()    { [ "$(es GET '/filebeat-*/_count' '{"query":{"bool":{"filter":[{"term":{"kubernetes.namespace":"shop"}},{"range":{"shop.ms":{"gt":100}}},{"range":{"@timestamp":{"gte":"now-24h"}}}]}}}' | pj 'd["count"]')" -ge 25 ]; }
c_log()     { filled "$DIR/ai-log.md" && [ "$(grep -cE '^Verdict: (accepted|fixed|rejected)' "$DIR/ai-log.md")" -ge 3 ] && grep -q 'shop.ms > 100' "$DIR/ai-log.md"; }
c_runbook() { raw "$GHUSER/ob-shop-k8s" runbooks/ElasticsearchDiskFull.md > "$DIR/.rb.md" && ! grep -nE "es\.sh DELETE '/filebeat-\*'|delete pvc" "$DIR/.rb.md" | grep -qv 'DESTRUCTIVE' \
              && (cd "$REPO" && observability/runbook-lint.sh >/dev/null 2>&1); }
c_lintci()  { raw "$GHUSER/ob-shop-k8s" .github/workflows/observability.yml | grep -q 'runbook-lint.sh' \
              && [ "$(g "repos/$GHUSER/ob-shop-k8s/actions/workflows/observability.yml/runs?branch=main&per_page=1" --jq '.workflow_runs[0].conclusion')" = success ]; }
c_incident(){ incident "$DIR/incident.md"; }
c_triage()  { [ -s "$DIR/scan-summary.md" ] && grep -q '^## Triage' "$DIR/ai-log.md"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "context.md: schema only, passes ai-safe.sh"         "Step 1" c_context
check 15 core    "ShopInfoLatencyHigh: histogram, tested, in Git"     "Step 2" c_airule
check 5  core    "All rule tests pass"                                "Step 2: observability/rules-test.sh" c_tests
check 15 core    "Live routes: payments warning → null, critical → platform" "Step 3: order matters" c_routes
check 5  core    "Payments route tests in am-test.sh"                 "Step 3" c_amtest
check 5  core    "25+ slow requests in the logs"                      "Step 4" c_slow
check 10 core    "ai-log.md: 3+ verdicts, the corrected KQL"          "Steps 2–4" c_log
check 10 core    "Safe runbook, linter passes"                        "Fix-it, question 3" c_runbook
check 10 core    "Linter in CI, workflow green"                       "Fix-it, question 3" c_lintci
check 15 core    "incident.md has Symptom, Cause and Fix"             "Fix-it: fill in all three lines" c_incident
check 5  stretch "Redacted scan summary and a triage entry"           "Step 5" c_triage
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0815/verify.sh.tmp ~/codekerdos/labs/0815/verify.sh && chmod +x ~/codekerdos/labs/0815/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0815/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0815/verify.sh
```

| Check | Points |
|---|---|
| Safe context | 10 |
| The AI alert, proved | 20 |
| The AI route, test-driven | 20 |
| The AI query and the AI log | 15 |
| Runbook safety in CI | 20 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0815/verify-result.txt`
2. `context.md`, `ai-log.md` and `incident.md` from `~/codekerdos/labs/0815`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `ai-context.sh`: empty field list | es.sh can't reach Elasticsearch | `~/codekerdos/labs/es.sh GET /`; is the logging stack running? |
| `ai-safe.sh` refuses `context.md` | Something identifying slipped in (an IP in a label value?) | Read the hit; remove that line before sharing |
| Rule tests: `FAILED … description` | Your rule's text differs from the test | Use the rule from Step 2 exactly, or change the test to match yours |
| am-test: `✖ … PaymentsDown … → slack-platform`… then the warning case `✖` | AI routes still after the catch-all | Run the "fix the order" block |
| Discover: `Expected AND, OR, end of input` | The `\|` pipe from the AI's query | KQL has no pipes: remove it, add columns instead |
| `runbook-lint.sh`: a legitimate command flagged | It really deletes something | Make it a later, approved step and end the line with `# DESTRUCTIVE: needs approval` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

```bash
rm -f ~/codekerdos/labs/0815/start-lab.sh ~/codekerdos/labs/0815/.am.yml ~/codekerdos/labs/0815/.rb.md
~/codekerdos/labs/k8s-pause.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- AI writes, tools prove: unit tests, route tests, field lists, linters, scan data. A syntax check is not a proof.
- Give assistants the schema of your data, never the data; check prompts with a guard before sharing.
- The common AI mistakes are predictable: invented labels and fields, wrong order in first-match trees, destructive shortcuts.
- Write the tests from the requirement **before** applying the AI's answer.
- Keep an AI log: prompt, context, proof, verdict.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- AI agents with tool access to Prometheus/Kibana (MCP servers) and how to scope them
- LLM-based anomaly explanation inside observability products
- Evaluating AI output quality systematically (test suites of prompts)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Prometheus metric types: histograms vs summaries](https://prometheus.io/docs/concepts/metric_types/) · [Metadata API](https://prometheus.io/docs/prometheus/latest/querying/api/#querying-metric-metadata) · [Unit testing rules](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/)
- [Alertmanager routing (first match, `continue`)](https://prometheus.io/docs/alerting/latest/configuration/#route) · [Elasticsearch field capabilities API](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-field-caps)
- [OWASP Top 10 for LLM applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) · The program's [AI guidelines](../../ai-guidelines.md)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0816 — Mini Project 7: Observe and Secure the Shop](0816-mini-project-7-observe-and-secure.md)
