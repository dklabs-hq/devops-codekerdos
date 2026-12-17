# Session Notes — Session 11: Image Scanning & SBOM — Scan, Triage, Fix

| Level | Session | Lab | Read time |
|---|---|---|---|
| 3 · Advanced | 11 · Image Scanning & SBOM | [Lab 0024](0024-image-scanning-sbom.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

A scanner gives you a list, not a decision: triage each finding by **fix availability, reachability and exposure** (fix · update base · accept with owner and expiry), keep an SBOM for every release, and let a gate block what is fixable and serious.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **CVE** | A public ID for a known vulnerability (CVE-YYYY-NNNNN) | Severity is a starting point, not the decision |
| **OS vs library findings** | Packages from apk/apt vs from pip/npm/maven | Base updates fix the first, dependency bumps the second |
| **Fixable** | A patched version exists | Filter with `--ignore-unfixed` to focus |
| **Triage decisions** | FIX (upgrade) · UPDATE BASE · ACCEPT (owner + expiry) | Accepted risk is written down, never silent |
| **`.trivyignore`** | List of accepted CVEs, each with `exp:YYYY-MM-DD` | Expiry forces a re-check |
| **Misconfig & secret scanning** | Trivy also checks Dockerfiles and finds keys/tokens | `--scanners misconfig,secret` |
| **SBOM** | Software Bill of Materials: every package and version in an image | SPDX (Syft) and CycloneDX (Trivy) formats |
| **Scan gate** | A script whose exit code fails the pipeline on fixable CRITICAL/HIGH | Automate the rule, do not rely on people |
| **Scanning without the Docker socket** | `docker save` → `trivy image --input image.tar` | The scanner never gets root on the host |

![Build → save → scan → triage → fix → SBOM → gate](images/lab-04-01-scan-pipeline.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker save -o img.tar img` | Export the image for scanning |
| `$TRIVY image --input img.tar --severity HIGH,CRITICAL` | Scan an archive (no Docker socket) |
| `$TRIVY image --input img.tar --ignore-unfixed --format json -o scan.json` | Only fixable findings, as JSON |
| `$TRIVY config Dockerfile` | Misconfiguration scan of the Dockerfile |
| `$TRIVY image --scanners secret --input img.tar` | Secret scan |
| `$SYFT img.tar -o spdx-json=sbom.spdx.json` | SPDX SBOM |
| `$TRIVY image --input img.tar --format cyclonedx -o sbom.cdx.json` | CycloneDX SBOM |
| `$TRIVY sbom sbom.cdx.json` | Re-scan an SBOM later without the image |
| `./scan-gate.sh img; echo $?` | Run the release gate |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes to Avoid

- Trying to reach "zero CVEs" — focus on fixable, reachable, exposed findings.
- Putting every HIGH into `.trivyignore` without owner or expiry.
- Mounting `/var/run/docker.sock` into the scanner — it becomes root on the host.
- Generating an SBOM once and never using it — store it with the release and re-scan it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Pin scanner versions and keep its database cache; scan in CI and on a schedule (registry rescan).
- Gate: fail on fixable CRITICAL/HIGH; exceptions need owner + expiry.
- Store SBOMs per release; when a new CVE lands, search SBOMs instead of rebuilding to find out.

━━━━━━━━━━━━━━━━━━━━━━━━━━


## 🤖 AI Insight (10 min)

**Goal:** use AI to *understand* CVEs, never to dismiss them.

**Try it:** pick one HIGH finding from today's Trivy report and ask: *"Explain CVE-XXXX-YYYY in package Z in
plain English. Does it affect a container that runs a web API?"*

**Prove it:**

```bash
trivy image --severity HIGH,CRITICAL --format table <your-image> | grep CVE-XXXX-YYYY
```

Check the **installed** and **fixed** versions, and open the advisory link Trivy prints.

**What to look for:** AI may describe a different CVE with a similar number, claim "not exploitable in
containers" without evidence, or suggest a fixed version that doesn't exist.

**Takeaway:** triage decisions (fix, new base, documented exception) need evidence. AI helps you read; it
doesn't decide.

> Follow the [AI guidelines](../../../../ai-guidelines.md): never paste secrets, `.env` files or full `docker inspect` output into an online AI tool.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Interview Questions

Answer out loud first, then open the model answer.

<details>
<summary><b>1. How do you triage 140 findings in an image?</b></summary>

Filter to fixable HIGH/CRITICAL, group by package, separate OS from library findings, check reachability and exposure, then decide fix/update base/accept with owner and expiry. Usually a base update and a few dependency bumps remove most of them.

</details>

<details>
<summary><b>2. What is an SBOM and why keep one?</b></summary>

A machine-readable list of every component and version in an artifact. When the next Log4Shell lands you can answer "are we affected?" in minutes by searching SBOMs.

</details>

<details>
<summary><b>3. Why scan an image archive instead of mounting the Docker socket?</b></summary>

The socket gives full control of the host; scanning a `docker save` tar needs no privileges.

</details>

<details>
<summary><b>4. What belongs in a scan gate?</b></summary>

A pinned scanner version, a clear threshold (e.g. fixable CRITICAL/HIGH), a reviewed ignore file with expiries, and a non-zero exit code to stop the pipeline.

</details>

<details>
<summary><b>5. A CRITICAL has no fix yet. What do you do?</b></summary>

Assess reachability and exposure, add compensating controls (network policy, WAF, config change), accept it with an owner and a short expiry, and watch for the fix.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Go Deeper

- [Trivy documentation](https://trivy.dev/latest/docs/)
- [Syft](https://github.com/anchore/syft)
- [CISA — SBOM](https://www.cisa.gov/sbom)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** take the [session quiz](quiz-session-11.md) · revise with the [Sessions 11–12 cheat sheet](cheatsheet-sessions-11-12.md)
