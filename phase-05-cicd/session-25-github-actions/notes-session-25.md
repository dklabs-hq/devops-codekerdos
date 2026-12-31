# Session Notes — Session 25: GitHub Actions

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 5 · CI/CD Pipelines | 25 of 28 (3 of 6 in Phase 5) | [0506](0506-github-actions-workflows.md) · [0507](0507-secrets-environments-releases.md) · [CI/CD cheat sheet](../session-23-jenkins/cheatsheet-cicd.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

A GitHub Actions **workflow** is YAML in `.github/workflows/` that turns **events** into **jobs** on fresh runners; a **ruleset**
(branch protection) makes its summary check **required**, and **secrets, variables, environments** and **releases** decide what
each job may use, who must approve, and exactly which version ships.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:05 | Jenkins vs Actions, side by side |
| 0:05–1:05 | Lab [0506](0506-github-actions-workflows.md): first workflow, matrix and artifacts, the `ci-passed` gate, ruleset + auto-merge, a red PR blocked, the `.github/workflow/` Fix-it |
| 1:05–2:00 | Lab [0507](0507-secrets-environments-releases.md): read-only token, secrets and variables, staging and protected production, releases v1.0.0/v1.0.1, job permissions, the reversed-secret Fix-it |
| 2:00 | The [quiz](quiz-session-25.md) is homework |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Workflows

| Concept | What it means | Remember |
|---|---|---|
| **Workflow** | `.github/workflows/*.yml` | `workflows` with an **s**, or it never runs |
| **Event** (`on:`) | `push`, `pull_request`, `workflow_dispatch`, `release`, `workflow_run`, `schedule` | `pull_request_target` gets secrets: dangerous |
| **Job** | Steps on one fresh runner | Parallel unless `needs` |
| **Step** | `run:` (shell) or `uses:` (action@version) | Pin versions; ideally SHAs |
| **Matrix** | One job × many values | Quote versions: `"3.10"` |
| **Artifact** | Files kept from a run | `if: always()` to keep failing reports |
| **Expression** | `${{ … }}` filled in before the step | Never put untrusted values straight into `run:` |
| **Concurrency** | One run per group; cancel or queue older ones | Deploys: queue, never cancel |

![Anatomy of ci.yml](images/0506-actions-anatomy.svg)

### Gates and protection

| Concept | What it means | Remember |
|---|---|---|
| **Status check** | A job's result on a commit or PR | Name = the job's `name:` (or id) |
| **Required check** | A ruleset rule: merge only when green | Require one summary job with `if: always()` |
| **Skipped = passing** | A skipped required check counts as success | Why the summary job must always run |
| **Ruleset** | The modern **branch protection**: PR, checks, no force push, no deletion | Applies to admins too |
| **Auto-merge** | Merge by itself when requirements pass | `gh pr merge --squash --auto` |

### Secrets and environments

| Concept | What it means | Remember |
|---|---|---|
| **Secret** | Encrypted, write-only, masked as `***` | Masking hides the exact value only |
| **Variable** | Plain setting: `vars.NAME` | Per repository or per environment |
| **Environment** | Target with its own secrets/variables and rules | Required reviewers, branch/tag policies |
| **`GITHUB_TOKEN`** | Per-run token; `permissions:` decide its powers | Default read; grant per job |
| **Release** | Tag + notes; `on: release: types: [published]` | Production from tags `v*` only |
| **Leaked secret** | Contain → remove → rotate | Public repo logs are public |

![Secrets and environments](images/0507-secrets-environments.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `gh run list / watch / view --log-failed / download` | Follow and inspect runs |
| `gh workflow run ci.yml --ref main` · `gh workflow list` | Manual run · which workflows GitHub knows |
| `gh repo edit --enable-auto-merge --delete-branch-on-merge` | Repository settings for a PR flow |
| `gh api -X POST repos/O/R/rulesets --input ruleset.json` | Protect `main` with required checks |
| `gh pr create --fill && gh pr merge --squash --auto` · `gh pr checks --watch` | PR that merges itself when green |
| `gh api -X PUT repos/O/R/actions/permissions/workflow -f default_workflow_permissions=read` | Read-only `GITHUB_TOKEN` by default |
| `gh secret set N [--env E]` · `gh variable set N --body V [--env E]` | Secrets and variables |
| `gh api -X PUT repos/O/R/environments/production --input env.json` | Environment with reviewers and policies |
| `gh release create v1.0.0 --target main --generate-notes` | Publish a release |
| `gh run delete <id>` | Delete a run and its logs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| `.github/workflow/ci.yml` | Silently never runs | `.github/workflows/` |
| Requiring a check that gets skipped | Red PRs merge | A summary job with `if: always()` |
| `permissions: write-all` | Any step can push, delete, publish | `contents: read` + per-job grants |
| `echo "${{ secrets.X }}"` / printing parts of a secret | Masking can be bypassed | Pass via `env:`, never print |
| Production deploy from any branch | Unreviewed code in production | Branch/tag policy + reviewers |
| Deleting the log after a leak and stopping there | Someone may have copied it | Rotate at the provider |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Actions pinned by SHA, allowed by an organization list, updated by Dependabot.
- Reusable workflows hold the standard CI; repositories call them.
- Cloud access with OIDC (no stored keys); production environments approved by a team.
- Merge queues keep `main` green on busy repositories.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Explaining a Failed Workflow

**Try it** with the red run of your OB-5063 PR:

```bash
gh run view <run-id> --log-failed | tail -30 > /tmp/failed.txt
```

```text
This is the failing part of a GitHub Actions log. In two sentences: which test failed, why, and what change fixes it?
```

**Prove it:** the right answer points at `discount must be between 0 and 90 percent` and the `95` in `app/deals.py`. Typical AI
errors: suggesting `continue-on-error: true` or lowering the check. A fix that removes a gate isn't a fix.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Explain workflow, job, step, runner and action.
2. How do you run tests on several language versions? How do you order jobs?
3. How do you make sure nobody can merge a PR with failing tests?
4. Why might a required status check be "passing" when the tests failed?
5. Secrets vs variables vs environment secrets: when do you use each?
6. What does `permissions:` do, and what should the default be?
7. How would you deploy to production only from release tags, with approval?
8. A secret appeared in a public workflow log. What do you do?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [GitHub Actions documentation](https://docs.github.com/en/actions) · [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [Managing environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments) · [About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 26 — **DevSecOps with GitHub Actions**: the same gates as Jenkins, SARIF in code scanning, kind and GHCR.
