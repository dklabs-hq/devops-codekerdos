# Session Notes — Session 2: The DevOps Lifecycle

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 1 · DevOps Foundations | 2 of 8 in Phases 1–2 | [0102](0102-ship-a-feature-lifecycle.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Every change travels a loop, **Plan → Code → Build → Test → Deploy → Monitor → Feedback**, and DevOps
makes each pass small, automated and fast, so feedback from customers shapes the very next change.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Review: one learner explains the 0101 results in 60 seconds |
| 0:10–0:25 | The seven stages: what each one produces, and why it's drawn as a loop |
| 0:25–1:35 | Lab [0102](0102-ship-a-feature-lifecycle.md): ship the free-delivery banner through all seven stages |
| 1:35–1:45 | Discussion: what would have happened without the test stage? |
| 1:45–2:00 | Recap and [quiz](quiz-session-02.md) |

> 🤖 The **AI Insight** below runs in the recap if time allows; otherwise it's 10 minutes of homework.

> 🚀 Stretch steps and any unfinished Fix-it are **homework**. Submit `verify-result.txt` before
> Session 3.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Stage | What happens | Produces | Remember |
|---|---|---|---|
| **Plan** | Decide what to build and how to know it's done | A ticket with **acceptance criteria** | "Done when…" must be testable |
| **Code** | Write the change | Code in version control | Small changes, often |
| **Build** | Turn code into something that can be shipped | A versioned **artifact** | Build once, deploy that exact artifact |
| **Test** | Check it's correct and nothing else broke | A pass/fail result (**exit code**) | Automated, on every change |
| **Deploy** | Put it in front of customers | A running version | Scripted and repeatable, with a history |
| **Monitor** | Watch it working for customers | Metrics, logs, alerts | Deployed isn't done; working is done |
| **Feedback** | Learn from monitoring and customers | The next ticket | Closes the loop |

![The DevOps lifecycle](images/0102-devops-lifecycle.svg)

| Idea | What it means |
|---|---|
| **Artifact** | The packaged output of a build (here a `.tar.gz`; later a Docker image) |
| **Version** | A unique label for each build, e.g. `1.0.2`, so you always know what runs |
| **Exit code** | Every command ends with a number: `0` = success, anything else = failure |
| **Pipeline** | The stages chained so each runs only if the previous one passed (`&&`) |
| **CI / CD** | Continuous Integration (build + test every change) / Continuous Delivery or Deployment (every passing change can go, or goes, live) |
| **Shift left** | Find problems as early (as far left in the loop) as possible, where they're cheapest |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `echo $?` | The exit code of the last command |
| `cmd1 && cmd2` | Run `cmd2` only if `cmd1` succeeded |
| `grep -n 'text' file` | Find lines containing `text`, with line numbers |
| `grep -E 'a\|b' file` | Find lines containing `a` or `b` |
| `curl -s http://localhost:8102` | Fetch a web page quietly |
| `ls dist` / `cat dist/LATEST` | See the built artifacts / the newest version |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Skipping tests "because it's one line" | A ₹1 price goes live (lab 0102 Fix-it) | Every change goes through the pipeline, hotfixes too |
| Rebuilding on the server instead of deploying the tested artifact | What runs isn't what was tested | Build once, deploy the same artifact |
| Calling it done at deploy | Problems are found by customers | Done = monitoring shows it working |
| Vague tickets ("improve the homepage") | Endless arguments about "done" | Write testable acceptance criteria |
| Drawing the lifecycle as a straight line | Feedback is ignored | It's a loop: feedback becomes the next plan |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- **Plan:** tickets on a board (Jira and similar) with acceptance criteria. **Code:** Git with pull
  requests. **Build and Test:** Jenkins or a similar CI server, on every push. **Deploy:** pipelines
  to AWS, Kubernetes, servers. **Monitor:** CloudWatch, Prometheus, Grafana, with alerts.
- A deploy history (who, what, when) is what makes fast **rollback** possible.
- High-performing teams pass through the loop many times a day, each time with a small change.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** use AI to turn a vague request into testable acceptance criteria, and check them.

**Try it:**

```text
Marketing asked: "Add a festive sale banner to the Orbit Bazaar homepage". Write 4 acceptance
criteria, each one testable with a command or a quick check.
```

**Prove it:** for each criterion, ask yourself: could `test.sh` or `monitor.sh` from lab 0102 check
this? Rewrite any that can't be tested ("looks nice", "is user-friendly").

**What to look for:** AI tends to produce criteria that sound good but can't be checked. Testable
criteria name something concrete: a text, a status code, a time limit.

**Takeaway:** AI drafts the plan quickly; you make it testable.

> Follow the [AI guidelines](../../ai-guidelines.md).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Walk me through the DevOps lifecycle with an example change.
2. What is a build artifact, and why do we deploy the same artifact that was tested?
3. What is an exit code, and why do pipelines care about it?
4. What's the difference between Continuous Integration, Continuous Delivery and Continuous Deployment?
5. Why is the lifecycle drawn as a loop?
6. What does "shift left" mean?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [AWS: What is continuous integration?](https://aws.amazon.com/devops/continuous-integration/)
- [AWS: What is continuous delivery?](https://aws.amazon.com/devops/continuous-delivery/)
- [Atlassian: The DevOps lifecycle](https://www.atlassian.com/devops)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 3 — The DevOps Toolchain: Linux, Git, Jenkins, Docker, Kubernetes, Terraform
and AWS, and the problem each one solves.
