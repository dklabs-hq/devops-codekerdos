# Session Notes — Session 27: AI Insight — Generating Pipelines Safely

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 5 · CI/CD Pipelines | 27 of 28 (5 of 6 in Phase 5) | [0509](0509-ai-pipelines.md) · [AI guidelines](../../ai-guidelines.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

AI writes a plausible Jenkinsfile or workflow in seconds, often with old versions, excessive permissions, disabled gates and
unsafe secret handling, so you guard the prompt (no secret values), check the output with tools (checker, linter), review what tools
can't see (order, missing gates, approvals), and never accept an AI "fix" that removes a security boundary.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (1.5 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Live: ask an AI for a deploy workflow and read it together |
| 0:10–1:15 | Lab [0509](0509-ai-pipelines.md): guard, AI workflow, AI Jenkinsfile, the review record, the sudoers Fix-it |
| 1:15–1:30 | Mini Project 4 preview: how `deploy-fixed.yml` becomes `deliver.yml`; the [quiz](quiz-session-27.md) is homework |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Context, not secrets** | The AI needs names (`EC2_SSH_KEY`), never values | Check prompts with `ai-safe.sh` |
| **Training-data drift** | AI repeats what was common when it learned | Old action versions, deprecated syntax |
| **Tool-checkable mistakes** | Versions, permissions, `\|\| true`, `--exit-code 0`, `StrictHostKeyChecking=no`, secrets in `run:`, syntax | `pipeline-check.py`, the Jenkins linter |
| **Human-only mistakes** | Wrong order (scan before build), missing gates, no approval, fork exposure | Your review checklist |
| **Groovy interpolation** | `sh "… ${TOKEN}"` pastes the secret into the command | Single quotes |
| **`pull_request_target`** | Runs with secrets for fork PRs | `pull_request` |
| **Symptom fixes** | "Add `NOPASSWD: ALL`", "use `--exit-code 0`" | Find the cause; keep least privilege |

![AI in pipeline authoring](images/0509-ai-pipelines.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✅ The Review Checklist for AI-Written Pipelines

| # | Question |
|---|---|
| 1 | Which **events** trigger it? Any `pull_request_target`? Deploys only from `main` or tags? |
| 2 | **Permissions**: read by default, per-job grants only? |
| 3 | **Versions**: current majors? Mutable refs (`@master`, `:latest`)? Tools pinned and verified? |
| 4 | **Secrets**: passed via `env:`/`withCredentials`, single-quoted, never printed or written unprotected? |
| 5 | **Gates**: can every test and scanner fail the build? Are secrets, SAST, SCA and image gates all there? |
| 6 | **Order**: does it scan what it ships, before shipping? |
| 7 | **Approval**: is production behind an environment (or `input`) with reviewers? |
| 8 | **Trust**: host keys pinned? Images by immutable tag? |
| 9 | **Agents**: labelled agents, not the controller? |
| 10 | Does it pass the linter/checker, and would you defend each line in a review? |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `./ai-safe.sh prompt.txt` | Print a prompt only if nothing looks like a secret |
| `./pipeline-check.py file.yml Jenkinsfile` | Find common AI and copy-paste mistakes |
| `curl -X POST -u "$JUSER:$JTOKEN" -F "jenkinsfile=<Jenkinsfile" http://localhost:8080/pipeline-model-converter/validate` | Jenkins' own declarative linter |
| `jssh 'sudo -l -U jenkins-agent'` | What the build user may run as root |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Pasting the real key "so the AI can test it" | The key is leaked to a third party | Names only; rotate if it happened |
| Accepting AI YAML because it "looks right" | Disabled gates and wide permissions ship | Checker + linter + checklist |
| Asking AI to "make the build green" | It removes the gate | Ask for the cause and a fix that keeps the gate |
| Applying AI shell or sudo advice on a server | Root for every build | Understand every line first |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- AI-assisted pipeline changes go through the same PR review and automated checks (`actionlint`, `zizmor`, Jenkins linter).
- Approved AI tools only, with data-retention agreements; prompts are filtered for secrets.
- Platform teams provide golden templates; AI fills in project details, humans own the result.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. How do you use AI tools when writing CI/CD pipelines? What do you never do?
2. Name five mistakes AI commonly makes in GitHub Actions workflows.
3. How do you validate a Jenkinsfile before committing it?
4. What's wrong with `sh "curl -H 'Authorization: Bearer ${TOKEN}' …"` in a Jenkinsfile?
5. An AI suggests `NOPASSWD: ALL` to fix a sudo error in CI. What do you do instead?
6. Why is `pull_request_target` dangerous with a checkout of the PR's code?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Jenkins pipeline linter](https://www.jenkins.io/doc/book/pipeline/development/#linter) · [GitHub Actions security hardening](https://docs.github.com/en/actions/reference/security/secure-use)
- [OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/) · [Preventing pwn requests](https://securitylab.github.com/resources/github-actions-preventing-pwn-requests/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 28 — **Mini Project 4**: from commit to production on EC2, through every gate, with approval and automatic
rollback; and the pipeline design assignment.
