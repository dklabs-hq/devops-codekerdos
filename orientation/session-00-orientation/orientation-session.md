# Orientation — Docker: Beginner to Expert

| Level | Session | Duration | Format | Cost |
|---|---|---|---|---|
| Start | 0 · Orientation | **60 min** + 30 min optional setup clinic | Online or in the room | 🟢 Free |

> **Run it 3–5 days before Session 1.** That leaves time to fix laptops that aren't ready. Session 1
> starts by installing Docker, so a learner without a working setup loses the whole first class.

Fill these in before you send anything to the batch:

| Item | Value |
|---|---|
| Batch | `<fill in>` |
| Orientation date and time | `<fill in>` |
| Session 1 date and time | `<fill in>` |
| Regular schedule (days, times, time zone) | `<fill in>` |
| Live session link / room | `<fill in>` |
| Help channel (Slack, Discord, WhatsApp…) | `<fill in>` |
| Where learners submit work | `<fill in>` |
| Trainer and teaching assistants | `<fill in>` |
| Office hours | `<fill in>` |
| Are sessions recorded? Where? | `<fill in>` |
| Completion rule for the certificate | `<fill in>`. Suggested: every lab submitted with **PASS**, every assignment at **Pass** or better, capstone demo delivered |
| AWS access (from Session 14) | `<fill in>`: who provides it, how learners sign in, by which date |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 What Every Learner Leaves With

By the end of the hour, every learner:

1. Has met the trainer and at least three classmates
2. Knows what they'll be able to do after 19 sessions, and has seen it running
3. Knows how a session and a lab work: ticket → checkpoints → `verify.sh` → proof code
4. Knows the rules: pass mark, deadlines, AI use, secrets
5. Knows exactly how to ask for help
6. Has run `setup-check.sh` and is either **READY** or has a fix plan with a date

> **Why this shape:** a quick win early, the end goal shown rather than described, rules said once and
> clearly, a safe space to ask "basic" questions, understanding checked rather than assumed, and setup
> verified before day one. Keep slides to a minimum: learners should spend the hour in their own terminal
> and in conversation.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✅ Before the Session

| When | Do |
|---|---|
| **5 days before** | Send the welcome message (template below) with [Pre-class setup 0000](../session-01-install-first-commands/0000-pre-class-setup-wsl2.md) and the [AI guidelines](../../ai-guidelines.md). Ask everyone to submit `setup-result.txt`, a VS Code screenshot and their Docker Hub username **before orientation** |
| **2 days before** | Fill in the readiness tracker (below). Message everyone who hasn't submitted or scored under 85. Note Mac users and locked company laptops, and contact them one to one |
| **1 day before** | Prepare your screen: tabs for the [README](../../README.md), Lab [0003](../session-01-install-first-commands/0003-first-web-container.md), the [capstone brief](../../level-3-advanced/session-18-capstone/capstone-pulse-clinics.md) and the [AI guidelines](../../ai-guidelines.md). Have the Orbit Bazaar stack from Lab 0019 running on your machine, or screenshots of it. Prepare the poll and the exit ticket. Set up breakout rooms of 4 if you're online |
| **On the day** | Join 10 minutes early. Put the "While you wait" screen up |

**While you wait** (on screen as people arrive):

```text
Welcome to Docker: Beginner to Expert 👋
While we wait:
  1. Open Ubuntu (Windows Terminal → Ubuntu-24.04)
  2. Run:  ~/codekerdos/labs/0000/setup-check.sh
  3. Keep the last line on screen: we'll use it in 40 minutes
No setup yet? No problem. Stay after the session for the setup clinic.
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Run of Show (60 minutes)

| Time | Block | Why it's there |
|---|---|---|
| 0:00–0:05 | 1 · Welcome | First impressions; set a friendly, safe tone |
| 0:05–0:15 | 2 · Introductions | Learners who know each other ask for help sooner |
| 0:15–0:22 | 3 · Where we're going | Showing the finish line motivates more than describing it |
| 0:22–0:32 | 4 · How a lab works | Removes confusion from the first lab onward |
| 0:32–0:40 | 5 · Rules of the road | Assessment, deadlines, AI and secrets, said once and clearly |
| 0:40–0:45 | 6 · Getting help | A clear help path stops silent struggling |
| 0:45–0:52 | 7 · Quick win: setup check | Everyone does something real in their own terminal |
| 0:52–0:57 | 8 · Check understanding | Find gaps now, not in Session 3 |
| 0:57–1:00 | 9 · Exit ticket and next steps | One clear list of what to do before Session 1 |
| 1:00–1:30 | Setup clinic (optional) | Fix every laptop that isn't READY |

### 1 · Welcome (5 min)

- Welcome everyone by name as they join, and start on time.
- Introduce yourself in about 60 seconds: who you are, what you've built with containers, and one mistake
  you made while learning Docker. Admitting a mistake early tells learners mistakes are expected here.
- Say what the hour is for (show **What Every Learner Leaves With**) and that it ends with a setup clinic.
- Logistics: breaks, recording, chat use, cameras (encouraged during labs, never required).

### 2 · Introductions (10 min)

Breakout rooms of 4 (online) or table groups (in the room), 6 minutes. Each person shares:

1. Name, and what they do now (study, work, role)
2. What they've heard about Docker, in one sentence
3. One thing they want to be able to do by the end of the course

Back in the main room (4 min): ask 3–4 people to share a goal, and write the goals somewhere visible. You
will point back to them in Session 19.

### 3 · Where We're Going (7 min)

Screen: **The Course at a Glance** and the [capstone brief](../../level-3-advanced/session-18-capstone/capstone-pulse-clinics.md).

- Show the Orbit Bazaar stack running, or its screenshot: "By Session 7 you'll start this whole shop with
  one command. By Session 15 it runs on a hardened AWS server with signed images."
- Walk through the three levels in one sentence each.
- Show the capstone brief for 30 seconds: in Sessions 18–19 they get source code with no Dockerfiles and
  take it to production in a team.
- Mention Session 17: they'll run an AI model on their own laptop with Docker.

### 4 · How a Lab Works (10 min)

Screen: **How Each Lab Works**, then scroll through Lab [0003](../session-01-install-first-commands/0003-first-web-container.md) live.

Point to each part as you scroll: the 🎫 ticket, ⭐ core vs 🚀 stretch, a 🔍 explanation, a ✅
checkpoint with the expected output, the 🧪 Fix-it, the 🔎 `verify.sh` block and the 🛠️ Troubleshooting
table. Then open a "👉 Click to view" block so they see where scripts live.

Key message: **compare your output with the checkpoint after every step.** Most problems are caught there,
in seconds.

### 5 · Rules of the Road (8 min)

Screens: **How You're Assessed**, **AI and Security**, **Working Agreements**.

- Go through assessment and deadlines. Say the resubmission rule out loud.
- AI: "AI may write the first draft. Docker decides whether it's right." No AI during quizzes.
- Secrets: never in chat, screenshots, Git or AI tools. If one leaks, tell the trainer; we rotate it, no
  blame.
- Working agreements: read the list, then ask the batch to add one of their own. Agreements they wrote
  themselves get kept.

### 6 · Getting Help (5 min)

Screen: **How to Ask for Help**.

- Explain the 15-minute rule and the question template.
- Ask in the shared channel, not in private messages: the next person with the same error finds the answer.
- Show the Troubleshooting table at the end of any lab: it covers the errors past learners actually hit.

### 7 · Quick Win: Setup Check (7 min)

- Everyone runs `~/codekerdos/labs/0000/setup-check.sh` now.
- Ask them to post their result in the chat: **👍 READY**, or **❌ + the first failed line**.
- Move everyone with ❌ into the setup clinic list. Don't fix laptops in the main session.
- Celebrate the READY ones: their Linux workstation is done, and that's the hardest part of Session 1.

### 8 · Check Understanding (5 min)

Run the five-question poll (below) as a live poll or show of hands. Clear up any question that fewer than
80% got right.

### 9 · Exit Ticket and Next Steps (3 min)

- Show **Before Session 1** and read it out.
- Send the exit ticket link, or ask for the three answers in the chat.
- Close on time and remind people about the setup clinic.

### Setup Clinic (optional, 30 min)

- Only learners who aren't READY stay. Group them by problem: virtualization off, WSL install, Docker
  Desktop conflict, disk space, Mac.
- Fix with the [0000 Troubleshooting table](../session-01-install-first-commands/0000-pre-class-setup-wsl2.md).
  Pair a READY volunteer with each person if you have helpers.
- Anyone still not READY at the end gets a named owner and a date in the readiness tracker.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📺 Screens to Share

### The Course at a Glance

| Level | Sessions | You'll be able to… |
|---|---|---|
| **1 · Beginner** | 1–4 | Run containers, write Dockerfiles, tag images and push them to Docker Hub |
| **2 · Intermediate** | 5–8 | Keep data safe, connect services on networks, run a full stack with Compose. Mini Project: WordPress, the production way |
| **3 · Advanced** | 9–17 | Build small, hardened images; scan them; handle secrets; lock down the runtime; sign images; run a production host on AWS; troubleshoot under pressure; run AI models with Docker |
| **Capstone** | 18–19 | Take Pulse Clinics, a new application, to production as a team, then demo it |

Every session is 2 hours: short demo, hands-on labs, a Fix-it incident, recap and a 10-question quiz. Every lab
is a ticket from **Orbit Bazaar**, a fictional online shop, so you practise the way a real team works.

### How Each Lab Works

| Part | What you do |
|---|---|
| 🎫 **Ticket** | Read why the lab matters to the company |
| ⭐ **Core steps** | Finish these in class. Compare your output with each ✅ **checkpoint** |
| 🚀 **Stretch steps** | For fast finishers, or homework |
| 🧪 **Fix-it** | Solve a real incident; write **Symptom / Cause / Fix** in `incident.md` |
| 🔎 **`verify.sh`** | Checks your real setup, gives a score and a **proof code**, saves `verify-result.txt` |
| 🛠️ **Troubleshooting** | The errors learners actually hit, and the fix |

Every lab has its own folder: `~/codekerdos/labs/<lab number>`. Scripts are inside the lab page in
**👉 Click to view** blocks: paste the whole block into your terminal, not into an editor.

### How You're Assessed

| What | Rule |
|---|---|
| **Every lab** | Submit `verify-result.txt` (and `incident.md` when the lab has a Fix-it) **before the next session**. Pass mark: **70% of the core points** |
| **Quizzes** | 10 questions, 15 minutes, at the end of each session. No AI, no notes |
| **Assignments** | Level 1, Mini Project 5A, 3A, 3B, 3C, 3D. Grade bands: **85+** Excellent · **70–84** Good · **55–69** Pass · **below 55** resubmit once |
| **Capstone** | Team of 2–3, Sessions 18–19, live demo and review |
| **Proof code** | A fingerprint of your result. Editing `verify-result.txt` breaks it. Trainers may ask you to run `verify.sh` live |
| **Completion** | `<fill in>` |

### AI and Security

- **AI may write the first draft. Docker decides whether it's right.** Full rules: [AI guidelines](../../ai-guidelines.md).
- No AI during quizzes. Add an AI usage note to any submission that used AI.
- **Never** paste into chat, screenshots, Git or online AI tools: `.env` files, passwords, tokens, full
  `docker inspect` output, `compose config` output, database dumps, `~/.aws` or `~/.docker` files.
- **Never** submit the `secrets/` or `backups/` folders.
- **AWS (from Session 14):** sign in with the short-lived access you're given. Never create long-lived access
  keys, and never put AWS credentials on a third-party machine. Every AWS lab ends with cleanup: do it,
  because idle resources cost money.
- Leaked a secret by accident? Tell the trainer straight away. We rotate it together, no blame.

### Working Agreements

1. Be on time; labs start with the demo and the demo isn't repeated.
2. Type the short commands yourself; paste the long scripts from the **Click to view** blocks.
3. Check every checkpoint before moving on.
4. Breaking things is part of the course. Fix-its and game days are where you learn the most.
5. Help classmates by explaining, not by sending your files. Your `verify-result.txt` is yours alone.
6. Ask in the shared channel, so everyone benefits from the answer.
7. *(Added by the batch:)* `<fill in during the session>`

### How to Ask for Help

**The 15-minute rule:** stuck for 15 minutes? Read the error, check the lab's Troubleshooting table, compare
with the last ✅ checkpoint. Still stuck? Ask. Don't wait longer than that.

```text
Lab and step:   0003, Step 4
Command:        docker run -d -p 8080:80 --name web nginx:1.30-alpine
What I expected: the container running
What happened:  (paste the exact error as text, not a photo)
What I tried:   docker ps -a, docker logs web, restarted Docker
```

Paste text, not screenshots, so others can search it. Remove anything secret first.

### Before Session 1

- [ ] `setup-check.sh` says **READY** (85 or more, WSL 2 and systemd ✅)
- [ ] Submitted: `setup-result.txt`, the VS Code screenshot, your Docker Hub username
- [ ] Read the [AI guidelines](../../ai-guidelines.md) (5 minutes)
- [ ] Joined the help channel: `<fill in>`
- [ ] Laptop charged, stable internet: Session 1 downloads a few hundred MB of images

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗳️ Five-Question Poll

1. Where does every lab live? (a) Desktop (b) `~/codekerdos/labs/<lab number>` (c) `/mnt/c/labs`
2. What's the pass mark for a lab? (a) 50% (b) 70% of the core points (c) 100%
3. You've been stuck for 15 minutes. What next? (a) Keep trying alone (b) Ask in the help channel using
   the template (c) Skip the lab
4. Which may you paste into an online AI tool? (a) Your `.env` file (b) `docker compose config` output
   (c) The `compose.yaml` itself
5. When is a lab's `verify-result.txt` due? (a) End of the course (b) Before the next session (c) Never

<details>
<summary>👉 <b>Click to view</b> — answers to discuss</summary>

1 → b (on the Linux disk; `/mnt/c` is slow and breaks file permissions) · 2 → b · 3 → b · 4 → c (`compose
config` expands every secret from `.env`) · 5 → b

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎟️ Exit Ticket

Three questions, by form or in the chat:

1. How ready is your laptop for Session 1? (1 = not at all, 5 = READY)
2. What are you most looking forward to?
3. What's one worry or open question?

Read the answers the same day. Reply to every 1–2 on question 1 personally, and answer common worries in the
help channel before Session 1.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📋 Readiness Tracker

Keep it until Session 1. Everyone should be READY, or have a named owner and a date.

| Learner | Setup score | WSL 2 + systemd | Docker Hub user | VS Code screenshot | Blocker | Owner · fix by |
|---|---|---|---|---|---|---|
| | | | | | | |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✉️ Message Templates

<details>
<summary>👉 <b>Click to view</b> — welcome message (send 5 days before orientation)</summary>

```text
Welcome to Docker: Beginner to Expert! 🐳

Orientation: <date, time, link>   ·   Session 1: <date, time>

Before orientation, please:
1. Set up your laptop with Pre-class Setup 0000 (40–60 minutes plus one reboot): <link>
2. Run setup-check.sh at the end and submit setup-result.txt, a screenshot of VS Code
   showing "WSL: Ubuntu-24.04", and your Docker Hub username here: <link>
3. Read the AI guidelines (5 minutes): <link>
4. Join the help channel: <link>

Mac, Linux or a locked company laptop? 0000 explains what to do. Tell us now if IT
blocks WSL2 or virtualization, not on the day.

Stuck for more than 15 minutes on setup? Ask in the help channel. See you at orientation!
```

</details>

<details>
<summary>👉 <b>Click to view</b> — recap message (send the same day, after orientation)</summary>

```text
Thanks for joining orientation! 🎉

Session 1: <date, time, link>. We install Docker and run your first containers.

Before Session 1:
☐ setup-check.sh says READY, and you've submitted setup-result.txt, the VS Code screenshot
  and your Docker Hub username
☐ AI guidelines read
☐ Laptop charged, stable internet

Not READY yet? Book a slot in office hours (<times>) or ask in the help channel.

Rules in short: submit every lab's verify-result.txt before the next session; pass mark is 70%
of the core points; no AI in quizzes; never share secrets or .env files anywhere.

Your goals from today: <paste the list>. We'll come back to them in Session 19.
```

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛟 If Things Go Off Plan

| Situation | Do |
|---|---|
| Many learners aren't READY | Shorten blocks 3 and 4 by 5 minutes each and extend the clinic. Add an extra clinic before Session 1 |
| Company laptop blocks WSL2 or virtualization | Send IT the requirements from 0000 Part A. Agree a fallback with the learner now: a personal laptop, or a course-provided machine if your bootcamp has one |
| Mac user | 0000 "Not on Windows?": an Ubuntu 24.04 VM, then Parts D and E |
| Slow or shared internet (in the room) | Ask learners to start Session 1 on a stable connection; consider a phone hotspot for the image downloads |
| Learner missed orientation | Send the recording and both messages; 15-minute one-to-one before Session 1 |
| Quiet room in introductions | Use the chat instead of speaking, and go first with your own answers |
| Running late | Cut the poll to two questions. Never cut the setup check or the next steps |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Links

- [Course README](../../README.md): sessions, labs, versions
- [Pre-class Setup 0000](../session-01-install-first-commands/0000-pre-class-setup-wsl2.md)
- [AI guidelines](../../ai-guidelines.md)
- [Session 1 notes](../session-01-install-first-commands/notes-session-01.md)
- [Capstone: Pulse Clinics](../../level-3-advanced/session-18-capstone/capstone-pulse-clinics.md)
