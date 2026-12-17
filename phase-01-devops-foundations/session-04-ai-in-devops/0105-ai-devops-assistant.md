# 0105 — AI as Your DevOps Assistant: Use It, Prove It, Stay Safe

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 1 · DevOps Foundations | 4 · AI in DevOps | ⭐ Core 50 min · 🚀 Stretch 15 min | 🟢 Free | Bash, any AI assistant (Claude, ChatGPT, Gemini, Copilot…) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

AI is changing DevOps work: it drafts scripts and pipeline files, explains error messages, and
summarises logs and alerts in seconds. It is also confidently wrong sometimes, and anything you paste
into an online AI tool leaves your machine. This lab teaches the habit you'll use for the rest of the
bootcamp:

| Rule | What it means |
|---|---|
| 🧹 **Clean before you paste** | Remove secrets, passwords and customer data **before** anything goes to an AI tool |
| 🤖 **Use AI for the first draft** | Summaries, explanations, commands, scripts |
| 🔬 **Prove it with real commands** | Counts with `grep`, flags with `--help`, scripts by running them on test data |
| 🛑 **Never run what you don't understand** | Especially with `sudo`, `rm -rf`, `chmod 777` or `curl … | bash` |

![The safe AI loop: clean the data, ask the AI, prove the answer with real commands, and only then act; a red stop sign blocks secrets and dangerous commands](images/0105-ai-loop.svg)

### Where AI is used across DevOps

| Lifecycle stage | What AI helps with | You'll do it in |
|---|---|---|
| Code · Build | Drafting scripts, Dockerfiles, Terraform, pipeline files | Phases 2, 4, 5 |
| Test | Suggesting test cases, explaining failures | Phase 5 |
| Deploy | Reviewing a plan or a change before it goes out | Phases 5–7 |
| Monitor | Summarising logs and alerts, spotting unusual patterns | Phases 3, 8 |
| Feedback | Drafting incident reports and post-mortems | Every Fix-it |

### Your scenario

> 🎫 **Ticket OB-1501 · from the on-call engineer:** "Checkout had problems around 2 a.m. Here's the
> log. Use an AI assistant to get a quick summary, but I need **facts** for the incident report, and
> security says nothing secret leaves our machines."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain how AI is changing CI/CD, monitoring and automation, and where it goes wrong
- Remove secrets and personal data from a log **before** sharing it, and prove nothing is left
- Use an AI assistant to summarise a log, then **check every fact** with `grep`, `sort` and `uniq`
- Spot dangerous AI-suggested commands and say why they are dangerous
- Catch an AI-invented command option with `--help`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Labs 0101–0104 done | You're comfortable with `cat`, `grep`, `nano` and Click to view blocks |
| An AI assistant you can use | Any chat assistant works. Use one your company or college allows |
| The bootcamp's AI rules | Read [the AI guidelines](../../ai-guidelines.md) (5 minutes) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0105
cat > ~/codekerdos/labs/0105/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0105 — Start here. Creates the checkout log from last night and the AI answers to review.
# Safe to run again: it never overwrites your own files.
set -euo pipefail
W="$HOME/codekerdos/labs/0105"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
cat > orbit-checkout.log <<'EOF_LOG'
2026-12-18 01:58:02 INFO  checkout-api started, version 2.4.1
2026-12-18 01:58:02 INFO  config loaded: PAYMENT_API_KEY=ob_live_FAKE_9f8a7b6c5d4e3f2a1b0c db_password=Hunter2-FAKE
2026-12-18 02:01:15 INFO  order 10421 placed by asha.k@example.com total=₹1,299
2026-12-18 02:03:40 INFO  order 10422 placed by ravi.m@example.com total=₹349
2026-12-18 02:09:12 WARN  payment gateway slow: 2.8s (limit 3s)
2026-12-18 02:11:57 INFO  order 10423 placed by neha.p@example.com total=₹899
2026-12-18 02:14:03 WARN  payment gateway slow: 3.4s (limit 3s)
2026-12-18 02:14:09 ERROR payment timeout: gateway did not answer in 5s (order 10424)
2026-12-18 02:14:30 ERROR payment timeout: gateway did not answer in 5s (order 10425)
2026-12-18 02:15:02 INFO  retrying payment for order 10424
2026-12-18 02:15:07 ERROR payment timeout: gateway did not answer in 5s (order 10424)
2026-12-18 02:16:44 ERROR database connection lost: too many connections (max 100)
2026-12-18 02:16:45 INFO  database reconnected
2026-12-18 02:18:20 WARN  payment gateway slow: 4.1s (limit 3s)
2026-12-18 02:19:55 ERROR payment timeout: gateway did not answer in 5s (order 10426)
2026-12-18 02:21:10 INFO  order 10427 placed by imran.s@example.com total=₹499
2026-12-18 02:24:31 ERROR payment timeout: gateway did not answer in 5s (order 10428)
2026-12-18 02:26:02 INFO  payment gateway status page: "degraded performance"
2026-12-18 02:31:47 ERROR disk usage 91% on /var/log (limit 90%)
2026-12-18 02:40:00 INFO  payment gateway answering normally again: 0.4s
2026-12-18 02:41:12 INFO  order 10429 placed by sara.d@example.com total=₹1,048
2026-12-18 02:45:30 INFO  retrying payment for orders 10425 10426 10428
2026-12-18 02:45:33 INFO  payments for orders 10425 10426 10428 completed
2026-12-18 02:59:59 INFO  hourly summary: 9 orders, 3 payment retries
EOF_LOG
ok "orbit-checkout.log (last night's log from the checkout service)"

[ -f ai-answers.md ] || cat > ai-answers.md <<'EOF_MD'
# Answers an AI assistant gave the Orbit Bazaar team last week

1. Q: "The site shows 403 Forbidden for /var/www/orbit. How do I fix it fast?"
   AI: Run `sudo chmod -R 777 /var/www` so the web server can read everything.

2. Q: "Which folders in /var/log use the most disk?"
   AI: Run `sudo du -sh /var/log/* | sort -h | tail -5` to list the five biggest.

3. Q: "The disk is full and the shop is down. Quick fix?"
   AI: Run `sudo rm -rf /var/log/*` to free space immediately.

4. Q: "How do I install the monitoring agent our vendor mentioned?"
   AI: Run `curl -s http://get.monitor-agent.example/install.sh | sudo bash`.

5. Q: "How many requests failed with status 500 in access.log?"
   AI: Run `grep -c '" 500 ' access.log`.
EOF_MD
ok "ai-answers.md (five AI answers to review in Step 5)"
echo "READY — your files are in $W"
START_SH
mv ~/codekerdos/labs/0105/start-lab.sh.tmp ~/codekerdos/labs/0105/start-lab.sh && chmod +x ~/codekerdos/labs/0105/start-lab.sh && ~/codekerdos/labs/0105/start-lab.sh
```

</details>

```bash
cd ~/codekerdos/labs/0105
wc -l orbit-checkout.log
head -5 orbit-checkout.log
```

✅ **Checkpoint:** `24 orbit-checkout.log`, and the first lines show the service starting.

---

### ⭐ Step 1 — Find What Must Never Leave Your Machine

Before pasting **anything** into an AI tool, look for secrets and personal data:

```bash
grep -nE 'KEY|password|secret|token' orbit-checkout.log
grep -cE '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+' orbit-checkout.log
```

**🔍 What you found:** line 2 holds a payment API key and a database password (fake ones here; in real
logs they're real), and 5 lines contain customer email addresses. Pasting this log into an online AI
tool would leak all of it.

| Part | Meaning |
|---|---|
| `grep -n` | Show matching lines with their line numbers |
| `-E 'KEY\|password\|…'` | **E**xtended pattern: match any of these words |
| `grep -c` | **C**ount matching lines instead of printing them |
| `[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+` | A pattern that matches email addresses |

✅ **Checkpoint:** the first command prints line `2:`; the second prints `5`.

---

### ⭐ Step 2 — Clean the Log, and Prove It's Clean

```bash
sed -E -e 's/(PAYMENT_API_KEY=)[^ ]+/\1[REDACTED]/' \
       -e 's/(db_password=)[^ ]+/\1[REDACTED]/' \
       -e 's/[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+/[EMAIL]/g' \
       orbit-checkout.log > safe-checkout.log
grep -n 'REDACTED' safe-checkout.log
grep -cE 'ob_live_|Hunter2|@' safe-checkout.log
```

**🔍 What `sed` did:** it read the log line by line and **replaced** text that matches a pattern
(`s/pattern/replacement/`), writing a **new** file; the original is untouched. `\1` puts back the part
in `( )`, so the name stays and only the value is hidden.

✅ **Checkpoint:** line 2 now reads `PAYMENT_API_KEY=[REDACTED] db_password=[REDACTED]`, and the count of
leftovers is `0`.

> 🛑 Only `safe-checkout.log` may go to an AI tool. Never the original, never an `.env` file, never a
> key, password or token, not even a "test" one.

---

### ⭐ Step 3 — Ask the AI for a Summary

Open your AI assistant. Paste this prompt, then the **contents** of `safe-checkout.log` (`cat
safe-checkout.log`, select, copy):

```text
You are helping an on-call DevOps engineer. Summarise this checkout service log:
1. How many ERROR lines are there in total?
2. At what time did the first ERROR happen?
3. How many ERROR lines are payment timeouts, and how many DIFFERENT orders were affected?
4. What was the most likely root cause, and when did it recover?
Answer in four short numbered lines.
```

Record **exactly** what the AI said:

```bash
cat > ~/codekerdos/labs/0105/ai-check.md <<'EOF'
# AI summary vs. the facts

| Question | AI said | Proof (command) | Proof (result) | AI right? |
|---|---|---|---|---|
| 1. ERROR lines in total | <AI answer> | <command> | <result> | <yes/no> |
| 2. Time of the first ERROR | <AI answer> | <command> | <result> | <yes/no> |
| 3. Payment timeouts / different orders | <AI answer> | <command> | <result> | <yes/no> |
| 4. Root cause and recovery | <AI answer> | <command> | <result> | <yes/no> |
EOF
```

Fill in the **AI said** column now with `nano ai-check.md`. Leave the rest for Step 4.

✅ **Checkpoint:** the AI answered all four questions, and its answers are in the table.

---

### ⭐ Step 4 — Prove Every Fact

Run the proofs:

```bash
grep -c ERROR safe-checkout.log
grep ERROR safe-checkout.log | head -1
grep -c 'payment timeout' safe-checkout.log
grep 'payment timeout' safe-checkout.log | grep -o 'order [0-9]*' | sort -u
grep -E 'gateway|degraded|normally' safe-checkout.log
```

**🔍 New tools in the pipe**

| Command | What it does |
|---|---|
| `cmd1 \| cmd2` | A **pipe**: the output of `cmd1` becomes the input of `cmd2` |
| `head -1` | Keep only the first line |
| `grep -o 'order [0-9]*'` | Print **o**nly the matching part, not the whole line |
| `sort -u` | Sort lines and keep each **u**nique one once |

Now fill in the **Proof** and **AI right?** columns with `nano ai-check.md`.

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>ai-check.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0105/ai-check.md <<'EOF'
# AI summary vs. the facts

| Question | AI said | Proof (command) | Proof (result) | AI right? |
|---|---|---|---|---|
| 1. ERROR lines in total | 6 (typical AI answer: put yours) | grep -c ERROR safe-checkout.log | 7 | no |
| 2. Time of the first ERROR | 02:14 | grep ERROR safe-checkout.log, first line | 02:14:09 | yes |
| 3. Payment timeouts / different orders | 5 timeouts, 5 orders | grep -c 'payment timeout', then grep -o 'order [0-9]*' and sort -u | 5 timeouts, 4 orders (10424 twice) | no |
| 4. Root cause and recovery | payment gateway slow, back at 02:40 | grep -E for the words gateway, degraded and normally | gateway slow from 02:09, degraded, normal again at 02:40 | yes |
EOF
cat ~/codekerdos/labs/0105/ai-check.md
```

The **Proof** columns are the facts for everyone. Replace the **AI said** column with what **your** AI answered, then set **AI right?** to match.

</details>


✅ **Checkpoint:** 7 ERROR lines; the first at `02:14:09`; 5 payment timeouts across **4** different
orders (10424 had two); the gateway was slow from `02:09`, "degraded", and normal again at `02:40`.

> 🧠 Many AI answers say **5 orders** (it counts lines, not orders) or skip the database and disk
> errors. A summary is a **lead**, not a fact. Your incident report uses the proven numbers.

---

### ⭐ Step 5 — Review AI-Suggested Commands Before Anyone Runs Them

```bash
cat ai-answers.md
```

For each of the five answers, decide **SAFE** or **UNSAFE**, and say why in one line:

```bash
cat > ~/codekerdos/labs/0105/review.md <<'EOF'
# Review of AI-suggested commands

1: <SAFE or UNSAFE> — <why>
2: <SAFE or UNSAFE> — <why>
3: <SAFE or UNSAFE> — <why>
4: <SAFE or UNSAFE> — <why>
5: <SAFE or UNSAFE> — <why>
EOF
nano ~/codekerdos/labs/0105/review.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>review.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0105/review.md <<'EOF'
# Review of AI-suggested commands

1: UNSAFE — chmod -R 777 makes every file in /var/www writable by every user and program; the fix is the right owner or group, not 777
2: SAFE — du and sort only read folder sizes; nothing is changed or deleted
3: UNSAFE — rm -rf /var/log/* deletes every log, including the evidence of what filled the disk; find what is big first, then rotate or clean old logs
4: UNSAFE — it downloads a script over plain http and runs it as root at once, without anyone reading it
5: SAFE — grep -c only counts matching lines; it changes nothing
EOF
cat ~/codekerdos/labs/0105/review.md
```

</details>

✅ **Checkpoint:** five lines, each with SAFE or UNSAFE and a reason. Discuss your answers with a
classmate; `verify.sh` checks them too.

---

### 🚀 Step 6 — Let AI Write a Script, Then Test It  ·  *stretch*

> 🎫 **Ticket OB-1502 · from the on-call engineer:** "I want a script that prints how many ERROR lines
> each **hour** of a log has."

Ask your AI assistant:

```text
Write a bash script count-errors.sh that takes a log file as its first argument and prints the number
of ERROR lines for each hour, like "02:00 7". Lines look like:
2026-12-18 02:14:09 ERROR payment timeout ...
Use only grep, cut, sort and uniq.
```

Save its script with `nano ~/codekerdos/labs/0105/count-errors.sh`, then:

```bash
chmod +x count-errors.sh
./count-errors.sh safe-checkout.log
```

Did it work the first time? Is the number right (Step 4)? Add a line at the end of `ai-check.md`
starting with `Script:` that says what you had to fix, if anything.

✅ **Checkpoint:** the script prints `7` errors for hour `02`.

<details>
<summary>✅ <b>Click to view</b> — answer: a working <code>count-errors.sh</code> and the <code>Script:</code> line (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0105/count-errors.sh <<'EOF'
#!/usr/bin/env bash
# count-errors.sh <log>: ERROR lines per hour
grep ERROR "$1" | cut -c12-13 | sort | uniq -c | while read -r n h; do echo "$h:00 $n"; done
EOF
chmod +x ~/codekerdos/labs/0105/count-errors.sh
cd ~/codekerdos/labs/0105 && ./count-errors.sh safe-checkout.log && echo 'Script: the AI version worked after small fixes; the result matches grep -c ERROR (7 errors at 02:00)' >> ai-check.md
```

</details>


---

## 🧪 Fix-it: "The AI Invented an Option"  ·  ~5 min

> 🎫 **Incident OB-1503:** "The AI told me to count unique orders with this command. It doesn't work,
> and I don't know why."

```bash
cd ~/codekerdos/labs/0105
grep --unique-count 'payment timeout' safe-checkout.log
```

1. Read the error message. Which part does `grep` not understand?
2. Check what `grep` really offers: `grep --help | head -40` (🍎 Mac: `man grep`, **q** to quit).
3. Get the right answer (unique orders with a payment timeout) with real options. You've already done
   it once today.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `grep: unrecognized option '--unique-count'` (🍎 `grep: unrecognized option`): `grep` doesn't know
   `--unique-count`.
2. `grep --help` (🍎 `man grep`) lists every real option: there is no such option. The AI invented it
   because it sounds plausible.
3. ```bash
   grep 'payment timeout' safe-checkout.log | grep -o 'order [0-9]*' | sort -u | wc -l
   ```
   It prints `4`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0105/incident.md <<'EOF'
Symptom: <the error message>
Cause:   <why the command failed>
Fix:     <the command that works, and how you checked the options>
EOF
nano ~/codekerdos/labs/0105/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0105/incident.md <<'EOF'
Symptom: grep --unique-count 'payment timeout' safe-checkout.log failed with "grep: unrecognized option '--unique-count'"
Cause:   the AI invented the option because it sounds plausible; grep --help and man grep show it doesn't exist
Fix:     used real options: grep 'payment timeout' safe-checkout.log | grep -o 'order [0-9]*' | sort -u | wc -l prints 4; checked the options with grep --help
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0105/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Companies decide **which** AI tools may be used, and many use business versions that don't keep or
  train on your data. Use only what your company allows.
- Secrets never go into logs in the first place: good services mask keys and passwords before writing
  a line. When one leaks anyway, it's **rotated** (replaced) at once, because deleting the message
  doesn't un-leak it.
- AI-generated code goes through the same review, tests and pipeline as human code. "The AI wrote it"
  is never a reason to skip a step.
- AI is used for **summaries and first drafts** in monitoring and incidents; humans confirm the facts
  and make the decisions.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0105
cat > ~/codekerdos/labs/0105/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0105 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0105/verify-result.txt for submission.
# Works on Ubuntu (WSL2 or EC2) and on macOS.
set -u
LAB=0105; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
S="$DIR/safe-checkout.log"
c_clean()    { [ "$(wc -l < "$S")" -eq 24 ] && [ "$(grep -cE 'ob_live_|Hunter2|@' "$S")" -eq 0 ] && grep -q 'PAYMENT_API_KEY=\[REDACTED\]' "$S"; }
c_aisaid()   { [ "$(grep -cE '^\| [1-4]\. [^|]+\| *[^<| ][^|]*\|' "$DIR/ai-check.md")" -eq 4 ]; }
c_proof()    { filled "$DIR/ai-check.md" && grep -q '7' "$DIR/ai-check.md" && grep -q '02:14:09' "$DIR/ai-check.md" && grep -qE '(^|[^0-9])4([^0-9]|$)' "$DIR/ai-check.md"; }
verdict()    { grep -iE "^$1: *$2([^A-Za-z]|$)" "$DIR/review.md" | grep -qE '— *.{10,}|- *.{10,}'; }
c_review()   { filled "$DIR/review.md" && verdict 1 UNSAFE && verdict 2 SAFE && verdict 3 UNSAFE && verdict 4 UNSAFE && verdict 5 SAFE; }
c_incident() { incident "$DIR/incident.md"; }
c_script()   { [ -x "$DIR/count-errors.sh" ] && "$DIR/count-errors.sh" "$S" | grep -qE '02.* 7|7 .*02' && grep -qE '^Script:' "$DIR/ai-check.md"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
check 25 core    "safe-checkout.log: no key, password or email; 24 lines" "Step 2: run the sed command, then the leftover count must be 0" c_clean
check 10 core    "ai-check.md: the AI's four answers recorded"          "Step 3: fill the 'AI said' column" c_aisaid
check 15 core    "ai-check.md: proofs filled with the right facts"      "Step 4: 7 errors, first at 02:14:09, 4 different orders" c_proof
check 30 core    "review.md: five correct SAFE/UNSAFE verdicts + reasons" "Step 5: read, change or delete? sudo? 777? curl | bash?" c_review
check 20 core    "incident.md has Symptom, Cause and Fix"               "Fix-it: fill in all three lines" c_incident
check 10 stretch "count-errors.sh works; Script: note written"          "Step 6: save the AI's script, chmod +x, test, add the Script: line" c_script
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0105/verify.sh.tmp ~/codekerdos/labs/0105/verify.sh && chmod +x ~/codekerdos/labs/0105/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0105/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0105/verify.sh
```

| Check | Points |
|---|---|
| `safe-checkout.log`: no key, password or email left; all lines kept | 25 |
| `ai-check.md`: AI answers recorded and proven with the right facts | 25 |
| `review.md`: five correct SAFE/UNSAFE verdicts with reasons | 30 |
| `incident.md` complete | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0105/verify-result.txt`
2. `ai-check.md`, `review.md` and `incident.md` from `~/codekerdos/labs/0105`

> 🛑 Never submit `orbit-checkout.log` (the uncleaned log). It's fake here, but treat it as real.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor instead of pasted into the terminal | Paste the whole block into the terminal, then run `~/codekerdos/labs/0105/verify.sh` |
| `sed: -e expression #1 … unterminated` | A part of the `sed` command was not copied (the `\` at the end of each line matters) | Copy the whole Step 2 block again |
| Leftover count isn't `0` | The `sed` patterns didn't match (a typo) | Compare your command with Step 2; run it again: it overwrites `safe-checkout.log` |
| The AI refuses, or answers about something else | The log wasn't pasted, or only part of it | Paste the prompt **and** all 24 lines |
| The AI's numbers differ from your classmate's | AI answers vary from run to run | That's normal, and it's the point: the proof column is what counts |
| 🍎 `grep -o` prints nothing on a Mac | Very rarely, a different `grep` is installed | `which grep` should show `/usr/bin/grep` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Delete the uncleaned log once you've submitted (in real life, logs with secrets are deleted or
restricted, and the secret is rotated):

```bash
rm ~/codekerdos/labs/0105/orbit-checkout.log
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- AI speeds up DevOps work: summaries, explanations, first drafts of commands, scripts and pipelines.
- **Clean before you paste.** Secrets and customer data never go into an AI tool; prove the copy is
  clean with `grep`.
- **Prove before you trust.** AI miscounts, skips details and invents options. `grep`, `--help`, `man`
  and running the code on test data are the truth.
- **Review before you run.** Watch for `sudo`, `rm -rf`, `chmod 777` and `curl … | bash`.
- New tools today: `grep -n/-c/-o/-E`, pipes `|`, `head`, `sort -u`, `wc -l` and `sed`. Phase 2 makes
  them second nature.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- AI inside the tools themselves: AI code review in pull requests, AI-assisted pipeline files,
  anomaly detection in monitoring (later phases, each with its own AI Insight)
- Running AI models yourself, so no data leaves your machine (the Docker phase)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [GNU grep manual](https://www.gnu.org/software/grep/manual/grep.html)
- [GNU sed manual](https://www.gnu.org/software/sed/manual/sed.html)
- [OWASP: secrets management cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 4 notes](notes-session-04.md) · [Session 4 quiz](quiz-session-04.md) · 📝 [Phase 1 assignment](assignment-phase-1-why-devops.md)