# 0506 — GitHub Actions: Workflows, Jobs, Matrices and a Merge Gate

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 5 · CI/CD Pipelines | 25 · GitHub Actions | ⭐ Core 60 min · 🚀 Stretch 10 min | 🟢 Free: GitHub Actions minutes are free on public repositories | GitHub Actions, `gh`, Git, `pytest` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Jenkins is a server **you** run. **GitHub Actions** is CI/CD built into GitHub: you commit a YAML file under
`.github/workflows/`, and GitHub starts a fresh virtual machine (a **runner**) for every job, runs your steps, shows the result on
the commit and the pull request, and throws the machine away. Nothing to install, patch or stop at night.

| Idea | What it is | Today |
|---|---|---|
| **Workflow** | A YAML file in `.github/workflows/`, triggered by events | `ci.yml` |
| **Event** (`on:`) | What starts it: a push, a pull request, a button, a schedule | `push` to `main`, `pull_request`, `workflow_dispatch` |
| **Job** | A set of steps on **one** runner. Jobs run **in parallel** unless one `needs` another | `test`, `package`, `ci-passed` |
| **Step** | A shell command (`run:`) or a ready-made **action** (`uses:`) | `actions/checkout@v6`, `pytest` |
| **Runner** | The machine that runs a job: GitHub-hosted (fresh each time) or self-hosted | `ubuntu-24.04` |
| **Matrix** | One job definition, run once per combination of values | Python 3.12, 3.13, 3.14 |
| **Artifact** | A file a job uploads so you (or a later job) can download it | test reports, the package |
| **Required status check** | A ruleset rule: the PR can't merge until this check is green | `ci-passed` |

| Jenkins (0501–0502) | GitHub Actions |
|---|---|
| `Jenkinsfile` (Groovy) | `.github/workflows/*.yml` (YAML) |
| Controller + executors you run | GitHub-hosted runners, a fresh VM per job |
| `stage` / `steps` | `jobs` / `steps` |
| Poll SCM, webhooks | Events: `push`, `pull_request`, `schedule`, `workflow_dispatch`, … |
| Plugins | Actions from the Marketplace (`uses:`) |
| Credentials | Secrets and variables (lab 0507) |

> 💡 **Analogy:** Jenkins is **owning a delivery van**: always there, but you pay for it, insure it and service it. GitHub Actions is
> **calling a cab** for each trip: a clean car arrives, does the job, and leaves.

![Anatomy of ci.yml: the push, pull_request and workflow_dispatch events start the workflow; three matrix copies of the test job run in parallel on fresh ubuntu-24.04 runners and upload JUnit reports; package needs test and uploads the tar.gz; ci-passed needs test and runs always, failing unless every test job succeeded; the ruleset on main requires ci-passed before a pull request can merge](images/0506-actions-anatomy.svg)

### Your scenario

> 🎫 **Ticket OB-5061 · from Meera:** "Jenkins is great for deploying, but we want every pull request tested **before** it's
> merged, on every Python version we support, with the result right on the PR. And nobody, including me, may merge a red PR."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Write a workflow with events, jobs, steps, actions and `run` commands
- Run a job on several Python versions with a **matrix**, and order jobs with `needs`
- Upload and download **artifacts**; run a workflow by hand with `workflow_dispatch`
- Follow runs, read logs and download results with `gh run`
- Turn a check into a **merge gate** with a ruleset, and explain the "skipped counts as passed" trap
- Find out why a workflow never runs

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0501](../session-23-jenkins/0501-jenkins-on-ec2.md) Step 0 | `github.com/<you>/ob-deals-api` exists |
| Phase 4 | Branches, pull requests and rulesets ([0404](../../phase-04-git/session-20-github-collaboration/0404-pull-requests-issues-reviews.md)) |
| `gh` signed in | `gh auth status` |

> 🧭 Jenkins isn't needed today. If `ob-jenkins` is running from last session, it may build your pushes to `main` too: that's fine.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0506
cat > ~/codekerdos/labs/0506/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0506 — Start here. Checks GitHub, clones (or updates) ob-deals-api and writes env.sh. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0506"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
REPO="$GHUSER/ob-deals-api"
gh repo view "$REPO" --json name >/dev/null 2>&1 || { echo "  ✖ $REPO not found → lab 0501, Step 0"; exit 1; }
if [ -d ob-deals-api/.git ]; then git -C ob-deals-api switch -q main && git -C ob-deals-api pull -q --ff-only && ok "ob-deals-api updated"
else gh repo clone "$REPO" ob-deals-api -- -q && ok "cloned $REPO"; fi
echo "export REPO=$REPO GHUSER=$GHUSER" > env.sh
cat > ruleset-ci.json <<'EOF'
{
  "name": "main-needs-green-ci",
  "target": "branch",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] } },
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" },
    { "type": "pull_request",
      "parameters": {
        "required_approving_review_count": 0,
        "dismiss_stale_reviews_on_push": true,
        "require_code_owner_review": false,
        "require_last_push_approval": false,
        "required_review_thread_resolution": false
      }
    },
    { "type": "required_status_checks",
      "parameters": {
        "strict_required_status_checks_policy": false,
        "required_status_checks": [ { "context": "ci-passed" } ]
      }
    }
  ],
  "bypass_actors": []
}
EOF
ok "env.sh, ruleset-ci.json"
echo "READY — run: source ~/codekerdos/labs/0506/env.sh && cd ~/codekerdos/labs/0506/ob-deals-api"
START_SH
mv ~/codekerdos/labs/0506/start-lab.sh.tmp ~/codekerdos/labs/0506/start-lab.sh && chmod +x ~/codekerdos/labs/0506/start-lab.sh && ~/codekerdos/labs/0506/start-lab.sh
```

</details>

✅ **Checkpoint:** `ob-deals-api` cloned (or updated) and `READY`.

> 🔁 **New terminal?** Always start with `source ~/codekerdos/labs/0506/env.sh && cd ~/codekerdos/labs/0506/ob-deals-api`.

---

### ⭐ Step 1 — Your First Workflow

```bash
source ~/codekerdos/labs/0506/env.sh && cd ~/codekerdos/labs/0506/ob-deals-api
mkdir -p .github/workflows
cat > .github/workflows/ci.yml <<'EOF'
name: ci
on:
  push:
    branches: [main]
  pull_request:
jobs:
  test:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"
      - name: Install the test tools
        run: pip install -r requirements-dev.txt
      - name: Run the tests
        run: python -m pytest -v
EOF
git add .github/workflows/ci.yml
git commit -m "OB-5061: CI workflow: run the tests on every push and PR"
git push
sleep 5
gh run list --workflow ci.yml --limit 1
gh run watch "$(gh run list --workflow ci.yml --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status
```

**🔍 Reading the workflow**

| Line | Meaning |
|---|---|
| `on: push: branches: [main]` | Run on every push to `main` … |
| `pull_request:` | … and on every pull request (each push to its branch) |
| `runs-on: ubuntu-24.04` | A fresh Ubuntu 24.04 VM from GitHub. (`ubuntu-latest` also works but moves to a new release without warning) |
| `uses: actions/checkout@v6` | An **action**: ready-made code from `github.com/actions/checkout`, version 6. A fresh runner is empty: this clones your repository into it |
| `uses: actions/setup-python@v6` + `with:` | Installs the Python version you ask for. `"3.12"` in **quotes**: unquoted, YAML would read `3.10` as the number 3.1 (lab 0406) |
| `run: …` | A shell command (bash on Linux runners). A non-zero exit code fails the step and the job |

👀 On GitHub: your repository → **Actions** → the `ci` run → the `test` job: every step's log, unfolded.

✅ **Checkpoint:** `gh run watch` ends with `✓ main ci · <id>` and every step ticked; on the Actions page the run is green.

---

### ⭐ Step 2 — A Real CI: Matrix, Artifacts, Job Order

> 🎫 **Ticket OB-5062:** "We support Python 3.12 to 3.14. Test all three, keep the test reports, and build the package once the
> tests pass."

```bash
source ~/codekerdos/labs/0506/env.sh && cd ~/codekerdos/labs/0506/ob-deals-api
cat > .github/workflows/ci.yml <<'EOF'
name: ci
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    name: test (${{ matrix.python }})
    runs-on: ubuntu-24.04
    strategy:
      fail-fast: false
      matrix:
        python: ["3.12", "3.13", "3.14"]
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v6
        with:
          python-version: ${{ matrix.python }}
      - name: Install the test tools
        run: pip install -r requirements-dev.txt
      - name: Run the tests
        run: python -m pytest -v --junitxml=reports/junit-${{ matrix.python }}.xml
      - name: Keep the test report
        if: always()
        uses: actions/upload-artifact@v7
        with:
          name: junit-${{ matrix.python }}
          path: reports/

  package:
    needs: test
    if: github.event_name != 'pull_request'
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v6
      - name: Build the package
        run: mkdir -p dist && tar --exclude=__pycache__ -czf "dist/ob-deals-${GITHUB_SHA::7}.tar.gz" app
      - uses: actions/upload-artifact@v7
        with:
          name: ob-deals-package
          path: dist/*.tar.gz
          retention-days: 7

  ci-passed:
    if: always()
    needs: test
    runs-on: ubuntu-24.04
    steps:
      - name: All test jobs must have succeeded
        run: |
          echo "test result: ${{ needs.test.result }}"
          test "${{ needs.test.result }}" = success
EOF
git commit -am "OB-5062: test on Python 3.12-3.14, keep reports, build the package"
git push
sleep 5
RUN=$(gh run list --workflow ci.yml --limit 1 --json databaseId --jq '.[0].databaseId')
gh run watch "$RUN" --exit-status
gh run view "$RUN"
gh run download "$RUN" --name ob-deals-package --dir /tmp/ob-package && ls -l /tmp/ob-package
```

**🔍 What's new**

| Part | Meaning |
|---|---|
| `strategy.matrix.python` | Three copies of `test`, one per version, **in parallel**. `fail-fast: false`: one failing version doesn't cancel the others |
| `${{ … }}` | An **expression**, filled in by GitHub before the step runs: `matrix.python`, `github.ref`, `needs.test.result`, … |
| `if: always()` on the upload | Keep the report **even when tests fail** (that's when you need it most) |
| `needs: test` | `package` waits for all three `test` jobs and runs only if they succeeded |
| `if: github.event_name != 'pull_request'` | Build the package for `main`, not for every PR |
| `${GITHUB_SHA::7}` | GitHub sets `GITHUB_SHA` (the commit); bash cuts the first 7 characters |
| `permissions: contents: read` | The automatic `GITHUB_TOKEN` may only **read** the code (lab 0507 goes deeper) |
| `concurrency` | A newer push to the same branch cancels the older, still-running run |
| `ci-passed` with `if: always()` | One job that sums up the matrix. Step 3 explains why it must run **always** |

✅ **Checkpoint:** `gh run view` lists 5 jobs, all ✓: `test (3.12)`, `test (3.13)`, `test (3.14)`, `package`, `ci-passed`; and
`/tmp/ob-package/ob-deals-<sha>.tar.gz` downloaded.

---

### ⭐ Step 3 — Make It a Gate

Allow squash merges only, let PRs merge themselves once green, and add the ruleset:

```bash
source ~/codekerdos/labs/0506/env.sh && cd ~/codekerdos/labs/0506
gh repo edit "$REPO" --enable-auto-merge --delete-branch-on-merge --enable-squash-merge --enable-merge-commit=false --enable-rebase-merge=false
cat ruleset-ci.json
gh api -X POST "repos/$REPO/rulesets" --input ruleset-ci.json --jq '"\(.id) \(.name) \(.enforcement)"'
gh api "repos/$REPO/rules/branches/main" --jq '.[].type'
```

**🔍 Rulesets = branch protection.** A ruleset is GitHub's newer form of **branch protection rules** (*Settings → Branches*): the
same protections (require a PR, require status checks, block force pushes and deletion), plus they can target many branches or tags
at once, can be viewed by everyone with read access, and several can stack. 👀 *Settings → Rules → Rulesets → main-needs-green-ci*.

**🔍 Why require `ci-passed` and not the three `test` jobs?**

| Option | Problem |
|---|---|
| Require `test (3.12)`, `test (3.13)`, `test (3.14)` | Add Python 3.15 to the matrix and you must edit the ruleset too, or the new version isn't enforced |
| `ci-passed` with plain `needs: test` | If a test job fails, `ci-passed` is **skipped**, and GitHub treats a skipped required check as **passing**: the red PR could merge |
| `ci-passed` with `if: always()` + `test "…result" = success` ✅ | It always runs, and fails unless every test job succeeded. One stable name to require |

✅ **Checkpoint:** `<id> main-needs-green-ci active`, then `deletion`, `non_fast_forward`, `pull_request`,
`required_status_checks`. From now on, every change to `main` goes through a PR with green CI.

---

### ⭐ Step 4 — Watch the Gate Work

> 🎫 **Ticket OB-5063 · from marketing:** "Moon-dust coffee: 9.5% off." (Our discounts are whole percents, so someone types
> 95…)

```bash
source ~/codekerdos/labs/0506/env.sh && cd ~/codekerdos/labs/0506/ob-deals-api
git switch -c feat/OB-5063-coffee-deal
sed -i 's/"price": 349, "discount": [0-9]*/"price": 349, "discount": 95/' app/deals.py
git commit -am "OB-5063: coffee deal"
git push -u origin HEAD
gh pr create --fill
gh pr merge --squash --auto
sleep 10
gh pr checks --watch
gh pr view --json state,mergeStateStatus --jq '"\(.state) \(.mergeStateStatus)"'
```

The checks go red and the PR stays **open**: auto-merge is waiting for green. Read why, fix the typo, and push again:

```bash
source ~/codekerdos/labs/0506/env.sh && cd ~/codekerdos/labs/0506/ob-deals-api
gh run view "$(gh run list --branch feat/OB-5063-coffee-deal --workflow ci.yml --limit 1 --json databaseId --jq '.[0].databaseId')" --log-failed | grep -E 'Error|FAILED' | head -5
sed -i 's/"price": 349, "discount": 95/"price": 349, "discount": 10/' app/deals.py
python3 -m unittest discover -s tests -q
git commit -am "OB-5063: coffee deal is 10%, not 95%"
git push
sleep 10
gh pr checks --watch
sleep 10
gh pr view --json state --jq .state
git switch main && git pull --ff-only && git log --oneline -3
```

**🔍 What happened:** the first push failed all three test jobs (`ValueError: discount must be between 0 and 90 percent`),
`ci-passed` failed, and the ruleset kept the PR closed to merging. The fix made everything green; **auto-merge** then squashed the
PR into `main` by itself and deleted the branch.

✅ **Checkpoint:** first `OPEN BLOCKED`, then after the fix `MERGED`, and `main` ends with `OB-5063: coffee deal (#1)` (your
number may differ).

---

### ⭐ Step 5 — Run It by Hand

`workflow_dispatch` adds a **Run workflow** button (Actions → `ci`) and lets you start it from the terminal:

```bash
source ~/codekerdos/labs/0506/env.sh && cd ~/codekerdos/labs/0506/ob-deals-api
gh workflow run ci.yml --ref main
sleep 5
gh run list --workflow ci.yml --limit 3 --json event,status,conclusion,headBranch --jq '.[] | "\(.event) \(.headBranch) \(.status) \(.conclusion)"'
gh run watch "$(gh run list --workflow ci.yml --event workflow_dispatch --limit 1 --json databaseId --jq '.[0].databaseId')" --exit-status
```

✅ **Checkpoint:** a `workflow_dispatch main completed success` line.

---

### 🚀 Step 6 — A Status Badge  ·  *stretch*

Show the state of `main` on the repository's front page, through a PR (the gate applies to you too):

```bash
source ~/codekerdos/labs/0506/env.sh && cd ~/codekerdos/labs/0506/ob-deals-api
git switch -c docs/OB-5065-badge
{ head -1 README.md; printf '\n[![ci](https://github.com/%s/actions/workflows/ci.yml/badge.svg)](https://github.com/%s/actions/workflows/ci.yml)\n' "$REPO" "$REPO"; tail -n +2 README.md; } > /tmp/readme
cat /tmp/readme > README.md
head -4 README.md
git commit -am "OB-5065: CI badge in the README"
git push -u origin HEAD
gh pr create --fill && gh pr merge --squash --auto
```

✅ **Checkpoint:** once merged, the repository page shows a green **ci passing** badge.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The Lint Check Never Shows Up"  ·  ~10 min

> 🎫 **Incident OB-5064 · from Asha:** "I added a lint workflow in my PR. The PR is green, but my lint check isn't in the list,
> and the Actions tab has never heard of it."

Create the problem (Asha's branch and PR):

```bash
source ~/codekerdos/labs/0506/env.sh
T=$(mktemp -d) && gh repo clone "$REPO" "$T/asha" -- -q && cd "$T/asha"
git switch -q -c chore/OB-5064-lint
mkdir -p .github/workflow
cat > .github/workflow/lint.yml <<'EOF'
name: lint
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
jobs:
  syntax:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"
      - name: Every Python file compiles
        run: python -m compileall -q app tests
EOF
git add -A
GIT_AUTHOR_NAME="Asha Verma" GIT_AUTHOR_EMAIL="asha@orbitbazaar.example" GIT_COMMITTER_NAME="Asha Verma" \
  GIT_COMMITTER_EMAIL="asha@orbitbazaar.example" git -c commit.gpgsign=false commit -qm "OB-5064: lint workflow"
git push -q -u origin HEAD
gh pr create --title "OB-5064: lint workflow" --body "Adds a syntax check on every PR. — Asha" --head chore/OB-5064-lint
cd ~ && rm -rf "$T"
```

Wait a minute, then look:

```bash
source ~/codekerdos/labs/0506/env.sh && cd ~/codekerdos/labs/0506/ob-deals-api
gh pr checks chore/OB-5064-lint
gh workflow list
gh pr diff chore/OB-5064-lint --name-only
```

1. Which checks ran on Asha's PR? Is there a `lint` workflow anywhere?
2. Why doesn't GitHub run it? (Compare her path with yours.)
3. Fix her branch, get the lint check to run, and merge the PR.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. Only the `ci` checks (`test (…)` ×3, `ci-passed`). `gh workflow list` shows `ci` only: GitHub doesn't know `lint` exists.
2. Her file is in **`.github/workflow/`** (no **s**). GitHub reads workflows **only** from `.github/workflows/`; any other folder is
   just a file in the repository. No error, no warning: it silently never runs.
3. Move the file on her branch and push. The PR's next run includes `lint / syntax`; then merge:

```bash
source ~/codekerdos/labs/0506/env.sh && cd ~/codekerdos/labs/0506/ob-deals-api
git fetch -q origin && git switch chore/OB-5064-lint
git mv .github/workflow/lint.yml .github/workflows/lint.yml
git commit -m "OB-5064: move the lint workflow to .github/workflows"
git push
sleep 15
gh pr checks chore/OB-5064-lint --watch
gh pr merge chore/OB-5064-lint --squash --auto
sleep 10
git switch main && git pull --ff-only
ls .github/workflows
gh workflow list
```

   `gh pr checks` now includes `syntax` (the job of the `lint` workflow); after the merge `.github/workflows` holds `ci.yml` and
   `lint.yml`, and `gh workflow list` shows both.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0506/incident.md <<'EOF'
Symptom: <what was missing, and where you looked>
Cause:   <why GitHub ignored the workflow>
Fix:     <the commands, and the proof>
EOF
vim ~/codekerdos/labs/0506/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix and merge first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0506/incident.md <<'EOF'
Symptom: Asha's PR OB-5064 was green but had no lint check; gh workflow list showed only ci, so the lint workflow had never run
Cause:   the file was in .github/workflow/ (missing "s"); GitHub only reads workflows from .github/workflows/, so it was silently ignored
Fix:     git mv .github/workflow/lint.yml .github/workflows/lint.yml on her branch and pushed; the PR then showed the syntax check green, it was squash-merged, and gh workflow list shows ci and lint
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0506/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Actions are pinned to a **full commit SHA** (`uses: actions/checkout@<40-char sha> # v6`) so a hijacked tag can't change your
  pipeline overnight; Dependabot proposes the updates.
- Caches (`actions/cache`, `setup-python`'s `cache: pip`) and path filters keep CI fast on big repositories.
- Common setup lives in **reusable workflows** (`workflow_call`) or **composite actions** shared across repositories.
- Branch rules require the CI summary check, up-to-date branches or a **merge queue**, and code-owner approval.
- Self-hosted runners are used for special hardware or private networks, never for public repositories (anyone could run code on
  them through a PR).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0506
cat > ~/codekerdos/labs/0506/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0506 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0506/verify-result.txt for submission.
# Read-only: it reads your Git repositories and your GitHub account through the GitHub API; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0506; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line()  { OUT="$OUT$1"$'\n'; printf '%s\n' "$1"; }
check() {   # check <points> <core|stretch> <description> <hint> <function>
  local pts=$1 kind=$2 desc=$3 hint=$4 fn=$5
  if [ "$kind" = stretch ]; then SMAX=$((SMAX + pts)); desc="🚀 $desc"; else MAX=$((MAX + pts)); fi
  if "$fn" >/dev/null 2>&1; then
    if [ "$kind" = stretch ]; then SSCORE=$((SSCORE + pts)); else SCORE=$((SCORE + pts)); fi
    line "$(printf '✅ %-54s %3s/%-3s' "$desc" "$pts" "$pts")"
  else
    line "$(printf '❌ %-54s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"
  fi
}
sha()      { if command -v sha256sum >/dev/null 2>&1; then sha256sum; else shasum -a 256; fi; }
filled()   { [ -s "$1" ] && ! grep -q '<[^>]*>' "$1"; }     # file exists and no <placeholders> are left
incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$1")" -eq 3 ]; }
subj()     { git -C "$1" log --format=%s "${2:-HEAD}" 2>/dev/null; }       # subj <repo> [rev] → commit subjects
has()      { subj "$1" "${3:-HEAD}" | grep -qE "$2"; }                     # has <repo> <regex> [rev]
command -v git >/dev/null 2>&1 || { echo "❌ git not found: sudo apt install -y git"; exit 1; }
command -v gh >/dev/null 2>&1 || { echo "❌ GitHub CLI (gh) not found: lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null) || GHUSER=""
[ -n "$GHUSER" ] || { echo "❌ gh isn't signed in: run  gh auth login --hostname github.com --git-protocol https --web  and then run verify.sh again"; exit 1; }
g()   { gh api "$@" 2>/dev/null; }                                          # g <endpoint> [--jq …]   (GET only)
raw() { gh api -H 'Accept: application/vnd.github.raw' "repos/$1/contents/$2${3:+?ref=$3}" 2>/dev/null; }   # raw <owner/repo> <path> [ref]
REPO="$GHUSER/ob-deals-api"
CI() { raw "$REPO" .github/workflows/ci.yml; }
lastrun() { g "repos/$REPO/actions/workflows/$1/runs?branch=main&event=${2:-push}&per_page=1" --jq '.workflow_runs[0] | "\(.id) \(.conclusion)"'; }
c_file()     { F=$(CI); for w in '"3.12"' '"3.13"' '"3.14"' 'upload-artifact@v7' 'needs: test' 'ci-passed' 'permissions:' 'workflow_dispatch'; do printf '%s' "$F" | grep -qF -- "$w" || return 1; done; }
c_run()      { set -- $(lastrun ci.yml); [ "${2:-}" = success ] && [ "$(g "repos/$REPO/actions/runs/$1/jobs" --jq '.total_count')" -ge 5 ]; }
c_artifact() { set -- $(lastrun ci.yml); g "repos/$REPO/actions/runs/$1/artifacts" --jq '.artifacts[].name' | grep -qx 'ob-deals-package'; }
c_dispatch() { set -- $(lastrun ci.yml workflow_dispatch); [ "${2:-}" = success ]; }
c_settings() { [ "$(g "repos/$REPO" --jq '.allow_auto_merge and .delete_branch_on_merge and .allow_squash_merge')" = true ]; }
c_ruleset()  { T=$(g "repos/$REPO/rules/branches/main" --jq '.[].type'); printf '%s' "$T" | grep -qx pull_request \
               && g "repos/$REPO/rules/branches/main" --jq '.[] | select(.type == "required_status_checks") | .parameters.required_status_checks[].context' | grep -qx 'ci-passed'; }
c_gatepr()   { [ -n "$(g "repos/$REPO/pulls?state=closed&per_page=50" --jq '.[] | select(.merged_at != null and (.title | test("OB-5063"))) | .number')" ] \
               && C=$(g "repos/$REPO/actions/runs?branch=feat/OB-5063-coffee-deal&per_page=30" --jq '[.workflow_runs[].conclusion] | join(" ")') \
               && printf '%s' "$C" | grep -q failure && printf '%s' "$C" | grep -q success; }
c_lint()     { raw "$REPO" .github/workflows/lint.yml | grep -q 'compileall' && ! g "repos/$REPO/contents/.github/workflow" >/dev/null \
               && [ "$(lastrun lint.yml | cut -d' ' -f2)" = success ]; }
c_incident() { incident "$DIR/incident.md"; }
c_badge()    { raw "$REPO" README.md | grep -q "actions/workflows/ci.yml/badge.svg"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER"
line "──────────────────────────────────────────────────────────────────────"
check 15 core    "ci.yml: matrix, artifacts, needs, gate job"      "Step 2" c_file
check 15 core    "Latest ci run on main: green, 5 jobs"            "Step 2: gh run watch" c_run
check 5  core    "Package artifact uploaded on main"               "Step 2: the package job" c_artifact
check 5  core    "A manual (workflow_dispatch) run passed"         "Step 5: gh workflow run ci.yml" c_dispatch
check 5  core    "Auto-merge, squash, delete branch on merge"      "Step 3: gh repo edit" c_settings
check 15 core    "Ruleset: PR + required check ci-passed"          "Step 3: gh api -X POST …/rulesets" c_ruleset
check 15 core    "OB-5063 merged after a red, then green CI"       "Step 4" c_gatepr
check 10 core    "lint.yml in .github/workflows and green"         "Fix-it: git mv to .github/workflows, merge" c_lint
check 15 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "CI badge in the README"                          "Step 6" c_badge
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0506/verify.sh.tmp ~/codekerdos/labs/0506/verify.sh && chmod +x ~/codekerdos/labs/0506/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0506/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0506/verify.sh
```

| Check | Points |
|---|---|
| The workflow and its runs | 40 |
| The gate: settings, ruleset, the OB-5063 PR | 35 |
| Fix-it: the lint workflow | 10 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0506/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0506`
3. The URL of your OB-5063 pull request (it shows the red run, then the green one)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `gh run watch` says `no runs found` | GitHub hadn't started the run yet | Wait a few seconds; `gh run list --workflow ci.yml` |
| `Invalid workflow file … (Line: 12, Col: 9)` on the Actions page | YAML indentation (tabs, or a key at the wrong level) | Open the file in VS Code; spaces only, compare with the block |
| `remote: error: GH013 … Changes must be made through a pull request` | You pushed to `main` after Step 3 | Exactly the rule working: `git switch -c <branch>`, `git branch -f main origin/main`, push the branch, PR (lab 0404's Fix-it) |
| `GraphQL: Pull request Auto merge is not allowed for this repository` | Step 3's `gh repo edit` wasn't run | Run it, then `gh pr merge --squash --auto` again |
| The PR merged although tests were red | The ruleset is missing, or requires a check name that doesn't exist | `gh api repos/$REPO/rules/branches/main`; the context must be exactly `ci-passed` |
| `HTTP 422 … name must be unique` on the ruleset | It already exists | Fine: `gh api repos/$REPO/rulesets --jq '.[].name'` |
| `Expected — Waiting for status to be reported` on `ci-passed` forever | The PR changed only files that don't trigger `ci` (or `ci` was renamed) | Check `on:` in `ci.yml`; the gate job must run on every PR |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep everything: labs 0507 to 0510 build on this repository, its workflow and its ruleset. Remove the downloaded package:

```bash
rm -r /tmp/ob-package
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A workflow is YAML in **`.github/workflows/`** (with an **s**): events → jobs → steps (`uses:` actions, `run:` commands).
- Jobs run in parallel on fresh runners; `needs` orders them; a **matrix** runs one job for many versions.
- Artifacts keep files from a run; `if: always()` keeps test reports when tests fail.
- `gh run list / watch / view --log-failed / download` and `gh workflow run` cover nearly everything from the terminal.
- Require **one summary check** that runs `if: always()`: a *skipped* required check counts as passed.
- With a ruleset and auto-merge, a red PR can't merge and a green one merges itself.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Caching dependencies and path filters
- Reusable workflows and composite actions
- Scheduled workflows (`on: schedule`) and merge queues
- Self-hosted runners

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions) · [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows) · [Running variations of jobs (matrix)](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/run-job-variations)
- [Storing workflow data as artifacts](https://docs.github.com/en/actions/tutorials/store-and-share-data) · [Troubleshooting required status checks](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/troubleshooting-required-status-checks)
- [gh run](https://cli.github.com/manual/gh_run) · [gh workflow run](https://cli.github.com/manual/gh_workflow_run) · [gh pr merge --auto](https://cli.github.com/manual/gh_pr_merge)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0507 — Secrets, Environments and Releases](0507-secrets-environments-releases.md)
