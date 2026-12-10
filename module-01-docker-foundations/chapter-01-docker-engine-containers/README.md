# Chapter 01 — Docker Engine & Containers

| Module | Lectures | Labs | Assignment | Classroom time | Take-home |
|---|---|---|---|---|---|
| 1 · Docker Foundations | L01 · L02 | 2 | Assignment 01 | 4 hours | 2–3 hours |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 What this chapter is about

Before anyone builds an image, they must be able to **run, read and rescue** containers. In this
chapter you install Docker Engine the way a company would, run your first containers, prove what a
container really is, run one the way production does, and learn to diagnose a broken container from
evidence instead of guesswork.

> Think of it as learning to **drive** before learning to **build a car**. Chapter 2 starts building.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗺️ Learning Path

| # | File | Lecture | Time | What you do | Status |
|---|---|---|---|---|---|
| 1 | [lab-01-01-docker-engine-first-containers.md](lab-01-01-docker-engine-first-containers.md) | L01 | 120 min | Install Docker Engine in WSL2; first containers; namespaces and cgroups; OOM kill; a production-style `docker run`; Break it & Fix it | ✅ |
| 2 | [lab-01-02-container-operations-troubleshooting.md](lab-01-02-container-operations-troubleshooting.md) | L02 | 120 min | Lifecycle states and exit codes; `inspect`, `events`, `stats`; signals and graceful stop; PID 1 and `--init`; disk usage and safe pruning | ✅ |
| 3 | [assignment-01-production-container-runbook.md](assignment-01-production-container-runbook.md) | Take-home | 2–3 hrs | Run an Apache site production-style with a runbook; a 5-incident on-call drill with an incident report | ✅ |

━━━━━━━━━━━━━━━━━━━━━━━━━━

<!-- study:start -->
## 📚 Study Materials

| Lab | Lecture notes — read before or after class | Quiz — 10 questions · 15 min · pass 7/10 |
|---|---|---|
| Lab 01-01 | [notes-01-01-docker-engine-first-containers.md](notes-01-01-docker-engine-first-containers.md) | [quiz-01-01-docker-engine-first-containers.md](quiz-01-01-docker-engine-first-containers.md) |
| Lab 01-02 | [notes-01-02-container-operations-troubleshooting.md](notes-01-02-container-operations-troubleshooting.md) | [quiz-01-02-container-operations-troubleshooting.md](quiz-01-02-container-operations-troubleshooting.md) |

**Cheat sheet for the whole chapter:** [cheatsheet-01-docker-engine-containers.md](cheatsheet-01-docker-engine-containers.md) — keep it open during labs and the assignment.

> Answers to the quizzes are kept with the trainer, not in this folder.
<!-- study:end -->

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

- **[Setup 00](../../module-00-prework/chapter-00-setup/setup-00-workstation-wsl2-aws.md)** done (`setup-check.sh` Linux part ≥ 55/65): WSL2 with Ubuntu 24.04 on Windows 10 22H2 or Windows 11
- Docker Desktop **not** installed, or its WSL integration turned off
- 8 GB RAM, 20 GB free disk
- A free Docker Hub account (avoids pull rate limits in a classroom)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 After This Chapter You Can

- Install and operate Docker Engine on a Linux host, and explain CLI → `dockerd` → `containerd` → `runc`
- Explain a container as a process with namespaces and cgroups — and prove it
- Run any official image with a restart policy, limits, a read-only root filesystem, a health check,
  log rotation and labels
- Read container states and exit codes (0, 1, 127, 137, 143) and tell an OOM kill from a slow stop
- Write a runbook and an incident report another engineer can use

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🖼️ Diagrams in This Chapter

| File | Shows |
|---|---|
| [images/lab-01-01-concepts.svg](images/lab-01-01-concepts.svg) | VMs vs containers · what happens on `docker run` · namespaces and cgroups |
| [images/lab-01-01-architecture.svg](images/lab-01-01-architecture.svg) | The Lab 01-01 workstation: WSL2, Docker Engine and the containers of each part |
| [images/lab-01-01-production-container.svg](images/lab-01-01-production-container.svg) | Every production flag of `ob-promo-web`, mapped to the ticket line it satisfies |
| [images/lab-01-02-lifecycle-exit-codes.svg](images/lab-01-02-lifecycle-exit-codes.svg) | Container lifecycle states and commands · what each exit code means · how `docker stop` works (SIGTERM → grace period → SIGKILL) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Previous:** [Setup 00](../../module-00-prework/chapter-00-setup/README.md) · **Next:** [Chapter 02 — Images & Dockerfiles](../chapter-02-images-dockerfiles/README.md)
