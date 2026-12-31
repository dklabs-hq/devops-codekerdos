# 0809 — Distributed Tracing: OpenTelemetry and Grafana Tempo

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 8 · Monitoring, Logging & Security | 50 · Tracing and Loki | ⭐ Core 60 min · 🚀 Stretch 10 min | 🟢 A 5 GiB disk for Tempo (about US$0.02 a day); no new nodes | OpenTelemetry Python SDK 1.46.2, Grafana Tempo 3.1.2 (chart `grafana-community/tempo` 3.2.2), Traefik tracing, TraceQL, Grafana |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Metrics told you **that** `/api/products` got slow. Logs told you **what** each pod said. Neither tells you **where the time went**
inside one request that crossed Traefik, nginx, the API and PostgreSQL. That's what a **trace** is for.

| Word | Meaning | In the shop |
|---|---|---|
| **Trace** | One request's whole journey, identified by a 128-bit **trace ID** | A customer's `GET /api/products` |
| **Span** | One timed operation inside it: name, start, duration, attributes, status, parent | Traefik's entry point · the API's `GET /api/products` · `SELECT products` |
| **Context propagation** | Each hop passes the trace ID and its span ID to the next, in the W3C **`traceparent`** header | `traceparent: 00-<trace id>-<parent span id>-01` |
| **Sampling** | Deciding which traces to keep; decided once, at the first hop, and followed by the others | Traefik keeps 100 % in the lab |
| **OpenTelemetry (OTel)** | The vendor-neutral standard: APIs, SDKs and the **OTLP** protocol for traces, metrics and logs | The API's SDK sends spans over OTLP/HTTP |
| **Tempo** | Grafana's trace store: cheap (object storage, no index on every field), searched with **TraceQL** | One pod in `monitoring`, 5 GiB disk, 24 h |

```text
 curl / customers                                                                       Grafana (Explore → Tempo, TraceQL)
      │ traceparent (optional)                                                                ▲ :3200
      ▼                                                                                       │
 Traefik ──spans──────────────────────────────────────────────────────────────────► Tempo (monitoring) :4318 OTLP/HTTP
      │ traceparent: 00-T-<traefik span>-01                                                   ▲
      ▼                                                                                       │
 nginx (web: not instrumented, passes the header on) ─► API 4.1.0 ── SERVER span "GET /api/products" ┐
                                                          └─ CLIENT span "SELECT products" ──────────┘
                                                          log line: {"request_id": …, "trace_id": T, "span_id": …}
```

![Distributed tracing for the shop: a customer request enters Traefik, which starts a trace, records its spans and passes the trace ID on in the W3C traceparent header; nginx is not instrumented and simply forwards the header; the API version 4.1.0 continues the same trace with a server span for the request and a client span for each PostgreSQL query, writes the trace ID into its JSON log line and returns it in X-Trace-ID; Traefik and the API both send spans over OTLP HTTP to a single Grafana Tempo pod in the monitoring namespace with a 5 GiB disk and 24 hours of retention; Grafana queries Tempo on port 3200 with TraceQL](images/0809-tracing-tempo.svg)

> 💡 **Request ID vs trace ID.** Your `X-Request-ID` (lab 0803) links log lines. A trace ID does that **and** carries timing and
> parent–child structure across every service that propagates it. Keep both: support teams quote request IDs; engineers open traces.

### Your scenario

> 🎫 **Ticket OB-8101 · from Meera:** "Kirana Express says the product list is 'sometimes slow, sometimes broken'. The RED dashboard
> shows it, the logs say 200 or 503 and nothing else. Is it Traefik, nginx, our code or the database? I want every request
> traceable end to end, the trace ID in every log line, and no new public endpoint."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain traces, spans, context propagation (W3C `traceparent`) and head sampling
- Instrument a Python service with the OpenTelemetry SDK: server spans, client spans for the database, errors recorded on spans
- Run Grafana Tempo on Kubernetes and send spans to it over OTLP from the app and from Traefik
- Search traces with TraceQL from Grafana and from the terminal, and read a span tree
- Find a database lock that metrics and logs could only hint at, using a trace

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Labs 0801–0808 | `~/codekerdos/labs/promq.sh 'sum(rate(http_requests_total{namespace="shop"}[5m]))'` returns a number; `kubectl get pods -n shop` all `Running` |
| Docker on your laptop (WSL) | `docker version` shows a server (Docker track) |
| Room on the workers | `kubectl describe nodes \| grep -A6 'Allocated resources'`: each worker below about 75 % of memory requests |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0809
cat > ~/codekerdos/labs/0809/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0809 — Start here. Checks the cluster, Docker and the monitoring stack; adds the grafana-community Helm repository; writes
# the Tempo values, the Traefik tracing values and Grafana's Tempo data source into ob-shop-k8s (kept if present), and
# ~/codekerdos/labs/tempoq.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0809"; mkdir -p "$W" && cd "$W"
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
command -v docker >/dev/null 2>&1 && docker info >/dev/null 2>&1 || { echo "  ✖ Docker isn't running → start Docker (Docker track) and paste this block again"; exit 1; }
ok "Docker running"
helm status kps -n monitoring >/dev/null 2>&1 || { echo "  ✖ kube-prometheus-stack isn't installed → lab 0802"; exit 1; }
ok "kube-prometheus-stack found"
helm repo add grafana-community https://grafana-community.github.io/helm-charts >/dev/null 2>&1 || true
helm repo update grafana-community >/dev/null && ok "Helm repository grafana-community"
mkdir -p "$R/observability/tracing" "$R/platform"
[ -f "$R/observability/tracing/tempo-values.yaml" ] || cat > "$R/observability/tracing/tempo-values.yaml" <<'EOF'
# Grafana Tempo 3.1 in single-binary mode (lab 0809): chart grafana-community/tempo, version pinned in the install command.
# Receives spans over OTLP (HTTP 4318, gRPC 4317) inside the cluster only; Grafana queries it on port 3200. Nothing is public.
tempo:
  retention: 24h                   # labs: one day of traces; production keeps 7–30 days in object storage (S3)
  reportingEnabled: false
  receivers:
    jaeger: null                   # remove the chart's default Jaeger receivers: we only accept OpenTelemetry (OTLP)
    otlp:
      protocols:
        grpc:
          endpoint: "0.0.0.0:4317"
        http:
          endpoint: "0.0.0.0:4318"
  resources:
    requests:
      cpu: 50m
      memory: 192Mi
    limits:
      memory: 512Mi

persistence:                       # the trace blocks and the write-ahead log survive a restart (and the nightly pause)
  enabled: true
  size: 5Gi

serviceMonitor:                    # Tempo's own metrics (spans received, refused) in Prometheus
  enabled: true
  additionalLabels:
    release: kps
EOF
[ -f "$R/platform/traefik-tracing.yaml" ] || cat > "$R/platform/traefik-tracing.yaml" <<'EOF'
# Traefik tracing (lab 0809), added on top of platform/traefik-values.yaml and platform/traefik-metrics.yaml.
# Traefik starts the trace at the edge and passes it on in the W3C traceparent header; the api continues it.
tracing:
  serviceName: traefik
  sampleRate: 1.0                  # every request in the lab; production: 0.01–0.1, or tail sampling in a collector
  otlp:
    enabled: true
    http:
      enabled: true
      endpoint: http://tempo.monitoring.svc:4318/v1/traces
EOF
[ -f "$R/observability/tracing/datasources.yaml" ] || cat > "$R/observability/tracing/datasources.yaml" <<'EOF'
# Grafana data sources for traces (lab 0809). The Grafana sidecar loads every ConfigMap labelled grafana_datasource=1.
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-datasources-tracing
  namespace: monitoring
  labels:
    grafana_datasource: "1"
data:
  tracing.yaml: |
    apiVersion: 1
    datasources:
      - name: Tempo
        uid: tempo
        type: tempo
        access: proxy
        url: http://tempo.monitoring.svc:3200
        editable: false
        jsonData:
          nodeGraph:
            enabled: true
EOF
ok "observability/tracing/{tempo-values,datasources}.yaml, platform/traefik-tracing.yaml"
cat > "$HOME/codekerdos/labs/tempoq.sh" <<'EOF'
#!/usr/bin/env bash
# tempoq.sh '<TraceQL>' [limit]  — search Grafana Tempo (recent traces) and print one line per trace.
# tempoq.sh trace <trace-id>     — print one trace as a tree of spans: name, service, duration.
# Goes through the Kubernetes API server's service proxy: no port-forward, nothing public.
set -u
T="/api/v1/namespaces/monitoring/services/tempo:3200/proxy"
if [ "${1:-}" = trace ]; then
  kubectl get --raw "$T/api/v2/traces/$2" | python3 -c '
import json, sys
d = json.load(sys.stdin); d = d.get("trace", d); spans = []
for rs in d.get("resourceSpans", d.get("batches", [])):
    svc = next((a["value"].get("stringValue", "?") for a in rs["resource"]["attributes"] if a["key"] == "service.name"), "?")
    for ss in rs.get("scopeSpans", []):
        for s in ss["spans"]:
            ms = (int(s["endTimeUnixNano"]) - int(s["startTimeUnixNano"])) / 1e6
            err = str(s.get("status", {}).get("code", "")) in ("2", "STATUS_CODE_ERROR")
            spans.append((s.get("parentSpanId", ""), s["spanId"], svc, s["name"], ms, int(s["startTimeUnixNano"]), err))
ids = {s[1] for s in spans}
def show(rows, depth):
    for s in sorted(rows, key=lambda x: x[5]):
        print("%-46s %-12s %9.1f ms%s" % ("  " * depth + s[3], s[2], s[4], "   ERROR" if s[6] else ""))
        show([x for x in spans if x[0] == s[1]], depth + 1)
show([x for x in spans if x[0] not in ids], 0)
print("%d spans" % len(spans))'
else
  TQ=${1:-}; [ -n "$TQ" ] || TQ='{}'
  Q=$(python3 -c 'import sys, urllib.parse; print(urllib.parse.quote(sys.argv[1], safe=""))' "$TQ")
  kubectl get --raw "$T/api/search?q=$Q&limit=${2:-10}&spss=5" | python3 -c '
import json, sys, time
t = json.load(sys.stdin).get("traces", [])
print("%-32s  %-8s  %-12s  %-24s  %8s  %s" % ("TRACE ID", "TIME", "ROOT SERVICE", "ROOT SPAN", "DURATION", "MATCHED"))
for x in t:
    when = time.strftime("%H:%M:%S", time.localtime(int(x.get("startTimeUnixNano", "0")) / 1e9))
    m = sum(s.get("matched", 0) for s in x.get("spanSets", [x.get("spanSet", {})]))
    print("%-32s  %-8s  %-12s  %-24s  %6s ms  %s" % (x["traceID"], when, x.get("rootServiceName", "?"), x.get("rootTraceName", "?")[:24], x.get("durationMs", "<1"), m))
print("%d traces" % len(t))'
fi
EOF
chmod +x "$HOME/codekerdos/labs/tempoq.sh"; ok "tempoq.sh"
echo "READY — next: Step 1"
START_SH
mv ~/codekerdos/labs/0809/start-lab.sh.tmp ~/codekerdos/labs/0809/start-lab.sh && chmod +x ~/codekerdos/labs/0809/start-lab.sh && ~/codekerdos/labs/0809/start-lab.sh
```

</details>

✅ **Checkpoint:** `Docker running`, `kube-prometheus-stack found`, the Helm repository, the three files, `tempoq.sh`, `READY`.

---

### ⭐ Step 1 — Instrument the API (version 4.1.0)

The API gets the **OpenTelemetry SDK**. It stays optional: with `OTEL_TRACES_EXPORTER` unset nothing changes, and the SDK is only
imported when tracing is on (so the tests run anywhere).

<details>
<summary>👉 <b>Click to view</b> — the new <code>api/app.py</code>, <code>api/requirements.txt</code> and <code>tests/test_app.py</code> (paste the whole block into your terminal, not into an editor)</summary>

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

Version 4.1.0 adds OpenTelemetry traces (lab 0809), off unless OTEL_TRACES_EXPORTER is "otlp" or "console":
  OTEL_TRACES_EXPORTER             otlp: send spans over OTLP/HTTP to OTEL_EXPORTER_OTLP_ENDPOINT (+ /v1/traces);
                                   console: print them, one JSON line per span (local debugging); anything else: no tracing
  OTEL_SERVICE_NAME, OTEL_RESOURCE_ATTRIBUTES, OTEL_TRACES_SAMPLER(_ARG)   the SDK's standard settings
  DB_STATEMENT_TIMEOUT_MS          a query running longer than this is cancelled (default 2000): fail fast, never hang
One SERVER span per request (it continues the caller's trace from the W3C traceparent header, e.g. Traefik's), one CLIENT span
per database query; the request log line carries trace_id and span_id, and the response carries X-Trace-ID.
The SDK is imported only when tracing is on, so the tests and the app still run without it.
"""
import contextlib, json, os, random, signal, sys, threading, time, uuid
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

VERSION = os.environ.get("APP_VERSION", "0.0.0-dev")
POD = os.environ.get("POD_NAME", os.uname().nodename)
PORT = int(os.environ.get("PORT", "8080"))
PRODUCTS = [("Moon-dust coffee", 349), ("Comet tea", 249), ("Nebula notebook", 199), ("Rocket socks", 299)]
STATE = {"ready": False, "stopping": False}
ROUTES = ("/api/products", "/api/info", "/api/burn", "/healthz", "/readyz", "/metrics")
BUCKETS = (0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0)
STARTED = time.time()
TRACER = None                   # an OpenTelemetry tracer once setup_tracing() ran; None = tracing off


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


def setup_tracing(exporter=None):
    """Turn tracing on (or not) and return the TracerProvider. Tests pass their own exporter (in memory)."""
    global TRACER
    kind = os.environ.get("OTEL_TRACES_EXPORTER", "none").strip().lower()
    if exporter is None and kind not in ("otlp", "console"):
        return None
    try:
        from opentelemetry import trace
        from opentelemetry.sdk.resources import Resource
        from opentelemetry.sdk.trace import TracerProvider
        from opentelemetry.sdk.trace.export import BatchSpanProcessor, ConsoleSpanExporter, SimpleSpanProcessor
    except ImportError:
        log("warning", "tracing requested but the OpenTelemetry SDK is not installed: tracing stays off")
        return None
    # Resource.create() also reads OTEL_SERVICE_NAME and OTEL_RESOURCE_ATTRIBUTES from the environment.
    provider = TracerProvider(resource=Resource.create({"service.name": "ob-shop-api", "service.version": VERSION,
                                                        "k8s.pod.name": POD}))
    if exporter is not None:
        provider.add_span_processor(SimpleSpanProcessor(exporter))
    elif kind == "otlp":
        from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
        provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter()))   # batches spans; never blocks a request
    else:
        provider.add_span_processor(SimpleSpanProcessor(ConsoleSpanExporter(formatter=lambda s: s.to_json(indent=None) + "\n")))
    trace.set_tracer_provider(provider)
    TRACER = trace.get_tracer("ob-shop-api", VERSION)
    log("info", "tracing on", exporter="test" if exporter is not None else kind,
        endpoint=os.environ.get("OTEL_EXPORTER_OTLP_ENDPOINT", "-"))
    return provider


@contextlib.contextmanager
def server_span(method, path, headers):
    """The request's span. It continues the caller's trace when a W3C traceparent header arrives."""
    if TRACER is None:
        yield None
        return
    from opentelemetry import propagate, trace
    ctx = propagate.extract(headers)            # headers: case-insensitive, like the request's
    route = route_label(path)
    with TRACER.start_as_current_span(f"{method} {route}", context=ctx, kind=trace.SpanKind.SERVER,
                                      attributes={"http.request.method": method, "url.path": path.split("?")[0],
                                                  "http.route": route}) as span:
        yield span


@contextlib.contextmanager
def db_span(operation, table):
    """One span per database query: where the time goes, and the error if the query fails (recorded on the span)."""
    if TRACER is None:
        yield None
        return
    from opentelemetry import trace
    with TRACER.start_as_current_span(f"{operation} {table}", kind=trace.SpanKind.CLIENT,
                                      attributes={"db.system.name": "postgresql", "db.operation.name": operation,
                                                  "db.collection.name": table,
                                                  "server.address": os.environ.get("DB_HOST", "")}) as span:
        yield span


def trace_ids(span):
    """(trace_id, span_id) as hex strings for logs and headers, or (None, None) when there is no recording span."""
    if span is None or not span.get_span_context().is_valid:
        return None, None
    c = span.get_span_context()
    return format(c.trace_id, "032x"), format(c.span_id, "016x")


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
                           password=os.environ.get("DB_PASSWORD", ""), connect_timeout=3,
                           options="-c statement_timeout=%d" % int(os.environ.get("DB_STATEMENT_TIMEOUT_MS", "2000")))


def init_db():
    with connect() as conn:
        conn.execute("CREATE TABLE IF NOT EXISTS products (id serial PRIMARY KEY, name text UNIQUE NOT NULL, price int NOT NULL)")
        if conn.execute("SELECT count(*) FROM products").fetchone()[0] == 0:
            for name, price in PRODUCTS:
                conn.execute("INSERT INTO products (name, price) VALUES (%s, %s)", (name, price))


def products():
    _, discount = settings()
    if db_mode():
        with db_span("SELECT", "products"), connect() as conn:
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
        if self.trace_id:
            self.send_header("X-Trace-ID", self.trace_id)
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
        with server_span("GET", self.path, self.headers) as span:
            self.trace_id, span_id = trace_ids(span)
            code = self.route()
            if span is not None:
                span.set_attribute("http.response.status_code", code)
                if code >= 500:
                    from opentelemetry.trace import Status, StatusCode
                    span.set_status(Status(StatusCode.ERROR))
        elapsed = time.perf_counter() - start
        METRICS.observe("GET", route_label(self.path), code, elapsed)
        if not self.path.startswith(("/healthz", "/readyz", "/metrics")):
            ids = {"trace_id": self.trace_id, "span_id": span_id} if self.trace_id else {}
            log("error" if code >= 500 else "info", "request", method="GET", path=self.path.split("?")[0], status=code,
                ms=round(elapsed * 1000, 1), request_id=self.request_id, **ids)

    def log_message(self, *args):
        pass


def main():
    major = int(VERSION.split(".")[0]) if VERSION.split(".")[0].isdigit() else 0
    if major >= 3 and not os.environ.get("PAYMENT_URL"):
        log("error", "PAYMENT_URL is required since version 3.0.0; refusing to start")
        sys.exit(1)
    provider = setup_tracing()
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
    if provider is not None:
        provider.shutdown()                     # sends the spans still waiting in the batch
    log("info", "stopped")


if __name__ == "__main__":
    main()
APP_PY
cat > api/requirements.txt <<'REQ_TXT'
psycopg[binary]==3.3.11
opentelemetry-sdk==1.46.2
opentelemetry-exporter-otlp-proto-http==1.46.2
REQ_TXT
cat > tests/test_app.py <<'TEST_PY'
import contextlib, io, json, os, sys, threading, unittest, urllib.error, urllib.request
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


try:
    from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter
except ImportError:                     # the SDK isn't installed here: the tracing tests are skipped, the others still run
    InMemorySpanExporter = None


@unittest.skipIf(InMemorySpanExporter is None, "OpenTelemetry SDK not installed (pip install -r api/requirements.txt)")
class TracingTest(unittest.TestCase):
    """Version 4.1.0: one SERVER span per request, continuing the caller's trace; its IDs in the log line and X-Trace-ID."""
    TRACE = "4bf92f3577b34da6a3ce929d0e0e4736"
    PARENT = "00f067aa0ba902b7"

    @classmethod
    def setUpClass(cls):
        os.environ.pop("DB_HOST", None)
        app.STATE["ready"] = True
        cls.spans = InMemorySpanExporter()
        cls.provider = app.setup_tracing(exporter=cls.spans)
        cls.server = ThreadingHTTPServer(("127.0.0.1", 0), app.Handler)
        cls.url = f"http://127.0.0.1:{cls.server.server_address[1]}"
        threading.Thread(target=cls.server.serve_forever, daemon=True).start()

    @classmethod
    def tearDownClass(cls):
        cls.server.shutdown()
        cls.provider.shutdown()
        app.TRACER = None

    def setUp(self):
        self.spans.clear()

    def test_continues_the_callers_trace(self):
        req = urllib.request.Request(self.url + "/api/products",
                                     headers={"traceparent": f"00-{self.TRACE}-{self.PARENT}-01"})
        out = io.StringIO()
        with contextlib.redirect_stdout(out), urllib.request.urlopen(req) as r:
            r.read()
            self.assertEqual(r.headers["X-Trace-ID"], self.TRACE)
        span = self.spans.get_finished_spans()[-1]
        self.assertEqual((span.name, span.kind.name), ("GET /api/products", "SERVER"))
        self.assertEqual(format(span.context.trace_id, "032x"), self.TRACE)
        self.assertEqual(format(span.parent.span_id, "016x"), self.PARENT)
        self.assertEqual(span.attributes["http.response.status_code"], 200)
        line = json.loads([x for x in out.getvalue().splitlines() if '"request"' in x][-1])
        self.assertEqual(line["trace_id"], self.TRACE)
        self.assertEqual(line["span_id"], format(span.context.span_id, "016x"))

    def test_new_trace_without_traceparent_and_error_status(self):
        os.environ["FAULT_PERCENT"] = "100"
        try:
            with contextlib.redirect_stdout(io.StringIO()):
                with self.assertRaises(urllib.error.HTTPError) as e:
                    urllib.request.urlopen(self.url + "/api/products")
            self.assertEqual(len(e.exception.headers["X-Trace-ID"]), 32)
        finally:
            os.environ["FAULT_PERCENT"] = "0"
        span = self.spans.get_finished_spans()[-1]
        self.assertIsNone(span.parent)
        self.assertEqual(span.status.status_code.name, "ERROR")

    def test_db_span_records_the_error(self):
        with self.assertRaises(RuntimeError):
            with app.db_span("SELECT", "products"):
                raise RuntimeError("canceling statement due to statement timeout")
        span = self.spans.get_finished_spans()[-1]
        self.assertEqual((span.name, span.kind.name, span.status.status_code.name), ("SELECT products", "CLIENT", "ERROR"))
        self.assertEqual(span.attributes["db.system.name"], "postgresql")
        self.assertEqual(span.events[0].name, "exception")


if __name__ == "__main__":
    unittest.main()
TEST_PY
echo "✔ api/app.py, api/requirements.txt and tests/test_app.py written"
```

</details>

Run the tests the way the image runs (Python 3.14 **with** the SDK), then without it:

```bash
source ~/codekerdos/labs/p8-env.sh
git diff --stat
docker run --rm -v "$PWD":/src:ro -w /src python:3.14-slim \
  sh -c 'pip install -q --root-user-action=ignore -r api/requirements.txt && python -m unittest discover -s tests' 2>&1 | grep -E '^(Ran|OK|FAILED)'
python3 -m unittest discover -s tests 2>&1 | grep -E '^(Ran|OK|FAILED)'
```

✅ **Checkpoint:** in the container `Ran 12 tests` and `OK`; on your laptop (no SDK) `Ran 12 tests` and `OK (skipped=3)`.

Now see real spans. Build the image locally and print spans to the console instead of sending them anywhere:

```bash
source ~/codekerdos/labs/p8-env.sh
docker build -q -t ob-shop-api:4.1.0-dev --build-arg APP_VERSION=4.1.0-dev .
docker run -d --rm --name api41 -p 18080:8080 -e PAYMENT_URL=http://local -e OTEL_TRACES_EXPORTER=console ob-shop-api:4.1.0-dev
sleep 2
curl -si -H 'traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01' localhost:18080/api/products | grep -iE '^x-(trace|request)-id'
curl -s -o /dev/null localhost:18080/api/info
docker logs api41 2>&1 | tail -4 | cut -c1-230
docker rm -f api41 >/dev/null
```

| In `app.py` 4.1.0 | Why |
|---|---|
| `setup_tracing()`: `TracerProvider`, `Resource` (`service.name`, `service.version`, `k8s.pod.name`) | Who produced the span. `OTEL_SERVICE_NAME` and `OTEL_RESOURCE_ATTRIBUTES` from the environment are merged in |
| `BatchSpanProcessor(OTLPSpanExporter())` | Spans are queued and sent in batches by a background thread: a slow Tempo never slows a request |
| `server_span()`: `propagate.extract(headers)` | Reads `traceparent`: the API's span becomes a **child** of the caller's span, in the **same** trace |
| Span name `GET /api/products` (the route, not the URL) | Bounded names, same rule as metric labels: `?session=abc` must not create new span names |
| `db_span("SELECT", "products")`, kind `CLIENT`, `db.system.name` … | Semantic conventions: standard attribute names, so any backend understands them |
| An exception inside a span | Recorded as an **event** on the span, status `ERROR`, then re-raised |
| `trace_id`, `span_id` in the log line; `X-Trace-ID` header | Log ↔ trace correlation; support can quote the header |
| `DB_STATEMENT_TIMEOUT_MS` (2 000) | A stuck query is cancelled after 2 s: the request fails fast instead of hanging. Remember it for the Fix-it |

✅ **Checkpoint:** `X-Trace-ID: 4bf92f3577b34da6a3ce929d0e0e4736` (the trace ID **you** sent) and an `X-Request-ID`; the logs show
`"msg": "tracing on"`, a span as JSON with `"name": "GET /api/products"`, `"kind": "SpanKind.SERVER"`,
`"parent_id": "0x00f067aa0ba902b7"`, and a request line ending with `"trace_id": "4bf92f35…"`. The `/api/info` call got a **new**
trace ID: no `traceparent`, so the API started a trace itself.

---

### ⭐ Step 2 — Release 4.1.0 Through CI

```bash
source ~/codekerdos/labs/p8-env.sh
git add api/app.py api/requirements.txt tests/test_app.py
git commit -qm "OB-8101: ob-shop-api 4.1.0: OpenTelemetry traces, trace IDs in logs, statement timeout"
git push -q && git tag v4.1.0 && git push -q origin v4.1.0
sleep 10; gh run watch "$(gh run list --workflow image.yml --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status
```

✅ **Checkpoint:** the `image` workflow ends `✓` and pushed `ghcr.io/<you>/ob-shop-api:4.1.0`. (CI's test step runs plain
`python3` without the SDK, so the 3 tracing tests are skipped there; lab 0811 makes CI install the requirements first.)

---

### ⭐ Step 3 — Grafana Tempo

```bash
source ~/codekerdos/labs/p8-env.sh
cat observability/tracing/tempo-values.yaml
helm upgrade --install tempo grafana-community/tempo --version 3.2.2 -n monitoring \
  -f observability/tracing/tempo-values.yaml --wait --timeout 5m
kubectl get statefulset,pod,svc,pvc -n monitoring -l app.kubernetes.io/name=tempo
kubectl get --raw /api/v1/namespaces/monitoring/services/tempo:3200/proxy/ready; echo
~/codekerdos/labs/promq.sh 'up{namespace="monitoring", job=~".*tempo.*"}'
```

| Setting in `tempo-values.yaml` | Why |
|---|---|
| Single binary (the `tempo` chart) | One pod does everything: receive, store, query. The `tempo-distributed` chart splits it for big volumes |
| `receivers.otlp` HTTP 4318 + gRPC 4317, `jaeger: null` | Accept OpenTelemetry only; fewer open ports |
| `retention: 24h`, `persistence` 5 Gi | Traces are big and short-lived; a day is plenty here. Production: 7–30 days in S3 |
| ClusterIP Service, no ingress | Reachable from inside the cluster only. You query it through Grafana or the API server proxy |
| `serviceMonitor` with `release: kps` | Tempo's own health in Prometheus: spans received, refused, bytes |

✅ **Checkpoint:** `tempo … deployed`, pod `tempo-0` `1/1 Running`, a `Bound` 5 Gi PVC, Service `tempo` with ports `3200`, `4317`,
`4318`; `/ready` prints `ready`; `up` is `1`.

---

### ⭐ Step 4 — Chart 1.2.0: Tracing On for the Shop

<details>
<summary>👉 <b>Click to view</b> — chart 1.2.0: the changed files (paste the whole block into your terminal, not into an editor)</summary>

```bash
source ~/codekerdos/labs/p8-env.sh
cat > charts/ob-shop/Chart.yaml <<'CHART_YAML'
apiVersion: v2
name: ob-shop
description: The Orbit Bazaar shop (web + api + PostgreSQL) on Kubernetes
type: application
version: 1.2.0
appVersion: "4.1.0"
CHART_YAML
cat > charts/ob-shop/values.yaml <<'VALUES_YAML'
# Default values for ob-shop 1.2.0. Override them per environment with -f <file> or --set key=value.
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
      memory: 64Mi                 # 1.2.0: the OpenTelemetry SDK needs about 20 MiB more
    limits:
      cpu: 300m
      memory: 192Mi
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

tracing:                           # chart 1.2.0 (Phase 8, lab 0809): OpenTelemetry traces from the api
  enabled: false
  endpoint: http://tempo.monitoring.svc:4318   # OTLP over HTTP; the SDK adds /v1/traces
  sampler: parentbased_traceidratio            # follow the caller's decision (Traefik's); else sample this ratio
  samplerRatio: "1.0"              # every request in the lab; busy production services keep 1–10 % or sample in a collector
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
          {{- if .Values.tracing.enabled }}
            - name: OTEL_TRACES_EXPORTER
              value: otlp
            - name: OTEL_EXPORTER_OTLP_ENDPOINT
              value: {{ .Values.tracing.endpoint | quote }}
            - name: OTEL_SERVICE_NAME
              value: ob-shop-api
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "deployment.environment.name={{ .Release.Namespace }},k8s.namespace.name={{ .Release.Namespace }}"
            - name: OTEL_TRACES_SAMPLER
              value: {{ .Values.tracing.sampler | quote }}
            - name: OTEL_TRACES_SAMPLER_ARG
              value: {{ .Values.tracing.samplerRatio | quote }}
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
echo "✔ chart 1.2.0 written"
```

</details>

| Change | Why |
|---|---|
| `version: 1.2.0`, `appVersion: "4.1.0"` | The default image tag becomes 4.1.0 |
| `tracing.enabled` → `OTEL_*` environment variables | The SDK's **standard** settings: any OpenTelemetry SDK, in any language, reads the same names |
| `OTEL_EXPORTER_OTLP_ENDPOINT=http://tempo.monitoring.svc:4318` | The SDK adds `/v1/traces`. The shop's NetworkPolicies only limit **incoming** traffic, so the API may call Tempo |
| `OTEL_TRACES_SAMPLER=parentbased_traceidratio`, ratio `1.0` | Follow the caller's sampling decision (Traefik's); when there is no caller, keep this share |
| memory request 64 Mi, limit 192 Mi | The SDK, its exporter and protobuf need about 20 MiB more |

Turn it on, upgrade, and look:

```bash
source ~/codekerdos/labs/p8-env.sh
grep -q '^tracing:' charts/values-shop.yaml || printf 'tracing:\n  enabled: true\n' >> charts/values-shop.yaml
helm lint charts/ob-shop -f charts/values-shop.yaml
helm upgrade shop charts/ob-shop -n shop -f charts/values-shop.yaml --rollback-on-failure --timeout 5m
kubectl get pods -n shop -l app.kubernetes.io/component=api -o jsonpath='{range .items[*]}{.metadata.name}{"  "}{.spec.containers[0].image}{"\n"}{end}'
kubectl logs -n shop -l app.kubernetes.io/component=api --tail=200 | grep -m1 'tracing on'
sleep 30
~/codekerdos/labs/tempoq.sh '{resource.service.name="ob-shop-api"}' 5
```

✅ **Checkpoint:** `shop` upgraded to `ob-shop-1.2.0`; both api pods run `…/ob-shop-api:4.1.0`; `"msg": "tracing on", "exporter":
"otlp", "endpoint": "http://tempo.monitoring.svc:4318"`; `tempoq.sh` lists 5 traces with root service `ob-shop-api` and root span
`GET /api/products` (the customers' requests; Traefik isn't tracing yet, so the API is the root).

---

### ⭐ Step 5 — Traefik Starts the Trace

```bash
source ~/codekerdos/labs/p8-env.sh
cat platform/traefik-tracing.yaml
helm upgrade traefik traefik/traefik --version 43.4.0 -n traefik \
  -f platform/traefik-values.yaml -f platform/traefik-metrics.yaml -f platform/traefik-tracing.yaml --wait
TID=$(openssl rand -hex 16); PSID=$(openssl rand -hex 8); echo "$TID" > ~/codekerdos/labs/0809/trace-id.txt
curl -s -o /dev/null -D - -H "traceparent: 00-$TID-$PSID-01" "http://$LB/api/products" | grep -iE '^(HTTP|x-trace-id)'
sleep 15
~/codekerdos/labs/tempoq.sh trace "$TID"
git add charts/ob-shop charts/values-shop.yaml platform/traefik-tracing.yaml observability/tracing/tempo-values.yaml
git commit -qm "OB-8101: Tempo, chart 1.2.0 with tracing, Traefik spans" && git push -q
```

Read the tree from the top:

| Span (indent = child) | Service | What it tells you |
|---|---|---|
| Traefik's entry point and router spans | `traefik` | The time from the edge to the backend, including the wait for nginx |
| (gap) | — | nginx isn't instrumented: its time shows up as the difference between Traefik's call and the API's span |
| `GET /api/products` | `ob-shop-api` | The API's own work; parent = Traefik's span, through the header nginx passed along |
| `SELECT products` | `ob-shop-api` | The database round trip, usually a millisecond or two |

✅ **Checkpoint:** `HTTP/1.1 200` and `X-Trace-ID` equal to **your** `$TID` (Traefik continued your trace, the API continued
Traefik's); the tree starts with Traefik spans, then `GET /api/products` and inside it `SELECT products`, about 5–6 spans in total;
the commit is pushed.

> 🧠 Traefik's `sampleRate: 1.0` is a **head-sampling** decision: made at the first hop, carried in the last two characters of
> `traceparent` (`-01` = sampled), followed by every service after it. Lower it and whole traces disappear, never half a trace.

---

### ⭐ Step 6 — Traces in Grafana, and TraceQL

```bash
source ~/codekerdos/labs/p8-env.sh
kubectl apply -f observability/tracing/datasources.yaml
kubectl rollout restart deployment/kps-grafana -n monitoring && kubectl rollout status deployment/kps-grafana -n monitoring --timeout=180s
~/codekerdos/labs/grafana-api.sh /api/datasources/uid/tempo | python3 -c 'import json, sys; d=json.load(sys.stdin); print(d["name"], d["type"], d["url"])'
~/codekerdos/labs/obs-ui.sh start
```

In Grafana (http://localhost:3000): **Explore → Tempo → TraceQL**, paste your trace ID from `trace-id.txt`, and open it as a
waterfall. Then run these queries, in Grafana **and** in the terminal with `~/codekerdos/labs/tempoq.sh '<query>'`:

| # | TraceQL | Question it answers |
|---|---|---|
| 1 | `{resource.service.name="ob-shop-api" && span.http.route="/api/products"}` | Every product request the API handled |
| 2 | `{span.http.response.status_code >= 500}` | Requests that failed, wherever they failed |
| 3 | `{kind=client && name="SELECT products" && duration > 20ms}` | Slow database calls only |
| 4 | `{resource.service.name="traefik"} >> {name="SELECT products"}` | Structural: traces where Traefik is an **ancestor** of a database span |
| 5 | `{resource.service.name="ob-shop-api"} \| select(span.http.route, span.http.response.status_code)` | Search, and show these attributes in the results |

Write what you found:

```bash
cat > ~/codekerdos/labs/0809/traceql.md <<'EOF'
1. <how many traces in the last minutes, root service>
2. <any 5xx? which service and route>
3. <how many slow SELECTs, and the slowest duration>
4. <does query 4 find traces? why does it need Traefik's spans>
5. <what select() adds to the results>
EOF
vim ~/codekerdos/labs/0809/traceql.md
git add observability/tracing/datasources.yaml && git commit -qm "OB-8101: Grafana Tempo data source as code" && git push -q
```

✅ **Checkpoint:** `Tempo tempo http://tempo.monitoring.svc:3200`; your trace opens as a waterfall with the same spans as in the
terminal; query 1 returns traces, query 2 usually returns none (or the odd chaos leftover), query 3 few or none, query 4 returns
traces; `traceql.md` has five filled lines.

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 7 — What Does 100 % Sampling Cost?  ·  *stretch*

```bash
~/codekerdos/labs/promq.sh 'sum(rate(tempo_distributor_spans_received_total[10m]))'
~/codekerdos/labs/promq.sh 'sum(rate(tempo_distributor_bytes_received_total[10m]))'
~/codekerdos/labs/promq.sh 'sum(rate(traefik_entrypoint_requests_total{entrypoint="web"}[10m]))'
kubectl exec -n monitoring tempo-0 -- du -sh /var/tempo
```

Write `~/codekerdos/labs/0809/sampling.md`: spans per second and per request, bytes per span, the projected size of a day at 100 %
and at 10 %, and why the sampling decision must be made at Traefik and not separately in each service.

✅ **Checkpoint:** about 5–6 spans per request, a few hundred bytes each, tens of MB a day at 100 %; at 10 % a tenth. Per-service
random sampling would keep a Traefik span here and an API span there: broken traces. Head sampling at the edge (or **tail
sampling** in an OpenTelemetry Collector, which decides after seeing the whole trace and can keep all errors) keeps traces whole.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "Broken, but All Green"  ·  ~15 min

> 🎫 **Incident OB-8102 · from Asha, 02:10:** "Products page: spinner, then an error. Every pod is `Running` and `Ready`, CPU is
> idle, nothing was deployed tonight. The logs only say `database error`. Find it."

Create the problem (someone's "nightly migration", started by hand and forgotten):

```bash
kubectl exec -n shop shop-db-0 -c postgres -- sh -c 'PGAPPNAME=nightly-migration psql -q -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "BEGIN; LOCK TABLE products IN ACCESS EXCLUSIVE MODE; SELECT pg_sleep(1800);"' >/dev/null 2>&1 &
sleep 60
```

Investigate, from the outside in:

```bash
source ~/codekerdos/labs/p8-env.sh
kubectl get pods -n shop
shop /api/products
~/codekerdos/labs/promq.sh 'sum by (status) (rate(http_requests_total{namespace="shop", route="/api/products"}[1m]))'
kubectl logs -n shop -l app.kubernetes.io/component=api --tail=50 | grep -m2 'database error'
~/codekerdos/labs/tempoq.sh '{name="SELECT products" && status=error}' 3
```

Open one of those traces (`tempoq.sh trace <id>`, or in Grafana), then look inside PostgreSQL:

```bash
kubectl exec -i -n shop shop-db-0 -c postgres -- sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"' <<'SQL'
SELECT pid, application_name, state, now() - xact_start AS open_for, left(query, 70) AS query
FROM pg_stat_activity
WHERE pid IN (SELECT unnest(pg_blocking_pids(pid)) FROM pg_stat_activity);
SQL
```

1. Why are the pods `Ready` while the product list fails?
2. What does the trace show that the metrics and logs didn't?
3. Fix it, and prove the shop recovered.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. The readiness probe calls `/readyz`, which runs `SELECT 1`: it needs a connection, not the `products` table. The lock blocks
   only queries on `products`. Health checks prove the process and its dependencies are **reachable**, not that every feature
   works: that's what the SLO alerts (lab 0805) and synthetic probes are for.
2. Metrics: 503s on `/api/products` (and the burn-rate alert soon pages Slack). Logs: `database error`, `QueryCanceled`. The trace
   shows **where and how**: the `SELECT products` span lasts exactly **2.0 s** (the statement timeout), status `ERROR`, with an
   `exception` event `canceling statement due to statement timeout`. A query that always waits 2 s and is then cancelled isn't
   slow SQL: it's **waiting for a lock**. `pg_blocking_pids` names the blocker: `nightly-migration`, `active` for minutes, holding
   `LOCK TABLE products IN ACCESS EXCLUSIVE MODE`.
3. End the blocking session (in production: first ask its owner; a real migration may need to be rolled back cleanly):

```bash
kubectl exec -i -n shop shop-db-0 -c postgres -- sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"' <<'SQL'
SELECT pid, application_name, pg_terminate_backend(pid) AS terminated
FROM pg_stat_activity
WHERE pid IN (SELECT unnest(pg_blocking_pids(pid)) FROM pg_stat_activity);
SQL
wait 2>/dev/null
sleep 60
source ~/codekerdos/labs/p8-env.sh
shop /api/products | head -c 120; echo
~/codekerdos/labs/promq.sh 'sum by (status) (rate(http_requests_total{namespace="shop", route="/api/products"}[1m]))'
~/codekerdos/labs/tempoq.sh '{name="SELECT products" && duration > 1s}' 3
```

   `nightly-migration … t`; products return again; after a minute only `status="200"` remains; new traces have `SELECT products`
   in milliseconds (the query above lists only the old failures, all from before the fix).

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0809/incident.md <<'EOF'
Symptom: <what customers, pods, metrics and logs showed>
Cause:   <what the trace showed, and what PostgreSQL showed>
Fix:     <the change and the proof; one way to prevent it>
EOF
vim ~/codekerdos/labs/0809/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0809/incident.md <<'EOF'
Symptom: /api/products returned 503 after about 2 s for every customer; pods Running and Ready, CPU idle; metrics showed 503s only on /api/products; logs said database error QueryCanceled
Cause:   traces showed every SELECT products span lasting exactly 2.0 s with status ERROR and the exception "canceling statement due to statement timeout": waiting on a lock; pg_blocking_pids named session nightly-migration holding LOCK TABLE products IN ACCESS EXCLUSIVE MODE
Fix:     terminated the blocking backend with pg_terminate_backend; 503s stopped within a minute, new SELECT spans take milliseconds; prevent: run migrations through CI with lock_timeout set, never by hand in an open transaction
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0809/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- An **OpenTelemetry Collector** sits between services and the backend: batching, retries, removing sensitive attributes, and
  **tail sampling** (keep every error and every slow trace, 5 % of the rest). Apps send to the Collector, never straight to Tempo.
- **Auto-instrumentation** (`opentelemetry-instrument`, the OpenTelemetry Operator's injected agents) covers HTTP servers, clients
  and database drivers without code changes; manual spans are added where business meaning matters.
- Tempo runs in microservices mode (`tempo-distributed`) with traces in S3; its **metrics generator** turns spans into RED metrics
  and a service graph in Prometheus.
- Trace context crosses queues and async jobs too (message headers), and the trace ID is a standard log field everywhere.
- Spans never carry secrets or personal data: attribute names are reviewed like log fields.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0809
cat > ~/codekerdos/labs/0809/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0809 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0809/verify-result.txt for submission.
# Read-only: it reads your Kubernetes cluster (kubectl), your AWS account and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0809; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
tq()  { kubectl get --raw "/api/v1/namespaces/monitoring/services/tempo:3200/proxy/api/search?q=$(enc "$1")&limit=20" 2>/dev/null | pj 'len(d.get("traces", []))'; }
sql() { kubectl exec -i -n shop shop-db-0 -c postgres -- sh -c 'psql -tA -U "$POSTGRES_USER" -d "$POSTGRES_DB"' 2>/dev/null; }
c_tempo()   { [ "$(helm list -n monitoring -o json 2>/dev/null | pj '[r["chart"] + " " + r["status"] for r in d if r["name"] == "tempo"][0]')" = "tempo-3.2.2 deployed" ] \
              && [ "$(k get --raw /api/v1/namespaces/monitoring/services/tempo:3200/proxy/ready)" = ready ]; }
c_chart()   { [ "$(helm list -n shop -o json 2>/dev/null | pj '[r["chart"] for r in d if r["name"] == "shop"][0]')" = ob-shop-1.2.0 ] \
              && k get deploy shop-api -n shop -o json | pj 'json.dumps(d["spec"]["template"]["spec"]["containers"][0])' | grep -q '"value": "otlp"' \
              && [ "$(k get pods -n shop -l app.kubernetes.io/component=api -o jsonpath='{.items[*].spec.containers[0].image}' | tr ' ' '\n' | grep -c ':4\.1\.')" -ge 2 ]; }
c_apitr()   { [ "$(tq '{resource.service.name="ob-shop-api"}')" -ge 1 ] 2>/dev/null; }
c_edge()    { [ "$(tq '{resource.service.name="traefik"} >> {resource.service.name="ob-shop-api"}')" -ge 1 ] 2>/dev/null \
              && raw "$GHUSER/ob-shop-k8s" platform/traefik-tracing.yaml | grep -q 'tempo.monitoring.svc:4318'; }
c_db()      { [ "$(tq '{kind=client && name="SELECT products"}')" -ge 1 ] 2>/dev/null; }
c_mytrace() { T=$(cat "$DIR/trace-id.txt" 2>/dev/null); [ "${#T}" -eq 32 ] \
              && k get --raw "/api/v1/namespaces/monitoring/services/tempo:3200/proxy/api/v2/traces/$T" | grep -q 'ob-shop-api'; }
c_logs()    { k logs -n shop -l app.kubernetes.io/component=api --tail=40 | grep -q '"trace_id": "[0-9a-f]\{32\}"'; }
c_ds()      { [ "$("$LABS/grafana-api.sh" /api/datasources/uid/tempo 2>/dev/null | pj 'd["type"]')" = tempo ] \
              && raw "$GHUSER/ob-shop-k8s" observability/tracing/datasources.yaml | grep -q 'uid: tempo'; }
c_git()     { raw "$GHUSER/ob-shop-k8s" charts/ob-shop/Chart.yaml | grep -q '^version: 1.2.0' \
              && raw "$GHUSER/ob-shop-k8s" charts/values-shop.yaml | grep -A1 '^tracing:' | grep -q 'enabled: true' \
              && raw "$GHUSER/ob-shop-k8s" observability/tracing/tempo-values.yaml | grep -q 'jaeger: null'; }
c_traceql() { filled "$DIR/traceql.md" && [ "$(grep -cE '^[1-5]\. .{8,}' "$DIR/traceql.md")" -eq 5 ]; }
c_lock()    { [ "$(echo "SELECT count(*) FROM pg_stat_activity WHERE application_name = 'nightly-migration';" | sql)" = 0 ] \
              && [ "$(pv 'sum(rate(http_requests_total{namespace="shop",route="/api/products",status=~"5.."}[2m])) or vector(0)' | cut -c1-4)" = 0 ]; }
c_incident(){ incident "$DIR/incident.md" && grep -qiE 'lock' "$DIR/incident.md"; }
c_sampling(){ filled "$DIR/sampling.md" && [ "$(wc -l < "$DIR/sampling.md")" -ge 4 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · cluster: $(kubectl config current-context 2>/dev/null)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Tempo 3.2.2 deployed and ready"                      "Step 3" c_tempo
check 10 core    "Shop on chart 1.2.0, api 4.1.x with OTLP on"         "Step 4" c_chart
check 10 core    "Tempo has traces from ob-shop-api"                   "Step 4: wait a minute, check the api logs for 'tracing on'" c_apitr
check 10 core    "Traefik spans are parents of api spans"              "Step 5" c_edge
check 5  core    "Database spans (SELECT products)"                    "Step 1 / Step 4" c_db
check 10 core    "Your own trace ID is in Tempo"                       "Step 5: trace-id.txt" c_mytrace
check 5  core    "Log lines carry trace_id"                            "Step 4" c_logs
check 10 core    "Grafana Tempo data source (live and in Git)"         "Step 6" c_ds
check 5  core    "Chart, values and Tempo values in GitHub"            "Steps 4–5: git push" c_git
check 5  core    "traceql.md: five answers"                            "Step 6" c_traceql
check 10 core    "No blocking session, no 5xx on /api/products"        "Fix-it, question 3" c_lock
check 10 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 5  stretch "sampling.md"                                         "Step 7" c_sampling
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0809/verify.sh.tmp ~/codekerdos/labs/0809/verify.sh && chmod +x ~/codekerdos/labs/0809/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0809/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0809/verify.sh
```

| Check | Points |
|---|---|
| Tempo and the instrumented shop | 20 |
| Traces: API, Traefik, database, your own | 35 |
| Logs, Grafana, Git, TraceQL | 25 |
| Fix-it and `incident.md` | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0809/verify-result.txt`
2. `traceql.md` and `incident.md` (and `sampling.md` if you did the stretch) from `~/codekerdos/labs/0809`
3. A screenshot of your trace from Step 5 as a waterfall in Grafana (Traefik → `GET /api/products` → `SELECT products`)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Container tests: `pip` errors | No network from Docker, or a proxy | `docker run --rm python:3.14-slim pip download -q psycopg` to test; fix Docker's DNS/proxy settings |
| api logs: `tracing requested but the OpenTelemetry SDK is not installed` | An image built from the old `requirements.txt` | Check `api/requirements.txt` has the two `opentelemetry-*` lines; tag a new patch version |
| api logs: `Failed to export … ConnectionError` | Tempo not running, or the endpoint is wrong | `kubectl get pods -n monitoring -l app.kubernetes.io/name=tempo`; the endpoint is `http://tempo.monitoring.svc:4318` (no `/v1/traces`: the SDK adds it) |
| `tempoq.sh`: `the server could not find the requested resource` | Wrong Service name or port | `kubectl get svc tempo -n monitoring`: must list `3200` |
| `tempoq.sh trace` prints `0 spans` | Spans not flushed yet, or a typo in the ID | Wait 15–30 s (batching); the ID is 32 hex characters |
| Traefik spans missing | Upgrade without the tracing values file | Repeat Step 5's `helm upgrade` with all three `-f` files; `kubectl logs -n traefik deploy/traefik \| grep -i otlp` |
| Grafana: no **Tempo** data source | The sidecar didn't pick up the ConfigMap | `kubectl get cm -n monitoring -l grafana_datasource=1`; restart Grafana again |
| api pods `OOMKilled` | Old 128 Mi limit | Chart 1.2.0's values set 192 Mi: check `charts/ob-shop/values.yaml` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep Tempo and tracing: lab 0810 links logs to these traces, and Mini Project 7 uses them.

```bash
~/codekerdos/labs/obs-ui.sh stop
docker image rm ob-shop-api:4.1.0-dev >/dev/null 2>&1 || true
rm -f ~/codekerdos/labs/0809/start-lab.sh
~/codekerdos/labs/k8s-pause.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A trace is a tree of timed spans sharing one trace ID; `traceparent` carries it from hop to hop.
- OpenTelemetry is the standard: one SDK, standard `OTEL_*` settings, OTLP to any backend; Tempo stores and searches traces cheaply.
- Name spans by route, use semantic-convention attributes, record errors on spans, and put the trace ID in every log line.
- Sample at the edge (or in a collector with tail sampling) so traces stay whole.
- A green health check isn't a working feature; a trace shows where a request actually waited.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- The OpenTelemetry Collector and tail sampling
- Auto-instrumentation and the OpenTelemetry Operator
- Tempo's metrics generator (span metrics, service graphs), exemplars linking metrics to traces
- Jaeger, Zipkin and commercial tracing backends

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [OpenTelemetry: traces](https://opentelemetry.io/docs/concepts/signals/traces/) · [Python SDK](https://opentelemetry.io/docs/languages/python/) · [SDK environment variables](https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/)
- [W3C Trace Context](https://www.w3.org/TR/trace-context/) · [Semantic conventions for HTTP](https://opentelemetry.io/docs/specs/semconv/http/http-spans/) and [databases](https://opentelemetry.io/docs/specs/semconv/database/)
- [Grafana Tempo](https://grafana.com/docs/tempo/latest/) · [TraceQL](https://grafana.com/docs/tempo/latest/traceql/) · [Traefik tracing](https://doc.traefik.io/traefik/reference/install-configuration/observability/tracing/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0810 — Logs with Loki and Grafana Alloy: LogQL, and Logs ↔ Traces](0810-loki-alloy.md)
