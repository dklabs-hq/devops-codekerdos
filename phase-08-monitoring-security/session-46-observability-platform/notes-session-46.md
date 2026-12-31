# Session Notes — Session 46: Observability and the Platform

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 8 · Monitoring, Logging & Security | 46 of 53 (1 of 8 in Phase 8) | [0801](0801-cluster-for-observability.md) · [0802](0802-prometheus-stack.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

You rebuild the kops cluster **inside a credit budget** (a credit check, a gross-cost budget, a nightly auto-pause), then install
**kube-prometheus-stack** from Git with its secret outside Git, reach Prometheus, Grafana and Alertmanager **only through
port-forwards**, and learn to ask the cluster questions in **PromQL**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Why observability: monitoring vs observability, the three pillars (metrics, logs, traces), the cost of not knowing |
| 0:10–0:45 | 0801 Steps 0–3: credits, the cluster with kops, the budget on **gross** usage, `k8s-autopause.sh on` |
| 0:45–0:55 | 0801 Steps 4–5 and Fix-it: the platform and the shop from Git; a Pending pod and right-sized requests |
| 0:55–1:25 | 0802 Steps 0–2: the stack from a values file, the Grafana password in a Secret, the three UIs on localhost |
| 1:25–1:45 | 0802 Step 3: ten PromQL queries, golden signals, RED and USE |
| 1:45–1:55 | 0802 Fix-it: Traefik's ServiceMonitor without `release: kps` |
| 1:55–2:00 | Both `verify.sh`; `k8s-pause.sh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Staying inside the credits

| Concept | What it means | Remember |
|---|---|---|
| **Credit check** | `aws freetier get-account-plan-state`: plan type, status, credits left, expiry | The start block stops below US$40 |
| **Budget on gross usage** | `IncludeCredit=false`: the budget measures what you **use**, not what you **pay** | With credits, a normal budget shows US$0 until it's too late |
| **Auto-pause** | EventBridge Scheduler sets both Auto Scaling groups to 0 at 23:30 IST | A forgotten cluster costs a night of disks, not a night of servers |
| **Requests vs allocatable** | The scheduler places pods by **requests** against what each node offers | `Insufficient memory` = requests don't fit, whatever the actual use |

![The Phase 8 cluster and its cost guards](images/0801-observability-cluster.svg)

### The monitoring stack

| Concept | What it means | Remember |
|---|---|---|
| **Pull model** | Prometheus scrapes `/metrics` from targets | `up == 0` is a signal in itself |
| **Operator + CRDs** | `ServiceMonitor`, `PrometheusRule`, `Probe` become Prometheus config | Selected by label: `release: kps` |
| **Counter / gauge / histogram** | Only goes up / goes up and down / buckets of observations | `rate()` for counters, `histogram_quantile()` for buckets |
| **Golden signals** | Latency, traffic, errors, saturation | What users feel |
| **RED / USE** | Rate, Errors, Duration (services) · Utilisation, Saturation, Errors (resources) | Dashboards start here |

![kube-prometheus-stack](images/0802-prometheus-stack.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

The full list is in the [monitoring, logging and security cheat sheet](cheatsheet-observability-security.md).

| Command | What it does |
|---|---|
| `aws freetier get-account-plan-state --region us-east-1` | Plan, status, credits left |
| `~/codekerdos/labs/k8s-cost.sh` · `k8s-pause.sh` · `k8s-resume.sh` · `k8s-autopause.sh on\|off` | What's running and what it costs · stop and start the servers · the nightly pause |
| `helm upgrade --install kps prometheus-community/kube-prometheus-stack --version 96.9.5 -n monitoring -f …` | Install or update the stack, pinned, from a values file |
| `~/codekerdos/labs/obs-ui.sh start\|stop` | Port-forwards to Prometheus 9090, Alertmanager 9093, Grafana 3000 (later Kibana 5601) |
| `~/codekerdos/labs/promq.sh '<PromQL>'` | A query from the terminal |
| `kubectl get prometheus -n monitoring kps-prometheus -o jsonpath='{.spec.serviceMonitorSelector}'` | Which ServiceMonitors this Prometheus loads |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| A budget that includes credits | It stays at US$0 while you burn the credits | `IncludeCredit=false` (lab 0801) |
| Leaving the cluster running overnight | About US$8 a night | `k8s-pause.sh`; the auto-pause as a safety net |
| `type: LoadBalancer` for Grafana "to share it" | An admin login on the internet | Port-forward; production: SSO behind an authenticating proxy |
| The Grafana password in `values.yaml` | It's in Git and in Helm's release history | `admin.existingSecret` from a Secret made with `kubectl` |
| A ServiceMonitor without `release: kps` | Silently ignored: no error, no target | Check the selector; add the label |
| Ignoring always-red targets (scheduler, etcd on kops) | People learn to ignore red | Turn off scrapes that can't work |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Long-term metrics with Thanos/Mimir or Amazon Managed Service for Prometheus; two Prometheus replicas; Alertmanager in a cluster.
- Cost guardrails are automated per account: budgets with actions, scheduled scale-downs for non-production, tag policies.
- Chart upgrades are planned: CRDs first, read the release notes, try in staging.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Explain a PromQL Query

```text
Explain this PromQL in plain words, then say what it would return if no request has ever failed:
sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))
```

**Prove it:** run the query with `promq.sh`. If the AI says "0" for a healthy service, check: an empty numerator gives **no
data**, not 0 (lab 0804 fixes it with `or vector(0)`). Share queries and metric names, never target addresses or tokens.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Monitoring vs observability: what's the difference, and what are the three pillars?
2. Pull vs push: why does Prometheus pull, and what does `up` tell you?
3. When do you use `rate()` and when not? What does `histogram_quantile` need?
4. How does the Prometheus Operator decide which ServiceMonitors to load?
5. How do you keep a lab or non-production cluster from exhausting a budget, when credits hide the cost?
6. RED vs USE: which for a service, which for a node, and why?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Prometheus overview](https://prometheus.io/docs/introduction/overview/) · [PromQL basics](https://prometheus.io/docs/prometheus/latest/querying/basics/) · [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
- [AWS Free Tier plans](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier.html) · [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) · [EventBridge Scheduler universal targets](https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-targets-universal.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 47 — **Metrics for the app**: instrument the API, a synthetic probe, dashboards as code and an SLO.
