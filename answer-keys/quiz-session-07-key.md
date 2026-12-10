# Quiz Answer Key — Session 7: Docker Compose

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BCDABCDABC`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | Compose puts services on project networks where the service name resolves. `localhost` is the container itself (A); publishing is for the host (C); the project name isn't a host name (D). |
| 2 | **C** | Apply | The long form with `condition: service_healthy` waits for the health check. The short form (A) only waits for the container to **start**; `links` (B) is legacy; restart policies (D) don't order start-up. |
| 3 | **D** | Analyse | Compose compares desired and actual state and recreates only changed services. |
| 4 | **A** | Recall | `-v` removes named and anonymous volumes of the project, so data is deleted. Images stay (C). |
| 5 | **B** | Apply | `:?` makes the variable required and prints your message. There's no fallback to `latest` (A) and no prompt (D). |
| 6 | **C** | Recall | `compose.override.yaml` is merged automatically; other files need `-f` or `COMPOSE_FILE`. |
| 7 | **D** | Analyse | Secrets are mounted as files, and `inspect` shows only the path. A, B and C expose the value in `inspect` or the image. |
| 8 | **A** | Apply | Services with a profile start only when that profile is enabled. Profiles work without Swarm (C). |
| 9 | **B** | Analyse | Without `-f`, the override is merged automatically and brings dev ports, mounts and mode. |
| 10 | **C** | Apply | `COMPOSE_FILE` fixes the file set for plain commands on that server. A breaks the base; B harms developers; `--profile` doesn't select files (D). |

**If many learners miss the same question:** re-teach that point at the start of Session 8 with a
2-minute live demo, not by reading the answer.
