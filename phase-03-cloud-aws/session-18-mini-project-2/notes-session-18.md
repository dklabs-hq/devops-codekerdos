# Session Notes — Session 18: Mini Project 2 and the Phase 3 Wrap-Up

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 3 · Cloud Fundamentals: AWS | 18 of 18 (10 of 10 in Phase 3) | 🏗️ [0317 Mini Project 2](0317-mini-project-2-sentiment-site.md) (built live) · 📝 [Assignment: two-tier architecture](assignment-phase-3-two-tier-architecture.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Everything from Phase 3 in one system (an S3 website calling a throttled, CORS-protected API that runs a least-privilege Lambda asking
an AI service, watched by an alarm), and then the skill Cloud Engineer interviews test most: designing a two-tier architecture on paper
and defending every choice.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–1:15 | **Mini Project 2**, built live: Parts A (function) → B (API) → C (website) → D (engines + alarm) → E (CORS Fix-it) |
| 1:15–1:40 | The [assignment](assignment-phase-3-two-tier-architecture.md): read the Kirana Express brief together, sketch the diagram on the board, start `network-plan.csv` |
| 1:40–2:00 | Phase 3 recap, the job-ready checklist below, Cleanup; the [quiz](quiz-session-18.md) is homework |

> 🏠 **Homework:** rebuild Mini Project 2 from a blank folder plus one extension, run `verify.sh`; finish the assignment and run
> `check.sh`. Both before Phase 4 starts.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Serverless web app** | S3 front end + HTTP API + Lambda + managed services | No servers, near-zero idle cost |
| **Input and output validation** | Check the request before the expensive call, check the AI's answer after | `400` for bad input, `503` for engine failures |
| **Engine switch** | `ENGINE=bedrock` or `comprehend`, one environment variable | Swap providers without touching clients |
| **CORS** | The browser asks the API (preflight) whether this page's origin may read the answer | Origin = scheme + host + port; `curl` ignores CORS |
| **Throttling** | Burst and rate limits per stage | Protects the function and your credits (`429`) |
| **API 5xx alarm** | `AWS/ApiGateway 5xx` by `ApiId` → SNS | Catches engine failures handled as `503` |
| **Architecture document** | Requirements → design → network plan → SG matrix → data/DR → monitoring → cost → trade-offs | Every choice tied to a requirement |

![Mini Project 2 architecture](images/0317-mp2-architecture.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗺️ Phase 3 in One Table

| Session | You can now… | Lab evidence |
|---|---|---|
| 9 | Secure an account; write and prove least-privilege IAM | 0301, 0302 |
| 10 | Launch servers from script; firewall them; manage them without SSH; troubleshoot them | 0303, 0304 |
| 11 | Store, protect, version, age and share data in S3; host a website | 0305, 0306 |
| 12 | Design and build a VPC and a two-tier network | 0307, 0308 |
| 13 | Run a private managed database and recover it to any second | 0309, 0310 |
| 14 | Monitor, alert, search logs, and investigate who did what | 0311, 0312 |
| 15 | Back up by policy and prove recovery with a timed drill | 0313 |
| 16 | Find waste, cut costs, tear down safely | 0314 |
| 17 | Build serverless APIs and use AWS AI services responsibly | 0315, 0316 |
| 18 | Put it all together; design an architecture for a client | 0317, assignment |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Cloud Engineer: Job-Ready Checklist

The program's goal for Phase 3 is that you can **apply for Cloud Engineer roles now**. Turn your labs into evidence:

**Résumé bullets** (rewrite them in your own words, with your numbers):

- Secured a new AWS account (root MFA, least-privilege IAM groups, no long-lived keys, budgets) and proved permissions
  with the IAM policy simulator.
- Built a two-AZ VPC (public/private subnets, route tables, chained security groups) and a private, encrypted RDS PostgreSQL database
  whose password is managed by Secrets Manager.
- Ran a timed disaster-recovery drill with AWS Backup and RDS point-in-time restore, measuring RPO and RTO and fixing the runbook.
- Set up CloudWatch metrics, log metric filters, alarms with SNS and a dashboard; investigated a security change with CloudTrail.
- Wrote a read-only waste report in Bash and the AWS CLI; tore down a VPC and documented cost levers (right-sizing, Savings Plans, Spot).
- Built a serverless sentiment-analysis app (S3, API Gateway, Lambda, Bedrock/Comprehend) with input/output validation, CORS and
  throttling.

**Portfolio:** a public GitHub repository with your `cloud-ladder.sh`, `waste-finder.sh`, the Mini Project 2 code (no account IDs, no
URLs that stay live) and a cleaned-up copy of your assignment document.

**Certification (optional, recommended):** AWS Certified Cloud Practitioner now; AWS Certified Solutions Architect – Associate after the
Terraform and monitoring phases.

**Interview drill:** every lab's 💬 questions in Sessions 9–18 notes, plus "design an architecture for…" using your assignment as the
model answer.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `aws apigatewayv2 create-api --cors-configuration file://cors.json` · `update-api --cors-configuration …` | CORS on an HTTP API |
| `aws apigatewayv2 create-stage --default-route-settings ThrottlingBurstLimit=10,ThrottlingRateLimit=5` | Throttling |
| `curl -si -X OPTIONS <url> -H "Origin: …" -H 'Access-Control-Request-Method: POST'` | Replay a browser's preflight |
| `aws lambda update-function-configuration --environment "Variables={ENGINE=…}"` | Swap the AI engine |
| `aws cloudwatch put-metric-alarm --namespace AWS/ApiGateway --metric-name 5xx --dimensions Name=ApiId,Value=…` | Alarm on API errors |
| `python3 -c "import ipaddress …"` | Check the assignment's CIDR plan |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| `AllowOrigins: ["*"]` | Any website can spend your credits through visitors' browsers | Your site's exact origin |
| Testing CORS with `curl` POSTs only | "It works" while browsers fail | Replay the preflight; open F12 |
| Returning raw model text to clients | Broken JSON, invented labels | Parse and validate; `503` on bad output |
| `bedrock:*` on `*` in the role | A bug could run expensive models | One action, one model ARN |
| An architecture document listing services without reasons | Fails interviews and reviews | Tie each choice to a requirement; state trade-offs |
| Forgetting NAT gateway and public IPv4 costs in an estimate | Budget blown in month one | Use the Pricing Calculator for every line |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** use AI as a **reviewer** of your architecture, then check its review against the requirements.

**Try it:** paste your assignment's `architecture.md` (no account IDs or real names) with this prompt:

```text
You are a senior AWS solutions architect. Review this two-tier design against its requirements K1–K10. List the three biggest risks,
any requirement it fails, and any cost line that looks wrong. Be specific and brief.
```

**Prove it:** for each point the AI makes, find the requirement (K1–K10) it refers to and decide yourself whether it's right. Run
`check.sh` again after any change.

**What to look for:** AI reviewers are good at spotting missing pieces (no WAF, single-AZ, no alarms on the database). They're weak on
**your constraints**: they often recommend NAT gateways, multi-Region or Aurora without noticing the US$150 budget, and their prices are
frequently out of date.

**Takeaway:** an AI review is a checklist generator; the requirements and the calculator are the judges.

> Follow the [AI guidelines](../../ai-guidelines.md).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Walk me through a serverless web application on AWS, from the browser to the database or AI service.
2. What is CORS, why does the browser enforce it, and how do you configure it on API Gateway?
3. How do you protect a public API from abuse and runaway cost?
4. How do you make an AI-backed endpoint reliable?
5. Design a highly available two-tier web application on AWS within a tight budget. What would you give up first?
6. How do you estimate the monthly cost of an architecture?
7. Which AWS services did you use in Phase 3, and what problem does each solve?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) · [AWS Pricing Calculator](https://calculator.aws/)
- [CORS for HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html) · [AWS Architecture Center](https://aws.amazon.com/architecture/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next phase:** Phase 4 — Git & Source Control: branching, pull requests and code review, with AI-written commit messages checked by
humans.
