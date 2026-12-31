# 0210 — "The Site Is Down": A Troubleshooting Ladder

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Linux Mastery | 9 · Networking & First Scripts | ⭐ Core 30 min · 🚀 Stretch 10 min | 🟢 Free | `getent`, `ping`, `nc`, `ss`, `curl`, `tail`, `sudo` on Ubuntu or macOS |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

"The site is down" is the most common ticket in operations, and it has many causes. Engineers who
guess ("restart it!") waste time and sometimes make it worse. Engineers who **climb a ladder**, one
rung at a time from the bottom, find the cause in minutes, because each rung rules out everything below
it.

| Rung | Question | Command | What failure looks like |
|---|---|---|---|
| **1 · Name** | Does the name resolve to the right IP? | `getent hosts <name>` · `grep <name> /etc/hosts` | `Could not resolve host` (curl exit 6), or a **wrong** IP |
| **2 · Reach** | Can I reach that IP? | `ping -c 2 <ip>` | Timeouts (curl exit 28) |
| **3 · Port** | Is anything listening on that port? | `nc -zv <ip> <port>` · `ss -tlnp` | `Connection refused` (curl exit 7) |
| **4 · Process** | Is the right program running, with the right config? | `./shop.sh status` · `pgrep -af <name>` | Not running, or running on another port |
| **5 · HTTP** | What does it answer? | `curl -i <url>` | `404`, `500`, `502` |
| **6 · Logs** | What does the program say? | `tail <log>` · `journalctl -u <svc>` | Errors explaining the status |

![A six-rung ladder from Name at the bottom through Reach, Port, Process and HTTP to Logs at the top, each with its command and its typical error message](images/0210-troubleshooting-ladder.svg)

> 💡 **The `curl` error tells you where to start:** exit 6 → rung 1; exit 28 (timeout) → rung 2; exit 7
> (refused) → rungs 3–4; an HTTP status → rungs 5–6.

### Your scenario

> 🎫 **Ticket OB-2601 · from the on-call lead:** "This week you're on call for the shop at
> `http://shop.orbit.test:8226`. Five tickets will come in. For each one: find the rung, fix the cause,
> prove it, and log it."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Troubleshoot bottom-up: name → reach → port → process → HTTP → logs
- Map `curl` errors (exit 6, 7, 28; HTTP 404) to the failing layer
- Use `/etc/hosts` and explain why `dig` ignores it
- Tell "connection refused" from "timeout", and what each means
- Fix each fault at its cause, prove it, and write a short incident record

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0209](0209-networking-toolkit.md) done | You know `dig`, `ss`, `nc` and `curl -v` |
| `sudo` | To edit `/etc/hosts` (WSL, EC2 or Mac) |

> 🍎 **Mac:** works on your Mac. Use `dscacheutil -q host -a name shop.orbit.test` instead of `getent
> hosts`, and `netstat -an -p tcp | grep LISTEN` instead of `ss`. After editing `/etc/hosts`, run `sudo
> dscacheutil -flushcache` if a change doesn't show at once.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0210
cat > ~/codekerdos/labs/0210/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0210 — Start here. Creates the shop, its control script, a site checker and the incident
# generator. Safe to run again: it resets the shop's config and restarts it (it never edits /etc/hosts).
set -euo pipefail
W="$HOME/codekerdos/labs/0210"; mkdir -p "$W/site" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
[ -x shop.sh ] && ./shop.sh stop >/dev/null 2>&1 || true
printf '<!DOCTYPE html><html><head><meta charset="utf-8"><title>Orbit Bazaar</title></head><body><h1>🛒 Orbit Bazaar is up</h1></body></html>\n' > site/index.html
printf 'PORT=8226\nDOCROOT=site\n' > shop.conf

cat > shop.sh <<'EOF_SH'
#!/usr/bin/env bash
# shop.sh start|stop|restart|status — controls the Orbit Bazaar shop using the settings in shop.conf
cd "$(dirname "$0")"
. ./shop.conf
running() { [ -f shop.pid ] && kill -0 "$(cat shop.pid)" 2>/dev/null; }
case "${1:-}" in
  start)   if running; then echo "shop already running (process $(cat shop.pid))"; exit 0; fi
           nohup python3 -m http.server "$PORT" --bind 127.0.0.1 --directory "$DOCROOT" >> shop.log 2>&1 &
           echo $! > shop.pid; sleep 1; echo "▶ shop started on 127.0.0.1:$PORT serving $DOCROOT/ (process $(cat shop.pid))" ;;
  stop)    if running; then kill "$(cat shop.pid)"; echo "■ shop stopped"; else echo "shop not running"; fi; rm -f shop.pid ;;
  restart) "$0" stop; "$0" start ;;
  status)  if running; then echo "● running (process $(cat shop.pid)) · config: PORT=$PORT DOCROOT=$DOCROOT"; else echo "○ NOT running · config: PORT=$PORT DOCROOT=$DOCROOT"; fi ;;
  *)       echo "Usage: $0 start|stop|restart|status"; exit 2 ;;
esac
EOF_SH

cat > check-site.sh <<'EOF_SH'
#!/usr/bin/env bash
# check-site.sh — what a customer sees at http://shop.orbit.test:8226/
cd "$(dirname "$0")"
OUT=$(curl -sS -o /dev/null -w '%{http_code}' --max-time 5 http://shop.orbit.test:8226/ 2>&1); RC=$?
if [ "$RC" -eq 0 ] && [ "$OUT" = 200 ]; then R="OK 200"; echo "✅ $R: customers can shop"
else R="FAIL curl_exit=$RC $(printf '%s' "$OUT" | tr '\n' ' ')"; echo "❌ $R"; fi
echo "$(date '+%H:%M:%S') $R" >> events.log
[ "$R" = "OK 200" ]
EOF_SH

cat > break.sh <<'EOF_SH'
#!/usr/bin/env bash
# break.sh <1-5> — creates one incident. Read the ticket it prints, then find and fix the cause.
cd "$(dirname "$0")"
H=/etc/hosts
fix_hosts_line() { sudo sh -c "grep -v 'shop.orbit.test' $H > /tmp/hosts.ob && cat /tmp/hosts.ob > $H && rm -f /tmp/hosts.ob"; }
case "${1:-}" in
  1) fix_hosts_line ;;
  2) ./shop.sh stop >/dev/null ;;
  3) printf 'PORT=8227\nDOCROOT=site\n' > shop.conf; ./shop.sh restart >/dev/null ;;
  4) printf 'PORT=8226\nDOCROOT=site-v2\n' > shop.conf; ./shop.sh restart >/dev/null ;;
  5) fix_hosts_line; echo "10.255.255.1 shop.orbit.test" | sudo tee -a $H >/dev/null ;;
  *) echo "Usage: $0 1|2|3|4|5"; exit 2 ;;
esac
echo "$(date '+%H:%M:%S') BREAK $1" >> events.log
echo "🎫 Ticket OB-260$1: \"Customers say http://shop.orbit.test:8226 isn't working.\""
EOF_SH
chmod +x shop.sh check-site.sh break.sh
./shop.sh start
ok "shop.sh, check-site.sh, break.sh"
echo "READY — your files are in $W"
START_SH
mv ~/codekerdos/labs/0210/start-lab.sh.tmp ~/codekerdos/labs/0210/start-lab.sh && chmod +x ~/codekerdos/labs/0210/start-lab.sh && ~/codekerdos/labs/0210/start-lab.sh
```

</details>

✅ **Checkpoint:** `▶ shop started on 127.0.0.1:8226 serving site/` and `READY`.

---

### ⭐ Step 1 — Give the Shop a Name, and Check It Works

```bash
echo "127.0.0.1 shop.orbit.test" | sudo tee -a /etc/hosts
getent hosts shop.orbit.test
dig +short shop.orbit.test
cd ~/codekerdos/labs/0210
./check-site.sh
```

**🔍 Why `dig` prints nothing:** `dig` always asks a **DNS server**, and no DNS server knows
`shop.orbit.test`. `getent`, `curl`, browsers and every normal program use the system resolver, which
reads **`/etc/hosts` first**. When `dig` and `curl` disagree, check `/etc/hosts`.

Create your on-call log:

```bash
cat > ~/codekerdos/labs/0210/troubleshooting.md <<'EOF'
# On-call log — shop.orbit.test

| Ticket | Exact error | Rung that found it | Cause | Fix |
|---|---|---|---|---|
| OB-2601 | <…> | <…> | <…> | <…> |
| OB-2602 | <…> | <…> | <…> | <…> |
| OB-2603 | <…> | <…> | <…> | <…> |
| OB-2604 | <…> | <…> | <…> | <…> |
EOF
```

✅ **Checkpoint:** `getent` prints `127.0.0.1 shop.orbit.test`; `dig +short` prints nothing; `✅ OK 200:
customers can shop`.

---

### ⭐ Steps 2–5 — Four Tickets

Work through each ticket the same way:

1. `./break.sh <n>` creates the incident and prints the ticket.
2. `./check-site.sh` shows what customers see. Read the **exact** error.
3. Climb the ladder from the rung the error points to. Find the cause.
4. Fix the **cause**, not the symptom. Run `./check-site.sh` until it's `✅ OK 200`.
5. Fill in the ticket's row in `troubleshooting.md` with `vim`.

| Step | Run |
|---|---|
| ⭐ 2 | `./break.sh 1` |
| ⭐ 3 | `./break.sh 2` |
| ⭐ 4 | `./break.sh 3` |
| ⭐ 5 | `./break.sh 4` |

Stuck for more than 5 minutes on a ticket? Open its hint:

<details>
<summary>✅ <b>Click to view</b> — answer for OB-2601 (<code>./break.sh 1</code>)</summary>

`❌ FAIL curl_exit=6 curl: (6) Could not resolve host: shop.orbit.test`. Rung 1, the **name**:
`getent hosts shop.orbit.test` prints nothing and `grep orbit /etc/hosts` neither: the line is gone.

```bash
echo "127.0.0.1 shop.orbit.test" | sudo tee -a /etc/hosts
getent hosts shop.orbit.test
./check-site.sh
```

</details>

<details>
<summary>✅ <b>Click to view</b> — answer for OB-2602 (<code>./break.sh 2</code>)</summary>

`❌ FAIL curl_exit=7 curl: (7) Failed to connect to shop.orbit.test port 8226 … Couldn't connect to
server` (refused). Rung 3, the **port**: `nc -zv 127.0.0.1 8226` is refused. Rung 4, the **process**:
`./shop.sh status` says `○ NOT running`.

```bash
./shop.sh start
tail -3 shop.log
./check-site.sh
```

</details>

<details>
<summary>✅ <b>Click to view</b> — answer for OB-2603 (<code>./break.sh 3</code>)</summary>

Refused again (`curl_exit=7`), but `./shop.sh status` says **running**. Rung 3: `ss -tlnp | grep python`
(🍎 `lsof -nP -iTCP -sTCP:LISTEN`) shows port **8227**. Rung 4: `cat shop.conf` shows `PORT=8227`.

```bash
printf 'PORT=8226\nDOCROOT=site\n' > shop.conf
./shop.sh restart
./check-site.sh
```

</details>

<details>
<summary>✅ <b>Click to view</b> — answer for OB-2604 (<code>./break.sh 4</code>)</summary>

`❌ FAIL curl_exit=0 404`: the port answers, so rungs 1–4 are fine. Rung 5, **HTTP**: `curl -i
http://shop.orbit.test:8226/` shows `404 File not found`. Rung 6, the **log**: `tail -3 shop.log` shows the
404s; `cat shop.conf` shows `DOCROOT=site-v2`, and `ls` shows that folder doesn't exist.

```bash
printf 'PORT=8226\nDOCROOT=site\n' > shop.conf
./shop.sh restart
./check-site.sh
```

</details>

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>troubleshooting.md</code>, after all four tickets (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0210/troubleshooting.md <<'EOF'
# On-call log — shop.orbit.test

| Ticket | Exact error | Rung that found it | Cause | Fix |
|---|---|---|---|---|
| OB-2601 | FAIL curl_exit=6 Could not resolve host: shop.orbit.test | Rung 1, name (DNS): getent hosts shop.orbit.test printed nothing | The shop.orbit.test line was gone from /etc/hosts, so the name did not resolve | Added 127.0.0.1 shop.orbit.test back to /etc/hosts with sudo tee -a; check-site.sh shows OK 200 |
| OB-2602 | FAIL curl_exit=7 Failed to connect to shop.orbit.test port 8226: Couldn't connect to server | Rung 3, port: nc -zv 127.0.0.1 8226 refused; rung 4, process: shop.sh status said NOT running | The shop process was stopped, so nothing listened on port 8226 | ./shop.sh start, checked tail -3 shop.log; check-site.sh shows OK 200 |
| OB-2603 | FAIL curl_exit=7 Failed to connect to shop.orbit.test port 8226: Couldn't connect to server | Rung 3, port: ss -tlnp showed python listening on 8227; rung 4, config: cat shop.conf | shop.conf said PORT=8227, so the shop ran but on the wrong port | Set PORT=8226 in shop.conf, ./shop.sh restart; check-site.sh shows OK 200 |
| OB-2604 | FAIL curl_exit=0 404 | Rung 5, HTTP: curl -i showed 404 File not found; rung 6, log: shop.log listed the 404s | shop.conf said DOCROOT=site-v2, a folder that does not exist | Set DOCROOT=site in shop.conf, ./shop.sh restart; check-site.sh shows OK 200 |
EOF
grep -cE '^\| OB-260[1-4] ' ~/codekerdos/labs/0210/troubleshooting.md
```

The last command must print `4`.

</details>

✅ **Checkpoint:** after every ticket, `./check-site.sh` prints `✅ OK 200`, and `troubleshooting.md` has four
filled rows (no `<…>` left).

---

### 🚀 Step 6 — Prove a DNS Problem Without Touching DNS  ·  *stretch*

> 🎫 **Ticket OB-2606 · from a senior engineer:** "Next time you suspect DNS, prove it in one command
> before you edit anything."

`curl --resolve` tells curl which IP to use for a name, **skipping** name resolution:

```bash
cd ~/codekerdos/labs/0210
curl -s -o /dev/null -w '%{http_code}\n' http://no-such-name.orbit.test:8226/
curl -s -o /dev/null -w '%{http_code}\n' --resolve no-such-name.orbit.test:8226:127.0.0.1 http://no-such-name.orbit.test:8226/ | tee resolve-proof.txt
```

**🔍 What it proves:** the first request fails (`000`: no answer, the name doesn't resolve); the second
gets `200` because curl skipped DNS. So the server is fine and the problem is **only** the name, without
changing `/etc/hosts` or DNS.

✅ **Checkpoint:** `000`, then `200` (saved in `resolve-proof.txt`).

---

## 🧪 Fix-it: Ticket OB-2605, the Slow One  ·  ~10 min

> 🎫 **Incident OB-2605:** "The shop doesn't load at all. The browser spins for a long time, then gives
> up. It's not like last time."

```bash
cd ~/codekerdos/labs/0210
./break.sh 5
time ./check-site.sh
```

1. How long did it take to fail? What's the curl exit code? Which rung does that point to?
2. `getent hosts shop.orbit.test`: does the name resolve? To what?
3. `ping -c 2 -W 2 <that IP>`: can you reach it? Why is this a **timeout** and not **refused**?
4. Fix it and prove it.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–4, with the commands</summary>

1. About **5 seconds**, then `curl_exit=28`: a **timeout**. That points to rung 2, **reach**. (On a few
   networks a router answers at once with `No route to host`, exit 7: same rung.)
2. Yes, it resolves, but to `10.255.255.1`: `getent hosts shop.orbit.test` prints `10.255.255.1
   shop.orbit.test`.
3. `ping -c 2 -W 2 10.255.255.1` gets no replies (`100% packet loss`). Nobody answers on that address:
   packets go out and nothing comes back, so the client waits until it gives up. **Refused** means a
   machine answered "nothing here on that port"; a **timeout** means nothing answered at all (wrong IP,
   machine off, or a firewall dropping packets).
4. ```bash
   sudo sh -c "grep -v shop.orbit.test /etc/hosts > /tmp/hosts.ob && cat /tmp/hosts.ob > /etc/hosts && rm -f /tmp/hosts.ob"
   echo "127.0.0.1 shop.orbit.test" | sudo tee -a /etc/hosts
   getent hosts shop.orbit.test
   time ./check-site.sh
   ```
   `getent` prints `127.0.0.1 shop.orbit.test`; `check-site.sh` prints `✅ OK 200` at once.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0210/incident.md <<'EOF'
Symptom: <how it failed, how long it took, the curl exit code>
Cause:   <what the name resolved to, and why that times out>
Fix:     <the commands you ran, and how you proved it>
EOF
vim ~/codekerdos/labs/0210/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0210/incident.md <<'EOF'
Symptom: check-site.sh hung for about 5 seconds, then failed with curl_exit=28 (timeout); the browser spun and gave up
Cause:   /etc/hosts sent shop.orbit.test to 10.255.255.1, an address nobody answers on (ping: 100% packet loss), so packets went out and nothing came back: a timeout, not refused
Fix:     removed the 10.255.255.1 line from /etc/hosts and added 127.0.0.1 shop.orbit.test back; getent hosts shows 127.0.0.1 and check-site.sh prints OK 200 at once
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0210/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Incidents are handled with a **runbook**: the ladder, written down for each service, with the exact
  commands. Good runbooks make a new on-call engineer as fast as an old one.
- The same ladder works in the cloud, with more rungs: DNS (**Route 53**) → load balancer → **security
  group** → instance → service → app logs (**CloudWatch**).
- Health checks (load balancers, Kubernetes probes) run the HTTP rung every few seconds and take broken
  servers out of service automatically.
- Every incident ends with a short record: symptom, cause, fix and **how to prevent it next time**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0210
cat > ~/codekerdos/labs/0210/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0210 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0210/verify-result.txt for submission.
# Works on Ubuntu (WSL2 or EC2) and on macOS.
set -u
LAB=0210; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
E="$DIR/events.log"; T="$DIR/troubleshooting.md"
c_healthy()  { curl -fsS --max-time 5 http://shop.orbit.test:8226/ | grep -q 'Orbit Bazaar is up' && grep -qx 'PORT=8226' "$DIR/shop.conf" && grep -qx 'DOCROOT=site' "$DIR/shop.conf"; }
c_hosts()    { grep -E '^[[:space:]]*127\.0\.0\.1[[:space:]].*shop\.orbit\.test' /etc/hosts >/dev/null && ! grep -q '10.255.255.1' /etc/hosts; }
# every BREAK n (1–5) appears, and each is followed by an OK before the next BREAK
c_cycle()    { awk '/BREAK [1-5]/ { if (open) bad = 1; open = 1; seen[$3] = 1 } / OK 200/ { open = 0 }
                    END { for (i = 1; i <= 5; i++) if (!seen[i]) bad = 1; exit (bad || open) }' "$E"; }
c_rows()     { filled "$T" && [ "$(grep -cE '^\| OB-260[1-4] \|[^|]{3,}\|[^|]{3,}\|[^|]{3,}\|[^|]{3,}\|' "$T")" -eq 4 ]; }
c_rungs()    { grep -E '^\| OB-2601' "$T" | grep -qiE 'name|dns|hosts' && grep -E '^\| OB-2604' "$T" | grep -qiE 'http|log|404'; }
c_incident() { incident "$DIR/incident.md"; }
c_resolve()  { grep -qx 200 "$DIR/resolve-proof.txt"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
check 15 core    "shop.orbit.test:8226 answers 200; config normal"   "Steps 2–5: fix shop.conf, ./shop.sh restart" c_healthy
check 5  core    "/etc/hosts maps shop.orbit.test to 127.0.0.1 only" "Fix-it: remove the 10.255.255.1 line, add 127.0.0.1" c_hosts
check 25 core    "Tickets 1–5 each created, fixed and proven"        "Run ./break.sh 1 … 5 in turn; after each fix, ./check-site.sh must say OK" c_cycle
check 25 core    "troubleshooting.md: four complete rows"            "Fill every cell of OB-2601 … OB-2604" c_rows
check 10 core    "troubleshooting.md: rungs make sense"              "OB-2601 is the Name rung; OB-2604 is found at HTTP/Logs" c_rungs
check 20 core    "incident.md has Symptom, Cause and Fix"            "Fix-it: fill in all three lines" c_incident
check 10 stretch "resolve-proof.txt shows 200 via --resolve"         "Step 6" c_resolve
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0210/verify.sh.tmp ~/codekerdos/labs/0210/verify.sh && chmod +x ~/codekerdos/labs/0210/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0210/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0210/verify.sh
```

| Check | Points |
|---|---|
| The shop is healthy at `http://shop.orbit.test:8226`, config back to normal | 20 |
| All five tickets were created, and each one was fixed and proven | 25 |
| `troubleshooting.md`: four complete rows | 35 |
| `incident.md` complete | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0210/verify-result.txt`
2. `troubleshooting.md` and `incident.md` from `~/codekerdos/labs/0210`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor instead of pasted into the terminal | Paste the whole block into the terminal, then run `~/codekerdos/labs/0210/verify.sh` |
| `/etc/hosts` has `shop.orbit.test` twice | Step 1 ran twice | Harmless if both say `127.0.0.1`; otherwise remove the wrong one with the command in the Fix-it hint |
| WSL: the hosts line disappeared after a restart | WSL rewrites `/etc/hosts` at start-up | Add the line again (Step 1) |
| 🍎 The fix is right but `check-site.sh` still fails | macOS cached the old answer | `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder` |
| `./break.sh` asks for a password | It edits `/etc/hosts` with `sudo` | Enter your password (WSL/Mac); EC2 needs none |
| `shop already running` but nothing answers | The config changed since it started | `./shop.sh restart` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`, stop the shop and remove the hosts entry:

```bash
~/codekerdos/labs/0210/shop.sh stop
sudo sh -c "grep -v shop.orbit.test /etc/hosts > /tmp/hosts.ob && cat /tmp/hosts.ob > /etc/hosts"
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Climb the ladder **bottom-up**: name → reach → port → process → HTTP → logs. Each rung that works rules
  out everything below it.
- Read the exact error: curl exit **6** = name, **28** = timeout (reach), **7** = refused (port/process), an
  HTTP **status** = the app (rungs 5–6).
- **Refused** = a machine answered "nothing listens here"; **timeout** = nothing answered at all.
- `/etc/hosts` is read before DNS; `dig` ignores it, `getent` and `curl` don't. `curl --resolve` skips name
  resolution to prove a DNS problem.
- Fix the cause, prove it, write it down. That record becomes the runbook.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Firewalls (`ufw`, AWS security groups) as a "reach" failure: Phase 3
- Load balancers and TLS certificate errors
- Packet capture with `tcpdump`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [`curl` exit codes](https://curl.se/libcurl/c/libcurl-errors.html) · [curl `--resolve`](https://curl.se/docs/manpage.html#--resolve)
- `man 5 hosts` · `man getent` · `man nc`
- [MDN: HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0211 — Shell Scripting Fundamentals](0211-shell-scripting-fundamentals.md)
