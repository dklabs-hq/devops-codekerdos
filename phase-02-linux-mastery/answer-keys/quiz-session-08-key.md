# Quiz Answer Key — Session 8: Server Triage

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `ACDBDABCBD`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **A** | Analyse | Load ≈ 2× the 4 cores with `id 0`: CPU saturation, rising from 6.1 (15 min) to 7.9 (1 min). `wa 1` rules out the disk (B); load isn't a percentage (C); nothing here is about memory (D). |
| 2 | **C** | Recall | `available` estimates free plus reclaimable cache. `free` (A) ignores cache Linux can drop; `buff/cache` (B) is the cache itself; `shared` (D) is tmpfs and shared memory. |
| 3 | **D** | Apply | Raising the report's niceness to 19 makes it give way to checkout at once, without losing its work. A loses the work; B doesn't help now; C lowers the wrong process's disk priority. |
| 4 | **B** | Analyse | `oom-kill` = the kernel killed the unit for going over its memory limit; the cgroup kept it from affecting the rest. A, C and D give other results (`exit-code`, `signal`, `203/EXEC`). |
| 5 | **D** | Apply | Make the service fit its budget, with a drop-in so the original file stays untouched. A just leaves it dead; B removes the safety net; C loses the change at the next package update. |
| 6 | **A** | Analyse | Space but no room for new files = inodes used up (`df -i` at 100%). B and D aren't disk problems; C ignores the second thing `df` can show. |
| 7 | **B** | Apply | `ls -1t` lists newest first, `tail -n +3` prints from the third name on: exactly what would be deleted. A deletes everything, including `current`; C selects the two to **keep**; D only shows the total size. |
| 8 | **C** | Analyse | `lsof +L1` lists open files with zero links (deleted but still open). `du` (A) and `find` (B) only see files that still have a name; `df -i` (D) counts inodes. |
| 9 | **B** | Recall | `copytruncate` copies the log, then empties it in place, so the open file descriptor stays valid. `create` (A) needs the app to reopen the file; C and D don't rotate anything by themselves. |
| 10 | **D** | Recall | `pidstat -d` shows `kB_rd/s` and `kB_wr/s` per process. A, B and C are system-wide and not about disk writes. |

**If many learners miss the same question:** re-teach at the start of Session 9 with a 2-minute live demo
(`df -h` next to `df -i` for Q6; `rm` a file held open by `tail -f`, then `lsof +L1` for Q8).
