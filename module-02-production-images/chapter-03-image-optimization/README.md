# Chapter 03 — Image Optimization

| Module | Lectures | Labs | Assignment | Classroom time | Take-home |
|---|---|---|---|---|---|
| 2 · Production Images | L05 · L06 | 2 | Assignment 03 | 4 hours | 2–3 hours |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 What this chapter is about

A working image is not a production image. Here the Java orders API goes from 780 MB and 6-minute builds to a small, fast, non-root image that stops cleanly and reports its health.

> Moving house: you do not ship the workshop, the tools and the sawdust — only the finished furniture. A **multi-stage build** builds in one room and ships only what the app needs.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗺️ Learning Path

| # | File | Lecture | Time | What you do | Status |
|---|---|---|---|---|---|
| 1 | [lab-03-01-multi-stage-builds.md](lab-03-01-multi-stage-builds.md) | L05 | 120 min | Java orders API: multi-stage Maven → JRE, dependency layer and BuildKit cache mount, Spring Boot layered jars, JRE vs Alpine vs distroless, JVM memory limits | ✅ |
| 2 | [lab-03-02-production-grade-images.md](lab-03-02-production-grade-images.md) | L06 | 120 min | Notifier worker (Node.js): non-root `USER` and `COPY --chown`, PID 1 and graceful `SIGTERM`, heartbeat `HEALTHCHECK`, OCI labels, `npm ci`, hadolint, an image policy script | ✅ |
| 3 | [assignment-03-image-diet-hardening.md](assignment-03-image-diet-hardening.md) | Take-home | 2–3 hrs | Put the TypeScript `seller-dashboard` image on a measured diet; harden three Dockerfiles until hadolint and the image policy pass | ✅ |

━━━━━━━━━━━━━━━━━━━━━━━━━━

<!-- study:start -->
## 📚 Study Materials

| Lab | Lecture notes — read before or after class | Quiz — 10 questions · 15 min · pass 7/10 |
|---|---|---|
| Lab 03-01 | [notes-03-01-multi-stage-builds.md](notes-03-01-multi-stage-builds.md) | [quiz-03-01-multi-stage-builds.md](quiz-03-01-multi-stage-builds.md) |
| Lab 03-02 | [notes-03-02-production-grade-images.md](notes-03-02-production-grade-images.md) | [quiz-03-02-production-grade-images.md](quiz-03-02-production-grade-images.md) |

**Cheat sheet for the whole chapter:** [cheatsheet-03-image-optimization.md](cheatsheet-03-image-optimization.md) — keep it open during labs and the assignment.

> Answers to the quizzes are kept with the trainer, not in this folder.
<!-- study:end -->

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

- Docker Engine from [Lab 01-01](../../module-01-docker-foundations/chapter-01-docker-engine-containers/lab-01-01-docker-engine-first-containers.md), working without `sudo`
- **No earlier lab is needed:** each lab works in its own folder (`~/labs/lab-NN-NN`); labs and assignments that build on earlier work open with a 🏁 **Start here** block that recreates that work. Run it even if you did the previous lab

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 After This Chapter You Can

- Cut image size and build time with multi-stage builds and caching
- Ship images that run as non-root, stop cleanly and report health
- Lint Dockerfiles and enforce an image policy

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🖼️ Diagrams in This Chapter

| File | Shows |
|---|---|
| [images/lab-03-01-multi-stage.svg](images/lab-03-01-multi-stage.svg) | Multi-stage build — the build stage with Maven, JDK, source and a cache mount for downloaded libraries produces a jar, which is extracted into … |
| [images/lab-03-02-hardening.svg](images/lab-03-02-hardening.svg) | Before and after hardening — the audited image (node:22, root, shell script as PID 1 so SIGTERM is lost, no health check, 1.1 GB) and the hardened … |

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Previous:** [Chapter 02 — Images & Dockerfiles](../../module-01-docker-foundations/chapter-02-images-dockerfiles/README.md) · **Next:** [Chapter 04 — Image Security & Secrets](../chapter-04-image-security-secrets/README.md)
