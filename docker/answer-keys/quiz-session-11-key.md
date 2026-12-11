# Quiz Answer Key — Session 11: Image Scanning & SBOM — Scan, Triage, Fix

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `ADBDABDACC`

| Q | Answer | Level | Why it is right — and why the others are wrong |
|---|---|---|---|
| 1 | **A** | Recall | It removes findings with no available fix so you focus on what you can act on. |
| 2 | **D** | Apply | OS findings come from the base; one base update fixes many. |
| 3 | **B** | Recall | Accepted risk must be visible, owned and time-limited. |
| 4 | **D** | Analyse | Least privilege for tools: an archive needs no daemon access. |
| 5 | **A** | Recall | SPDX and CycloneDX are the two industry-standard SBOM formats. |
| 6 | **B** | Apply | SBOMs are the inventory; scanning them needs no images or rebuilds. |
| 7 | **D** | Recall | CI systems stop a job on a non-zero exit code. |
| 8 | **A** | Analyse | Expiries turn "ignore" into "accept until". |
| 9 | **C** | Apply | `trivy config` scans IaC/Dockerfiles for misconfigurations. |
| 10 | **C** | Analyse | Reachability and exposure lower urgency but do not remove the duty to fix when possible. |

**If many learners miss the same question:** re-teach that point at the start of the next session with a 2-minute live demo, not by reading the answer.
