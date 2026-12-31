# Session Notes — Session 24: DevSecOps with Jenkins

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 5 · CI/CD Pipelines | 24 of 28 (2 of 6 in Phase 5) | [0504](0504-jenkins-security-gates.md) · [0505](0505-jenkins-container-security.md) · [DevSecOps cheat sheet](cheatsheet-devsecops.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

DevSecOps puts security checks **into** the pipeline as **gates**: secrets (gitleaks), our code (SonarQube's quality gate),
our dependencies (Snyk), our Dockerfile and image (Trivy), each one able to stop the build before anything is deployed, using
tools that are themselves pinned and verified.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2.5 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Shift left: what each class of scanner finds, and the March 2026 Trivy supply-chain attack |
| 0:10–1:20 | Lab [0504](0504-jenkins-security-gates.md): gitleaks, SonarQube Cloud quality gate, Snyk, the Werkzeug gate, the leaked-key Fix-it |
| 1:20–2:25 | Lab [0505](0505-jenkins-container-security.md): Docker on the agent, a hardened Dockerfile, Trivy config and image gates, SBOM, the root-user Fix-it |
| 2:25–2:30 | Stop the server; the [quiz](quiz-session-24.md) is homework |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### The scanners

| Class | Finds | Our tool | Gate |
|---|---|---|---|
| **Secret scanning** | Keys, tokens, passwords in Git history | gitleaks | Any finding (history included) |
| **SAST** | Bugs and vulnerabilities in **our** code, security hotspots, coverage | SonarQube Cloud | Quality gate (Sonar way) |
| **SCA** | Known CVEs in **libraries** we depend on | Snyk | `--severity-threshold=high` |
| **Misconfiguration (IaC)** | Bad Dockerfile / Kubernetes settings | Trivy `config` | HIGH/CRITICAL |
| **Image scanning** | CVEs in OS packages and libraries inside the image, secrets in layers | Trivy `image` | HIGH/CRITICAL with a fix (`--ignore-unfixed`) |
| **SBOM** | The list of every component shipped | Trivy (CycloneDX) | Evidence, not a gate |

![DevSecOps pipeline in Jenkins](images/0504-jenkins-devsecops.svg)

### Gates and how they fail

| Concept | What it means | Remember |
|---|---|---|
| **Quality gate** | SonarQube's pass/fail on **new code**: no new issues, hotspots reviewed, coverage ≥ 80% | `sonar.qualitygate.wait=true` when SonarQube can't call Jenkins back |
| **Severity threshold** | The lowest severity that fails the build | Block high/critical; track the rest |
| **Fixable vs unfixed** | Is there a version that fixes it? | Fail on fixable; you can't act on the rest today |
| **Exception** | A reviewed, documented, expiring "accept this risk" | `.trivyignore` / `.gitleaksignore` with reason and date, never turning a scanner off |
| **Committed secret** | Public history = leaked | Rotate → remove → record the old finding |

### Image hardening

| Practice | Why |
|---|---|
| Slim base, `--pull`, digest pin | Fewer packages, fresh fixes, reproducible builds |
| `.dockerignore` | No `.git`, tests or venv in the image |
| Non-root `USER`, no runtime installs | Immutable image; a compromise isn't root |
| `HEALTHCHECK` | The platform knows when the app is broken |
| `--read-only --cap-drop ALL --security-opt no-new-privileges` | Runtime hardening, tested in the smoke test |

![Container security](images/0505-container-security.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `grep ' file$' checksums.txt \| sha256sum -c -` | Verify a download against the published checksum |
| `gitleaks git --redact --verbose .` | Scan the whole history; hide the values |
| `withSonarQubeEnv('SonarQube Cloud') { sh '"$SCANNER_HOME/bin/sonar-scanner" -Dsonar.qualitygate.wait=true' }` | SAST + quality gate from Jenkins |
| `snyk test --all-projects --command=.venv/bin/python --severity-threshold=high` | SCA against the installed packages |
| `trivy config --severity HIGH,CRITICAL --exit-code 1 .` | Dockerfile/Kubernetes misconfigurations |
| `trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 <image>` | Image vulnerabilities and secrets |
| `trivy image --format cyclonedx --output sbom.cdx.json <image>` | An SBOM |
| `docker run --read-only --cap-drop ALL --security-opt no-new-privileges …` | Hardened runtime |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| `curl …/latest/… \| sh` for a scanner | A hijacked release runs with your CI secrets | Pinned version + checksum |
| Deleting a committed secret and moving on | It's still in history and already scraped | Rotate first, then remove and record |
| Lowering the threshold to get green | Known vulnerabilities ship | Upgrade the dependency |
| `--exit-code 0` "for now" | The gate is decoration | Exceptions with expiry dates |
| Removing `USER` to "fix permissions" | Root in the container | Install at build time, write to volumes |
| Automatic Analysis + CI analysis in SonarQube | Analysis errors | One analysis method: CI |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Secret scanning also runs on laptops (pre-commit) and at the Git host (push protection).
- Scan results flow into one dashboard with owners and deadlines; exceptions are reviewed every sprint.
- Registries rescan images daily; signed images and SBOM attestations prove what passed the gates.
- Security tools are mirrored internally and updated through pull requests, like any dependency.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Triage a Vulnerability Report

Scanners print a lot. AI is good at turning a CVE table into "what does this mean for us?".

**Try it** with the Snyk output from 0504 Step 5 (it contains package names and CVE IDs, nothing secret):

```text
Here is a Snyk report for a Python web service. For each high-severity issue: what is the risk for a small JSON API that doesn't
use the affected feature, and what is the minimal safe fix? Answer in a table.
```

**Prove it:** look up one CVE on [osv.dev](https://osv.dev) and compare the fixed version with the AI's. Typical AI errors: wrong
fixed versions, invented CVE IDs, and "you can ignore this" without evidence.

**Takeaway:** AI helps you **understand** a finding; the fix is still "upgrade to the version the advisory names", verified by
the gate going green.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What is DevSecOps? What does "shift left" mean in practice?
2. Explain the difference between SAST, SCA and DAST.
3. Where in a pipeline would you put secret scanning, and what do you do when it finds something?
4. What is a quality gate? Give examples of conditions.
5. How do you decide which vulnerabilities should block a release?
6. How do you harden a Docker image? Name five practices.
7. What is an SBOM and why do companies ask for it?
8. How do you protect the pipeline itself from compromised tools (the Trivy incident)?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [OWASP DevSecOps Guideline](https://owasp.org/www-project-devsecops-guideline/) · [OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/)
- [SonarQube Cloud docs](https://docs.sonarsource.com/sonarqube-cloud/) · [Snyk CLI](https://docs.snyk.io/developer-tools/snyk-cli) · [Trivy](https://trivy.dev/latest/) · [gitleaks](https://github.com/gitleaks/gitleaks)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 25 — **GitHub Actions**: workflows, matrices, status checks and rulesets, secrets, environments and
releases.
