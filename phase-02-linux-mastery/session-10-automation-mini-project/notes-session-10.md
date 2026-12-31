# Session Notes — Session 10: Automation, Cron and Mini Project 1

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 2 · Linux Mastery | 10 of 10 in Phases 1–2 | [0212](0212-functions-cron-automation.md) · 🏗️ [0213 Mini Project 1](0213-mini-project-1-system-monitor.md) · 📝 [Assignment Phase 2](assignment-phase-2-shell-automation.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Scripts that run unattended need **strict mode, functions, logging, clean-up and full paths**; cron
runs them on a schedule; and Mini Project 1 combines all of Phase 2 into a monitor that measures CPU,
memory and disk, and raises alerts.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:05 | Why "works when I run it" isn't enough for a 3 a.m. job |
| 0:05–0:50 | Lab [0212](0212-functions-cron-automation.md): strict mode, functions, dry run, cron |
| 0:50–1:50 | 🏗️ [Mini Project 1](0213-mini-project-1-system-monitor.md), **built live together**: Parts A–F |
| 1:50–2:00 | Phase 2 recap; homework briefing: rebuild MP1, the [assignment](assignment-phase-2-shell-automation.md), the [quiz](quiz-session-10.md) |

> 🏠 **Homework:** rebuild `sysmon.sh` from a blank file and add one extension; the Phase 2 assignment;
> the quiz. Submit before Phase 3 starts.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| `set -e` | Stop at the first failing command | No carrying on in a broken state |
| `set -u` | Unset variables are errors | `$LOGIDR` typo → error, not `/` |
| `set -o pipefail` | A pipe fails if any part fails | Not just the last command |
| **Function** | `name() { local x=$1; …; }` | Call like a command; returns an exit code; `echo` to return text |
| `log` / `die` / `usage` | One way to report, one way to fail, one way to explain | Timestamps; exit 1 / exit 2 |
| `trap cleanup EXIT` | Run `cleanup` however the script ends | No leftover temp files |
| **Dry run** `-n` | Show what would happen; change nothing | Always before destructive runs |
| `HERE="$(cd "$(dirname "$0")" && pwd)"` | The script's own folder, as a full path | Logs land in the right place from cron |
| **Crontab** | `min hour day month weekday command` | `*/5`, `30 2 * * *`, `0 9 * * 1-5` |
| **Cron's environment** | Starts in `~`, `PATH=/usr/bin:/bin`, no screen | Full paths; `>> log 2>&1` |
| **Integer-only comparisons** | `-gt` compares whole numbers | Round, or compare in `awk` |
| **Metrics** | `/proc/stat` (CPU, two samples), `/proc/meminfo` (`MemAvailable`), `df -P` | 🍎 `top -l 2`, `vm_stat`, `df -P` |

![Cron, functions and logging](images/0212-cron-functions.svg)

![The sysmon flow](images/0213-sysmon-flow.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `set -euo pipefail` | Strict mode (first line after the shebang and header) |
| `trap 'cmd' EXIT` | Run `cmd` when the script exits |
| `mktemp` | Create a unique temporary file |
| `find <dir> -name '*.log' -mtime +7` | Files older than 7 days |
| `tar -czf out.tar.gz -C <dir> -T list.txt` | Archive the files named in a list |
| `ls -1t` · `tail -n +6` | Newest first · everything from line 6 on |
| `EDITOR=vim crontab -e` · `crontab -l` | Edit · show your crontab |
| `crontab -l \| grep -v <x> \| crontab -` | Remove lines matching `<x>` |
| `df -P <path>` | Disk usage in a portable format |
| `yes > /dev/null &` | Keep one CPU core busy (load test); `kill %1` to stop |
| `bash -n script` · `bash -x script` | Check syntax · trace execution |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| No `set -u` | Typos become empty strings, sometimes `rm -rf /…` | `set -euo pipefail` |
| Destructive script without a dry run | You find the bug after the data is gone | `-n` first, always |
| Relative paths in cron | `not found`, files in `~` | Full paths everywhere |
| No `>> log 2>&1` on a cron line | Errors vanish | Redirect and read the log |
| Testing an alert by filling the disk | You cause the outage you wanted to detect | Test config with tiny thresholds |
| Comparing decimals with `-gt` | Silent "OK" for a real problem | Whole numbers, or `awk` |
| Deleting the release `current` points to | Site down | Protect it explicitly (assignment Task A) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Unattended scripts: strict mode, logging, dry run, clean-up, in Git, reviewed and linted.
- Scheduling: cron on servers; systemd timers; Kubernetes CronJobs (Phase 6); AWS EventBridge Scheduler
  (Phase 3).
- Monitoring: agents measure, a central system stores history and alerts people (CloudWatch in Phase 3;
  Prometheus and Grafana later). Your `sysmon.sh` is the same idea in 80 lines.
- A failed cron job must be **noticed**: exit codes feed alerts, and "no data" is itself an alert.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min) — Generate & Explain Scripts With AI

**Goal:** the syllabus's Phase 2 AI skill: let AI **generate** a script and **explain** one, then prove
both.

**Try it:**

```text
Write a bash script that prints a warning when the disk holding / is more than 80% full.
It must work on Ubuntu and macOS, use set -euo pipefail, and exit 1 when it warns.
Then explain each line in one sentence.
```

**Prove it:** save the AI's script as `ai-disk.sh` in `~/codekerdos/labs/0213`, then:

```bash
bash -n ai-disk.sh
sed 's/80/1/' ai-disk.sh > ai-disk-test.sh
bash ai-disk.sh; echo "exit: $?"
bash ai-disk-test.sh; echo "exit: $?"
```

**What to look for:** common AI slips: `df -h` parsing that breaks on macOS (use `df -P`), comparing
`85%` (with the `%`) using `-gt`, a `grep`/`awk` that picks the wrong column, or no exit code. Does its
explanation match what the script **actually** does when you run it?

**Takeaway:** AI writes a first draft in seconds; your tests decide if it ships. That's how you'll use
AI for Jenkinsfiles, Dockerfiles and Terraform in the phases to come.

> Follow the [AI guidelines](../../ai-guidelines.md).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What do `set -e`, `set -u` and `set -o pipefail` do? Give an example of a bug each one prevents.
2. Why use functions in a shell script? How does a function return a value?
3. What is `trap` used for?
4. Write a crontab line that runs a script every weekday at 07:30.
5. A script works in your terminal but fails in cron. What are the usual causes?
6. How would you monitor CPU, memory and disk usage with a shell script? How do you test the alerts?
7. How do you compare decimal numbers in bash?
8. How would you safely delete old releases on a server?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Bash manual: The Set builtin](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html) · [Shell functions](https://www.gnu.org/software/bash/manual/html_node/Shell-Functions.html)
- `man 5 crontab` · [crontab.guru](https://crontab.guru/)
- [proc(5): `/proc/stat`, `/proc/meminfo`](https://man7.org/linux/man-pages/man5/proc.5.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** Phase 3 — Cloud Fundamentals, AWS first: IAM, EC2, S3, RDS, VPC, security groups and
CloudWatch. Your Linux skills from Phase 2 run on every EC2 instance you'll create.
