# Quiz Answer Key — Session 12: Secrets in Builds and at Runtime

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `DBDABDACCA`

| Q | Answer | Level | Why it is right — and why the others are wrong |
|---|---|---|---|
| 1 | **D** | Analyse | Layers are immutable; deletion only hides it in later layers. |
| 2 | **B** | Recall | Build args used in RUN appear in the history. |
| 3 | **D** | Recall | ENV lives in the image config. |
| 4 | **A** | Apply | The `_FILE` variant keeps the value out of env and config. |
| 5 | **B** | Analyse | Env is visible metadata, not protected storage. |
| 6 | **D** | Apply | Secret mounts never enter a layer or the history. |
| 7 | **A** | Recall | Only the owner may read them. |
| 8 | **C** | Apply | Secrets live outside images, so rotation is a data/config change. |
| 9 | **C** | Analyse | Rotation is mandatory after any exposure. |
| 10 | **A** | Recall | Secret mounts default to `/run/secrets/<id>` for that step only. |

**If many learners miss the same question:** re-teach that point at the start of the next session with a 2-minute live demo, not by reading the answer.
