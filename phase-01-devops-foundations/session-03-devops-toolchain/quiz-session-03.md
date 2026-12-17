# Quiz — Session 3: The DevOps Toolchain

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Which problem does **Git** solve?

- **A.** Apps behave differently on different machines
- **B.** Losing track of changes: who changed what, when and why, and how to undo it
- **C.** Crashed apps are not restarted
- **D.** Buying servers takes weeks

### Q2 · Apply

You edited `site/index.html` and ran `git commit -m "new banner"`. Git prints `no changes added to
commit`. What's wrong?

- **A.** The change wasn't staged; run `git add site/index.html` first
- **B.** The commit message is too short
- **C.** The repository is corrupted
- **D.** You must run `git init` again

### Q3 · Recall

What does a CI server such as **Jenkins** do?

- **A.** Stores the code history
- **B.** Rents servers in the cloud
- **C.** Builds and tests every change automatically, and records whether each build passed or failed
- **D.** Packages apps with their dependencies

### Q4 · Analyse

In lab 0103, the commit with a `TODO` was recorded, but CI marked build #2 **FAILED**. What is the right
way to fix it?

- **A.** Delete the `.git` folder and start again
- **B.** Edit `ci.log` so build #2 shows PASSED
- **C.** Turn off the hook so it stops failing
- **D.** Fix the code and make a new commit; CI tests it, and build #3 passes

### Q5 · Recall

Which tool's main idea is **"package the app with everything it needs, so it runs the same everywhere"**?

- **A.** Docker
- **B.** Terraform
- **C.** Git
- **D.** Jenkins

### Q6 · Apply

In lab 0104 the web server crashed and came back within seconds without anyone doing anything. Which
tool is built on this idea, at large scale?

- **A.** Terraform
- **B.** Kubernetes, which keeps the desired number of healthy copies running and restarts failed ones
- **C.** Git
- **D.** AWS S3

### Q7 · Analyse

A teammate ran `./apply.sh --auto-approve` after editing `desired-state.txt`, and a server was
destroyed. What rule would have prevented it?

- **A.** Never use Infrastructure as Code
- **B.** Always create servers by hand
- **C.** Always read the plan before applying, and don't skip the approval step
- **D.** Run `apply` twice

### Q8 · Recall

What does **idempotent** mean for a tool like Terraform?

- **A.** It runs faster the second time
- **B.** Running it again changes nothing when reality already matches the code
- **C.** It can only run once
- **D.** It deletes everything and recreates it each time

### Q9 · Analyse

Someone created a server by hand in the cloud console. Next morning, `plan` wants to destroy it. What
is this mismatch called, and what is the right response?

- **A.** A bug in Terraform; ignore the plan
- **B.** A conflict; delete the Terraform code
- **C.** A merge; commit it with Git
- **D.** Drift: decide whether the server is needed; if yes, add it to the code, if not, let apply remove it

### Q10 · Analyse

Why does almost every DevOps tool (Jenkins agents, Docker containers, Kubernetes nodes, most cloud
servers) run on **Linux**?

- **A.** Linux is free, stable and fully scriptable, so it can be automated at any scale
- **B.** Linux has the best graphical interface
- **C.** Other systems can't connect to the internet
- **D.** Linux is the only system that supports Git

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
