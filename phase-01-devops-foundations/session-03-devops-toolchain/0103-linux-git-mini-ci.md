# 0103 — The Toolchain in Action, Part 1: Linux, Git and a Mini CI Server

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 1 · DevOps Foundations | 3 · The DevOps Toolchain | ⭐ Core 50 min · 🚀 Stretch 10 min | 🟢 Free | Bash, **Git** |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

The bootcamp's main tools are **Linux, Git, Jenkins, Docker, Kubernetes, Terraform and AWS**. Every
one of them exists because teams kept hitting the same painful problem. In this lab and the next you
first **feel the problem**, then see the idea each tool uses to solve it. Today: Linux, Git, and the
idea behind Jenkins.

| Tool | The problem it solves | In this lab |
|---|---|---|
| **Linux** | Servers need an operating system that is free, stable, scriptable and runs everywhere | You look at the Linux (or macOS) you're using |
| **Git** | "Which copy is the real one? Who changed the price? How do I undo that?" | You replace a folder of copies with Git history |
| **Jenkins** (CI) | "Did anyone run the tests before this went out?" | Git runs the tests **automatically** on every commit, like a tiny CI server |

![Three stations: Linux under everything, Git turning a pile of file copies into a history of commits, and a CI server running tests on every commit and recording passed or failed builds](images/0103-linux-git-ci.svg)

### Your scenario

> 🎫 **Ticket OB-1301 · from the CTO:** "Last week two people edited the homepage at the same time and
> one overwrote the other's prices. Then an untested change went live. Show the team how Git and
> automatic testing stop both problems."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain why servers, and almost every DevOps tool, run on Linux
- Explain the problem **version control** solves, and use Git's core loop: `init`, `status`, `add`,
  `commit`, `log`, `diff`, `restore`
- Explain **continuous integration (CI)**: tests run automatically on every change, and the result is
  recorded
- See a CI check catch a bad commit, and fix it with a new commit

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0102](../session-02-devops-lifecycle/0102-ship-a-feature-lifecycle.md) done | You know build, test, exit codes and `&&` |
| Git installed | `git --version` prints `git version 2.…` |

> 🍎 **Mac:** `git` comes with Apple's Command Line Tools (`xcode-select --install` if it's missing).
> Ubuntu (WSL2 and EC2) already has it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0103
cat > ~/codekerdos/labs/0103/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0103 — Start here. Creates the homepage project the team has been sharing by copying files.
# Safe to run again: it never touches a Git repository you've already created.
set -euo pipefail
W="$HOME/codekerdos/labs/0103"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
if [ -d .git ]; then echo "  ℹ Git repository already exists: nothing changed"; echo "READY — your project is in $W"; exit 0; fi
mkdir -p site old-copies
cat > site/index.html <<'EOF_HTML'
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Orbit Bazaar</title>
</head>
<body style="font-family: sans-serif; max-width: 640px; margin: 40px auto;">
  <h1>🛒 Orbit Bazaar</h1>
  <p style="background:#635BFF; color:#fff; padding:8px;">🚚 Free delivery on orders over ₹999</p>
  <h2>Today's deals</h2>
  <ul>
    <li>Space-grade water bottle — ₹499</li>
    <li>Moon-dust coffee, 250 g — ₹349</li>
    <li>Zero-gravity pillow — ₹899</li>
  </ul>
</body>
</html>
EOF_HTML
sed 's/₹499/₹549/' site/index.html > old-copies/index-final.html
sed 's/₹349/₹329/' site/index.html > old-copies/index-final-v2.html
sed 's/₹899/₹949/' site/index.html > "old-copies/index-final-v2-REAL (Ravi).html"
printf '%s\n' ci.log start-lab.sh verify.sh verify-result.txt incident.md answers.md > .gitignore
ok "site/index.html, and three old copies in old-copies/"

cat > test.sh <<'EOF_SH'
#!/usr/bin/env bash
# TEST: automatic checks on site/index.html. Exit code 0 means every test passed.
set -u
cd "$(dirname "$0")"
PAGE=site/index.html; FAIL=0
pass() { echo "  ✅ $1"; }
fail() { echo "  ❌ $1"; FAIL=$((FAIL + 1)); }
if grep -q '<title>Orbit Bazaar</title>' "$PAGE"; then pass "the page has the Orbit Bazaar title"; else fail "the page has the Orbit Bazaar title"; fi
if grep -q 'Free delivery' "$PAGE"; then pass "the free-delivery banner is on the page"; else fail "the free-delivery banner is on the page"; fi
if [ "$(grep -c '<li>' "$PAGE")" -ge 3 ]; then pass "at least three deals are listed"; else fail "at least three deals are listed"; fi
if grep -q 'TODO' "$PAGE"; then fail "no TODO notes are left on the page"; else pass "no TODO notes are left on the page"; fi
[ "$FAIL" -eq 0 ]
EOF_SH
chmod +x test.sh
ok "test.sh (the same kind of tests as lab 0102)"
command -v git >/dev/null && ok "git found: $(git --version)" || echo "  ✖ git is missing: sudo apt install -y git   (Mac: xcode-select --install)"
echo "READY — your project is in $W"
START_SH
mv ~/codekerdos/labs/0103/start-lab.sh.tmp ~/codekerdos/labs/0103/start-lab.sh && chmod +x ~/codekerdos/labs/0103/start-lab.sh && ~/codekerdos/labs/0103/start-lab.sh
```

</details>

```bash
cd ~/codekerdos/labs/0103
ls -R
```

✅ **Checkpoint:** `READY`; you see `site/index.html`, `test.sh`, and three files in `old-copies/`.

---

### ⭐ Step 1 — Linux: The Ground Everything Stands On

```bash
uname -sr
cat /etc/os-release | head -3
nproc
df -h ~ | tail -1
```

> 🍎 **Mac:** `uname -sr` works; instead of the other three run `sw_vers`, `sysctl -n hw.ncpu` and
> `df -h ~ | tail -1`.

**🔍 What you see:** the kernel (`Linux 6.…`), the distribution (`Ubuntu 24.04`), the number of CPUs,
and the free disk space in your home folder.

| Why Linux runs the servers | What it means for you |
|---|---|
| Free and open source | No licence per server, so a company can run thousands |
| Stable, runs for months without a reboot | Servers stay up |
| Everything is a command or a text file | Everything can be **scripted**, which is what DevOps automates |
| The base of every other tool here | Docker containers, Kubernetes nodes, Jenkins agents and most AWS servers run Linux |

> 🍎 macOS isn't Linux, but both are **Unix-like**: the same shell, the same core commands, the same
> ideas. That's why your Mac works for these labs, with small differences that the 🍎 notes point out.

✅ **Checkpoint:** you can say which kernel, which OS and how many CPUs your machine has.

---

### ⭐ Step 2 — Feel the Problem Git Solves

```bash
ls -l old-copies/
diff site/index.html old-copies/index-final.html
```

Without Git, this is how the team "versioned" the page. Answer for yourself:

- Which file is live? Which one is newest?
- Who changed the water bottle price to ₹549, and why?
- Ravi's copy changed the pillow price. Is that change in `site/index.html`?

**🔍 What `diff` does:** shows the lines that differ between two files. `<` is a line from the first
file, `>` the matching line from the second.

✅ **Checkpoint:** `diff` shows the water bottle line twice: `₹499` (`<`) and `₹549` (`>`). And you can't
answer the questions from the files alone. That's the problem.

---

### ⭐ Step 3 — Tell Git Who You Are (Once per Machine)

```bash
git config --global user.name
git config --global user.email
```

If either line prints nothing, set it (your real name, and the email you'll use for GitHub):

```bash
git config --global user.name "Priya Sharma"
git config --global user.email "priya@example.com"
```

**🔍 Why:** every commit records **who** made it. That answers "who changed the price?" forever.

✅ **Checkpoint:** your name and email are printed.

---

### ⭐ Step 4 — Start the History: Your First Commit

```bash
cd ~/codekerdos/labs/0103
git init -b main
git status
git add site test.sh .gitignore
git status
git commit -m "OB-1301: homepage with free-delivery banner"
git log --oneline
```

**🔍 Git's core loop**

| Command | What it does |
|---|---|
| `git init -b main` | Turns this folder into a Git **repository** (the history lives in a hidden `.git` folder); the main line of history is called `main` |
| `git status` | What changed since the last commit, and what is **staged** for the next one |
| `git add <files>` | **Stage**: put these changes in the box for the next commit |
| `git commit -m "…"` | Save the staged changes as a **commit**: a snapshot with an id, author, time and message |
| `git log --oneline` | The history, newest first, one line per commit |

> 💡 `.gitignore` lists files Git should never track: here the CI log you'll create in Step 6 and the
> lab's own helper files (`verify.sh`, `incident.md`, …). `old-copies/` is not added: with Git you
> don't need copies any more.

✅ **Checkpoint:** after `add`, `git status` lists three files under `Changes to be committed`; `git log
--oneline` shows one line: a short id such as `3f2a9c1` and your message.

---

### ⭐ Step 5 — Change, See the Difference, Undo a Mistake

> 💡 **vim in 30 seconds:** `vim <file>` opens it · press `i` to start typing · `Esc` to stop typing ·
> type `:wq` and **Enter** to save and quit · `:q!` and **Enter** quits **without** saving.

Ravi's pillow price is the real one. Change `₹899` to `₹949` (the first line does the edit; you could also
make it by hand with `vim site/index.html`), then look at the difference and commit:

```bash
sed 's/₹899/₹949/' site/index.html > /tmp/page && cat /tmp/page > site/index.html
git diff
git add site/index.html
git commit -m "OB-1302: pillow price ₹949 (from Ravi's copy)"
git log --oneline
```

Now make a **mistake** on purpose: delete the coffee line, then undo it with Git:

```bash
grep -v 'Moon-dust' site/index.html > /tmp/page && cat /tmp/page > site/index.html
git diff --stat
git restore site/index.html
git status
grep -c '<li>' site/index.html
```

Now the old copies have no reason to exist:

```bash
rm -r old-copies
```

**🔍 What happened:** `git diff` showed exactly the line that changed (`-` old, `+` new). After the
mistake, `git restore` put the file back to the last commit. Nothing is lost while it's committed.

✅ **Checkpoint:** two commits in `git log --oneline`; after `restore`, `git status` says `nothing to
commit, working tree clean` and `grep -c` prints `3`.

---

### ⭐ Step 6 — Install a Mini CI Server

**Continuous integration (CI)** means: every change is tested **automatically**, and everyone can see
the result. **Jenkins** is a CI server that does this for the whole team (Phase 5). Here, Git's
**hooks** play the same role on your machine: a hook is a script Git runs by itself at a certain
moment, here right after every commit.

<details>
<summary>👉 <b>Click to view</b> — create the CI hook <code>.git/hooks/post-commit</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0103/.git/hooks
cat > ~/codekerdos/labs/0103/.git/hooks/post-commit.tmp <<'END_OF_FILE'
#!/usr/bin/env bash
# A tiny "CI server": Git runs this automatically after every commit.
# It runs the tests on the commit you just made and records the result in ci.log,
# like the build history page of Jenkins.
cd "$(git rev-parse --show-toplevel)" || exit 0
N=1; [ -f ci.log ] && N=$(( $(wc -l < ci.log) + 1 ))
COMMIT=$(git log -1 --format='%h %s')
echo "────────── 🤖 CI build #$N for commit: $COMMIT"
if ./test.sh; then
  RESULT=PASSED; echo "────────── ✅ BUILD #$N PASSED"
else
  RESULT=FAILED; echo "────────── ❌ BUILD #$N FAILED: fix it before anyone deploys this commit"
fi
echo "#$N $(date '+%Y-%m-%d %H:%M:%S') $RESULT $COMMIT" >> ci.log
END_OF_FILE
mv ~/codekerdos/labs/0103/.git/hooks/post-commit.tmp ~/codekerdos/labs/0103/.git/hooks/post-commit && chmod +x ~/codekerdos/labs/0103/.git/hooks/post-commit
echo "✔ .git/hooks/post-commit created in ~/codekerdos/labs/0103"
```

</details>

Trigger it with a good change: a fourth deal, `<li>Solar phone charger — ₹1,299</li>`, under the pillow (the
first line adds it; by hand it would be `vim site/index.html`):

```bash
awk '{ print } /Zero-gravity/ { print "    <li>Solar phone charger — ₹1,299</li>" }' site/index.html > /tmp/page && cat /tmp/page > site/index.html
grep -c '<li>' site/index.html
git add site/index.html
git commit -m "OB-1303: add solar phone charger deal"
cat ci.log
```

✅ **Checkpoint:** `grep -c` prints `4`; after the commit, the output ends with `✅ BUILD #1 PASSED`, and `ci.log`
has a line `#1 … PASSED …`. (`nothing to commit` and no CI lines? The page didn't change: run the `awk` line.)

---

### ⭐ Step 7 — Watch CI Catch a Bad Commit

A teammate commits a change that still has a `TODO` in it:

```bash
awk '/Zero-gravity/ { print "    <li>Star map poster — ₹199 <!-- TODO: check price --></li>" } { print }' site/index.html > /tmp/page && cat /tmp/page > site/index.html
git add site/index.html
git commit -m "OB-1304: add star map poster"
```

Read the output, then fix it with a **new** commit: remove the comment `<!-- TODO: check price -->` from the
poster line (the first line does it; by hand: `vim site/index.html`):

```bash
sed 's/ <!-- TODO: check price -->//' site/index.html > /tmp/page && cat /tmp/page > site/index.html
grep -c 'TODO' site/index.html
git add site/index.html
git commit -m "OB-1304: remove TODO from star map poster"
cat ci.log
git log --oneline
```

**🔍 What happened:** the commit was **recorded** (Git doesn't refuse it), but CI marked build #2
**FAILED** straight away, so everyone knows not to deploy it. The fix is a new commit, and build #3
passes. With Jenkins, the same happens on a server for the whole team, and failed builds can't reach
production.

✅ **Checkpoint:** `grep -c 'TODO'` prints `0`; `ci.log` shows `#1 … PASSED`, `#2 … FAILED`, `#3 … PASSED`;
`git log --oneline` shows five commits.

---

### 🚀 Step 8 — Answer "Who Changed That Price?"  ·  *stretch*

> 🎫 **Ticket OB-1305 · from finance:** "Who changed the pillow price, when, and why?"

```bash
git log --oneline -- site/index.html
git blame site/index.html | grep pillow
git show --stat $(git log --format=%h --grep OB-1302)
```

**🔍 What you see:** `git blame` shows, for every line, the commit, author and date that last changed
it. `git show` shows one commit in full. Write the answer to finance in one sentence at the end of
`~/codekerdos/labs/0103/answers.md`, on a line starting with `Finance:`.

<details>
<summary>✅ <b>Click to view</b> — answer: the line for finance (paste into your terminal)</summary>

```bash
cd ~/codekerdos/labs/0103
echo "Finance: $(git log -1 --grep OB-1302 --format='%an changed the pillow price to ₹949 on %ad in commit %h (%s), because the copy from Ravi had the correct price')" >> answers.md
cat answers.md
```

</details>


✅ **Checkpoint:** `git blame` shows your name and the `OB-1302` commit on the pillow line.

---

## 🧪 Fix-it: "I Committed, but CI Tested the Old Page"  ·  ~5 min

> 🎫 **Incident OB-1306:** "I changed the banner text and committed, but the commit doesn't contain my
> change, and the page in the commit is still the old one."

Create the problem:

```bash
cd ~/codekerdos/labs/0103
awk '{ sub(/Free delivery on orders over ₹999/, "Free delivery on orders over ₹799") } { print }' site/index.html > /tmp/page && cat /tmp/page > site/index.html
git commit -m "OB-1307: lower the free-delivery threshold"
git status
```

1. What does `git commit` say? Was a commit made?
2. What does `git status` say about `site/index.html`?
3. Make the commit properly, and prove with `git log -1 -p` that the change is in it.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `git commit` prints `no changes added to commit`: **no** commit was made.
2. `git status` lists `site/index.html` under `Changes not staged for commit`. Git only commits what you
   `git add`.
3. ```bash
   git add site/index.html
   git commit -m "OB-1307: lower the free-delivery threshold"
   git log -1 -p
   ```
   `git log -1 -p` shows the `-` (₹999) and `+` (₹799) banner lines, and the CI output appears after the
   commit.

</details>

Record it (the incident file is **not** part of the repository, so CI isn't triggered):

```bash
cat > ~/codekerdos/labs/0103/incident.md <<'EOF'
Symptom: <what git commit and git status said>
Cause:   <why the change was not in the commit>
Fix:     <the commands you ran, and how you proved it>
EOF
vim ~/codekerdos/labs/0103/incident.md
```

In vim: press `i`, replace each `<…>` with your answer, then `Esc`, `:wq`, **Enter**.

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0103/incident.md <<'EOF'
Symptom: git commit printed "no changes added to commit", and git status listed site/index.html under "Changes not staged for commit"
Cause:   the change was never staged with git add, and Git only puts staged changes into a commit, so no commit was made
Fix:     ran git add site/index.html, then git commit -m "OB-1307: lower the free-delivery threshold"; git log -1 -p shows the banner change and CI ran on the commit
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0103/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- The repository lives on a server (GitHub, GitLab) and every developer has a copy. Changes go through
  **branches** and **pull requests**, where teammates review them before they join `main` (Phase 4).
- CI runs on a server, not on a laptop: Jenkins (or a similar service) tests **every push**, and a
  pull request can't be merged while its build is red.
- Commit messages start with the ticket id (`OB-1302: …`), so every change links back to its reason.
- Nothing is edited on a production server by hand. If it isn't in Git, it doesn't exist.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0103
cat > ~/codekerdos/labs/0103/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0103 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0103/verify-result.txt for submission.
# Works on Ubuntu (WSL2 or EC2) and on macOS.
set -u
LAB=0103; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
g() { git -C "$DIR" "$@"; }
c_identity() { [ -n "$(git config --global user.name)" ] && [ -n "$(git config --global user.email)" ] && [ "$(git config --global user.name)" != "Your Name" ]; }
c_repo()     { [ -d "$DIR/.git" ] && [ "$(g rev-list --count HEAD)" -ge 5 ]; }
c_clean()    { [ ! -d "$DIR/old-copies" ] && [ -z "$(g status --porcelain -- site test.sh)" ]; }
c_hook()     { [ -x "$DIR/.git/hooks/post-commit" ] && grep -q 'ci.log' "$DIR/.git/hooks/post-commit"; }
c_cilog()    { grep -q ' FAILED ' "$DIR/ci.log" && awk '/ FAILED /{f=1} f && / PASSED /{p=1} END{exit !p}' "$DIR/ci.log"; }
c_head()     { T=$(mktemp -d) && g archive HEAD | tar -x -C "$T" && (cd "$T" && ./test.sh); R=$?; rm -rf "$T"; return $R; }
c_incident() { incident "$DIR/incident.md"; }
c_blame()    { grep -qiE '^Finance:.{15,}' "$DIR/answers.md"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Git knows your name and email"                 "Step 3: git config --global user.name / user.email" c_identity
check 15 core    "Repository with at least 5 commits"            "Steps 4–7: git add, then git commit -m \"…\"" c_repo
check 10 core    "old-copies/ removed; site and tests committed" "Step 5: rm -r old-copies; git status must be clean" c_clean
check 10 core    "CI hook installed and executable"              "Step 6: paste the Click to view block" c_hook
check 20 core    "ci.log: a FAILED build, then a PASSED one"     "Step 7: commit the TODO, then fix it with a new commit" c_cilog
check 15 core    "The latest commit passes the tests"            "Step 7: remove the TODO, git add, git commit" c_head
check 20 core    "incident.md has Symptom, Cause and Fix"        "Fix-it: fill in all three lines" c_incident
check 10 stretch "answers.md has the answer for finance"         "Step 8: add a line starting with Finance:" c_blame
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0103/verify.sh.tmp ~/codekerdos/labs/0103/verify.sh && chmod +x ~/codekerdos/labs/0103/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0103/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0103/verify.sh
```

| Check | Points |
|---|---|
| Git identity set; repository created with at least 5 commits | 25 |
| Old copies removed; working tree clean | 10 |
| CI hook installed; `ci.log` has a failed and a later passed build | 30 |
| The latest commit passes the tests | 15 |
| `incident.md` complete | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0103/verify-result.txt`
2. The output of `git log --oneline` (copy it into your submission)
3. `~/codekerdos/labs/0103/ci.log` and `incident.md`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor instead of pasted into the terminal | Paste the whole block into the terminal, then run `~/codekerdos/labs/0103/verify.sh` |
| `Author identity unknown … Please tell me who you are` | Git doesn't know your name and email | Step 3 |
| `fatal: not a git repository` | You're outside `~/codekerdos/labs/0103`, or skipped `git init` | `cd ~/codekerdos/labs/0103`; `git init -b main` |
| `error: unknown switch 'b'` on `git init` | Very old Git | `git init`, then `git branch -m main` |
| The commit works but no `🤖 CI build` lines appear | The hook is missing or not executable | Paste the Step 6 block again; `ls -l .git/hooks/post-commit` must start with `-rwx` |
| `./test.sh: Permission denied` inside the CI output | `test.sh` lost its execute permission | `chmod +x test.sh`, then commit again |
| `nothing to commit, working tree clean` | You didn't change the file, or didn't save it in vim | Make the change, then **Esc**, `:wq`, **Enter**, then `git add` and commit (or use the one-line command in the step) |
| You're stuck in a strange editor after `git commit` | You ran `git commit` without `-m`, so Git opened an editor for the message | In vim: **Esc**, then `:q!` and **Enter** (in nano: **Ctrl+X**). Then use `git commit -m "message"` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Nothing to clean up. Keep the repository: it's your submission.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- **Linux** runs almost every server and every other DevOps tool; it's free, stable and fully
  scriptable. macOS is Unix-like, so the same skills carry over.
- **Git** replaces copies with **history**: every commit records what changed, who, when and why. The
  core loop is `status` → `add` → `commit` → `log`/`diff`, and `restore` undoes uncommitted mistakes.
- Only **staged** changes (`git add`) go into a commit.
- **CI** (continuous integration) tests every change automatically and records the result. A failed
  build is fixed with a new commit. **Jenkins** is a CI server that does this for the whole team.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Branches, merges, pull requests, GitHub and resolving conflicts (Phase 4)
- A real Jenkins server and pipelines (Phase 5)
- Why the hook is only a demo: hooks live on one laptop and aren't shared. Real CI runs on a server
  that nobody can skip.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Git: Getting started, what is Git?](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)
- [Git: Recording changes to the repository](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository)
- [Git hooks](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks)
- [Jenkins: what it is](https://www.jenkins.io/doc/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0104 — The Toolchain in Action, Part 2](0104-self-healing-desired-state-tool-map.md)