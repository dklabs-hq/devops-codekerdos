# Answer Keys — Docker Engineer Program

> 🔒 **Trainer and grader use only.** Remove this whole `answer-keys/` folder from every copy you
> share with learners (repository, LMS, zip). Nothing in the learner material links here.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## What is in this folder

| File | Covers |
|---|---|
| `assignment-01-production-container-runbook-key.md` … `assignment-08-game-day-incident-report-key.md` | Model solutions, model answers and a marking guide for the **40 manual points** of each assignment |
| `capstone-pulse-clinics-key.md` | Reference architecture, demo-day checklist and marking guide for the capstone |
| `quiz-NN-NN-<topic>-key.md` | Correct options and explanations for every session quiz (one per lab) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## How to mark consistently

1. **Run the learner's `verify.sh` result first.** The automatic 60 points are not re-marked by hand. If
   `assignment-result.txt` is missing or older than the submitted files, ask for a fresh run.
2. **Mark the manual 40 points with the key's criteria table.** Each criterion has *Full*, *Partial* and
   *None* descriptors. Award the band that matches; do not invent half-points outside the table.
3. **Model answers are examples, not the only right answer.** Accept any answer that is technically
   correct, reasoned and evidenced. The "Must contain" column is what decides the marks.
4. **Evidence beats prose.** Where a criterion asks for evidence (pasted output, timestamps, `nc` results),
   an explanation without real output gets at most the *Partial* band.
5. **Moderation.** For each batch, two trainers mark the same three submissions independently and compare.
   A difference of more than 5 points on the manual part means the key needs a clarification — note it
   at the end of that key's file.
6. **Feedback.** Return at least one strength and one concrete improvement per manual criterion that did
   not get full marks.

**Grade bands (all assignments):** 85+ Excellent · 70–84 Good · 55–69 Pass · below 55 Resubmit once.
**Capstone bands:** 85+ Distinction · 70–84 Merit · 55–69 Pass · below 55 Resubmit once.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Academic integrity checks

- Identical incident reports, runbooks or design notes between learners (same wording, same typos) → talk
  to both before marking.
- Pasted output that cannot be real (wrong container IDs format, impossible timings, digests that do not
  exist in the registry) → ask the learner to reproduce it live.
- AI-assisted writing is allowed when the learner can explain every command and decision in a 2-minute
  conversation; it is not allowed to replace the evidence.
