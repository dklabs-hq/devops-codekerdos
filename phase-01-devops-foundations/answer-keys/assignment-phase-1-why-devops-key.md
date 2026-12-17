# Marking Guide — Assignment Phase 1: "Why DevOps?"

> 🔒 Trainer and grader use only. 100 points: 30 from `check.sh` (copy the score from
> `assignment-result.txt`), 70 marked by hand with this guide. Pass mark 60.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Before you mark

1. Open `assignment-result.txt` and check that the learner name and date are plausible. If anything
   looks edited, run `check.sh` yourself against their `why-devops.md` and compare the scores.
2. Read the whole write-up once without marking. Ask: *would a non-engineer board member understand
   this and be convinced?*

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Marking by area (70 points)

| Area | Points | Full marks | Half marks | Low marks |
|---|---|---|---|---|
| §1 Problem + §2 DevOps | 15 | Lab 0101 numbers used to tell a story (75.0% failure rate, 63-day lead time, 20 h restore); DevOps explained as culture **and** practice; contrast with traditional IT (silos, hand-offs, big batches) | Numbers present but not explained; DevOps described mostly as tools | Generic definition copied from the web; no numbers |
| §3 Lifecycle | 15 | One concrete change (e.g. the banner) goes through all 7 stages; says what each stage produces (ticket, commit, artifact, test result, live version, metrics, next ticket); explains the loop | All stages named, little detail | Stages listed without an example |
| §4 Tools + §5 AI | 15 | ≥4 tools, each tied to the problem it solves (Git → lost changes; Jenkins → untested changes; Docker → "works on my machine"; Kubernetes → crashed apps; Terraform → click-ops; AWS → slow hardware); AI benefits **and** limits (clean, prove, review) | Tools described by features; AI only praised | Tool list only; AI missing |
| §6 Metrics + §7 Recommendation | 15 | DORA metrics with a direction or target; 2–3 realistic first steps with reasons (e.g. automate tests → CI → smaller batches) | Metrics named, steps vague ("use DevOps tools") | Missing or unrealistic ("move everything to Kubernetes next week") |
| Writing | 10 | Plain English, short paragraphs, technical words explained, own voice | Readable but jargon-heavy | Hard to follow; reads as copied |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Common problems and the feedback to give

| You see | Feedback |
|---|---|
| "DevOps is a set of tools such as Jenkins and Docker" | "Start with culture: what changes in how people work? Tools come second." |
| Numbers without meaning ("CFR 75%") | "Say what it means for the business: 3 of 4 releases broke the shop." |
| A smooth, generic text with no lab details, perfect grammar, and `AI use: none` | Ask the learner to explain two paragraphs live in 60 seconds. If they can't, return it for a rewrite (AI guidelines) |
| Recommendation is "buy Kubernetes" | "What problem would you fix first, and which DORA number would show it worked?" |
| Over 1,000 words | "The board reads one page. Cut the sentences that don't support your recommendation." |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## In Session 5

Pick two or three learners to give their 60-second answer to "Why DevOps?". Praise the ones that use a
real number and a real example.
