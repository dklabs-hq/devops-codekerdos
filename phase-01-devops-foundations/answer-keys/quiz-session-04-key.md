# Quiz Answer Key — Session 4: AI in DevOps, and Phase 1 Recap

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BCADBCADBD`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | AI summarises and spots patterns; humans confirm and decide. It doesn't replace on-call (A), can't guarantee anything (C), and D isn't monitoring. |
| 2 | **C** | Apply | Clean first, prove it with `grep`, share only the cleaned copy. A is false; B still leaks; D: the data has already left your machine. |
| 3 | **A** | Analyse | 5 timeout **lines**, 4 unique orders (10424 twice). `sort -u` keeps unique lines (B is wrong); C and D don't use the proof. |
| 4 | **D** | Analyse | `777` makes everything writable by everyone. `chmod` works on folders (A); `sudo` makes it more dangerous, not safe (B); C is false. |
| 5 | **B** | Apply | `unrecognized option` means it doesn't exist; `--help`/`man` are the truth. A and C don't fit the error; file size (D) is irrelevant. |
| 6 | **C** | Recall | A leaked key must be rotated; deleting the message doesn't un-leak it (A). B is unsafe to assume; D doesn't touch the key. |
| 7 | **A** | Analyse | Unreviewed code, run as root, over plain HTTP that can be tampered with. B and C are false; length (D) is not the issue. |
| 8 | **D** | Recall | Jenkins = CI. Terraform is IaC (A), Docker packages apps (B), "stayed down at 3 a.m." is Kubernetes (C). |
| 9 | **B** | Apply | The four DORA metrics measure speed and stability. Tools installed (A) and hours (C) say nothing; zero incidents (D) is unrealistic. |
| 10 | **D** | Analyse | AI code gets the same review, testing and pipeline as human code. A and B skip review; `sudo` (C) adds risk. |

**If many learners miss the same question:** re-teach with a 2-minute example at the start of Session 5
(e.g. run `grep --unique-count` live and read the error together).
