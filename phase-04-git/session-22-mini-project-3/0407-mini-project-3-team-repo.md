# 0407 — Mini Project 3: Orbit Bazaar Deals, Built by a Team

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 4 · Git & Source Control | 22 · Mini Project 3 & Assignment | 🏗️ **In class, in groups of 3** ~80 min · 🏠 rebuilt solo at home 60–90 min | 🟢 Free: public repository, GitHub Actions minutes are free on public repositories | Git, GitHub, `gh`, GitHub Actions (the workflow from lab 0406) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

This is Phase 4's mini project: **work in a small group, create a repository, collaborate through branches and pull requests,
resolve conflicts, and merge the final code.** Three people build one small feature set for Orbit Bazaar's *Deals of the Day*, the way
a real team does: issues assigned to people, one branch per issue, PRs with required reviews and a green test check, a change requested
and made, the merge conflicts that appear when everyone touches the same shared files, and a tagged release at the end.

> 🏗️ **How this project works:** in class you work in a **group of three** in one learner's public repository. At home you **rebuild it
> solo**: a script plays your two teammates (Asha and Ravi), opening real PRs in your own repository, one with a bug for you to catch.
> Absent from class? Do the solo mode; it's graded the same way.

### Roles

| Role | Who | Issue | Your file | Your deal row |
|---|---|---|---|---|
| **Maintainer** | Owns the repository; sets it up (Part A) and publishes the release | #1 Mark hot deals | `src/hot.py` | `OB-2001,Lamp 3,899,35` |
| **Developer 2** | Teammate | #2 Sort deals by discount | `src/sorting.py` | `OB-2002,Bag 9,1499,15` |
| **Developer 3** | Teammate | #3 Validate `deals.csv` | `src/validate.py` | `OB-2003,Mug 7,349,40` |

Everyone also adds **one line** to `CONTRIBUTORS.md` and **one row** to `deals.csv`. Those two shared files are where the merge
conflicts will happen, as they do in real teams.

### What you deliver

| # | Requirement |
|---|---|
| R1 | A **public** repository `<maintainer>/ob-team-<name>` (solo: `<you>/ob-team-solo`) created from the starter |
| R2 | `main` protected by a ruleset: PR required with **1 approval** (solo: 0), stale approvals dismissed, conversations resolved, status check `test` required, no force push, no deletion |
| R3 | Three issues, each closed by a merged PR (`Closes #N`) from a branch named `feat/<issue>-<name>` |
| R4 | Every PR reviewed by someone other than its author (solo: reviewed by you), at least one **change requested and made** |
| R5 | The merge conflicts resolved by the PR authors, keeping everyone's work: `deals.csv` has 4 deals, `CONTRIBUTORS.md` 3 people |
| R6 | Green `test` runs on `main`, and a GitHub release `v1.0.0` with generated notes |
| R7 | The Fix-it: a secret pushed to a branch, removed from that branch's history, `incident.md` written |

### Your scenario

> 🎫 **Ticket OB-4071 · from Meera:** "Marketing wants *Deals of the Day* by Friday: mark hot deals, sort them, and validate the deals
> file before it goes live. Three of you, one repository, everything through PRs. I'll read the release notes."

![Mini Project 3 team flow: the maintainer creates the repository with a ruleset and three issues; each of the three teammates works on a feat branch and opens a pull request; reviews approve or request changes; the first PR merges, the other two get conflicts in deals.csv and CONTRIBUTORS.md, which their authors resolve by merging origin/main; all three merge, the test workflow is green, and the maintainer publishes release v1.0.0](images/0407-team-flow.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Set up a team repository: collaborators, a ruleset with required reviews and checks, labels and assigned issues
- Work issue → branch → PR → review → merge as one of three contributors
- Give and respond to a "request changes" review
- Resolve merge conflicts on your own PR branch by merging `main` into it, without breaking anyone's work
- Publish a release with generated notes
- Remove a secret from a pushed feature branch safely (`--force-with-lease`) and explain why it still counts as an incident

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Labs [0403](../session-20-github-collaboration/0403-github-remotes-push-pull.md)–[0406](../session-21-branching-strategies-ai/0406-ai-assisted-git.md) | `gh auth status` logged in; `pull.rebase true`; your noreply email set |
| A group of three (in class) | Decide who is Maintainer, Developer 2, Developer 3; share your GitHub usernames |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Project Steps

### Step 0 — Start Here (everyone)

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0407
cat > ~/codekerdos/labs/0407/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Mini Project 3 — Start here. Writes make-starter.sh (builds the starter repository), teammates.sh (solo mode: Asha and
# Ravi), fixit.sh, the two ruleset files and env.sh. Safe to run again: it never touches a repository you cloned.
set -euo pipefail
W="$HOME/codekerdos/labs/0407"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
touch env.sh; grep -q '^export GHUSER=' env.sh || echo "export GHUSER=$GHUSER" >> env.sh
cat > make-starter.sh <<'EOF'
#!/usr/bin/env bash
# Builds the starter repository in ~/codekerdos/labs/0407/$PROJ (Maintainer, or solo mode). Needs OWNER and PROJ from env.sh.
set -euo pipefail
source "$HOME/codekerdos/labs/0407/env.sh"
: "${OWNER:?set OWNER in env.sh (Step 1)}" "${PROJ:?set PROJ in env.sh (Step 1)}"
D="$HOME/codekerdos/labs/0407/$PROJ"
[ ! -e "$D" ] || { echo "✖ $D already exists"; exit 1; }
mkdir -p "$D/src" "$D/tests" "$D/.github/workflows" && cd "$D" && git init -q -b main
cat > README.md <<'MD'
# Orbit Bazaar: Deals of the Day

Deals live in `deals.csv`; the code in `src/` marks, sorts and validates them. Run `./test.sh` before every push.
Read `CONTRIBUTING.md` before your first PR.
MD
printf 'sku,name,price,discount\nOB-1001,Shoe 42,1299,20\n' > deals.csv
printf '# Contributors\n\n- Orbit Bazaar team (starter)\n' > CONTRIBUTORS.md
cat > src/deals.py <<'PY'
"""Orbit Bazaar deals of the day."""
import csv
import pathlib

DEALS_FILE = pathlib.Path(__file__).resolve().parent.parent / "deals.csv"


def load(path=DEALS_FILE):
    """All deals as dicts, with price and discount as integers."""
    with open(path, newline="", encoding="utf-8") as f:
        return [dict(r, price=int(r["price"]), discount=int(r["discount"])) for r in csv.DictReader(f)]


def sale_price(deal):
    """Price after the discount, in whole rupees."""
    return deal["price"] * (100 - deal["discount"]) // 100
PY
cat > tests/test_deals.py <<'PY'
import pathlib
import sys
import unittest

sys.path.insert(0, str(pathlib.Path(__file__).resolve().parent.parent / "src"))
import deals  # noqa: E402


class DealsTest(unittest.TestCase):
    def test_load(self):
        self.assertGreaterEqual(len(deals.load()), 1)

    def test_sale_price(self):
        self.assertEqual(deals.sale_price({"price": 1000, "discount": 25}), 750)
PY
cat > test.sh <<'SH'
#!/usr/bin/env bash
# Checks: no leftover conflict markers, then the unit tests.
cd "$(dirname "$0")"
if git grep -nE '^(<{7}|>{7}|[|]{7})( |$)|^={7}$' -- . ':!test.sh'; then echo "❌ conflict markers found"; exit 1; fi
python3 -m unittest discover -s tests -q
SH
chmod +x test.sh
printf '.env\n__pycache__/\n' > .gitignore
cat > CONTRIBUTING.md <<'MD'
# Contributing

1. Work only on an issue assigned to you. Branch from `main`: `feat/<issue>-<short-name>`, for example `feat/2-sort-deals`.
2. Commit with Conventional Commits: `feat(deals): …`, `fix(deals): …`, `test(deals): …`.
3. Run `./test.sh` before every push.
4. Open a PR whose description says `Closes #<issue>` and request a review from a teammate.
5. Merging needs one approval, a green `test` check and every conversation resolved.
6. Conflicts on your PR? `git fetch origin && git merge --no-edit origin/main`, resolve keeping everyone's work, `./test.sh`, push.
7. Squash-merge your own PR once it's approved. Never push to `main`. Never force-push a branch someone else works on.
MD
mkdir -p .github
cat > .github/pull_request_template.md <<'MD'
## What and why

Closes #

## How I tested it

- [ ] `./test.sh` passes
- [ ] New behaviour has a test

## Checklist

- [ ] One issue, small diff
- [ ] No secrets or personal data
MD
printf '* @%s\n' "$OWNER" > .github/CODEOWNERS
cat > .github/workflows/test.yml <<'YML'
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
YML
git add -A && git -c commit.gpgsign=false commit -q -m "chore: starter for Deals of the Day"
echo "✔ starter repository in $D"
EOF
cat > teammates.sh <<'EOF'
#!/usr/bin/env bash
# Solo mode: Asha (issue #2) and Ravi (issue #3) push their branches and open PRs in YOUR repository. Run it once, after Part A.
set -euo pipefail
source "$HOME/codekerdos/labs/0407/env.sh"
[ "${MODE:-}" = solo ] || { echo "✖ teammates.sh is for MODE=solo"; exit 1; }
R="$OWNER/$PROJ"
if gh pr list -R "$R" --state all --json headRefName --jq '.[].headRefName' | grep -qx 'feat/2-sort-deals'; then echo "✖ Asha's PR already exists"; exit 1; fi
T=$(mktemp -d); gh repo clone "$R" "$T/team" -- -q; cd "$T/team"
who() { local n=$1; shift; GIT_AUTHOR_NAME="$n" GIT_AUTHOR_EMAIL="$(printf '%s' "${n%% *}" | tr 'A-Z' 'a-z')@orbitbazaar.example" \
        GIT_COMMITTER_NAME="$n" GIT_COMMITTER_EMAIL="$(printf '%s' "${n%% *}" | tr 'A-Z' 'a-z')@orbitbazaar.example" git -c commit.gpgsign=false "$@"; }
git switch -q -c feat/2-sort-deals main
cat > src/sorting.py <<'PY'
"""Sort deals for the Deals of the Day page."""


def by_discount(deals):
    """Biggest discount first."""
    return sorted(deals, key=lambda d: d["discount"], reverse=True)
PY
cat > tests/test_sorting.py <<'PY'
import pathlib
import sys
import unittest

sys.path.insert(0, str(pathlib.Path(__file__).resolve().parent.parent / "src"))
import sorting  # noqa: E402


class SortingTest(unittest.TestCase):
    def test_biggest_discount_first(self):
        deals = [{"sku": "A", "discount": 10}, {"sku": "B", "discount": 40}, {"sku": "C", "discount": 25}]
        self.assertEqual([d["sku"] for d in sorting.by_discount(deals)], ["B", "C", "A"])
PY
echo "OB-2002,Bag 9,1499,15" >> deals.csv
echo "- Asha Verma (simulated teammate): sort deals by discount" >> CONTRIBUTORS.md
git add -A && who "Asha Verma" commit -q -m "feat(deals): sort deals by discount"
git push -q -u origin feat/2-sort-deals
gh pr create -R "$R" --head feat/2-sort-deals --title "feat(deals): sort deals by discount" \
  --body $'## What and why\n\nCloses #2\n\nBiggest discount first, for the Deals page.\n\n## How I tested it\n\n- [x] ./test.sh passes' >/dev/null
git switch -q -c feat/3-validate-deals main
cat > src/validate.py <<'PY'
"""Checks for deals.csv before it goes live."""


def problems(deals):
    """Human-readable problems: discounts outside 1–99, prices that aren't positive, duplicate SKUs."""
    out, seen = [], set()
    for d in deals:
        if not 0 < d["discount"] < 100:
            out.append(f'{d["sku"]}: discount {d["discount"]} must be 1-99')
        if d["price"] <= 0:
            out.append(f'{d["sku"]}: price must be positive')
        if d["sku"] in seen:
            out.append(f'{d["sku"]}: duplicate SKU')
        seen.add(d["sku"])
    return out
PY
cat > tests/test_validate.py <<'PY'
import pathlib
import sys
import unittest

sys.path.insert(0, str(pathlib.Path(__file__).resolve().parent.parent / "src"))
import deals  # noqa: E402
import validate  # noqa: E402


class ValidateTest(unittest.TestCase):
    def test_bad_deal_is_reported(self):
        self.assertEqual(len(validate.problems([{"sku": "X", "price": 0, "discount": 120}])), 2)

    def test_live_deals_file_is_clean(self):
        self.assertEqual(validate.problems(deals.load()), [])
PY
echo "OB-2003,Mug 7,349,140" >> deals.csv
echo "- Ravi Kumar (simulated teammate): validate deals.csv" >> CONTRIBUTORS.md
git add -A && who "Ravi Kumar" commit -q -m "feat(deals): validate deals.csv"
git push -q -u origin feat/3-validate-deals
gh pr create -R "$R" --head feat/3-validate-deals --title "feat(deals): validate deals.csv" \
  --body $'## What and why\n\nCloses #3\n\nCatches bad discounts, prices and duplicate SKUs.\n\n## How I tested it\n\n- [x] ./test.sh passes' >/dev/null
cd "$HOME"; rm -rf "$T"
gh pr list -R "$R"
echo "Asha and Ravi have opened their PRs. Review them in Part C."
EOF
cat > fixit.sh <<'EOF'
#!/usr/bin/env bash
# Mini Project 3 Fix-it: replays incident OB-4075 (a local settings file with a key is committed and pushed on a branch).
set -euo pipefail
source "$HOME/codekerdos/labs/0407/env.sh"
cd "$HOME/codekerdos/labs/0407/$PROJ" 2>/dev/null || { echo "✖ Your clone ~/codekerdos/labs/0407/$PROJ isn't there (Part A or B)"; exit 1; }
BR="chore/$GHUSER-gateway-config"
git diff --quiet && git diff --cached --quiet || { echo "✖ You have uncommitted changes: commit or restore them first"; exit 1; }
if git ls-remote --exit-code --heads origin "$BR" >/dev/null 2>&1; then echo "✖ $BR already exists on GitHub: nothing to replay"; exit 1; fi
git switch -q main && git pull -q --ff-only
git switch -q -c "$BR"
printf 'GATEWAY_URL=https://pay.orbitbazaar.example/v2\nGATEWAY_TIMEOUT=5\n' > gateway.conf
printf '# local settings, FAKE key for the Mini Project 3 Fix-it\nOB_PAYMENTS_KEY=obpk_test_FAKE_3c9e1d7a\n' > settings.env
git add -A && git -c commit.gpgsign=false commit -q --no-verify -m "chore(config): gateway settings"
git push -q -u origin "$BR"
git log --stat --oneline -1
echo "Incident replayed: you committed with git add -A and pushed $BR."
EOF
chmod +x make-starter.sh teammates.sh fixit.sh
for n in 1 0; do
  f=ruleset-team.json; [ $n = 0 ] && f=ruleset-solo.json
  cat > "$f" <<JSON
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
        "required_approving_review_count": $n,
        "dismiss_stale_reviews_on_push": true,
        "require_code_owner_review": false,
        "require_last_push_approval": false,
        "required_review_thread_resolution": true
      }
    },
    { "type": "required_status_checks",
      "parameters": {
        "strict_required_status_checks_policy": false,
        "required_status_checks": [ { "context": "test" } ]
      }
    }
  ],
  "bypass_actors": []
}
JSON
done
ok "make-starter.sh, teammates.sh, fixit.sh, ruleset-team.json, ruleset-solo.json, env.sh"
echo "READY — next: Step 1 (decide group or solo mode)"
START_SH
mv ~/codekerdos/labs/0407/start-lab.sh.tmp ~/codekerdos/labs/0407/start-lab.sh && chmod +x ~/codekerdos/labs/0407/start-lab.sh && ~/codekerdos/labs/0407/start-lab.sh
```

</details>

✅ **Checkpoint:** `READY`.

---

### Step 1 — Group or Solo? Write It Down (everyone)

**In a group:** agree on a short team name (for example `nova`); the repository will be `<maintainer-login>/ob-team-nova`. Each person
records the mode, the repository, **their own** role (`maintainer`, `dev2` or `dev3`) and everyone's GitHub username. All three files are
identical except `ROLE`:

```bash
cat >> ~/codekerdos/labs/0407/env.sh <<'EOF'
export MODE=group PROJ=ob-team-<name> ROLE=<maintainer|dev2|dev3>
export OWNER=<maintainer-login> DEV2=<developer-2-login> DEV3=<developer-3-login>
EOF
nano ~/codekerdos/labs/0407/env.sh
```

**Solo (homework, or absent from class):** you're the maintainer and Developer 1; the script plays the other two:

```bash
source ~/codekerdos/labs/0407/env.sh
echo "export MODE=solo OWNER=$GHUSER PROJ=ob-team-solo ROLE=maintainer DEV2=$GHUSER DEV3=$GHUSER" >> ~/codekerdos/labs/0407/env.sh
```

```bash
source ~/codekerdos/labs/0407/env.sh && echo "$MODE $OWNER/$PROJ as $ROLE · team: $OWNER $DEV2 $DEV3"
```

✅ **Checkpoint:** for example `group priya-sharma/ob-team-nova as dev2 · team: priya-sharma kiran-rao sana-iqbal`, or `solo
priya-sharma/ob-team-solo as maintainer · team: priya-sharma priya-sharma priya-sharma`.

---

## Part A — The Maintainer Sets Up the Repository  ·  ~15 min

> 👤 **Maintainer (and solo).** Developers: help by reading each command aloud, then wait for the invitation (Part B).

**A1 · Create it from the starter and configure merges:**

```bash
source ~/codekerdos/labs/0407/env.sh
~/codekerdos/labs/0407/make-starter.sh
cd ~/codekerdos/labs/0407/"$PROJ"
./test.sh
gh repo create "$PROJ" --public --source . --remote origin --push --description "Orbit Bazaar Deals of the Day: Codekerdos Mini Project 3"
gh repo edit --enable-squash-merge --enable-merge-commit=false --enable-rebase-merge=false --delete-branch-on-merge --squash-merge-commit-message pr-title
gh run list --limit 1
```

**A2 · Protect `main`** (1 approval in a group; solo can't approve their own PRs, so 0):

```bash
source ~/codekerdos/labs/0407/env.sh
F=ruleset-team.json; [ "$MODE" = solo ] && F=ruleset-solo.json
gh api -X POST "repos/$OWNER/$PROJ/rulesets" --input ~/codekerdos/labs/0407/$F --jq '"\(.name) \(.enforcement)"'
gh api "repos/$OWNER/$PROJ/rules/branches/main" --jq '.[] | .type + (if .type == "pull_request" then " (approvals: \(.parameters.required_approving_review_count))" else "" end)'
```

**A3 · Invite your teammates** (group only; the logins come from `env.sh`):

```bash
source ~/codekerdos/labs/0407/env.sh
gh api -X PUT "repos/$OWNER/$PROJ/collaborators/$DEV2" -f permission=push --jq '.invitee.login'
gh api -X PUT "repos/$OWNER/$PROJ/collaborators/$DEV3" -f permission=push --jq '.invitee.login'
```

Now **wait** until both teammates have accepted (Part B, B1), then check:

```bash
source ~/codekerdos/labs/0407/env.sh
gh api "repos/$OWNER/$PROJ/collaborators" --jq '.[].login'
```

**A4 · File and assign the three issues** (solo: all three are assigned to you; Asha and Ravi are simulated):

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
gh issue create --title "Mark hot deals (30% off or more)" --label enhancement --assignee "$OWNER" \
  --body "Add src/hot.py with is_hot(deal): true at 30% off or more, with tests. Add your deal row and your name to CONTRIBUTORS.md."
gh issue create --title "Sort deals by discount" --label enhancement --assignee "$DEV2" \
  --body "Add src/sorting.py with by_discount(deals): biggest discount first, with tests. Add your deal row and your name to CONTRIBUTORS.md."
gh issue create --title "Validate deals.csv" --label enhancement --assignee "$DEV3" \
  --body "Add src/validate.py with problems(deals): discounts 1-99, positive prices, unique SKUs, with tests. Add your deal row and your name to CONTRIBUTORS.md."
gh issue list
```

✅ **Checkpoint (Part A):** `./test.sh` `OK` (2 tests); the repository exists and the first `test` run appears (`gh run list`);
`protect-main active` with `deletion`, `non_fast_forward`, `pull_request (approvals: 1)` (solo: `0`) and `required_status_checks`;
group: the collaborators list shows all three logins; issues `#1`, `#2`, `#3` are open and assigned.

---

## Part B — Everyone Works on Their Own Issue  ·  ~20 min

**B1 · Accept the invitation and clone** (Developers 2 and 3; the maintainer already has the clone):

```bash
source ~/codekerdos/labs/0407/env.sh
INV=$(gh api user/repository_invitations --jq ".[] | select(.repository.full_name == \"$OWNER/$PROJ\") | .id")
echo "invitation: $INV"
gh api -X PATCH "user/repository_invitations/$INV"
gh repo clone "$OWNER/$PROJ" ~/codekerdos/labs/0407/"$PROJ"
```

(Or accept the e-mail invitation in the browser.) Everyone can now push branches, but nobody can push to `main`.

**B2 · Branch, build your issue, open the PR.** Find your role's block below. Each one creates your file and its test, adds your deal row
and your name, and commits with a Conventional Commit message.

<details>
<summary>✅ <b>Click to view</b> — <b>Maintainer (and solo)</b>: issue #1, <code>src/hot.py</code></summary>

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
git switch main && git pull --ff-only
git switch -c feat/1-hot-deals
cat > src/hot.py <<'EOF'
"""Hot deals: the ones worth a big red badge."""

HOT_FROM = 30   # percent off


def is_hot(deal):
    """A deal is hot at 30% off or more."""
    return deal["discount"] >= HOT_FROM
EOF
cat > tests/test_hot.py <<'EOF'
import pathlib
import sys
import unittest

sys.path.insert(0, str(pathlib.Path(__file__).resolve().parent.parent / "src"))
import hot  # noqa: E402


class HotTest(unittest.TestCase):
    def test_threshold(self):
        self.assertTrue(hot.is_hot({"discount": 30}))
        self.assertFalse(hot.is_hot({"discount": 29}))
EOF
echo "OB-2001,Lamp 3,899,35" >> deals.csv
echo "- $(git config user.name) (@$GHUSER): mark hot deals" >> CONTRIBUTORS.md
./test.sh
git add -A
git commit -m "feat(deals): mark hot deals"
git push -u origin HEAD
```

</details>

<details>
<summary>✅ <b>Click to view</b> — <b>Developer 2</b>: issue #2, <code>src/sorting.py</code></summary>

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
git switch main && git pull --ff-only
git switch -c feat/2-sort-deals
cat > src/sorting.py <<'EOF'
"""Sort deals for the Deals of the Day page."""


def by_discount(deals):
    """Biggest discount first."""
    return sorted(deals, key=lambda d: d["discount"], reverse=True)
EOF
cat > tests/test_sorting.py <<'EOF'
import pathlib
import sys
import unittest

sys.path.insert(0, str(pathlib.Path(__file__).resolve().parent.parent / "src"))
import sorting  # noqa: E402


class SortingTest(unittest.TestCase):
    def test_biggest_discount_first(self):
        deals = [{"sku": "A", "discount": 10}, {"sku": "B", "discount": 40}, {"sku": "C", "discount": 25}]
        self.assertEqual([d["sku"] for d in sorting.by_discount(deals)], ["B", "C", "A"])
EOF
echo "OB-2002,Bag 9,1499,15" >> deals.csv
echo "- $(git config user.name) (@$GHUSER): sort deals by discount" >> CONTRIBUTORS.md
./test.sh
git add -A
git commit -m "feat(deals): sort deals by discount"
git push -u origin HEAD
```

</details>

<details>
<summary>✅ <b>Click to view</b> — <b>Developer 3</b>: issue #3, <code>src/validate.py</code></summary>

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
git switch main && git pull --ff-only
git switch -c feat/3-validate-deals
cat > src/validate.py <<'EOF'
"""Checks for deals.csv before it goes live."""


def problems(deals):
    """Human-readable problems: discounts outside 1–99, prices that aren't positive, duplicate SKUs."""
    out, seen = [], set()
    for d in deals:
        if not 0 < d["discount"] < 100:
            out.append(f'{d["sku"]}: discount {d["discount"]} must be 1-99')
        if d["price"] <= 0:
            out.append(f'{d["sku"]}: price must be positive')
        if d["sku"] in seen:
            out.append(f'{d["sku"]}: duplicate SKU')
        seen.add(d["sku"])
    return out
EOF
cat > tests/test_validate.py <<'EOF'
import pathlib
import sys
import unittest

sys.path.insert(0, str(pathlib.Path(__file__).resolve().parent.parent / "src"))
import deals  # noqa: E402
import validate  # noqa: E402


class ValidateTest(unittest.TestCase):
    def test_bad_deal_is_reported(self):
        self.assertEqual(len(validate.problems([{"sku": "X", "price": 0, "discount": 120}])), 2)

    def test_live_deals_file_is_clean(self):
        self.assertEqual(validate.problems(deals.load()), [])
EOF
echo "OB-2003,Mug 7,349,40" >> deals.csv
echo "- $(git config user.name) (@$GHUSER): validate deals.csv" >> CONTRIBUTORS.md
./test.sh
git add -A
git commit -m "feat(deals): validate deals.csv"
git push -u origin HEAD
```

</details>

Then open your PR, linked to your issue, with a reviewer (round robin: the **Maintainer**'s PR is reviewed by **Developer 3**,
**Developer 2**'s by the **Maintainer**, **Developer 3**'s by **Developer 2**). Your role in `env.sh` picks the issue and the reviewer:

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
case "$ROLE" in maintainer) N=1; REVIEWER=$DEV3 ;; dev2) N=2; REVIEWER=$OWNER ;; dev3) N=3; REVIEWER=$DEV2 ;; esac
echo "issue #$N, reviewer $REVIEWER"
gh pr create --title "$(git log -1 --format=%s)" --body "Closes #$N" --reviewer "$REVIEWER"
gh pr view --json number,title,reviewRequests --jq '"#\(.number) \(.title) → review by \([.reviewRequests[].login])"'
```

**Solo:** open yours without a reviewer, then let Asha and Ravi open theirs:

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
gh pr create --title "$(git log -1 --format=%s)" --body "Closes #1"
~/codekerdos/labs/0407/teammates.sh
```

✅ **Checkpoint (Part B):** three open PRs, one per issue (`gh pr list`), each with `Closes #N`; the `test` check runs on each. **Solo:**
Ravi's PR shows a **red** `test` check: you'll find out why in Part C.

---

## Part C — Review Like a Team  ·  ~15 min

Review the PR assigned to you: read the diff, run its tests locally, then approve or request changes. `PRN` is the PR waiting for your
review:

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
PRN=$(gh pr list --search "review-requested:@me" --json number --jq '.[0].number')
echo "reviewing PR #$PRN"
gh pr checkout "$PRN"
gh pr diff "$PRN"
./test.sh
git switch main
```

**The round:**

| Reviewer | PR | Verdict | Command |
|---|---|---|---|
| Developer 3 | #1 hot deals | Approve | `gh pr review "$PRN" --approve --body "Read the code, ran ./test.sh: threshold and test look right."` |
| Maintainer | #2 sort deals | **Request changes**: no test for an empty list | `gh pr review "$PRN" --request-changes --body "Please add a test that an empty list returns an empty list."` |
| Developer 2 | #3 validate | Approve | `gh pr review "$PRN" --approve --body "Ran it against deals.csv: clean. Nice duplicate check."` |

**Developer 2** answers the requested change on the same branch:

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
git switch feat/2-sort-deals
cat >> tests/test_sorting.py <<'EOF'

    def test_empty_list(self):
        self.assertEqual(sorting.by_discount([]), [])
EOF
./test.sh
git commit -am "test(deals): empty list for by_discount"
git push
```

Then the **Maintainer** approves #2: `gh pr review feat/2-sort-deals --approve --body "Thanks, test added."`

<details>
<summary>🏠 <b>Click to view</b> — <b>Solo mode</b>: reviewing Asha's and Ravi's PRs (with the answers)</summary>

On your own repository every PR is authored by your account, so your reviews are **comments** (`--comment`), and you push the fixes to
their branches yourself, like a maintainer helping a teammate.

**Asha's PR (sort deals):** same finding as the group round: no empty-list test.

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
ASHA=$(gh pr list --head feat/2-sort-deals --json number --jq '.[0].number')
gh pr review "$ASHA" --comment --body "Please add a test that an empty list returns an empty list."
gh pr checkout "$ASHA"
cat >> tests/test_sorting.py <<'EOF'

    def test_empty_list(self):
        self.assertEqual(sorting.by_discount([]), [])
EOF
./test.sh
git commit -am "test(deals): empty list for by_discount"
git push
git switch main
```

**Ravi's PR (validate):** its `test` check is red. Find out why:

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
RAVI=$(gh pr list --head feat/3-validate-deals --json number --jq '.[0].number')
gh pr checks "$RAVI"
gh pr checkout "$RAVI"
./test.sh
tail -3 deals.csv
```

`test_live_deals_file_is_clean` fails with `OB-2003: discount 140 must be 1-99`: Ravi's own validator caught Ravi's typo. The new check
works, and the PR still can't merge until the data is right. Comment and fix:

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
gh pr review "$RAVI" --comment --body "The validator works: it caught OB-2003 at 140%. Marketing confirmed 40%."
sed -i 's/^OB-2003,Mug 7,349,140$/OB-2003,Mug 7,349,40/' deals.csv
./test.sh
git commit -am "fix(deals): OB-2003 discount is 40%"
git push
gh pr checks "$RAVI" --watch
git switch main
```

</details>

✅ **Checkpoint (Part C):** group: #1 and #3 show **Approved**, #2 showed **Changes requested**, then **Approved** after the new commit;
solo: both PRs have your comment and your fix commit, and Ravi's `test` check turned green.

---

## Part D — Merge, and Resolve the Conflicts  ·  ~15 min

Merge **in order, one at a time**: #1, then #2, then #3. Each author merges their own PR once it's approved and green (solo: you merge all
three).

**D1 · The Maintainer merges #1** (no conflict: it's first):

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
gh pr merge feat/1-hot-deals --squash --delete-branch
git switch main && git pull --ff-only
```

**D2 · Now #2 and #3 show *This branch has conflicts that must be resolved*:** they also appended to `deals.csv` and `CONTRIBUTORS.md`,
exactly where #1 did. The **author** fixes their own PR by merging the new `main` into the branch (Developer 2 first; Developer 3 after #2
is merged):

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
BR=feat/2-sort-deals
[ "$ROLE" = dev3 ] && BR=feat/3-validate-deals
git switch "$BR"
git fetch origin
git merge --no-edit origin/main
git status
cat CONTRIBUTORS.md
```

```text
# Contributors

- Orbit Bazaar team (starter)
<<<<<<< HEAD
- Kiran Rao (@kiran-rao): sort deals by discount
||||||| 3b1c2d4
=======
- Priya Sharma (@priya-sharma): mark hot deals
>>>>>>> origin/main
```

The rule for both files: **keep everyone's line**: delete only the four marker lines (`<<<<<<<`, `|||||||`, `=======`, `>>>>>>>`).

```bash
nano CONTRIBUTORS.md
nano deals.csv
```

<details>
<summary>✅ <b>Click to view</b> — answer: the resolved files, and how to finish</summary>

After resolving, `CONTRIBUTORS.md` has the starter line plus one line per person merged so far, and `deals.csv` keeps the header and every
row, in any order. For Developer 2 after #1:

```text
sku,name,price,discount
OB-1001,Shoe 42,1299,20
OB-2002,Bag 9,1499,15
OB-2001,Lamp 3,899,35
```

The same "keep both" edit in one command, for files where both sides only **added** lines (it deletes the marker lines and the empty
original section between `|||||||` and `=======`):

```bash
sed -i -e '/^<<<<<<< /d' -e '/^||||||| /,/^=======$/d' -e '/^>>>>>>> /d' CONTRIBUTORS.md deals.csv
```

Then finish, test, push:

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
./test.sh
git add CONTRIBUTORS.md deals.csv
git commit --no-edit
git push
gh pr checks --watch
```

`./test.sh` passes (it also refuses leftover markers); the push makes the conflict banner disappear. Because the branch changed, the
earlier approval is **dismissed** (`dismiss_stale_reviews_on_push`): ask your reviewer to approve again (`gh pr review feat/2-sort-deals
--approve`, or `feat/3-validate-deals`), then merge:

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
gh pr merge --squash --delete-branch
git switch main && git pull --ff-only
```

Developer 3 repeats D2 after #2 is merged (their conflict then has two lines from `main`: keep all three). **Solo:** do D2 for Asha's branch,
merge it, then set `BR=feat/3-validate-deals` and do it again for Ravi's.

</details>

✅ **Checkpoint (Part D):** all three PRs **Merged**, all three issues **Closed** (`gh issue list --state closed`); on `main`, `deals.csv` has
the header and 4 deals, `CONTRIBUTORS.md` the starter line and 3 people, and `./test.sh` passes (7 tests).

---

## Part E — Release v1.0.0  ·  ~5 min

> 👤 **Maintainer (and solo).** Everyone else: pull and check.

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
git switch main && git pull --ff-only
gh run list --branch main --limit 3
gh release create v1.0.0 --target main --title "Deals of the Day v1.0.0" --generate-notes
gh release view v1.0.0
```

Everyone:

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
git switch main && git pull --ff-only
git log --oneline
./test.sh
```

✅ **Checkpoint (Part E):** the latest `test` run on `main` is `completed success`; the release notes list the three PRs and their
authors; everyone's `git log` shows the starter commit and three squash commits ending in `(#4)`, `(#5)`, `(#6)` (numbers may differ).

---

## Part F — Fix-it: "I Pushed My Settings File"  ·  ~10 min (everyone)

> 🎫 **Incident OB-4075 · you:** "I was adding gateway settings on a new branch, ran `git add -A`, committed and pushed. My local
> `settings.env`, with the payments key in it, went along. It's only a branch, not `main`. That's fine, right?"

Replay it on your clone (the key is fake):

```bash
~/codekerdos/labs/0407/fixit.sh
```

1. It's only on a branch, and nobody has opened a PR. Why is it still an incident, and what's the **first** thing to do with a real key?
2. Remove `settings.env` from the branch's history on GitHub, keep `gateway.conf`, and make sure `*.env` files can't be committed again.
3. You'll need to force-push. Why is `--force-with-lease` acceptable here, when force-pushing `main` never is?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. The repository is **public**: the moment the push finished, the key could be read by anyone, and bots scan GitHub for keys within
   minutes. Every clone and fork may have it too. So the first action for a real key is to **rotate** it (create a new one, revoke the
   old one) at the provider; cleaning Git comes second and doesn't make the old key safe again.

2. The bad commit is the newest one on your branch, so amend it without the file, ignore `*.env`, and replace the branch on GitHub:

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
git switch "chore/$GHUSER-gateway-config"
git rm --cached settings.env
echo '*.env' >> .gitignore
git add .gitignore
git commit --amend -m "chore(config): gateway settings, ignore local env files"
git push --force-with-lease
git log --stat --oneline -1
gh api "repos/$OWNER/$PROJ/contents/settings.env?ref=chore/$GHUSER-gateway-config" --jq .name || echo "settings.env is gone from the branch"
ls settings.env
```

   The commit now lists only `.gitignore` and `gateway.conf`; the API answers `Not Found (HTTP 404)`, then `settings.env is gone from
   the branch`; the file still exists on your disk, ignored. (`git rm --cached` + `--amend` works because it's the last commit; deeper in
   history you'd need `git rebase -i` or `git filter-repo`. GitHub may also keep the old commit reachable by its id for a while, which is
   one more reason to rotate.)

3. `--force-with-lease` only overwrites the branch **if it's still exactly where you last saw it**. If anyone pushed to it in the meantime,
   the push is refused instead of deleting their work. It's acceptable on a branch only you use; on a shared branch, and above all on `main`,
   history others build on must never be rewritten (and your ruleset blocks it anyway).

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0407/incident.md <<'EOF'
Symptom: <what was pushed, where>
Cause:   <how it happened>
Fix:     <rotation, the Git commands, the proof, the prevention>
EOF
nano ~/codekerdos/labs/0407/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0407/incident.md <<'EOF'
Symptom: settings.env with a payments key was committed and pushed to the public branch chore/<me>-gateway-config
Cause:   git add -A staged a local settings file that .gitignore didn't cover (*.env was not ignored)
Fix:     rotate the key first (fake here); git rm --cached settings.env, *.env added to .gitignore, git commit --amend, git push --force-with-lease; the API returns 404 for settings.env on the branch
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0407/incident.md
```

The last command must print `3`.

</details>

---

## 🏠 Homework — Rebuild It Solo, Then Extend It

1. If you did the group version in class, run the project again in **solo mode** in a new repository: Step 1 (solo), Parts A–F. Don't
   copy from your group repository; use this page.
2. Run `verify.sh` for the solo repository (it reads `env.sh`, so switch `MODE`, `OWNER` and `PROJ` back to your group values to re-check
   the group project).
3. Pick **one** extension:

| Extension | What | Why it matters |
|---|---|---|
| **E1 · No more conflicts on append-only files** | A `.gitattributes` rule `merge=union` for `CONTRIBUTORS.md`, so Git keeps both sides automatically | Changelogs and contributor lists conflict constantly in real teams |
| **E2 · An issue form for new deals** | `.github/ISSUE_TEMPLATE/new_deal.yml` (SKU, name, price, discount 1–99), validated with lab 0406's `yaml-check.py` | Structured requests instead of free text |

<details>
<summary>✅ <b>Click to view</b> — answer: E1, <code>merge=union</code> for <code>CONTRIBUTORS.md</code></summary>

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
git switch main && git pull --ff-only
git switch -c chore/union-merge-contributors
printf 'CONTRIBUTORS.md merge=union\n' > .gitattributes
git add .gitattributes
git commit -m "chore(git): union merge for CONTRIBUTORS.md"
git push -u origin HEAD
gh pr create --fill
gh pr checks --watch
gh pr merge --squash --delete-branch
git switch main && git pull --ff-only
git check-attr merge CONTRIBUTORS.md
```

`CONTRIBUTORS.md: merge: union`. Prove it locally: two branches each append a different line to `CONTRIBUTORS.md`; merging the second one
reports no conflict and keeps both lines. (`union` suits files where line order doesn't matter; never use it for code.) In a group repository
the PR needs a teammate's approval.

</details>

<details>
<summary>✅ <b>Click to view</b> — answer: E2, the <code>new_deal.yml</code> issue form</summary>

```bash
source ~/codekerdos/labs/0407/env.sh && cd ~/codekerdos/labs/0407/"$PROJ"
git switch main && git pull --ff-only
git switch -c feat/new-deal-form
mkdir -p .github/ISSUE_TEMPLATE
cat > .github/ISSUE_TEMPLATE/new_deal.yml <<'EOF'
name: New deal
description: Propose a deal for the Deals of the Day page
labels: [enhancement]
body:
  - type: input
    id: sku
    attributes:
      label: SKU
      placeholder: OB-1234
    validations:
      required: true
  - type: input
    id: name
    attributes:
      label: Product name
    validations:
      required: true
  - type: input
    id: price
    attributes:
      label: Price in rupees (whole number)
    validations:
      required: true
  - type: dropdown
    id: discount
    attributes:
      label: Discount
      options: ["10", "15", "20", "25", "30", "35", "40", "50"]
    validations:
      required: true
EOF
python3 ~/codekerdos/labs/0406/yaml-check.py .github/ISSUE_TEMPLATE/new_deal.yml
git add .github
git commit -m "feat(github): issue form for new deals"
git push -u origin HEAD
gh pr create --fill
gh pr checks --watch
gh pr merge --squash --delete-branch
```

`✔ … (issue form): OK`; 👀 **Issues → New issue** offers **New deal**. (The dropdown values are quoted strings: lab 0406's lesson.)

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Team repositories live in an organization; access comes from teams, not individual invitations, and CODEOWNERS routes reviews (for
  example, `deals.csv` → marketing operations).
- Merges to `main` usually need **two** approvals for sensitive code, plus green checks; merge queues serialise merges on busy repositories so
  "it passed alone but broke together" can't happen.
- Shared data files (prices, feature flags, translations) are classic conflict magnets: teams split them per owner, use `merge=union`, or
  move them to a database.
- Leaked keys trigger an incident process: rotate, check access logs for use of the old key, then clean history, with the security team
  informed.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Run it after Part F (in a group, **everyone** runs it; it checks the shared repository and your own contribution).

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0407
cat > ~/codekerdos/labs/0407/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0407 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0407/verify-result.txt for submission.
# Read-only: it reads your Git repositories and your GitHub account through the GitHub API; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0407; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
[ -f "$DIR/env.sh" ] && . "$DIR/env.sh"
MODE="${MODE:-}"; OWNER="${OWNER:-}"; PROJ="${PROJ:-}"; RR="$OWNER/$PROJ"
[ -n "$MODE" ] && [ -n "$OWNER" ] && [ -n "$PROJ" ] || { echo "❌ MODE, OWNER and PROJ aren't set in ~/codekerdos/labs/0407/env.sh (Step 1)"; exit 1; }
PRS=$(g "repos/$RR/pulls?state=closed&per_page=100" --jq '.[] | select(.merged_at != null) | [.number, .head.ref, .user.login, ((.body // "") | gsub("\\s+"; " "))] | @tsv')
FEAT=$(printf '%s\n' "$PRS" | awk -F'\t' '$2 ~ /^feat\/[123]-/')
reviews() { g "repos/$RR/pulls/$1/reviews" --jq "[.[] | select(.user.login != \"$2\") | .state] | join(\" \")"; }   # reviews <pr> <author>
c_repo()      { [ "$(g "repos/$RR" --jq .visibility)" = public ] || return 1
                local t n; t=$(g "repos/$RR/rules/branches/main" --jq '[.[].type] | unique | join(" ")')
                n=$(g "repos/$RR/rules/branches/main" --jq '[.[] | select(.type == "pull_request") | .parameters.required_approving_review_count][0]')
                [[ " $t " == *" deletion "* && " $t " == *" non_fast_forward "* && " $t " == *" pull_request "* && " $t " == *" required_status_checks "* ]] || return 1
                [ "$MODE" = solo ] || [ "${n:-0}" -ge 1 ]; }
c_team()      { if [ "$MODE" = solo ]; then local n names=""; while IFS=$'\t' read -r n _; do [ -n "$n" ] && names="$names$(g "repos/$RR/pulls/$n/commits" --jq '.[].commit.author.name')"$'\n'; done <<< "$FEAT"
                  [ "$(printf '%s' "$names" | grep -v '^$' | sort -u | wc -l)" -ge 3 ]
                else [ "$(g "repos/$RR/collaborators" --jq length)" -ge 3 ]; fi; }
c_issues()    { [ "$(g "repos/$RR/issues?state=closed&per_page=100" --jq '[.[] | select(.pull_request | not)] | length')" -ge 3 ] \
                && [ "$(printf '%s\n' "$FEAT" | grep -ciE '(close[sd]?|fix(es|ed)?|resolve[sd]?) #[0-9]')" -ge 3 ]; }
c_reviews()   { local ok=0 n a; while IFS=$'\t' read -r n _ a _; do [ -n "$n" ] || continue
                  if [ "$MODE" = solo ]; then [ -n "$(g "repos/$RR/pulls/$n/reviews" --jq '[.[].state] | join(" ")')" ] && ok=$((ok + 1))
                  else reviews "$n" "$a" | grep -qw APPROVED && ok=$((ok + 1)); fi
                done <<< "$FEAT"; [ "$ok" -ge "$([ "$MODE" = solo ] && echo 2 || echo 3)" ]; }
c_changes()   { raw "$RR" tests/test_sorting.py | grep -q 'def test_empty_list' || return 1
                [ "$MODE" = solo ] && return 0
                local n a; while IFS=$'\t' read -r n _ a _; do reviews "$n" "$a" | grep -qw CHANGES_REQUESTED && return 0; done <<< "$FEAT"; return 1; }
c_conflicts() { local d c; d=$(raw "$RR" deals.csv) && c=$(raw "$RR" CONTRIBUTORS.md) || return 1
                [ "$(printf '%s\n' "$d" | grep -cE '^OB-[0-9]{4},')" -ge 4 ] && [ "$(printf '%s\n' "$c" | grep -c '^- ')" -ge 4 ] \
                && ! printf '%s\n%s\n' "$d" "$c" | grep -qE '^(<{7}|>{7}|[|]{7}|={7})'; }
c_ci()        { [ "$(g "repos/$RR/actions/runs?branch=main&per_page=10" --jq '[.workflow_runs[] | select(.name == "test" and .status == "completed")][0].conclusion')" = success ]; }
c_release()   { [ "$(g "repos/$RR/releases/tags/v1.0.0" --jq .tag_name)" = v1.0.0 ]; }
c_mine()      { [ "$MODE" = solo ] || printf '%s\n' "$FEAT" | awk -F'\t' -v u="$GHUSER" 'tolower($3) == tolower(u)' | grep -q .; }
c_fixit()     { local br="chore/$GHUSER-gateway-config"
                if [ -n "$(g "repos/$RR/branches/$br" --jq .name)" ]; then ! g "repos/$RR/contents/settings.env?ref=$br" --jq .name >/dev/null && raw "$RR" .gitignore "$br" | grep -qx '\*\.env'
                else raw "$RR" .gitignore | grep -qx '\*\.env'; fi; }
c_incident()  { incident "$DIR/incident.md"; }
c_extension() { raw "$RR" .gitattributes | grep -q 'merge=union' || raw "$RR" .github/ISSUE_TEMPLATE/new_deal.yml | grep -q 'name: New deal'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER"
line "──────────────────────────────────────────────────────────────────────"
line "Project: $RR · mode: $MODE"
check 10 core    "Public repo; ruleset: PR, check, no force/delete"  "Part A: A1–A2 (group: 1 approval)" c_repo
check 5  core    "Three people on the project"                       "Part A3 / B1 (solo: teammates.sh)" c_team
check 10 core    "Three issues closed by merged PRs (Closes #N)"     "Parts B and D" c_issues
check 10 core    "Every feature PR reviewed by someone else"         "Part C (solo: your comments)" c_reviews
check 10 core    "A change requested and made (empty-list test)"     "Part C" c_changes
check 15 core    "Conflicts resolved: 4 deals, 3 contributors"       "Part D: keep everyone's lines" c_conflicts
check 5  core    "test workflow green on main"                        "Parts D–E" c_ci
check 10 core    "Release v1.0.0 published"                          "Part E" c_release
check 5  core    "You authored a merged feature PR"                  "Part B: your own issue" c_mine
check 5  core    "settings.env gone from your branch, *.env ignored" "Part F" c_fixit
check 15 core    "incident.md has Symptom, Cause and Fix"            "Part F: fill in all three lines" c_incident
check 5  stretch "An extension: merge=union or the new-deal form"    "Homework: E1 or E2" c_extension
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0407/verify.sh.tmp ~/codekerdos/labs/0407/verify.sh && chmod +x ~/codekerdos/labs/0407/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0407/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0407/verify.sh
```

| Check | Points |
|---|---|
| Repository, ruleset, team, issues | 25 |
| Reviews and the requested change | 20 |
| Conflicts resolved, green CI, release, your PR | 35 |
| Fix-it result | 5 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the extension is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0407/verify-result.txt` (group, and solo if you did the homework)
2. `incident.md` from `~/codekerdos/labs/0407`
3. The URLs of the repository and of the `v1.0.0` release

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `make-starter.sh: OWNER: set OWNER in env.sh` | Step 1 skipped | Add the `export MODE=… OWNER=… PROJ=… ROLE=…` line |
| `HTTP 404` on `collaborators/<login>` | Typo in the login, or you aren't the owner | Check the spelling on the person's GitHub profile |
| `gh issue create`: `could not assign user` | The teammate hasn't accepted the invitation yet | Accept first (B1), then rerun that one `gh issue create` |
| `Can not approve your own pull request` | You're the author | Ask your assigned reviewer; solo uses `--comment` |
| PR says *Review required* after you pushed | Stale approvals are dismissed on every push | Ask for a fresh approval |
| PR says *Required status check "test" is expected* | The workflow hasn't run on this PR yet | Wait for it (`gh pr checks --watch`); push an empty commit if it never starts: `git commit --allow-empty -m "ci: trigger"` |
| `git merge origin/main` says *Already up to date* | You didn't fetch, or nothing was merged yet | `git fetch origin` first; wait until the PR before yours is merged |
| `./test.sh` says `conflict markers found` | A marker line is left | `grep -n '^[<>=\|]\{7\}' CONTRIBUTORS.md deals.csv` and delete them |
| `fixit.sh`: *already exists on GitHub* | You ran it before | Continue with the questions |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep the repositories: they're your teamwork evidence for interviews. Your local `settings.env` holds only a fake key; delete it anyway:

```bash
source ~/codekerdos/labs/0407/env.sh
rm -f ~/codekerdos/labs/0407/"$PROJ"/settings.env
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A team repository needs **structure before code**: collaborators, a ruleset (reviews, checks, no force push), CONTRIBUTING rules, assigned
  issues.
- One issue → one branch → one PR with `Closes #N` and a named reviewer; reviews approve or **request changes**, and authors answer with commits.
- Conflicts appear on **shared files**; the PR author resolves them by merging `main` into the branch, keeping everyone's work, then gets a
  fresh approval.
- CI is a teammate too: Ravi's own validator stopped his typo from merging.
- A pushed secret is an incident even on a branch: rotate first, then remove it (`git rm --cached`, `--amend`, `--force-with-lease` on your
  own branch only).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Inviting collaborators to a personal repository](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-access-to-your-personal-repositories/inviting-collaborators-to-a-personal-repository)
- [Resolving a merge conflict using the command line](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/resolving-a-merge-conflict-using-the-command-line)
- [Reviewing proposed changes in a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/reviewing-proposed-changes-in-a-pull-request)
- [git push --force-with-lease](https://git-scm.com/docs/git-push#Documentation/git-push.txt---force-with-leaseltrefnamegt) · [gitattributes: merge=union](https://git-scm.com/docs/gitattributes#_built_in_merge_drivers)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** the 📝 [Phase 4 assignment: implement a branching strategy](assignment-phase-4-branching-strategy.md), then Phase 5 — CI/CD.
