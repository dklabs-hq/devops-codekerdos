# Answer Key — Assignment Phase 5: Design (and Implement) a Secure CI/CD Pipeline

> 🔒 Trainer and grader use only. `check.sh` gives the automatic 70 points; this key covers the expected design, the 30
> trainer-marked points, common mistakes, and a **reference solution** you can build in a minute to demonstrate or compare.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## The expected design

| Requirement | What a strong answer does |
|---|---|
| P2 · gates on every PR | Parallel jobs for tests (matrix), gitleaks, SonarQube Cloud (quality gate wait), Snyk (high), then the image job; one `if: always()` summary check required by a ruleset |
| P3 · staging on every merge | A `staging` job with `environment: staging`, `if: github.event_name == 'push'`, `needs: image` |
| P4 · production from tags, two approvals | `release.yml` on `release: published`; the `production` environment with two required reviewers, `prevent_self_review`, tag policy `v*` (in the design; reviewers can't be shown in YAML) |
| P5 · hardened, scanned images, SBOM | `trivy config`, `docker build --pull`, SBOM, `trivy image --ignore-unfixed --exit-code 1`, a read-only smoke test, push only on `push` |
| P6 · EC2 over SSH, pinned, rollback | `known_hosts` from an environment variable (sourced from the EC2 console), `StrictHostKeyChecking=yes`, `deploy.sh` polling `/health` for the new version and rolling back |
| P7 · secrets | Environment-scoped deploy keys (a different key per environment), scan tokens as repository secrets, read-only default token, tools pinned with checksums |
| P8 · Jenkins nightly | Same tools/thresholds, `agent { label 'linux' }`, credentials via `withCredentials`, a failure notification in `post`, no deployment |
| P9 · AI | A sentence in section 6 or 10: AI drafts, humans review, no secrets in prompts, checker/linter in the review |
| P10 · recovery under five minutes | Automatic rollback in about a minute; manual redeploy of any tag; a stated recovery time |

A learner who proposes **OIDC + SSM** instead of SSH for production can get full design marks if the workflow still meets P6's
health-check and rollback, and they explain how the instance receives the command (stretch S3 covers this).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Marking the 30 trainer points

| Area | Full marks | Typical deductions |
|---|---|---|
| Design reasoning (15) | Each stage and rule is tied to a P-number; trade-offs are honest (open port 22, single server, dependence on SaaS scanners) with a next step | −5 generic text ("security is important"); −4 no trade-offs; −3 P4's two approvals or P10's target not addressed |
| Security thinking (10) | Per-environment keys, least-privilege tokens, pinned tools, a leaked-key procedure, AI rules | −4 one deploy key for both environments; −3 `GITHUB_TOKEN` permissions not discussed; −3 no leak procedure |
| Clarity (5) | The flowchart matches the workflows; the stage table is complete; someone else could operate it | −2 diagram contradicts the YAML; −2 empty or vague table cells |

**Fast grading:** open `PIPELINE.md` section 2 and `.github/workflows/ci-cd.yml` side by side; every box in the flowchart should be a
job or step.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Common mistakes (and the `check.sh` line that catches them)

| Mistake | Caught by |
|---|---|
| `actions/checkout@v4`, `python-version: 3.10`, secrets pasted into `run:` | *ci-cd.yml / release.yml … clean review* (pipeline-check findings) |
| `trivy-action@master` or `--exit-code 0` | the same |
| `StrictHostKeyChecking=no` in the deploy | *release.yml* (pipeline-check) |
| Staging job without `needs` (deploys untested code) | *ci-cd.yml: every gate, staging* |
| No `if: always()` summary job | *ci-cd.yml* |
| Jenkinsfile with `agent any` or Groovy-interpolated tokens | *Jenkinsfile: same gates, agent label, clean* |
| `deploy.sh` without rollback, or compose without `read_only` | *compose.yaml hardened, deploy.sh rolls back* |
| A real token pasted into the design "as an example" | *Nothing in the project looks like a secret* (and a conversation about rotation) |
| Template lines `<…>` left, headings renamed | *PIPELINE.md: 10 sections, 700+ words, flowchart* |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Reference solution

Builds the reference files into the assignment folder (back up a learner's work first if you run it on their machine) and runs
`check.sh`. Expected: **70/70** core.

<details>
<summary>🔑 <b>Click to view</b> — <code>build-reference.sh</code> (trainer only)</summary>

````bash
mkdir -p ~/codekerdos/labs/assignment-p5 && cd ~/codekerdos/labs/assignment-p5
[ -x start-lab.sh ] || { echo "Run the assignment's Start-here block first"; exit 1; }
R="$HOME/codekerdos/labs/assignment-p5/kirana-pipeline"
mkdir -p "$R/.github/workflows" "$R/deploy"
cat > "$R/PIPELINE.md" <<'REF_PIPELINE_MD'
# Kirana Partner API: CI/CD Pipeline Design

## 1. Context and goals
The Kirana Partner API serves the Partner App that 2,000 shop owners use to accept orders. Today changes are copied to the server
by hand, nobody runs the tests consistently, and a leaked partner key last year took two days to rotate. The pipeline must: test
and scan every change before it can merge (P2); deploy every merge to staging without anyone logging in (P3); release to production
only from a version tag, after two people approve (P4); ship only hardened, scanned images with an SBOM (P5); recover from a bad
release in minutes (P6, P10); and keep every secret out of the repository and away from jobs that don't need it (P7).

## 2. Pipeline overview
```mermaid
flowchart LR
  PR[Pull request] --> T[test 3.12 + 3.13]
  PR --> S[gitleaks]
  PR --> Q[SonarQube quality gate]
  PR --> D[Snyk high+]
  T & S & Q & D --> I[image: Trivy config, build, Trivy image, SBOM, smoke test]
  I --> G{gates-passed}
  G -->|required by ruleset| M[merge to main]
  M --> P[push ghcr.io sha tag]
  P --> ST[staging: deploy.sh with rollback]
  ST --> R[release vX.Y.Z published]
  R --> A{2 approvals}
  A --> PROD[production: deploy.sh with rollback]
```

## 3. Stages and gates
| Stage | Tool | Runs on | Gate: fails when | Evidence kept |
|---|---|---|---|---|
| Tests | pytest on Python 3.12 and 3.13 | PR, main | any test fails | JUnit report |
| Secrets | gitleaks 8.30.1 | PR, main, nightly | any secret in the history | SARIF (redacted) |
| SAST + quality | SonarQube Cloud | PR, main, nightly | quality gate red on new code | SonarQube dashboard |
| SCA | Snyk CLI | PR, main, nightly | a high or critical dependency CVE | Snyk output |
| Config | Trivy config | PR, main, nightly | HIGH/CRITICAL Dockerfile or manifest finding | log |
| Image | Trivy image | PR, main, nightly | fixable HIGH/CRITICAL CVE or a secret in a layer | CycloneDX SBOM |
| Smoke test | docker run read-only, no capabilities | PR, main | /health doesn't answer | log |
| Publish | GHCR push, sha tag | main only | any earlier gate failed | image digest |
| Staging deploy | deploy.sh over SSH | main | new version unhealthy (auto rollback) | deployment record |
| Production deploy | deploy.sh over SSH | release tag | not approved, or unhealthy (auto rollback) | deployment record |

## 4. Triggers and branching
Trunk-based with short-lived branches: every change is a pull request to `main`. The `pull_request` event runs all gates; the
ruleset on `main` requires a pull request, one approval and the `gates-passed` check, and blocks force pushes and deletion. A push to
`main` (a merged PR) runs the gates again, publishes the image and deploys to staging. Publishing a GitHub release `vX.Y.Z` on a
commit of `main` triggers the production workflow. Jenkins runs the same gates nightly on `main`.

## 5. Environments and approvals
`staging` has no reviewers and accepts only `main`; it holds its own `EC2_SSH_KEY` secret and `EC2_HOST`/`EC2_KNOWN_HOSTS`
variables. `production` requires two reviewers from the release-managers team, prevents self-review, and accepts only tags matching
`v*`; it holds a different deploy key and host variables. A staging key can never touch production.

## 6. Secrets and identities
`SONAR_TOKEN` and `SNYK_TOKEN` are repository secrets, used by the scan jobs only. Each environment has its own deploy key; the
public half is in the `deploy` user's `authorized_keys`, the private half only in the environment secret. In Jenkins, the Snyk
token, the SonarQube token and the team webhook are secret-text credentials. The default `GITHUB_TOKEN` is read-only; only `image`
gets `packages: write`. Keys are rotated every 90 days and immediately after any suspected leak. No secret is ever printed, put in
a file in Git, or pasted into an AI tool.

## 7. Supply chain
gitleaks, Trivy and Snyk are installed from pinned releases and verified against their published SHA-256 checksums, never from
`latest` or third-party wrapper actions (the March 2026 Trivy compromise moved mutable tags to malware). Actions use current major
versions and will be pinned by commit SHA with Dependabot keeping them current. The base image is a slim Python image rebuilt with
`--pull`; Dependabot proposes base-image and pip updates weekly. Every image has a CycloneDX SBOM attached to its build.

## 8. Deployment and rollback
The deploy job connects as `deploy` with the environment's key and a host key pinned from the EC2 console output, copies
`compose.yaml` and `deploy.sh`, and runs `deploy.sh <image> <tag>`. It pulls the tagged image, restarts with a read-only, no-capability
runtime, and polls `/health` for the new version for one minute. If it isn't healthy, it restarts the previous tag and fails the job:
recovery takes about a minute, inside the five-minute target (P10). Any earlier version can be redeployed by publishing a release on
its commit, or by running the workflow with that tag.

## 9. Jenkins and GitHub Actions
GitHub Actions owns pull requests, publishing and deployment, because it sits where developers work and needs no servers. The
on-prem Jenkins keeps the nightly full scan of `main` (P8) and the team's other internal jobs. Both use the same tool versions, the
same thresholds and the same SonarQube project and quality gate, so a change is judged identically wherever it runs; versions are
changed in both in the same pull request.

## 10. Risks, trade-offs and next steps
Port 22 is open to the internet for the GitHub runners; this is mitigated by key-only logins, dedicated deploy users and pinned host
keys, and the next step is OIDC with SSM Run Command so no port and no key are needed. A single server per environment means a
rollback still causes a few seconds of downtime; a load balancer with two instances would allow rolling deploys. SonarQube Cloud and
Snyk free plans have limits and depend on outside services: if one is down, merges wait, which we accept rather than skip a gate.
Finally, image signing with cosign and admission checks are planned for the next quarter.
REF_PIPELINE_MD
cat > "$R/.github/workflows/ci-cd.yml" <<'REF__GITHUB_WORKFLOWS_CI_CD_YML'
name: ci-cd
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ci-cd-${{ github.ref }}
  cancel-in-progress: true

env:
  GITLEAKS_VERSION: "8.30.1"
  TRIVY_VERSION: "0.75.0"

jobs:
  test:
    name: test (${{ matrix.python }})
    runs-on: ubuntu-24.04
    strategy:
      fail-fast: false
      matrix:
        python: ["3.12", "3.13"]
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v6
        with:
          python-version: ${{ matrix.python }}
      - run: pip install -r requirements-dev.txt
      - run: python -m pytest --junitxml=reports/junit.xml

  secrets:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0
      - name: Install gitleaks (pinned, checksum-verified)
        run: |
          cd /tmp
          curl -fsSLO "https://github.com/gitleaks/gitleaks/releases/download/v${GITLEAKS_VERSION}/gitleaks_${GITLEAKS_VERSION}_linux_x64.tar.gz"
          curl -fsSLO "https://github.com/gitleaks/gitleaks/releases/download/v${GITLEAKS_VERSION}/gitleaks_${GITLEAKS_VERSION}_checksums.txt"
          grep " gitleaks_${GITLEAKS_VERSION}_linux_x64.tar.gz\$" "gitleaks_${GITLEAKS_VERSION}_checksums.txt" | sha256sum -c -
          tar -xzf "gitleaks_${GITLEAKS_VERSION}_linux_x64.tar.gz" gitleaks && sudo install -m 0755 gitleaks /usr/local/bin/gitleaks
      - run: gitleaks git --no-banner --redact .

  sast:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0
      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"
      - run: |
          pip install -r requirements-dev.txt
          python -m pytest --cov=app --cov-report=xml:reports/coverage.xml
      - uses: SonarSource/sonarqube-scan-action@v8
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        with:
          args: -Dsonar.qualitygate.wait=true

  sca:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"
      - run: |
          python -m venv .venv
          .venv/bin/pip install -r requirements-dev.txt -r requirements.txt
      - name: Install the Snyk CLI (checksum-verified)
        run: |
          cd /tmp
          curl -fsSLO https://downloads.snyk.io/cli/stable/snyk-linux
          curl -fsSLO https://downloads.snyk.io/cli/stable/sha256sums.txt.asc
          grep ' snyk-linux$' sha256sums.txt.asc | sha256sum -c -
          sudo install -m 0755 snyk-linux /usr/local/bin/snyk
      - env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        run: snyk test --all-projects --exclude=.venv --command=.venv/bin/python --severity-threshold=high

  image:
    needs: [test, secrets, sast, sca]
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v6
      - name: Install Trivy (pinned, checksum-verified)
        run: |
          cd /tmp
          curl -fsSLO "https://github.com/aquasecurity/trivy/releases/download/v${TRIVY_VERSION}/trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz"
          curl -fsSLO "https://github.com/aquasecurity/trivy/releases/download/v${TRIVY_VERSION}/trivy_${TRIVY_VERSION}_checksums.txt"
          grep " trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz\$" "trivy_${TRIVY_VERSION}_checksums.txt" | sha256sum -c -
          tar -xzf "trivy_${TRIVY_VERSION}_Linux-64bit.tar.gz" trivy && sudo install -m 0755 trivy /usr/local/bin/trivy
      - run: trivy config --severity HIGH,CRITICAL --exit-code 1 .
      - name: Build
        run: |
          echo "IMAGE=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"
          echo "TAG=sha-${GITHUB_SHA::7}" >> "$GITHUB_ENV"
      - run: docker build --pull -t "$IMAGE:$TAG" .
      - run: trivy image --format cyclonedx --output sbom.cdx.json "$IMAGE:$TAG"
      - run: trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 "$IMAGE:$TAG"
      - uses: actions/upload-artifact@v7
        with:
          name: sbom
          path: sbom.cdx.json
      - name: Smoke test
        run: |
          docker run -d --name smoke -p 8000:8000 --read-only --cap-drop ALL --security-opt no-new-privileges "$IMAGE:$TAG"
          curl -fsS --retry 10 --retry-connrefused --retry-delay 1 http://localhost:8000/health
      - if: github.event_name == 'push'
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - if: github.event_name == 'push'
        run: docker push "$IMAGE:$TAG"

  gates-passed:
    if: always()
    needs: [test, secrets, sast, sca, image]
    runs-on: ubuntu-24.04
    steps:
      - run: |
          test "${{ needs.test.result }}-${{ needs.secrets.result }}-${{ needs.sast.result }}-${{ needs.sca.result }}-${{ needs.image.result }}" = "success-success-success-success-success"

  staging:
    if: github.event_name == 'push'
    needs: image
    runs-on: ubuntu-24.04
    environment: staging
    env:
      EC2_HOST: ${{ vars.EC2_HOST }}
    steps:
      - uses: actions/checkout@v6
      - name: Deploy to staging
        env:
          SSH_KEY: ${{ secrets.EC2_SSH_KEY }}
          KNOWN_HOSTS: ${{ vars.EC2_KNOWN_HOSTS }}
        run: |
          install -m 700 -d ~/.ssh
          printf '%s\n' "$KNOWN_HOSTS" > ~/.ssh/known_hosts
          (umask 077; printf '%s\n' "$SSH_KEY" > ~/.ssh/deploy_key)
          scp -i ~/.ssh/deploy_key -o StrictHostKeyChecking=yes deploy/compose.yaml deploy/deploy.sh "deploy@$EC2_HOST:/opt/kirana/"
          ssh -i ~/.ssh/deploy_key -o StrictHostKeyChecking=yes "deploy@$EC2_HOST" "bash /opt/kirana/deploy.sh ghcr.io/${GITHUB_REPOSITORY,,} sha-${GITHUB_SHA::7}"
REF__GITHUB_WORKFLOWS_CI_CD_YML
cat > "$R/.github/workflows/release.yml" <<'REF__GITHUB_WORKFLOWS_RELEASE_YML'
name: release
on:
  release:
    types: [published]

permissions:
  contents: read

concurrency:
  group: production
  cancel-in-progress: false

jobs:
  production:
    runs-on: ubuntu-24.04
    environment:
      name: production
      url: https://partners.kiranaexpress.example
    env:
      EC2_HOST: ${{ vars.EC2_HOST }}
    steps:
      - uses: actions/checkout@v6
      - name: Deploy the released image with a pinned host key
        env:
          SSH_KEY: ${{ secrets.EC2_SSH_KEY }}
          KNOWN_HOSTS: ${{ vars.EC2_KNOWN_HOSTS }}
        run: |
          install -m 700 -d ~/.ssh
          printf '%s\n' "$KNOWN_HOSTS" > ~/.ssh/known_hosts
          (umask 077; printf '%s\n' "$SSH_KEY" > ~/.ssh/deploy_key)
          TAG="sha-$(git rev-parse --short=7 HEAD)"
          scp -i ~/.ssh/deploy_key -o StrictHostKeyChecking=yes deploy/compose.yaml deploy/deploy.sh "deploy@$EC2_HOST:/opt/kirana/"
          ssh -i ~/.ssh/deploy_key -o StrictHostKeyChecking=yes "deploy@$EC2_HOST" "bash /opt/kirana/deploy.sh ghcr.io/${GITHUB_REPOSITORY,,} $TAG"
      - name: Customers can reach it
        run: curl -fsS --retry 5 --retry-delay 3 "http://$EC2_HOST/health"
REF__GITHUB_WORKFLOWS_RELEASE_YML
cat > "$R/Jenkinsfile" <<'REF_JENKINSFILE'
// Kirana Partner API: nightly CI gates on the on-prem Jenkins (no deployment from here).
pipeline {
  agent { label 'linux' }
  options {
    timestamps()
    timeout(time: 30, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '30'))
  }
  environment {
    SCANNER_HOME = tool 'sonar-scanner'
  }
  stages {
    stage('Secrets: gitleaks') {
      steps {
        sh 'gitleaks git --no-banner --redact .'
      }
    }
    stage('Test') {
      steps {
        sh '''
          python3 -m venv .venv
          .venv/bin/pip install --quiet -r requirements-dev.txt -r requirements.txt
          .venv/bin/python -m pytest --junitxml=reports/junit.xml --cov=app --cov-report=xml:reports/coverage.xml
        '''
      }
    }
    stage('SAST: SonarQube') {
      steps {
        withSonarQubeEnv('SonarQube Cloud') {
          sh '"$SCANNER_HOME/bin/sonar-scanner" -Dsonar.qualitygate.wait=true'
        }
      }
    }
    stage('SCA: Snyk') {
      steps {
        withCredentials([string(credentialsId: 'snyk-token', variable: 'SNYK_TOKEN')]) {
          sh 'snyk test --all-projects --exclude=.venv --command=.venv/bin/python --severity-threshold=high'
        }
      }
    }
    stage('Container: Trivy') {
      steps {
        sh '''
          trivy config --skip-dirs .venv --severity HIGH,CRITICAL --exit-code 1 .
          docker build --pull -t "kirana-api:$BUILD_NUMBER" .
          trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 "kirana-api:$BUILD_NUMBER"
        '''
      }
    }
  }
  post {
    always {
      junit allowEmptyResults: true, testResults: 'reports/junit.xml'
    }
    failure {
      withCredentials([string(credentialsId: 'kirana-team-webhook', variable: 'HOOK')]) {
        sh 'curl -fsS -X POST -H "Content-Type: application/json" -d "{\\"text\\": \\"Nightly build $BUILD_NUMBER failed\\"}" "$HOOK"'
      }
    }
  }
}
REF_JENKINSFILE
cat > "$R/deploy/compose.yaml" <<'REF_DEPLOY_COMPOSE_YAML'
services:
  api:
    image: ${IMAGE}:${TAG}
    ports:
      - "80:8000"
    environment:
      APP_VERSION: ${TAG}
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped
REF_DEPLOY_COMPOSE_YAML
cat > "$R/deploy/deploy.sh" <<'REF_DEPLOY_DEPLOY_SH'
#!/usr/bin/env bash
# deploy.sh <image> <tag> — start a release, check /health, roll back to the previous tag if it isn't healthy.
set -euo pipefail
IMAGE=$1 TAG=$2
cd /opt/kirana
PREV=$(cat current-tag 2>/dev/null || echo "")
export IMAGE TAG
docker compose pull --quiet
docker compose up -d
for attempt in $(seq 1 20); do
  if curl -fsS --max-time 2 http://localhost/health | grep -q "\"version\": \"$TAG\""; then
    echo "$TAG" > current-tag; echo "live: $TAG"; exit 0
  fi
  sleep 3
done
if [ -n "$PREV" ]; then TAG=$PREV docker compose up -d; echo "rolled back to $PREV"; fi
exit 1
REF_DEPLOY_DEPLOY_SH
chmod +x "$R/deploy/deploy.sh"
python3 tools/pipeline-check.py "$R/.github/workflows/ci-cd.yml" "$R/.github/workflows/release.yml" "$R/Jenkinsfile"
[ -x check.sh ] && ./check.sh | tail -4
````

</details>
