# Session Notes — Session 26: DevSecOps with GitHub Actions

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 5 · CI/CD Pipelines | 26 of 28 (4 of 6 in Phase 5) | [0508](0508-actions-devsecops-pipeline.md) · [DevSecOps cheat sheet](../session-24-jenkins-devsecops/cheatsheet-devsecops.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

The same gates as Jenkins (gitleaks, SonarQube Cloud, Snyk, Trivy), with the same versions and thresholds, run as parallel jobs on
every pull request, report into GitHub's code scanning as SARIF, deploy the image to a throwaway kind cluster, and only then let
`main` push it to GHCR, all behind one required `devsecops-passed` check.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | One pipeline, two CI systems: why the gates must be identical |
| 0:10–1:50 | Lab [0508](0508-actions-devsecops-pipeline.md): tokens, hardened manifest, the workflow, code scanning, GHCR, the required gate, the coupon Fix-it |
| 1:50–2:00 | Wrap-up; the [quiz](quiz-session-26.md) is homework |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Same gates everywhere** | Tool versions, commands and thresholds identical in Jenkins and Actions | A release is equally trustworthy from either |
| **Parallel scan jobs** | `secrets`, `sast`, `sca` run side by side; `image` `needs` all three | No image from code that failed a gate |
| **SARIF** | Standard findings format; `upload-sarif` puts it in **Security → Code scanning** | `security-events: write` on that job; `if: always()` |
| **PR analysis** | SonarQube Cloud judges only the PR's **new code** and comments on the PR | Hotspots reviewed, coverage ≥ 80% on new code |
| **Security hotspot** | Code that *may* be unsafe and needs a human look (`random` for tokens, …) | Fix the code, or review and justify |
| **kind** | Kubernetes in Docker, inside the runner | A real deployment test, deleted after the job |
| **GHCR** | `ghcr.io/<owner>/<repo>`, pushed with `GITHUB_TOKEN` | Lowercase names; `packages: write` only on that job |
| **Push only from `main`** | `if: github.event_name == 'push'` | PRs build and test but never publish |
| **Pin by SHA** | `uses: owner/action@<40 hex> # v6` | Tags can move; commits can't |
| **Hardened manifest** | `runAsNonRoot`, `readOnlyRootFilesystem`, `drop: [ALL]`, no privilege escalation, limits | Trivy `config` checks it too |

![DevSecOps workflow in GitHub Actions](images/0508-actions-devsecops.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `gh secret set SONAR_TOKEN` · `gh secret set SNYK_TOKEN` | Tokens for the scan jobs |
| `gh pr checks --watch` · `gh run view <id> --log-failed` | Follow a PR's gates · read the failure |
| `gh pr view <branch> --comments` | Read SonarQube's PR comment |
| `curl -s "https://ghcr.io/token?scope=repository:<owner>/<repo>:pull"` | An anonymous pull token (works only for public packages) |
| `gh api -X PUT repos/O/R/rulesets/<id> --input ruleset.json` | Update the ruleset's required checks |
| `gh api repos/actions/checkout/commits/v6 --jq .sha` | The commit behind a tag (for SHA pinning) |
| `kind create cluster` · `kind load docker-image` · `kubectl rollout status` | The throwaway cluster test |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| `aquasecurity/trivy-action@master` | A moved tag runs someone else's code with your token | Pinned binary + checksum, or the action pinned by SHA |
| SARIF upload without `if: always()` | Findings vanish exactly when the gate fails | Upload always |
| `packages: write` at the top level | Every job (and every action) can publish images | Only on the image job |
| Building the image before the scans finish | Unscanned code gets an image | `needs: [secrets, sast, sca]` |
| `ghcr.io/${{ github.repository }}` | Breaks for usernames with capitals | `${GITHUB_REPOSITORY,,}` |
| Marking a hotspot "Safe" to go green | The vulnerability ships | Fix the code (`secrets.choice`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Security jobs live in a reusable workflow owned by the security team; repositories call it.
- GitHub's CodeQL, Dependabot alerts and secret scanning with push protection run alongside third-party tools.
- Images are signed (cosign) with the SBOM attached as an attestation; clusters admit only signed images.
- Findings have owners and deadlines; the Security tab is reviewed every sprint.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: AI Fixes for Scanner Findings

GitHub, SonarQube and Snyk now offer AI-suggested fixes for findings. They're often good, sometimes subtly wrong.

**Try it** on the coupon hotspot from the Fix-it (the code, not a secret):

```text
SonarQube flags random.choice in this coupon-code generator as a security hotspot. Explain the risk in one sentence and give the
minimal fix.
```

**Prove it:** the fix must use `secrets.choice` (or `secrets.token_urlsafe`), keep the same alphabet and length, and keep the tests
green. Typical AI errors: `random.SystemRandom()` without explanation (acceptable, but less clear), seeding `random` with the time
(worse), or changing the code format so existing codes no longer validate.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. How would you implement the same security gates in Jenkins and GitHub Actions without them drifting apart?
2. What is SARIF and why is it useful?
3. How do you make sure only scanned images reach the registry?
4. Why pin actions by commit SHA? What happened with `trivy-action` in March 2026?
5. What's a security hotspot, and how is it different from a vulnerability?
6. How would you test a Kubernetes deployment in CI without a real cluster?
7. Which `permissions:` does each job in a DevSecOps workflow need?
8. A PR is blocked by the quality gate. Walk me through what you'd do.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Uploading SARIF to GitHub](https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/uploading-a-sarif-file-to-github) · [Container registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [SonarQube Cloud: GitHub Actions](https://docs.sonarsource.com/sonarqube-cloud/analyzing-source-code/ci-based-analysis/github-actions-for-sonarcloud) · [kind](https://kind.sigs.k8s.io/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 27 — **AI Insight**: generating Jenkinsfiles and workflows with AI, and catching what it gets wrong.
