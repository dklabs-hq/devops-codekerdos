# Quiz Answer Key — Session 3: Images, Dockerfiles, Tags and Digests

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BCDACDABCB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Recall | Layers are stored by digest; every image listing the same digest shares the same files. Nothing is re-downloaded per container (C). |
| 2 | **C** | Recall | `diff` lists A/C/D changes in a **container's** writable layer. It doesn't compare images (A) or Dockerfiles (B). |
| 3 | **D** | Analyse | Without a recipe, an image can't be reviewed, reproduced or rebuilt on a patched base. Committed images can be pushed (A), commit works on running containers too (B), and `--change` can set `CMD` (C). |
| 4 | **A** | Apply | Each `RUN` is a separate layer; deleting in a later layer hides the files but the earlier layer still contains them. Clean up in the **same** `RUN`. `rm` and `apt-get` work fine in builds (C, D). |
| 5 | **C** | Apply | The `COPY` input changed, so `COPY` and everything after it rebuild; earlier steps are cached. |
| 6 | **D** | Analyse | `COPY . .` copies everything in the context, hidden files included. Nothing is skipped (A), failed (B) or encrypted (C). Use `.dockerignore`. |
| 7 | **A** | Recall | `EXPOSE` is documentation (and a hint for tools). Publishing needs `-p` (B). It doesn't touch firewalls (C) or the app (D). |
| 8 | **B** | Analyse | Tags can be moved by any push; digests can't. Deploy `name:tag@sha256:…` and enforce immutable tags. A, C and D don't explain identical tags with different content. |
| 9 | **C** | Apply | No registry part = `docker.io`. You don't own `docker.io/ob`, so access is denied. The private registry is fine (A); `2.0` is a valid tag (B). |
| 10 | **B** | Recall | The kernel can't execute binaries for another CPU architecture. The image itself is fine (A). |

**If many learners miss the same question:** re-teach that point at the start of Session 4 with a
2-minute live demo, not by reading the answer.
