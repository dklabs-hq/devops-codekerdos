# 0507 — Secrets, Environments, Releases and Token Permissions

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 5 · CI/CD Pipelines | 25 · GitHub Actions | ⭐ Core 60 min · 🚀 Stretch 5 min | 🟢 Free: environments with required reviewers are free on public repositories | GitHub Actions, `gh`, Git |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

A pipeline that deploys needs **secrets**: an SSH key, an API key, a webhook. GitHub Actions stores them encrypted and hands them to
a job only when it runs; plain settings go in **variables**. **Environments** (`staging`, `production`) add their own secrets and
rules: who must approve, and which branches or tags may deploy. A **GitHub Release** (a version tag with notes) is what you ship
through them. And every job gets an automatic **`GITHUB_TOKEN`** whose powers you should keep as small as possible.

| Idea | What it is | Today |
|---|---|---|
| **Secret** | Encrypted value; write-only (nobody can read it back, not even you); masked as `***` in logs | `NOTIFY_WEBHOOK` (repository) · `PROD_API_KEY` (production) |
| **Variable** | A plain, readable setting: `${{ vars.NAME }}` | `SHOP_NAME` (repository) · `TARGET` (per environment) |
| **Environment** | A named deployment target with its own secrets, variables and protection rules | `staging`, `production` |
| **Required reviewer** | A person who must approve before a job using the environment starts | You, on `production` |
| **Deployment branch policy** | Which branches (and tags) may deploy to the environment | `production`: `main` and tags `v*` |
| **Release** | A Git tag (`v1.0.0`) plus a page with notes and files; publishing it can trigger a workflow | `v1.0.0`, `v1.0.1` |
| **`GITHUB_TOKEN`** | A short-lived token GitHub creates for each run; `permissions:` decides what it may do | Default **read**; `issues: write` only where needed |

> 💡 **Analogy:** repository secrets are **keys in the office key box**; environment secrets are the **keys to the vault**, kept in
> a separate box that opens only for the right people, on the right day (branch), after the manager signs (approval). Masking is a
> **frosted window**: it hides the key if you hold it up as it is, not if you hold up a photocopy of it.

![Secrets and environments: repository variables and secrets are available to every job; the staging environment adds TARGET; the production environment adds TARGET and PROD_API_KEY behind two gates, branch main only and a required reviewer; the release workflow runs staging, waits for approval, runs production, then announce with a GITHUB_TOKEN that may only write issues](images/0507-secrets-environments.svg)

### Your scenario

> 🎫 **Ticket OB-5071 · from Meera:** "Before the pipeline deploys for real (Mini Project 4), set up the safety rails: secrets in
> GitHub, not in files; a `production` environment nobody can deploy to without approval and only from `main`; and workflows that
> can't do more than they need."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Create repository and environment **secrets** and **variables**, and use them in a workflow
- Explain what masking protects, and what it doesn't
- Create environments with a **required reviewer** and a **deployment branch policy**, and approve a deployment
- Publish a **GitHub Release** with generated notes and deploy it through staging and production
- Set the default `GITHUB_TOKEN` to read-only and grant extra **permissions** per job
- Respond to a leaked secret: contain, remove, rotate

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0506](0506-github-actions-workflows.md) done | `ci.yml` on `main`, the `main-needs-green-ci` ruleset, auto-merge on |
| `gh` signed in | `gh auth status` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.
> 🔐 Every secret in this lab is **fake**. Treat them as real anyway: that's the habit being trained.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0507
cat > ~/codekerdos/labs/0507/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0507 — Start here. Checks GitHub, clones (or updates) ob-deals-api, and writes env.sh and the production environment's
# settings. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0507"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
REPO="$GHUSER/ob-deals-api"
gh repo view "$REPO" --json name >/dev/null 2>&1 || { echo "  ✖ $REPO not found → lab 0501, Step 0"; exit 1; }
gh api "repos/$REPO/rules/branches/main" --jq '.[].type' | grep -qx required_status_checks || { echo "  ✖ no required check on main → lab 0506, Step 3"; exit 1; }
if [ -d ob-deals-api/.git ]; then git -C ob-deals-api switch -q main && git -C ob-deals-api pull -q --ff-only && ok "ob-deals-api updated"
else gh repo clone "$REPO" ob-deals-api -- -q && ok "cloned $REPO"; fi
UID_=$(gh api user --jq .id)
echo "export REPO=$REPO GHUSER=$GHUSER" > env.sh
cat > production-env.json <<EOF
{
  "wait_timer": 0,
  "prevent_self_review": false,
  "reviewers": [ { "type": "User", "id": $UID_ } ],
  "deployment_branch_policy": { "protected_branches": false, "custom_branch_policies": true }
}
EOF
ok "env.sh, production-env.json (reviewer: $GHUSER, id $UID_)"
echo "READY — run: source ~/codekerdos/labs/0507/env.sh && cd ~/codekerdos/labs/0507/ob-deals-api"
START_SH
mv ~/codekerdos/labs/0507/start-lab.sh.tmp ~/codekerdos/labs/0507/start-lab.sh && chmod +x ~/codekerdos/labs/0507/start-lab.sh && ~/codekerdos/labs/0507/start-lab.sh
```

</details>

✅ **Checkpoint:** `production-env.json (reviewer: <you>, id <number>)` and `READY`.

> 🔁 **New terminal?** Always start with `source ~/codekerdos/labs/0507/env.sh && cd ~/codekerdos/labs/0507/ob-deals-api`.

---

### ⭐ Step 1 — Least Privilege for `GITHUB_TOKEN`

```bash
source ~/codekerdos/labs/0507/env.sh
gh api "repos/$REPO/actions/permissions/workflow"
gh api -X PUT "repos/$REPO/actions/permissions/workflow" -f default_workflow_permissions=read -F can_approve_pull_request_reviews=false
gh api "repos/$REPO/actions/permissions/workflow"
```

**🔍 Why:** every job gets a `GITHUB_TOKEN`. With `write` defaults, a compromised step (a bad action, an injected command) could push
code, delete releases or edit issues. With `read` as the default, a workflow gets extra powers only where its YAML asks for them
with `permissions:`, which is visible in review.

✅ **Checkpoint:** the second output says `"default_workflow_permissions":"read"` and `"can_approve_pull_request_reviews":false`.

---

### ⭐ Step 2 — Repository Variables and Secrets

```bash
source ~/codekerdos/labs/0507/env.sh
gh variable set SHOP_NAME --repo "$REPO" --body "Orbit Bazaar"
gh secret set NOTIFY_WEBHOOK --repo "$REPO"
```

At the prompt (`? Paste your secret`, typing is hidden), paste this **fake** webhook, then press **Enter**:
`https://hooks.orbitbazaar.example/T0FAKE/B0507/ci-notify-7f3a`

```bash
source ~/codekerdos/labs/0507/env.sh
gh variable list --repo "$REPO"
gh secret list --repo "$REPO"
gh api "repos/$REPO/actions/secrets/NOTIFY_WEBHOOK"
```

**🔍 Variable vs secret:** `gh variable list` shows the **value**; `gh secret list` and the API show only the **name and date**.
Secrets are encrypted on your laptop before they're sent and can never be read back, by you or anyone. Pasting at the prompt (not
`--body …`) keeps the value out of your shell history.

✅ **Checkpoint:** `SHOP_NAME  Orbit Bazaar`, and `NOTIFY_WEBHOOK` with an `updated_at` date but no value anywhere.

---

### ⭐ Step 3 — Environments: Staging and a Protected Production

```bash
source ~/codekerdos/labs/0507/env.sh && cd ~/codekerdos/labs/0507
gh api -X PUT "repos/$REPO/environments/staging" --jq .name
cat production-env.json
gh api -X PUT "repos/$REPO/environments/production" --input production-env.json --jq '"\(.name): \([.protection_rules[].type] | join(", "))"'
gh api -X POST "repos/$REPO/environments/production/deployment-branch-policies" -f name=main -f type=branch --jq .name
gh api -X POST "repos/$REPO/environments/production/deployment-branch-policies" -f name='v*' -f type=tag --jq '"\(.type): \(.name)"'
gh variable set TARGET --repo "$REPO" --env staging --body "staging.orbitbazaar.example"
gh variable set TARGET --repo "$REPO" --env production --body "www.orbitbazaar.example"
gh secret set PROD_API_KEY --repo "$REPO" --env production
```

At the prompt, paste this **fake** key: `obk_live_FAKE_9d41c07e2b5a`

```bash
source ~/codekerdos/labs/0507/env.sh
gh api "repos/$REPO/environments" --jq '.environments[].name'
gh secret list --repo "$REPO" --env production
gh variable list --repo "$REPO" --env staging
```

👀 On GitHub: **Settings → Environments → production**: *Required reviewers* (you), *Deployment branches and tags* (`main`),
the `PROD_API_KEY` secret and the `TARGET` variable.

✅ **Checkpoint:** `production: required_reviewers, branch_policy`, then `main` and `tag: v*`; environments `production` and `staging`;
`PROD_API_KEY` in production; `TARGET staging.orbitbazaar.example` in staging.

---

### ⭐ Step 4 — A Release Workflow That Waits for You

> 🎫 **Ticket OB-5072:** "When we publish a release: staging first, then production after approval, then open an issue
> announcing it."

Through a PR, as the ruleset requires:

```bash
source ~/codekerdos/labs/0507/env.sh && cd ~/codekerdos/labs/0507/ob-deals-api
git switch -c feat/OB-5072-release-workflow
cat > .github/workflows/release.yml <<'EOF'
name: release
on:
  release:
    types: [published]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  staging:
    runs-on: ubuntu-24.04
    environment: staging
    steps:
      - name: Where are we deploying?
        run: echo "Releasing ${{ vars.SHOP_NAME }} $GITHUB_REF_NAME (${GITHUB_SHA::7}) to ${{ vars.TARGET }}"
      - name: Use the notify secret (masked)
        env:
          HOOK: ${{ secrets.NOTIFY_WEBHOOK }}
        run: |
          echo "The hook is ${#HOOK} characters long"
          echo "Printing it anyway: $HOOK"

  production:
    needs: staging
    runs-on: ubuntu-24.04
    environment: production
    steps:
      - name: Deploy (simulated)
        env:
          API_KEY: ${{ secrets.PROD_API_KEY }}
        run: test -n "$API_KEY" && echo "Production key available. Deploying $GITHUB_REF_NAME to ${{ vars.TARGET }}"

  announce:
    needs: production
    runs-on: ubuntu-24.04
    steps:
      - name: Open a release issue
        env:
          GH_TOKEN: ${{ github.token }}
        run: gh issue create --repo "$GITHUB_REPOSITORY" --title "Released $GITHUB_REF_NAME to production" --body "Released by run $GITHUB_RUN_ID."
EOF
git add .github/workflows/release.yml
git commit -m "OB-5072: release workflow: staging, approval, production, announce"
git push -u origin HEAD
gh pr create --fill && gh pr merge --squash --auto
sleep 10
gh pr checks --watch
sleep 10
git switch main && git pull --ff-only && ls .github/workflows
```

Now **publish a release**. It creates the tag `v1.0.0` on `main`, writes notes from the merged PRs, and triggers the workflow:

```bash
source ~/codekerdos/labs/0507/env.sh && cd ~/codekerdos/labs/0507/ob-deals-api
gh release create v1.0.0 --target main --title "v1.0.0: deals service with CI" --generate-notes
gh release view v1.0.0
sleep 8
RUN=$(gh run list --workflow release.yml --limit 1 --json databaseId --jq '.[0].databaseId')
echo "export RUN=$RUN" >> ~/codekerdos/labs/0507/env.sh
gh run view "$RUN"
```

When `staging` is done, `production` shows **Waiting**. Open the run on GitHub (`gh run view "$RUN" --web`) → **Review
deployments** → tick **production** → **Approve and deploy**.

<details>
<summary>💻 <b>Click to view</b> — or approve from the terminal</summary>

```bash
source ~/codekerdos/labs/0507/env.sh
EID=$(gh api "repos/$REPO/actions/runs/$RUN/pending_deployments" --jq '.[0].environment.id')
gh api -X POST "repos/$REPO/actions/runs/$RUN/pending_deployments" -F "environment_ids[]=$EID" -f state=approved -f comment="Approved by $GHUSER (OB-5072)" --jq '.[0].environment'
```

</details>

Then:

```bash
source ~/codekerdos/labs/0507/env.sh
gh run watch "$RUN"
gh run view "$RUN" --log | grep -E 'Releasing|characters long|Printing it anyway|Production key available'
gh run view "$RUN" --log-failed | grep -iE 'not accessible|HTTP 403' | head -3
```

**🔍 What you see**

| Output | Meaning |
|---|---|
| `Releasing Orbit Bazaar v1.0.0 (…) to staging.orbitbazaar.example` | The `release` event runs on the **tag** `v1.0.0` (`GITHUB_REF_NAME`); `vars.SHOP_NAME` from the repository, `vars.TARGET` from the **staging** environment |
| `production` was allowed to start | The tag matches the `v*` tag policy. A run from any other branch or tag is refused |
| `The hook is 61 characters long` · `Printing it anyway: ***` | The job **has** the secret, but GitHub masks its exact value in the log |
| `production` waited | The required reviewer rule: nothing ran (not even checkout) until you approved |
| `Production key available … to www.orbitbazaar.example` | Only jobs in `production` receive `PROD_API_KEY` and production's `TARGET` |
| ❌ `announce`: `Resource not accessible by integration` | The token is **read-only** (Step 1 + `permissions: contents: read`): it may not create issues |

✅ **Checkpoint:** `staging` ✓ and `production` ✓ after your approval; `announce` ✗ with `Resource not accessible by integration`.

---

### ⭐ Step 5 — Grant Exactly One Permission

Give **only** the `announce` job permission to write issues:

```bash
source ~/codekerdos/labs/0507/env.sh && cd ~/codekerdos/labs/0507/ob-deals-api
git switch -c fix/OB-5073-announce-permission
python3 - <<'EOF'
import pathlib
p = pathlib.Path(".github/workflows/release.yml")
s = p.read_text()
old = "  announce:\n    needs: production\n    runs-on: ubuntu-24.04\n"
new = "  announce:\n    needs: production\n    runs-on: ubuntu-24.04\n    permissions:\n      issues: write\n"
assert old in s, "announce job not found"
p.write_text(s.replace(old, new, 1))
EOF
git diff
git commit -am "OB-5073: announce job may write issues (and nothing else)"
git push -u origin HEAD
gh pr create --fill && gh pr merge --squash --auto
sleep 10
gh pr checks --watch
sleep 10
git switch main && git pull --ff-only
gh release create v1.0.1 --target main --title "v1.0.1: release announcements" --generate-notes
sleep 8
RUN=$(gh run list --workflow release.yml --limit 1 --json databaseId --jq '.[0].databaseId')
echo "export RUN=$RUN" >> ~/codekerdos/labs/0507/env.sh
echo "Approve production for run $RUN on GitHub (or with the terminal block above)"
```

Approve production again, then:

```bash
source ~/codekerdos/labs/0507/env.sh
gh run watch "$RUN" --exit-status
gh issue list --repo "$REPO" --search "Released in:title" --limit 3
gh release list --repo "$REPO"
```

**🔍 Job-level `permissions:`** replaces the workflow-level setting **for that job only**. `announce` can now write issues, and
can't even read the code; `staging` and `production` still only read.

✅ **Checkpoint:** all three jobs ✓, and an open issue `Released v1.0.1 to production`. Your repository page shows **Releases: 2**.

---

### 🚀 Step 6 — A Link on Every Deployment  ·  *stretch*

Give `production` a URL, so the environment page and the run show **where** it went:

```bash
source ~/codekerdos/labs/0507/env.sh && cd ~/codekerdos/labs/0507/ob-deals-api
git switch -c feat/OB-5076-environment-url
sed -i 's|^    environment: production$|    environment:\n      name: production\n      url: https://www.orbitbazaar.example|' .github/workflows/release.yml
git diff
git commit -am "OB-5076: production environment URL"
git push -u origin HEAD
gh pr create --fill && gh pr merge --squash --auto
```

After it merges, publish `v1.0.2` (`git switch main && git pull --ff-only && gh release create v1.0.2 --target main --generate-notes`) and approve it.

✅ **Checkpoint:** the run's `production` box and **Settings → Environments → production** show `https://www.orbitbazaar.example`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "It's Backwards, So It's Safe"  ·  ~15 min

> 🎫 **Incident OB-5075 · from Ravi:** "The notify step fails on my branch and I can't see the hook value in the logs, it's
> always `***`. I added a debug line that prints it **reversed**, so it isn't the secret itself. Can you review my PR?"

Create the problem (Ravi's branch and PR):

```bash
source ~/codekerdos/labs/0507/env.sh
T=$(mktemp -d) && gh repo clone "$REPO" "$T/ravi" -- -q && cd "$T/ravi"
git switch -q -c debug/OB-5075-hook
python3 - <<'EOF'
import pathlib
p = pathlib.Path(".github/workflows/ci.yml")
s = p.read_text()
old = "      - name: Install the test tools\n"
new = ("      - name: Debug the notify hook (temporary)\n"
       "        env:\n"
       "          HOOK: ${{ secrets.NOTIFY_WEBHOOK }}\n"
       "        run: echo \"hook-check $(printf '%s' \"$HOOK\" | rev)\"\n" + old)
assert old in s
p.write_text(s.replace(old, new, 1))
EOF
GIT_AUTHOR_NAME="Ravi Kumar" GIT_AUTHOR_EMAIL="ravi@orbitbazaar.example" GIT_COMMITTER_NAME="Ravi Kumar" \
  GIT_COMMITTER_EMAIL="ravi@orbitbazaar.example" git -c commit.gpgsign=false commit -qam "OB-5075: debug the notify hook"
git push -q -u origin HEAD
gh pr create --title "OB-5075: debug the notify hook" --body "Temporary debug line, will remove later. — Ravi" --head debug/OB-5075-hook
cd ~ && rm -rf "$T"
```

Wait for the PR's checks (1–2 minutes), then review the log as an attacker would:

```bash
source ~/codekerdos/labs/0507/env.sh
R=$(gh run list --branch debug/OB-5075-hook --workflow ci.yml --limit 1 --json databaseId --jq '.[0].databaseId')
gh run view "$R" --log | grep -m1 'hook-check '
gh run view "$R" --log | grep -m1 'hook-check ' | sed 's/.*hook-check //' | rev
```

1. Was the secret protected by masking? What did you recover?
2. Who can read this log? (Hint: what kind of repository is `ob-deals-api`?)
3. Respond: stop it spreading, remove the evidence, and make the leaked value useless. Prove each part.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. No. Masking replaces the **exact** secret string with `***` (GitHub also catches a few standard encodings of it, such as
   base64). Reversing it, splitting it with spaces or turning it into hex makes a **different** string, which is printed as is, and
   `rev` gives back `https://hooks.orbitbazaar.example/T0FAKE/B0507/ci-notify-7f3a`. Scrambling is not encryption.
2. **Anyone on the internet.** Workflow logs of a **public** repository are public. Treat the secret as leaked the moment the run
   finished.
3. Contain, remove, rotate:

```bash
source ~/codekerdos/labs/0507/env.sh
gh pr close debug/OB-5075-hook --repo "$REPO" --delete-branch --comment "Closing: this prints NOTIFY_WEBHOOK in a form masking can't hide. Never print secrets, scrambled or not. The hook has been rotated."
gh run list --repo "$REPO" --branch debug/OB-5075-hook --json databaseId --jq '.[].databaseId' | xargs -n1 gh run delete --repo "$REPO"
gh run list --repo "$REPO" --branch debug/OB-5075-hook
gh secret set NOTIFY_WEBHOOK --repo "$REPO"
gh api "repos/$REPO/actions/secrets/NOTIFY_WEBHOOK" --jq .updated_at
```

   At the prompt, paste a **new** fake value: `https://hooks.orbitbazaar.example/T0FAKE/B0507/ci-notify-a91e`. The PR is closed
   unmerged and its branch deleted (nothing reaches `main`), the runs with the leaked log are deleted (`gh run list` for the
   branch prints nothing), and the secret's `updated_at` is now. With a real webhook, **rotating means revoking the old one at the
   provider** (Slack, Teams, …) and creating a new one: deleting logs doesn't help if someone already copied it. Ravi's real
   problem (a failing notify step) is debugged by checking the hook's *length* or calling it with a test message, never by
   printing it.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0507/incident.md <<'EOF'
Symptom: <what the log showed, and what you recovered from it>
Cause:   <why masking didn't help, and who could see it>
Fix:     <the three parts of the response, and the proof>
EOF
vim ~/codekerdos/labs/0507/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ do the response first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0507/incident.md <<'EOF'
Symptom: the ci run on Ravi's PR OB-5075 printed "hook-check a3f7-yfiton-ic/4050B/EKAF0T/…" and rev recovered the full NOTIFY_WEBHOOK value
Cause:   masking only hides the exact secret string (and a few standard encodings); the reversed copy was printed as is, in the public log of a public repository, so anyone could read it
Fix:     closed the PR unmerged and deleted its branch, deleted its workflow runs (gh run list for the branch is empty), and rotated NOTIFY_WEBHOOK with gh secret set (updated_at is after the leak)
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0507/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Workflows from **forks** don't receive secrets at all on `pull_request`. The `pull_request_target` event does get them, which is
  why it must never check out and run a fork's code.
- Cloud access uses **OIDC**: the workflow proves who it is to AWS and receives temporary credentials for one role, so there's no
  cloud key to store or leak (`aws-actions/configure-aws-credentials` with `role-to-assume`).
- GitHub **secret scanning** and **push protection** block known key formats from being pushed; leaks are rotated at the provider
  within minutes, following a written runbook.
- Production environments require approval from a **team**, not one person, and prevent self-review.
- Secrets are named per purpose and scoped to the smallest environment that needs them.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0507
cat > ~/codekerdos/labs/0507/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0507 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0507/verify-result.txt for submission.
# Read-only: it reads your Git repositories and your GitHub account through the GitHub API; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0507; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
REL() { raw "$REPO" .github/workflows/release.yml; }
lastrel() { g "repos/$REPO/actions/workflows/release.yml/runs?per_page=1&status=success&event=release" --jq '.workflow_runs[0].id'; }
proddep() { g "repos/$REPO/deployments?environment=production&per_page=1" --jq '.[0].id'; }
c_token()    { [ "$(g "repos/$REPO/actions/permissions/workflow" --jq .default_workflow_permissions)" = read ]; }
c_repovars() { g "repos/$REPO/actions/variables" --jq '.variables[].name' | grep -qx SHOP_NAME && g "repos/$REPO/actions/secrets" --jq '.secrets[].name' | grep -qx NOTIFY_WEBHOOK; }
c_envs()     { g "repos/$REPO/environments/staging" >/dev/null \
               && g "repos/$REPO/environments/production" --jq '[.protection_rules[].type] | join(" ")' | grep -q required_reviewers \
               && [ "$(g "repos/$REPO/environments/production" --jq .deployment_branch_policy.custom_branch_policies)" = true ] \
               && g "repos/$REPO/environments/production/deployment-branch-policies" --jq '.branch_policies[].name' | grep -qx main \
               && g "repos/$REPO/environments/production/deployment-branch-policies" --jq '.branch_policies[] | "\(.type) \(.name)"' | grep -qx 'tag v\*'; }
c_envvals()  { g "repos/$REPO/environments/production/secrets" --jq '.secrets[].name' | grep -qx PROD_API_KEY \
               && g "repos/$REPO/environments/staging/variables" --jq '.variables[].name' | grep -qx TARGET \
               && g "repos/$REPO/environments/production/variables" --jq '.variables[].name' | grep -qx TARGET; }
c_relfile()  { F=$(REL); printf '%s' "$F" | grep -q 'production' && printf '%s' "$F" | grep -q 'issues: write' && ! printf '%s' "$F" | grep -q 'hook-check'; }
c_relrun()   { [ -n "$(lastrel)" ]; }
c_approved() { D=$(proddep); [ -n "$D" ] && g "repos/$REPO/deployments/$D/statuses" --jq '.[].state' | grep -qx success; }
c_issue()    { [ -n "$(g "repos/$REPO/issues?state=all&per_page=50" --jq '.[] | select(.title | test("^Released .* to production")) | .number')" ]; }
c_releases() { T=$(g "repos/$REPO/releases" --jq '.[].tag_name'); printf '%s' "$T" | grep -qx v1.0.0 && printf '%s' "$T" | grep -qx v1.0.1; }
c_leak()     { P=$(g "repos/$REPO/pulls?state=closed&per_page=50" --jq '.[] | select(.head.ref == "debug/OB-5075-hook") | "\(.merged_at) \(.created_at)"' | head -1)
               [ -n "$P" ] && [ "${P%% *}" = null ] \
               && [ "$(g "repos/$REPO/actions/runs?branch=debug/OB-5075-hook" --jq .total_count)" = 0 ] \
               && [[ "$(g "repos/$REPO/actions/secrets/NOTIFY_WEBHOOK" --jq .updated_at)" > "${P##* }" ]] \
               && ! raw "$REPO" .github/workflows/ci.yml | grep -q 'NOTIFY_WEBHOOK'; }
c_incident() { incident "$DIR/incident.md"; }
c_url()      { D=$(proddep); [ -n "$D" ] && g "repos/$REPO/deployments/$D/statuses" --jq '.[].environment_url' | grep -q 'orbitbazaar.example'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "Default GITHUB_TOKEN is read-only"               "Step 1: gh api -X PUT …/actions/permissions/workflow" c_token
check 5  core    "Variable SHOP_NAME, secret NOTIFY_WEBHOOK"       "Step 2" c_repovars
check 15 core    "production: reviewer, main + v* tag policies"    "Step 3: production-env.json, deployment-branch-policies" c_envs
check 10 core    "TARGET per environment, PROD_API_KEY in prod"    "Step 3: gh variable/secret set --env" c_envvals
check 10 core    "release.yml: production, issues: write, no leak" "Steps 4–5" c_relfile
check 5  core    "Releases v1.0.0 and v1.0.1 published"            "Steps 4–5: gh release create" c_releases
check 10 core    "A release-triggered run fully green"             "Step 5: release, approve, watch" c_relrun
check 10 core    "A production deployment was approved"            "Steps 4–5: Review deployments → Approve and deploy" c_approved
check 5  core    "Release issue opened by the workflow"            "Step 5: permissions: issues: write on announce" c_issue
check 10 core    "Leak contained: PR closed, runs gone, rotated"   "Fix-it: gh pr close, gh run delete, gh secret set" c_leak
check 10 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "Production deployments carry a URL"              "Step 6, then release and approve" c_url
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0507/verify.sh.tmp ~/codekerdos/labs/0507/verify.sh && chmod +x ~/codekerdos/labs/0507/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0507/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0507/verify.sh
```

| Check | Points |
|---|---|
| Token, variables, secrets, environments | 35 |
| Releases, the release workflow, its run, the approval, the issue | 45 |
| Fix-it response and `incident.md` | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0507/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0507`
3. A screenshot of a release run's graph showing the approval on `production`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| The release was published but no `release` run started | `release.yml` wasn't on `main` yet when you published | Wait for the PR to merge, then `gh workflow run release.yml --ref main` (or delete and recreate the release: `gh release delete v1.0.0 --cleanup-tag -y`) |
| `Tag "v1.0.0" is not allowed to deploy to production` | The `v*` tag policy is missing | Step 3's second `deployment-branch-policies` line |
| `production` starts without waiting | The reviewer rule is missing | `gh api repos/$REPO/environments/production --jq .protection_rules`; redo Step 3 |
| `Branch "…" is not allowed to deploy to production due to environment protection rules` | You ran the release from a branch | That's the branch policy working: `--ref main` |
| `HTTP 422 … Can't approve your own deployment` | `prevent_self_review` is true | Re-run the `PUT …/environments/production` line with `production-env.json` (it sets `false`) |
| `gh secret set` doesn't prompt and sets an empty value | Your terminal isn't interactive (rare in WSL) | `gh secret set NAME --repo "$REPO" < file` with the value in a temporary file, then `rm` it |
| The `xargs … gh run delete` line asks for confirmation | Older `gh` versions confirm each deletion | Answer `y`, or update `gh` (lab 0403) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep the environments, variables and secrets: Mini Project 4 uses `production`. Close the release issues:

```bash
source ~/codekerdos/labs/0507/env.sh
gh issue list --repo "$REPO" --search "Released in:title" --json number --jq '.[].number' | xargs -n1 gh issue close --repo "$REPO"
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- **Secrets** are encrypted, write-only and masked; **variables** are plain settings. Neither belongs in a file in Git.
- **Environments** add their own secrets plus gates: required reviewers and deployment branch (and tag) policies.
- A **Release** (`gh release create vX.Y.Z --generate-notes`) is a tagged, documented version; `on: release` deploys exactly it.
- Set `GITHUB_TOKEN` to **read** by default; grant `permissions:` per job, only what it needs.
- Masking hides the exact value (and a few standard encodings). Reversed, split or partial secrets print in clear, and public
  repositories have public logs.
- Leaked? **Contain** (close the PR), **remove** (delete runs), **rotate** (revoke at the provider, set a new one).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- OIDC to AWS (`id-token: write` + an IAM role): no stored cloud keys at all
- Organization-level secrets and variables, and environment wait timers
- Secret scanning and push protection settings
- External secret stores (AWS Secrets Manager, Vault) in workflows

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Using secrets in GitHub Actions](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets) · [Store information in variables](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-variables)
- [Managing environments for deployment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments) · [Reviewing deployments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/review-deployments)
- [Controlling permissions for GITHUB_TOKEN](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/control-jobs-with-permissions) · [Security hardening for GitHub Actions](https://docs.github.com/en/actions/reference/security/secure-use)
- [gh secret set](https://cli.github.com/manual/gh_secret_set) · [gh variable set](https://cli.github.com/manual/gh_variable_set) · [REST: environments](https://docs.github.com/en/rest/deployments/environments)
- [About releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases) · [gh release create](https://cli.github.com/manual/gh_release_create) · [The `release` event](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#release)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 24 notes](notes-session-25.md) · [Session 24 quiz](quiz-session-25.md)
