# Quiz Answer Key — Session 5: The Linux Filesystem, Users and Permissions

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BCBACDBACD`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | `/etc` holds system settings. `/var/log` is logs, `/home` users' files, `/tmp` temporary files. |
| 2 | **C** | Apply | Up twice (`releases` → `orbit-server` → `0201`), then into `incoming`. A looks inside `releases`; B and D look in `/` and in your home. |
| 3 | **B** | Analyse | `-sfn` replaces the link: instant, atomic, and the old release stays for rollback. Nothing is copied (A) or deleted (C); `-f` handles the existing link (D). |
| 4 | **A** | Apply | `600`: only the owner reads and writes. 777 and 755 open it up; 444 lets everyone read it. |
| 5 | **C** | Recall | rwx = 7, r-x = 5, --- = 0 → 750. |
| 6 | **D** | Analyse | `x` on a folder = may enter/reach inside. `w` isn't needed to read (A); B and C are false. |
| 7 | **B** | Apply | Group write + setgid on the folder (and the right owner) is enough. 777 opens it to everyone (A); root (C) and `/tmp` (D) are wrong. |
| 8 | **A** | Recall | setgid on a folder makes new files inherit its group. B is the sticky bit; C and D are false. |
| 9 | **C** | Apply | `sudo -u <user> <cmd>` tests access as that user. The users have no password (A); B is unsafe; D shows nothing about access. |
| 10 | **D** | Analyse | 777 gives everyone write access; fix only the access that's needed. A, B and C are false. |

**If many learners miss the same question:** re-teach at the start of Session 6 with a 2-minute live
demo (`ls -ld`, `chmod 600 dir`, `cat dir/file`, `chmod 700 dir`).
