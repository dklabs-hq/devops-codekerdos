# Quiz — Session 39: AI Insight: AIOps and Log Anomalies

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What does **AIOps** mean in this session?

- **A.** Software that watches operational data, learns normal behaviour, flags what isn't normal and helps people explain it
- **B.** Letting an AI deploy to production without review
- **C.** Running AI models on Kubernetes
- **D.** Replacing on-call engineers with a chatbot

### Q2 · Apply

Why does the detector use the **median** and **MAD** instead of the mean and standard deviation?

- **A.** They're faster to compute
- **B.** Kubernetes only exports medians
- **C.** The outliers you're looking for pull the mean up and widen the standard deviation, hiding themselves; the median and MAD barely
  move
- **D.** The mean can't be computed on JSON

### Q3 · Analyse

The baseline run reports **no anomalies**. What should you conclude?

- **A.** The detector is broken
- **B.** The thresholds are too low
- **C.** The logs weren't collected
- **D.** That's correct for normal traffic: a detector that flags normal minutes would be ignored

### Q4 · Recall

Why does the detector skip minutes with fewer than `MIN_REQUESTS` requests?

- **A.** To save memory
- **B.** With very few requests, one error is a huge error rate: alarms on quiet minutes would be noise
- **C.** Kubernetes drops logs below that rate
- **D.** Quiet minutes are always normal

### Q5 · Apply

Before asking an AI assistant about the incident, what do you send it?

- **A.** The **redacted** report: aggregates without pod names, IPs, tokens or emails
- **B.** The raw logs from every pod
- **C.** Your kubeconfig, so it can check for itself
- **D.** `kubectl get secret -o yaml`, for context

### Q6 · Recall

What does `--events` add to the report?

- **A.** It deletes old events
- **B.** It sends events to the AI
- **C.** It restarts pods with events
- **D.** The Kubernetes events (rollouts, scaling, restarts, changes) just before the first anomaly: what changed

### Q7 · Analyse

Ravi's AI summary blames an exhausted PostgreSQL pool. The report shows errors on all pods at a steady ~40 %, latency normal, no DB
errors, and a `chaos` ConfigMap change with `FAULT_PERCENT: 40` just before. What do you do?

- **A.** Raise `max_connections` to 500 as the AI says
- **B.** Treat the AI's cause as unproven; the data points to the ConfigMap change. Revert `FAULT_PERCENT` and confirm errors return to
  baseline
- **C.** Scale the API to 10 pods
- **D.** Add read replicas, then look at the logs

### Q8 · Recall

The detector flags log messages "never seen before". Why is that useful?

- **A.** A brand-new message (e.g. a new error text) often names the problem, even when the numbers only just moved
- **B.** New messages mean a new version was deployed
- **C.** It counts how many pods exist
- **D.** It translates logs into English

### Q9 · Apply

You run the detector in the cluster as a CronJob (stretch). What permissions does its ServiceAccount need?

- **A.** `cluster-admin`, to be safe
- **B.** Read Secrets in all namespaces
- **C.** Only `get` and `list` on `pods` and `pods/log`, in that one namespace
- **D.** None: CronJobs run as root

### Q10 · Recall

Which is the right order for the AIOps pipeline you built?

- **A.** Summarise → detect → collect
- **B.** Detect → collect → baseline
- **C.** AI first, data second
- **D.** Collect → structure → baseline → detect → correlate → summarise (and check)
