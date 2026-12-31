# 0213 — Mini Project 1: A System Monitor With Alerts

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Linux Mastery | 10 · Automation & Mini Project 1 | 🏗️ **Built live in class** ~60 min · 🏠 rebuilt at home 60–90 min | 🟢 Free | Bash, `df`, `/proc` (Linux) or `top`/`vm_stat` (macOS), cron |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

This is Phase 2's mini project: **a shell script that monitors CPU, memory and disk usage and
triggers an alert when a threshold is exceeded.** It pulls together everything from Sessions 5–10:
files and permissions, processes, text tools, functions, strict mode, exit codes and cron.

> 🏗️ **How this project works:** we build it **together, live**, in class. Type along; don't copy
> and paste, your hands need the practice. At home you **rebuild it from a blank file**, without looking,
> and add one extension. That second build is where the learning sticks.

### What you deliver

| # | Requirement |
|---|---|
| R1 | `sysmon.sh` reads its thresholds from a config file (default `sysmon.conf`, or the file given as `$1`) |
| R2 | It measures **CPU**, **memory** and **disk** usage as whole-number percentages, on Linux **and** macOS |
| R3 | It prints one line per metric: `<date> <time> <host> <CPU\|MEM\|DISK> <n>% (max <m>%) <OK\|ALERT>`, and appends it to `sysmon.log` |
| R4 | Every alert is **also** appended to `alerts.log` |
| R5 | Exit code `0` = all OK, `1` = at least one alert, `2` = missing or invalid config |
| R6 | Strict mode, one function per job (`load_config`, `cpu_usage`, `mem_usage`, `disk_usage`, `check`, `main`) |
| R7 | It runs from **cron every 5 minutes**, with full paths |

![sysmon.sh: cron every 5 minutes runs main; load_config reads sysmon.conf; cpu_usage, mem_usage and disk_usage measure; check compares each value with its maximum; OK lines go to sysmon.log, ALERT lines to sysmon.log and alerts.log; exit 0 or 1](images/0213-sysmon-flow.svg)

### Your scenario

> 🎫 **Ticket OB-2901 · from the CTO:** "Last month a server ran out of disk at 3 a.m. and we found out
> from customers. Until we move monitoring to the cloud, every server runs a small monitor that writes an
> alert the moment CPU, memory or disk goes over our limits."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Design a script from requirements: config, functions, output format, exit codes
- Read system metrics from `/proc/stat`, `/proc/meminfo` and `df` (and `top`, `vm_stat` on macOS)
- Compare numbers safely in bash (whole numbers only) and raise alerts
- Test alerting without breaking anything: a test config and a controlled CPU load
- Schedule a monitor with cron and prove it runs

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0212](0212-functions-cron-automation.md) done | Strict mode, functions, `log`, `die`, crontab |
| `vim` | You'll type the whole script (**i** to type, **Esc** `:wq` to save) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Project Steps

### Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0213
cat > ~/codekerdos/labs/0213/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0213 — Start here. Creates the two config files for Mini Project 1 and the Fix-it script.
# Safe to run again: it never overwrites your sysmon.sh or your logs.
set -euo pipefail
W="$HOME/codekerdos/labs/0213"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
cat > sysmon.conf <<'EOF_CONF'
# sysmon.conf — production thresholds (percent). An alert fires when usage is ABOVE the maximum.
CPU_MAX=80
MEM_MAX=80
DISK_MAX=85
DISK_PATH=/
EOF_CONF
cat > sysmon-test.conf <<'EOF_CONF'
# sysmon-test.conf — tiny thresholds, so alerts fire on any machine. For testing only.
CPU_MAX=1
MEM_MAX=1
DISK_MAX=1
DISK_PATH=/
EOF_CONF
cat > fixit-check.sh <<'EOF_SH'
#!/usr/bin/env bash
# fixit-check.sh — a teammate's "improved" memory check: one decimal place "looks more professional".
MEM_MAX=50
MEM=$(echo "73.4")            # what the improved mem_usage now returns: 73.4 % used
if [ "$MEM" -gt "$MEM_MAX" ]; then
  echo "ALERT MEM ${MEM}% > ${MEM_MAX}%"
  exit 1
else
  echo "OK MEM ${MEM}%"
fi
EOF_SH
chmod +x fixit-check.sh
ok "sysmon.conf (production thresholds) and sysmon-test.conf (thresholds of 1%)"
ok "fixit-check.sh (for Part F)"
if [ -r /proc/stat ]; then ok "Linux: CPU from /proc/stat, memory from /proc/meminfo"; else ok "macOS: CPU from top, memory from vm_stat"; fi
echo "READY — build sysmon.sh in $W"
START_SH
mv ~/codekerdos/labs/0213/start-lab.sh.tmp ~/codekerdos/labs/0213/start-lab.sh && chmod +x ~/codekerdos/labs/0213/start-lab.sh && ~/codekerdos/labs/0213/start-lab.sh
```

</details>

```bash
cd ~/codekerdos/labs/0213
cat sysmon.conf
```

✅ **Checkpoint:** `READY`, and `sysmon.conf` shows `CPU_MAX=80`, `MEM_MAX=80`, `DISK_MAX=85`, `DISK_PATH=/`.

---

## Part A — The Skeleton  ·  ~10 min

📝 `vim sysmon.sh`, press **i** and type:

```bash
#!/usr/bin/env bash
# sysmon.sh — checks CPU, memory and disk usage against thresholds and raises alerts.
# Usage:   sysmon.sh [config-file]        (default: sysmon.conf next to this script)
# Output:  one line per metric on screen and in sysmon.log; every alert also goes to alerts.log
# Exit:    0 all OK · 1 at least one alert · 2 configuration or usage error
set -euo pipefail

HERE="$(cd "$(dirname "$0")" && pwd)"
CONFIG="${1:-$HERE/sysmon.conf}"
HOST="$(hostname)"
ALERTS=0

log() {                       # log <message…>: timestamped line to the screen and sysmon.log
  echo "$(date '+%Y-%m-%d %H:%M:%S') $HOST $*" | tee -a "$HERE/sysmon.log"
}

die() {                       # die <message…>: explain and stop with exit code 2
  echo "sysmon: $*" >&2
  exit 2
}

main() {
  [ $# -le 1 ] || die "usage: $(basename "$0") [config-file]"
  log "sysmon started with $CONFIG"
}

main "$@"
```

```bash
chmod +x sysmon.sh
./sysmon.sh
./sysmon.sh a b; echo "exit: $?"
```

**🔍 Design decisions**

| Line | Why |
|---|---|
| `HERE="$(cd "$(dirname "$0")" && pwd)"` | The script's own folder, as a full path, so logs land next to it **even when cron runs it from `~`** (lab 0212's Fix-it) |
| `CONFIG="${1:-$HERE/sysmon.conf}"` | `$1` if given, otherwise the default |
| `ALERTS=0` | Counts alerts; decides the exit code at the end |

✅ **Checkpoint:** a line `… <host> sysmon started with /home/…/sysmon.conf`; with two arguments,
`sysmon: usage: …` and `exit: 2`.

---

## Part B — Config, Disk and the `check` Function  ·  ~15 min

📝 Add these functions **after** `die()`:

```bash
load_config() {               # read thresholds from the config file and check they are numbers
  [ -f "$CONFIG" ] || die "config file '$CONFIG' not found"
  . "$CONFIG"
  for v in CPU_MAX MEM_MAX DISK_MAX; do
    case "${!v:-}" in ''|*[!0-9]*) die "$v must be a whole number in $CONFIG" ;; esac
  done
  DISK_PATH="${DISK_PATH:-/}"
}

disk_usage() {                # used % of the filesystem that holds DISK_PATH (Linux and macOS)
  df -P "$DISK_PATH" | awk 'NR == 2 { gsub("%", "", $5); print $5 }'
}

check() {                     # check <NAME> <value> <max>: print OK or raise an ALERT
  local name=$1 value=$2 max=$3
  if [ "$value" -gt "$max" ]; then
    log "$name ${value}% (max ${max}%) ALERT"
    echo "$(date '+%Y-%m-%d %H:%M:%S') ALERT $name ${value}% > ${max}% on $HOST" >> "$HERE/alerts.log"
    ALERTS=$((ALERTS + 1))
  else
    log "$name ${value}% (max ${max}%) OK"
  fi
}
```

📝 Replace the body of `main` with:

```bash
main() {
  [ $# -le 1 ] || die "usage: $(basename "$0") [config-file]"
  load_config
  check DISK "$(disk_usage)" "$DISK_MAX"
}
```

```bash
df -P /
./sysmon.sh
./sysmon.sh sysmon-test.conf
cat alerts.log
./sysmon.sh no-such.conf; echo "exit: $?"
```

**🔍 New pieces**

| Piece | Meaning |
|---|---|
| `. "$CONFIG"` | **Source** the config: run its `NAME=value` lines in this script, so the variables exist here. Only source files you trust |
| `${!v}` | **Indirect** variable: the value of the variable **whose name** is in `v` (`CPU_MAX` → `80`) |
| `*[!0-9]*` | A pattern: "contains a character that isn't a digit" |
| `df -P` | Disk usage in a fixed (**P**OSIX) format, the same on Linux and macOS; column 5 is `Use%` |
| `[ "$value" -gt "$max" ]` | Numeric comparison: **whole numbers only** (remember this for Part F) |

✅ **Checkpoint:** `DISK 18% (max 85%) OK` (your number will differ); with the test config, `DISK … (max
1%) ALERT` and a matching line in `alerts.log`; a missing config gives `sysmon: config file … not found` and
`exit: 2`.

---

## Part C — Memory  ·  ~10 min

📝 Add after `disk_usage()`:

```bash
mem_usage() {                 # used % of memory, rounded to a whole number
  if [ -r /proc/meminfo ]; then                                   # Linux
    awk '/^MemTotal:/ { t = $2 } /^MemAvailable:/ { a = $2 } END { printf "%d\n", (t - a) * 100 / t + 0.5 }' /proc/meminfo
  else                                                            # macOS
    local page total free
    page=$(vm_stat | awk '/page size of/ { print $8 }')
    total=$(sysctl -n hw.memsize)
    free=$(vm_stat | awk '/Pages (free|inactive|speculative)/ { gsub("\\.", "", $NF); s += $NF } END { print s }')
    echo $(( 100 - free * page * 100 / total ))
  fi
}
```

📝 Add to `main`, **before** the DISK check:

```bash
  check MEM  "$(mem_usage)"  "$MEM_MAX"
```

```bash
grep -E '^(MemTotal|MemAvailable):' /proc/meminfo
./sysmon.sh
```

> 🍎 **Mac:** instead of the `grep`, look at `vm_stat | head -6` and `sysctl -n hw.memsize`.

**🔍 Why `MemAvailable`, not `MemFree`:** Linux uses spare memory as a **cache** for files. "Free" looks
scarily low on a healthy server; **available** is what programs can really still get. The `+ 0.5` rounds
to the nearest whole number. The macOS branch counts free, inactive and speculative pages as available.

✅ **Checkpoint:** a `MEM <n>% (max 80%) OK` line before the DISK line.

---

## Part D — CPU, and a Real Load Test  ·  ~10 min

📝 Add after `mem_usage()`:

```bash
cpu_usage() {                 # busy % of all CPUs over one second
  if [ -r /proc/stat ]; then                                      # Linux: two samples, 1 s apart
    local u n s i w q sq st t1 i1 t2 i2
    read -r _ u n s i w q sq st _ < /proc/stat; t1=$((u + n + s + i + w + q + sq + st)); i1=$((i + w))
    sleep 1
    read -r _ u n s i w q sq st _ < /proc/stat; t2=$((u + n + s + i + w + q + sq + st)); i2=$((i + w))
    echo $(( (100 * ((t2 - t1) - (i2 - i1))) / (t2 - t1) ))
  else                                                            # macOS: top's second sample
    top -l 2 -n 0 -s 1 | awk '/CPU usage/ { idle = $7 } END { gsub("%", "", idle); printf "%d\n", 100 - idle + 0.5 }'
  fi
}
```

📝 Make `main` complete:

```bash
main() {
  [ $# -le 1 ] || die "usage: $(basename "$0") [config-file]"
  load_config
  check CPU  "$(cpu_usage)"  "$CPU_MAX"
  check MEM  "$(mem_usage)"  "$MEM_MAX"
  check DISK "$(disk_usage)" "$DISK_MAX"
  [ "$ALERTS" -eq 0 ] || exit 1
}
```

Now load the CPU on purpose, measure, and clean up:

```bash
head -1 /proc/stat
./sysmon.sh; echo "exit: $?"
yes > /dev/null & yes > /dev/null &
sleep 2
./sysmon.sh sysmon-test.conf; echo "exit: $?"
kill %1 %2
```

**🔍 How the Linux CPU figure works:** the first line of `/proc/stat` counts, since boot, how much time all
CPUs spent **busy** (user, system, …) and **idle** (idle, waiting for disk). One reading is useless; the
**difference** between two readings one second apart is "how busy were the CPUs during that second". Each
`yes > /dev/null` keeps one CPU core 100% busy.

✅ **Checkpoint:** three lines, CPU first; normal config `exit: 0` (on a quiet machine); with the load and
the test config, a `CPU … ALERT` line and `exit: 1`. After `kill`, `jobs` shows nothing running.

<details>
<summary>✅ <b>Click to view</b> — answer: the complete <code>sysmon.sh</code> after Part D, to catch up (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0213/sysmon.sh.tmp <<'EOF'
#!/usr/bin/env bash
# sysmon.sh — checks CPU, memory and disk usage against thresholds and raises alerts.
# Usage:   sysmon.sh [config-file]        (default: sysmon.conf next to this script)
# Output:  one line per metric on screen and in sysmon.log; every alert also goes to alerts.log
# Exit:    0 all OK · 1 at least one alert · 2 configuration or usage error
set -euo pipefail

HERE="$(cd "$(dirname "$0")" && pwd)"
CONFIG="${1:-$HERE/sysmon.conf}"
HOST="$(hostname)"
ALERTS=0

log() {                       # log <message…>: timestamped line to the screen and sysmon.log
  echo "$(date '+%Y-%m-%d %H:%M:%S') $HOST $*" | tee -a "$HERE/sysmon.log"
}

die() {                       # die <message…>: explain and stop with exit code 2
  echo "sysmon: $*" >&2
  exit 2
}

load_config() {               # read thresholds from the config file and check they are numbers
  [ -f "$CONFIG" ] || die "config file '$CONFIG' not found"
  # shellcheck source=/dev/null
  . "$CONFIG"
  for v in CPU_MAX MEM_MAX DISK_MAX; do
    case "${!v:-}" in ''|*[!0-9]*) die "$v must be a whole number in $CONFIG" ;; esac
  done
  DISK_PATH="${DISK_PATH:-/}"
}

disk_usage() {                # used % of the filesystem that holds DISK_PATH (Linux and macOS)
  df -P "$DISK_PATH" | awk 'NR == 2 { gsub("%", "", $5); print $5 }'
}

mem_usage() {                 # used % of memory, rounded to a whole number
  if [ -r /proc/meminfo ]; then                                   # Linux
    awk '/^MemTotal:/ { t = $2 } /^MemAvailable:/ { a = $2 } END { printf "%d\n", (t - a) * 100 / t + 0.5 }' /proc/meminfo
  else                                                            # macOS
    local page total free
    page=$(vm_stat | awk '/page size of/ { print $8 }')
    total=$(sysctl -n hw.memsize)
    free=$(vm_stat | awk '/Pages (free|inactive|speculative)/ { gsub("\\.", "", $NF); s += $NF } END { print s }')
    echo $(( 100 - free * page * 100 / total ))
  fi
}

cpu_usage() {                 # busy % of all CPUs over one second
  if [ -r /proc/stat ]; then                                      # Linux: two samples, 1 s apart
    local u n s i w q sq st t1 i1 t2 i2
    read -r _ u n s i w q sq st _ < /proc/stat; t1=$((u + n + s + i + w + q + sq + st)); i1=$((i + w))
    sleep 1
    read -r _ u n s i w q sq st _ < /proc/stat; t2=$((u + n + s + i + w + q + sq + st)); i2=$((i + w))
    echo $(( (100 * ((t2 - t1) - (i2 - i1))) / (t2 - t1) ))
  else                                                            # macOS: top's second sample
    top -l 2 -n 0 -s 1 | awk '/CPU usage/ { idle = $7 } END { gsub("%", "", idle); printf "%d\n", 100 - idle + 0.5 }'
  fi
}

check() {                     # check <NAME> <value> <max>: print OK or raise an ALERT
  local name=$1 value=$2 max=$3
  if [ "$value" -gt "$max" ]; then
    log "$name ${value}% (max ${max}%) ALERT"
    echo "$(date '+%Y-%m-%d %H:%M:%S') ALERT $name ${value}% > ${max}% on $HOST" >> "$HERE/alerts.log"
    ALERTS=$((ALERTS + 1))
  else
    log "$name ${value}% (max ${max}%) OK"
  fi
}

main() {
  [ $# -le 1 ] || die "usage: $(basename "$0") [config-file]"
  load_config
  check CPU  "$(cpu_usage)"  "$CPU_MAX"
  check MEM  "$(mem_usage)"  "$MEM_MAX"
  check DISK "$(disk_usage)" "$DISK_MAX"
  [ "$ALERTS" -eq 0 ] || exit 1
}

main "$@"
EOF
mv ~/codekerdos/labs/0213/sysmon.sh.tmp ~/codekerdos/labs/0213/sysmon.sh && chmod +x ~/codekerdos/labs/0213/sysmon.sh
echo "✔ sysmon.sh written"
cd ~/codekerdos/labs/0213 && bash -n sysmon.sh && ./sysmon.sh; echo "exit: $?"
```

Three lines (CPU, MEM, DISK) and `exit: 0` on a quiet machine. This replaces your `sysmon.sh`: copy yours
first (`cp sysmon.sh sysmon-mine.sh`) if you want to compare.

</details>

---

## Part E — Run It Every 5 Minutes  ·  ~10 min

```bash
echo ~/codekerdos/labs/0213/sysmon.sh
EDITOR=vim crontab -e
```

📝 Add (with **your** full path from the `echo`):

```text
*/5 * * * * /home/<you>/codekerdos/labs/0213/sysmon.sh >> /home/<you>/codekerdos/labs/0213/cron.log 2>&1
```

```bash
crontab -l
```

Then, after 5–10 minutes (keep the terminal open on WSL):

```bash
tail -6 ~/codekerdos/labs/0213/sysmon.log
cat ~/codekerdos/labs/0213/cron.log
```

**🔍 Why it writes the right folder from cron:** `HERE` is computed from the script's own path, so
`sysmon.log` and `alerts.log` land in the lab folder, not in `~`. `cron.log` catches anything printed to
the screen, including errors.

<details>
<summary>✅ <b>Click to view</b> — answer: install the <code>*/5</code> line with your full paths, without an editor (paste into your terminal)</summary>

```bash
L=~/codekerdos/labs/0213
( crontab -l 2>/dev/null | grep -v 'labs/0213/sysmon.sh'
  echo "*/5 * * * * $L/sysmon.sh >> $L/cron.log 2>&1" ) | crontab -
crontab -l
```

</details>

✅ **Checkpoint:** `crontab -l` shows the `*/5` line; `sysmon.log` gets three new lines every 5 minutes.

---

## Part F — Fix-it: "Memory Alerts Never Fire"  ·  ~10 min

> 🎫 **Incident OB-2902:** "A teammate changed the memory check to show one decimal place. It 'looks
> more professional'. Since then, memory alerts never fire. Today the server sat at 73.4% memory with a
> 50% limit, and the check said OK."

```bash
cd ~/codekerdos/labs/0213
cat fixit-check.sh
./fixit-check.sh; echo "exit: $?"
```

1. Read the message before `OK`. What is `[` complaining about?
2. Why does the script then print `OK` instead of `ALERT`?
3. Fix `fixit-check.sh` so it keeps reading `73.4` but compares correctly, prints `ALERT` and exits `1`.
4. Why did you write `mem_usage` to return a **whole** number in the first place?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–4, with the commands</summary>

1. `[: 73.4: integer expression expected`: `-gt` compares **whole numbers only**, and `73.4` isn't one.
2. A test that errors counts as **false**, so the `else` branch prints `OK`: a silent failure, the worst
   kind for a monitor.
3. Round before comparing, and keep `73.4` for the message (block below).
4. Because bash's `[ … -gt … ]` only handles whole numbers: `mem_usage` uses `printf "%d"` with `+ 0.5` to
   round, so `check` can compare it safely.

Answer to 3: paste this block.

```bash
cat > ~/codekerdos/labs/0213/fixit-check.sh <<'EOF'
#!/usr/bin/env bash
# fixit-check.sh — memory check, fixed: keep one decimal for the message, round to a whole number for -gt.
MEM_MAX=50
MEM=$(echo "73.4")            # what the improved mem_usage now returns: 73.4 % used
MEM_INT=$(printf '%.0f' "$MEM")
if [ "$MEM_INT" -gt "$MEM_MAX" ]; then
  echo "ALERT MEM ${MEM}% > ${MEM_MAX}%"
  exit 1
else
  echo "OK MEM ${MEM}%"
fi
EOF
cd ~/codekerdos/labs/0213 && ./fixit-check.sh; echo "exit: $?"
```

It prints `ALERT MEM 73.4% > 50%` and `exit: 1`, with no `integer expression` error. (Comparing in awk
works too: `if awk -v m="$MEM" -v x="$MEM_MAX" 'BEGIN { exit !(m > x) }'; then`.)

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0213/incident.md <<'EOF'
Symptom: <what the check printed, and what it should have printed>
Cause:   <why bash could not compare 73.4, and why that meant "OK">
Fix:     <what you changed, and how you proved it>
EOF
vim ~/codekerdos/labs/0213/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0213/incident.md <<'EOF'
Symptom: fixit-check.sh printed "[: 73.4: integer expression expected" and then "OK MEM 73.4%" with exit 0, although 73.4% is above the 50% limit; it should print ALERT and exit 1
Cause:   bash's -gt only compares whole numbers, so the test with 73.4 errored, and an erroring test counts as false, so the else branch printed OK: a silent failure
Fix:     rounded the value first with MEM_INT=$(printf '%.0f' "$MEM") and compared MEM_INT with -gt; ./fixit-check.sh now prints "ALERT MEM 73.4% > 50%" and exits 1
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0213/incident.md
```

The last command must print `3`.

</details>

---

## 🏠 Homework — Rebuild It, Then Extend It

1. **Rebuild from a blank file, without looking.** Rename yours (`mv sysmon.sh sysmon-class.sh`), write
   `sysmon.sh` again from the requirements table, and run `verify.sh`. Peek at your class version only when
   stuck for more than 10 minutes, and note where you peeked: that's what to revise.
2. **Add one extension** (🚀, extra points):

| Extension | Requirement |
|---|---|
| **Metrics history** | Every run appends one line to `metrics.csv`: `time,cpu,mem,disk` (header line first). Phase 3 turns this into CloudWatch graphs |
| **Top offenders** | When CPU or MEM alerts, add the top 3 processes (`ps -eo pid,%cpu,%mem,comm --sort=-%cpu \| head -4`; 🍎 `ps -A -r -o pid,%cpu,%mem,comm \| head -4`) to `alerts.log`, each line starting with `  top:` |

3. Leave the `*/5` cron line running for a day, then remove it (Cleanup).

<details>
<summary>✅ <b>Click to view</b> — answer: the metrics-history extension (paste into your terminal, after your rebuild)</summary>

It replaces the three `check` lines in `main` so the values are measured once, checked, and saved to
`metrics.csv`.

```bash
cd ~/codekerdos/labs/0213
cat > metrics.part <<'EOF'
  local cpu mem disk
  cpu=$(cpu_usage); mem=$(mem_usage); disk=$(disk_usage)
  check CPU "$cpu" "$CPU_MAX"; check MEM "$mem" "$MEM_MAX"; check DISK "$disk" "$DISK_MAX"
  [ -f "$HERE/metrics.csv" ] || echo "time,cpu,mem,disk" > "$HERE/metrics.csv"
  echo "$(date '+%Y-%m-%d %H:%M:%S'),$cpu,$mem,$disk" >> "$HERE/metrics.csv"
EOF
grep -q 'metrics.csv' sysmon.sh || awk -v part=metrics.part '
  /^  check CPU / { while ((getline l < part) > 0) print l; next }
  /^  check (MEM|DISK) / { next }
  { print }
' sysmon.sh > sysmon.sh.tmp && mv sysmon.sh.tmp sysmon.sh && chmod +x sysmon.sh
rm -f metrics.part
bash -n sysmon.sh && ./sysmon.sh; cat metrics.csv
```

`metrics.csv` starts with `time,cpu,mem,disk`, and every run adds one line.

</details>

<details>
<summary>✅ <b>Click to view</b> — answer: the top-offenders extension (paste into your terminal, after your rebuild)</summary>

It adds the top 3 processes to `alerts.log` inside `check`, right after an alert is counted, for CPU and MEM.

```bash
cd ~/codekerdos/labs/0213
cat > top.part <<'EOF'
    if [ "$name" != DISK ]; then
      if ps -eo pid,%cpu,%mem,comm --sort=-%cpu >/dev/null 2>&1; then          # Linux
        TOP=$(ps -eo pid,%cpu,%mem,comm --sort=-%cpu | head -4 || true)
      else                                                                     # macOS
        TOP=$(ps -A -r -o pid,%cpu,%mem,comm | head -4 || true)
      fi
      printf '%s\n' "$TOP" | sed 's/^/  top: /' >> "$HERE/alerts.log"
    fi
EOF
grep -q '  top: ' sysmon.sh || awk -v part=top.part '
  { print }
  /^    ALERTS=\$\(\(ALERTS \+ 1\)\)/ { while ((getline l < part) > 0) print l }
' sysmon.sh > sysmon.sh.tmp && mv sysmon.sh.tmp sysmon.sh && chmod +x sysmon.sh
rm -f top.part
bash -n sysmon.sh && ./sysmon.sh sysmon-test.conf; grep '^  top:' alerts.log | tail -4
```

With the test config, CPU and MEM alert, and `alerts.log` gets lines starting with `  top:`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Real servers send metrics to a monitoring system (CloudWatch in Phase 3; Prometheus and Grafana later),
  which stores history, draws graphs and **notifies people** (email, Slack, phone). Your script is the core
  idea of every agent: measure → compare → alert.
- Good alerts are **actionable**: they say what, where and how bad, and fire only when someone must act
  (that's why thresholds live in a config file you can tune).
- Monitors are monitored too: if the cron job dies, nobody gets alerts. Teams watch for missing data,
  not just bad data.
- Disk alerts usually fire at 80–85%: early enough to act before 100% takes the service down.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0213
cat > ~/codekerdos/labs/0213/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0213 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0213/verify-result.txt for submission.
# Works on Ubuntu (WSL2 or EC2) and on macOS.
set -u
LAB=0213; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
S="$DIR/sysmon.sh"; T=$(mktemp -d)
printf 'CPU_MAX=101\nMEM_MAX=101\nDISK_MAX=101\nDISK_PATH=/\n' > "$T/high.conf"
printf 'CPU_MAX=0\nMEM_MAX=0\nDISK_MAX=0\nDISK_PATH=/\n' > "$T/zero.conf"
OUT_HIGH=$("$S" "$T/high.conf" 2>&1); RC_HIGH=$?
A_BEFORE=$(grep -c ALERT "$DIR/alerts.log" 2>/dev/null || true); A_BEFORE=${A_BEFORE:-0}
OUT_ZERO=$("$S" "$T/zero.conf" 2>&1); RC_ZERO=$?
A_AFTER=$(grep -c ALERT "$DIR/alerts.log" 2>/dev/null || true); A_AFTER=${A_AFTER:-0}
"$S" "$T/missing.conf" >/dev/null 2>&1; RC_MISS=$?
rm -rf "$T"
CT=$(crontab -l 2>/dev/null || true)
LINE_RE='^[0-9]{4}-[0-9]{2}-[0-9]{2} [0-9:]{8} [^ ]+ (CPU|MEM|DISK) ([0-9]{1,3})% \(max [0-9]+%\) (OK|ALERT)$'
c_shape()    { [ -x "$S" ] && bash -n "$S" && grep -q '^set -euo pipefail' "$S" && for f in load_config cpu_usage mem_usage disk_usage check main; do grep -qE "^$f\(\) *\{" "$S" || return 1; done; }
c_lines()    { [ "$(printf '%s\n' "$OUT_HIGH" | grep -cE "$LINE_RE")" -eq 3 ] && for m in CPU MEM DISK; do printf '%s\n' "$OUT_HIGH" | grep -qE " $m [0-9]+% " || return 1; done \
               && ! printf '%s\n' "$OUT_HIGH" | grep -qE '([0-9]{4,}|10[1-9]|1[1-9][0-9])% \(max'; }
c_okexit()   { [ "$RC_HIGH" -eq 0 ] && [ "$(printf '%s\n' "$OUT_HIGH" | grep -c ' OK$')" -eq 3 ] && grep -qE ' (CPU|MEM|DISK) ' "$DIR/sysmon.log"; }
c_alerts()   { [ "$RC_ZERO" -eq 1 ] && [ $((A_AFTER - A_BEFORE)) -ge 2 ] && [ "$(printf '%s\n' "$OUT_ZERO" | grep -c ' ALERT$')" -ge 2 ]; }
c_missing()  { [ "$RC_MISS" -eq 2 ]; }
c_cron()     { printf '%s\n' "$CT" | grep -v '^#' | grep -qE '^\*/5 \* \* \* \*[[:space:]]+[^[:space:]]+/codekerdos/labs/0213/sysmon\.sh'; }
c_fixit()    { O=$("$DIR/fixit-check.sh" 2>&1); R=$?; [ $R -eq 1 ] && printf '%s' "$O" | grep -q '^ALERT MEM' && ! printf '%s' "$O" | grep -q 'integer expression' && grep -q '73.4' "$DIR/fixit-check.sh"; }
c_incident() { incident "$DIR/incident.md"; }
c_extension() { { head -1 "$DIR/metrics.csv" 2>/dev/null | grep -qx 'time,cpu,mem,disk' && [ "$(wc -l < "$DIR/metrics.csv")" -ge 2 ]; } || grep -q '^  top:' "$DIR/alerts.log" 2>/dev/null; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
check 15 core    "R6: strict mode, syntax OK, the six functions"     "Parts A–D: load_config, cpu_usage, mem_usage, disk_usage, check, main" c_shape
check 10 core    "R2–R3: three well-formed lines, values 0–100"       "Line format: <date> <time> <host> CPU 12% (max 80%) OK" c_lines
check 10 core    "High thresholds → three OK lines, exit 0, sysmon.log" "Part D: [ \"\$ALERTS\" -eq 0 ] || exit 1; log tees to \$HERE/sysmon.log" c_okexit
check 20 core    "Zero thresholds → ALERTs in alerts.log, exit 1"      "Parts B and D: check appends to \$HERE/alerts.log and counts ALERTS" c_alerts
check 5  core    "Missing config → exit 2"                             "Part B: load_config dies when the file is missing" c_missing
check 10 core    "R7: cron */5 line with the full path"                "Part E: EDITOR=vim crontab -e" c_cron
check 15 core    "Part F: fixit-check.sh alerts on 73.4 > 50, exit 1"   "Part F: round the value (or compare in awk) before -gt" c_fixit
check 15 core    "incident.md has Symptom, Cause and Fix"              "Part F: fill in all three lines" c_incident
check 10 stretch "Extension: metrics.csv history or top offenders"     "Homework: pick one extension" c_extension
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0213/verify.sh.tmp ~/codekerdos/labs/0213/verify.sh && chmod +x ~/codekerdos/labs/0213/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0213/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0213/verify.sh
```

| Check | Points |
|---|---|
| R6: executable, strict mode, syntax OK, the six functions | 15 |
| R2–R3: three well-formed lines with whole numbers 0–100, OK with high thresholds | 20 |
| R4–R5: test config → ALERTs in `alerts.log`, exit `1`; missing config → exit `2` | 25 |
| R7: cron `*/5` line with full paths | 10 |
| Part F: `fixit-check.sh` alerts correctly; `incident.md` | 30 |
| **Pass mark** | **70 of the 100 core points** (the extension check is extra) |

> `verify.sh` runs your script three times with its own temporary configs; it doesn't change your files.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0213/verify-result.txt`, from your **home rebuild**
2. `sysmon.sh`, `incident.md` and the output of `crontab -l`
3. Optional: push `sysmon.sh`, `sysmon.conf` and a short `README.md` to a GitHub repository: your first portfolio
   project (Phase 4 teaches Git and GitHub properly)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor instead of pasted into the terminal | Paste the whole block into the terminal, then run `~/codekerdos/labs/0213/verify.sh` |
| `integer expression expected` | A value isn't a whole number (decimal or empty) | `bash -x ./sysmon.sh` shows the value; round with `printf "%d"` / `+ 0.5` |
| `unbound variable` | A typo in a variable name (strict mode caught it) | Compare the name with where it's set |
| CPU always `0%` | Quiet machine (normal), or both samples read before `sleep 1` | Run the load test (Part D) |
| `division by 0` in `cpu_usage` | Both samples identical (very rare) | Run again; the `sleep 1` must be between the two `read` lines |
| `MEM` is empty on Linux | `MemAvailable` misspelled | `grep MemAvailable /proc/meminfo` |
| 🍎 `MEM` looks very high | macOS keeps memory busy on purpose (compressed memory, caches) | Expected; tune `MEM_MAX` for Macs |
| `sysmon.log` appears in `~` | `HERE` wasn't used in `log` | `tee -a "$HERE/sysmon.log"` |
| `yes` processes still running | `kill %1 %2` was missed, or used in another terminal | `pkill yes` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

After a day of cron runs (and after `verify.sh`):

```bash
crontab -l | grep -v 'sysmon.sh' | crontab -
pkill yes 2>/dev/null; true
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Start from **requirements**: inputs (config), outputs (format, logs), exit codes. Then one function per
  job.
- Metrics come from the OS: `/proc/stat` (two samples), `/proc/meminfo` (`MemAvailable`), `df -P`; on
  macOS `top`, `vm_stat`, `df -P`.
- Bash compares **whole numbers** only: round first, or compare in `awk`.
- Test alerting with a **test config** and a **controlled load**, never by filling a real disk.
- Monitors run from cron with full paths and write to known files; the exit code tells the caller.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [`/proc/stat` and `/proc/meminfo` (proc(5))](https://man7.org/linux/man-pages/man5/proc.5.html)
- `man df` · `man top` · `man vm_stat` (macOS)
- [Bash manual: Shell Parameter Expansion](https://www.gnu.org/software/bash/manual/html_node/Shell-Parameter-Expansion.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 10 notes](notes-session-10.md) · [Session 10 quiz](quiz-session-10.md) · 📝 [Phase 2 assignment](assignment-phase-2-shell-automation.md)
