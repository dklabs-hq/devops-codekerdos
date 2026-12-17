# Quiz — Session 1: What DevOps Is, and Why It Matters

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Which statement describes DevOps best?

- **A.** A tool that automates deployments
- **B.** A job title for people who manage servers
- **C.** A way of working where one team owns a change from idea to customers, with automation and fast feedback
- **D.** A faster version of the waterfall process with more testers

### Q2 · Recall

Which pair of DORA metrics measures **stability**?

- **A.** Deployment frequency and lead time for changes
- **B.** Change failure rate and time to restore
- **C.** Lead time for changes and change failure rate
- **D.** Uptime and number of servers

### Q3 · Apply

In lab 0101 the traditional team's lead time was **63 days**, although writing a change takes hours.
Where did most of that time go?

- **A.** Writing the code
- **B.** Running the automated tests
- **C.** Waiting: for the next quarterly release and in hand-offs between teams
- **D.** Restoring failed releases

### Q4 · Analyse

The DevOps team in lab 0101 released **90 times more often** than the traditional team, yet its change
failure rate was far lower. What is the main reason?

- **A.** It had better developers who wrote fewer bugs
- **B.** Each release was small and every change was tested automatically, so fewer bugs escaped and each failure was easy to undo
- **C.** It skipped testing to release faster
- **D.** The simulator gave it fewer changes per day

### Q5 · Recall

What does the **"wall of confusion"** describe?

- **A.** Dev wants change, Ops wants stability, and each throws work over to the other without shared ownership
- **B.** A firewall between the office network and the servers
- **C.** Confusing error messages in Linux
- **D.** The wall chart where tickets are planned

### Q6 · Apply

You type `release-sim.sh devops` in the lab folder and get `command not found`, although the file is
there. Why?

- **A.** The file is corrupted
- **B.** Bash is not installed
- **C.** The script needs `sudo`
- **D.** The shell doesn't look in the current folder; you must type `./release-sim.sh`

### Q7 · Apply

A colleague says: "We'll do DevOps by buying Jenkins and Kubernetes." What's the best reply?

- **A.** "Good plan, those are the DevOps tools."
- **B.** "We also need Terraform first."
- **C.** "Tools help, but DevOps starts with culture: shared ownership, small batches and feedback. Tools without that change little."
- **D.** "DevOps doesn't use tools."

### Q8 · Recall

What does **CALMS** stand for?

- **A.** Culture, Automation, Lean, Measurement, Sharing
- **B.** Code, Automation, Logging, Monitoring, Security
- **C.** Cloud, Agile, Linux, Monitoring, Scripting
- **D.** Culture, AWS, Lean, Metrics, Servers

### Q9 · Analyse

Orbit Bazaar releases monthly instead of quarterly but keeps its 18 days of hand-offs and manual
testing (lab 0101, Step 6). What happens to **lead time**?

- **A.** It drops below one day
- **B.** It improves (63 → 33 days) but can never go below the 18 days of hand-offs
- **C.** It gets worse, because releases are more frequent
- **D.** It stays exactly the same

### Q10 · Analyse

After an outage, a manager wants to find out who made the mistake and give them a warning. Why do
DevOps teams prefer a **blameless** review?

- **A.** Because nobody is ever responsible for anything
- **B.** Because reviews take too long
- **C.** Because outages are always caused by tools, not people
- **D.** Because blame makes people hide problems; fixing the system (tests, checks, automation) stops the same mistake from happening again

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
