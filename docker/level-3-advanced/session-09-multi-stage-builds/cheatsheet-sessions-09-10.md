# Cheat Sheet — Sessions 9–10: Image Optimization

> One page for revision and on-the-job reference. Covers Lab 0022, Lab 0023 and Assignment Level 3A.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Multi-stage and cache

| Command / setting | Use it to |
|---|---|
| `FROM maven:3.9-eclipse-temurin-21 AS build` | toolchain stage |
| `RUN --mount=type=cache,target=/root/.m2 mvn -B dependency:go-offline` | dependency layer + cache mount |
| `FROM eclipse-temurin:21-jre-alpine` | runtime stage |
| `COPY --from=build /src/extracted/dependencies/ ./` | layered jar, least-changing first |
| `docker build --target build …` | debug one stage |
| `docker builder prune` | clear build cache |

## Production image standard

| Command / setting | Use it to |
|---|---|
| `USER node / USER 10001` | non-root |
| `COPY (as root) + USER app` | code the app cannot change |
| `HEALTHCHECK CMD ["node", "healthcheck.js"]` | health built in |
| `CMD ["node", "worker.js"]` | exec form, PID 1 gets SIGTERM |
| `npm ci --omit=dev && npm cache clean --force` | reproducible, lean dependencies |
| `ARG VERSION / ARG GIT_SHA → LABEL …version / …revision` | traceability |
| `FROM node:26-alpine@sha256:…` | pinned base |

## Checks

| Command / setting | Use it to |
|---|---|
| `docker run --rm -i hadolint/hadolint:v2.12.0 < Dockerfile` | lint |
| `./image-policy-check.sh img` | policy gate (P1–P7) |
| `docker image ls img --format '{{.Size}}'` | size budget |
| `docker inspect --format '{{.Config.User}}' img` | runtime user |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✅ Rules of Thumb

- Build tools stay in build stages.
- Order layers by how often they change.
- Non-root, exec form, health check, labels, pinned base — no exceptions without a written reason.
- Measure every diet step; the base image is usually the biggest win.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧯 Quick Diagnosis

| You see | Look at | Usually means |
|---|---|---|
| Image > 1 GB | Base image, stages | Full OS/toolchain base shipped |
| Rebuild downloads everything | Layer order, cache mount | Source copied before dependencies |
| `docker stop` slow | `CMD` form, PID 1 | Shell form or no SIGTERM handler |
| Policy P4 fails | Labels | Missing title/version/revision |
| JVM OOM-killed | `MaxRAMPercentage`, limit | Heap leaves no room for non-heap memory |
