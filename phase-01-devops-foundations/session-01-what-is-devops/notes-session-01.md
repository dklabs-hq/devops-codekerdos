# Session Notes — Session 1: What DevOps Is, and Why It Matters

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 1 · DevOps Foundations | 1 of 8 in Phases 1–2 | [0101](0101-release-day-simulation.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

DevOps is a way of working where one team owns a change from idea to customers, shipping **small
changes often** with **automation** and **fast feedback**, so delivery becomes both **faster and
more stable** than the traditional hand-off model.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:20 | The release-night story: why Dev and Ops used to fight ("the wall of confusion") |
| 0:20–0:35 | Traditional IT vs DevOps · CALMS · the four DORA metrics |
| 0:35–1:20 | Lab [0101](0101-release-day-simulation.md): your first terminal commands and a year of releases, simulated |
| 1:20–1:45 | Results discussion: why did the team that released 90× more fail less? |
| 1:45–2:00 | Recap and [quiz](quiz-session-01.md) |

> 🤖 The **AI Insight** below runs in the recap if time allows; otherwise it's 10 minutes of homework.

> 🚀 Stretch steps and any unfinished Fix-it are **homework**. Submit `verify-result.txt` before
> Session 2.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **DevOps** | Development and Operations working as one team, with shared goals, automation and feedback | Culture first, tools second |
| **Traditional IT delivery** | Separate Dev, QA and Ops teams; work is handed over in big batches | Hand-offs = waiting = risk |
| **Wall of confusion** | Dev wants change, Ops wants stability; each throws work "over the wall" | DevOps removes the wall: shared ownership |
| **Batch size** | How many changes go out together | Small batches fail less and are easier to fix |
| **Lead time** | Time from "code finished" to "customers have it" | Mostly **waiting**, not working |
| **DORA metrics** | Deployment frequency, lead time, change failure rate, time to restore | 2 for speed, 2 for stability; good teams win both |
| **CALMS** | Culture, Automation, Lean, Measurement, Sharing | A checklist for "are we really doing DevOps?" |
| **The Three Ways** | Flow (left to right fast), Feedback (right to left fast), Continuous learning | From *The Phoenix Project* and *The DevOps Handbook* |
| **Blameless culture** | After an incident, fix the system, not the person | People report problems early when they're not blamed |

![Traditional IT vs DevOps](images/0101-traditional-vs-devops.svg)

### Traditional IT vs DevOps at a glance

| | Traditional | DevOps |
|---|---|---|
| Teams | Separate silos | One team, shared goals |
| Releases | Every few months, big | Daily or weekly, small |
| Testing | Manual, at the end | Automated, on every change |
| Deploying | Manual steps from a document, at night | Scripted, repeatable, any time |
| Failure | Long outages, blame | Fast rollback, blameless review |
| Measured by | "Did we follow the process?" | DORA metrics and customer outcomes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `whoami` | Your username |
| `pwd` | The folder you're in (print working directory) |
| `uname -s` | The kernel: `Linux` or `Darwin` (macOS) |
| `echo "text"` | Print text |
| `mkdir -p ~/codekerdos/labs/0101` | Create a folder, and any missing parent folders |
| `cd <folder>` | Move into a folder; `cd ~` goes home |
| `ls` / `ls -l` | List files / with details (permissions, size, date) |
| `cat <file>` | Print a file |
| `tail -4 <file>` | The last 4 lines of a file |
| `./script.sh arg` | Run a script in the current folder, with an argument |
| `cmd > file` | Save a command's output to a file (overwrites it) |
| `chmod +x <file>` | Make a file executable |
| `nano <file>` | Edit a file: **Ctrl+O**, **Enter** saves; **Ctrl+X** exits |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| "DevOps is a job title / a tool / Jenkins" | You buy tools and nothing improves | DevOps is a way of working; tools support it |
| Measuring only speed | Fast but broken releases | Track speed **and** stability (all four DORA metrics) |
| Pasting a Click to view block into nano or vim | The file is never created, or `Permission denied` | Paste blocks into the **terminal** |
| Typing `release-sim.sh` without `./` | `command not found` | `./release-sim.sh`: the shell doesn't look in the current folder |
| Thinking more releases = more risk | You keep batching changes | Smaller batches are **less** risky |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Companies like Amazon, Netflix and many Indian startups deploy many times a day; each deploy is
  small, automated and easy to undo.
- DORA metrics come from real data: Git (commit times), the pipeline (deployments) and monitoring
  (failures and recovery). Teams review them regularly to choose what to improve next.
- A DevOps "transformation" usually starts small: one team automates its tests, then deployments, then
  shrinks its batch size.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** see how AI explains DevOps, and catch it when it confuses ideas.

**Try it** (any AI assistant):

```text
Explain DevOps to a shop owner in 5 sentences. Then list the four DORA metrics and say which two
measure speed and which two measure stability.
```

**Prove it:** compare the AI's metrics with the table in lab 0101 and with
[dora.dev](https://dora.dev/guides/dora-metrics-four-keys/).

**What to look for:** AI answers often describe DevOps as "a set of tools", or mix in other metrics
(uptime, code coverage, MTBF). The four DORA metrics are deployment frequency, lead time for changes,
change failure rate and time to restore. If the AI lists others, it's guessing.

**Takeaway:** AI is a good explainer and a careless fact-checker. You check the facts.

> Follow the [AI guidelines](../../ai-guidelines.md): never paste secrets, passwords or customer data
> into an online AI tool.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What is DevOps? Explain it without naming a single tool.
2. How is DevOps different from traditional IT delivery?
3. What are the four DORA metrics, and why are there two for speed and two for stability?
4. Why do small, frequent releases fail less often than big, rare ones?
5. What does CALMS stand for? Which letter is the hardest to change, and why?
6. What is a blameless post-incident review, and why does it matter?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [AWS: What is DevOps?](https://aws.amazon.com/devops/what-is-devops/)
- [DORA: the four key metrics](https://dora.dev/guides/dora-metrics-four-keys/)
- [Atlassian: DevOps culture](https://www.atlassian.com/devops/what-is-devops/devops-culture)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 2 — The DevOps Lifecycle (Plan → Code → Build → Test → Deploy → Monitor →
Feedback), hands-on.
