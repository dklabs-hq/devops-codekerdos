# Answer Key — Mini Project 7: Observe and Secure the Shop

> 🔒 Trainer and grader use only. The lab itself contains every command and answer (Parts A–H, the drill and its solution, the
> stretch); this key is about **running** it live in a 2-hour session, **facilitating the drill**, and **grading** it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Before class (30 minutes)

- Run the whole project once yourself on your own cluster, including the drill and Part H, so you've seen how long `install.sh`
  takes (first run 6–10 minutes if ECK and kps are already there: mostly `helm --wait`; on a fresh cluster 15–20 minutes) and what
  the Overview looks like during the drill.
- Check every learner has finished 0801–0815 (the start block refuses to continue and names the missing lab). The usual gaps:
  `kibana.sh` (0808), `ai/ai-safe.sh` (0815), `ilm-filebeat.json` (0807, Step 5).
- Ask learners to resume their clusters (`k8s-resume.sh`) and sign in (`aws login --remote`, `k8s-login.sh`) **before** the
  session: three nodes take 5 minutes to become `Ready`, and the logging stack another few minutes to go green.
- Tell learners that the session ends with **Part H**: the cluster, the state store, the night schedules and the alert path from
  0812 are deleted. Anyone who hasn't submitted 0801–0815 must do that **first** (verify scripts need the cluster).
- 0815 (≈ 50 minutes) runs first in the same session; start 0816 Part A while 0815's verify runs.

## Running it live (≈ 110 minutes)

| Part | Time | Trainer focus |
|---|---|---|
| 0 · Start | 3 min | Green start block for everyone |
| A · One command | 15 min | Read `install.sh` together on the projector before anyone runs it: secrets checked not created, tests first, pinned versions, idempotent. Ask "what happens on a brand-new cluster?" (it builds everything; only the three Secrets are manual) |
| B · Logs in Grafana | 25 min | The three least-privilege points (user, password, TLS) are the lesson. If a learner's health check fails, it's nearly always the Secret: `kubectl get secret grafana-es -n monitoring -o jsonpath='{.data}' \| python3 -c 'import json,sys; print(list(json.load(sys.stdin)))'` must list `ES_CA` and `ES_PASSWORD` |
| C · Evidence | 15 min | Have two learners read their `EVIDENCE.md` aloud as if they were Kirana's security officer. Which answer would a customer challenge? (Usually 3: the CVE counts in nginx/postgres images) |
| D · Drill | 25 min | See *Facilitating the drill* |
| E · Postmortem + report | 20 min | Postmortem in class, report may be finished at home; **verify.sh before Part H** |
| H · Delete | 10 min | Together on the projector; every check prints nothing |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Facilitating the drill

The drill changes the PostgreSQL user's password **inside the database** to `rotated-<epoch>`, leaving the `db-credentials`
Secret unchanged. Everything that follows is real behaviour:

| Minute | What happens | What learners should see |
|---|---|---|
| 0 | New connections fail authentication; `/readyz` (which connects to the DB) fails | Nothing yet in Slack |
| ~0.5 | Both api pods `0/1 Ready` (readiness every 10 s, 3 failures); the `shop-api` Service has no ready endpoints | `/api/products` → nginx `502`; `/` still `200` |
| ~2–3 | `ShopStorefrontProbeFailing` fires (probe of `/api/products`), or `ShopApiDown` if Prometheus drops the not-ready endpoints (then it inhibits the probe alert) | A critical message in `#shop-oncall` |
| any time | PostgreSQL logs `FATAL:  password authentication failed for user "shop"` every few seconds (readiness probes from 2 pods) | Overview: error log lines from the `postgres` container; Kibana: the same |

- **Don't hint before the Slack message.** Then, if a learner is stuck for 5 minutes: "the api's logs are quiet: which other
  container in `shop` writes logs?" After 10 minutes: "filter the Overview's log panel by container".
- The **trap** learners fall into: restarting the api pods, or rolling back the Helm release. Neither helps (the database still has
  the wrong password). Ask: "what changed, and where is the source of truth for that password?"
- A second trap: "fixing" it by updating the Secret to the new password. That works only if they knew the value (they don't), and
  it's the wrong direction: the Secret is the source of truth, the database was changed behind its back.
- The fix restores the Secret's value from **inside** the pod, so the password never appears in the terminal. If a learner types
  a password by hand in `psql`, point out where it ends up (shell history, the terminal scrollback, possibly a screenshot).
- **Expected impact numbers** for a 10–15 minute drill: storefront check failing 8–14 minutes, a few hundred failed logins,
  `502`s ≈ 2 per second while it lasted (the customers Deployment), one or two shop alerts.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Grading

`verify.sh` gives the 100 core points; the pass mark is 70. Spot-check in the learner's `ob-shop-k8s`:

| Look for | Good sign | Red flag |
|---|---|---|
| `observability/install.sh` | Unchanged from the start block, or improved (an extra check, a summary) and still idempotent | `kubectl create secret … --from-literal` added "to save time"; `--version` removed |
| `observability/grafana-es-values.yaml` | `$ES_PASSWORD` / `$ES_CA` placeholders; `tlsAuthWithCACert: true` | A real password, or `tlsSkipVerify: true` |
| `security/EVIDENCE.md` | Five sections with real output; `✔ … no identifiers` | Account IDs, IP addresses, email addresses; hand-edited numbers |
| `postmortems/mp7-db-login.md` | Root cause = DB password changed outside the Secret; detection timing; an action on readiness logging, one on secret rotation, one on access control | "Database issue, restarted"; blame on a person; actions without owners or dates |
| `mp7-report.md` | Their own words about choices (why 99.5 %, why burn rates, why read-only users, what retention costs) | Copied lab tables; placeholders |
| `timeline.md` | Six timed events, with the log line found in Kibana or the Overview | A fix logged before the first alert (they read the drill block) |

**A strong postmortem's action items** (any three of these, owned and dated, earn full marks): log readiness failures in the API
with the error class (detect); a log rule for `password authentication failed` (detect, the stretch); rotate database credentials
only through a secrets manager that updates DB and Secret together (prevent); restrict `kubectl exec` into the database pod to the
platform role (prevent); a runbook entry for `ShopStorefrontProbeFailing` that says "check the database's logs" (mitigate).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Common problems in class

| Problem | Fix |
|---|---|
| `install.sh` stops at `am-test.sh` | The learner changed routes since 0815 without updating tests; read the `✖` line, fix in Git |
| `install.sh` hangs at "Elasticsearch green" | A worker is short of memory (a leftover `burner` from 0806, or Prometheus grew). `kubectl describe pod logs-es-default-0 -n logging`; delete leftovers |
| Grafana data source `401` | The ES user was created twice with different passwords (Part B run twice): run the user and Secret commands together once more, `kubectl rollout restart deploy/kps-grafana -n monitoring` |
| Overview's Elasticsearch panels empty but health OK | Grafana's time range vs Filebeat's lag; or `shop.level` missing because the 0808 Fix-it was never fixed |
| Drill: no alert after 5 minutes | Customers stopped (lab 0803's `loadgen`); or the learner's Alertmanager routes were broken in 0805/0815 and never fixed |
| `evidence.sh`: `code-scanning … 403` | Repository private, or `gh` lacks `security_events`; the line prints `n/a`, acceptable |
| Part H: `kops delete cluster` stuck on the VPC | A load balancer still exists (Traefik's Service wasn't deleted): `aws elbv2 describe-load-balancers`, delete it, re-run |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Discussion questions for the review

1. Kirana asks for a second cluster for staging. What do you run, what do you create by hand, and what must differ? (Expected:
   `install.sh` unchanged; new Secrets with new values; another Slack channel or route; smaller retention; never the same webhook.)
2. Grafana reads logs with a user that can read **all** of `filebeat-*`. Is that least privilege? (Expected: no, for a real
   company: document-level or index-level security per team/namespace, or a separate data view per team; fine for this shop.)
3. The readiness probe hid the cause. Should `/readyz` check the database at all? (Expected: trade-off: yes, so traffic isn't sent
   to pods that can't serve; but log the failure reason, and consider a separate liveness that doesn't depend on the DB.)
4. Your evidence says "GuardDuty: switched off". Would Kirana accept that? What would it cost to keep on? (Expected: a production
   account keeps it on; cost is per million events, typically a few dollars a month for a small account; the decision and its
   owner belong in the evidence.)
