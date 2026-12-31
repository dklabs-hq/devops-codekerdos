# DevSecOps Cheat Sheet — Gates, Tools and Thresholds

| Phase | Use it for | Print it? |
|---|---|---|
| 5 · CI/CD Pipelines | Labs 0504, 0505, 0508, 0510, the assignment | Yes: one page |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧭 Which scanner, where

| Stage | Question | Tool (this phase) | Runs on | Fails when |
|---|---|---|---|---|
| Secrets | Did anyone commit a key? | gitleaks 8.30.1 | every PR, `main`, nightly | any finding in the history |
| SAST + quality | Is our code safe, tested, clean? | SonarQube Cloud | every PR, `main` | quality gate red on new code |
| SCA | Are our libraries vulnerable? | Snyk CLI | every PR, `main` | high or critical |
| Config (IaC) | Are the Dockerfile and manifests safe? | Trivy `config` 0.75.0 | every PR, `main` | HIGH/CRITICAL |
| Image | Is the image clean? | Trivy `image` | every PR, `main` | HIGH/CRITICAL **with a fix**, or a secret |
| Runtime smoke | Does it run hardened? | `docker run --read-only --cap-drop ALL …`, kind | every PR, `main` | `/health` fails, or root user |
| Evidence | What did we ship? | CycloneDX SBOM, SARIF | every build | (not a gate) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ The commands, identical in Jenkins and GitHub Actions

```bash
# Install a tool safely (gitleaks; Trivy is the same pattern)
curl -fsSLO "https://github.com/gitleaks/gitleaks/releases/download/v8.30.1/gitleaks_8.30.1_linux_x64.tar.gz"
curl -fsSLO "https://github.com/gitleaks/gitleaks/releases/download/v8.30.1/gitleaks_8.30.1_checksums.txt"
grep ' gitleaks_8.30.1_linux_x64.tar.gz$' gitleaks_8.30.1_checksums.txt | sha256sum -c -

gitleaks git --no-banner --redact --verbose --report-format sarif --report-path gitleaks.sarif .
sonar-scanner -Dsonar.qualitygate.wait=true            # Jenkins: inside withSonarQubeEnv · Actions: sonarqube-scan-action@v8
snyk test --all-projects --exclude=.venv --command=.venv/bin/python --severity-threshold=high
trivy config --severity HIGH,CRITICAL --exit-code 1 .
trivy image --scanners vuln,secret --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 "$IMAGE:$TAG"
trivy image --format cyclonedx --output sbom.cdx.json "$IMAGE:$TAG"
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🐳 Hardened Dockerfile checklist

| ✔ | Practice |
|---|---|
| ☐ | Slim or distroless base, pinned by digest, built with `--pull` |
| ☐ | `.dockerignore`: `.git`, tests, CI files, venvs, secrets |
| ☐ | Dependencies installed at **build** time, `--no-cache-dir` |
| ☐ | A non-root `USER` (numeric UID) |
| ☐ | `HEALTHCHECK` and exec-form `CMD` |
| ☐ | No secrets in `ENV`, `ARG` or layers |
| ☐ | Runs with `--read-only --cap-drop ALL --security-opt no-new-privileges` (Kubernetes: `readOnlyRootFilesystem`, `drop: [ALL]`, `allowPrivilegeEscalation: false`, `runAsNonRoot`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚨 When a gate fails

| Finding | First move | Never |
|---|---|---|
| Secret in a commit | Revoke and replace it at the provider **now** | Just delete the line; print it to "check" |
| Vulnerable dependency | Upgrade to the fixed version the advisory names | Lower the threshold; `\|\| true` |
| Fixable OS CVE in the image | Rebuild with `--pull` (new base), or move to a newer base | `--exit-code 0` |
| No fix exists yet | Documented exception with owner and expiry (`.trivyignore` `exp:`) | Ignore it forever |
| Quality gate: hotspot | Fix the code (e.g. `secrets` instead of `random`) | Mark "safe" without a reason |
| Quality gate: coverage | Add tests for the new code | Exclude the file from analysis |
| Root user / runtime installs | Restore `USER`; install at build time | Remove the rule |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Supply-chain hygiene

- Pin actions by **commit SHA**; avoid wrapper actions for security tools unless pinned (the March 2026 `trivy-action` tag hijack).
- Pin tool versions and verify **checksums**; pin base images by **digest**.
- Let **Dependabot/Renovate** propose updates, reviewed like code.
- One token per system (Jenkins, Actions) so revoking one doesn't break the other.

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Back to:** [Session 24 notes](notes-session-24.md)
