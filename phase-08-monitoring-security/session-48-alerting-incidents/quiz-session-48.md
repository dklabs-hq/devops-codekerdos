# Quiz — Session 48: Alerting and Incidents

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Where does Alertmanager get the Slack webhook URL in lab 0805?

- **A.** From `alertmanager-values.yaml` in Git
- **B.** From an environment variable on your laptop
- **C.** From the Secret `slack-webhook`, mounted into Alertmanager and read with `api_url_file`
- **D.** From Grafana

### Q2 · Apply

`ShopErrorBudgetBurnFast` requires the 5-minute **and** the 1-hour error ratio above 7.2 %. A 2-minute blip of 100 % errors after
a clean hour: does it page?

- **A.** Yes, immediately
- **B.** Yes, after `for: 2m`
- **C.** Only at night
- **D.** No: the 1-hour ratio barely moves (about 3 %), so the condition never holds; a short blip spends little budget

### Q3 · Recall

What does `promtool test rules` do?

- **A.** Checks the YAML syntax only
- **B.** Feeds fake series to your rules and checks which alerts fire, with which labels and text, at given times
- **C.** Sends test alerts to Slack
- **D.** Benchmarks Prometheus

### Q4 · Analyse

After Ravi "tidied" a matcher to `team = "Shop"`, shop alerts arrive in `#platform-alerts` with `[platform]` in front. Why?

- **A.** Matchers are case-sensitive; no route matched `team="shop"`, so the alert fell through to the `severity` route
- **B.** Slack renamed the channel
- **C.** The Secret has the wrong webhook
- **D.** Alertmanager is down

### Q5 · Recall

What does the inhibition rule in lab 0805 do?

- **A.** While `ShopApiDown` fires, the shop's other alerts are muted: they add nothing when the API is down
- **B.** Delays every alert by 5 minutes
- **C.** Drops warnings at night
- **D.** Sends critical alerts twice

### Q6 · Apply

During the game day the database is scaled to 0. What should you do first, as the on-call engineer?

- **A.** Write the postmortem
- **B.** Roll back the Helm release
- **C.** Delete the PersistentVolumeClaim and start fresh
- **D.** Follow the alert's runbook: confirm, find `database error` and `shop-db` at 0, then mitigate by scaling it back to 1

### Q7 · Recall

What makes a postmortem **blameless**?

- **A.** It's never shared
- **B.** Nobody's name appears anywhere
- **C.** It looks for what in the system allowed the failure, and ends in owned, dated actions that change the system, not in "be more careful"
- **D.** It's written by the person who caused it

### Q8 · Analyse

Errors at 35 %, no new Helm release, no `shop-chaos` ConfigMap, the database fine. `shop_fault_percent` is 35. What reveals the
cause fastest?

- **A.** Restarting all pods
- **B.** `helm get manifest shop -n shop | kubectl diff -n shop -f -`: the live Deployment has an env var Helm never set (drift)
- **C.** Scaling the API to 5
- **D.** Reading Grafana's audit log

### Q9 · Apply

You must silence `ShopLatencyHigh` for a 2-hour load test. What's the right way?

- **A.** Delete the rule and re-add it later
- **B.** `amtool silence add alertname=ShopLatencyHigh --duration=2h --comment="OB-…: load test"`, expired when the test ends
- **C.** Mute `#shop-oncall` in Slack
- **D.** Set `for: 2h` on the rule

### Q10 · Analyse

In the CPU storm, the HPA scaled to 5 and `ShopLatencyHigh` didn't fire. What does that tell you?

- **A.** The alert is broken
- **B.** The burner didn't run
- **C.** Autoscaling absorbed most of the storm before p95 stayed above 500 ms for 10 minutes; the alert is for when it can't (and 5 = max, so raise it before the sale)
- **D.** Latency doesn't matter
