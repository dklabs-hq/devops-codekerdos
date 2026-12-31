# Session Notes — Session 49: Central Logging with ELK

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 8 · Monitoring, Logging & Security | 49 of 53 (4 of 8 in Phase 8) | [0807](0807-elk-on-kubernetes.md) · [0808](0808-kibana-for-operators.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

The **ECK operator** runs Elasticsearch and Kibana from two small manifests, a **Filebeat DaemonSet** ships every container's
logs with Kubernetes metadata into a **data stream** that **ILM** deletes after 3 days; then the API's JSON lines become
**fields**, operators ask questions in **KQL**, follow one request by its **ID**, keep dashboards in Git and run a **log alert**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Why central logging: logs vanish with pods; the cost of every line |
| 0:10–0:45 | 0807 Steps 0–4: the operator, Elasticsearch, Kibana, Filebeat; `es.sh` with TLS verified |
| 0:45–0:55 | 0807 Step 5 and Fix-it: 3-day ILM; flood-stage watermark blocks writes |
| 0:55–1:20 | 0808 Steps 0–3: JSON into fields, a data view, KQL, one request by its ID |
| 1:20–1:40 | 0808 Steps 4–5: a Lens dashboard exported as NDJSON; an Elasticsearch query rule |
| 1:40–1:52 | 0808 Fix-it: a processor reading a field that doesn't exist |
| 1:52–2:00 | Both `verify.sh`; `k8s-pause.sh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### The pipeline

| Concept | What it means | Remember |
|---|---|---|
| **ECK** | An operator: `Elasticsearch`, `Kibana`, `Beat` objects → StatefulSets, certificates, users, Secrets | The `elastic` password is in `logs-es-elastic-user` |
| **Filebeat DaemonSet** | One per node, reads `/var/log/containers`, adds pod/namespace/node | Needs root and hostPath: only the `logging` namespace allows it |
| **Data stream** | One name to write to; hidden backing indices behind it | `filebeat-9.6.0` → `.ds-filebeat-9.6.0-…-000001` |
| **ILM** | Rollover, then delete whole indices by age | Retention is a cost decision |
| **Disk watermarks** | 85 % low, 90 % high, 95 % flood stage (blocks writes) | Health `green` doesn't mean writable |

![Central logging with ECK](images/0807-elk-on-kubernetes.svg)

### Using the logs

| Concept | What it means | Remember |
|---|---|---|
| **`decode_json_fields`** | Turns a JSON string in `message` into fields | Conditional (`if:`) and with a `target` |
| **Data view** | Indices + time field for Kibana | Created with the API: repeatable |
| **KQL** | `field : value`, ranges, `and/or/not` | No pipes: that's ES\|QL |
| **Request ID** | One value through every hop, logged | From "this request failed" to its line |
| **Saved objects** | Dashboards, data views as NDJSON | Export to Git, import on a new cluster |
| **ES query rule** | Kibana checks a query on a schedule | Free licence: Index and Server log connectors only |

![Kibana for operators](images/0808-kibana-operators.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `helm upgrade --install elastic-operator elastic/eck-operator --version 3.6.0 -n elastic-system --create-namespace` | The operator |
| `kubectl get elasticsearch,kibana,beat -n logging` | Health and phase of each |
| `es.sh GET '/_cluster/health?pretty'` · `es.sh GET '/_cat/indices?v&expand_wildcards=all'` | Talk to Elasticsearch (TLS verified, password on stdin) |
| `es.sh PUT /_ilm/policy/filebeat '{…}'` | Retention |
| `kibana.sh POST /api/data_views/data_view '{…}'` · `POST /api/saved_objects/_export` | Data views and exports |
| `kubectl logs -n logging -l beat.k8s.elastic.co/name=filebeat --tail=30` | Why logs aren't arriving |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Shipping the logging stack's own logs | A feedback loop of noise | `drop_event` for namespace `logging` |
| Replicas on a one-node cluster | Health stays `yellow` | `number_of_replicas: 0` (lab only) |
| "Early warning" by lowering watermarks | Writes blocked at a 5 % full disk | Monitor disk percent; leave watermarks |
| `curl -k` and passwords on the command line | MITM risk; passwords in history and `ps` | `--cacert` with ECK's CA; `--config -` on stdin |
| Decoding every container's logs as JSON | Error fields everywhere | Condition on namespace and container |
| `fields: ["msg"]` (a key inside the JSON) | Silently does nothing | `fields: ["message"]`: the event field holding the text |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Three master-eligible nodes across zones, replicas, snapshots to S3; hot–warm–cold or searchable snapshots for long retention.
- Applications log in a shared schema (ECS or OpenTelemetry); heavier parsing in ingest pipelines tested with `_simulate`.
- Per-team users and roles, SSO; log rules page through a paid connector or a webhook into the incident tool.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: KQL From a Question

```text
Write a KQL query for Kibana: requests from the shop API (kubernetes.namespace "shop", container "api") that returned 5xx in the
last hour. The fields are shop.status (long), shop.path (keyword), shop.ms (float). KQL only, no pipes.
```

**Prove it:** paste the query in Discover and compare the count with an Elasticsearch `_count` using the same conditions in DSL;
check every field name against `es.sh GET '/filebeat-*/_field_caps?fields=shop.*'`. Give the AI field **names**, never log lines.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. How do logs get from a container to Elasticsearch on Kubernetes? Why a DaemonSet?
2. Data streams, backing indices, rollover and ILM: how do they fit together?
3. Elasticsearch is green but nothing is being written. What do you check?
4. Parse at the shipper or at query time? Why?
5. How do you correlate a slow request in metrics with its log line?
6. How do you keep Kibana dashboards and rules reproducible?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [ECK](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s) · [Filebeat on Kubernetes](https://www.elastic.co/docs/reference/beats/filebeat/running-on-kubernetes) · [Data streams](https://www.elastic.co/docs/manage-data/data-store/data-streams)
- [KQL](https://www.elastic.co/docs/explore-analyze/query-filter/languages/kql) · [Elasticsearch query rule](https://www.elastic.co/docs/explore-analyze/alerting/alerts/rule-type-es-query)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 50 — **Tracing and Loki**: OpenTelemetry traces in Grafana Tempo, then Loki and Alloy with logs linked to traces.
