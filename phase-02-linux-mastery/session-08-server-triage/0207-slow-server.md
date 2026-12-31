# 0207 — "The Server Is Slow": CPU, Load, Memory and the OOM Killer

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Linux Mastery | 8 · Server Triage | ⭐ Core 55 min · 🚀 Stretch 10 min | 🟢 Free | `uptime`, `vmstat`, `free`, `ps`, `top`, `pidstat`, `iostat`, `renice`, `ionice`, `systemd-run` on Ubuntu 24.04 (WSL2 or EC2) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

"The site is slow" is the most common ticket an operations engineer gets, and the least precise. Before you touch
anything, you find out **which resource** is the bottleneck: CPU, memory or disk. A fixed routine of a few commands
answers that in about a minute; the **USE method** (Utilization, Saturation, Errors for every resource) keeps it
systematic.

| Resource | Utilization (how busy) | Saturation (how much is waiting) | Errors / the end of the road |
|---|---|---|---|
| **CPU** | `%us`+`%sy` in `vmstat`, `top`, `pidstat -u` | **Load average** above the number of cores; `r` column in `vmstat` | (rare) |
| **Memory** | `used` vs **`available`** in `free -h`; RSS in `ps` | Swapping: `si`/`so` in `vmstat` | The **OOM killer**: `oom-kill` in the journal |
| **Disk** | `%util` in `iostat -x` | `wa` (I/O wait) in `vmstat`; `aqu-sz` in `iostat -x` | I/O errors in `journalctl -k` |

```text
 the first 60 seconds                                   then act on what you found
 uptime     → load vs nproc: is anything waiting?        CPU    → renice the batch job, move it, add cores
 vmstat 1 5 → r, si/so, wa, us/sy/id at a glance          Memory → find the leak, cap it with MemoryMax (cgroups)
 free -h    → "available", not "free"                     Disk   → ionice the bulk writer, spread the load
 ps / top   → which process                               and write down the evidence (triage.md)
 pidstat -u / -d, iostat -xz → per process, per disk
```

![Server triage with the USE method: the first-60-seconds commands (uptime, vmstat, free, ps, pidstat, iostat) feed three columns, CPU, memory and disk, each checked for utilization, saturation and errors; a CPU bottleneck shows as load above the core count and is eased by renicing the batch job; a memory leak shows as falling available memory and growing RSS and is contained by a cgroup MemoryMax limit, where the OOM killer stops the leaking process instead of the whole server; disk saturation shows as I/O wait and high %util and is eased with ionice](images/0207-triage-use.svg)

Three simulators (a CPU-hungry report, a leaking image service, a bulk disk writer) play the guilty processes, so
you can practise on your own machine.

> 🍎 **Mac users: do this lab on your EC2 instance** (`t3.micro` is fine). macOS has different tools.

### Your scenario

> 🎫 **Ticket OB-2071 · from customer support:** "Checkout takes forever between 9 and 10 every morning, and twice
> this week the image service died and took the shop with it. The nightly report also seems to run late. Find out
> what's eating the server, fix what you can without buying a bigger one, and write down the evidence."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Run a first-60-seconds triage and read load average, `vmstat`, `free` and `iostat` output
- Tell CPU saturation, memory pressure and I/O wait apart, and name the process behind each
- Lower a batch job's priority with `renice` and measure the effect
- Contain a leaking process with a cgroup memory limit (`systemd-run -p MemoryMax=`) and recognise an OOM kill
- Lower a bulk writer's disk priority with `ionice`
- Fix a service that keeps being OOM-killed with a systemd drop-in

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0203](../session-06-processes-logs/0203-processes-signals-services.md) and [0204](../session-06-processes-logs/0204-logs-text-tools.md) done | You can use `ps`, `kill`, `systemctl` and `journalctl` |
| systemd running | `ps -p 1 -o comm=` prints `systemd` |
| cgroup v2 with the memory controller | `stat -fc %T /sys/fs/cgroup` prints `cgroup2fs` (Step 0 checks this and says what to do if not) |
| ~1 GB free memory, ~1 GB free disk | `free -h` (`available`) · `df -h ~` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0207
cat > ~/codekerdos/labs/0207/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0207 — Start here. Checks systemd and cgroup v2, writes the four simulators into sim/ and triage.md (your answers sheet).
# Changes nothing on the system. Safe to run again: it keeps triage.md if you already started filling it in.
set -euo pipefail
[ "$(uname -s)" = Linux ] || { echo "✖ This lab needs Linux (WSL2 Ubuntu or your EC2 instance). On a Mac, ssh to EC2 and run it there."; exit 1; }
W="$HOME/codekerdos/labs/0207"; mkdir -p "$W/sim" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
[ "$(ps -p 1 -o comm=)" = systemd ] && ok "systemd is running" || echo "  ✖ systemd is not running: see lab 0203, Troubleshooting (WSL)"
if [ "$(stat -fc %T /sys/fs/cgroup)" = cgroup2fs ] && grep -qw memory /sys/fs/cgroup/cgroup.controllers; then ok "cgroup v2 with the memory controller"
else echo "  ✖ cgroup v2 is not active (WSL): see Troubleshooting, first row, before Step 3"; fi
sudo -v && ok "sudo works"
ok "$(nproc) CPU cores · $(free -h | awk '/^Mem:/{print $7}') memory available"
cat > sim/report-job.py <<'REPORT_PY'
#!/usr/bin/env python3
"""Orbit Bazaar nightly sales report (lab 0207 simulator). Pure CPU work, one process per worker."""
import argparse, ctypes, multiprocessing, os, time

def name(n):
    try:
        ctypes.CDLL(None).prctl(15, n.encode(), 0, 0, 0)   # PR_SET_NAME: what ps, top and pidstat show
    except (OSError, AttributeError):
        pass

def work(seconds):
    name("report-job")
    end = time.time() + seconds
    x = 0
    while time.time() < end:
        x = (x * 31 + 7) % 1000003
    return x

if __name__ == "__main__":
    p = argparse.ArgumentParser()
    p.add_argument("--workers", type=int, default=os.cpu_count() or 1)
    p.add_argument("--seconds", type=int, default=600)
    a = p.parse_args()
    name("report-job")
    print(f"report-job: {a.workers} workers for {a.seconds}s (PID {os.getpid()})", flush=True)
    with multiprocessing.Pool(a.workers) as pool:
        pool.map(work, [a.seconds] * a.workers)
    print("report-job: done", flush=True)
REPORT_PY
cat > sim/bench.py <<'BENCH_PY'
#!/usr/bin/env python3
"""Checkout benchmark (lab 0207): times a fixed amount of work, like one page render, and logs it to bench.txt."""
import os, time, pathlib

def report_nice():
    found = []
    for d in pathlib.Path("/proc").glob("[0-9]*"):
        try:
            if b"report-job.py" in (d / "cmdline").read_bytes():
                found.append(int((d / "stat").read_text().rsplit(")", 1)[1].split()[16]))
        except (OSError, IndexError, ValueError):
            pass
    return ",".join(str(n) for n in sorted(set(found))) or "none"

start = time.perf_counter()
x = 0
for i in range(6_000_000):
    x = (x * 31 + i) % 1000003
ms = round((time.perf_counter() - start) * 1000)
line = f"{time.strftime('%Y-%m-%d %H:%M:%S')} bench_ms={ms} report_job_nice={report_nice()}"
print(line)
with open(os.path.join(os.path.dirname(os.path.abspath(__file__)), "..", "bench.txt"), "a") as f:
    f.write(line + "\n")
BENCH_PY
cat > sim/leaky.py <<'LEAKY_PY'
#!/usr/bin/env python3
"""Orbit Bazaar image service with a memory leak (lab 0207 simulator): keeps 10 MB more every half second."""
import argparse, ctypes, os, time
try:
    ctypes.CDLL(None).prctl(15, b"orbit-leaky", 0, 0, 0)
except (OSError, AttributeError):
    pass
p = argparse.ArgumentParser()
p.add_argument("--max-mb", type=int, default=400, help="stop growing here (a safety stop for the unlimited run)")
a = p.parse_args()
kept = []
print(f"orbit-leaky: PID {os.getpid()}, growing to {a.max_mb} MB", flush=True)
while True:
    if len(kept) * 10 < a.max_mb:
        kept.append(b"x" * (10 * 1024 * 1024))
        print(f"orbit-leaky: holding {len(kept) * 10} MB", flush=True)
    time.sleep(0.5)
LEAKY_PY
cat > sim/cache.py <<'CACHE_PY'
#!/usr/bin/env python3
"""Orbit Bazaar product cache (lab 0207 Fix-it): warms CACHE_MB megabytes of cache, then serves forever."""
import ctypes, os, time
try:
    ctypes.CDLL(None).prctl(15, b"orbit-cache", 0, 0, 0)
except (OSError, AttributeError):
    pass
size = int(os.environ.get("CACHE_MB", "64"))
cache = [b"c" * (1024 * 1024) for _ in range(size)]
print(f"orbit-cache: cache warm, {len(cache)} MB, serving", flush=True)
while True:
    time.sleep(60)
CACHE_PY
cat > sim/bulk-writer.sh <<'BULK_SH'
#!/usr/bin/env bash
# Orbit Bazaar image export (lab 0207 simulator): writes a 512 MB file again and again, flushing to disk each time.
OUT="$(dirname "$(readlink -f "$0")")/../bulk.tmp"
trap 'rm -f "$OUT"; exit' INT TERM
echo "bulk-writer: PID $$, writing $OUT"
until false; do
  dd if=/dev/zero of="$OUT" bs=1M count=512 conv=fdatasync status=none
done
BULK_SH
chmod +x sim/*.py sim/*.sh
ok "sim/: report-job.py (CPU), bench.py (checkout timer), leaky.py (memory), cache.py (Fix-it), bulk-writer.sh (disk)"
[ -f triage.md ] || cat > triage.md <<'EOF'
1. CPU cores (nproc): <number>
2. 1-minute load average while the report job ran: <number>
3. bench.py with the report job at nice 0 (ms): <number>
4. bench.py with the report job at nice 19 (ms): <number>
5. Memory limit that stopped orbit-leaky (systemctl show -p MemoryMax): <bytes>
6. Result of the orbit-leaky unit (systemctl show -p Result): <result>
7. Command name using the disk in pidstat -d during the bulk write: <name>
8. The bottleneck behind "checkout is slow" (cpu, memory or disk): <resource>
EOF
ok "triage.md (fill it in as you go, with vim)"
echo "READY — your files are in $W"
START_SH
mv ~/codekerdos/labs/0207/start-lab.sh.tmp ~/codekerdos/labs/0207/start-lab.sh && chmod +x ~/codekerdos/labs/0207/start-lab.sh && ~/codekerdos/labs/0207/start-lab.sh
```

</details>

✅ **Checkpoint:** `systemd is running`, `cgroup v2 with the memory controller`, `sudo works`, your cores and memory,
the `sim/` line, `READY`.

---

### ⭐ Step 1 — The First 60 Seconds (a Quiet Baseline)

You can only call something "high" if you know what normal looks like. Capture the quiet server first:

```bash
sudo apt update && sudo apt install -y sysstat
cd ~/codekerdos/labs/0207
{ uptime; nproc; vmstat 1 5; free -h; ps -eo pid,user,pcpu,pmem,comm --sort=-pcpu | head -6; iostat -xz 1 2; } 2>&1 | tee baseline.txt
```

**🔍 Reading it**

| Output | Look at | Quiet server |
|---|---|---|
| `uptime` | `load average: 1-min, 5-min, 15-min` = processes running **or waiting** for CPU (and uninterruptible disk waits), averaged | Well below `nproc` |
| `vmstat 1 5` | `r` (runnable) · `si`/`so` (swap in/out) · `us sy id wa` (CPU % user, system, idle, I/O wait). Ignore the first line: it's the average since boot | `r` ≤ cores, `si`/`so` 0, `id` high |
| `free -h` | **`available`**: what new programs can still get. `buff/cache` is reusable cache, not "used up" | `available` is a large part of `total` |
| `ps … --sort=-pcpu` | The heaviest processes right now | Nothing near 100% |
| `iostat -xz` | `%util` per disk · `aqu-sz` (queue) · `r_await`/`w_await` (ms per request) | `%util` low |

✅ **Checkpoint:** `baseline.txt` holds all six outputs. Fill in line 1 of `triage.md` (`vim triage.md`).

---

### ⭐ Step 2 — CPU: Saturation, Then `renice`

Start the nightly report as it runs in production, one worker per core, then time a checkout:

```bash
cd ~/codekerdos/labs/0207
python3 sim/bench.py
nohup python3 sim/report-job.py --seconds 900 > report.log 2>&1 &
sleep 20
uptime
vmstat 1 3
ps -eo pid,ni,pcpu,comm --sort=-pcpu | head -6
pidstat -u 1 3 | tail -6
python3 sim/bench.py
```

The report job is legitimate: it just shouldn't slow checkout down. Lower its priority instead of killing it:

```bash
renice -n 19 -p $(pgrep report-job)
ps -o pid,ni,pcpu,comm -C report-job
python3 sim/bench.py
cat bench.txt
```

| Concept | Meaning |
|---|---|
| Load ≈ cores, `r` ≥ cores, `id` near 0 | The CPUs are **saturated**: every extra task waits its turn |
| **Nice** (−20 … 19) | How politely a process shares the CPU. 19 = "give way to everyone". Users can only raise their own niceness; lowering it needs `sudo` |
| `renice` on running PIDs | No restart needed: the scheduler applies it immediately |
| `pgrep report-job` | All the job's processes (the parent and one worker per core) |

Fill in lines 2–4 of `triage.md` (the load from `uptime`, and the two `bench_ms` values from `bench.txt`).

✅ **Checkpoint:** the load climbs towards your core count; `vmstat` shows `us` near 100 and `id` near 0; `report-job`
processes at the top of `ps` with `NI 0`; `bench_ms` with `report_job_nice=0` is clearly higher than the first one;
after `renice`, `NI 19` and the last `bench_ms` (with `report_job_nice=19`) is close to the quiet value again.
Leave the report job running: it finishes on its own (or `pkill report-job` at the end of the lab).

---

### ⭐ Step 3 — Memory: a Leak, Then a Limit

Watch a leak happen (the simulator stops itself at 400 MB, so your machine stays safe):

```bash
cd ~/codekerdos/labs/0207
free -h
python3 sim/leaky.py > leaky.log 2>&1 &
sleep 5
ps -o pid,rss,vsz,comm -C orbit-leaky
sleep 15
ps -o pid,rss,vsz,comm -C orbit-leaky
free -h
pkill orbit-leaky
```

RSS (resident memory, in KB) grows steadily and `available` drops by the same amount. In production a leak keeps going
until the kernel runs out of memory and its **OOM killer** picks a victim: possibly the database, not the leaky
process. The fix while developers find the bug: put the process in a **cgroup** with a memory limit, so only it dies.

```bash
sudo systemd-run --unit=orbit-leaky --uid="$(id -u)" -p MemoryMax=200M -p MemorySwapMax=0 \
  /usr/bin/python3 -u "$HOME/codekerdos/labs/0207/sim/leaky.py" --max-mb 1000
sleep 15
systemctl status orbit-leaky --no-pager | head -8
systemctl show orbit-leaky -p MemoryMax -p Result
journalctl -u orbit-leaky --no-pager | tail -4
journalctl -k --no-pager | grep -iE 'memory cgroup out of memory|oom-kill' | tail -2
```

| Piece | Meaning |
|---|---|
| `systemd-run --unit=… -p MemoryMax=200M` | Run a command as a temporary systemd service in its own cgroup, capped at 200 MB |
| `MemorySwapMax=0` | No escaping into swap (on WSL there is swap; it would just get slower instead of hitting the limit) |
| `--uid="$(id -u)"` | Run as you, not as root |
| `Result=oom-kill` | systemd's record that the kernel killed the unit for exceeding its memory limit |
| Kernel log `Memory cgroup out of memory: Killed process … (orbit-leaky)` | The kernel's side of the same event |

Fill in lines 5 and 6 of `triage.md`. Don't `reset-failed` the unit yet: `verify.sh` reads its result.

✅ **Checkpoint:** RSS grows by about 20 MB a second until 400 MB; then the limited run prints `holding … MB` up to
about 190 MB and is killed: `Active: failed (Result: oom-kill)`, `MemoryMax=209715200`, `Result=oom-kill`, and the
journal shows `A process of this unit has been killed by the OOM killer.`

---

### ⭐ Step 4 — Disk: I/O Wait, Then `ionice`

```bash
cd ~/codekerdos/labs/0207
nohup sim/bulk-writer.sh > bulk.log 2>&1 &
sleep 5
vmstat 1 5
iostat -xz 1 3 | tail -8
pidstat -d 1 5 | tail -6
ionice -c 3 -p $(pgrep -f bulk-writer.sh)
ionice -p $(pgrep -f bulk-writer.sh)
pkill -f bulk-writer.sh
```

| Output | Meaning |
|---|---|
| `wa` in `vmstat`, `b` column | CPU time spent waiting for the disk; processes blocked on I/O (they count in the load average too) |
| `%util` near 100, `aqu-sz` high in `iostat` | The disk is saturated; every request queues |
| `pidstat -d` | `kB_wr/s` per process: which one is writing |
| `ionice -c 3` | **Idle** class: the process only gets the disk when nobody else wants it. Children it starts afterwards inherit it |

Fill in line 7 of `triage.md`. (On WSL the virtual disk is fast and `wa` may stay low; `pidstat -d` still names the writer.)

✅ **Checkpoint:** `kB_wr/s` in the hundreds of thousands for `dd`, the writer's child process; `iostat` shows a busy
device; `ionice -p` prints `idle`; after `pkill`, `bulk.tmp` is gone (the script removes it).

---

### ⭐ Step 5 — The Verdict

Fill in line 8 of `triage.md`: what made checkout slow between 9 and 10? Then compare your quiet `baseline.txt` with
what you saw in Step 2. A triage note always names the **resource**, the **evidence** and the **process**, and
separates the quick fix (renice) from the real one (run the report at night, or on another server).

✅ **Checkpoint:** all eight lines of `triage.md` are filled in.

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 6 — A CPU Budget Instead of a Polite Request  ·  *stretch*

`nice` only matters when the CPU is contested. A cgroup **quota** caps a job even on an idle server: useful for
noisy neighbours.

```bash
sudo systemd-run --unit=orbit-report --uid="$(id -u)" -r -p CPUQuota=50% \
  /usr/bin/python3 "$HOME/codekerdos/labs/0207/sim/report-job.py" --workers 1 --seconds 20
sleep 5
pidstat -u -C report-job 1 3 | tail -3
systemctl show orbit-report -p CPUQuotaPerSecUSec
systemd-cgtop -b -n 1 | head -6
```

✅ **Checkpoint:** `%CPU` around 50 for the worker, `CPUQuotaPerSecUSec=500ms`; `systemd-cgtop` lists the units and
their CPU and memory. `-r` (`--remain-after-exit`) keeps the unit visible after the job ends.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The Cache Keeps Restarting"  ·  ~10 min

> 🎫 **Incident OB-2072 · from Asha:** "I raised the product cache to 300 MB in its service file to make the shop
> faster. Now it's slower than ever, the cache is always cold and `systemctl status` shows a new PID every time I look."

Create the problem:

```bash
sudo tee /etc/systemd/system/orbit-cache.service >/dev/null <<EOF
[Unit]
Description=Orbit Bazaar product cache (lab 0207)

[Service]
User=$USER
Environment=CACHE_MB=300
ExecStart=/usr/bin/python3 -u $HOME/codekerdos/labs/0207/sim/cache.py
MemoryMax=128M
MemorySwapMax=0
Restart=always
RestartSec=2
EOF
sudo systemctl daemon-reload
sudo systemctl start orbit-cache
```

Investigate:

```bash
sleep 15
systemctl status orbit-cache --no-pager | head -6
systemctl show orbit-cache -p NRestarts -p Result -p MemoryMax
journalctl -u orbit-cache -n 12 --no-pager
```

1. What is killing the cache, and why does it never stay up?
2. The memory limit is the team's budget for this service. What's the right fix?
3. Fix it **without editing the original unit file**, and prove it stays up.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. The kernel's OOM killer, inside the service's cgroup: `CACHE_MB=300` makes it try to hold 300 MB, but `MemoryMax=128M`
   caps it, so it is killed (`Result=oom-kill`, journal: `A process of this unit has been killed by the OOM killer`)
   before it ever prints `cache warm`. `Restart=always` starts it again 2 seconds later, it's killed again:
   `NRestarts` keeps growing and the cache is never warm.
2. Make the cache fit its budget (`CACHE_MB` below 128 with room for Python itself, so 64). Raising `MemoryMax` is a
   capacity decision for the team, not a quick fix: the limit is what protects the rest of the server.
3. A **drop-in** overrides one setting and survives package or config updates of the original file
   (`sudo systemctl edit orbit-cache` does the same in an editor):

```bash
sudo mkdir -p /etc/systemd/system/orbit-cache.service.d
printf '[Service]\nEnvironment=CACHE_MB=64\n' | sudo tee /etc/systemd/system/orbit-cache.service.d/override.conf
sudo systemctl daemon-reload
sudo systemctl restart orbit-cache
systemctl cat orbit-cache | tail -3
sleep 10
systemctl show orbit-cache -p NRestarts -p ActiveState -p Environment
sleep 10
systemctl show orbit-cache -p NRestarts
journalctl -u orbit-cache -n 2 --no-pager
```

   `Environment=CACHE_MB=64`, `ActiveState=active`, the same `NRestarts` both times, and the journal ends with
   `orbit-cache: cache warm, 64 MB, serving`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0207/incident.md <<'EOF'
Symptom: <what Asha saw, and what systemctl and the journal showed>
Cause:   <why it was killed, and why it never stopped restarting>
Fix:     <what you changed, where, and the proof>
EOF
vim ~/codekerdos/labs/0207/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0207/incident.md <<'EOF'
Symptom: the cache was always cold and got a new PID every few seconds; systemctl showed Result=oom-kill and a growing NRestarts; the journal said A process of this unit has been killed by the OOM killer
Cause:   CACHE_MB=300 made the cache try to hold 300 MB inside a MemoryMax=128M cgroup, so the kernel OOM-killed it before it was warm, and Restart=always started it again every 2 seconds
Fix:     drop-in /etc/systemd/system/orbit-cache.service.d/override.conf with Environment=CACHE_MB=64, daemon-reload, restart; the service stays active, NRestarts stops growing and the journal shows cache warm, 64 MB; MemoryMax stays at the agreed 128M
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0207/incident.md
```

The command prints `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Nobody triages from scratch: dashboards (Prometheus and Grafana in Phase 8) already show CPU, load, memory and disk
  per server, and alerts fire on saturation **before** customers notice. The commands here are what you run once
  you've logged in to the one server the dashboard points at.
- `sar` (from `sysstat`) keeps history, so "what happened at 9:15?" can still be answered at 11:00.
- Every service runs with limits: systemd `MemoryMax`/`CPUQuota`, and in Kubernetes (Phase 6) `resources.limits`,
  which are the same cgroups. `OOMKilled` in `kubectl describe pod` is this lab's `Result=oom-kill`.
- Batch jobs run off-peak, on separate servers, or at low priority (`Nice=` and `IOSchedulingClass=idle` in their unit).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0207
cat > ~/codekerdos/labs/0207/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0207 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0207/verify-result.txt for submission. Needs Linux with systemd. Changes nothing.
set -u
LAB=0207; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
filled()   { [ -s "$1" ] && ! grep -q '<[^>]*>' "$1"; }
incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$1")" -eq 3 ]; }
command -v systemctl >/dev/null || { echo "❌ Run this lab and verify.sh on Linux with systemd (WSL2 or your EC2 instance)."; exit 1; }
T="$DIR/triage.md"
ans() { sed -n "$1p" "$T" | sed 's/^[^:]*:[[:space:]]*//; s/[[:space:]]*$//'; }
ms()  { grep "report_job_nice=$1\$" "$DIR/bench.txt" | sed 's/.*bench_ms=\([0-9]*\).*/\1/' | tail -1; }
c_baseline() { B="$DIR/baseline.txt"; grep -q 'load average' "$B" && grep -q 'swpd' "$B" && grep -q '^Mem:' "$B" && grep -q '%util' "$B"; }
c_sysstat()  { [ "$(dpkg-query -W -f='${db:Status-Abbrev}' sysstat 2>/dev/null | tr -d ' ')" = ii ]; }
c_bench()    { A=$(ms 0); Z=$(ms 19); [ -n "$A" ] && [ -n "$Z" ] && [ $((A * 10)) -gt $((Z * 12)) ]; }
c_triage1()  { filled "$T" && [ "$(ans 1)" = "$(nproc)" ] && ans 2 | grep -qE '^[0-9]+([.,][0-9]+)?$' \
               && [ "$(ans 3)" = "$(ms 0)" ] && [ "$(ans 4)" = "$(ms 19)" ]; }
c_oom()      { [ "$(systemctl show orbit-leaky -p Result --value)" = oom-kill ] && [ "$(systemctl show orbit-leaky -p MemoryMax --value)" = 209715200 ]; }
c_triage2()  { ans 5 | grep -qE '^(209715200|200M)$' && [ "$(ans 6)" = oom-kill ] && ans 7 | grep -qiE '^(dd|bulk-writer)' && [ "$(ans 8 | tr '[:upper:]' '[:lower:]')" = cpu ]; }
c_nojobs()   { ! pgrep -f bulk-writer.sh && ! pgrep orbit-leaky; }
c_cache()    { [ "$(systemctl show orbit-cache -p ActiveState --value)" = active ] \
               && systemctl show orbit-cache -p Environment --value | grep -q 'CACHE_MB=64' \
               && [ -f /etc/systemd/system/orbit-cache.service.d/override.conf ] \
               && grep -q '^MemoryMax=128M' /etc/systemd/system/orbit-cache.service && grep -q 'CACHE_MB=300' /etc/systemd/system/orbit-cache.service; }
c_stable()   { N1=$(systemctl show orbit-cache -p NRestarts --value); sleep 6; [ "$N1" = "$(systemctl show orbit-cache -p NRestarts --value)" ] && c_cache; }
c_incident() { incident "$DIR/incident.md" && grep -qi 'oom' "$DIR/incident.md"; }
c_quota()    { [ "$(systemctl show orbit-report -p CPUQuotaPerSecUSec --value)" = 500ms ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "sysstat installed"                                "Step 1: sudo apt install -y sysstat" c_sysstat
check 10 core    "baseline.txt: uptime, vmstat, free, iostat"       "Step 1: the { …; } | tee baseline.txt line" c_baseline
check 15 core    "bench.txt: faster after renice 19"                "Step 2: bench.py before and after renice" c_bench
check 10 core    "triage.md lines 1–4 match your system"            "Steps 1–2: nproc, uptime, the two bench_ms values" c_triage1
check 15 core    "orbit-leaky stopped by MemoryMax=200M (oom-kill)" "Step 3: the systemd-run line; don't reset-failed it" c_oom
check 10 core    "triage.md lines 5–8"                              "Steps 3–5: systemctl show, pidstat -d, the verdict" c_triage2
check 5  core    "No simulator left running"                        "pkill -f bulk-writer.sh; pkill orbit-leaky" c_nojobs
check 20 core    "Fix-it: cache active with a drop-in, not restarting" "Fix-it, question 3: override.conf with CACHE_MB=64" c_stable
check 10 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 10 stretch "orbit-report capped at CPUQuota=50%"              "Step 6" c_quota
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0207/verify.sh.tmp ~/codekerdos/labs/0207/verify.sh && chmod +x ~/codekerdos/labs/0207/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0207/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0207/verify.sh
```

| Check | Points |
|---|---|
| Baseline and `sysstat` | 15 |
| CPU: renice measured, triage lines 1–4 | 25 |
| Memory: OOM kill in a cgroup, triage lines 5–8, nothing left running | 30 |
| Fix-it and `incident.md` | 30 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0207/verify-result.txt`
2. `~/codekerdos/labs/0207/triage.md`, `bench.txt` and `incident.md`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| WSL: `✖ cgroup v2 is not active`; Step 3's unit is never killed | WSL started with the old (v1) memory controller | In Windows, `notepad $env:USERPROFILE\.wslconfig`, add `[wsl2]` and `kernelCommandLine = cgroup_no_v1=all` on two lines; PowerShell: `wsl --shutdown`; reopen Ubuntu. Or do the lab on EC2 |
| Step 3: `holding 400 MB` and still not killed | `MemorySwapMax=0` missing, so it swapped instead | Copy the whole `systemd-run` line again: `sudo systemctl reset-failed orbit-leaky` first if the name is taken |
| `Unit orbit-leaky.service was already loaded or has a fragment file` | The unit from an earlier try is still there | `sudo systemctl stop orbit-leaky; sudo systemctl reset-failed orbit-leaky`, then run it again |
| `renice: failed to set priority … Permission denied` | You tried to **lower** a niceness (e.g. back to 0) as a normal user | Raising it (towards 19) works without `sudo`; lowering needs `sudo renice` |
| Step 2: `bench_ms` barely changes | Only one core and a very fast CPU, or the job already finished | `pgrep report-job` (start it again if empty); run `bench.py` twice each time |
| `pidstat: command not found` | `sysstat` not installed | Step 1 |
| The machine feels sluggish after the lab | A simulator is still running | `pkill report-job; pkill orbit-leaky; pkill -f bulk-writer.sh` |
| `verify.sh: Permission denied`, or it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal, then run `~/codekerdos/labs/0207/verify.sh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`:

```bash
pkill report-job; pkill orbit-leaky; pkill -f bulk-writer.sh; true
sudo systemctl disable --now orbit-cache
sudo rm -f /etc/systemd/system/orbit-cache.service
sudo rm -rf /etc/systemd/system/orbit-cache.service.d
sudo systemctl daemon-reload
sudo systemctl reset-failed orbit-leaky orbit-cache orbit-report 2>/dev/null; true
rm -f ~/codekerdos/labs/0207/bulk.tmp
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Start with the same few commands every time: `uptime`, `vmstat 1 5`, `free -h`, `ps`/`top`, `pidstat`, `iostat -xz`.
- Load average is a queue length: compare it with `nproc`. `wa` and `%util` point at the disk; falling `available`
  and growing RSS at memory.
- `renice` and `ionice` change priorities of running processes without a restart; quotas and limits come from cgroups.
- `MemoryMax` turns "the server fell over" into "one service was OOM-killed": visible as `Result=oom-kill`.
- A restart loop hides the real error: read `NRestarts`, `Result` and the journal, then fix with a drop-in.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- `perf`, flame graphs and eBPF tools (`bcc`, `bpftrace`) for "which function is slow"
- Swap tuning (`vm.swappiness`), huge pages and `oom_score_adj`
- Pressure Stall Information (`/proc/pressure/*`): how long tasks waited for CPU, memory or I/O

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Brendan Gregg: the USE method](https://www.brendangregg.com/usemethod.html) · [Linux performance analysis in 60 seconds](https://www.brendangregg.com/Articles/Netflix_Linux_Perf_Analysis_60s.pdf)
- `man 8 vmstat` · `man 1 pidstat` · `man 1 iostat` · `man 1 renice` · `man 1 ionice`
- [`systemd-run`](https://www.freedesktop.org/software/systemd/man/latest/systemd-run.html) · [`systemd.resource-control` (MemoryMax, CPUQuota)](https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0208 — "The Disk Is Full": Space, Inodes, Deleted-but-Open Files and logrotate](0208-disk-full.md)
