# Quiz — Session 40: Argo CD Operations and Progressive Delivery

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Which `policy.csv` line lets the role `shop-developer` sync only the Application `shop-dev` of project `shop`?

- **A.** `g, role:shop-developer, shop/shop-dev`
- **B.** `p, role:shop-developer, projects, sync, shop, allow`
- **C.** `p, role:shop-developer, applications, sync, shop/shop-dev, allow`
- **D.** `p, shop-dev, applications, *, role:shop-developer, allow`

### Q2 · Apply

How did you check, without logging in as Ravi, whether he may sync `shop/shop-prod`?

- **A.** `argocd admin settings rbac can ravi sync applications shop/shop-prod -n argocd`
- **B.** `kubectl auth can-i sync applications --as ravi`
- **C.** `argocd app sync shop-prod --as ravi`
- **D.** Reading `argocd-secret`

### Q3 · Recall

Why did the CI pipeline get a **project role** token instead of the admin password?

- **A.** Project roles are faster
- **B.** The admin password can't be used from scripts
- **C.** Tokens never expire, which suits pipelines
- **D.** The token carries only the role's permissions (sync `shop-dev`) and expires; it can be revoked without touching anyone else

### Q4 · Analyse

After release v3.2.0, the image `3.2.0` is in GHCR, but Image Updater logs `Found 0 tags in registry` and `no newer version of image
found`. `allowTags` is `regexp:^v3[.]`. What's wrong?

- **A.** GHCR is rate-limiting the updater
- **B.** The image tags have no `v` (the workflow strips it from the Git tag), so the filter matches no image tag
- **C.** The semver constraint `3.x` excludes 3.2.0
- **D.** The Application isn't a Helm application

### Q5 · Recall

What does `writeBackConfig.method: git:secret:git-creds` with `pullRequest: github: {}` do?

- **A.** Changes the Application's parameters directly in the cluster
- **B.** Commits straight to `main` with the admin account
- **C.** Pushes a branch and opens a pull request on GitHub, using the token in Secret `git-creds`
- **D.** Sends the new tag to the GitHub Actions workflow

### Q6 · Apply

Which GitHub token did Image Updater get, and why not your `gh` login?

- **A.** A fine-grained token for **one** repository with Contents and Pull requests write, expiring in 7 days: a robot outside GitHub needs its own minimal credential
- **B.** A classic token with `repo` scope, so it works everywhere
- **C.** The `GITHUB_TOKEN` of GitHub Actions
- **D.** Your `gh` token, copied from `~/.config/gh`

### Q7 · Recall

In lab 0615's Rollout, with 5 replicas and no traffic router, what does `setWeight: 20` mean?

- **A.** 20 % of HTTP requests go to the canary, decided by Traefik
- **B.** The canary gets 20 % of the CPU
- **C.** The analysis needs 20 measurements
- **D.** 1 of the 5 pods runs the new version (the weight is the share of pods)

### Q8 · Analyse

The bad release (`FAULT_PERCENT=30`) ended `✖ Degraded`. Argo CD showed the Application `Synced` but `Degraded`. What should you do
next?

- **A.** Nothing: Argo Rollouts already changed Git back
- **B.** `git revert` the bad commit, so Git describes what should run again (the cluster was already back on stable)
- **C.** `argocd app rollback` to the previous revision
- **D.** Delete the Rollout so Argo CD recreates it

### Q9 · Analyse

Every release aborts, even harmless ones. The AnalysisRun phase is `Error` and every measurement value is `[]`. The query filters
on `target="api-canary"`. Why?

- **A.** Prometheus is down
- **B.** The canary really is failing
- **C.** No series has the label value `api-canary` (the probe exports `target="canary"`), so the query returns nothing and `result[0]` can't be evaluated
- **D.** `failureLimit` is too low

### Q10 · Recall

In which order did you remove the GitOps tools in lab 0615's cleanup, and why?

- **A.** CRDs first, then Helm releases, then Applications
- **B.** `kubectl delete namespace argocd` first: it deletes everything
- **C.** Helm releases first, then Applications
- **D.** Applications first (their finalizers need the controllers running), then the Helm releases, then the CRDs
