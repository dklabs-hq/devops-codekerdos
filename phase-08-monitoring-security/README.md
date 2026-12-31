# 🔭 Monitoring, Logging & Security (Phase 8, Weeks 21–23)

> **Version 1.0-rc · December 2026.** Environment: **WSL2** on the learner's laptop with kubectl, kops, Helm, Trivy, promtool and
> amtool and the AWS and GitHub CLIs; the **kops cluster** from Phase 6, rebuilt in `ap-south-1` **inside an AWS credit budget**; a
> free **Slack** workspace. Becomes **1.0** after the first batch has run every session.

Learners make the Orbit Bazaar shop **observable** and **secure**. kube-prometheus-stack collects metrics; the API is instrumented
with RED metrics and a request ID; dashboards and an SLO are built as code; alerts are tested and routed to Slack; a game day ends in
a blameless postmortem. ECK runs Elasticsearch, Kibana and Filebeat for central logs with fields, KQL and log alerts. OpenTelemetry traces go to
Grafana Tempo, and Loki with Grafana Alloy keeps logs linked to those traces. Trivy produces SBOMs and gates every change; cosign
signs every release keylessly and Kyverno admits only signed images; Vault and the External Secrets Operator own the database
password; GuardDuty and Security Hub watch the AWS account. AI drafts rules, routes, queries and runbooks, and tools prove them. Every lab is a ticket from **Orbit Bazaar**; the phase ends with **Mini Project 7** (a reproducible observability
and security baseline, an unannounced drill, then everything deleted) and an assignment for **Kirana Express**: the same on plain VMs
with Terraform and Ansible.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗺️ The Sessions

| # | Session | Time | Labs and deliverables |
|---|---|---|---|
| 46 | [Observability and the platform](session-46-observability-platform/notes-session-46.md) | 2 h | [0801](session-46-observability-platform/0801-cluster-for-observability.md) · [0802](session-46-observability-platform/0802-prometheus-stack.md) · [Monitoring, logging & security cheat sheet](session-46-observability-platform/cheatsheet-observability-security.md) |
| 47 | [Metrics for the app](session-47-metrics-dashboards/notes-session-47.md) | 2 h | [0803](session-47-metrics-dashboards/0803-instrument-the-app.md) · [0804](session-47-metrics-dashboards/0804-dashboards-slos.md) |
| 48 | [Alerting and incidents](session-48-alerting-incidents/notes-session-48.md) | 2 h | [0805](session-48-alerting-incidents/0805-alerting-slack.md) · [0806](session-48-alerting-incidents/0806-game-day.md) |
| 49 | [Central logging with ELK](session-49-central-logging-elk/notes-session-49.md) | 2 h | [0807](session-49-central-logging-elk/0807-elk-on-kubernetes.md) · [0808](session-49-central-logging-elk/0808-kibana-for-operators.md) |
| 50 | [Tracing and Loki](session-50-tracing-loki/notes-session-50.md) | 2 h | [0809](session-50-tracing-loki/0809-opentelemetry-tempo.md) · [0810](session-50-tracing-loki/0810-loki-alloy.md) |
| 51 | [Security scanning and AWS security services](session-51-security/notes-session-51.md) | 2 h | [0811](session-51-security/0811-trivy-deep.md) · [0812](session-51-security/0812-aws-security-services.md) |
| 52 | [Supply chain and secrets](session-52-supply-chain-secrets/notes-session-52.md) | 2 h | [0813](session-52-supply-chain-secrets/0813-cosign-kyverno.md) · [0814](session-52-supply-chain-secrets/0814-vault-external-secrets.md) |
| 53 | [🤖 AI Insight + Mini Project 7](session-53-ai-mini-project-7/notes-session-53.md) | 2 h | [0815](session-53-ai-mini-project-7/0815-ai-observability-security.md) · 🏗️ [0816 — Observe and secure the shop](session-53-ai-mini-project-7/0816-mini-project-7-observe-and-secure.md) · 📝 [Assignment Phase 8](session-53-ai-mini-project-7/assignment-phase-8-observability.md) |

Every session folder also has `notes-session-NN.md` and `quiz-session-NN.md` (10 questions, 15 minutes). Each session is **2 hours**:
two compact core labs (or one AI lab and the mini project, built live); stretch steps and the assignment are homework.

| Lab | What learners build | Fix-it |
|---|---|---|
| 0801 | The kops cluster again; credit check, US$35 gross-usage budget, nightly auto-pause; the shop from Git | A pod `Pending` on memory requests → right-size them |
| 0802 | kube-prometheus-stack 96.9.5 from values in Git; UIs by port-forward; PromQL, RED and USE | Traefik's ServiceMonitor without `release: kps` |
| 0803 | API 4.0.0 with `/metrics` and request IDs; chart 1.1.0 ServiceMonitor + NetworkPolicy; a blackbox probe | Full URLs as labels: cardinality, `sampleLimit` |
| 0804 | A panel by hand; recording rules; an SLO and error budget; a dashboard generator as a ConfigMap | `rate(…[15s])` → "No data" |
| 0805 | Burn-rate and symptom alerts with promtool tests; Alertmanager → two Slack channels, tested in CI; silences | `team = "Shop"`: matchers are case-sensitive |
| 0806 | Runbooks; a database outage and a CPU storm; impact in PromQL; a blameless postmortem | `kubectl set env` drift found with `kubectl diff` |
| 0807 | ECK, Elasticsearch, Kibana, Filebeat; a data stream with 3-day ILM; `es.sh` with TLS verified | Disk watermarks at 1 % block every write |
| 0808 | JSON logs into fields; a data view and KQL; one request by its ID; a dashboard in Git; a log alert rule | `decode_json_fields` reading `msg` |
| 0809 | API 4.1.0 with the OpenTelemetry SDK; Tempo 3.1; chart 1.2.0 with tracing; Traefik spans; your own trace ID; TraceQL in Grafana | Pods `Ready`, products failing: a lock seen in 2.0 s spans |
| 0810 | Loki 3.7 monolithic, Alloy DaemonSet; labels vs structured metadata; LogQL; logs ↔ traces in Grafana; Loki vs Elasticsearch measured | `request_id` as a label hits the stream limit |
| 0811 | Trivy 0.76.2: image scan, SBOM, licences, repository, chart and cluster scans; accepted risks with expiry; SARIF + gate; v4.1.1 with its SBOM | PyYAML 5.3 behind `continue-on-error` |
| 0812 | SNS + EventBridge (numeric severity); GuardDuty samples and a real test-domain finding; Security Hub CSPM on a 3-type Config recorder; triage; all off | A pattern matching `"HIGH"` |
| 0813 | cosign 3.1.7 keyless signing and SBOM attestation in CI (v4.1.2); verification by identity and issuer; Kyverno 1.20 `ImageValidatingPolicy`, Audit then Deny | A main-branch build, signed but refused: don't widen the identity |
| 0814 | Vault 2.2 (init, unseal, KV v2, least-privilege policy, Kubernetes auth); External Secrets Operator 3.0 owns `db-credentials`; a rotation end to end | KV v2 policy without `data/` → `SecretSyncedError` |
| 0815 | Schema-only AI context and a safety check; an AI alert, route and query proved by tools; an AI log | An AI runbook that deletes everything → a linter in CI |
| 0816 | 🏗️ Mini Project 7: `install.sh`, logs in Grafana with a read-only user, security evidence, a drill, a postmortem, delete everything | The drill: a database password changed behind the Secret's back |

> 🤖 **AI in every session.** Each session's notes end with an **AI Insight** (explain a query, review labels, draft a runbook, write
> KQL, triage a scan, review a postmortem), and lab 0815 is about proving AI output with tools. Rules: the program's
> [**AI guidelines**](../ai-guidelines.md). Never paste logs, webhook URLs, kubeconfig, Secrets, account IDs, IPs or full scan reports
> into an AI tool; lab 0815's `ai-safe.sh` refuses them.

> **Syllabus fit:** Prometheus and Grafana S46–S48 · ELK central logging S49 · Trivy S51 (from Phase 5, now in depth) · Mini Project 7:
> dashboards, central logs and security scans S53 · plus alerting to Slack, SLOs, incident response, distributed tracing and Loki
> (S50), image signing, admission policy and a secrets manager (S52) and AWS security services (GuardDuty, Security Hub) for
> production depth.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ☁️ What Runs on AWS, and What It Costs

| Part | Choice |
|---|---|
| Region | `ap-south-1` (Mumbai) |
| Cluster | kops `ob-k8s.k8s.local`: one c7i-flex.large control plane, two m7i-flex.large workers (8 GiB each, for Elasticsearch and Prometheus), Cilium, API and load balancer open to **your IP as a /32** only |
| Credit guards | Lab 0801 refuses to build with less than US$40 of credits; budget `ob-phase8` (US$35 on **gross** usage, emails at 50/80/100 %); EventBridge Scheduler pauses the cluster at 23:30 IST every night; `k8s-pause.sh` after each session |
| Credentials | **No access keys**: SSO (`aws login --remote`), kops with exported short-lived credentials, a 24-hour kubeconfig; Slack webhooks and Grafana/Elasticsearch passwords only in Kubernetes Secrets; the database password from Vault (its init file only in `~/codekerdos/labs/secrets/`); images signed keylessly (no signing key exists) |
| UIs | Prometheus, Alertmanager, Grafana and Kibana only through `kubectl port-forward` (`obs-ui.sh`), never on a public address; Tempo, Loki and Vault have no UI or ingress at all |
| AWS security services | GuardDuty and Security Hub CSPM within their 30-day trials, with AWS Config limited to three resource types; switched off in lab 0812's cleanup |

The cluster costs about **US$0.34 an hour** running and about **US$0.80 a day** paused (disks and the state bucket). The whole phase
is about **US$27–30 of credits** with the habits above (8 sessions over about 3 weeks). Mini Project 7 deletes the cluster, the state store, the night schedules and
the alert path. The assignment's build window (three VMs for about 3 hours) costs about US$0.60.

> ⚠️ **AWS rules (unchanged since Phase 3):** card and phone verified, root MFA, a budget alert, no access keys anywhere, clean up after
> every lab. If a key leaks: deactivate it in IAM and tell the trainer. **AWS Free plan** accounts close after 6 months, so most
> learners are on the **Paid plan** by now: credits still apply for 12 months from sign-up, and anything beyond them is billed.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 How Every Lab Works

| Part | What it is |
|---|---|
| 🏁 **Start here** | One block that checks the cluster, GitHub and AWS, updates `ob-shop-k8s` and writes the lab's files; safe to run again |
| 🎫 **Ticket** | A short request from an Orbit Bazaar team: why this lab matters |
| ⭐ **Core steps** | Finished in class, each with a ✅ *checkpoint* showing the **expected output** |
| 🚀 **Stretch steps** | For fast finishers, or homework |
| 🧪 **Fix-it** | A small, real incident; learners record **Symptom / Cause / Fix** in `incident.md` |
| 🏢 **In production** | How real teams do it |
| 🔎 **`verify.sh`** | Checks the learner's **real** cluster (Prometheus, Alertmanager, Grafana and Elasticsearch through the API server or short-lived port-forwards), AWS account and GitHub repository: ✅/❌, a score and a **proof code** |
| 🧹 **Cleanup** | Removes the lab's leftovers and pauses the cluster |

**Pass mark:** 70 % of the core points. **Lab folders:** `~/codekerdos/labs/<lab number>`. The shop and everything around it live in
the learner's public repository **`ob-shop-k8s`** (from Phase 6):

```text
ob-shop-k8s/
├── api/ tests/ web/ Dockerfile     the shop (API 4.1.x: /metrics, request IDs, OpenTelemetry traces)
├── charts/ob-shop                  chart 1.2.0: ServiceMonitor, NetworkPolicy from monitoring, chaos ConfigMap, tracing
├── platform/                       Traefik values, its metrics and its tracing
├── observability/                  kps and Alertmanager values, rules + tests, dashboards, blackbox, logging/ (ECK), tracing/ (Tempo,
│                                   data sources), loki/ (Loki, Alloy), install.sh
├── runbooks/                       one per alert, linted in CI
├── security/                       kyverno/ (image policy), vault/, external-secrets/, evidence.sh → EVIDENCE.md
├── ai/                             ai-context.sh, ai-safe.sh
├── postmortems/                    the drill's postmortem
└── .github/workflows/              image.yml (scan before push, SBOM, keyless signature + attestation), security.yml (SARIF + gate),
                                    observability.yml (promtool, amtool, runbook lint)
```

The assignment continues the Phase 7 repository **`kirana-iac`**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📁 Layout

```text
phase-08-monitoring-security/
├── README.md
├── session-46-observability-platform/ … session-53-ai-mini-project-7/   notes, quiz, labs, cheat sheet, images/
└── answer-keys/             TRAINERS ONLY: quiz keys, Mini Project 7 key, assignment key
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📮 Submissions and the Proof Code

Learners submit `verify-result.txt`, `incident.md` and any file the lab lists. The proof code on the last line is a fingerprint of the
result above it:

```bash
head -n -1 verify-result.txt | sha256sum | cut -c1-12   # must equal the proof code
```

Never accept kubeconfig files, Slack webhook URLs, Grafana or Elasticsearch passwords, `kubectl get secret` output, AWS credentials,
private keys, Vault's `vault-init.json` (unseal key, root token), the Ansible vault password (`~/.ansible/kirana-vault-pass`), screenshots showing account IDs, IPs or email addresses, or
`secrets/` or `backups/` folders in submissions.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Versions Used (December 2026)

| Tool | Version | Notes |
|---|---|---|
| kops · Kubernetes · kubectl | 1.37.0 · 1.37.4 · 1.37.4 | As in Phase 6 (kops doesn't support 1.38 yet) |
| Helm · Traefik chart · Gateway API | 4.3.3 · 43.4.0 · v1.7.1 | From Phase 6 |
| kube-prometheus-stack | 96.9.5 | Prometheus Operator, Prometheus, Alertmanager, Grafana, node-exporter, kube-state-metrics |
| Prometheus / promtool · Alertmanager / amtool | 3.17.0 · 0.35.1 | Release tarballs, SHA-256 pinned |
| prometheus-blackbox-exporter chart · blackbox_exporter · node_exporter | 11.15.1 · 0.30.0 · 1.13.1 | The last two on the assignment's VMs |
| ECK operator · Elasticsearch / Kibana / Filebeat | 3.6.0 · 9.6.0 | Basic (free) licence |
| OpenTelemetry Python SDK · OTLP/HTTP exporter | 1.46.2 · 1.46.2 | In the API image (4.1.x) |
| Grafana Tempo (chart `grafana-community/tempo`) | 3.1.2 (3.2.2) | Single binary; the Grafana charts moved to `grafana-community` in 2026 |
| Grafana Loki (chart `grafana-community/loki`) · Grafana Alloy (chart `grafana/alloy`) | 3.7.11 (22.8.1) · 1.23 (1.17.0) | Loki monolithic on filesystem storage |
| Trivy | 0.76.2 | Checksum-verified; replaces Phase 7's 0.75.0 in `~/.local/bin` |
| cosign · `sigstore/cosign-installer` · Kyverno (chart) | 3.1.7 · v4.1.4 · 1.20.0 (3.10.0) | Keyless signing; `ImageValidatingPolicy` (`policies.kyverno.io/v1`) |
| HashiCorp Vault (chart) · External Secrets Operator (chart) | 2.2.2 (0.35.0) · 3.0.0 (3.0.0) | `external-secrets.io/v1` |
| Grafana (assignment, VMs) | 13.4 line from apt.grafana.com | Pinned and held |
| GitHub Actions | `actions/checkout@v6`, `actions/setup-python@v6`, `github/codeql-action/upload-sarif@v4`, `hashicorp/setup-terraform@v4` | |
