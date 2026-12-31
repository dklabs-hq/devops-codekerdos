# Quiz — Session 53: AI Insight and Mini Project 7

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What does `ai-context.sh` put into `context.md` for an AI assistant?

- **A.** Recent log lines and request IDs, so the AI sees real traffic
- **B.** The kubeconfig and the Grafana password
- **C.** The schema only: metric names, types and labels, recording rules, log field names, alert routes
- **D.** A copy of every Secret, redacted with asterisks

### Q2 · Apply

An AI's alert uses `http_request_duration_seconds{route="/api/info", quantile="0.99"} > 0.3`. `promtool check rules` says
SUCCESS. Is it proven?

- **A.** Yes: promtool checked it
- **B.** No: the API exports a histogram (`_bucket` with `le`), there's no `quantile` label, so it can never fire; a unit test with real series and a live query prove it
- **C.** Yes, once it's deployed
- **D.** No: promtool can't read alerts

### Q3 · Recall

Why do the payments routes have to come **before** `severity =~ "critical|warning"` in Alertmanager?

- **A.** Alertmanager sorts routes alphabetically
- **B.** Later routes are ignored after a restart
- **C.** Slack requires it
- **D.** The routing tree is first-match-wins: a payments warning would match the severity catch-all and never reach its own route

### Q4 · Analyse

Ravi merged an AI runbook whose first step is `es.sh DELETE '/filebeat-*'`. CI stayed green. What should have stopped it?

- **A.** A runbook linter in CI on `runbooks/**` that refuses destructive commands unless marked `# DESTRUCTIVE: needs approval`, plus a human review
- **B.** Kibana
- **C.** The Alertmanager route tests
- **D.** Trivy's secret scanner

### Q5 · Recall

What does `observability/install.sh` do with Secrets?

- **A.** It creates them with random values and commits them
- **B.** It checks they exist and stops with a clear message if not; it never creates them, so nothing secret is in Git
- **C.** It reads them from a `.env` file in the repository
- **D.** It ignores them

### Q6 · Apply

Grafana must query Elasticsearch for logs. Which setup follows least privilege?

- **A.** Grafana uses the `elastic` superuser, with `tlsSkipVerify: true` for simplicity
- **B.** Anonymous access to Elasticsearch from the monitoring namespace
- **C.** Kibana's `kibana_system` user
- **D.** A `grafana` user with only `read` and `view_index_metadata` on `filebeat-*`, its password in a Secret, TLS verified with ECK's CA

### Q7 · Recall

What makes `security/EVIDENCE.md` safe to send to a customer?

- **A.** It's generated from tools and checked by `ai-safe.sh` for account IDs, IPs, ARNs, emails, webhooks and tokens before it's committed
- **B.** It's in Markdown
- **C.** It was written by hand carefully
- **D.** It contains no numbers

### Q8 · Analyse

In the drill, the api pods are `0/1 Ready`, their logs are quiet, and the storefront's `/api/products` returns 502. Where is the
cause most visible?

- **A.** In Traefik's logs
- **B.** In the Helm history
- **C.** In the `postgres` container's logs: `password authentication failed for user "shop"` (the readiness probe fails quietly in the API)
- **D.** In the node's kernel log

### Q9 · Apply

The database user's password no longer matches the `db-credentials` Secret. What's the right fix?

- **A.** Roll back the Helm release
- **B.** Set the database password back to the Secret's value from inside the pod (the Secret is the source of truth), then confirm pods become ready
- **C.** Restart the api pods until it works
- **D.** Type a new password into `psql` and the Secret by hand

### Q10 · Analyse

In Part H, why are the workloads removed **before** `kops delete cluster`, and the state store **after**?

- **A.** It's alphabetical
- **B.** kops refuses otherwise for no reason
- **C.** Deleting Services and namespaces first removes their load balancers and volumes cleanly; kops needs its state store to know what to delete, so the bucket goes last
- **D.** To save time
