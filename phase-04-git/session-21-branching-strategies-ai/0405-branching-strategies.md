# 0405 — Branching Strategies: GitFlow, GitHub Flow and Trunk-Based Development

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 4 · Git & Source Control | 21 · Branching Strategies & AI Insight | ⭐ Core 60 min · 🚀 Stretch 5 min | 🟢 Free | Git, GitHub, GitHub CLI (`gh`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Branches are cheap; **agreeing how to use them** is the hard part. A **branching strategy** is a team's contract: which long-lived
branches exist, where new work starts, how a release is cut, and how an urgent fix reaches production **and** doesn't get lost
afterwards. Three strategies cover almost every team you'll join:

| Strategy | Long-lived branches | Releases | Best for |
|---|---|---|---|
| **GitFlow** | `main` (= production) + `develop` (= next release) | `release/x.y.z` branches, tags `vX.Y.Z`; `hotfix/x.y.z` from `main` | Versioned products: mobile apps, installed software, several versions in support |
| **GitHub Flow** | `main` only | Every merged PR is deployable; deploy after merge | Web apps and internal tools with one live version |
| **Trunk-based development** | `main` ("trunk") only, tiny branches (hours) or direct commits | Continuous; unfinished features hidden behind **feature flags**; release tags as snapshots | High-performing teams with strong CI that deploy many times a day |

> 💡 **Analogy:** GitFlow is a **publishing house**: the next edition is edited separately, printed on a fixed date, and errata for the
> current edition are printed as a correction slip that must also go into the next edition. Trunk-based is a **live news site**:
> stories go up the moment they're ready, and a story not ready for readers is published **hidden** until someone flips it on.

![Branching strategies: GitFlow with main, develop, feature, release and hotfix branches, tags v1.4.0 and v1.4.1, and the hotfix merged back into develop; trunk-based development with short-lived branches merged into main several times a day, a feature flag hiding unfinished work, and release tags as snapshots](images/0405-branching-strategies.svg)

### Your scenario

> 🎫 **Ticket OB-4050 · from Meera:** "Two teams, two rhythms. The **mobile app** ships every two weeks through the app stores and
> must patch the live version while the next one is in testing: run one GitFlow cycle on it. The **storefront** deploys all day:
> show me trunk-based with a feature flag and a tagged release. And payments has a mystery: a bug fixed last month is back."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Run a full GitFlow cycle: `develop`, feature branches, a release branch, an annotated tag, a hotfix, and the back-merges
- Explain why GitFlow uses `--no-ff` merges and annotated tags
- Ship unfinished work safely in trunk-based development with a feature flag, and publish a GitHub release
- Choose a strategy for a team from its release rhythm, its support needs and its CI maturity
- Diagnose a regression caused by a hotfix that never reached `develop`, and repair the release

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0402](../session-19-git-core/0402-branches-merges-conflicts.md) | Merges, `--no-ff`, conflicts |
| [0404](../session-20-github-collaboration/0404-pull-requests-issues-reviews.md) | `ob-storefront` on GitHub with the `protect-main` ruleset, squash merges |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0405
cat > ~/codekerdos/labs/0405/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0405 — Start here. Builds the mobile-app repository (GitFlow practice) and the payments repository (Fix-it), clones
# or updates ob-storefront, and writes env.sh and strategy.md. Safe to run again: existing repositories are kept.
set -euo pipefail
W="$HOME/codekerdos/labs/0405"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
REPO="$GHUSER/ob-storefront"
gh repo view "$REPO" --json name >/dev/null 2>&1 || { echo "  ✖ $REPO not found on GitHub → labs 0403 and 0404"; exit 1; }
as() {   # as "<name>" "<date>" <git args…>   → run git as a teammate, at a fixed date
  local n=$1 d=$2; shift 2
  local e; e="$(printf '%s' "${n%% *}" | tr 'A-Z' 'a-z')@orbitbazaar.example"
  GIT_AUTHOR_NAME="$n" GIT_AUTHOR_EMAIL="$e" GIT_AUTHOR_DATE="$d" \
  GIT_COMMITTER_NAME="$n" GIT_COMMITTER_EMAIL="$e" GIT_COMMITTER_DATE="$d" git -c commit.gpgsign=false -c tag.gpgsign=false "$@"
}
if [ -d ob-mobile/.git ]; then ok "ob-mobile already exists: keeping your work"; else
  mkdir -p ob-mobile/app && cd ob-mobile && git init -q -b main
  echo "1.3.0" > VERSION
  printf '# Changelog\n\n## 1.3.0\n- Order history screen\n' > CHANGELOG.md
  printf 'DARK_MODE = False\nDARK_CONTRAST = 3.0\n' > app/settings.py
  printf 'def latest(orders):\n    """The most recent order (orders are newest first)."""\n    return orders[0]\n' > app/orders.py
  printf '#!/usr/bin/env bash\ncd "$(dirname "$0")"\npython3 -m py_compile app/*.py && grep -Eqx "[0-9]+\\.[0-9]+\\.[0-9]+" VERSION && echo "checks OK"\n' > test.sh
  chmod +x test.sh; printf '__pycache__/\n' > .gitignore
  git add -A && as "Meera Iyer" "2026-11-30T10:00:00+05:30" commit -q -m "Release 1.3.0"
  as "Meera Iyer" "2026-11-30T10:05:00+05:30" tag -a v1.3.0 -m "Release 1.3.0"
  cd "$W"; ok "ob-mobile: main at v1.3.0 (no develop yet)"
fi
if [ -d ob-payments/.git ]; then ok "ob-payments already exists: keeping your work"; else
  mkdir -p ob-payments && cd ob-payments && git init -q -b main
  echo "2.3.0" > VERSION
  printf 'def with_gst(amount):\n    """Price including 18%% GST, in rupees and paise."""\n    return int(amount * 1.18 * 100) / 100\n' > gst.py
  printf '#!/usr/bin/env bash\ncd "$(dirname "$0")"\npython3 -c "from gst import with_gst; assert with_gst(99.99) == 117.99, with_gst(99.99)" && echo "checks OK"\n' > test.sh
  chmod +x test.sh; printf '__pycache__/\n' > .gitignore
  git add -A && as "Meera Iyer" "2026-10-01T10:00:00+05:30" commit -q -m "Release 2.3.0"
  as "Meera Iyer" "2026-10-01T10:05:00+05:30" tag -a v2.3.0 -m "Release 2.3.0"
  git branch develop
  git switch -q -c feature/upi-autopay develop
  printf 'def autopay_allowed(amount):\n    return amount <= 15000\n' > upi.py
  git add -A && as "Asha Verma" "2026-10-06T11:00:00+05:30" commit -q -m "OB-4071: UPI autopay limit"
  git switch -q develop && as "Asha Verma" "2026-10-06T12:00:00+05:30" merge -q --no-ff --no-edit feature/upi-autopay && git branch -q -d feature/upi-autopay
  git switch -q -c hotfix/2.3.1 v2.3.0
  sed -i 's|    return int(amount \* 1.18 \* 100) / 100|    return round(amount * 1.18, 2)|' gst.py && echo "2.3.1" > VERSION
  git add -A && as "Ravi Kumar" "2026-10-09T18:30:00+05:30" commit -q -m "OB-4072: GST rounding (₹117.98 instead of ₹117.99)"
  git switch -q main && as "Ravi Kumar" "2026-10-09T19:00:00+05:30" merge -q --no-ff -m "Hotfix 2.3.1" hotfix/2.3.1
  as "Ravi Kumar" "2026-10-09T19:05:00+05:30" tag -a v2.3.1 -m "Hotfix 2.3.1" && git branch -q -d hotfix/2.3.1
  git switch -q -c feature/refund-api develop
  printf 'def refund(amount, reason):\n    return {"amount": amount, "reason": reason}\n' > refunds.py
  git add -A && as "Asha Verma" "2026-10-20T11:00:00+05:30" commit -q -m "OB-4073: refund API"
  git switch -q develop && as "Asha Verma" "2026-10-20T12:00:00+05:30" merge -q --no-ff --no-edit feature/refund-api && git branch -q -d feature/refund-api
  git switch -q -c release/2.4.0 develop && echo "2.4.0" > VERSION
  git add -A && as "Meera Iyer" "2026-11-02T10:00:00+05:30" commit -q -m "OB-4074: bump version to 2.4.0"
  cd "$W"; ok "ob-payments: main at v2.3.1, develop, release/2.4.0 in QA"
fi
if [ -d ob-storefront/.git ]; then
  git -C ob-storefront switch -q main && git -C ob-storefront pull -q --ff-only && ok "ob-storefront updated from GitHub"
else
  gh repo clone "$REPO" ob-storefront -- -q && ok "cloned $REPO"
fi
touch env.sh; grep -q '^export REPO=' env.sh || echo "export REPO=$REPO GHUSER=$GHUSER" >> env.sh
[ -f strategy.md ] || cat > strategy.md <<'EOF'
team-1: <trunk-based | github-flow | gitflow>
reason-1: <one line>
team-2: <trunk-based | github-flow | gitflow>
reason-2: <one line>
team-3: <trunk-based | github-flow | gitflow>
reason-3: <one line>
team-4: <trunk-based | github-flow | gitflow>
reason-4: <one line>
EOF
ok "env.sh, strategy.md"
echo "READY — run: source ~/codekerdos/labs/0405/env.sh && cd ~/codekerdos/labs/0405"
START_SH
mv ~/codekerdos/labs/0405/start-lab.sh.tmp ~/codekerdos/labs/0405/start-lab.sh && chmod +x ~/codekerdos/labs/0405/start-lab.sh && ~/codekerdos/labs/0405/start-lab.sh
```

</details>

```bash
cd ~/codekerdos/labs/0405/ob-mobile
git log --oneline --decorate
cat VERSION
```

✅ **Checkpoint:** `READY`; one commit `(HEAD -> main, tag: v1.3.0) Release 1.3.0`; `VERSION` is `1.3.0`.

---

## Part A — GitFlow on the Mobile App

### ⭐ Step 1 — The `develop` Branch

```bash
cd ~/codekerdos/labs/0405/ob-mobile
git switch -c develop main
git branch
```

**🔍 GitFlow's two permanent branches**

| Branch | Holds | Who merges into it |
|---|---|---|
| `main` | Exactly what's in production; **every commit is a release or a hotfix, and is tagged** | Only release and hotfix branches |
| `develop` | The next release, integrated and tested | Feature branches (by PR), plus back-merges from release and hotfix |

✅ **Checkpoint:** `* develop` and `main`.

---

### ⭐ Step 2 — Two Features, Merged With `--no-ff`

```bash
cd ~/codekerdos/labs/0405/ob-mobile
git switch -c feature/OB-4051-dark-mode develop
sed -i 's/^DARK_MODE = False$/DARK_MODE = True/' app/settings.py
git commit -am "OB-4051: dark mode switch"
git switch develop
git merge --no-ff --no-edit feature/OB-4051-dark-mode
git branch -d feature/OB-4051-dark-mode
git switch -c feature/OB-4052-order-tracking develop
printf 'def tracking_url(order_id):\n    return f"https://track.orbitbazaar.example/{order_id}"\n' > app/tracking.py
git add app/tracking.py
git commit -m "OB-4052: order tracking link"
git switch develop
git merge --no-ff --no-edit feature/OB-4052-order-tracking
git branch -d feature/OB-4052-order-tracking
git log --oneline --graph -6
```

**🔍 Why `--no-ff`:** without it, a one-commit feature would fast-forward and vanish into a straight line. With it, every feature
leaves a **merge commit** (`Merge branch 'feature/OB-4051-dark-mode' into develop`): `git log --merges` lists what went into each
release, and reverting a whole feature is one `git revert -m 1 <merge>`. (On GitHub this is the PR's *Create a merge commit* option.)

✅ **Checkpoint:** the graph shows two bubbles merged into `develop` with `Merge branch 'feature/OB-4051-dark-mode' into develop` and
`Merge branch 'feature/OB-4052-order-tracking' into develop`.

---

### ⭐ Step 3 — Cut, Stabilise and Finish Release 1.4.0

```bash
cd ~/codekerdos/labs/0405/ob-mobile
git switch -c release/1.4.0 develop
echo "1.4.0" > VERSION
printf '\n## 1.4.0\n- Dark mode (OB-4051)\n- Order tracking link (OB-4052)\n' >> CHANGELOG.md
git commit -am "OB-4053: version 1.4.0 and changelog"
sed -i 's/^DARK_CONTRAST = 3.0$/DARK_CONTRAST = 4.5/' app/settings.py
git commit -am "OB-4054: dark mode contrast fix from QA"
./test.sh
git switch main
git merge --no-ff -m "Release 1.4.0" release/1.4.0
git tag -a v1.4.0 -m "Release 1.4.0"
git switch develop
git merge --no-ff -m "Merge release/1.4.0 back into develop" release/1.4.0
git branch -d release/1.4.0
git tag -n
```

**🔍 The release branch**

| Moment | What happens | Why |
|---|---|---|
| Cut `release/1.4.0` from `develop` | The release is **frozen**: new features keep landing on `develop` | QA tests a stable target for days (app-store review) |
| Commits on the release branch | Only version bumps, changelog and **fixes** found in QA | Nothing new sneaks into the release |
| Merge into `main` + `git tag -a v1.4.0` | Production now = 1.4.0; the annotated tag records who, when and why | Builds and app-store uploads come from the tag |
| Merge back into `develop` | QA fixes (OB-4054) also reach the next release | Otherwise 1.5.0 would bring the bug back |

> 💡 **Semantic versioning** `MAJOR.MINOR.PATCH`: `1.4.0` adds features (minor), `1.4.1` only fixes (patch), `2.0.0` breaks
> compatibility (major). **Annotated** tags (`-a`) store a tagger, a date and a message; release tooling (and `git describe`) expects them.

✅ **Checkpoint:** `checks OK`; `git tag -n` lists `v1.3.0 Release 1.3.0` and `v1.4.0 Release 1.4.0`.

---

### ⭐ Step 4 — Hotfix 1.4.1, and the Back-Merge Nobody May Forget

> 🎫 **Ticket OB-4055 · from support, 1.4.0 is live:** "The app crashes for new customers who have no orders yet."

```bash
cd ~/codekerdos/labs/0405/ob-mobile
git switch -c hotfix/1.4.1 v1.4.0
sed -i 's/^    return orders\[0\]$/    return orders[0] if orders else None/' app/orders.py
echo "1.4.1" > VERSION
git commit -am "OB-4055: no crash when a customer has no orders"
./test.sh
git switch main
git merge --no-ff -m "Hotfix 1.4.1" hotfix/1.4.1
git tag -a v1.4.1 -m "Hotfix 1.4.1"
git switch develop
git merge --no-ff -m "Merge hotfix/1.4.1 back into develop" hotfix/1.4.1
git branch -d hotfix/1.4.1
git log --oneline --graph --all --decorate -16 | tee ~/codekerdos/labs/0405/gitflow-graph.txt
```

**🔍 The hotfix rule:** a hotfix starts from the **production tag** (not `develop`, which contains unreleased features), is merged into
`main` and tagged, and is then merged into `develop`, or into the **current release branch** if one is open. Skip that last merge and
the next release ships the bug again. That's exactly the Fix-it.

✅ **Checkpoint:** the graph shows `tag: v1.4.0` and `tag: v1.4.1` on `main`, and `develop` containing both the release and the hotfix
merges; `git -C ~/codekerdos/labs/0405/ob-mobile branch` lists only `develop` and `main`.

---

## Part B — Trunk-Based on the Storefront

### ⭐ Step 5 — Dark-Launch a Feature Behind a Flag, Tag a Release, Flip the Flag

> 🎫 **Ticket OB-4056:** "Wishlist button: ship the code today, but customers must not see it until marketing says go."

```bash
source ~/codekerdos/labs/0405/env.sh && cd ~/codekerdos/labs/0405/ob-storefront
git switch main && git pull --ff-only
git switch -c feat/OB-4056-wishlist-flag
cat > src/flags.py <<'EOF'
"""Feature flags: ship code dark, turn features on without a deploy."""

FLAGS = {"wishlist": False}


def enabled(name):
    return FLAGS.get(name, False)
EOF
cat > src/wishlist.py <<'EOF'
from flags import enabled


def wishlist_button(sku):
    """HTML for the wishlist button, or nothing while the feature is off."""
    if not enabled("wishlist"):
        return ""
    return f'<button data-sku="{sku}">♡ Save</button>'
EOF
cat > tests/test_wishlist.py <<'EOF'
import pathlib
import sys
import unittest

sys.path.insert(0, str(pathlib.Path(__file__).resolve().parent.parent / "src"))
import flags  # noqa: E402
import wishlist  # noqa: E402


class WishlistTest(unittest.TestCase):
    def test_button_follows_the_flag(self):
        flags.FLAGS["wishlist"] = False
        self.assertEqual(wishlist.wishlist_button("OB-1001"), "")
        flags.FLAGS["wishlist"] = True
        self.assertIn("OB-1001", wishlist.wishlist_button("OB-1001"))
EOF
./test.sh
git add -A
git commit -m "OB-4056: wishlist button behind a feature flag (off)"
git push -u origin HEAD
gh pr create --fill
gh pr merge --squash --delete-branch
git switch main && git pull --ff-only
gh release create v1.0.0 --target main --title "Storefront v1.0.0" --generate-notes
gh release view v1.0.0 --json tagName,name,isDraft
```

Marketing says go. Turning the feature on is a **one-line PR**, no code change:

```bash
source ~/codekerdos/labs/0405/env.sh && cd ~/codekerdos/labs/0405/ob-storefront
git switch -c feat/OB-4057-enable-wishlist
sed -i 's/^FLAGS = {"wishlist": False}$/FLAGS = {"wishlist": True}/' src/flags.py
./test.sh
git commit -am "OB-4057: turn the wishlist on"
git push -u origin HEAD
gh pr create --fill
gh pr merge --squash --delete-branch
git switch main && git pull --ff-only
git log --oneline -4
```

**🔍 Trunk-based in one table**

| Practice | Today |
|---|---|
| Branches live hours, not weeks | Each branch existed for minutes and was merged the same day |
| Unfinished or unreleased work hides behind a **flag** | The button merged with `wishlist: False`: in production, invisible |
| Release = a tag on `main` | `gh release create v1.0.0 --generate-notes` lists the merged PRs since the last release |
| Turning a feature on (or off, in an emergency) is a config change | OB-4057 flipped one value; turning it off again would be one more |

✅ **Checkpoint:** 8 tests `OK` both times (9 if you did 0404's stretch); the release shows `"tagName": "v1.0.0"`, `"isDraft": false`; `main` ends with `OB-4057:
turn the wishlist on (#…)` and `OB-4056: wishlist button behind a feature flag (off) (#…)`. 👀 On GitHub, **Releases → Storefront
v1.0.0** shows the generated notes.

---

## Part C — Choosing

### ⭐ Step 6 — Pick a Strategy for Four Teams

| Team | Situation |
|---|---|
| 1 | Orbit Bazaar storefront: 8 developers, strong automated tests, deploys to production ~10 times a day, uses feature flags |
| 2 | Orbit Bazaar mobile app: releases every 2 weeks through app-store review (1–3 days); must patch the live version while the next one is in QA |
| 3 | Internal admin tool: 3 developers, one live version, deploys after each merged PR, no release schedule |
| 4 | On-premises software sold to banks: customers run versions 3.x and 4.x and need security patches on both for two years |

```bash
nano ~/codekerdos/labs/0405/strategy.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>strategy.md</code></summary>

```bash
cat > ~/codekerdos/labs/0405/strategy.md <<'EOF'
team-1: trunk-based
reason-1: many deploys a day, strong tests and feature flags: tiny branches merged to main within hours, release tags as snapshots
team-2: gitflow
reason-2: versioned releases with a multi-day store review, and the live version must be hotfixed while the next release is in QA
team-3: github-flow
reason-3: one live version and deploy-on-merge: main plus short feature branches and PRs is all it needs
team-4: gitflow
reason-4: several versions supported for years: release branches per version and hotfixes merged into each supported line
EOF
cat ~/codekerdos/labs/0405/strategy.md
```

| Question to ask | Points to |
|---|---|
| How many **live versions** must be supported? | One → GitHub Flow or trunk-based; several → GitFlow (release/support branches) |
| How often do you **deploy**? | Many times a day → trunk-based; per merged PR → GitHub Flow; on a schedule → GitFlow |
| How strong are **tests and CI**? | Trunk-based needs excellent automated tests, because `main` is always releasable |
| Is there an **external gate** (app store, customer upgrade windows)? | Release branches give QA a frozen target |

</details>

✅ **Checkpoint:** four `team-N:` lines with one of the three names each, four one-line reasons, no `<…>` left.

---

### 🚀 Step 7 — Release Notes From Tags  ·  *stretch*

```bash
cd ~/codekerdos/labs/0405/ob-mobile
git describe --tags main
git log --oneline --no-merges v1.4.0..v1.4.1 | tee ~/codekerdos/labs/0405/changelog-1.4.1.txt
git log --oneline --merges v1.3.0..v1.4.0
```

✅ **Checkpoint:** `git describe` prints `v1.4.1`; `changelog-1.4.1.txt` lists `OB-4055: no crash when a customer has no orders`; the
last command lists the two feature merges and the release merge: the raw material for release notes.

---

## 🧪 Fix-it: "The GST Bug Is Back in 2.4.0"  ·  ~12 min

> 🎫 **Incident OB-4075 · from QA:** "Release 2.4.0 (in QA) shows GST on ₹99.99 as ₹117.98 again. Ravi fixed that last month in
> hotfix 2.3.1, and production 2.3.1 is correct. How can the bug be back?"

```bash
cd ~/codekerdos/labs/0405/ob-payments
git branch
git log --oneline --graph --all --decorate
./test.sh
```

1. Is the 2.3.1 fix contained in `release/2.4.0`? Prove it with one Git command, and list the commits it's missing.
2. Which GitFlow step was skipped?
3. Repair it: release 2.4.0 must contain the fix and pass its checks. Then finish the release properly (merge to `main`, annotated tag
   `v2.4.0`, back-merge, delete the branch), and prove `develop` has the fix too.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. Ask Git whether the tag is an ancestor of the release branch, and list what's missing:

```bash
cd ~/codekerdos/labs/0405/ob-payments
git merge-base --is-ancestor v2.3.1 release/2.4.0 && echo "fix included" || echo "fix MISSING"
git log --oneline release/2.4.0..v2.3.1
```

   `fix MISSING`; the second command lists `Hotfix 2.3.1` and `OB-4072: GST rounding (₹117.98 instead of ₹117.99)`: commits reachable
   from `v2.3.1` but not from the release.

2. Hotfix 2.3.1 was merged into `main` and tagged, but **never merged back into `develop`**. `release/2.4.0` was cut from `develop`
   later, so it still has the old `gst.py`. (When a release branch is already open, the hotfix goes into that release branch.)

3. Merge the hotfix tag into the open release. Both sides changed `VERSION` (`2.3.1` vs `2.4.0`): keep the release's `2.4.0`:

```bash
cd ~/codekerdos/labs/0405/ob-payments
git switch release/2.4.0
git merge --no-ff -m "Merge hotfix 2.3.1 into release/2.4.0" v2.3.1
git checkout --ours VERSION
git add VERSION
git commit --no-edit
cat VERSION
./test.sh
```

   `CONFLICT (content): Merge conflict in VERSION`, resolved with `--ours` (the branch you're on); `2.4.0`; `checks OK`. Now finish
   the release:

```bash
cd ~/codekerdos/labs/0405/ob-payments
git switch main
git merge --no-ff -m "Release 2.4.0" release/2.4.0
git tag -a v2.4.0 -m "Release 2.4.0"
git switch develop
git merge --no-ff -m "Merge release/2.4.0 back into develop" release/2.4.0
git branch -d release/2.4.0
git merge-base --is-ancestor v2.3.1 develop && echo "develop has the fix"
./test.sh
git log --oneline --graph --decorate -10
```

   `develop has the fix`, `checks OK`, and the graph shows `tag: v2.4.0` on `main` with the hotfix inside it.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0405/incident.md <<'EOF'
Symptom: <what QA saw in 2.4.0>
Cause:   <which step was skipped, and the proof>
Fix:     <the merges and tag, and the proof>
EOF
nano ~/codekerdos/labs/0405/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0405/incident.md <<'EOF'
Symptom: release/2.4.0 computed GST on 99.99 as 117.98 again (test.sh failed), although production 2.3.1 was correct
Cause:   hotfix 2.3.1 was merged to main and tagged but never merged back into develop; release/2.4.0 was cut from develop (merge-base --is-ancestor v2.3.1 release/2.4.0 = no)
Fix:     merged v2.3.1 into release/2.4.0 (kept VERSION 2.4.0), test.sh OK, merged to main, tagged v2.4.0, merged back into develop, deleted the release branch; develop contains v2.3.1
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0405/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Most web teams run **GitHub Flow or trunk-based** development; GitFlow survives where versions are shipped (mobile, embedded,
  on-premises) and is often simplified (no `develop`: release branches cut from `main`).
- The DORA research links short-lived branches, small batches and continuous integration with faster, safer delivery; long-lived
  branches correlate with painful merges and slower recovery.
- Feature flags are managed by services (LaunchDarkly, Unleash, AWS AppConfig) that flip features per user group without a deploy,
  and stale flags are removed as tech debt.
- Releases are created by pipelines from tags (Phase 5): the tag triggers the build, the tests and the upload.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0405
cat > ~/codekerdos/labs/0405/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0405 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0405/verify-result.txt for submission.
# Read-only: it reads your Git repositories and your GitHub account through the GitHub API; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0405; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
M="$DIR/ob-mobile"; P="$DIR/ob-payments"; REPO="$GHUSER/ob-storefront"
merges() { git -C "$1" log "$2" --merges --format=%s 2>/dev/null; }
anc()    { git -C "$1" merge-base --is-ancestor "$2" "$3" 2>/dev/null; }
annot()  { [ "$(git -C "$1" cat-file -t "$2" 2>/dev/null)" = tag ]; }
PRS=$(g "repos/$REPO/pulls?state=closed&per_page=100" --jq '.[] | select(.merged_at != null) | .title')
c_features() { merges "$M" develop | grep -qx "Merge branch 'feature/OB-4051-dark-mode' into develop" \
               && merges "$M" develop | grep -qx "Merge branch 'feature/OB-4052-order-tracking' into develop"; }
c_release()  { annot "$M" v1.4.0 && [ "$(git -C "$M" show v1.4.0:VERSION)" = 1.4.0 ] && [ "$(git -C "$M" log -1 --format=%s 'v1.4.0^{commit}')" = "Release 1.4.0" ] \
               && git -C "$M" show v1.4.0:app/settings.py | grep -qx 'DARK_CONTRAST = 4.5' && anc "$M" v1.4.0 develop; }
c_hotfix()   { annot "$M" v1.4.1 && [ "$(git -C "$M" show main:VERSION)" = 1.4.1 ] && anc "$M" 'v1.4.1^2' develop \
               && git -C "$M" show develop:app/orders.py | grep -q 'if orders else None'; }   # v1.4.1^2 = the hotfix commit
c_clean()    { [ -d "$M/.git" ] && ! git -C "$M" branch --format='%(refname:short)' | grep -qE '^(feature|release|hotfix)/'; }
c_graph()    { grep -q 'tag: v1.4.1' "$DIR/gitflow-graph.txt"; }
c_trunk()    { [ "$(g "repos/$REPO/releases/tags/v1.0.0" --jq .tag_name)" = v1.0.0 ] && raw "$REPO" src/flags.py | grep -q '"wishlist": True' \
               && printf '%s\n' "$PRS" | grep -q '^OB-4056: ' && printf '%s\n' "$PRS" | grep -q '^OB-4057: '; }
c_strategy() { local f="$DIR/strategy.md"; filled "$f" && grep -qx 'team-1: trunk-based' "$f" && grep -qx 'team-2: gitflow' "$f" \
               && grep -qx 'team-3: github-flow' "$f" && grep -qx 'team-4: gitflow' "$f" && [ "$(grep -cE '^reason-[1-4]: .{10,}' "$f")" -eq 4 ]; }
c_payments() { annot "$P" v2.4.0 && anc "$P" v2.3.1 v2.4.0 && anc "$P" v2.3.1 develop && [ "$(git -C "$P" show v2.4.0:VERSION)" = 2.4.0 ] \
               && git -C "$P" show v2.4.0:gst.py | grep -q 'round(amount \* 1.18, 2)' && ! git -C "$P" rev-parse -q --verify release/2.4.0 >/dev/null; }
c_incident() { incident "$DIR/incident.md"; }
c_notes()    { grep -q 'OB-4055' "$DIR/changelog-1.4.1.txt"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "ob-mobile: two --no-ff feature merges on develop" "Step 2" c_features
check 10 core    "v1.4.0: annotated, VERSION, QA fix, in develop"   "Step 3" c_release
check 10 core    "v1.4.1: annotated, on main, merged into develop"  "Step 4" c_hotfix
check 5  core    "No feature/release/hotfix branches left"          "Steps 2–4: git branch -d" c_clean
check 5  core    "gitflow-graph.txt shows v1.4.1"                   "Step 4: … | tee gitflow-graph.txt" c_graph
check 15 core    "Storefront: flag PRs, release v1.0.0, flag on"    "Step 5" c_trunk
check 10 core    "strategy.md: four right choices with reasons"     "Step 6" c_strategy
check 20 core    "Payments: v2.4.0 contains hotfix 2.3.1"           "Fix-it: merge v2.3.1 into release/2.4.0, finish the release" c_payments
check 15 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 5  stretch "changelog-1.4.1.txt lists OB-4055"                "Step 7" c_notes
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0405/verify.sh.tmp ~/codekerdos/labs/0405/verify.sh && chmod +x ~/codekerdos/labs/0405/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0405/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0405/verify.sh
```

| Check | Points |
|---|---|
| The GitFlow cycle on `ob-mobile` | 40 |
| Trunk-based storefront and the strategy choices | 25 |
| The repaired payments release | 20 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0405/verify-result.txt`
2. `gitflow-graph.txt`, `strategy.md` and `incident.md` from `~/codekerdos/labs/0405`
3. The URL of your release: `https://github.com/<you>/ob-storefront/releases/tag/v1.0.0`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| An editor opens on `git tag -a` | `-m` missing | Save and close (nano: `Ctrl+O`, Enter, `Ctrl+X`), or rerun with `-m "…"` |
| `fatal: tag 'v1.4.0' already exists` | You ran the step twice | Fine; `git tag -n` shows it |
| The feature merge says `Fast-forward` | `--no-ff` was left out | `git reset --hard HEAD@{1}` on `develop` (only before pushing), then merge again with `--no-ff` |
| `error: The branch 'release/1.4.0' is not fully merged` | The back-merge into `develop` didn't happen | `git switch develop` and run the back-merge line, then delete |
| `gh release create`: `tag v1.0.0 exists` | An earlier attempt | `gh release view v1.0.0`; if it's a draft, `gh release edit v1.0.0 --draft=false` |
| `git push` of a branch is fine but `gh pr merge` is refused | A review conversation is open | Resolve it on GitHub (lab 0404) |
| Fix-it merge says `Already up to date` | The fix is already in (you ran it before) | Go on with finishing the release |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Nothing to delete. Keep `ob-mobile` and `ob-payments` as evidence; `ob-storefront` continues in lab 0406.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- **GitFlow**: `main` = production (tagged), `develop` = next release; features → `develop` (`--no-ff`); `release/x.y.z` freezes and
  stabilises; `hotfix/x.y.z` starts at the production tag and goes to `main` **and** `develop` (or the open release).
- **GitHub Flow**: `main` + short PR branches, deploy after merge. **Trunk-based**: tiny branches, many merges a day, feature flags,
  release tags as snapshots.
- Choose by: number of live versions, deploy frequency, CI strength, external release gates.
- `git merge-base --is-ancestor A B` and `git log B..A` prove whether a fix is in a branch.
- Annotated tags + semantic versions make releases traceable and automatable.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- The `git-flow` extension (`git flow feature start …`): it only wraps the commands you typed
- Release-branch trunk-based variants ("release from trunk" with cherry-picked fixes)
- Feature-flag services and flag clean-up
- Monorepos and their branching and release tooling

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow) · [Semantic Versioning 2.0.0](https://semver.org/)
- [Git Basics: Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging) · [git-merge-base](https://git-scm.com/docs/git-merge-base)
- [About releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases) · [Automatically generated release notes](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes)
- [Trunk-based development (DORA capability)](https://dora.dev/capabilities/trunk-based-development/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0406 — AI Insight: AI-Assisted Commits, PR Reviews and YAML](0406-ai-assisted-git.md)
