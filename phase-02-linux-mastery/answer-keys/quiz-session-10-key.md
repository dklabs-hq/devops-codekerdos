# Quiz Answer Key — Session 10: Automation, Cron and Mini Project 1

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BCADBACBDC`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | `-u` = "nounset": using an unset variable is an error. A, C and D are invented. |
| 2 | **C** | Analyse | An unset variable expands to nothing, so the path becomes `/*`. Bash doesn't fix typos (A); B and D are false. |
| 3 | **A** | Recall | With `pipefail`, the pipeline's status is the last non-zero one. B, C and D are invented. |
| 4 | **D** | Apply | minute 30, hour 2, full path, output logged. A swaps the fields; B puts them in day/month; C uses a bare name, which cron can't find. |
| 5 | **B** | Analyse | Minimal `PATH` and home folder as working directory. A, C and D are false. |
| 6 | **A** | Recall | The `EXIT` trap runs however the script ends. B and C are false; D describes a trap on INT. |
| 7 | **C** | Apply | `/proc/stat` holds cumulative counters; usage is the change over an interval. A, B and D are false. |
| 8 | **B** | Analyse | `[ 73.4 -gt 50 ]` is an error → false → `else`. A doesn't help (still a decimal); C and D are wrong. |
| 9 | **D** | Apply | A test config proves the alert path safely. A and C risk an outage; B isn't a test. |
| 10 | **C** | Analyse | Retention must protect the live release. Deleting it (A) takes the site down; B and D change things the script shouldn't. |

**If many learners miss the same question:** re-teach at the start of Phase 3 with a 2-minute live demo
(`bash -c 'set -u; echo $NOPE'`; a crontab line built field by field).
