# Quiz — Session 25: GitHub Actions

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Where must a workflow file be for GitHub to run it?

- **A.** Anywhere in the repository, as long as it ends in `.yml`
- **B.** `.github/workflow/`
- **C.** `workflows/` at the repository root
- **D.** `.github/workflows/`

### Q2 · Apply

You must run the tests on Python 3.12, 3.13 and 3.14. What's the right approach?

- **A.** Three copies of the job with different names
- **B.** A `strategy.matrix` with `python: ["3.12", "3.13", "3.14"]` and `python-version: ${{ matrix.python }}`
- **C.** `python-version: 3.12, 3.13, 3.14` in one step
- **D.** Three workflows

### Q3 · Analyse

The ruleset requires the check `ci-passed`, defined as `ci-passed: { needs: test, runs-on: ubuntu-24.04, steps: [ … ] }` with no
`if:`. A test job fails. What happens to the PR?

- **A.** It's blocked, because `ci-passed` fails
- **B.** It's blocked, because every job is required
- **C.** `ci-passed` is **skipped**, GitHub treats a skipped required check as passing, and the red PR can merge
- **D.** GitHub re-runs the tests automatically

### Q4 · Recall

What does `needs: test` on a job do?

- **A.** The job waits for `test` to finish and runs only if `test` succeeded (unless its `if:` says otherwise)
- **B.** The job runs in parallel with `test`
- **C.** The job copies `test`'s files automatically
- **D.** The job uses the same runner as `test`

### Q5 · Apply

The repository's default `GITHUB_TOKEN` is read-only. One job must create an issue with `gh issue create`. What do you change?

- **A.** Set the repository default to read and write
- **B.** Add `permissions: write-all` at the top of the workflow
- **C.** Store a personal access token as a secret
- **D.** Add `permissions: issues: write` to that job only

### Q6 · Analyse

A debug step prints `$(printf '%s' "$HOOK" | rev)`. The log shows a reversed string, not `***`. What's true?

- **A.** It's safe: reversed text isn't the secret
- **B.** Masking only hides the exact value (and a few standard encodings); the reversed copy is readable, and in a public repository anyone can read the log, so the secret must be rotated
- **C.** GitHub will mask it after a few minutes
- **D.** Only repository admins can read workflow logs

### Q7 · Recall

What made the `production` job in lab 0507 stop and show **Waiting**?

- **A.** The `production` environment's **required reviewer** rule
- **B.** A `sleep` step
- **C.** The `concurrency` setting
- **D.** A failed `staging` job

### Q8 · Apply

Production must be deployed only from release tags like `v1.2.0`. Which combination does it?

- **A.** `on: push` to any branch and a manual check
- **B.** `on: schedule` every night
- **C.** `on: release: types: [published]`, and a `production` environment whose deployment policy allows tags `v*`
- **D.** `on: pull_request` with `environment: production`

### Q9 · Recall

How is an **environment** secret different from a **repository** secret?

- **A.** It's stored unencrypted
- **B.** Every job can read it
- **C.** It can be read back in the UI
- **D.** Only jobs that declare that environment receive it, and only after its protection rules (reviewers, branch policies) pass

### Q10 · Analyse

An AI-written workflow uses `on: pull_request_target` and checks out the PR's code before running the tests. Why is that dangerous?

- **A.** It's slower than `pull_request`
- **B.** `pull_request_target` runs with the repository's secrets and write token even for PRs from forks, so a stranger's code runs with your secrets
- **C.** It only runs on the default branch
- **D.** It can't use a matrix
