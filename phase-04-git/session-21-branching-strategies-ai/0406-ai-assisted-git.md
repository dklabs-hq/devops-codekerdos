# 0406 — AI Insight: AI-Assisted Commit Messages, PR Reviews and YAML

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 4 · Git & Source Control | 21 · Branching Strategies & AI Insight | ⭐ Core 65 min · 🚀 Stretch 10 min | 🟢 Free: GitHub Actions minutes are free on public repositories; Copilot Free or any AI tool your organisation approves (optional: sample AI answers are provided) | Git, GitHub, `gh`, Python 3 + PyYAML, an AI assistant (optional) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

AI assistants are now part of everyday Git work: they draft **commit messages** from a diff, **review pull requests**, and generate
**YAML** (GitHub Actions workflows, issue forms, Kubernetes manifests). Used well, they save time and catch real bugs. Used blindly,
they write confident messages about tests that don't exist, invent problems, miss the real ones, produce YAML that is valid but
wrong, and receive secrets that should never have left your laptop.

This lab builds the habits that make AI safe to use in a team: **guard what goes in, verify what comes out, and let tools enforce the
rules.**

| Use | AI is good at | AI gets wrong | Your guardrail today |
|---|---|---|---|
| Commit messages | Summarising a diff quickly | Inventing tests or features; wrong type (`feat` vs `refactor`) | `git diff --staged --stat` check + a `commit-msg` hook |
| PR review | Spotting boundary bugs, missing tests, risky patterns | Hallucinated problems; missing business context | Prove each point with a command; add the human question |
| YAML | Producing a plausible skeleton in seconds | Old action versions, wrong keys, numbers that YAML silently changes | A validator script + GitHub running the workflow |
| All of them | | **Secrets in the input** | `ai-diff.sh` refuses to print a diff that looks like it holds a key |

> 💡 **Analogy:** the AI is a **fast, eager intern**: brilliant drafts, never tired, but sometimes makes things up with a straight face.
> You give the intern only papers that may leave the building, and you sign nothing you haven't read.

![AI in the Git workflow: a staged diff passes through ai-diff.sh, which refuses secrets, into an AI tool; the AI drafts a commit message, a review or YAML; a human verifies each claim with commands, a commit-msg hook enforces Conventional Commits, a validator checks YAML, and GitHub Actions runs the workflow before anything is merged](images/0406-ai-guardrails.svg)

### Your scenario

> 🎫 **Ticket OB-4060 · from Meera:** "The team uses AI now, and we've already had an AI commit message that lied, an AI review that
> made us chase a non-bug, and an AI-generated issue form that silently didn't work. Set up the guardrails, then use AI on three real
> tasks the safe way."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Write and enforce **Conventional Commits** with a `commit-msg` hook
- Check a diff for secrets **before** it goes to any AI tool
- Use AI to draft a commit message, then correct it against the actual diff
- Use AI to review a pull request, verify every point with commands, and post a human-checked review
- Generate a GitHub Actions workflow with AI, find what YAML silently changed, validate it, and watch it run
- Diagnose an AI-generated issue form that GitHub ignores

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0404](../session-20-github-collaboration/0404-pull-requests-issues-reviews.md) | `ob-storefront` with the `protect-main` ruleset and squash merges |
| PyYAML | `python3 -c 'import yaml; print(yaml.__version__)'`; if missing: `sudo apt install -y python3-yaml` |
| An AI assistant (optional) | **GitHub Copilot Free** in VS Code (commit messages, *Review selection*), or a chat AI your organisation approves. No AI? Every step has a sample AI answer |
| The rules | [AI guidelines](../../ai-guidelines.md): never paste secrets, `.env` files, credentials or customer data into AI tools |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0406
cat > ~/codekerdos/labs/0406/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0406 — Start here. Clones (or updates) ob-storefront, pushes Asha's bulk-discount branch for review, and writes env.sh
# and the Fix-it replay script. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0406"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
python3 -c 'import yaml' 2>/dev/null || { echo "  ✖ PyYAML missing → sudo apt install -y python3-yaml"; exit 1; }
REPO="$GHUSER/ob-storefront"
gh repo view "$REPO" --json name >/dev/null 2>&1 || { echo "  ✖ $REPO not found on GitHub → labs 0403 and 0404"; exit 1; }
if [ -d ob-storefront/.git ]; then
  git -C ob-storefront switch -q main && git -C ob-storefront pull -q --ff-only && ok "ob-storefront updated from GitHub"
else
  gh repo clone "$REPO" ob-storefront -- -q && ok "cloned $REPO"
fi
touch env.sh; grep -q '^export REPO=' env.sh || echo "export REPO=$REPO GHUSER=$GHUSER" >> env.sh
asha() { GIT_AUTHOR_NAME="Asha Verma" GIT_AUTHOR_EMAIL="asha@orbitbazaar.example" \
         GIT_COMMITTER_NAME="Asha Verma" GIT_COMMITTER_EMAIL="asha@orbitbazaar.example" git -c commit.gpgsign=false "$@"; }
if git -C ob-storefront ls-remote --exit-code --heads origin feature/OB-4063-bulk-discount >/dev/null 2>&1 \
   || git -C ob-storefront log --format=%s origin/main | grep -q '^feat(cart): bulk discount'; then
  ok "Asha's branch feature/OB-4063-bulk-discount is already on GitHub (or merged)"
else
  T=$(mktemp -d); git clone -q "$(git -C ob-storefront remote get-url origin)" "$T/asha"; cd "$T/asha"
  git switch -q -c feature/OB-4063-bulk-discount
  cat >> src/cart.py <<'EOF'


BULK_DISCOUNT_PERCENT = 10
BULK_MIN_ITEMS = 5   # "5 or more items" (OB-4063)


def bulk_discount(items):
    """10% off the subtotal for 5 or more items, in whole rupees."""
    count = sum(qty for _, qty in items)
    if count > BULK_MIN_ITEMS:
        return subtotal(items) * BULK_DISCOUNT_PERCENT // 100
    return 0


def total_with_discount(items):
    amount = subtotal(items) - bulk_discount(items)
    return amount + delivery(amount)
EOF
  cat > src/payments_config.py <<'EOF'
"""Payment gateway settings."""

GATEWAY_URL = "https://pay.orbitbazaar.example/v2"
OB_PAYMENTS_KEY = "obpk_live_FAKE_7d1e0c9a4b2f4e8a9c3d"   # TODO move to env (FAKE key for lab 0406)
EOF
  cat >> tests/test_cart.py <<'EOF'

    def test_bulk_discount_six_items(self):
        self.assertEqual(cart.bulk_discount([(100, 6)]), 60)
EOF
  git add -A && asha commit -q -m "bulk discount + payments config"
  git push -q -u origin feature/OB-4063-bulk-discount
  cd "$W"; rm -rf "$T"
  ok "Asha pushed feature/OB-4063-bulk-discount (not reviewed yet)"
fi
cat > fixit.sh <<'EOF'
#!/usr/bin/env bash
# Lab 0406 Fix-it: replays incident OB-4065 (a teammate merges an AI-generated issue form without checking it).
set -euo pipefail
source "$HOME/codekerdos/labs/0406/env.sh"
cd "$HOME/codekerdos/labs/0406/ob-storefront"
git fetch -q origin
if git cat-file -e origin/main:.github/ISSUE_TEMPLATE/bug_report.yml 2>/dev/null; then echo "✖ A bug report form is already on main: nothing to replay"; exit 1; fi
T=$(mktemp -d); git clone -q "$(git remote get-url origin)" "$T/ravi"; cd "$T/ravi"
git switch -q -c docs/OB-4065-bug-form
mkdir -p .github/ISSUE_TEMPLATE
cat > .github/ISSUE_TEMPLATE/bug_report.yml <<'YML'
name: Bug report
description: Something on the storefront is broken
labels: [bug]
body:
  - type: markdown
    attributes:
      value: Thanks for reporting! Please fill in every field.
  - type: textbox
    id: what-happened
    attributes:
      label: What happened?
      required: true
  - type: input
    id: page
    attributes:
      label: Page URL
  - type: dropdown
    id: browser
    attributes:
      label: Browser
      options: [Chrome, Firefox, Safari, Edge]
YML
git add -A
GIT_AUTHOR_NAME="Ravi Kumar" GIT_AUTHOR_EMAIL="ravi@orbitbazaar.example" GIT_COMMITTER_NAME="Ravi Kumar" \
  GIT_COMMITTER_EMAIL="ravi@orbitbazaar.example" git -c commit.gpgsign=false commit -q -m "docs(github): bug report issue form"
git push -q -u origin docs/OB-4065-bug-form
gh pr create -R "$REPO" --head docs/OB-4065-bug-form --title "docs(github): bug report issue form" \
  --body "Generated with AI, looks fine. Refs: OB-4065" >/dev/null
sleep 5; gh pr checks -R "$REPO" docs/OB-4065-bug-form --watch >/dev/null 2>&1 || true   # waits for the test check, if there is one
gh pr merge -R "$REPO" docs/OB-4065-bug-form --squash --delete-branch >/dev/null
cd "$HOME/codekerdos/labs/0406/ob-storefront"; rm -rf "$T"
git switch -q main && git pull -q --ff-only
git log --oneline -2
echo "Incident replayed: Ravi's AI-generated bug report form is on main."
EOF
chmod +x fixit.sh
ok "env.sh, fixit.sh"
echo "READY — run: source ~/codekerdos/labs/0406/env.sh && cd ~/codekerdos/labs/0406/ob-storefront"
START_SH
mv ~/codekerdos/labs/0406/start-lab.sh.tmp ~/codekerdos/labs/0406/start-lab.sh && chmod +x ~/codekerdos/labs/0406/start-lab.sh && ~/codekerdos/labs/0406/start-lab.sh
```

</details>

```bash
source ~/codekerdos/labs/0406/env.sh && cd ~/codekerdos/labs/0406/ob-storefront
git ls-remote --heads origin
```

✅ **Checkpoint:** `READY`; `git ls-remote` lists `refs/heads/main` and `refs/heads/feature/OB-4063-bulk-discount`.

---

### ⭐ Step 1 — The Team Rule: Conventional Commits, Enforced by a Hook

From today Orbit Bazaar writes commit messages (and PR titles, which become squash-commit messages) as **Conventional Commits**:

```text
type(scope): summary in the imperative, at most 72 characters

Optional body: what changed and why, as short lines or bullets.

Refs: OB-4062
```

| Type | For |
|---|---|
| `feat` | A new feature for users |
| `fix` | A bug fix |
| `refactor` | Code change with **no** behaviour change |
| `docs` · `test` · `ci` · `build` · `chore` · `perf` · `style` · `revert` | Documentation · tests only · CI config · build/dependencies · housekeeping · performance · formatting · reverting |

A `commit-msg` hook checks every message before the commit is created:

```bash
cat > ~/codekerdos/labs/0406/commit-msg <<'EOF'
#!/usr/bin/env bash
# commit-msg hook: the first line must follow Conventional Commits.
first=$(head -n1 "$1")
case "$first" in "Merge "*|"Revert "*|"fixup! "*|"squash! "*) exit 0 ;; esac
if printf '%s' "$first" | grep -qE '^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\([a-z0-9-]+\))?!?: [^ ].{0,70}$'; then
  exit 0
fi
echo "✖ Commit message must look like:  type(scope): summary   (first line at most 72 characters)" >&2
echo "  types: feat fix docs style refactor perf test build ci chore revert" >&2
echo "  got:   $first" >&2
exit 1
EOF
chmod +x ~/codekerdos/labs/0406/commit-msg
cp ~/codekerdos/labs/0406/commit-msg ~/codekerdos/labs/0406/ob-storefront/.git/hooks/commit-msg
echo "fixed stuff" > /tmp/msg1.txt
echo "fix(cart): handle an empty cart" > /tmp/msg2.txt
~/codekerdos/labs/0406/commit-msg /tmp/msg1.txt; echo "exit $?"
~/codekerdos/labs/0406/commit-msg /tmp/msg2.txt; echo "exit $?"
```

**🔍 Why a hook, not a reminder:** people forget, and AI tools happily produce `Update cart.py`. The hook refuses the commit, so the rule
holds without anyone policing it. (Hooks aren't shared by `git clone`; teams also check PR titles in CI, Phase 5.)

✅ **Checkpoint:** the first test prints the `✖ Commit message must look like…` lines and `exit 1`; the second prints only `exit 0`.

---

### ⭐ Step 2 — Guard What Goes In: `ai-diff.sh`

Before any diff goes to an AI tool, check it for secrets. This script prints the diff only if it looks clean:

<details>
<summary>👉 <b>Click to view</b> — create <code>ai-diff.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > ~/codekerdos/labs/0406/ai-diff.sh.tmp <<'AI_DIFF'
#!/usr/bin/env bash
# ai-diff.sh — prints a diff that is safe to paste into an AI tool, or REFUSES if an added line looks like a secret.
# Usage:  ai-diff.sh              the staged changes (git diff --staged)
#         ai-diff.sh <file.diff>  a saved diff, e.g. from: gh pr diff <n> > pr.diff
set -euo pipefail
if [ $# -gt 0 ]; then DIFF=$(cat "$1"); else DIFF=$(git diff --staged); fi
[ -n "$DIFF" ] || { echo "✖ Nothing to send: stage your changes first (git add)" >&2; exit 1; }
PATTERNS='AKIA[0-9A-Z]{16}|-----BEGIN [A-Z ]*PRIVATE KEY-----|gh[pousr]_[A-Za-z0-9]{20,}|github_pat_[A-Za-z0-9_]{20,}|obpk_(live|test)_|(password|passwd|secret|token|api[_-]?key)[[:space:]]*[:=][[:space:]]*["'"'"'][^"'"'"' ]{8,}'
HITS=$(printf '%s\n' "$DIFF" | grep -n '^+' | grep -iE "$PATTERNS" || true)
if [ -n "$HITS" ]; then
  echo "✖ REFUSED: these added lines look like secrets:" >&2
  printf '%s\n' "$HITS" | cut -c1-110 >&2
  echo "  Remove them (and rotate any real key) before asking an AI tool." >&2
  exit 2
fi
printf '%s\n' "$DIFF"
echo "── $(printf '%s\n' "$DIFF" | wc -l | tr -d ' ') lines · no secrets found · paste only into an AI tool your organisation approves ──" >&2
AI_DIFF
mv ~/codekerdos/labs/0406/ai-diff.sh.tmp ~/codekerdos/labs/0406/ai-diff.sh && chmod +x ~/codekerdos/labs/0406/ai-diff.sh
echo "✔ ai-diff.sh created"
```

</details>

**🔍 What it checks:** only **added** lines (`+`) of the diff, for AWS access keys (`AKIA…`), private keys, GitHub tokens (`ghp_`,
`github_pat_`), Orbit Bazaar payment keys (`obpk_live_`), and `password = "…"`-style assignments. It's a seatbelt, not a guarantee:
GitHub's secret scanning (on by default for public repositories) is the second line of defence.

✅ **Checkpoint:** `✔ ai-diff.sh created`.

---

### ⭐ Step 3 — AI Commit Message, Human-Checked

Ravi prepared a small refactor (OB-4062). Apply it on a branch:

```bash
source ~/codekerdos/labs/0406/env.sh && cd ~/codekerdos/labs/0406/ob-storefront
git switch -c refactor/OB-4062-free-delivery-helper
python3 - <<'PY'
import pathlib
p = pathlib.Path("src/cart.py")
old = '''def delivery(amount):
    """Delivery fee for an order of this amount."""
    if amount >= FREE_DELIVERY_FROM:
        return 0
    return DELIVERY_FEE
'''
new = '''def is_free_delivery(amount):
    """True when an order of this amount ships free."""
    return amount >= FREE_DELIVERY_FROM


def delivery(amount):
    """Delivery fee for an order of this amount."""
    return 0 if is_free_delivery(amount) else DELIVERY_FEE
'''
s = p.read_text()
assert old in s, "delivery() isn't in its original form: ask your trainer"
p.write_text(s.replace(old, new))
PY
cat >> README.md <<'EOF'

## Delivery rules

- Orders of `FREE_DELIVERY_FROM` rupees or more ship free (`is_free_delivery()`).
- Smaller orders pay `DELIVERY_FEE`.
EOF
./test.sh
git add -A
~/codekerdos/labs/0406/ai-diff.sh > ~/codekerdos/labs/0406/staged.diff
```

Now ask an AI for the message. **Option A, VS Code + Copilot Free:** run `code .` in the repository, open **Source Control**, and click
the ✨ **Generate commit message** button in the message box. **Option B, a chat AI:** paste this prompt, then the contents of
`~/codekerdos/labs/0406/staged.diff`:

```text
Write a Git commit message for this diff in the Conventional Commits format.
Rules: first line "type(scope): summary", at most 72 characters, imperative mood;
then a blank line and 1–3 short bullets saying what changed and why;
last line "Refs: OB-4062". Describe only what is in the diff. Do not invent tests, tickets or features.
```

<details>
<summary>🤖 <b>Click to view</b> — sample AI answer (use it if you have no AI access, or compare it with yours)</summary>

```text
feat(cart): improve delivery calculation and add tests

- Add is_free_delivery() helper to simplify delivery()
- Add unit tests for the free-delivery threshold
- Document the delivery rules in the README

Refs: OB-4062
```

</details>

**Check every claim against the diff.** Two commands answer most questions:

```bash
cd ~/codekerdos/labs/0406/ob-storefront
git diff --staged --stat
./test.sh
```

<details>
<summary>✅ <b>Click to view</b> — answer: what's wrong with the AI message, and the corrected commit</summary>

| AI claim | Check | Verdict |
|---|---|---|
| `feat` | Behaviour didn't change (same tests, same results; no new capability for users) | ✖ It's a **`refactor`** |
| "add tests" | `--stat` lists only `README.md` and `src/cart.py`: no file under `tests/` | ✖ **Invented**: the AI described what such changes *usually* include |
| `is_free_delivery()` helper, README section | Both in the diff | ✔ |

Commit with the corrected message (`-F -` reads the message from the lines that follow):

```bash
cd ~/codekerdos/labs/0406/ob-storefront
git commit -F - <<'EOF'
refactor(cart): extract an is_free_delivery() helper

- delivery() now calls is_free_delivery(); behaviour is unchanged
- README documents the delivery rules

Refs: OB-4062
EOF
git log -1 --format='%s%n%n%b'
git push -u origin HEAD
gh pr create --fill
gh pr merge --squash --delete-branch
git switch main && git pull --ff-only
git log --oneline -1
```

The hook accepts it; `gh pr create --fill` turns the commit's subject and body into the PR's title and description; `main` ends with
`refactor(cart): extract an is_free_delivery() helper (#…)`.

</details>

✅ **Checkpoint:** `staged.diff` was written (the guard printed `no secrets found`); your commit on `main` starts with `refactor(cart):`
and says nothing about tests.

---

### ⭐ Step 4 — AI Pull-Request Review, Every Point Proved

> 🎫 **Ticket OB-4063 (Asha):** "10% off the subtotal for orders of **5 or more** items." Her branch is on GitHub; open the PR and review
> it.

```bash
source ~/codekerdos/labs/0406/env.sh && cd ~/codekerdos/labs/0406/ob-storefront
gh pr create --head feature/OB-4063-bulk-discount --title "feat(cart): bulk discount for 5 or more items" \
  --body "Asha's change for OB-4063, opened for review. Refs: OB-4063"
PR=$(gh pr view feature/OB-4063-bulk-discount --json number --jq .number) && echo "export PR=$PR" >> ~/codekerdos/labs/0406/env.sh
gh pr diff "$PR" > ~/codekerdos/labs/0406/pr.diff
~/codekerdos/labs/0406/ai-diff.sh ~/codekerdos/labs/0406/pr.diff > /dev/null
```

**The guard refuses:** `obpk_live_FAKE_…` in `src/payments_config.py`. Had you pasted the diff into a chat, the key would now sit in
someone else's logs. Remove it from the branch first (a real key would also be **rotated** right now, because it's already on GitHub):

```bash
source ~/codekerdos/labs/0406/env.sh && cd ~/codekerdos/labs/0406/ob-storefront
gh pr checkout "$PR"
cat > src/payments_config.py <<'EOF'
"""Payment gateway settings."""
import os

GATEWAY_URL = "https://pay.orbitbazaar.example/v2"
OB_PAYMENTS_KEY = os.environ.get("OB_PAYMENTS_KEY", "")   # set by the deployment, never stored in Git
EOF
git commit -am "fix(config): read the payments key from the environment"
git push
gh pr diff "$PR" > ~/codekerdos/labs/0406/pr.diff
~/codekerdos/labs/0406/ai-diff.sh ~/codekerdos/labs/0406/pr.diff > /dev/null && echo "✔ safe to share"
```

Now ask the AI to review `pr.diff` with this prompt (or use the sample answer below):

```text
Review this pull request for a small Python shop. Ticket OB-4063: "10% off the subtotal for orders of 5 or more items."
List concrete problems only (bugs, missing tests, security). For each: file, function, problem, fix.
Number your points. Say "no issues" if there are none. Ignore style.
```

<details>
<summary>🤖 <b>Click to view</b> — sample AI review (use it if you have no AI access)</summary>

```text
1. src/cart.py, bulk_discount(): `count > BULK_MIN_ITEMS` gives no discount for exactly 5 items, but the ticket says
   "5 or more". Use `>=`.
2. tests/test_cart.py: only 6 items are tested. Add boundary tests for exactly 5 items (discount) and 4 items (none).
3. src/cart.py, total_with_discount(): the discount is applied after delivery is added, so customers also get 10% off
   the delivery fee. Subtract the discount from the subtotal before computing delivery.
```

</details>

**Prove or disprove each point**, then write your verdicts:

```bash
cd ~/codekerdos/labs/0406/ob-storefront
python3 -c 'import sys; sys.path.insert(0, "src"); import cart; print("5 items:", cart.bulk_discount([(100, 5)]), " 6 items:", cart.bulk_discount([(100, 6)]))'
grep -n 'def test_bulk' tests/test_cart.py
grep -n -A3 'def total_with_discount' src/cart.py
cat > ~/codekerdos/labs/0406/review.md <<'EOF'
ai-1: <correct | wrong>
ai-2: <correct | wrong>
ai-3: <correct | wrong>
human: <one thing the AI did not mention, that a reviewer who knows the business would ask>
EOF
nano ~/codekerdos/labs/0406/review.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the verdicts, the posted review and the fix</summary>

```bash
cat > ~/codekerdos/labs/0406/review.md <<'EOF'
ai-1: correct
ai-2: correct
ai-3: wrong
human: free delivery is decided on the discounted amount (an ₹800 order becomes ₹720 and pays delivery): confirm with product
EOF
```

| Point | Proof | Verdict |
|---|---|---|
| 1 | `5 items: 0  6 items: 60`: five items get nothing | ✔ correct: a real boundary bug |
| 2 | `grep` finds only `test_bulk_discount_six_items` | ✔ correct |
| 3 | `total_with_discount()` subtracts the discount from the **subtotal** first, then adds `delivery(amount)` | ✖ **hallucination**: the code already does what the AI recommends |
| Human | The AI didn't ask whether the free-delivery threshold should use the price before or after the discount: a business question only someone who knows the shop raises | |

Post a human-checked review (a review on your own PR can only be a comment), then fix and merge:

```bash
source ~/codekerdos/labs/0406/env.sh && cd ~/codekerdos/labs/0406/ob-storefront
cat > ~/codekerdos/labs/0406/review-comment.md <<'EOF'
Review (AI-assisted; every point verified):

- bulk_discount(): `>` must be `>=`. Today 5 items get no discount (`bulk_discount([(100, 5)]) == 0`).
- Missing boundary tests for 4 and 5 items.
- Not an issue: the discount is already taken off the subtotal before delivery.
- Question for product: free delivery is decided on the discounted amount (₹800 → ₹720 pays delivery). Intended?
EOF
gh pr review "$PR" --comment --body-file ~/codekerdos/labs/0406/review-comment.md
sed -i 's/^    if count > BULK_MIN_ITEMS:$/    if count >= BULK_MIN_ITEMS:/' src/cart.py
cat >> tests/test_cart.py <<'EOF'

    def test_bulk_discount_at_five(self):
        self.assertEqual(cart.bulk_discount([(100, 5)]), 50)

    def test_no_bulk_discount_at_four(self):
        self.assertEqual(cart.bulk_discount([(100, 4)]), 0)
EOF
./test.sh
git commit -am "fix(cart): bulk discount from exactly 5 items"
git push
gh pr merge "$PR" --squash --delete-branch
git switch main && git pull --ff-only
git log --oneline -2
```

The tests pass; `main` ends with `feat(cart): bulk discount for 5 or more items (#…)`, one squash commit containing Asha's work, the
config fix and the boundary fix.

</details>

> 💡 **Copilot Free** can review a selection in VS Code (select the code → right-click → **Copilot** → **Review**); full PR reviews by
> Copilot on GitHub need a paid plan. The method is the same with any tool: the AI suggests, **you prove**.

✅ **Checkpoint:** the guard refused once, then printed `✔ safe to share`; `review.md` has three verdicts and a human question; the PR is
merged and the branch deleted.

---

### ⭐ Step 5 — AI-Generated YAML: a GitHub Actions Workflow

> 🎫 **Ticket OB-4064:** "Run `./test.sh` automatically on every pull request." (Phase 5 goes deep into CI/CD; today, one small workflow.)

Ask an AI (or use the sample):

```text
Write a GitHub Actions workflow .github/workflows/test.yml for a Python 3.12 project.
Trigger on pull requests to main and on pushes to main. One job named "test" on ubuntu-latest:
check out the code, set up Python 3.12, run ./test.sh. Use current major versions of the official actions.
Output only the YAML.
```

<details>
<summary>🤖 <b>Click to view</b> — sample AI answer (use it if you have no AI access)</summary>

```yaml
name: test
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-python@v2
        with:
          python-version: 3.10
      - run: ./test.sh
```

</details>

It *looks* right. Build a validator that reads YAML the way GitHub does:

<details>
<summary>👉 <b>Click to view</b> — create <code>yaml-check.py</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > ~/codekerdos/labs/0406/yaml-check.py.tmp <<'YAML_CHECK'
#!/usr/bin/env python3
"""yaml-check.py <file.yml>… — checks GitHub Actions workflows and issue forms for common AI mistakes."""
import re
import sys

import yaml

FORM_TYPES = {"markdown", "textarea", "input", "dropdown", "checkboxes", "upload"}
MIN_MAJOR = {"actions/checkout": 6, "actions/setup-python": 6}   # older majors run on deprecated Node versions


def floats(node, path=""):
    """Yield (path, value) for every number that YAML parsed as a float (e.g. 3.10 → 3.1)."""
    if isinstance(node, dict):
        for k, v in node.items():
            yield from floats(v, f"{path}.{k}")
    elif isinstance(node, list):
        for i, v in enumerate(node):
            yield from floats(v, f"{path}[{i}]")
    elif isinstance(node, float):
        yield path, node


def check_workflow(doc):
    errs = []
    on = doc.get("on", doc.get(True))           # YAML 1.1 reads the key `on` as True
    if on is None:
        errs.append("no `on:` trigger")
    jobs = doc.get("jobs") or {}
    if not jobs:
        errs.append("no jobs")
    for name, job in jobs.items():
        if "runs-on" not in job:
            errs.append(f"job {name}: no runs-on")
        for i, step in enumerate(job.get("steps") or []):
            if "uses" not in step and "run" not in step:
                errs.append(f"job {name} step {i + 1}: needs `uses` or `run`")
            m = re.match(r"([\w.-]+/[\w.-]+)@v(\d+)", str(step.get("uses", "")))
            if m and m.group(1) in MIN_MAJOR and int(m.group(2)) < MIN_MAJOR[m.group(1)]:
                errs.append(f"job {name}: {m.group(0)} is outdated, use @v{MIN_MAJOR[m.group(1)]} or newer")
    for path, value in floats(doc):
        errs.append(f"{path.lstrip('.')} was read as the number {value!r} (YAML turns 3.10 into 3.1): put quotes around it")
    return errs


def check_form(doc):
    errs = [f"missing top-level `{k}`" for k in ("name", "description", "body") if k not in doc]
    ids = []
    for i, el in enumerate(doc.get("body") or [], 1):
        t = el.get("type")
        if t not in FORM_TYPES:
            errs.append(f"body item {i}: type `{t}` doesn't exist (use one of: {', '.join(sorted(FORM_TYPES))})")
        attrs = el.get("attributes") or {}
        if t != "markdown" and "label" not in attrs:
            errs.append(f"body item {i}: attributes.label is required")
        if "required" in attrs:
            errs.append(f"body item {i}: `required` belongs under `validations:`, not `attributes:`")
        if t == "dropdown" and not attrs.get("options"):
            errs.append(f"body item {i}: a dropdown needs attributes.options")
        if "id" in el:
            ids.append(el["id"])
    if len(ids) != len(set(ids)):
        errs.append("ids must be unique")
    return errs


bad = 0
for f in sys.argv[1:]:
    text = open(f, encoding="utf-8").read()
    if "\t" in text:
        print(f"✖ {f}: contains a tab: YAML indentation must be spaces"); bad += 1; continue
    try:
        doc = yaml.safe_load(text)
    except yaml.YAMLError as e:
        print(f"✖ {f}: not valid YAML: {e}"); bad += 1; continue
    kind = "issue form" if "ISSUE_TEMPLATE" in f else "workflow"
    errs = check_form(doc) if kind == "issue form" else check_workflow(doc)
    for e in errs:
        print(f"✖ {f} ({kind}): {e}")
    if not errs:
        print(f"✔ {f} ({kind}): OK")
    bad += bool(errs)
sys.exit(1 if bad else 0)
YAML_CHECK
mv ~/codekerdos/labs/0406/yaml-check.py.tmp ~/codekerdos/labs/0406/yaml-check.py && chmod +x ~/codekerdos/labs/0406/yaml-check.py
echo "✔ yaml-check.py created"
```

</details>

Save the AI's workflow and check it:

```bash
source ~/codekerdos/labs/0406/env.sh && cd ~/codekerdos/labs/0406/ob-storefront
git switch -c ci/OB-4064-test-workflow
mkdir -p .github/workflows
cat > .github/workflows/test.yml <<'EOF'
name: test
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-python@v2
        with:
          python-version: 3.10
      - run: ./test.sh
EOF
~/codekerdos/labs/0406/yaml-check.py .github/workflows/test.yml
python3 -c 'import yaml; print(yaml.safe_load(open(".github/workflows/test.yml"))["jobs"]["test"]["steps"][1]["with"])'
```

<details>
<summary>✅ <b>Click to view</b> — answer: what's wrong, and the corrected workflow</summary>

| Problem | Why it matters |
|---|---|
| `python-version: 3.10` (unquoted) | YAML reads it as the **number 3.1**: the job would try to install Python 3.1 and fail. And the prompt asked for **3.12** |
| `actions/checkout@v2`, `actions/setup-python@v2` | Years-old majors on a deprecated Node runtime; the AI's training data was older than "current". v6 of both runs on Node 24 |

```bash
source ~/codekerdos/labs/0406/env.sh && cd ~/codekerdos/labs/0406/ob-storefront
cat > .github/workflows/test.yml <<'EOF'
name: test
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"
      - run: ./test.sh
EOF
~/codekerdos/labs/0406/yaml-check.py .github/workflows/test.yml
git add .github/workflows/test.yml
git commit -m "ci: run test.sh on every pull request"
git push -u origin HEAD
gh pr create --fill
gh pr checks --watch
gh pr merge --squash --delete-branch
git switch main && git pull --ff-only
gh run list --workflow test.yml --limit 3
```

`✔ … (workflow): OK`; `gh pr checks --watch` waits until `test` shows `pass` (about 30 seconds); after the merge, `gh run list` shows
runs for the PR and for `main`, all `completed  success`. (`permissions: contents: read` gives the workflow's token the least it needs.)

</details>

✅ **Checkpoint:** the validator printed two `outdated` lines and `…python-version was read as the number 3.1…` for the AI version, `OK`
for yours; the PR's `test` check passed; 👀 the repository's **Actions** tab shows green runs.

---

### 🚀 Step 6 — Make the Check Required  ·  *stretch*

Turn `test` into a gate: no PR merges while it's red.

```bash
source ~/codekerdos/labs/0406/env.sh
cat > ~/codekerdos/labs/0406/ruleset-ci.json <<'EOF'
{
  "name": "require-ci",
  "target": "branch",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] } },
  "rules": [
    { "type": "required_status_checks",
      "parameters": {
        "strict_required_status_checks_policy": false,
        "required_status_checks": [ { "context": "test" } ]
      }
    }
  ],
  "bypass_actors": []
}
EOF
gh api -X POST "repos/$REPO/rulesets" --input ~/codekerdos/labs/0406/ruleset-ci.json --jq '"\(.name) \(.enforcement)"'
gh api "repos/$REPO/rules/branches/main" --jq '.[].type'
```

✅ **Checkpoint:** `require-ci active`; the rule list now includes `required_status_checks`. (The context `test` is the **job name**.)

---

## 🧪 Fix-it: "The Bug Report Form Never Appeared"  ·  ~10 min

> 🎫 **Incident OB-4065 · from support:** "Ravi merged an AI-generated *Bug report* form yesterday. On **New issue** there's still no
> such option. He says the YAML is valid."

Replay it (Ravi's PR is created and merged for you):

```bash
~/codekerdos/labs/0406/fixit.sh
```

👀 On GitHub: **Issues → New issue**: no *Bug report* form. Open `.github/ISSUE_TEMPLATE/bug_report.yml` on GitHub: a banner reports a
problem with the template.

1. Is it valid YAML? Is it a valid **issue form**? Find every problem with the validator.
2. Fix it through a PR (`main` is protected), using the form schema correctly.
3. Prove GitHub now shows the form.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. It's valid YAML (it parses) but an **invalid issue form**, so GitHub ignores it:

```bash
source ~/codekerdos/labs/0406/env.sh && cd ~/codekerdos/labs/0406/ob-storefront
~/codekerdos/labs/0406/yaml-check.py .github/ISSUE_TEMPLATE/bug_report.yml
```

```text
✖ .github/ISSUE_TEMPLATE/bug_report.yml (issue form): body item 2: type `textbox` doesn't exist (use one of: checkboxes, dropdown, input, markdown, textarea, upload)
✖ .github/ISSUE_TEMPLATE/bug_report.yml (issue form): body item 2: `required` belongs under `validations:`, not `attributes:`
```

   The AI invented a `textbox` type (it's `textarea`) and put `required` in the wrong place. "Valid YAML" only means it parses.

2. Fix it on a branch and merge it through a PR:

```bash
source ~/codekerdos/labs/0406/env.sh && cd ~/codekerdos/labs/0406/ob-storefront
git switch -c fix/OB-4065-bug-form
cat > .github/ISSUE_TEMPLATE/bug_report.yml <<'EOF'
name: Bug report
description: Something on the storefront is broken
labels: [bug]
body:
  - type: markdown
    attributes:
      value: Thanks for reporting! Please fill in every field.
  - type: textarea
    id: what-happened
    attributes:
      label: What happened?
      description: What did you expect, and what did you see instead?
    validations:
      required: true
  - type: input
    id: page
    attributes:
      label: Page URL
  - type: dropdown
    id: browser
    attributes:
      label: Browser
      options: [Chrome, Firefox, Safari, Edge]
EOF
~/codekerdos/labs/0406/yaml-check.py .github/ISSUE_TEMPLATE/bug_report.yml
git commit -am "fix(github): valid bug report issue form"
git push -u origin HEAD
gh pr create --fill
gh pr checks --watch
gh pr merge --squash --delete-branch
git switch main && git pull --ff-only
```

3. 👀 **Issues → New issue** now offers **Bug report** with a required *What happened?* box, a page URL field and a browser dropdown.
   From the CLI, `gh issue create --template "Bug report"` finds the template by name.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0406/incident.md <<'EOF'
Symptom: <what support saw>
Cause:   <what was wrong in the file, and why "valid YAML" wasn't enough>
Fix:     <the commands, and the proof>
EOF
nano ~/codekerdos/labs/0406/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0406/incident.md <<'EOF'
Symptom: after Ravi merged the AI-generated .github/ISSUE_TEMPLATE/bug_report.yml, "Bug report" never appeared on the New issue page
Cause:   the file was valid YAML but an invalid issue form: the AI used a non-existent type "textbox" and put "required" under attributes instead of validations, so GitHub ignored the template
Fix:     yaml-check.py found both problems; changed to type textarea with validations: required: true, merged through a PR; New issue now offers the Bug report form
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0406/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Companies publish an **AI usage policy**: which tools are approved, what data may be sent (never secrets, customer data or
  unreleased financials), and that a human is accountable for every AI-assisted change.
- Secret scanning with **push protection** blocks known key formats at `git push`; pre-commit hooks (`gitleaks`, `detect-secrets`) catch
  them earlier, on the laptop.
- AI reviewers (Copilot code review, CodeRabbit and others) are added **next to** human reviewers, never instead of them; required
  approvals still come from people.
- Generated YAML is validated in CI (`actionlint` for workflows, `kubeconform` for Kubernetes) and pinned action versions are kept
  current by Dependabot.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0406
cat > ~/codekerdos/labs/0406/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0406 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0406/verify-result.txt for submission.
# Read-only: it reads your Git repositories and your GitHub account through the GitHub API; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0406; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
R="$DIR/ob-storefront"; REPO="$GHUSER/ob-storefront"; YC="$DIR/yaml-check.py"
PRS=$(g "repos/$REPO/pulls?state=closed&per_page=100" --jq '.[] | select(.merged_at != null) | [.number, .title] | @tsv')
pr() { printf '%s\n' "$PRS" | awk -F'\t' -v t="$1" 'index($2, t) == 1' | head -1 | cut -f1; }
CC='^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\([a-z0-9-]+\))?!?: [^ ]'
tmpcheck() { local t; t=$(mktemp -d); raw "$REPO" "$1" > "$t/$2" && [ -s "$t/$2" ] && python3 "$YC" "$t/$2"; local rc=$?; rm -rf "$t"; return $rc; }
c_hook()       { local h="$R/.git/hooks/commit-msg" t; [ -x "$h" ] || return 1; t=$(mktemp)
                 echo "fixed stuff" > "$t"; ! "$h" "$t" || { rm -f "$t"; return 1; }
                 echo "fix(cart): handle an empty cart" > "$t"; "$h" "$t"; local rc=$?; rm -f "$t"; return $rc; }
c_guard()      { local t; t=$(mktemp -d); printf '+KEY = "obpk_live_FAKE_123456789"\n' > "$t/bad.diff"; printf '+x = 1\n' > "$t/ok.diff"
                 ! "$DIR/ai-diff.sh" "$t/bad.diff" && "$DIR/ai-diff.sh" "$t/ok.diff"; local rc=$?; rm -rf "$t"; return $rc; }
c_commit()     { [ -n "$(pr 'refactor(cart): extract an is_free_delivery() helper')" ] && raw "$REPO" src/cart.py | grep -q 'def is_free_delivery' \
                 && ! printf '%s\n' "$PRS" | awk -F'\t' 'index($2, "refactor(cart):") == 1' | grep -qi test; }
c_review()     { local n f="$DIR/review.md"; n=$(pr 'feat(cart): bulk discount') && [ -n "$n" ] \
                 && [ "$(g "repos/$REPO/pulls/$n/reviews" --jq length)" -ge 1 ] \
                 && grep -qx 'ai-1: correct' "$f" && grep -qx 'ai-2: correct' "$f" && grep -qx 'ai-3: wrong' "$f" && grep -qE '^human: .{15,}' "$f" && filled "$f"; }
c_discount()   { raw "$REPO" src/cart.py | grep -q 'if count >= BULK_MIN_ITEMS:' && raw "$REPO" tests/test_cart.py | grep -q 'def test_bulk_discount_at_five'; }
c_secret()     { local c; c=$(raw "$REPO" src/payments_config.py) && printf '%s' "$c" | grep -q 'os.environ' && ! printf '%s' "$c" | grep -q 'obpk_live_'; }
c_workflow()   { tmpcheck .github/workflows/test.yml test.yml \
                 && [ "$(g "repos/$REPO/actions/runs?branch=main&per_page=10" --jq '[.workflow_runs[] | select(.name == "test" and .status == "completed")][0].conclusion')" = success ]; }
c_form()       { local t; t=$(mktemp -d); mkdir -p "$t/ISSUE_TEMPLATE"; raw "$REPO" .github/ISSUE_TEMPLATE/bug_report.yml > "$t/ISSUE_TEMPLATE/bug_report.yml" \
                 && [ -s "$t/ISSUE_TEMPLATE/bug_report.yml" ] && python3 "$YC" "$t/ISSUE_TEMPLATE/bug_report.yml"; local rc=$?; rm -rf "$t"; return $rc; }
c_conventional() { local s; s=$(g "repos/$REPO/commits?per_page=4" --jq '.[].commit.message | split("\n")[0]') && [ "$(printf '%s\n' "$s" | grep -cE "$CC")" -eq 4 ]; }
c_incident()   { incident "$DIR/incident.md"; }
c_required()   { g "repos/$REPO/rules/branches/main" --jq '[.[] | select(.type == "required_status_checks") | .parameters.required_status_checks[].context] | join(" ")' | grep -qw test; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "commit-msg hook rejects bad, accepts good"        "Step 1" c_hook
check 10 core    "ai-diff.sh refuses a secret, passes clean diffs"  "Step 2" c_guard
check 10 core    "refactor(cart) PR merged; no invented tests"      "Step 3: correct the AI message" c_commit
check 10 core    "Bulk-discount PR reviewed; review.md verdicts"    "Step 4" c_review
check 10 core    "Discount from exactly 5 items, boundary test"     "Step 4: >= and test_bulk_discount_at_five" c_discount
check 10 core    "No payments key in main, read from environment"   "Step 4: os.environ.get" c_secret
check 10 core    "Workflow valid and green on main"                 "Step 5: quoted \"3.12\", @v6, merged" c_workflow
check 10 core    "Issue form on main passes yaml-check"             "Fix-it: textarea + validations: required" c_form
check 5  core    "Last 4 commits on main are Conventional Commits"  "Steps 3–5 and Fix-it: PR titles" c_conventional
check 15 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 5  stretch "Status check 'test' required on main"             "Step 6" c_required
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0406/verify.sh.tmp ~/codekerdos/labs/0406/verify.sh && chmod +x ~/codekerdos/labs/0406/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0406/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0406/verify.sh
```

| Check | Points |
|---|---|
| Hook and guard | 20 |
| The AI commit message and the AI review | 40 |
| Workflow, issue form, Conventional Commits | 25 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0406/verify-result.txt`
2. `review.md` and `incident.md` from `~/codekerdos/labs/0406`
3. The URL of your bulk-discount pull request (with your review on it)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `ModuleNotFoundError: No module named 'yaml'` | PyYAML not installed | `sudo apt install -y python3-yaml` |
| `✖ Commit message must look like…` on your own commit | The hook is doing its job | Rewrite the message: `type(scope): summary` |
| Step 3's Python prints *delivery() isn't in its original form* | `cart.py` was edited in another lab | `git show origin/main:src/cart.py \| grep -n -A4 'def delivery'` and tell your trainer |
| `gh pr checkout` says *uncommitted changes* | Leftovers from Step 3 | `git status`; commit or `git restore` them |
| No ✨ button in VS Code | Copilot isn't signed in | Accounts menu (bottom left) → sign in with GitHub → enable Copilot Free; or use Option B |
| `gh pr checks --watch`: `no checks reported` | The workflow file isn't on the PR branch, or Actions is still starting | `git log --stat -1`; wait 10 seconds and run it again |
| The `test` check fails with `Permission denied: ./test.sh` | The executable bit was lost (edited on Windows) | `git update-index --chmod=+x test.sh`, commit, push |
| `fixit.sh`: `A bug report form is already on main` | You ran it before | Continue with the questions |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep everything: the repository is your portfolio and Mini Project 3 reuses the workflow file. Remove the temporary test files:

```bash
rm -f /tmp/msg1.txt /tmp/msg2.txt
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- **Guard the input:** check every diff for secrets before it goes to an AI tool (`ai-diff.sh`); a leaked key is rotated, not just deleted.
- **Verify the output:** AI commit messages invent tests and pick the wrong type; AI reviews mix real bugs with hallucinations. Prove each
  claim with `git diff --stat`, a test, or a one-line Python check.
- **Add what AI can't:** business questions ("before or after the discount?") come from people who know the product.
- **Let tools enforce rules:** a `commit-msg` hook for Conventional Commits, a validator for YAML, and GitHub Actions running the tests.
- "Valid YAML" isn't "valid configuration": `3.10` becomes `3.1`, `textbox` doesn't exist, old action versions linger in AI answers.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Copilot code review on GitHub, PR summaries and the Copilot coding agent (paid plans)
- `actionlint`, `gitleaks`, `pre-commit` frameworks and commitlint in CI
- Custom instructions for AI tools (`.github/copilot-instructions.md`, VS Code commit-message instructions)
- Writing full CI/CD pipelines (Phase 5)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) · [githooks: commit-msg](https://git-scm.com/docs/githooks#_commit_msg)
- [GitHub Copilot plans](https://docs.github.com/en/copilot/get-started/plans) · [Copilot in VS Code: commit messages](https://code.visualstudio.com/docs/copilot/overview)
- [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions) · [actions/setup-python](https://github.com/actions/setup-python)
- [Syntax for issue forms](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms) · [About secret scanning](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 21 notes](notes-session-21.md) · then Session 22: [0407 — Mini Project 3](../session-22-mini-project-3/0407-mini-project-3-team-repo.md)
