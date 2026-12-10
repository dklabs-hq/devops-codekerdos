# Docker Engineer Program — Beginner to Expert

> **Version 1.0-rc · December 2026.** Environment: WSL2 + Docker Engine on the learner's laptop (decided
> December 2026). Becomes **1.0** after the trainer pilot run passes.

| Audience | Format | Lectures | Total time | Environments | Scope |
|---|---|---|---|---|---|
| Freshers to architects (tech and non-tech backgrounds) in one batch | 100% hands-on labs, no slides | 16 lab lectures + 2 capstone sessions | 36 hours (18 × 2 hrs) + 8 take-home assignments | Own laptop · WSL2 (Ubuntu 24.04) · AWS EC2 and ECR | Docker Engine → images → security → storage and networking → Compose → registries → production host. **Out of scope:** Kubernetes, CI/CD (separate programs) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗂️ How this repository is organised

```text
docker-engineer-program/
├── README.md                                          ← this file: program map, conventions, assessment
├── module-00-prework/
│   └── chapter-00-setup/                              Setup 00: WSL2, Ubuntu 24.04, VS Code, AWS CLI (before L01)
├── module-01-docker-foundations/
│   ├── chapter-01-docker-engine-containers/
│   │   ├── README.md                                  chapter overview and learning path
│   │   ├── images/                                    SVG diagrams used by the labs
│   │   │   ├── lab-01-01-concepts.svg
│   │   │   ├── lab-01-01-architecture.svg
│   │   │   ├── lab-01-01-production-container.svg
│   │   │   └── lab-01-02-lifecycle-exit-codes.svg
│   │   ├── lab-01-01-docker-engine-first-containers.md
│   │   ├── lab-01-02-container-operations-troubleshooting.md
│   │   ├── assignment-01-production-container-runbook.md
│   │   ├── notes-01-01-….md · notes-01-02-….md        lecture notes, one per lab
│   │   ├── quiz-01-01-….md · quiz-01-02-….md          10-question quiz, one per lab
│   │   └── cheatsheet-01-docker-engine-containers.md  one-page reference for the chapter
│   └── chapter-02-images-dockerfiles/                 same layout: README, images/, 2 labs, 1 assignment, notes, quizzes, cheat sheet
├── module-02-production-images/
│   ├── chapter-03-image-optimization/
│   └── chapter-04-image-security-secrets/
├── module-03-data-networking-compose/
│   ├── chapter-05-storage-networking/
│   └── chapter-06-docker-compose/
├── module-04-security-production/
│   ├── chapter-07-runtime-security-registries/
│   └── chapter-08-production-operations/
├── capstone/
│   └── README.md                                      Pulse Clinics brief, source code, self-check, rubric
└── answer-keys/                                       TRAINERS ONLY — remove before sharing with learners
    ├── README.md                                      how to mark: bands, moderation, integrity checks
    ├── assignment-01…08-…-key.md                      sample answers + marking guide for the 40 manual points
    ├── capstone-pulse-clinics-key.md                  reference solution and marking guide
    └── quiz-NN-NN-…-key.md                            answers and explanations for all 16 quizzes
```

| Item | Pattern | Example |
|---|---|---|
| Module folder | `module-NN-<topic>` | `module-01-docker-foundations` |
| Chapter folder | `chapter-NN-<topic>` (numbered across the program) | `chapter-03-image-optimization` |
| Lab | `lab-<chapter>-<lab>-<topic>.md` | `lab-03-01-multi-stage-builds.md` |
| Assignment | `assignment-NN-<topic>.md` (one per chapter) | `assignment-03-image-diet-hardening.md` |
| Diagrams | `images/lab-<chapter>-<lab>-<what>.svg` | `images/lab-01-01-architecture.svg` |
| Scripts | **Inside the lab file**, in a folded **👉 Click to view** block that creates the file with `cat > ... <<'EOF'` | `verify.sh`, `break.sh`, `incidents.sh` |
| Tickets | `DKR-<chapter><nn>` | `DKR-101` … `DKR-111` in Chapter 1 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 What the learner can do at the end

- Run, inspect, limit and troubleshoot containers on a production Linux host
- Write small, fast, secure production images for Python, Java and Node.js apps
- Scan images, triage CVEs, generate SBOMs, and keep secrets out of images
- Persist data, back it up and restore it; design container networks that isolate tiers
- Run a full multi-service application with Docker Compose, with separate dev and prod setups
- Run containers with least privilege; use AWS ECR with scan on push, immutable tags and lifecycle
  policies; sign and verify images
- Build and harden a production Docker host on EC2 and deploy a stack to it from ECR
- **Architects additionally:** set daemon-wide defaults, choose base-image and registry strategies,
  design image promotion by digest, and judge when Compose on one host is no longer enough

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⏱️ What happens in each 2-hour lecture

| Block | Minutes | What happens |
|---|---|---|
| 🎬 The problem, live | 15 | The trainer shows the real failure the lab fixes. Terminal and browser only — no slides |
| 🚀 Guided lab (Parts A–D) | 75 | Learners follow the lab file; each part starts with a 🎫 ticket from a team at the company |
| 🧪 Break it & Fix it | 20 | A script breaks things on purpose; learners debug with what they just learned |
| 🧠 Recap | 10 | `verify.sh` score, key takeaways, assignment brief |
| 🏛️ Architect Extension | Optional | For learners who finish early and senior learners; also a good take-home |

**One track for all levels:** every lab has one core path, plus the optional Architect Extension.
Analogies keep non-tech learners on track; 🤔 Quick checks and the extension keep seniors challenged.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 The running scenario: Orbit Bazaar

***Orbit Bazaar*** (a fictional company) is an online marketplace for local sellers in Bengaluru, moving
from "copy files to a server" deployments to containers. Every lab part starts with a 🎫 ticket from a
real team: finance, security, SRE, marketing, developers.

| Service | Tech | What it does | First containerized in |
|---|---|---|---|
| `storefront` | Nginx (static site + reverse proxy; unprivileged from Lab 07-01) | Customer website, routes `/api/*` to the APIs | Lab 01-01 (promo page), Lab 05-02 (reverse proxy) |
| `catalog-api` | Python · FastAPI | Products and prices | Lab 02-02 |
| `orders-api` | Java 21 · Spring Boot | Places orders, publishes events | Lab 03-01 |
| `notifier-worker` | Node.js | Reads order events, "sends" SMS and email | Lab 03-02 |
| `postgres` | PostgreSQL | Catalog and orders data | Lab 05-01 |
| `redis` | Redis | Order event queue and cache | Lab 05-02 |

| Item | Pattern | Example |
|---|---|---|
| Containers | `ob-<service>[-<env>]` | `ob-catalog-api-dev` |
| Images | `orbitbazaar/<service>:<semver>` | `orbitbazaar/catalog-api:1.4.0` |
| Networks · volumes | `ob-<tier>-net` · `ob-<service>-data` | `ob-backend-net` · `ob-postgres-data` |
| Labels on everything | `app=orbit-bazaar`, `env=<env>`, `owner=<team>` | `owner=platform` |
| AWS resources | `ob-<purpose>` + tags `Application`, `Environment` | `ob-docker-host`, `ob-releases-<account>-<region>` |
| Working folders | `~/labs/lab-<chapter>-<lab>`, `~/labs/assignment-NN` — each one self-contained, with its own copy of the app in `orbit-bazaar/` | `~/labs/lab-06-02/orbit-bazaar` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💻 Environments

| Where | Used for | Cost |
|---|---|---|
| **WSL2 + Ubuntu 24.04 + Docker Engine** (no Docker Desktop) | Chapters 1–7 (except Lab 07-02's ECR part) | 🟢 Free |
| **AWS ECR** | Lab 07-02, capstone | 🟡 Low (cents: storage and scanning) |
| **AWS EC2** (Ubuntu 24.04, small burstable instance) | Chapter 8, capstone | 🟡 Low (about USD 0.10–0.30 per lab with strict cleanup) |

**[Setup 00](module-00-prework/chapter-00-setup/setup-00-workstation-wsl2-aws.md) (pre-work, self-paced, 45–60 min, before Lecture 1):** check the laptop, install WSL2
and Ubuntu 24.04 with systemd, size WSL with `.wslconfig`, keep Docker Desktop out of the way, create
`~/labs` and install the base tools, connect VS Code to WSL, install AWS CLI v2 and sign in. Learners submit
the `setup-result.txt` from its `setup-check.sh`. **Minimum laptop:** 8 GB RAM (16 GB recommended), 30 GB
free disk, virtualization enabled in BIOS.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗺️ Program Map

All 16 labs, 8 assignments, Setup 00 and the capstone are written (✅). Click a lab to open it.

### Module 0 · Pre-work

| Chapter | Guide | When | What learners do | Env | Status |
|---|---|---|---|---|---|
| **[0 · Setup](module-00-prework/chapter-00-setup/README.md)** | **[Setup 00](module-00-prework/chapter-00-setup/setup-00-workstation-wsl2-aws.md)** Your Docker Workstation — WSL2, Ubuntu 24.04, VS Code and AWS CLI | Before L01 · self-paced | Laptop check; WSL2 + Ubuntu 24.04 + systemd; `.wslconfig`; no Docker Desktop; base tools and `~/labs`; VS Code + WSL; AWS CLI v2, SSO or training user, access check, budget alert; `setup-check.sh` | Laptop + AWS | ✅ |

### Module 1 · Docker Foundations

| Chapter | Lab | Lecture | Real use case (🎫) | Hands-on topics | 🏛️ Architect Extension | Env | Status |
|---|---|---|---|---|---|---|---|
| **[1 · Docker Engine & Containers](module-01-docker-foundations/chapter-01-docker-engine-containers/README.md)** | **[01-01](module-01-docker-foundations/chapter-01-docker-engine-containers/lab-01-01-docker-engine-first-containers.md)** Docker Engine on WSL2 & Your First Production Containers | L01 | Docker Desktop licence not approved; promo page in 30 minutes; security asks "what *is* a container?" | Docker Engine from Docker's apt repo, systemd in WSL; run/ps/logs/exec/cp; container = process (namespaces, cgroups); OOM kill (137), CPU limits; production `docker run`: restart policy, limits, read-only + tmpfs, health check, log rotation, labels | `daemon.json` defaults, live-restore, "docker group = root" | WSL | ✅ |
| | **[01-02](module-01-docker-foundations/chapter-01-docker-engine-containers/lab-01-02-container-operations-troubleshooting.md)** Container Operations & Troubleshooting | L02 | The order page is down at 2 AM; find out why in 10 minutes | Lifecycle states, exit codes (0, 1, 125, 126, 127, 137, 139, 143), `inspect` templates, `events`, SIGTERM → SIGKILL, PID 1 and `--init`, `--stop-timeout`, `system df`, safe `prune` with filters | `nsenter`; a toolbox container sharing the patient's namespaces | WSL | ✅ |
| **[2 · Images & Dockerfiles](module-01-docker-foundations/chapter-02-images-dockerfiles/README.md)** | **[02-01](module-01-docker-foundations/chapter-02-images-dockerfiles/lab-02-01-images-layers-tags-digests.md)** Images, Layers, Tags & Digests | L03 | A "same version" deploy behaves differently on two servers | Layers and `history`, tag → index → manifest → layers, tags move / digests do not, run by digest, multi-platform images, `save`/`load` with checksum, pull rate limits | Content-addressable storage from the inside; digest-pinning design question | WSL | ✅ |
| | **[02-02](module-01-docker-foundations/chapter-02-images-dockerfiles/lab-02-02-dockerfile-fundamentals.md)** Dockerfile Fundamentals — Containerize the Catalog API | L04 | Developers hand over a Python FastAPI app "that works on my laptop" | Core instructions, exec vs shell form, `CMD` vs `ENTRYPOINT`, build context and `.dockerignore`, cache-friendly order, build args, semver tags, `docker build --check` | BuildKit build graph and cache; a dependency cache that survives requirement changes | WSL | ✅ |

### Module 2 · Production Images

| Chapter | Lab | Lecture | Real use case (🎫) | Hands-on topics | 🏛️ Architect Extension | Env | Status |
|---|---|---|---|---|---|---|---|
| **[3 · Image Optimization](module-02-production-images/chapter-03-image-optimization/README.md)** | **[03-01](module-02-production-images/chapter-03-image-optimization/lab-03-01-multi-stage-builds.md)** Multi-Stage Builds — the Java Orders API | L05 | The Spring Boot image is huge and slow to build | Multi-stage (Maven → JRE), dependency layer + BuildKit cache mount, Spring Boot layered jars, JRE vs Alpine vs distroless, JVM memory in containers | Multi-arch builds (amd64 + arm64 for Graviton) | WSL | ✅ |
| | **[03-02](module-02-production-images/chapter-03-image-optimization/lab-03-02-production-grade-images.md)** Production-Grade Images — the Notifier Worker | L06 | Audit: containers run as root, do not stop cleanly, have no health signal | Non-root `USER`, `COPY --chown`, PID 1 and `SIGTERM`, heartbeat `HEALTHCHECK`, OCI labels from build args, `npm ci --omit=dev`, hadolint, image policy script | Distroless (no shell at all); policy discussion | WSL | ✅ |
| **[4 · Image Security & Secrets](module-02-production-images/chapter-04-image-security-secrets/README.md)** | **[04-01](module-02-production-images/chapter-04-image-security-secrets/lab-04-01-image-scanning-sbom.md)** Image Scanning & SBOM — Scan, Triage, Fix | L07 | The scanner reports dozens of CVEs; the release is blocked | Trivy without the Docker socket, OS vs library findings, triage (fix · new base · expiring exception), misconfig and secret scans, SBOMs (SPDX, CycloneDX), scan gate by exit code | BuildKit SBOM and provenance attestations; VEX | WSL | ✅ |
| | **[04-02](module-02-production-images/chapter-04-image-security-secrets/lab-04-02-secrets-build-runtime.md)** Secrets in Builds and at Runtime | L08 | A database password was found in `docker history` of a public image | The leaked-secret hunt (history, inspect, layers), why `-e` leaks, runtime secrets as `*_FILE`, rotation without rebuild, BuildKit secret mounts | Fetch secrets from a vault at start-up; Compose secrets preview | WSL | ✅ |

### Module 3 · Data, Networking & Compose

| Chapter | Lab | Lecture | Real use case (🎫) | Hands-on topics | 🏛️ Architect Extension | Env | Status |
|---|---|---|---|---|---|---|---|
| **[5 · Storage & Networking](module-03-data-networking-compose/chapter-05-storage-networking/README.md)** | **[05-01](module-03-data-networking-compose/chapter-05-storage-networking/lab-05-01-volumes-postgres-backup.md)** Volumes — PostgreSQL That Survives | L09 | A developer's database lost every order after `docker rm` | Writable layer vs volumes vs bind mounts vs tmpfs, orphaned volumes, Postgres on a named volume, UID permissions, `pg_dump` and volume-tar backups and restores | Point-in-time thinking; where volumes live on a server | WSL | ✅ |
| | **[05-02](module-03-data-networking-compose/chapter-05-storage-networking/lab-05-02-container-networking.md)** Container Networking — Wire Up the Stack | L10 | The storefront cannot reach the API; the DB must not be reachable from outside | User-defined bridges and DNS, aliases, tiered networks with an `--internal` data network, `127.0.0.1` publishing, Nginx reverse proxy, netshoot (`dig`, `nc`, `curl`, `ss`) | How Docker programs the firewall; network design question | WSL | ✅ |
| **[6 · Docker Compose](module-03-data-networking-compose/chapter-06-docker-compose/README.md)** | **[06-01](module-03-data-networking-compose/chapter-06-docker-compose/lab-06-01-compose-full-stack.md)** Compose — the Whole Orbit Bazaar Stack | L11 | New joiners need one command to run all six services | `compose.yaml` with networks, volume and secrets, `config`, `depends_on` conditions, health checks, redeploy one service, projects, `down` vs `down -v` | A migration job with `service_completed_successfully` | WSL | ✅ |
| | **[06-02](module-03-data-networking-compose/chapter-06-docker-compose/lab-06-02-compose-environments.md)** Compose for Real Environments | L12 | The same stack must run in dev (live reload) and prod (limits, no source mounts) | Base + dev override + prod file, required variables, `x-` anchors and `!override`, `compose watch`, profiles, scaling, release and rollback by `TAG` | Pin production by digest; file layout for a team of 20 | WSL | ✅ |

### Module 4 · Security & Production

| Chapter | Lab | Lecture | Real use case (🎫) | Hands-on topics | 🏛️ Architect Extension | Env | Status |
|---|---|---|---|---|---|---|---|
| **[7 · Runtime Security & Registries](module-04-security-production/chapter-07-runtime-security-registries/README.md)** | **[07-01](module-04-security-production/chapter-07-runtime-security-registries/lab-07-01-runtime-security-least-privilege.md)** Runtime Security — Least-Privilege Containers | L13 | Pen-test report: "root in a container can do anything" | Capabilities and `cap_drop`, seccomp, `--privileged` and `docker.sock` = host root, `no-new-privileges`, unprivileged Nginx, Compose security overlay, audit script, CIS benchmark (docker-bench-security) | User-namespace remapping; rootless Docker | WSL | ✅ |
| | **[07-02](module-04-security-production/chapter-07-runtime-security-registries/lab-07-02-registries-ecr-signing.md)** Registries — Private Registry, AWS ECR & Signing | L14 | Images must leave the open registry, and only signed images may run in prod | `registry:3` with TLS and auth, ECR with scan on push, immutable tags, lifecycle policies, Cosign sign/verify, promotion by digest | ECR pull-through cache; key management and keyless signing | WSL + AWS | ✅ |
| **[8 · Production Operations](module-04-security-production/chapter-08-production-operations/README.md)** | **[08-01](module-04-security-production/chapter-08-production-operations/lab-08-01-production-host-ec2.md)** A Production Docker Host on AWS EC2 | L15 | Orbit Bazaar's first production server, four weeks before the sale | Least-privilege instance profile, no inbound ports, IMDSv2 hop limit 1, Docker via user data and `daemon.json`, ECR credential helper, Session Manager and port forwarding, Parameter Store secrets, signed release bundles deployed by digest, reboot, update, rollback | Private subnets + ALB + VPC endpoints; immutable AMIs; pinning third-party images | AWS | ✅ |
| | **[08-02](module-04-security-production/chapter-08-production-operations/lab-08-02-observability-troubleshooting.md)** Observability & Troubleshooting — Game Day | L16 | The sale starts next week and nobody has practised an incident | First-five-minutes toolbox, `ob-status.sh`, cAdvisor + node-exporter + Prometheus + Grafana, six alert rules, game day (CPU, memory leak, dependency down, log flood), clean-up rules, full teardown | `awslogs` to CloudWatch, Alertmanager routing, black-box checks | AWS | ✅ |

### Assignments — one per chapter

| Assignment | Chapter | What learners deliver | Status |
|---|---|---|---|
| **[01](module-01-docker-foundations/chapter-01-docker-engine-containers/assignment-01-production-container-runbook.md)** Production Container Runbook & On-Call Drill | 1 | Apache site run production-style + runbook; diagnose and fix 5 broken containers; incident report | ✅ |
| **[02](module-01-docker-foundations/chapter-02-images-dockerfiles/assignment-02-containerize-python-app.md)** Containerize a Python App & Build an Image Bill of Materials | 2 | Production Dockerfile for the `seller-payouts` Flask app; a bill of materials for three public images | ✅ |
| **[03](module-02-production-images/chapter-03-image-optimization/assignment-03-image-diet-hardening.md)** Image Diet & Hardening | 3 | `seller-dashboard` (TypeScript) on a measured diet; three Dockerfiles hardened until hadolint and the policy pass | ✅ |
| **[04](module-02-production-images/chapter-04-image-security-secrets/assignment-04-cve-triage-secret-cleanup.md)** CVE Triage & Secret Clean-up | 4 | `orders-reporting` from blocked to gate-passing with triage and SBOMs; secrets removed from three images | ✅ |
| **[05](module-03-data-networking-compose/chapter-05-storage-networking/assignment-05-three-tier-network.md)** Three-Tier Network with a Timed Restore | 5 | Payouts platform network from a brief, isolation auto-checked; 15-minute restore drill | ✅ |
| **[06](module-03-data-networking-compose/chapter-06-docker-compose/assignment-06-dev-prod-compose.md)** Dev and Prod Compose for the Seller Portal | 6 | Dev and prod Compose from a brief, plus a README someone else can operate from | ✅ |
| **[07](module-04-security-production/chapter-07-runtime-security-registries/assignment-07-secure-supply-chain.md)** A Secure Supply Chain | 7 | Minimum capabilities for the data tier; `release.sh` (policy → scan → push → sign → digests) and `deploy-check.sh` | ✅ |
| **[08](module-04-security-production/chapter-08-production-operations/assignment-08-game-day-incident-report.md)** Rebuild the Host, Survive a Mystery Game Day | 8 | Host rebuilt from three scripts in under 20 minutes; four mystery faults diagnosed; incident report and runbook | ✅ |

### Capstone — L17 build day · L18 demo day

Teams of 2–3 take ***Pulse Clinics*** (a fictional appointment-booking system: web, API, worker,
database, cache) to production on EC2. The capstone README contains the full source code, a self-check script
and the rubric. See [capstone/README.md](capstone/README.md). ✅

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📊 Assessment

| What | Weight | How it is checked |
|---|---|---|
| Lab completion (16) | 20% | `verify.sh` result saved in each lab folder (pass = 70% of the ⭐ core points; 🚀 stretch checks are extra) |
| Assignments (8) | 40% | 60 points auto-checked by the assignment's `verify.sh`, 40 points by the trainer's rubric (incident reports, runbooks, design notes) |
| Capstone | 40% | Capstone rubric |
| Quizzes (16) | formative | 10 questions per lab, 15 minutes, pass 7/10 — used to spot who needs help, not graded into the final mark |

**Auto-checkable** means every lab and assignment includes a `verify.sh` (inside the md file) that
inspects the learner's real containers, images, files and AWS resources and prints ✅/❌ per check with
a score. Learners run it as often as they like and submit the saved result.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Study materials

Every chapter folder also has, for each lab, **lecture notes** (`notes-NN-NN-*.md`: the idea in one
line, key concepts, diagram, essential commands, common mistakes, production practice, five interview
questions with model answers, official docs) and a **quiz** (`quiz-NN-NN-*.md`: 10 questions at
Recall / Apply / Analyse level), plus one **cheat sheet** per chapter (`cheatsheet-NN-*.md`: commands,
rules and a symptom → check → cause table). The chapter README links them under 📚 Study Materials.
Quiz answers, assignment sample answers and the capstone reference solution are in `answer-keys/`,
which is for trainers only.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📄 Lab file format

1. Metadata table — Module · Chapter · Lecture · Duration · Cost · Tools
2. 🌍 Overview — the problem, analogy table, a diagram from `images/`, 🤔 Quick checks, Naming, Your Scenario
3. 🎯 Learning Objectives · 🧰 Prerequisites — with a 🏁 **Start here** block when the lab builds on earlier work, so every lab can be done on its own
4. 🏗️ Lab Architecture — a text tree of everything the lab builds
5. 🚀 Lab Steps — Step 0 variables, then Parts A–D, each opening with a 🎫 ticket; every step is tagged ⭐ Core (everyone, in class) or 🚀 Stretch (fast finishers or homework) and has commands, 🔍 *What the commands do* and a ✅ *Checkpoint* table
6. 🧪 Break it & Fix it — the break script in a **👉 Click to view** block
7. 🔎 Final Verification — `verify.sh` in a **👉 Click to view** block · 📸 Evidence to Save
8. 🏛️ Architect Extension (optional) · 🛠️ Troubleshooting · 🧹 Cleanup
9. 🧠 Key Takeaways · 🏢 Production Best Practices · 🔮 What We Skipped · 📚 Official Documentation
