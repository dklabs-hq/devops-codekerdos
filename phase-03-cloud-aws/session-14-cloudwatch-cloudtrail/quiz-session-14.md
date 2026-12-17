# Quiz — Session 14: Monitoring With CloudWatch and CloudTrail

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Which of these does EC2 **not** send to CloudWatch by itself (you need the CloudWatch agent)?

- **A.** CPU utilisation
- **B.** Network in and out
- **C.** Status check results
- **D.** Memory used percentage

### Q2 · Analyse

An alarm has stayed in `INSUFFICIENT_DATA` for a week. The server runs fine and the agent sends metrics. What's the most likely cause?

- **A.** The alarm points at a metric that doesn't exist: wrong namespace, name or dimension
- **B.** The threshold is too high
- **C.** SNS is down
- **D.** The server is too quiet

### Q3 · Recall

What does `aws cloudwatch set-alarm-state --state-value ALARM` do?

- **A.** Permanently disables the alarm
- **B.** Forces the alarm into `ALARM` once, to test that notifications arrive; the next evaluation sets the real state
- **C.** Deletes the alarm's history
- **D.** Changes the threshold

### Q4 · Apply

You want an email whenever the shop returns 5 or more server errors in a minute. The errors are in the nginx access log, which goes to
CloudWatch Logs. What do you build?

- **A.** A CPU alarm
- **B.** A dashboard only
- **C.** A metric filter matching 5xx lines → a metric, an alarm on it (Sum ≥ 5 per minute), and an SNS email subscription
- **D.** A trail

### Q5 · Recall

Why set a retention period on log groups?

- **A.** Without one, logs are kept (and billed) forever
- **B.** Without one, logs are deleted after a day
- **C.** It makes queries faster
- **D.** It encrypts the logs

### Q6 · Apply

You create a metric filter for 5xx errors at 10:15. There were 50 errors at 10:00. What does the metric show for 10:00?

- **A.** 50
- **B.** Nothing: metric filters only count log lines that arrive after the filter exists
- **C.** An error
- **D.** 0, and an alarm fires

### Q7 · Recall

What's the difference between CloudWatch and CloudTrail?

- **A.** They're the same service
- **B.** CloudTrail stores metrics, CloudWatch stores API calls
- **C.** CloudWatch only works with EC2
- **D.** CloudWatch monitors systems (metrics, logs, alarms); CloudTrail records API activity in the account (who did what)

### Q8 · Analyse

You search event history in `ap-south-1` for `CreateRole` and find nothing, though a role was created an hour ago. Why?

- **A.** IAM is a global service: its events are recorded in `us-east-1`
- **B.** CloudTrail doesn't record IAM calls
- **C.** Event history only keeps one hour
- **D.** The role was created from the console, which isn't logged

### Q9 · Apply

A CloudTrail event shows `userIdentity.arn: arn:aws:sts::<acct>:assumed-role/ob-contractor/ravi.contractor`. What does it tell you?

- **A.** The root user made the call
- **B.** Someone used the IAM user `ravi.contractor`
- **C.** The call was made with temporary credentials from the role `ob-contractor`, in a session named `ravi.contractor`
- **D.** The call failed

### Q10 · Analyse

Why create a trail when event history is free and always on?

- **A.** Event history doesn't show who made a call
- **B.** A trail keeps events beyond 90 days, from every Region, in your own S3 bucket, with validation that proves nothing was changed
- **C.** Trails make API calls faster
- **D.** Event history costs money after the first month

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
