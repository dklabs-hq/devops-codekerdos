# Quiz — Session 10: Automation, Cron and Mini Project 1

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What does `set -u` do in a bash script?

- **A.** Runs the script as another user
- **B.** Treats the use of an unset variable as an error and stops the script
- **C.** Updates the script automatically
- **D.** Makes the output upper case

### Q2 · Analyse

A script without strict mode runs `rm -rf "$LOGIDR"/*`, but the variable is called `LOGDIR`. What
happens, and which option prevents it?

- **A.** Nothing; bash corrects the typo
- **B.** The script stops because `rm` needs `sudo`
- **C.** `$LOGIDR` is empty, so the command becomes `rm -rf /*`; `set -u` turns it into an error instead
- **D.** Only files named `LOGIDR` are deleted

### Q3 · Recall

What does `set -o pipefail` change?

- **A.** A pipeline fails if **any** command in it fails, not just the last one
- **B.** Pipes run in parallel
- **C.** Pipes are not allowed in the script
- **D.** Output of pipes is logged automatically

### Q4 · Apply

Which crontab line runs `/opt/ob/backup.sh` every day at **02:30**?

- **A.** `2 30 * * * /opt/ob/backup.sh`
- **B.** `* * 2 30 * /opt/ob/backup.sh`
- **C.** `30 2 * * * backup.sh`
- **D.** `30 2 * * * /opt/ob/backup.sh >> /var/log/ob-backup.log 2>&1`

### Q5 · Analyse

A job works in your terminal but cron's log says `archive-logs.sh: not found`. Why?

- **A.** Cron can't run bash scripts
- **B.** Cron's `PATH` is minimal and it starts in your home folder, so the bare name isn't found; use the full path
- **C.** The script needs `sudo`
- **D.** Cron only runs scripts on Sundays

### Q6 · Recall

What does `trap cleanup EXIT` do?

- **A.** Runs the `cleanup` function whenever the script exits, normally or on an error
- **B.** Prevents the script from exiting
- **C.** Deletes the script after it runs
- **D.** Catches only Ctrl+C

### Q7 · Apply

In `sysmon.sh`, why is the CPU usage on Linux read from `/proc/stat` **twice**, one second apart?

- **A.** To check the file isn't corrupted
- **B.** Because the first read always fails
- **C.** The counters are totals since boot; only the difference between two readings shows how busy the CPUs were during that second
- **D.** To warm up the CPU

### Q8 · Analyse

A check prints `[: 73.4: integer expression expected` and then `OK`, although 73.4 is above the 50 limit.
What's wrong?

- **A.** The limit should be 50.0
- **B.** `-gt` compares whole numbers only; the test errors, counts as false, and the `else` branch runs. Round the value or compare in `awk`
- **C.** Memory can't be measured in percent
- **D.** The script needs `set -x`

### Q9 · Apply

How should you test that `sysmon.sh` raises a DISK alert?

- **A.** Fill the disk with a huge file until it's over 85%
- **B.** Wait until the disk fills up by itself
- **C.** Delete files until it alerts
- **D.** Run it with a test config whose `DISK_MAX` is tiny (e.g. 1), so the alert fires without touching the disk

### Q10 · Analyse

`cleanup-releases.sh` keeps the 3 newest releases, but the team rolled back: `current -> releases/1.0.3`,
which is older. What must the script do?

- **A.** Delete 1.0.3 because it's old
- **B.** Refuse to run until `current` points to the newest release
- **C.** Keep the 3 newest **and** never delete the release `current` points to
- **D.** Move `current` to the newest release

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
