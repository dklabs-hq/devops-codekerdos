# 0211 — Shell Scripting Fundamentals: Build a Health Check

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Linux Mastery | 9 · Networking & First Scripts | ⭐ Core 50 min · 🚀 Stretch 10 min | 🟢 Free | Bash, `vim`, `curl` on Ubuntu or macOS |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

You've typed many commands by hand. A **shell script** is those commands saved in a file, with
**variables**, **decisions** and **loops**, so a computer can repeat them perfectly at 3 a.m. Almost
every DevOps task starts as a script: health checks, backups, deploys, cleanups. Today you write your
first useful one, step by step: a health check for Orbit Bazaar's endpoints.

| Building block | Looks like | Does |
|---|---|---|
| **Shebang** | `#!/usr/bin/env bash` | First line: which program runs the script |
| **Variable** | `NAME="Orbit"` · `"$NAME"` | Stores a value; `$` reads it |
| **Argument** | `$1`, `$#`, `$@` | What the user typed after the script's name |
| **Command substitution** | `code=$(curl …)` | Stores a command's output |
| **Condition** | `if [ "$code" = 200 ]; then … fi` | Decides |
| **Loop** | `for x in …` · `while read -r line` | Repeats |
| **Exit code** | `exit 0` / `exit 1` | Tells the caller (cron, Jenkins) whether it worked |

![Anatomy of healthcheck.sh: the shebang, usage check with $#, a while-read loop over urls.txt, curl into a variable, an if/else that prints OK or FAIL and counts failures, and the exit code at the end](images/0211-script-anatomy.svg)

### Your scenario

> 🎫 **Ticket OB-2701 · from the on-call lead:** "Write `healthcheck.sh`: give it a file of URLs, it
> checks each one and prints `OK` or `FAIL` with the status code, then a summary. It must exit with `1`
> if anything failed, so our scheduler and Jenkins can alert on it."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Write, make executable and run a script; explain the shebang
- Use variables, quotes and command substitution correctly
- Read arguments (`$1`, `$#`, `$@`) and print a usage message
- Make decisions with `if`, `[ … ]` tests and `case`
- Loop with `for` and `while read -r`
- Return meaningful exit codes, and debug with `bash -x`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0210](0210-site-down-troubleshooting.md) done | You know `curl -w '%{http_code}'` and exit codes |
| `vim` | You can open a file, press **i** to type, then **Esc** and `:wq` to save and exit (`:q!` quits without saving) |

> 🍎 **Mac:** works on your Mac. The scripts run with `bash` (the macOS version is old, 3.2, but
> everything here works with it). Your interactive shell may be `zsh`; that doesn't matter, because the
> shebang chooses `bash`.

> 📝 **In this lab you write code yourself.** Code blocks marked 📝 go **into vim** (press **i** first), typed or pasted.
> Typing them is better: your fingers learn the syntax.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0211
cat > ~/codekerdos/labs/0211/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0211 — Start here. Starts a small test site on port 8207 and creates the URL lists to check.
# Safe to run again: it restarts the test site; it never touches your scripts.
set -euo pipefail
W="$HOME/codekerdos/labs/0211"; mkdir -p "$W/site" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
[ -f site.pid ] && kill "$(cat site.pid)" 2>/dev/null || true
printf '<!DOCTYPE html><html><head><meta charset="utf-8"><title>Orbit Bazaar</title></head><body><h1>Orbit Bazaar</h1></body></html>\n' > site/index.html
printf 'OK\n' > site/health.html
nohup python3 -m http.server 8207 --bind 127.0.0.1 --directory site > site.log 2>&1 &
echo $! > site.pid; sleep 1
ok "test site on http://localhost:8207 (/ and /health.html exist; /missing does not)"
cat > urls.txt <<'EOF_TXT'
# Orbit Bazaar endpoints to check — one URL per line; lines starting with # are comments
http://localhost:8207/
http://localhost:8207/health.html

http://localhost:8207/missing
http://localhost:8299/
EOF_TXT
printf 'http://localhost:8207/\nhttp://localhost:8207/health.html\n' > urls-good.txt
ok "urls.txt (2 healthy, 1 missing page, 1 dead port) and urls-good.txt (2 healthy)"

cat > healthcheck-broken.sh <<'EOF_SH'
#!/usr/bin/env bash
# A teammate's health check. It "works on my machine", they say.
url=$1
Code=$(curl -s -o /dev/null -w '%{http_code}' --max-time 3 $url)
if [ $code == 200 ]; then
  echo "OK $url"
else
  echo "FAIL $url"
fi
EOF_SH
chmod +x healthcheck-broken.sh
ok "healthcheck-broken.sh (for the Fix-it)"
echo "READY — your files are in $W"
START_SH
mv ~/codekerdos/labs/0211/start-lab.sh.tmp ~/codekerdos/labs/0211/start-lab.sh && chmod +x ~/codekerdos/labs/0211/start-lab.sh && ~/codekerdos/labs/0211/start-lab.sh
```

</details>

```bash
cd ~/codekerdos/labs/0211
cat urls.txt
```

✅ **Checkpoint:** `READY`; `urls.txt` has a comment, four URLs and an empty line.

---

### ⭐ Step 1 — Your First Script, and Exit Codes

```bash
vim hello.sh
```

📝 In vim (press **i**, type, then **Esc** `:wq`):

```bash
#!/usr/bin/env bash
# hello.sh — my first script
echo "Hello from $(hostname) at $(date +%H:%M)"
exit 3
```

Save, exit, then:

```bash
bash hello.sh
./hello.sh
chmod +x hello.sh
./hello.sh
echo "exit code: $?"
```

**🔍 What happened**

| Line / command | Meaning |
|---|---|
| `#!/usr/bin/env bash` | The **shebang**: "run this file with bash". Without it, `./hello.sh` may use another shell |
| `# …` | A comment, ignored by bash |
| `$(hostname)` | **Command substitution**: replaced by the command's output |
| `exit 3` | End the script with exit code 3 (`0` = success; anything else = a failure of some kind) |
| `bash hello.sh` vs `./hello.sh` | `bash file` works without `+x`; `./file` needs execute permission (lab 0101) |

✅ **Checkpoint:** `Permission denied` before `chmod +x`, the hello line after it, and `exit code: 3`.
Now change `exit 3` to `exit 0` in vim.

---

### ⭐ Step 2 — Variables, Quotes and Arithmetic

Try these straight in the terminal:

```bash
SHOP="Orbit Bazaar"
echo "Welcome to $SHOP"
echo 'Welcome to $SHOP'
COUNT=3
echo "Next order number: $((COUNT + 1))"
NOW=$(date +%H:%M); echo "It is $NOW"
FILE="my report.txt"; touch "$FILE"; ls -l "$FILE"; rm "$FILE"
```

**🔍 Rules that prevent most script bugs**

| Rule | Why |
|---|---|
| No spaces around `=`: `COUNT=3` | `COUNT = 3` runs a command called `COUNT` |
| `"double quotes"` expand variables; `'single quotes'` don't | `'$SHOP'` prints `$SHOP` literally |
| **Always quote** variables: `"$FILE"` | Without quotes, `my report.txt` becomes two words: `my` and `report.txt` |
| `$(( … ))` for whole-number arithmetic | `$((COUNT + 1))` → `4` |

✅ **Checkpoint:** the single-quoted line prints `$SHOP` literally; `ls` shows one file named `my
report.txt`.

Three more things every script meets: **environment variables**, the **PATH**, and input from a person:

```bash
echo "$PATH" | tr ':' '\n'
SHOP_ENV=staging; bash -c 'echo "child sees: [$SHOP_ENV]"'
export SHOP_ENV=staging; bash -c 'echo "child sees: [$SHOP_ENV]"'
mkdir -p ~/bin
printf '#!/usr/bin/env bash\necho "orbit tools ready"\n' > ~/bin/orbit-hello && chmod +x ~/bin/orbit-hello
grep -q 'HOME/bin' ~/.bashrc || echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
command -v orbit-hello && orbit-hello
read -r -p "Your name: " NAME; echo "Hello, $NAME"
read -r -s -p "Paste any test token (it won't show): " TOKEN; echo; echo "token length: ${#TOKEN}"; unset TOKEN
printf '%-10s %6s  %s\n' SERVICE PORT STATUS web 8207 up api 9000 down
```

| Idea | Meaning |
|---|---|
| `PATH` | The folders the shell searches, in order, when you type a command name |
| `VAR=x` vs `export VAR=x` | A plain variable stays in this shell; `export` passes it to every program started from it (scripts, `curl`, Docker) |
| `~/.bashrc` | Runs at the start of every interactive Bash shell: the place for your `PATH` and aliases (`source` re-reads it now) |
| `read -r -p "…" VAR` · `-s` | Ask a person for input · don't echo it (passwords, tokens) |
| `printf '%-10s %6s'` | Columns: `%-10s` = left-aligned, 10 wide; `%6s` = right-aligned, 6 wide. The format repeats for the extra arguments |

> 💡 Scripts that run unattended (cron, CI) have nobody to answer `read`: they take **arguments** or environment
> variables instead. Use `read` only for tools a person runs by hand.
>
> 🍎 **Mac:** the default shell is zsh: use `~/.zshrc` instead of `~/.bashrc` in the two lines that mention it.

✅ **Checkpoint:** one folder per line; `child sees: []` before `export`, `child sees: [staging]` after;
`…/bin/orbit-hello` then `orbit tools ready`; your name greeted; the token isn't shown, only its length; a neat
three-column table.

---

### ⭐ Step 3 — Check One URL: Arguments and `if`

```bash
vim healthcheck.sh
```

📝 Version 1:

```bash
#!/usr/bin/env bash
# healthcheck.sh — version 1: check one URL given as an argument

if [ $# -ne 1 ]; then
  echo "Usage: $0 <url>"
  exit 2
fi

url="$1"
code=$(curl -s -o /dev/null -w '%{http_code}' --max-time 3 "$url")

if [ "$code" = "200" ]; then
  echo "OK   $code $url"
else
  echo "FAIL $code $url"
  exit 1
fi
```

```bash
chmod +x healthcheck.sh
./healthcheck.sh
./healthcheck.sh http://localhost:8207/
./healthcheck.sh http://localhost:8207/missing; echo "exit: $?"
./healthcheck.sh http://localhost:8299/; echo "exit: $?"
```

**🔍 New pieces**

| Piece | Meaning |
|---|---|
| `$#` · `$1` · `$0` | Number of arguments · the first one · the script's own name |
| `[ $# -ne 1 ]` | A **test**: "number of arguments **n**ot **e**qual to 1". The spaces inside `[ ]` are required |
| `if …; then … else … fi` | Run one branch or the other; `fi` closes the `if` |
| `exit 2` | By convention, `2` means "used wrongly" |

| Test | True when | | Test | True when |
|---|---|---|---|---|
| `"$a" = "$b"` · `!=` | Texts equal · differ | | `-f file` | It's a file that exists |
| `$n -eq 5` · `-ne` · `-lt` · `-gt` | Numbers equal · not · less · greater | | `-d dir` | It's a folder that exists |
| `-z "$s"` · `-n "$s"` | Text is empty · not empty | | `! test` | The test is false |

✅ **Checkpoint:** no argument → `Usage: ./healthcheck.sh <url>`; `OK 200`; `FAIL 404 … exit: 1`; `FAIL 000 …
exit: 1` (`000` = no HTTP answer at all).

---

### ⭐ Step 4 — Many URLs: Loops

First a `for` loop, straight in the terminal:

```bash
for svc in shop cart checkout; do echo "checking $svc"; done
for url in http://localhost:8207/ http://localhost:8207/missing; do ./healthcheck.sh "$url"; done
```

Now make the script read a **file**. Replace everything after the shebang and comment with 📝 version 2:

```bash
if [ $# -ne 1 ]; then
  echo "Usage: $0 <url-file>"
  exit 2
fi

FILE="$1"
if [ ! -f "$FILE" ]; then
  echo "Error: file '$FILE' not found"
  exit 2
fi

while read -r url; do
  case "$url" in
    ''|'#'*) continue ;;
  esac
  code=$(curl -s -o /dev/null -w '%{http_code}' --max-time 3 "$url")
  if [ "$code" = "200" ]; then
    echo "OK   $code $url"
  else
    echo "FAIL $code $url"
  fi
done < "$FILE"
```

```bash
./healthcheck.sh urls.txt
```

**🔍 New pieces**

| Piece | Meaning |
|---|---|
| `while read -r url; do … done < "$FILE"` | Read the file **one line at a time** into `url`. `-r` keeps backslashes as they are |
| `case "$url" in … esac` | Match a value against patterns: `''` = empty line, `'#'*` = starts with `#` |
| `continue` | Skip to the next line of the loop |
| `for x in a b c; do … done` | Repeat for each word in a list |

> ⚠️ Don't loop over a file with `for url in $(cat urls.txt)`: it splits on **every** space, not every line,
> and breaks on names with spaces. `while read -r` is the safe pattern.

✅ **Checkpoint:** four result lines, two `OK 200`, `FAIL 404 …/missing` and `FAIL 000 …:8299/`. The comment
and the empty line are skipped.

---

### ⭐ Step 5 — Count, Summarise, and Exit Properly

Add a counter: 📝 version 3, the final core version. Change your script so it matches this **in full**:

```bash
#!/usr/bin/env bash
# healthcheck.sh — checks every URL in a file and reports OK or FAIL for each.
# Usage: ./healthcheck.sh <url-file>
# Exit code: 0 all OK · 1 at least one failure · 2 usage error

if [ $# -ne 1 ]; then
  echo "Usage: $0 <url-file>"
  exit 2
fi

FILE="$1"
if [ ! -f "$FILE" ]; then
  echo "Error: file '$FILE' not found"
  exit 2
fi

TOTAL=0
FAILS=0
while read -r url; do
  case "$url" in
    ''|'#'*) continue ;;
  esac
  TOTAL=$((TOTAL + 1))
  code=$(curl -s -o /dev/null -w '%{http_code}' --max-time 3 "$url")
  if [ "$code" = "200" ]; then
    echo "OK   $code $url"
  else
    echo "FAIL $code $url"
    FAILS=$((FAILS + 1))
  fi
done < "$FILE"

echo "Summary: $((TOTAL - FAILS)) of $TOTAL OK"
if [ "$FAILS" -gt 0 ]; then
  exit 1
fi
exit 0
```

```bash
./healthcheck.sh urls.txt; echo "exit: $?"
./healthcheck.sh urls-good.txt; echo "exit: $?"
./healthcheck.sh nope.txt; echo "exit: $?"
./healthcheck.sh urls-good.txt && echo "🟢 all good, safe to deploy"
```

**🔍 Why the exit code matters:** people read the `OK`/`FAIL` lines, but **programs** read the exit
code. `&&` (lab 0102), cron (next session), Jenkins (Phase 5) and monitoring all decide what to do from
it.

✅ **Checkpoint:** `Summary: 2 of 4 OK` + `exit: 1`; `Summary: 2 of 2 OK` + `exit: 0`; `Error: file 'nope.txt' not
found` + `exit: 2`; and `🟢 all good, safe to deploy`.

---

### 🚀 Step 6 — A Quiet Mode for Scheduled Runs  ·  *stretch*

> 🎫 **Ticket OB-2702 · from the on-call lead:** "When this runs every minute, I only want to see
> failures. Add `-q`."

Make `./healthcheck.sh -q urls.txt` print **only** the `FAIL` lines (no `OK` lines, no summary), with the
same exit code. Keep `./healthcheck.sh urls.txt` working as before.

<details>
<summary>✅ <b>Click to view</b> — answer: the complete <code>healthcheck.sh</code> with <code>-q</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0211/healthcheck.sh <<'EOF'
#!/usr/bin/env bash
# healthcheck.sh — checks every URL in a file and reports OK or FAIL for each.
# Usage: ./healthcheck.sh [-q] <url-file>     (-q: print only the FAIL lines)
# Exit code: 0 all OK · 1 at least one failure · 2 usage error

QUIET=no
if [ "${1:-}" = "-q" ]; then
  QUIET=yes
  shift
fi

if [ $# -ne 1 ]; then
  echo "Usage: $0 [-q] <url-file>"
  exit 2
fi

FILE="$1"
if [ ! -f "$FILE" ]; then
  echo "Error: file '$FILE' not found"
  exit 2
fi

TOTAL=0
FAILS=0
while read -r url; do
  case "$url" in
    ''|'#'*) continue ;;
  esac
  TOTAL=$((TOTAL + 1))
  code=$(curl -s -o /dev/null -w '%{http_code}' --max-time 3 "$url")
  if [ "$code" = "200" ]; then
    [ "$QUIET" = yes ] || echo "OK   $code $url"
  else
    echo "FAIL $code $url"
    FAILS=$((FAILS + 1))
  fi
done < "$FILE"

[ "$QUIET" = yes ] || echo "Summary: $((TOTAL - FAILS)) of $TOTAL OK"
if [ "$FAILS" -gt 0 ]; then
  exit 1
fi
exit 0
EOF
chmod +x ~/codekerdos/labs/0211/healthcheck.sh
cd ~/codekerdos/labs/0211 && ./healthcheck.sh -q urls.txt; echo "exit: $?" && ./healthcheck.sh urls.txt; echo "exit: $?"
```

The `-q` run prints only the two `FAIL` lines and `exit: 1`; the normal run still prints the `OK` lines and `Summary: 2 of 4 OK`.

</details>

✅ **Checkpoint:** `./healthcheck.sh -q urls.txt` prints exactly two `FAIL` lines and exits `1`.

---

## 🧪 Fix-it: "It Works on My Machine"  ·  ~10 min

> 🎫 **Incident OB-2703:** "Our scheduler runs a teammate's `healthcheck-broken.sh`. It never reports a
> failure, even when the site is down. It also prints a strange error."

```bash
cd ~/codekerdos/labs/0211
cat healthcheck-broken.sh
./healthcheck-broken.sh http://localhost:8207/missing; echo "exit: $?"
bash -x ./healthcheck-broken.sh http://localhost:8207/missing
```

1. Read the error. Which line, and what is `[` complaining about?
2. In the `bash -x` trace (every command printed with `+` before it runs), what value does `$code` have in
   the `[ … ]` test? Why?
3. Find **three** problems: the error, the wrong result, and the exit code.
4. Fix the script so the 404 URL prints `FAIL` and exits `1`, and the good URL prints `OK` and exits `0`.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–4, with the commands</summary>

1. Line 5 (`if [ $code == 200 ]`): `[: ==: unary operator expected`. `[` sees only `== 200`: the value
   on the left is missing.
2. The trace shows `+ '[' == 200 ']'`: `$code` is **empty**. The script stores the result in `Code`
   (capital C) but tests `code`, and bash is **case-sensitive**. Unquoted, the empty variable vanishes.
3. The three problems:
   - the **error**: `Code` vs `code`, and `$code` unquoted;
   - the **wrong result**: the broken test is false, so the `else` prints `FAIL` for every URL, even
     good ones;
   - the **exit code**: there is no `exit 1`, so the scheduler always sees success (`exit: 0`).
4. Paste this block: it writes the fixed script and tests both URLs.


```bash
cat > ~/codekerdos/labs/0211/healthcheck-broken.sh <<'EOF'
#!/usr/bin/env bash
# A teammate's health check, fixed: one variable name, quoted, and exit 1 on failure.
url="$1"
code=$(curl -s -o /dev/null -w '%{http_code}' --max-time 3 "$url")
if [ "$code" = "200" ]; then
  echo "OK $url"
else
  echo "FAIL $url"
  exit 1
fi
EOF
cd ~/codekerdos/labs/0211
./healthcheck-broken.sh http://localhost:8207/missing; echo "exit: $?"
./healthcheck-broken.sh http://localhost:8207/; echo "exit: $?"
```

`FAIL … exit: 1` for the 404 URL, `OK … exit: 0` for the good one, and no `unary operator` error.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0211/incident.md <<'EOF'
Symptom: <the error, and what the script reported>
Cause:   <the three problems you found with bash -x>
Fix:     <what you changed, and how you proved it>
EOF
vim ~/codekerdos/labs/0211/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0211/incident.md <<'EOF'
Symptom: healthcheck-broken.sh printed "[: ==: unary operator expected", then FAIL for every URL, and always exited 0, so the scheduler never saw a failure
Cause:   bash -x showed three problems: the result was stored in Code but $code was tested (bash is case-sensitive), so $code was empty and unquoted; the broken test made every URL FAIL; and there was no exit 1
Fix:     used one name, code, quoted it as [ "$code" = "200" ], quoted "$url" and added exit 1 in the else branch; the 404 URL prints FAIL with exit 1, the good URL prints OK with exit 0
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0211/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Scripts start with `#!/usr/bin/env bash`, a comment saying what they do and how to use them, and they
  exit with meaningful codes.
- They live in Git, are reviewed like any other code, and are checked with a linter (**ShellCheck**
  finds unquoted variables and typos like the Fix-it's).
- Health checks like yours run from cron, monitoring systems and load balancers; their exit code or
  status decides whether someone is woken up.
- Next session adds the safety net: `set -euo pipefail`, functions, logging, and running on a schedule.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0211
cat > ~/codekerdos/labs/0211/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0211 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0211/verify-result.txt for submission.
# Works on Ubuntu (WSL2 or EC2) and on macOS.
set -u
LAB=0211; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
H="$DIR/healthcheck.sh"; B="$DIR/healthcheck-broken.sh"
curl -s -o /dev/null --max-time 2 http://localhost:8207/ || {
  (cd "$DIR" && nohup python3 -m http.server 8207 --bind 127.0.0.1 --directory site > site.log 2>&1 & echo $! > "$DIR/site.pid"); sleep 1; }
run() { (cd "$DIR" && "$@" 2>&1); }
c_scripts()  { [ -x "$DIR/hello.sh" ] && [ -x "$H" ] && head -1 "$H" | grep -q '^#!.*bash' && head -1 "$DIR/hello.sh" | grep -q '^#!'; }
c_usage()    { O=$(run "$H"); R1=$?; run "$H" nope.txt >/dev/null; R2=$?; [ $R1 -eq 2 ] && [ $R2 -eq 2 ] && printf '%s' "$O" | grep -qi usage; }
c_mixed()    { O=$(run "$H" urls.txt); R=$?; [ $R -eq 1 ] && [ "$(printf '%s\n' "$O" | grep -c '^OK')" -eq 2 ] && [ "$(printf '%s\n' "$O" | grep -c '^FAIL')" -eq 2 ] && printf '%s' "$O" | grep -q '2 of 4'; }
c_good()     { run "$H" urls-good.txt >/dev/null; [ $? -eq 0 ]; }
c_broken1()  { O=$(run "$B" http://localhost:8207/missing); R=$?; [ $R -eq 1 ] && printf '%s' "$O" | grep -q '^FAIL' && ! printf '%s' "$O" | grep -q 'unary operator'; }
c_broken2()  { O=$(run "$B" http://localhost:8207/); R=$?; [ $R -eq 0 ] && printf '%s' "$O" | grep -q '^OK'; }
c_incident() { incident "$DIR/incident.md"; }
c_path()     { [ -x "$HOME/bin/orbit-hello" ] && cat "$HOME/.bashrc" "$HOME/.zshrc" 2>/dev/null | grep -q 'HOME/bin'; }
c_quiet()    { O=$(run "$H" -q urls.txt); R=$?; [ $R -eq 1 ] && [ "$(printf '%s\n' "$O" | grep -c .)" -eq 2 ] && [ "$(printf '%s\n' "$O" | grep -c '^FAIL')" -eq 2 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "hello.sh and healthcheck.sh: executable, shebang"   "Steps 1 and 3: #!/usr/bin/env bash, chmod +x" c_scripts
check 15 core    "No argument / missing file → usage error, exit 2"  "Step 5: the two checks at the top of the script" c_usage
check 25 core    "urls.txt → 2 OK, 2 FAIL, 'Summary: 2 of 4', exit 1" "Steps 4–5: while read loop, counters, exit 1" c_mixed
check 10 core    "urls-good.txt → exit 0"                             "Step 5: exit 0 when nothing failed" c_good
check 15 core    "Fix-it: broken script → FAIL + exit 1 for a 404"    "Fix-it: one variable name, quoted, exit 1 in else" c_broken1
check 10 core    "Fix-it: broken script → OK + exit 0 for a good URL" "Fix-it: the test must compare the real status code" c_broken2
check 5  core    "~/bin/orbit-hello on your PATH"                     "Step 2: ~/bin, chmod +x, the export line in ~/.bashrc" c_path
check 10 core    "incident.md has Symptom, Cause and Fix"            "Fix-it: fill in all three lines" c_incident
check 10 stretch "-q prints only the two FAIL lines, exit 1"          "Step 6" c_quiet
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0211/verify.sh.tmp ~/codekerdos/labs/0211/verify.sh && chmod +x ~/codekerdos/labs/0211/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0211/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0211/verify.sh
```

| Check | Points |
|---|---|
| `hello.sh` and `healthcheck.sh` are executable scripts with a shebang | 10 |
| Usage and missing-file errors exit `2` | 15 |
| `urls.txt`: two `OK`, two `FAIL`, summary, exit `1` | 25 |
| `urls-good.txt`: exit `0` | 10 |
| `~/bin/orbit-hello` on your `PATH` | 5 |
| Fix-it: the teammate's script fixed; `incident.md` | 35 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

> `verify.sh` restarts the small test site on port 8207 if it isn't running.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0211/verify-result.txt`
2. `healthcheck.sh` and `incident.md` from `~/codekerdos/labs/0211`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor instead of pasted into the terminal | Paste the whole block into the terminal, then run `~/codekerdos/labs/0211/verify.sh` |
| `syntax error near unexpected token 'fi'` / `done` / `else` | A missing `then`, `do`, `;` or `fi` | Compare line by line with the version in the lab; each `if` needs `then … fi`, each loop `do … done` |
| `[: missing ']'` | No space before `]` | `[ "$code" = "200" ]`: spaces inside both brackets |
| `COUNT: command not found` | Spaces around `=` | `COUNT=3` |
| Every URL prints `FAIL 000` | The test site isn't running | Run the Step 0 block again (it restarts the site) |
| The last URL in the file is skipped | The file doesn't end with a newline | Add an empty line at the end of the file |
| `bad interpreter: /usr/bin/env: bash^M` | The script was saved with Windows line endings | Write it in `vim` in the terminal, not in a Windows editor |
| 🍎 `declare: -A: invalid option` (if you tried something extra) | macOS bash 3.2 has no associative arrays | Stick to the constructs in this lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`, stop the test site:

```bash
kill "$(cat ~/codekerdos/labs/0211/site.pid)" 2>/dev/null; true
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A script = commands in a file + `#!/usr/bin/env bash` + `chmod +x`.
- `VAR=value` (no spaces), `"$VAR"` always quoted, `$(cmd)` for output, `$((…))` for arithmetic.
- `export` passes a variable to child programs; `PATH` is where commands are found; `~/.bashrc` sets both for every
  shell. `read -p`/`-s` is for people; unattended scripts take arguments.
- `$1`, `$#`, `$@`, `$0` for arguments; print a usage line and `exit 2` when used wrongly.
- `if [ test ]; then … elif … else … fi`; `case … esac` for patterns. Spaces inside `[ ]` matter.
- `for x in list` for words; `while read -r line … done < file` for lines.
- Exit codes are your script's answer to other programs: `0` OK, `1` failure, `2` usage.
- `bash -x script` shows every step: the fastest way to find a bug.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Functions, `set -euo pipefail`, logging and `trap` (next session, lab 0212)
- Arrays and string manipulation (`${var%.*}`, `${#var}`)
- ShellCheck, the linter for shell scripts (Phase 5 adds it to the CI pipeline)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Bash manual](https://www.gnu.org/software/bash/manual/bash.html): [Conditional constructs](https://www.gnu.org/software/bash/manual/html_node/Conditional-Constructs.html) · [Looping constructs](https://www.gnu.org/software/bash/manual/html_node/Looping-Constructs.html)
- [Bash Guide (Greg's Wiki)](https://mywiki.wooledge.org/BashGuide)
- `help test` · `help read` · `man bash`

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 9 notes](notes-session-09.md) · [Session 9 quiz](quiz-session-09.md) · [Shell scripting cheat sheet](cheatsheet-shell-scripting.md)
