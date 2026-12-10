# Quiz Answer Key — Lab 02-01: Images, Layers, Tags & Digests

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `CCADBDABDA`

| Q | Answer | Level | Why it is right — and why the others are wrong |
|---|---|---|---|
| 1 | **C** | Recall | The digest is a hash of the content; tags and names can point elsewhere tomorrow. |
| 2 | **C** | Apply | Tags are movable (unless the registry enforces immutability, Lab 07-02). |
| 3 | **A** | Recall | `imagetools inspect` reads the registry metadata; the others need the image locally. |
| 4 | **D** | Analyse | The CPU architectures differ; build for `linux/amd64` or multi-platform. |
| 5 | **B** | Recall | Content-addressed layers are stored once and reused. |
| 6 | **D** | Apply | `save`/`load` move images with all layers; the checksum proves integrity. `export` works on containers and loses history. |
| 7 | **A** | Recall | Format: registry/repository:tag. |
| 8 | **B** | Analyse | Same tag, different digests = different content. |
| 9 | **D** | Apply | Only a digest reference is content-addressed. |
| 10 | **A** | Analyse | Anonymous pulls are rate-limited per IP; authentication raises the limit and a local registry avoids it. |

**If many learners miss the same question:** re-teach that point at the start of the next session with a 2-minute live demo, not by reading the answer.
