# 0404 — Pull Requests, Issues, Reviews and Protected Branches

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 4 · Git & Source Control | 20 · GitHub Collaboration | ⭐ Core 60 min · 🚀 Stretch 10 min | 🟢 Free: rulesets are free on public repositories | Git, GitHub, GitHub CLI (`gh`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In a real team nobody pushes straight to `main`. Work starts as an **issue** (what and why), happens on a **branch**, and arrives as a
**pull request** (PR): a proposal to merge that branch, with the diff, a description, a discussion and **reviews**. A **ruleset**
on `main` makes this the only way in: no direct pushes, no force pushes, no deleting `main`, and no merging while review comments
are unresolved. When the PR says `Fixes #12`, merging it closes issue 12 automatically, so the trail from request to code is
complete.

| Idea | What it means | Today |
|---|---|---|
| **Issue** | A tracked piece of work: bug, feature, question; labels, assignee | `OB-4041: search ignores lowercase queries` |
| **Pull request** | "Please merge branch X into `main`": diff + description + review + checks | `fix/OB-4041-search-case` → `main` |
| **Review** | Comment, approve or request changes; inline comments on lines | a question on one line, then resolved |
| **Ruleset** | Rules GitHub enforces on matching branches | `protect-main`: PR required, no force push, no deletion |
| **PR template / CODEOWNERS** | A checklist every PR starts with / who reviews which files | `.github/` |
| **Squash merge** | The PR's commits become **one** commit on `main`, titled after the PR | `OB-4041: case-insensitive product search (#3)` |

> 💡 **Analogy:** an issue is a **work order**, a branch is the **workshop bench**, a PR is the **inspection request**, a review is
> the **inspector's notes**, and the ruleset is the **factory rule** that nothing leaves the workshop without inspection, not even
> the boss's own work.

![Pull request flow: an issue describes the work; a branch holds the change; a pull request proposes merging it into main; reviews and resolved conversations are required by the protect-main ruleset, which also blocks direct pushes, force pushes and deletion; a squash merge creates one commit on main and closes the issue](images/0404-pull-request-flow.svg)

### Your scenario

> 🎫 **Ticket OB-4040 · from Meera:** "From today, `main` is protected: every change goes through a PR, including mine. Set up
> the repository, file the two open problems as issues, and fix the search bug the proper way."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Configure a repository for PRs: squash merges only, branches deleted after merge
- Create labels and issues from the CLI, and link a PR to an issue with `Fixes #N`
- Protect `main` with a ruleset through the GitHub API
- Add a pull request template and a CODEOWNERS file
- Open, review, discuss, resolve and squash-merge pull requests with `gh`
- Recover when a ruleset rejects a direct push (`GH013`), without weakening the rules

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0403](0403-github-remotes-push-pull.md) | `gh auth status` says you're logged in; `github.com/<you>/ob-storefront` exists and is public |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0404
cat > ~/codekerdos/labs/0404/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0404 — Start here. Clones (or updates) your ob-storefront repository, writes env.sh and the ruleset JSON.
# Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0404"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
REPO="$GHUSER/ob-storefront"
gh repo view "$REPO" --json name >/dev/null 2>&1 || { echo "  ✖ $REPO not found on GitHub → lab 0403, Steps 0–4"; exit 1; }
if [ -d ob-storefront/.git ]; then
  git -C ob-storefront switch -q main && git -C ob-storefront pull -q --ff-only && ok "ob-storefront updated from GitHub"
else
  gh repo clone "$REPO" ob-storefront -- -q && ok "cloned $REPO into ~/codekerdos/labs/0404/ob-storefront"
fi
touch env.sh
grep -q '^export REPO=' env.sh || echo "export REPO=$REPO GHUSER=$GHUSER" >> env.sh
cat > ruleset-main.json <<'EOF'
{
  "name": "protect-main",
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
        "required_review_thread_resolution": true
      }
    }
  ],
  "bypass_actors": []
}
EOF
ok "env.sh, ruleset-main.json"
echo "READY — run: source ~/codekerdos/labs/0404/env.sh && cd ~/codekerdos/labs/0404/ob-storefront"
START_SH
mv ~/codekerdos/labs/0404/start-lab.sh.tmp ~/codekerdos/labs/0404/start-lab.sh && chmod +x ~/codekerdos/labs/0404/start-lab.sh && ~/codekerdos/labs/0404/start-lab.sh
```

</details>

```bash
source ~/codekerdos/labs/0404/env.sh && cd ~/codekerdos/labs/0404/ob-storefront
echo "$REPO"
git log --oneline -3
```

✅ **Checkpoint:** `READY`; `$REPO` is `<you>/ob-storefront`; the newest commit is `OB-4033: contact page` (or `OB-4035` if you did
0403's stretch).

---

### ⭐ Step 1 — Repository Settings for Pull Requests

```bash
source ~/codekerdos/labs/0404/env.sh && cd ~/codekerdos/labs/0404/ob-storefront
gh repo edit --enable-squash-merge --enable-merge-commit=false --enable-rebase-merge=false \
  --delete-branch-on-merge --squash-merge-commit-message pr-title
gh repo view --json squashMergeAllowed,mergeCommitAllowed,rebaseMergeAllowed,deleteBranchOnMerge
```

**🔍 Why these settings**

| Setting | Effect |
|---|---|
| Squash merge only | Each PR lands as **one** commit on `main`: a short, readable history (`git log` = list of PRs) |
| `--squash-merge-commit-message pr-title` | That commit is titled `<PR title> (#<number>)`, so the PR title **is** the commit message |
| `--delete-branch-on-merge` | Merged branches disappear from GitHub automatically (no 200 stale branches) |

✅ **Checkpoint:** `"deleteBranchOnMerge": true`, `"mergeCommitAllowed": false`, `"rebaseMergeAllowed": false`,
`"squashMergeAllowed": true`.

---

### ⭐ Step 2 — Labels and Issues

```bash
source ~/codekerdos/labs/0404/env.sh && cd ~/codekerdos/labs/0404/ob-storefront
gh label list
gh label create "priority: high" --color B60205 --description "Fix in this sprint"
BUG=$(gh issue create --title "OB-4041: search ignores lowercase queries" --label bug --label "priority: high" --assignee @me \
  --body 'Searching for "mug" returns nothing, "Mug" works. Customers type in lowercase. Expected: search is case-insensitive.' | grep -oE '[0-9]+$')
FEAT=$(gh issue create --title 'OB-4042: show "Only N left" for low stock' --label enhancement \
  --body 'Stock 1–5: the product line says "Only N left". Stock 0: "Sold out".' | grep -oE '[0-9]+$')
echo "export BUG=$BUG FEAT=$FEAT" >> ~/codekerdos/labs/0404/env.sh
gh issue list
```

**🔍 What happened**

| Piece | Meaning |
|---|---|
| `gh label list` | Every new repository has default labels: `bug`, `enhancement`, `documentation`, `good first issue`… |
| `gh issue create … --label … --assignee @me` | Files the issue; `gh` prints its URL, which ends in the issue **number** |
| `grep -oE '[0-9]+$'` | Keeps just that number, saved in `env.sh` as `BUG` and `FEAT` for later steps |

✅ **Checkpoint:** `gh issue list` shows two open issues, `#1 OB-4041 …` with `bug, priority: high` and `#2 OB-4042 …` with
`enhancement` (numbers can differ if you experimented; `env.sh` has yours).

---

### ⭐ Step 3 — Protect `main` with a Ruleset

```bash
source ~/codekerdos/labs/0404/env.sh
cat ~/codekerdos/labs/0404/ruleset-main.json
gh api -X POST "repos/$REPO/rulesets" --input ~/codekerdos/labs/0404/ruleset-main.json --jq '"\(.id) \(.name) \(.enforcement)"'
gh api "repos/$REPO/rules/branches/main" --jq '.[].type'
```

**🔍 The ruleset**

| Part | Meaning |
|---|---|
| `"include": ["~DEFAULT_BRANCH"]` | Applies to the default branch (`main`), even if it's renamed later |
| `deletion` | Nobody can delete `main` |
| `non_fast_forward` | Nobody can force-push to `main` (the 0403 disaster, now impossible) |
| `pull_request` | Changes only through a PR; `required_review_thread_resolution` = every review conversation must be **resolved** before merging |
| `required_approving_review_count: 0` | Alone, you can't approve your **own** PR, so 0 here. In Mini Project 3 (a team) it's `1` |
| `"bypass_actors": []` | No exceptions, not even you, the owner |

👀 On GitHub: **Settings → Rules → Rulesets → protect-main**. Every rule above appears as a checkbox.

✅ **Checkpoint:** `<id> protect-main active`, then `deletion`, `non_fast_forward`, `pull_request`.

---

### ⭐ Step 4 — Your First Pull Request: the PR Template

Even this setup change goes through a PR now:

```bash
source ~/codekerdos/labs/0404/env.sh && cd ~/codekerdos/labs/0404/ob-storefront
git switch -c chore/OB-4043-pr-template
mkdir -p .github
cat > .github/pull_request_template.md <<'EOF'
## What and why

<!-- One or two sentences. Link the issue: Fixes #123 -->

## How I tested it

- [ ] `./test.sh` passes
- [ ] New or changed behaviour has a test

## Checklist

- [ ] Small and focused: one ticket
- [ ] No secrets, keys or personal data in the diff
- [ ] README updated if behaviour changed
EOF
printf '# The storefront owner reviews every file\n* @%s\n' "$GHUSER" > .github/CODEOWNERS
git add .github
git commit -m "OB-4043: pull request template and CODEOWNERS"
git push -u origin HEAD
gh pr create --title "OB-4043: pull request template and CODEOWNERS" \
  --body "Adds the PR checklist every PR starts with, and makes the storefront owner the default reviewer."
gh pr view --json number,title,state,headRefName,baseRefName
gh pr merge --squash --delete-branch
git switch main && git pull --ff-only
git log --oneline -2
```

**🔍 The PR commands**

| Command | What it does |
|---|---|
| `git push -u origin HEAD` | Push the current branch to GitHub and track it |
| `gh pr create --title … --body …` | Open a PR from this branch into the default branch |
| `gh pr view --json …` | The PR's state (`OPEN`, `MERGED`), branches, number |
| `gh pr merge --squash --delete-branch` | Squash-merge it on GitHub, delete the branch on GitHub **and** locally |
| `.github/CODEOWNERS` | `* @you`: GitHub requests your review on every PR (it skips the PR's own author) |

✅ **Checkpoint:** the PR is created (`https://github.com/<you>/ob-storefront/pull/3`), `"state": "OPEN"`, then `✓ Squashed and merged
pull request …`; the newest commit on `main` is `OB-4043: pull request template and CODEOWNERS (#3)`.

---

### ⭐ Step 5 — Fix the Bug Through a PR That Closes the Issue

```bash
source ~/codekerdos/labs/0404/env.sh && cd ~/codekerdos/labs/0404/ob-storefront
git switch -c fix/OB-4041-search-case
sed -i 's/^    return \[p for p in PRODUCTS if query in p\["name"\]\]$/    q = query.strip().lower()\n    return [p for p in PRODUCTS if q in p["name"].lower()]/' src/catalog.py
cat >> tests/test_catalog.py <<'EOF'

    def test_search_ignores_case(self):
        self.assertEqual([p["sku"] for p in catalog.search("mug")], ["OB-1002"])
EOF
git diff
./test.sh
git add -A
git commit -m "OB-4041: case-insensitive product search"
git push -u origin HEAD
```

Write the PR description following the template, with the magic words that link the issue:

```bash
source ~/codekerdos/labs/0404/env.sh
cat > ~/codekerdos/labs/0404/pr-body.md <<EOF
## What and why

Search compared product names case-sensitively, so "mug" found nothing. The query and the names are now lower-cased.

Fixes #$BUG

## How I tested it

- [x] ./test.sh passes
- [x] New test: test_search_ignores_case

## Checklist

- [x] Small and focused: one ticket
- [x] No secrets, keys or personal data in the diff
EOF
cd ~/codekerdos/labs/0404/ob-storefront
gh pr create --title "OB-4041: case-insensitive product search" --body-file ~/codekerdos/labs/0404/pr-body.md
PR=$(gh pr view --json number --jq .number) && echo "export PR=$PR" >> ~/codekerdos/labs/0404/env.sh
gh pr view --json number,title,closingIssuesReferences --jq '"#\(.number) \(.title) → closes \([.closingIssuesReferences[].number])"'
```

**🔍 Linking keywords:** `Fixes #N`, `Closes #N` or `Resolves #N` in a PR description (or commit message) links the issue; when the PR
is merged into the default branch, GitHub closes the issue and shows the PR on it.

✅ **Checkpoint:** `./test.sh` runs 7 tests, `OK`; the last line is `#4 OB-4041: case-insensitive product search → closes [1]` (your
numbers may differ; the issue number must be `$BUG`).

---

### ⭐ Step 6 — Review, Discuss, Resolve, Merge

Read the change the way a reviewer does, and leave a review:

```bash
source ~/codekerdos/labs/0404/env.sh && cd ~/codekerdos/labs/0404/ob-storefront
gh pr diff "$PR"
gh pr review "$PR" --comment --body "Logic and test look right. One question inline."
```

👀 Now an **inline** comment, on GitHub: open the PR → **Files changed** → hover over the line `q = query.strip().lower()` → click
the blue **+** → write *"Should we also ignore extra spaces inside the query, like 'mug  7'?"* → **Add single comment**.

Try to merge:

```bash
source ~/codekerdos/labs/0404/env.sh && cd ~/codekerdos/labs/0404/ob-storefront
gh pr merge "$PR" --squash --delete-branch
```

It's **refused**: the ruleset requires every conversation to be resolved. 👀 On the PR's **Conversation** tab, reply to your own
comment (*"Out of scope for this bug: new ticket if customers need it."*) and click **Resolve conversation**. Then:

```bash
source ~/codekerdos/labs/0404/env.sh && cd ~/codekerdos/labs/0404/ob-storefront
gh pr merge "$PR" --squash --delete-branch
git switch main && git pull --ff-only
gh issue view "$BUG" --json state,closedByPullRequestsReferences --jq '"\(.state), closed by PR \([.closedByPullRequestsReferences[].number])"'
git log --oneline -3
```

**🔍 Review types**

| `gh pr review …` | Meaning | On your own PR? |
|---|---|---|
| `--comment` | Feedback, no verdict | ✅ |
| `--approve` | "Ready to merge"; counts towards required approvals | ❌ GitHub refuses |
| `--request-changes` | "Not yet"; blocks merging until the reviewer approves or the review is dismissed | ❌ GitHub refuses |

✅ **Checkpoint:** the first merge attempt fails with a message that the merge is **blocked** by the base branch policy; after resolving,
`✓ Squashed and merged`; the issue is `CLOSED, closed by PR [4]`; `main` ends with `OB-4041: case-insensitive product search (#4)`.

---

### 🚀 Step 7 — Branch From the Issue, Draft PR  ·  *stretch*

```bash
source ~/codekerdos/labs/0404/env.sh && cd ~/codekerdos/labs/0404/ob-storefront
gh issue develop "$FEAT" --name feat/OB-4042-low-stock --checkout
cat >> src/catalog.py <<'EOF'


def stock_label(product):
    """'Sold out', 'Only N left' (1–5), or '' when there's plenty."""
    stock = product["stock"]
    if stock == 0:
        return "Sold out"
    if stock <= 5:
        return f"Only {stock} left"
    return ""
EOF
cat >> tests/test_catalog.py <<'EOF'

    def test_stock_label(self):
        labels = [catalog.stock_label(p) for p in catalog.PRODUCTS]
        self.assertEqual(labels, ["", "Only 3 left", "Sold out", ""])
EOF
./test.sh
git commit -am "OB-4042: low-stock labels"
git push -u origin HEAD
gh pr create --draft --title 'OB-4042: show "Only N left" for low stock' --body "Closes #$FEAT"
gh pr ready
gh pr merge --squash --delete-branch
git switch main && git pull --ff-only
gh issue view "$FEAT" --json state --jq .state
```

**🔍** `gh issue develop` creates the branch **on GitHub, linked to the issue** (it appears under the issue's *Development* section).
A **draft** PR can't be merged until `gh pr ready`: open drafts early to show work in progress and get feedback.

✅ **Checkpoint:** 8 tests `OK`; `gh issue view` prints `CLOSED`.

---

## 🧪 Fix-it: "Just Push It, It's One Line"  ·  ~10 min

> 🎫 **Incident OB-4044 · from Meera:** "Marketing wants *Since 2019* next to the shop name, right now. It's one line: commit it on
> `main` and push, skip the PR this once."

```bash
source ~/codekerdos/labs/0404/env.sh && cd ~/codekerdos/labs/0404/ob-storefront
git switch main && git pull --ff-only
sed -i 's|<h1>Orbit Bazaar</h1>|<h1>Orbit Bazaar · Since 2019</h1>|' site/index.html
git commit -am "OB-4044: brand line in the header"
git push
```

1. Read the error. Which rule refused the push? Would `git push --force` help?
2. Should you (the repository owner) switch the ruleset off "just this once"?
3. Get the change into `main` the right way, and make your local `main` match GitHub again.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. `remote: error: GH013: Repository rule violations found for refs/heads/main.` · `- Changes must be made through a pull request.`
   The **pull_request** rule of `protect-main` refused it. `--force` would also be refused (`non_fast_forward`) and isn't the
   problem anyway: the push isn't behind, it's **unreviewed**.
2. No. The rule exists for exactly these "urgent, it's one line" moments, when mistakes happen most, and switching it off leaves
   no trace in the PR history. A one-line PR takes a minute.
3. Your commit is fine; it's just on the wrong branch. Put a branch on it, move `main` back to GitHub's version, and send the branch
   through a PR:

```bash
source ~/codekerdos/labs/0404/env.sh && cd ~/codekerdos/labs/0404/ob-storefront
git switch -c fix/OB-4044-header
git branch -f main origin/main
git push -u origin HEAD
gh pr create --fill
gh pr merge --squash --delete-branch
git switch main && git pull --ff-only
git status -sb
git log --oneline -3
```

   `git branch -f main origin/main` moves your local `main` label back to GitHub's `main` (the commit stays safe on
   `fix/OB-4044-header`). `gh pr create --fill` uses the commit message as title and body. Afterwards `## main...origin/main` with no
   *ahead*, and `main` ends with `OB-4044: brand line in the header (#5)` (your number may differ).

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0404/incident.md <<'EOF'
Symptom: <what git push said>
Cause:   <which rule, and why it exists>
Fix:     <the commands, and the proof>
EOF
nano ~/codekerdos/labs/0404/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0404/incident.md <<'EOF'
Symptom: git push of OB-4044 to main was refused: "GH013: Repository rule violations found for refs/heads/main - Changes must be made through a pull request"
Cause:   the protect-main ruleset requires a pull request for every change to main, with no bypass, so a direct push is rejected even from the owner
Fix:     moved the commit to fix/OB-4044-header (git switch -c, git branch -f main origin/main), pushed it, gh pr create --fill, squash-merged; main ends with "OB-4044 … (#5)" and matches origin
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0404/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- `main` is protected everywhere: PR required, at least **one or two approvals** from someone other than the author, CODEOWNERS for
  sensitive paths (`/infra/` → the platform team), and **required status checks** (CI must be green: Phase 5).
- PRs are small (under ~400 changed lines) and reviewed within hours; big PRs get superficial reviews.
- Every PR links an issue or ticket; squash commits titled after the PR make `git log` read like a changelog.
- Emergencies use the same flow, faster: a `hotfix/` branch and an urgent review, never a bypass (lab 0405).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0404
cat > ~/codekerdos/labs/0404/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0404 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0404/verify-result.txt for submission.
# Read-only: it reads your Git repositories and your GitHub account through the GitHub API; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0404; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
R="$DIR/ob-storefront"; REPO="$GHUSER/ob-storefront"
ISS=$(g "repos/$REPO/issues?state=all&per_page=100" --jq '.[] | select(.pull_request | not) | [.number, .state, .title, ([.labels[].name] | join(","))] | @tsv')
PRS=$(g "repos/$REPO/pulls?state=closed&per_page=100" --jq '.[] | select(.merged_at != null) | [.number, .head.ref, .title] | @tsv')
issue() { printf '%s\n' "$ISS" | awk -F'\t' -v t="$1" 'index($3, t) == 1'; }        # issue <title prefix> → its TSV line
pr()    { printf '%s\n' "$PRS" | awk -F'\t' -v t="$1" 'index($3, t) == 1' | head -1; }
c_settings() { [ "$(g "repos/$REPO" --jq '[.allow_squash_merge, .allow_merge_commit, .allow_rebase_merge, .delete_branch_on_merge] | map(tostring) | join(" ")')" = "true false false true" ]; }
c_issues()   { issue OB-4041 | grep -q 'bug' && issue OB-4041 | grep -q 'priority: high' && issue OB-4042 | grep -q enhancement; }
c_ruleset()  { local t; t=$(g "repos/$REPO/rules/branches/main" --jq '[.[].type] | unique | join(" ")')
               [[ " $t " == *" deletion "* && " $t " == *" non_fast_forward "* && " $t " == *" pull_request "* ]]; }
c_template() { raw "$REPO" .github/pull_request_template.md | grep -q 'How I tested it' && raw "$REPO" .github/CODEOWNERS | grep -qi "@$GHUSER"; }
c_bugpr()    { local n b; n=$(issue OB-4041 | cut -f1); b=$(pr OB-4041 | cut -f1)
               [ -n "$n" ] && [ -n "$b" ] && [ "$(issue OB-4041 | cut -f2)" = closed ] \
               && g "repos/$REPO/pulls/$b" --jq .body | grep -qiE "(fix(es|ed)?|close[sd]?|resolve[sd]?) #$n([^0-9]|$)"; }
c_review()   { local b; b=$(pr OB-4041 | cut -f1); [ -n "$b" ] && [ "$(g "repos/$REPO/pulls/$b/reviews" --jq length)" -ge 1 ] \
               && [ "$(g "repos/$REPO/pulls/$b/comments" --jq length)" -ge 1 ]; }
c_fix()      { raw "$REPO" src/catalog.py | grep -q '\.lower()' && raw "$REPO" tests/test_catalog.py | grep -q test_search_ignores_case; }
c_hotfix()   { pr OB-4044 | cut -f2 | grep -qE '^(fix|hotfix)/' && raw "$REPO" site/index.html | grep -q 'Since 2019' \
               && g "repos/$REPO/commits?per_page=20" --jq '.[].commit.message | split("\n")[0]' | grep -qE '^OB-4044: .*\(#[0-9]+\)$'; }
c_sync()     { local l; l=$(git -C "$R" rev-parse main 2>/dev/null) && [ -n "$l" ] && [ "$l" = "$(g "repos/$REPO/commits/main" --jq .sha)" ]; }
c_incident() { incident "$DIR/incident.md"; }
c_develop()  { [ "$(issue OB-4042 | cut -f2)" = closed ] && pr OB-4042 | cut -f2 | grep -qx 'feat/OB-4042-low-stock'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Squash merges only, branches deleted on merge"    "Step 1: gh repo edit" c_settings
check 10 core    "Issues OB-4041 (bug, priority) and OB-4042"       "Step 2: gh issue create --label" c_issues
check 15 core    "Ruleset on main: PR, no force push, no delete"    "Step 3: gh api -X POST …/rulesets" c_ruleset
check 10 core    "PR template and CODEOWNERS on main"               "Step 4" c_template
check 15 core    "OB-4041 PR merged and closed the issue"           "Steps 5–6: Fixes #<BUG> in the PR body" c_bugpr
check 5  core    "OB-4041 PR has a review and an inline comment"    "Step 6" c_review
check 5  core    "Case-insensitive search + test on main"           "Step 5" c_fix
check 10 core    "OB-4044 arrived through a PR"                     "Fix-it: branch, PR, squash merge" c_hotfix
check 5  core    "Local main = GitHub main"                         "Fix-it: git branch -f main origin/main; git pull" c_sync
check 15 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 5  stretch "OB-4042 closed by a PR from feat/OB-4042-low-stock" "Step 7" c_develop
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0404/verify.sh.tmp ~/codekerdos/labs/0404/verify.sh && chmod +x ~/codekerdos/labs/0404/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0404/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0404/verify.sh
```

| Check | Points |
|---|---|
| Settings, issues, ruleset, template | 45 |
| The bug-fix PR: link, review, code | 25 |
| The Fix-it PR and a clean local `main` | 15 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0404/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0404`
3. The URL of your OB-4041 pull request

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `could not add label: 'priority: high' not found` | Step 2's `gh label create` failed or was skipped | Run `gh label create …` again (add `--force` if it says it exists) |
| `$BUG` or `$PR` is empty | New terminal, or the capture line failed | `source ~/codekerdos/labs/0404/env.sh`; if still empty: `gh issue list` / `gh pr list` and `export BUG=<number>` |
| `HTTP 422: Validation Failed` on the ruleset | A ruleset named `protect-main` already exists | Fine: `gh api "repos/$REPO/rulesets" --jq '.[].name'` shows it |
| `HTTP 403 … Upgrade to GitHub Pro or make this repository public` | The repository is private | `gh repo edit --visibility public --accept-visibility-change-consequences` |
| `GraphQL: Can not approve your own pull request` | Approving your own PR | Use `--comment`; approvals come from teammates (Mini Project 3) |
| `gh pr merge` still refused after resolving | Another conversation is open, or GitHub hasn't refreshed | Check the PR's Conversation tab; wait a few seconds and retry |
| `fatal: Not possible to fast-forward` on `git pull --ff-only` | Your local `main` has a commit GitHub doesn't | Exactly the Fix-it: `git switch -c <branch>` then `git branch -f main origin/main` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep the repository and its ruleset: labs 0405 and 0406 use them. Close stray PRs you opened while experimenting:

```bash
source ~/codekerdos/labs/0404/env.sh
gh pr list --state open
```

`gh pr close <number> --delete-branch` closes one you don't need.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Work flows **issue → branch → PR → review → merge**; `Fixes #N` closes the issue on merge.
- A **ruleset** on `main` (PR required, no force push, no deletion, resolved conversations) applies to everyone, owner included.
- `.github/pull_request_template.md` gives every PR a checklist; `.github/CODEOWNERS` assigns reviewers automatically.
- Squash merges make one commit per PR, titled after the PR: write good PR titles.
- Rejected by a rule? Don't bypass it: move the commit to a branch and open a PR.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Required status checks (CI) and auto-merge (Phase 5 and lab 0406's stretch)
- GitHub Projects boards, milestones and issue forms (lab 0406 builds an issue form)
- Suggested changes in reviews and multi-reviewer workflows (Mini Project 3)
- Merge queues for busy repositories

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) · [About pull request reviews](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews)
- [Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue) · [About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)
- [REST API: repository rulesets](https://docs.github.com/en/rest/repos/rules) · [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
- [gh pr create](https://cli.github.com/manual/gh_pr_create) · [gh pr merge](https://cli.github.com/manual/gh_pr_merge) · [gh issue develop](https://cli.github.com/manual/gh_issue_develop)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 20 notes](notes-session-20.md) · then Session 21: [0405 — Branching Strategies](../session-21-branching-strategies-ai/0405-branching-strategies.md)
