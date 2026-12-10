# Chapter 07 — Runtime Security & Registries

| Module | Lectures | Labs | Assignment | Classroom time | Take-home |
|---|---|---|---|---|---|
| 4 · Security & Production | L13 · L14 | 2 | Assignment 07 | 4 hours | 2–3 hours |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 What this chapter is about

A pen-test finds a container escape path, and leadership wants only signed images in production. This chapter locks containers down at runtime and builds a trusted image supply chain on AWS ECR.

> Least privilege is a **hotel key card that opens only your room**, not the master key. Signing an image is a **tamper-evident seal** on a medicine bottle: if the seal is broken, you do not use it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗺️ Learning Path

| # | File | Lecture | Time | What you do | Status |
|---|---|---|---|---|---|
| 1 | [lab-07-01-runtime-security-least-privilege.md](lab-07-01-runtime-security-least-privilege.md) | L13 | 120 min | Capabilities and `cap_drop`, seccomp, why `--privileged` and `docker.sock` equal host root, `no-new-privileges`, a Compose security overlay, an audit script, CIS benchmark | ✅ |
| 2 | [lab-07-02-registries-ecr-signing.md](lab-07-02-registries-ecr-signing.md) | L14 | 120 min | Private `registry:3` with TLS and auth; AWS ECR with scan on push, immutable tags and lifecycle policy; Cosign signing and verification; promotion by digest | ✅ |
| 3 | [assignment-07-secure-supply-chain.md](assignment-07-secure-supply-chain.md) | Take-home | 2–3 hrs | Minimum capabilities for Postgres and Redis; a one-command release pipeline (policy → scan → push → sign → digests) and a deploy check that refuses unsigned images | ✅ |

━━━━━━━━━━━━━━━━━━━━━━━━━━

<!-- study:start -->
## 📚 Study Materials

| Lab | Lecture notes — read before or after class | Quiz — 10 questions · 15 min · pass 7/10 |
|---|---|---|
| Lab 07-01 | [notes-07-01-runtime-security-least-privilege.md](notes-07-01-runtime-security-least-privilege.md) | [quiz-07-01-runtime-security-least-privilege.md](quiz-07-01-runtime-security-least-privilege.md) |
| Lab 07-02 | [notes-07-02-registries-ecr-signing.md](notes-07-02-registries-ecr-signing.md) | [quiz-07-02-registries-ecr-signing.md](quiz-07-02-registries-ecr-signing.md) |

**Cheat sheet for the whole chapter:** [cheatsheet-07-runtime-security-registries.md](cheatsheet-07-runtime-security-registries.md) — keep it open during labs and the assignment.

> Answers to the quizzes are kept with the trainer, not in this folder.
<!-- study:end -->

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

- Docker Engine from [Lab 01-01](../../module-01-docker-foundations/chapter-01-docker-engine-containers/lab-01-01-docker-engine-first-containers.md), working without `sudo`
- **No earlier lab is needed:** each lab works in its own folder (`~/labs/lab-NN-NN`); labs and assignments that build on earlier work open with a 🏁 **Start here** block that recreates that work. Run it even if you did the previous lab
- AWS CLI v2 signed in to the training account (Setup 00 Part F) — needed for Lab 07-02 and Assignment 07

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 After This Chapter You Can

- Run containers with only the privileges they need
- Operate a private registry and AWS ECR safely
- Sign images and verify signatures before deploying

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🖼️ Diagrams in This Chapter

| File | Shows |
|---|---|
| [images/lab-07-01-runtime-layers.svg](images/lab-07-01-runtime-layers.svg) | Layers of runtime protection — a container process running as a non-root user, with capabilities dropped, no-new-privileges, the default seccomp … |
| [images/lab-07-02-registry-flow.svg](images/lab-07-02-registry-flow.svg) | Registry flow — images are built and pushed to a private TLS registry with authentication and to Amazon ECR with scan on push, immutable tags and … |

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Previous:** [Chapter 06 — Docker Compose](../../module-03-data-networking-compose/chapter-06-docker-compose/README.md) · **Next:** [Chapter 08 — Production Operations](../chapter-08-production-operations/README.md)
