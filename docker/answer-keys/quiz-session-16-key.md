# Quiz Answer Key — Session 16: Observability and Troubleshooting Under Pressure

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BDACCADBDA`

| Q | Answer | Level | Why it is right — and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | OOM is a container event. |
| 2 | **D** | Apply | Evidence first; restarts destroy it. |
| 3 | **A** | Analyse | `OOMKilled` only reflects the container's main process. |
| 4 | **C** | Recall | Grafana displays; exporters expose; Prometheus scrapes and evaluates. |
| 5 | **C** | Apply | Predictive alerts give time to act. |
| 6 | **A** | Analyse | Per-container log options win over daemon defaults. |
| 7 | **D** | Recall | node-exporter covers the host. |
| 8 | **B** | Apply | `top` lists processes from the host's view. |
| 9 | **D** | Analyse | Page on user-facing symptoms; the rest goes to tickets. |
| 10 | **A** | Recall | Remove old unused images; leave volumes alone. |

**If many learners miss the same question:** re-teach that point at the start of the next session with a 2-minute live demo, not by reading the answer.
