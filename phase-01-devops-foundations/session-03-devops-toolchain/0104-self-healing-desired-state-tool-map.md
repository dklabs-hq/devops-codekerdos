# 0104 — The Toolchain in Action, Part 2: Self-Healing, Desired State and the Tool Map

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 1 · DevOps Foundations | 3 · The DevOps Toolchain | ⭐ Core 50 min · 🚀 Stretch 10 min | 🟢 Free | Bash, `curl`, `python3` (built into Ubuntu) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In [0103](0103-linux-git-mini-ci.md) you met Linux, Git and CI. Now the rest of the bootcamp's tools:

| Tool | The problem it solves | In this lab |
|---|---|---|
| **Kubernetes** | "The app crashed at 3 a.m. and nobody restarted it until 9" | A **watchdog** script restarts a crashed web server within seconds |
| **Terraform** | "Our servers were set up by clicking; nobody can rebuild them, and nobody knows what changed" | A **desired-state file** and a tiny `apply.sh` build the "cloud" from code |
| **Docker** | "It works on my machine, but not on the server" | You compare your machine with your classmates' |
| **AWS** | "Buying and installing a new server takes weeks" | You map where the cloud fits; Phase 3 is all AWS |

Then you put **all seven tools** on one map: which problem, which lifecycle stage.

![Kubernetes keeps the desired number of copies running and restarts failed ones; Terraform compares desired-state code with real infrastructure and creates or destroys the difference; Docker packages the app with everything it needs; AWS rents servers in minutes](images/0104-self-healing-desired-state.svg)

### One idea behind both Kubernetes and Terraform: **desired state**

You don't give step-by-step orders ("start this, then that"). You **declare** what you want ("1
healthy web server", "2 servers and 1 bucket"), and a tool keeps comparing **what you want** with
**what is**, and fixes the difference. A thermostat works the same way: you set 24 °C, and it keeps
switching the AC on and off to stay there.

### Your scenario

> 🎫 **Ticket OB-1401 · from the CTO:** "Two things hurt us this month. The web server crashed at
> 3 a.m. and the shop was down for six hours. And when we needed a second server, it took a week of
> clicking and nobody wrote down how. Show the team the ideas that would have saved us."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain **self-healing** and **desired state**, and why Kubernetes uses them
- Explain **Infrastructure as Code (IaC)** and Terraform's **plan → apply** workflow
- Explain why you must **read the plan** before applying it
- Explain the problem Docker and AWS solve
- Map all seven bootcamp tools to the problem they solve and the lifecycle stage they serve

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0103](0103-linux-git-mini-ci.md) done | Git and CI make sense to you |
| `curl` and `python3` | As in lab 0102 |
| Port 8104 free | Nothing else listens on it (very likely) |

> ☁️ **EC2:** use `curl` instead of the browser, as in lab 0102.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0104
cat > ~/codekerdos/labs/0104/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0104 — Start here. Creates the web server scripts and the "fake cloud" for this lab.
# Safe to run again: it stops anything this lab started and resets the fake cloud.
set -euo pipefail
W="$HOME/codekerdos/labs/0104"; mkdir -p "$W/site" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
[ -x stop.sh ] && ./stop.sh >/dev/null 2>&1 || true
rm -rf cloud apply-history.log watchdog.log server.log

cat > site/index.html <<'EOF_HTML'
<!DOCTYPE html>
<html><head><meta charset="utf-8"><title>Orbit Bazaar</title></head>
<body style="font-family: sans-serif; text-align: center; margin-top: 10%;"><h1>🛒 Orbit Bazaar is open</h1></body></html>
EOF_HTML

cat > serve.sh <<'EOF_SH'
#!/usr/bin/env bash
# Start the Orbit Bazaar web server on http://localhost:8104 in the background.
cd "$(dirname "$0")"
nohup python3 -m http.server 8104 --bind 127.0.0.1 --directory site >> server.log 2>&1 &
echo $! > server.pid
sleep 1
echo "🟢 Web server started (process id $(cat server.pid))"
EOF_SH

cat > stop.sh <<'EOF_SH'
#!/usr/bin/env bash
# Stop the watchdog first (so it doesn't restart the server), then the web server.
cd "$(dirname "$0")"
for f in watchdog.pid server.pid; do
  if [ -f "$f" ]; then kill "$(cat "$f")" 2>/dev/null || true; rm -f "$f"; fi
done
echo "🛑 Watchdog and web server stopped"
EOF_SH

cat > desired-state.txt <<'EOF_TXT'
# What Orbit Bazaar's infrastructure SHOULD look like. One resource per line: <type> <name>
server web-1
server web-2
bucket product-images
EOF_TXT
chmod +x serve.sh stop.sh
ok "site/, serve.sh, stop.sh (the web server)"
ok "desired-state.txt (the infrastructure, written as code)"
command -v python3 >/dev/null && ok "python3 found" || echo "  ✖ python3 is missing: see lab 0102 Troubleshooting"
echo "READY — your project is in $W"
START_SH
mv ~/codekerdos/labs/0104/start-lab.sh.tmp ~/codekerdos/labs/0104/start-lab.sh && chmod +x ~/codekerdos/labs/0104/start-lab.sh && ~/codekerdos/labs/0104/start-lab.sh
```

</details>

✅ **Checkpoint:** `READY`, and `ls ~/codekerdos/labs/0104` shows `desired-state.txt`, `serve.sh`,
`site` and `stop.sh`.

---

### ⭐ Step 1 — The 3 a.m. Crash

```bash
cd ~/codekerdos/labs/0104
./serve.sh
curl -s http://localhost:8104 | grep '<h1>'
```

Now the server **crashes** (you play the crash by stopping its process):

```bash
kill "$(cat server.pid)"
sleep 1
curl -s --max-time 3 http://localhost:8104 || echo "💥 The shop is DOWN"
```

**🔍 What happened:** `serve.sh` started a web server process and saved its **process id** in
`server.pid`. `kill` stopped that process, exactly like a crash would. Nothing brings it back: the shop
stays down until a person notices. At 3 a.m., that's hours.

✅ **Checkpoint:** first `<h1>🛒 Orbit Bazaar is open</h1>`, then `💥 The shop is DOWN`.

---

### ⭐ Step 2 — Self-Healing: The Kubernetes Idea

<details>
<summary>👉 <b>Click to view</b> — create <code>watchdog.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0104
cat > ~/codekerdos/labs/0104/watchdog.sh.tmp <<'SCRIPT_SH'
#!/usr/bin/env bash
# watchdog.sh — keeps ONE web server running, like Kubernetes keeps the desired number of copies.
# Every 2 seconds: is the site answering? If not, start it again and write it down.
cd "$(dirname "$0")"
echo "$(date '+%H:%M:%S') watchdog started: desired state = 1 healthy web server" >> watchdog.log
while true; do
  if ! curl -s -o /dev/null --max-time 2 http://localhost:8104/; then
    echo "$(date '+%H:%M:%S') ❌ site down → restarting the web server" >> watchdog.log
    ./serve.sh > /dev/null
    echo "$(date '+%H:%M:%S') ✅ restarted (process id $(cat server.pid))" >> watchdog.log
  fi
  sleep 2
done
SCRIPT_SH
mv ~/codekerdos/labs/0104/watchdog.sh.tmp ~/codekerdos/labs/0104/watchdog.sh && chmod +x ~/codekerdos/labs/0104/watchdog.sh
echo "✔ watchdog.sh created in ~/codekerdos/labs/0104"
```

</details>

Start the watchdog in the background, crash the server again, and watch:

```bash
cd ~/codekerdos/labs/0104
nohup ./watchdog.sh > /dev/null 2>&1 &
echo $! > watchdog.pid
sleep 3
curl -s http://localhost:8104 | grep '<h1>'
kill "$(cat server.pid)"; echo "💥 crashed at $(date '+%H:%M:%S')"
sleep 4
curl -s http://localhost:8104 | grep '<h1>'
cat watchdog.log
```

**🔍 What happened:** the watchdog checks the site every 2 seconds. Its very first check found the site
still down from Step 1, so it started the server at once; after your second crash it did it again,
and wrote both down. The shop was down for **seconds**, not hours, and nobody
woke up.

| Your watchdog | Kubernetes |
|---|---|
| Keeps **1** web server running on **1** machine | Keeps **N** copies of every app running across **many** machines |
| Checks with `curl` every 2 s | Checks with **health checks** (probes), all the time |
| Restarts a crashed process | Restarts crashed containers, and moves them to healthy machines when a whole server dies |

✅ **Checkpoint:** the site answers again within a few seconds, and `watchdog.log` has a
`❌ site down → restarting` line followed by `✅ restarted`.

> Keep the watchdog running; `verify.sh` checks it. `./stop.sh` stops both at the end.

---

### ⭐ Step 3 — Infrastructure as Code: The Terraform Idea

```bash
cat desired-state.txt
```

<details>
<summary>👉 <b>Click to view</b> — create <code>apply.sh</code>, a tiny Terraform (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0104
cat > ~/codekerdos/labs/0104/apply.sh.tmp <<'SCRIPT_SH'
#!/usr/bin/env bash
# apply.sh — a tiny Terraform: makes the "cloud" match desired-state.txt.
#   ./apply.sh plan             show what would change, change nothing
#   ./apply.sh                  show the plan, ask, then apply it
#   ./apply.sh --auto-approve   apply without asking (dangerous!)
set -u
cd "$(dirname "$0")"
mkdir -p cloud
WANT=$(grep -vE '^[[:space:]]*(#|$)' desired-state.txt | awk '{ print $1 "/" $2 }' | sort -u)
HAVE=$(cd cloud && find . -mindepth 2 -maxdepth 2 -type d | sed 's|^\./||' | sort)
CREATE=$(comm -23 <(printf '%s\n' "$WANT") <(printf '%s\n' "$HAVE") | grep -v '^$' || true)
DESTROY=$(comm -13 <(printf '%s\n' "$WANT") <(printf '%s\n' "$HAVE") | grep -v '^$' || true)
NC=$(printf '%s' "$CREATE" | grep -c . || true); ND=$(printf '%s' "$DESTROY" | grep -c . || true)
echo "📋 Plan:"
for r in $CREATE;  do echo "   + create  ${r%%/*} ${r#*/}"; done
for r in $DESTROY; do echo "   - DESTROY ${r%%/*} ${r#*/}"; done
echo "   Plan: $NC to create, $ND to destroy."
if [ "$NC" -eq 0 ] && [ "$ND" -eq 0 ]; then echo "✅ No changes. The cloud already matches desired-state.txt."; exit 0; fi
[ "${1:-}" = plan ] && exit 0
if [ "${1:-}" != --auto-approve ]; then
  printf 'Apply these changes? Only "yes" is accepted: '; read -r ANSWER
  [ "$ANSWER" = yes ] || { echo "Cancelled. Nothing changed."; exit 1; }
fi
for r in $CREATE;  do mkdir -p "cloud/$r"; date '+%Y-%m-%d %H:%M:%S' > "cloud/$r/created-at"; echo "   ✔ created   ${r%%/*} ${r#*/}"; done
for r in $DESTROY; do rm -rf "cloud/$r"; echo "   ✖ destroyed ${r%%/*} ${r#*/}"; done
echo "$(date '+%Y-%m-%d %H:%M:%S') applied: $NC created, $ND destroyed ${1:-}" >> apply-history.log
echo "✅ Apply complete: $NC created, $ND destroyed."
SCRIPT_SH
mv ~/codekerdos/labs/0104/apply.sh.tmp ~/codekerdos/labs/0104/apply.sh && chmod +x ~/codekerdos/labs/0104/apply.sh
echo "✔ apply.sh created in ~/codekerdos/labs/0104"
```

</details>

```bash
./apply.sh plan
./apply.sh
```

Type **`yes`** when it asks. Then look at the "cloud" and run it again:

```bash
ls cloud/*
./apply.sh plan
```

**🔍 What happened:** the infrastructure is written down as **code** (`desired-state.txt`). `plan`
compared it with what exists (`cloud/` stands in for a real cloud account) and showed the
difference; `apply` created exactly that. The second run found **no changes**: running it again is
safe. That property is called **idempotent**.

| Your `apply.sh` | Terraform |
|---|---|
| `desired-state.txt` | `.tf` files, kept in **Git** with the app |
| `cloud/` folders | Real servers, networks, databases on **AWS** |
| `./apply.sh plan` / `./apply.sh` | `terraform plan` / `terraform apply` |

✅ **Checkpoint:** the first plan says `Plan: 3 to create, 0 to destroy`; after `yes`, `ls` shows
`cloud/bucket` with `product-images` and `cloud/server` with `web-1` and `web-2`; the second plan says
`No changes`.

---

### ⭐ Step 4 — Change the Code, Not the Servers

> 🎫 **Ticket OB-1402 · from operations:** "Black Friday is coming. We need a third web server."

Add the line `server web-3` to the end of the code, then plan and apply (type `yes` when asked):

```bash
echo "server web-3" >> desired-state.txt
cat desired-state.txt
./apply.sh plan
./apply.sh
ls cloud/server
```

**🔍 Why this is better than clicking:** the change is **one line of code**. It can be reviewed in Git
before it happens, repeated in another region, and undone by removing the line. The plan shows
exactly what will happen **before** it happens.

✅ **Checkpoint:** `Plan: 1 to create, 0 to destroy`; after `yes`, `ls cloud/server` shows `web-1 web-2
web-3`.

---

### ⭐ Step 5 — Docker and AWS: The Last Two Problems

**Docker — "it works on my machine":**

```bash
python3 --version
uname -sm
```

Compare with **two classmates** (one on another OS, if possible), and with your EC2 instance if you
have one. Note the differences in `answers.md` (below).

**🔍 Why it matters:** your page server works here because *this* machine has *this* Python. The server
in production may have another version, or none. **Docker** packs the app **with** everything it needs
(the right Python, libraries, settings) into an **image** that runs the same everywhere.

**AWS — "a new server takes weeks":** without the cloud, Step 4's "third server" means ordering
hardware, waiting for delivery and installing it. On **AWS** you rent servers (EC2), storage (S3) and
databases (RDS) in minutes and pay by the hour. Terraform's real job is to create those AWS resources
from code. That's Phase 3.

Write down what you found:

> 💡 **vim in 30 seconds:** `vim <file>` opens it · press `i` to start typing · `Esc` to stop typing ·
> type `:wq` and **Enter** to save and quit · `:q!` and **Enter** quits **without** saving.

```bash
cat > ~/codekerdos/labs/0104/answers.md <<'EOF'
My machine:      <python3 version and uname -sm>
Classmate 1:     <their versions>
Classmate 2:     <their versions>
Why Docker helps: <one sentence>
EOF
vim ~/codekerdos/labs/0104/answers.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: <code>answers.md</code> (your line is filled in automatically) (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0104/answers.md <<EOF
My machine:      $(python3 --version 2>&1), $(uname -sm)
Classmate 1:     Python 3.9.6, Darwin arm64 (a Mac with Apple's Command Line Tools)
Classmate 2:     Python 3.12.3, Linux x86_64 (Ubuntu 24.04 on EC2)
Why Docker helps: an image packs the app with its own Python and libraries, so it runs the same on every machine, whatever is installed there
EOF
cat ~/codekerdos/labs/0104/answers.md
```

Your own line is filled in from your machine. Replace the two classmate lines with what your classmates' machines really show.

</details>

✅ **Checkpoint:** `answers.md` has four filled lines.

---

### ⭐ Step 6 — Put All Seven Tools on One Map

```bash
cat > ~/codekerdos/labs/0104/toolmap.md <<'EOF'
# The DevOps toolchain — what each tool is for

| Tool | The problem it solves (in your words) | Lifecycle stage(s) | Where you met its idea |
|---|---|---|---|
| Linux | <problem> | <stages> | <lab and step> |
| Git | <problem> | <stages> | <lab and step> |
| Jenkins | <problem> | <stages> | <lab and step> |
| Docker | <problem> | <stages> | <lab and step> |
| Kubernetes | <problem> | <stages> | <lab and step> |
| Terraform | <problem> | <stages> | <lab and step> |
| AWS | <problem> | <stages> | <lab and step> |
EOF
vim ~/codekerdos/labs/0104/toolmap.md
```

Use the lifecycle stage names: **Plan, Code, Build, Test, Deploy, Monitor, Feedback** (a tool can serve
more than one; Linux is under all of them).

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>toolmap.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0104/toolmap.md <<'EOF'
# The DevOps toolchain — what each tool is for

| Tool | The problem it solves (in your words) | Lifecycle stage(s) | Where you met its idea |
|---|---|---|---|
| Linux | Servers need a free, stable operating system where everything can be scripted | All stages (everything runs on it) | 0103 Step 1 |
| Git | Copies of files and lost changes: nobody knows who changed what, or how to undo it | Code | 0103 Steps 4–5 |
| Jenkins | Nobody remembers to run the tests, so untested changes go out | Build, Test, Deploy | 0103 Steps 6–7 (the mini CI hook) |
| Docker | It works on my machine but not on the server, because the software versions differ | Build, Deploy | 0104 Step 5 |
| Kubernetes | A crashed app stays down until a person notices and restarts it | Deploy, Monitor | 0104 Step 2 (the watchdog) |
| Terraform | Servers built by clicking can't be rebuilt, reviewed or repeated | Deploy | 0104 Steps 3–4 (apply.sh) |
| AWS | Buying and installing a new server takes weeks | Deploy, Monitor | 0104 Step 5 |
EOF
grep -cE '^\| (Linux|Git|Jenkins|Docker|Kubernetes|Terraform|AWS) ' ~/codekerdos/labs/0104/toolmap.md
```

The last command must print `7`.

</details>

✅ **Checkpoint:** seven rows, every cell filled, no `<` `>` left.

---

### 🚀 Step 7 — Drift: When Someone Clicks Anyway  ·  *stretch*

> 🎫 **Ticket OB-1403 · from security:** "Someone created a server by hand last night. It isn't in our
> code. Find it and remove it."

Someone creates a server **outside** the code:

```bash
mkdir -p cloud/server/test-by-hand
./apply.sh plan
```

**🔍 What you see:** the plan wants to **destroy** `test-by-hand`, because it isn't in the desired
state. This mismatch between code and reality is called **drift**. Decide: if the server is needed,
add it to `desired-state.txt`; if not, apply and let it be removed. Here it isn't needed, so apply
(type `yes` when asked):

```bash
./apply.sh
ls cloud/server
```

✅ **Checkpoint:** `Plan: 0 to create, 1 to destroy`, then `ls cloud/server` shows `web-1 web-2 web-3`
again.

> ⚠️ Finish this step **before** the Fix-it. If `test-by-hand` is still there, the Fix-it's
> `--auto-approve` destroys it too, and this stretch check can't pass.

---

## 🧪 Fix-it: "Apply Destroyed a Server"  ·  ~5 min

> 🎫 **Incident OB-1404:** "A teammate tidied up `desired-state.txt` and ran `./apply.sh
> --auto-approve` to save time. Now `web-2` is gone."

Create the problem:

```bash
cd ~/codekerdos/labs/0104
grep -v 'web-2' desired-state.txt > /tmp/desired && cat /tmp/desired > desired-state.txt
./apply.sh --auto-approve
ls cloud/server
```

1. What did the output say would happen? Did anyone read it?
2. What does `apply-history.log` show for this run?
3. Bring `web-2` back **through the code**, and prove it.
4. What rule would have prevented this?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–4</summary>

1. The output said `- DESTROY server web-2` and `1 to destroy`, but `--auto-approve` skipped the question,
   so nobody read it.
2. The last line of `apply-history.log` ends with `0 created, 1 destroyed --auto-approve`.
3. ```bash
   echo "server web-2" >> desired-state.txt
   ./apply.sh plan
   ./apply.sh
   ls cloud/server
   ```
   The plan shows `1 to create`; after `yes`, `ls` shows `web-1 web-2 web-3`. (These are the commands
   in **Fix it now** below.)
4. **Always read the plan before apply**, and never use `--auto-approve` by hand. (With real Terraform, the
   server's data would be gone for good: a new one is empty.)

</details>

**Fix it now** (answer 3). `verify.sh` checks that `web-2` is really back, so don't skip this:

```bash
cd ~/codekerdos/labs/0104
echo "server web-2" >> desired-state.txt
./apply.sh plan
./apply.sh
ls cloud/server
```

✅ **Checkpoint:** `Plan: 1 to create, 0 to destroy`; after `yes`, `ls cloud/server` shows `web-1 web-2 web-3`.

Record it:

```bash
cat > ~/codekerdos/labs/0104/incident.md <<'EOF'
Symptom: <what happened to web-2>
Cause:   <what the teammate changed, and what they skipped>
Fix:     <the commands you ran, and how you proved it>
EOF
vim ~/codekerdos/labs/0104/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0104/incident.md <<'EOF'
Symptom: after the teammate's tidy-up and ./apply.sh --auto-approve, server web-2 was destroyed: ls cloud/server no longer listed it
Cause:   the line "server web-2" was removed from desired-state.txt, and --auto-approve skipped reading the plan, which said "- DESTROY server web-2"
Fix:     added "server web-2" back to desired-state.txt, ./apply.sh plan showed 1 to create, then ./apply.sh with yes; ls cloud/server shows web-1 web-2 web-3
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0104/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- **Kubernetes** runs containers across a cluster of servers and keeps each app at its desired number
  of healthy copies, replacing failed ones and spreading them over machines.
- **Terraform** code lives in Git. Every change is a pull request that shows the `terraform plan`
  output; a reviewer approves it before `apply` runs from the pipeline, not from a laptop.
- Resources that hold data (databases, buckets) are protected from accidental destroy.
- **Drift** is checked regularly by running `plan` on a schedule; changes by hand in the cloud console
  are not allowed in production.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Keep the watchdog running, then:

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0104
cat > ~/codekerdos/labs/0104/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0104 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0104/verify-result.txt for submission.
# Works on Ubuntu (WSL2 or EC2) and on macOS.
set -u
LAB=0104; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
c_watchdog() { [ -f "$DIR/watchdog.pid" ] && kill -0 "$(cat "$DIR/watchdog.pid")" && grep -q 'restarting' "$DIR/watchdog.log"; }
c_site()     { curl -fsS --max-time 5 http://localhost:8104/ | grep -q 'Orbit Bazaar is open'; }
c_apply()    { [ -x "$DIR/apply.sh" ] && grep -q 'applied:' "$DIR/apply-history.log"; }
c_state()    { grep -qE '^server web-3' "$DIR/desired-state.txt" && (cd "$DIR" && ./apply.sh plan | grep -q 'No changes') && [ -d "$DIR/cloud/server/web-2" ]; }
c_answers()  { filled "$DIR/answers.md" && [ "$(grep -cE '^(My machine|Classmate 1|Classmate 2|Why Docker helps):.{5,}' "$DIR/answers.md")" -eq 4 ]; }
c_toolmap()  { filled "$DIR/toolmap.md" && [ "$(grep -ciE '^\| *(Linux|Git|Jenkins|Docker|Kubernetes|Terraform|AWS) *\|[^|]{8,}\|[^|]{3,}\|[^|]{3,}\|' "$DIR/toolmap.md")" -eq 7 ]; }
c_incident() { incident "$DIR/incident.md"; }
c_drift()    { [ ! -d "$DIR/cloud/server/test-by-hand" ] && grep -q '1 destroyed $' "$DIR/apply-history.log" && [ "$(grep -c 'applied:' "$DIR/apply-history.log")" -ge 4 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
check 15 core    "Watchdog running, and it restarted the server"  "Step 2: start watchdog.sh in the background, then crash the server" c_watchdog
check 10 core    "localhost:8104 answers"                          "Step 2: the watchdog should bring it back; check server.log" c_site
check 10 core    "apply.sh created and applied at least once"      "Step 3: ./apply.sh, then type yes" c_apply
check 15 core    "Cloud matches desired state, incl. web-2 and web-3" "Steps 4 and Fix-it: add the line, ./apply.sh plan must say No changes" c_state
check 10 core    "answers.md has four filled lines"                "Step 5" c_answers
check 20 core    "toolmap.md: seven tools, every cell filled"      "Step 6: replace every <…>" c_toolmap
check 20 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "Drift removed: test-by-hand destroyed via apply" "Step 7: ./apply.sh, then yes" c_drift
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0104/verify.sh.tmp ~/codekerdos/labs/0104/verify.sh && chmod +x ~/codekerdos/labs/0104/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0104/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0104/verify.sh
```

| Check | Points |
|---|---|
| Watchdog running and has restarted the server; site up | 25 |
| `apply.sh` created; the cloud matches the desired state with `web-3` | 25 |
| `answers.md` and the seven-row `toolmap.md` | 30 |
| `incident.md` complete | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0104/verify-result.txt`
2. `toolmap.md`, `answers.md` and `incident.md` from `~/codekerdos/labs/0104`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor instead of pasted into the terminal | Paste the whole block into the terminal, then run `~/codekerdos/labs/0104/verify.sh` |
| `cat: server.pid: No such file or directory` | The server was never started, or you're in another folder | `cd ~/codekerdos/labs/0104`, then `./serve.sh` |
| The site never comes back after the crash | The watchdog isn't running (it stops when you close the terminal on some systems) | Start it again: the two `watchdog` lines in Step 2 |
| `watchdog.log` keeps saying `restarting` every 2 seconds | Port 8104 is used by another program, so the server can't start | `cat server.log`; free the port or ask the trainer |
| `apply.sh` prints `Cancelled. Nothing changed.` | You typed something other than exactly `yes` | Run `./apply.sh` again and type `yes` |
| `comm: … not in sorted order` | `desired-state.txt` has a line with extra spaces or Windows line endings | Edit it with `vim desired-state.txt`, one `type name` pair per line |
| You're not sure what's running | Background processes are invisible | `cat server.pid watchdog.pid`; `./stop.sh` stops both |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`:

```bash
~/codekerdos/labs/0104/stop.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- **Desired state:** declare what you want; a tool keeps comparing it with what is and fixes the
  difference. Kubernetes does it for running apps, Terraform for infrastructure.
- **Self-healing:** crashed apps are restarted automatically, so an outage lasts seconds, not hours.
- **Infrastructure as Code:** servers are created from reviewed code with **plan → apply**, which is
  repeatable and idempotent. **Read the plan before you apply.**
- **Drift** is when reality no longer matches the code; changes by hand cause it.
- **Docker** makes an app run the same everywhere; **AWS** rents infrastructure in minutes.
- Every tool exists because of a real, painful problem. Remember the problem, and the tool makes sense.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Real Kubernetes: pods, deployments, probes (Phase 6)
- Real Terraform with AWS, state files and remote state (Phase 7)
- Docker images and containers (Phase 6)
- AWS accounts, EC2, S3 and IAM (Phase 3)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Kubernetes: overview](https://kubernetes.io/docs/concepts/overview/)
- [Terraform: what is Terraform?](https://developer.hashicorp.com/terraform/intro)
- [Docker overview](https://docs.docker.com/get-started/docker-overview/)
- [AWS: What is cloud computing?](https://aws.amazon.com/what-is-cloud-computing/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 3 notes](notes-session-03.md) · [Session 3 quiz](quiz-session-03.md)