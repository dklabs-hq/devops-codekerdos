# Session Notes — Session 4: AI in DevOps, and Phase 1 Recap

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 1 · DevOps Foundations | 4 of 8 in Phases 1–2 | [0105](0105-ai-devops-assistant.md) · 📝 [Assignment Phase 1](assignment-phase-1-why-devops.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

AI speeds up every stage of DevOps (drafting code and pipelines, explaining failures, summarising
logs and alerts), but only safely when you **clean** what you share, **prove** what it says and
**review** what it suggests before running it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:15 | How AI is transforming DevOps: CI/CD, monitoring, automation; what goes wrong |
| 0:15–1:05 | Lab [0105](0105-ai-devops-assistant.md): clean a log, get an AI summary, prove it, review AI commands |
| 1:05–1:25 | Phase 1 recap: from release-night chaos (0101) to the full toolchain (0104) |
| 1:25–1:45 | [Assignment](assignment-phase-1-why-devops.md) kickoff: outline your "Why DevOps?" in class |
| 1:45–2:00 | [Quiz](quiz-session-04.md) |

> 🚀 Stretch steps, any unfinished Fix-it and the assignment are **homework**. Submit them before
> Session 5.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### How AI is transforming DevOps

| Area | What AI does today | The human's job |
|---|---|---|
| **CI/CD** | Drafts pipeline files, scripts and Dockerfiles; explains failed builds; suggests fixes; reviews code in pull requests | Review, test, approve. AI code goes through the same pipeline |
| **Monitoring** | Summarises logs and alerts; groups related alerts; spots unusual patterns (**anomaly detection**) | Confirm the facts; decide what to do |
| **Automation** | Turns plain-English requests into commands and scripts; drafts runbooks and incident reports | Understand every command before it runs |
| **Learning** | Explains errors, commands and concepts on demand | Check against `--help`, docs and real runs |

![The safe AI loop](images/0105-ai-loop.svg)

### The three habits

| Habit | Why | How |
|---|---|---|
| **Clean before you paste** | Anything pasted into an online AI tool leaves your machine | Remove keys, passwords, tokens and personal data; prove it with `grep` |
| **Prove before you trust** | AI miscounts, skips details and invents options (**hallucination**) | Count with `grep -c`, check flags with `--help`, run scripts on test data |
| **Review before you run** | One AI-suggested command can wreck a server | Watch for `sudo`, `rm -rf`, `chmod 777`, `curl … \| bash` |

### Phase 1 in one table

| Lab | What you learned |
|---|---|
| 0101 | DevOps vs traditional IT; the four DORA metrics; small batches win |
| 0102 | The seven-stage lifecycle; artifacts, exit codes, a first pipeline |
| 0103 | Linux; Git's core loop; CI tests every change |
| 0104 | Self-healing and desired state (Kubernetes); Infrastructure as Code (Terraform); Docker; AWS |
| 0105 | Using AI safely: clean, prove, review |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `grep -n 'x' file` · `grep -c 'x' file` | Matching lines with numbers · count them |
| `grep -E 'a\|b'` · `grep -o 'pattern'` | Match either · print only the matching part |
| `cmd1 \| cmd2` | Pipe: the output of `cmd1` is the input of `cmd2` |
| `head -1` · `wc -l` | First line · count lines |
| `sort -u` | Sort and keep unique lines |
| `sed -E 's/old/new/g' in > out` | Replace text with a pattern, into a new file |
| `cmd --help` · `man cmd` | The real options of a command (`q` quits `man`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Pasting a raw log, `.env` file or config into an AI tool | Keys, passwords and customer data leak | Clean first; prove it's clean |
| Copying an AI's numbers into an incident report | Wrong facts in an official document | Prove every number with a command |
| Running an AI command with `sudo` "to see what happens" | Permissions or data destroyed | Understand it first; try it on test data |
| Deleting a message that contained a key | The key is still leaked | **Rotate** (replace) the key at once, then tell the trainer |
| Submitting AI-written work as your own | No learning; returned for rewrite | AI for feedback; your ideas, your words |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Companies approve specific AI tools, often business versions that don't keep or train on your data.
- Services mask secrets before they reach logs; secret scanners in CI block commits that contain keys.
- AI suggestions in pull requests and pipelines are reviewed like any other change.
- AI-assisted monitoring (anomaly detection, alert grouping) is common in tools like CloudWatch;
  you'll meet it in Phase 3.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** see how an AI explains an unfamiliar error, and whether its fix is safe.

**Try it:**

```text
On Ubuntu, "./deploy.sh" prints "bash: ./deploy.sh: Permission denied". Explain why and give the
safest fix.
```

**Prove it:** `ls -l` on any script without the execute permission shows `-rw-`; `chmod +x` (or `chmod
u+x`) fixes it. Compare with what you did in lab 0101's Fix-it.

**What to look for:** a good answer says "the file isn't executable: `chmod +x deploy.sh`". A bad one
suggests `sudo ./deploy.sh` or `chmod 777`. Neither is needed, and both are risky habits.

**Takeaway:** the smallest fix that works is the safest. Phase 2 teaches permissions properly.

> Follow the [AI guidelines](../../ai-guidelines.md).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. How is AI changing CI/CD, monitoring and automation? Give one example of each.
2. What is an AI "hallucination"? How do you protect yourself from one?
3. What must you never paste into an online AI tool? What do you do if you did?
4. An AI suggests `curl -s http://… | sudo bash` to install an agent. What's wrong with it?
5. You have 10 minutes to explain DevOps to a new manager. What do you say?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [AWS: What is AIOps?](https://aws.amazon.com/what-is/aiops/)
- [OWASP: secrets management cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [GNU grep manual](https://www.gnu.org/software/grep/manual/grep.html) · [GNU sed manual](https://www.gnu.org/software/sed/manual/sed.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Phase 2 — Linux Mastery. Session 5: the Linux filesystem, files, users and
permissions.
