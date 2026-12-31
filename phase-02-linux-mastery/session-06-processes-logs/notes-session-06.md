# Session Notes — Session 6: Processes, Services and Logs

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 2 · Linux Mastery | 6 of 10 in Phases 1–2 | [0203](0203-processes-signals-services.md) · [0204](0204-logs-text-tools.md) · [cheat sheet](../session-05-filesystem-permissions/cheatsheet-linux.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Every running program is a **process** you can inspect and signal; the ones a server must always run
are **systemd services** that start at boot and restart on failure; and when something goes wrong, small
text tools joined by **pipes** pull the answer out of the **logs**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Processes, PID 1, signals: the four you'll use |
| 0:10–1:10 | Lab [0203](0203-processes-signals-services.md): jobs, signals, a runaway process, a real systemd service |
| 1:10–1:50 | Lab [0204](0204-logs-text-tools.md): find the afternoon incident in 2,400 log lines |
| 1:50–2:00 | Recap and [quiz](quiz-session-06.md) |

> 🍎 Mac users do lab 0203 on their EC2 instance; lab 0204 works on the Mac.

> 🚀 Stretch steps and any unfinished Fix-it are **homework**. Submit both `verify-result.txt` files
> before Session 7.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Process** · **PID** · **PPID** | A running program · its id · its parent's id | `ps -ef`, `top`, `pgrep -af` |
| **PID 1** | systemd, the first process; every process descends from it | It also manages services |
| **Foreground / background** | Holds your prompt / doesn't (`&`) | `jobs`, `fg`, `bg`, Ctrl+Z |
| **Signal** | A message to a process | HUP 1 reload · INT 2 Ctrl+C · TERM 15 stop · KILL 9 now |
| **Graceful shutdown** | Finish work, clean up, exit on TERM | KILL can't be caught: last resort |
| **Service / unit** | A program systemd manages, described in a `.service` file | `ExecStart`, `Restart`, `WantedBy` |
| **enable vs start** | Start at boot vs start now | `enable --now` does both |
| **Journal** | systemd's central log | `journalctl -u <svc>` |
| **Exit status 203/EXEC** | systemd couldn't run the program | Wrong path in `ExecStart` |
| **Log fields** | Space-separated columns in each line | `awk '{print $9}'` |
| **Pipe** `\|` | Output of one command → input of the next | Small tools, big answers |
| **stdout / stderr** | Normal output / error output | `>` / `2>`; `2>&1` both |

![Processes, signals and services](images/0203-processes-services.svg)

![Pipes and log fields](images/0204-pipes-fields.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `ps -ef` · `ps aux --sort=-%cpu \| head` | All processes · busiest first |
| `top` (q quits) · `pgrep -af <name>` | Live view · find by name |
| `kill <pid>` · `kill -HUP` · `kill -9` · `pkill -f <pattern>` | TERM · reload · KILL · by pattern |
| `cmd &` · `jobs` · `fg` · `bg` · Ctrl+Z · Ctrl+C | Job control |
| `systemctl status\|start\|stop\|restart <svc>` | Control a service |
| `systemctl enable --now <svc>` · `disable` | Start at boot and now · don't start at boot |
| `sudo systemctl daemon-reload` | Re-read unit files after editing |
| `systemctl reset-failed <svc>` | Clear a start-limit failure |
| `journalctl -u <svc> -n 50 -f --since "10 min ago" -p err` | A service's logs |
| `grep -c` · `-v` · `-i` · `-E 'a\|b'` | Count · invert · ignore case · alternatives |
| `awk '{print $1}'` · `awk '$9 >= 500'` | Print a field · filter by a field |
| `cut -d: -f2` | Split on `:` and keep field 2 |
| `sort \| uniq -c \| sort -rn \| head` | Rank by frequency |
| `sort -k11 -rn` | Sort by column 11, numbers, biggest first |
| `tail -f file \| grep --line-buffered x` | Follow a live log, filtered |
| `> · >> · 2> · 2>&1 · tee -a` | Redirect: overwrite · append · errors · both · screen and file |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| `kill -9` first | No clean shutdown; half-written files | `kill` (TERM), wait, then `-9` if needed |
| Editing a unit without `daemon-reload` | systemd still runs the old version | `daemon-reload`, then `restart` |
| `start` without `enable` | Works now, gone after reboot | `enable --now` |
| Relative paths in `ExecStart` | `203/EXEC` | Full paths: `/usr/bin/python3` |
| `uniq -c` without `sort` | The same value counted in pieces | `sort \| uniq -c` |
| `grep 500` to count HTTP 500s | Matches bytes, paths, times too | `awk '$9 == 500'` |
| `>` when you meant `>>` | The report loses everything before | `>>` to append |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- `systemctl status <svc>`, `journalctl -u <svc> -n 50` and `top` are the first three commands in most
  incidents on a Linux server.
- Unit files live in Git and are installed by automation (later phases); services run as their own
  users with sandboxing options.
- Logs are shipped to a central place (CloudWatch Logs in Phase 3) and searched with queries that look a
  lot like `grep | awk | sort | uniq -c`.
- Docker and Kubernetes send TERM, wait, then KILL, exactly like systemd: programs that handle TERM shut
  down cleanly in all of them.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** use AI to write a one-line log query, then prove it on the real log.

**Try it:**

```text
I have an nginx-style access log where field 9 is the HTTP status and field 7 is the path.
Give me one shell command that prints the 3 paths with the most 404 errors, with counts.
```

**Prove it:** run the AI's command on `~/codekerdos/labs/0204/access.log`, and compare with:

```bash
awk '$9 == 404 {print $7}' access.log | sort | uniq -c | sort -rn | head -3
```

**What to look for:** common AI mistakes are `grep 404` (matches 404 anywhere, as in the Fix-it),
`uniq -c` without `sort`, or `sort -r` without `-n`. If the numbers differ, find out which tool is
wrong.

**Takeaway:** a one-liner is only right if the numbers match a method you trust.

> Follow the [AI guidelines](../../ai-guidelines.md): never paste real logs with IPs, emails or tokens
> into an online AI tool; describe the format instead, as above.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What is a process? What are PID and PPID? What is PID 1?
2. What's the difference between `kill` and `kill -9`? When would you use each?
3. A service doesn't start after a reboot. What do you check?
4. How do you see the logs of a systemd service from the last 10 minutes?
5. What does `systemctl enable` do that `systemctl start` doesn't?
6. Find the top 5 IP addresses in an access log with one command.
7. What's the difference between `>`, `>>`, `2>` and `2>&1`?
8. A server's CPU is at 100%. Walk me through how you find and handle the cause.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) · [journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [GNU grep](https://www.gnu.org/software/grep/manual/grep.html) · [GNU awk](https://www.gnu.org/software/gawk/manual/gawk.html)
- [Bash manual: Redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 7 — Packages and SSH: install software the production way (vendor repositories,
signing keys, pinned versions, security updates), then log in to a server with keys only.
