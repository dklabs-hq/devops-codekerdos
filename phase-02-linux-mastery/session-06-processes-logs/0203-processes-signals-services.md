# 0203 — Processes, Signals and Services: Make the Shop Survive a Reboot

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Linux Mastery | 6 · Processes, Services & Logs | ⭐ Core 65 min · 🚀 Stretch 10 min | 🟢 Free | Bash, `ps`, `top`, `kill`, `systemctl`, `journalctl` on Ubuntu 24.04 (WSL2 or EC2) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Every running program is a **process** with a number (**PID**), an owner, and a parent. You talk to
processes with **signals** ("reload", "please stop", "stop now"). And the programs a server must
always run, like a web server, are managed by **systemd** as **services**: started at boot, restarted
when they crash, with their logs collected in one place, the **journal**.

In Phase 1 you started web servers by hand with `nohup … &` and wrote your own watchdog. Today you
replace all of that with the real thing.

| | By hand (Phase 1) | As a systemd service (today) |
|---|---|---|
| Start | `nohup python3 … &` | `systemctl start orbit-web` |
| After a reboot | Down until someone notices | Starts automatically (`enable`) |
| After a crash | Your `watchdog.sh` | `Restart=on-failure`, built in |
| Logs | `server.log` somewhere | `journalctl -u orbit-web` |
| Runs as | You | Its own minimal user (`DynamicUser=yes`) |

![A process tree from systemd (PID 1) down to services and your shell; signals HUP, TERM, INT and KILL with what each does; systemd starting orbit-web at boot, restarting it after a crash and sending its output to the journal](images/0203-processes-services.svg)

### Your scenario

> 🎫 **Ticket OB-2301 · from the platform lead:** "The web server is still started by hand. Last week
> the server rebooted for security updates and the shop stayed down for 40 minutes. Turn it into a
> proper service: it starts at boot, restarts itself on a crash, and we can read its logs."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- List and inspect processes with `ps`, `top` and `pgrep`; explain PID, PPID and PID 1
- Run jobs in the background, bring them back, and stop them (`&`, `jobs`, `fg`, `bg`, Ctrl+Z)
- Send signals with `kill` and explain **HUP**, **INT**, **TERM** and **KILL**
- Find and stop a runaway process that eats a CPU
- Write a **systemd unit**, then `start`, `enable`, `status`, `restart` and `stop` a service
- Prove self-healing and read a service's logs with `journalctl`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0202](../session-05-filesystem-permissions/0202-users-groups-permissions.md) done | You're comfortable with `sudo` |
| **Linux with systemd** | `ps -p 1 -o comm=` prints `systemd` |
| Port 8203 free | Nothing else listens on it |

> 🍎 **Mac users: do this whole lab on your EC2 instance.** macOS has processes and signals too (`ps`,
> `kill` and `top` work, with small differences), but it uses **launchd** instead of systemd, and servers
> run Linux.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0203
cat > ~/codekerdos/labs/0203/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0203 — Start here. Creates the web page, a worker that reacts to signals, and a runaway script.
# Safe to run again: it stops this lab's own background processes first. It never touches the service.
set -euo pipefail
[ "$(uname -s)" = Linux ] || { echo "✖ This lab needs Linux (WSL2 Ubuntu or your EC2 instance). On a Mac, ssh to EC2 and run it there."; exit 1; }
W="$HOME/codekerdos/labs/0203"; mkdir -p "$W/app" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
pkill -f "$W/worker.sh" 2>/dev/null || true
pkill -f "$W/cpu-hog.sh" 2>/dev/null || true
rm -f worker.log

printf '<!DOCTYPE html><html><head><meta charset="utf-8"><title>Orbit Bazaar</title></head><body><h1>🛒 Orbit Bazaar runs as a service</h1></body></html>\n' > app/index.html

cat > worker.sh <<'EOF_SH'
#!/usr/bin/env bash
# worker.sh — pretends to process Orbit Bazaar orders, and reacts to signals like a real service.
cd "$(dirname "$0")"
log() { echo "$(date '+%H:%M:%S') [pid $$] $*" | tee -a worker.log; }
trap 'log "SIGHUP received → reloading configuration (still running)"' HUP
trap 'log "SIGTERM received → finishing the current order, then exiting gracefully"; exit 0' TERM
trap 'log "SIGINT (Ctrl+C) received → stopping"; exit 130' INT
log "worker started"
n=0
while true; do
  n=$((n + 1)); log "processed order #$n"
  sleep 3 & wait $!
done
EOF_SH

cat > cpu-hog.sh <<'EOF_SH'
#!/usr/bin/env bash
# cpu-hog.sh — a "bug" that burns one CPU core forever. Find it and stop it.
while :; do :; done
EOF_SH
chmod +x worker.sh cpu-hog.sh
ok "app/index.html (the page the service will serve)"
ok "worker.sh (reacts to signals) and cpu-hog.sh (a runaway process)"
[ "$(ps -p 1 -o comm=)" = systemd ] && ok "systemd is running (needed for Part B)" || echo "  ✖ systemd is not running: see Troubleshooting (WSL)"
echo "READY — your files are in $W"
START_SH
mv ~/codekerdos/labs/0203/start-lab.sh.tmp ~/codekerdos/labs/0203/start-lab.sh && chmod +x ~/codekerdos/labs/0203/start-lab.sh && ~/codekerdos/labs/0203/start-lab.sh
```

</details>

✅ **Checkpoint:** `READY`, including `✔ systemd is running`.

---

## Part A — Processes and Signals

### ⭐ Step 1 — See What's Running

```bash
ps
echo "my shell is PID $$"
ps -ef | head -5
ps -o pid,ppid,user,cmd -p $$
ps aux --sort=-%cpu | head -6
```

Then open the live view, watch it for 10 seconds, and press **q** to quit:

```bash
top
```

**🔍 What you see**

| Column / idea | Meaning |
|---|---|
| **PID** | Process id: a unique number for each running process |
| **PPID** | **Parent** PID: the process that started it. Your commands' parent is your shell |
| PID **1** | The first process, started by the kernel at boot: **systemd**. Every other process descends from it |
| `%CPU`, `%MEM` | How much CPU and memory the process uses right now |
| `top` | Live, refreshing view; the busiest processes are at the top |

Save the five busiest processes for your report:

```bash
ps aux --sort=-%cpu | head -6 > ~/codekerdos/labs/0203/top5.txt
```

✅ **Checkpoint:** `ps -ef | head -5` shows PID `1` as `/sbin/init` or `systemd`; `top5.txt` starts with
the header `USER  PID %CPU %MEM …`.

---

### ⭐ Step 2 — Foreground, Background and Jobs

```bash
cd ~/codekerdos/labs/0203
./worker.sh
```

It runs in the **foreground**: your prompt is gone. Press **Ctrl+C**. Now start it in the
**background**:

```bash
./worker.sh > /dev/null &
jobs
fg
```

Inside `fg`, press **Ctrl+Z** (pause), then:

```bash
jobs
bg
jobs
```

**🔍 Job control**

| You type | What happens |
|---|---|
| `cmd &` | Start in the background; the prompt comes back at once |
| `jobs` | This terminal's background jobs, numbered `[1]`, `[2]` … |
| `fg` | Bring the job back to the foreground |
| **Ctrl+C** | Send **SIGINT**: "interrupt", usually stops the program |
| **Ctrl+Z** | **Pause** the job (`Stopped`) |
| `bg` | Let the paused job carry on in the background |

✅ **Checkpoint:** Ctrl+C printed `SIGINT (Ctrl+C) received → stopping`; after `bg`, `jobs` shows `[1]+
Running ./worker.sh …`. Leave it running.

---

### ⭐ Step 3 — Talk to a Process With Signals

```bash
pgrep -f worker.sh
kill -HUP $(pgrep -f worker.sh)
sleep 1; tail -3 worker.log
kill $(pgrep -f worker.sh)
sleep 1; tail -2 worker.log
```

Start it once more and stop it the hard way:

```bash
./worker.sh > /dev/null &
sleep 2
kill -9 $(pgrep -f worker.sh)
sleep 1; tail -2 worker.log
```

**🔍 The four signals you'll use most**

| Signal | Number | Sent by | Meaning | Can the program react? |
|---|---|---|---|---|
| **HUP** | 1 | `kill -HUP <pid>` | "Reload your configuration" (by convention) | Yes |
| **INT** | 2 | **Ctrl+C** | "Interrupt" | Yes |
| **TERM** | 15 | `kill <pid>` (the default) | "Please stop": finish cleanly and exit | Yes |
| **KILL** | 9 | `kill -9 <pid>` | "Stop **now**": the kernel ends it | **No**: no clean-up, no last log line |

> 🧠 Always try `kill` (TERM) first and give the program a few seconds. `kill -9` is the last resort:
> files may be left half-written. Docker's `docker stop` and systemd's `systemctl stop` both send TERM
> first, then KILL after a timeout.

✅ **Checkpoint:** `worker.log` shows a `SIGHUP received → reloading` line, then a `SIGTERM received →
… exiting gracefully` line; after `kill -9` the last line is just a `processed order` line: no goodbye.

---

### ⭐ Step 4 — Hunt Down a Runaway Process

```bash
./cpu-hog.sh &
sleep 3
ps aux --sort=-%cpu | head -3
```

> 🎫 **Ticket OB-2302 · from monitoring:** "One CPU on the server has been at 100% for an hour."

Find it, and stop it **politely first**:

```bash
pgrep -af cpu-hog
kill $(pgrep -f cpu-hog.sh)
sleep 1
pgrep -af cpu-hog || echo "✅ runaway process stopped"
```

✅ **Checkpoint:** `cpu-hog.sh` is at the top with close to `100` %CPU; after `kill`, `✅ runaway process
stopped`.

---

## Part B — A Real Service With systemd

### ⭐ Step 5 — Look at Services That Already Run

```bash
systemctl list-units --type=service --state=running | head -8
systemctl status cron --no-pager
systemctl is-enabled cron
```

**🔍 What you see:** every line is a **service** systemd keeps running. `status` shows whether it's
`active (running)`, its main PID, memory, and its last log lines. `is-enabled` says whether it starts at
boot.

✅ **Checkpoint:** `cron` is `active (running)` and `enabled`.

---

### ⭐ Step 6 — Write the Service Unit

Copy the page to a server location, then create the unit file:

```bash
sudo install -D -m 644 ~/codekerdos/labs/0203/app/index.html /srv/orbit-web/index.html
sudo tee /etc/systemd/system/orbit-web.service > /dev/null <<'EOF'
[Unit]
Description=Orbit Bazaar web server (lab 0203)
After=network.target
StartLimitIntervalSec=60
StartLimitBurst=5

[Service]
ExecStart=/usr/bin/python3 -m http.server 8203 --bind 127.0.0.1 --directory /srv/orbit-web
DynamicUser=yes
Restart=on-failure
RestartSec=2

[Install]
WantedBy=multi-user.target
EOF
cat /etc/systemd/system/orbit-web.service
```

**🔍 The unit, line by line**

| Line | Meaning |
|---|---|
| `[Unit]` `Description`, `After=network.target` | A name for humans; start after the network is up |
| `StartLimitIntervalSec=60` · `StartLimitBurst=5` | If it has to start more than 5 times within 60 seconds, give up instead of looping forever |
| `ExecStart=` | The exact command to run, with a **full path** |
| `DynamicUser=yes` | Run as a temporary, unprivileged user created just for this service (least privilege, lab 0202) |
| `Restart=on-failure` · `RestartSec=2` | If it crashes, start it again after 2 seconds: your watchdog, built in |
| `[Install]` `WantedBy=multi-user.target` | When enabled, start it at every normal boot |
| `sudo tee <file>` | Writes what it receives into a file **as root**; `> /dev/null` hides the echo |

✅ **Checkpoint:** `cat` shows the unit exactly as above.

---

### ⭐ Step 7 — Start It, Enable It, Check It

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now orbit-web
systemctl status orbit-web --no-pager
curl -s http://localhost:8203 | grep '<h1>'
```

| Command | What it does |
|---|---|
| `daemon-reload` | Tell systemd to read unit files again (after every change) |
| `enable --now` | Start at boot (**enable**) **and** start right now |
| `status` | State, main PID, recent log lines |
| `start` · `stop` · `restart` | What they say |
| `disable` | Don't start at boot any more |

✅ **Checkpoint:** `Loaded: … enabled`, `Active: active (running)`, and `curl` prints `<h1>🛒 Orbit Bazaar
runs as a service</h1>`.

---

### ⭐ Step 8 — Crash It: Self-Healing for Real

```bash
PID=$(systemctl show -p MainPID --value orbit-web); echo "main PID: $PID"
sudo kill -9 "$PID"
sleep 3
systemctl show -p MainPID --value orbit-web
curl -s http://localhost:8203 | grep '<h1>'
```

Now read the service's log:

```bash
journalctl -u orbit-web -n 15 --no-pager
```

**🔍 What happened:** the process died from `KILL`, systemd saw it (**`code=killed, status=9/KILL`**),
waited 2 seconds and started a new one (**`Scheduled restart job, restart counter is at 1`**). The new
process has a new PID. Exactly what Kubernetes does for containers in Phase 6.

| `journalctl` option | Meaning |
|---|---|
| `-u orbit-web` | Only this **u**nit's lines |
| `-n 15` | The last 15 lines |
| `-f` | **F**ollow new lines live (Ctrl+C to stop) |
| `--since "10 min ago"` | Only recent lines |
| `-p err` | Only errors and worse |

✅ **Checkpoint:** a **different** main PID, the page answers again, and the journal shows
`status=9/KILL` followed by `Scheduled restart job`.

---

### ⭐ Step 9 — Change a Service Without Editing Its File

Operations wants a memory cap and a slower restart for `orbit-web`. You don't edit the unit: you add a **drop-in**, a
small file that overrides only the lines it names. (For services installed by packages this matters even more: an
upgrade replaces the package's unit file, but never your drop-in.)

```bash
sudo mkdir -p /etc/systemd/system/orbit-web.service.d
printf '[Service]\nMemoryMax=100M\nRestartSec=5\n' | sudo tee /etc/systemd/system/orbit-web.service.d/override.conf
sudo systemctl daemon-reload
sudo systemctl restart orbit-web
systemctl cat orbit-web
systemctl show orbit-web -p MemoryMax -p RestartUSec -p DropInPaths
sudo systemctl reload orbit-web
sudo systemctl reload-or-restart orbit-web
systemctl is-active orbit-web
```

| Command / idea | Meaning |
|---|---|
| `orbit-web.service.d/override.conf` | A drop-in: same `[Section]` headers, only the lines you change. `sudo systemctl edit orbit-web` creates exactly this file in an editor (`sudo SYSTEMD_EDITOR=vim systemctl edit orbit-web`) |
| `systemctl cat` | The unit **plus** every drop-in, in the order systemd applies them: what's really in force |
| `restart` vs `reload` | `restart` stops and starts the process (connections drop); `reload` asks the running process to re-read its config (`ExecReload=`, e.g. nginx), with no downtime. Our Python server has no `ExecReload`, so `reload` is refused |
| `reload-or-restart` | Reload if the service supports it, otherwise restart: safe in scripts |
| `mask` / `unmask` | `mask` links a unit to `/dev/null` so **nothing** can start it, not even another service (e.g. a vendor's `apache2` on a server that must run nginx); `unmask` undoes it. `disable` only stops it starting at boot |

✅ **Checkpoint:** `systemctl cat` shows the unit, then `# /etc/systemd/system/orbit-web.service.d/override.conf` with
your two lines; `MemoryMax=104857600`, `RestartUSec=5s`, `DropInPaths=…/override.conf`; `reload` fails with `Job type
reload is not applicable for unit orbit-web.service`; `reload-or-restart` works and the service is `active`.

---

### 🚀 Step 10 — The Reboot Test  ·  *stretch*

> 🎫 **Ticket OB-2303 · from the platform lead:** "Prove it survives a reboot."

| Where | How to reboot |
|---|---|
| EC2 | `sudo reboot`, wait a minute, `ssh` in again |
| WSL2 | In **PowerShell**: `wsl --shutdown`, then open Ubuntu again |

Then:

```bash
uptime -s
systemctl is-active orbit-web
curl -s http://localhost:8203 | grep '<h1>'
```

✅ **Checkpoint:** `uptime -s` shows the time you just rebooted, and the service is `active` without you
starting it.

---

## 🧪 Fix-it: "The Service Won't Start"  ·  ~10 min

> 🎫 **Incident OB-2304:** "A teammate 'tidied up' the unit file and restarted the service. Now the
> shop is down and `systemctl` just says *failed*."

Create the problem:

```bash
sudo sed -i 's|/usr/bin/python3|/usr/bin/pyhton3|' /etc/systemd/system/orbit-web.service
sudo systemctl daemon-reload
sudo systemctl restart orbit-web
sleep 15
systemctl status orbit-web --no-pager
```

1. What does `status` say? Look for `Active:` and `status=…`.
2. Read the journal: `journalctl -u orbit-web -n 20 --no-pager`. Which line names the real problem?
3. Why did systemd stop trying after a few restarts?
4. Fix the unit, get the service running, and prove it with `curl`.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–4, with the commands</summary>

1. `Active: failed (Result: exit-code)` (or `start-limit-hit`), with `status=203/EXEC`: systemd couldn't
   **execute** the program.
2. `Unable to locate executable '/usr/bin/pyhton3': No such file or directory`: a typo in `ExecStart`.
3. After 5 failed starts within 60 seconds systemd gives up (`start-limit-hit`, from `StartLimitBurst=5`
   and `StartLimitIntervalSec=60`), so a broken service doesn't restart forever.
4. ```bash
   sudo sed -i 's|/usr/bin/pyhton3|/usr/bin/python3|' /etc/systemd/system/orbit-web.service
   grep ExecStart /etc/systemd/system/orbit-web.service
   sudo systemctl daemon-reload
   sudo systemctl reset-failed orbit-web
   sudo systemctl start orbit-web
   systemctl is-active orbit-web
   curl -s http://localhost:8203/ | grep -i 'runs as a service'
   ```
   `grep` shows `/usr/bin/python3`, `is-active` prints `active`, and `curl` shows the page.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0203/incident.md <<'EOF'
Symptom: <what status and the journal showed>
Cause:   <what was wrong in the unit, and why systemd stopped retrying>
Fix:     <the commands you ran, and how you proved it>
EOF
vim ~/codekerdos/labs/0203/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0203/incident.md <<'EOF'
Symptom: systemctl status orbit-web showed "Active: failed" with status=203/EXEC; the journal said "Unable to locate executable '/usr/bin/pyhton3'"
Cause:   ExecStart had a typo (pyhton3 instead of python3), so systemd could not execute the program; after 5 failed starts in 60 seconds (StartLimitBurst) it hit start-limit-hit and stopped retrying
Fix:     fixed the typo with sed in orbit-web.service, then daemon-reload, reset-failed and start; systemctl is-active prints active and curl http://localhost:8203/ shows the page
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0203/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Every long-running program on a Linux server is a systemd service: web servers, databases, Docker
  itself (`systemctl status docker`), monitoring agents, Jenkins.
- Unit files are kept in Git and installed by automation, never edited by hand on a live server.
- Services run as their own unprivileged user, with extra sandboxing options (`ProtectSystem=`,
  `NoNewPrivileges=`); `DynamicUser=` is one of them.
- Logs go to the journal and are shipped to a central system (CloudWatch in Phase 3), so they survive
  even if the server dies.
- In incidents, the first three commands are usually `systemctl status <svc>`, `journalctl -u <svc> -n
  50` and `top`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Keep `orbit-web` running, then:

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0203
cat > ~/codekerdos/labs/0203/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0203 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0203/verify-result.txt for submission.
# Works on Ubuntu (WSL2 or EC2) and on macOS.
set -u
LAB=0203; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
[ "$(uname -s)" = Linux ] || { echo "❌ Run this lab and verify.sh on Linux (WSL2 or your EC2 instance)."; exit 1; }
U=/etc/systemd/system/orbit-web.service
J() { journalctl -u orbit-web --no-pager 2>/dev/null || sudo -n journalctl -u orbit-web --no-pager 2>/dev/null; }
c_top5()     { head -1 "$DIR/top5.txt" | grep -q 'PID' && [ "$(wc -l < "$DIR/top5.txt")" -ge 5 ]; }
c_signals()  { grep -q 'SIGHUP received' "$DIR/worker.log" && grep -q 'SIGTERM received' "$DIR/worker.log"; }
c_hog()      { ! pgrep -f "$DIR/cpu-hog.sh" >/dev/null && ! pgrep -f 'cpu-hog.sh' >/dev/null; }
c_unit()     { grep -q '^ExecStart=/usr/bin/python3 -m http.server 8203' "$U" && grep -q '^Restart=on-failure' "$U" && grep -q '^DynamicUser=yes' "$U" && grep -q '^WantedBy=multi-user.target' "$U"; }
c_running()  { [ "$(systemctl is-enabled orbit-web)" = enabled ] && [ "$(systemctl is-active orbit-web)" = active ] && curl -fsS --max-time 5 http://localhost:8203/ | grep -q 'runs as a service'; }
c_selfheal() { J | grep -q 'status=9/KILL' && J | grep -qi 'restart counter is at'; }
c_fixit()    { J | grep -q '203/EXEC' && ! grep -q 'pyhton3' "$U"; }
c_incident() { incident "$DIR/incident.md"; }
c_dropin()   { grep -q '^MemoryMax=100M' /etc/systemd/system/orbit-web.service.d/override.conf && [ "$(systemctl show orbit-web -p MemoryMax --value)" = 104857600 ] && ! grep -q '^MemoryMax' "$U"; }
c_reboot()   { B=$(date -d "$(uptime -s)" +%s) && M=$(stat -c %Y /srv/orbit-web/index.html) && [ "$B" -gt "$M" ] && [ "$(systemctl is-active orbit-web)" = active ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "top5.txt: the five busiest processes"             "Step 1: ps aux --sort=-%cpu | head -6 > top5.txt" c_top5
check 15 core    "worker.log: reacted to HUP and TERM"              "Step 3: kill -HUP, then kill" c_signals
check 5  core    "cpu-hog.sh is not running"                        "Step 4: kill \$(pgrep -f cpu-hog.sh)" c_hog
check 15 core    "orbit-web.service unit is correct"               "Steps 6 and Fix-it: compare with the unit in Step 6" c_unit
check 15 core    "orbit-web enabled, active, page on :8203"         "Step 7: sudo systemctl enable --now orbit-web" c_running
check 10 core    "Journal: KILL, then an automatic restart"         "Step 8: sudo kill -9 the main PID" c_selfheal
check 10 core    "Drop-in: MemoryMax=100M in force, unit untouched" "Step 9: orbit-web.service.d/override.conf, daemon-reload" c_dropin
check 15 core    "Fix-it: 203/EXEC seen, unit fixed"                "Fix-it: sed the typo away, daemon-reload, reset-failed, start" c_fixit
check 10 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 10 stretch "Rebooted after creating the unit; still active"   "Step 10: reboot (EC2) or wsl --shutdown (WSL)" c_reboot
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0203/verify.sh.tmp ~/codekerdos/labs/0203/verify.sh && chmod +x ~/codekerdos/labs/0203/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0203/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0203/verify.sh
```

| Check | Points |
|---|---|
| `top5.txt` saved; worker reacted to HUP and TERM; runaway process stopped | 25 |
| Unit file correct; service enabled and active; page answers on 8203 | 30 |
| The journal shows the KILL and the automatic restart | 10 |
| A drop-in override in force | 10 |
| Fix-it: unit fixed after the `203/EXEC` failure; `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0203/verify-result.txt`
2. `~/codekerdos/labs/0203/incident.md`
3. The output of `systemctl status orbit-web --no-pager` (copy it into your submission)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor instead of pasted into the terminal | Paste the whole block into the terminal, then run `~/codekerdos/labs/0203/verify.sh` |
| WSL: `System has not been booted with systemd` / `✖ systemd is not running` | systemd is off in this WSL distro | `sudo vim /etc/wsl.conf`, add `[boot]` and `systemd=true` on two lines; PowerShell: `wsl --shutdown`; reopen Ubuntu |
| `fg: no current job` | The job was started in another terminal, or already ended | `jobs` lists only **this** terminal's jobs; use `pgrep -af worker` |
| `kill: (…) - No such process` | It already stopped | `pgrep -af <name>` to check |
| `Job for orbit-web.service failed` on `enable --now` | Port 8203 in use, or a typo in the unit | `journalctl -u orbit-web -n 20 --no-pager`; `sudo ss -ltnp 'sport = :8203'` |
| `Start request repeated too quickly` | systemd hit its restart limit | Fix the cause, then `sudo systemctl reset-failed orbit-web` and start it |
| `journalctl` prints `No journal files were opened due to insufficient permissions` | Your user isn't in the `adm` group | `sudo journalctl -u orbit-web …` |
| You edited the unit but nothing changed | systemd still has the old copy | `sudo systemctl daemon-reload`, then `restart` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`, remove the service and files:

```bash
sudo systemctl disable --now orbit-web
sudo rm /etc/systemd/system/orbit-web.service
sudo rm -rf /etc/systemd/system/orbit-web.service.d
sudo systemctl daemon-reload
sudo rm -rf /srv/orbit-web
pkill -f "$HOME/codekerdos/labs/0203/" 2>/dev/null; true
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A **process** has a PID, a parent (PPID) and an owner. PID 1 is systemd. `ps`, `top`, `pgrep` find
  them.
- `&` runs in the background; `jobs`, `fg`, `bg`, **Ctrl+Z** and **Ctrl+C** manage jobs.
- Signals: **HUP** reload, **INT** Ctrl+C, **TERM** "please stop" (default of `kill`), **KILL** `-9`
  "stop now", which can't be caught. TERM first, KILL last.
- A **systemd unit** describes a service: `ExecStart`, `Restart=on-failure`, `WantedBy`. After editing:
  `daemon-reload`.
- `systemctl enable --now`, `status`, `restart`; `journalctl -u <svc> -n 50 -f` for its logs.
- `status=203/EXEC` = the program couldn't be started (wrong path); the journal tells you why.
- Change a unit with a **drop-in** (`systemctl edit`, `….service.d/override.conf`), check it with `systemctl cat`;
  `reload` re-reads config without downtime when the service supports it, `mask` blocks a unit completely.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- `/proc/<pid>/` and zombie processes (`nice`/`renice` and memory limits come in lab 0207)
- Timers, systemd's alternative to cron (lab 0212, stretch)
- macOS `launchd` and `launchctl`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) · [systemctl](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) · [journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [Ubuntu Server: systemd services](https://documentation.ubuntu.com/server/)
- `man 7 signal` · `man ps` · `man kill`

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0204 — Logs and Text Tools](0204-logs-text-tools.md)
