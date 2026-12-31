# Session Notes — Session 47: Metrics for the App

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 8 · Monitoring, Logging & Security | 47 of 53 (2 of 8 in Phase 8) | [0803](0803-instrument-the-app.md) · [0804](0804-dashboards-slos.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

The API learns to describe itself (**RED metrics on `/metrics`**, bounded labels, a request ID), Prometheus scrapes it through a
**ServiceMonitor and a NetworkPolicy**, a **blackbox probe** checks it like a customer, and the numbers become an **SLO** with an
error budget on a **dashboard built from code**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:25 | 0803 Steps 0–2: steady traffic; instrument the code (counter, histogram, info gauge, request ID); release 4.0.0 through CI |
| 0:25–0:50 | 0803 Steps 3–5: chart 1.1.0 (ServiceMonitor, NetworkPolicy, Service label), RED in PromQL, the blackbox probe |
| 0:50–1:00 | 0803 Fix-it: the cardinality explosion and `sampleLimit` |
| 1:00–1:20 | 0804 Steps 1–3: a panel by hand and its JSON; recording rules; SLO maths |
| 1:20–1:40 | 0804 Steps 4–5: the dashboard generator and ConfigMap; spending error budget |
| 1:40–1:52 | 0804 Fix-it: `rate(…[15s])` and `$__rate_interval` |
| 1:52–2:00 | Both `verify.sh`; `k8s-pause.sh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Instrumentation

| Concept | What it means | Remember |
|---|---|---|
| **`/metrics`** | The app's own numbers in Prometheus text format | `# HELP` and `# TYPE` lines, then samples |
| **Bounded labels** | Label values from a small known set: route templates, status codes, versions | Never IDs, URLs, emails: each value is a new series |
| **Cardinality** | The number of distinct series | Prometheus memory grows with it; `sampleLimit` refuses explosive scrapes |
| **ServiceMonitor** | "Scrape this Service's port at this path" | Selects **Services** by label; Prometheus must pass the NetworkPolicy |
| **Blackbox probe** | An outside-in check: does the page load? | `probe_success`, `probe_http_status_code`, job `probe/<ns>/<name>` |

![Instrumenting the shop](images/0803-instrument-app.svg)

### Dashboards and SLOs

| Concept | What it means | Remember |
|---|---|---|
| **SLI / SLO / error budget** | Good ÷ all events · the target · what may fail | 99.5 % over 30 days = 216 minutes of outage |
| **Burn rate** | Budget speed; 1 = exactly on budget | 14.4 = a month's budget in ~2 days |
| **Recording rule** | A query stored as a new series every interval | `level:metric:operations`; shared by dashboards and alerts |
| **`or vector(0)`** | A default when a series doesn't exist yet | Otherwise a perfect day shows "No data" |
| **Dashboard as code** | JSON from a generator, in a ConfigMap with `grafana_dashboard=1` | Fixed UID; UI edits are drafts |
| **`$__rate_interval`** | Grafana's safe `rate()` window | At least 4 × the scrape interval |

![Dashboards as code and an SLO](images/0804-dashboards-slo.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `curl -s localhost:18080/metrics \| grep ^http_` | Look at the app's metrics locally |
| `helm upgrade shop charts/ob-shop -n shop -f charts/values-shop.yaml --rollback-on-failure` | Roll out chart 1.1.0 safely |
| `promq.sh 'sum by (route, status) (rate(http_requests_total{namespace="shop"}[2m]))'` | RED: rate and errors |
| `promq.sh 'scrape_samples_scraped{namespace="shop"}'` | Series per scrape: the cardinality alarm bell |
| `kubectl create configmap dashboard-x -n monitoring --from-file=x.json --dry-run=client -o yaml \| kubectl label --local -f - grafana_dashboard=1 -o yaml \| kubectl apply -f -` | Ship a dashboard as code |
| `grafana-api.sh /api/dashboards/uid/ob-shop-red` | Read a dashboard through Grafana's API |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| A label from user input (`route="/api/products?session=…"`) | Series explode; the target is refused or Prometheus runs out of memory | Templates, not values; `sampleLimit` as a safety net |
| A ServiceMonitor selecting pod labels | No target | It selects **Services**: label the Service |
| Forgetting the NetworkPolicy from `monitoring` | Targets `context deadline exceeded` | A policy that lets only `monitoring` reach the metrics port |
| `rate(x[15s])` with a 15 s scrape | "No data", dots appearing and vanishing | `$__rate_interval` (or ≥ 1 m) |
| A ratio without `or vector(0)` | "No data" on a perfect day | Guard the numerator |
| Editing the provisioned dashboard in the UI | Lost on the next reload | Change the generator, commit, reload |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Client libraries or OpenTelemetry SDKs instead of hand-written metrics; exemplars link a slow bucket to a trace.
- SLOs agreed with the product owner and written down; tools like Sloth or Pyrra generate rules and alerts from a short spec.
- Synthetic checks from several regions outside the cluster, so DNS, TLS and the load balancer are covered.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Review My Labels

```text
Here are the metric names and label sets of my service (no values). Which labels could have unbounded values, and what would you
use instead?  http_requests_total{method, route, status}  http_request_duration_seconds_bucket{route, le}  shop_build_info{version, mode}
```

**Prove it:** for every label the AI flags, check `count(count by (<label>) (<metric>))` with `promq.sh`: a bounded label has a
small, stable number. Share names and label **keys**, never sample values with user data.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. How do you instrument a service for RED, and which metric types do you use?
2. What is cardinality, how does it hurt Prometheus, and how do you protect it?
3. White-box vs black-box monitoring: why both?
4. Define SLI, SLO and error budget for an API. How many minutes is 99.9 % over 30 days?
5. Why recording rules? How do you name them?
6. A panel says "No data" but the service is fine. Name three causes.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Instrumentation best practices](https://prometheus.io/docs/practices/instrumentation/) · [Histograms](https://prometheus.io/docs/practices/histograms/) · [Recording rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/)
- [Google SRE workbook: Implementing SLOs](https://sre.google/workbook/implementing-slos/) · [Grafana dashboards](https://grafana.com/docs/grafana/latest/dashboards/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 48 — **Alerting and incidents**: tested alerts routed to Slack, then a game day and a postmortem.
