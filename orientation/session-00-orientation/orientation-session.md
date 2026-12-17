# Orientation Plan (Trainer) — CodeKerdos Cloud + AI-powered DevOps Bootcamp

| Session | Duration | Show on screen | Format |
|---|---|---|---|
| 0 · Orientation | **60 minutes** (+ an optional setup slot later) | [welcome-guide.md](welcome-guide.md), section by section | Online or in the room |

> Run it before the first session. Learners leave knowing what they'll get, where the program goes, how
> they'll learn, the rules, and how to get help, with their accounts started.

Fill these in before the session (the welcome guide has no blanks and is ready to share):

| Item | Value |
|---|---|
| Batch, start date | **Dec 2026** · starts **19 December 2026** |
| Orientation date, time, link | `<fill in>` |
| Schedule and help | WhatsApp group **Advance DevOps : Dec 2026**: the schedule is always posted there in advance |
| Certificate rule (say it if asked; not in the learner guide yet) | `<fill in>` |
| Mentorship hours, career session dates | `<fill in>`: announce them in the WhatsApp group |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 By the End of the Hour, Every Learner…

1. Has met the trainers and mentors, and joined the batch's WhatsApp group
2. Knows what they'll get, and the route: **Cloud → DevOps → Architect**
3. Knows how a week and a lab work, where the schedule is posted, and that the duration may extend
4. Knows the rules: assessment, AI, AWS safety
5. Knows how to get help
6. Has run their first Linux commands in their own Ubuntu (WSL2)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✅ Before the Session

| When | Do |
|---|---|
| 3–5 days before | Send the welcome message (below) with the **WSL2 setup guide** ([Pre-class setup 0000](0000-pre-class-setup-wsl2.md)). Ask learners to finish it and bring a laptop, a phone (for two-factor sign-in) and a GitHub account |
| 1–2 days before | Prepare breakout rooms of 4–5 learners (mix experience levels). Fill every `<fill in>`. Have one example of a finished project or portfolio ready to show |
| On the day | Join 10 minutes early. Open `welcome-guide.md` and an Ubuntu (WSL2) terminal |

**While people arrive** (on screen):

```text
Welcome 👋  While we wait:
1. Open Ubuntu (Windows Terminal → Ubuntu-24.04). No WSL yet? Open https://killercoda.com/playgrounds/scenario/ubuntu
2. In the chat: your name, your city, and your current role in 5 words
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Run of Show (60 minutes)

| Time | Block | Show | Key point |
|---|---|---|---|
| 0:00–0:05 | **1 · Welcome** | The "60 seconds" box | Your 60-second story: your path, one thing you built, one mistake you made. Mistakes are expected here |
| 0:05–0:12 | **2 · Introductions and goals** | — | Breakout rooms (5 min): name, role, why DevOps, one goal. Back in the room (2 min): 2–3 goals shared. Write all goals down |
| 0:12–0:22 | **3 · What you'll get + Where we're going** | Sections 1 and 2 | Show one finished project or portfolio first. Walk the phases in a sentence each. Say: **weeks are a guide; the program may extend** |
| 0:22–0:30 | **4 · How you'll learn** | Section 3 | The schedule is always posted in advance in the **Advance DevOps : Dec 2026** WhatsApp group. KillerKoda, **WSL2**, AWS, GitHub. Laptop requirements: company laptops without admin rights must be reported **this week**. How a lab works: walk through the sections table, and stress the checkpoints and **Cleanup** |
| 0:30–0:40 | **5 · Rules of the road** | Section 4 | Assessment and catch-up. AI: draft with it, prove it yourself. **AWS safety, slowly**: card, MFA, budget alert, clean up, never leak keys. Working agreements |
| 0:40–0:45 | **6 · Getting help** | Section 5 | The 15-minute rule; the question template; the notes → the WhatsApp group → mentors |
| 0:45–0:53 | **7 · Quick win** | Ubuntu (WSL2) | Everyone runs the commands below in their own Ubuntu (KillerKoda if WSL isn't ready) and pastes the last line in the chat. Note who isn't set up |
| 0:53–0:58 | **8 · FAQ and questions** | FAQ section | Answer the FAQ, then open questions |
| 0:58–1:00 | **9 · Close** | "Before Your First Session" | Read the checklist; send the exit ticket; remind them of their one-sentence goal |

**Quick-win commands** (block 7):

```bash
whoami
hostname
uname -r
df -h /
echo "Hello DevOps from $(whoami) on $(date +%A)"
```

`whoami`: which user you are · `uname -r`: the Linux kernel version · `df -h /`: disk space.
"You just used your own Linux machine. In the Linux phase you'll be scripting it."

> **Running late?** Shorten blocks 3 and 8. Never cut AWS safety (block 5) or the close (block 9).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔧 Optional Setup Slot (separate, ~30 minutes)

For anyone who couldn't sign in or isn't sure their laptop is ready:

| Station | Goal |
|---|---|
| GitHub | Account, name and photo, two-factor sign-in on |
| WSL2 + Ubuntu | Setup guide finished; its check script says `READY` |
| KillerKoda | Signed in (for Kubernetes later, and as a backup) |
| Laptop | Windows version, RAM, disk, admin rights, virtualization. Note anyone blocked |
| AWS | Explain what's needed (card, phone, MFA, budget alert). Set it up before the AWS phase |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎟️ Exit Ticket

1. How clear is what's expected of you each week? (1–5)
2. What are you most looking forward to?
3. One worry: time, background, cost, laptop, anything?

Read the answers the same day. Reply personally to every 1–2 and to every worry about time, cost or the laptop.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📋 Readiness Tracker

| Learner | Mentor | GitHub + 2FA | WSL2 READY | Laptop OK (admin, 8 GB, disk) | AWS ready (before AWS phase) | Blocker | Owner · by |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✉️ Message Templates

<details>
<summary>👉 <b>Click to view</b> — welcome message (3–5 days before)</summary>

```text
Welcome to the CodeKerdos Cloud + AI-powered DevOps Bootcamp! 🚀

Orientation: <date, time, link> (1 hour)

Please bring:
1. A laptop with an up-to-date browser
2. Your phone, for two-factor sign-in
3. A GitHub account (or create one: https://github.com/signup)

Before orientation, set up your Linux workstation (WSL2 + Ubuntu, about 1 hour):
<link to the setup guide>. Stuck? Ask in the group.
Join the WhatsApp group "Advance DevOps : Dec 2026": the schedule is always posted there in advance.
See you at orientation!
```

</details>

<details>
<summary>👉 <b>Click to view</b> — recap message (same day, after orientation)</summary>

```text
Thanks for joining orientation! 🎉

The program starts on 19 December 2026. The schedule is always posted here in advance.

Before the first session:
☐ GitHub account with two-factor sign-in; username posted here
☐ WSL2 + Ubuntu ready (the setup check says READY)
☐ KillerKoda login works
☐ Joined the Advance DevOps : Dec 2026 WhatsApp group
☐ Laptop checked; problems (company laptop, no admin rights) reported this week
☐ Weekly time blocked for sessions and self-study

The welcome guide (what you'll get, the route, the rules, how to get help): <link>
Your goals from today: <list>. We'll come back to them at the capstone.
```

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛟 If Things Go Off Plan

| Situation | Do |
|---|---|
| Learner's WSL isn't working | Use KillerKoda for the quick win; book them into the setup slot |
| Company laptop without admin rights | They can't install WSL2. Agree a solution before the Linux phase (personal laptop, or KillerKoda as a stop-gap) |
| No card for AWS | Raise it with the program team early; the AWS phase starts around Week 5 |
| Learner missed orientation | Send the recording, the guide and the recap; introduce them to a mentor; 15-minute call |
| Quiet room | Use the chat instead of speaking, and answer your own questions first |