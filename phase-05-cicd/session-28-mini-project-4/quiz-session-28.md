# Quiz — Session 28: Mini Project 4 · Phase 5 Wrap-up

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What does `on: workflow_run: workflows: [devsecops] types: [completed] branches: [main]` do?

- **A.** Runs `devsecops` after this workflow
- **B.** Runs this workflow on every pull request
- **C.** Starts this workflow when a `devsecops` run on `main` finishes (the job still has to check that it succeeded)
- **D.** Merges `devsecops` into `main`

### Q2 · Apply

Which image should `deliver.yml` deploy after a successful `devsecops` run?

- **A.** `ghcr.io/<owner>/ob-deals-api:sha-<first 7 characters of the run's head_sha>`, the one that run built and scanned
- **B.** `ghcr.io/<owner>/ob-deals-api:latest`
- **C.** A new image built inside `deliver.yml`
- **D.** The image on the server, restarted

### Q3 · Analyse

Ravi's release passed tests, all scans, the container smoke test and the kind deployment, but crashed on the production server
with `KeyError: 'DEALS_CURRENCY'`. Why?

- **A.** The production server has a different Python version
- **B.** GHCR served a corrupted image
- **C.** The kind cluster was misconfigured
- **D.** Configuration drift: the new required variable was added to the CI smoke test and the kind manifest, but not to production's `deploy/compose.yaml`

### Q4 · Recall

Where did you get the **trusted** copy of the production server's SSH host key?

- **A.** From the first `ssh` prompt, by typing `yes`
- **B.** From the EC2 instance's console output, which cloud-init prints and only your AWS account can read
- **C.** From `ssh-keyscan` alone
- **D.** From GitHub

### Q5 · Apply

Version `sha-4c1d2e9` is live and you need yesterday's `sha-9a8b7c6` back now. What do you run?

- **A.** `gh workflow run deliver.yml --ref main -f tag=sha-9a8b7c6`, then approve the production deployment
- **B.** `git revert` everything since yesterday and wait for the gates
- **C.** SSH to the server and edit files by hand
- **D.** Delete the GHCR package

### Q6 · Analyse

Why is `EC2_SSH_KEY` an **environment** secret of `production` instead of a repository secret?

- **A.** Repository secrets can't hold SSH keys
- **B.** It's cheaper
- **C.** Only jobs that declare `environment: production` receive it, and only after the required reviewer approves and the branch policy allows it; CI and PR jobs never see it
- **D.** Environment secrets never expire

### Q7 · Recall

`deliver.yml` uses `concurrency: { group: deliver-production, cancel-in-progress: false }`. Why `false`?

- **A.** To deploy faster
- **B.** So two deployments never overlap and a deployment in progress is never killed halfway
- **C.** Because `true` isn't allowed for environments
- **D.** To save Actions minutes

### Q8 · Apply

What should `deploy.sh`'s health check verify before keeping a release?

- **A.** That port 80 accepts connections
- **B.** That `docker compose up` exited with 0
- **C.** That the server's CPU is low
- **D.** That `/health` answers **and** reports the **new** version tag

### Q9 · Recall

In Mini Project 4, port 22 is open to `0.0.0.0/0`. Why, and what keeps it acceptable for the lab?

- **A.** It's required by Docker Compose
- **B.** It isn't acceptable; the lab should use your IP only
- **C.** GitHub's runners use thousands of changing addresses; key-only login, a dedicated `deploy` user and key, an environment-scoped secret and a pinned host key keep it acceptable (OIDC + SSM would remove it)
- **D.** SSH is encrypted, so open ports don't matter

### Q10 · Analyse

Is Mini Project 4 continuous **delivery** or continuous **deployment**?

- **A.** Continuous delivery: every green build of `main` is ready and deployed automatically up to the approval, and a person approves production
- **B.** Continuous deployment: nothing needs approval
- **C.** Neither: it has no tests
- **D.** Both are the same thing
