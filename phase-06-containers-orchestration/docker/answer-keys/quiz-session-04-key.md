# Quiz Answer Key — Session 4: Dockerfiles in Depth & Docker Hub

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `BACDBACBDA`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **B** | Apply | Dependency files and the install come first, so they stay cached until `package*.json` changes. A invalidates the install on every code change; C installs before the files exist; D puts code first. |
| 2 | **A** | Recall | `npm ci` installs exactly the lock file, or fails if it's out of sync. It works anywhere (B), never "upgrades" (C) and still downloads (D). |
| 3 | **C** | Analyse | Published ports forward to the container's network interface, not its loopback; the health check runs inside, so it passes. `EXPOSE` is documentation (D). |
| 4 | **D** | Recall | Arguments after the image name replace `CMD` and are appended to `ENTRYPOINT`. |
| 5 | **B** | Apply | With only `CMD`, the arguments replace it completely. |
| 6 | **A** | Analyse | The shell is process 1, ignores SIGTERM and doesn't forward it; after 10 s Docker sends SIGKILL (137). Fix with `exec node worker.js`. Node handles SIGTERM fine (B); `USER` doesn't block signals (D). |
| 7 | **C** | Recall | `ARG` is build-time only and its values show in history for `RUN` steps, so it's not for secrets (B). Copy to `ENV` for runtime (A, D). |
| 8 | **B** | Apply | A token via stdin keeps the secret out of history and process lists. A exposes a password; C bakes a secret into an image; D copies someone else's identity. |
| 9 | **D** | Analyse | Sign-in needs read; push needs write. Use a Read & Write token for the pipeline (and keep read-only for pull-only machines). A passwords are worse; B, C don't change permissions. |
| 10 | **A** | Recall | A digest is the content's fingerprint and can't move. Speed (B) and platform support (C, D) are unrelated. |

**If many learners miss the same question:** re-teach that point at the start of Session 5 with a
2-minute live demo, not by reading the answer.
