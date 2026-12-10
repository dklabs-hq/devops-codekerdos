# Quiz Answer Key — Lab 06-01: Docker Compose — The Whole Stack in One File

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BDABDACCAD`

| Q | Answer | Level | Why it is right — and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | `config` parses, interpolates and prints (or `--quiet` just validates). |
| 2 | **D** | Apply | Order by readiness, not by process start. |
| 3 | **A** | Recall | Service names are DNS names on the project network. |
| 4 | **B** | Analyse | `-v` removes the project's volumes. |
| 5 | **D** | Apply | `run --rm --no-deps` creates a throwaway container for one command. |
| 6 | **A** | Recall | Secrets are mounted as files. |
| 7 | **C** | Analyse | Names must be unique per host. |
| 8 | **C** | Apply | Build and recreate a single service. |
| 9 | **A** | Recall | It is designed for init/migration jobs. |
| 10 | **D** | Analyse | Compose manages one host. |

**If many learners miss the same question:** re-teach that point at the start of the next session with a 2-minute live demo, not by reading the answer.
