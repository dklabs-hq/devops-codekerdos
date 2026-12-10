# Quiz — Lab 04-01: Image Scanning & SBOM — Scan, Triage, Fix

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What does `--ignore-unfixed` do in Trivy?

- **A.** Hides findings that have no patched version yet
- **B.** Ignores CRITICAL findings
- **C.** Skips OS packages
- **D.** Deletes old scans

### Q2 · Apply

Most HIGH findings are in Alpine packages of an old base image. The most efficient fix is:

- **A.** Add each CVE to `.trivyignore`
- **B.** Upgrade pip packages
- **C.** Remove the HEALTHCHECK
- **D.** Update the base image to a current, supported version

### Q3 · Recall

Which is a valid triage decision for a finding you cannot fix today?

- **A.** Ignore it silently
- **B.** ACCEPT with an owner and an expiry date
- **C.** Delete the image
- **D.** Lower its severity

### Q4 · Analyse

Why does the lab scan `docker save` archives instead of mounting the Docker socket into Trivy?

- **A.** Archives scan faster
- **B.** Trivy cannot read images otherwise
- **C.** It produces SBOMs
- **D.** The socket would give the scanner container root-level control of the host

### Q5 · Recall

Which two SBOM formats did the lab produce?

- **A.** SPDX (Syft) and CycloneDX (Trivy)
- **B.** JSON and YAML
- **C.** SARIF and HTML
- **D.** CSV and XML

### Q6 · Apply

A new CVE is announced in a library. How do you check every release quickly?

- **A.** Rebuild every image
- **B.** Search the stored SBOMs (or rescan them with `trivy sbom`)
- **C.** Ask each team
- **D.** Wait for the next build

### Q7 · Recall

How does a scan gate stop a pipeline?

- **A.** It deletes the image
- **B.** It sends an email
- **C.** It pauses Docker
- **D.** It exits with a non-zero code

### Q8 · Analyse

Every `.trivyignore` entry must carry `exp:YYYY-MM-DD`. Why?

- **A.** So accepted risks are re-checked instead of being ignored forever
- **B.** Trivy requires it to run
- **C.** To sort the file
- **D.** For SBOMs

### Q9 · Apply

Which command scans the Dockerfile itself for problems such as running as root?

- **A.** `trivy image`
- **B.** `trivy sbom`
- **C.** `trivy config Dockerfile`
- **D.** `syft Dockerfile`

### Q10 · Analyse

A HIGH CVE is in a library function your service never calls and the service is internal-only. A reasonable decision:

- **A.** Block all releases until fixed
- **B.** Ignore it permanently
- **C.** Upgrade if a fix exists (cheap), otherwise ACCEPT with owner, expiry and the reachability note
- **D.** Change severity to LOW in the report

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ Your Answers

| Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 | Q9 | Q10 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

Submit this table to your trainer. Revise with the [session notes](notes-04-01-image-scanning-sbom.md) first if you are unsure.
