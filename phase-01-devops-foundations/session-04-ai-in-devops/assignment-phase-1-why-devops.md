# Assignment Phase 1 — "Why DevOps?" A Short Write-Up for Orbit Bazaar

| Phase | Covers | Effort | Cost | Tools |
|---|---|---|---|---|
| 1 · DevOps Foundations | Sessions 1–4 · Labs 0101–0105 | 2–3 hours, take-home | 🟢 Free | `nano` or VS Code, Bash, your lab results |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Orbit Bazaar's board doesn't care about tools. They care about **outages, slow releases and unhappy
customers**. The CTO wants to change how the tech team works and asks you for a short, convincing
write-up the board can read in five minutes.

> 🎫 **Ticket OB-1601 · from the CTO:** "Write me one page on **why Orbit Bazaar should adopt
> DevOps**. Use the numbers and examples from your labs, not generic internet text. Plain English: the
> board are not engineers."

This is the bootcamp's first written deliverable. Interviewers ask "What is DevOps, and why does it
matter?" in almost every DevOps interview; after this assignment, you'll have a clear answer in your
own words.

| Part | What you prove | Points |
|---|---|---|
| **The write-up** (`why-devops.md`) | You understand DevOps culture, the lifecycle and the tools, and can explain them with evidence | 70 (trainer) |
| **Automatic checks** (`check.sh`) | It has the required parts, length and evidence | 30 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

```bash
mkdir -p ~/codekerdos/labs/assignment-p1 && cd ~/codekerdos/labs/assignment-p1
cat ~/codekerdos/labs/0101/dora.md
```

You'll use your results from labs **0101** (DORA numbers), **0102** (the lifecycle and the hotfix
incident), **0103–0104** (the tools) and **0105** (AI).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📝 What to Write

Create the file with the required structure, then write each section in your own words:

```bash
cat > ~/codekerdos/labs/assignment-p1/why-devops.md <<'EOF'
# Why Orbit Bazaar Should Adopt DevOps

Author: <your name> · Date: <YYYY-MM-DD>

## 1. The problem today
<What goes wrong with the current way of working? Use the numbers from lab 0101.>

## 2. What DevOps is
<Explain DevOps in plain English: culture first, then practices. Compare it with traditional IT.>

## 3. How a change would flow
<Walk one Orbit Bazaar change through all seven lifecycle stages, using your lab 0102 experience.>

## 4. The tools that make it work
<At least four tools from Linux, Git, Jenkins, Docker, Kubernetes, Terraform, AWS: the problem each solves.>

## 5. Where AI fits, and its limits
<How AI helps the team, and the rules that keep it safe (lab 0105).>

## 6. How we'll know it's working
<Which DORA metrics you'd track, and what "better" looks like.>

## 7. My recommendation
<Two or three first steps for Orbit Bazaar, and why those first.>

AI use: <none, or which AI tool you used and for what>
EOF
nano ~/codekerdos/labs/assignment-p1/why-devops.md
```

### Requirements

| # | Requirement |
|---|---|
| 1 | **500–1,000 words** in total (about one page). Short and clear beats long |
| 2 | All **seven sections**, in this order, with the headings unchanged |
| 3 | Section 1 uses at least **two DORA numbers** from your lab 0101 results |
| 4 | Section 3 names all **seven lifecycle stages**: Plan, Code, Build, Test, Deploy, Monitor, Feedback |
| 5 | Section 4 explains at least **four tools** by the problem they solve, not by their features |
| 6 | Plain English: a non-engineer understands it. Explain any technical word the first time you use it |
| 7 | **Your own words.** You may use AI to give feedback on your draft or check your English, but the ideas and sentences must be yours. Declare it on the `AI use:` line |
| 8 | No secrets, real company names or personal data of other people |

> 💡 **A strong write-up** tells a story: "Last quarter's release took 20 hours and failed…" beats
> "DevOps improves efficiency." Use the incidents from your labs as examples.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Check Your Work

<details>
<summary>👉 <b>Click to view</b> — create <code>check.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/assignment-p1
cat > ~/codekerdos/labs/assignment-p1/check.sh.tmp <<'CHECK_SH'
#!/usr/bin/env bash
# Assignment Phase 1 — automatic checks (30 points). Saves assignment-result.txt for submission.
# Works on Ubuntu (WSL2 or EC2) and on macOS.
set -u
DIR="$HOME/codekerdos/labs/assignment-p1"; F="$DIR/why-devops.md"
SCORE=0; MAX=0; OUT=""
line()  { OUT="$OUT$1"$'\n'; printf '%s\n' "$1"; }
check() { local pts=$1 desc=$2 hint=$3 fn=$4; MAX=$((MAX + pts))
  if "$fn" >/dev/null 2>&1; then SCORE=$((SCORE + pts)); line "$(printf '✅ %-50s %2s/%-2s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-50s  0/%-2s' "$desc" "$pts")"; line "      ↳ $hint"; fi; }
sha() { if command -v sha256sum >/dev/null 2>&1; then sha256sum; else shasum -a 256; fi; }
section() { awk -v n="## $1." 'index($0, n) == 1 { on = 1; next } /^## / { on = 0 } on' "$F"; }
WORDS=$(grep -v '^#' "$F" 2>/dev/null | wc -w | tr -d ' ')
c_file()     { [ -s "$F" ]; }
c_filled()   { ! grep -q '<[^>]*>' "$F"; }
c_sections() { for i in 1 2 3 4 5 6 7; do grep -qE "^## $i\. " "$F" || return 1; done; }
c_words()    { [ "$WORDS" -ge 500 ] && [ "$WORDS" -le 1000 ]; }
c_dora()     { [ "$(section 1 | grep -oE '[0-9]+(\.[0-9]+)? ?(%|days?|hours?|releases?)' | wc -l)" -ge 2 ]; }
c_stages()   { S=$(section 3); for st in Plan Code Build Test Deploy Monitor Feedback; do printf '%s' "$S" | grep -qi "$st" || return 1; done; }
c_tools()    { S=$(section 4); n=0; for t in Linux Git Jenkins Docker Kubernetes Terraform AWS; do printf '%s' "$S" | grep -qi "$t" && n=$((n + 1)); done; [ "$n" -ge 4 ]; }
c_ai()       { grep -qE '^AI use: *[^< ]' "$F"; }
NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Assignment Phase 1 · check.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
line "────────────────────────────────────────────────────────────────"
check 3 "why-devops.md exists"                          "Create it with the block in 'What to Write'" c_file
check 4 "No <placeholders> left"                        "Replace every <…> with your text" c_filled
check 4 "All seven sections, in order"                  "Keep the headings ## 1. … ## 7. unchanged" c_sections
check 5 "500–1,000 words (you have $WORDS)"             "Cut or add; aim for one page" c_words
check 4 "Section 1 uses two or more DORA numbers"       "Use your lab 0101 numbers (e.g. 75.0%, 63 days)" c_dora
check 4 "Section 3 names all seven lifecycle stages"    "Plan, Code, Build, Test, Deploy, Monitor, Feedback" c_stages
check 4 "Section 4 covers at least four tools"          "Linux, Git, Jenkins, Docker, Kubernetes, Terraform, AWS" c_tools
check 2 "AI use is declared"                            "Fill in the AI use: line (\"none\" is fine)" c_ai
line "────────────────────────────────────────────────────────────────"
line "Automatic checks: $SCORE/$MAX   ·   The trainer marks the other 70 points"
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/assignment-result.txt"; echo "Saved to $DIR/assignment-result.txt"
CHECK_SH
mv ~/codekerdos/labs/assignment-p1/check.sh.tmp ~/codekerdos/labs/assignment-p1/check.sh && chmod +x ~/codekerdos/labs/assignment-p1/check.sh
echo "✔ check.sh created. Run it with: ~/codekerdos/labs/assignment-p1/check.sh"
```

</details>

```bash
~/codekerdos/labs/assignment-p1/check.sh
```

Run it as often as you like while writing.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📊 Rubric (100 points)

| Area | Points | Full marks look like |
|---|---|---|
| Automatic checks | 30 | Every `check.sh` line is ✅ |
| The problem (§1) and DevOps explained (§2) | 15 | Real numbers from the labs; DevOps explained as culture **and** practice; a clear contrast with traditional IT |
| The lifecycle (§3) | 15 | One concrete change flows through all seven stages; it's clear what each stage produces and why it's a loop |
| Tools (§4) and AI (§5) | 15 | Each tool is tied to the problem it solves; AI's benefits **and** limits (secrets, proving answers, risky commands) |
| Measuring and recommending (§6–7) | 15 | Sensible metrics with a target; first steps that are realistic and justified |
| Writing | 10 | Plain English, short paragraphs, own voice, no copied text; a non-engineer could follow it |

> **Pass mark:** 60 / 100. A write-up that reads as copied or AI-generated is returned for a rewrite.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📤 Submission

1. `~/codekerdos/labs/assignment-p1/why-devops.md`
2. `~/codekerdos/labs/assignment-p1/assignment-result.txt`

Submit before **Session 5**. Be ready to explain your answer in **60 seconds** at the start of
Session 5: two or three learners will be picked to do it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `check.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| `No <placeholders> left` fails, but you replaced them all | A `<` and `>` pair is still somewhere, e.g. `<br>` or `<3` | `grep -n '<' why-devops.md` shows where |
| `All seven sections` fails | A heading was changed, e.g. `## 1 The problem` without the dot | Headings must start with `## 1. `, `## 2. `, … |
| The word count looks wrong | Heading lines (starting with `#`) aren't counted | That's intended: count your sentences, not headings |
| `Section 1 uses two or more DORA numbers` fails | The numbers are written without a unit | Write `75.0%`, `63 days`, `20 hours`, `4 releases` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** Phase 2 — Linux Mastery starts with [Session 5](../../phase-02-linux-mastery/session-05-filesystem-permissions/notes-session-05.md).
