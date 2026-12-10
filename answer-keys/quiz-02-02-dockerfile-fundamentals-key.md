# Quiz Answer Key — Lab 02-02: Dockerfile Fundamentals — Containerize the Catalog API

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CADBDABDAC`

| Q | Answer | Level | Why it is right — and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Apply | Dependencies are installed in a layer that only changes when `requirements.txt` changes; code is copied last. |
| 2 | **A** | Recall | It filters the context; ignored files cannot be copied into the image. |
| 3 | **D** | Recall | Use `ENV APP_VERSION=$APP_VERSION` to keep it at runtime. |
| 4 | **B** | Analyse | Exec form makes uvicorn PID 1 so it receives the signal. |
| 5 | **D** | Apply | Arguments replace `CMD`; the entrypoint stays. |
| 6 | **A** | Recall | `revision` is the VCS commit; `version` is the release version. |
| 7 | **B** | Apply | `--check` runs BuildKit's checks only. The others are not Docker commands/options. |
| 8 | **D** | Analyse | The context is the folder; ignore what the image does not need. |
| 9 | **A** | Recall | `HEALTHCHECK` is stored in the image config. |
| 10 | **C** | Analyse | A unique semantic version identifies one release; floating names like `latest`/`stable` move. |

**If many learners miss the same question:** re-teach that point at the start of the next session with a 2-minute live demo, not by reading the answer.
