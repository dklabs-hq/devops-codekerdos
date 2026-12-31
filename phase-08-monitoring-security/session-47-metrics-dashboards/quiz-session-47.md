# Quiz — Session 47: Metrics for the App

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Why does the API label unknown paths as `route="other"` instead of the real path?

- **A.** Prometheus can't store slashes
- **B.** It's faster to type
- **C.** Grafana requires it
- **D.** To keep label values a small, known set: every distinct value is a new time series

### Q2 · Apply

After switching the route label to the full URL, the `shop-api` targets show `sample limit exceeded` and `up` is 0. What protected
Prometheus, and what's the fix?

- **A.** The NetworkPolicy; delete it
- **B.** The ServiceMonitor's `sampleLimit` refused the scrape; put the label back to route templates and restart the API
- **C.** The PodDisruptionBudget; scale up
- **D.** Grafana; reload the dashboard

### Q3 · Recall

What does a `ServiceMonitor` select?

- **A.** Kubernetes Services by their labels, then scrapes their endpoints' named port
- **B.** Pods by name
- **C.** Nodes by zone
- **D.** Namespaces only

### Q4 · Analyse

Prometheus finds the new `shop-api` targets, but they show `context deadline exceeded`. The pods are healthy and answer
`/metrics` locally. What's missing?

- **A.** A Grafana dashboard
- **B.** The `release: kps` label
- **C.** A NetworkPolicy that lets pods from the `monitoring` namespace reach port 8080 in `shop` (default deny blocks the scrape)
- **D.** A recording rule

### Q5 · Recall

What does the SLO 99.5 % over 30 days allow as full outage?

- **A.** 43 minutes
- **B.** 7.2 hours
- **C.** 216 minutes
- **D.** 5 minutes

### Q6 · Apply

Before any request has ever failed, `shop:sli_errors:ratio_rate5m` would be **empty** without a guard. Why, and what's the guard?

- **A.** There's no series with `status=~"5.."` yet, so the numerator is empty and so is the division; `(… or vector(0))` around the errors
- **B.** Prometheus deletes zeros; use `absent()`
- **C.** Recording rules can't divide; use Grafana
- **D.** The scrape interval is too long; use 5 s

### Q7 · Recall

How does a dashboard get into Grafana in lab 0804?

- **A.** Clicked in the UI and saved
- **B.** Imported from grafana.com each time
- **C.** Copied into the Grafana pod with `kubectl cp`
- **D.** Generated JSON in a ConfigMap labelled `grafana_dashboard=1`, loaded by Grafana's sidecar

### Q8 · Analyse

Ravi's panel uses `rate(http_requests_total[15s])`; the shop is scraped every 15 s. Why does it show "No data" most of the time?

- **A.** The metric doesn't exist
- **B.** `rate()` needs at least two samples in the window, and a 15-second window usually holds one
- **C.** Grafana caches old data
- **D.** The shop is down

### Q9 · Apply

The error ratio is 3 % for 5 minutes. With an SLO of 99.5 %, what's the burn rate, and is it an emergency?

- **A.** 0.6; never
- **B.** 60; page everyone
- **C.** 3; only if it's at night
- **D.** 6; not by itself: 5 minutes at 6× spends a few minutes of a 216-minute budget (lab 0805 alerts on burn rate over windows)

### Q10 · Analyse

Why does lab 0803 add a blackbox probe when the API already exports its own metrics?

- **A.** The blackbox exporter is faster
- **B.** The API's metrics are inaccurate
- **C.** When the pods are down or unreachable, they can't report anything; an outside-in check measures what customers see, end to end
- **D.** ServiceMonitors need a probe to work
