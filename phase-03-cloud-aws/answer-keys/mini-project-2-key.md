# Answer Key — Mini Project 2: Review Sentiment for Orbit Bazaar

> 🔒 Trainer and grader use only. The lab itself contains the full reference build (catch-up blocks, Part E answers and both
> extension answers); this key is about **running** it and **grading** it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Before class (15 minutes, trainer account)

- Build the whole project once on a **Paid** plan account so you can demonstrate `ENGINE=comprehend` with real scores in Part D.
- Check Nova Micro answers in `us-east-1` from your account: `aws bedrock-runtime converse --region us-east-1 --model-id
  amazon.nova-micro-v1:0 --messages '[{"role":"user","content":[{"text":"hi"}]}]' --query 'output.message.content[0].text'`.
- Ask learners to finish labs 0315 and 0316 Cleanups first: leftover roles named `ob-stock-role` don't clash, but leftover APIs confuse
  the console.

## Running the live build (≈ 75 minutes)

| Part | Time | Trainer focus |
|---|---|---|
| Step 0 | 3 min | Everyone at `READY`; point out that the front end is given: the project is the cloud side |
| A · Function | 20 min | Type `app.py` slowly on the shared screen; stop at `with_bedrock` to explain **validating AI output**, and at the `except` to explain the 503 + log line. Then the role: one model ARN, read the JSON aloud |
| B · API | 15 min | Draw two origins on the board before running anything; run the two preflights and compare the headers |
| C · Website | 10 min | First visible win: everyone pastes the three reviews in the browser. Celebrate it |
| D · Engines + alarm | 15 min | On Free plan accounts the Comprehend switch produces 503s and the alarm fires: this is the lesson, not a failure. Demo the Paid-plan result from your account |
| E · Fix-it | 10 min | Make everyone open F12 and **see** the CORS error before reading the answer |

- Parking lot: learners more than one part behind use the catch-up block for `app.py` only; everything else they type.
- Before each part, ask two learners to read their last output aloud.
- If Bedrock throttles a new account (`Too many tokens per day`), pair that learner with a neighbour for Part C and let them finish at home.

## Grading the homework rebuild

| Item | Points | Source |
|---|---|---|
| `verify-result.txt` core score from the **rebuild** | 0–100 → scaled to 70 | `verify.sh` |
| Extension working (batch or history) | 10 | `verify.sh` stretch line, or a screenshot |
| `incident.md` quality (exact origin mismatch named) | 5 | By hand |
| The three reflection lines (where they peeked, extension, one production change) | 15 | By hand: an honest "I peeked at the CORS JSON" earns full marks; a vague answer half |

**Pass mark:** 60 / 100.

## Common problems and quick fixes

| Problem | Cause | Fix |
|---|---|---|
| Every call `503` with `engine: bedrock` | Role policy ARN Region/model doesn't match env vars; or a daily token quota | `aws logs tail /aws/lambda/ob-sentiment`; regenerate `sentiment-policy.json` after `source env.sh` |
| Page says `Failed to fetch` straight after Part C | `cors.json` written before `env.sh` was sourced (empty origin) | `cat cors.json`; recreate it; `update-api --cors-configuration file://cors.json` |
| `GET … 404` confusion | Learners open the API URL in the browser (a GET) | Only `POST /sentiment` exists: that's correct |
| Alarm never leaves `INSUFFICIENT_DATA` | No requests yet in the metric's window, or wrong `ApiId` | Send a few requests; `describe-alarms … Dimensions` |
| `ResourceConflictException` on updates | Code and configuration changed back to back | `aws lambda wait function-updated-v2` between changes |

## What good answers to "one change before real customers" look like

Authentication on the API (Cognito / JWT authorizer), CloudFront + HTTPS with the CORS origin updated, WAF rate rules, a labelled test
set to measure accuracy before choosing the engine, structured logs without the review text (privacy), cost alarms on Bedrock usage,
Terraform/SAM so the CORS origin and the front end are deployed together.
