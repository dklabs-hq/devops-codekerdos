# Quiz — Lab 07-01: Runtime Security — Least Privilege for Containers

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What does `--privileged` give a container?

- **A.** Only network admin rights
- **B.** A faster CPU
- **C.** Read-only access
- **D.** All capabilities, host devices, and no seccomp/AppArmor confinement

### Q2 · Analyse

A monitoring container has `/var/run/docker.sock` mounted. If an attacker controls it, they can:

- **A.** Start a privileged container that mounts the host filesystem — effectively host root
- **B.** Only read metrics
- **C.** Nothing, the socket is read-only
- **D.** Only stop containers

### Q3 · Apply

A service needs to bind port 80 as non-root with all other capabilities dropped:

- **A.** `--privileged`
- **B.** `--cap-drop ALL --cap-add NET_BIND_SERVICE` (or listen on 8080 and map it)
- **C.** `--user root`
- **D.** `--network host`

### Q4 · Recall

Which option stops a setuid binary from raising privileges?

- **A.** `--read-only`
- **B.** `--pids-limit`
- **C.** `--init`
- **D.** `--security-opt no-new-privileges:true`

### Q5 · Apply

With `--read-only`, the app fails writing to `/tmp`. The right fix:

- **A.** Add `--tmpfs /tmp`
- **B.** Remove `--read-only`
- **C.** Run as root
- **D.** Use `--privileged`

### Q6 · Recall

What protects the host when a container fork-bombs?

- **A.** `--cap-drop ALL`
- **B.** `--read-only`
- **C.** `--pids-limit`
- **D.** Healthchecks

### Q7 · Analyse

Why did the lab switch the storefront to nginx-unprivileged on port 8080?

- **A.** It is faster
- **B.** Port 80 is deprecated
- **C.** So nginx runs as a non-root user, which cannot bind ports below 1024 without a capability
- **D.** For TLS

### Q8 · Apply

Audit all running containers for privileged mode quickly:

- **A.** `docker ps -q | xargs docker inspect --format '{{.Name}} {{.HostConfig.Privileged}}'`
- **B.** `docker ps`
- **C.** `docker stats`
- **D.** `docker events`

### Q9 · Recall

What is the CIS Docker Benchmark?

- **A.** A speed test
- **B.** A Docker certification exam
- **C.** A CVE database
- **D.** An industry security configuration checklist for Docker hosts and containers

### Q10 · Analyse

Why apply hardening through a shared Compose overlay instead of per-service edits?

- **A.** YAML is shorter
- **B.** Secure defaults apply consistently to every service and are reviewed in one place
- **C.** Compose requires it
- **D.** It disables healthchecks

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ Your Answers

| Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 | Q9 | Q10 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

Submit this table to your trainer. Revise with the [session notes](notes-07-01-runtime-security-least-privilege.md) first if you are unsure.
