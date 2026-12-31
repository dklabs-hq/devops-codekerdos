# 0804 — Dashboards as Code, Recording Rules and an SLO

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 8 · Monitoring, Logging & Security | 47 · Metrics for the app | ⭐ Core 60 min · 🚀 Stretch 10 min | 🟢 Nothing extra | Grafana, PromQL, recording rules (`PrometheusRule`), the Grafana dashboard sidecar, Python |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

You have data. Today it becomes **decisions**: a dashboard people can read at 3 a.m., and an **SLO** that says how reliable the
shop must be, so "is this bad?" has a number for an answer.

| Term | Meaning | For the shop |
|---|---|---|
| **SLI** (indicator) | A measurement of what users feel, as a ratio of good events | Share of `/api/products` requests **without** a 5xx |
| **SLO** (objective) | The target for the SLI over a window | **99.5 %** over 30 days |
| **Error budget** | What the SLO allows to fail: 100 % − SLO | 0.5 % of requests, or **216 minutes** of full outage in 30 days |
| **Burn rate** | How fast you spend the budget; 1 = exactly on budget | 14.4 = a month's budget gone in about 2 days |
| **Recording rule** | A query Prometheus runs every 30 s and stores as a new, cheap series | `shop:sli_errors:ratio_rate5m` |
| **Dashboard as code** | The dashboard's JSON lives in Git and is loaded by Grafana's sidecar from a labelled ConfigMap | `dashboard-shop-red` |

```text
 http_requests_total ──► recording rules (every 30 s) ──► shop:sli_errors:ratio_rate{5m,30m,1h,6h}, p95 ─┬─► dashboard (stat, graphs)
 (raw counters)            PrometheusRule shop-slo            cheap, consistent, named                     └─► alerts (0805)

 build-shop-red.py ──► shop-red.json ──► ConfigMap dashboard-shop-red (label grafana_dashboard=1) ──► sidecar ──► Grafana
 (edited in Git)        (committed)          kubectl apply                                                       (no clicks)
```

![From counters to decisions: recording rules in the PrometheusRule shop-slo turn the raw request counter into named error ratios over 5 minutes, 30 minutes, 1 hour and 6 hours and a p95 latency; a Python generator in Git writes the dashboard JSON, which becomes a ConfigMap labelled grafana_dashboard=1 that Grafana's sidecar loads; the dashboard shows availability against the 99.5 % SLO, the error budget left, RED graphs and USE saturation](images/0804-dashboards-slo.svg)

### Your scenario

> 🎫 **Ticket OB-8041 · from Meera:** "Agree an SLO for the product list, put it on one dashboard the whole team uses, and make the
> dashboard code: reviewed in pull requests, rebuilt by a command. Nobody hand-edits production dashboards."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Build a Grafana panel by hand from the Prometheus data source, then export it and see why code beats clicks
- Define an SLI, an SLO and an error budget, and compute them in PromQL
- Write recording rules and use them in dashboards
- Ship a dashboard as code through the Grafana sidecar
- Choose correct `rate()` windows (`$__rate_interval`) and explain "No data"

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Lab 0803 | `~/codekerdos/labs/promq.sh 'sum(up{namespace="shop"})'` prints `2`; the customers run in `loadgen` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0804
cat > ~/codekerdos/labs/0804/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0804 — Start here. Checks that the shop is scraped, writes the recording rules and the dashboard generator into ob-shop-k8s
# (kept if you already have them), and ~/codekerdos/labs/grafana-api.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0804"; mkdir -p "$W" && cd "$W"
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
N=$("$HOME/codekerdos/labs/promq.sh" 'sum(up{namespace="shop", job="shop-api"})' | awk '{print $1; exit}')
[ "${N%%.*}" -ge 1 ] 2>/dev/null || { echo "  ✖ Prometheus doesn't scrape the shop yet → lab 0803, Step 3"; exit 1; }
ok "the shop is scraped ($N api pods)"
mkdir -p "$R/observability/rules" "$R/observability/dashboards"
if [ ! -f "$R/observability/rules/shop-slo.yaml" ]; then
cat > "$R/observability/rules/shop-slo.yaml" <<'EOF'
# Recording rules for the shop's SLIs (lab 0804). One place computes the ratios; dashboards and alerts reuse them.
# "or vector(0)": before the first 5xx there is no error series at all, and the ratio would be empty instead of 0.
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: shop-slo
  namespace: shop
  labels:
    release: kps                   # kube-prometheus-stack loads only rules with its release label
spec:
  groups:
    - name: shop.slo.rules
      interval: 30s
      rules:
        - record: shop:http_requests:rate5m
          expr: sum by (route, status) (rate(http_requests_total{namespace="shop", job="shop-api"}[5m]))
        - record: shop:sli_errors:ratio_rate5m
          expr: |
            (sum(rate(http_requests_total{namespace="shop", job="shop-api", route="/api/products", status=~"5.."}[5m])) or vector(0))
            /
            sum(rate(http_requests_total{namespace="shop", job="shop-api", route="/api/products"}[5m]))
        - record: shop:sli_errors:ratio_rate30m
          expr: |
            (sum(rate(http_requests_total{namespace="shop", job="shop-api", route="/api/products", status=~"5.."}[30m])) or vector(0))
            /
            sum(rate(http_requests_total{namespace="shop", job="shop-api", route="/api/products"}[30m]))
        - record: shop:sli_errors:ratio_rate1h
          expr: |
            (sum(rate(http_requests_total{namespace="shop", job="shop-api", route="/api/products", status=~"5.."}[1h])) or vector(0))
            /
            sum(rate(http_requests_total{namespace="shop", job="shop-api", route="/api/products"}[1h]))
        - record: shop:sli_errors:ratio_rate6h
          expr: |
            (sum(rate(http_requests_total{namespace="shop", job="shop-api", route="/api/products", status=~"5.."}[6h])) or vector(0))
            /
            sum(rate(http_requests_total{namespace="shop", job="shop-api", route="/api/products"}[6h]))
        - record: shop:http_request_duration_seconds:p95_5m
          expr: |
            histogram_quantile(0.95,
              sum by (le) (rate(http_request_duration_seconds_bucket{namespace="shop", job="shop-api", route="/api/products"}[5m])))
EOF
fi
if [ ! -f "$R/observability/dashboards/build-shop-red.py" ]; then
cat > "$R/observability/dashboards/build-shop-red.py" <<'EOF'
#!/usr/bin/env python3
"""Dashboards as code (lab 0804): writes shop-red.json, the Orbit Bazaar shop's SLO and RED dashboard for Grafana.
Edit this file, not the JSON: run it, commit both, and the ConfigMap update brings the change to Grafana."""
import json, pathlib

DS = {"type": "prometheus", "uid": "prometheus"}          # the data source kube-prometheus-stack provisions
RATE = "[$__rate_interval]"                                # Grafana picks a window of at least 4 scrape intervals


def timeseries(pid, title, queries, x, y, unit="short", w=12, h=8, red_above=None):
    p = {"id": pid, "type": "timeseries", "title": title, "datasource": DS, "gridPos": {"x": x, "y": y, "w": w, "h": h},
         "fieldConfig": {"defaults": {"unit": unit, "custom": {"lineWidth": 2, "fillOpacity": 10}}, "overrides": []},
         "options": {"legend": {"displayMode": "list", "placement": "bottom", "showLegend": True}, "tooltip": {"mode": "multi"}},
         "targets": [{"refId": chr(65 + i), "datasource": DS, "expr": e, "legendFormat": l} for i, (e, l) in enumerate(queries)]}
    if red_above is not None:
        p["fieldConfig"]["defaults"]["thresholds"] = {"mode": "absolute", "steps": [{"color": "green", "value": None},
                                                                                   {"color": "red", "value": red_above}]}
        p["fieldConfig"]["defaults"]["custom"]["thresholdsStyle"] = {"mode": "line"}
    return p


def stat(pid, title, expr, x, unit, steps, desc=""):
    return {"id": pid, "type": "stat", "title": title, "description": desc, "datasource": DS,
            "gridPos": {"x": x, "y": 1, "w": 6, "h": 5},
            "fieldConfig": {"defaults": {"unit": unit, "decimals": 2, "thresholds": {"mode": "absolute", "steps": steps}},
                            "overrides": []},
            "options": {"reduceOptions": {"calcs": ["lastNotNull"], "fields": "", "values": False},
                        "colorMode": "background", "graphMode": "area", "textMode": "auto"},
            "targets": [{"refId": "A", "datasource": DS, "expr": expr}]}


def row(pid, title, y):
    return {"id": pid, "type": "row", "title": title, "gridPos": {"x": 0, "y": y, "w": 24, "h": 1}, "collapsed": False, "panels": []}


def steps(*pairs):
    return [{"color": c, "value": v} for c, v in pairs]


SHOP = 'namespace="shop", job="shop-api"'
PRODUCTS = 'namespace="shop", route="/api/products"'
panels = [
    row(1, "Service level (SLO: 99.5 % of /api/products requests succeed)", 0),
    stat(2, "Availability (last 1 h)", "1 - shop:sli_errors:ratio_rate1h", 0, "percentunit",
         steps(("red", None), ("orange", 0.99), ("green", 0.995)), "Share of /api/products requests without a 5xx"),
    stat(3, "Error budget left (last 6 h)", "1 - (shop:sli_errors:ratio_rate6h / 0.005)", 6, "percentunit",
         steps(("red", None), ("orange", 0.25), ("green", 0.5)), "100 % = no errors · 0 % = exactly at the SLO · below 0 = SLO broken"),
    stat(4, "p95 latency (5 min)", "shop:http_request_duration_seconds:p95_5m", 12, "s",
         steps(("green", None), ("orange", 0.3), ("red", 0.5))),
    stat(5, "API pods up", f"sum(up{{{SHOP}}})", 18, "none", steps(("red", None), ("orange", 1), ("green", 2))),
    row(6, "RED: rate, errors, duration", 6),
    timeseries(7, "Requests per second, by route and status",
               [(f"sum by (route, status) (rate(http_requests_total{{{SHOP}}}{RATE}))", "{{route}} {{status}}")], 0, 7, "reqps"),
    timeseries(8, "Error ratio (5 min) vs the fast-burn threshold",
               [("shop:sli_errors:ratio_rate5m", "errors"), ("14.4 * 0.005", "fast-burn threshold (7.2 %)")], 12, 7, "percentunit"),
    timeseries(9, "Latency percentiles, /api/products",
               [(f"histogram_quantile({q}, sum by (le) (rate(http_request_duration_seconds_bucket{{{PRODUCTS}}}{RATE})))", f"p{int(q * 100)}")
                for q in (0.50, 0.95, 0.99)], 0, 15, "s", red_above=0.5),
    timeseries(10, "Storefront probe (blackbox)", [('probe_success{job="probe/shop/shop-storefront"}', "{{instance}}")], 12, 15, "bool"),
    row(11, "Saturation (USE)", 23),
    timeseries(12, "CPU used by shop pods (cores)",
               [(f'sum by (pod) (rate(container_cpu_usage_seconds_total{{namespace="shop", container!=""}}{RATE}))', "{{pod}}")], 0, 24),
    timeseries(13, "Memory working set vs limit",
               [('sum by (pod) (container_memory_working_set_bytes{namespace="shop", container!=""})', "{{pod}}"),
                ('sum by (pod) (kube_pod_container_resource_limits{namespace="shop", resource="memory"})', "{{pod}} limit")], 12, 24, "bytes"),
]
dashboard = {"uid": "ob-shop-red", "title": "Orbit Bazaar · Shop SLO and RED", "tags": ["orbit-bazaar", "shop", "slo"],
             "timezone": "browser", "schemaVersion": 41, "version": 1, "editable": True, "refresh": "30s",
             "time": {"from": "now-1h", "to": "now"}, "panels": panels, "templating": {"list": []}, "annotations": {"list": []}}
out = pathlib.Path(__file__).with_name("shop-red.json")
out.write_text(json.dumps(dashboard, indent=1, ensure_ascii=False) + "\n")
print(f"wrote {out.name}: {len(panels)} panels")
EOF
fi
chmod +x "$R/observability/dashboards/build-shop-red.py"
ok "observability/rules/shop-slo.yaml and observability/dashboards/build-shop-red.py"
cat > "$HOME/codekerdos/labs/grafana-api.sh" <<'EOF'
#!/usr/bin/env bash
# grafana-api.sh <path> — call Grafana's HTTP API as admin through a short-lived port-forward (never through a public address).
set -u
P=$(kubectl get secret grafana-admin -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d)
kubectl port-forward -n monitoring svc/kps-grafana 13000:80 >/dev/null 2>&1 & PF=$!
trap 'kill $PF 2>/dev/null' EXIT
timeout 30 sh -c 'until curl -s -o /dev/null localhost:13000/api/health; do sleep 1; done' || { echo "✖ Grafana not reachable" >&2; exit 1; }
curl -s --config - "http://localhost:13000$1" <<CFG
user = "admin:$P"
CFG
EOF
chmod +x "$HOME/codekerdos/labs/grafana-api.sh"
"$HOME/codekerdos/labs/grafana-api.sh" /api/health | grep -q '"database": *"ok"' && ok "grafana-api.sh reaches Grafana"
echo "READY — next: Step 1"
START_SH
mv ~/codekerdos/labs/0804/start-lab.sh.tmp ~/codekerdos/labs/0804/start-lab.sh && chmod +x ~/codekerdos/labs/0804/start-lab.sh && ~/codekerdos/labs/0804/start-lab.sh
```

</details>

✅ **Checkpoint:** `the shop is scraped (2 api pods)`, the two files, `grafana-api.sh reaches Grafana`, `READY`.

> 🔐 `grafana-api.sh` passes the password to `curl` on standard input (`--config -`), so it never shows up in `ps` or your shell
> history.

---

### ⭐ Step 1 — A Panel by Hand (once)

Everyone should click through Grafana once, to know what a dashboard is made of.

```bash
~/codekerdos/labs/obs-ui.sh start
```

1. In Grafana (http://localhost:3000), open **Connections → Data sources → Prometheus**. The chart created it for you: URL
   `http://kps-prometheus.monitoring:9090/`, UID `prometheus`. Click **Test**: *Successfully queried the Prometheus API*.
2. **Dashboards → New → New dashboard → Add visualization → Prometheus**.
3. Switch the query editor from **Builder** to **Code** and enter:
   `sum by (status) (rate(http_requests_total{namespace="shop", route="/api/products"}[$__rate_interval]))`
4. In **Options**, set **Legend** to `{{status}}`. On the right: title `Product requests per second`, unit **requests/sec (rps)**.
5. **Save dashboard** with the title `My first dashboard`.

Now export it with the API (the same JSON the **Export** button gives you) and look at what you made:

```bash
source ~/codekerdos/labs/p8-env.sh
DUID=$(~/codekerdos/labs/grafana-api.sh '/api/search?query=My%20first%20dashboard' | python3 -c 'import json, sys; print(json.load(sys.stdin)[0]["uid"])')
~/codekerdos/labs/grafana-api.sh "/api/dashboards/uid/$DUID" | python3 -c 'import json, sys; json.dump(json.load(sys.stdin)["dashboard"], sys.stdout, indent=1)' \
  > observability/dashboards/first-dashboard.json
grep -cE '"(expr|title|unit|gridPos)"' observability/dashboards/first-dashboard.json
python3 -c 'import json; d=json.load(open("observability/dashboards/first-dashboard.json")); print(d["panels"][0]["targets"][0]["expr"])'
git add observability/dashboards/first-dashboard.json && git commit -qm "OB-8041: my first dashboard, exported" && git push -q
```

| What you see in the JSON | The lesson |
|---|---|
| Panel `gridPos`, `fieldConfig`, `targets[].expr` | A dashboard is just JSON: panels, positions, queries, units |
| `id`, `version`, `uid` that Grafana generated | Click-built dashboards drift: change one in the UI and the JSON in Git is already stale |
| Hundreds of lines for one panel | Nobody reviews that by hand: you want a **generator** (Step 4) |

✅ **Checkpoint:** a graph with one line `200` at about 2 requests per second; `first-dashboard.json` committed, its expression
printed.

---

### ⭐ Step 2 — Recording Rules for the SLI

The SLI is "the share of product requests that failed". Four dashboards and five alerts will need it, over four windows. Compute it
**once**, in Prometheus, as recording rules:

```bash
source ~/codekerdos/labs/p8-env.sh
less observability/rules/shop-slo.yaml
kubectl apply -f observability/rules/shop-slo.yaml
sleep 45
P=~/codekerdos/labs/promq.sh
$P '{__name__=~"shop:.+"}'
$P 'shop:sli_errors:ratio_rate5m'
$P 'shop:http_request_duration_seconds:p95_5m'
git add observability/rules/shop-slo.yaml && git commit -qm "OB-8042: SLI recording rules" && git push -q
```

| Rule | Why it's written like that |
|---|---|
| Name `level:metric:operations` (`shop:sli_errors:ratio_rate5m`) | The Prometheus naming convention: who aggregates, what, how. You can read the query from the name |
| `route="/api/products"` only | The SLI measures what customers use; health checks and `/metrics` aren't customers |
| `status=~"5.."` counts as bad, 4xx don't | A 404 is the customer's mistake, a 500 is ours |
| `(… or vector(0))` around the errors | Until the first 5xx ever, the error series **doesn't exist**, and `nothing / something` is empty, not 0. The dashboard would say "No data" on a perfect day |
| Windows 5m, 30m, 1h, 6h | Multi-window burn-rate alerts (lab 0805) compare a long and a short window |
| `labels: release: kps` | Same selector story as ServiceMonitors: no label, no rules |

✅ **Checkpoint:** six series named `shop:…`; `shop:sli_errors:ratio_rate5m` is `0`; p95 a few milliseconds. In the Prometheus UI,
**Status → Rule health** shows group `shop.slo.rules` with every rule `OK`.

---

### ⭐ Step 3 — Do the SLO Maths

```bash
cat > ~/codekerdos/labs/0804/slo.md <<'EOF'
# SLO for the product list (lab 0804)
SLI: share of GET /api/products requests answered without a 5xx, measured at the API
SLO: 99.5 % over a rolling 30 days
1. Error budget in minutes of full outage per 30 days: <answer>
2. At 2 requests per second, how many failed requests does the budget allow in 30 days? <answer>
3. A burn rate of 14.4 means the whole 30-day budget is gone after how many hours? <answer>
4. With 3 % of requests failing, what is the burn rate? <answer>
EOF
vim ~/codekerdos/labs/0804/slo.md
```

Check your arithmetic in Python, not in your head:

```bash
python3 -c 'm=30*24*60; print("budget minutes", m*0.005); print("failed requests", 2*30*24*3600*0.005); print("hours at 14.4x", 30*24/14.4); print("burn at 3 %", 0.03/0.005)'
```

✅ **Checkpoint:** `216` minutes, `25920` requests, `50` hours, burn rate `6`. Write these into `slo.md`.

| Why 99.5 % and not 99.99 %? | |
|---|---|
| Users can't tell 99.99 % from 99.9 % through their own Wi-Fi | Over-reliability costs speed: every deploy becomes a risk |
| The budget is a **tool**: while it lasts, ship features; when it's spent, spend time on reliability | That's the deal between product and operations (Google SRE) |

---

### ⭐ Step 4 — The Team Dashboard, as Code

The generator writes the JSON. You review the **Python** in pull requests (13 short lines of panels), not thousands of lines of JSON.

```bash
source ~/codekerdos/labs/p8-env.sh
less observability/dashboards/build-shop-red.py
python3 observability/dashboards/build-shop-red.py
kubectl create configmap dashboard-shop-red -n monitoring --from-file=observability/dashboards/shop-red.json --dry-run=client -o yaml \
  | kubectl label --local -f - grafana_dashboard=1 -o yaml | kubectl apply -f -
sleep 30
~/codekerdos/labs/grafana-api.sh /api/dashboards/uid/ob-shop-red | python3 -c 'import json, sys; d=json.load(sys.stdin)["dashboard"]; print(d["title"], "·", len(d["panels"]), "panels")'
git add observability/dashboards && git commit -qm "OB-8043: shop SLO and RED dashboard as code" && git push -q
```

Open it: **Dashboards → Orbit Bazaar · Shop SLO and RED** (http://localhost:3000/d/ob-shop-red).

| Row | Panels | Built from |
|---|---|---|
| Service level | Availability (1 h), Error budget left (6 h), p95, API pods up | Recording rules: cheap, and identical to what alerts will use |
| RED | Requests by route and status; error ratio vs the fast-burn line (7.2 %); p50/p95/p99; the storefront probe | `rate(…[$__rate_interval])` |
| Saturation (USE) | CPU and memory per shop pod, memory against its limit | cAdvisor and kube-state-metrics |

| In the generator | Why |
|---|---|
| `"uid": "ob-shop-red"` | A fixed UID gives a stable URL to put in alerts and runbooks |
| `DS = {"uid": "prometheus"}` | Refers to the data source by UID, so the dashboard works on any Grafana with that data source |
| `[$__rate_interval]` | Grafana picks a window of at least 4 scrape intervals, whatever the zoom level |
| The sidecar label `grafana_dashboard: "1"` | Any namespace (`searchNamespace: ALL` in `kps-values.yaml`); edits in the UI are lost on reload: that's the point |

✅ **Checkpoint:** `Orbit Bazaar · Shop SLO and RED · 13 panels`; in the browser, availability `100%`, error budget left `100%`, a
p95 of a few milliseconds, `2` pods up, both probes at `1`.

---

### ⭐ Step 5 — Spend Some Error Budget

Turn on a small fault through the chaos ConfigMap the chart mounts (the API re-reads it on every request; the kubelet updates the
file within about a minute):

```bash
kubectl create configmap shop-chaos -n shop --from-literal=FAULT_PERCENT=3
sleep 90
P=~/codekerdos/labs/promq.sh
$P 'shop_fault_percent{namespace="shop"}'
$P 'shop:sli_errors:ratio_rate5m'
$P 'shop:sli_errors:ratio_rate5m / 0.005'
```

Watch the dashboard for five minutes: the error ratio rises to about 3 %, availability drops below 99.5 % (orange, then red), the
error budget left falls. Write what you saw:

```bash
cat >> ~/codekerdos/labs/0804/slo.md <<'EOF'
5. With FAULT_PERCENT=3: the 5-minute error ratio was <answer>, the burn rate <answer>, and the budget stat fell to <answer>
EOF
vim ~/codekerdos/labs/0804/slo.md
kubectl delete configmap shop-chaos -n shop
```

✅ **Checkpoint:** `shop_fault_percent` `3` on both pods; the ratio near `0.03`; burn rate near `6`; after deleting the ConfigMap,
`shop_fault_percent` returns to `0` within about a minute.

> 🧠 Burn rate 6 for 5 minutes is not an emergency: it costs a few minutes of a 216-minute budget. Burn rate 6 for **6 hours**
> costs 5 % of the month. That's why lab 0805 alerts on burn rate over two windows, not on "any error".

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 6 — Add a Panel the Right Way  ·  *stretch*

During a rollout you want to see versions change. Add a panel to the **generator**, not in the UI:

```bash
source ~/codekerdos/labs/p8-env.sh
python3 - <<'EOF'
import pathlib
p = pathlib.Path("observability/dashboards/build-shop-red.py")
t = p.read_text()
new = """    timeseries(14, "API pods per version (deploys)", [('count by (version) (shop_build_info{namespace="shop"})', "{{version}}")], 0, 32, w=24, h=6),
]"""
if "shop_build_info" not in t:
    t = t.replace("\n]\ndashboard =", "\n" + new + "\ndashboard =", 1)
    p.write_text(t)
print("panel present:", "shop_build_info" in p.read_text())
EOF
python3 observability/dashboards/build-shop-red.py
kubectl create configmap dashboard-shop-red -n monitoring --from-file=observability/dashboards/shop-red.json --dry-run=client -o yaml \
  | kubectl label --local -f - grafana_dashboard=1 -o yaml | kubectl apply -f -
git diff --stat; git add observability/dashboards && git commit -qm "OB-8044: panel for pods per version" && git push -q
```

✅ **Checkpoint:** `wrote shop-red.json: 14 panels`; the diff shows **one** changed line in the Python and the regenerated JSON;
after a reload the new panel shows `4.0.0` with `2` pods.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "My Dashboard Says No Data"  ·  ~10 min

> 🎫 **Incident OB-8045 · from Ravi:** "I made a 'Checkout health' dashboard for the morning stand-up. The requests panel says
> *No data* most of the time, sometimes a dot appears and vanishes. The shop is fine; your dashboard shows traffic."

Create the problem (Ravi's dashboard, loaded the same way as yours):

```bash
cat > /tmp/ravi-checkout.json <<'EOF'
{"uid": "ravi-checkout", "title": "Ravi · Checkout health", "schemaVersion": 41, "time": {"from": "now-30m", "to": "now"}, "refresh": "30s",
 "panels": [{"id": 1, "type": "timeseries", "title": "Product requests per second", "gridPos": {"x": 0, "y": 0, "w": 24, "h": 9},
   "datasource": {"type": "prometheus", "uid": "prometheus"}, "fieldConfig": {"defaults": {"unit": "reqps"}, "overrides": []},
   "targets": [{"refId": "A", "datasource": {"type": "prometheus", "uid": "prometheus"},
                "expr": "sum(rate(http_requests_total{namespace=\"shop\", route=\"/api/products\"}[15s]))", "legendFormat": "requests"}]}]}
EOF
kubectl create configmap dashboard-ravi-checkout -n monitoring --from-file=ravi-checkout.json=/tmp/ravi-checkout.json --dry-run=client -o yaml \
  | kubectl label --local -f - grafana_dashboard=1 -o yaml | kubectl apply -f -
```

Investigate: open **Ravi · Checkout health** (http://localhost:3000/d/ravi-checkout), then run his query yourself with two windows:

```bash
~/codekerdos/labs/promq.sh 'sum(rate(http_requests_total{namespace="shop", route="/api/products"}[15s]))'
~/codekerdos/labs/promq.sh 'count_over_time(http_requests_total{namespace="shop", route="/api/products", status="200"}[15s])'
~/codekerdos/labs/promq.sh 'count_over_time(http_requests_total{namespace="shop", route="/api/products", status="200"}[1m])'
kubectl get servicemonitor shop-api -n shop -o jsonpath='{.spec.endpoints[0].interval}'; echo
```

1. Why does the panel show nothing most of the time?
2. What's the right window, and why does Grafana's `$__rate_interval` exist?
3. Fix Ravi's dashboard and prove it.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `rate()` needs at least **two samples** inside the window to compute a slope. The shop is scraped every **15 s**, so a 15-second
   window holds one sample most of the time (`count_over_time … [15s]` prints `1`), sometimes two. One sample → no result → *No
   data*; the occasional dot is when two samples happen to fall inside.
2. Use a window of at least **4 × the scrape interval** (1 minute here), so missed scrapes don't create gaps. Grafana's
   `$__rate_interval` computes exactly that (max of 4 × scrape interval and the step + scrape interval), and keeps working when the
   zoom level changes. Hard-coded short windows are the most common cause of "No data" on Prometheus dashboards.
3. Replace the window and reload the ConfigMap:

```bash
sed -i 's/\[15s\]/[$__rate_interval]/' /tmp/ravi-checkout.json
grep -o 'route=\\"/api/products\\"}\[[^]]*\]' /tmp/ravi-checkout.json
kubectl create configmap dashboard-ravi-checkout -n monitoring --from-file=ravi-checkout.json=/tmp/ravi-checkout.json --dry-run=client -o yaml \
  | kubectl label --local -f - grafana_dashboard=1 -o yaml | kubectl apply -f -
~/codekerdos/labs/promq.sh 'sum(rate(http_requests_total{namespace="shop", route="/api/products"}[1m]))'
```

   The grep prints `[$__rate_interval]`; after a reload (30 s) the panel shows a continuous line at about 2 requests per second, the
   same value as the `[1m]` query.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0804/incident.md <<'EOF'
Symptom: <what the panel showed>
Cause:   <why>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0804/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0804/incident.md <<'EOF'
Symptom: Ravi's "Product requests per second" panel showed No data most of the time, with an occasional single dot, while the shop served about 2 requests per second
Cause:   the query used rate(...[15s]) and the shop is scraped every 15 s, so the window usually held one sample; rate() needs at least two
Fix:     replaced [15s] with [$__rate_interval] (at least 4 scrape intervals) and reloaded the ConfigMap; the panel shows a continuous line matching the [1m] query
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0804/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Dashboards come from Git through the sidecar, Terraform's Grafana provider or Grafana's Git sync; UI edits are for drafts only.
- Generators: Grafonnet (Jsonnet) or the Grafana Foundation SDK (Go, Python, TypeScript) instead of a hand-made script.
- SLOs are agreed with the product owner and written down (the SLO document: SLI, target, window, owner, what happens when the
  budget is spent). Tools such as Sloth or Pyrra generate the recording rules and alerts from a short SLO spec.
- One dashboard per service that starts with the SLO, then RED, then USE; drill-down dashboards are linked, not crammed in.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0804
cat > ~/codekerdos/labs/0804/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0804 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0804/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0804; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
gapi() { "$LABS/grafana-api.sh" "$1" 2>/dev/null; }
c_first()   { git -C "$REPO" ls-files --error-unmatch observability/dashboards/first-dashboard.json >/dev/null 2>&1 \
              && python3 -c 'import json, sys; d=json.load(open(sys.argv[1])); sys.exit(0 if "http_requests_total" in json.dumps(d["panels"]) else 1)' "$REPO/observability/dashboards/first-dashboard.json"; }
c_rules()   { [ "$(k get prometheusrule shop-slo -n shop -o jsonpath='{.metadata.labels.release}')" = kps ] \
              && raw "$GHUSER/ob-shop-k8s" observability/rules/shop-slo.yaml | grep -q 'shop:sli_errors:ratio_rate6h'; }
c_sli()     { [ -n "$(pv 'shop:sli_errors:ratio_rate5m')" ] && [ -n "$(pv 'shop:sli_errors:ratio_rate1h')" ] && [ -n "$(pv 'shop:http_request_duration_seconds:p95_5m')" ]; }
c_dash()    { [ "$(k get configmap dashboard-shop-red -n monitoring -o jsonpath='{.metadata.labels.grafana_dashboard}')" = 1 ] \
              && [ "$(gapi /api/dashboards/uid/ob-shop-red | pj 'len(d["dashboard"]["panels"])')" -ge 13 ]; }
c_dashgit() { raw "$GHUSER/ob-shop-k8s" observability/dashboards/build-shop-red.py | grep -q 'ob-shop-red' && raw "$GHUSER/ob-shop-k8s" observability/dashboards/shop-red.json | grep -q '"uid": "ob-shop-red"'; }
c_slo()     { filled "$DIR/slo.md" && grep -q '216' "$DIR/slo.md" && grep -q '25[ ,]\?920' "$DIR/slo.md" && grep -qE '(^|[^0-9])50([^0-9]|$)' "$DIR/slo.md" \
              && grep -qE '^4\..*[^0-9.]6([^0-9]|$)' "$DIR/slo.md" && grep -qE '^5\. ' "$DIR/slo.md"; }
c_spent()   { [ "$(pv 'max_over_time(shop_fault_percent{namespace="shop"}[24h])')" = 3 ] && ! k get configmap shop-chaos -n shop >/dev/null 2>&1 \
              && [ "$(pv 'max(shop_fault_percent{namespace="shop"})')" = 0 ]; }
c_ravi()    { gapi /api/dashboards/uid/ravi-checkout | grep -q 'rate_interval' && ! k get configmap dashboard-ravi-checkout -n monitoring -o yaml | grep -q '\[15s\]'; }
c_incident(){ incident "$DIR/incident.md"; }
c_panel()   { raw "$GHUSER/ob-shop-k8s" observability/dashboards/build-shop-red.py | grep -q 'shop_build_info' && [ "$(gapi /api/dashboards/uid/ob-shop-red | pj 'len(d["dashboard"]["panels"])')" -ge 14 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "first-dashboard.json exported and committed"         "Step 1" c_first
check 10 core    "PrometheusRule shop-slo loaded and in Git"           "Step 2" c_rules
check 10 core    "SLI recording rules return data"                     "Step 2: (… or vector(0)) keeps them non-empty" c_sli
check 15 core    "Dashboard ob-shop-red loaded by the sidecar"         "Step 4: the ConfigMap needs label grafana_dashboard=1" c_dash
check 5  core    "Generator and JSON committed"                        "Step 4: git add observability/dashboards" c_dashgit
check 15 core    "slo.md: 216 min, 25 920 requests, 50 h, 6, Step 5"   "Steps 3 and 5" c_slo
check 10 core    "Budget spent with FAULT_PERCENT=3, then fault off"    "Step 5: create, wait, then delete shop-chaos" c_spent
check 10 core    "Ravi's dashboard uses \$__rate_interval"             "Fix-it, question 3" c_ravi
check 15 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 5  stretch "Pods-per-version panel added in the generator"       "Step 6" c_panel
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0804/verify.sh.tmp ~/codekerdos/labs/0804/verify.sh && chmod +x ~/codekerdos/labs/0804/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0804/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0804/verify.sh
```

| Check | Points |
|---|---|
| The hand-built panel, exported | 10 |
| Recording rules | 20 |
| The dashboard as code | 20 |
| SLO maths and the budget experiment | 25 |
| Fix-it and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0804/verify-result.txt`
2. `slo.md` and `incident.md` from `~/codekerdos/labs/0804`
3. A screenshot of **Orbit Bazaar · Shop SLO and RED** during Step 5 (error ratio up, budget falling)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Dashboard doesn't appear in Grafana | ConfigMap missing the label, or not valid JSON | `kubectl get cm -n monitoring -l grafana_dashboard=1`; `kubectl logs -n monitoring deploy/kps-grafana -c grafana-sc-dashboard` |
| Panels: *Datasource prometheus was not found* | Data source UID differs | `grafana-api.sh /api/datasources` shows the UID; kps names it `prometheus` |
| Recording rules missing | No `release: kps` label, or YAML error | `kubectl get prometheusrule -n shop --show-labels`; **Status → Rule health** in Prometheus |
| Availability shows `No data` | Rules without `or vector(0)` (an older copy) | Use the file from Step 0 and apply again |
| `shop_fault_percent` stays `0` | The kubelet hasn't refreshed the mounted ConfigMap yet | Wait up to 2 minutes; `kubectl exec -n shop deploy/shop-api -- cat /etc/shop-chaos/FAULT_PERCENT` |
| `grafana-api.sh` hangs | Port 13000 in use, or Grafana down | `kubectl get pods -n monitoring -l app.kubernetes.io/name=grafana`; free the port |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep your dashboard and rules. Remove Ravi's dashboard:

```bash
kubectl delete configmap dashboard-ravi-checkout -n monitoring
kubectl delete configmap shop-chaos -n shop --ignore-not-found
~/codekerdos/labs/obs-ui.sh stop
rm -f ~/codekerdos/labs/0804/start-lab.sh /tmp/ravi-checkout.json
~/codekerdos/labs/k8s-pause.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- SLI = good events / all events, as users see them; SLO = the target; error budget = what's allowed to fail.
- Recording rules compute shared queries once, with readable names; dashboards and alerts reuse them.
- Dashboards are code: a generator in Git, a ConfigMap with `grafana_dashboard=1`, a fixed UID; UI edits are drafts.
- `rate()` needs two samples: use windows ≥ 4 × the scrape interval, or `$__rate_interval` in Grafana.
- Guard ratios against missing series (`or vector(0)`), or a perfect day looks like "No data".

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Grafana folders, teams and permissions; single sign-on
- Templating variables (namespace, pod pickers) and dashboard links
- SLO tools (Sloth, Pyrra) and request-based vs window-based SLOs

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Grafana: dashboards](https://grafana.com/docs/grafana/latest/dashboards/) · [Prometheus data source and `$__rate_interval`](https://grafana.com/docs/grafana/latest/datasources/prometheus/query-editor/) · [Dashboard JSON model](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/view-dashboard-json-model/)
- [Recording rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/) · [Rule naming](https://prometheus.io/docs/practices/rules/)
- [Google SRE workbook: Implementing SLOs](https://sre.google/workbook/implementing-slos/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0805 — Alerts That Matter, Routed to Slack](../session-48-alerting-incidents/0805-alerting-slack.md)
