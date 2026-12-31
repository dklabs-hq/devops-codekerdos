# 0403 — GitHub: Remotes, Push, Pull and Teamwork Without Fights

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 4 · Git & Source Control | 20 · GitHub Collaboration | ⭐ Core 55 min · 🚀 Stretch 15 min | 🟢 Free: a free GitHub account, public repository | Git, GitHub, GitHub CLI (`gh`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

So far every repository lived on one laptop. A team needs a **shared copy** that everyone pushes to and pulls from: a
**remote**, hosted on a service like **GitHub**. Your repository and the remote are two complete copies of the history; Git
moves commits between them only when you ask: `push` (yours → remote), `fetch` (remote → yours, without touching your work) and
`pull` (fetch + integrate). Today you secure a GitHub account, sign the CLI in without typing passwords or tokens, publish the
storefront, play a teammate on a "second laptop", and handle the most common team-Git error: **push rejected**.

| Idea | What it means | Today |
|---|---|---|
| **GitHub** | Hosting for Git repositories + collaboration (PRs, issues, reviews) | `github.com/<you>/ob-storefront` |
| **Remote** (`origin`) | A named URL of another copy of the repository | `https://github.com/<you>/ob-storefront.git` |
| **Remote-tracking branch** | Your last-known picture of a remote branch | `origin/main` |
| **Upstream** | The remote branch your local branch pushes to and pulls from | `main` ⇄ `origin/main` |
| **`gh`** | GitHub's official CLI: sign-in, repos, PRs, issues from the terminal | `gh auth login`, `gh repo create` |
| **Non-fast-forward rejection** | The remote has commits you don't have; Git refuses to overwrite them | the Fix-it |

> 💡 **Analogy:** GitHub is the **shared notice board** in the office. Everyone has a **photocopy** of it at their desk (local
> repository). `fetch` = look at the board and update your notes about it; `pull` = also copy the new notices onto your photocopy;
> `push` = pin your new notices on the board, which works only if you've seen everything already pinned there.

![Local and remote: your laptop and Ravi's laptop each have a full repository with main and origin/main; GitHub holds the shared repository; push sends commits up, fetch brings them down into origin/main, pull fetches and integrates; a push is rejected when GitHub has commits you haven't fetched, and pull --rebase then push fixes it](images/0403-local-remote.svg)

### Your scenario

> 🎫 **Ticket OB-4031 · from Meera:** "The storefront lives only on laptops. Put it on GitHub, under your account, so the team
> can collaborate. Use the GitHub CLI and no passwords or tokens in files. Then show me what happens when two of us push at the
> same time."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Secure a GitHub account: two-factor authentication and a private (noreply) commit email
- Install the GitHub CLI and sign Git in through it, without storing a password or pasting a token
- Publish a local repository to GitHub and explain `origin`, `origin/main` and upstream tracking
- Clone, fetch, pull and push; tell `fetch` from `pull`
- Fix a rejected push without `--force`, keeping history linear with `pull --rebase`
- (Stretch) Sign commits with an SSH key so GitHub marks them **Verified**

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0401](../session-19-git-core/0401-commits-history-undo.md) · [0402](../session-19-git-core/0402-branches-merges-conflicts.md) | Commits, branches, merges |
| A GitHub account | [github.com/signup](https://github.com/signup): free plan; pick a professional username (it goes on your CV) |
| An authenticator app on your phone | Google Authenticator, Microsoft Authenticator or similar (for Step 2) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0403
cat > ~/codekerdos/labs/0403/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0403 — Start here. Builds the storefront repository you'll publish on GitHub, and the Fix-it replay script.
# Safe to run again: an existing repository is kept, never overwritten.
set -euo pipefail
W="$HOME/codekerdos/labs/0403"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v git >/dev/null || { echo "  ✖ git missing → sudo apt install -y git"; exit 1; }
[ -n "$(git config --global user.name)" ] || { echo "  ✖ No Git identity → lab 0401, Step 1"; exit 1; }
as() {   # as "<name>" "<date>" <git args…>   → run git as a teammate, at a fixed date
  local n=$1 d=$2; shift 2
  local e; e="$(printf '%s' "${n%% *}" | tr 'A-Z' 'a-z')@orbitbazaar.example"
  GIT_AUTHOR_NAME="$n" GIT_AUTHOR_EMAIL="$e" GIT_AUTHOR_DATE="$d" \
  GIT_COMMITTER_NAME="$n" GIT_COMMITTER_EMAIL="$e" GIT_COMMITTER_DATE="$d" git -c commit.gpgsign=false "$@"
}
if [ -d ob-storefront/.git ]; then
  ok "ob-storefront already exists: keeping it (to start over: rm -rf ~/codekerdos/labs/0403/ob-storefront)"
else
  mkdir -p ob-storefront/site ob-storefront/src ob-storefront/tests && cd ob-storefront
  git init -q -b main
  printf '# Orbit Bazaar storefront\n\nHome page in `site/`, cart and catalogue in `src/`, tests in `tests/`.\n\nRun `./test.sh` before every commit.\n' > README.md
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
    <li>Bag 9 · ₹1,499</li>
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
  cat >> src/cart.py <<'EOF'


COUPONS = {"FESTIVE10": 10, "WELCOME50": 50}   # code → rupees off


def apply_coupon(amount, code):
    """Amount after a coupon, never below zero."""
    return max(amount - COUPONS.get(code.upper(), 0), 0)
EOF
  cat >> tests/test_cart.py <<'EOF'

    def test_coupon_is_case_insensitive(self):
        self.assertEqual(cart.apply_coupon(500, "festive10"), 490)
EOF
  git add -A && as "Asha Verma" "2026-11-07T12:30:00+05:30" commit -q -m "OB-4002: coupon codes"
  cat > src/catalog.py <<'EOF'
"""Orbit Bazaar product catalogue."""

PRODUCTS = [
    {"sku": "OB-1001", "name": "Shoe 42", "price": 1299, "stock": 12},
    {"sku": "OB-1002", "name": "Mug 7", "price": 349, "stock": 3},
    {"sku": "OB-1003", "name": "Lamp 3", "price": 899, "stock": 0},
    {"sku": "OB-1004", "name": "Bag 9", "price": 1499, "stock": 25},
]


def search(query):
    """Products whose name contains the query."""
    return [p for p in PRODUCTS if query in p["name"]]


def price_of(sku):
    """Price of one product, by SKU."""
    for p in PRODUCTS:
        if p["sku"] == sku:
            return p["price"]
    raise KeyError(sku)
EOF
  cat > tests/test_catalog.py <<'EOF'
import pathlib
import sys
import unittest

sys.path.insert(0, str(pathlib.Path(__file__).resolve().parent.parent / "src"))
import catalog  # noqa: E402


class CatalogTest(unittest.TestCase):
    def test_search_finds_by_name(self):
        self.assertEqual([p["sku"] for p in catalog.search("Mug")], ["OB-1002"])

    def test_price_of(self):
        self.assertEqual(catalog.price_of("OB-1001"), 1299)
EOF
  git add -A && as "Ravi Kumar" "2026-11-12T17:00:00+05:30" commit -q -m "OB-4003: product catalogue with search"
  cd "$W"; ok "ob-storefront: 3 commits by Meera, Asha and Ravi (not on GitHub yet)"
fi
cat > fixit.sh <<'EOF'
#!/usr/bin/env bash
# Lab 0403 Fix-it: Ravi pushes a change to GitHub from his laptop (the clone you made in Step 5).
set -euo pipefail
cd "$HOME/codekerdos/labs/0403/ravi-laptop" 2>/dev/null || { echo "✖ ~/codekerdos/labs/0403/ravi-laptop not found → Step 5 first"; exit 1; }
[ "$(git config user.name)" = "Ravi Kumar" ] || { echo "✖ ravi-laptop isn't configured as Ravi → Step 5"; exit 1; }
git switch -q main && git pull -q --ff-only
if git log --format=%s | grep -q '^OB-4034'; then echo "✖ Ravi already pushed OB-4034: nothing to replay"; exit 1; fi
sed -i 's/^FREE_DELIVERY_FROM = 799 /FREE_DELIVERY_FROM = 699 /' src/cart.py
sed -i 's/orders over ₹799/orders over ₹699/' site/index.html
git -c commit.gpgsign=false commit -q -am "OB-4034: free delivery from ₹699"
git push -q
git log --oneline -1
echo "Ravi pushed OB-4034 to GitHub. Now do the Fix-it steps in YOUR copy (~/codekerdos/labs/0403/ob-storefront)."
EOF
chmod +x fixit.sh
ok "fixit.sh (for the Fix-it)"
echo "READY — next: Step 1 installs the GitHub CLI"
START_SH
mv ~/codekerdos/labs/0403/start-lab.sh.tmp ~/codekerdos/labs/0403/start-lab.sh && chmod +x ~/codekerdos/labs/0403/start-lab.sh && ~/codekerdos/labs/0403/start-lab.sh
```

</details>

```bash
cd ~/codekerdos/labs/0403/ob-storefront
git log --format='%h %an  %s'
git remote -v
```

✅ **Checkpoint:** `READY`; three commits (Ravi, Asha, Meera); `git remote -v` prints nothing: no remote yet.

---

### ⭐ Step 1 — Install the GitHub CLI

On Ubuntu (WSL2), add GitHub's package repository and install `gh`, one command at a time:

```bash
sudo mkdir -p -m 755 /etc/apt/keyrings
wget -qO- https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null
sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install -y gh
gh --version
```

On macOS: `brew install gh`.

**🔍 Why GitHub's repository and not plain `apt install gh`:** Ubuntu's own package is often years old; GitHub's repository
(signed with the key you just installed) gives the current version, and `sudo apt upgrade` keeps it current.

✅ **Checkpoint:** `gh version 2.x.x (…)`. (If `wget: command not found`: `sudo apt install -y wget` and run the second line
again.)

---

### ⭐ Step 2 — Secure Your GitHub Account  ·  👀 in the browser

Your GitHub account will hold your portfolio and, at work, your employer's code. Lock it down before using it.

1. Sign in at [github.com](https://github.com). **Settings** (your avatar, top right) → **Password and authentication** →
   **Two-factor authentication** → **Enable**: scan the QR code with your authenticator app, enter the 6-digit code, and **save
   the recovery codes** somewhere offline (not in a repository, not in a chat).
2. **Settings → Emails**: tick **Keep my email addresses private** and **Block command line pushes that expose my email**. Copy
   the address shown under the first option: `12345678+yourname@users.noreply.github.com`.
3. Use that address for every commit from now on:

```bash
git config --global user.email "12345678+yourname@users.noreply.github.com"
git config --global user.email
```

**🔍 Why**

| Setting | Protects against |
|---|---|
| Two-factor authentication | A stolen or reused password alone can't sign in (GitHub requires 2FA from everyone who contributes code) |
| Private email | Your personal email isn't published in every public commit (spam, phishing) |
| Block command line pushes that expose my email | A forgotten old setting can't leak it: the push is refused instead |

✅ **Checkpoint:** GitHub shows **Two-factor authentication: Enabled**; `git config --global user.email` prints your noreply
address (use **your** number and username, not the example).

---

### ⭐ Step 3 — Sign Git In Through the GitHub CLI

```bash
gh auth login --hostname github.com --git-protocol https --web
```

1. `gh` prints a **one-time code** such as `ABCD-1234` and asks you to press Enter to open the browser.
2. In WSL the browser may not open by itself: open **https://github.com/login/device** in your Windows browser and type the code.
3. Click **Authorize GitHub CLI**. If `gh` asks *Authenticate Git with your GitHub credentials?*, answer `Y`.

Then connect Git to it and check:

```bash
gh auth setup-git
gh auth status
git config --global --get-regexp 'credential.*helper'
```

**🔍 What happened**

| Piece | Meaning |
|---|---|
| `gh auth login --web` | Browser-based sign-in (OAuth device flow): you never type a password or paste a token in the terminal |
| `--git-protocol https` | Git talks to GitHub over HTTPS (works through office firewalls) |
| `gh auth setup-git` | Makes `gh` Git's **credential helper**: `git push` asks `gh` for a token instead of asking you |
| `gh auth status` | Which account, which scopes, where the token is stored (system keyring, or a file under `~/.config/gh/`) |

> ⚠️ The token `gh` stores **is your GitHub identity**. Never copy `~/.config/gh/hosts.yml`, never paste a token into chats,
> screenshots or AI tools, and run `gh auth logout` on any shared computer. Personal access tokens typed into scripts or saved in
> repositories are how most GitHub accounts get compromised.

✅ **Checkpoint:** `✓ Logged in to github.com account <you>`, `Git operations protocol: https`; the last command prints lines
ending in `!/usr/bin/gh auth git-credential` (or `…/gh auth git-credential` on macOS).

---

### ⭐ Step 4 — Publish the Storefront

```bash
cd ~/codekerdos/labs/0403/ob-storefront
gh repo create ob-storefront --public --source . --remote origin --push \
  --description "Orbit Bazaar storefront: Codekerdos Phase 4 labs"
git remote -v
git branch -vv
gh repo view --json url,visibility,defaultBranchRef --jq '"\(.url)  \(.visibility)  default branch: \(.defaultBranchRef.name)"'
```

**🔍 What happened**

| Part | Meaning |
|---|---|
| `gh repo create ob-storefront --public` | A new, empty repository `<you>/ob-storefront` on GitHub |
| `--source . --remote origin` | This folder is the source; add the GitHub URL as a remote called `origin` |
| `--push` | Push `main` and set it to track `origin/main` (like `git push -u origin main`) |
| `git branch -vv` | `* main 1a2b3c4 [origin/main] OB-4003: …`: the upstream is in brackets |

> 💡 **Public on purpose:** branch protection is free on public repositories (lab 0404), and these labs become portfolio evidence.
> The flip side: anything you push is visible to the world forever, which is why `.gitignore` lists `.env` and why no real key
> ever goes into a repository.

👀 Open the URL. Click **3 commits** to see the history, open a commit to see its diff, then open `src/cart.py` and click **Blame**:
the same answers as `git log` and `git blame`, in the browser.

✅ **Checkpoint:** `origin  https://github.com/<you>/ob-storefront.git (fetch)` and `(push)`; `git branch -vv` shows
`[origin/main]`; the last line ends in `PUBLIC  default branch: main`.

---

### ⭐ Step 5 — A Teammate's Laptop

To see collaboration without a second person, make a second clone and configure it as **Ravi**. Identity settings without
`--global` apply to that repository only:

```bash
gh repo clone ob-storefront ~/codekerdos/labs/0403/ravi-laptop
cd ~/codekerdos/labs/0403/ravi-laptop
git config user.name "Ravi Kumar"
git config user.email "ravi@orbitbazaar.example"
git config user.name
git config --global user.name
```

> 🎫 **Ticket OB-4032 · for Ravi:** "Mug 7 is now ₹299."

```bash
cd ~/codekerdos/labs/0403/ravi-laptop
sed -i 's/"price": 349/"price": 299/' src/catalog.py
sed -i 's/Mug 7 · ₹349/Mug 7 · ₹299/' site/index.html
./test.sh
git commit -am "OB-4032: mug price ₹299"
git push
```

✅ **Checkpoint:** `git config user.name` prints `Ravi Kumar` here, `--global` still prints your name; the push ends with
`main -> main`. On GitHub the newest commit shows **Ravi Kumar** (pushed with your credentials: GitHub trusts whatever author a
commit claims, which is why the stretch step signs commits).

---

### ⭐ Step 6 — Fetch, Inspect, Pull

Back in **your** copy:

```bash
cd ~/codekerdos/labs/0403/ob-storefront
git status -sb
git fetch
git status -sb
git log --oneline main..origin/main | tee ~/codekerdos/labs/0403/incoming.txt
git diff --stat main origin/main
git pull --ff-only
git log --oneline -3
```

**🔍 Moving commits between copies**

| Command | Direction | Touches your files? |
|---|---|---|
| `git fetch` | remote → `origin/main` | **No**: only updates your picture of the remote |
| `git pull` | `fetch` + integrate into `main` (merge, rebase or fast-forward) | Yes |
| `git push` | your branch → remote | No |
| `git log main..origin/main` | Commits on the remote that you don't have yet | No |
| `git pull --ff-only` | Integrate only if it's a fast-forward, otherwise stop | Yes |

✅ **Checkpoint:** before `fetch`, `## main...origin/main` (Git doesn't know yet); after it, `## main...origin/main [behind 1]`;
`incoming.txt` lists `OB-4032: mug price ₹299`; after the pull, it's your newest commit.

---

### 🚀 Step 7 — Signed Commits: the Verified Badge  ·  *stretch*

Anyone can write `Ravi Kumar` in a commit. A **signed** commit proves which key made it, and GitHub shows **Verified** when the key
belongs to the account. Git can sign with an SSH key:

```bash
ssh-keygen -t ed25519 -C "git signing (WSL)" -f ~/.ssh/id_ed25519_signing
gh auth refresh -h github.com -s admin:ssh_signing_key
gh ssh-key add ~/.ssh/id_ed25519_signing.pub --type signing --title "WSL signing key"
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519_signing.pub
git config --global commit.gpgsign true
echo "$(git config --global user.email) $(cat ~/.ssh/id_ed25519_signing.pub)" > ~/.ssh/allowed_signers
git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
```

Set a passphrase when `ssh-keygen` asks (it protects the key if the laptop is stolen). `gh auth refresh` opens the browser again to
grant the extra permission. Now make a signed commit and push it:

```bash
cd ~/codekerdos/labs/0403/ob-storefront
git commit --allow-empty -m "OB-4035: first signed commit"
git log --show-signature -1
git push
gh api 'repos/{owner}/{repo}/commits/main' --jq '.commit.verification | "verified: \(.verified)  reason: \(.reason)"'
```

✅ **Checkpoint:** `Good "git" signature for <your noreply email>`; GitHub answers `verified: true  reason: valid` and shows a green
**Verified** badge on the commit. (`reason: unknown_key` = the key wasn't added as a *signing* key; `bad_email` = the commit email
isn't one of your GitHub emails.)

---

## 🧪 Fix-it: "Push Rejected"  ·  ~10 min

> 🎫 **Incident OB-4033 · you:** "Meera asked for a contact page. I committed it and pushed. Git says *rejected*. Should I use
> `--force`, like someone on a forum said?"

Replay it. First Ravi pushes from his laptop, then you commit and push from yours:

```bash
~/codekerdos/labs/0403/fixit.sh
cd ~/codekerdos/labs/0403/ob-storefront
printf '<!doctype html>\n<html lang="en">\n<body>\n  <h1>Contact us</h1>\n  <p>support@orbitbazaar.example</p>\n</body>\n</html>\n' > site/contact.html
git add site/contact.html
git commit -m "OB-4033: contact page"
git push
```

1. Read the error. What exactly does Git refuse, and why?
2. What would `git push --force` do to Ravi's commit?
3. Get your commit onto GitHub **without a merge commit** and without losing Ravi's work. Prove the history is a straight line.
4. Make that the default for every future `git pull`.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–4, with the commands</summary>

1. `! [rejected] main -> main (fetch first)` / `Updates were rejected because the remote contains work that you do not have
   locally`. GitHub's `main` has Ravi's **OB-4034**, which your `main` doesn't contain. Accepting your push would mean replacing
   GitHub's `main` with a history that lacks his commit, a **non-fast-forward** update, so Git refuses.
2. `--force` makes GitHub's `main` exactly your `main`: Ravi's commit **disappears from GitHub**, and the next person to pull gets a
   confusing history. Never force-push a shared branch. (Lab 0404 makes GitHub refuse it anyway.)
3. Get Ravi's commit, replay yours on top of it, test, push:

```bash
cd ~/codekerdos/labs/0403/ob-storefront
git pull --rebase
git log --oneline --graph -4
./test.sh
git push
```

   `Successfully rebased and updated refs/heads/main.`; the graph is a straight line: `OB-4033: contact page` on top of `OB-4034:
   free delivery from ₹699`; the tests are `OK`; the push ends with `main -> main`. (A plain `git pull` would have created a merge
   commit *Merge branch 'main' of github.com:…*, which is noise in history.)

4. Set the default once per machine:

```bash
git config --global pull.rebase true
```

   From now on `git pull` rebases your local commits on top of what you fetched. If the rebase hits a conflict, resolve it like
   in lab 0402, then `git add <file>` and `git rebase --continue` (or `git rebase --abort`).

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0403/incident.md <<'EOF'
Symptom: <what git push said>
Cause:   <why GitHub refused it>
Fix:     <the commands, and the proof>
EOF
nano ~/codekerdos/labs/0403/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0403/incident.md <<'EOF'
Symptom: git push of OB-4033 (contact page) was rejected: "! [rejected] main -> main (fetch first)"
Cause:   Ravi had pushed OB-4034 to GitHub first; my main didn't contain it, so my push was a non-fast-forward and would have removed his commit
Fix:     git pull --rebase (my commit replayed on top of OB-4034, no merge commit), ./test.sh OK, git push accepted; set pull.rebase true; never --force on main
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0403/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Company repositories live in a GitHub **organization** with SSO; access is granted to teams, and leaving the company removes it.
- 2FA is enforced organization-wide; commits are often required to be **signed**, and branch rules block force pushes (lab 0404).
- People don't push to `main` at all: they push **branches** and open pull requests (lab 0404). The rejected push you fixed today
  then happens on branches, and is solved the same way.
- Automation (CI, deploy jobs) authenticates with short-lived tokens issued per run, never with a person's token in a file.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0403
cat > ~/codekerdos/labs/0403/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0403 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0403/verify-result.txt for submission.
# Read-only: it reads your Git repositories and your GitHub account through the GitHub API; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0403; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
LIST=$(g "repos/$REPO/commits?per_page=30" --jq '.[] | [.sha, .commit.author.name, (.commit.message | split("\n")[0]), (.parents | length)] | @tsv')
c_gh()        { gh auth status >/dev/null 2>&1 && git config --global --get-regexp 'credential.*helper' | grep -q 'gh auth git-credential'; }
c_email()     { git config --global user.email | grep -q '@users\.noreply\.github\.com$'; }
c_repo()      { [ "$(g "repos/$REPO" --jq .visibility)" = public ]; }
c_remote()    { git -C "$R" remote get-url origin | grep -qE "github\.com[:/]$GHUSER/ob-storefront(\.git)?$" \
                && [ "$(git -C "$R" rev-parse --abbrev-ref 'main@{upstream}')" = origin/main ]; }
c_ravi()      { [ "$(printf '%s\n' "$LIST" | awk -F'\t' '$2 == "Ravi Kumar" && $3 ~ /^OB-403[24]: / {n++} END {print n+0}')" -ge 2 ]; }
c_incoming()  { grep -q 'OB-4032: mug price' "$DIR/incoming.txt"; }
c_linear()    { local mine parent; mine=$(printf '%s\n' "$LIST" | awk -F'\t' '$3 ~ /^OB-4033: / {print $1; exit}')
                [ -n "$mine" ] && ! printf '%s\n' "$LIST" | cut -f3 | grep -q "^Merge branch 'main' of" || return 1
                parent=$(g "repos/$REPO/commits/$mine" --jq '.parents[0].sha')
                printf '%s\n' "$LIST" | awk -F'\t' -v p="$parent" '$1 == p {print $3}' | grep -q '^OB-4034: '; }
c_insync()    { local l; l=$(git -C "$R" rev-parse main 2>/dev/null) && [ -n "$l" ] && [ "$l" = "$(g "repos/$REPO/commits/main" --jq .sha)" ]; }
c_pullrebase(){ [ "$(git config --global pull.rebase)" = true ]; }
c_incident()  { incident "$DIR/incident.md"; }
c_signed()    { [ "$(g "repos/$REPO/commits?per_page=10" --jq '[.[] | select(.commit.verification.verified)] | length')" -ge 1 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "gh signed in and Git's credential helper"         "Step 3: gh auth login, gh auth setup-git" c_gh
check 5  core    "Commit email is your GitHub noreply address"      "Step 2" c_email
check 10 core    "<you>/ob-storefront exists and is public"         "Step 4: gh repo create … --public" c_repo
check 10 core    "origin points at it, main tracks origin/main"     "Step 4: --remote origin --push" c_remote
check 10 core    "Ravi's commits OB-4032 and OB-4034 on GitHub"     "Step 5 and fixit.sh" c_ravi
check 10 core    "incoming.txt lists Ravi's OB-4032"                "Step 6: git log main..origin/main" c_incoming
check 15 core    "OB-4033 on top of OB-4034, no merge commit"       "Fix-it: git pull --rebase, git push" c_linear
check 10 core    "Local main = GitHub main"                         "Fix-it: git push" c_insync
check 5  core    "pull.rebase = true"                               "Fix-it question 4" c_pullrebase
check 15 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 5  stretch "A Verified (signed) commit on main"               "Step 7" c_signed
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0403/verify.sh.tmp ~/codekerdos/labs/0403/verify.sh && chmod +x ~/codekerdos/labs/0403/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0403/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0403/verify.sh
```

| Check | Points |
|---|---|
| Sign-in, email, repository, remote | 35 |
| Ravi's commits, `incoming.txt` | 20 |
| The rejected-push fix | 30 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0403/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0403`
3. The URL of your repository: `https://github.com/<you>/ob-storefront`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `gh: command not found` after Step 1 | The `apt update` line failed (proxy, typo) | Run the Step 1 lines again one by one and read each error |
| The browser doesn't open in `gh auth login` | WSL has no Linux browser | Open `https://github.com/login/device` in Windows and type the code |
| `Username for 'https://github.com':` prompt on push | `gh auth setup-git` not run | `gh auth setup-git`, then push again. Never type a password or token there |
| `GraphQL: Name already exists on this account` | `ob-storefront` already exists (an earlier attempt) | Use it: `git remote add origin https://github.com/<you>/ob-storefront.git` then `git push -u origin main`; or delete it on GitHub (Settings → Danger Zone) and rerun |
| `! [remote rejected] main -> main (push declined due to email privacy restrictions)` | A commit carries your private email | `git config --global user.email <noreply>`, then `git commit --amend --reset-author --no-edit` and push |
| `fatal: Need to specify how to reconcile divergent branches` on `git pull` | Local and remote both have new commits, and no default is set | `git pull --rebase` (and the Fix-it's question 4) |
| `gh ssh-key add`: `HTTP 404` or `missing scope` | The token lacks the signing-key permission | `gh auth refresh -h github.com -s admin:ssh_signing_key` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep `ob-storefront` on GitHub: labs 0404–0406 build on it. You can delete the `ravi-laptop` folder:

```bash
rm -rf ~/codekerdos/labs/0403/ravi-laptop
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A **remote** is another full copy; `origin/main` is your last-known picture of it; **upstream** links `main` to `origin/main`.
- `fetch` looks, `pull` integrates, `push` publishes. `git log main..origin/main` shows what's coming.
- Push is refused when the remote has commits you lack: **`git pull --rebase`, test, push**. Never `--force` a shared branch.
- Secure the account (2FA, noreply email) and let `gh` handle credentials: no passwords or tokens in files, chats or AI tools.
- Commit authorship is just text; **signed commits** (Verified) prove who made them.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- SSH keys for Git transport (`git@github.com:…` URLs) instead of HTTPS
- Forks and the fork-and-pull-request model of open source (`gh repo fork`)
- Multiple remotes (`upstream` vs `origin`) and `git push --force-with-lease` (lab 0407 uses it on a personal branch)
- GitHub organizations, teams and SSO

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Git Basics: Working with Remotes](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes) · [git-pull](https://git-scm.com/docs/git-pull)
- [GitHub CLI manual](https://cli.github.com/manual/) · [gh auth login](https://cli.github.com/manual/gh_auth_login) · [gh repo create](https://cli.github.com/manual/gh_repo_create)
- [Configuring two-factor authentication](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication)
- [Setting your commit email address](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address) · [About commit signature verification](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0404 — Pull Requests, Issues, Reviews and Protected Branches](0404-pull-requests-issues-reviews.md)
