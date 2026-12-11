# 🤖 AI in This Course: Draft With AI, Prove With Docker

> Applies to every session. Read it once before Session 1; the 🤖 **AI Insight** in each session's notes
> builds on it.

AI assistants (ChatGPT, Claude, Gemini, GitHub Copilot, …) write Dockerfiles, Compose files and scripts in
seconds. Employers expect you to use them. They also expect you to **catch their mistakes**, because AI
output looks confident whether it's right or not. In this course the rule is simple:

> **AI may write the first draft. Docker decides whether it's right.**

Every lab already gives you the tools to decide: checkpoints, `docker inspect`, `docker build --check`,
`docker compose config`, Trivy and `verify.sh`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✅ Allowed and ❌ Not Allowed

| ✅ Allowed | ❌ Not allowed |
|---|---|
| Asking AI to explain a command, an error or a concept | Using AI during **quizzes** |
| AI drafts of Dockerfiles, Compose files and scripts, **after you've done the lab once yourself** | Submitting AI output you haven't run and checked |
| AI help with `RUNBOOK.md` and `incident.md` wording | Letting AI write the **Cause** in `incident.md` without your own evidence |
| Using the local model from Session 17 for anything | Pasting **secrets or private data** into any online AI tool (see below) |

Every submission that used AI includes an **AI usage note** (template at the end).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔐 Never Paste These Into an Online AI Tool

| Never paste | Why | Paste instead |
|---|---|---|
| `.env` files, `secrets/*.txt`, tokens (`dckr_pat_…`, `AKIA…`) | The text leaves your machine and may be stored | `PAYMENTS_KEY=<redacted>` |
| Full `docker inspect` output | It contains **every environment variable**, often passwords | Only the field you need: `docker inspect <c> --format '{{json .State}}'` |
| `docker compose config` output of a real project | It expands every variable, including secrets from `.env` | The `compose.yaml` itself |
| Database dumps, customer data, logs with emails or IPs | Personal data | A few redacted lines |
| `~/.docker/config.json`, `~/.aws/credentials` | Your identity | Nothing. Never needed |

A local model (Session 17) runs on your laptop, and nothing leaves it. It's the safe choice for sensitive text.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 The "Prove It" Checklist

| AI gave you… | Prove it with |
|---|---|
| An explanation of an error or a flag | `docker <command> --help`, the official docs link in the lab, and reproducing it |
| A Dockerfile | `docker build --check .`, then the session's checklist: pinned base, layer order, non-root, health check, exec-form `CMD`, no secrets |
| A `compose.yaml` | `docker compose config --quiet`, then: only the entry point publishes, data network `internal`, secrets as files, health-checked `depends_on`, limits, log rotation |
| A shell script | `bash -n script.sh`, run it in a lab folder, check the result |
| A backup procedure | A **restore test** into a fresh database |
| "This CVE isn't exploitable" | Trivy's fixed version and the advisory itself. No evidence = not accepted |
| An image tag or version | `docker buildx imagetools inspect <image:tag>`: does it exist, and is it current? |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes AI Assistants Commonly Make With Docker

| Mistake | Example | Where you learn to catch it |
|---|---|---|
| Outdated or end-of-life versions | `FROM node:18`, `ubuntu:20.04`, `mysql:5.7` | Sessions 3–4, 8 |
| `latest` or no tag | `FROM python`, `image: redis` | Session 3 |
| Runs as root | No `USER` line | Session 4 |
| Cache-unfriendly order | `COPY . .` before `npm ci` | Session 4 |
| Secrets in `ENV`, `ARG` or `environment:` | `ENV DB_PASSWORD=secret` | Sessions 4, 7, 12 |
| Shell-form `CMD`, or start scripts without `exec` | `CMD npm start` | Session 4 |
| Everything published | `ports: ["5432:5432"]` on the database | Session 6 |
| `--privileged` to "fix" a permission error | `privileged: true` | Session 13 |
| Invented flags or options | `docker run --memory-limit` | Every session |
| Confident wrong root causes | "It's a network issue" without evidence | Every Fix-it |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📝 AI Usage Note (add to any submission that used AI)

```text
AI tool:        <name, or "local model ai/smollm2">
Used for:       <e.g. first draft of compose.yaml; explaining exit code 137>
I changed:      <what was wrong in the AI output and how you fixed it>
I verified by:  <commands you ran: docker compose config, verify.sh, restore test, …>
```

No note is needed if you didn't use AI.
