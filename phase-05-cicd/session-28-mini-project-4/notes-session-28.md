# Session Notes — Session 28: Mini Project 4 · Phase 5 Wrap-up

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 5 · CI/CD Pipelines | 28 of 28 (6 of 6 in Phase 5) | 🏗️ [0510 Mini Project 4](0510-mini-project-4-deliver-to-ec2.md) · [Assignment](assignment-phase-5-pipeline-design.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

A complete delivery pipeline reuses the CI gates, deploys the exact image they approved by its tag, waits for a human in a protected
environment, connects with a dedicated key to a server whose identity is pinned, and health-checks every release so a bad one rolls
back by itself.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (3 hours)

| Time | What |
|---|---|
| 0:00–0:10 | The whole line on one slide: PR → gates → `main` → image → approval → EC2 → health → rollback |
| 0:10–2:20 | Mini Project [0510](0510-mini-project-4-deliver-to-ec2.md), built live: server, host key, secrets, deliver workflow, approve, the configuration-drift Fix-it, report |
| 2:20–2:45 | Phase 5 recap (below) and the [assignment](assignment-phase-5-pipeline-design.md) briefing |
| 2:45–3:00 | **Cleanup together**: production **and** Jenkins servers terminated; the [quiz](quiz-session-28.md) is homework |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **`workflow_run`** | Start a workflow when another finishes | Check `conclusion == 'success'` and the triggering event |
| **Deploy by tag** | `sha-<commit>` from the gated build | Never `latest`; any old tag can be redeployed |
| **Environment-scoped key** | `EC2_SSH_KEY` only for `environment: production` jobs | After approval and branch policy |
| **Pinned host key** | `known_hosts` from the EC2 console output | `StrictHostKeyChecking yes` |
| **Health-checked deploy** | Poll `/health` for the **new** version | Time-boxed (about a minute) |
| **Automatic rollback** | Restart the previous tag and fail the job | Red pipeline, site still up |
| **Concurrency for deploys** | One at a time, never cancelled midway | `cancel-in-progress: false` |
| **Configuration drift** | CI and production configured differently | One source of configuration |

![Mini Project 4](images/0510-mini-project-4.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔁 Phase 5 in One Table

| Session | You can now… |
|---|---|
| 23 · Jenkins | Run Jenkins privately on EC2, write Jenkinsfiles, use credentials, agents, roles, and harden the controller |
| 24 · DevSecOps with Jenkins | Gate builds on secrets, code quality, dependencies, Dockerfile and image scans; build hardened images with an SBOM |
| 25 · GitHub Actions | Write workflows with matrices, artifacts and required checks; use secrets, environments, approvals and releases |
| 26 · DevSecOps with Actions | Run the same gates in Actions, report SARIF, test on kind, publish to GHCR only after every gate |
| 27 · AI Insight | Use AI to draft pipelines, and catch what it gets wrong |
| 28 · Mini Project 4 | Deliver to EC2 with approval, pinned trust, health checks and rollback |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `aws ec2 get-console-output --instance-id <id> --latest --output text` | Read the server's first-boot output (host keys) |
| `ssh-keyscan -t ed25519 <ip>` | What the network says the host key is (compare!) |
| `gh secret set EC2_SSH_KEY --env production < key` | Environment secret straight from a file |
| `gh variable set EC2_KNOWN_HOSTS --env production < known_hosts.prod` | Pinned host key as a variable |
| `gh workflow run deliver.yml -f tag=sha-<commit>` | Deploy (or roll back to) a specific version |
| `docker compose pull && docker compose up -d` | Start a release on the server |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Rebuilding the image in the deploy workflow | You deploy something that skipped the gates | Deploy the gated `sha-` tag |
| `StrictHostKeyChecking=no` "just for CI" | Anyone in the middle gets your deploy | Pinned `known_hosts` |
| The deploy key as a repository secret | Every job (and PR) could use it | Environment secret |
| Health check on "port answers" only | An old container answering hides a failed deploy | Check the **version** |
| Forgetting production config when adding a setting | Works in CI, crashes in production | One configuration source; safe defaults |
| Leaving servers running after the phase | Credits drain | Terminate both servers in the Cleanup |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- OIDC + SSM Run Command (or CodeDeploy) replaces SSH: no open port, no key.
- Several instances behind a load balancer, deployed rolling or blue/green; rollback by shifting traffic.
- Deployments are observed: error rate and latency decide automatic rollback (Phase 8).
- Every production deployment is traceable: commit, image digest, approver, time.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: A Post-Incident Summary

After the OB-5105 rollback, ask an AI to draft the incident summary from **your** `incident.md` and the `deliver` log lines you
grepped (no secrets in them):

```text
Write a five-line incident summary (impact, timeline, root cause, fix, prevention) from these notes and log lines.
```

**Prove it:** every time and fact must come from your notes. Typical AI errors: inventing durations ("15 minutes of downtime") and
blaming people instead of the process.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Walk me through a CI/CD pipeline you built, from commit to production.
2. How do you deploy to a VM from GitHub Actions securely?
3. How does your pipeline roll back a bad release? How long does it take?
4. How do you make sure the image you deploy is the one that passed the scans?
5. What's continuous delivery vs continuous deployment? Which did you build?
6. Something works in CI but fails in production. How do you investigate?
7. How would you remove SSH from this design entirely?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [`workflow_run` event](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_run) · [OIDC in AWS for GitHub Actions](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
- [Docker Compose reference](https://docs.docker.com/reference/compose-file/) · [EC2 instance console output](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/troubleshoot-unreachable-instance.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next phase:** Phase 6 — **Containers and Orchestration**: Docker in depth, then Kubernetes. The image you built and scanned
today is where it starts.
