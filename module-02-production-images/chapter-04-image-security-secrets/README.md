# Chapter 04 — Image Security & Secrets

| Module | Lectures | Labs | Assignment | Classroom time | Take-home |
|---|---|---|---|---|---|
| 2 · Production Images | L07 · L08 | 2 | Assignment 04 | 4 hours | 2–3 hours |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 What this chapter is about

The security team's scanner blocks the release, and a password turns up in a public image's history. This chapter teaches scanning, triage, SBOMs, and how to keep secrets out of images for good.

> A scanner is a **food-safety inspection**: it lists every ingredient (SBOM) and flags the ones recalled (CVEs). A secret baked into an image is a house key taped under the doormat — anyone who looks finds it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗺️ Learning Path

| # | File | Lecture | Time | What you do | Status |
|---|---|---|---|---|---|
| 1 | [lab-04-01-image-scanning-sbom.md](lab-04-01-image-scanning-sbom.md) | L07 | 120 min | Trivy without the Docker socket, OS vs library findings, triage (fix · update base · accept with expiry), misconfig and secret scans, SBOMs with Syft and Trivy, a scan gate | ✅ |
| 2 | [lab-04-02-secrets-build-runtime.md](lab-04-02-secrets-build-runtime.md) | L08 | 120 min | Find leaked secrets in history, inspect and layers; why `-e` leaks; runtime secrets as `*_FILE`; rotate without rebuilding; BuildKit secret mounts | ✅ |
| 3 | [assignment-04-cve-triage-secret-cleanup.md](assignment-04-cve-triage-secret-cleanup.md) | Take-home | 2–3 hrs | Rescue the `orders-reporting` image from a blocked release with triage, SBOMs and a gate; remove secrets from three images and list what to rotate | ✅ |

━━━━━━━━━━━━━━━━━━━━━━━━━━

<!-- study:start -->
## 📚 Study Materials

| Lab | Lecture notes — read before or after class | Quiz — 10 questions · 15 min · pass 7/10 |
|---|---|---|
| Lab 04-01 | [notes-04-01-image-scanning-sbom.md](notes-04-01-image-scanning-sbom.md) | [quiz-04-01-image-scanning-sbom.md](quiz-04-01-image-scanning-sbom.md) |
| Lab 04-02 | [notes-04-02-secrets-build-runtime.md](notes-04-02-secrets-build-runtime.md) | [quiz-04-02-secrets-build-runtime.md](quiz-04-02-secrets-build-runtime.md) |

**Cheat sheet for the whole chapter:** [cheatsheet-04-image-security-secrets.md](cheatsheet-04-image-security-secrets.md) — keep it open during labs and the assignment.

> Answers to the quizzes are kept with the trainer, not in this folder.
<!-- study:end -->

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

- Docker Engine from [Lab 01-01](../../module-01-docker-foundations/chapter-01-docker-engine-containers/lab-01-01-docker-engine-first-containers.md), working without `sudo`
- **No earlier lab is needed:** each lab works in its own folder (`~/labs/lab-NN-NN`); labs and assignments that build on earlier work open with a 🏁 **Start here** block that recreates that work. Run it even if you did the previous lab

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 After This Chapter You Can

- Scan, triage and fix image vulnerabilities, and justify exceptions
- Produce SBOMs in SPDX and CycloneDX
- Pass secrets to builds and containers without leaving them in layers

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🖼️ Diagrams in This Chapter

| File | Shows |
|---|---|
| [images/lab-04-01-scan-pipeline.svg](images/lab-04-01-scan-pipeline.svg) | The scanning pipeline — build an image, export it, Trivy matches OS and library packages against vulnerability data, findings are triaged into … |
| [images/lab-04-02-secret-paths.svg](images/lab-04-02-secret-paths.svg) | Where secrets leak — Dockerfile ENV and ARG end up in the image config and history, COPY-then-delete leaves the file in a lower layer, docker run … |

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Previous:** [Chapter 03 — Image Optimization](../chapter-03-image-optimization/README.md) · **Next:** [Chapter 05 — Storage & Networking](../../module-03-data-networking-compose/chapter-05-storage-networking/README.md)
