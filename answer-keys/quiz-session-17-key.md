# Quiz Answer Key — Session 17: AI Models with Docker

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CADBCBDACB`

| Q | Answer | Level | Why it is right — and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | DMR serves on 12434. 11434 is Ollama's default, 8080 a common app port, 2375 the (unsafe) Docker API port. |
| 2 | **A** | Apply | `localhost` is the container itself; `host-gateway` points at the host. `-p` publishes the container's ports outward, the wrong direction. The runner and the model are fine. |
| 3 | **D** | Analyse | A health check should test the app only; a dependency outage belongs in readiness. Health checks don't restart the runner or queue requests. |
| 4 | **B** | Recall | `Q4_K_M` is the quantization scheme. The parameter count is `360M`; it says nothing about version, RAM or context. |
| 5 | **C** | Apply | Top-level `models:` declares, service-level `models:` grants and injects. Models aren't images or services. |
| 6 | **B** | Analyse | `reason: timeout` at ~300 ms with a reachable model (`/ready` 200) means the timeout is too short. Validation gives 400s; the guard logs `reason: guard`. |
| 7 | **D** | Recall | Only the output check looks at what the model produced. |
| 8 | **A** | Apply | Same inputs, low randomness, warm models, measured time and a human verdict. Models can't judge themselves; size isn't quality. |
| 9 | **C** | Analyse | Redact first so secrets never reach a prompt; evidence first so the AI's draft can be verified. Order doesn't change model speed. |
| 10 | **B** | Recall | No authentication on the runner API. It doesn't conflict with ports or registries. |

**If many learners miss the same question:** re-teach that point at the start of the next session with a 2-minute live demo, not by reading the answer.
