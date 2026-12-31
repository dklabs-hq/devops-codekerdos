# 0803 — Instrument the Shop: /metrics, a ServiceMonitor and a Synthetic Check

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 8 · Monitoring, Logging & Security | 47 · Metrics for the app | ⭐ Core 55 min (5 of them waiting for CI) · 🚀 Stretch 10 min | 🟢 Nothing extra | Python (standard library), GitHub Actions, Helm, ServiceMonitor, Probe, blackbox exporter 11.15.1 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Lab 0802 measured the **platform**: nodes, pods, the API server. It knows a container uses 40 MiB, not whether customers can buy
coffee. For that, the **application** must tell you, in its own words: how many requests, how many failed, how long they took. That's
**instrumentation**, and in the Prometheus world it means a `/metrics` endpoint.

| You add | Where | It tells you |
|---|---|---|
| `http_requests_total{method, route, status}` | ob-shop-api 4.0.0 | **R**ate and **E**rrors, per route and status |
| `http_request_duration_seconds` (histogram) | ob-shop-api 4.0.0 | **D**uration: percentiles, from buckets |
| `shop_build_info{version}` | ob-shop-api 4.0.0 | Which version runs where (a deploy marker) |
| An `X-Request-ID` on every request, written in the log line | ob-shop-api 4.0.0 | Links one slow request in metrics to its log line (lab 0808) |
| `ServiceMonitor` + `NetworkPolicy` from `monitoring` | chart 1.1.0 | Prometheus finds and may reach the pods |
| A **blackbox** probe of the storefront | `monitoring` | What a customer sees: does the page load, end to end? |
| Steady customer traffic | namespace `loadgen` | Data to look at for the rest of the phase |

```text
 loadgen ──► traefik ──► shop-web ──► shop-api (4.0.0) ─/metrics─┐
                                        ▲                          │ ServiceMonitor shop-api (release: kps), every 15 s
 blackbox exporter ── probe / and /api/products ──┘                ▼
        ▲                                                       Prometheus ──► Grafana (0804), alerts (0805)
        └──── Probe shop-storefront (release: kps) ◄────────────────┘
```

![Instrumenting the shop: ob-shop-api 4.0.0 exposes /metrics with a request counter by method, route and status, a latency histogram by route and a build-info gauge; chart 1.1.0 adds a ServiceMonitor labelled release=kps and a NetworkPolicy that lets only the monitoring namespace reach port 8080; the blackbox exporter probes the storefront and the API through the web service; customer traffic from the loadgen namespace flows through Traefik; the route label is a small fixed set, so the number of series stays bounded](images/0803-instrument-app.svg)

> 🧠 **Labels are a contract.** Every distinct combination of label values is a separate **time series**, stored and indexed.
> `route="/api/products"` is one series; `route="/api/products?session=81234"` is a new one **per visitor**. Keep label values to a
> small, known set: that's the lesson of today's Fix-it.

### Your scenario

> 🎫 **Ticket OB-8031 · from Asha:** "Give the API a `/metrics` endpoint with the RED metrics, release it as 4.0.0 through CI, and
> let Prometheus scrape it. And check the storefront from the outside the way a customer would: a page that returns 200 is the only
> proof that counts."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Add Prometheus metrics to an application: a counter, a histogram, an info gauge, with bounded labels
- Release a new version through CI and roll it out with a chart upgrade
- Scrape an application with a `ServiceMonitor`, through a `NetworkPolicy` that allows only the monitoring namespace
- Monitor from the user's side with the blackbox exporter and a `Probe`
- Explain cardinality, spot a series explosion and recover from it

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Lab 0802 | `kubectl get pods -n monitoring` all `Running`; `~/codekerdos/labs/promq.sh 'up'` returns data |
| Lab 0801 | The shop runs: `source ~/codekerdos/labs/p8-env.sh && shop /api/info` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0803
cat > ~/codekerdos/labs/0803/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0803 — Start here. Checks the cluster and the monitoring stack, starts steady customer traffic (namespace loadgen) and
# writes observability/traffic.yaml into ob-shop-k8s. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0803"; mkdir -p "$W" && cd "$W"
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
helm status kps -n monitoring >/dev/null 2>&1 || { echo "  ✖ kube-prometheus-stack isn't installed → lab 0802"; exit 1; }
ok "kube-prometheus-stack found"
mkdir -p "$R/observability"
cat > "$R/observability/traffic.yaml" <<'EOF'
# Steady customer traffic for the Phase 8 labs (lab 0803): about 4 requests a second through Traefik, like real visitors.
# Its own namespace, restricted Pod Security; it talks only to Traefik's in-cluster Service.
apiVersion: v1
kind: Namespace
metadata:
  name: loadgen
  labels:
    pod-security.kubernetes.io/enforce: restricted
    app.kubernetes.io/part-of: orbit-bazaar
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: customers
  namespace: loadgen
spec:
  replicas: 1
  selector:
    matchLabels:
      app: customers
  template:
    metadata:
      labels:
        app: customers
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: customers
          image: busybox:1.37
          command: ["sh", "-c", "seq 100000000 | xargs -I{} sh -c 'wget -qO- -T 3 http://traefik.traefik.svc/api/products >/dev/null 2>&1; wget -qO- -T 3 http://traefik.traefik.svc/ >/dev/null 2>&1; sleep 0.4'"]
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
kubectl apply -f "$R/observability/traffic.yaml" >/dev/null
kubectl rollout status deployment/customers -n loadgen --timeout=120s >/dev/null && ok "customer traffic running (namespace loadgen)"
echo "READY — next: Step 1"
START_SH
mv ~/codekerdos/labs/0803/start-lab.sh.tmp ~/codekerdos/labs/0803/start-lab.sh && chmod +x ~/codekerdos/labs/0803/start-lab.sh && ~/codekerdos/labs/0803/start-lab.sh
```

</details>

✅ **Checkpoint:** `kube-prometheus-stack found`, `customer traffic running (namespace loadgen)`, `READY`.

---

### ⭐ Step 1 — Instrument the Code (version 4.0.0)

The new API keeps everything from 3.0.0 and adds metrics with the **standard library only**: a few counters in memory, printed in
Prometheus's text format on `/metrics`. (In bigger services you'd use the official client library, `prometheus_client`; writing it by
hand once shows there's no magic.)

<details>
<summary>👉 <b>Click to view</b> — the new <code>api/app.py</code> and <code>tests/test_app.py</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
source ~/codekerdos/labs/p8-env.sh
cat > api/app.py <<'APP_PY'
"""ob-shop-api: the Orbit Bazaar shop API (Phase 6, Kubernetes labs).

Configuration comes from the environment (ConfigMaps, Secrets, the downward API):
  SHOP_NAME, DISCOUNT_PERCENT      shop settings (ConfigMap)
  DB_HOST, DB_PORT, DB_NAME,       PostgreSQL; with no DB_HOST the API runs in memory mode
  DB_USER, DB_PASSWORD             (DB_PASSWORD comes from a Secret)
  POD_NAME                         set by the downward API, shown in /api/info and the logs
  FAULT_PERCENT                    fail that share of /api/products requests with HTTP 500 (for the AIOps lab);
                                   a file /etc/shop-chaos/FAULT_PERCENT (a mounted ConfigMap) overrides it, live
  PAYMENT_URL                      required from version 3.0.0 on
  METRICS_ROUTE_LABEL              "template" (default): label requests by route; "raw": by the full path (debugging only:
                                   every unique URL becomes a new time series)
APP_VERSION is baked into the image at build time.

Version 4.0.0 (Phase 8) adds /metrics in the Prometheus text format (standard library only) and a request ID on every request:
X-Request-ID is taken from the caller or generated, sent back, and written in the request log line as request_id.
"""
import json, os, random, signal, sys, threading, time, uuid
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

VERSION = os.environ.get("APP_VERSION", "0.0.0-dev")
POD = os.environ.get("POD_NAME", os.uname().nodename)
PORT = int(os.environ.get("PORT", "8080"))
PRODUCTS = [("Moon-dust coffee", 349), ("Comet tea", 249), ("Nebula notebook", 199), ("Rocket socks", 299)]
STATE = {"ready": False, "stopping": False}
ROUTES = ("/api/products", "/api/info", "/api/burn", "/healthz", "/readyz", "/metrics")
BUCKETS = (0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0)
STARTED = time.time()


class Metrics:
    """Counters and a latency histogram, kept in memory and printed in the Prometheus text exposition format."""

    def __init__(self):
        self.lock = threading.Lock()
        self.requests = {}      # (method, route, status) -> count
        self.hist = {}          # route -> [bucket counts..., +Inf count, sum]

    def observe(self, method, route, status, seconds):
        with self.lock:
            key = (method, route, str(status))
            self.requests[key] = self.requests.get(key, 0) + 1
            h = self.hist.setdefault(route, [0] * (len(BUCKETS) + 1) + [0.0])
            for i, b in enumerate(BUCKETS):
                if seconds <= b:
                    h[i] += 1
            h[len(BUCKETS)] += 1
            h[-1] += seconds

    def render(self):
        def esc(v):
            return str(v).replace("\\", "\\\\").replace("\n", "\\n").replace('"', '\\"')
        out = ["# HELP http_requests_total HTTP requests handled, by method, route and status code.",
               "# TYPE http_requests_total counter"]
        with self.lock:
            for (m, r, s), n in sorted(self.requests.items()):
                out.append(f'http_requests_total{{method="{esc(m)}",route="{esc(r)}",status="{s}"}} {n}')
            out += ["# HELP http_request_duration_seconds Time to handle a request, by route.",
                    "# TYPE http_request_duration_seconds histogram"]
            for r, h in sorted(self.hist.items()):
                for i, b in enumerate(BUCKETS):
                    out.append(f'http_request_duration_seconds_bucket{{route="{esc(r)}",le="{b}"}} {h[i]}')
                out.append(f'http_request_duration_seconds_bucket{{route="{esc(r)}",le="+Inf"}} {h[len(BUCKETS)]}')
                out.append(f'http_request_duration_seconds_sum{{route="{esc(r)}"}} {round(h[-1], 6)}')
                out.append(f'http_request_duration_seconds_count{{route="{esc(r)}"}} {h[len(BUCKETS)]}')
        out += ["# HELP shop_build_info The running version of ob-shop-api (always 1).", "# TYPE shop_build_info gauge",
                f'shop_build_info{{version="{esc(VERSION)}",mode="{"postgres" if db_mode() else "memory"}"}} 1',
                "# HELP shop_fault_percent Share of /api/products requests that fail on purpose (chaos setting).",
                "# TYPE shop_fault_percent gauge", f"shop_fault_percent {fault_percent()}",
                "# HELP process_start_time_seconds Start time of the process since the Unix epoch.",
                "# TYPE process_start_time_seconds gauge", f"process_start_time_seconds {round(STARTED, 3)}"]
        return "\n".join(out) + "\n"


METRICS = Metrics()


def route_label(path):
    """Keep the number of label values small: a known route, or "other". "raw" mode is for debugging only."""
    if os.environ.get("METRICS_ROUTE_LABEL", "template") == "raw":
        return path
    p = path.split("?")[0]
    return p if p in ROUTES else "other"


def log(level, msg, **kv):
    print(json.dumps({"ts": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()), "level": level, "pod": POD,
                      "version": VERSION, "msg": msg, **kv}), flush=True)


def settings():
    try:
        discount = int(os.environ.get("DISCOUNT_PERCENT", "0"))
    except ValueError:
        discount = 0
    return os.environ.get("SHOP_NAME", "Orbit Bazaar"), max(0, min(discount, 90))


def fault_percent():
    try:
        with open("/etc/shop-chaos/FAULT_PERCENT") as f:
            return float(f.read().strip() or 0)
    except (OSError, ValueError):
        return float(os.environ.get("FAULT_PERCENT", "0") or 0)


def db_mode():
    return bool(os.environ.get("DB_HOST"))


def connect():
    import psycopg
    return psycopg.connect(host=os.environ["DB_HOST"], port=int(os.environ.get("DB_PORT", "5432")),
                           dbname=os.environ.get("DB_NAME", "shop"), user=os.environ.get("DB_USER", "shop"),
                           password=os.environ.get("DB_PASSWORD", ""), connect_timeout=3)


def init_db():
    with connect() as conn:
        conn.execute("CREATE TABLE IF NOT EXISTS products (id serial PRIMARY KEY, name text UNIQUE NOT NULL, price int NOT NULL)")
        if conn.execute("SELECT count(*) FROM products").fetchone()[0] == 0:
            for name, price in PRODUCTS:
                conn.execute("INSERT INTO products (name, price) VALUES (%s, %s)", (name, price))


def products():
    _, discount = settings()
    if db_mode():
        with connect() as conn:
            rows = conn.execute("SELECT name, price FROM products ORDER BY id").fetchall()
    else:
        rows = PRODUCTS
    return [{"name": n, "price": p, "final": round(p * (100 - discount) / 100)} for n, p in rows]


def ready():
    if STATE["stopping"] or not STATE["ready"]:
        return False
    if db_mode():
        try:
            with connect() as conn:
                conn.execute("SELECT 1")
        except Exception:
            return False
    return True


class Handler(BaseHTTPRequestHandler):
    def send(self, code, body, content_type="application/json"):
        data = body.encode() if isinstance(body, str) else json.dumps(body).encode()
        self.send_response(code)
        self.send_header("Content-Type", content_type)
        self.send_header("Content-Length", str(len(data)))
        self.send_header("X-App-Version", VERSION)
        self.send_header("X-Request-ID", self.request_id)
        self.end_headers()
        self.wfile.write(data)
        return code

    def route(self):
        path, _, query = self.path.partition("?")
        if path == "/healthz":
            return self.send(200, {"status": "alive"})
        if path == "/metrics":
            return self.send(200, METRICS.render(), "text/plain; version=0.0.4; charset=utf-8")
        if path == "/readyz":
            return self.send(200, {"status": "ready"}) if ready() else self.send(503, {"status": "not ready"})
        if path == "/api/info":
            shop, discount = settings()
            return self.send(200, {"shop": shop, "version": VERSION, "pod": POD, "discount": discount,
                                   "mode": "postgres" if db_mode() else "memory"})
        if path == "/api/products":
            if random.random() * 100 < fault_percent():
                return self.send(500, {"error": "inventory service timeout"})
            try:
                return self.send(200, {"products": products()})
            except Exception as e:
                log("error", "database error", error=type(e).__name__)
                return self.send(503, {"error": "database unavailable"})
        if path == "/api/burn":
            ms = min(int(dict(p.split("=", 1) for p in query.split("&") if "=" in p).get("ms", "100")), 2000)
            end = time.perf_counter() + ms / 1000
            n = 0
            while time.perf_counter() < end:
                n += 1
            return self.send(200, {"burned_ms": ms, "loops": n})
        return self.send(404, {"error": "not found"})

    def do_GET(self):
        start = time.perf_counter()
        rid = (self.headers.get("X-Request-ID") or "").strip()
        self.request_id = rid[:64] if rid.replace("-", "").isalnum() else uuid.uuid4().hex[:16]
        code = self.route()
        elapsed = time.perf_counter() - start
        METRICS.observe("GET", route_label(self.path), code, elapsed)
        if not self.path.startswith(("/healthz", "/readyz", "/metrics")):
            log("error" if code >= 500 else "info", "request", method="GET", path=self.path.split("?")[0], status=code,
                ms=round(elapsed * 1000, 1), request_id=self.request_id)

    def log_message(self, *args):
        pass


def main():
    major = int(VERSION.split(".")[0]) if VERSION.split(".")[0].isdigit() else 0
    if major >= 3 and not os.environ.get("PAYMENT_URL"):
        log("error", "PAYMENT_URL is required since version 3.0.0; refusing to start")
        sys.exit(1)
    server = ThreadingHTTPServer(("0.0.0.0", PORT), Handler)

    def stop(signum, frame):
        log("info", "SIGTERM received: finishing requests, then exiting")
        STATE["stopping"] = True
        threading.Thread(target=lambda: (time.sleep(2), server.shutdown()), daemon=True).start()

    signal.signal(signal.SIGTERM, stop)
    if db_mode():
        for attempt in range(1, 31):
            try:
                init_db()
                break
            except Exception as e:
                log("warning", "database not reachable yet", attempt=attempt, error=type(e).__name__)
                time.sleep(2)
    STATE["ready"] = True
    shop, discount = settings()
    log("info", "started", port=PORT, shop=shop, discount=discount, mode="postgres" if db_mode() else "memory")
    server.serve_forever()
    log("info", "stopped")


if __name__ == "__main__":
    main()
APP_PY
cat > tests/test_app.py <<'TEST_PY'
import json, os, sys, threading, unittest, urllib.error, urllib.request
from http.server import ThreadingHTTPServer

sys.path.insert(0, os.path.join(os.path.dirname(__file__), "..", "api"))
import app  # noqa: E402


class ApiTest(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        os.environ.pop("DB_HOST", None)
        os.environ.update(SHOP_NAME="Test Shop", DISCOUNT_PERCENT="10", FAULT_PERCENT="0")
        app.STATE["ready"] = True
        cls.server = ThreadingHTTPServer(("127.0.0.1", 0), app.Handler)
        cls.url = f"http://127.0.0.1:{cls.server.server_address[1]}"
        threading.Thread(target=cls.server.serve_forever, daemon=True).start()

    @classmethod
    def tearDownClass(cls):
        cls.server.shutdown()

    def get(self, path):
        try:
            with urllib.request.urlopen(self.url + path) as r:
                return r.status, json.load(r)
        except urllib.error.HTTPError as e:
            return e.code, json.load(e)

    def test_health_and_ready(self):
        self.assertEqual(self.get("/healthz")[0], 200)
        self.assertEqual(self.get("/readyz")[0], 200)

    def test_info(self):
        code, body = self.get("/api/info")
        self.assertEqual((code, body["shop"], body["discount"], body["mode"]), (200, "Test Shop", 10, "memory"))

    def test_products_discount(self):
        code, body = self.get("/api/products")
        self.assertEqual(code, 200)
        self.assertEqual(body["products"][0], {"name": "Moon-dust coffee", "price": 349, "final": 314})

    def test_bad_discount_is_ignored(self):
        os.environ["DISCOUNT_PERCENT"] = "ten"
        try:
            self.assertEqual(self.get("/api/info")[1]["discount"], 0)
        finally:
            os.environ["DISCOUNT_PERCENT"] = "10"

    def test_faults(self):
        os.environ["FAULT_PERCENT"] = "100"
        try:
            self.assertEqual(self.get("/api/products")[0], 500)
        finally:
            os.environ["FAULT_PERCENT"] = "0"

    def test_burn_and_404(self):
        self.assertEqual(self.get("/api/burn?ms=5")[1]["burned_ms"], 5)
        self.assertEqual(self.get("/nope")[0], 404)

    def test_metrics(self):
        self.get("/api/products")
        req = urllib.request.Request(self.url + "/api/products?session=abc123")
        with urllib.request.urlopen(req) as r:
            r.read()
        with urllib.request.urlopen(self.url + "/metrics") as r:
            text = r.read().decode()
            self.assertTrue(r.headers["Content-Type"].startswith("text/plain"))
        self.assertIn('http_requests_total{method="GET",route="/api/products",status="200"}', text)
        self.assertIn('http_request_duration_seconds_bucket{route="/api/products",le="+Inf"}', text)
        self.assertIn('shop_build_info{version=', text)
        self.assertNotIn("session=abc123", text)

    def test_request_id(self):
        req = urllib.request.Request(self.url + "/api/info", headers={"X-Request-ID": "test-42"})
        with urllib.request.urlopen(req) as r:
            self.assertEqual(r.headers["X-Request-ID"], "test-42")
        with urllib.request.urlopen(self.url + "/api/info") as r:
            self.assertEqual(len(r.headers["X-Request-ID"]), 16)

    def test_not_ready_while_stopping(self):
        app.STATE["stopping"] = True
        try:
            self.assertEqual(self.get("/readyz")[0], 503)
        finally:
            app.STATE["stopping"] = False


if __name__ == "__main__":
    unittest.main()
TEST_PY
echo "✔ api/app.py and tests/test_app.py written"
```

</details>

Read the new parts, then run the tests and look at real output:

```bash
source ~/codekerdos/labs/p8-env.sh
git diff --stat
python3 -m unittest discover -s tests 2>&1 | tail -3
(cd api && APP_VERSION=4.0.0-dev PAYMENT_URL=http://local PORT=18080 python3 app.py > /tmp/app.log 2>&1 &)
sleep 1; seq 5 | xargs -I{} curl -s -o /dev/null localhost:18080/api/products; curl -s -o /dev/null localhost:18080/nope
curl -s localhost:18080/metrics | grep -E '^(http_requests_total|shop_build_info)|le="0.005"'
curl -si -H 'X-Request-ID: demo-42' localhost:18080/api/info | grep -i x-request-id; tail -1 /tmp/app.log
pkill -f 'python3 app.py'
```

| In `app.py` | Why |
|---|---|
| `class Metrics` with a `threading.Lock` | The server handles requests in parallel threads; counters must not lose updates |
| `observe(method, route, status, seconds)` | Called once per request: one counter `+1`, one histogram observation |
| `BUCKETS = (0.005 … 5.0)` | Histogram upper bounds in **seconds**; `histogram_quantile()` estimates percentiles from them |
| `route_label()` → known route or `"other"` | **Bounded labels**: 404s for random paths all count as `other`, not one series each |
| `# HELP` / `# TYPE` lines | The text format Prometheus reads: what a metric means, and whether it's a counter, gauge or histogram |
| `X-Request-ID` | Taken from the caller (Traefik or another service) or generated; sent back and logged as `request_id` |

✅ **Checkpoint:** `Ran 9 tests … OK`; lines like `http_requests_total{method="GET",route="/api/products",status="200"} 5` and
`route="other",status="404"} 1`, `shop_build_info{version="4.0.0-dev",mode="memory"} 1`; `X-Request-ID: demo-42`, and the log line
ends with `"request_id": "demo-42"`.

---

### ⭐ Step 2 — Release 4.0.0 Through CI

```bash
source ~/codekerdos/labs/p8-env.sh
git add api/app.py tests/test_app.py observability/traffic.yaml
git commit -qm "OB-8031: ob-shop-api 4.0.0: /metrics (RED) and request IDs"
git push -q && git tag v4.0.0 && git push -q origin v4.0.0
sleep 10; gh run watch "$(gh run list --workflow image.yml --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status
```

✅ **Checkpoint:** the `image` workflow ends `✓` (tests, build, push `ghcr.io/<you>/ob-shop-api:4.0.0`).

---

### ⭐ Step 3 — Chart 1.1.0: Scrape Through the NetworkPolicy

The shop's namespace **denies all ingress** except what's listed (lab 0613). Prometheus lives in `monitoring`, so the chart needs
three changes: a `ServiceMonitor`, a NetworkPolicy that lets **only** the monitoring namespace reach port 8080, and a label on the
api Service so the ServiceMonitor can select it.

<details>
<summary>👉 <b>Click to view</b> — chart 1.1.0: the changed files (paste the whole block into your terminal, not into an editor)</summary>

```bash
source ~/codekerdos/labs/p8-env.sh
cat > charts/ob-shop/Chart.yaml <<'CHART_YAML'
apiVersion: v2
name: ob-shop
description: The Orbit Bazaar shop (web + api + PostgreSQL) on Kubernetes
type: application
version: 1.1.0
appVersion: "4.0.0"
CHART_YAML
cat > charts/ob-shop/values.yaml <<'VALUES_YAML'
# Default values for ob-shop 1.1.0. Override them per environment with -f <file> or --set key=value.
shop:
  name: Orbit Bazaar
  discountPercent: 10

api:
  replicas: 2
  image:
    repository: ghcr.io/OWNER/ob-shop-api   # set yours: --set api.image.repository=...
    tag: ""                                 # empty = the chart's appVersion
  paymentUrl: http://payments.orbitbazaar.internal:9000
  metricsRouteLabel: template              # "raw" labels requests by full URL: debugging only, never in production
  resources:
    requests:
      cpu: 50m
      memory: 48Mi
    limits:
      cpu: 300m
      memory: 128Mi
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 5
    cpuPercent: 60

web:
  replicas: 2
  image: nginxinc/nginx-unprivileged:1.30-alpine

db:
  enabled: true
  image: postgres:18.7-alpine
  storage: 2Gi
  existingSecret: db-credentials   # created with kubectl, never stored in values or Git
  resources:
    requests:
      cpu: 50m
      memory: 128Mi
    limits:
      memory: 256Mi

networkPolicies:
  enabled: true
  ingressNamespace: traefik        # where the ingress controller runs

route:
  enabled: true
  hostname: ""                     # empty = every host name
  gateway:
    name: traefik-gateway
    namespace: traefik
    sectionName: web

monitoring:                        # chart 1.1.0 (Phase 8)
  enabled: false
  namespace: monitoring            # where Prometheus runs: allowed through the NetworkPolicy to scrape /metrics
  interval: 15s
  sampleLimit: 1000                # refuse a scrape with more series than this (protects Prometheus from a label explosion)
  labels:
    release: kps                   # kube-prometheus-stack only selects ServiceMonitors that carry its release label
VALUES_YAML
cat > charts/ob-shop/templates/api.yaml <<'API_YAML'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-api
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
    app.kubernetes.io/component: api
spec:
  {{- if not .Values.api.autoscaling.enabled }}
  replicas: {{ .Values.api.replicas }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "ob-shop.selector" . | nindent 6 }}
      app.kubernetes.io/component: api
  template:
    metadata:
      labels:
        {{- include "ob-shop.selector" . | nindent 8 }}
        app.kubernetes.io/component: api
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
    spec:
      automountServiceAccountToken: false
      securityContext:
        {{- include "ob-shop.podSecurity" . | nindent 8 }}
        runAsUser: 10001
        runAsGroup: 10001
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              {{- include "ob-shop.selector" . | nindent 14 }}
              app.kubernetes.io/component: api
      containers:
        - name: api
          image: "{{ .Values.api.image.repository }}:{{ .Values.api.image.tag | default .Chart.AppVersion }}"
          ports:
            - name: http
              containerPort: 8080
          envFrom:
            - configMapRef:
                name: {{ .Release.Name }}-config
          env:
            - name: METRICS_ROUTE_LABEL
              value: {{ .Values.api.metricsRouteLabel | default "template" | quote }}
          {{- if .Values.db.enabled }}
            - name: DB_HOST
              value: {{ .Release.Name }}-db
            - name: DB_NAME
              value: shop
            - name: DB_USER
              valueFrom:
                secretKeyRef:
                  name: {{ .Values.db.existingSecret }}
                  key: POSTGRES_USER
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: {{ .Values.db.existingSecret }}
                  key: POSTGRES_PASSWORD
          {{- end }}
          securityContext:
            {{- include "ob-shop.containerSecurity" . | nindent 12 }}
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
          resources:
            {{- toYaml .Values.api.resources | nindent 12 }}
          volumeMounts:
            - name: chaos
              mountPath: /etc/shop-chaos
              readOnly: true
      volumes:
        - name: chaos                    # game days (lab 0806): kubectl create configmap <release>-chaos --from-literal=FAULT_PERCENT=20
          configMap:
            name: {{ .Release.Name }}-chaos
            optional: true
---
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-api
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
    app.kubernetes.io/component: api
spec:
  selector:
    {{- include "ob-shop.selector" . | nindent 4 }}
    app.kubernetes.io/component: api
  ports:
    - name: http
      port: 8080
      targetPort: http
API_YAML
cat > charts/ob-shop/templates/networkpolicies.yaml <<'NETPOL_YAML'
{{- if .Values.networkPolicies.enabled }}
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ .Release.Name }}-default-deny
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
spec:
  podSelector: {}
  policyTypes: ["Ingress"]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ .Release.Name }}-web-from-ingress
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/component: web
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: {{ .Values.networkPolicies.ingressNamespace }}
      ports:
        - protocol: TCP
          port: 8080
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ .Release.Name }}-api-from-web
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/component: api
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app.kubernetes.io/component: web
      ports:
        - protocol: TCP
          port: 8080
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ .Release.Name }}-db-from-api
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/component: db
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app.kubernetes.io/component: api
      ports:
        - protocol: TCP
          port: 5432
{{- if .Values.monitoring.enabled }}
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ .Release.Name }}-from-monitoring
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
spec:
  podSelector:
    matchLabels:
      {{- include "ob-shop.selector" . | nindent 6 }}
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: {{ .Values.monitoring.namespace }}
      ports:
        - protocol: TCP
          port: 8080
{{- end }}
{{- end }}
NETPOL_YAML
cat > charts/ob-shop/templates/servicemonitor.yaml <<'SM_YAML'
{{- if .Values.monitoring.enabled }}
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: {{ .Release.Name }}-api
  labels:
    {{- include "ob-shop.labels" . | nindent 4 }}
    {{- toYaml .Values.monitoring.labels | nindent 4 }}
spec:
  selector:
    matchLabels:
      {{- include "ob-shop.selector" . | nindent 6 }}
      app.kubernetes.io/component: api
  endpoints:
    - port: http
      path: /metrics
      interval: {{ .Values.monitoring.interval }}
  sampleLimit: {{ .Values.monitoring.sampleLimit }}
{{- end }}
SM_YAML
echo "✔ chart 1.1.0 written"
```

</details>

| Change | Why |
|---|---|
| `version: 1.1.0`, `appVersion: "4.0.0"` | New chart features + the new app version as the default image tag |
| `templates/servicemonitor.yaml` (when `monitoring.enabled`) | Tells the operator: scrape the `http` port of the api Service at `/metrics` every 15 s. Carries `release: kps` |
| `sampleLimit: 1000` | If one scrape ever returns more than 1000 series, Prometheus **rejects it** instead of filling its memory |
| NetworkPolicy `…-from-monitoring` | Pods of the monitoring namespace may reach port 8080; nobody else new |
| `app.kubernetes.io/component: api` on the api **Service** | A ServiceMonitor selects **Services** by their labels, not pods |
| `METRICS_ROUTE_LABEL` env, a chaos ConfigMap mount (`optional: true`) | Settings for the Fix-it below and the game day in lab 0806 |

Turn monitoring on in your values, check, then upgrade:

```bash
source ~/codekerdos/labs/p8-env.sh
grep -q '^monitoring:' charts/values-shop.yaml || printf 'monitoring:\n  enabled: true\n' >> charts/values-shop.yaml
cat charts/values-shop.yaml
helm lint charts/ob-shop -f charts/values-shop.yaml
helm template shop charts/ob-shop -n shop -f charts/values-shop.yaml | grep -E '^kind:' | sort | uniq -c
helm upgrade shop charts/ob-shop -n shop -f charts/values-shop.yaml --rollback-on-failure --timeout 5m
kubectl get pods -n shop -l app.kubernetes.io/component=api -o custom-columns='POD:.metadata.name,IMAGE:.spec.containers[0].image,READY:.status.containerStatuses[0].ready'
kubectl get servicemonitor,networkpolicy -n shop
sleep 45
~/codekerdos/labs/promq.sh 'up{namespace="shop"}'
~/codekerdos/labs/promq.sh 'sum by (route, status) (rate(http_requests_total{namespace="shop"}[2m]))'
git add charts && git commit -qm "OB-8032: chart 1.1.0: ServiceMonitor, monitoring NetworkPolicy, ob-shop-api 4.0.0" && git push -q
```

✅ **Checkpoint:** lint passes; the template now has 5 `NetworkPolicy` and 1 `ServiceMonitor`; `shop … ob-shop-1.1.0 4.0.0`; both api
pods run `…/ob-shop-api:4.0.0`, ready `true`; `up{namespace="shop"}` is `1` for **two** api pods; request rates by route and status
(`/api/products 200` about 2 per second from the customers).

---

### ⭐ Step 4 — RED for the Shop, in PromQL

```bash
P=~/codekerdos/labs/promq.sh
$P 'sum(rate(http_requests_total{namespace="shop", route="/api/products"}[5m]))'
$P 'sum(rate(http_requests_total{namespace="shop", route="/api/products", status=~"5.."}[5m])) / sum(rate(http_requests_total{namespace="shop", route="/api/products"}[5m]))'
$P 'histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket{namespace="shop", route="/api/products"}[5m])))'
$P 'count by (version) (shop_build_info{namespace="shop"})'
```

| Query | RED | Reads as |
|---|---|---|
| `sum(rate(…{route="/api/products"}[5m]))` | **Rate** | Product-list requests per second, all pods together |
| errors / all | **Errors** | Share that failed with a 5xx: your future SLI (lab 0804) |
| `histogram_quantile(0.95, …)` | **Duration** | 95 % of requests finish within this many seconds |
| `count by (version) (shop_build_info)` | (deploys) | How many pods run each version: during a rollout you'd see two |

✅ **Checkpoint:** about `2` requests per second; error ratio `0` (or `(no data)` if no 5xx exist yet: the numerator has no series);
p95 a few milliseconds; `2` pods on `4.0.0`.

---

### ⭐ Step 5 — A Synthetic Check: the Blackbox Exporter

Your own metrics can't tell you that customers can't reach you (if the pods are down, there's nobody to count). The **blackbox
exporter** checks from the outside: it fetches URLs and reports `probe_success`, the status code and timings.

```bash
source ~/codekerdos/labs/p8-env.sh
cat > observability/blackbox-values.yaml <<'EOF'
# Blackbox exporter (lab 0803): checks the storefront from inside the cluster, like a customer would
fullnameOverride: blackbox         # the Service is blackbox.monitoring.svc:9115
config:
  modules:
    http_2xx:
      prober: http
      timeout: 5s
      http:
        valid_status_codes: []     # empty = any 2xx
        preferred_ip_protocol: ip4
resources:
  requests:
    cpu: 10m
    memory: 24Mi
  limits:
    memory: 64Mi
EOF
cat > observability/probe-storefront.yaml <<'EOF'
# Synthetic check of the storefront and the API behind it (lab 0803): job label "probe/shop/shop-storefront"
apiVersion: monitoring.coreos.com/v1
kind: Probe
metadata:
  name: shop-storefront
  namespace: shop
  labels:
    release: kps
spec:
  interval: 30s
  module: http_2xx
  prober:
    url: blackbox.monitoring.svc:9115
  targets:
    staticConfig:
      static:
        - http://shop-web.shop.svc/
        - http://shop-web.shop.svc/api/products
EOF
helm upgrade --install blackbox prometheus-community/prometheus-blackbox-exporter --version 11.15.1 \
  -n monitoring -f observability/blackbox-values.yaml --wait
kubectl apply -f observability/probe-storefront.yaml
sleep 60
~/codekerdos/labs/promq.sh 'probe_success{job="probe/shop/shop-storefront"}'
~/codekerdos/labs/promq.sh 'probe_http_status_code{job="probe/shop/shop-storefront"}'
~/codekerdos/labs/promq.sh 'probe_duration_seconds{job="probe/shop/shop-storefront"}'
git add observability && git commit -qm "OB-8033: blackbox probe of the storefront" && git push -q
```

| Piece | What it does |
|---|---|
| `prober.url: blackbox.monitoring.svc:9115` | Prometheus asks the exporter to probe, and scrapes the result |
| `module: http_2xx` | Fetch the URL; success = a 2xx answer within 5 s |
| Two targets: `/` and `/api/products` through **shop-web** | The page **and** the API behind it, the way the browser gets them |
| Job `probe/shop/shop-storefront` | The operator's naming for a Probe: `probe/<namespace>/<name>` |

✅ **Checkpoint:** `probe_success` is `1` for both URLs; `probe_http_status_code` is `200`; durations a few milliseconds. (The
NetworkPolicy from Step 3 is what lets the exporter in: it runs in `monitoring`.)

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 6 — Where Do the Series Go?  ·  *stretch*

Every series costs memory in Prometheus. Find out which metrics are the biggest:

```bash
P=~/codekerdos/labs/promq.sh
$P 'prometheus_tsdb_head_series'
$P 'topk(10, count by (__name__) ({__name__=~".+"}))'
$P 'topk(5, count by (job) ({__name__=~".+"}))'
$P 'scrape_samples_scraped{namespace="shop"}'
```

Write down in `~/codekerdos/labs/0803/series.md`: the total number of series, the three largest metrics and which job produces the
most. Then answer: if 1000 customers each got their own `route` label value, how many **new** series would the shop's histogram
alone create? (Each route has 10 buckets + `+Inf` + `_sum` + `_count`.)

✅ **Checkpoint:** total series in the tens of thousands, mostly from the kubelet/cAdvisor and the API server; the shop's targets
scrape about 40–60 samples each; the answer is **13 000**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The Shop Vanished from Prometheus"  ·  ~12 min

> 🎫 **Incident OB-8034 · from Ravi:** "Marketing wanted to know which product links are slow, so I switched the route label to
> the full URL for a bit (it's a chart value!). An hour later the shop isn't in Prometheus at all, and the dashboards are empty. The
> pods are fine."

Create the problem (Ravi's setting, and a crawler that adds a session ID to every link, like many bots do):

```bash
source ~/codekerdos/labs/p8-env.sh
helm upgrade shop charts/ob-shop -n shop -f charts/values-shop.yaml --set api.metricsRouteLabel=raw --wait
cat > /tmp/crawler.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: crawler
  namespace: loadgen
spec:
  replicas: 1
  selector:
    matchLabels:
      app: crawler
  template:
    metadata:
      labels:
        app: crawler
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: bot
          image: busybox:1.37
          command: ["sh", "-c", "seq 100000000 | xargs -I{} sh -c 'wget -qO- -T 3 http://traefik.traefik.svc/api/products?session={} >/dev/null 2>&1; sleep 0.05'"]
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
kubectl apply -f /tmp/crawler.yaml
sleep 120
~/codekerdos/labs/promq.sh 'up{namespace="shop"}'
```

Investigate:

```bash
~/codekerdos/labs/promq.sh 'scrape_samples_scraped{namespace="shop"}'
~/codekerdos/labs/obs-ui.sh start
kubectl port-forward -n shop deploy/shop-api 18080:8080 >/dev/null 2>&1 & sleep 2
curl -s localhost:18080/metrics | grep -c '^http_'
curl -s localhost:18080/metrics | grep '^http_requests_total' | head -3
kill %1
```

Open http://localhost:9090/targets and find the `shop-api` targets.

1. What does Prometheus say about the shop's targets, and what does `up` show?
2. Why did one chart value break monitoring, and what protected Prometheus itself?
3. Fix it, recover, and prove the shop is scraped again.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. The targets are **DOWN** with the error `sample limit exceeded`; `up{namespace="shop"}` is `0`. The pods are healthy: Prometheus
   refuses their scrapes. Before they went down, `scrape_samples_scraped` was climbing by hundreds a minute.
2. `metricsRouteLabel=raw` makes the **full URL** the `route` label. The crawler sends a new `?session=…` on every request, so every
   request creates a new counter series and 13 histogram series: thousands of series per pod per hour, and growing forever. That's a
   **cardinality explosion**: Prometheus memory grows with the number of series, and big ones have been taken down this way.
   The chart's `sampleLimit: 1000` refused scrapes over the limit, so Prometheus stayed healthy, at the price of losing the shop's
   metrics (a cheaper failure, and a visible one).
3. Put the label back to `template`, remove the crawler, and restart the api so its in-memory series are dropped (the rollout happens
   by itself, because the env var changes):

```bash
source ~/codekerdos/labs/p8-env.sh
kubectl delete deployment crawler -n loadgen
helm upgrade shop charts/ob-shop -n shop -f charts/values-shop.yaml --wait
kubectl get deploy shop-api -n shop -o jsonpath='{.spec.template.spec.containers[0].env[?(@.name=="METRICS_ROUTE_LABEL")].value}'; echo
sleep 60
~/codekerdos/labs/promq.sh 'up{namespace="shop"}'
~/codekerdos/labs/promq.sh 'scrape_samples_scraped{namespace="shop"}'
```

   `template`; `up` is `1` for both pods again; about 40–60 samples per scrape. Lesson for production: label values must come from a
   **small, known set** (routes, status classes, versions), never from user input (IDs, URLs, emails), and every scrape needs a
   `sampleLimit`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0803/incident.md <<'EOF'
Symptom: <what Prometheus showed>
Cause:   <why the targets were refused>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0803/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0803/incident.md <<'EOF'
Symptom: the shop-api targets were DOWN with "sample limit exceeded", up{namespace="shop"} was 0 and dashboards were empty while the pods were healthy
Cause:   metricsRouteLabel=raw made the full URL a label; the crawler's unique ?session= values created new series on every request (cardinality explosion) until each scrape exceeded the ServiceMonitor's sampleLimit of 1000 and was rejected
Fix:     removed the crawler, helm upgrade with the default route label (template) which restarted the api; both targets up again with about 50 samples per scrape
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0803/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Use the official **client libraries** (`prometheus_client` for Python, Micrometer for Java, …) or **OpenTelemetry** SDKs; they add
  process metrics, exemplars and correct concurrency for free.
- Standard names and units: `_total` for counters, `_seconds` and `_bytes` base units, one meaning per metric (the
  [naming guide](https://prometheus.io/docs/practices/naming/)).
- Guard rails on every scrape: `sampleLimit`, `labelLimit`, `labelValueLengthLimit`; `metricRelabelings` to drop what you don't need.
- Synthetic checks run from **outside** too (several regions), not only from inside the cluster, so DNS, TLS and the load balancer
  are covered.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0803
cat > ~/codekerdos/labs/0803/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0803 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0803/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0803; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
REPO="$LABS/ob-shop-k8s"; OWNER=$(echo "$GHUSER" | tr '[:upper:]' '[:lower:]')
c_code()    { raw "$GHUSER/ob-shop-k8s" api/app.py | grep -q 'def route_label' && raw "$GHUSER/ob-shop-k8s" api/app.py | grep -q 'X-Request-ID' \
              && raw "$GHUSER/ob-shop-k8s" tests/test_app.py | grep -q 'def test_metrics'; }
c_ci()      { [ "$(g "repos/$GHUSER/ob-shop-k8s/actions/workflows/image.yml/runs?status=success&per_page=20" --jq '[.workflow_runs[].head_branch] | map(select(. == "v4.0.0")) | length')" -ge 1 ]; }
c_chart()   { raw "$GHUSER/ob-shop-k8s" charts/ob-shop/Chart.yaml | grep -q '^version: 1.1.0' && raw "$GHUSER/ob-shop-k8s" charts/ob-shop/templates/servicemonitor.yaml | grep -q 'kind: ServiceMonitor'; }
c_release() { [ "$(helm list -n shop -o json 2>/dev/null | pj '[r["chart"] + " " + r["app_version"] for r in d if r["name"] == "shop"][0]')" = "ob-shop-1.1.0 4.0.0" ] \
              && [ "$(k get pods -n shop -l app.kubernetes.io/component=api -o jsonpath='{range .items[*]}{.spec.containers[0].image}{"\n"}{end}' | grep -c ':4\.0\.0$')" -ge 2 ]; }
c_sm()      { [ "$(k get servicemonitor shop-api -n shop -o jsonpath='{.metadata.labels.release}')" = kps ] && k get networkpolicy shop-from-monitoring -n shop >/dev/null; }
c_up()      { [ "$(pv 'sum(up{namespace="shop", job="shop-api"})')" -ge 2 ]; }
c_rate()    { python3 -c 'import sys; sys.exit(0 if float(sys.argv[1] or 0) > 0.2 else 1)' "$(pv 'sum(rate(http_requests_total{namespace="shop", route="/api/products"}[5m]))')"; }
c_traffic() { [ "$(k get deploy customers -n loadgen -o jsonpath='{.status.readyReplicas}')" = 1 ]; }
c_probe()   { [ "$(pv 'sum(probe_success{job="probe/shop/shop-storefront"})')" = 2 ] && raw "$GHUSER/ob-shop-k8s" observability/probe-storefront.yaml | grep -q 'kind: Probe'; }
c_bounded() { [ "$(k get deploy shop-api -n shop -o jsonpath='{.spec.template.spec.containers[0].env[?(@.name=="METRICS_ROUTE_LABEL")].value}')" = template ] \
              && ! k get deploy crawler -n loadgen >/dev/null 2>&1 && [ "$(pv 'max(scrape_samples_scraped{namespace="shop", job="shop-api"})' | cut -d. -f1)" -lt 300 ]; }
c_incident(){ incident "$DIR/incident.md"; }
c_series()  { filled "$DIR/series.md" && grep -q '13[ ,.]\?000' "$DIR/series.md"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "app.py 4.0.0: metrics, bounded routes, request ID"  "Step 1, then git push" c_code
check 10 core    "v4.0.0 built by CI"                                  "Step 2" c_ci
check 5  core    "Chart 1.1.0 with a ServiceMonitor in Git"            "Step 3: git push" c_chart
check 10 core    "Release shop: ob-shop-1.1.0, api pods on 4.0.0"      "Step 3: helm upgrade" c_release
check 5  core    "ServiceMonitor release=kps, monitoring NetworkPolicy" "Step 3" c_sm
check 10 core    "Prometheus scrapes both api pods"                    "Step 3" c_up
check 10 core    "Product requests measured (rate > 0.2/s)"            "Step 0: the customers Deployment" c_rate
check 5  core    "Customer traffic running"                            "Step 0" c_traffic
check 10 core    "Storefront probe succeeds for / and /api/products"   "Step 5" c_probe
check 10 core    "Route label bounded again, crawler gone"             "Fix-it, question 3" c_bounded
check 15 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 5  stretch "series.md with the cardinality sum"                  "Step 6" c_series
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0803/verify.sh.tmp ~/codekerdos/labs/0803/verify.sh && chmod +x ~/codekerdos/labs/0803/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0803/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0803/verify.sh
```

| Check | Points |
|---|---|
| The code and the CI release | 20 |
| Chart 1.1.0 deployed, scraped through the NetworkPolicy | 30 |
| Traffic, RED data and the synthetic probe | 25 |
| Fix-it and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0803/verify-result.txt`
2. `incident.md` (and `series.md` if you did the stretch) from `~/codekerdos/labs/0803`
3. A screenshot of Prometheus **Target health** showing the two `shop-api` targets and the probe up

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Tests fail: `PAYMENT_URL is required` | Running the app without it | It's required since 3.0.0: `PAYMENT_URL=http://local python3 app.py` |
| CI: `denied: permission_denied` on push | The package's Actions access was removed | GitHub → Packages → `ob-shop-api` → Settings → Manage Actions access: the repository with **Write** |
| `helm upgrade` rolls back: `context deadline exceeded` | 4.0.0 pods not ready (image not pulled, or not public) | `kubectl describe pod -n shop -l app.kubernetes.io/component=api`; the package must be **Public** (lab 0601) |
| `up{namespace="shop"}` no data | ServiceMonitor ignored or no endpoints | `kubectl get servicemonitor -n shop --show-labels` (needs `release=kps`); `kubectl get endpoints shop-api -n shop` |
| Targets DOWN: `context deadline exceeded` | The NetworkPolicy from monitoring is missing | `kubectl get networkpolicy -n shop`: `shop-from-monitoring` must exist (chart 1.1.0, `monitoring.enabled: true`) |
| `probe_success` `0` | shop-web down, or the probe can't reach it | `kubectl get pods -n shop`; `probe_http_status_code` tells the HTTP answer |
| `xargs: illegal option` in the crawler | Typo in the long command | Copy the block again exactly |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep the shop at 4.0.0, the probe and the customers: the next labs use their data.

```bash
kubectl delete deployment crawler -n loadgen --ignore-not-found
~/codekerdos/labs/obs-ui.sh stop
rm -f ~/codekerdos/labs/0803/start-lab.sh /tmp/app.log /tmp/crawler.yaml
~/codekerdos/labs/k8s-pause.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- The platform's metrics can't tell you whether customers are served: the **app** must expose RED metrics on `/metrics`.
- Counters only go up (use `rate()`), histograms give percentiles, an info gauge (`…_build_info`) marks versions.
- A `ServiceMonitor` selects **Services** by label; Prometheus must be allowed through your NetworkPolicies.
- Synthetic probes measure what users see, including when your own pods can't report anything.
- **Cardinality:** every distinct label combination is a series. Labels from user input explode; `sampleLimit` is the safety net.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- OpenTelemetry tracing (spans across services) and exemplars linking metrics to traces
- Pushgateway for batch jobs
- Business metrics (orders, revenue) and their dashboards

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Exposition formats](https://prometheus.io/docs/instrumenting/exposition_formats/) · [Instrumentation best practices](https://prometheus.io/docs/practices/instrumentation/) · [Metric and label naming](https://prometheus.io/docs/practices/naming/)
- [Histograms and summaries](https://prometheus.io/docs/practices/histograms/) · [ServiceMonitor API](https://prometheus-operator.dev/docs/api-reference/api/#monitoring.coreos.com/v1.ServiceMonitor) · [Probe API](https://prometheus-operator.dev/docs/api-reference/api/#monitoring.coreos.com/v1.Probe)
- [Blackbox exporter](https://github.com/prometheus/blackbox_exporter) · [Its Helm chart](https://github.com/prometheus-community/helm-charts/tree/main/charts/prometheus-blackbox-exporter)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0804 — Dashboards as Code, Recording Rules and an SLO](0804-dashboards-slos.md)
