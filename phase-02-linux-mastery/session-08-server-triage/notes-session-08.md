# Session Notes — Session 8: Server Triage

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 2 · Linux Mastery | 8 of 10 in Phases 1–2 | [0207](0207-slow-server.md) · [0208](0208-disk-full.md) · [cheat sheet](../session-05-filesystem-permissions/cheatsheet-linux.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

When a server is slow or broken, you don't guess: a fixed routine of commands tells you **which resource** is
exhausted (CPU, memory, disk space, inodes) and **which process** is responsible, and the fix is the smallest change
that removes the cause: a lower priority, a memory limit, a cleanup, a rotated log.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:05 | The USE method: Utilization, Saturation, Errors, for every resource |
| 0:05–1:00 | Lab [0207](0207-slow-server.md): baseline, CPU and `renice`, a leak contained by `MemoryMax`, I/O and `ionice`, a restart loop |
| 1:00–1:55 | Lab [0208](0208-disk-full.md): a data disk that fills up three different ways, and logrotate |
| 1:55–2:00 | Recap and [quiz](quiz-session-08.md) |

> 🍎 Mac users do both labs on their EC2 instance.

> 🚀 Stretch steps and any unfinished Fix-it are **homework**. Submit both `verify-result.txt` files
> before Session 9.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **USE method** | For each resource: how busy, how much waiting, any errors | CPU, memory, disk, network |
| **Load average** | Runnable + waiting-on-disk tasks, averaged over 1, 5, 15 min | Compare with `nproc` |
| **`vmstat` columns** | `r` runnable · `b` blocked · `si`/`so` swap · `us sy id wa` | Ignore the first line |
| **`available` memory** | What new programs can still get (free + reclaimable cache) | Not `free` |
| **RSS** | Memory a process really holds | Growing RSS = a leak |
| **Nice** | −20 … 19; higher = gives way | `renice -n 19 -p PID` |
| **cgroup** | A kernel group with limits; systemd puts every service in one | `MemoryMax`, `CPUQuota` |
| **OOM killer** | Kills a process when memory runs out (in the cgroup or the whole system) | `Result=oom-kill`, kernel log |
| **I/O wait** · **`%util`** | CPU idle because it waits for the disk · how busy the disk is | `ionice -c 3` |
| **Inode** | One per file or folder; a fixed number per filesystem | `df -i` |
| **Deleted but open** | A removed name whose file a process still holds | `lsof +L1`; `: > /proc/PID/fd/N` |
| **logrotate** | Rotates, compresses and deletes old logs on a schedule | `copytruncate`, `maxsize`, `su` |

![Server triage with the USE method](images/0207-triage-use.svg)

![Three ways a disk is full](images/0208-disk-full.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `uptime` · `nproc` | Load average · number of CPU cores |
| `vmstat 1 5` · `free -h` | CPU, memory, swap and I/O at a glance · memory with `available` |
| `ps -eo pid,ni,pcpu,pmem,rss,comm --sort=-pcpu \| head` | Busiest processes with niceness and memory |
| `pidstat -u 1 3` · `pidstat -d 1 3` · `iostat -xz 1 3` | CPU per process · disk per process · per disk (`sysstat`) |
| `renice -n 19 -p $(pgrep name)` · `ionice -c 3 -p PID` | Lower CPU priority · disk priority idle |
| `sudo systemd-run --unit=x --uid="$(id -u)" -p MemoryMax=200M -p MemorySwapMax=0 cmd` | Run a command in a memory-limited cgroup |
| `systemctl show <unit> -p Result -p NRestarts -p MemoryMax` | Why a unit died, how often it restarted, its limit |
| `journalctl -k \| grep -i oom` | Kernel OOM messages |
| `df -hT` · `df -i` · `findmnt` · `lsblk` | Space · inodes · mounts · block devices |
| `du -xh --max-depth=1 /path 2>/dev/null \| sort -h` | Which folder holds the space |
| `find /path -xdev -type f -size +100M` | Big files on one filesystem |
| `ls -1t \| tail -n +3` | Everything except the newest two |
| `find /path -type f -name 'sess-*' -delete` | Delete many files without "argument list too long" |
| `lsof -nP +L1 /mount` · `ls -l /proc/PID/fd` | Deleted-but-open files · a process's open files |
| `sudo logrotate -d /etc/logrotate.d/app` · `-f` | Dry run · force a rotation |
| `journalctl --disk-usage` · `sudo apt clean` | Journal size · empty the APT download cache |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Restarting the server first | The evidence is gone and the problem comes back | Triage first, write it down, then act |
| Reading `free` instead of `available` | "The server has no memory!" when it's just cache | Look at `available` |
| Load 4 on a 16-core server = "high" | It isn't: 25% busy | Always compare with `nproc` |
| `kill -9` on a legitimate batch job | Lost work, re-run later | `renice` / `ionice`, or reschedule it |
| Raising `MemoryMax` to stop OOM kills | The leak eats more of the server before it dies | Fix the config or the leak; the limit is the safety net |
| Only checking `df -h` | Inode exhaustion goes unnoticed | `df -h` **and** `df -i` |
| `rm` on a log a process still writes | Space isn't freed until the process closes it | Truncate (`: > file`) or rotate with `copytruncate` |
| Deleting old releases with a glob | The live one (`current`) disappears | Preview the list; keep the newest N |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Dashboards and alerts (Prometheus, Grafana and Alertmanager in Phase 8) watch CPU, load, memory, disk **and** inodes,
  and page someone at 80–85%, long before customers notice.
- Every service has limits: systemd `MemoryMax`/`CPUQuota`, Kubernetes `resources.limits` (the same cgroups). An
  `OOMKilled` pod in Phase 6 is this session's `Result=oom-kill`.
- Data lives on separate volumes that can be grown online; logs are shipped off the server (Loki or ELK in Phase 8)
  and rotated locally after a short time.
- Every incident ends with a short write-up: symptom, evidence, cause, fix, and what stops it happening again: the
  `incident.md` you've been writing since Phase 1.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** use AI to interpret triage output, then check its reasoning against the numbers.

**Try it:** paste the **numbers only** from your own `baseline.txt` and Step 2 output, with no hostnames or usernames:

```text
A 2-core Ubuntu server. Quiet: load 0.10, vmstat us 2 id 97 wa 0, free available 3.1Gi of 3.8Gi.
During the incident: load 2.4, vmstat r 3 us 99 id 0 wa 0, available 3.0Gi, iostat %util 2.
Which resource is the bottleneck, what evidence supports that, and what would you check next?
```

**Prove it:** every claim must point at a number you gave. If the AI says "memory pressure", ask which number shows it
(here: none, `available` barely moved).

**What to look for:** the right answer is CPU saturation (load > cores, `id` 0, `r` > cores) with no memory or disk
pressure; the next step is `ps`/`pidstat -u` to find the process. Weak answers list every possible cause without using
your numbers.

**Takeaway:** AI can structure a triage; only your measurements can confirm it.

> Follow the [AI guidelines](../../ai-guidelines.md): share numbers and command names, not hostnames, IPs, usernames,
> process arguments with secrets, or log lines with customer data.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. A server is "slow". Which commands do you run first, and what do you look for in each?
2. What is load average? Is a load of 8 high?
3. What's the difference between `free` and `available` in `free -h`?
4. How do you find a memory leak, and how do you stop it from taking the whole server down?
5. What is the OOM killer? How do you know it killed something?
6. `df -h` shows 40% used, but writing a file fails with "No space left on device". What's going on?
7. You deleted a 10 GB log and `df` didn't change. Why, and what do you do?
8. How would you configure log rotation for an application that keeps its log file open?
9. What's the difference between `nice` and a cgroup `CPUQuota`?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Brendan Gregg: the USE method](https://www.brendangregg.com/usemethod.html) · [`systemd.resource-control`](https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html)
- `man 8 vmstat` · `man 1 pidstat` · `man 8 lsof` · `man 8 logrotate`

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 9 — Networking and Scripting: the network toolkit, a site-down drill, and your first real
shell scripts.
