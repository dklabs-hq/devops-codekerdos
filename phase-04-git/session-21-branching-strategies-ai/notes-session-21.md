# Session Notes — Session 21: Branching Strategies and AI Insight

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 4 · Git & Source Control | 21 of 22 (3 of 4 in Phase 4) | [0405](0405-branching-strategies.md) · [0406](0406-ai-assisted-git.md) · [Git cheat sheet](../session-19-git-core/cheatsheet-git.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

A branching strategy is the team's contract for how work flows to production: GitFlow for versioned releases with hotfixes, GitHub Flow and
trunk-based development for continuous delivery. AI can write commit messages, review PRs and generate YAML, but only with guardrails:
nothing secret goes in, every claim that comes out is verified, and tools enforce the rules.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:05 | Three strategies on one slide: who uses which, and why |
| 0:05–1:00 | Lab [0405](0405-branching-strategies.md): a GitFlow cycle on the mobile app, trunk-based with a feature flag and a release on the storefront, choosing for four teams, the lost-hotfix Fix-it |
| 1:00–1:55 | Lab [0406](0406-ai-assisted-git.md) (the **AI Insight** session): commit-msg hook, secret guard, AI commit message, AI PR review, AI-generated workflow, the issue-form Fix-it |
| 1:55–2:00 | Wrap-up: next session is Mini Project 3 in groups of three; form your groups now. The [quiz](quiz-session-21.md) is homework |

> 👥 **Before Session 22:** groups of three, roles decided (Maintainer, Developer 2, Developer 3), GitHub usernames exchanged.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Branching strategies

| Concept | What it means | Remember |
|---|---|---|
| **GitFlow** | `main` (production, tagged) + `develop` (next release); `feature/*`, `release/x.y.z`, `hotfix/x.y.z` | Versioned apps, several live versions |
| **Release branch** | Frozen copy for QA and the store; only fixes | Merged to `main` (tag) **and** back to `develop` |
| **Hotfix branch** | From the production tag; to `main` + tag, then to `develop` or the open release | Forgetting the back-merge = regression |
| **`--no-ff`** | Always a merge commit | Features stay visible; easy to revert as a unit |
| **GitHub Flow** | `main` + short PR branches; deploy after merge | One live version |
| **Trunk-based** | Tiny branches (hours), many merges a day, **feature flags**, tags as snapshots | Needs strong automated tests |
| **SemVer** | MAJOR.MINOR.PATCH | Annotated tags `vX.Y.Z` |
| **Is the fix in?** | `git merge-base --is-ancestor A B` · `git log B..A` | Proof, not memory |

![Branching strategies](images/0405-branching-strategies.svg)

### AI in the Git workflow

| Use | Guardrail | Catches |
|---|---|---|
| Commit messages | `git diff --staged --stat` check + `commit-msg` hook (Conventional Commits) | Invented tests, wrong type, junk messages |
| PR review | Prove each point (a one-line test, `grep`); add the business question | Hallucinated issues; missing context |
| YAML | Validator + GitHub actually running it | `3.10` → `3.1`, outdated actions, invalid keys |
| Every input | `ai-diff.sh` refuses secrets | Keys pasted into AI tools |

![AI guardrails](images/0406-ai-guardrails.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `git switch -c develop main` · `git merge --no-ff --no-edit feature/…` | GitFlow's integration branch and feature merges |
| `git switch -c release/1.4.0 develop` · `git tag -a v1.4.0 -m "Release 1.4.0"` | Cut a release, tag it |
| `git switch -c hotfix/1.4.1 v1.4.0` | Hotfix from the production tag |
| `git merge-base --is-ancestor v2.3.1 release/2.4.0` · `git log release/2.4.0..v2.3.1` | Is the fix in? What's missing? |
| `git checkout --ours VERSION` | Keep your side of one conflicted file |
| `git describe --tags` · `git log --no-merges v1.4.0..v1.4.1` | Nearest tag · release notes raw material |
| `gh release create v1.0.0 --target main --generate-notes` | A GitHub release |
| `.git/hooks/commit-msg` · `git commit -F - <<'EOF'` | Enforce the format · commit a multi-line message |
| `ai-diff.sh` · `gh pr diff <n> > pr.diff` | Secret-checked diff for AI tools |
| `gh pr checkout <n>` · `gh pr review <n> --comment --body-file …` | Fix a PR's branch · post a review |
| `yaml-check.py <files>` · `gh pr checks --watch` · `gh run list --workflow test.yml` | Validate YAML · watch CI |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Hotfix merged into `main` only | The next release brings the bug back | Back-merge into `develop` or the open release branch |
| Hotfix branched from `develop` | Unreleased features ship in the hotfix | Branch from the production tag |
| Lightweight tags | No tagger, date or message; tools may ignore them | `git tag -a` |
| GitFlow for a web app deploying hourly | Ceremony, slow delivery, merge pain | GitHub Flow or trunk-based |
| Trusting AI commit messages | History lies ("add tests" with no tests) | Check against `--stat`, fix the message |
| Pasting a diff into AI without checking | A key leaves the building | `ai-diff.sh` first; rotate if leaked |
| "It's valid YAML, so it works" | GitHub silently ignores invalid forms, installs the wrong Python | Validate the meaning, then let GitHub run it |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Web teams overwhelmingly use GitHub Flow or trunk-based development; mobile and on-premises products keep release branches.
- Feature flags are managed by services and removed when the rollout is done; old flags are tech debt.
- AI usage policies define approved tools, forbidden data and human accountability; secret scanning with push protection is on by default.
- Generated configuration is validated in CI (`actionlint`, schema checks) and dependency versions are kept current by bots.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (the whole of lab 0406)

This session's AI Insight is a lab of its own: **[0406](0406-ai-assisted-git.md)**. The habits to keep:

1. **Guard the input:** run every diff through a secret check before it goes to an AI tool. Never paste `.env` files, keys or customer data.
2. **Verify the output:** every claim in an AI commit message or review is checked against the diff, a test or a one-line command.
3. **Add what AI can't:** product and business questions come from people who know the product.
4. **Enforce with tools:** hooks, validators and CI make the rules hold without policing.
5. **Know your tool's limits:** Copilot Free writes commit messages and reviews a selection in VS Code; full PR reviews need a paid plan.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Compare GitFlow, GitHub Flow and trunk-based development. Which would you choose for a mobile app, and for a web app deploying daily?
2. Walk me through a hotfix in GitFlow. What's the most common mistake?
3. What are feature flags, and why does trunk-based development depend on them?
4. How do you prove a specific fix is included in a release branch?
5. What is semantic versioning? When do you bump MAJOR?
6. How do you use AI tools in your Git workflow, and how do you keep them safe?
7. An AI reviewer flagged three issues on a PR. How do you decide which ones are real?
8. What's wrong with `python-version: 3.10` in a GitHub Actions workflow?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow) · [Trunk-based development (DORA)](https://dora.dev/capabilities/trunk-based-development/) · [Semantic Versioning](https://semver.org/)
- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) · [GitHub Copilot plans](https://docs.github.com/en/copilot/get-started/plans) · [Workflow syntax](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 22 — **Mini Project 3**, in groups of three: a team repository with branches, PRs, reviews, conflicts and a
release; plus the Phase 4 assignment.
