# Session Notes — Lab 02-02: Dockerfile Fundamentals — Containerize the Catalog API

| Module | Chapter | Lecture | Lab | Read time |
|---|---|---|---|---|
| 1 · Docker Foundations | 2 · Images & Dockerfiles | L04 | [Lab 02-02](lab-02-02-dockerfile-fundamentals.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Order the Dockerfile from what changes least to what changes most, keep junk out of the build context, use exec form, and pass versions in with `ARG` — then the cache makes rebuilds take seconds.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Build context** | The folder sent to BuildKit; `COPY` can only see it | Control it with `.dockerignore` |
| **Layer cache** | A step is reused if it and everything before it are unchanged | Copy `requirements.txt` and install **before** copying code |
| **`FROM` / `WORKDIR` / `COPY` / `RUN`** | Base image, working folder, add files, run a build command | Each `RUN`/`COPY` creates a layer |
| **`CMD` vs `ENTRYPOINT`** | `CMD` = default arguments, easy to override; `ENTRYPOINT` = the fixed program | `docker run img <args>` replaces `CMD` |
| **Exec vs shell form** | `["uvicorn", …]` runs the program as PID 1; `CMD uvicorn …` wraps it in `/bin/sh -c` | Exec form receives signals |
| **`ARG` vs `ENV`** | `ARG` exists at build time only; `ENV` is set in the image and at runtime | `ARG APP_VERSION` → `ENV APP_VERSION=$APP_VERSION` |
| **OCI labels** | `org.opencontainers.image.title/version/revision/source` | Who built what, from which commit |
| **`HEALTHCHECK`** | Health check baked into the image | Every container from it gets one |
| **`docker build --check`** | BuildKit lint rules without building | Catches common mistakes early |

![How a Dockerfile, the build context and the cache produce layers](images/lab-02-02-dockerfile-build.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker build -t orbitbazaar/catalog-api:1.0.0 .` | Build and tag from the current folder |
| `docker build --build-arg APP_VERSION=1.0.0 …` | Pass a build-time value |
| `docker build -f Dockerfile.naive …` | Use another Dockerfile |
| `docker build --check .` | Lint the Dockerfile |
| `docker build --progress=plain …` | See every step, and which were `CACHED` |
| `docker image inspect --format '{{json .Config.Labels}}' img` | Read the labels |
| `docker run --rm img cat /etc/os-release` | Override `CMD` for one run |
| `docker run --rm --entrypoint sh img -c 'ls -la /app'` | Override `ENTRYPOINT` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes to Avoid

- `COPY . .` before installing dependencies — every code change reinstalls everything.
- No `.dockerignore` — `.git`, test data and secrets go into the context and the image.
- Shell-form `CMD` — the app is not PID 1 and never sees SIGTERM.
- Baking versions or config in by editing the Dockerfile instead of `ARG`/`ENV`.
- Using `latest` as a base or as a release tag.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Slim, pinned base images; dependencies before code; `.dockerignore` always.
- Exec-form `CMD`, a `HEALTHCHECK`, OCI labels with version and commit.
- Semantic version tags (`1.0.0`) plus the digest in the release record.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Interview Questions

Answer out loud first, then open the model answer.

<details>
<summary><b>1. Why does the order of Dockerfile instructions matter?</b></summary>

Each step is cached; once one step changes, all later steps rebuild. Putting rarely changing steps (base, dependencies) first keeps rebuilds fast.

</details>

<details>
<summary><b>2. What is the difference between `CMD` and `ENTRYPOINT`?</b></summary>

`ENTRYPOINT` is the executable that always runs; `CMD` supplies default arguments (or the whole command if there is no entrypoint) and is replaced by arguments to `docker run`.

</details>

<details>
<summary><b>3. Why prefer the exec form of `CMD`?</b></summary>

The program runs directly as PID 1 and receives signals such as SIGTERM; shell form runs `/bin/sh -c` as PID 1, which does not forward them.

</details>

<details>
<summary><b>4. What is the build context and why does `.dockerignore` matter?</b></summary>

It is the set of files sent to the builder; ignoring `.git`, data and secrets makes builds faster, keeps the cache stable and prevents leaks.

</details>

<details>
<summary><b>5. `ARG` or `ENV` for an application version?</b></summary>

Both: `ARG` to pass it at build time, `ENV` to expose it to the running app (and a label to make it visible in metadata).

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Go Deeper

- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Build cache](https://docs.docker.com/build/cache/)
- [Build checks](https://docs.docker.com/build/checks/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** take the [session quiz](quiz-02-02-dockerfile-fundamentals.md) · revise with the [Chapter 02 cheat sheet](cheatsheet-02-images-dockerfiles.md)
