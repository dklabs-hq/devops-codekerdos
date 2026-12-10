# Quiz Answer Key — Lab 03-01: Multi-Stage Builds — the Java Orders API

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CADBDABDAC`

| Q | Answer | Level | Why it is right — and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | Only the last stage (or the `--target`) is tagged; earlier stages are discarded. |
| 2 | **A** | Apply | A BuildKit cache mount persists between builds outside the layers. |
| 3 | **D** | Analyse | Resolve dependencies from `pom.xml` in an earlier layer, copy `src` afterwards. |
| 4 | **B** | Recall | The runtime needs only a JRE, not Maven or the JDK. |
| 5 | **D** | Apply | Dependencies and loader layers are byte-identical; only application classes changed. |
| 6 | **A** | Analyse | Heap must leave room for threads, metaspace and buffers inside the container limit. |
| 7 | **B** | Recall | `--target` selects which stage is the output — handy for debugging a build stage. |
| 8 | **D** | Analyse | The main benefit is attack surface; the cost is harder debugging. |
| 9 | **A** | Apply | Looking inside the image is the evidence; tags prove nothing. |
| 10 | **C** | Recall | `--from` references a previous stage (or an image). |

**If many learners miss the same question:** re-teach that point at the start of the next session with a 2-minute live demo, not by reading the answer.
