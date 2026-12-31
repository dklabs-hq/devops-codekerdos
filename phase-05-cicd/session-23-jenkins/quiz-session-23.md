# Quiz — Session 23: Jenkins Fundamentals

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

In Jenkins, what is an **executor**?

- **A.** A plugin that runs shell commands
- **B.** A slot on a node that runs one build at a time
- **C.** The user account Jenkins runs as
- **D.** The folder where a build checks out the code

### Q2 · Apply

A freestyle job imported from an old server fails at checkout with `ERROR: Couldn't find any revision to build`. The repository's
only branch is `main`. What do you check first?

- **A.** The Git plugin version
- **B.** Whether the repository is private
- **C.** The number of executors
- **D.** The job's **Branch Specifier** (for example `*/master` instead of `*/main`)

### Q3 · Recall

In lab 0501, why did you reach the Jenkins web UI through `ssh -L 8080:localhost:8080` instead of opening port 8080?

- **A.** So Jenkins is never reachable from the internet; only someone with the SSH key, from an allowed IP, gets in
- **B.** Because Jenkins can't use port 8080 on EC2
- **C.** Because browsers can't open HTTP pages on EC2
- **D.** Because the tunnel makes Jenkins faster

### Q4 · Analyse

A pipeline build is **UNSTABLE** (yellow) with one failed test, yet the Deploy stage ran and the bug is live. The Test stage reads
`sh '.venv/bin/python -m pytest --junitxml=reports/junit.xml || true'`. What happened?

- **A.** Jenkins ignores test failures by default
- **B.** The JUnit plugin deployed the build
- **C.** `|| true` made the test step exit 0, so the pipeline continued; `junit` in `post` only marked it unstable afterwards
- **D.** The Deploy stage ran before the Test stage

### Q5 · Recall

Inside `withCredentials([string(credentialsId: 'snyk-token', variable: 'SNYK_TOKEN')]) { … }`, which `sh` step is correct?

- **A.** `sh "snyk test --token ${SNYK_TOKEN}"`
- **B.** `sh 'snyk test --severity-threshold=high'` (the CLI reads `SNYK_TOKEN` from the environment)
- **C.** `sh "echo ${SNYK_TOKEN} > token.txt && snyk test"`
- **D.** `sh 'snyk auth $SNYK_TOKEN && cat ~/.config/configstore/snyk.json'`

### Q6 · Apply

You want every build to run on the agents labelled `linux` and **never** on the controller. What do you do?

- **A.** Set the built-in node's executors to 0 and use `agent { label 'linux' }` in the Jenkinsfile
- **B.** Use `agent any` and hope the agent is free
- **C.** Delete the built-in node
- **D.** Give the `jenkins` user `NOPASSWD: ALL` so builds can run anywhere

### Q7 · Analyse

The auditor, who should only read, can open **Manage Jenkins → Script Console**. What does that tell you?

- **A.** The Script Console is read-only for auditors
- **B.** The auditor's browser cached an admin page
- **C.** CSRF protection is off
- **D.** A role assigned to the auditor includes `Overall/Administer`, which is full control (and root on the controller)

### Q8 · Recall

What does the **System** scope on a Jenkins credential mean?

- **A.** Every job and every user can use it
- **B.** It's stored on the agent instead of the controller
- **C.** Only Jenkins itself can use it (for example to connect an agent); pipelines can't
- **D.** It expires when the system restarts

### Q9 · Apply

The build user `jenkins-agent` must restart the `ob-deals` service during Deploy. Which sudoers line is right?

- **A.** `jenkins-agent ALL=(root) NOPASSWD: /usr/bin/systemctl restart ob-deals`
- **B.** `jenkins-agent ALL=(ALL) NOPASSWD: ALL`
- **C.** `jenkins-agent ALL=(root) NOPASSWD: /usr/bin/systemctl`
- **D.** `%sudo ALL=(ALL) NOPASSWD: ALL`

### Q10 · Analyse

Why did lab 0502 use **Poll SCM** instead of a GitHub webhook?

- **A.** Webhooks only work with GitLab
- **B.** A webhook needs GitHub to reach Jenkins over the internet, and our Jenkins is deliberately unreachable
- **C.** Poll SCM starts builds faster than webhooks
- **D.** Webhooks need a paid GitHub plan
