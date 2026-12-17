# Cheat Sheet — Sessions 11–12: Image Security & Secrets

> One page for revision and on-the-job reference. Covers Lab 0024, Lab 0025 and Assignment Level 3B.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Scanning (Trivy, no Docker socket)

| Command / setting | Use it to |
|---|---|
| `TRIVY="docker run --rm -v trivy-cache:/root/.cache/ -v $PWD:/work -w /work aquasec/trivy:<ver>"` | pinned scanner with a cache |
| `docker save -o img.tar img` | archive to scan |
| `$TRIVY image --input img.tar --severity HIGH,CRITICAL --ignore-unfixed` | what matters and is fixable |
| `$TRIVY image --input img.tar --format json -o scan.json` | machine-readable result |
| `$TRIVY config Dockerfile` | misconfigurations |
| `$TRIVY image --scanners secret --input img.tar` | secrets in layers |
| `CVE-YYYY-NNNNN exp:YYYY-MM-DD  (in .trivyignore)` | accepted risk with expiry |

## SBOM and gate

| Command / setting | Use it to |
|---|---|
| `$SYFT img.tar -o spdx-json=sbom.spdx.json` | SPDX SBOM |
| `$TRIVY image --input img.tar --format cyclonedx -o sbom.cdx.json` | CycloneDX SBOM |
| `$TRIVY sbom sbom.cdx.json` | rescan later |
| `./scan-gate.sh img \|\| exit 1` | block the release |

## Secrets

| Command / setting | Use it to |
|---|---|
| `docker history --no-trunc img` | leaks in build steps |
| `docker image inspect --format '{{json .Config.Env}}' img` | leaks in ENV |
| `-e X_FILE=/run/secrets/x -v $PWD/secrets/x:/run/secrets/x:ro` | runtime secret as a file |
| `chmod 700 secrets && chmod 600 secrets/*` | host permissions |
| `docker build --secret id=t,env=TOKEN …` | build secret in |
| `RUN --mount=type=secret,id=t cat /run/secrets/t` | use it in one step |
| `RUN --mount=type=ssh … + docker build --ssh default` | SSH access during build |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✅ Rules of Thumb

- Fixable + reachable + exposed first; everything accepted has an owner and an expiry.
- Every release gets an SBOM.
- No secret in ENV, ARG, COPY or `-e`; files or secret mounts only.
- Exposure → rotate first, rebuild second.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧯 Quick Diagnosis

| You see | Look at | Usually means |
|---|---|---|
| Hundreds of OS CVEs | Base image age | Outdated or EOL base |
| Library CVEs remain after base update | `pip`/`npm` versions | Dependency needs a bump |
| Secret found in history | `ARG`/`RUN` lines | Build arg used for a secret |
| Secret found in layer | `COPY` then `rm` | Deleted in a later layer only |
| App cannot read its secret file | File owner and mode vs container user | File mode 600 owned by another UID |
