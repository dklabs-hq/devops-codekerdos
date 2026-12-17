# Quiz Answer Key — Session 2: The DevOps Lifecycle

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BCACBDADAC`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | Plan → Code → Build → Test → Deploy → Monitor → Feedback. Each of the others swaps two stages. |
| 2 | **C** | Recall | An artifact is the packaged, versioned build output (the `.tar.gz` in lab 0102; later a Docker image). It isn't a bug (A), a ticket (B) or a log (D). |
| 3 | **A** | Apply | Exit code 0 = success, anything else = failure, so the pipeline stops. 1 isn't a count (B), a build number (C) or a run counter (D). |
| 4 | **C** | Apply | It names a concrete text and a status code that `test.sh` / `monitor.sh` can check. A, B and D are opinions. |
| 5 | **B** | Analyse | A fresh build can pick up other files or versions, so you'd deploy something untested. A ignores that risk; C and D are false or irrelevant. |
| 6 | **D** | Apply | `&&` runs the next command only after exit code 0. A describes `;`. B and C don't happen. |
| 7 | **A** | Analyse | `--skip-tests` skipped Test; `monitor.sh` showed `test_price=yes` after the deploy. The build ran (B), planning wasn't the issue (C), and the deploy happened (D). |
| 8 | **D** | Recall | Feedback becomes the next plan; each pass is one small change. A describes retries, B and C are wrong. |
| 9 | **A** | Recall | CI = build and test every change automatically, results visible to all. B is continuous **deployment**. C and D are unrelated. |
| 10 | **C** | Analyse | Monitoring after deploy would have shown the errors within minutes. A, B and D happen before the release and wouldn't detect a problem that started after it. |

**If many learners miss the same question:** re-teach with a 2-minute live run of `./test.sh; echo
$?` and `./build.sh && ./test.sh && ./deploy.sh` at the start of Session 3.
