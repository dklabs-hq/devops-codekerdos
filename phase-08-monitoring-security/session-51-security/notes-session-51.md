# Session Notes — Session 51: Security Scanning and AWS Security Services

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 8 · Monitoring, Logging & Security | 51 of 53 (6 of 8 in Phase 8) | [0811](0811-trivy-deep.md) · [0812](0812-aws-security-services.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

**Trivy** tells you what you ship (an **SBOM** per release), finds vulnerable dependencies, **secrets** and **misconfigurations**
before merge, shows what actually **runs** in the cluster, and records **accepted risks with an expiry**; **GuardDuty** and
**Security Hub CSPM** watch the AWS account, and high-severity findings reach your inbox through **EventBridge and SNS**, inside the
free trials, then everything is switched off.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:25 | 0811 Steps 0–2: Trivy 0.76.2; read an image scan; a CycloneDX SBOM and a licence scan |
| 0:25–0:45 | 0811 Steps 3–5: repository, chart and secret scans; `trivy k8s`; an accepted risk with `expired_at` |
| 0:45–1:00 | 0811 Step 6 and Fix-it: the report and the gate in CI; v4.1.1 with its SBOM; `continue-on-error` on a gate |
| 1:00–1:20 | 0812 Steps 0–3: SNS + EventBridge first; GuardDuty with only foundational detection; samples and a real test-domain finding |
| 1:20–1:40 | 0812 Steps 4–5: Security Hub CSPM on a 3-type Config recorder; triage and archive filters |
| 1:40–1:52 | 0812 Fix-it: a pattern matching `"HIGH"` against a numeric severity |
| 1:52–2:00 | Both `verify.sh`; **0812's cleanup** (switch everything off); `k8s-pause.sh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Trivy in depth

| Concept | What it means | Remember |
|---|---|---|
| **Fixable vs unfixed** | A patched version exists, or not yet | Gate on fixable (`ignore-unfixed`); track the rest |
| **SBOM** (CycloneDX, SPDX) | Every component and version in the image | "Are we affected?" without the image; attach to the release |
| **Secret scanning** | Patterns for tokens and keys in every file | Test with **fake** tokens only |
| **Misconfiguration** | Insecure settings in Dockerfiles, rendered charts, Terraform | `trivy config --helm-values …` scans what Kubernetes would get |
| **`trivy k8s`** | What runs, not what's in Git | Images you didn't build need their tags bumped |
| **`.trivyignore.yaml`** | `id`, `statement`, `expired_at` | An ignore list without dates only grows |
| **Report vs gate** | SARIF to Code scanning (never fails) · a step that fails the job | `continue-on-error` on a gate = theatre |

![Trivy across the life cycle](images/0811-trivy-deep.svg)

### AWS security services

| Concept | What it means | Remember |
|---|---|---|
| **GuardDuty** | Threat findings from CloudTrail, VPC flow logs, DNS; no agents | Optional protections off unless used |
| **Severity** | 1–3.9 Low, 4–6.9 Medium, 7–8.9 High, 9–10 Critical: a **number** | EventBridge: `{"numeric": [">=", 7]}` |
| **Security Hub CSPM** | Posture checks against standards (FSBP), from AWS Config | Limit what Config records: cost per change |
| **Triage** | Fix · accept (with a date) · expected (archive with a reason) · escalate | Keeps the list meaningful |
| **Free trials** | 30 days per account and Region | `get-remaining-free-trial-days`; switch off at the end |

![AWS security services](images/0812-aws-security.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `trivy image --format cyclonedx --output sbom.cdx.json IMAGE` · `trivy sbom sbom.cdx.json` | Make an SBOM · scan it later |
| `trivy fs --config trivy.yaml .` · `trivy config --helm-values values.yaml charts/x` | Repository gate · rendered-chart misconfigurations |
| `trivy k8s --include-namespaces shop --disable-node-collector --report summary` | What runs, read-only |
| `aws guardduty create-sample-findings --detector-id D --finding-types '…'` | Safe sample findings |
| `aws events test-event-pattern --event-pattern file://p.json --event '{…}'` | Test a pattern without waiting for an event |
| `aws securityhub get-findings --filters '{"ComplianceStatus":[…]}'` | Failed controls |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Blocking on unfixed CVEs | A gate nobody can pass gets disabled | `ignore-unfixed`; accept with expiry |
| `continue-on-error: true` on the gate | Green runs with critical findings | Fix, or accept with a date; require the check |
| Testing secret scanning with a real token | A real leak | A fake with the right shape |
| AWS Config recording all resource types | A bill for every change in the account | Record only what the controls need |
| `"severity": ["HIGH"]` in a pattern | Never matches: severity is numeric | `numeric >= 7`; `test-event-pattern` |
| Leaving GuardDuty/Security Hub on after the lab | Charges when the trial ends | 0812's cleanup, the same day |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Images signed (cosign) and verified at admission; SBOMs into Dependency-Track; VEX documents for "not affected".
- GuardDuty and Security Hub in every Region and account through AWS Organizations; findings to the incident tool and a SIEM.
- Automated response for common findings (isolate an instance, revoke a session), reviewed like code.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Triage a Redacted Scan

```text
Here's a summary of an image scan (package, count, severity, fixed version). Which should we fix first and how? Don't invent CVE
IDs or versions that aren't in the summary.
```

**Prove it:** every CVE ID and version in the answer must appear in the scan's JSON (lab 0815's stretch has a checker). Share
package-level counts, never full reports, account IDs or finding JSON.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What's an SBOM, which formats exist, and what do you do with one after release?
2. How do you stop secrets reaching a repository, and what do you do when one leaks?
3. Why scan the rendered Helm chart and the running cluster, not only the repository?
4. How do you manage accepted vulnerabilities without the list growing forever?
5. GuardDuty vs Security Hub vs AWS Config: what does each do?
6. How would you send only high-severity GuardDuty findings to an on-call channel, and test it?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Trivy](https://trivy.dev/latest/docs/) · [SBOM](https://trivy.dev/latest/docs/supply-chain/sbom/) · [Kubernetes](https://trivy.dev/latest/docs/target/kubernetes/) · [Filtering](https://trivy.dev/latest/docs/configuration/filtering/)
- [GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) · [Security Hub CSPM](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html) · [EventBridge patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-pattern-operators.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 52 — **Supply chain and secrets**: cosign keyless signing enforced by Kyverno, then Vault and the External Secrets Operator.
