# Session Notes — Session 3: The DevOps Toolchain

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 1 · DevOps Foundations | 3 of 8 in Phases 1–2 | [0103](0103-linux-git-mini-ci.md) · [0104](0104-self-healing-desired-state-tool-map.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Each DevOps tool exists to solve one painful problem: **Linux** runs everything, **Git** remembers
every change, **Jenkins** tests every change automatically, **Docker** makes apps run the same
everywhere, **Kubernetes** keeps them running, **Terraform** builds infrastructure from code, and
**AWS** rents that infrastructure in minutes.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | The toolchain on one slide: seven tools, seven problems |
| 0:10–1:00 | Lab [0103](0103-linux-git-mini-ci.md): Linux, Git's core loop, a mini CI server |
| 1:00–1:50 | Lab [0104](0104-self-healing-desired-state-tool-map.md): self-healing, desired state, the tool map |
| 1:50–2:00 | Recap; the [quiz](quiz-session-03.md) is homework if time runs out |

> 🤖 The **AI Insight** below is 10 minutes of homework this session.

> 🚀 Stretch steps and any unfinished Fix-it are **homework**. Submit both `verify-result.txt` files
> before Session 4.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Tool | Problem it solves | Core idea | Lifecycle stages | Bootcamp phase |
|---|---|---|---|---|
| **Linux** | Servers need a free, stable, scriptable OS | Everything is a command or a text file | All | 2 |
| **Git** | Lost changes, copies, "who changed this?" | **Version control**: commits with author, time, message | Code | 4 |
| **Jenkins** | "Did anyone run the tests?" | **CI/CD**: build and test every change automatically | Build, Test, Deploy | 5 |
| **Docker** | "Works on my machine" | Package the app **with** everything it needs into an **image** | Build, Deploy | 6 |
| **Kubernetes** | Crashed apps stay down; scaling by hand | **Desired state** + **self-healing** across many machines | Deploy, Monitor | 6 |
| **Terraform** | Servers built by clicking can't be rebuilt or reviewed | **Infrastructure as Code**, plan → apply | Deploy | 7 |
| **AWS** | Buying servers takes weeks | **Cloud**: rent servers, storage, databases in minutes | Deploy, Monitor | 3 |

![Linux, Git and CI](images/0103-linux-git-ci.svg)

![Self-healing and desired state](images/0104-self-healing-desired-state.svg)

| Idea | What it means |
|---|---|
| **Commit** | A saved snapshot of staged changes, with an id, author, time and message |
| **Staging** (`git add`) | Choosing which changes go into the next commit |
| **Hook** | A script Git runs automatically at a certain moment (we used `post-commit`) |
| **Continuous Integration** | Every change is built and tested automatically; the result is visible to all |
| **Desired state** | Declare what you want; a tool keeps reality matching it |
| **Idempotent** | Running it again changes nothing if nothing needs to change |
| **Drift** | Reality no longer matches the code, usually because of manual changes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `uname -sr` · `cat /etc/os-release` | Kernel and distribution (🍎 `sw_vers`) |
| `nproc` · `df -h ~` | CPU count (🍎 `sysctl -n hw.ncpu`) · free disk space |
| `diff a b` | Lines that differ between two files |
| `git config --global user.name "…"` | Set your name for commits (once per machine) |
| `git init -b main` | Create a repository |
| `git status` | What changed; what's staged |
| `git add <file>` | Stage a change |
| `git commit -m "msg"` | Save the staged changes as a commit |
| `git log --oneline` | History, one line per commit |
| `git diff` | Unstaged changes, line by line |
| `git restore <file>` | Undo uncommitted changes to a file |
| `git blame <file>` · `git show <id>` | Who last changed each line · one commit in full |
| `kill <pid>` | Stop a process by its id |
| `cmd &` · `nohup cmd &` | Run in the background · and keep running after you close the terminal |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Committing without `git add` | `no changes added to commit` | `git status` → `git add` → `git commit` |
| Keeping "final-v2-REAL" copies next to Git | Two sources of truth | Delete the copies; Git **is** the history |
| Learning tools by their features | You can't explain when to use them | Learn the **problem** each one solves |
| `--auto-approve` without reading the plan | Servers destroyed by accident | **Read the plan** before every apply |
| Fixing servers by hand | Drift: the code no longer describes reality | Change the code, then apply |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- A typical flow: a developer pushes to **Git** → **Jenkins** builds a **Docker** image and runs tests →
  the image is deployed to **Kubernetes** → the cluster runs on **AWS** infrastructure created by
  **Terraform** → everything runs on **Linux**.
- Every one of those steps is code in Git: the app, the pipeline, the Dockerfile, the Kubernetes files
  and the Terraform files. That's what makes it reviewable and repeatable.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** use AI to learn a tool's purpose, and catch it inventing features.

**Try it:**

```text
In one sentence each: what problem do Git, Jenkins, Docker, Kubernetes and Terraform solve?
Then: what does "git commit --auto-stage" do?
```

**Prove it:**

```bash
git commit -h 2>&1 | grep -- '--auto-stage' || echo "no such option"
git commit -h 2>&1 | grep -E -- '-a, --'
```

**What to look for:** the five sentences are usually fine. `--auto-stage` does **not** exist; the
real option to stage modified files while committing is `-a` (`--all`). An AI that explains a
non-existent option in detail is a reminder: `-h`, `help` and the docs are the truth.

**Takeaway:** AI explains concepts well; it invents options. Check flags against `--help`.

> Follow the [AI guidelines](../../ai-guidelines.md).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Name the DevOps tools you know and the problem each one solves.
2. Why do almost all servers run Linux?
3. What is version control, and what is a commit?
4. What is Continuous Integration? What happens when a CI build fails?
5. What is Infrastructure as Code, and what do `plan` and `apply` do?
6. What do "desired state" and "self-healing" mean in Kubernetes?
7. What is configuration drift, and how do you prevent it?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Git book: Getting started](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)
- [Jenkins](https://www.jenkins.io/doc/) · [Docker overview](https://docs.docker.com/get-started/docker-overview/) · [Kubernetes overview](https://kubernetes.io/docs/concepts/overview/)
- [Terraform: what is Terraform?](https://developer.hashicorp.com/terraform/intro) · [AWS: What is cloud computing?](https://aws.amazon.com/what-is-cloud-computing/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 4 — How AI is transforming DevOps, Phase 1 recap, and the "Why DevOps?"
assignment.
