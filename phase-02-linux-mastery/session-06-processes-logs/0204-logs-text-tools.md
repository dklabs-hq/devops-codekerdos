# 0204 — Logs and Text Tools: Find the Incident in 2,400 Lines

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Linux Mastery | 6 · Processes, Services & Logs | ⭐ Core 55 min · 🚀 Stretch 10 min | 🟢 Free | `grep`, `awk`, `cut`, `sort`, `uniq`, `wc`, `head`, `tail`, `tee` on Ubuntu or macOS |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

When something breaks, the answer is almost always in a **log**, a plain text file with one line per
event. Linux gives you small tools that each do **one** job, and the **pipe** `|` joins them into an
answer in seconds. Engineers who are fluent with these tools find an incident's cause while others are
still scrolling.

| Tool | One job |
|---|---|
| `grep` | Keep the lines that match a pattern |
| `awk '{print $9}'` / `cut` | Keep certain **fields** (columns) of each line |
| `sort` | Put lines in order (`-n` numbers, `-r` reverse, `-k` by a column) |
| `uniq -c` | Count identical **neighbouring** lines (so `sort` first) |
| `wc -l` | Count lines |
| `head` / `tail` | First / last lines; `tail -f` follows a growing file |
| `>` `>>` `2>` `tee` | Send output to a file: overwrite, append, errors only, file **and** screen |

![A pipeline: access.log flows through awk to take the status field, sort, uniq -c and sort -rn to give counts per status; a log line split into fields $1 IP, $4 time, $6-$7 method and path, $9 status, $10 bytes, $11 seconds](images/0204-pipes-fields.svg)

### Your scenario

> 🎫 **Ticket OB-2401 · from the on-call engineer:** "Yesterday (20 Dec) customers complained about
> failed payments in the afternoon, and the site felt slow in the morning. Here's the web server's
> access log. I need facts for the incident review: what failed, when, how often, and who was hitting
> us."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Read a web-server log line and name its fields
- Filter lines with `grep` (`-c`, `-v`, `-i`, `-E`) and fields with `awk` and `cut`
- Count and rank with `sort | uniq -c | sort -rn`
- Chain tools with pipes to answer real questions in one line
- Use redirection (`>`, `>>`, `2>`, `2>&1`) and `tee`
- Follow a live log with `tail -f`, and find the system's own logs

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0203](0203-processes-signals-services.md) done | You've seen `journalctl` |
| A terminal | Ubuntu (WSL2 or EC2) or macOS: this lab works on all of them |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0204
cat > ~/codekerdos/labs/0204/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0204 — Start here. Generates one day of Orbit Bazaar web-server logs (the same for everyone)
# and a script that writes live traffic. Safe to run again: it regenerates the logs only.
set -euo pipefail
W="$HOME/codekerdos/labs/0204"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
pkill -f "$W/live-traffic.sh" 2>/dev/null || true
SEED=2026
rnd() { SEED=$(( (SEED * 1103515245 + 12345) % 2147483648 )); R=$(( SEED / 65536 % ${1:-1000} )); }
IPS=(203.0.113.10 203.0.113.11 203.0.113.12 203.0.113.25 203.0.113.31 203.0.113.45 203.0.113.52 203.0.113.67 203.0.113.80 203.0.113.99 198.51.100.4 198.51.100.9 198.51.100.23 198.51.100.40 198.51.100.61)
PATHS=(/ /cart /checkout /static/app.js /static/logo.png "/search?q=bottle" "/search?q=coffee")
SCAN=(/wp-login.php /.env /admin.php)
{
i=0
while [ "$i" -lt 2400 ]; do
  t=$(( i * 36 )); h=$(( t / 3600 )); m=$(( t % 3600 / 60 )); s=$(( t % 60 ))
  printf -v TS '20/Dec/2026:%02d:%02d:%02d +0530' "$h" "$m" "$s"
  rnd ${#IPS[@]}; IP=${IPS[$R]}
  rnd 100
  if [ "$R" -lt 30 ]; then rnd 600; P="/product/$((R + 1))"; else rnd ${#PATHS[@]}; P=${PATHS[$R]}; fi
  ST=200; rnd 10000; B=$((R + 180)); rnd 400; printf -v RT '0.%03d' "$((R + 20))"; M=GET
  if [ "$h" -eq 14 ] && [ $((i % 2)) -eq 0 ]; then P=/checkout; fi
  case "$P" in /static/*) rnd 4; [ "$R" -eq 0 ] && ST=304 ;; /checkout) M=POST ;; esac
  if [ "$h" -ge 9 ] && [ "$h" -le 10 ]; then IP=198.51.100.77; P="/search?q=deal$((i % 50))"; M=GET; ST=200; RT=0.012; fi
  if [ "$h" -eq 14 ] && [ "$P" = /checkout ]; then rnd 10; if [ "$R" -lt 7 ]; then ST=500; printf -v RT '5.%03d' "$((i % 900))"; B=$((180 + i % 7)); fi; fi
  if [ $((i % 97)) -eq 13 ]; then IP=192.0.2.66; rnd 3; P=${SCAN[$R]}; M=GET; ST=404; B=153; RT=0.004; fi
  if [ $((i % 211)) -eq 5 ]; then ST=502; RT=3.001; fi
  echo "$IP - - [$TS] \"$M $P HTTP/1.1\" $ST $B $RT"
  i=$((i + 1))
done
} > access.log
ok "access.log: $(wc -l < access.log | tr -d ' ') requests from 20 Dec 2026"

cat > live-traffic.sh <<'EOF_SH'
#!/usr/bin/env bash
# live-traffic.sh — appends a new request to live.log every half second (Ctrl+C or kill to stop).
cd "$(dirname "$0")"
n=0
while true; do
  n=$((n + 1)); ST=200; P=/; [ $((n % 4)) -eq 0 ] && { ST=500; P=/checkout; }
  echo "203.0.113.$((n % 50)) - - [$(date '+%d/%b/%Y:%H:%M:%S %z')] \"GET $P HTTP/1.1\" $ST 512 0.0$((n % 9))1" >> live.log
  sleep 0.5
done
EOF_SH
chmod +x live-traffic.sh
ok "live-traffic.sh (writes live.log for the tail -f step)"
echo "READY — your files are in $W"
START_SH
mv ~/codekerdos/labs/0204/start-lab.sh.tmp ~/codekerdos/labs/0204/start-lab.sh && chmod +x ~/codekerdos/labs/0204/start-lab.sh && ~/codekerdos/labs/0204/start-lab.sh
```

</details>

✅ **Checkpoint:** `access.log: 2400 requests from 20 Dec 2026`.

---

### ⭐ Step 1 — Read One Line

```bash
cd ~/codekerdos/labs/0204
wc -l access.log
head -3 access.log
tail -2 access.log
```

A line, split into the **fields** `awk` sees (separated by spaces):

```text
203.0.113.80 - - [20/Dec/2026:14:58:48 +0530] "POST /checkout HTTP/1.1" 500 180 5.598
     $1      $2 $3          $4           $5      $6      $7      $8      $9  $10  $11
   client IP           date and time            method  path           status bytes seconds
```

| Status | Meaning |
|---|---|
| `2xx` (200) | OK |
| `3xx` (304) | Not modified / redirect |
| `4xx` (404) | The **client** asked for something wrong or missing |
| `5xx` (500, 502) | The **server** failed: this is what wakes people up |

> 💡 For a long file, `less access.log` lets you scroll (**Space**, **b**, `/text` to search, **q** to
> quit).

✅ **Checkpoint:** `2400 access.log`; you can point at the IP, time, path, status and seconds in a line.

---

### ⭐ Step 2 — Filter With `grep`

```bash
grep '/checkout' access.log | head -3
grep -c '/checkout' access.log
grep -c '"POST' access.log
grep -v '/static/' access.log | wc -l
grep -iE 'wp-login|\.env|admin' access.log | head -3
```

| Option | Meaning |
|---|---|
| `-c` | **C**ount matching lines |
| `-v` | In**v**ert: lines that do **not** match |
| `-i` | Ignore upper/lower case |
| `-E` | Extended patterns: `a\|b` = a or b; `\.` = a real dot |

**🔍 What you found:** the last command shows requests for `/wp-login.php`, `/.env` and `/admin.php`.
Orbit Bazaar has none of those pages: these are **scanners** looking for weak sites.

✅ **Checkpoint:** you get a count of checkout requests; the last command shows lines from `192.0.2.66`
with status `404`.

---

### ⭐ Step 3 — Count by Field: The Classic Pipeline

```bash
awk '{print $9}' access.log | head -5
awk '{print $9}' access.log | sort | uniq -c
awk '{print $9}' access.log | sort | uniq -c | sort -rn
```

Build it up one tool at a time and watch what each step adds:

| Stage | Output |
|---|---|
| `awk '{print $9}'` | Only the status of each line: `200`, `200`, `304`, … |
| `\| sort` | Identical statuses next to each other |
| `\| uniq -c` | Each status once, with its count |
| `\| sort -rn` | Biggest count first (**r**everse, **n**umeric) |

> 💡 `cut -d' ' -f9 access.log` does the same as `awk '{print $9}'` here. `awk` is safer when the number of
> spaces varies.

✅ **Checkpoint:**

```text
   2228 200
     99 304
     36 500
     25 404
     12 502
```

---

### ⭐ Step 4 — Who Is Hitting Us?

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -5
```

The top IP is far ahead of the others. Find out what it did, and when:

```bash
grep '^198.51.100.77 ' access.log | head -3
grep '^198.51.100.77 ' access.log | cut -d: -f2 | sort | uniq -c
```

**🔍 What `cut -d: -f2` did:** split each line at every `:` and keep the 2nd piece, which is the
**hour** (`[20/Dec/2026` `:` **`09`** `:` `00` …).

✅ **Checkpoint:** `198.51.100.77` made `198` requests, all to `/search`, all between `09` and `10`: a
**bot** scraping prices, which explains the slow morning.

---

### ⭐ Step 5 — The Afternoon Incident

```bash
awk '$9 >= 500' access.log | wc -l
awk '$9 >= 500' access.log | cut -d: -f2 | sort | uniq -c | sort -rn | head -3
awk '$9 >= 500 {print $7}' access.log | sort | uniq -c | sort -rn
sort -k11 -rn access.log | head -5
```

**🔍 New ideas**

| Part | Meaning |
|---|---|
| `awk '$9 >= 500'` | Keep lines whose **9th field** is 500 or more: every 5xx, exact, no false matches |
| `awk '… {print $7}'` | …and print only the path |
| `sort -k11 -rn` | Sort by the 11th field (seconds), biggest first |

✅ **Checkpoint:** 48 server errors in total; hour `14` has 37 of them; almost all are on `/checkout`;
the slowest requests are `POST /checkout` taking about **5.6 seconds** and failing with `500`. Payments
were timing out between 14:00 and 15:00.

---

### ⭐ Step 6 — Write the Report: Redirection

```bash
echo "Orbit Bazaar access log report — 20 Dec 2026" > report.txt
echo "Total requests: $(wc -l < access.log)" >> report.txt
echo "== Requests by status ==" >> report.txt
awk '{print $9}' access.log | sort | uniq -c | sort -rn >> report.txt
echo "== Top 5 IPs ==" >> report.txt
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -5 >> report.txt
echo "== Server errors (5xx) by hour ==" >> report.txt
awk '$9 >= 500' access.log | cut -d: -f2 | sort | uniq -c | sort -rn | head -3 >> report.txt
echo "== 5 slowest requests ==" >> report.txt
sort -k11 -rn access.log | head -5 | tee -a report.txt
cat report.txt
```

Now see where **errors** go:

```bash
grep 'checkout' access.log no-such-file.log > found.txt
grep 'checkout' access.log no-such-file.log > found.txt 2> errors.txt
cat errors.txt
grep 'checkout' access.log no-such-file.log > all.txt 2>&1
tail -1 all.txt
```

**🔍 Redirection**

| Syntax | Meaning |
|---|---|
| `cmd > file` | Normal output (**stdout**) into the file, **overwriting** it |
| `cmd >> file` | Append to the file |
| `cmd 2> file` | **Error** output (**stderr**) into the file |
| `cmd > file 2>&1` | Both outputs into the same file (`2>&1` = "errors go where output goes") |
| `cmd \| tee -a file` | Show on screen **and** append to the file |
| `$(cmd)` | Put a command's output inside another command |

✅ **Checkpoint:** the first `grep` printed `No such file or directory` on the screen even though
output went to a file; with `2>`, the error is in `errors.txt` instead; `report.txt` has every
section.

---

### ⭐ Step 7 — Live Logs and System Logs

Start the live traffic, then **follow** it:

```bash
./live-traffic.sh &
tail -f live.log
```

Watch for 10 seconds, press **Ctrl+C**, then follow only the errors:

```bash
tail -f live.log | grep --line-buffered ' 500 '
```

Press **Ctrl+C**, and stop the traffic:

```bash
kill %1
```

Now the system's own logs. Write two lines into the journal yourself (scripts do this with `logger`), then find them
again with the filters you'll use in every incident:

```bash
logger -t orbit-deploy "release 2.6.1 started"
logger -t orbit-deploy -p user.err "release 2.6.1 failed: health check timed out"
journalctl -t orbit-deploy --since "10 min ago" --no-pager
journalctl -t orbit-deploy -p err --no-pager
journalctl -b -p warning -n 10 --no-pager
journalctl --list-boots --no-pager | tail -3
ls /var/log
```

| Option | Meaning |
|---|---|
| `logger -t <tag> -p <facility.level> "msg"` | Send a line to the system log, tagged, with a priority (`info`, `warning`, `err`, `crit` …) |
| `-t <tag>` / `-u <unit>` | Only lines with this tag (identifier) / from this systemd unit |
| `-p err` | This priority **and worse** (`err`, `crit`, `alert`, `emerg`) |
| `-b` / `-b -1` | Since this boot / during the previous boot: "what happened before it crashed?" |
| `--since "10 min ago"` · `--since 09:00 --until 09:30` | A time window |

> 🍎 **Mac:** no `journalctl`; `logger` works and `log show --last 2m --predicate 'process == "logger"'` finds the lines.

**🔍 What `tail -f` does:** keeps the file open and prints new lines as they're written: the classic way
to watch a service during a deploy. `--line-buffered` makes `grep` print each match at once instead of
waiting to fill a buffer.

✅ **Checkpoint:** new lines appear every half second; the filtered view shows only `500` lines; the journal shows both
`orbit-deploy` lines, `-p err` only the `failed` one, and `-b -p warning` lists this boot's warnings and errors.

---

### 🚀 Step 8 — Alerts and Scanners  ·  *stretch*

> 🎫 **Ticket OB-2402 · from security:** "Save every live 500 to an alerts file, and give me the list of
> IPs with more than 5 'not found' requests, so we can block them."

```bash
./live-traffic.sh &
timeout 10 tail -f live.log | grep --line-buffered ' 500 ' | tee -a alerts.txt
kill %1
awk '$9 == 404 {print $1}' access.log | sort | uniq -c | awk '$1 > 5' > scanners.txt
cat scanners.txt
```

> 🍎 **Mac:** there's no `timeout`; leave out `timeout 10`, wait 10 seconds, then press **Ctrl+C**.

✅ **Checkpoint:** `alerts.txt` has several `500` lines; `scanners.txt` shows `25 192.0.2.66`.

---

## 🧪 Fix-it: "The Report Says 43 Errors, Monitoring Says 36"  ·  ~5 min

> 🎫 **Incident OB-2403:** "A teammate counted HTTP 500 errors with `grep -c 500 access.log` and wrote
> 43 in the incident review. Monitoring counted 36. Who's right?"

```bash
grep -c 500 access.log
awk '$9 == 500' access.log | wc -l
grep 500 access.log | awk '$9 != 500' | head -5
```

1. Look at the lines from the last command. Where does `500` appear in them?
2. Why does `grep 500` count them?
3. Which number goes in the incident review, and which command should the team use?

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. Not in the status field: in the byte count (`1500`, `5004`), in a path (`/product/500`) or in a time
   (`0.500`).
2. `grep 500` matches the text `500` **anywhere** in a line. Those 7 lines (43 − 36) aren't errors.
3. **36** goes in the review. The team should use `awk '$9 == 500' access.log | wc -l`, which compares only
   the **status field** (field 9). Rule: match the **field**, not the text.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0204/incident.md <<'EOF'
Symptom: <the two different numbers>
Cause:   <why grep counted too many>
Fix:     <the right command, and the right number>
EOF
vim ~/codekerdos/labs/0204/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0204/incident.md <<'EOF'
Symptom: grep -c 500 access.log said 43 HTTP 500 errors, but monitoring and awk '$9 == 500' access.log | wc -l said 36
Cause:   grep 500 matches the text 500 anywhere in a line (byte counts like 1500, paths like /product/500, times like 0.500), so 7 lines that are not errors were counted; the right number is 36
Fix:     count the status field only with awk: awk '$9 == 500' access.log | wc -l prints 36, and 36 goes in the incident review
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0204/incident.md && grep -c awk ~/codekerdos/labs/0204/incident.md
```

The commands print `3`, then `2`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Logs from every server are shipped to one place (CloudWatch Logs in Phase 3, or tools like Grafana Loki
  and the ELK stack) where you search them with queries that work like `grep` and `awk`.
- These same one-liners are still how engineers answer the first questions in an incident, on the box,
  in seconds.
- Logs are **rotated** (compressed and removed after some days) so they don't fill the disk: `ls
  /var/log` shows files like `syslog.1` and `syslog.2.gz`.
- Logs never contain passwords or full card numbers; if they do, that's a security incident (lab 0105).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0204
cat > ~/codekerdos/labs/0204/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0204 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0204/verify-result.txt for submission.
# Works on Ubuntu (WSL2 or EC2) and on macOS.
set -u
LAB=0204; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
L="$DIR/access.log"; R="$DIR/report.txt"
TOTAL=$(wc -l < "$L" | tr -d ' ')
TOPIP=$(awk '{print $1}' "$L" | sort | uniq -c | sort -rn | head -1 | awk '{print $2}')
PEAK=$(awk '$9 >= 500' "$L" | cut -d: -f2 | sort | uniq -c | sort -rn | head -1 | awk '{print $1" "$2}')
SLOW=$(sort -k11 -rn "$L" | head -1 | awk '{print $11}')
N500=$(awk '$9 == 500' "$L" | wc -l | tr -d ' ')
c_total()    { grep -q "Total requests: $TOTAL" "$R"; }
c_status()   { grep -qE "^ *$N500 500$" "$R" && grep -qE '^ *[0-9]+ 200$' "$R"; }
c_topip()    { grep -qE "^ *[0-9]+ $TOPIP$" "$R"; }
c_peak()     { grep -qE "^ *$PEAK$" "$R"; }
c_slow()     { grep -q " $SLOW$" "$R"; }
c_stderr()   { grep -qi 'no such file' "$DIR/errors.txt"; }
c_incident() { incident "$DIR/incident.md"; }
c_number()   { grep -E '^(Fix|Cause):' "$DIR/incident.md" | grep -q "$N500" && grep -q "awk" "$DIR/incident.md"; }
c_stretch()  { [ "$(grep -c ' 500 ' "$DIR/alerts.txt")" -ge 3 ] && grep -q '192.0.2.66' "$DIR/scanners.txt"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "report.txt: total requests ($TOTAL)"                "Step 6: echo \"Total requests: \$(wc -l < access.log)\" >> report.txt" c_total
check 10 core    "report.txt: requests by status"                    "Step 6: awk '{print \$9}' … | sort | uniq -c | sort -rn >> report.txt" c_status
check 10 core    "report.txt: top IP ($TOPIP)"                        "Step 6: the Top 5 IPs pipeline" c_topip
check 10 core    "report.txt: peak 5xx hour"                         "Step 6: 5xx by hour with cut -d: -f2" c_peak
check 10 core    "report.txt: the slowest request ($SLOW s)"          "Step 6: sort -k11 -rn … | head -5 | tee -a report.txt" c_slow
check 10 core    "errors.txt holds the error message (2>)"           "Step 6: grep … 2> errors.txt" c_stderr
check 20 core    "incident.md has Symptom, Cause and Fix"            "Fix-it: fill in all three lines" c_incident
check 20 core    "incident.md gives the right count ($N500) and awk"  "Fix-it: the right command uses awk on the status field" c_number
check 10 stretch "alerts.txt has live 500s; scanners.txt"            "Step 8" c_stretch
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0204/verify.sh.tmp ~/codekerdos/labs/0204/verify.sh && chmod +x ~/codekerdos/labs/0204/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0204/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0204/verify.sh
```

| Check | Points |
|---|---|
| `report.txt`: total, statuses, top IP, peak error hour, slowest request | 50 |
| Redirection: `errors.txt` holds the error message | 10 |
| `incident.md` with the right number | 20 + 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0204/verify-result.txt`
2. `report.txt` and `incident.md` from `~/codekerdos/labs/0204`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor instead of pasted into the terminal | Paste the whole block into the terminal, then run `~/codekerdos/labs/0204/verify.sh` |
| `uniq -c` shows the same status many times | Input not sorted: `uniq` only merges **neighbouring** lines | Always `sort` before `uniq -c` |
| `sort -rn` puts `9` above `10` | You used `sort -r` without `-n` (text order) | Use `-n` for numbers |
| `report.txt` only has the last section | You used `>` instead of `>>` | `>` overwrites; rebuild the report with `>>` after the first line |
| `tail -f` never ends | That's what it does | **Ctrl+C** |
| `kill %1: no such job` | `live-traffic.sh` was started in another terminal | `pkill -f live-traffic.sh` |
| 🍎 `timeout: command not found` | macOS has no `timeout` | Leave it out and press **Ctrl+C** after 10 seconds |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

```bash
pkill -f "$HOME/codekerdos/labs/0204/live-traffic.sh" 2>/dev/null; rm -f ~/codekerdos/labs/0204/live.log
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A log line is **fields**. Know them, and use `awk '{print $N}'` or `cut -d -f` to pick them.
- `grep` filters lines (`-c` count, `-v` invert, `-i` case, `-E` alternatives). Match **fields** with
  `awk '$9 == 500'` when the pattern could appear elsewhere in the line.
- **`sort | uniq -c | sort -rn | head`** answers "what's most common?" for anything.
- `>` overwrite, `>>` append, `2>` errors, `2>&1` both, `tee` screen and file, `$(…)` command output
  inside a command.
- `tail -f` follows a live log; `journalctl` and `/var/log` hold the system's logs. Narrow the journal with `-u`/`-t`,
  `-p err`, `-b` and `--since`; scripts write to it with `logger -t`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- `sed` for editing streams (you met it in lab 0105), and more of `awk` (sums, averages, `printf`)
- Regular expressions in depth
- Log rotation with `logrotate`: lab 0208

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [GNU grep](https://www.gnu.org/software/grep/manual/grep.html) · [GNU awk: getting started](https://www.gnu.org/software/gawk/manual/html_node/Getting-Started.html)
- [GNU coreutils: sort, uniq, cut, wc, head, tail, tee](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [Bash manual: Redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 6 notes](notes-session-06.md) · [Session 6 quiz](quiz-session-06.md)
