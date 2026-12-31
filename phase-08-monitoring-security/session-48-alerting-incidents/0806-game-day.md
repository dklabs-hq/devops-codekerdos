# 0806 — Game Day: Break It, Get Paged, Write the Postmortem

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 8 · Monitoring, Logging & Security | 48 · Alerting and incidents | ⭐ Core 55 min · 🚀 Stretch 10 min | 🟢 Nothing extra | Everything from 0802–0805, runbooks in Git, `kubectl diff`, a blameless postmortem |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

A **game day** is a planned, safe failure: you break your own system on purpose, while everyone is awake, to find out whether the
alerts fire, the runbooks help and the team knows what to do. It's cheaper to learn that at 11 a.m. on a Saturday than at 3 a.m.
during a sale.

| Part of today | Real-world name | Output |
|---|---|---|
| Write the runbooks the alerts link to | Operational readiness | `runbooks/*.md` in Git; every `runbook_url` works |
| Inject 1: the database disappears | Chaos experiment (dependency failure) | Alerts in Slack, diagnosis with the runbook, recovery |
| Inject 2: CPU saturation | Chaos experiment (resource exhaustion) | Throttling, autoscaling, latency on the dashboard |
| Write it up | **Blameless postmortem** | `postmortem.md` with impact in numbers, timeline, causes, action items |
| Fix-it: an error nobody planned | A real incident | Find a change that isn't in Git |

| Incident role | Does | Doesn't |
|---|---|---|
| **Incident commander** (IC) | Decides, keeps the timeline, asks "what do we know, what do we try next?" | Type commands |
| **Operations** | Investigates and changes things, says out loud what they're doing | Make changes nobody knows about |
| **Communications** | Updates the thread or status page every 15–30 minutes | Speculate about causes |

On a small team (or alone today) one person wears all three hats, but **in that order of priority**: decide, act, tell.

![Game day loop: write runbooks that every alert links to; inject a failure (database scaled to zero, then CPU saturation through the burn endpoint); alerts arrive in #shop-oncall; the on-call engineer follows the runbook to confirm, diagnose and mitigate; numbers come from Prometheus; a blameless postmortem records impact, timeline, root cause and action items with owners, which feed back into alerts, runbooks and the platform](images/0806-game-day.svg)

### Your scenario

> 🎫 **Ticket OB-8061 · from Meera:** "Before the Diwali sale we rehearse. Database outage and a CPU storm, with real alerts. I want
> runbooks for every alert, and a postmortem for the outage that I could show the CEO."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Write runbooks an on-call engineer can follow half-asleep: confirm, diagnose, mitigate, close
- Run a controlled failure experiment and follow it through alerts, dashboards and logs
- Tell **mitigation** (restore service) from **root cause** (why it happened)
- Measure an incident's impact with PromQL: duration, failed requests, error budget spent
- Write a blameless postmortem with actionable, owned follow-ups
- Detect configuration drift between Helm and the cluster with `kubectl diff`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Lab 0805 | Slack test alerts arrived; `kubectl get prometheusrule -n shop` lists `shop-alerts` and `shop-slo` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

The block checks that alerting is live, writes the first runbook as an example, and two skeletons for you to complete.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

````bash
mkdir -p ~/codekerdos/labs/0806
cat > ~/codekerdos/labs/0806/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0806 — Start here. Checks alerting, writes runbooks/ShopApiDown.md (example) and skeletons for the other two runbooks.
# Existing runbooks are kept. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0806"; mkdir -p "$W" && cd "$W"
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
kubectl get prometheusrule shop-alerts -n shop >/dev/null 2>&1 || { echo "  ✖ shop-alerts not found → lab 0805, Step 2"; exit 1; }
kubectl get secret slack-webhook -n monitoring >/dev/null 2>&1 || { echo "  ✖ Secret slack-webhook not found → lab 0805, Step 1"; exit 1; }
ok "alert rules and Slack Secret found"
kubectl get configmap shop-chaos -n shop >/dev/null 2>&1 && kubectl delete configmap shop-chaos -n shop >/dev/null
kubectl get sts shop-db -n shop -o jsonpath='{.status.readyReplicas}' | grep -q 1 || { echo "  ✖ shop-db isn't ready: fix it first (kubectl get pods -n shop)"; exit 1; }
ok "shop healthy, no chaos settings"
mkdir -p "$R/runbooks"
if [ ! -f "$R/runbooks/ShopApiDown.md" ]; then
cat > "$R/runbooks/ShopApiDown.md" <<'EOF'
# Runbook: ShopApiDown (also ShopStorefrontProbeFailing)

| | |
|---|---|
| **Severity** | critical: act now |
| **Owner** | shop team (#shop-oncall) |
| **Means** | Prometheus can't scrape any shop-api pod, or the storefront check fails: customers can't load products |
| **Dashboard** | Grafana → Orbit Bazaar · Shop SLO and RED (`/d/ob-shop-red`) |

## 1. Confirm (2 minutes)

```bash
source ~/codekerdos/labs/p8-env.sh
shop /api/info                                    # what a customer gets, through the load balancer
kubectl get pods -n shop -o wide                  # Running? Ready? Restarts?
kubectl get deploy,sts,hpa -n shop
```

## 2. Diagnose

| Look at | Command | Tells you |
|---|---|---|
| Pod events | `kubectl describe pod -n shop -l app.kubernetes.io/component=api \| tail -20` | Image pull errors, OOMKilled, failed probes, Pending |
| Logs | `kubectl logs -n shop -l app.kubernetes.io/component=api --tail=50 --prefix` | Crash messages (`PAYMENT_URL is required`, tracebacks) |
| Last change | `helm history shop -n shop` | A release in the last hour is the first suspect |
| Scrape errors | Prometheus → Status → Target health → `shop-api` | `sample limit exceeded`, `context deadline exceeded` (NetworkPolicy) |

## 3. Mitigate (restore service first, find the root cause later)

| Cause | Action |
|---|---|
| A bad release | `helm rollback shop -n shop` (to the previous revision) |
| Pods can't be scheduled | Lab 0801 Step 5: free capacity, or resume a paused node group (`~/codekerdos/labs/k8s-resume.sh`) |
| Pods healthy but not scraped | NetworkPolicy `shop-from-monitoring` and the ServiceMonitor's `release: kps` label (labs 0802, 0803) |

## 4. Close

Post in the #shop-oncall thread: what happened, what you did, the time it recovered. Open a postmortem if customers were affected
for more than 5 minutes.
EOF
fi
for rb in ShopErrorBudgetBurn ShopLatencyHigh; do
  [ -f "$R/runbooks/$rb.md" ] && continue
  printf '# Runbook: %s\n\n| | |\n|---|---|\n| **Severity** | <answer> |\n| **Owner** | <answer> |\n| **Means** | <answer> |\n| **Dashboard** | <answer> |\n\n## 1. Confirm (2 minutes)\n\n<answer>\n\n## 2. Diagnose\n\n<answer>\n\n## 3. Mitigate\n\n<answer>\n\n## 4. Close\n\n<answer>\n' "$rb" > "$R/runbooks/$rb.md"
done
ok "runbooks/ShopApiDown.md (example), ShopErrorBudgetBurn.md and ShopLatencyHigh.md (skeletons)"
echo "READY — next: Step 1"
START_SH
mv ~/codekerdos/labs/0806/start-lab.sh.tmp ~/codekerdos/labs/0806/start-lab.sh && chmod +x ~/codekerdos/labs/0806/start-lab.sh && ~/codekerdos/labs/0806/start-lab.sh
````

</details>

✅ **Checkpoint:** `alert rules and Slack Secret found`, `shop healthy, no chaos settings`, the runbooks line, `READY`.

---

### ⭐ Step 1 — Runbooks Before the Fire

Read the example: it's what an alert's **Runbook** link opens.

```bash
source ~/codekerdos/labs/p8-env.sh
less runbooks/ShopApiDown.md
```

| Section | Why it's there |
|---|---|
| A header table: severity, owner, meaning, dashboard | The first 10 seconds: how bad, whose, where to look |
| **Confirm** | Is it real? Alerts can be wrong; users can't |
| **Diagnose**: a table of *look at / command / tells you* | Copy-paste commands; no thinking required at 3 a.m. |
| **Mitigate**: *cause → action* | Restore service first; root cause comes later |
| **Close** | Who to tell, when a postmortem is needed |

Now complete the two skeletons, with the same structure, for `ShopErrorBudgetBurn` (the fast and slow burn alerts) and
`ShopLatencyHigh`. Use what you learned in labs 0803–0805: which metrics, which logs, which objects.

```bash
source ~/codekerdos/labs/p8-env.sh
vim runbooks/ShopErrorBudgetBurn.md
vim runbooks/ShopLatencyHigh.md
grep -c '<answer>' runbooks/*.md
git add runbooks && git commit -qm "OB-8061: runbooks for every shop alert" && git push -q
kubectl get prometheusrule shop-alerts -n shop -o jsonpath='{range .spec.groups[0].rules[*]}{.annotations.runbook_url}{"\n"}{end}' | sort -u \
  | xargs -I{} sh -c 'printf "%s  " "$(curl -s -o /dev/null -w "%{http_code}" {})"; echo {}'
```

✅ **Checkpoint:** `grep -c` prints `0` for all three files; each runbook URL from the alerts answers `200` (your repository is
public, lab 0601).

<details>
<summary>✅ <b>Click to view</b> — answer: the complete <code>runbooks/ShopErrorBudgetBurn.md</code> and <code>runbooks/ShopLatencyHigh.md</code></summary>

````bash
source ~/codekerdos/labs/p8-env.sh
cat > runbooks/ShopErrorBudgetBurn.md <<'EOF'
# Runbook: ShopErrorBudgetBurnFast / ShopErrorBudgetBurnSlow

| | |
|---|---|
| **Severity** | Fast: critical, act now · Slow: warning, act today |
| **Owner** | shop team (#shop-oncall) |
| **Means** | Too many `GET /api/products` requests end in a 5xx. Fast: 2 % of the month's error budget per hour. Slow: 6× budget speed for hours |
| **Dashboard** | Grafana → Orbit Bazaar · Shop SLO and RED (`/d/ob-shop-red`): Error ratio panel, Error budget left |

## 1. Confirm (2 minutes)

```bash
source ~/codekerdos/labs/p8-env.sh
~/codekerdos/labs/promq.sh 'shop:sli_errors:ratio_rate5m'
~/codekerdos/labs/promq.sh 'sum by (pod, status) (rate(http_requests_total{namespace="shop", route="/api/products"}[5m]))'
```

All pods failing → a shared dependency or configuration. One pod failing → that pod (`kubectl delete pod` it, then investigate).

## 2. Diagnose

| Look at | Command | Tells you |
|---|---|---|
| Error lines | `kubectl logs -n shop -l app.kubernetes.io/component=api --since=10m --prefix \| grep '"level": "error"' \| tail -20` | `database error` → the database; `request` with status 500 and nothing else → the app itself |
| The database | `kubectl get sts,pods -n shop -l app.kubernetes.io/component=db` | Ready `0/1`, scaled to 0, Pending (its volume), restarts |
| Chaos settings | `~/codekerdos/labs/promq.sh 'shop_fault_percent{namespace="shop"}'` | Anything above 0 means failures on purpose: find who set it (ConfigMap `shop-chaos`, env `FAULT_PERCENT`) |
| Drift from Git | `helm get manifest shop -n shop \| kubectl diff -n shop -f -` | Live objects changed by hand since the last release |
| Last change | `helm history shop -n shop` | A release just before the errors started |

## 3. Mitigate

| Cause | Action |
|---|---|
| Database down or scaled to 0 | `kubectl scale sts shop-db -n shop --replicas=1`, then `kubectl rollout status sts/shop-db -n shop` |
| A bad release | `helm rollback shop -n shop` |
| A manual change (drift) | Undo it (`kubectl set env deploy/shop-api -n shop FAULT_PERCENT-`, `kubectl delete configmap shop-chaos -n shop`), then make Git the only way to change it |

## 4. Close

Error ratio back under 0.5 %, alert resolved in Slack. Note in the thread how much budget was spent (Error budget left panel). Over
5 % of the month's budget → postmortem.
EOF
cat > runbooks/ShopLatencyHigh.md <<'EOF'
# Runbook: ShopLatencyHigh

| | |
|---|---|
| **Severity** | warning: act today (critical if it lasts over an hour at peak) |
| **Owner** | shop team (#shop-oncall) |
| **Means** | 95 % of `GET /api/products` requests take longer than 500 ms, for 10 minutes |
| **Dashboard** | Grafana → Orbit Bazaar · Shop SLO and RED: Latency percentiles, CPU used by shop pods |

## 1. Confirm (2 minutes)

```bash
~/codekerdos/labs/promq.sh 'shop:http_request_duration_seconds:p95_5m'
~/codekerdos/labs/promq.sh 'sum by (route) (rate(http_requests_total{namespace="shop"}[5m]))'
```

## 2. Diagnose (saturation first: USE)

| Look at | Command | Tells you |
|---|---|---|
| CPU vs limit | `kubectl top pods -n shop` and the CPU panel | Pods at their 300m limit are **throttled**: every request waits |
| Throttling | `~/codekerdos/labs/promq.sh 'sum by (pod) (rate(container_cpu_cfs_throttled_periods_total{namespace="shop", container="api"}[5m]))'` | Above 0 on most pods = CPU-bound |
| Unusual traffic | the requests-by-route panel | A new heavy route (like `/api/burn`), a crawler, a traffic spike |
| Autoscaling | `kubectl get hpa shop-api -n shop` | At `maxReplicas` (5)? Then it can't add more |
| Nodes | `kubectl top nodes` | A full node slows everything on it |

## 3. Mitigate

| Cause | Action |
|---|---|
| A traffic spike, HPA at max | Raise `api.autoscaling.maxReplicas` in `values-shop.yaml` and `helm upgrade` (check node capacity first) |
| One caller hammering a heavy route | Find it (logs, Traefik metrics by router), block or rate-limit it at the edge |
| A slow dependency (database) | Check the database pod's CPU and logs |
| A bad release | `helm rollback shop -n shop` |

## 4. Close

p95 back under 500 ms for 15 minutes; note the cause and the numbers in the thread.
EOF
````

</details>

---

### ⭐ Step 2 — Inject 1: the Database Disappears

Write the start time down, open the dashboard and `#shop-oncall` side by side, then pull the plug:

```bash
~/codekerdos/labs/obs-ui.sh start
date +%H:%M:%S | tee ~/codekerdos/labs/0806/inject1-start.txt
kubectl scale statefulset shop-db -n shop --replicas=0
```

Now be the on-call engineer. **Don't fix anything until an alert reaches Slack**, then follow the runbook it links to, step by step.
Keep a timeline as you go (times from your clock, one line per event):

```bash
cat > ~/codekerdos/labs/0806/timeline.md <<'EOF'
# Inject 1 timeline (all times IST)
<hh:mm:ss> database scaled to 0 (game day inject)
<hh:mm:ss> first alert in #shop-oncall: <alert name>
<hh:mm:ss> runbook step that found the cause: <what you ran and saw>
<hh:mm:ss> mitigation: <what you did>
<hh:mm:ss> error ratio back to 0 on the dashboard
<hh:mm:ss> resolved message in Slack
EOF
vim ~/codekerdos/labs/0806/timeline.md
```

✅ **Checkpoint:** within about 3 minutes `ShopStorefrontProbeFailing` arrives (the probe's `/api/products` gets 503), within about
7 minutes `ShopErrorBudgetBurnFast`; the runbook's *Diagnose* step finds `database error` in the logs and `shop-db` at `0/0`;
mitigation `kubectl scale statefulset shop-db -n shop --replicas=1`; errors stop once the database is ready (about 30 s); resolved
messages follow.

> 🧠 The products came back with **no data loss**: scaling a StatefulSet to 0 keeps its PersistentVolumeClaim, and the new
> `shop-db-0` mounts the same volume. Check with `shop /api/products`.

---

### ⭐ Step 3 — Measure the Impact

A postmortem without numbers is an opinion. Ask Prometheus (adjust `40m` to cover the whole incident):

```bash
P=~/codekerdos/labs/promq.sh
$P 'sum(increase(http_requests_total{namespace="shop", route="/api/products", status=~"5.."}[40m]))'
$P 'sum(increase(http_requests_total{namespace="shop", route="/api/products"}[40m]))'
$P 'count_over_time((sum(rate(http_requests_total{namespace="shop", route="/api/products", status=~"5.."}[1m])) > 0)[40m:30s]) * 30 / 60'
$P 'sum(increase(http_requests_total{namespace="shop", route="/api/products", status=~"5.."}[40m])) / (0.005 * 30 * 24 * 3600 * sum(rate(http_requests_total{namespace="shop", route="/api/products"}[1h])))'
```

| Query | Answers |
|---|---|
| 1 | Failed product requests during the incident |
| 2 | All product requests in the same window |
| 3 | Minutes with errors (a **subquery** `[40m:30s]` checks every 30 s whether errors happened, `count_over_time` counts those checks) |
| 4 | Share of the **month's** error budget spent: failed requests ÷ (0.5 % × requests expected in 30 days at the current rate) |

✅ **Checkpoint:** a few hundred failed requests (about 2 per second for the minutes the database was gone), around 8–12 minutes
with errors, and a budget share around 0.1–0.2 (10–20 % of the month's budget in one rehearsal: the CEO will ask about that).

---

### ⭐ Step 4 — Inject 2: a CPU Storm

Four "customers" now call the expensive `/api/burn` endpoint (250 ms of pure CPU per request) without pause:

```bash
cat > /tmp/burner.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: burner
  namespace: loadgen
spec:
  replicas: 4
  selector:
    matchLabels:
      app: burner
  template:
    metadata:
      labels:
        app: burner
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: burner
          image: busybox:1.37
          command: ["sh", "-c", "seq 100000000 | xargs -I{} wget -qO /dev/null -T 10 http://traefik.traefik.svc/api/burn?ms=250"]
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          resources:
            requests:
              cpu: 10m
              memory: 16Mi
            limits:
              memory: 32Mi
EOF
kubectl apply -f /tmp/burner.yaml
kubectl get hpa shop-api -n shop --watch
```

Watch for 4–5 minutes (Ctrl+C ends the watch), then look at saturation the USE way:

```bash
P=~/codekerdos/labs/promq.sh
kubectl top pods -n shop
$P 'sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="shop", container="api"}[2m]))'
$P 'sum by (pod) (rate(container_cpu_cfs_throttled_periods_total{namespace="shop", container="api"}[2m])) / sum by (pod) (rate(container_cpu_cfs_periods_total{namespace="shop", container="api"}[2m]))'
$P 'shop:http_request_duration_seconds:p95_5m'
$P 'histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket{namespace="shop", route="/api/burn"}[5m])))'
kubectl delete -f /tmp/burner.yaml
```

```bash
cat > ~/codekerdos/labs/0806/inject2.md <<'EOF'
# Inject 2: CPU storm
HPA replicas went from 2 to: <answer>
Highest CPU per api pod (cores), and the limit: <answer>
Share of CPU periods throttled at the peak: <answer>
p95 of /api/products during the storm: <answer>
Did ShopLatencyHigh fire? Why or why not? <answer>
What would you change before the sale? <answer>
EOF
vim ~/codekerdos/labs/0806/inject2.md
```

✅ **Checkpoint:** the HPA's target climbs far above 60 % and replicas grow to `5` (its maximum) within a few minutes; api pods use
close to their `300m` limit and a large share of periods are throttled; the p95 of `/api/products` rises from milliseconds to
hundreds of milliseconds; `/api/burn` itself takes well over 250 ms. After deleting the burner, CPU drops at once; the HPA scales
back to 2 after its 5-minute stabilisation window.

<details>
<summary>✅ <b>Click to view</b> — answer: the last two lines of <code>inject2.md</code></summary>

```text
Did ShopLatencyHigh fire? Why or why not? Usually not, or only late: it needs p95 > 500 ms for 10 minutes, and the HPA added pods within minutes, which spread the burn and brought p95 down below 500 ms. Autoscaling absorbed most of the storm - the alert is for when it can't.
What would you change before the sale? Raise api.autoscaling.maxReplicas (5 was reached) after checking node capacity; rate-limit or protect expensive endpoints like /api/burn at the edge; consider a higher CPU limit (or none, with requests sized) so pods aren't throttled while the HPA catches up; load-test at sale traffic levels.
```

</details>

---

### ⭐ Step 5 — The Blameless Postmortem

**Blameless** means: people acted reasonably with what they knew; the question is what in the **system** let it happen and what
will stop it next time. "Ravi should be more careful" is not an action item; "the database can't be scaled to 0 without a second
approval" is.

```bash
cat > ~/codekerdos/labs/0806/postmortem.md <<'EOF'
# Postmortem: product list unavailable (game day inject 1)
Date: <yyyy-mm-dd> · Author: <your name> · Status: draft · Severity: SEV2

## Summary
<two sentences: what broke, for how long, how it was fixed>

## Impact
- Duration with errors: <minutes> (query 3, Step 3)
- Failed product requests: <number> of <number> (queries 1 and 2)
- Error budget spent: <percent of the month> (query 4)
- Customers saw: <what a customer experienced>

## Timeline (IST)
<copy the lines from timeline.md>

## Root cause
<why the product list failed; and why the database could go away at all>

## Detection
<which alert came first, after how many minutes; was that fast enough?>

## What went well
- <answer>

## What went wrong
- <answer>

## Action items
| Action | Type (prevent / detect / mitigate) | Owner | Due |
|---|---|---|---|
| <answer> | <answer> | <answer> | <answer> |
| <answer> | <answer> | <answer> | <answer> |
| <answer> | <answer> | <answer> | <answer> |
EOF
vim ~/codekerdos/labs/0806/postmortem.md
grep -cE '<[a-z][^>]*>' ~/codekerdos/labs/0806/postmortem.md
```

✅ **Checkpoint:** no `<placeholder>` left (`grep -c` prints `0`); the impact has your real numbers; three action items, each with a
type, an owner and a date.

<details>
<summary>✅ <b>Click to view</b> — answer: an example of good <i>Root cause</i>, <i>Detection</i> and <i>Action items</i> sections</summary>

```text
## Root cause
The API needs PostgreSQL for every product request. The database StatefulSet was scaled to 0 replicas (planned game day inject; in real life: a mistaken command against the wrong namespace). There is one database replica, no PodDisruptionBudget, and nothing stops a manual scale-down, so one command removed the only copy serving traffic.

## Detection
ShopStorefrontProbeFailing reached #shop-oncall after about 3 minutes, ShopErrorBudgetBurnFast after about 7. Fast enough for a SEV2; the probe alert was the earliest and most useful signal. No alert names the database directly, so diagnosis depended on the runbook.

## Action items
| Action | Type (prevent / detect / mitigate) | Owner | Due |
|---|---|---|---|
| Add a PodDisruptionBudget (minAvailable 1) for shop-db and restrict scale on statefulsets in shop to the platform role (RBAC) | prevent | Ravi | 2027-01-15 |
| Add a warning alert ShopDatabaseDown (db ready replicas < 1 for 1 m) routed to #shop-oncall | detect | Asha | 2027-01-08 |
| Evaluate a managed PostgreSQL (Amazon RDS Multi-AZ) for production | mitigate | Meera | 2027-02-01 |
```

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 6 — Close an Action Item: ShopDatabaseDown  ·  *stretch*

Turn the "detect" action into a tested rule. Add it to `shop-alerts.yaml`, with a unit test, and ship it:

```bash
source ~/codekerdos/labs/p8-env.sh
python3 - <<'EOF'
import pathlib
p = pathlib.Path("observability/rules/shop-alerts.yaml")
t = p.read_text()
rule = """        - alert: ShopDatabaseDown
          expr: kube_statefulset_status_replicas_ready{namespace="shop", statefulset="shop-db"} < 1
          for: 1m
          labels:
            severity: warning
            team: shop
          annotations:
            summary: The shop's database has no ready replica
            description: shop-db has had 0 ready replicas for 1 minute. Product requests will fail with 503.
            runbook_url: RUNBOOK
"""
if "ShopDatabaseDown" not in t:
    url = [l.split("runbook_url: ")[1] for l in t.splitlines() if "ShopErrorBudgetBurn.md" in l][0]
    p.write_text(t.rstrip("\n") + "\n" + rule.replace("RUNBOOK", url))
print("ShopDatabaseDown present:", "ShopDatabaseDown" in p.read_text())
EOF
cat >> observability/tests/shop-rules-test.yaml <<EOF

  - name: the database has no ready replica, ShopDatabaseDown fires after 1 minute
    interval: 1m
    input_series:
      - series: 'kube_statefulset_status_replicas_ready{namespace="shop", statefulset="shop-db"}'
        values: '1 1 0 0 0 0'
    alert_rule_test:
      - eval_time: 2m
        alertname: ShopDatabaseDown
        exp_alerts: []
      - eval_time: 4m
        alertname: ShopDatabaseDown
        exp_alerts:
          - exp_labels:
              severity: warning
              team: shop
              namespace: shop
              statefulset: shop-db
            exp_annotations:
              summary: The shop's database has no ready replica
              description: shop-db has had 0 ready replicas for 1 minute. Product requests will fail with 503.
              runbook_url: https://github.com/$GHUSER/ob-shop-k8s/blob/main/runbooks/ShopErrorBudgetBurn.md
EOF
observability/rules-test.sh | grep SUCCESS | tail -1
kubectl apply -f observability/rules/shop-alerts.yaml
git add observability && git commit -qm "OB-8062: ShopDatabaseDown (postmortem action item)" && git push -q
```

✅ **Checkpoint:** `ShopDatabaseDown present: True`; the tests end `SUCCESS` (the new test checks the exact labels and text the alert
fires with); Prometheus lists six shop alerts; the `observability` workflow is green.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "Errors Nobody Planned"  ·  ~12 min

> 🎫 **Incident OB-8063 · from Asha (Saturday 14:10):** "Product list errors again, about one in three. No game day running, no
> release today (check `helm history`). The pods are all green. Who touched what?"

Create the problem (this is what happened, off the record):

```bash
kubectl set env deployment/shop-api -n shop FAULT_PERCENT=35 >/dev/null
kubectl rollout status deployment/shop-api -n shop --timeout=120s
```

Investigate with the runbook `runbooks/ShopErrorBudgetBurn.md`, in order:

```bash
source ~/codekerdos/labs/p8-env.sh
helm history shop -n shop --max 3
~/codekerdos/labs/promq.sh 'shop:sli_errors:ratio_rate5m'
kubectl logs -n shop -l app.kubernetes.io/component=api --since=5m --prefix | grep '"level": "error"' | tail -3
kubectl get pods -n shop -l app.kubernetes.io/component=db
kubectl get configmap shop-chaos -n shop
~/codekerdos/labs/promq.sh 'shop_fault_percent{namespace="shop"}'
helm get manifest shop -n shop | kubectl diff -n shop -f - | grep -E '^[-+] ' | head
```

1. What's the cause, and why don't the logs or `helm history` show it?
2. Mitigate, and prove the service is healthy.
3. What makes a change like this impossible, or at least visible, next time?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. Someone ran `kubectl set env … FAULT_PERCENT=35` on the live Deployment. The API fails 35 % of product requests on purpose (with
   the misleading message `inventory service timeout`). `helm history` shows no new release because the change bypassed Helm and
   Git: **configuration drift**. There's no ConfigMap `shop-chaos` (`NotFound`), the database is fine, the error lines say only
   `request … status 500`. Two signals point at it: `shop_fault_percent` is `35`, and `kubectl diff` against Helm's manifest shows
   `+ name: FAULT_PERCENT` / `+ value: "35"` in the live object.
2. Remove the variable (a new rollout follows), then check the diff is clean and the errors stop:

```bash
kubectl set env deployment/shop-api -n shop FAULT_PERCENT-
kubectl rollout status deployment/shop-api -n shop --timeout=120s
helm get manifest shop -n shop | kubectl diff -n shop -f - | grep -c FAULT_PERCENT
sleep 120
~/codekerdos/labs/promq.sh 'shop_fault_percent{namespace="shop"}'
~/codekerdos/labs/promq.sh 'shop:sli_errors:ratio_rate5m'
```

   `0` lines with `FAULT_PERCENT` in the diff; `shop_fault_percent` `0` on every pod; the 5-minute error ratio falls back to `0`.
3. Take write access away from humans in production (RBAC: read-only for people, changes only through the pipeline or GitOps such
   as Argo CD or Flux, which also **reverts** drift automatically); audit logs (the API server records who ran the command); a drift
   check in CI (`kubectl diff` against the rendered chart) that alerts when it isn't empty.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0806/incident.md <<'EOF'
Symptom: <what users and dashboards showed>
Cause:   <what changed, and why nothing recorded it>
Fix:     <mitigation, proof, and the prevention>
EOF
vim ~/codekerdos/labs/0806/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0806/incident.md <<'EOF'
Symptom: about 35 % of /api/products requests returned 500 "inventory service timeout"; pods green, database healthy, no new Helm release, no shop-chaos ConfigMap
Cause:   a manual kubectl set env FAULT_PERCENT=35 on deployment/shop-api - drift outside Helm and Git, so helm history and the repository showed nothing; shop_fault_percent and kubectl diff against the Helm manifest revealed it
Fix:     kubectl set env deployment/shop-api FAULT_PERCENT-, diff clean, shop_fault_percent 0 and error ratio back to 0; prevention: read-only RBAC for people, changes via pipeline/GitOps, drift check in CI
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0806/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Game days are announced, scoped (a **blast radius**), have a stop button and someone watching customers. Mature teams move on to
  chaos tools (AWS Fault Injection Service, Chaos Mesh, LitmusChaos) and run small experiments continuously.
- Incidents get a declared **severity**, a dedicated channel, a status page, and a postmortem for anything customer-facing;
  postmortems are shared widely and action items are tracked like features.
- Runbooks live next to the code, are linked from alerts and tested in game days; steps that are always the same get automated.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0806
cat > ~/codekerdos/labs/0806/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0806 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0806/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0806; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
c_runbooks(){ for rb in ShopApiDown ShopErrorBudgetBurn ShopLatencyHigh; do raw "$GHUSER/ob-shop-k8s" "runbooks/$rb.md" > "$DIR/.rb" || return 1
                grep -q '<answer>' "$DIR/.rb" && return 1; grep -q 'kubectl' "$DIR/.rb" || return 1; [ "$(grep -c '^## ' "$DIR/.rb")" -ge 4 ] || return 1; done; }
c_db_down() { [ "$(pv 'min_over_time(kube_statefulset_status_replicas_ready{namespace="shop", statefulset="shop-db"}[24h])')" = 0 ] \
              && [ "$(k get sts shop-db -n shop -o jsonpath='{.status.readyReplicas}')" = 1 ]; }
c_paged()   { [ "$(pv 'max_over_time(ALERTS{alertname=~"ShopStorefrontProbeFailing|ShopErrorBudgetBurnFast", alertstate="firing"}[24h])')" = 1 ]; }
c_timeline(){ filled "$DIR/timeline.md" && [ "$(grep -cE '^[0-2][0-9]:[0-5][0-9]:[0-5][0-9] ' "$DIR/timeline.md")" -ge 6 ]; }
c_storm()   { [ "$(pv 'max_over_time(kube_horizontalpodautoscaler_status_current_replicas{namespace="shop", horizontalpodautoscaler="shop-api"}[24h])')" -ge 4 ] \
              && ! k get deploy burner -n loadgen >/dev/null 2>&1 && filled "$DIR/inject2.md"; }
c_pm()      { filled "$DIR/postmortem.md" && ! grep -qE '<[a-z][^>]*>' "$DIR/postmortem.md" \
              && [ "$(sed -n '/^## Action items/,$p' "$DIR/postmortem.md" | grep -cE '^\| .*(prevent|detect|mitigate)')" -ge 3 ] \
              && grep -qE 'Failed product requests: *[0-9]' "$DIR/postmortem.md"; }
c_drift()   { ! k get deploy shop-api -n shop -o yaml | grep -q 'FAULT_PERCENT' && [ "$(pv 'max(shop_fault_percent{namespace="shop"})')" = 0 ]; }
c_incident(){ incident "$DIR/incident.md"; }
c_dbalert() { k get prometheusrule shop-alerts -n shop -o yaml | grep -q 'alert: ShopDatabaseDown' && raw "$GHUSER/ob-shop-k8s" observability/tests/shop-rules-test.yaml | grep -q ShopDatabaseDown; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 15 core    "Three complete runbooks in GitHub"                   "Step 1" c_runbooks
check 10 core    "Inject 1 ran, database back (1 ready)"               "Step 2" c_db_down
check 10 core    "An alert fired during inject 1"                      "Step 2: wait for Slack before fixing" c_paged
check 10 core    "timeline.md: six timed events"                       "Step 2" c_timeline
check 10 core    "CPU storm: HPA reached 4+, burner removed"           "Step 4" c_storm
check 20 core    "postmortem.md complete, impact numbers, 3 actions"   "Steps 3 and 5" c_pm
check 10 core    "No FAULT_PERCENT drift, fault 0"                     "Fix-it, question 2" c_drift
check 15 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 5  stretch "ShopDatabaseDown rule and its test"                  "Step 6" c_dbalert
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0806/verify.sh.tmp ~/codekerdos/labs/0806/verify.sh && chmod +x ~/codekerdos/labs/0806/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0806/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0806/verify.sh
```

| Check | Points |
|---|---|
| Runbooks | 15 |
| Inject 1: outage, alert, timeline | 30 |
| Inject 2: the CPU storm | 10 |
| The postmortem | 20 |
| Fix-it and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0806/verify-result.txt`
2. `timeline.md`, `inject2.md`, `postmortem.md` and `incident.md` from `~/codekerdos/labs/0806`
3. A screenshot of the dashboard during inject 1 (error ratio at 100 %, budget falling)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Runbook URLs answer `404` | Not pushed, or the repository is private | `git push`; the repository must be public (lab 0601) |
| No alert after 10 minutes of inject 1 | Customers stopped, so there's nothing to fail | `kubectl get deploy customers -n loadgen`; restart it with lab 0803's start block |
| `shop-db-0` stays `Pending` after scaling back | Its volume is in another zone than any node with room | `kubectl describe pod shop-db-0 -n shop`; all nodes are in one zone here, so check node capacity |
| HPA shows `<unknown>/60%` | metrics-server not ready | `kubectl get deploy metrics-server -n kube-system`; wait a minute |
| Query 3 or 4 prints `(no data)` | Window doesn't cover the incident | Increase `40m` to the minutes since inject 1 started, plus 10 |
| `kubectl diff` prints nothing at all | No drift (good) | Expected after the fix |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

```bash
kubectl delete -f /tmp/burner.yaml --ignore-not-found
kubectl scale statefulset shop-db -n shop --replicas=1
~/codekerdos/labs/obs-ui.sh stop
rm -f ~/codekerdos/labs/0806/start-lab.sh ~/codekerdos/labs/0806/.rb /tmp/burner.yaml
~/codekerdos/labs/k8s-pause.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Rehearse failures on purpose: alerts, runbooks and people get tested before customers test them.
- Runbooks: confirm, diagnose, mitigate, close; copy-paste commands; linked from every alert.
- Mitigate first, root-cause later. Measure impact in numbers (failed requests, minutes, budget spent).
- Postmortems are blameless and end in owned, dated actions that change the system.
- Changes outside Git (drift) hide from history: `kubectl diff` against the Helm manifest, and RBAC/GitOps to prevent it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Chaos tooling (AWS Fault Injection Service, Chaos Mesh) and continuous experiments
- Status pages and customer communication templates
- Kubernetes audit logs to answer "who ran that command?"

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Google SRE book: Managing incidents](https://sre.google/sre-book/managing-incidents/) · [Postmortem culture](https://sre.google/sre-book/postmortem-culture/)
- [AWS Well-Architected: game days](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_testing_resiliency_game_days_resiliency.html) · [Principles of chaos engineering](https://principlesofchaos.org/)
- [kubectl diff](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_diff/) · [Prometheus subqueries](https://prometheus.io/docs/prometheus/latest/querying/basics/#subquery)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0807 — Central Logging: Elasticsearch, Kibana and Filebeat on Kubernetes](../session-49-central-logging-elk/0807-elk-on-kubernetes.md)
