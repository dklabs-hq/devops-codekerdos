# Cheat Sheet — Monitoring, Logging & Security (Phase 8)

| Covers | Labs | Versions |
|---|---|---|
| PromQL, Prometheus on Kubernetes and on VMs, Alertmanager, Grafana, Elasticsearch / Kibana / Filebeat, OpenTelemetry / Tempo / TraceQL, Loki / Alloy / LogQL, Trivy, cosign / Kyverno, Vault / External Secrets, AWS security services | 0801–0816 and the assignment | Prometheus 3.17.0 · Alertmanager 0.35.1 · node_exporter 1.13.1 · blackbox 0.30.0 · kube-prometheus-stack 96.9.5 · ECK 3.6.0 · Elastic Stack 9.6.0 · OTel SDK 1.46.2 · Tempo 3.1.2 · Loki 3.7.11 · Alloy 1.23 · Trivy 0.76.2 · cosign 3.1.7 · Kyverno 1.20.0 · Vault 2.2.2 · ESO 3.0.0 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📈 PromQL

| Want | Query |
|---|---|
| Is it up? | `up{job="node"}` · `up == 0` |
| Requests per second | `sum(rate(http_requests_total{namespace="shop"}[5m]))` |
| … by route and status | `sum by (route, status) (rate(http_requests_total[5m]))` |
| Error ratio (safe when no errors yet) | `(sum(rate(http_requests_total{status=~"5.."}[5m])) or vector(0)) / sum(rate(http_requests_total[5m]))` |
| p95 latency from a histogram | `histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))` |
| Top 5 memory users | `topk(5, sum by (namespace, pod) (container_memory_working_set_bytes{container!=""}))` |
| CPU busy per node | `1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))` |
| Memory available | `node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes` |
| Disk full within a day? | `predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[1h], 24*3600) < 0` |
| Restarts in the last hour | `increase(kube_pod_container_status_restarts_total[1h]) > 0` |
| Series per scrape (cardinality) | `scrape_samples_scraped` · `topk(10, count by (__name__) ({__name__=~".+"}))` |
| Minutes with errors in the last hour | `count_over_time((sum(rate(x_total{status=~"5.."}[1m])) > 0)[60m:30s]) * 30 / 60` |
| Did an alert fire today? | `max_over_time(ALERTS{alertname="X", alertstate="firing"}[24h])` |

**Rules of thumb:** `rate()` only on counters; windows ≥ 4 × the scrape interval (`$__rate_interval` in Grafana); `sum by (le)`
before `histogram_quantile`; labels from a small known set.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Prometheus on VMs (the assignment)

**node_exporter as a service** (`/etc/systemd/system/node_exporter.service`):

```ini
[Service]
User=node_exporter
ExecStart=/usr/local/bin/node_exporter --web.listen-address=:9100 --collector.systemd
Restart=on-failure
NoNewPrivileges=true
ProtectSystem=strict
```

**Scrape jobs** (`/etc/prometheus/prometheus.yml`): a static job with several targets, a custom job, and EC2 discovery:

```yaml
global:
  scrape_interval: 30s
rule_files: ["/etc/prometheus/rules/*.yml"]
alerting:
  alertmanagers: [{ static_configs: [{ targets: ["127.0.0.1:9093"] }] }]
scrape_configs:
  - job_name: prometheus                      # Prometheus itself
    static_configs: [{ targets: ["127.0.0.1:9090"] }]
  - job_name: lab-nodes                       # several static targets, with a label
    static_configs:
      - targets: ["10.0.1.10:9100", "10.0.1.11:9100"]
        labels: { env: lab }
  - job_name: node                            # every running instance tagged Project=kirana-express
    ec2_sd_configs:
      - region: ap-south-1
        port: 9100
        filters: [{ name: "tag:Project", values: ["kirana-express"] }]
    relabel_configs:
      - { source_labels: [__meta_ec2_tag_Name], target_label: instance }
      - { source_labels: [__meta_ec2_tag_Role], target_label: role }
  - job_name: storefront                      # blackbox: probe http://<ip>/healthz
    metrics_path: /probe
    params: { module: [http_2xx] }
    ec2_sd_configs: [{ region: ap-south-1, port: 80, filters: [{ name: "tag:Role", values: ["web"] }] }]
    relabel_configs:
      - { source_labels: [__address__], regex: "(.+):80", replacement: "http://${1}/healthz", target_label: __param_target }
      - { source_labels: [__meta_ec2_tag_Name], target_label: instance }
      - { target_label: __address__, replacement: "127.0.0.1:9115" }
```

| Command | What it does |
|---|---|
| `promtool check config prometheus.yml` · `promtool check rules rules.yml` | Validate before reloading |
| `promtool test rules tests.yml` | Unit-test alerts |
| `curl -X POST localhost:9090/-/reload` (with `--web.enable-lifecycle`) or `systemctl reload prometheus` (SIGHUP) | Reload without restart |
| `curl -s localhost:9090/api/v1/targets \| jq '.data.activeTargets[] \| {job: .labels.job, health}'` | Target health from the API |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ☸️ Prometheus on Kubernetes (kube-prometheus-stack)

| Object | Selected by | Notes |
|---|---|---|
| `ServiceMonitor` | `release: kps` | Selects **Services**; endpoint `port: http`, `path: /metrics`, `sampleLimit` |
| `PodMonitor` | `release: kps` | Selects pods directly |
| `Probe` | `release: kps` | Blackbox targets; job `probe/<ns>/<name>` |
| `PrometheusRule` | `release: kps` | Recording and alerting rules (`.spec.groups`) |
| Dashboard ConfigMap | `grafana_dashboard: "1"` | The sidecar loads it into Grafana |

```bash
kubectl get prometheus -n monitoring kps-prometheus -o jsonpath='{.spec.serviceMonitorSelector}'
kubectl get servicemonitor,podmonitor,probe,prometheusrule -A
kubectl get --raw "/api/v1/namespaces/monitoring/services/kps-prometheus:http-web/proxy/api/v1/query?query=up"
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔔 Alerting rules and Alertmanager

```yaml
- alert: ShopErrorBudgetBurnFast              # 14.4× budget speed over 1 h AND 5 m (SLO 99.5 %)
  expr: shop:sli_errors:ratio_rate5m > (14.4 * 0.005) and shop:sli_errors:ratio_rate1h > (14.4 * 0.005)
  for: 2m
  labels: { severity: critical, team: shop }
  annotations:
    summary: The shop is burning its monthly error budget 14× too fast
    description: '{{ $value | humanizePercentage }} of /api/products requests fail (last 5 minutes).'
    runbook_url: https://github.com/OWNER/ob-shop-k8s/blob/main/runbooks/ShopErrorBudgetBurn.md
```

```yaml
route:
  receiver: "null"
  group_by: [alertname, namespace]
  routes:                                     # first match wins; matchers are exact and case-sensitive
    - { receiver: slack-shop, matchers: ['team = "shop"'] }
    - { receiver: slack-platform, matchers: ['severity =~ "critical|warning"'] }
inhibit_rules:
  - { source_matchers: ['alertname = "ShopApiDown"'], target_matchers: ['team = "shop"', 'alertname != "ShopApiDown"'], equal: [team] }
receivers:
  - name: "null"
  - name: slack-shop
    slack_configs: [{ api_url_file: /etc/alertmanager/secrets/slack-webhook/shop, send_resolved: true }]
```

| Command | What it does |
|---|---|
| `amtool check-config alertmanager.yml` | Validate |
| `amtool config routes test --config.file=alertmanager.yml team=shop severity=critical` | Which receiver gets it |
| `amtool config routes --alertmanager.url=http://localhost:9093` | The live routing tree |
| `amtool alert add alertname=Test team=shop severity=critical --annotation=summary=…` | A test alert |
| `amtool silence add alertname=X --duration=2h --comment="ticket: reason"` · `amtool silence query` · `amtool silence expire ID` | Silences |

| SLO 99.5 % / 30 days | Value |
|---|---|
| Error budget | 0.5 % of requests · 216 minutes of full outage |
| Fast burn 14.4× | Budget gone in 50 h · alert over 1 h and 5 m, `for: 2m` |
| Slow burn 6× | Budget gone in 5 days · alert over 6 h and 30 m, `for: 15m` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📊 Grafana as code

**Provisioning** on a VM (`/etc/grafana/provisioning/…`):

```yaml
# datasources/kirana.yml
apiVersion: 1
datasources:
  - { name: Prometheus, uid: prometheus, type: prometheus, access: proxy, url: "http://127.0.0.1:9090", isDefault: true, editable: false }
---
# dashboards/kirana.yml
apiVersion: 1
providers:
  - { name: kirana, folder: Kirana Express, type: file, disableDeletion: true, options: { path: /var/lib/grafana/dashboards } }
```

| Task | How |
|---|---|
| Install (Ubuntu) | Key in `/etc/apt/keyrings/grafana.asc`, `deb [signed-by=…] https://apt.grafana.com stable main`, `apt install grafana=<version>`, `apt-mark hold grafana` |
| Uninstall | `systemctl stop grafana-server`, `apt-mark unhold grafana`, `apt purge grafana`, remove the source, key, `/etc/grafana`, `/var/lib/grafana` |
| Local only | `[server] http_addr = 127.0.0.1` · reach it with `ssh -L 3000:127.0.0.1:3000 …` |
| Admin password | `[security] admin_password` from a secret store (Vault, a Kubernetes Secret), never in Git |
| Unified Alerting → Slack | **Alerting → Contact points** (Slack webhook) → **Alert rules** (query, condition, pending period) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📜 Elasticsearch, Kibana, Filebeat

| Command (lab helpers) | What it does |
|---|---|
| `es.sh GET '/_cluster/health?pretty'` · `GET '/_cat/nodes?v'` · `GET '/_cat/allocation?v'` | Health, nodes, disk |
| `es.sh GET '/_cat/indices?v&expand_wildcards=all'` · `GET '/_data_stream?pretty'` | Indices and data streams |
| `es.sh GET '/filebeat-*/_count' '{"query":{"term":{"kubernetes.namespace":"shop"}}}'` | Count documents |
| `es.sh PUT /_ilm/policy/filebeat '{"policy":{"phases":{"hot":{"actions":{"rollover":{"max_age":"1d"}}},"delete":{"min_age":"3d","actions":{"delete":{}}}}}}'` | Retention |
| `es.sh GET '/filebeat-*/_field_caps?fields=shop.*'` | Which fields exist |
| `es.sh PUT /_cluster/settings '{"persistent":{"cluster.routing.allocation.disk.watermark.flood_stage":null}}'` | Reset a setting to its default |
| `kibana.sh POST /api/data_views/data_view '{"data_view":{"id":"x","title":"filebeat-*","timeFieldName":"@timestamp"}}'` | A data view |
| `kibana.sh POST /api/saved_objects/_export '{"objects":[{"type":"dashboard","id":"…"}],"includeReferencesDeep":true}'` | Export a dashboard as NDJSON |

| KQL | Means |
|---|---|
| `kubernetes.namespace : "shop" and shop.status >= 500` | Equality and a range |
| `kubernetes.namespace : ("shop" or "traefik")` | One of several values |
| `not kubernetes.namespace : "logging"` | Negation |
| `shop.request_id : "ob-trace-140312"` | One request |
| `message : "password authentication failed"` | Phrase in text |

**Filebeat on a VM** (`/etc/filebeat/filebeat.yml`, mode 600):

```yaml
filebeat.modules:
  - module: nginx
    access: { enabled: true, var.paths: ["/var/log/nginx/access.log*"] }
    error: { enabled: true, var.paths: ["/var/log/nginx/error.log*"] }
output.elasticsearch:
  hosts: ["https://10.80.1.20:9200"]
  username: "filebeat_writer"
  password: "${ES_PWD}"                       # filebeat keystore add ES_PWD --stdin
  ssl.certificate_authorities: ["/etc/filebeat/kirana-ca.crt"]
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧵 Traces: OpenTelemetry, Tempo, TraceQL

| Setting / query | What it does |
|---|---|
| `OTEL_TRACES_EXPORTER=otlp` · `OTEL_EXPORTER_OTLP_ENDPOINT=http://tempo.monitoring.svc:4318` | Send spans over OTLP/HTTP (the SDK adds `/v1/traces`) |
| `OTEL_SERVICE_NAME` · `OTEL_RESOURCE_ATTRIBUTES=k=v,…` · `OTEL_TRACES_SAMPLER=parentbased_traceidratio` + `_ARG` | Who, extra attributes, sampling that follows the caller |
| `traceparent: 00-<32 hex trace>-<16 hex parent span>-01` | W3C context; `-01` = sampled |
| `{resource.service.name="ob-shop-api" && span.http.route="/api/products"}` | Spans of one service and route |
| `{span.http.response.status_code >= 500}` · `{status=error}` | Failed requests · spans with errors |
| `{kind=client && name="SELECT products" && duration > 20ms}` | Slow database calls (`duration` is intrinsic) |
| `{resource.service.name="traefik"} >> {name="SELECT products"}` | Structural: Traefik is an ancestor of the span |
| `{ } \| select(span.http.route)` | Show attributes in the results |
| `tempoq.sh '<TraceQL>'` · `tempoq.sh trace <id>` | From the terminal (API server proxy) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🪵 Loki, Alloy, LogQL

| Query / setting | What it does |
|---|---|
| `{namespace="shop", container="api"}` | Stream selector (uses the index: labels only) |
| `… \|= "error"` · `… != "healthz"` · `… \|~ "5\\d\\d"` | Line filters (scan the text) |
| `… \| json \| status >= 500` · `… \| logfmt` | Parse, then filter on the parsed fields |
| `… \| trace_id="4bf9…"` | Filter on structured metadata |
| `sum by (status) (count_over_time({…} \| json [5m]))` | Metric from logs |
| `quantile_over_time(0.95, {…} \| json \| unwrap ms [5m]) by (pod)` | Latency from a numeric field |
| `topk(5, sum by (namespace, container) (bytes_over_time({namespace=~".+"}[1h])))` | Who logs the most |
| Alloy: `stage.labels` for `level`; `stage.structured_metadata` for `trace_id`, `request_id` | Labels bounded, per-request values as metadata |
| `lokiq.sh '<LogQL>'` · `lokiq.sh labels` · `lokiq.sh values pod` | From the terminal |

**Rule:** a label is OK if it has a few dozen values at most. Watch `loki_discarded_samples_total{reason="stream_limit"}`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛡️ Trivy

| Command | What it does |
|---|---|
| `trivy image --severity HIGH,CRITICAL --ignore-unfixed IMAGE` | Image vulnerabilities you can fix |
| `trivy image --format cyclonedx --output sbom.cdx.json IMAGE` · `trivy sbom sbom.cdx.json` | SBOM · re-scan it |
| `trivy image --scanners license IMAGE` | Licences |
| `trivy fs --config trivy.yaml .` | Repository: dependencies, secrets, misconfigurations (`exit-code: 1` = gate) |
| `trivy config --helm-values values.yaml charts/ob-shop` | Misconfigurations of the rendered chart |
| `trivy k8s --include-namespaces shop --disable-node-collector --report summary` | What runs |
| `trivy fs --format sarif --output trivy.sarif --exit-code 0 .` | A report for GitHub code scanning |

```yaml
# .trivyignore.yaml — accepted risks, each with a reason and a review date
vulnerabilities:
  - id: CVE-2026-12345
    statement: "Not reachable: the API never parses untrusted XML (OB-8092)"
    expired_at: 2027-03-01
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ Signing and admission: cosign, Kyverno

| Command / setting | What it does |
|---|---|
| `permissions: id-token: write` (one job) · `cosign sign --yes IMAGE@sha256:…` | Keyless signature of a digest in CI |
| `cosign attest --yes --type cyclonedx --predicate sbom.cdx.json IMAGE@sha256:…` | Signed SBOM statement |
| `cosign verify IMAGE --certificate-identity-regexp '^https://github.com/OWNER/REPO/.github/workflows/image.yml@refs/tags/v' --certificate-oidc-issuer https://token.actions.githubusercontent.com` | Verify who signed (both options, always) |
| `cosign verify-attestation IMAGE --type cyclonedx …` | Verify the SBOM statement |
| `kubectl get imagevalidatingpolicy` · `kubectl get policyreports -n shop -o wide` | The policy, and what passed or failed |
| `kubectl apply --dry-run=server -f pod.yaml` | Every admission check, nothing stored |

```yaml
# ImageValidatingPolicy (policies.kyverno.io/v1), the parts that matter
validationActions: [Audit]          # → [Deny] once reports are clean
failurePolicy: Fail
matchImageReferences: [{glob: "ghcr.io/OWNER/ob-shop-api*"}]
attestors:
  - name: release
    cosign:
      keyless:
        identities:
          - issuer: https://token.actions.githubusercontent.com
            subjectRegExp: '^https://github\.com/OWNER/REPO/\.github/workflows/image\.yml@refs/tags/v[0-9]+\.[0-9]+\.[0-9]+$'
validations:
  - expression: >-
      images.containers.filter(i, i.startsWith("ghcr.io/OWNER/ob-shop-api")).all(i, verifyImageSignatures(i, [attestors.release]) > 0)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗝️ Vault and the External Secrets Operator

| Command | What it does |
|---|---|
| `vault operator init -key-shares=1 -key-threshold=1 -format=json > ~/codekerdos/labs/secrets/vault-init.json` (umask 077) | Initialise once (lab: one key; production: 5/3 or KMS auto-unseal) |
| `vault-unseal.sh` | After every start: Vault is sealed |
| `vault secrets enable -path=secret kv-v2` · `vault kv put secret/shop/db -` (JSON on stdin) · `vault kv patch secret/shop/db password=-` | KV v2; values on stdin, never as arguments |
| `vault policy write shop-db-read - < shop-db-read.hcl` | `path "secret/data/shop/db" { capabilities = ["read"] }`: note `data/` |
| `vault auth enable kubernetes` · `vault write auth/kubernetes/role/shop bound_service_account_names=shop-secrets bound_service_account_namespaces=shop audience=vault token_policies=shop-db-read token_ttl=15m` | Who may log in, and what they get |
| `kubectl get externalsecret,secretstore -n shop` | Sync status |
| `kubectl annotate externalsecret db-credentials -n shop force-sync="$(date +%s)" --overwrite` | Sync now |

**Rotation:** Vault → force-sync (Secret) → `ALTER USER CURRENT_USER PASSWORD …` (SQL on stdin) → restart the pods.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ☁️ AWS security services

| Command | What it does |
|---|---|
| `aws guardduty create-detector --enable --features Name=S3_DATA_EVENTS,Status=DISABLED …` | Foundational detection only |
| `aws guardduty create-sample-findings --detector-id D --finding-types 'Backdoor:EC2/C&CActivity.B!DNS'` | Safe samples |
| `aws guardduty get-remaining-free-trial-days --detector-id D --account-ids ACCOUNT` | Trial days left |
| `aws guardduty create-filter --action ARCHIVE --finding-criteria '{…}' …` | Archive expected findings with a reason |
| `aws events test-event-pattern --event-pattern file://p.json --event '{…}'` | Test a pattern |
| `aws securityhub enable-security-hub --no-enable-default-standards` · `batch-enable-standards` | One standard (FSBP) |
| `aws configservice put-configuration-recorder … --recording-group 'allSupported=false,resourceTypes=…'` | Record only what's needed |
| `aws freetier get-account-plan-state --region us-east-1` | Plan, credits left |

```json
{ "source": ["aws.guardduty"], "detail-type": ["GuardDuty Finding"], "detail": { "severity": [{ "numeric": [">=", 7] }] } }
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔐 Never

- A webhook URL, Grafana or Elasticsearch password, kubeconfig, Vault's `vault-init.json` or an Ansible vault key in Git, a chat, a
  screenshot or an AI tool.
- Admin UIs (Grafana, Prometheus, Alertmanager, Kibana) on a public address: port-forward or SSH tunnel.
- A Loki label per request, user or trace; a `cosign verify` without identity and issuer; an image policy widened to `.*`.
- `curl -k`, `tlsSkipVerify`, `ssl.verification_mode: none` "to get it working".
- A security gate with `continue-on-error`, or an ignore list without expiry dates.
- GuardDuty, Security Hub, Config or the cluster left running after the lab.
