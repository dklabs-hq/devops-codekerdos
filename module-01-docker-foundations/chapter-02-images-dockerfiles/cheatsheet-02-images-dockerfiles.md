# Cheat Sheet — Chapter 02: Images & Dockerfiles

> One page for revision and on-the-job reference. Covers Lab 02-01, Lab 02-02 and Assignment 02.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Images, tags and digests

| Command / setting | Use it to |
|---|---|
| `docker image ls / docker image rm img` | list / remove images |
| `docker image history --no-trunc img` | layers and the steps that made them |
| `docker buildx imagetools inspect img` | index digest and platforms, no pull |
| `docker image inspect --format '{{json .RepoDigests}}' img` | digest of a pulled image |
| `docker pull repo@sha256:…` | pull exact content |
| `docker tag img reg:5000/ob/app:1.0 && docker push reg:5000/ob/app:1.0` | publish to a registry |
| `docker save -o i.tar img / docker load -i i.tar` | move images without a registry |

## Building

| Command / setting | Use it to |
|---|---|
| `docker build -t name:1.0.0 .` | build and tag |
| `--build-arg KEY=value` | set an `ARG` |
| `-f Dockerfile.other` | choose a Dockerfile |
| `--progress=plain` | see each step and `CACHED` |
| `--check` | lint only |
| `--platform linux/amd64` | build for another CPU |

## Dockerfile patterns

| Command / setting | Use it to |
|---|---|
| `FROM python:3.13-slim@sha256:…` | slim, pinned base |
| `COPY requirements.txt . → RUN pip install --no-cache-dir -r requirements.txt → COPY app/ ./app/` | cache-friendly order |
| `ARG APP_VERSION=dev + ENV APP_VERSION=$APP_VERSION` | version in at build, visible at runtime |
| `LABEL org.opencontainers.image.version=$APP_VERSION` | metadata |
| `HEALTHCHECK CMD …` | built-in health |
| `CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0"]` | exec form |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✅ Rules of Thumb

- Tags move, digests do not — deploy and pin by digest.
- Least-changing steps first; code last.
- Always a `.dockerignore`; never `COPY` secrets.
- Exec form for `CMD`/`ENTRYPOINT`.
- One semantic version per release; never ship `latest`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧯 Quick Diagnosis

| You see | Look at | Usually means |
|---|---|---|
| Every build reinstalls dependencies | Instruction order | Code copied before dependencies |
| Huge `transferring context` | `.dockerignore` | `.git`, data or `node_modules` in the context |
| `exec format error` | Image platform vs host | Wrong CPU architecture |
| Same tag, different behaviour | Digests on both hosts | Tag was moved |
| `toomanyrequests` | Docker Hub login | Anonymous pull limit |
