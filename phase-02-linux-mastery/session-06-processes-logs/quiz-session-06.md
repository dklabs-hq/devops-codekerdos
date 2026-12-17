# Quiz — Session 6: Processes, Services and Logs

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What is **PID 1** on an Ubuntu server?

- **A.** The process of the first user who logs in
- **B.** systemd, the first process started at boot; every other process descends from it
- **C.** The kernel itself
- **D.** Always `bash`

### Q2 · Apply

A program ignores `kill <pid>` for a minute, and must stop now. What do you send, and what's the cost?

- **A.** `kill -9 <pid>` (KILL): it stops at once, but can't clean up or finish writing files
- **B.** `kill -HUP <pid>`: it stops and reloads
- **C.** `kill -2 <pid>`: the same as KILL
- **D.** Reboot the server: the only way

### Q3 · Recall

Which signal does `kill <pid>` send when you give no signal name?

- **A.** KILL (9)
- **B.** HUP (1)
- **C.** TERM (15)
- **D.** INT (2)

### Q4 · Apply

You created a unit file and ran `sudo systemctl start orbit-web`. After a reboot the service is not
running. What did you forget?

- **A.** `systemctl status`
- **B.** `journalctl -u orbit-web`
- **C.** `daemon-reload`
- **D.** `systemctl enable` (or `enable --now`), so it starts at boot

### Q5 · Analyse

`systemctl status orbit-web` shows `Active: failed … status=203/EXEC`. What is the most likely cause?

- **A.** `ExecStart` names a program that doesn't exist or can't be run (a wrong path or typo)
- **B.** The port is busy
- **C.** The page has a bug
- **D.** The journal is full

### Q6 · Apply

You edited `/etc/systemd/system/orbit-web.service`, ran `sudo systemctl restart orbit-web`, and nothing
changed. What's missing?

- **A.** A reboot
- **B.** `sudo systemctl daemon-reload` before the restart, so systemd reads the new file
- **C.** `chmod +x` on the unit file
- **D.** `systemctl enable`

### Q7 · Apply

Which command counts requests per HTTP status (field 9) in `access.log`, most common first?

- **A.** `grep 200 access.log | wc -l`
- **B.** `awk '{print $9}' access.log | uniq -c | sort -rn`
- **C.** `awk '{print $9}' access.log | sort | uniq -c | sort -rn`
- **D.** `sort access.log | uniq -c`

### Q8 · Analyse

`grep -c 500 access.log` says 43, but monitoring says 36 HTTP 500 errors. Why?

- **A.** Monitoring is always wrong
- **B.** `grep -c` counts each match twice
- **C.** The log was rotated
- **D.** `grep 500` matches `500` anywhere in a line (bytes, paths, times); `awk '$9 == 500'` checks only the status field

### Q9 · Recall

What does `cmd > out.txt 2>&1` do?

- **A.** Sends normal output and error output into `out.txt`
- **B.** Sends only errors to `out.txt`
- **C.** Appends output to `out.txt`
- **D.** Runs `cmd` twice

### Q10 · Analyse

During a deploy you want to watch new errors in a growing log **as they happen**. Which command?

- **A.** `cat app.log | grep ERROR`
- **B.** `tail -f app.log | grep --line-buffered ERROR`
- **C.** `head -f app.log`
- **D.** `less app.log`

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
