# Quiz Answer Key — Session 6: Processes, Services and Logs

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BACDABCDAB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | PID 1 is systemd (shown as `/sbin/init` or `systemd`). The kernel isn't a process with a PID (C); A and D are wrong. |
| 2 | **A** | Apply | KILL can't be caught: immediate, no clean-up. HUP means reload (B); INT is 2, not KILL (C); a reboot (D) is overkill. |
| 3 | **C** | Recall | `kill` sends TERM (15) by default. |
| 4 | **D** | Apply | `start` runs it now; `enable` makes it start at boot. `status` and `journalctl` only inspect (A, B); `daemon-reload` (C) reads changed units. |
| 5 | **A** | Analyse | 203/EXEC = the program couldn't be executed: wrong path or typo in `ExecStart`. A busy port (B) gives an error from the program itself; C and D don't cause 203. |
| 6 | **B** | Apply | systemd caches unit files; `daemon-reload` re-reads them. A reboot (A) works but isn't the answer; units don't need `+x` (C); `enable` (D) is about boot. |
| 7 | **C** | Apply | `uniq -c` needs sorted input. B skips `sort`; A counts only one status; D compares whole lines. |
| 8 | **D** | Analyse | `grep` matches text anywhere; `awk '$9 == 500'` checks the field. A, B and C are false. |
| 9 | **A** | Recall | `> out.txt` sends stdout to the file; `2>&1` sends stderr to the same place. |
| 10 | **B** | Analyse | `tail -f` follows the file; `--line-buffered` prints each match at once. A and D don't follow new lines; `head -f` (C) doesn't exist. |

**If many learners miss the same question:** re-teach at the start of Session 7 with a 2-minute live
demo (`systemctl status`, `journalctl -u … -n 10`, and the `sort | uniq -c` pipeline built step by step).
