# Quiz — Session 18: Mini Project 2 and Phase 3 Review

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Analyse

The sentiment page shows *Failed to fetch*, while `curl -X POST <api>/sentiment` returns `200`. The browser console mentions CORS.
What's the cause?

- **A.** The Lambda function is broken
- **B.** The API's allowed origin doesn't match the page's origin (scheme, host and port must match exactly)
- **C.** The bucket policy is wrong
- **D.** Bedrock is down

### Q2 · Recall

Why does a JSON `POST` from the page trigger an `OPTIONS` request first?

- **A.** It's a CORS **preflight**: the browser asks the API whether this origin may send that method and headers
- **B.** API Gateway always sends two requests
- **C.** Lambda needs a warm-up call
- **D.** S3 requires it

### Q3 · Apply

Which role policy is least-privilege for the sentiment function?

- **A.** `AdministratorAccess`
- **B.** `bedrock:*` on `*`
- **C.** `bedrock:InvokeModel` on the one model's ARN, `comprehend:DetectSentiment`, plus the basic logging policy
- **D.** `s3:*` and `bedrock:*`

### Q4 · Analyse

With `ENGINE=comprehend` on a Free plan account, every review returns `503`, and the `ob-reviews-5xx` alarm emails you. Is the system
working as designed?

- **A.** No: the function should crash instead
- **B.** No: the alarm should never fire
- **C.** No: it should return `200` with an empty sentiment
- **D.** Yes: the engine refused, the function failed safely with a clean `503` and a log line, and monitoring caught it

### Q5 · Recall

What does stage throttling (burst 10, rate 5) do?

- **A.** Requests beyond the limits get `429 Too Many Requests`, protecting the function and the bill
- **B.** It makes the function faster
- **C.** It blocks other origins
- **D.** It encrypts requests

### Q6 · Apply

A customer pastes a 5,000-character review. What should the API answer, and why?

- **A.** `200` with a sentiment: bigger is better
- **B.** `503`
- **C.** `400`: input is validated (1–1000 characters) **before** calling the AI service, protecting cost and the model
- **D.** `404`

### Q7 · Analyse

In the assignment, the requirement says "must survive the loss of one Availability Zone". Which design meets it for the database?

- **A.** RDS single-AZ with daily snapshots
- **B.** RDS Multi-AZ, with subnets in two AZs in the DB subnet group
- **C.** PostgreSQL on one EC2 instance
- **D.** A read replica in the same AZ

### Q8 · Recall

Which is **not** a reason to put the RDS database in private subnets with no public access?

- **A.** It can't be reached from the internet even if a security group is misconfigured
- **B.** It reduces the attack surface
- **C.** It keeps the data tier reachable only from the web tier
- **D.** It makes queries run faster

### Q9 · Apply

Your design must stay under US$150 a month. Which line most often blows such a budget unexpectedly?

- **A.** IAM roles
- **B.** NAT gateways (hourly charge per AZ plus data processing)
- **C.** Security groups
- **D.** Route tables

### Q10 · Analyse

An interviewer asks: "Why did you choose RDS Multi-AZ instead of a read replica?" Which answer is best?

- **A.** "Because it's newer"
- **B.** "Read replicas are always cheaper, so I didn't consider them"
- **C.** "AWS recommends Multi-AZ for everything"
- **D.** "The requirement was surviving an AZ failure with automatic failover; Multi-AZ gives a synchronous standby. A read replica scales reads but isn't automatic failover"

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
