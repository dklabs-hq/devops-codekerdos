# 0101 — Release Day at Orbit Bazaar: Traditional IT vs DevOps

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 1 · DevOps Foundations | 1 · What DevOps Is | ⭐ Core 45 min · 🚀 Stretch 10 min | 🟢 Free | Bash on Ubuntu (WSL2 or EC2) or macOS Terminal |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

**Orbit Bazaar** is a fictional online shop, and for the whole bootcamp you work on its tech team.
Today the shop releases new features **four times a year**, and every release night is a disaster.
You'll open your terminal for the first time, run a small **simulator** of a year of Orbit Bazaar
releases, and measure the difference between the old way of working and the DevOps way with the four
numbers real teams use.

### Two ways to run a kitchen

| | Traditional IT | DevOps |
|---|---|---|
| Kitchen | Cooks pass plates through a hatch to waiters they never meet | One team: cooks and waiters see the same orders and fix problems together |
| Who does what | **Dev** writes code, **QA** tests it later, **Ops** runs it. Each hands the work to the next | One shared team owns the change from idea to customers |
| How often | Big batches, every few months | Small changes, often daily |
| Testing | By hand, at the end, on the whole batch | Automatic, on every change |
| When it breaks | Hours of searching through hundreds of changes | Roll back one small change in minutes |

![Traditional IT: Dev, QA and Ops separated by walls, handing over a big batch every 90 days. DevOps: one team around a loop of small, automatically tested changes shipped every day](images/0101-traditional-vs-devops.svg)

### The four numbers (DORA metrics)

Google's DORA research team found that four numbers separate great delivery teams from struggling ones:

| Metric | Question it answers | Good teams |
|---|---|---|
| **Deployment frequency** | How often do we release? | Many times a day or week |
| **Lead time for changes** | How long from "code finished" to "customers have it"? | Less than a day |
| **Change failure rate** | What share of releases break something? | Low |
| **Time to restore** | When a release breaks, how fast do we recover? | Less than an hour |

The first two measure **speed**; the last two measure **stability**. DevOps is about getting **both**.

### Your scenario

> 🎫 **Ticket OB-1101 · from the CTO:** "Our last release night took 20 hours and the shop was down
> for half of it. Before we change anything, I want **numbers**: compare one year of our current
> release process with a DevOps way of working, using the four DORA metrics."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Open a terminal and run your first commands: `whoami`, `pwd`, `ls`, `mkdir`, `cd`, `cat`
- Create a file from a **Click to view** block and run a script with `./`
- Explain the difference between traditional IT delivery and DevOps
- Measure delivery with the four **DORA metrics** and explain what each one tells you
- Explain why **small, frequent** releases fail less often and recover faster than big ones

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| A terminal | **Windows:** Ubuntu in WSL2 (from the pre-class setup) · **Mac:** the **Terminal** app · **Anyone:** your EC2 Ubuntu 24.04 instance over SSH |
| The orientation session | You know how a lab works: steps, checkpoints, `verify.sh` |

> 🍎 **On a Mac?** Everything in this lab works in the macOS **Terminal** app. Where a command or its
> output differs, you'll see a 🍎 note like this one.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Open Your Terminal and Say Hello

Open your terminal:

| Your machine | How |
|---|---|
| Windows | Start menu → **Ubuntu** |
| Mac | **Cmd + Space**, type **Terminal**, press Enter |
| EC2 | `ssh` to your Ubuntu instance, as in the setup |

Type each command and press **Enter**:

```bash
whoami
pwd
uname -s
echo "Hello, Orbit Bazaar"
```

**🔍 What the commands do**

| Command | What it does |
|---|---|
| `whoami` | Prints the user you are logged in as |
| `pwd` | **P**rint **w**orking **d**irectory: the folder you are in now |
| `uname -s` | The name of the operating system's kernel |
| `echo "…"` | Prints the text back to you |

✅ **Checkpoint:**

| Command | Expected |
|---|---|
| `whoami` | Your username, e.g. `priya` (on EC2: `ubuntu`) |
| `pwd` | Your **home folder**: `/home/<you>` on Ubuntu, `/Users/<you>` on a Mac |
| `uname -s` | `Linux` on Ubuntu, `Darwin` on a Mac |

> 💡 The text before the cursor (for example `priya@laptop:~$`) is the **prompt**. `~` is short for
> your home folder. You type after the `$` (on a Mac the prompt ends with `%`).

---

### ⭐ Step 1 — Make Your Lab Folder

Every lab in this bootcamp keeps its files in its own folder under `~/codekerdos/labs`.

```bash
mkdir -p ~/codekerdos/labs/0101
cd ~/codekerdos/labs/0101
pwd
ls
```

**🔍 What the commands do**

| Command | What it does |
|---|---|
| `mkdir -p ~/codekerdos/labs/0101` | **M**a**k**e **dir**ectory. `-p` also creates the folders above it if they're missing, and doesn't complain if it already exists |
| `cd ~/codekerdos/labs/0101` | **C**hange **d**irectory: move into the folder |
| `pwd` | Confirms where you are now |
| `ls` | **L**i**s**t the files in this folder |

✅ **Checkpoint:** `pwd` ends with `/codekerdos/labs/0101`, and `ls` prints nothing because the folder
is empty.

---

### ⭐ Step 2 — Create the Release Simulator

The block below creates a script, `release-sim.sh`, that simulates **one year** of Orbit Bazaar
releases. Open it, copy **the whole block**, and paste it into your terminal.

<details>
<summary>👉 <b>Click to view</b> — create the simulator <code>release-sim.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0101
cat > ~/codekerdos/labs/0101/release-sim.sh.tmp <<'SCRIPT_SH'
#!/usr/bin/env bash
# release-sim.sh — Orbit Bazaar release simulator: one year of releases, two ways of working.
# Usage: ./release-sim.sh traditional|devops [release-every-N-days]
set -u
MODE="${1:-}"
case "$MODE" in
  traditional) EVERY="${2:-90}"; WAIT_DAYS=18; CATCH=60; FIX_BASE=20
               HOW="manual hand-offs (Dev → QA → Ops) and manual testing of the whole batch" ;;
  devops)      EVERY="${2:-1}";  WAIT_DAYS=0;  CATCH=90; FIX_BASE=2
               HOW="one shared team, automated tests on every change, one-click rollback" ;;
  *) echo "Usage: $0 traditional|devops [release-every-N-days]" >&2; exit 2 ;;
esac
case "$EVERY" in ''|*[!0-9]*) echo "release-every-N-days must be a whole number, e.g. 30" >&2; exit 2 ;; esac
if [ "$EVERY" -lt 1 ] || [ "$EVERY" -gt 360 ]; then echo "Pick a number from 1 to 360" >&2; exit 2; fi

DAYS=360; PER_DAY=2                       # the team finishes 2 changes a day, every day
SEED=12                             # fixed seed: everyone gets the same year
rnd() { SEED=$(( (SEED * 1103515245 + 12345) % 2147483648 )); R=$(( SEED / 65536 % 1000 )); }

RELEASES=$(( DAYS / EVERY )); FAILED=0; FIX_TOTAL=0; SHOWN=0
if [ "$EVERY" -eq 1 ]; then GAP="every day"; else GAP="every $EVERY days"; fi
echo "Orbit Bazaar · one year of releases · mode: $MODE · a release $GAP"
echo "How this team works: $HOW"
echo
printf '%-8s %-5s %-8s %-15s %-17s %s\n' Release Day Changes "Caught in test" "Reached customers" Result
r=1
while [ "$r" -le "$RELEASES" ]; do
  CHANGES=$(( EVERY * PER_DAY )); BUGS=0; CAUGHT=0; ESCAPED=0; c=1
  while [ "$c" -le "$CHANGES" ]; do
    rnd; if [ "$R" -lt 20 ]; then                       # 2% of changes carry a bug
      BUGS=$((BUGS + 1)); rnd
      if [ $(( R % 100 )) -lt "$CATCH" ]; then CAUGHT=$((CAUGHT + 1)); else ESCAPED=$((ESCAPED + 1)); fi
    fi
    c=$((c + 1))
  done
  if [ "$ESCAPED" -gt 0 ]; then
    FAILED=$((FAILED + 1)); FIX=$(( FIX_BASE + CHANGES )); FIX_TOTAL=$((FIX_TOTAL + FIX))
    RESULT="💥 FAILED · $((FIX / 10)).$((FIX % 10)) h to restore"
  else RESULT="✅ OK"; fi
  if [ "$RELEASES" -le 24 ] || [ "$ESCAPED" -gt 0 ]; then
    printf '%-8s %-5s %-8s %-15s %-17s %s\n' "$r" $((r * EVERY)) "$CHANGES" "$CAUGHT" "$ESCAPED" "$RESULT"
    SHOWN=$((SHOWN + 1))
  fi
  r=$((r + 1))
done
[ "$SHOWN" -lt "$RELEASES" ] && echo "… the other $((RELEASES - SHOWN)) releases went out without trouble (not shown)"

echo
echo "DORA metrics for the year"
echo "Deployment frequency : $RELEASES releases a year (one $GAP)"
if [ "$WAIT_DAYS" -eq 0 ] && [ "$EVERY" -le 1 ]; then
  echo "Lead time for changes: less than 1 day"
else
  echo "Lead time for changes: $(( EVERY / 2 + WAIT_DAYS )) days on average"
fi
PCT=$(( FAILED * 1000 / RELEASES )); echo "Change failure rate  : $((PCT / 10)).$((PCT % 10))% ($FAILED of $RELEASES releases failed)"
if [ "$FAILED" -gt 0 ]; then
  AVG=$(( FIX_TOTAL / FAILED )); echo "Time to restore      : $((AVG / 10)).$((AVG % 10)) hours on average"
else
  echo "Time to restore      : no failures this year"
fi
SCRIPT_SH
mv ~/codekerdos/labs/0101/release-sim.sh.tmp ~/codekerdos/labs/0101/release-sim.sh && chmod +x ~/codekerdos/labs/0101/release-sim.sh
echo "✔ release-sim.sh created in ~/codekerdos/labs/0101"
```

</details>

Check that it's there:

```bash
ls -l ~/codekerdos/labs/0101
```

**🔍 What happened:** the block used `cat > file <<'…'` to write everything up to the end marker into
a file, then `chmod +x` to make it **executable** (allowed to run as a program). You'll learn both in
Phase 2; for now, the important rule is: **paste Click to view blocks into the terminal, never into an
editor.**

✅ **Checkpoint:** `✔ release-sim.sh created`, and `ls -l` shows a line starting with `-rwx` that ends
with `release-sim.sh`.

---

### ⭐ Step 3 — Simulate the Traditional Way

```bash
cd ~/codekerdos/labs/0101
./release-sim.sh traditional
```

Read the output from top to bottom, then save it to a file:

```bash
./release-sim.sh traditional > traditional.txt
cat traditional.txt
```

**🔍 What the simulator models:** the team finishes **2 changes a day**, and **2%** of changes carry a
bug. In the traditional process, the changes wait for the next quarterly release, then pass through
**18 days** of hand-offs and manual testing, which catches only **60%** of bugs in such a big batch. If
any bug reaches customers, the release fails, and finding the guilty change among 180 takes long.

| Part of the command | Meaning |
|---|---|
| `./release-sim.sh` | Run the script **in this folder** (`./` means "here") |
| `traditional` | An **argument**: tells the script which way of working to simulate |
| `> traditional.txt` | Send the output into a file instead of the screen (**redirection**) |

✅ **Checkpoint:** the last four lines are the DORA metrics:

```text
Deployment frequency : 4 releases a year (one every 90 days)
Lead time for changes: 63 days on average
Change failure rate  : 75.0% (3 of 4 releases failed)
Time to restore      : 20.0 hours on average
```

> 💡 Everyone gets **the same year**, because the simulator uses a fixed random seed. Your numbers
> match your classmates'.

---

### ⭐ Step 4 — Simulate the DevOps Way

```bash
./release-sim.sh devops > devops.txt
cat devops.txt
```

**🔍 What changed in the model:** the same team, the same 2 changes a day, the same 2% of bugs. Only
the **way of working** differs: changes go out **every day**, automated tests run on **every change**
and catch **90%** of bugs, there are no hand-off queues, and a bad release is rolled back with one
click.

✅ **Checkpoint:**

```text
Deployment frequency : 360 releases a year (one every day)
Lead time for changes: less than 1 day
Change failure rate  : 0.5% (2 of 360 releases failed)
Time to restore      : 0.4 hours on average
```

> 🧠 **The surprise:** the DevOps team released **90 times more often** and still failed **less**.
> Small changes are easy to test, and when one breaks, there's only one small change to undo.

---

### ⭐ Step 5 — Report to the CTO

Create the report with blanks to fill in:

```bash
cat > ~/codekerdos/labs/0101/dora.md <<'EOF'
# Orbit Bazaar — one year, two ways of working

| DORA metric | Traditional | DevOps |
|---|---|---|
| Deployment frequency | <releases a year> | <releases a year> |
| Lead time for changes | <days> | <days> |
| Change failure rate | <%> | <%> |
| Time to restore | <hours> | <hours> |

1. Which metrics measure speed, and which measure stability? <answer>
2. Why did the DevOps team fail less often, even though it released 90 times more? <answer>
3. One thing Orbit Bazaar should change first, and why: <answer>
EOF
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>dora.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0101/dora.md <<'EOF'
# Orbit Bazaar — one year, two ways of working

| DORA metric | Traditional | DevOps |
|---|---|---|
| Deployment frequency | 4 releases a year | 360 releases a year |
| Lead time for changes | 63 days | less than 1 day |
| Change failure rate | 75.0% | 0.5% |
| Time to restore | 20.0 hours | 0.4 hours |

1. Which metrics measure speed, and which measure stability? Speed: deployment frequency and lead time. Stability: change failure rate and time to restore.
2. Why did the DevOps team fail less often, even though it released 90 times more? Each release had only 2 changes and automated tests on every change caught 90% of bugs, so few bugs escaped, and a failure meant undoing one small change.
3. One thing Orbit Bazaar should change first, and why: automate the tests on every change, because manual testing of big batches misses 40% of bugs, and automated tests are what make small, frequent releases safe.
EOF
grep -cE '^[123]\. ' ~/codekerdos/labs/0101/dora.md
```

The last command must print `3`. Doing Step 6 too? Its answer adds line 4.

</details>

Open it in an editor and replace every `<…>` with your numbers and answers:

```bash
nano ~/codekerdos/labs/0101/dora.md
```

> ⌨️ **nano in 20 seconds:** move with the arrow keys and type to edit. **Ctrl+O** then **Enter**
> saves; **Ctrl+X** exits. (If you use VS Code, `code ~/codekerdos/labs/0101/dora.md` works too.)

✅ **Checkpoint:** `cat ~/codekerdos/labs/0101/dora.md` shows your numbers (`75.0%`, `0.5%`, …) and
three answers, with no `<` `>` left.

---

### 🚀 Step 6 — What If We Just Released Monthly?  ·  *stretch*

> 🎫 **Ticket OB-1102 · from the release manager:** "DevOps sounds like a big change. Can't we keep
> our process and simply release **every 30 days**?"

The second argument sets how many days pass between releases:

```bash
./release-sim.sh traditional 30 > monthly.txt
tail -4 monthly.txt
```

Compare `monthly.txt` with `traditional.txt`. Add a fourth line to `dora.md` (with `nano`) that starts
with `4.` and answers: *Which metrics improved, which barely moved, and why does releasing more often
not fix everything on its own?*

<details>
<summary>✅ <b>Click to view</b> — answer: Step 6 and line 4 of <code>dora.md</code></summary>

Releasing monthly improves lead time (63 → 33 days) and the failure rate (75% → 25%), but 18 days of
hand-offs are still in every release, so lead time can never drop below 18 days, and manual testing still
misses 40% of bugs. Add line 4:

```bash
echo "4. Lead time (63 to 33 days) and failure rate (75% to 25%) improved, but time to restore barely moved; the 18 days of hand-offs and manual testing stay in every release, so only removing the waiting and automating tests fixes it." >> ~/codekerdos/labs/0101/dora.md
```

</details>

✅ **Checkpoint:** `Change failure rate  : 25.0% (3 of 12 releases failed)` and `Lead time for
changes: 33 days on average`.

---

## 🧪 Fix-it: "Command Not Found" and "Permission Denied"  ·  ~5 min

> 🎫 **Incident OB-1103:** "A teammate copied the simulator to try their own ideas. First they got
> `command not found`, then `Permission denied`. They say the script is broken."

Create the problem:

```bash
cd ~/codekerdos/labs/0101
cat release-sim.sh > my-sim.sh
my-sim.sh devops
./my-sim.sh devops
ls -l release-sim.sh my-sim.sh
```

1. Why does `my-sim.sh devops` (without `./`) say `command not found`?
2. Compare the first column of `ls -l` for the two files. What is different?
3. Make `./my-sim.sh devops` work.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. Without a `/` in the name, the shell looks for the command only in the folders listed in `PATH`
   (system folders), never in the current folder. Fix: type `./my-sim.sh`.
2. `release-sim.sh` starts with `-rwx`; `my-sim.sh` with `-rw-`. `cat … > my-sim.sh` created a **new**
   file, and new files are not executable.
3. ```bash
   chmod +x my-sim.sh
   ./my-sim.sh devops
   ```

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0101/incident.md <<'EOF'
Symptom: <the two error messages>
Cause:   <why each one happened>
Fix:     <the commands you ran, and how you proved it works>
EOF
nano ~/codekerdos/labs/0101/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0101/incident.md <<'EOF'
Symptom: "my-sim.sh devops" said "command not found", and "./my-sim.sh devops" said "Permission denied"
Cause:   the shell only looks in the PATH folders for a name without a slash, so the current folder needs ./; and cat created a new file without the execute permission (-rw- instead of -rwx)
Fix:     ran chmod +x my-sim.sh, then ./my-sim.sh devops printed the DORA metrics; ls -l now shows -rwx
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0101/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Real teams measure the four DORA metrics continuously from their tools (Git, the CI/CD pipeline,
  monitoring), not once in a simulator. You'll see where each number comes from as the bootcamp adds
  Git (commits), Jenkins (deployments) and monitoring (failures and recovery).
- Nobody jumps from quarterly releases to daily ones overnight. Teams first automate tests, then the
  deployment, then shrink the batch size step by step.
- DevOps is a **culture** first: shared ownership, blameless reviews of incidents, and automating the
  boring and risky work. Tools support the culture; they don't create it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0101
cat > ~/codekerdos/labs/0101/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0101 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0101/verify-result.txt for submission.
# Works on Ubuntu (WSL2 or EC2) and on macOS.
set -u
LAB=0101; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
c_sim()      { [ -x "$DIR/release-sim.sh" ] && "$DIR/release-sim.sh" traditional | grep -q 'Change failure rate  : 75.0%'; }
c_trad()     { grep -q 'mode: traditional · a release every 90 days' "$DIR/traditional.txt" && grep -q 'Lead time for changes: 63 days' "$DIR/traditional.txt"; }
c_dev()      { grep -q 'mode: devops · a release every day' "$DIR/devops.txt" && grep -q 'Change failure rate  : 0.5%' "$DIR/devops.txt"; }
c_numbers()  { grep -q '75' "$DIR/dora.md" && grep -q '0\.5' "$DIR/dora.md" && grep -q '63' "$DIR/dora.md" && grep -q '20' "$DIR/dora.md"; }
c_answers()  { filled "$DIR/dora.md" && [ "$(grep -cE '^[123]\. .*[?:] *[^ ].{8,}' "$DIR/dora.md")" -ge 3 ]; }
c_incident() { incident "$DIR/incident.md"; }
c_monthly()  { grep -q 'every 30 days' "$DIR/monthly.txt" && grep -qE '^4\. .{20,}' "$DIR/dora.md"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
check 20 core    "release-sim.sh exists, is executable and runs"       "Step 2: paste the whole Click to view block into the terminal" c_sim
check 15 core    "traditional.txt saved"                               "Step 3: ./release-sim.sh traditional > traditional.txt" c_trad
check 15 core    "devops.txt saved"                                    "Step 4: ./release-sim.sh devops > devops.txt" c_dev
check 15 core    "dora.md has the numbers from both runs"              "Step 5: fill the table with the DORA numbers (63, 75.0%, 0.5%, 20.0 …)" c_numbers
check 15 core    "dora.md answers 1–3 written, no <blanks> left"       "Step 5: replace every <…> with your own words (nano dora.md)" c_answers
check 20 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 10 stretch "monthly.txt saved and answer 4 written"              "Step 6: ./release-sim.sh traditional 30 > monthly.txt, then add line 4. to dora.md" c_monthly
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0101/verify.sh.tmp ~/codekerdos/labs/0101/verify.sh && chmod +x ~/codekerdos/labs/0101/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0101/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0101/verify.sh
```

| Check | Points |
|---|---|
| Simulator created and executable | 20 |
| `traditional.txt` and `devops.txt` saved | 30 |
| `dora.md`: the numbers, and three answers with no blanks left | 30 |
| `incident.md` complete | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0101/verify-result.txt`
2. `~/codekerdos/labs/0101/dora.md`
3. `~/codekerdos/labs/0101/incident.md`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor instead of pasted into the terminal | Paste the whole block into the terminal. It prints `✔ verify.sh created`; then run `~/codekerdos/labs/0101/verify.sh` |
| The terminal shows `>` and waits after pasting | Only part of a block was pasted, so the shell is still waiting for the end marker | Press **Ctrl+C**, then copy the **whole** block again |
| `No such file or directory` when running `./release-sim.sh` | You're in another folder | `cd ~/codekerdos/labs/0101`, then try again |
| `bad interpreter: /bin/bash^M` | The script was saved with Windows line endings (copied through Notepad) | Paste the block straight into the terminal, not through a Windows editor |
| Different numbers from your classmates | The script was changed, or you passed a second argument | Recreate it from Step 2; run with one argument only |
| 🍎 `zsh: permission denied: ./release-sim.sh` | Same as Linux: the execute permission is missing | `chmod +x release-sim.sh` |
| nano shows `^G Help ^O Write Out …` and you're lost | That's nano's help bar; `^` means **Ctrl** | **Ctrl+O**, **Enter** to save, **Ctrl+X** to exit |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Nothing to clean up: the files are small, and your report is part of your submission. Remove only the
Fix-it copy:

```bash
rm ~/codekerdos/labs/0101/my-sim.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- **DevOps** is a way of working where one team owns a change from idea to customers, with small
  batches, automation and fast feedback. It's culture first, tools second.
- **Traditional IT** splits Dev, QA and Ops into separate teams with hand-offs; work waits in queues and
  goes out in big, risky batches.
- The **DORA metrics** measure delivery: deployment frequency and lead time (**speed**), change failure
  rate and time to restore (**stability**). Good teams are fast **and** stable.
- **Small batches** fail less and recover faster. Releasing more often helps, but only removing waits
  and automating tests gets you all the way.
- Terminal basics: `pwd`, `ls`, `mkdir -p`, `cd`, `cat`, `./script`, `>` to save output, and `nano` to
  edit.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- How the four metrics are collected automatically from Git, pipelines and monitoring (Phases 4, 5 and 8)
- The other two DevOps ideas, **CALMS** (Culture, Automation, Lean, Measurement, Sharing) and the
  **Three Ways** (flow, feedback, continuous learning): see the Session 1 notes

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [DORA: the four key metrics](https://dora.dev/guides/dora-metrics-four-keys/)
- [AWS: What is DevOps?](https://aws.amazon.com/devops/what-is-devops/)
- [GNU nano: getting started](https://www.nano-editor.org/dist/latest/cheatsheet.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 1 notes](notes-session-01.md) · [Session 1 quiz](quiz-session-01.md)