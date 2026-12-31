# Session Notes — Session 50: Tracing and Loki

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 8 · Monitoring, Logging & Security | 50 of 53 (5 of 8 in Phase 8) | [0809](0809-opentelemetry-tempo.md) · [0810](0810-loki-alloy.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

The API gets the **OpenTelemetry** SDK and Traefik starts each **trace** at the edge, so one request becomes a tree of timed
**spans** in **Grafana Tempo**, searchable with **TraceQL** and named by a trace ID that also sits in every log line; then
**Grafana Alloy** ships the same container logs to **Loki**, which indexes only a few **labels**, keeps per-request values as
**structured metadata**, answers **LogQL**, and links logs and traces both ways in Grafana.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Why traces: "where did the time go?" across Traefik, nginx, the API and PostgreSQL |
| 0:10–0:35 | 0809 Steps 0–3: the SDK in the API (4.1.0), spans on the console, the release, Tempo |
| 0:35–0:55 | 0809 Steps 4–6: chart 1.2.0 with tracing, Traefik spans, your own trace ID, TraceQL in Grafana |
| 0:55–1:05 | 0809 Fix-it: pods `Ready`, products failing: a lock, seen in a 2.0 s span |
| 1:05–1:35 | 0810 Steps 0–4: Loki, Alloy, LogQL, logs ↔ traces in Grafana |
| 1:35–1:50 | 0810 Step 5 and Fix-it: Loki vs Elasticsearch in numbers; a request-ID label hits the stream limit |
| 1:50–2:00 | Both `verify.sh`; `k8s-pause.sh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Traces

| Concept | What it means | Remember |
|---|---|---|
| **Trace / span** | One request's journey / one timed step in it, with a parent | Span names are routes, not URLs: bounded, like labels |
| **`traceparent`** | W3C header: version, trace ID, parent span ID, flags (`-01` = sampled) | Every hop must pass it on; an uninstrumented hop shows as a gap |
| **OpenTelemetry** | The standard: SDKs, `OTEL_*` settings, OTLP | `OTEL_EXPORTER_OTLP_ENDPOINT` without `/v1/traces`: the SDK adds it |
| **Server / client spans** | The request handled / a call made (here the SQL query) | Errors are recorded on the span as an `exception` event |
| **Head sampling** | Decided at the first hop, followed by the rest | Per-service random sampling breaks traces; tail sampling needs a collector |
| **Tempo + TraceQL** | Cheap trace store; `{span.http.response.status_code >= 500}`, `{a} >> {b}` | Query through Grafana or the API server proxy; nothing public |

![Distributed tracing with OpenTelemetry and Tempo](images/0809-tracing-tempo.svg)

### Logs in Loki

| Concept | What it means | Remember |
|---|---|---|
| **Stream** | One distinct label set; its own index entry and chunks | Labels: few, bounded (`namespace`, `pod`, `container`, `app`, `level`) |
| **Structured metadata** | Values stored with the line, filterable, not indexed | `trace_id`, `request_id`: unique per request, so never labels |
| **Alloy pipeline** | `discovery.kubernetes` → `relabel` → `local.file_match` → `loki.source.file` → `loki.process` → `loki.write` | Parse JSON only in a `stage.match` for the containers that log JSON |
| **LogQL** | `{selector} \|= "text" \| json \| status >= 500`; `count_over_time(...)` | Selector first (index), then scanning |
| **Stream limit** | `max_global_streams_per_user` refuses lines that need new streams | New pods lose logs first; alert on `loki_discarded_samples_total` |
| **Loki vs Elasticsearch** | Labels + compressed chunks vs an index on every field | Loki: cheap ops logs next to metrics; ES: ad-hoc search, security, long retention |

![Logs with Loki and Alloy](images/0810-loki-alloy.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `helm upgrade --install tempo grafana-community/tempo --version 3.2.2 -n monitoring -f observability/tracing/tempo-values.yaml` | Tempo |
| `curl -H "traceparent: 00-$TID-$PSID-01" "http://$LB/api/products"` | Send a request with a trace ID you chose |
| `tempoq.sh '<TraceQL>'` · `tempoq.sh trace <id>` | Search Tempo / print one trace as a span tree |
| `helm upgrade --install loki grafana-community/loki --version 22.8.1 …` · `… alloy grafana/alloy --version 1.17.0 …` | Loki and Alloy |
| `lokiq.sh '<LogQL>'` · `lokiq.sh labels` · `lokiq.sh values pod` | Query Loki from the terminal |
| `kubectl apply -f observability/tracing/datasources.yaml` + restart Grafana | Tempo and Loki data sources, linked, as code |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Span names with IDs or query strings | Thousands of span names; search and metrics break | Name by route: `GET /api/products` |
| A service that doesn't pass `traceparent` on | Traces split in two | Propagate in every hop (proxies usually forward headers) |
| Sampling separately in each service | Half traces | Decide at the edge, `parentbased_*` samplers downstream |
| `request_id` or `trace_id` as a Loki label | A stream per request; stream limit; Loki memory grows | Structured metadata |
| Parsing every container as JSON | Errors on lines that aren't JSON | `stage.match` on the containers that log JSON |
| `/readyz` green, so "the app is fine" | Health checks don't exercise every feature | SLO alerts, probes, and traces show the real path |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- An OpenTelemetry Collector in front of the backends: batching, scrubbing attributes, tail sampling (all errors, all slow traces).
- Tempo and Loki in their distributed modes on S3, or a managed service; Tempo's metrics generator for RED metrics and a service map.
- One collector per node (Alloy or the OTel Collector) for logs, metrics and traces, with shared labels so every signal links.
- One log store per purpose: running Elasticsearch and Loki for the same logs, as in this session, doubles the bill.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: TraceQL and LogQL From a Question

```text
Write a TraceQL query for Grafana Tempo: traces where the service ob-shop-api has a CLIENT span named "SELECT products" that took
longer than 500 ms. Then write a LogQL query for Loki: lines from namespace shop, container api, parsed as JSON, with status >= 500
in the last hour, counted per pod. Labels in Loki: namespace, pod, container, app, level. Queries only.
```

**Prove it:** run both with `tempoq.sh` and `lokiq.sh` (they fail loudly on syntax errors); check every attribute against a real
span (`tempoq.sh trace <id>`) and every label against `lokiq.sh labels`. AIs often invent labels (`service="api"`) or use
`span.duration` instead of the intrinsic `duration`. Give the AI attribute and label **names**, never log lines or trace contents.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What is a span, and how does a trace cross from one service to the next?
2. Head sampling vs tail sampling: which keeps every error, and what does it need?
3. Pods are `Ready` but a feature fails. How would traces help you find out why?
4. Why does Loki index only labels? What goes wrong with a label per request?
5. When would you choose Loki over Elasticsearch, and the other way round?
6. How do you link a log line to its trace and back in Grafana?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [OpenTelemetry concepts](https://opentelemetry.io/docs/concepts/) · [W3C Trace Context](https://www.w3.org/TR/trace-context/) · [Grafana Tempo](https://grafana.com/docs/tempo/latest/) · [TraceQL](https://grafana.com/docs/tempo/latest/traceql/)
- [Loki labels](https://grafana.com/docs/loki/latest/get-started/labels/) · [LogQL](https://grafana.com/docs/loki/latest/query/) · [Grafana Alloy](https://grafana.com/docs/alloy/latest/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 51 — **Security scanning and AWS security services**: Trivy in depth, then GuardDuty and Security Hub.
