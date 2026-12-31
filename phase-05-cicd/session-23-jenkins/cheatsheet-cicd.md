# CI/CD Cheat Sheet — Jenkins and GitHub Actions

| Phase | Use it for | Print it? |
|---|---|---|
| 5 · CI/CD Pipelines | Labs 0501–0510, the assignment, interviews | Yes: two pages |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔤 Words

| Jenkins | GitHub Actions | Meaning |
|---|---|---|
| Controller | GitHub | Schedules work, keeps history |
| Agent / node + executor | Runner (GitHub-hosted or self-hosted) | Where steps run |
| Job / pipeline | Workflow | The automation |
| Stage | Job | A named phase (Actions jobs run in parallel unless `needs`) |
| Step (`sh`) | Step (`run:` / `uses:`) | One command or action |
| Plugin | Action | Reusable building block |
| Credential | Secret / variable | Values the pipeline needs |
| Poll SCM / webhook / cron | `on:` push, pull_request, schedule, workflow_dispatch, release, workflow_run | What starts it |
| Artifact (`archiveArtifacts`) | Artifact (`upload-artifact`) | Files kept from a run |
| `input` step | Environment with required reviewers | A human approval |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧱 Declarative Jenkinsfile skeleton

```groovy
pipeline {
  agent { label 'linux' }
  options { timestamps(); timeout(time: 20, unit: 'MINUTES'); buildDiscarder(logRotator(numToKeepStr: '20')) }
  environment { APP_DIR = '/opt/app' }
  stages {
    stage('Test') {
      steps { sh '.venv/bin/python -m pytest --junitxml=reports/junit.xml' }
    }
    stage('Deploy') {
      when { branch 'main' }                       // multibranch pipelines only
      steps {
        withCredentials([string(credentialsId: 'my-token', variable: 'TOKEN')]) {
          sh './deploy.sh'                         // single quotes: the shell reads $TOKEN
        }
      }
    }
  }
  post {
    always  { junit allowEmptyResults: true, testResults: 'reports/*.xml' }
    failure { echo "Build ${env.BUILD_NUMBER} failed" }
  }
}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧱 GitHub Actions workflow skeleton

```yaml
name: ci
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:
permissions:
  contents: read                # least privilege; grant more per job
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
jobs:
  test:
    runs-on: ubuntu-24.04
    strategy:
      matrix:
        python: ["3.12", "3.13"]          # quoted!
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v6
        with:
          python-version: ${{ matrix.python }}
      - run: pip install -r requirements-dev.txt && python -m pytest
  deploy:
    needs: test
    if: github.event_name == 'push'
    runs-on: ubuntu-24.04
    environment: production               # reviewers + branch policy + its own secrets
    steps:
      - env:
          TOKEN: ${{ secrets.DEPLOY_TOKEN }}   # secrets via env:, never pasted into run:
        run: ./deploy.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Jenkins from the terminal (labs 0501–0503)

| Command | What it does |
|---|---|
| `~/codekerdos/labs/jenkins-up.sh` · `jenkins-down.sh` | Start + tunnel · stop |
| `curl -u "$JUSER:$JTOKEN" http://localhost:8080/whoAmI/api/json` | Check the token |
| `curl -u … '…/job/J/lastBuild/api/json?tree=number,result'` | Last build's result |
| `curl -u … …/job/J/lastBuild/consoleText` | Its log |
| `curl -X POST -u … …/job/J/build` | Start a build |
| `curl -u … …/job/J/config.xml > J.xml` · `curl -X POST … --data-binary @J.xml …/job/J/config.xml` | Back up · change a job |
| `curl -X POST -u … -F "jenkinsfile=<Jenkinsfile" …/pipeline-model-converter/validate` | Lint a Jenkinsfile |
| `curl -u … '…/pluginManager/api/json?depth=1&tree=plugins[shortName,version]'` | Installed plugins |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ GitHub Actions from the terminal (labs 0506–0510)

| Command | What it does |
|---|---|
| `gh run list --workflow ci.yml --limit 5` | Recent runs |
| `gh run watch <id> --exit-status` | Follow a run; non-zero exit if it fails |
| `gh run view <id> --log-failed` · `--log` | The failing steps' log · everything |
| `gh run download <id> --name <artifact>` | Get an artifact |
| `gh run rerun <id> --failed` · `gh run delete <id>` | Re-run failed jobs · delete a run (and its logs) |
| `gh workflow run <file> --ref main -f key=value` | Start a `workflow_dispatch` run |
| `gh pr checks --watch` · `gh pr merge --squash --auto` | Watch a PR's checks · merge when green |
| `gh secret set NAME [--env E] < file` · `gh variable set NAME --body V` | Secrets and variables |
| `gh release create v1.2.3 --target main --generate-notes` | Publish a release |
| `gh api repos/O/R/rules/branches/main` | Rules (and required checks) on `main` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛡️ Ten rules for any pipeline

1. Tests and scanners must be able to **fail** the build: no `|| true`, no `--exit-code 0`.
2. Secrets live in the CI's secret store, reach only the jobs that need them, and are never printed (masking isn't protection).
3. Least privilege: read-only tokens by default, one `sudo` command, per-job `permissions:`.
4. Build on agents/runners, never on the controller.
5. Pin versions: actions (ideally by SHA), tools (with checksums), base images (by digest).
6. Deploy immutable tags (`sha-…`, `v1.2.3`), never `latest`.
7. Production needs an approval and comes only from `main` or release tags.
8. Pin SSH host keys; never `StrictHostKeyChecking=no`.
9. Every deployment is health-checked and can roll back by itself.
10. Keep the evidence: test reports, SBOMs, scan results, deployment history.

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Back to:** [Session 23 notes](notes-session-23.md)
