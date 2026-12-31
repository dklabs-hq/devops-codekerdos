# Answer Key — Mini Project 4: From Commit to Production on EC2, Through Every Gate

> 🔒 Trainer and grader use only. The lab itself contains every command and answer (Parts A–G, the Fix-it, the stretch); this key
> is about **running** it live and **grading** it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Before class (30 minutes)

- Run the whole project yourself once in a throwaway account or repository, so you've seen the console-output wait, the approval
  screen and the rollback log.
- Check that every learner's `devsecops` workflow is **green on `main`** and their GHCR image pulls anonymously (lab 0508, Step 4).
  Start-lab refuses to continue otherwise: fix those first (most common: Automatic Analysis back on in SonarQube Cloud, or a
  private package).
- Check credits: the project costs cents, but a learner whose account is at its limit can't launch an instance.
- Remind learners that **both** servers are terminated at the end of the session (Jenkins too).

## Running it live (≈ 120 minutes)

| Part | Time | Trainer focus |
|---|---|---|
| 0 · Start | 5 min | One deploy key per learner, never shared, never shown on screen |
| A · Server | 15 min | Explain the open port 22 honestly (Part A's table); learners should be able to say the four defences |
| B · Host key | 10 min | Make the comparison visible: console key = `ssh-keyscan` key. Ask "what if they differed?" (stop; someone is in the middle) |
| C · Secrets | 5 min | Show the environment's secrets page: the key is under **production**, not the repository |
| D · Workflow | 30 min | Walk through `deliver.yml` top to bottom on the projector before anyone pushes; then the `workflow_run` chain while checks run |
| E · Approve | 15 min | Everyone approves their own deployment; open one learner's site in the browser for the class |
| F · Fix-it | 20 min | Let the rollback happen before explaining. Ask: "what did customers see?" (nothing), "why did CI pass?" (drift) |
| G · Report | 10 min | The "how to roll back by hand" line must be an exact command |
| Cleanup | 10 min | Do it together on the projector; check `terminated` for **both** servers |

- **Parking lot:** while the first `devsecops` on `main` runs (5–8 minutes), discuss OIDC + SSM as the next step, or let fast
  learners start the stretch.
- **If GitHub Actions is slow** (queued runs), keep going with the explanation of `deploy.sh`; nothing in Parts A–C depends on it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Grading

`verify.sh` gives the 100 core points; the pass mark is 70. Spot-check with:

```bash
R="<owner>/ob-deals-api"
gh run list -R "$R" --workflow deliver.yml --limit 6 --json event,conclusion,createdAt --jq '.[] | "\(.createdAt) \(.event) \(.conclusion)"'
gh api "repos/$R/deployments?environment=production&per_page=5" --jq '.[] | "\(.created_at) \(.ref) \(.creator.login)"'
gh api "repos/$R/contents/deploy/compose.yaml" -H 'Accept: application/vnd.github.raw'
```

| Look for | Good sign | Red flag |
|---|---|---|
| `deliver.yml` trigger | `workflow_run` on `devsecops`, `if:` checking `success` and `push` | `on: push` with its own build (skips the gates) |
| Image tag | `sha-${RUN_SHA::7}` | `latest`, or a fresh `docker build` in deliver |
| SSH | `StrictHostKeyChecking yes` with `EC2_KNOWN_HOSTS` | `StrictHostKeyChecking=no` or `ssh-keyscan` inside the workflow |
| Secrets | `EC2_SSH_KEY` under the **production** environment | A repository secret |
| Rollback evidence | A failed `deliver` run whose log shows `↩ rolled back to sha-…`, then a green one | Only green runs (Fix-it skipped) |
| `mp4-report.md` | Real run URLs; an exact rollback command; a concrete improvement | Placeholders or generic text |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Common problems in class

| Symptom | Cause | Fix |
|---|---|---|
| Start-lab: `devsecops isn't green on main` | A gate is red on `main` (often SonarQube: Automatic Analysis, token, or timeout) | `gh run view <id> --log-failed` on the last `devsecops` run; fix, push an empty commit through a PR |
| The console-output loop waits over 5 minutes | Normal on some instances | Keep waiting; never fall back to `StrictHostKeyChecking=no` |
| `deliver` never starts | `deliver.yml` merged **after** the `devsecops` run on that commit | Merge any small PR (or `gh workflow run deliver.yml -f tag=sha-<HEAD>`) |
| `Host key verification failed` | The instance was replaced or stopped/started (new IP) | Redo Parts B and C |
| `unauthorized` on `docker compose pull` | GHCR package private | Lab 0508, Step 4 |
| Rollback didn't happen in the Fix-it | The first deploy never wrote `current-tag` (it failed before), so there's no previous tag | Deploy a good version first (Part E), then redo the Fix-it |
| Learner approved but the job still waits | They're not a required reviewer of **this** repository's environment | Lab 0507, Step 3 (`production-env.json` with their user ID) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Discussion questions for the wrap-up

1. Where exactly is the boundary between "continuous delivery" and "continuous deployment" in this pipeline?
2. What would change if Orbit Bazaar had three production servers behind a load balancer?
3. Which single change removes the most risk from this design? (Expected: OIDC + SSM instead of SSH and a stored key.)
4. What would you monitor during a release to decide automatically to roll back? (Bridge to Phase 8.)
