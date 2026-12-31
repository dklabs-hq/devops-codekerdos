# Quiz — Session 24: DevSecOps with Jenkins

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What does **SCA** (software composition analysis) look for?

- **A.** Passwords and API keys committed to Git
- **B.** Bugs and vulnerabilities in the code your team wrote
- **C.** Known vulnerabilities (CVEs) in the third-party libraries your project depends on
- **D.** Misconfigurations in a Dockerfile

### Q2 · Apply

Snyk fails the build: `✗ High severity vulnerability found in werkzeug … Upgrade werkzeug@2.2.2 to werkzeug@3.x to fix`. What do you
do?

- **A.** Upgrade Werkzeug in `requirements.txt` to a fixed version and let the gate run again
- **B.** Change `--severity-threshold=high` to `critical`
- **C.** Add `|| true` to the Snyk step until after the release
- **D.** Remove the Snyk stage; SonarQube already checks the code

### Q3 · Analyse

gitleaks finds a partner API key in Ravi's commit in the **public** `ob-deals-api` repository. Ravi deletes the line in a new commit,
but the gitleaks stage is still red. Why, and what's the complete response?

- **A.** gitleaks caches old results; clear the workspace
- **B.** The key is fine once deleted; disable gitleaks for this build
- **C.** Force-push to remove the commit; then nothing else is needed
- **D.** gitleaks scans the whole history, where the key still is; rotate the key, read it from the environment, and record the old finding's fingerprint in `.gitleaksignore`

### Q4 · Recall

Why does the Jenkinsfile pass `-Dsonar.qualitygate.wait=true` to the scanner instead of using a `waitForQualityGate` step?

- **A.** `waitForQualityGate` only works for Java projects
- **B.** `waitForQualityGate` needs SonarQube to call Jenkins back with a webhook, and SonarQube Cloud can't reach our private Jenkins
- **C.** It makes the analysis faster
- **D.** SonarQube Cloud doesn't have quality gates

### Q5 · Apply

Which Trivy option makes the image gate fail only on vulnerabilities for which a fixed version exists?

- **A.** `--exit-code 0`
- **B.** `--scanners secret`
- **C.** `--severity LOW`
- **D.** `--ignore-unfixed`

### Q6 · Recall

`trivy config` reports `DS-0002 (HIGH): Specify at least 1 USER command in Dockerfile with non-root user as argument`. What does it
mean?

- **A.** The container would run as root
- **B.** The Dockerfile has no `HEALTHCHECK`
- **C.** The base image is too old
- **D.** The image contains a secret

### Q7 · Analyse

In lab 0504 the setup script downloads gitleaks **8.30.1** and checks it with `sha256sum -c`, instead of running an install script
from "latest". What does that protect against?

- **A.** Slow downloads
- **B.** Licence problems
- **C.** A hijacked release or moved tag (as in the March 2026 Trivy attack) silently replacing the tool with malware that steals CI secrets
- **D.** Running out of disk space

### Q8 · Apply

A new critical vulnerability is announced in a library. How does keeping an **SBOM** for every image help you?

- **A.** It automatically patches the images
- **B.** You can search the SBOMs to find which images and builds contain that library and version, in minutes
- **C.** It blocks the vulnerability at runtime
- **D.** It replaces the need for image scanning

### Q9 · Recall

Which `docker run` options form the hardened runtime used in the smoke test?

- **A.** `--privileged --network host`
- **B.** `--user root --restart always`
- **C.** `-v /:/host --pid host`
- **D.** `--read-only --cap-drop ALL --security-opt no-new-privileges`

### Q10 · Analyse

Asha wants the container to `pip install` plugins **when it starts**, so she removed the `USER` line. Besides the root problem, why
is installing at start-up the wrong design?

- **A.** The image is no longer immutable: what runs isn't what was scanned, and every start can pull different (or malicious) code
- **B.** pip is too slow for containers
- **C.** Containers can't reach PyPI
- **D.** It makes the image larger
