# Session Notes — Session 3: Images, Dockerfiles, Tags and Digests

| Level | Session | Labs | Read time |
|---|---|---|---|
| 1 · Beginner | 3 of 19 | [0007](0007-image-layers-commit.md) · [0008](0008-first-dockerfile.md) · [0009](0009-tags-digests-registries.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

An image is a stack of shared, read-only layers; production images are built from a reviewable
**Dockerfile** (never `docker commit`), tagged with a unique version, and deployed by **digest**,
because tags can move and digests can't.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Recap of Session 2 quiz; what's inside an image? |
| 0:10–0:40 | Lab [0007](0007-image-layers-commit.md): history, inspect, `diff`, `commit`, and a leaked secret |
| 0:40–1:15 | Lab [0008](0008-first-dockerfile.md): Dockerfile, build, cache, `.dockerignore` |
| 1:15–1:50 | Lab [0009](0009-tags-digests-registries.md): private registry, moving tags, pinning by digest |
| 1:50–2:00 | Recap and [quiz](quiz-session-03.md) |

> 🤖 The **AI Insight** below runs in the recap if time allows; otherwise it's 10 minutes of homework.

> 🤖 The **AI Insight** below runs in the recap if time allows; otherwise it's 10 minutes of homework.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Layer** | A read-only set of file changes, identified by a digest | Shared between all images that use it |
| **Writable layer** | A container's own thin top layer | Deleted with `docker rm` |
| **`docker diff`** | Lists a container's changes: A / C / D | Works on containers, not images |
| **`docker commit`** | Freezes a container into an image | No recipe, can't patch, captures junk and secrets. Not for production |
| **Dockerfile** | The recipe: `FROM`, `RUN`, `COPY`, `WORKDIR`, `EXPOSE`, `CMD`, `LABEL` | Lives in git next to the code |
| **Build context** | The folder sent to the builder (the `.` in `docker build`) | `.dockerignore` keeps junk and secrets out |
| **Build cache** | Unchanged steps are reused | A changed step rebuilds itself and everything after it |
| **Tag** | A movable name: `ob/site:1.0` | Humans read it |
| **Digest** | `sha256:…` fingerprint of the content | Never changes. Machines deploy by it |
| **Registry** | Stores images: Docker Hub, ECR, `registry:3` | No registry part in the name = Docker Hub |
| **Multi-platform index** | One tag, one image per CPU type | Wrong platform = `exec format error` |

![Tags move, digests don't](images/0009-tags-digests.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker image history <img>` | The steps that built an image, newest first |
| `docker image inspect <img> --format '{{len .RootFS.Layers}}'` | Number of layers |
| `docker diff <container>` | Changes in a container's writable layer |
| `docker commit [--change 'CMD [...]'] <container> <img>` | Container → image (for evidence, not production) |
| `docker save <img> \| gzip > f.tar.gz` / `docker load -i f.tar.gz` | Move an image without a registry |
| `docker build -t name:version .` | Build from `./Dockerfile` |
| `docker build -f Other.dockerfile -t …  .` | Build from a differently named Dockerfile |
| `docker tag <img> localhost:5000/ob/site:1.0` | Add a name (with a registry) |
| `docker push localhost:5000/ob/site:1.0` | Upload to that registry |
| `docker image inspect <img> --format '{{index .RepoDigests 0}}'` | The image's digest reference |
| `docker run name@sha256:…` | Run exactly that content |
| `docker buildx imagetools inspect <img>` | Read an image index from the registry |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| `docker commit` for a release | Nobody can rebuild or patch it; secrets may be inside | Dockerfile in git |
| `apt-get update` and `install` in separate `RUN`s, no cleanup | Old package lists, bigger image | One `RUN … && rm -rf /var/lib/apt/lists/*` |
| `COPY . .` without `.dockerignore` | `.git`, backups and `.env` end up in the image | `.dockerignore` on day one |
| Copying often-changing files before slow steps | Every small change reinstalls packages | Slow, rarely-changing steps first |
| Reusing a tag for a new build | Two servers run "1.0" with different content | New tag per build; deploy by digest |
| `docker push ob/site:2.0` meaning a private registry | Docker tries Docker Hub: `denied` | Include the registry in the name |
| A `.dockerignore` pattern that's too broad (`*.html`) | `COPY` fails: `not found` | Make patterns specific |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Images are built by a pipeline from a Dockerfile in git, with `org.opencontainers.image.*` labels.
- Every build gets a unique version tag; release tags are **immutable** in the registry.
- Deployments reference `name:tag@sha256:…`. Base images are pinned by digest and updated by reviewed PRs.
- A secret found in any image layer is **leaked**: delete the image and rotate the secret.

━━━━━━━━━━━━━━━━━━━━━━━━━━


## 🤖 AI Insight (10 min)

**Goal:** audit an AI-written Dockerfile with what you learned today.

**Try it:** ask your assistant: *"Write a Dockerfile that serves a static index.html with Nginx and has curl
installed for debugging."* If its answer looks perfect, audit this typical AI draft instead:

<details>
<summary>👉 <b>Click to view</b> — a typical AI draft</summary>

```dockerfile
FROM nginx:latest
RUN apt-get update
RUN apt-get install -y curl
COPY . /usr/share/nginx/html
EXPOSE 80
```

</details>

**Prove it:**

```bash
docker build --check .
```

Then score the draft against today's checklist (one point each): pinned tag · `update` + `install` + cleanup in
one `RUN` · no `COPY . .` without `.dockerignore` · small base (`-alpine`) · does it need `curl` at all?

**What to look for:** `latest`, separate `apt-get` layers with no cleanup, `COPY .` sending everything
(including `.env` and `.git`) into the image. The typical draft scores 1/5.

**Takeaway:** AI writes Dockerfiles that *work*; your job is to make them *correct*.

> Follow the [AI guidelines](../../ai-guidelines.md): never paste secrets, `.env` files or full `docker inspect` output into an online AI tool.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What is a layer, and why do images that share a base image use less disk?
2. Why shouldn't production images be made with `docker commit`?
3. How does the build cache decide what to rebuild? How do you order a Dockerfile because of it?
4. Why must `apt-get update`, `install` and the cleanup be in a single `RUN`?
5. What does `.dockerignore` protect you from?
6. What's the difference between a tag and a digest? How would you deploy so every server runs the same bytes?
7. You get `exec format error` when starting a container. What happened?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Image layers](https://docs.docker.com/get-started/docker-concepts/building-images/understanding-image-layers/) · [Writing a Dockerfile](https://docs.docker.com/get-started/docker-concepts/building-images/writing-a-dockerfile/)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/) · [Build cache](https://docs.docker.com/build/cache/) · [Build context](https://docs.docker.com/build/concepts/context/)
- [Build, tag and publish an image](https://docs.docker.com/get-started/docker-concepts/building-images/build-tag-and-publish-an-image/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 4 — Dockerfiles in depth: a Node.js app, `CMD` vs `ENTRYPOINT`, graceful stops,
non-root, health checks, and pushing to Docker Hub.
