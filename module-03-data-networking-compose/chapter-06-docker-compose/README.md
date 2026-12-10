# Chapter 06 — Docker Compose

| Module | Lectures | Labs | Assignment | Classroom time | Take-home |
|---|---|---|---|---|---|
| 3 · Data, Networking & Compose | L11 · L12 | 2 | Assignment 06 | 4 hours | 2–3 hours |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 What this chapter is about

Six services, three networks and two volumes are too much to start by hand. Compose describes the whole Orbit Bazaar stack in one file — then splits it cleanly into dev and prod.

> Compose is the **orchestra score**: instead of telling each musician when to play, you hand everyone one sheet and the conductor starts them in the right order.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗺️ Learning Path

| # | File | Lecture | Time | What you do | Status |
|---|---|---|---|---|---|
| 1 | [lab-06-01-compose-full-stack.md](lab-06-01-compose-full-stack.md) | L11 | 120 min | `compose.yaml` for all six services with networks, volume and secrets, `config`, `depends_on` conditions, redeploy one service, projects and `down -v` | ✅ |
| 2 | [lab-06-02-compose-environments.md](lab-06-02-compose-environments.md) | L12 | 120 min | Base + automatic dev override + explicit prod file, required variables, `x-` anchors and `!override`, `compose watch`, profiles, scaling, release and rollback by `TAG` | ✅ |
| 3 | [assignment-06-dev-prod-compose.md](assignment-06-dev-prod-compose.md) | Take-home | 2–3 hrs | Dev and prod Compose for the Seller Portal from a brief (auto-checked), with a README someone else can operate from | ✅ |

━━━━━━━━━━━━━━━━━━━━━━━━━━

<!-- study:start -->
## 📚 Study Materials

| Lab | Lecture notes — read before or after class | Quiz — 10 questions · 15 min · pass 7/10 |
|---|---|---|
| Lab 06-01 | [notes-06-01-compose-full-stack.md](notes-06-01-compose-full-stack.md) | [quiz-06-01-compose-full-stack.md](quiz-06-01-compose-full-stack.md) |
| Lab 06-02 | [notes-06-02-compose-environments.md](notes-06-02-compose-environments.md) | [quiz-06-02-compose-environments.md](quiz-06-02-compose-environments.md) |

**Cheat sheet for the whole chapter:** [cheatsheet-06-docker-compose.md](cheatsheet-06-docker-compose.md) — keep it open during labs and the assignment.

> Answers to the quizzes are kept with the trainer, not in this folder.
<!-- study:end -->

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

- Docker Engine from [Lab 01-01](../../module-01-docker-foundations/chapter-01-docker-engine-containers/lab-01-01-docker-engine-first-containers.md), working without `sudo`
- **No earlier lab is needed:** each lab works in its own folder (`~/labs/lab-NN-NN`); labs and assignments that build on earlier work open with a 🏁 **Start here** block that recreates that work. Run it even if you did the previous lab

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 After This Chapter You Can

- Run a multi-service app with one command, in the right order
- Keep one stack definition with separate dev and prod behaviour
- Judge when Compose on one host is no longer enough

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🖼️ Diagrams in This Chapter

| File | Shows |
|---|---|
| [images/lab-06-01-compose-model.svg](images/lab-06-01-compose-model.svg) | The Compose model — one compose.yaml declares six services, two networks (app and an internal data network), one named volume and two secrets … |
| [images/lab-06-02-environments.svg](images/lab-06-02-environments.svg) | How the files combine — compose.yaml is the base; in development docker compose automatically adds compose.override.yaml (build, watch, debug … |

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Previous:** [Chapter 05 — Storage & Networking](../chapter-05-storage-networking/README.md) · **Next:** [Chapter 07 — Runtime Security & Registries](../../module-04-security-production/chapter-07-runtime-security-registries/README.md)
