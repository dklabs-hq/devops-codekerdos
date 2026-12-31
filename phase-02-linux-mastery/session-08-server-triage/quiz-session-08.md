# Quiz — Session 8: Server Triage

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Analyse

A 4-core server shows `load average: 7.90, 7.40, 6.10` and `vmstat` shows `id 0`, `wa 1`. What does that tell you?

- **A.** The CPUs are saturated: about twice as many tasks want CPU as there are cores, and it has been building for
  15 minutes
- **B.** The disk is the bottleneck
- **C.** Normal: load is a percentage, so 7.9% is low
- **D.** The server is out of memory

### Q2 · Recall

In `free -h`, which column tells you how much memory new programs can still get?

- **A.** `free`
- **B.** `buff/cache`
- **C.** `available`
- **D.** `shared`

### Q3 · Apply

A legitimate nightly report uses all CPUs and slows checkout. You don't want to kill it. What do you do right now?

- **A.** `kill -9` the report
- **B.** Reboot the server at night
- **C.** `ionice -c 3` the checkout process
- **D.** `renice -n 19 -p $(pgrep report-job)`

### Q4 · Analyse

`systemctl show orbit-leaky -p Result` prints `Result=oom-kill`, and the unit was started with `-p MemoryMax=200M`.
What happened?

- **A.** The server ran out of disk space
- **B.** The process went over its cgroup memory limit, and the kernel's OOM killer stopped it, not the rest of the server
- **C.** Someone ran `kill -9` on it
- **D.** systemd couldn't find the program

### Q5 · Apply

A service with `MemoryMax=128M` and `Restart=always` is OOM-killed every few seconds after a config change raised its
cache to 300 MB. The limit is the team's agreed budget. What's the right fix?

- **A.** Remove `Restart=always`
- **B.** Set `MemoryMax=infinity`
- **C.** Edit the vendor's unit file directly and reboot
- **D.** A drop-in that sets the cache back below the limit (e.g. `Environment=CACHE_MB=64`), then `daemon-reload` and restart

### Q6 · Analyse

Writing a file fails with `No space left on device`, but `df -h` shows the disk 43% used. What do you check next?

- **A.** `df -i`: the filesystem may have run out of inodes (too many files)
- **B.** `free -h`: memory is full
- **C.** Nothing: `df -h` proves the disk is fine, so it's a bug in the app
- **D.** `uptime`: the load is too high

### Q7 · Apply

You must keep only the newest two releases in `/srv/orbit-data/releases`. Which is the safe way to see what would be
deleted first?

- **A.** `rm -rf /srv/orbit-data/releases/*`
- **B.** `cd /srv/orbit-data/releases && ls -1t | tail -n +3`
- **C.** `ls -1t | head -n 2`, then delete those
- **D.** `du -sh /srv/orbit-data/releases`

### Q8 · Analyse

Someone deleted a 150 MB `debug.log` while the app was running. `df` didn't change, and `du` adds up to far less than
`df` shows. Which command finds the space?

- **A.** `du -xh --max-depth=1 /srv/orbit-data`
- **B.** `find /srv/orbit-data -size +100M`
- **C.** `lsof -nP +L1 /srv/orbit-data`
- **D.** `df -i /srv/orbit-data`

### Q9 · Recall

Your app keeps its log file open and can't be told to reopen it. Which logrotate directive lets you rotate the log
without restarting the app?

- **A.** `create`
- **B.** `copytruncate`
- **C.** `missingok`
- **D.** `delaycompress`

### Q10 · Recall

Which command shows, per **process**, how much each one is writing to disk?

- **A.** `df -h`
- **B.** `free -h`
- **C.** `uptime`
- **D.** `pidstat -d 1 3`

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
