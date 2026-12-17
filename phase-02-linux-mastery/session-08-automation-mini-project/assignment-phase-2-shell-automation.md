# Assignment Phase 2 — Two Shell Automation Tasks

| Phase | Covers | Effort | Cost | Tools |
|---|---|---|---|---|
| 2 · Linux Mastery | Sessions 5–8 · Labs 0201–0209 | 3–4 hours, take-home | 🟢 Free | Bash, `find`, `ls`, `awk`, `sort`, `uniq`, cron on Ubuntu or macOS |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Two real automation jobs Orbit Bazaar's platform team needs, written by you from a specification,
the way you'll get tasks at work. No step-by-step instructions this time: the requirements, the test
data and an automatic checker.

| Task | What you prove | Points |
|---|---|---|
| **A** — `cleanup-releases.sh` | You can write a **safe destructive** script: dry run, protection of what's live, logging, exit codes | 33 auto |
| **B** — `access-report.sh` | You can turn a log into a **report** and an **alert**, and schedule it | 37 auto |
| Code quality, safety and README | Your scripts are readable, robust and documented | 30 (trainer) |

### Your scenario

> 🎫 **Ticket OB-3001 · from the platform lead:** "Two things before we move to AWS. First, every
> server keeps every release forever (lab 0201's layout), and disks fill up: we need a clean-up that
> keeps the newest few **and never touches the live one**. Second, I want a report of yesterday's web
> traffic every night, and an alert when too many requests failed."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

**Everything here is new work; no lab folder is needed.** The block creates your workspace,
`~/codekerdos/labs/assignment-p2`, and the **test data** in `fixtures/`. It's safe to run again.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/assignment-p2
cat > ~/codekerdos/labs/assignment-p2/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Assignment Phase 2 — Start here. Creates the test data (fixtures) for both tasks.
# Safe to run again: it recreates fixtures/ only; your scripts are never touched.
set -euo pipefail
W="$HOME/codekerdos/labs/assignment-p2"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
rm -rf fixtures && mkdir -p fixtures/server/releases fixtures/server/shared

# Task A: eight releases, created one day apart (1.0.1 oldest … 1.0.8 newest); current was rolled back to 1.0.3
ago() { date -d "-$1 days" +%Y%m%d%H%M 2>/dev/null || date -v-"$1"d +%Y%m%d%H%M; }
for n in 1 2 3 4 5 6 7 8; do
  mkdir -p "fixtures/server/releases/1.0.$n"
  echo "1.0.$n" > "fixtures/server/releases/1.0.$n/VERSION"
  touch -t "$(ago $((9 - n)))" "fixtures/server/releases/1.0.$n"
done
ln -s releases/1.0.3 fixtures/server/current
ok "fixtures/server: releases 1.0.1 … 1.0.8, current -> releases/1.0.3 (rolled back)"

# Task B: two access logs in the lab 0204 format
gen() {   # gen <file> <lines> <error-every-n>
  local f=$1 lines=$2 every=$3 i=0 SEED=7 R ip p st b rt
  local IPS=(203.0.113.10 203.0.113.11 203.0.113.12 198.51.100.4 198.51.100.9 198.51.100.23 192.0.2.66)
  local PATHS=(/ /cart /checkout /search /product/7 /product/42 /static/app.js)
  : > "$f"
  while [ "$i" -lt "$lines" ]; do
    SEED=$(( (SEED * 1103515245 + 12345) % 2147483648 )); R=$(( SEED / 65536 ))
    ip=${IPS[$((R % 7))]}; p=${PATHS[$((R / 7 % 7))]}; st=200; b=$((R % 9000 + 200)); rt="0.$((R % 900 + 100))"
    if [ $((i % every)) -eq 0 ]; then st=500; p=/checkout; rt="4.$((R % 900 + 100))"; fi
    printf '%s - - [20/Dec/2026:%02d:%02d:%02d +0530] "GET %s HTTP/1.1" %s %s %s\n' "$ip" $((i * 24 / lines)) $((i % 60)) $((i * 7 % 60)) "$p" "$st" "$b" "$rt" >> "$f"
    i=$((i + 1))
  done
}
gen fixtures/access-ok.log 500 40
gen fixtures/access-bad.log 400 8
ok "fixtures/access-ok.log (about 2.5% server errors) and fixtures/access-bad.log (about 12.5%)"
echo "READY — your workspace is $W"
START_SH
mv ~/codekerdos/labs/assignment-p2/start-lab.sh.tmp ~/codekerdos/labs/assignment-p2/start-lab.sh && chmod +x ~/codekerdos/labs/assignment-p2/start-lab.sh && ~/codekerdos/labs/assignment-p2/start-lab.sh
```

</details>

```bash
cd ~/codekerdos/labs/assignment-p2
ls -lt fixtures/server/releases
ls -l fixtures/server/current
head -3 fixtures/access-ok.log
```

✅ You see eight releases (1.0.8 newest), `current -> releases/1.0.3` (the team rolled back), and log lines
in the lab 0204 format.

> 💡 Always test destructive scripts on a **copy**: `cp -RP fixtures/server /tmp/server-copy`, then
> point your script at the copy. `start-lab.sh` recreates the fixtures if you break them.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Task A — `cleanup-releases.sh`

### Requirements

| # | Requirement |
|---|---|
| A1 | `cleanup-releases.sh [-n] <server-dir> [keep]` · `keep` defaults to **3** |
| A2 | In `<server-dir>/releases/`, keep the **newest** `keep` releases by modification time (`ls -1t`) and delete the rest |
| A3 | `-n` = **dry run**: print `would delete releases/<version>` for each, and delete nothing |
| A4 | **Never** delete the release that `<server-dir>/current` points to, even if it's old. If `current` is a broken link, stop with an error |
| A5 | Exit `0` OK · `1` error (no `releases/` folder, broken `current`) · `2` usage (wrong arguments, `keep` not a positive whole number) |
| A6 | Strict mode, at least two functions, and every deletion logged as `deleted releases/<version>` with a timestamp to `cleanup.log` next to the script |

### Expected behaviour on the fixtures

| Command | Releases left afterwards |
|---|---|
| `./cleanup-releases.sh -n fixtures/server` | All eight (4 `would delete` lines: 1.0.5, 1.0.4, 1.0.2, 1.0.1) |
| `./cleanup-releases.sh fixtures/server` | 1.0.8, 1.0.7, 1.0.6 **and 1.0.3** (current) |
| `./cleanup-releases.sh fixtures/server 1` | 1.0.8 and 1.0.3 |

<details>
<summary>💡 <b>Click to view</b> — hints, if you're stuck for more than 15 minutes</summary>

- `readlink fixtures/server/current` gives `releases/1.0.3`; `basename` of that is `1.0.3`. `[ -L link ]`
  is true for a link; `[ -e link ]` is false when its target is missing (lab 0201's Fix-it).
- `for r in $(ls -1t "$dir/releases"); do n=$((n + 1)); …; done` walks the releases newest first; skip
  when `n <= keep` or when `r` is the current one. (Release names have no spaces, so this `for` is safe
  here.)
- `case "$keep" in ''|*[!0-9]*|0) usage ;; esac` rejects empty, non-numbers and 0.
- Copy `log()`, `die()` and `usage()` from lab 0208's `archive-logs.sh`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Task B — `access-report.sh`

### Requirements

| # | Requirement |
|---|---|
| B1 | `access-report.sh <access-log> [max-error-percent]` · the limit defaults to **5** |
| B2 | Writes `reports/report-YYYY-MM-DD.txt` (today's date) next to the script, containing these lines **exactly** as labelled: `Total requests: <n>` · `Server errors (5xx): <n> (<x.x>%)` · `Top 5 paths:` (then `uniq -c` lines) · `Top 5 IPs:` (then `uniq -c` lines) · `Slowest 5 requests:` (then the 5 full log lines) |
| B3 | Exit `1` (and print an `ALERT` line to stderr) when the 5xx percentage is **above** the limit; otherwise `0` |
| B4 | Exit `2` on wrong arguments or a missing log file |
| B5 | Scheduled in your crontab every day at **23:55**, with full paths: `55 23 * * * /full/path/access-report.sh /full/path/to/a/log >> /full/path/report-cron.log 2>&1` (use `fixtures/access-ok.log` as the log) |
| B6 | Strict mode; comments explaining each section |

### Expected behaviour on the fixtures

| Command | Report says | Exit |
|---|---|---|
| `./access-report.sh fixtures/access-ok.log` | `Server errors (5xx): 13 (2.6%)` | `0` |
| `./access-report.sh fixtures/access-bad.log` | `Server errors (5xx): 50 (12.5%)` | `1` |
| `./access-report.sh fixtures/access-bad.log 15` | the same | `0` |

<details>
<summary>💡 <b>Click to view</b> — hints, if you're stuck for more than 15 minutes</summary>

- Every pipeline you need is in lab 0204: `awk '$9 >= 500'`, `sort | uniq -c | sort -rn | head -5`,
  `sort -k11 -rn | head -5`.
- Percent with one decimal: `awk -v e="$errors" -v t="$total" 'BEGIN { printf "%.1f", e * 100 / t }'`.
- Bash can't compare `12.5 > 5` (lab 0209's Fix-it). Let awk decide:
  `if awk -v p="$pct" -v m="$max" 'BEGIN { exit !(p > m) }'; then …`.
- Group the report's commands in `{ …; } > "$out"` to write them all to one file.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📝 README.md

Write `~/codekerdos/labs/assignment-p2/README.md` with one `##` section per script: what it does, how to run
it (with an example), its exit codes, and one safety note. A teammate should be able to use your scripts
from the README alone.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Check Your Work

<details>
<summary>👉 <b>Click to view</b> — create <code>check.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/assignment-p2
cat > ~/codekerdos/labs/assignment-p2/check.sh.tmp <<'CHECK_SH'
#!/usr/bin/env bash
# Assignment Phase 2 — automatic checks. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/assignment-p2/assignment-result.txt for submission.
# Works on Ubuntu (WSL2 or EC2) and on macOS.
set -u
LAB=assignment-p2; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
A="$DIR/cleanup-releases.sh"; B="$DIR/access-report.sh"; FX="$DIR/fixtures"
T=$(mktemp -d); trap 'rm -rf "$T"' EXIT
fresh() { rm -rf "$T/server" && cp -RP "$FX/server" "$T/server"; }
left()  { ls "$T/server/releases" | sort | tr '\n' ' '; }
CT=$(crontab -l 2>/dev/null || true)
[ -d "$FX/server/releases" ] || { line "❌ fixtures/ missing: run the Start here block first"; exit 1; }
# --- Task A ---
c_a_shape()  { [ -x "$A" ] && bash -n "$A" && grep -q '^set -euo pipefail' "$A" && [ "$(grep -cE '^[a-z_]+\(\) *\{' "$A")" -ge 2 ]; }
c_a_dry()    { fresh; O=$("$A" -n "$T/server" 2>&1); [ $? -eq 0 ] && [ "$(left)" = "1.0.1 1.0.2 1.0.3 1.0.4 1.0.5 1.0.6 1.0.7 1.0.8 " ] && [ "$(printf '%s\n' "$O" | grep -c 'would delete')" -eq 4 ]; }
c_a_keep3()  { fresh; "$A" "$T/server" >/dev/null 2>&1 && [ "$(left)" = "1.0.3 1.0.6 1.0.7 1.0.8 " ] && [ "$(cat "$T/server/current/VERSION")" = 1.0.3 ]; }
c_a_keep1()  { fresh; "$A" "$T/server" 1 >/dev/null 2>&1 && [ "$(left)" = "1.0.3 1.0.8 " ]; }
c_a_errors() { "$A" >/dev/null 2>&1; [ $? -eq 2 ] || return 1; "$A" "$T/no-such-dir" >/dev/null 2>&1; [ $? -eq 1 ] || return 1; fresh; "$A" "$T/server" x >/dev/null 2>&1; [ $? -eq 2 ]; }
c_a_log()    { grep -q 'deleted releases/' "$DIR/cleanup.log"; }
# --- Task B ---
expect() {   # expect <log>: the values a correct report must contain
  TOT=$(wc -l < "$1" | tr -d ' '); ERR=$(awk '$9 >= 500' "$1" | wc -l | tr -d ' ')
  PCT=$(awk -v e="$ERR" -v t="$TOT" 'BEGIN { printf "%.1f", e * 100 / t }')
  TOPP=$(awk '{print $7}' "$1" | sort | uniq -c | sort -rn | head -1 | awk '{print $2}')
  TOPI=$(awk '{print $1}' "$1" | sort | uniq -c | sort -rn | head -1 | awk '{print $2}')
  SLOW=$(sort -k11 -rn "$1" | head -1 | awk '{print $11}')
}
report() { ls -t "$DIR"/reports/report-*.txt 2>/dev/null | head -1; }
c_b_shape()  { [ -x "$B" ] && bash -n "$B" && grep -q '^set -euo pipefail' "$B"; }
c_b_ok()     { "$B" "$FX/access-ok.log" >/dev/null 2>&1; [ $? -eq 0 ] || return 1; expect "$FX/access-ok.log"; R=$(report); [ -n "$R" ] && [ "$(basename "$R")" = "report-$(date +%Y-%m-%d).txt" ] \
               && grep -q "^Total requests: $TOT$" "$R" && grep -q "^Server errors (5xx): $ERR ($PCT%)$" "$R"; }
c_b_tops()   { expect "$FX/access-ok.log"; R=$(report); grep -q '^Top 5 paths:' "$R" && grep -qE "^ *[0-9]+ $TOPP$" "$R" && grep -q '^Top 5 IPs:' "$R" && grep -qE "^ *[0-9]+ $TOPI$" "$R" && grep -q '^Slowest 5 requests:' "$R" && grep -q " $SLOW$" "$R"; }
c_b_bad()    { "$B" "$FX/access-bad.log" >/dev/null 2>&1; [ $? -eq 1 ] || return 1; "$B" "$FX/access-bad.log" 15 >/dev/null 2>&1; [ $? -eq 0 ]; }
c_b_usage()  { "$B" >/dev/null 2>&1; [ $? -eq 2 ] || return 1; "$B" "$T/missing.log" >/dev/null 2>&1; [ $? -eq 2 ]; }
c_b_cron()   { printf '%s\n' "$CT" | grep -v '^#' | grep -qE '^55 23 \* \* \*[[:space:]]+[^[:space:]]+/codekerdos/labs/assignment-p2/access-report\.sh[[:space:]]+/'; }
c_readme()   { [ "$(grep -cE '^## ' "$DIR/README.md" 2>/dev/null)" -ge 2 ] && grep -q 'cleanup-releases.sh' "$DIR/README.md" && grep -q 'access-report.sh' "$DIR/README.md"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Assignment Phase ${LAB#assignment-p} · check.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "A: strict mode, syntax OK, functions"              "Task A requirements A1, A6" c_a_shape
check 7  core    "A: -n lists 4 releases and deletes nothing"        "A3: dry run prints 'would delete releases/<v>'" c_a_dry
check 10 core    "A: keep 3 → 1.0.6–1.0.8 and current 1.0.3 remain"  "A2, A4: newest first (ls -t), never the current release" c_a_keep3
check 4  core    "A: keep 1 → 1.0.8 and current remain"              "A2: the second argument is how many to keep" c_a_keep1
check 4  core    "A: usage → 2, missing folder → 1, bad number → 2"  "A5: exit codes" c_a_errors
check 3  core    "A: deletions logged in cleanup.log"                "A6: log 'deleted releases/<v>' with a timestamp" c_a_log
check 3  core    "B: strict mode, syntax OK"                         "Task B requirement B6" c_b_shape
check 10 core    "B: today's report with the right totals"           "B1–B2: Total requests / Server errors (5xx): N (X.X%)" c_b_ok
check 8  core    "B: top path, top IP and slowest request"           "B2: the three sections, sort | uniq -c | sort -rn" c_b_tops
check 8  core    "B: bad log → exit 1; with limit 15 → exit 0"        "B3: compare the % with the limit (awk, not -gt)" c_b_bad
check 4  core    "B: usage → 2, missing log → 2"                     "B4: exit codes" c_b_usage
check 4  core    "B: cron line 55 23 * * * with full paths"          "B5: EDITOR=nano crontab -e" c_b_cron
check 5  stretch "README.md documents both scripts"                  "Write a short README.md with a ## section per script" c_readme
line "──────────────────────────────────────────────────────────────────────"
line "Automatic checks: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX   ·   The trainer marks the rest (see Rubric)"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/assignment-result.txt"; echo "Saved to $DIR/assignment-result.txt"
CHECK_SH
mv ~/codekerdos/labs/assignment-p2/check.sh.tmp ~/codekerdos/labs/assignment-p2/check.sh && chmod +x ~/codekerdos/labs/assignment-p2/check.sh
echo "✔ check.sh created. Run it with: ~/codekerdos/labs/assignment-p2/check.sh"
```

</details>

```bash
~/codekerdos/labs/assignment-p2/check.sh
```

> `check.sh` tests your scripts on **copies** of the fixtures in a temporary folder; it never changes your
> files (except writing `reports/` and `cleanup.log`, as your scripts do).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📊 Rubric (100 points)

| Area | Points | Full marks look like |
|---|---|---|
| Automatic checks | 70 | Every `check.sh` core line is ✅ |
| Safety | 10 | Dry run first; the live release can't be deleted; quoted variables; `rm` only on paths the script built; no `sudo` |
| Readability | 10 | Header comment with usage and exit codes; clear function names; comments where the *why* isn't obvious |
| README | 10 | One section per script; examples; exit codes; a safety note |

> **Pass mark:** 60 / 100.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📤 Submission

1. `cleanup-releases.sh`, `access-report.sh` and `README.md`
2. `assignment-result.txt`
3. The output of `crontab -l`

Submit before **Phase 3** starts.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `check.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `❌ fixtures/ missing` | The Start here block wasn't run | Run it; it only recreates `fixtures/` |
| You deleted fixture releases while testing | The script ran on the real fixtures | Run `./start-lab.sh` again |
| Releases come out in the wrong order | You sorted by name (`ls`), not by time (`ls -t`) | `ls -1t` lists newest first |
| `integer expression expected` in Task B | Comparing `12.5` with `-gt` | Compare in `awk` (hint above) |
| The report's percentage is `12` instead of `12.5` | Bash arithmetic drops decimals | Compute it in `awk` with `printf "%.1f"` |
| 🍎 `readlink -f: illegal option` | Old macOS `readlink` has no `-f` | You don't need `-f`: plain `readlink` gives `releases/1.0.3` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup (after marking)

```bash
crontab -l | grep -v 'access-report.sh' | crontab -
```
