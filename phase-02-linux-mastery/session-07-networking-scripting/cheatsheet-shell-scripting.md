# 🧰 Networking & Shell Scripting Cheat Sheet — Sessions 7–8

> One page for the terminal next to you. 🍎 = the macOS equivalent where it differs.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌐 Networking

| Command | Does |
|---|---|
| `ip -br addr` · `hostname -I` (🍎 `ifconfig`, `ipconfig getifaddr en0`) | Your addresses |
| `curl -s https://checkip.amazonaws.com` | Your public IP |
| `dig +short <name>` · `dig +short MX <domain>` · `nslookup <name>` | DNS |
| `getent hosts <name>` (🍎 `dscacheutil -q host -a name <name>`) | Resolve like programs do (reads `/etc/hosts`) |
| `cat /etc/hosts` · `grep nameserver /etc/resolv.conf` | Local names · DNS server |
| `ss -tlnp` · `netstat -tln` (🍎 `lsof -nP -iTCP -sTCP:LISTEN`) | What listens where |
| `ping -c 3 <host>` · `nc -zv <host> <port>` | Reach · port open? |
| `curl -I` · `-v` · `-L` · `-s -o /dev/null -w '%{http_code}'` | Headers · details · follow redirects · status only |
| `curl --resolve name:port:ip <url>` | Skip DNS for one request |

**Addresses:** `127.0.0.1` this machine · `0.0.0.0` (as a listen address) everyone · 10/8, 172.16/12, 192.168/16 private
**Status:** 200 OK · 301/302 moved · 404 not found · 500/502/503 server side
**curl exits:** 6 name · 7 refused · 28 timeout
**Ladder:** Name → Reach → Port → Process → HTTP → Logs

## 📝 Script Skeleton

```bash
#!/usr/bin/env bash
# name.sh — what it does.
# Usage:  name.sh [-n] <arg> [optional]
# Exit:   0 OK · 1 error · 2 usage
set -euo pipefail

HERE="$(cd "$(dirname "$0")" && pwd)"            # the script's own folder (works from cron)

log()   { local level=$1; shift; echo "$(date '+%Y-%m-%d %H:%M:%S') [$level] $*" | tee -a "$HERE/name.log" >&2; }
die()   { log ERROR "$*"; exit 1; }
usage() { echo "Usage: $(basename "$0") [-n] <arg>" >&2; exit 2; }
cleanup() { rm -f "${TMP:-}"; }
trap cleanup EXIT

main() {
  [ $# -ge 1 ] || usage
  local arg=$1
  log INFO "started with $arg"
}
main "$@"
```

## 🔤 Variables and Quoting

| Write | Means |
|---|---|
| `NAME=value` (no spaces) · `"$NAME"` (always quote) | Set · read |
| `"double $x"` vs `'single $x'` | Expands vs literal |
| `$(cmd)` · `$((a + b))` | Command output · whole-number arithmetic |
| `${1:-default}` · `${!name}` | Default if empty · indirect (value of the variable named in `name`) |
| `$0 $1 $# $@ $?` | Script · first arg · arg count · all args · last exit code |
| `local x=…` (inside a function) | Variable only in that function |

## ❓ Tests and Decisions

| Test | True when | | Test | True when |
|---|---|---|---|---|
| `"$a" = "$b"` · `!=` | Text equal · differs | | `-f p` · `-d p` · `-L p` · `-e p` | File · folder · symlink · exists (follows links) |
| `$n -eq -ne -lt -le -gt -ge $m` | Whole numbers only! | | `-z "$s"` · `-n "$s"` | Empty · not empty |

```bash
if [ "$code" = "200" ]; then …; elif [ -z "$code" ]; then …; else …; fi
case "$x" in ''|'#'*) continue ;; -n) DRY=yes ;; *[!0-9]*) die "not a number" ;; esac
cmd && echo "ok" || echo "failed"
awk -v p="$pct" -v m="$max" 'BEGIN { exit !(p > m) }'      # compare decimals
```

## 🔁 Loops

```bash
for svc in shop cart checkout; do echo "$svc"; done
while read -r line; do echo "$line"; done < file.txt          # line by line (not: for x in $(cat file))
n=0; while [ "$n" -lt 3 ]; do n=$((n + 1)); done
```

## 🛡️ Safety

| Rule | Why |
|---|---|
| `set -euo pipefail` | Stop on errors, unset variables, failing pipes |
| Quote every `"$var"` | Spaces and empty values break unquoted ones |
| Dry run (`-n`) before deleting | See before you destroy |
| `rm -rf -- "$dir/$name"` with checks | Never `rm -rf $x/*` |
| `bash -n s.sh` · `bash -x s.sh` | Syntax check · trace |

## ⏰ Cron

```text
min hour day month weekday   command (FULL paths)                         >> /full/path/job.log 2>&1
*/5  *    *    *    *         /home/me/bin/sysmon.sh
30   2    *    *    *         /home/me/bin/archive-logs.sh /home/me/logs 7
0    9    *    *    1-5       /home/me/bin/report.sh
```

`EDITOR=nano crontab -e` · `crontab -l` · `crontab -l | grep -v <x> | crontab -` · cron runs in `~` with
`PATH=/usr/bin:/bin` · test with `* * * * *` first · [crontab.guru](https://crontab.guru/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**More:** [Linux cheat sheet](../session-05-filesystem-permissions/cheatsheet-linux.md)
