# 0212 — Safe Scripts, Functions and Cron: Automate the Nightly Clean-Up

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Linux Mastery | 10 · Automation & Mini Project 1 | ⭐ Core 45 min · 🚀 Stretch 10 min | 🟢 Free | Bash, `crontab`, `find`, `tar` on Ubuntu or macOS |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Your first script (0211) worked when **you** ran it. A script that runs **unattended**, every night,
needs more: it must **stop** at the first error instead of carrying on blindly, **log** what it did,
clean up after itself, be readable months later, and run on a **schedule**. Today you take a script
written the way production teams write them, understand every part, add a function of your own, and
schedule it with **cron**.

| Practice | In the script | Why |
|---|---|---|
| **Strict mode** | `set -euo pipefail` | Stop on errors, on typos in variable names, and on failures inside pipes |
| **Functions** | `log()`, `die()`, `archive_old_logs()` … | Name each job; reuse it; read the script like a table of contents |
| **Logging** | `log INFO "…"` → screen **and** a log file | At 3 a.m. nobody watches the screen |
| **Clean-up** | `trap cleanup EXIT` | Temp files are removed however the script ends |
| **Dry run** | `-n` | See what it **would** delete before it deletes anything |
| **Schedule** | a **crontab** line | Runs every night with nobody at the keyboard |

![Cron at 02:30 starts archive-logs.sh; set -euo pipefail; main calls archive_old_logs and prune_archives; log writes to the screen and archive-logs.log; trap cleanup runs on exit; the crontab line's five time fields minute, hour, day of month, month, day of week](images/0212-cron-functions.svg)

### Your scenario

> 🎫 **Ticket OB-2801 · from the platform lead:** "Last month the disk filled up with old checkout logs
> and the shop went down. A senior engineer wrote `archive-logs.sh`. Understand it, add a disk-usage
> report to it, test it safely, and schedule it to run every night at 02:30."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain what `set -e`, `set -u` and `set -o pipefail` each prevent, and prove it
- Write and call **functions** with `local` variables and return codes
- Use a logging function, `die`, a usage message and a `trap … EXIT` clean-up
- Test destructive scripts with a **dry run** first
- Read and write a **crontab** line; schedule a job, prove it ran, and debug a job that doesn't

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0211](../session-09-networking-scripting/0211-shell-scripting-fundamentals.md) done | You can write `if`, loops and exit codes |
| cron running | Linux: `systemctl is-active cron` prints `active` |

> 🍎 **Mac:** works on your Mac; cron starts by itself when a crontab exists. The first time you save a
> crontab, macOS may ask whether **Terminal** may administer your computer: click **OK**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0212
cat > ~/codekerdos/labs/0212/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0212 — Start here. Creates a logs/ folder with two weeks of Orbit Bazaar log files, with real
# old dates. Safe to run again: it recreates logs/ (your script, archive/ and crontab are untouched).
set -euo pipefail
W="$HOME/codekerdos/labs/0212"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
ago() { date -d "-$1 days" +%Y%m%d%H%M 2>/dev/null || date -v-"$1"d +%Y%m%d%H%M; }   # GNU or macOS date
rm -rf logs && mkdir -p logs
for d in 1 2 3 4 5 6 9 10 11 12 13 14; do
  name="checkout-$(date -d "-$d days" +%Y-%m-%d 2>/dev/null || date -v-"$d"d +%Y-%m-%d).log"
  for i in 1 2 3 4 5 6 7 8; do echo "$(date '+%H:%M:%S') INFO order $((d * 100 + i)) processed"; done > "logs/$name"
  touch -t "$(ago "$d")" "logs/$name"
done
echo "$(date '+%H:%M:%S') INFO checkout-api running" > logs/checkout.log
ok "logs/: 12 daily log files (1–14 days old) and today's checkout.log"
ls -lt logs | head -4
echo "READY — your files are in $W"
START_SH
mv ~/codekerdos/labs/0212/start-lab.sh.tmp ~/codekerdos/labs/0212/start-lab.sh && chmod +x ~/codekerdos/labs/0212/start-lab.sh && ~/codekerdos/labs/0212/start-lab.sh
```

</details>

✅ **Checkpoint:** `READY`, and `ls -lt logs` shows files dated over the last two weeks.

---

### ⭐ Step 1 — Feel What Strict Mode Prevents

Run these one by one and compare each pair:

```bash
bash -c 'cd /no-such-dir; echo "still running here: an rm -rf now would hit the WRONG folder"'
bash -c 'set -e; cd /no-such-dir; echo "never printed"'

bash -c 'LOGDIR=/tmp/x; echo "cleaning $LOGIDR/*"'
bash -c 'set -u; LOGDIR=/tmp/x; echo "cleaning $LOGIDR/*"'

bash -c 'false | sort; echo "exit: $?"'
bash -c 'set -o pipefail; false | sort; echo "exit: $?"'
```

**🔍 The three options**

| Option | Without it | With it |
|---|---|---|
| `set -e` | A failed command is ignored and the script **carries on** in a wrong state | The script **stops** at the first failure |
| `set -u` | A typo like `$LOGIDR` silently becomes **empty**: `"$LOGIDR/*"` becomes `/*` | Using an unset variable is an **error** |
| `set -o pipefail` | A pipe's exit code is only the **last** command's | Any failing command makes the pipe fail |

> 🧠 The second pair is the classic disaster: `rm -rf "$LOGIDR/"*` with a typo becomes `rm -rf /*`.
> `set -u` turns it into an error message instead.

✅ **Checkpoint:** the first line of each pair carries on (or prints `exit: 0`); the second stops with an
error (`unbound variable`, `No such file or directory`) or prints `exit: 1`.

---

### ⭐ Step 2 — Functions in Five Minutes

```bash
greet() { local name=$1; echo "Hello, $name"; }
greet Priya
is_big() { [ "$(wc -l < "$1")" -gt 5 ]; }
if is_big ~/codekerdos/labs/0212/logs/checkout.log; then echo "big"; else echo "small"; fi
echo "name outside the function: '${name:-}'"
```

**🔍 Functions**

| Piece | Meaning |
|---|---|
| `name() { …; }` | Define a function. Call it like a command: `greet Priya` |
| `$1`, `$2` inside | The function's **own** arguments |
| `local name=…` | A variable that exists only inside the function |
| Return code | The exit code of its last command (or `return 0`/`return 1`), so functions work in `if` |
| `echo` inside | How a function "returns" text: `x=$(myfunc)` |

✅ **Checkpoint:** `Hello, Priya`, then `small` (checkout.log has one line), then `name outside the
function: ''`.

---

### ⭐ Step 3 — Read the Senior Engineer's Script

<details>
<summary>👉 <b>Click to view</b> — create <code>archive-logs.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0212
cat > ~/codekerdos/labs/0212/archive-logs.sh.tmp <<'SCRIPT_SH'
#!/usr/bin/env bash
# archive-logs.sh — packs log files older than N days into one .tar.gz in archive/,
# deletes the packed originals, and keeps only the newest 5 archives.
#
# Usage:   archive-logs.sh [-n] <log-dir> [days]
#   -n       dry run: show what would happen, change nothing
#   days     age limit in days (default 7)
# Exit:    0 OK · 1 error · 2 usage
set -euo pipefail

readonly KEEP=5
readonly LOG_FILE="$HOME/codekerdos/labs/0212/archive-logs.log"
DRY_RUN=no
TMP=""

log() {                       # log <LEVEL> <message…>: timestamped line to the screen and LOG_FILE
  local level=$1; shift
  echo "$(date '+%Y-%m-%d %H:%M:%S') [$level] $*" | tee -a "$LOG_FILE" >&2
}

die() {                       # die <message…>: log an error and stop with exit code 1
  log ERROR "$*"
  exit 1
}

usage() {
  echo "Usage: $(basename "$0") [-n] <log-dir> [days]" >&2
  exit 2
}

cleanup() {                   # runs on every exit (see trap below): never leave temp files behind
  if [ -n "$TMP" ]; then rm -f "$TMP" "$TMP.names"; fi
}
trap cleanup EXIT

archive_old_logs() {          # archive_old_logs <dir> <days>
  local dir=$1 days=$2 count archive
  TMP=$(mktemp)
  find "$dir" -maxdepth 1 -type f -name '*.log' -mtime +"$days" > "$TMP"
  count=$(wc -l < "$TMP" | tr -d ' ')
  if [ "$count" -eq 0 ]; then
    log INFO "nothing older than $days days in $dir"
    return 0
  fi
  archive="$dir/../archive/logs-$(date +%Y%m%d-%H%M%S).tar.gz"
  if [ "$DRY_RUN" = yes ]; then
    log INFO "DRY RUN: would archive $count file(s) into $(basename "$archive"):"
    sed 's/^/    /' "$TMP" >&2
    return 0
  fi
  mkdir -p "$dir/../archive"
  sed 's|.*/||' "$TMP" > "$TMP.names"                     # file names without the folder
  tar -czf "$archive" -C "$dir" -T "$TMP.names"           # -T: take the list of files from a file
  while read -r f; do rm -f -- "$f"; done < "$TMP"        # delete only what was archived
  log INFO "archived $count file(s) into $(basename "$archive")"
}

prune_archives() {            # prune_archives <archive-dir>: keep the newest $KEEP archives
  local adir=$1 old
  [ -d "$adir" ] || return 0
  old=$(ls -1t "$adir"/*.tar.gz 2>/dev/null | tail -n +$((KEEP + 1)) || true)
  [ -n "$old" ] || return 0
  if [ "$DRY_RUN" = yes ]; then log INFO "DRY RUN: would prune $(echo "$old" | wc -l | tr -d ' ') old archive(s)"; return 0; fi
  echo "$old" | while read -r f; do rm -f -- "$f"; log INFO "pruned old archive $(basename "$f")"; done
}

main() {
  if [ "${1:-}" = "-n" ]; then DRY_RUN=yes; shift; fi
  [ $# -ge 1 ] && [ $# -le 2 ] || usage
  local dir=$1 days=${2:-7}
  [ -d "$dir" ] || die "log folder '$dir' does not exist"
  case "$days" in ''|*[!0-9]*) die "days must be a whole number, got '$days'" ;; esac

  if [ -t 0 ]; then log INFO "started by $(id -un) in a terminal (dry run: $DRY_RUN)"
  else log INFO "started without a terminal, e.g. by cron (dry run: $DRY_RUN)"; fi
  archive_old_logs "$dir" "$days"
  prune_archives "$dir/../archive"
  log INFO "finished"
}

main "$@"
SCRIPT_SH
mv ~/codekerdos/labs/0212/archive-logs.sh.tmp ~/codekerdos/labs/0212/archive-logs.sh && chmod +x ~/codekerdos/labs/0212/archive-logs.sh
echo "✔ archive-logs.sh created in ~/codekerdos/labs/0212"
```

</details>

```bash
cd ~/codekerdos/labs/0212
less archive-logs.sh
```

Read it top to bottom (**Space** = next page, **q** = quit) and find each part:

| Part | What to notice |
|---|---|
| Header comment | What it does, how to call it, what the exit codes mean |
| `set -euo pipefail` · `readonly KEEP=5` | Strict mode; a constant that can't be changed by mistake |
| `log()` · `die()` · `usage()` | Every message goes through one function, with a timestamp, to the screen **and** `archive-logs.log` |
| `cleanup()` + `trap cleanup EXIT` | Whatever happens, the temp files are removed when the script ends |
| `archive_old_logs()` | `find … -mtime +7` picks the old files → `tar -czf` packs them → only then deletes them |
| `prune_archives()` | `ls -1t` (newest first) → `tail -n +6` = everything after the 5 newest → delete |
| `main "$@"` | The script's story in 10 lines; all arguments are passed to `main` |

✅ **Checkpoint:** you can say what each function does in one sentence.

---

### ⭐ Step 4 — Dry Run First, Then for Real

```bash
./archive-logs.sh
./archive-logs.sh -n logs
ls logs | wc -l
./archive-logs.sh logs
ls logs
ls archive
tar -tzf archive/*.tar.gz
./archive-logs.sh logs
cat archive-logs.log
```

**🔍 What happened:** without arguments you get the usage line (exit 2). The **dry run** listed the 6
files older than 7 days and changed nothing (still 13 files). The real run packed them into one archive
and deleted them; `tar -tzf` proves they're safely inside. The second run found nothing to do: safe to
run again. Everything is in `archive-logs.log`.

✅ **Checkpoint:** `DRY RUN: would archive 6 file(s)`; then `archived 6 file(s) into logs-<date>-<time>.tar.gz`;
`logs/` keeps 7 files (the last 6 days and `checkout.log`); the second run says `nothing older than 7 days`.

---

### ⭐ Step 5 — Add Your Own Function

> 🎫 **Ticket OB-2802 · from the platform lead:** "Log how much space the logs use before and after
> each run, so we can see the clean-up working."

Open the script with `vim archive-logs.sh`. 📝 Add this function **after** `usage()`:

```bash
disk_report() {               # disk_report <dir>: log how much space a folder uses
  log INFO "disk: $(du -sh "$1" | cut -f1) used by $1"
}
```

📝 In `main`, call it **twice**: once right before `archive_old_logs "$dir" "$days"` and once right after
`prune_archives …`:

```bash
  disk_report "$dir"
```

Test it with fresh logs:

```bash
./start-lab.sh
./archive-logs.sh logs
grep 'disk:' archive-logs.log | tail -2
```

<details>
<summary>✅ <b>Click to view</b> — answer: add <code>disk_report</code> and both calls without an editor (paste the whole block into your terminal)</summary>

```bash
cd ~/codekerdos/labs/0212
cat > disk_report.part <<'EOF'

disk_report() {               # disk_report <dir>: log how much space a folder uses
  log INFO "disk: $(du -sh "$1" | cut -f1) used by $1"
}
EOF
grep -q '^disk_report()' archive-logs.sh || awk -v part=disk_report.part '
  /^usage\(\)/                        { u = 1 }
  /^  archive_old_logs "\$dir" "\$days"$/ { print "  disk_report \"$dir\"" }
                                      { print }
  /^  prune_archives /                { print "  disk_report \"$dir\"" }
  u && /^}/                           { while ((getline l < part) > 0) print l; u = 0 }
' archive-logs.sh > archive-logs.sh.tmp && mv archive-logs.sh.tmp archive-logs.sh && chmod +x archive-logs.sh
rm -f disk_report.part
bash -n archive-logs.sh && grep -n 'disk_report' archive-logs.sh
```

`grep` shows 3 lines: the function, and the two calls in `main`, right before `archive_old_logs` and
right after `prune_archives`. Then run the test lines above.

</details>

✅ **Checkpoint:** two `disk:` lines, the second showing less space than the first (on some systems both
show the same small size; that's fine).

---

### ⭐ Step 6 — Schedule It With Cron

A **crontab** line is five time fields, then the command:

```text
┌───────── minute (0–59)
│ ┌─────── hour (0–23)
│ │ ┌───── day of month (1–31)
│ │ │ ┌─── month (1–12)
│ │ │ │ ┌─ day of week (0–6, 0 = Sunday)
│ │ │ │ │
30 2 * * *  /full/path/to/script.sh args >> /full/path/to/cron.log 2>&1
```

| Schedule | Meaning |
|---|---|
| `* * * * *` | Every minute (for testing only) |
| `30 2 * * *` | Every day at 02:30 |
| `*/15 * * * *` | Every 15 minutes |
| `0 9 * * 1-5` | 09:00, Monday to Friday |

Get the full paths you'll need, then open your crontab:

```bash
echo ~/codekerdos/labs/0212/archive-logs.sh
echo ~/codekerdos/labs/0212/logs
EDITOR=vim crontab -e
```

📝 Add this line at the bottom, with **your** full paths (from the `echo` lines), **every minute for
now**:

```text
* * * * * /home/<you>/codekerdos/labs/0212/archive-logs.sh /home/<you>/codekerdos/labs/0212/logs 7 >> /home/<you>/codekerdos/labs/0212/cron.log 2>&1
```

Save and exit, then:

```bash
crontab -l
./start-lab.sh
sleep 70
grep 'without a terminal' ~/codekerdos/labs/0212/archive-logs.log | tail -2
cat ~/codekerdos/labs/0212/cron.log
```

<details>
<summary>✅ <b>Click to view</b> — answer: install the cron line with your full paths, without an editor (paste into your terminal)</summary>

```bash
L=~/codekerdos/labs/0212
( crontab -l 2>/dev/null | grep -v 'labs/0212/archive-logs.sh'
  echo "* * * * * $L/archive-logs.sh $L/logs 7 >> $L/cron.log 2>&1" ) | crontab -
crontab -l
```

`~` is expanded by the shell, so the line in `crontab -l` has your real full paths (`/home/<you>/…`,
🍎 `/Users/<you>/…`). After the test, switch it to nightly:

```bash
crontab -l | sed 's|^\* \* \* \* \* \(.*labs/0212/archive-logs\.sh\)|30 2 * * * \1|' | crontab -
crontab -l
```

</details>

It works: now change `* * * * *` to **`30 2 * * *`** (`EDITOR=vim crontab -e`) so it runs nightly, and check
with `crontab -l`.

**🔍 Cron's rules**

| Rule | Why |
|---|---|
| **Full paths** for the script, its arguments and the log | Cron starts in your home folder with a tiny `PATH` (`/usr/bin:/bin`); it doesn't know where you `cd`'d |
| `>> cron.log 2>&1` | Cron has no screen; without this, output and errors are lost |
| Test with `* * * * *`, then set the real time | Don't wait until 02:30 to find a typo |

> 🍎 **Mac:** if nothing runs, check **System Settings → Privacy & Security → Full Disk Access** and add
> `/usr/sbin/cron`.

✅ **Checkpoint:** within about a minute `archive-logs.log` shows `started without a terminal, e.g. by
cron`; the final `crontab -l` shows the line starting with `30 2 * * *`.

---

### 🚀 Step 7 — Prove the Retention Rule  ·  *stretch*

> 🎫 **Ticket OB-2803 · from the platform lead:** "Prove it keeps only the newest 5 archives."

```bash
cd ~/codekerdos/labs/0212
seq -f '%02g' 1 7 | xargs -I{} touch -t 202612{}0000 archive/logs-202612{}-000000.tar.gz
ls archive | wc -l
./archive-logs.sh logs
ls archive
grep pruned archive-logs.log | tail -3
```

✅ **Checkpoint:** before: 8 or more archives; after: exactly **5**, the newest; the log has `pruned old
archive` lines.

---

### 🚀 Step 8 — The Same Job as a systemd Timer  ·  *stretch*

On systemd servers, a **timer** is the alternative to cron: the job's output goes to the journal, missed runs can
catch up after downtime, and `systemctl` shows when it last ran and when it runs next. (Linux with systemd only.)

```bash
L=~/codekerdos/labs/0212
sudo tee /etc/systemd/system/orbit-archive.service >/dev/null <<EOF
[Unit]
Description=Archive old Orbit Bazaar logs (lab 0212)

[Service]
Type=oneshot
User=$USER
ExecStart=$L/archive-logs.sh $L/logs 7
EOF
sudo tee /etc/systemd/system/orbit-archive.timer >/dev/null <<'EOF'
[Unit]
Description=Nightly Orbit Bazaar log archive (lab 0212)

[Timer]
OnCalendar=*-*-* 02:30:00
RandomizedDelaySec=5min
Persistent=true

[Install]
WantedBy=timers.target
EOF
systemd-analyze calendar '*-*-* 02:30:00'
sudo systemctl daemon-reload
sudo systemctl enable --now orbit-archive.timer
systemctl list-timers orbit-archive.timer --no-pager
sudo systemctl start orbit-archive.service
systemctl show orbit-archive.service -p Result -p ExecMainStatus
journalctl -u orbit-archive.service -n 5 --no-pager
```

| Line | Meaning |
|---|---|
| `Type=oneshot` | Runs to the end and exits; "active" only while it runs |
| `OnCalendar=*-*-* 02:30:00` | Every day at 02:30 (`systemd-analyze calendar` shows the next time). `daily`, `Mon *-*-* 09:00` also work |
| `RandomizedDelaySec=5min` | Spread the start over 5 minutes so 100 servers don't all hit storage at once |
| `Persistent=true` | If the server was off at 02:30, run once as soon as it's back |
| `enable --now` the **timer** | The timer starts the service; the service itself isn't enabled |

✅ **Checkpoint:** `Next elapse: … 02:30:00`; `list-timers` shows `orbit-archive.timer` with a `NEXT` time;
`Result=success`, `ExecMainStatus=0`; the journal shows the script's log lines and `Finished orbit-archive.service`.

---

## 🧪 Fix-it: "The Cron Job Never Runs"  ·  ~10 min

> 🎫 **Incident OB-2804:** "A teammate also scheduled the script. Their job has 'run' every minute for a
> week and never archived anything. There's no error anywhere they can see."

Add the teammate's line exactly as they wrote it (`EDITOR=vim crontab -e`, at the bottom):

```text
* * * * * archive-logs.sh codekerdos/labs/0212/logs 7 >> fixit-cron.log 2>&1
```

Wait a minute or two, then:

1. Where did `fixit-cron.log` end up? (`ls ~` might help.) Why there?
2. What does it say?
3. Why does `archive-logs.sh` work in your terminal but not in cron?
4. Fix it: remove the teammate's line (your correct line already does the job), and prove no new
   errors appear.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–4, with the commands</summary>

1. In your **home folder**: `ls ~` shows `fixit-cron.log`. Cron starts every job in your home folder, so
   the relative name `fixit-cron.log` is created there.
2. `/bin/sh: 1: archive-logs.sh: not found` (🍎 `archive-logs.sh: command not found`), once a minute.
3. In your terminal you `cd`'d to the lab folder and typed `./archive-logs.sh`. Cron's `PATH` is only
   `/usr/bin:/bin`, it doesn't look in the lab folder, and it doesn't start there: the script name, the
   log folder `codekerdos/labs/0212/logs` and the log file are all **relative**.
4. ```bash
   crontab -l | grep -v 'fixit-cron.log' | crontab -
   crontab -l
   wc -l ~/fixit-cron.log; sleep 70; wc -l ~/fixit-cron.log
   ```
   `crontab -l` shows only your line with full paths, and the line count of `~/fixit-cron.log` stays the
   same after a minute: no new errors. Then `rm ~/fixit-cron.log`. Rule: **full paths everywhere in
   cron**, and always redirect output to a log you'll actually read.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0212/incident.md <<'EOF'
Symptom: <what the teammate saw, and what fixit-cron.log says>
Cause:   <why the job failed in cron but not in the terminal>
Fix:     <what you changed in the crontab, and how you proved it>
EOF
vim ~/codekerdos/labs/0212/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0212/incident.md <<'EOF'
Symptom: the teammate's cron job "ran" every minute but never archived anything; fixit-cron.log appeared in my home folder and said "/bin/sh: 1: archive-logs.sh: not found" every minute
Cause:   cron starts jobs in the home folder with PATH=/usr/bin:/bin, so the relative script name archive-logs.sh, the relative log folder and the relative fixit-cron.log all pointed to the wrong place; in the terminal it worked because I was in the lab folder
Fix:     removed the teammate's line with crontab -l | grep -v fixit-cron.log | crontab -; crontab -l shows only my line with full paths, and fixit-cron.log gets no new lines
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0212/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Every unattended script starts with `set -euo pipefail`, logs with timestamps, has a dry-run mode and a
  `trap` clean-up, and lives in Git with a review.
- Log clean-up is usually done by **logrotate**; scripts like yours handle app-specific data (exports,
  backups, uploads).
- Cron jobs write to a log **and** report failures to monitoring (an exit code that alerts, or a
  "heartbeat" ping), because a job that silently stops is the worst kind of failure.
- On servers with systemd, **timers** are an alternative to cron; in Kubernetes the same idea is a
  **CronJob** (Phase 6); in AWS, **EventBridge Scheduler** (Phase 3).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Run it **after** the Fix-it, while your own cron line is still in the crontab:

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0212
cat > ~/codekerdos/labs/0212/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0212 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0212/verify-result.txt for submission.
# Works on Ubuntu (WSL2 or EC2) and on macOS.
set -u
LAB=0212; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
S="$DIR/archive-logs.sh"; L="$DIR/archive-logs.log"
CT=$(crontab -l 2>/dev/null || true)
c_strict()   { [ -x "$S" ] && bash -n "$S" && grep -q '^set -euo pipefail' "$S"; }
c_func()     { grep -qE '^disk_report\(\) *\{' "$S" && [ "$(grep -cE '^[[:space:]]+disk_report "\$dir"' "$S")" -ge 2 ] && grep -q 'disk: ' "$L"; }
c_runs()     { grep -q 'DRY RUN: would archive' "$L" && grep -q 'archived [0-9]* file' "$L"; }
c_archived() { [ -z "$(find "$DIR/logs" -name '*.log' -mtime +7)" ] && [ -n "$(find "$DIR/logs" -name 'checkout-*.log')" ] && ls "$DIR"/archive/*.tar.gz >/dev/null 2>&1; }
c_cronline() { printf '%s\n' "$CT" | grep -v '^#' | grep -qE '[[:space:]][^[:space:]]+/codekerdos/labs/0212/archive-logs\.sh[[:space:]]+[^[:space:]]+/codekerdos/labs/0212/logs'; }
c_cronran()  { grep -q 'started without a terminal' "$L"; }
c_norel()    { ! printf '%s\n' "$CT" | grep -v '^#' | grep -qE '^([^[:space:]]+[[:space:]]+){5}archive-logs\.sh'; }
c_incident() { incident "$DIR/incident.md"; }
c_timer()    { [ "$(systemctl is-enabled orbit-archive.timer 2>/dev/null)" = enabled ] && [ "$(systemctl show orbit-archive.service -p Result --value)" = success ] \
               && [ "$(systemctl show orbit-archive.service -p ExecMainStartTimestampMonotonic --value)" != 0 ]; }
c_prune()    { [ "$(ls "$DIR"/archive/*.tar.gz 2>/dev/null | wc -l | tr -d ' ')" -le 5 ] && grep -q 'pruned old archive' "$L"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "archive-logs.sh: executable, strict mode, syntax OK" "Step 3: paste the Click to view block; bash -n archive-logs.sh" c_strict
check 15 core    "disk_report() defined, called twice, logged"         "Step 5: add the function and two calls inside main" c_func
check 10 core    "Dry run and a real run in archive-logs.log"          "Step 4: ./archive-logs.sh -n logs, then ./archive-logs.sh logs" c_runs
check 15 core    "Old logs archived; recent logs kept"                 "Step 4: ./archive-logs.sh logs" c_archived
check 15 core    "Crontab: your line with full paths"                  "Step 6: EDITOR=vim crontab -e, full paths from echo" c_cronline
check 10 core    "A run by cron is in the log"                         "Step 6: test with * * * * * and wait a minute" c_cronran
check 5  core    "No relative archive-logs.sh line left in crontab"    "Fix-it: delete the teammate's line" c_norel
check 20 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 10 stretch "Only 5 archives kept; pruning logged"                "Step 7" c_prune
check 10 stretch "orbit-archive.timer enabled; service ran OK"        "Step 8 (Linux with systemd)" c_timer
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0212/verify.sh.tmp ~/codekerdos/labs/0212/verify.sh && chmod +x ~/codekerdos/labs/0212/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0212/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0212/verify.sh
```

| Check | Points |
|---|---|
| Script: strict mode, syntax OK, your `disk_report` function defined and called twice | 25 |
| Dry run and real runs logged; old logs archived, recent ones kept | 25 |
| Crontab: your line with full paths; a run by cron logged; no relative line left | 30 |
| `incident.md` complete | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0212/verify-result.txt`
2. `archive-logs.sh` (with your function) and `incident.md`
3. The output of `crontab -l`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor instead of pasted into the terminal | Paste the whole block into the terminal, then run `~/codekerdos/labs/0212/verify.sh` |
| `crontab -e` asks you to choose an editor | First time on Ubuntu | Always use `EDITOR=vim crontab -e` (or choose `vim.basic` when asked) |
| Nothing in `archive-logs.log` after two minutes | cron isn't running, or the line has a typo | `systemctl is-active cron` (Linux); `crontab -l`; check `cron.log`; `grep CRON /var/log/syslog \| tail` (EC2) |
| WSL: cron jobs stop when you close Ubuntu | WSL shuts down when no terminal is open | Keep a terminal open while testing; real servers don't have this problem |
| `syntax error` after adding `disk_report` | The function was pasted inside another function, or a `}` is missing | Put it **after** `usage() { … }`, as its own block; `bash -n archive-logs.sh` checks syntax |
| `disk: … used by logs` never appears | The calls were added outside `main`, or before `local dir=…` | Add `disk_report "$dir"` **inside** `main`, after the `local` line |
| 🍎 Cron runs but `Operation not permitted` in `cron.log` | macOS privacy protection | Full Disk Access for `/usr/sbin/cron` (Step 6 note) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`, remove the lab's cron lines and the stray log:

```bash
crontab -l | grep -v 'archive-logs.sh' | crontab -
crontab -l
rm -f ~/fixit-cron.log
sudo systemctl disable --now orbit-archive.timer 2>/dev/null; sudo rm -f /etc/systemd/system/orbit-archive.{service,timer}
sudo systemctl daemon-reload 2>/dev/null; true
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- `set -euo pipefail`: stop on errors, on unset variables, and on failures inside pipes.
- Functions (`name() { local …; }`) give a script structure; `main "$@"` at the bottom tells its story.
- Log through one function, with timestamps, to a file. Fail through one function (`die`) with a clear
  message and a non-zero exit code.
- `trap cleanup EXIT` always runs; dry-run (`-n`) before anything destructive.
- Crontab: `min hour day month weekday command`. In cron, use **full paths**, redirect `>> log 2>&1`, and test
  with `* * * * *` first.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- `getopts` for parsing many options
- `logrotate` (lab 0208), and timers in depth (`OnBootSec`, `systemd-run --on-calendar`)
- Locking (`flock`) so two runs of the same job never overlap

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Bash manual: The Set builtin](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html) · [Shell functions](https://www.gnu.org/software/bash/manual/html_node/Shell-Functions.html)
- `man 5 crontab` · `man find` · `man tar`
- [crontab.guru](https://crontab.guru/) (check what a schedule means)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** 🏗️ [0213 — Mini Project 1: A System Monitor With Alerts](0213-mini-project-1-system-monitor.md)
