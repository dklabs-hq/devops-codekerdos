# Quiz — Session 27: AI Insight — Generating Pipelines Safely

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What should a prompt for "a workflow that deploys to EC2 over SSH" contain?

- **A.** The private key, so the AI can produce a working example
- **B.** The context (language, tools, target, rules) and the **names** of the secrets, such as `EC2_SSH_KEY`, but never their values
- **C.** The full Jenkins `credentials.xml` for reference
- **D.** Nothing about security, so the answer stays short

### Q2 · Apply

An AI-written workflow has `python-version: 3.10`. What's the problem and the fix?

- **A.** 3.10 is too new; use 3.8
- **B.** It must be in a matrix
- **C.** `setup-python` doesn't support 3.10
- **D.** YAML reads `3.10` as the number 3.1; write `"3.10"` in quotes

### Q3 · Analyse

The AI's workflow runs Trivy on `ghcr.io/…:latest` **before** the `docker build` and `docker push` steps. The checker reports
nothing about it. What's wrong?

- **A.** Nothing: the order doesn't matter
- **B.** Trivy can't scan images in GHCR
- **C.** It scans the **old** image in the registry, then builds and pushes a new image that was never scanned
- **D.** It scans twice

### Q4 · Recall

How do you ask Jenkins itself whether a Jenkinsfile is valid declarative syntax?

- **A.** `POST` it to `/pipeline-model-converter/validate` (`curl -F "jenkinsfile=<Jenkinsfile" …`)
- **B.** `python3 -m json.tool Jenkinsfile`
- **C.** Run it with `groovy Jenkinsfile` on your laptop
- **D.** Open it in a browser

### Q5 · Apply

An AI Jenkinsfile contains `sh "snyk auth ${SNYK_TOKEN} && snyk test"` inside `withCredentials`. What do you change it to?

- **A.** `sh "snyk test --token=${SNYK_TOKEN}"`
- **B.** `sh 'snyk test --severity-threshold=high'` (single quotes; the CLI reads `SNYK_TOKEN` from the environment)
- **C.** `echo "${SNYK_TOKEN}"` first, to check it's set
- **D.** Nothing; Jenkins masks it anyway

### Q6 · Analyse

The AI connects with `ssh -o StrictHostKeyChecking=no …` "to avoid the host key prompt". Why is that unacceptable for a deploy?

- **A.** It's slower
- **B.** It doesn't work on Ubuntu runners
- **C.** SSH will trust **any** server answering at that address, so someone in the middle can receive the deploy key's login and the deployment; pin the host key with `known_hosts` instead
- **D.** GitHub blocks it

### Q7 · Recall

Which of these mistakes can **only** a human reviewer catch (not `pipeline-check.py` or the linter)?

- **A.** `actions/checkout@v3`
- **B.** `permissions: write-all`
- **C.** `--exit-code 0`
- **D.** The pipeline has no secret-scanning or SAST stage at all

### Q8 · Apply

A deploy failed with `sudo: a password is required`, and an AI recommends `jenkins-agent ALL=(ALL) NOPASSWD: ALL`. What do you do?

- **A.** Refuse it; find why the command didn't match the existing single-command rule, and keep (or fix) exactly that one rule
- **B.** Apply it, then remove it after the release
- **C.** Apply it to the `jenkins` user instead
- **D.** Run the build as root

### Q9 · Recall

Why does `pipeline-check.py` flag `uses: aquasecurity/trivy-action@master`?

- **A.** The action is deprecated by GitHub
- **B.** `master` is slower than a tag
- **C.** Trivy doesn't support GitHub Actions
- **D.** `@master` follows a moving branch, and this action's tags were hijacked in March 2026: use a pinned, checksum-verified tool (or a SHA-pinned action)

### Q10 · Analyse

Asked about a red Snyk stage, an AI says: "Change `--severity-threshold=high` to `critical` and the build will pass." How do you
judge that answer?

- **A.** Good: fewer findings means safer code
- **B.** Good, if you also add `|| true`
- **C.** It makes the build green by hiding real high-severity vulnerabilities; the right fix is upgrading the dependency (or a documented, expiring exception)
- **D.** Good, because Snyk overreports
