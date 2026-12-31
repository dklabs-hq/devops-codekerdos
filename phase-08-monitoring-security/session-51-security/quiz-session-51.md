# Quiz — Session 51: Security Scanning and AWS Security Services

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What is an SBOM, and what does lab 0811 do with it?

- **A.** A list of open ports; it's attached to the security group
- **B.** A signed copy of the image
- **C.** The scan report in SARIF
- **D.** A machine-readable list of every component and version in the image (CycloneDX); it's attached to each GitHub release and can be re-scanned later

### Q2 · Apply

Most findings in `ob-shop-api:4.1.0` are in the Debian base image's packages. What fixes most of them without touching code?

- **A.** Rebuilding on the newest base image (`docker build --pull`), which is why images are rebuilt regularly
- **B.** `.trivyignore.yaml` entries for all of them
- **C.** Switching off the `vuln` scanner
- **D.** Running the container as root

### Q3 · Recall

What must every entry in `.trivyignore.yaml` carry in lab 0811?

- **A.** Only the CVE ID
- **B.** The reviewer's password
- **C.** The finding's `id`, a `statement` (why it's acceptable) and an `expired_at` date after which Trivy reports it again
- **D.** A link to the Dockerfile

### Q4 · Analyse

Ravi's PR added `PyYAML==5.3` and the security workflow stayed **green**, although the gate step printed CRITICAL findings. What's
the cause?

- **A.** Trivy doesn't scan Python
- **B.** `continue-on-error: true` on the gate: the step failed but the job and workflow reported success
- **C.** The SARIF upload hid the findings
- **D.** PyYAML has no CVEs

### Q5 · Recall

Why scan with `trivy k8s --include-namespaces shop` when the repository is already scanned?

- **A.** It's faster than a repository scan
- **B.** It fixes the findings
- **C.** It shows what actually runs, including images you didn't build (nginx, postgres) and live settings
- **D.** It's required for SARIF

### Q6 · Apply

How did lab 0811 test the secret scanner?

- **A.** With a real GitHub token, quickly revoked
- **B.** By committing an AWS key to the repository
- **C.** It didn't: secret scanning can't be tested
- **D.** With a fake token of the right shape (`ghp_` + random hex) in a throw-away folder, deleted afterwards

### Q7 · Recall

What do GuardDuty findings in lab 0812 come from?

- **A.** An agent on each kops node
- **B.** CloudTrail management events, VPC flow logs and DNS queries that AWS reads for you
- **C.** Trivy reports
- **D.** Kibana

### Q8 · Analyse

A pod resolved `guarddutyc2activityb.com`. GuardDuty reports `Backdoor:EC2/C&CActivity.B!DNS` on a **worker instance**. Why the
instance and not the pod, and how would you find the pod?

- **A.** GuardDuty sees the DNS query leave the node; use the finding's time with Kubernetes evidence (pods on that node, DNS or flow logs, central logs by node)
- **B.** GuardDuty only shows the control plane
- **C.** The finding is wrong
- **D.** Pods have their own GuardDuty findings

### Q9 · Apply

Which EventBridge pattern sends only High and Critical GuardDuty findings?

- **A.** `{"detail": {"severity": ["HIGH", "CRITICAL"]}}`
- **B.** `{"source": ["aws.guardduty"]}`
- **C.** `{"source": ["aws.guardduty"], "detail-type": ["GuardDuty Finding"], "detail": {"severity": [{"numeric": [">=", 7]}]}}`
- **D.** `{"detail-type": ["GuardDuty Finding"], "detail": {"severity": [">7"]}}`

### Q10 · Analyse

Why does lab 0812 record only three resource types in AWS Config and disable everything in its cleanup?

- **A.** Config can record only three types
- **B.** Config bills per recorded configuration change, and GuardDuty and Security Hub bill after their 30-day trials: limit, prove, switch off
- **C.** Security Hub needs exactly three
- **D.** To make findings arrive faster
