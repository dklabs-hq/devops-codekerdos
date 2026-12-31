# Session Notes — Session 48: Alerting and Incidents

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 8 · Monitoring, Logging & Security | 48 of 53 (3 of 8 in Phase 8) | [0805](0805-alerting-slack.md) · [0806](0806-game-day.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Alerts wake a human only when users hurt: **symptom and burn-rate rules** with owners and runbooks, **unit-tested** with
`promtool`, **routed** by Alertmanager to the right Slack channel (tested with `amtool`, webhooks in a Secret); then a **game day**
breaks the shop on purpose and ends in a **blameless postmortem** with numbers.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:15 | 0805 Steps 0–1: promtool/amtool; a Slack workspace, two channels, two webhooks into a Secret |
| 0:15–0:40 | 0805 Steps 2–4: rules and their tests; routing tested then deployed; test alerts by hand |
| 0:40–0:55 | 0805 Step 5 and Fix-it: a real alert end to end; the case-sensitive matcher |
| 0:55–1:10 | 0806 Steps 0–1: runbooks for every alert |
| 1:10–1:35 | 0806 Steps 2–4: database outage, impact in PromQL, a CPU storm and autoscaling |
| 1:35–1:50 | 0806 Step 5 and Fix-it: the postmortem; drift found with `kubectl diff` |
| 1:50–2:00 | Both `verify.sh`; `k8s-pause.sh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Alerts and routing

| Concept | What it means | Remember |
|---|---|---|
| **Symptom alert** | Fires on what users feel (errors, latency, the site down) | Not on causes like "CPU 90 %" |
| **Multi-window burn rate** | Fast: 14.4× over 1 h **and** 5 m; slow: 6× over 6 h **and** 30 m | Pages quickly for real burns, never for blips |
| **`for:`** | How long a condition must hold before firing | Pending → firing |
| **`promtool test rules`** | Fake series in, expected alerts (and their text) out | Tests run in CI |
| **Routing tree** | First matching route wins; matchers are exact and case-sensitive | `amtool config routes test` |
| **Grouping / inhibition / silence** | Batch related alerts · mute consequences of a bigger alert · mute on purpose for a time | Fewer, better pages |

![Alerts routed to Slack](images/0805-alerting-slack.svg)

### Incidents

| Concept | What it means | Remember |
|---|---|---|
| **Runbook** | Confirm, diagnose, mitigate, close | Linked from every alert's `runbook_url` |
| **Incident roles** | Commander decides, operations acts, communications informs | One person can wear all three, in that order |
| **Mitigation vs root cause** | Restore service first, understand later | Scale the DB back first, ask why later |
| **Blameless postmortem** | Impact in numbers, timeline, causes, owned and dated actions | "Be careful" isn't an action |
| **Drift** | The cluster differs from Git/Helm | `helm get manifest \| kubectl diff -f -` |

![Game day](images/0806-game-day.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `observability/rules-test.sh` | Extract the PrometheusRules, `promtool check` and `test` them |
| `observability/am-test.sh` | `amtool check-config` and route tests |
| `amtool config routes test --alertmanager.url=http://localhost:9093 team=shop severity=critical` | Where would this alert go, live |
| `amtool alert add … --annotation=summary=…` | Fire a test alert |
| `amtool silence add alertname=… --duration=2h --comment=…` · `silence expire …` | Silence on purpose, then end it |
| `helm get manifest shop -n shop \| kubectl diff -n shop -f -` | Changes made outside Helm |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| A webhook URL in a values file | Anyone with the repository can post as you | A Secret, mounted, `api_url_file` |
| `team = "Shop"` | Shop alerts fall through to another route | Exact values; route tests in CI |
| Alerting on every error | Pages for blips; people stop reading | Burn rate over two windows |
| An alert without a runbook | Stress, not information | `runbook_url` for every rule |
| Fixing before the page arrives in a drill | You learn nothing about detection | Wait for the alert; time everything |
| `kubectl set env` in production | Invisible to Git and Helm history | Change values, `helm upgrade`; RBAC and GitOps |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Pages go to a paging tool with schedules and escalation; Slack is for awareness. `Watchdog` feeds a dead man's switch.
- Alert reviews: count pages per week, delete what nobody acted on.
- Game days are announced, scoped, have a stop button; chaos tools (AWS FIS, Chaos Mesh) make them routine.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Draft a Runbook, Then Test It

```text
Draft a runbook for the alert ShopErrorBudgetBurnFast with the sections Confirm, Diagnose, Mitigate, Close. The service runs on
Kubernetes (namespace shop, deployment shop-api, statefulset shop-db). Use only kubectl and PromQL. Mark any step that deletes
data as needing approval.
```

**Prove it:** run every command in the draft against your cluster during the game day; delete steps that don't work; check no step
deletes data without approval (lab 0815 adds a linter). Share only names, never Secret contents or kubeconfig.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What makes a good alert? Give one you'd delete and one you'd keep.
2. Explain multi-window burn-rate alerting with numbers.
3. How do you test alert rules and routing before they ship?
4. Grouping vs inhibition vs silences: when each?
5. Walk through how you'd run an incident from the first page to the postmortem.
6. What is configuration drift, how do you detect it, and how do you prevent it?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) · [Unit testing rules](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/) · [Alertmanager configuration](https://prometheus.io/docs/alerting/latest/configuration/)
- [Google SRE workbook: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/) · [Postmortem culture](https://sre.google/sre-book/postmortem-culture/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 49 — **Central logging with ELK**: Elasticsearch, Kibana and Filebeat with ECK, then fields, KQL and log alerts.
