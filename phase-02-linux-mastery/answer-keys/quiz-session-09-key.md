# Quiz Answer Key — Session 9: Networking Basics and Your First Scripts

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CADBACBCDA`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | CNAME = alias to another name (`www.github.com → github.com`). A is an A record, B is MX, D is TTL. |
| 2 | **A** | Apply | `127.0.0.1` accepts loopback connections only. Port numbers up to 65535 are fine (B); DNS (C) and sudo (D) aren't involved. |
| 3 | **D** | Analyse | curl exit 6 = name resolution failed: rung 1. Logs, process and HTTP (A, B, C) come later. |
| 4 | **B** | Analyse | Refused = a host replied "no listener"; timeout = no reply at all. C and D are wrong; A ignores the difference. |
| 5 | **A** | Apply | `/etc/hosts` is read by the system resolver (`curl`, `getent`); `dig` queries DNS servers directly. B, C and D are wrong. |
| 6 | **C** | Recall | The server answers with status 404. `000` (A) means no HTTP answer at all. |
| 7 | **B** | Apply | Spaces around `=` turn it into a command call. No assignment happens. |
| 8 | **C** | Analyse | Unquoted empty variables vanish from the test. `=` is valid for text (A); B and D don't address the cause. |
| 9 | **D** | Recall | `while read -r` reads line by line. A splits on all whitespace; B and C aren't valid patterns. |
| 10 | **A** | Analyse | Callers read the exit code, not the text; without `exit 1` they see success. B, C and D don't affect alerting. |

**If many learners miss the same question:** re-teach at the start of Session 10 with a 2-minute live
demo (`curl` to a dead port vs a wrong IP; `bash -x` on the broken script).
