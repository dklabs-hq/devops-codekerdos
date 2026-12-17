# Quiz Answer Key — Session 13: Runtime Security — Least Privilege for Containers

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `DABDACCADB`

| Q | Answer | Level | Why it is right — and why the others are wrong |
|---|---|---|---|
| 1 | **D** | Recall | It removes nearly all isolation. |
| 2 | **A** | Analyse | The Docker API is root-equivalent; `:ro` on the mount does not limit API calls. |
| 3 | **B** | Apply | Add back exactly one capability — or avoid it by using a high port. |
| 4 | **D** | Recall | no-new-privileges blocks privilege gain on exec. |
| 5 | **A** | Apply | Give only the paths that must be writable, in memory. |
| 6 | **C** | Recall | The PID limit caps the number of processes. |
| 7 | **C** | Analyse | Non-root + high port means no extra capability is needed. |
| 8 | **A** | Apply | `HostConfig.Privileged` shows the flag. |
| 9 | **D** | Recall | docker-bench-security automates many of its checks. |
| 10 | **B** | Analyse | Consistency beats remembering per service. |

**If many learners miss the same question:** re-teach that point at the start of the next session with a 2-minute live demo, not by reading the answer.
