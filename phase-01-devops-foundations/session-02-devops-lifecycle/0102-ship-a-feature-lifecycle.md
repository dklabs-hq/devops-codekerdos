# 0102 — Ship One Feature Through the DevOps Lifecycle

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 1 · DevOps Foundations | 2 · The DevOps Lifecycle | ⭐ Core 70 min · 🚀 Stretch 20 min | 🟢 Free | Bash, `curl`, `python3` (built into Ubuntu), your browser |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

In [0101](../session-01-what-is-devops/0101-release-day-simulation.md) you measured **why** DevOps
works. Now you'll **do** it: take one small feature from idea to customers, through all seven stages
of the DevOps lifecycle, on your own machine. Every stage is a small script, so you can see exactly
what happens in each one. Later in the bootcamp, real tools take over each stage.

### The lifecycle is a loop, not a line

| Stage | Question it answers | In this lab | Real tool later in the bootcamp |
|---|---|---|---|
| **Plan** | What are we building, and how do we know it's done? | `plan.md` | Tickets and boards |
| **Code** | Write the change | edit `site/index.html` | **Git** (Phase 4) |
| **Build** | Package it into something we can ship | `./build.sh` → a versioned `.tar.gz` | **Jenkins**, **Docker** |
| **Test** | Is it correct? Did we break anything? | `./test.sh` | **Jenkins** runs the tests |
| **Deploy** | Put it in front of customers | `./deploy.sh` → `http://localhost:8102` | **Jenkins**, **Kubernetes**, **Terraform**, **AWS** |
| **Monitor** | Is it working for customers right now? | `./monitor.sh` → `monitor.log` | **CloudWatch**, **Prometheus**, **Grafana** |
| **Feedback** | What did we learn? What's next? | `feedback.md` | Back to **Plan** |

![The DevOps lifecycle as an infinity loop: Plan, Code, Build, Test on the Dev side, Deploy, Monitor, Feedback on the Ops side, with this lab's file for each stage](images/0102-devops-lifecycle.svg)

> 💡 **Restaurant analogy:** Plan is the menu, Code is the recipe, Build is cooking, Test is the
> chef tasting before the plate leaves, Deploy is serving, Monitor is watching the tables, Feedback is
> what the guests say, which changes tomorrow's menu.

### Your scenario

> 🎫 **Ticket OB-1201 · from marketing:** "Add a banner to the homepage: **🚚 Free delivery on orders
> over ₹999**. It must be live today, and nothing else on the page may break."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Name the seven stages of the DevOps lifecycle and what each one produces
- Write acceptance criteria ("done when…") for a ticket
- Explain what a **build artifact** and a **version** are
- See automated tests stop a bug **before** it reaches customers
- Deploy, monitor, and turn monitoring and customer feedback into the next ticket
- Explain why the lifecycle is a **loop** and why skipping a stage is risky

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0101](../session-01-what-is-devops/0101-release-day-simulation.md) done | You can use `cd`, `ls`, `cat`, `nano`, and paste a **Click to view** block |
| `curl` and `python3` | `curl --version` and `python3 --version` both print a version |
| Port 8102 free | Nothing else listens on it (very likely) |

> 🍎 **Mac:** `curl` is built in. `python3` comes with Apple's **Command Line Tools**; if `python3
> --version` asks you to install them, click **Install** and wait a few minutes.
>
> ☁️ **EC2:** everything works the same, but your laptop's browser can't open the EC2 instance's
> `localhost`. Use the `curl` commands instead of the browser.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0102
cat > ~/codekerdos/labs/0102/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0102 — Start here. Creates the Orbit Bazaar homepage project. Safe to run again:
# it never overwrites your plan.md, feedback.md or incident.md.
set -euo pipefail
W="$HOME/codekerdos/labs/0102"; mkdir -p "$W/site" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
[ -f stop.sh ] && ./stop.sh >/dev/null 2>&1 || true
rm -rf dist live .build-number .last-page.html monitor.log deploy-history.log server.log server.pid

cat > site/index.html <<'EOF_HTML'
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Orbit Bazaar</title>
</head>
<body style="font-family: sans-serif; max-width: 640px; margin: 40px auto;">
  <h1>🛒 Orbit Bazaar</h1>
  <!-- BANNER: the new banner goes on the next line -->

  <h2>Today's deals</h2>
  <ul>
    <li>Space-grade water bottle — ₹1 <!-- TODO: test price, change to ₹499 before release --></li>
    <li>Moon-dust coffee, 250 g — ₹349</li>
    <li>Zero-gravity pillow — ₹899</li>
  </ul>
</body>
</html>
EOF_HTML
ok "site/index.html (the code)"

cat > build.sh <<'EOF_SH'
#!/usr/bin/env bash
# BUILD: package the site into a versioned artifact in dist/
set -euo pipefail
cd "$(dirname "$0")"
N=$(( $(cat .build-number 2>/dev/null || echo 0) + 1 )); echo "$N" > .build-number
VER="1.0.$N"; OUT="dist/orbit-bazaar-$VER"
mkdir -p "$OUT"
awk -v v="$VER" '/<\/body>/ { print "  <footer><small>version " v "</small></footer>" } { print }' site/index.html > "$OUT/index.html"
echo "$VER" > "$OUT/VERSION"
tar -czf "dist/orbit-bazaar-$VER.tar.gz" -C dist "orbit-bazaar-$VER"
echo "$VER" > dist/LATEST
echo "📦 Built version $VER → dist/orbit-bazaar-$VER.tar.gz"
EOF_SH

cat > test.sh <<'EOF_SH'
#!/usr/bin/env bash
# TEST: automatic checks on the latest build. Exit code 0 means every test passed.
set -u
cd "$(dirname "$0")"
VER=$(cat dist/LATEST 2>/dev/null) || { echo "No build yet: run ./build.sh first"; exit 2; }
PAGE="dist/orbit-bazaar-$VER/index.html"; FAIL=0
pass() { echo "  ✅ $1"; }
fail() { echo "  ❌ $1"; FAIL=$((FAIL + 1)); }
echo "🧪 Testing version $VER"
if grep -q '<title>Orbit Bazaar</title>' "$PAGE"; then pass "the page has the Orbit Bazaar title"; else fail "the page has the Orbit Bazaar title"; fi
if grep -q 'Free delivery' "$PAGE"; then pass "the free-delivery banner is on the page"; else fail "the free-delivery banner is on the page (ticket OB-1201)"; fi
if grep -q 'TODO' "$PAGE"; then fail "no TODO notes are left on the page"; else pass "no TODO notes are left on the page"; fi
if grep -qE '— ₹1([^0-9,]|$)' "$PAGE"; then fail "no ₹1 test prices are left on the page"; else pass "no ₹1 test prices are left on the page"; fi
if [ "$FAIL" -eq 0 ]; then
  touch "dist/orbit-bazaar-$VER/TESTED"; echo "✅ All tests passed: version $VER can be deployed"; exit 0
fi
echo "⛔ $FAIL test(s) failed: fix the code in site/, then build and test again"; exit 1
EOF_SH

cat > deploy.sh <<'EOF_SH'
#!/usr/bin/env bash
# DEPLOY: put the latest tested build live on http://localhost:8102
set -euo pipefail
cd "$(dirname "$0")"
PORT=8102
VER=$(cat dist/LATEST 2>/dev/null) || { echo "No build yet: run ./build.sh first"; exit 2; }
if [ ! -f "dist/orbit-bazaar-$VER/TESTED" ] && [ "${1:-}" != "--skip-tests" ]; then
  echo "⛔ Version $VER has not passed ./test.sh, so it is not deployed."; exit 1
fi
rm -rf live && cp -R "dist/orbit-bazaar-$VER" live
echo "$(date '+%Y-%m-%d %H:%M:%S') deployed $VER ${1:-}" >> deploy-history.log
if ! curl -s -o /dev/null --max-time 2 "http://localhost:$PORT/"; then
  nohup python3 -m http.server "$PORT" --bind 127.0.0.1 --directory live > server.log 2>&1 &
  echo $! > server.pid; sleep 1
fi
echo "🚀 Version $VER is live on http://localhost:$PORT"
EOF_SH

cat > monitor.sh <<'EOF_SH'
#!/usr/bin/env bash
# MONITOR: check the live site 5 times, one second apart, and log what customers would see.
set -u
cd "$(dirname "$0")"
URL="http://localhost:8102/"; OK=0
for i in 1 2 3 4 5; do
  rm -f .last-page.html
  CODE=$(curl -s -o .last-page.html -w '%{http_code}' --max-time 3 "$URL") || CODE=000
  VER=$(grep -o 'version [0-9.]*' .last-page.html 2>/dev/null | head -1 | cut -d' ' -f2)
  BANNER=no; grep -q 'Free delivery' .last-page.html 2>/dev/null && BANNER=yes
  TESTPRICE=no; grep -qE '— ₹1([^0-9,]|$)' .last-page.html 2>/dev/null && TESTPRICE=yes
  echo "$(date '+%Y-%m-%d %H:%M:%S') status=$CODE version=${VER:-none} banner=$BANNER test_price=$TESTPRICE" | tee -a monitor.log
  [ "$CODE" = 200 ] && [ "$TESTPRICE" = no ] && OK=$((OK + 1))
  sleep 1
done
echo "📈 $OK of 5 checks healthy"
[ "$OK" -eq 5 ]
EOF_SH

cat > stop.sh <<'EOF_SH'
#!/usr/bin/env bash
# Stop the local web server started by deploy.sh
cd "$(dirname "$0")"
if [ -f server.pid ]; then kill "$(cat server.pid)" 2>/dev/null || true; rm -f server.pid; echo "🛑 Web server stopped"; else echo "No web server running"; fi
EOF_SH
chmod +x build.sh test.sh deploy.sh monitor.sh stop.sh
ok "build.sh · test.sh · deploy.sh · monitor.sh · stop.sh (the tools)"

cat > support-tickets.txt <<'EOF_TXT'
Orbit Bazaar customer support · tickets opened since the banner release
#4411  "Love the free delivery banner! Does it apply to the coffee too?"
#4412  "I almost missed the banner on my phone. The text is tiny and hides above the deals."
#4413  "Free delivery over ₹999, great. Can you show how much more I need to add to my cart?"
#4414  "Site was fast today, thanks."
EOF_TXT
ok "support-tickets.txt (customer feedback, used in Step 7)"
command -v curl >/dev/null && ok "curl found" || echo "  ✖ curl is missing: sudo apt install -y curl"
command -v python3 >/dev/null && ok "python3 found (used by deploy.sh as a tiny web server)" || echo "  ✖ python3 is missing: see Troubleshooting"
echo "READY — your project is in $W"
START_SH
mv ~/codekerdos/labs/0102/start-lab.sh.tmp ~/codekerdos/labs/0102/start-lab.sh && chmod +x ~/codekerdos/labs/0102/start-lab.sh && ~/codekerdos/labs/0102/start-lab.sh
```

</details>

```bash
cd ~/codekerdos/labs/0102
ls
```

**🔍 What you got**

| File | Stage | What it is |
|---|---|---|
| `site/index.html` | Code | The Orbit Bazaar homepage |
| `build.sh` · `test.sh` · `deploy.sh` · `monitor.sh` | Build · Test · Deploy · Monitor | One small script per stage |
| `stop.sh` | — | Stops the local web server at the end |
| `support-tickets.txt` | Feedback | What customers say after the release (you'll read it in Step 7) |

✅ **Checkpoint:** the script ends with `READY`, and `ls` lists the files above.

---

### ⭐ Step 1 — Plan: Write Down What "Done" Means

```bash
cat > ~/codekerdos/labs/0102/plan.md <<'EOF'
# OB-1201 — Free-delivery banner

As a shopper, I want to see the free-delivery offer on the homepage, so that I add enough to my cart.

Done when:
- <criterion 1: what must be on the page>
- <criterion 2: what must NOT break>
- <criterion 3: how we know it works after release>
EOF
nano ~/codekerdos/labs/0102/plan.md
```

Replace the three `<…>` lines with your own **acceptance criteria**: short, checkable statements.

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>plan.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0102/plan.md <<'EOF'
# OB-1201 — Free-delivery banner

As a shopper, I want to see the free-delivery offer on the homepage, so that I add enough to my cart.

Done when:
- The homepage shows "Free delivery on orders over ₹999" above the deals
- The title and all three deals still show, with real prices (no ₹1 test price, no TODO)
- The live site answers with status 200 and shows the banner
EOF
grep -c '^- ' ~/codekerdos/labs/0102/plan.md
```

The last command must print `3`.

</details>

**🔍 Why it matters:** "done" that isn't written down becomes an argument after release. Good
criteria can be **tested**, which is exactly what Step 4 does.

✅ **Checkpoint:** `cat plan.md` shows three criteria, no `<` `>` left.

---

### ⭐ Step 2 — Code: Add the Banner

```bash
cd ~/codekerdos/labs/0102
nano site/index.html
```

Find the line `<!-- BANNER: the new banner goes on the next line -->`. On the **empty line below
it**, type (or paste):

```html
  <p style="background:#635BFF; color:#fff; padding:8px;">🚚 Free delivery on orders over ₹999</p>
```

Save (**Ctrl+O**, **Enter**) and exit (**Ctrl+X**). Check it:

```bash
grep -n 'Free delivery' site/index.html
```

✅ **Checkpoint:** `grep` prints one line, with its line number (about `10:`), containing
`Free delivery on orders over ₹999`.

> 👀 Did you notice anything odd about the **water bottle's price** while you were in the file? Leave it
> for now; that's what testing is for.

---

### ⭐ Step 3 — Build: Package a Version

```bash
./build.sh
ls dist
cat dist/LATEST
```

**🔍 What happened**

| Output | Meaning |
|---|---|
| `dist/orbit-bazaar-1.0.1/` | The built site: your page plus a footer with its **version** |
| `dist/orbit-bazaar-1.0.1.tar.gz` | The **artifact**: one file that holds the build. This exact file is what gets tested and deployed |
| `dist/LATEST` | Which version is newest |

> 🧠 **Build once, deploy that build.** The artifact that passed the tests is the one that goes live,
> never a fresh copy of the code "that should be the same". Every build gets a new version number, so
> you can always tell what is running.

✅ **Checkpoint:** `📦 Built version 1.0.1`, and `ls dist` shows `LATEST`, `orbit-bazaar-1.0.1` and
`orbit-bazaar-1.0.1.tar.gz`.

---

### ⭐ Step 4 — Test: Let the Tests Find the Bug

```bash
./test.sh
echo "exit code: $?"
```

**🔍 What you see:** two tests fail. The water bottle still has a **₹1 test price** and a `TODO`
note: a developer forgot to change it. Customers would have bought bottles for ₹1. `test.sh` ends
with **exit code 1**, which means *failed*; `0` means *passed*. Pipelines decide what to do next from
this number.

Try to deploy anyway:

```bash
./deploy.sh
```

✅ **Checkpoint 1:** `⛔ 2 test(s) failed`, `exit code: 1`, and deploy refuses with `has not passed
./test.sh`.

**Fix the code, then build and test again** (this is the loop, in miniature):

```bash
nano site/index.html
```

Change the water bottle's line to:

```html
    <li>Space-grade water bottle — ₹499</li>
```

```bash
./build.sh
./test.sh
```

✅ **Checkpoint 2:** `📦 Built version 1.0.2`, four `✅` lines, and `All tests passed: version 1.0.2
can be deployed`.

> 🧠 A bug found by a test costs a minute. The same bug found by customers costs money, trust and a
> night of firefighting. This is why DevOps teams **test every change, automatically**.

---

### ⭐ Step 5 — Deploy: Put It Live

```bash
./deploy.sh
curl -s http://localhost:8102 | grep -E 'Free delivery|version'
```

Open **`http://localhost:8102`** in your browser (Windows and Mac; on EC2 use the `curl` line).

**🔍 What happened:** `deploy.sh` copied the **tested** build into `live/` and started a small web
server on port 8102 (Python's built-in one; in real life it's a server, a container or a cloud
service). It also wrote a line to `deploy-history.log`: who shipped what, and when.

✅ **Checkpoint:** `🚀 Version 1.0.2 is live`; `curl` shows the banner line and `version 1.0.2`; the
browser shows the purple banner.

---

### ⭐ Step 6 — Monitor: Is It Working for Customers?

```bash
./monitor.sh
cat monitor.log
```

**🔍 What it checks, every second for five seconds:** the HTTP **status** (`200` = OK), the
**version** that's live, whether the **banner** is there, and whether a **test price** has leaked.

✅ **Checkpoint:** five lines like `status=200 version=1.0.2 banner=yes test_price=no` and `📈 5 of 5
checks healthy`.

> 💡 A release isn't done when it's deployed; it's done when monitoring shows it working. "It works on
> my machine" isn't monitoring.

---

### ⭐ Step 7 — Feedback: Close the Loop

```bash
cat support-tickets.txt
```

```bash
cat > ~/codekerdos/labs/0102/feedback.md <<'EOF'
# Feedback after release 1.0.2

What monitoring says: <status, version, banner>
What customers say:   <the most important ticket, and why>
Next ticket (Plan):   <one change for the next loop>
EOF
nano ~/codekerdos/labs/0102/feedback.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>feedback.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0102/feedback.md <<'EOF'
# Feedback after release 1.0.2

What monitoring says: 5 of 5 checks healthy: status=200, version=1.0.2, banner=yes, test_price=no
What customers say:   ticket #4412 matters most: the banner is too small to notice on phones, so the offer is missed
Next ticket (Plan):   OB-1202: make the banner bigger and easier to see on phones (font-size 20px)
EOF
grep -cE '^(What monitoring says|What customers say|Next ticket)' ~/codekerdos/labs/0102/feedback.md
```

The last command must print `3`. If your version number differs, change `1.0.2` to yours.

</details>

**🔍 Why it matters:** the loop starts again here. Ticket #4412 says the banner is hard to see on
phones; #4413 asks for a new feature. Feedback turns into the **next plan**, which is why the
lifecycle is drawn as a loop.

✅ **Checkpoint:** `feedback.md` has all three lines filled in, no `<` `>` left. Keep the web server
running for `verify.sh`.

---

### 🚀 Step 8 — Automate the Loop: Your First Pipeline  ·  *stretch*

> 🎫 **Ticket OB-1202 · from the team lead:** "Running four scripts by hand is how mistakes happen.
> Make it one command that stops at the first failure."

```bash
cat > ~/codekerdos/labs/0102/pipeline.sh <<'EOF'
#!/usr/bin/env bash
# PIPELINE: build → test → deploy → monitor. Stops at the first stage that fails.
cd "$(dirname "$0")"
./build.sh && ./test.sh && ./deploy.sh && ./monitor.sh
EOF
chmod +x ~/codekerdos/labs/0102/pipeline.sh
```

Now do a second loop from ticket #4412: in `site/index.html`, make the banner bigger by adding
`font-size:20px;` inside its `style="…"`. Then:

```bash
./pipeline.sh
```

**🔍 What `&&` does:** run the next command **only if the previous one succeeded** (exit code 0).
If `test.sh` fails, nothing is deployed. That one line is the idea behind **Jenkins**, which you'll
use in Phase 5: an automated pipeline that runs on every change.

✅ **Checkpoint:** the next version (**1.0.3**) builds, passes, goes live and is monitored, all from one command;
the browser shows the bigger banner after a refresh.

---

## 🧪 Fix-it: "The Hotfix That Skipped a Stage"  ·  ~10 min

> 🎫 **Incident OB-1203:** "A teammate needed a quick change before lunch. They edited the page, built
> it and deployed with `--skip-tests` because 'it's only one line'. Now the shop is selling water
> bottles for ₹1 again."

Create the problem (it changes the price back and deploys without tests):

```bash
cd ~/codekerdos/labs/0102
awk '{ sub(/₹499/, "₹1") } { print }' site/index.html > site/index.tmp && mv site/index.tmp site/index.html
./build.sh && ./deploy.sh --skip-tests
```

1. Run `./monitor.sh`. Which field shows the problem? How many checks are healthy?
2. Look at `deploy-history.log`. Which deploy skipped the tests?
3. Which lifecycle stage was skipped, and which stage noticed?
4. Fix it the right way: correct the price, then build, **test** and deploy (or run `./pipeline.sh` if
   you did Step 8). Prove it with `./monitor.sh`.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–4</summary>

1. `test_price=yes` on every line, and `0 of 5 checks healthy`.
2. The last line of `deploy-history.log` ends with `--skip-tests`.
3. **Test** was skipped; **Monitor** caught it, but only after customers could see the ₹1 price.
4. ```bash
   awk '{ sub(/— ₹1</, "— ₹499<") } { print }' site/index.html > site/index.tmp && mv site/index.tmp site/index.html
   grep -n 'water bottle' site/index.html
   ./build.sh && ./test.sh && ./deploy.sh
   ./monitor.sh
   ```
   `grep` shows `— ₹499`, the tests pass, and `monitor.sh` says `5 of 5 checks healthy`. (Did Step 8?
   `./pipeline.sh` does the build, test and deploy in one command.)

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0102/incident.md <<'EOF'
Symptom: <what monitoring showed>
Cause:   <which stage was skipped, and what that let through>
Fix:     <the commands you ran, and how you proved it works>
EOF
nano ~/codekerdos/labs/0102/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0102/incident.md <<'EOF'
Symptom: monitor.sh showed test_price=yes and 0 of 5 checks healthy: the shop was selling the water bottle for ₹1 again
Cause:   the hotfix was deployed with ./deploy.sh --skip-tests (last line of deploy-history.log), so the Test stage was skipped and the ₹1 price went live; Monitor only caught it after customers could see it
Fix:     changed the price back to ₹499, ran ./build.sh && ./test.sh && ./deploy.sh, and monitor.sh shows 5 of 5 checks healthy with test_price=no
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0102/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Each stage is automated and runs on **every** change: Git triggers a pipeline (Jenkins) that builds,
  tests and deploys; monitoring (CloudWatch, Grafana) watches the result and alerts people.
- Tests can't be skipped by one person in a hurry: the pipeline is the only way to production, and
  hotfixes go through it too, just faster.
- Every deploy is recorded (who, what version, when), so you can roll back to the last good version
  in minutes.
- Feedback comes from many places: monitoring, error rates, support tickets, analytics, and the
  team's own blameless review after an incident.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Keep the web server running, then:

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0102
cat > ~/codekerdos/labs/0102/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0102 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0102/verify-result.txt for submission.
# Works on Ubuntu (WSL2 or EC2) and on macOS.
set -u
LAB=0102; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
LATEST=$(cat "$DIR/dist/LATEST" 2>/dev/null || echo none)
c_plan()     { filled "$DIR/plan.md" && [ "$(grep -cE '^- .{10,}' "$DIR/plan.md")" -ge 3 ]; }
c_code()     { grep -q 'Free delivery' "$DIR/site/index.html" && ! grep -q 'TODO' "$DIR/site/index.html" && ! grep -qE '— ₹1([^0-9,]|$)' "$DIR/site/index.html"; }
c_tested()   { [ -f "$DIR/dist/orbit-bazaar-$LATEST/TESTED" ] && [ -f "$DIR/dist/orbit-bazaar-$LATEST.tar.gz" ]; }
c_live()     { P=$(curl -fsS --max-time 5 http://localhost:8102/) && printf '%s' "$P" | grep -q 'Free delivery' && printf '%s' "$P" | grep -q "version $LATEST" && ! printf '%s' "$P" | grep -qE '— ₹1([^0-9,]|$)'; }
c_monitor()  { grep -q 'status=200 .*banner=yes test_price=no' "$DIR/monitor.log"; }
c_feedback() { filled "$DIR/feedback.md" && [ "$(grep -cE '^(What monitoring says|What customers say|Next ticket).{12,}' "$DIR/feedback.md")" -eq 3 ]; }
c_incident() { incident "$DIR/incident.md"; }
c_pipeline() { [ -x "$DIR/pipeline.sh" ] && grep -q 'build.sh && ./test.sh && ./deploy.sh' "$DIR/pipeline.sh" && grep -q 'font-size' "$DIR/site/index.html"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Plan: plan.md has three acceptance criteria"        "Step 1: replace the three <…> lines in plan.md" c_plan
check 15 core    "Code: banner added, no ₹1 test price, no TODO"     "Steps 2 and 4: nano site/index.html" c_code
check 15 core    "Build + Test: latest build ($LATEST) passed test.sh" "Steps 3–4: ./build.sh then ./test.sh until all tests pass" c_tested
check 20 core    "Deploy: localhost:8102 serves the banner and $LATEST" "Step 5: ./deploy.sh (after build and test)" c_live
check 10 core    "Monitor: monitor.log has healthy checks"             "Step 6: ./monitor.sh" c_monitor
check 10 core    "Feedback: feedback.md has all three lines"           "Step 7: fill in feedback.md" c_feedback
check 20 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 10 stretch "pipeline.sh chains the stages; bigger banner"        "Step 8: create pipeline.sh and add font-size to the banner" c_pipeline
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0102/verify.sh.tmp ~/codekerdos/labs/0102/verify.sh && chmod +x ~/codekerdos/labs/0102/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0102/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0102/verify.sh
```

| Check | Points |
|---|---|
| Plan: `plan.md` with three criteria | 10 |
| Code: banner in the page, no ₹1 test price, no TODO | 15 |
| Build and Test: the latest build passed `test.sh` | 15 |
| Deploy: the live site answers with the banner and the latest version | 20 |
| Monitor and Feedback: `monitor.log` and `feedback.md` | 20 |
| `incident.md` complete | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0102/verify-result.txt`
2. `plan.md`, `feedback.md` and `incident.md` from `~/codekerdos/labs/0102`
3. A browser screenshot of the page with the banner and its version footer (EC2: the `curl` output)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor instead of pasted into the terminal | Paste the whole block into the terminal, then run `~/codekerdos/labs/0102/verify.sh` |
| `./build.sh: No such file or directory` | You're not in the lab folder | `cd ~/codekerdos/labs/0102` |
| Test `the free-delivery banner is on the page` fails | The banner line was not saved, or `Free delivery` is spelled differently | `grep -n 'Free delivery' site/index.html`; fix the line, then build and test again |
| `curl: (7) Failed to connect to localhost port 8102` | The web server isn't running (closed terminal, reboot) | `./deploy.sh` starts it again |
| `OSError: [Errno 98] Address already in use` in `server.log` | Another program already uses port 8102 | `./stop.sh`, then `./deploy.sh`; if it persists, restart your terminal |
| `python3: command not found` (Ubuntu) | Very rare on Ubuntu; a minimal image | `sudo apt update && sudo apt install -y python3` |
| 🍎 A pop-up asks to install **Command Line Tools** | `python3` comes with Apple's Command Line Tools | Click **Install**, wait, then run `./deploy.sh` again |
| Browser shows an old version | Browser cache | Hard refresh: **Ctrl+F5** (Mac: **Cmd+Shift+R**) |
| The banner or ₹ sign shows as strange characters | The page was saved in a Windows editor with another encoding | Edit with `nano` in the terminal; the page has `<meta charset="utf-8">` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`, stop the web server:

```bash
~/codekerdos/labs/0102/stop.sh
```

Keep the folder: Session 3 reuses this idea.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- The DevOps lifecycle: **Plan → Code → Build → Test → Deploy → Monitor → Feedback**, and back to
  Plan. It's a loop, and each pass is small.
- **Plan** includes "done when": acceptance criteria you can test.
- **Build** makes a versioned **artifact**; the same artifact is tested and deployed.
- **Tests** return an **exit code** (`0` passed, anything else failed), so a pipeline can stop on
  failure. `&&` is the smallest pipeline there is.
- **Monitor** proves it works for customers; **Feedback** becomes the next plan.
- Skipping a stage moves the bug to the customer. Automation makes the right way the easy way.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Storing the code in **Git** with history and reviews (Phase 4)
- Running the pipeline automatically on every change with **Jenkins** (Phase 5)
- Deploying to real servers and the cloud: **AWS** (Phase 3), containers with **Docker** and
  **Kubernetes** (Phase 6)
- Real monitoring with alerts: **CloudWatch** (Phase 3), **Prometheus** and **Grafana** (Phase 8)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [AWS: What is DevOps?](https://aws.amazon.com/devops/what-is-devops/)
- [AWS: What is continuous integration?](https://aws.amazon.com/devops/continuous-integration/)
- [Python `http.server`](https://docs.python.org/3/library/http.server.html) (the tiny web server used here)
- [`curl` manual](https://curl.se/docs/manpage.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 2 notes](notes-session-02.md) · [Session 2 quiz](quiz-session-02.md)