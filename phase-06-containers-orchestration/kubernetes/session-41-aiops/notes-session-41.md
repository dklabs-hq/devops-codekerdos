# Session Notes — Session 41: AI Insight: AIOps and Log Anomalies

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 6 · Containers & Orchestration (Kubernetes) | 41 of 42 (13 of 14 in the Kubernetes track) | [0616](0616-aiops-log-anomalies.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

**AIOps** turns logs into numbers per minute, learns what **normal** looks like, flags minutes that are far from normal (a **robust
z-score**) and log messages never seen before, connects them with **what changed just before**, and only then lets an AI write a
summary from a **redacted** report, which a person **checks against the data**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Quiz 38 recap; "we hear about problems from customers" |
| 0:10–0:25 | Step 1: the API's JSON logs; count requests, statuses and p95 instead of reading |
| 0:25–0:45 | Step 2: read the detector: buckets, median, MAD, z > 3.5, new messages, events, redaction |
| 0:45–1:00 | Step 3: a baseline of normal traffic: no anomalies is the right answer |
| 1:00–1:20 | Step 4: the sale-rush drill: errors and slow requests; the report finds when and what changed |
| 1:20–1:35 | Step 5: a redacted prompt, the AI summary, `ai-check.md`: each claim marked proven or not |
| 1:35–1:55 | Fix-it: the AI blames the database; the data says a ConfigMap change |
| 1:55–2:00 | `verify.sh`; Cleanup |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Structured logs** | One JSON object per line: `status`, `ms`, `path`, `pod`, `msg` | Text you can count |
| **Signals per minute** | Requests, 5xx count, error rate, p95 latency | The "golden signals" from logs |
| **Baseline** | Earlier normal minutes | Needs enough history (`MIN_HISTORY`) |
| **Robust z-score** | (value − median) / (1.4826 × MAD) | Outliers don't drag the median or MAD |
| **Thresholds** | z > 3.5, and at least `MIN_REQUESTS` requests | Avoids alarms on quiet minutes |
| **New messages** | Log text never seen in the baseline | Often the best clue |
| **Correlation** | Events and changes just before the first anomaly | Correlation ≠ cause, but it's where to look |
| **Redaction** | Remove pod names, IPs, tokens, emails before AI | Share aggregates, never raw logs or Secrets |
| **Verify the AI** | Every claim checked against the report and the cluster | AI summaries can sound sure and be wrong |

![AIOps pipeline](images/0616-aiops.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `kubectl logs -n <ns> -l app=api --prefix --since=30m --tail=-1` | All logs from every API pod, labelled |
| `kubectl get events -n <ns> --sort-by=.lastTimestamp` | What changed, in order |
| `collect rush` | The lab helper: logs + events to files, then the report (`report-rush.md`) |
| `log-anomaly.py logs-rush.txt --events events-rush.json` | Report anomalies and the events before them (exit 2 = anomalies) |
| `log-anomaly.py … --redact` | The same report, safe to share |
| `kubectl get configmap <c> -o yaml` | Who changed what (annotations, data) |
| `kubectl create cronjob …` / a CronJob manifest | Run the detector in the cluster (stretch) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Mean and standard deviation on data with spikes | The spike raises the average and hides itself | Median and MAD |
| Fixed thresholds ("alert above 100 errors") | Noisy at peak, blind at night | Compare with the baseline (rates, not counts) |
| Pasting raw logs into an AI | Leaks names, IPs, tokens | Redacted aggregates only |
| Acting on the AI's root cause | Raising `max_connections` for a ConfigMap typo | Prove each claim with data |
| Ignoring "what changed" | Hours of guessing | Events, rollouts, config diffs first |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Logs shipped to Loki, Elasticsearch or CloudWatch; metrics in Prometheus; alerts on error budgets (SLOs) rather than on single lines.
- Built-in anomaly detection (CloudWatch Anomaly Detection, Datadog Watchdog, Grafana ML) does the same median-style baselining at
  scale, with seasonality (Monday 9 am ≠ Sunday 3 am).
- AI assistants in incident tools draft timelines and summaries; humans approve the root cause and the actions.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Summarise, Then Prove

```bash
source ~/codekerdos/labs/0616/env.sh
log-anomaly.py logs-rush.txt --events events-rush.json --redact > /tmp/redacted.md
```

```text
Here is a redacted anomaly report from a Kubernetes API. Write a 5-line incident summary: what happened, when, the most likely cause, and the evidence for each claim. Say "unknown" where the report doesn't show it.
```

**Prove it:** copy every claim into `ai-check.md` with ✅ (the report shows it) or ❌ (it doesn't). Typical AI errors: a cause the data
never mentions (the database, memory), an invented duration, or ignoring the events listed just before the first anomaly.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What is AIOps? Which parts would you automate, and which would you keep for humans?
2. Why use the median and MAD rather than the mean and standard deviation for anomaly detection?
3. What signals would you derive from API logs?
4. An AI assistant gives you a confident root cause. How do you decide whether to believe it?
5. What must be removed before logs leave your company?
6. How would you run a detector inside the cluster with least privilege?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Logging architecture](https://kubernetes.io/docs/concepts/cluster-administration/logging/) · [kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/) · [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
- [Codekerdos AI guidelines](../../../ai-guidelines.md)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 42 — **Mini Project 5B**: Orbit Bazaar's shop on Kubernetes, packaged with Helm.
