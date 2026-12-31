# Quiz — Session 50: Tracing and Loki

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What does the W3C `traceparent` header carry from one hop to the next?

- **A.** The customer's session cookie and the request ID, so each service can log them
- **B.** Only the trace ID; every service invents its own parent span ID
- **C.** The trace ID, the ID of the calling (parent) span, and the sampling flag
- **D.** The list of all spans recorded so far, compressed, for the next service to extend

### Q2 · Apply

In lab 0809 Step 1 you sent `traceparent: 00-4bf92f35…-00f067aa0ba902b7-01` to the API in a local container. What proves the API
**continued** your trace instead of starting a new one?

- **A.** `X-Trace-ID` equals the trace ID you sent, and the printed span's `parent_id` is `0x00f067aa0ba902b7`
- **B.** `X-Request-ID` equals `4bf92f35…`, and the log line's `level` is `info` for that request
- **C.** The printed span has `"kind": "SpanKind.CLIENT"` and a `parent_id` of `null`
- **D.** The container's log shows `tracing on` with the exporter `console` before the request

### Q3 · Recall

The chart sets `OTEL_EXPORTER_OTLP_ENDPOINT=http://tempo.monitoring.svc:4318`, without `/v1/traces`. Why does that work?

- **A.** Tempo accepts spans on any path of port 4318, so the path doesn't matter at all
- **B.** Port 4318 is OTLP over gRPC, which has no paths; HTTP would need 4317
- **C.** Grafana's Tempo data source rewrites the address when it queries Tempo
- **D.** The SDK appends the signal's path (`/v1/traces`) to the base endpoint it's given

### Q4 · Analyse

In the 0809 Fix-it every `/api/products` request failed after 2 s, yet both api pods were `Running` and `Ready`. Why?

- **A.** The readiness probe was disabled by chart 1.2.0, so Kubernetes couldn't notice anything
- **B.** `/readyz` runs `SELECT 1`, which needs a database connection but not the locked `products` table
- **C.** Kyverno kept the old pods `Ready` because the new image wasn't signed yet
- **D.** Traefik served cached product lists while the pods were failing, so probes passed

### Q5 · Apply

Every `SELECT products` span lasted **exactly** 2.0 s, status `ERROR`, event `canceling statement due to statement timeout`.
What does that pattern point to?

- **A.** The `products` table has no index, so each scan takes two seconds
- **B.** The query waited (here on a lock) until the 2-second statement timeout cancelled it
- **C.** Tempo dropped the second half of each span because its disk was full
- **D.** Network latency between the API and Tempo added two seconds to every span

### Q6 · Recall

Why is the sampling decision made once, at Traefik, with `parentbased_*` samplers downstream?

- **A.** Services written in Python can't sample; only proxies like Traefik can
- **B.** Sampling at the edge is cheaper because Traefik has more CPU than the API pods
- **C.** Independent random decisions per service keep some spans of a trace and drop others: broken traces
- **D.** TraceQL can only search traces whose root span was produced by a proxy

### Q7 · Recall

Which of these should be a **label** in Loki?

- **A.** `container`: a few dozen values, the same for every line of a container
- **B.** `request_id`: it makes looking up one request faster
- **C.** `trace_id`: it's how Grafana links logs to traces
- **D.** The full URL path with its query string, for filtering by page

### Q8 · Analyse

In the 0810 Fix-it, after `request_id` became a label, the **new** api pods had no logs in Loki but old pods' lines still arrived.
Why?

- **A.** Alloy can't read the log files of pods that started after Alloy itself started
- **B.** Loki's 72-hour retention deleted the new pods' lines immediately after the deploy
- **C.** The JSON stage failed for new pods because their log lines carried a new field
- **D.** The stream limit was reached: Loki refuses lines that need a **new** stream, and new pods mean new streams

### Q9 · Apply

Which LogQL query returns the number of 5xx lines per api pod over the last 5 minutes?

- **A.** `{namespace="shop"} | status >= 500 | count by (pod)`
- **B.** `sum by (pod) (rate(http_requests_total{namespace="shop", status=~"5.."}[5m]))`
- **C.** `count_over_time({namespace="shop", container="api", status="500"}[5m])`
- **D.** `sum by (pod) (count_over_time({namespace="shop", container="api"} | json | status >= 500 [5m]))`

### Q10 · Analyse

Kirana's security team wants to search a year of logs on arbitrary fields; the on-call engineers want cheap logs next to metrics
and traces. What fits, based on lab 0810's comparison?

- **A.** Loki for both, because it is cheaper and LogQL can search any field quickly
- **B.** Elasticsearch for the security team's searches and long retention; Loki for the operational logs
- **C.** Elasticsearch for both, because Loki can't keep logs for more than three days
- **D.** Neither: Prometheus with high-cardinality labels can hold the logs as well
