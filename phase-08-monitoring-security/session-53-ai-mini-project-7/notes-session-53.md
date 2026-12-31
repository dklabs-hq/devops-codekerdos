# Session Notes — Session 53: AI Insight and Mini Project 7

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 8 · Monitoring, Logging & Security | 53 of 53 (8 of 8 in Phase 8) | [0815](0815-ai-observability-security.md) · [0816](0816-mini-project-7-observe-and-secure.md) · [Assignment](assignment-phase-8-observability.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

AI drafts alerts, routes, queries and runbooks, but **tools prove them** (promtool, amtool, field caps, a runbook linter) and only
the **schema** of your data goes into a prompt; then the whole phase becomes one **reproducible baseline** with logs next to
metrics, **security evidence** for a customer, an **unannounced drill**, and a complete **teardown**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | 0815 Steps 0–1: context, not data; `ai-safe.sh` |
| 0:10–0:35 | 0815 Steps 2–4: an AI alert with a hallucinated label, a route in the wrong order, a query with a missing field |
| 0:35–0:45 | 0815 Fix-it: an AI runbook that deletes everything; the linter in CI |
| 0:45–1:00 | 0816 Part A: `install.sh`, twice |
| 1:00–1:20 | 0816 Parts B–C: Grafana reads logs with a read-only user; the evidence pack |
| 1:20–1:40 | 0816 Part D: the drill |
| 1:40–1:50 | 0816 Part E and `verify.sh` |
| 1:50–2:00 | 0816 Part H: delete everything, prove it. The assignment is introduced |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### AI, proved

| Concept | What it means | Remember |
|---|---|---|
| **Schema, not data** | Metric names, types, labels, fields, routes | Never logs, IPs, account IDs, webhooks |
| **Syntax ≠ proof** | `promtool check` passes on a rule that can never fire | Unit tests and a live query |
| **First match wins** | A route added "at the end" after a catch-all is never reached | Write route tests before the change |
| **Field caps** | Elasticsearch lists the real fields | KQL with an invented field returns 0, silently |
| **Destructive steps** | Deleting data is never step one | `runbook-lint.sh`: `# DESTRUCTIVE: needs approval` |

![AI writes, tools prove](images/0815-ai-proved.svg)

### The baseline

| Concept | What it means | Remember |
|---|---|---|
| **Idempotent installer** | Run it on a new or existing cluster: same result | Secrets checked, never created; tests first; pinned |
| **Least privilege between systems** | Grafana reads `filebeat-*` with its own read-only user | Password in a Secret, TLS verified with the CA |
| **Evidence** | Answers to security questions generated from tools | Checked safe to share |
| **Source of truth** | The Secret, not the database, holds the password | Restore from it; rotate both together |
| **Teardown** | Workloads → cluster → state → schedules → alert path | Prove each is gone |

![Mini Project 7](images/0816-mini-project-7.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `ai/ai-context.sh context.md` · `ai/ai-safe.sh FILE` | The schema for an AI · refuse files with identifiers or secrets |
| `observability/runbook-lint.sh` | Fail on unmarked destructive commands |
| `observability/install.sh` | The whole stack from Git |
| `es.sh PUT /_security/user/grafana '{…}'` | A read-only user for Grafana |
| `security/evidence.sh` | `security/EVIDENCE.md` from tools |
| `kops delete cluster --yes` · `k8s-autopause.sh off` | The end of the cluster and its schedules |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Pasting raw logs or `kubectl get secret` into an AI | Data and secrets leave your control | The schema; `ai-safe.sh` first |
| Accepting an AI rule because it "looks right" | It never fires | `promtool test rules` with real series |
| `elastic` as Grafana's data source user | A superuser password in another system | A read-only role and user |
| Restarting the API in the drill | Nothing changes: the database still disagrees | Look past the failing service: the database's logs |
| Deleting the cluster before verifying | Verify scripts can't run any more | `verify.sh` first, then Part H |
| Deleting the state store before `kops delete cluster` | kops can't find what to delete | Cluster first, then the bucket |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Approved AI tools, read-only credentials for AI agents, every AI change through the same pull-request checks.
- The baseline as a platform product (an umbrella chart or module), managed by GitOps for every cluster.
- Secrets from a manager with automated rotation; evidence generated continuously for audits.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Review My Postmortem

```text
Here's my postmortem with names removed. Is it blameless? Are the action items specific, owned and dated, and does each change the
system? Suggest improvements; don't add facts that aren't in it.
```

**Prove it:** every new fact the AI adds must be in your timeline or your PromQL/ES numbers; otherwise remove it. Remove names,
IPs and account IDs before pasting (`ai-safe.sh`).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. How do you use AI for alert rules or runbooks safely? What do you share, what do you check?
2. Give an example of an AI-generated query that's syntactically valid but wrong, and how you'd catch it.
3. How do you rebuild a monitoring and logging stack from scratch, and what can't live in Git?
4. How do you give one system read access to another's data with least privilege?
5. Walk through an incident where the failing service's own logs were empty.
6. What evidence would you show a customer's security team, and how do you make sure it's safe to share?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [OWASP Top 10 for LLM applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) · [Prometheus unit testing](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/) · [Alertmanager routing](https://prometheus.io/docs/alerting/latest/configuration/#route)
- [Grafana: Elasticsearch data source](https://grafana.com/docs/grafana/latest/datasources/elasticsearch/) · [Elasticsearch users and roles](https://www.elastic.co/docs/deploy-manage/users-roles/cluster-or-deployment-auth/native) · [kops delete cluster](https://kops.sigs.k8s.io/cli/kops_delete_cluster/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Assignment — Phase 8](assignment-phase-8-observability.md). Then Phase 9.
