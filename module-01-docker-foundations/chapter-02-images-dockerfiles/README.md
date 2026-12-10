# Chapter 02 — Images & Dockerfiles

| Module | Lectures | Labs | Assignment | Classroom time | Take-home |
|---|---|---|---|---|---|
| 1 · Docker Foundations | L03 · L04 | 2 | Assignment 02 | 4 hours | 2–3 hours |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 What this chapter is about

Everything so far ran someone else's image. This chapter opens the box: what an image really is (layers, tags, digests), and how to write your own Dockerfile for a real Python API.

> An image is a **recipe card plus the ready-made dish**: the Dockerfile is the recipe, the layers are each step's result, and the digest is the dish's fingerprint — two dishes with the same fingerprint are identical.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗺️ Learning Path

| # | File | Lecture | Time | What you do | Status |
|---|---|---|---|---|---|
| 1 | [lab-02-01-images-layers-tags-digests.md](lab-02-01-images-layers-tags-digests.md) | L03 | 120 min | Layers and `history`, tags vs digests, pull and run by digest, multi-platform images and `exec format error`, `save`/`load` with a checksum, pull rate limits | ✅ |
| 2 | [lab-02-02-dockerfile-fundamentals.md](lab-02-02-dockerfile-fundamentals.md) | L04 | 120 min | Containerize the Orbit Bazaar catalog API (FastAPI): core instructions, build context and `.dockerignore`, cache-friendly order, exec vs shell form, build args, semver tags, `build --check` | ✅ |
| 3 | [assignment-02-containerize-python-app.md](assignment-02-containerize-python-app.md) | Take-home | 2–3 hrs | Production Dockerfile for the `seller-payouts` Flask app (auto-checked); an image bill of materials for three public images | ✅ |

━━━━━━━━━━━━━━━━━━━━━━━━━━

<!-- study:start -->
## 📚 Study Materials

| Lab | Lecture notes — read before or after class | Quiz — 10 questions · 15 min · pass 7/10 |
|---|---|---|
| Lab 02-01 | [notes-02-01-images-layers-tags-digests.md](notes-02-01-images-layers-tags-digests.md) | [quiz-02-01-images-layers-tags-digests.md](quiz-02-01-images-layers-tags-digests.md) |
| Lab 02-02 | [notes-02-02-dockerfile-fundamentals.md](notes-02-02-dockerfile-fundamentals.md) | [quiz-02-02-dockerfile-fundamentals.md](quiz-02-02-dockerfile-fundamentals.md) |

**Cheat sheet for the whole chapter:** [cheatsheet-02-images-dockerfiles.md](cheatsheet-02-images-dockerfiles.md) — keep it open during labs and the assignment.

> Answers to the quizzes are kept with the trainer, not in this folder.
<!-- study:end -->

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

- Docker Engine from [Lab 01-01](../../module-01-docker-foundations/chapter-01-docker-engine-containers/lab-01-01-docker-engine-first-containers.md), working without `sudo`
- **No earlier lab is needed:** each lab works in its own folder (`~/labs/lab-NN-NN`); labs and assignments that build on earlier work open with a 🏁 **Start here** block that recreates that work. Run it even if you did the previous lab

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 After This Chapter You Can

- Read any image's layers, size, base OS, digest and architectures
- Pin images by digest and explain why `:latest` breaks production
- Write a cache-friendly Dockerfile with a proper `.dockerignore`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🖼️ Diagrams in This Chapter

| File | Shows |
|---|---|
| [images/lab-02-01-image-anatomy.svg](images/lab-02-01-image-anatomy.svg) | Image anatomy — a tag pointing to an index digest, which points to one manifest per platform, each listing config and layers; two images sharing … |
| [images/lab-02-02-dockerfile-build.svg](images/lab-02-02-dockerfile-build.svg) | How a build works — the build context goes to BuildKit, each Dockerfile instruction becomes a layer or metadata, a change invalidates its layer … |

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Previous:** [Chapter 01 — Docker Engine & Containers](../chapter-01-docker-engine-containers/README.md) · **Next:** [Chapter 03 — Image Optimization](../../module-02-production-images/chapter-03-image-optimization/README.md)
