# 🐳 Docker: Beginner to Expert

> **Version 1.0-rc · December 2026.** Environment: **WSL2 + Docker Engine** on the learner's laptop; AWS (ECR,
> EC2) from Session 14. Becomes **1.0** after the first batch has run every session.

A hands-on Docker track for the bootcamp's Docker stage. It starts gently (your first container before any
theory) and ends with scanned, signed images running on a hardened EC2 host, plus AI models run and shipped
the Docker way. Every lab is a ticket from
**Orbit Bazaar**, a fictional online shop; the course ends with the **Pulse Clinics** capstone.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗺️ The Sessions (2 hours each)

| Level | # | Session | Labs and deliverables |
|---|---|---|---|
| **1 · Beginner** | — | Pre-class setup (at home; part of the program orientation) | [0000](../../orientation/session-00-orientation/0000-pre-class-setup-wsl2.md) |
| | 1 | [Install Docker & first commands](level-1-beginner/session-01-install-first-commands/notes-session-01.md) | [0001](level-1-beginner/session-01-install-first-commands/0001-install-docker-engine-wsl2.md) · [0002](level-1-beginner/session-01-install-first-commands/0002-docker-command-basics.md) · [0003](level-1-beginner/session-01-install-first-commands/0003-first-web-container.md) |
| | 2 | [Lifecycle & the production `docker run`](level-1-beginner/session-02-lifecycle-production-run/notes-session-02.md) | [0004](level-1-beginner/session-02-lifecycle-production-run/0004-lifecycle-logs-exit-codes.md) · [0005](level-1-beginner/session-02-lifecycle-production-run/0005-restart-policies-limits.md) · [0006](level-1-beginner/session-02-lifecycle-production-run/0006-production-docker-run.md) |
| | 3 | [Images, Dockerfiles, tags & digests](level-1-beginner/session-03-images/notes-session-03.md) | [0007](level-1-beginner/session-03-images/0007-image-layers-commit.md) · [0008](level-1-beginner/session-03-images/0008-first-dockerfile.md) · [0009](level-1-beginner/session-03-images/0009-tags-digests-registries.md) |
| | 4 | [Dockerfiles in depth & Docker Hub](level-1-beginner/session-04-dockerfiles-docker-hub/notes-session-04.md) | [0010](level-1-beginner/session-04-dockerfiles-docker-hub/0010-containerize-node-app.md) · [0011](level-1-beginner/session-04-dockerfiles-docker-hub/0011-cmd-entrypoint-signals.md) · [0012](level-1-beginner/session-04-dockerfiles-docker-hub/0012-push-docker-hub.md) · 📝 [Assignment Level 1](level-1-beginner/session-04-dockerfiles-docker-hub/assignment-level-1-containerize-python-app.md) |
| **2 · Intermediate** | 5 | [Storage](level-2-intermediate/session-05-storage/notes-session-05.md) | [0013](level-2-intermediate/session-05-storage/0013-bind-mounts.md) · [0014](level-2-intermediate/session-05-storage/0014-volumes-database-backup.md) · [0015](level-2-intermediate/session-05-storage/0015-tmpfs-read-only.md) |
| | 6 | [Networking](level-2-intermediate/session-06-networking/notes-session-06.md) | [0016](level-2-intermediate/session-06-networking/0016-bridge-networks-dns.md) · [0017](level-2-intermediate/session-06-networking/0017-host-none-networks.md) · [0018](level-2-intermediate/session-06-networking/0018-multi-tier-network.md) |
| | 7 | [Docker Compose](level-2-intermediate/session-07-docker-compose/notes-session-07.md) | [0019](level-2-intermediate/session-07-docker-compose/0019-compose-full-stack.md) · [0020](level-2-intermediate/session-07-docker-compose/0020-compose-environments.md) |
| | 8 | [Mini Project 5A](level-2-intermediate/session-08-mini-project-5a/notes-session-08.md) | 🏗️ [0021 — WordPress the production way](level-2-intermediate/session-08-mini-project-5a/0021-mini-project-wordpress.md) |
| **3 · Advanced** | 9 | [Multi-stage builds](level-3-advanced/session-09-multi-stage-builds/notes-session-09.md) | [0022](level-3-advanced/session-09-multi-stage-builds/0022-multi-stage-builds.md) · [cheat sheet 9–10](level-3-advanced/session-09-multi-stage-builds/cheatsheet-sessions-09-10.md) |
| | 10 | [Production-grade images](level-3-advanced/session-10-production-grade-images/notes-session-10.md) | [0023](level-3-advanced/session-10-production-grade-images/0023-production-grade-images.md) · 📝 [Assignment 3A](level-3-advanced/session-10-production-grade-images/assignment-level-3a-image-diet-hardening.md) |
| | 11 | [Image scanning & SBOM](level-3-advanced/session-11-image-scanning-sbom/notes-session-11.md) | [0024](level-3-advanced/session-11-image-scanning-sbom/0024-image-scanning-sbom.md) · [cheat sheet 11–12](level-3-advanced/session-11-image-scanning-sbom/cheatsheet-sessions-11-12.md) |
| | 12 | [Secrets in builds and at runtime](level-3-advanced/session-12-secrets/notes-session-12.md) | [0025](level-3-advanced/session-12-secrets/0025-secrets-build-runtime.md) · 📝 [Assignment 3B](level-3-advanced/session-12-secrets/assignment-level-3b-cve-triage-secret-cleanup.md) |
| | 13 | [Runtime security](level-3-advanced/session-13-runtime-security/notes-session-13.md) | [0026](level-3-advanced/session-13-runtime-security/0026-runtime-security-least-privilege.md) · [cheat sheet 13–14](level-3-advanced/session-13-runtime-security/cheatsheet-sessions-13-14.md) |
| | 14 | [Registries, ECR & signing](level-3-advanced/session-14-registries-ecr-signing/notes-session-14.md) | [0027](level-3-advanced/session-14-registries-ecr-signing/0027-registries-ecr-signing.md) · 📝 [Assignment 3C](level-3-advanced/session-14-registries-ecr-signing/assignment-level-3c-secure-supply-chain.md) |
| | 15 | [Production host on EC2](level-3-advanced/session-15-production-host-ec2/notes-session-15.md) | [0028](level-3-advanced/session-15-production-host-ec2/0028-production-host-ec2.md) · [cheat sheet 15–16](level-3-advanced/session-15-production-host-ec2/cheatsheet-sessions-15-16.md) |
| | 16 | [Observability & game day](level-3-advanced/session-16-observability-game-day/notes-session-16.md) | [0029](level-3-advanced/session-16-observability-game-day/0029-observability-troubleshooting.md) · 📝 [Assignment 3D](level-3-advanced/session-16-observability-game-day/assignment-level-3d-game-day-incident-report.md) |
| | 17 | [🤖 AI models with Docker](level-3-advanced/session-17-ai-models-docker-model-runner/notes-session-17.md) | [0030 — Docker Model Runner](level-3-advanced/session-17-ai-models-docker-model-runner/0030-docker-model-runner.md) · [0031 — An AI feature in Compose](level-3-advanced/session-17-ai-models-docker-model-runner/0031-ai-feature-compose.md) |
| **Capstone** | 18–19 | Build day · demo and review day | 🏆 [Pulse Clinics](level-3-advanced/session-18-capstone/capstone-pulse-clinics.md) |

Every session folder also has `notes-session-NN.md` and `quiz-session-NN.md` (10 questions, 15 minutes).

> 🤖 **AI in every session.** Each session's notes end with a 10-minute **AI Insight**: an AI-generated
> draft (a Dockerfile, a Compose file, a policy, a log summary) that learners prove or break with real Docker
> commands. Session 17 runs models locally with Docker Model Runner. Rules for AI use, including what never to
> paste into an AI tool: the program's [**AI guidelines**](../../ai-guidelines.md) (with a Docker section).

> **Bootcamp fit:** Sessions 1–8 cover the bootcamp TOC's Docker Essentials (images, containers, volumes,
> networks, Compose) and **Mini Project 5A**. Sessions 9–19 take learners to expert level,
> and Session 17 covers the syllabus's AI items (AI-assisted YAML, log anomaly detection, AI APIs).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 How Every Lab Works

| Part | What it is |
|---|---|
| 🎫 **Ticket** | A short request from an Orbit Bazaar team: why this lab matters |
| ⭐ **Core steps** | Finished in class. Each has 🔍 *what it does* and a ✅ *checkpoint* with the **expected output** |
| 🚀 **Stretch steps** | For fast finishers, or homework |
| 🧪 **Fix-it** | A small, real incident; learners record **Symptom / Cause / Fix** in `incident.md` |
| 🏢 **In production** | How real teams do it |
| 🔎 **`verify.sh`** | Checks the learner's **real** setup: ✅/❌, a score and a **proof code**, saved to `verify-result.txt` |
| 🛠️ **Troubleshooting** | The errors learners actually hit, and the fix |

**Pass mark:** 70% of the core points. **Every lab has its own folder:** `~/codekerdos/labs/<lab number>`.
Level 3 labs are full 2-hour sessions with a 🏁 **Start here** block, a 🧪 Break it & Fix it game and an
Architect Extension.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📁 Layout

```text
phase-06-containers-orchestration/docker/
├── README.md
├── level-1-beginner/        sessions 01–04  (+ Assignment Level 1)
├── level-2-intermediate/    sessions 05–08  (+ Mini Project 5A)
├── level-3-advanced/        sessions 09–18  (+ Assignments 3A–3D, cheat sheets, AI session, capstone)
└── answer-keys/             TRAINERS ONLY: quiz keys, assignment keys, mini-project and capstone keys
```

The pre-class setup (lab 0000), the orientation and the AI guidelines are shared by the whole program: see
[`orientation/`](../../orientation/session-00-orientation/) and [`ai-guidelines.md`](../../ai-guidelines.md) at the
repository root.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📮 Submissions and the Proof Code

Learners submit `verify-result.txt`, `incident.md` and any file the lab lists. The **proof code** on the last
line of `verify-result.txt` is a fingerprint of the result above it:

```bash
head -n -1 verify-result.txt | sha256sum | cut -c1-12   # must equal the proof code
```

It catches edited result files, not a determined cheater: spot-check by asking learners to run `verify.sh` live.
Never accept `secrets/` or `backups/` folders in submissions.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Versions Used (December 2026)

| Tool | Version |
|---|---|
| Ubuntu (WSL2) | 24.04 LTS (26.04 also works) |
| Docker Engine · Compose | 29.x · v2 plugin (`docker compose`) from Docker's apt repository |
| Base and service images | `ubuntu:24.04`, `alpine:3.24`, `nginx:1.30-alpine`, `node:26-alpine` (Node.js 26 LTS), `python:3.13-slim`, `postgres:17-alpine`, `mysql:8.4`, `redis:8.2-alpine`, `wordpress:7.1-php8.4-apache`, `registry:3` |
| Level 3 tooling | BuildKit/buildx, Trivy, Syft, Cosign, AWS CLI v2, Amazon ECR, EC2 (IMDSv2, Session Manager) |
| AI (Session 17) | Docker Model Runner (`docker-model-plugin`, API on port 12434), `ai/smollm2:360M-Q4_K_M` and `135M-Q4_K_M`, Compose 2.38+ `models:` |

Pin new versions deliberately: update the tag here, run the affected labs end to end, then release.
