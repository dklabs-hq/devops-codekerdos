# 0612 — AI Insight: AIOps, Anomaly Detection in Kubernetes Logs

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 6 · Containers & Orchestration | 39 · AI Insight: AIOps basics | ⭐ Core 75 min (some of it waiting for data) · 🚀 Stretch 15 min | 🟢 No extra cost: runs on your cluster; any AI chat tool (optional) | `kubectl logs / events`, Python, robust statistics, an AI assistant with guardrails, CronJobs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

A busy cluster writes thousands of log lines a minute. Nobody reads them; people grep them **after** customers complain. **AIOps**
(AI for IT operations) means letting software watch that data all the time: learn what **normal** looks like, flag what isn't,
connect it with what changed, and summarise it for a human.

| Stage | What it does | Today |
|---|---|---|
| **Collect** | Gather logs, metrics and events in one place | `kubectl logs`, `kubectl get events` (real teams ship them to Loki, Elasticsearch, CloudWatch: Phase 8) |
| **Structure** | Turn text into fields you can count | The API already logs **JSON**: `status`, `ms`, `path`, `pod` |
| **Baseline** | Learn normal behaviour from history | Requests, error rate and p95 latency, minute by minute |
| **Detect** | Flag what's far from normal, and what's **new** | A **robust z-score** per minute; log messages never seen before |
| **Correlate** | What changed just before? | Kubernetes events (rollouts, scaling, restarts), config changes |
| **Summarise** | Explain it to a person | An AI assistant, given a **redacted** report, then **checked** against the data |

```text
 api pods ──JSON logs──► log-anomaly.py ──► per minute: requests · 5xx · error rate · p95 latency
                                 │              compare with earlier normal minutes (median, MAD → robust z > 3.5)
 kubectl get events ────────────►┤              + new log messages
                                 ▼
                         report.md (anomalies + events just before) ──redact──► AI summary ──► YOU check it against the data
```

> 💡 **Analogy:** a smoke detector doesn't understand fire; it knows what normal air looks like and beeps when the air is different.
> Anomaly detection is the smoke detector. The AI summary is a helpful neighbour describing the smoke: worth hearing, but you still
> look for the fire yourself.

> 📏 **Robust z-score:** for each minute, *z = (value − median of earlier normal minutes) / (1.4826 × MAD)*, where MAD is the median
> distance from that median. Unlike the mean and standard deviation, the median and MAD aren't dragged around by the very outliers
> you're trying to find. z > 3.5 = anomalous.

![AIOps pipeline: JSON logs from the api pods and Kubernetes events are read by log-anomaly.py, which buckets requests per minute, computes error rate and p95 latency, compares each minute with earlier normal minutes using the median and MAD (robust z-score above 3.5) and flags new log messages; the report lists anomalies and the events just before the first one; a redacted copy goes to an AI assistant, whose summary a person checks against the data; a CronJob can run the same detector inside the cluster with a read-only ServiceAccount](images/0612-aiops.svg)

### Your scenario

> 🎫 **Ticket OB-6121 · from Meera:** "We only hear about problems from customers. I want something watching the API's logs that tells
> us **what** went wrong, **when**, and **what changed just before**. AI can help write the summary, but I want proof, not guesses."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain the AIOps loop: collect, structure, baseline, detect, correlate, summarise
- Turn structured Kubernetes logs into per-minute metrics, and find anomalies with a robust z-score and new-pattern detection
- Correlate anomalies with Kubernetes events and configuration changes
- Prepare a **redacted** report for an AI tool and check every claim in its answer against the data
- Run the detector inside the cluster as a CronJob with a least-privilege ServiceAccount (🚀)
- Catch an AI-generated root cause that the evidence contradicts

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0604](../session-32-config-probes/0604-configmaps-secrets-probes.md), [0610](../session-37-rbac-security/0610-rbac-pod-security.md) | ConfigMaps mounted as files (they update live), RBAC, ServiceAccounts |
| The program's [AI guidelines](../../../ai-guidelines.md) | What never goes into an online AI tool |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

The start script runs the API (3 pods) with a **chaos** ConfigMap mounted as a file (its `FAULT_PERCENT` makes that share of requests
fail, and changes take effect without a restart), plus a steady stream of customer traffic. The detector needs history, so do this
**first**.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0612
cat > ~/codekerdos/labs/0612/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0612 — Start here. Checks the cluster and GitHub, updates ob-shop-k8s, creates namespace ob-0612 with the api (3 pods,
# chaos ConfigMap mounted at /etc/shop-chaos) and a traffic generator. Writes env.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0612"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
LABS="$HOME/codekerdos/labs"
[ -f "$LABS/k8s.env" ] || { echo "  ✖ $LABS/k8s.env not found → lab 0601, Step 0"; exit 1; }
. "$LABS/k8s.env"
command -v kubectl >/dev/null 2>&1 || { echo "  ✖ kubectl not found → lab 0601, Step 1"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "  ✖ kubectl can't reach the cluster → run ~/codekerdos/labs/k8s-login.sh (k8s-myip.sh if your IP changed)"; exit 1; }
ok "cluster reachable: $(kubectl get nodes --no-headers 2>/dev/null | grep -c ' Ready ') nodes Ready ($(kubectl version -o json 2>/dev/null | python3 -c 'import json,sys; print(json.load(sys.stdin)["serverVersion"]["gitVersion"])' 2>/dev/null))"
OWNER=$(echo "$GHUSER" | tr '[:upper:]' '[:lower:]'); IMG="ghcr.io/$OWNER/ob-shop-api"
R="$LABS/ob-shop-k8s"
if [ -d "$R/.git" ]; then git -C "$R" switch -q main && git -C "$R" pull -q --ff-only && ok "ob-shop-k8s updated"
else gh repo clone "$GHUSER/ob-shop-k8s" "$R" -- -q && ok "cloned $GHUSER/ob-shop-k8s"; fi
kubectl create namespace ob-0612 --dry-run=client -o yaml | kubectl apply -f - >/dev/null
kubectl label namespace ob-0612 lab=0612 --overwrite >/dev/null
mkdir -p "$R/k8s/0612"
cat > "$R/k8s/0612/shop.yaml" <<EOF
apiVersion: v1
kind: ConfigMap
metadata:
  name: chaos
data:
  FAULT_PERCENT: "0"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: $IMG:2.0.0
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
          resources:
            requests:
              cpu: 50m
              memory: 48Mi
            limits:
              cpu: 200m
              memory: 128Mi
          volumeMounts:
            - name: chaos
              mountPath: /etc/shop-chaos
              readOnly: true
      volumes:
        - name: chaos
          configMap:
            name: chaos
---
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector:
    app: api
  ports:
    - name: http
      port: 8080
      targetPort: http
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: traffic
spec:
  replicas: 1
  selector:
    matchLabels:
      app: traffic
  template:
    metadata:
      labels:
        app: traffic
    spec:
      containers:
        - name: customers
          image: busybox:1.37
          command: ["sh", "-c", "seq 1000000 | xargs -I{} sh -c 'wget -qO- -T 3 http://api:8080/api/products >/dev/null 2>&1; sleep 0.2'"]
          resources:
            requests:
              cpu: 10m
              memory: 16Mi
            limits:
              memory: 32Mi
EOF
kubectl apply -n ob-0612 -f "$R/k8s/0612/shop.yaml" >/dev/null
kubectl rollout status deployment/api deployment/traffic -n ob-0612 --timeout=180s >/dev/null && ok "namespace ob-0612: api (3 pods), chaos ConfigMap, traffic running"
cat > env.sh <<EOF
export NS=ob-0612 IMG=$IMG GHUSER=$GHUSER
export PATH="$W:\$PATH"
cd $W
EOF
cat >> env.sh <<'EOF'
# collect <name>: save the last 30 minutes of api logs and the namespace's events, then run the detector on them
collect() {
  kubectl logs -n "$NS" -l app=api --prefix --since=30m --tail=-1 --max-log-requests=10 > "logs-$1.txt"
  kubectl get events -n "$NS" -o json > "events-$1.json"
  log-anomaly.py "logs-$1.txt" --events "events-$1.json" > "report-$1.md"; echo "detector exit code: $? (0 = normal, 2 = anomalies)"
}
EOF
ok "env.sh (NS=ob-0612, collect helper)"
echo "READY — traffic started at $(date +%H:%M). Run: source ~/codekerdos/labs/0612/env.sh"
START_SH
mv ~/codekerdos/labs/0612/start-lab.sh.tmp ~/codekerdos/labs/0612/start-lab.sh && chmod +x ~/codekerdos/labs/0612/start-lab.sh && ~/codekerdos/labs/0612/start-lab.sh
```

</details>

✅ **Checkpoint:** `namespace ob-0612: api (3 pods), chaos ConfigMap, traffic running`, then `READY — traffic started at hh:mm`.

> 🔁 **New terminal?** `source ~/codekerdos/labs/0612/env.sh` (it puts you in `~/codekerdos/labs/0612` and defines `collect`).

---

### ⭐ Step 1 — Structured Logs Are Data

```bash
source ~/codekerdos/labs/0612/env.sh
kubectl logs -n "$NS" -l app=api --prefix --tail=3
kubectl logs -n "$NS" -l app=api --prefix --since=5m --tail=-1 > /tmp/sample.txt
wc -l /tmp/sample.txt
python3 - <<'PY'
import json, collections
recs = [json.loads(l.split("] ", 1)[1]) for l in open("/tmp/sample.txt") if "] {" in l]
reqs = [r for r in recs if r.get("msg") == "request"]
print("requests:", len(reqs))
print("by status:", dict(collections.Counter(r["status"] for r in reqs)))
print("by pod:   ", dict(collections.Counter(r["pod"] for r in reqs)))
ms = sorted(r["ms"] for r in reqs)
print("p50 / p95 ms:", ms[len(ms) // 2], ms[int(len(ms) * 0.95) - 1])
PY
```

| Option | Why |
|---|---|
| `-l app=api --prefix` | All api pods at once, each line prefixed with `[pod/<name>/<container>]` |
| `--since=5m --tail=-1` | Everything from the last 5 minutes (with `-l`, `kubectl logs` shows only 10 lines per pod unless you say `--tail=-1`) |
| JSON lines | Every request is a record with `status`, `ms`, `path`, `pod`: you can **count** instead of **read** |

✅ **Checkpoint:** a few hundred requests in 5 minutes, all `200`, spread over 3 pods, p95 a few milliseconds. That's **normal**: remember
it.

---

### ⭐ Step 2 — The Detector

<details>
<summary>👉 <b>Click to view</b> — create <code>log-anomaly.py</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > ~/codekerdos/labs/0612/log-anomaly.py.tmp <<'DETECTOR_PY'
#!/usr/bin/env python3
"""log-anomaly.py — find anomalies in the shop API's JSON logs (lab 0612, AIOps basics).

  kubectl logs -n NS -l app=api --prefix --since=30m --tail=-1 | log-anomaly.py [--events events.json] [--redact]
  log-anomaly.py --in-cluster NS app=api [--since 1800]     (inside a pod, with a ServiceAccount allowed to read pods/log)

For every minute it computes requests, errors (HTTP 5xx), error rate and p95 latency, compares each minute with the minutes
before it (median and MAD: a "robust z-score"), flags log messages never seen before, and lists Kubernetes events that
happened just before the first anomaly. Output: a Markdown report on stdout. Exit code 2 if anomalies were found.
"""
import argparse, json, os, re, ssl, statistics, sys, urllib.request
from collections import defaultdict
from datetime import datetime, timedelta, timezone

Z_LIMIT = 3.5          # robust z-score above which a minute is anomalous
MIN_HISTORY = 5        # minutes of history needed before judging a minute
MIN_REQUESTS = 10      # ignore minutes with fewer requests (too little data)


def read_lines(args):
    if args.in_cluster:
        ns, selector = args.in_cluster
        sa = "/var/run/secrets/kubernetes.io/serviceaccount"
        token = open(f"{sa}/token").read().strip()
        ctx = ssl.create_default_context(cafile=f"{sa}/ca.crt")
        base = f"https://{os.environ['KUBERNETES_SERVICE_HOST']}:{os.environ['KUBERNETES_SERVICE_PORT']}/api/v1/namespaces/{ns}/pods"

        def get(url):
            req = urllib.request.Request(url, headers={"Authorization": f"Bearer {token}"})
            with urllib.request.urlopen(req, context=ctx, timeout=20) as r:
                return r.read().decode()
        pods = json.loads(get(f"{base}?labelSelector={selector}"))["items"]
        for p in pods:
            name = p["metadata"]["name"]
            for line in get(f"{base}/{name}/log?sinceSeconds={args.since}").splitlines():
                yield f"[pod/{name}/api] {line}"
    else:
        yield from (sys.stdin if args.file == "-" else open(args.file))


def parse(lines):
    for line in lines:
        line = line.strip()
        m = re.match(r"^\[pod/([^/\]]+)/[^\]]*\]\s*(.*)$", line)   # kubectl logs --prefix
        pod, body = (m.group(1), m.group(2)) if m else (None, line)
        body = re.sub(r"^\d{4}-\d\d-\d\dT[\d:.]+Z\s+", "", body)    # kubectl logs --timestamps
        if not body.startswith("{"):
            continue
        try:
            rec = json.loads(body)
        except json.JSONDecodeError:
            continue
        rec.setdefault("pod", pod)
        yield rec


def p95(values):
    values = sorted(values)
    return values[max(0, int(round(0.95 * len(values))) - 1)] if values else 0.0


def robust_z(value, history):
    med = statistics.median(history)
    mad = statistics.median(abs(h - med) for h in history) or 0.0
    scale = 1.4826 * mad if mad else max(abs(med) * 0.1, 0.01)
    return (value - med) / scale, med


def analyse(records):
    minutes = defaultdict(lambda: {"n": 0, "err": 0, "ms": [], "msgs": defaultdict(int), "pods": set()})
    for r in records:
        try:
            t = datetime.strptime(r["ts"], "%Y-%m-%dT%H:%M:%SZ").replace(tzinfo=timezone.utc)
        except (KeyError, ValueError):
            continue
        b = minutes[t.replace(second=0)]
        b["msgs"][r.get("msg", "?")] += 1
        if r.get("pod"):
            b["pods"].add(r["pod"])
        if r.get("msg") == "request":
            b["n"] += 1
            b["err"] += 1 if int(r.get("status", 200)) >= 500 else 0
            b["ms"].append(float(r.get("ms", 0)))
    rows, seen_msgs, anomalies = [], set(), []
    hist_rate, hist_p95 = [], []
    for t in sorted(minutes):
        b = minutes[t]
        rate = b["err"] / b["n"] if b["n"] else 0.0
        lat = p95(b["ms"])
        flags = []
        if b["n"] >= MIN_REQUESTS and len(hist_rate) >= MIN_HISTORY:
            z, base = robust_z(rate, hist_rate)
            if z > Z_LIMIT and rate >= 0.05:
                flags.append(f"error rate {rate:.0%} (usual {base:.0%}, z={z:.1f})")
            z, base = robust_z(lat, hist_p95)
            if z > Z_LIMIT and lat > max(2 * base, 50):
                flags.append(f"p95 latency {lat:.0f} ms (usual {base:.0f} ms, z={z:.1f})")
        if len(hist_rate) >= MIN_HISTORY:
            for msg in b["msgs"]:
                if msg not in seen_msgs:
                    flags.append(f"new log message: \"{msg}\" ×{b['msgs'][msg]}")
        seen_msgs.update(b["msgs"])
        if not flags and b["n"] >= MIN_REQUESTS:          # only normal minutes become the baseline
            hist_rate.append(rate)
            hist_p95.append(lat)
        rows.append((t, b["n"], b["err"], rate, lat, len(b["pods"]), flags))
        if flags:
            anomalies.append((t, flags))
    return rows, anomalies


def events_near(path, when, before=timedelta(minutes=5), after=timedelta(minutes=1)):
    out = []
    for e in json.load(open(path)).get("items", []):
        ts = e.get("lastTimestamp") or e.get("eventTime") or (e.get("metadata") or {}).get("creationTimestamp")
        if not ts:
            continue
        t = datetime.strptime(ts[:19], "%Y-%m-%dT%H:%M:%S").replace(tzinfo=timezone.utc)
        if when - before <= t <= when + after:
            obj = e.get("involvedObject", {})
            out.append((t, e.get("reason", ""), f"{obj.get('kind', '')}/{obj.get('name', '')}", (e.get("message") or "")[:120]))
    return sorted(out)


def redact(text):
    text = re.sub(r"\b\d{1,3}(\.\d{1,3}){3}\b", "<ip>", text)
    text = re.sub(r"[\w.+-]+@[\w-]+\.[\w.]+", "<email>", text)
    text = re.sub(r"\b(eyJ[\w-]{10,}\.[\w-]+\.[\w-]+|ghp_\w{20,}|AKIA[0-9A-Z]{16})\b", "<secret>", text)
    text = re.sub(r"-[0-9a-f]{8,10}-[0-9a-z]{5}\b", "-<pod>", text)
    return text


def main():
    ap = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("file", nargs="?", default="-", help="log file (default: stdin)")
    ap.add_argument("--events", help="kubectl get events -o json output, to correlate")
    ap.add_argument("--redact", action="store_true", help="remove IPs, e-mails, tokens and pod hashes (for sharing with an AI tool)")
    ap.add_argument("--in-cluster", nargs=2, metavar=("NAMESPACE", "SELECTOR"), help="read logs from the API with the pod's ServiceAccount")
    ap.add_argument("--since", type=int, default=1800, help="seconds of logs to read with --in-cluster (default 1800)")
    args = ap.parse_args()
    rows, anomalies = analyse(parse(read_lines(args)))
    out = ["# Log anomaly report", "",
           f"Minutes analysed: {len(rows)} · anomalous minutes: {len(anomalies)} · rule: robust z-score > {Z_LIMIT} against earlier normal minutes", "",
           "| Minute (UTC) | Requests | 5xx | Error rate | p95 ms | Pods | Findings |", "|---|---|---|---|---|---|---|"]
    for t, n, err, rate, lat, pods, flags in rows:
        out.append(f"| {t:%H:%M} | {n} | {err} | {rate:.0%} | {lat:.0f} | {pods} | {'⚠ ' + '; '.join(flags) if flags else ''} |")
    out.append("")
    if anomalies:
        first = anomalies[0][0]
        out.append(f"## ANOMALY: first at {first:%H:%M} UTC")
        out += [f"- {t:%H:%M} {f}" for t, flags in anomalies for f in flags]
        if args.events:
            near = events_near(args.events, first)
            out += ["", f"## Kubernetes events from {first - timedelta(minutes=5):%H:%M} to {first + timedelta(minutes=1):%H:%M} UTC"]
            out += [f"- {t:%H:%M:%S} {reason} {obj}: {msg}" for t, reason, obj, msg in near] or ["- (none)"]
    else:
        out.append("## No anomalies found")
    text = "\n".join(out) + "\n"
    sys.stdout.write(redact(text) if args.redact else text)
    sys.exit(2 if anomalies else 0)


if __name__ == "__main__":
    main()
DETECTOR_PY
mv ~/codekerdos/labs/0612/log-anomaly.py.tmp ~/codekerdos/labs/0612/log-anomaly.py && chmod +x ~/codekerdos/labs/0612/log-anomaly.py
echo "✔ log-anomaly.py created"
```

</details>

```bash
source ~/codekerdos/labs/0612/env.sh
log-anomaly.py --help | head -12
```

**🔍 How it decides**

| Rule | Detail |
|---|---|
| Per minute | Requests, 5xx errors, error rate, p95 latency, number of pods logging |
| Baseline | Only earlier **normal** minutes (an anomalous minute never becomes "normal"), at least 5 of them, each with ≥ 10 requests |
| Error-rate anomaly | Robust z > 3.5 **and** at least 5 % errors (a jump from 0.0 % to 0.4 % isn't worth waking anyone) |
| Latency anomaly | Robust z > 3.5 **and** p95 more than twice the usual and over 50 ms |
| New pattern | A log message never seen in earlier minutes (`"database error"`, `"SIGTERM received…"`) |
| Correlation | With `--events`: every Kubernetes event from 5 minutes before to 1 minute after the first anomaly |
| `--redact` | Removes IPs, e-mail addresses, token-like strings and pod hashes, for sharing |

✅ **Checkpoint:** `✔ log-anomaly.py created`, and the help text starts with `log-anomaly.py — find anomalies in the shop API's JSON
logs`.

---

### ⭐ Step 3 — Learn What Normal Looks Like

The detector needs **at least 8 minutes** of traffic. Check how long it has been running, then collect:

```bash
source ~/codekerdos/labs/0612/env.sh
kubectl get pods -n "$NS" -l app=traffic -o jsonpath='{.items[0].status.startTime}{"\n"}'; date -u +%Y-%m-%dT%H:%M:%SZ
collect baseline
cat report-baseline.md
```

✅ **Checkpoint:** a table with one row per minute (each with a few hundred requests, `0%` errors, single-digit p95) and
`## No anomalies found`; `detector exit code: 0`. A detector that cries wolf on a normal day would soon be ignored.

---

### ⭐ Step 4 — The Drill: a Sale Rush

> 🎫 **Ticket OB-6122 · from marketing:** "Flash sale at 11! Lots of people will be checking out at once."

The checkout calls are heavy (`/api/burn`: 200 ms of CPU each) and the API pods are limited to 0.2 CPU. Start the rush for 4 minutes,
then stop it, and see whether the detector notices what **customers browsing products** felt:

```bash
source ~/codekerdos/labs/0612/env.sh
kubectl create deployment rush -n "$NS" --image=busybox:1.37 --replicas=3 -- \
  sh -c "seq 100000 | xargs -I{} wget -qO- -T 5 'http://api:8080/api/burn?ms=200'"
sleep 240
kubectl delete deployment rush -n "$NS"
sleep 70
collect rush
sed -n '/^## /,$p' report-rush.md
grep -E '⚠' report-rush.md | head -6
```

✅ **Checkpoint:** `detector exit code: 2`; `## ANOMALY: first at hh:mm UTC` with `p95 latency … ms (usual … ms, z=…)` for the rush
minutes (requests to `/api/products` got much slower, though none failed); the events section lists `ScalingReplicaSet
Deployment/rush: Scaled up replica set rush-… to 3` **just before**: the change that explains it. The minutes after the rush are normal
again.

> 💡 This is the core of AIOps: the detector didn't know what `/api/burn` is or that a sale started. It only knew the latency was far
> from normal, and the events showed what changed. A human (you) connects the dots: CPU limits too low for the rush; fix with more
> replicas, an HPA (lab 0609) or higher limits.

---

### ⭐ Step 5 — AI Summary, With Guardrails

Never paste raw logs into an online AI tool: they can contain customer data, IP addresses, tokens, internal names. Share a **redacted
summary** instead:

```bash
source ~/codekerdos/labs/0612/env.sh
log-anomaly.py logs-rush.txt --events events-rush.json --redact > report-for-ai.md
grep -cE '\b[0-9]{1,3}(\.[0-9]{1,3}){3}\b' report-for-ai.md || echo "✔ no IP addresses left"
cat > ai-prompt.md <<'EOF'
You are helping an on-call engineer. Below is an automated anomaly report for a web API running on Kubernetes
(per-minute requests, 5xx errors, error rate, p95 latency, and Kubernetes events near the first anomaly).
1. Summarise the incident in 3 sentences: what happened, when, how bad.
2. Give the most likely cause, and quote the exact lines of the report that support it.
3. List what is NOT known from this report and what the engineer should check next.
Do not invent data that is not in the report.

REPORT:
EOF
cat report-for-ai.md >> ai-prompt.md
wc -l ai-prompt.md
```

Paste `ai-prompt.md` into the AI tool your trainer allows. Then **check the answer**: for each claim, find the line in
`report-rush.md` (or in `kubectl`) that proves it. Write what you found:

```bash
cat > ~/codekerdos/labs/0612/ai-check.md <<'EOF'
AI's cause:       <the cause the AI gave>
Supported by:     <the report lines or kubectl output that prove it>
Not supported:    <any claim the data doesn't back up, or "none">
EOF
vim ~/codekerdos/labs/0612/ai-check.md
```

✅ **Checkpoint:** `✔ no IP addresses left`; `ai-check.md` has all three lines filled in. A good answer blames the `rush` Deployment and
quotes the latency rows and the `ScalingReplicaSet` event; an answer that blames "the database" or "a memory leak" isn't supported by
anything in the report.

> 🔐 **AI rules for operations data** (from the [AI guidelines](../../../ai-guidelines.md)): no kubeconfigs, Secrets, tokens, raw logs,
> customer data or `kubectl get … -o yaml` of Secrets in online tools; share aggregates and redacted text; the AI's answer is a
> **hypothesis** until the data confirms it.

---

### 🚀 Step 6 — Run the Detector Inside the Cluster  ·  *stretch*

A CronJob runs the detector every 5 minutes. It reads logs through the API with its **own** ServiceAccount, allowed only to read pods
and their logs in this namespace (lab 0610):

```bash
source ~/codekerdos/labs/0612/env.sh
kubectl create configmap aiops-detector -n "$NS" --from-file=log-anomaly.py --dry-run=client -o yaml > ~/codekerdos/labs/ob-shop-k8s/k8s/0612/aiops-detector-cm.yaml
cat > ~/codekerdos/labs/ob-shop-k8s/k8s/0612/aiops-cronjob.yaml <<'EOF'
apiVersion: v1
kind: ServiceAccount
metadata:
  name: aiops-reader
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: log-reader
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: aiops-reader
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: log-reader
subjects:
  - kind: ServiceAccount
    name: aiops-reader
    namespace: ob-0612
---
apiVersion: batch/v1
kind: CronJob
metadata:
  name: aiops-detector
spec:
  schedule: "*/5 * * * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 0
      template:
        spec:
          serviceAccountName: aiops-reader
          restartPolicy: Never
          securityContext:
            runAsNonRoot: true
            runAsUser: 65534
            seccompProfile:
              type: RuntimeDefault
          containers:
            - name: detector
              image: python:3.14-slim
              command: ["sh", "-c", "python3 /opt/aiops/log-anomaly.py --in-cluster ob-0612 app=api --since 1200; echo exit=$?"]
              securityContext:
                allowPrivilegeEscalation: false
                readOnlyRootFilesystem: true
                capabilities:
                  drop: ["ALL"]
              volumeMounts:
                - name: detector
                  mountPath: /opt/aiops
          volumes:
            - name: detector
              configMap:
                name: aiops-detector
EOF
kubectl apply -n "$NS" -f ~/codekerdos/labs/ob-shop-k8s/k8s/0612/aiops-detector-cm.yaml -f ~/codekerdos/labs/ob-shop-k8s/k8s/0612/aiops-cronjob.yaml
kubectl create job aiops-now -n "$NS" --from=cronjob/aiops-detector
kubectl wait job/aiops-now -n "$NS" --for=condition=Complete --timeout=180s
kubectl logs -n "$NS" job/aiops-now | sed -n '/^## /,$p'
```

✅ **Checkpoint:** the job completes and its log ends with a findings section and `exit=0` or `exit=2`. In production its output would
go to an alerting channel instead of a pod log.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The AI Says It's the Database"  ·  ~20 min

> 🎫 **Incident OB-6123 · from Ravi:** "Product pages are failing! I pasted the alert into an AI assistant and it says the PostgreSQL
> connection pool is exhausted. Should I raise `max_connections` to 500 and add read replicas?"

Create the problem (a change somebody made, and Ravi's AI summary):

```bash
source ~/codekerdos/labs/0612/env.sh
kubectl patch configmap chaos -n "$NS" -p '{"metadata":{"annotations":{"orbitbazaar.example/note":"asha: testing client retries, revert after"}},"data":{"FAULT_PERCENT":"40"}}'
cat > ~/codekerdos/labs/0612/ai-summary-ravi.md <<'EOF'
# Incident summary (generated by an AI assistant from the alert and a few log lines)

**Impact:** about 40 % of product-list requests failed with HTTP 500 for several minutes.

**Root cause:** the PostgreSQL connection pool was exhausted after a sudden traffic spike. New requests could not get a database
connection and timed out ("inventory service timeout").

**Evidence:** error rate rose sharply; errors appeared on all API pods at the same time.

**Recommended actions:**
1. Increase `max_connections` on PostgreSQL to 500.
2. Add two read replicas and scale the API to 10 pods.
3. Add a connection pooler (PgBouncer) in front of the database.
EOF
echo "waiting 4 minutes for the problem to show in the data…"; sleep 240
cat ~/codekerdos/labs/0612/ai-summary-ravi.md
```

Investigate. **Don't** act on the AI's advice: test each of its claims.

```bash
source ~/codekerdos/labs/0612/env.sh
collect incident
sed -n '/^## /,$p' report-incident.md
grep -E '^\| [0-9]' report-incident.md | tail -8
kubectl get --raw "/api/v1/namespaces/$NS/services/api:8080/proxy/api/info"; echo
kubectl logs -n "$NS" -l app=api --since=2m --tail=-1 | grep '"status": 500' | head -2
kubectl get configmap chaos -n "$NS" -o jsonpath='{.data}{"\n"}{.metadata.annotations}{"\n"}{range .metadata.managedFields[*]}{.manager}{" "}{.operation}{" "}{.time}{"\n"}{end}'
```

1. Which of the AI summary's claims does the data support, and which does it **contradict**? (Look at the database mode, the number
   of requests per minute, and the error message.)
2. What really changed, when, and by whom?
3. Fix it, prove the error rate is back to normal, and write the incident up.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. **Supported:** about 40 % of product requests fail with 500 on all pods, starting suddenly (the report's error-rate anomaly, on
   every pod). **Contradicted:** "connection pool exhausted" (`/api/info` says `"mode": "memory"`: this API doesn't use a database at
   all); "after a sudden traffic spike" (the requests per minute are **flat** across the incident); "timed out waiting for a
   connection" (the error text `inventory service timeout` comes back instantly, and the latency didn't rise). Following the AI would
   have meant buying database capacity for a problem that has nothing to do with the database.
2. The `chaos` ConfigMap's `FAULT_PERCENT` was set to `40`, with the note `asha: testing client retries, revert after`. Its
   `managedFields` show an `Update` by `kubectl-patch` at the time the error rate jumped (the file mounted in the pods refreshed within
   about a minute, without any restart, so there was **no** rollout event to see). The detector's first anomalous minute matches.
3. Revert the change, wait for the mounted file to refresh, and check the data again:

```bash
source ~/codekerdos/labs/0612/env.sh
kubectl patch configmap chaos -n "$NS" --type=json -p '[{"op":"replace","path":"/data/FAULT_PERCENT","value":"0"},{"op":"remove","path":"/metadata/annotations/orbitbazaar.example~1note"}]'
sleep 150
kubectl logs -n "$NS" -l app=api --since=60s --tail=-1 | grep -c '"status": 500' || true
collect recovered
grep -E '^\| [0-9]' report-recovered.md | tail -3
```

   The last minute's error rate is `0%` (the `grep -c` prints `0`). `report-recovered.md` still lists the incident minutes as
   anomalies: they're in its 30-minute window. That's history, not a new problem.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0612/incident.md <<'EOF'
Symptom: <what customers and the detector saw, and what the AI summary claimed>
Cause:   <what really changed, and the evidence>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0612/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0612/incident.md <<'EOF'
Symptom: ~40% of /api/products requests returned 500 "inventory service timeout" on all pods; the detector flagged an error-rate anomaly; the AI summary blamed an exhausted PostgreSQL connection pool after a traffic spike
Cause:   FAULT_PERCENT in the chaos ConfigMap was set to 40 (note "asha: testing client retries"; managedFields Update by kubectl-patch at the start of the anomaly); the API runs in memory mode with no database and traffic was flat, so the AI's cause was contradicted by the data
Fix:     set FAULT_PERCENT back to 0 and removed the note; after the mounted file refreshed, the last minute shows 0% errors (0 status 500 lines in 60 s); did not change any database settings
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0612/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Logs, metrics and traces go to a central platform (Loki/Grafana, Elastic, Datadog, CloudWatch, Phase 8) that keeps them after pods
  are gone; anomaly detection runs there continuously (Grafana ML, Datadog Watchdog, CloudWatch anomaly detection, Elastic ML).
- Alerts are built on **SLOs** (for example "99.5 % of requests succeed") and burn rates, with anomaly detection as an extra signal,
  not the only one.
- Change events (deployments, config changes, feature flags) are recorded centrally so correlation is automatic; config changes go
  through Git (GitOps), not `kubectl patch`.
- AI assistants summarise incidents and suggest queries, with access only to redacted or approved data, and every suggestion is
  checked before action; post-incident reviews record what the data showed.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0612
cat > ~/codekerdos/labs/0612/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0612 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0612/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0612; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
[ -f "$LABS/k8s.env" ] || { echo "❌ $LABS/k8s.env not found: lab 0601, Step 0"; exit 1; }
. "$LABS/k8s.env"
command -v kubectl >/dev/null 2>&1 || { echo "❌ kubectl not found: lab 0601, Step 1"; exit 1; }
kubectl get --raw /readyz --request-timeout=10s >/dev/null 2>&1 || { echo "❌ kubectl can't reach the cluster: run ~/codekerdos/labs/k8s-login.sh (or k8s-myip.sh if your IP changed)"; exit 1; }
k()   { kubectl "$@" 2>/dev/null; }                                         # k <kubectl args…>   (read-only calls)
NS=ob-0612; L="$LABS/0612"
proxy() { k get --raw "/api/v1/namespaces/$NS/services/api:8080/proxy$1"; }
c_detector(){ [ -x "$L/log-anomaly.py" ] && python3 - "$L/log-anomaly.py" <<'PY'
import json, subprocess, sys
lines = []
for m in range(12):
    for s in range(30):
        status = 500 if m >= 9 and s % 3 == 0 else 200
        lines.append(json.dumps({"ts": f"2026-12-27T10:{m:02d}:{s:02d}Z", "msg": "request", "status": status, "ms": 3.0, "pod": "api-x"}))
r = subprocess.run([sys.executable, sys.argv[1]], input="\n".join(lines), capture_output=True, text=True)
sys.exit(0 if r.returncode == 2 and "error rate" in r.stdout else 1)
PY
}
c_baseline(){ grep -q 'No anomalies found' "$L/report-baseline.md" && [ "$(grep -cE '^\| [0-9]{2}:[0-9]{2} ' "$L/report-baseline.md")" -ge 8 ]; }
c_rush()    { grep -q 'p95 latency' "$L/report-rush.md" && grep -q 'Deployment/rush' "$L/report-rush.md"; }
c_norush()  { ! k get deployment rush -n $NS -o name | grep -q .; }
c_redact()  { [ -s "$L/report-for-ai.md" ] && ! grep -qE '\b[0-9]{1,3}(\.[0-9]{1,3}){3}\b' "$L/report-for-ai.md" && grep -q 'REPORT:' "$L/ai-prompt.md"; }
c_aicheck() { [ "$(grep -cE '^(AI.s cause|Supported by|Not supported):[[:space:]]*[^<[:space:]]' "$L/ai-check.md" 2>/dev/null)" -eq 3 ]; }
c_chaos()   { [ "$(k get cm chaos -n $NS -o jsonpath='{.data.FAULT_PERCENT}')" = 0 ] && ok=0 && for i in 1 2 3 4 5 6 7 8 9 10; do proxy /api/products | grep -q '"products"' && ok=$((ok+1)); done; [ "$ok" -eq 10 ]; }
c_increp()  { grep -q 'error rate' "$L/report-incident.md"; }
c_traffic() { [ "$(k get deploy api -n $NS -o jsonpath='{.status.readyReplicas}')" = 3 ] && [ "$(k get deploy traffic -n $NS -o jsonpath='{.status.readyReplicas}')" = 1 ]; }
c_incident(){ incident "$DIR/incident.md" && grep -qiE 'memory|no database|flat' "$DIR/incident.md"; }
c_cron()    { [ "$(k get cronjob aiops-detector -n $NS -o jsonpath='{.spec.jobTemplate.spec.template.spec.serviceAccountName}')" = aiops-reader ] \
              && [ "$(k auth can-i get secrets -n $NS --as system:serviceaccount:$NS:aiops-reader)" = no ] \
              && k get jobs -n $NS -o jsonpath='{range .items[*]}{.status.succeeded}{"\n"}{end}' | grep -q '^1$'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 15 core    "Detector works (flags a synthetic error spike)"  "Step 2" c_detector
check 10 core    "Baseline report: 8+ minutes, no anomalies"       "Step 3: collect baseline" c_baseline
check 15 core    "Rush report: latency anomaly + rush event"       "Step 4: collect rush" c_rush
check 5  core    "rush Deployment removed"                         "Step 4" c_norush
check 10 core    "Redacted report and AI prompt prepared"          "Step 5" c_redact
check 10 core    "ai-check.md: cause, support, unsupported"        "Step 5" c_aicheck
check 10 core    "FAULT_PERCENT back to 0; products all succeed"   "Fix-it" c_chaos
check 5  core    "Incident report shows the error-rate anomaly"    "Fix-it: collect incident" c_increp
check 5  core    "api (3) and traffic still running"               "Step 0" c_traffic
check 15 core    "incident.md: Symptom/Cause/Fix, AI cause refuted" "Fix-it: say why the AI was wrong" c_incident
check 10 stretch "CronJob detector with a read-only ServiceAccount" "Step 6" c_cron
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0612/verify.sh.tmp ~/codekerdos/labs/0612/verify.sh && chmod +x ~/codekerdos/labs/0612/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0612/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0612/verify.sh
```

| Check | Points |
|---|---|
| The detector and its baseline | 25 |
| The rush drill and its correlation | 20 |
| AI with guardrails: redaction, prompt, your check | 20 |
| Fix-it: the real cause fixed, the incident report | 15 |
| `incident.md` (with why the AI was wrong) and running workloads | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0612/verify-result.txt`
2. `incident.md`, `ai-check.md`, `report-rush.md` and `report-incident.md` from `~/codekerdos/labs/0612`
3. **Not** the raw `logs-*.txt` files (they stay on your laptop)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `report-baseline.md` has only 2–3 rows | Not enough history yet, or `--tail=-1` missing | Wait until the traffic has run 8+ minutes; use `collect` (it sets `--tail=-1`) |
| `error: you are attempting to follow 4 log streams, but maximum allowed concurrency is 5…` | Many pods match | `collect` sets `--max-log-requests=10` |
| The rush report shows no latency anomaly | The rush ran less than 3 minutes, or you collected before it showed in the logs | Run Step 4 again; the detector needs normal minutes **before** the rush too |
| `log-anomaly.py: command not found` | `env.sh` not sourced (it adds the folder to `PATH`) | `source ~/codekerdos/labs/0612/env.sh` |
| The incident doesn't appear in the data | The mounted ConfigMap file takes up to ~90 s to refresh | Wait; `kubectl exec -n ob-0612 deployment/api -- cat /etc/shop-chaos/FAULT_PERCENT` |
| CronJob job `Failed`, log `403 Forbidden` | The Role or RoleBinding is missing, or names don't match | `kubectl auth can-i list pods -n ob-0612 --as system:serviceaccount:ob-0612:aiops-reader` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. Commit the lab's manifests, delete the namespace and the raw log files:

```bash
cd ~/codekerdos/labs/ob-shop-k8s && git add k8s/0612 && git commit -m "OB-6121: lab 0612 shop with chaos ConfigMap, AIOps CronJob" && git push
kubectl delete namespace ob-0612
rm -f ~/codekerdos/labs/0612/logs-*.txt ~/codekerdos/labs/0612/events-*.json
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- AIOps = collect → structure → baseline → detect → correlate → summarise. **Structured (JSON) logs** make logs countable.
- Anomaly detection compares each period with **normal** history; median and MAD (robust z-score) resist the outliers you hunt.
- An anomaly says **what** and **when**; correlation with **changes** (events, config, deployments) points at **why**.
- AI summaries are useful **hypotheses**: give them redacted aggregates, never raw logs or secrets, and check every claim against data.
- Some changes leave no event (a live-mounted ConfigMap): record changes centrally, through Git.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Central log platforms (Loki, Elasticsearch, CloudWatch Logs) and log shippers (Fluent Bit): Phase 8
- Metrics-based detection (Prometheus) and seasonality (daily/weekly patterns)
- SLOs and error budgets
- Machine-learning models for log clustering (Drain, LogReduce)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Logging architecture](https://kubernetes.io/docs/concepts/cluster-administration/logging/) · [kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)
- [Events](https://kubernetes.io/docs/reference/kubernetes-api/cluster-resources/event-v1/) · [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
- [Accessing the API from a pod](https://kubernetes.io/docs/tasks/run-application/access-api-from-pod/)
- [NIST: median absolute deviation](https://www.itl.nist.gov/div898/handbook/eda/section3/eda356.htm)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0613 — Mini Project 5B: The Multi-Tier Shop on Kubernetes](../session-40-mini-project-5b/0613-mini-project-5b-shop-on-kubernetes.md)
