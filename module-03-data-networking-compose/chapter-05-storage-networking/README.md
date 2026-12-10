# Chapter 05 — Storage & Networking

| Module | Lectures | Labs | Assignment | Classroom time | Take-home |
|---|---|---|---|---|---|
| 3 · Data, Networking & Compose | L09 · L10 | 2 | Assignment 05 | 4 hours | 2–3 hours |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 What this chapter is about

Containers are disposable; data and connections are not. Postgres gets storage that survives, backups that restore, and a network design where the database is unreachable from the outside.

> A volume is a **bank locker**: the customer (container) can leave and a new one arrives, but the locker and its contents stay. Networks are the building's **floors with key cards** — the web floor cannot open the vault floor.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗺️ Learning Path

| # | File | Lecture | Time | What you do | Status |
|---|---|---|---|---|---|
| 1 | [lab-05-01-volumes-postgres-backup.md](lab-05-01-volumes-postgres-backup.md) | L09 | 120 min | Writable layer vs volumes vs bind mounts vs tmpfs, orphaned volumes, Postgres on a named volume, UID permissions, `pg_dump` and volume-tar backups with restores | ✅ |
| 2 | [lab-05-02-container-networking.md](lab-05-02-container-networking.md) | L10 | 120 min | User-defined bridges and DNS, aliases, tiered networks with an `--internal` data network, `127.0.0.1` publishing, Nginx reverse proxy, netshoot debugging, tracing one order | ✅ |
| 3 | [assignment-05-three-tier-network.md](assignment-05-three-tier-network.md) | Take-home | 2–3 hrs | Design and build the payouts platform network from a brief (auto-checked isolation); a 15-minute restore drill | ✅ |

━━━━━━━━━━━━━━━━━━━━━━━━━━

<!-- study:start -->
## 📚 Study Materials

| Lab | Lecture notes — read before or after class | Quiz — 10 questions · 15 min · pass 7/10 |
|---|---|---|
| Lab 05-01 | [notes-05-01-volumes-postgres-backup.md](notes-05-01-volumes-postgres-backup.md) | [quiz-05-01-volumes-postgres-backup.md](quiz-05-01-volumes-postgres-backup.md) |
| Lab 05-02 | [notes-05-02-container-networking.md](notes-05-02-container-networking.md) | [quiz-05-02-container-networking.md](quiz-05-02-container-networking.md) |

**Cheat sheet for the whole chapter:** [cheatsheet-05-storage-networking.md](cheatsheet-05-storage-networking.md) — keep it open during labs and the assignment.

> Answers to the quizzes are kept with the trainer, not in this folder.
<!-- study:end -->

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

- Docker Engine from [Lab 01-01](../../module-01-docker-foundations/chapter-01-docker-engine-containers/lab-01-01-docker-engine-first-containers.md), working without `sudo`
- **No earlier lab is needed:** each lab works in its own folder (`~/labs/lab-NN-NN`); labs and assignments that build on earlier work open with a 🏁 **Start here** block that recreates that work. Run it even if you did the previous lab

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 After This Chapter You Can

- Keep data safe across container replacements, and back it up and restore it
- Design networks that isolate tiers and debug DNS and ports
- Put a reverse proxy in front of APIs

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🖼️ Diagrams in This Chapter

| File | Shows |
|---|---|
| [images/lab-05-01-storage.svg](images/lab-05-01-storage.svg) | Storage options — the writable layer is deleted with the container; named volumes live in /var/lib/docker/volumes and survive; anonymous volumes … |
| [images/lab-05-02-networks.svg](images/lab-05-02-networks.svg) | The Orbit Bazaar network design — only ob-storefront publishes a port, on 127.0.0.1:8080; ob-app-net connects the storefront to catalog-api and … |

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Previous:** [Chapter 04 — Image Security & Secrets](../../module-02-production-images/chapter-04-image-security-secrets/README.md) · **Next:** [Chapter 06 — Docker Compose](../chapter-06-docker-compose/README.md)
