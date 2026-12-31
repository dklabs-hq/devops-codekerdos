# Quiz — Session 26: DevSecOps with GitHub Actions

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What is **SARIF**, and why do the scan jobs upload it?

- **A.** A standard JSON format for scanner findings; GitHub shows uploaded SARIF as code scanning alerts in the Security tab
- **B.** A compressed log format that makes runs faster
- **C.** A signature that proves an image passed the gates
- **D.** SonarQube's configuration file

### Q2 · Apply

The image must be pushed to GHCR only after every gate, and never from a pull request. Which design does that?

- **A.** Push in the first step of the workflow, then scan
- **B.** Push from every event, and delete images from PRs later
- **C.** The image job `needs` the scan jobs, and the push steps have `if: github.event_name == 'push'` (the workflow's push trigger is `main` only)
- **D.** A separate workflow on `pull_request` that pushes

### Q3 · Analyse

Asha's coupon PR fails `sast (SonarQube Cloud)`: one unreviewed security hotspot and coverage on new code below 80%. Her code uses
`random.choice` and has no tests. What's the right fix?

- **A.** Mark the hotspot "Safe" and exclude `coupons.py` from analysis
- **B.** Use `secrets.choice` (coupon codes must not be predictable) and add tests for the new module
- **C.** Lower the quality gate's coverage condition
- **D.** Add `continue-on-error: true` to the `sast` job

### Q4 · Recall

Why does the `image` job have `needs: [secrets, sast, sca]`?

- **A.** To share the runner and save minutes
- **B.** Because Docker isn't installed until those jobs run
- **C.** So the SBOM includes the scan results
- **D.** So no image is built (or pushed) from code that failed the secret, code or dependency gate

### Q5 · Apply

An `upload-sarif` step fails with `Resource not accessible by integration`. What's missing?

- **A.** `packages: write`
- **B.** The `SONAR_TOKEN` secret
- **C.** `security-events: write` in that job's `permissions`
- **D.** `fetch-depth: 0` on checkout

### Q6 · Recall

Why pin a third-party action as `uses: actions/checkout@<40-character commit> # v6` instead of `@v6`?

- **A.** A tag can be moved to different code (as attackers did to `trivy-action`'s tags in March 2026); a commit SHA can't change
- **B.** SHAs download faster than tags
- **C.** Tags only work for official GitHub actions
- **D.** GitHub requires SHAs for public repositories

### Q7 · Analyse

The build step fails with `invalid reference format: repository name must be lowercase` for the user `KevinChris7`. Why, and what's
the fix?

- **A.** GHCR doesn't accept numbers in names; rename your account
- **B.** `github.repository` keeps the owner's capitals, and image names must be lowercase; use `ghcr.io/${GITHUB_REPOSITORY,,}`
- **C.** Docker needs `--provenance=false`
- **D.** The tag must start with `v`

### Q8 · Apply

Which settings make a Kubernetes Deployment pass Trivy's HIGH/CRITICAL configuration checks in lab 0508?

- **A.** `privileged: true` and `hostNetwork: true`
- **B.** `image: ob-deals:latest` and no resources
- **C.** `runAsUser: 0` with `capabilities: add: [NET_ADMIN]`
- **D.** `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `capabilities: drop: ["ALL"]`, and resource limits

### Q9 · Recall

What does **kind** give the workflow?

- **A.** A managed Kubernetes cluster on AWS
- **B.** A real Kubernetes cluster running in Docker inside the runner, created and deleted within the job
- **C.** A tool that converts Dockerfiles into Kubernetes manifests
- **D.** A container registry

### Q10 · Analyse

Why does the ruleset require `devsecops-passed` (a job with `if: always()` that checks every `needs` result) rather than the four
gate jobs by name?

- **A.** Rulesets can only require one check
- **B.** It's faster
- **C.** One stable name to require, and because it always runs, a failed or skipped gate makes it fail (a skipped required check would count as passing)
- **D.** The gate jobs don't report status checks
