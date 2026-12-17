# Answer Key — Assignment Phase 2: Two Shell Automation Tasks

> 🔒 Trainer and grader use only. 100 points: 70 from `check.sh` (copy the score from
> `assignment-result.txt`), 30 marked by hand. Pass mark 60.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Reference `cleanup-releases.sh`

```bash
#!/usr/bin/env bash
# cleanup-releases.sh — deletes old releases, keeping the newest N and the one `current` points to.
# Usage:  cleanup-releases.sh [-n] <server-dir> [keep]     (-n: dry run · keep: default 3)
# Exit:   0 OK · 1 error · 2 usage
set -euo pipefail
HERE="$(cd "$(dirname "$0")" && pwd)"
DRY_RUN=no

log()   { echo "$(date '+%Y-%m-%d %H:%M:%S') $*" | tee -a "$HERE/cleanup.log"; }
die()   { echo "cleanup-releases: $*" >&2; exit 1; }
usage() { echo "Usage: $(basename "$0") [-n] <server-dir> [keep]" >&2; exit 2; }

current_release() {           # name of the release `current` points to (empty if none)
  local link="$1/current"
  [ -L "$link" ] || return 0
  [ -e "$link" ] || die "current link is broken: $(readlink "$link")"
  basename "$(readlink "$link")"
}

main() {
  if [ "${1:-}" = "-n" ]; then DRY_RUN=yes; shift; fi
  [ $# -ge 1 ] && [ $# -le 2 ] || usage
  local dir=$1 keep=${2:-3} cur n=0 r
  case "$keep" in ''|*[!0-9]*|0) usage ;; esac
  [ -d "$dir/releases" ] || die "no releases folder in '$dir'"
  cur=$(current_release "$dir")
  for r in $(ls -1t "$dir/releases"); do
    n=$((n + 1))
    if [ "$n" -le "$keep" ] || [ "$r" = "$cur" ]; then continue; fi
    if [ "$DRY_RUN" = yes ]; then log "would delete releases/$r"
    else rm -rf -- "$dir/releases/$r"; log "deleted releases/$r"; fi
  done
  log "done: kept the newest $keep and current ($cur) in $dir (dry run: $DRY_RUN)"
}
main "$@"
```

## Reference `access-report.sh`

```bash
#!/usr/bin/env bash
# access-report.sh — daily report from a web access log; fails if too many server errors.
# Usage:  access-report.sh <access-log> [max-error-percent]     (default 5)
# Writes: reports/report-YYYY-MM-DD.txt next to this script
# Exit:   0 OK · 1 error rate above the limit · 2 usage or missing log
set -euo pipefail
HERE="$(cd "$(dirname "$0")" && pwd)"

usage() { echo "Usage: $(basename "$0") <access-log> [max-error-percent]" >&2; exit 2; }

main() {
  [ $# -ge 1 ] && [ $# -le 2 ] || usage
  local log=$1 max=${2:-5} out total errors pct
  [ -f "$log" ] || { echo "access-report: '$log' not found" >&2; exit 2; }
  case "$max" in ''|*[!0-9]*) usage ;; esac
  mkdir -p "$HERE/reports"; out="$HERE/reports/report-$(date +%Y-%m-%d).txt"
  total=$(wc -l < "$log" | tr -d ' ')
  errors=$(awk '$9 >= 500' "$log" | wc -l | tr -d ' ')
  pct=$(awk -v e="$errors" -v t="$total" 'BEGIN { printf "%.1f", (t ? e * 100 / t : 0) }')
  {
    echo "Access report for $log — generated $(date '+%Y-%m-%d %H:%M')"
    echo "Total requests: $total"
    echo "Server errors (5xx): $errors ($pct%)"
    echo "Top 5 paths:";         awk '{print $7}' "$log" | sort | uniq -c | sort -rn | head -5
    echo "Top 5 IPs:";           awk '{print $1}' "$log" | sort | uniq -c | sort -rn | head -5
    echo "Slowest 5 requests:";  sort -k11 -rn "$log" | head -5
  } > "$out"
  echo "Report written to $out"
  if awk -v p="$pct" -v m="$max" 'BEGIN { exit !(p > m) }'; then
    echo "ALERT: server error rate $pct% is above $max%" >&2; exit 1
  fi
}
main "$@"
```

## Reference crontab line

```text
55 23 * * * /home/<learner>/codekerdos/labs/assignment-p2/access-report.sh /home/<learner>/codekerdos/labs/assignment-p2/fixtures/access-ok.log >> /home/<learner>/codekerdos/labs/assignment-p2/report-cron.log 2>&1
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Marking the 30 manual points

| Area | 10 | 5 | 0 |
|---|---|---|---|
| **Safety** | Dry run; `current` protected **and** a broken link stops the script; variables quoted; `rm -rf -- "$dir/releases/$r"` only on built paths | Protection works, but quoting or the broken-link case is missing | Unquoted `rm -rf $x/*`, or `sudo` anywhere |
| **Readability** | Header with usage and exit codes; meaningful function names; comments explain *why* | Some structure, few comments | One long block, no comments |
| **README** | Both scripts: purpose, example, exit codes, safety note | One script only, or no examples | Missing |

## Common problems and the feedback to give

| You see | Feedback |
|---|---|
| Releases sorted with `ls` (by name) | "Name order isn't age order: `1.0.10` sorts before `1.0.2`. Use `ls -1t`." |
| `current` checked with `[ -e ]` only | "A broken link must **stop** the clean-up: otherwise you might delete the release someone meant to restore." |
| `[ $pct -gt $max ]` with `pct=12.5` | "Same bug as MP1 Part F. Compare in awk." |
| Report written to the current folder | "Cron runs in `~`. Use the script's own folder (`HERE`) like MP1." |
| `for f in $(ls …)` used on names that could contain spaces | "Fine here because release names have no spaces; say so in a comment, or use `while read -r`." |
