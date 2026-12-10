# Chapter 08 — Production Operations

| Module | Lectures | Labs | Assignment | Classroom time | Take-home |
|---|---|---|---|---|---|
| 4 · Security & Production | L15 · L16 | 2 | Assignment 08 | 4 hours | 2–3 hours |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 What this chapter is about

Everything comes together on a real server: a hardened EC2 Docker host that pulls from ECR with no keys on disk, survives reboots, rolls back by digest — and is observable when things go wrong on a Saturday.

> Your laptop was the **test kitchen**; this is the **restaurant**. Customers are waiting, the inspector can visit any day, and when the fridge fails you need alarms, not guesses.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗺️ Learning Path

| # | File | Lecture | Time | What you do | Status |
|---|---|---|---|---|---|
| 1 | [lab-08-01-production-host-ec2.md](lab-08-01-production-host-ec2.md) | L15 | 120 min | IAM instance profile, no-inbound security group, IMDSv2, Docker via user data and `daemon.json`, Session Manager, signed release bundles deployed by digest, reboot, update and rollback | ✅ |
| 2 | [lab-08-02-observability-troubleshooting.md](lab-08-02-observability-troubleshooting.md) | L16 | 120 min | The first-five-minutes toolbox and `ob-status.sh`, cAdvisor + node-exporter + Prometheus + Grafana with six alerts, a four-fault game day, clean-up rules, full teardown | ✅ |
| 3 | [assignment-08-game-day-incident-report.md](assignment-08-game-day-incident-report.md) | Take-home | 2–3 hrs | Rebuild the host from three scripts in under 20 minutes; diagnose four mystery faults and write the incident report and runbook | ✅ |

━━━━━━━━━━━━━━━━━━━━━━━━━━

<!-- study:start -->
## 📚 Study Materials

| Lab | Lecture notes — read before or after class | Quiz — 10 questions · 15 min · pass 7/10 |
|---|---|---|
| Lab 08-01 | [notes-08-01-production-host-ec2.md](notes-08-01-production-host-ec2.md) | [quiz-08-01-production-host-ec2.md](quiz-08-01-production-host-ec2.md) |
| Lab 08-02 | [notes-08-02-observability-troubleshooting.md](notes-08-02-observability-troubleshooting.md) | [quiz-08-02-observability-troubleshooting.md](quiz-08-02-observability-troubleshooting.md) |

**Cheat sheet for the whole chapter:** [cheatsheet-08-production-operations.md](cheatsheet-08-production-operations.md) — keep it open during labs and the assignment.

> Answers to the quizzes are kept with the trainer, not in this folder.
<!-- study:end -->

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

- Docker Engine from [Lab 01-01](../../module-01-docker-foundations/chapter-01-docker-engine-containers/lab-01-01-docker-engine-first-containers.md), working without `sudo`
- **No earlier lab is needed:** each lab works in its own folder (`~/labs/lab-NN-NN`); labs and assignments that build on earlier work open with a 🏁 **Start here** block that recreates that work. Run it even if you did the previous lab
- AWS CLI v2 with EC2, IAM, S3, SSM and ECR access. Assignment 08 builds on this chapter's two labs

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 After This Chapter You Can

- Build and harden a production Docker host from scripts
- Deploy, update and roll back a stack by digest
- Observe, troubleshoot and clean up a production host

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🖼️ Diagrams in This Chapter

| File | Shows |
|---|---|
| [images/lab-08-01-production-host.svg](images/lab-08-01-production-host.svg) | A production Docker host — the laptop builds, signs and uploads a release bundle to S3 and stores the database password in Parameter Store; an EC2 … |
| [images/lab-08-02-observability.svg](images/lab-08-02-observability.svg) | Observability on the production host — the Orbit Bazaar containers and the host are measured by cAdvisor and node-exporter; Prometheus scrapes … |

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Previous:** [Chapter 07 — Runtime Security & Registries](../chapter-07-runtime-security-registries/README.md) · **Next:** [Capstone — Pulse Clinics Goes to Production](../../capstone/README.md)
