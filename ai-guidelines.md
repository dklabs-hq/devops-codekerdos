# 🤖 AI in This Bootcamp: Draft With AI, Prove With Real Commands

> Applies to every phase and session. Read it once before Session 4 (the first AI session); the 🤖 **AI
> Insight** in each session's notes builds on it. Phase-specific checks are at the end.

AI assistants (Claude, ChatGPT, Gemini, GitHub Copilot, …) explain errors, write commands and scripts, and
summarise logs in seconds. Employers expect you to use them. They also expect you to **catch their
mistakes**, because AI output looks just as confident when it's wrong. In this bootcamp the rule is simple:

> **AI may write the first draft. Real commands decide whether it's right.**

Every lab gives you the tools to decide: checkpoints, `--help` and `man`, `bash -n` / `bash -x`, test data,
`verify.sh`, and in later phases tools such as `docker build --check`, `docker compose config` and Trivy.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✅ Allowed and ❌ Not Allowed

| ✅ Allowed | ❌ Not allowed |
|---|---|
| Asking AI to explain a command, an error message or a concept | Using AI during **quizzes** (on your own, without AI) |
| AI drafts of commands and scripts, **after you've done the lab once yourself** | Submitting AI output you haven't run and checked |
| AI feedback on the English of your write-ups | Submitting AI-written text as your own (assignments are returned for a rewrite) |
| AI help wording an `incident.md` | Letting AI write the **Cause** without your own evidence |
| Using a local model (Docker phase, Session 17) for anything | Pasting **secrets or private data** into any online AI tool (below) |

Every submission that used AI includes an **AI usage note** (template at the end).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔐 Never Paste These Into an Online AI Tool

| Never paste | Why | Paste instead |
|---|---|---|
| Passwords, API keys, tokens, `.env` files, config files with credentials | The text leaves your machine and may be stored | `DB_PASSWORD=<redacted>` |
| AWS access keys, `~/.aws/credentials`, SSH private keys (`~/.ssh/id_*`) | Your identity; a leaked key is used within minutes | Nothing. Never needed |
| Raw logs with emails, IPs, names or order details | Personal data | A few cleaned lines (lab 0105 shows how) |
| `/etc/shadow`, database dumps, customer data | Private data | A description of the format |
| Full `docker inspect` output | It contains **every environment variable**, often passwords | Only the field you need: `docker inspect <c> --format '{{json .State}}'` |
| `docker compose config` output of a real project | It expands every variable, including secrets from `.env` | The `compose.yaml` itself |
| `~/.docker/config.json`, Docker Hub tokens (`dckr_pat_…`) | Your identity | Nothing. Never needed |

A local model (Docker phase, Session 17) runs on your laptop, and nothing leaves it: the safe choice for
sensitive text.

**If you pasted a secret by mistake:** deleting the message does **not** un-leak it. **Rotate** it straight
away (for an AWS key: deactivate it in IAM and create a new one), then tell the trainer.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 The "Prove It" Checklist

| AI gave you… | Prove it with |
|---|---|
| An explanation of a command or option | `<cmd> --help`, `man <cmd>`, the official docs link in the lab, and running it |
| A count or a summary of a log | `grep -c`, `awk`, `sort \| uniq -c`: your own numbers |
| A shell script | `bash -n script.sh`, then run it on **test data** in a lab folder and check the **exit code** |
| A permission "fix" | Ask "who can now do what?" (`ls -l`, `id`). Smallest change wins; `777` never |
| A networking diagnosis | The troubleshooting ladder (lab 0206): name → reach → port → process → HTTP → logs |
| A cron line | [crontab.guru](https://crontab.guru/), and a `* * * * *` test run with a log |
| A Dockerfile | `docker build --check .`, then the session's checklist: pinned base, layer order, non-root, health check, exec-form `CMD`, no secrets |
| A `compose.yaml` | `docker compose config --quiet`, then: only the entry point publishes, data network `internal`, secrets as files, health-checked `depends_on`, limits, log rotation |
| A backup procedure | A **restore test** into a fresh database |
| "This CVE isn't exploitable" | Trivy's fixed version and the advisory itself. No evidence = not accepted |
| An image tag or version | `docker buildx imagetools inspect <image:tag>`: does it exist, and is it current? |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes AI Assistants Commonly Make

### Phases 1–2: DevOps foundations, Linux and shell scripting

| Mistake | Example | Where you learn to catch it |
|---|---|---|
| Invented options | `grep --unique-count`, `git commit --auto-stage` | Labs 0105, 0103 notes |
| Miscounting | "5 orders" when 5 lines cover 4 orders | Lab 0105 |
| `chmod 777` or `sudo` to "fix" access | `sudo chmod -R 777 /var/www` | Labs 0105, 0202 |
| Running downloaded code blindly | `curl … \| sudo bash` | Lab 0105 |
| Destroying evidence | `rm -rf /var/log/*` to free space | Labs 0105, 0204 |
| `grep` for a number that appears in many fields | `grep -c 500 access.log` | Lab 0204 |
| `uniq -c` without `sort`, `sort -r` without `-n` | Wrong rankings | Lab 0204 |
| Unquoted variables, `for x in $(cat file)` | Breaks on spaces and empty values | Lab 0207 |
| No exit code on failure | Script prints FAIL but exits 0 | Labs 0207, 0209 |
| Decimal comparisons with `-gt` | `[ 73.4 -gt 50 ]` | Lab 0209 |
| Linux-only commands for a Mac (or the reverse) | `free`, `/proc`, `sed -i` without `''` | Every 🍎 note |

### Phase 6: Docker (sessions refer to the Docker track)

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
AI tool:     <name, or "local model">
Used for:    <e.g. explaining "unary operator expected"; first draft of a compose.yaml>
I changed:   <what was wrong in the AI output, and how you found and fixed it>
I proved it: <the commands you ran, and their results: verify.sh, docker compose config, a restore test, …>
```

No note is needed if you didn't use AI.
