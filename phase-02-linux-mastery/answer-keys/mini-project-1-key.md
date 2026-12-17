# Answer Key — Mini Project 1: A System Monitor With Alerts

> 🔒 Trainer and grader use only.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Running the live build (≈ 60 minutes)

| Part | Time | Trainer focus |
|---|---|---|
| A · Skeleton | 10 min | Type it on the shared screen, slowly. Explain `HERE` with lab 0208's Fix-it in mind |
| B · Config, disk, `check` | 15 min | First visible win: an ALERT with `sysmon-test.conf`. Explain `.` (source) and `${!v}` |
| C · Memory | 10 min | `MemAvailable` vs `MemFree`; Mac users read their branch aloud |
| D · CPU + load test | 10 min | Draw the two-sample idea on the board; run `yes` and watch `top` together |
| E · Cron | 10 min | Everyone shows `crontab -l`; check full paths before moving on |
| F · Fix-it | 5 min in class, rest at home | Make sure everyone has **seen** `integer expression expected` |

- Keep a "parking lot" for learners who fall behind: they copy the current part from a neighbour's screen
  **only** if more than one part behind, then continue live. The homework rebuild closes the gap.
- Before moving to the next part, ask two learners to run their script and read the output aloud.
- Mac learners: pair them, so they compare their macOS branches together.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Reference `sysmon.sh`

This is the exact script the lab builds, part by part (verified against `verify.sh` on Ubuntu 24.04).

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
```

## Reference Fix-it (`fixit-check.sh`)

```bash
#!/usr/bin/env bash
MEM_MAX=50
MEM=$(printf '%.0f' "$(echo "73.4")")
if [ "$MEM" -gt "$MEM_MAX" ]; then
  echo "ALERT MEM ${MEM}% > ${MEM_MAX}%"
  exit 1
else
  echo "OK MEM ${MEM}%"
fi
```

Accept the awk comparison too: `if awk -v m="$MEM" -v x="$MEM_MAX" 'BEGIN { exit !(m > x) }'; then`.

## Reference extensions

**Metrics history** — add to `main`, after the three checks (values stored first):

```bash
  local cpu mem disk
  cpu=$(cpu_usage); mem=$(mem_usage); disk=$(disk_usage)
  check CPU "$cpu" "$CPU_MAX"; check MEM "$mem" "$MEM_MAX"; check DISK "$disk" "$DISK_MAX"
  [ -f "$HERE/metrics.csv" ] || echo "time,cpu,mem,disk" > "$HERE/metrics.csv"
  echo "$(date '+%Y-%m-%d %H:%M:%S'),$cpu,$mem,$disk" >> "$HERE/metrics.csv"
```

**Top offenders** — inside `check`, in the ALERT branch for CPU or MEM:

```bash
    if [ "$name" != DISK ]; then
      if ps -eo pid,%cpu,%mem,comm --sort=-%cpu >/dev/null 2>&1; then          # Linux
        TOP=$(ps -eo pid,%cpu,%mem,comm --sort=-%cpu | head -4 || true)
      else                                                                     # macOS
        TOP=$(ps -A -r -o pid,%cpu,%mem,comm | head -4 || true)
      fi
      printf '%s\n' "$TOP" | sed 's/^/  top: /' >> "$HERE/alerts.log"
    fi
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Marking

`verify.sh` gives the score (pass 70). For the **home rebuild**, also check:

| Look for | Why |
|---|---|
| The rebuild isn't a byte-for-byte copy of the class version (different comments, order, naming) | It was rebuilt, not copied |
| `HERE` used for every file path | Works from cron |
| Values rounded to whole numbers before `check` | Part F understood |
| A `*/5` cron line with full paths, and `sysmon.log` showing runs 5 minutes apart | It really ran unattended |

**Common problems:** `sysmon.log` in `~` (no `HERE`); CPU always 0 because both reads happen before
`sleep`; Mac MEM above 80% (expected: tune the threshold, don't "fix" the formula).
