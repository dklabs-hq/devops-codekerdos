# Quiz Answer Key — Session 3: The DevOps Toolchain

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BACDABCBDA`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | Git is version control: history with author, time and message, and undo. A is Docker, C is Kubernetes, D is the cloud (AWS). |
| 2 | **A** | Apply | Only staged changes are committed; `git add` first. The message length (B) doesn't matter; the repo is fine (C); `git init` again (D) isn't needed. |
| 3 | **C** | Recall | CI builds and tests every change and records the result. A is Git, B is AWS, D is Docker. |
| 4 | **D** | Analyse | Fix forward with a new commit; CI tests it. Deleting history (A), editing the log (B) or disabling the check (C) hide the problem. |
| 5 | **A** | Recall | Docker images bundle the app with its runtime and libraries. B is IaC, C is version control, D is CI. |
| 6 | **B** | Apply | Self-healing with desired state is Kubernetes' core idea. Terraform (A) creates infrastructure; Git (C) and S3 (D) don't restart apps. |
| 7 | **C** | Analyse | The plan showed `DESTROY`; `--auto-approve` skipped reading it. A and B throw away IaC's benefits; D does nothing useful. |
| 8 | **B** | Recall | Idempotent = running again makes no change when nothing needs changing (lab 0104's second plan: "No changes"). A, C and D are wrong. |
| 9 | **D** | Analyse | Drift is code vs reality mismatch; you decide, then fix it through the code. A and B break IaC; C confuses it with Git. |
| 10 | **A** | Analyse | Free, stable, scriptable, so it can be automated at scale. Servers rarely use a GUI (B); C and D are false. |

**If many learners miss the same question:** re-teach with a 2-minute live demo (`git status` before
and after `git add`; `./apply.sh plan` twice) at the start of Session 4.
