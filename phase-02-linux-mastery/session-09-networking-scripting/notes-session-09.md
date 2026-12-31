# Session Notes — Session 9: Networking Basics and Your First Scripts

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 2 · Linux Mastery | 9 of 10 in Phases 1–2 | [0209](0209-networking-toolkit.md) · [0210](0210-site-down-troubleshooting.md) · [0211](0211-shell-scripting-fundamentals.md) · [cheat sheet](cheatsheet-shell-scripting.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Every request needs four links (name → IP, reach, port, program) and you troubleshoot them bottom-up;
then you turn commands you trust into a **script** with variables, tests, loops and an exit code, so
the computer can check them for you.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:05 | The four links of a request, on one slide |
| 0:05–0:40 | Lab [0209](0209-networking-toolkit.md): addresses, DNS, ports, `curl`, `ping`, `nc` |
| 0:40–1:10 | Lab [0210](0210-site-down-troubleshooting.md): five "site is down" tickets with the ladder |
| 1:10–1:55 | Lab [0211](0211-shell-scripting-fundamentals.md): build `healthcheck.sh` step by step |
| 1:55–2:00 | Wrap-up; the [quiz](quiz-session-09.md) is homework |

> 🚀 Stretch steps, any unfinished Fix-it and the quiz are **homework**. Submit all three
> `verify-result.txt` files before Session 10, and bring a working `healthcheck.sh`: Session 10 builds on
> it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Networking

| Concept | What it means | Remember |
|---|---|---|
| **IP address** | A machine's address on a network | `127.0.0.1` this machine · 10/172.16–31/192.168 private · public = what the internet sees |
| **DNS** | Turns names into IPs | A · AAAA · CNAME (alias) · MX (mail) · TTL (cache time) |
| `/etc/hosts` | Local name list, read **before** DNS | `dig` ignores it; `curl` and `getent` don't |
| **Port** | Which program on the machine gets the traffic | 22 SSH · 80 HTTP · 443 HTTPS · 53 DNS |
| **Bind address** | Where a program listens | `0.0.0.0` everyone · `127.0.0.1` this machine only |
| **HTTP status** | The server's answer | 200 · 301/302 · 404 · 500/502/503 |
| **Refused vs timeout** | Machine said "nothing here" vs nothing answered | Port/process vs reach (wrong IP, firewall) |
| **Troubleshooting ladder** | Name → Reach → Port → Process → HTTP → Logs | Bottom-up; each rung rules out the ones below |

![The request path](images/0209-request-path.svg)

![The troubleshooting ladder](images/0210-troubleshooting-ladder.svg)

### Shell scripting

| Concept | What it means | Remember |
|---|---|---|
| **Shebang** | `#!/usr/bin/env bash` on line 1 | Chooses the interpreter |
| **Variables** | `NAME=value` · `"$NAME"` | No spaces around `=`; always quote |
| **Arguments** | `$1` · `$#` · `$@` · `$0` | Check `$#`, print usage, `exit 2` |
| **Tests** | `[ "$a" = "$b" ]` · `-eq -ne -lt -gt` · `-f -d -z -n` | Spaces inside `[ ]` |
| **if / case** | Decisions | `if …; then … fi` · `case … esac` |
| **Loops** | `for x in list` · `while read -r line; do … done < file` | Never `for x in $(cat file)` |
| **Exit codes** | `0` OK · `1` failure · `2` usage | Programs read the exit code, people read the text |
| `bash -x` | Print every command before it runs | The fastest debugger |

![Anatomy of a script](images/0211-script-anatomy.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `ip -br addr` · `hostname -I` (🍎 `ifconfig`, `ipconfig getifaddr en0`) | Your addresses |
| `curl -s https://checkip.amazonaws.com` | Your public IP |
| `dig +short <name>` · `dig +short MX <domain>` · `nslookup <name>` | DNS lookups |
| `getent hosts <name>` | Resolve like normal programs do (uses `/etc/hosts`) |
| `ss -tlnp` · `netstat -tln` (🍎 `lsof -nP -iTCP -sTCP:LISTEN`) | What listens where |
| `curl -I` · `curl -v` · `curl -L` · `curl -s -o /dev/null -w '%{http_code}'` | Headers · details · follow redirects · status only |
| `curl --resolve name:port:ip <url>` | Skip DNS for one request |
| `ping -c 3 <host>` · `nc -zv <host> <port>` | Reach · port open? |
| `chmod +x s.sh` · `./s.sh` · `bash -x s.sh` | Make runnable · run · debug |
| `echo $?` | Exit code of the last command |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Restarting things before diagnosing | The cause disappears, and comes back | Climb the ladder first; restart only if the ladder says so |
| Trusting `dig` for a name in `/etc/hosts` | "DNS is broken" when it isn't | `getent hosts <name>` |
| Binding an admin tool to `0.0.0.0` | Anyone who can reach the machine can open it | `127.0.0.1`, reached through SSH or a VPN |
| `COUNT = 3` | `COUNT: command not found` | `COUNT=3` |
| `[ $code = 200 ]` with empty `$code` | `unary operator expected` | `[ "$code" = "200" ]` |
| `Code=` set, `$code` read | Silent wrong result | One name; bash is case-sensitive |
| A script that always exits 0 | Cron and Jenkins never see a failure | `exit 1` when something failed |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Apps listen on `127.0.0.1` behind a load balancer or reverse proxy; AWS **security groups** filter ports in
  front of every server (Phase 3); DNS is managed in **Route 53**.
- Every service has a **runbook** with its troubleshooting ladder.
- Health-check scripts like yours run from cron, monitoring tools and load balancers; their exit code
  decides who gets alerted. Scripts are linted with **ShellCheck** in CI (Phase 5).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** let AI **explain** a script line by line, then catch what it misses.

**Try it:** paste the **teammate's broken script** from lab 0211 (it has no secrets) with this prompt:

```text
Explain this bash script line by line. Then list every bug you can find, and show the fixed version.
```

**Prove it:** save the AI's fixed version as `ai-fixed.sh`, then run it on a good and a bad URL and check
the exit codes, as `verify.sh` does:

```bash
cd ~/codekerdos/labs/0211
bash ai-fixed.sh http://localhost:8207/; echo "exit: $?"
bash ai-fixed.sh http://localhost:8207/missing; echo "exit: $?"
```

**What to look for:** AI usually spots the `Code`/`code` mix-up and the missing quotes, but often
**forgets the exit code** (the script still exits `0` on failure). Explaining is AI's strength; proving the
behaviour is yours.

**Takeaway:** "AI says it's fixed" isn't a test. Exit codes on real input are.

> Follow the [AI guidelines](../../ai-guidelines.md).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What happens, step by step, when you type a URL into a browser?
2. What's the difference between `0.0.0.0` and `127.0.0.1` for a server?
3. What are A, CNAME and MX records? What is a TTL?
4. A site is down. Walk me through how you troubleshoot it.
5. What's the difference between "connection refused" and "connection timed out"?
6. What does `$?` hold? Why do scripts need meaningful exit codes?
7. How do you read a file line by line in bash, and why not `for line in $(cat file)`?
8. How do you debug a bash script that misbehaves?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Ubuntu Server: networking](https://documentation.ubuntu.com/server/explanation/networking/) · [Everything curl](https://everything.curl.dev/)
- [Bash manual](https://www.gnu.org/software/bash/manual/bash.html) · [Bash Guide (Greg's Wiki)](https://mywiki.wooledge.org/BashGuide)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 10 — Functions, safe scripts, cron jobs, and **Mini Project 1** built live: a
CPU, memory and disk monitor that raises alerts.
