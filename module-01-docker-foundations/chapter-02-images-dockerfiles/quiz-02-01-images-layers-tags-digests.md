# Quiz — Lab 02-01: Images, Layers, Tags & Digests

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What uniquely and permanently identifies the content of an image?

- **A.** Its tag
- **B.** Its name
- **C.** Its digest
- **D.** Its creation date

### Q2 · Apply

Yesterday you deployed `ob/promo:1.0`. Today someone pushed a hotfix with the same tag. A new server pulls `ob/promo:1.0`. It gets:

- **A.** Yesterday's image, because tags are immutable
- **B.** An error: duplicate tag
- **C.** The hotfix — the tag now points to the new digest
- **D.** Both images merged

### Q3 · Recall

Which command shows an image's index digest and supported platforms **without** pulling it?

- **A.** `docker buildx imagetools inspect <image>`
- **B.** `docker image ls`
- **C.** `docker history <image>`
- **D.** `docker save <image>`

### Q4 · Analyse

A container built on an Apple Silicon laptop fails on an x86 server with `exec format error`. Why?

- **A.** The server's Docker is too old
- **B.** The image is too big
- **C.** The registry corrupted it
- **D.** The image contains arm64 binaries; the server needs amd64

### Q5 · Recall

Why does pulling a second image based on the same `nginx:1.28-alpine` download less?

- **A.** Docker compresses better the second time
- **B.** Shared layers with the same digest are already on the host
- **C.** The registry caches per user
- **D.** Tags are cached

### Q6 · Apply

You must deliver an image to a site with no internet. Which is the correct sequence?

- **A.** `docker push` then email the tag
- **B.** `docker export` the image
- **C.** Copy `/var/lib/docker` with rsync
- **D.** `docker save -o img.tar`, `sha256sum`, copy, verify checksum, `docker load -i img.tar`

### Q7 · Recall

In `localhost:5000/ob/promo:1.0`, what is `localhost:5000`?

- **A.** The registry host and port
- **B.** The tag
- **C.** The repository
- **D.** The digest

### Q8 · Analyse

Two servers run `ob/promo:1.0` but behave differently. What is the quickest proof that they run different images?

- **A.** Compare `docker ps` output
- **B.** Compare the image digests (`docker inspect --format '{{.Image}}'` / `RepoDigests`)
- **C.** Compare uptime
- **D.** Restart both

### Q9 · Apply

Which deployment reference guarantees the exact bytes you tested?

- **A.** `ob/promo:latest`
- **B.** `ob/promo:1.0`
- **C.** `ob/promo`
- **D.** `ob/promo@sha256:<digest>`

### Q10 · Analyse

Your whole classroom gets `toomanyrequests` from Docker Hub. The best immediate fix is:

- **A.** Log in with Docker Hub accounts or pull from a local registry / saved tar
- **B.** Use `:latest` tags
- **C.** Restart Docker
- **D.** Use `--platform`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ Your Answers

| Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 | Q9 | Q10 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

Submit this table to your trainer. Revise with the [session notes](notes-02-01-images-layers-tags-digests.md) first if you are unsure.
