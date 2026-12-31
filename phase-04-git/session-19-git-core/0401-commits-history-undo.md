# 0401 — Git Like a Pro: Commits, History and Undo

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 4 · Git & Source Control | 19 · Git Core | ⭐ Core 55 min · 🚀 Stretch 10 min | 🟢 Free: everything runs on your machine | Git, `nano`, Python 3 (for the shop's tests) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In lab 0103 you made your first commits. Today you use Git the way working engineers do every day: you **read history to
answer questions** (who changed this, when, and why?), **commit exactly what you mean** (not every edit in the folder), keep
secrets and junk **out of the repository**, and **undo** mistakes with the right tool, including the scary one: getting back
commits that looked deleted.

| Idea | What it means | Today |
|---|---|---|
| **Working tree** | The files you edit | `ob-storefront/` |
| **Staging area** (index) | The box for the next commit | `git add -p` puts in only the lines you choose |
| **Commit** | A snapshot with id, author, date and message | `OB-4013: free delivery from exactly ₹799` |
| **History** | The chain of commits; every commit points to its parent | `git log`, `git blame`, `git log -S` |
| **`.gitignore`** | Files Git must never track | `.env`, `__pycache__/`, `*.log` |
| **Undo** | `restore`, `--amend`, `revert`, `reset` | Each for a different mistake |
| **Reflog** | Your local diary of where `HEAD` has been | The safety net under every "lost" commit |

> 💡 **Analogy:** the working tree is your **desk**, the staging area is the **parcel you're packing**, a commit is the **sealed,
> labelled parcel on the shelf**, and the reflog is the **CCTV recording** of the shelf: even if a parcel is pushed behind the
> others, the recording shows where it went.

![Git's three areas: the working tree, the staging area and the repository, with the commands that move changes between them (add, add -p, commit, restore, restore --staged, reset --soft, reset --hard) and the reflog underneath, which remembers every position of HEAD](images/0401-three-areas.svg)

### Your scenario

> 🎫 **Ticket OB-4011 · from Meera (tech lead):** "Welcome to the storefront team. Our repository has a few weeks of history
> and a few bad habits: a log file was committed, a `.env` file lies around, and a customer says an order of exactly ₹799 was
> charged delivery. Get to know the history, then clean up."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Set your Git identity and sensible defaults once per machine
- Answer "who, when, why" questions from history with `log`, `show`, `blame` and `log -S`
- Stage part of a file with `git add -p` and write a useful commit message
- Keep secrets, caches and logs out of Git with `.gitignore` and `git rm --cached`
- Pick the right undo: `restore`, `restore --staged`, `commit --amend`, `revert`, `reset`
- Rescue "lost" commits with `git reflog`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0103](../../phase-01-devops-foundations/session-03-devops-toolchain/0103-linux-git-mini-ci.md) | Your first commits |
| Git 2.35 or newer | `git --version` (Ubuntu 24.04 has 2.43); if missing: `sudo apt install -y git` |
| Python 3 | `python3 --version` (the shop's tests use it) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0401
cat > ~/codekerdos/labs/0401/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0401 — Start here. Builds the storefront repository with its team history, a bisect practice repository and the
# Fix-it replay script. Safe to run again: an existing repository is kept, never overwritten.
set -euo pipefail
W="$HOME/codekerdos/labs/0401"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v git >/dev/null || { echo "  ✖ git missing → sudo apt install -y git"; exit 1; }
command -v python3 >/dev/null || { echo "  ✖ python3 missing → sudo apt install -y python3"; exit 1; }
as() {   # as "<name>" "<date>" <git args…>   → run git as a teammate, at a fixed date
  local n=$1 d=$2; shift 2
  local e; e="$(printf '%s' "${n%% *}" | tr 'A-Z' 'a-z')@orbitbazaar.example"
  GIT_AUTHOR_NAME="$n" GIT_AUTHOR_EMAIL="$e" GIT_AUTHOR_DATE="$d" \
  GIT_COMMITTER_NAME="$n" GIT_COMMITTER_EMAIL="$e" GIT_COMMITTER_DATE="$d" git -c commit.gpgsign=false "$@"
}
if [ -d ob-storefront/.git ]; then
  ok "ob-storefront already exists: keeping your work (to start over: rm -rf ~/codekerdos/labs/0401/ob-storefront)"
else
  mkdir -p ob-storefront/site ob-storefront/src ob-storefront/tests && cd ob-storefront
  git init -q -b main
  cat > README.md <<'EOF'
# Orbit Bazaar storefront

The shop's home page (`site/`), cart rules (`src/cart.py`) and their tests (`tests/`).

Run the checks before every commit:

    ./test.sh
EOF
  cat > site/index.html <<'EOF'
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Orbit Bazaar</title></head>
<body>
  <h1>Orbit Bazaar</h1>
  <p class="banner">Free delivery on orders over ₹999</p>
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

FREE_DELIVERY_FROM = 999   # orders of this amount or more ship free
DELIVERY_FEE = 49


def subtotal(items):
    """items: a list of (price, quantity) pairs."""
    return sum(price * qty for price, qty in items)
EOF
  cat > test.sh <<'EOF'
#!/usr/bin/env bash
# Orbit Bazaar checks: no leftover conflict markers, then the unit tests.
cd "$(dirname "$0")"
if git grep -nE '^(<{7}|>{7}|[|]{7})( |$)|^={7}$' -- . ':!test.sh'; then echo "❌ conflict markers found"; exit 1; fi
python3 -m unittest discover -s tests -q
EOF
  chmod +x test.sh
  printf '2026-11-02 10:01 cart loaded\n2026-11-02 10:02 DEBUG prices ok\n' > debug.log
  git add -A && as "Meera Iyer" "2026-11-02T10:00:00+05:30" commit -q -m "OB-4001: storefront skeleton"
  cat >> src/cart.py <<'EOF'


def delivery(amount):
    """Delivery fee for an order of this amount."""
    if amount > FREE_DELIVERY_FROM:
        return 0
    return DELIVERY_FEE


def format_rupees(amount):
    """1299 → '₹1,299'"""
    return f"₹{amount:,}"


def describe(items):
    """One line for the order summary page."""
    count = sum(qty for _, qty in items)
    return f"{count} item(s), {format_rupees(subtotal(items))}"


def total(items):
    amount = subtotal(items)
    return amount + delivery(amount)
EOF
  cat > tests/test_cart.py <<'EOF'
import pathlib
import sys
import unittest

sys.path.insert(0, str(pathlib.Path(__file__).resolve().parent.parent / "src"))
from cart import DELIVERY_FEE, FREE_DELIVERY_FROM, delivery, subtotal, total  # noqa: E402


class CartTest(unittest.TestCase):
    def test_subtotal(self):
        self.assertEqual(subtotal([(499, 1), (150, 2)]), 799)

    def test_small_order_pays_delivery(self):
        self.assertEqual(delivery(100), DELIVERY_FEE)

    def test_free_delivery_at_threshold(self):
        self.assertEqual(delivery(FREE_DELIVERY_FROM), 0)

    def test_total_adds_delivery(self):
        self.assertEqual(total([(100, 1)]), 100 + DELIVERY_FEE)


if __name__ == "__main__":
    unittest.main()
EOF
  git add -A && as "Asha Verma" "2026-11-05T15:20:00+05:30" commit -q -m "OB-4002: delivery fee and cart total, with tests"
  sed -i 's/^FREE_DELIVERY_FROM = 999 /FREE_DELIVERY_FROM = 799 /' src/cart.py
  sed -i 's/orders over ₹999/orders over ₹799/' site/index.html
  git add -A && as "Ravi Kumar" "2026-11-09T11:45:00+05:30" commit -q -m "OB-4003: free delivery from ₹799"
  sed -i 's/^DELIVERY_FEE = 49$/DELIVERY_FEE = 59/' src/cart.py
  git add -A && as "Ravi Kumar" "2026-11-12T18:05:00+05:30" commit -q -m "OB-4004: delivery fee ₹59"
  sed -i 's|<p class="banner">Free delivery|<p class="banner">⚡ Flash sale ends 31 Nov · Free delivery|' site/index.html
  git add -A && as "Asha Verma" "2026-11-20T09:30:00+05:30" commit -q -m "OB-4005: flash-sale banner"
  printf '# FAKE values for lab 0401: never put real keys in a repository\nOB_PAYMENT_KEY=fake-0401-not-a-real-key\n' > .env
  cd "$W"
  ok "ob-storefront: 5 commits by Meera, Asha and Ravi, plus an untracked .env"
fi
if [ ! -d bisect-me/.git ]; then
  mkdir -p bisect-me && cd bisect-me && git init -q -b main
  printf 'def with_gst(amount):\n    """Price including 18%% GST, rounded to paise."""\n    return round(amount * 1.18, 2)\n' > price.py
  printf '#!/usr/bin/env bash\ncd "$(dirname "$0")"\npython3 -c "from price import with_gst; assert with_gst(99.99) == 117.99, with_gst(99.99)"\n' > test.sh
  chmod +x test.sh; echo "# GST helper" > README.md
  git add -A && as "Meera Iyer" "2026-10-01T10:00:00+05:30" commit -q -m "OB-4010: GST helper"
  for i in 1 2 3 4 5 6 7 8 9 10 11; do
    if [ "$i" = 7 ]; then
      sed -i 's/    return round(amount \* 1.18, 2)/    return int(amount * 1.18 * 100) \/ 100/' price.py
      git add -A && as "Ravi Kumar" "2026-10-0${i}T12:00:00+05:30" commit -q -m "OB-4019: tidy price rounding"
    else
      echo "- note $i" >> README.md
      git add -A && as "Asha Verma" "2026-10-$(printf '%02d' "$((i + 1))")T12:00:00+05:30" commit -q -m "docs: release note $i"
    fi
  done
  cd "$W"; ok "bisect-me: 12 commits, one of them broke test.sh"
fi
cat > fixit.sh <<'EOF'
#!/usr/bin/env bash
# Lab 0401 Fix-it: replays incident OB-4016 (Asha's coupon commits "disappear").
set -euo pipefail
cd "$HOME/codekerdos/labs/0401/ob-storefront"
if grep -q '^COUPONS' src/cart.py; then echo "✖ The coupon code is already in src/cart.py: nothing to replay"; exit 1; fi
git diff --quiet && git diff --cached --quiet || { echo "✖ You have uncommitted changes: commit them or git restore them first"; exit 1; }
asha() { GIT_AUTHOR_NAME="Asha Verma" GIT_AUTHOR_EMAIL="asha@orbitbazaar.example" \
         GIT_COMMITTER_NAME="Asha Verma" GIT_COMMITTER_EMAIL="asha@orbitbazaar.example" git -c commit.gpgsign=false "$@"; }
cat >> src/cart.py <<'PY'


COUPONS = {"FESTIVE10": 10, "WELCOME50": 50}   # code → rupees off


def apply_coupon(amount, code):
    """Amount after a coupon, never below zero."""
    return max(amount - COUPONS.get(code.upper(), 0), 0)
PY
git add src/cart.py && asha commit -q -m "OB-4016: coupon codes in the cart"
cat >> tests/test_cart.py <<'PY'


class CouponTest(unittest.TestCase):
    def test_coupon_is_case_insensitive(self):
        from cart import apply_coupon
        self.assertEqual(apply_coupon(500, "festive10"), 490)

    def test_coupon_never_negative(self):
        from cart import apply_coupon
        self.assertEqual(apply_coupon(20, "WELCOME50"), 0)
PY
git add tests/test_cart.py && asha commit -q -m "OB-4017: coupon tests"
git log --oneline -3
echo "  (Asha runs)  git reset --hard HEAD~2     ← 'to unstage a file', from an old forum answer"
git reset -q --hard HEAD~2
echo
git log --oneline -3
echo "Incident replayed: Asha's two coupon commits are no longer in git log."
EOF
chmod +x fixit.sh
ok "fixit.sh (for the Fix-it)"
echo "READY — run: cd ~/codekerdos/labs/0401/ob-storefront"
START_SH
mv ~/codekerdos/labs/0401/start-lab.sh.tmp ~/codekerdos/labs/0401/start-lab.sh && chmod +x ~/codekerdos/labs/0401/start-lab.sh && ~/codekerdos/labs/0401/start-lab.sh
```

</details>

```bash
cd ~/codekerdos/labs/0401/ob-storefront
ls -A
git status --short
```

✅ **Checkpoint:** `READY`; `ls -A` shows `.env  .git  README.md  debug.log  site  src  test.sh  tests`; `git status --short` shows
`?? .env` (untracked).

---

### ⭐ Step 1 — Tell Git Who You Are, and Set Good Defaults (Once per Machine)

```bash
git config --global user.name
git config --global user.email
```

If either line prints nothing, set it (your real name, and the email you'll use for GitHub in lab 0403):

```bash
git config --global user.name "Priya Sharma"
git config --global user.email "priya@example.com"
```

Then the defaults every lab in this phase expects:

```bash
git config --global init.defaultBranch main
git config --global core.editor nano
git config --global merge.conflictstyle zdiff3
git config --global --list | grep -E '^(user\.|init\.|core\.editor|merge\.)'
```

**🔍 What each setting does**

| Setting | Why |
|---|---|
| `user.name`, `user.email` | Stamped on every commit you make; GitHub links commits to your account by the email |
| `init.defaultBranch main` | New repositories start on `main`, like GitHub's |
| `core.editor nano` | The editor Git opens for messages (VS Code users can use `code --wait`) |
| `merge.conflictstyle zdiff3` | Conflicts also show the **original** text, not just both sides (you'll love it in lab 0402) |

> 💡 `--global` writes `~/.gitconfig` (all repositories). Without it, the setting goes into this repository's `.git/config`
> only: you'll use that in lab 0403 to play a teammate.

✅ **Checkpoint:** five lines: your name, your email, `init.defaultbranch=main`, `core.editor=nano`,
`merge.conflictstyle=zdiff3`.

---

### ⭐ Step 2 — Read the History Like a Detective

```bash
cd ~/codekerdos/labs/0401/ob-storefront
git log --oneline
git log --format='%h %ad %an  %s' --date=short
git show --stat HEAD
git log --format='%h %ad %an  %s' --date=short -- src/cart.py
git blame -L '/^DELIVERY_FEE/,+1' src/cart.py
git log -S 'DELIVERY_FEE = 59' --format='%h %ad %an  %s' --date=short
git log --diff-filter=A --format='%h %an  %s' -- debug.log
git log -p --format='── %h %an  %s' -- src/cart.py | grep -E '^(── |[-+]FREE_DELIVERY_FROM)'
```

**🔍 Six ways to question history**

| Command | Answers |
|---|---|
| `git log --format='%h %ad %an  %s' --date=short` | Every commit: short id, date, author, subject |
| `git show --stat <commit>` | What one commit changed (files and line counts); without `--stat`, the full diff |
| `git log -- <file>` | Only the commits that touched that file |
| `git blame -L '/regex/,+1' <file>` | Who last changed **this line**, and in which commit |
| `git log -S '<text>'` | The "pickaxe": commits that added or removed that exact text |
| `git log --diff-filter=A -- <file>` | The commit that **added** the file |

Now answer Meera's questions in a file:

```bash
cat > ~/codekerdos/labs/0401/detective.txt <<'EOF'
fee-raised-by: <full name>
fee-raised-on: <YYYY-MM-DD>
fee-commit: <OB-xxxx>
debug-log-added-in: <OB-xxxx>
old-threshold: <rupees, digits only>
EOF
nano ~/codekerdos/labs/0401/detective.txt
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>detective.txt</code>, and where each answer comes from</summary>

```bash
cat > ~/codekerdos/labs/0401/detective.txt <<'EOF'
fee-raised-by: Ravi Kumar
fee-raised-on: 2026-11-12
fee-commit: OB-4004
debug-log-added-in: OB-4001
old-threshold: 999
EOF
cat ~/codekerdos/labs/0401/detective.txt
```

| Line | Command that proves it |
|---|---|
| fee raised by Ravi Kumar on 2026-11-12 in OB-4004 | `git blame` on the `DELIVERY_FEE` line, or `git log -S 'DELIVERY_FEE = 59'` |
| `debug.log` added in OB-4001 (Meera's skeleton) | `git log --diff-filter=A -- debug.log` |
| old threshold 999 | the `-FREE_DELIVERY_FROM = 999` line in OB-4003's diff |

</details>

✅ **Checkpoint:** `detective.txt` has five answers and no `<…>` left.

---

### ⭐ Step 3 — Commit Exactly What You Mean: `git add -p`

> 🎫 **Ticket OB-4013 · from support:** "A customer ordered for exactly ₹799 and was charged ₹59 delivery. The banner says
> *over ₹799*, the rule says *from ₹799*: from ₹799 is right."

```bash
cd ~/codekerdos/labs/0401/ob-storefront
./test.sh
```

One test fails: `test_free_delivery_at_threshold`. Fix it, and (like every developer while debugging) add a print line:

```bash
sed -i 's/    if amount > FREE_DELIVERY_FROM:/    if amount >= FREE_DELIVERY_FROM:/' src/cart.py
sed -i 's/^    amount = subtotal(items)$/    amount = subtotal(items)\n    print("DEBUG amount =", amount)/' src/cart.py
./test.sh
git diff
```

The tests pass, but the diff has **two** changes: the fix and the debug line. Only the fix belongs in the commit:

```bash
git add -p src/cart.py
```

Git shows one change ("hunk") at a time and asks `Stage this hunk [y,n,q,a,d,s,e,?]?`:

| Hunk | Contains | Type |
|---|---|---|
| 1st | `-    if amount > FREE_DELIVERY_FROM:` / `+    if amount >= FREE_DELIVERY_FROM:` | `y` then Enter |
| 2nd | `+    print("DEBUG amount =", amount)` | `n` then Enter |

```bash
git diff --staged
git diff
git commit -m "OB-4013: free delivery from exactly ₹799"
git restore src/cart.py
git status --short
./test.sh
```

**🔍 What just happened**

| Command | Meaning |
|---|---|
| `git add -p <file>` | **Patch mode**: stage hunk by hunk (`s` splits a hunk, `q` quits) |
| `git diff --staged` | What **will** be committed |
| `git diff` | What is changed but **not** staged |
| `git restore <file>` | Throw away unstaged changes in that file (the debug line). ⚠️ They're gone for good: never committed |

> 💡 **A good commit message** says what changed and why, in the imperative or as a statement, under about 72 characters,
> starting with the ticket: `OB-4013: free delivery from exactly ₹799`, not `fix` or `changes`. In lab 0406 the team moves to
> Conventional Commits (`fix(cart): …`).

✅ **Checkpoint:** `git diff --staged` showed only the `>=` line; after the commit, `git status --short` shows only untracked files (`?? .env`,
`?? src/__pycache__/`, `?? tests/__pycache__/`: Step 4 deals with them); `./test.sh` prints `OK`.

---

### ⭐ Step 4 — Keep Secrets and Junk Out: `.gitignore`

```bash
cd ~/codekerdos/labs/0401/ob-storefront
git status --short
git ls-files
```

`.env` (fake keys) and the `__pycache__/` folders that the tests created are **untracked**, one careless `git add -A` away from
being committed; `debug.log` is already **tracked** (Meera committed it in OB-4001). Fix both:

```bash
cat > .gitignore <<'EOF'
# Secrets: never commit them (real keys live in a secrets manager)
.env
# Python caches
__pycache__/
# Logs
*.log
EOF
git rm --cached debug.log
git check-ignore -v .env debug.log src/__pycache__
git status --short
git add .gitignore
git commit -m "OB-4014: ignore secrets, caches and logs"
ls debug.log && git ls-files | grep -c debug.log
```

**🔍 What each piece does**

| Piece | Meaning |
|---|---|
| `.gitignore` patterns | `.env` = that file anywhere; `__pycache__/` = any folder of that name; `*.log` = any `.log` file |
| `git rm --cached debug.log` | Stop **tracking** the file but keep it on disk (without `--cached` it's deleted) |
| `git check-ignore -v <path>` | Which `.gitignore` line ignores that path |

> ⚠️ `.gitignore` only affects **untracked** files: a tracked file stays tracked until `git rm --cached`. And if a real secret
> was ever committed and pushed, removing it is not enough: the key is in the history and in every clone, so **rotate the key
> first** (create a new one, revoke the old one), then clean the history.

✅ **Checkpoint:** `git check-ignore -v` prints three lines (`.gitignore:2:.env`, `.gitignore:6:*.log`,
`.gitignore:4:__pycache__/`); `git status --short` shows `D  debug.log` and `?? .gitignore` before the commit, nothing
after it; `ls` finds `debug.log` on disk and `git ls-files | grep -c debug.log` prints `0`.

---

### ⭐ Step 5 — The Undo Toolkit

Every mistake has its own undo. Practise the three you'll use most.

**5a · Change the last commit (`--amend`).** Meera: "Also ignore the `logs/` folder, but don't add a second commit for one
line."

```bash
cd ~/codekerdos/labs/0401/ob-storefront
echo 'logs/' >> .gitignore
git add .gitignore
git commit --amend --no-edit
git log --oneline -3
git show --stat HEAD
```

**5b · Undo a commit that others may already have (`revert`).** There's no 31 November. The flash-sale banner (OB-4005) must
go, without rewriting history:

```bash
git log --oneline --grep 'OB-4005'
git revert --no-edit "$(git log --format=%h --grep 'OB-4005' -1)"
grep banner site/index.html
git log --oneline -3
```

**5c · Take back a commit you haven't shared (`reset --soft`).**

```bash
echo "call the courier at 5" > notes.txt
git add notes.txt
git commit -m "wip: notes"
git reset --soft HEAD~1
git status --short
git restore --staged notes.txt
rm notes.txt
git log --oneline -2
```

**🔍 Which undo?**

| Mistake | Command | History changes? |
|---|---|---|
| Edited a file, want the committed version back | `git restore <file>` | No (the edit is lost) |
| Staged something by accident | `git restore --staged <file>` | No (the edit stays in the file) |
| Last commit: wrong message, or a file forgotten | `git add …` then `git commit --amend` | Yes: **only before you push** |
| A commit that is already shared is wrong | `git revert <commit>` (a new commit that does the opposite) | No: safe on shared branches |
| Undo local commits, keep the changes staged | `git reset --soft HEAD~1` | Yes: local only |
| Undo local commits, keep the changes unstaged | `git reset HEAD~1` (`--mixed`, the default) | Yes: local only |
| Undo local commits **and throw the changes away** | `git reset --hard HEAD~1` | Yes, and ⚠️ uncommitted work is lost |

✅ **Checkpoint:** 5a: still one `OB-4014` commit, and `git show --stat HEAD` lists `.gitignore`; 5b: a new commit `Revert
"OB-4005: flash-sale banner"` and the banner is back to `Free delivery on orders over ₹799`; 5c: `A  notes.txt` after the
soft reset, and the last commit is the revert again.

---

### 🚀 Step 6 — Find the Commit That Broke It: `git bisect`  ·  *stretch*

> 🎫 **Ticket OB-4018 · from finance:** "GST on ₹99.99 shows ₹117.98, it should be ₹117.99. It was right a month ago. There
> are a dozen commits since."

`git bisect` binary-searches history: you say one good and one bad commit, and Git checks out the middle one until it finds
the first bad commit. With `run`, a script decides (exit `0` = good, non-zero = bad):

```bash
cd ~/codekerdos/labs/0401/bisect-me
./test.sh; echo "exit code: $?"
git log --oneline | wc -l
git bisect start
git bisect bad HEAD
git bisect good "$(git rev-list --max-parents=0 HEAD)"
git bisect run ./test.sh
git bisect log | grep 'first bad commit' | tee ../bisect.txt
git bisect reset
```

✅ **Checkpoint:** `test.sh` fails at `HEAD` (exit code `1`), 12 commits; after about four steps Git prints `… is the first bad
commit` with the subject **`OB-4019: tidy price rounding`**; `bisect.txt` holds that line. (`int(…)` cuts off decimals,
`round` rounds them.)

---

## 🧪 Fix-it: "My Coupon Commits Are Gone"  ·  ~10 min

> 🎫 **Incident OB-4016 · from Asha:** "I committed the coupon feature, two commits. Then I wanted to unstage one file and ran
> `git reset --hard HEAD~2` from an old forum answer. Both commits are gone from `git log`. A day of work!"

Replay it on your repository:

```bash
~/codekerdos/labs/0401/fixit.sh
```

1. Are the two commits deleted? What does `git reset --hard HEAD~2` actually move?
2. Where can you still see them? Run `git reflog -6` and find them.
3. Bring them back and prove it (history and tests).
4. What should Asha have run to unstage one file?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–4, with the commands</summary>

1. **No.** `reset --hard HEAD~2` moved the `main` branch label back two commits and made the files match. The commits still
   exist in `.git`; nothing points at them any more, so `git log` doesn't show them. Git keeps such commits for at least 30
   days.
2. The **reflog** records every position of `HEAD`:

```bash
cd ~/codekerdos/labs/0401/ob-storefront
git reflog -6
```

```text
1a2b3c4 HEAD@{0}: reset: moving to HEAD~2
9f8e7d6 HEAD@{1}: commit: OB-4017: coupon tests
5c4b3a2 HEAD@{2}: commit: OB-4016: coupon codes in the cart
…
```

3. Move `main` back to where it was one step ago:

```bash
cd ~/codekerdos/labs/0401/ob-storefront
git reset --hard 'HEAD@{1}'
git log --oneline -3
./test.sh
```

`git log` shows `OB-4017: coupon tests` and `OB-4016: coupon codes in the cart` again, and the tests print `OK` (6 tests).
(Using the commit id from the reflog, `git reset --hard 9f8e7d6`, works the same and is safer if you've moved `HEAD` since.)

4. `git restore --staged <file>`: it only unstages and touches no commits. `reset --hard` is the one command in Step 5's table
   that destroys uncommitted work.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0401/incident.md <<'EOF'
Symptom: <what Asha saw>
Cause:   <what the command really did>
Fix:     <the commands you ran, and how you proved it>
EOF
nano ~/codekerdos/labs/0401/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0401/incident.md <<'EOF'
Symptom: after git reset --hard HEAD~2, Asha's commits OB-4016 and OB-4017 (coupon feature) were missing from git log
Cause:   reset --hard moved main back two commits; the commits still existed but nothing pointed at them, and she only wanted git restore --staged
Fix:     found them with git reflog (HEAD@{1} = OB-4017), ran git reset --hard HEAD@{1}; git log shows both commits and ./test.sh passes with 6 tests
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0401/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Commit messages link to tickets (`OB-4013: …`), so `git log` and `git blame` answer audit questions years later.
- Teams keep a shared `.gitignore` (GitHub publishes templates per language) and **secret scanning** on the server blocks pushes
  that contain keys (lab 0404); a leaked key is rotated first, history cleaned second.
- Shared branches are never rewritten: mistakes on `main` are undone with `git revert`. `--amend` and `reset` are for your own
  unpushed commits.
- `git bisect run` with the test suite finds the commit that caused a regression in minutes, even across hundreds of commits.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0401
cat > ~/codekerdos/labs/0401/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0401 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0401/verify-result.txt for submission.
# Read-only: it reads your Git repositories on this machine; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0401; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
R="$DIR/ob-storefront"; B="$DIR/bisect-me"
c_identity()  { [ -n "$(git config --global user.name)" ] && [ -n "$(git config --global user.email)" ] \
                && [ "$(git config --global init.defaultBranch)" = main ] && git config --global merge.conflictstyle | grep -q diff3; }
c_detective() { local f="$DIR/detective.txt"; grep -qx 'fee-raised-by: Ravi Kumar' "$f" && grep -qx 'fee-raised-on: 2026-11-12' "$f" \
                && grep -qx 'fee-commit: OB-4004' "$f" && grep -qx 'debug-log-added-in: OB-4001' "$f" && grep -qx 'old-threshold: 999' "$f"; }
c_fix()       { has "$R" '^OB-4013: ' && git -C "$R" show HEAD:src/cart.py | grep -q 'if amount >= FREE_DELIVERY_FROM:'; }
c_partial()   { local c; c=$(git -C "$R" log --format=%H --grep '^OB-4013: ' -1) && [ -n "$c" ] \
                && ! git -C "$R" show "$c" | grep -q DEBUG && ! grep -q DEBUG "$R/src/cart.py"; }
c_ignore()    { [ -f "$R/debug.log" ] && ! git -C "$R" ls-files --error-unmatch debug.log && ! git -C "$R" ls-files --error-unmatch .env \
                && git -C "$R" check-ignore -q .env && git -C "$R" check-ignore -q debug.log; }
c_amend()     { [ "$(subj "$R" | grep -c '^OB-4014: ')" -eq 1 ] && git -C "$R" show "$(git -C "$R" log --format=%H --grep '^OB-4014: ' -1):.gitignore" | grep -qx 'logs/'; }
c_revert()    { has "$R" '^Revert "OB-4005' && ! git -C "$R" show HEAD:site/index.html | grep -q '31 Nov'; }
c_coupon()    { has "$R" '^OB-4016: ' && has "$R" '^OB-4017: '; }
c_tests()     { (cd "$R" && ./test.sh); }
c_incident()  { incident "$DIR/incident.md"; }
c_bisect()    { grep -q 'OB-4019' "$DIR/bisect.txt" && [ "$(git -C "$B" rev-parse --abbrev-ref HEAD)" = main ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · $(git --version | cut -d' ' -f1-3)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "Git identity and defaults set"                    "Step 1" c_identity
check 15 core    "detective.txt: all five answers right"            "Step 2: git blame, git log -S, --diff-filter=A" c_detective
check 10 core    "OB-4013: free delivery from exactly ₹799"         "Step 3: the >= fix, committed" c_fix
check 5  core    "OB-4013 has no debug line (add -p)"               "Step 3: n for the DEBUG hunk, then git restore" c_partial
check 10 core    ".env and debug.log ignored, debug.log untracked"  "Step 4: .gitignore + git rm --cached debug.log" c_ignore
check 5  core    "One OB-4014 commit, with logs/ (amend)"           "Step 5a: git commit --amend --no-edit" c_amend
check 10 core    "Flash-sale banner reverted"                       "Step 5b: git revert" c_revert
check 15 core    "Asha's coupon commits rescued"                    "Fix-it: git reflog, git reset --hard HEAD@{1}" c_coupon
check 10 core    "./test.sh passes"                                 "Steps 3 and Fix-it" c_tests
check 15 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 5  stretch "bisect.txt names the first bad commit"            "Step 6: git bisect run ./test.sh, then git bisect reset" c_bisect
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0401/verify.sh.tmp ~/codekerdos/labs/0401/verify.sh && chmod +x ~/codekerdos/labs/0401/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0401/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0401/verify.sh
```

| Check | Points |
|---|---|
| Identity and the detective answers | 20 |
| The fix, partial staging, `.gitignore`, amend, revert | 40 |
| The rescued commits and passing tests | 25 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0401/verify-result.txt`
2. `detective.txt` and `incident.md` from `~/codekerdos/labs/0401`
3. The output of `git -C ~/codekerdos/labs/0401/ob-storefront log --oneline` (copy it into a text file)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `Author identity unknown *** Please tell me who you are` | Step 1 skipped | `git config --global user.name …` and `user.email …` |
| `git add -p` shows **one** hunk with both changes | The two `sed` lines ran in the wrong file, or the file was edited by hand | Press `s` to split the hunk, or `q`, `git restore src/cart.py` and rerun the two `sed` lines |
| You pressed `y` for the debug hunk | It's staged | `git restore --staged src/cart.py`, then `git add -p` again |
| A commit was made with the debug line | It's local | `git reset --soft HEAD~1`, `git restore --staged src/cart.py`, then redo Step 3 from `git add -p` |
| An editor opens during `git revert` or `git commit` | No `--no-edit` / `-m` | In nano: `Ctrl+O`, Enter, `Ctrl+X` saves and continues |
| `fixit.sh` says *You have uncommitted changes* | The replay protects your work | `git status`; commit or `git restore` the files, then run it again |
| `git bisect` left you on a detached `HEAD` | Bisect wasn't reset | `git bisect reset` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Nothing to clean: keep `ob-storefront` (lab 0402 starts a fresh copy, so experimenting here is safe).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Changes move **working tree → staging area → commit**; `git add -p` stages only the lines you choose.
- History answers questions: `log -- <file>`, `show`, `blame`, `log -S`, `--diff-filter=A`.
- `.gitignore` keeps untracked files out; `git rm --cached` stops tracking a file. A committed secret is **rotated**, not just
  deleted.
- Undo by situation: `restore`, `restore --staged`, `--amend` (unpushed), `revert` (shared), `reset --soft/--mixed/--hard` (local).
- Commits are hard to lose: the **reflog** remembers every `HEAD` position for at least 30 days.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Interactive rebase (`git rebase -i`) to reorder, squash and reword local commits
- Removing a file from all of history (`git filter-repo`) after a leak
- `git worktree` (two branches checked out at once) and `git stash` (lab 0402)
- Git internals: blobs, trees, commits and refs in `.git/objects`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Git Basics: Recording Changes](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository) · [Viewing the Commit History](https://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History)
- [Git Basics: Undoing Things](https://git-scm.com/book/en/v2/Git-Basics-Undoing-Things) · [Reset Demystified](https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified)
- [git-reflog](https://git-scm.com/docs/git-reflog) · [git-bisect](https://git-scm.com/docs/git-bisect) · [gitignore](https://git-scm.com/docs/gitignore)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0402 — Branches, Merges and Conflicts](0402-branches-merges-conflicts.md)
