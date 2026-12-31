# 0402 — Branches, Merges and Conflicts

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 4 · Git & Source Control | 19 · Git Core | ⭐ Core 55 min · 🚀 Stretch 10 min | 🟢 Free: everything runs on your machine | Git, `nano`, Python 3 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Three people working on one `main` at the same time would overwrite each other. **Branches** let each change live on its own
line until it's ready; **merging** brings the lines back together. Most merges are automatic. When two people change the **same
lines**, Git stops and asks a human: a **merge conflict**. Conflicts aren't errors, they're questions, and resolving them calmly
is one of the most valued team skills.

| Idea | What it means | Today |
|---|---|---|
| **Branch** | A movable label pointing at a commit; new commits move it forward | `feature/OB-4024-festive-banner` |
| **`HEAD`** | Where you are now (usually: the branch you're on) | `git switch` moves it |
| **Fast-forward merge** | `main` hasn't moved: Git just slides the label forward, no new commit | `feature/wishlist` |
| **Three-way merge** | Both sides moved: Git combines them in a **merge commit** with two parents | `feature/coupon` |
| **Conflict** | Both sides changed the same lines: you write the final version | your banner vs Ravi's ₹699 |
| **Stash** | A shelf for unfinished changes while you switch branches | `git stash push -u` |
| **Rebase / cherry-pick** | Replay commits onto another base / copy one commit | the stretch step |

> 💡 **Analogy:** `main` is the **printed menu** of a restaurant. Each cook tries a new dish on a **separate tray** (branch).
> Dishes that don't touch each other go on the menu automatically (merge). When two cooks changed the **same dish**, the head
> chef tastes both and writes the final recipe (conflict resolution).

![Branches and merges: a fast-forward merge slides main to the tip of feature/wishlist; a three-way merge creates a merge commit with two parents for feature/coupon; a conflict happens when the festive banner branch and Ravi's free-delivery branch change the same line, and you write the final line before committing the merge](images/0402-branches-merges.svg)

### Your scenario

> 🎫 **Ticket OB-4020 · from Meera:** "Four branches are waiting: Asha's wishlist and coupons, Ravi's ₹699 free delivery and his
> footer. You're adding the festive-sale banner. Merge everything into `main` today, and keep the tests green."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Create, switch, list and delete branches; read the branch graph
- Tell a fast-forward merge from a three-way merge, and know when each happens
- Resolve a merge conflict: read the markers, write the final version, commit, test
- Park unfinished work with `git stash`
- Find and fix conflict markers that were committed, and block them with a pre-commit hook
- (Stretch) Rebase a branch and cherry-pick one commit

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0401](0401-commits-history-undo.md) | Identity, defaults (`merge.conflictstyle zdiff3`) and the undo toolkit |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0402
cat > ~/codekerdos/labs/0402/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0402 — Start here. Builds a fresh storefront repository with your teammates' branches, and the Fix-it replay
# script. Safe to run again: an existing repository is kept, never overwritten.
set -euo pipefail
W="$HOME/codekerdos/labs/0402"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v git >/dev/null || { echo "  ✖ git missing → sudo apt install -y git"; exit 1; }
command -v python3 >/dev/null || { echo "  ✖ python3 missing → sudo apt install -y python3"; exit 1; }
[ -n "$(git config --global user.name)" ] || { echo "  ✖ No Git identity → lab 0401, Step 1"; exit 1; }
as() {   # as "<name>" "<date>" <git args…>   → run git as a teammate, at a fixed date
  local n=$1 d=$2; shift 2
  local e; e="$(printf '%s' "${n%% *}" | tr 'A-Z' 'a-z')@orbitbazaar.example"
  GIT_AUTHOR_NAME="$n" GIT_AUTHOR_EMAIL="$e" GIT_AUTHOR_DATE="$d" \
  GIT_COMMITTER_NAME="$n" GIT_COMMITTER_EMAIL="$e" GIT_COMMITTER_DATE="$d" git -c commit.gpgsign=false "$@"
}
if [ -d ob-storefront/.git ]; then
  ok "ob-storefront already exists: keeping your work (to start over: rm -rf ~/codekerdos/labs/0402/ob-storefront)"
else
  mkdir -p ob-storefront/site ob-storefront/src ob-storefront/tests && cd ob-storefront
  git init -q -b main
  printf '# Orbit Bazaar storefront\n\nPrices in Rs, delivery rules in `src/cart.py`.\n\nRun `./test.sh` before every commit.\n' > README.md
  cat > site/index.html <<'EOF'
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Orbit Bazaar</title></head>
<body>
  <h1>Orbit Bazaar</h1>
  <p class="banner">Free delivery on orders over ₹799</p>
  <ul class="products">
    <li>Shoe 42 · ₹1,299</li>
    <li>Mug 7 · ₹349</li>
    <li>Lamp 3 · ₹899</li>
  </ul>
</body>
</html>
EOF
  cat > src/cart.py <<'EOF'
"""Orbit Bazaar cart: subtotal, delivery and total (amounts in rupees)."""

FREE_DELIVERY_FROM = 799   # orders of this amount or more ship free
DELIVERY_FEE = 49


def subtotal(items):
    """items: a list of (price, quantity) pairs."""
    return sum(price * qty for price, qty in items)


def delivery(amount):
    """Delivery fee for an order of this amount."""
    if amount >= FREE_DELIVERY_FROM:
        return 0
    return DELIVERY_FEE


def total(items):
    amount = subtotal(items)
    return amount + delivery(amount)
EOF
  cat > tests/test_cart.py <<'EOF'
import pathlib
import sys
import unittest

sys.path.insert(0, str(pathlib.Path(__file__).resolve().parent.parent / "src"))
import cart  # noqa: E402


class CartTest(unittest.TestCase):
    def test_subtotal(self):
        self.assertEqual(cart.subtotal([(499, 1), (150, 2)]), 799)

    def test_small_order_pays_delivery(self):
        self.assertEqual(cart.delivery(100), cart.DELIVERY_FEE)

    def test_free_delivery_at_threshold(self):
        self.assertEqual(cart.delivery(cart.FREE_DELIVERY_FROM), 0)

    def test_total_adds_delivery(self):
        self.assertEqual(cart.total([(100, 1)]), 100 + cart.DELIVERY_FEE)
EOF
  cat > test.sh <<'EOF'
#!/usr/bin/env bash
# Orbit Bazaar checks: no leftover conflict markers, then the unit tests.
cd "$(dirname "$0")"
if git grep -nE '^(<{7}|>{7}|[|]{7})( |$)|^={7}$' -- . ':!test.sh'; then echo "❌ conflict markers found"; exit 1; fi
python3 -m unittest discover -s tests -q
EOF
  chmod +x test.sh
  printf '.env\n__pycache__/\n*.log\n' > .gitignore
  git add -A && as "Meera Iyer" "2026-11-02T10:00:00+05:30" commit -q -m "OB-4001: storefront skeleton"
  echo '- Delivery: free from FREE_DELIVERY_FROM rupees, otherwise DELIVERY_FEE.' >> README.md
  git add -A && as "Asha Verma" "2026-11-05T15:20:00+05:30" commit -q -m "OB-4002: document the delivery rule"
  git branch feature/wishlist; git branch feature/coupon; git branch feature/free-delivery-699
  git branch feature/footer; git branch feature/experiments
  git switch -q feature/wishlist
  printf '<!doctype html>\n<html lang="en">\n<body>\n  <h1>Your wishlist</h1>\n  <p>Nothing saved yet.</p>\n</body>\n</html>\n' > site/wishlist.html
  git add -A && as "Asha Verma" "2026-11-06T11:00:00+05:30" commit -q -m "OB-4021: wishlist page"
  git switch -q feature/coupon
  cat >> src/cart.py <<'EOF'


COUPONS = {"FESTIVE10": 10, "WELCOME50": 50}   # code → rupees off


def apply_coupon(amount, code):
    """Amount after a coupon, never below zero."""
    return max(amount - COUPONS.get(code.upper(), 0), 0)
EOF
  cat >> tests/test_cart.py <<'EOF'


class CouponTest(unittest.TestCase):
    def test_coupon_is_case_insensitive(self):
        self.assertEqual(cart.apply_coupon(500, "festive10"), 490)

    def test_coupon_never_negative(self):
        self.assertEqual(cart.apply_coupon(20, "WELCOME50"), 0)
EOF
  git add -A && as "Asha Verma" "2026-11-07T12:30:00+05:30" commit -q -m "OB-4022: coupon codes"
  git switch -q feature/free-delivery-699
  sed -i 's/^FREE_DELIVERY_FROM = 799 /FREE_DELIVERY_FROM = 699 /' src/cart.py
  sed -i 's/orders over ₹799/orders over ₹699/' site/index.html
  git add -A && as "Ravi Kumar" "2026-11-08T16:10:00+05:30" commit -q -m "OB-4023: free delivery from ₹699"
  git switch -q feature/footer
  sed -i 's|^</body>$|  <footer>Help: support@orbitbazaar.example</footer>\n</body>|' site/index.html
  git add -A && as "Ravi Kumar" "2026-11-09T10:40:00+05:30" commit -q -m "OB-4025: footer with support email"
  git switch -q feature/experiments
  sed -i 's/Prices in Rs,/Prices in ₹,/' README.md
  git add -A && as "Asha Verma" "2026-11-10T09:15:00+05:30" commit -q -m "OB-4026: rupee sign in the README"
  printf 'body { background: #111; color: #eee; }\n' > site/dark.css
  git add -A && as "Asha Verma" "2026-11-10T09:45:00+05:30" commit -q -m "OB-4029: experimental dark theme"
  git switch -q main
  cd "$W"; ok "ob-storefront: main + 5 teammate branches"
fi
cat > fixit.sh <<'EOF'
#!/usr/bin/env bash
# Lab 0402 Fix-it: replays incident OB-4027 (a conflict "resolved" with git add -A).
set -euo pipefail
cd "$HOME/codekerdos/labs/0402/ob-storefront"
[ "$(git rev-parse --abbrev-ref HEAD)" = main ] || { echo "✖ Switch to main first: git switch main"; exit 1; }
git diff --quiet && git diff --cached --quiet || { echo "✖ You have uncommitted changes: commit them or git restore them first"; exit 1; }
if git log --format=%s | grep -q '^OB-4027'; then echo "✖ OB-4027 is already in main's history: nothing to replay"; exit 1; fi
who() { local n=$1; shift; local e; e="$(printf '%s' "${n%% *}" | tr 'A-Z' 'a-z')@orbitbazaar.example"
        GIT_AUTHOR_NAME="$n" GIT_AUTHOR_EMAIL="$e" GIT_COMMITTER_NAME="$n" GIT_COMMITTER_EMAIL="$e" git -c commit.gpgsign=false "$@"; }
git switch -q -c feature/delivery-fee-39
sed -i 's/^DELIVERY_FEE = .*/DELIVERY_FEE = 39/' src/cart.py
git add src/cart.py && who "Ravi Kumar" commit -q -m "OB-4027: delivery fee ₹39 (finance's final number)"
git switch -q main
sed -i 's/^DELIVERY_FEE = .*/DELIVERY_FEE = 45/' src/cart.py
git add src/cart.py && who "Meera Iyer" commit -q -m "OB-4027: delivery fee ₹45 (draft)"
echo "  (Ravi runs)  git merge feature/delivery-fee-39"
git merge feature/delivery-fee-39 >/dev/null 2>&1 || true
echo "  (Ravi runs)  git add -A && git commit --no-edit      ← 'the merge is stuck, this unsticks it'"
git add -u && who "Ravi Kumar" commit -q --no-edit
git branch -q -D feature/delivery-fee-39
git log --oneline -3
echo
./test.sh || true
echo "Incident replayed."
EOF
chmod +x fixit.sh
ok "fixit.sh (for the Fix-it)"
echo "READY — run: cd ~/codekerdos/labs/0402/ob-storefront"
START_SH
mv ~/codekerdos/labs/0402/start-lab.sh.tmp ~/codekerdos/labs/0402/start-lab.sh && chmod +x ~/codekerdos/labs/0402/start-lab.sh && ~/codekerdos/labs/0402/start-lab.sh
```

</details>

```bash
cd ~/codekerdos/labs/0402/ob-storefront
git branch
git log --oneline --graph --all
```

✅ **Checkpoint:** `READY`; `git branch` lists `feature/coupon`, `feature/experiments`, `feature/footer`,
`feature/free-delivery-699`, `feature/wishlist` and `* main`; the graph shows five branches leaving `main` after `OB-4002`.

---

### ⭐ Step 1 — Your Own Branch

> 🎫 **Ticket OB-4024 · from marketing:** "Banner text for the festive sale: *🎉 Festive sale: free delivery on orders over
> ₹799*."

```bash
cd ~/codekerdos/labs/0402/ob-storefront
git switch -c feature/OB-4024-festive-banner
sed -i 's|<p class="banner">Free delivery on orders over ₹799</p>|<p class="banner">🎉 Festive sale: free delivery on orders over ₹799</p>|' site/index.html
git commit -am "OB-4024: festive sale banner"
git log --oneline --graph --all -8
git switch main
grep banner site/index.html
git switch feature/OB-4024-festive-banner
grep banner site/index.html
git switch main
```

**🔍 Branch commands**

| Command | What it does |
|---|---|
| `git switch -c <name>` | Create a branch at the current commit **and** switch to it |
| `git switch <name>` | Move `HEAD` to that branch; the files change to match it |
| `git branch` · `git branch -a` | List local branches (`*` = current) · also remote ones (lab 0403) |
| `git commit -am "…"` | Stage all **tracked** modified files and commit (new files still need `git add`) |
| `git log --oneline --graph --all` | Every branch as a graph |

> 💡 **Branch names** say what and why: `feature/OB-4024-festive-banner`, `fix/OB-4041-search-case`, `hotfix/1.4.1`. The prefix
> groups them, the ticket links them. Lab 0405 makes this a team rule.

✅ **Checkpoint:** on `main` the banner says `Free delivery on orders over ₹799`; on your branch, `🎉 Festive sale: …`.

---

### ⭐ Step 2 — Fast-Forward Merge

```bash
cd ~/codekerdos/labs/0402/ob-storefront
git switch main
git merge feature/wishlist
git log --oneline --graph -3
```

`main` hasn't moved since `feature/wishlist` was created, so Git just slides `main` forward to the branch's commit: the output
says **`Fast-forward`** and there's no merge commit.

✅ **Checkpoint:** `Fast-forward`, `site/wishlist.html | 7 +++++++`, and `git log` shows `OB-4021: wishlist page` on top of
`main` with no merge commit.

---

### ⭐ Step 3 — Three-Way Merges

```bash
cd ~/codekerdos/labs/0402/ob-storefront
git merge --no-edit feature/coupon
git merge --no-edit feature/OB-4024-festive-banner
git log --oneline --graph -8
./test.sh
```

**🔍 Fast-forward vs three-way**

| | Fast-forward | Three-way |
|---|---|---|
| When | The target branch has **no** new commits since the branch started | **Both** sides have new commits |
| How | Move the label | Compare both tips with their common ancestor (the **merge base**), combine, write a **merge commit** with two parents |
| Output | `Fast-forward` | `Merge made by the 'ort' strategy.` |
| Force the other kind | `git merge --no-ff` always makes a merge commit (lab 0405 uses it) | `git merge --ff-only` refuses if a fast-forward isn't possible |

✅ **Checkpoint:** two `Merge made by the 'ort' strategy.` lines; the graph shows two merge commits (`Merge branch
'feature/coupon'`, `Merge branch 'feature/OB-4024-festive-banner'`); `./test.sh` runs 6 tests, `OK`.

---

### ⭐ Step 4 — Your First Merge Conflict

> 🎫 **From Meera:** "Ravi's ₹699 threshold is approved. Merge it, and the banner must say both: *🎉 Festive sale: free
> delivery on orders over ₹699*."

```bash
cd ~/codekerdos/labs/0402/ob-storefront
git merge feature/free-delivery-699
git status
git diff
```

Git merged `src/cart.py` by itself (Ravi changed the threshold, nobody else did) but stopped at `site/index.html`: **you** and
Ravi both changed the banner line. Look at the file:

```bash
grep -n -A7 '^<<<<<<<' site/index.html
```

```text
6:<<<<<<< HEAD
7-  <p class="banner">🎉 Festive sale: free delivery on orders over ₹799</p>
8-||||||| 4d1c2b9
9-  <p class="banner">Free delivery on orders over ₹799</p>
10-=======
11-  <p class="banner">Free delivery on orders over ₹699</p>
12->>>>>>> feature/free-delivery-699
```

**🔍 Reading the markers**

| Part | Means |
|---|---|
| `<<<<<<< HEAD` … `\|\|\|\|\|\|\|` | **Your side** (`main`, with your festive text) |
| `\|\|\|\|\|\|\|` … `=======` | The **original** line, from the merge base (shown thanks to `zdiff3`) |
| `=======` … `>>>>>>> feature/free-delivery-699` | **Their side** (Ravi's ₹699) |

Your job: replace the **whole block** (all marker lines included) with the one line Meera asked for. Open the file:

```bash
nano site/index.html
```

<details>
<summary>✅ <b>Click to view</b> — answer: the resolved banner, the commands, and how to finish the merge</summary>

Replace the seven lines from `<<<<<<< HEAD` to `>>>>>>> feature/free-delivery-699` with this single line (keep the two spaces of
indentation):

```html
  <p class="banner">🎉 Festive sale: free delivery on orders over ₹699</p>
```

Without an editor, the same edit in one command (it replaces everything from `<<<<<<<` to `>>>>>>>` with the line):

```bash
cd ~/codekerdos/labs/0402/ob-storefront
sed -i '/^<<<<<<< /,/^>>>>>>> /c\  <p class="banner">🎉 Festive sale: free delivery on orders over ₹699</p>' site/index.html
grep -n banner site/index.html
```

Then finish the merge:

```bash
cd ~/codekerdos/labs/0402/ob-storefront
./test.sh
git add site/index.html
git commit --no-edit
git log --oneline --graph -5
grep -n FREE_DELIVERY_FROM src/cart.py
```

`./test.sh` prints `OK` (6 tests); `git log` shows `Merge branch 'feature/free-delivery-699'`; `cart.py` has
`FREE_DELIVERY_FROM = 699`.

</details>

**🔍 The conflict toolkit**

| Command | When |
|---|---|
| `git status` | Lists the conflicted files under `Unmerged paths` |
| `git diff` | Shows the conflict hunks |
| `git add <file>` | "I've resolved this file" |
| `git commit --no-edit` | Finish the merge with the default message |
| `git merge --abort` | Panic button: back to how things were before `git merge` |
| `git checkout --ours <file>` / `--theirs <file>` | Take one whole side of a file (only when one side is entirely right) |

✅ **Checkpoint:** `CONFLICT (content): Merge conflict in site/index.html`; after resolving, `./test.sh` is `OK`, `git status`
says `nothing to commit, working tree clean`, and the banner is exactly the line above.

---

### ⭐ Step 5 — Park Unfinished Work: `git stash`

```bash
cd ~/codekerdos/labs/0402/ob-storefront
git switch -c feature/OB-4028-search
printf '<!doctype html>\n<html lang="en">\n<body>\n  <h1>Search</h1>\n</body>\n</html>\n' > site/search.html
git status --short
```

> 🎫 **From Meera, urgently:** "Before you go on: does `main` still pass the tests? Check now."

Your search page isn't ready to commit. Shelve it, check `main`, come back:

```bash
git stash push -u -m "search page half done"
git status --short
git stash list
git switch main
./test.sh
git switch feature/OB-4028-search
git stash pop
git status --short
```

Finish the page and merge it:

```bash
sed -i 's|  <h1>Search</h1>|  <h1>Search</h1>\n  <input type="search" name="q" placeholder="Shoes, mugs, lamps…">|' site/search.html
git add site/search.html
git commit -m "OB-4028: search page"
git switch main
git merge feature/OB-4028-search
git stash list
```

**🔍 Stash**

| Command | What it does |
|---|---|
| `git stash push -u -m "…"` | Shelve tracked changes **and** untracked files (`-u`), leaving a clean working tree |
| `git stash list` | The shelf: `stash@{0}: On feature/OB-4028-search: search page half done` |
| `git stash pop` | Put the newest entry back and remove it from the shelf (`apply` keeps it there) |

✅ **Checkpoint:** after the stash, `git status --short` is empty; after `pop`, `?? site/search.html` is back; the last merge says
`Fast-forward`; `git stash list` prints nothing.

---

### ⭐ Step 6 — Clean Up Merged Branches

```bash
cd ~/codekerdos/labs/0402/ob-storefront
git branch --merged main
git branch -d feature/wishlist feature/coupon feature/free-delivery-699 feature/OB-4024-festive-banner feature/OB-4028-search
git branch -d feature/experiments
git branch
```

`git branch -d` deletes only branches whose commits are already in the current branch. For `feature/experiments` it refuses:
`error: the branch 'feature/experiments' is not fully merged`. That's the safety catch working: **don't** force it with `-D`, those
commits aren't anywhere else.

✅ **Checkpoint:** `git branch` lists `feature/experiments`, `feature/footer` and `* main`.

---

### 🚀 Step 7 — Rebase and Cherry-Pick  ·  *stretch*

**7a · Rebase Ravi's footer** so it applies on top of today's `main`, then fast-forward (no merge commit):

```bash
cd ~/codekerdos/labs/0402/ob-storefront
git switch feature/footer
git rebase main
git log --oneline --graph -4
git switch main
git merge --ff-only feature/footer
git branch -d feature/footer
```

**7b · Cherry-pick** only the README fix from Asha's experiments (not the dark theme):

```bash
git log --oneline main..feature/experiments
git cherry-pick "$(git log --format=%h --grep '^OB-4026' -1 feature/experiments)"
git log --oneline -3
grep -c 'Prices in ₹' README.md
ls site/dark.css
```

**🔍 Rebase and cherry-pick**

| Command | What it does | Rule |
|---|---|---|
| `git rebase main` | Replays this branch's commits on top of `main`: new commit ids, linear history | ⚠️ Never rebase commits others already have (shared branches) |
| `git merge --ff-only <branch>` | Merge only if it's a fast-forward | Pairs with rebase for a straight line |
| `git cherry-pick <commit>` | Copies one commit onto the current branch | For a single fix; the original stays on its branch |

✅ **Checkpoint:** 7a: `Successfully rebased and updated refs/heads/feature/footer`, then `Fast-forward`; 7b: `grep -c` prints
`1` and `ls` says `No such file or directory` (the dark theme stayed behind).

---

## 🧪 Fix-it: "The Shop Is Down After Ravi's Merge"  ·  ~10 min

> 🎫 **Incident OB-4027 · from Meera:** "Finance's final delivery fee is ₹39. Ravi merged his ₹39 branch, Git complained, and he
> ran `git add -A && git commit` to 'unstick' it. Now the tests fail and the cart module doesn't even load."

Replay it (you must be on a clean `main`):

```bash
~/codekerdos/labs/0402/fixit.sh
```

1. Why does `./test.sh` fail? Find **every** file with conflict markers in the repository.
2. Fix it so the fee is ₹39, prove the tests pass, and commit with a message that explains it.
3. Make sure it can't happen again on your machine: add a `pre-commit` hook that refuses commits with conflict markers, and
   prove it works.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. Ravi's merge had a conflict on the `DELIVERY_FEE` line (₹45 on `main`, ₹39 on his branch). `git add -A` told Git the file was
   resolved, so the **conflict markers were committed** into `src/cart.py`, and Python can't import a file full of
   `<<<<<<<`. `test.sh` catches them first. Find them all:

```bash
cd ~/codekerdos/labs/0402/ob-storefront
git grep -nE '^(<{7}|>{7}|[|]{7})( |$)|^={7}$'
git log --oneline -3
```

   Only `src/cart.py` has markers, around `DELIVERY_FEE`.

2. Replace the block with the right line, test, commit:

```bash
cd ~/codekerdos/labs/0402/ob-storefront
sed -i '/^<<<<<<< /,/^>>>>>>> /c\DELIVERY_FEE = 39' src/cart.py
grep -n '^DELIVERY_FEE' src/cart.py
./test.sh
git commit -am "OB-4027: remove leftover conflict markers, delivery fee ₹39"
```

   `DELIVERY_FEE = 39`, `OK` (6 tests).

3. `git diff --cached --check` reports **leftover conflict markers** (and whitespace errors) in what you're about to commit, and
   exits non-zero, which makes a `pre-commit` hook abort the commit:

```bash
cd ~/codekerdos/labs/0402/ob-storefront
cat > .git/hooks/pre-commit <<'EOF'
#!/usr/bin/env bash
# Refuse commits that contain conflict markers or whitespace errors.
exec git diff --cached --check
EOF
chmod +x .git/hooks/pre-commit
printf '<<<<<<< HEAD\nours\n=======\ntheirs\n>>>>>>> branch\n' > hook-test.txt
git add hook-test.txt
git commit -m "test: this commit must be refused"
git rm -q --cached hook-test.txt
rm hook-test.txt
git status --short
```

   The commit is refused with `hook-test.txt:1: leftover conflict marker` (three such lines) and no commit is made;
   `git status --short` is empty afterwards. Hooks live in `.git/hooks` and aren't shared by `git clone`: teams enforce the same
   check on the server with CI (Phase 5).

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0402/incident.md <<'EOF'
Symptom: <what the tests and the module did after the merge>
Cause:   <what was committed, and why>
Fix:     <the commands, the proof, and the prevention>
EOF
nano ~/codekerdos/labs/0402/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0402/incident.md <<'EOF'
Symptom: after Ravi's merge of feature/delivery-fee-39, ./test.sh failed with "conflict markers found" and src/cart.py could not be imported
Cause:   the merge conflicted on DELIVERY_FEE (45 on main, 39 on the branch) and git add -A + git commit committed the <<<<<<< / >>>>>>> markers unresolved
Fix:     replaced the marker block with DELIVERY_FEE = 39, ./test.sh OK, committed OB-4027; added a pre-commit hook running git diff --cached --check, which refused a test commit with markers
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0402/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Nobody merges into `main` on a laptop: changes arrive through **pull requests** (lab 0404), and the server refuses a merge while
  there are conflicts or failing checks.
- Branches live **hours or days**, not weeks: the longer a branch lives, the bigger its conflicts. Merging `main` into your branch
  (or rebasing) every day keeps them small.
- Many teams forbid merge commits on `main` and use **squash** or **rebase** merges for a straight history; others keep merge commits
  for traceability (lab 0405 compares the strategies).
- CI runs the same "no conflict markers, tests green" checks on every push, so a bad resolution never reaches `main`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0402
cat > ~/codekerdos/labs/0402/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0402 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0402/verify-result.txt for submission.
# Read-only: it reads your Git repositories on this machine; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0402; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
R="$DIR/ob-storefront"
on_first_parent() { local c; c=$(git -C "$R" log --format=%H --grep "$1" -1 main) && [ -n "$c" ] && git -C "$R" rev-list --first-parent main | grep -qx "$c"; }
c_own()       { has "$R" '^OB-4024: festive sale banner' main && has "$R" "^Merge branch 'feature/OB-4024-festive-banner'" main; }
c_ff()        { on_first_parent '^OB-4021: wishlist page'; }
c_threeway()  { has "$R" "^Merge branch 'feature/coupon'" main && has "$R" '^OB-4022: ' main; }
c_conflict()  { has "$R" "^Merge branch 'feature/free-delivery-699'" main \
                && git -C "$R" show main:site/index.html | grep -qx '  <p class="banner">🎉 Festive sale: free delivery on orders over ₹699</p>' \
                && git -C "$R" show main:src/cart.py | grep -q '^FREE_DELIVERY_FROM = 699 '; }
c_stash()     { has "$R" '^OB-4028: search page' main && [ -z "$(git -C "$R" stash list)" ] && git -C "$R" show main:site/search.html | grep -q 'type="search"'; }
c_branches()  { local b; b=$(git -C "$R" branch --format='%(refname:short)'); ! printf '%s\n' "$b" | grep -qxE 'feature/(wishlist|coupon|free-delivery-699|OB-4024-festive-banner|OB-4028-search)' \
                && printf '%s\n' "$b" | grep -qx feature/experiments; }
c_fixit()     { has "$R" '^OB-4027: remove leftover conflict markers' main && git -C "$R" show main:src/cart.py | grep -qx 'DELIVERY_FEE = 39' \
                && ! git -C "$R" grep -qE '^(<{7}|>{7}|[|]{7})( |$)|^={7}$' main -- . ':!test.sh'; }
c_hook()      { local h="$R/.git/hooks/pre-commit" t; [ -x "$h" ] && grep -q -- '--check' "$h" || return 1
                t=$(mktemp -d) && git -C "$t" init -q && cp "$h" "$t/.git/hooks/pre-commit" \
                && printf '<<<<<<< HEAD\na\n=======\nb\n>>>>>>> x\n' > "$t/f" && git -C "$t" add f \
                && ! git -C "$t" -c user.name=v -c user.email=v@v commit -qm t; local rc=$?; rm -rf "$t"; return $rc; }
c_tests()     { (cd "$R" && [ "$(git rev-parse --abbrev-ref HEAD)" = main ] && ./test.sh); }
c_incident()  { incident "$DIR/incident.md"; }
c_rebase()    { on_first_parent '^OB-4025: footer' && ! has "$R" "^Merge branch 'feature/footer'" main; }
c_cherry()    { has "$R" '^OB-4026: rupee sign' main && ! has "$R" '^OB-4029: ' main; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · $(git --version | cut -d' ' -f1-3)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Your festive-banner branch, merged"               "Steps 1 and 3" c_own
check 10 core    "feature/wishlist fast-forwarded into main"        "Step 2: git merge feature/wishlist (before anything else)" c_ff
check 10 core    "feature/coupon merged with a merge commit"        "Step 3" c_threeway
check 15 core    "Conflict resolved: festive text + ₹699"           "Step 4: the exact banner line, cart.py 699" c_conflict
check 5  core    "Search page committed, stash empty"               "Step 5: git stash pop, commit, merge" c_stash
check 5  core    "Merged branches deleted, experiments kept"        "Step 6: git branch -d (never -D)" c_branches
check 15 core    "No conflict markers, delivery fee ₹39"            "Fix-it: replace the block, commit OB-4027" c_fixit
check 5  core    "pre-commit hook blocks conflict markers"          "Fix-it question 3" c_hook
check 10 core    "./test.sh passes on main"                         "Steps 4 and Fix-it" c_tests
check 15 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 5  stretch "Footer rebased, merged without a merge commit"    "Step 7a" c_rebase
check 5  stretch "Only OB-4026 cherry-picked from experiments"      "Step 7b" c_cherry
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0402/verify.sh.tmp ~/codekerdos/labs/0402/verify.sh && chmod +x ~/codekerdos/labs/0402/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0402/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0402/verify.sh
```

| Check | Points |
|---|---|
| Your branch, fast-forward, three-way merge | 30 |
| The conflict, stash, branch cleanup | 25 |
| Fix-it result, hook and tests | 30 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch checks are extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0402/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0402`
3. The output of `git -C ~/codekerdos/labs/0402/ob-storefront log --oneline --graph -15` (copy it into a text file)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| Step 2 says `Merge made by…` instead of `Fast-forward` | Something was merged into `main` before the wishlist | Fine to continue (the FF check will fail); to redo: `rm -rf ~/codekerdos/labs/0402/ob-storefront` and run `start-lab.sh` again |
| `error: Your local changes … would be overwritten by checkout` | Uncommitted changes when switching | Commit them, or `git stash push -u`, then switch |
| Step 4 shows no `\|\|\|\|\|\|\|` section | `merge.conflictstyle` isn't `zdiff3` | Fine: there are just two sides; `git config --global merge.conflictstyle zdiff3` for next time |
| You committed the merge with markers still in it | You ran `git add` before editing | Edit the file, `./test.sh`, `git commit -am "…"`: exactly the Fix-it |
| `error: cannot pull with rebase` / stuck mid-rebase | A rebase stopped on a conflict | Resolve, `git add`, `git rebase --continue`; or `git rebase --abort` |
| `fixit.sh` says *Switch to main first* or *uncommitted changes* | The replay protects your work | `git switch main`, `git status`, then run it again |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Nothing to clean. Keep the repository: it's your submission evidence.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A branch is a **movable label**; `git switch -c` creates one, merged branches are deleted with `git branch -d`.
- **Fast-forward** when the target didn't move; **three-way** (merge commit, two parents) when both did.
- A conflict is a question: read **ours / original / theirs**, write the final version, delete every marker, test, `git add`,
  `git commit`. `git merge --abort` is always available.
- `git add` means "resolved": never use it to make a conflict go away. `git diff --cached --check` in a pre-commit hook catches
  leftover markers.
- `git stash push -u` shelves unfinished work; `rebase` gives linear history but **never on shared branches**; `cherry-pick` copies
  one commit.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Interactive rebase (`git rebase -i`) and `--autosquash`
- `git rerere` (Git remembers how you resolved a conflict and reuses it)
- Merge tools (`git mergetool`, VS Code's 3-way merge editor)
- Octopus merges and merge strategies (`-X ours`, `-X theirs`)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Git Branching: Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) · [Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)
- [git-merge: how conflicts are presented](https://git-scm.com/docs/git-merge#_how_conflicts_are_presented) · [git-stash](https://git-scm.com/docs/git-stash)
- [git-cherry-pick](https://git-scm.com/docs/git-cherry-pick) · [githooks: pre-commit](https://git-scm.com/docs/githooks#_pre_commit)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 19 notes](notes-session-19.md) · then Session 20: [0403 — GitHub: Remotes, Push and Pull](../session-20-github-collaboration/0403-github-remotes-push-pull.md)
