# Session Notes — Session 22: Mini Project 3 and the Phase 4 Wrap-Up

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 4 · Git & Source Control | 22 of 22 (4 of 4 in Phase 4) | 🏗️ [0407 Mini Project 3](0407-mini-project-3-team-repo.md) (in groups) · 📝 [Assignment: implement a branching strategy](assignment-phase-4-branching-strategy.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Everything from Phase 4 with real teammates: a protected repository, assigned issues, one branch and one PR each, reviews that approve and
request changes, the conflicts that appear when three people touch the same files, a green pipeline and a tagged release; then the skill
behind it, choosing and writing down a branching strategy for a client.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:05 | Groups of three sit together; roles confirmed; everyone runs **Start here** and Step 1 |
| 0:05–1:25 | **Mini Project 3**: Part A (maintainer setup) → B (everyone's issue and PR) → C (reviews) → D (merges and conflicts) → E (release) → F (Fix-it) |
| 1:25–1:45 | The [assignment](assignment-phase-4-branching-strategy.md): read the Kirana brief together, pick the strategy, sketch the gitGraph on the board |
| 1:45–2:00 | Phase 4 recap, the job-ready checklist below; the [quiz](quiz-session-22.md) is homework |

> 🏠 **Homework:** rebuild Mini Project 3 in **solo mode** plus one extension, run `verify.sh`; do the assignment and run `check.sh`. Both
> before Phase 5 starts.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Team repository setup** | Collaborators, ruleset (1 approval, checks, no force push), CONTRIBUTING, issues assigned | Structure before code |
| **Round-robin review** | Everyone reviews someone else's PR | Spreads knowledge; no single gatekeeper |
| **Request changes** | A review that blocks merging until answered | Answer with commits, not arguments |
| **Stale approval dismissed** | Any push after approval needs a fresh approval | Reviewers approve what actually merges |
| **Conflict on your PR** | `main` moved; your branch touches the same lines | Author merges `origin/main` into the branch, keeps everyone's work |
| **CI as a teammate** | `test` is a required check | Ravi's validator stopped his own typo |
| **Release notes** | `gh release create --generate-notes` | Lists PRs and contributors since the last release |
| **Secret on a branch** | Public the moment it's pushed | Rotate, then `--amend` + `--force-with-lease` on your own branch |

![Mini Project 3 team flow](images/0407-team-flow.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗺️ Phase 4 in One Table

| Session | You can now… | Lab evidence |
|---|---|---|
| 19 | Commit precisely, read history, undo anything, branch, merge, resolve conflicts | 0401, 0402 |
| 20 | Work with GitHub securely; fix rejected pushes; run the issue → PR → review → merge cycle under a ruleset | 0403, 0404 |
| 21 | Run GitFlow and trunk-based development, choose between strategies, use AI for commits, reviews and YAML with guardrails | 0405, 0406 |
| 22 | Collaborate in a team repository end to end; design and implement a branching strategy for a client | 0407, assignment |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Job-Ready Checklist: Git on Your CV

**Résumé bullets** (rewrite them in your own words, with your numbers):

- Collaborated in a three-person team through GitHub pull requests with required reviews, status checks and protected branches; resolved
  merge conflicts and published tagged releases.
- Configured repository rulesets (required approvals, conversation resolution, status checks, no force push) through the GitHub API, plus
  PR templates and CODEOWNERS.
- Implemented a GitFlow strategy with release and hotfix branches, annotated SemVer tags and back-merges; diagnosed a regression caused by a
  missed hotfix back-merge with `git merge-base`.
- Introduced Conventional Commits with a commit-msg hook, a secret guard for AI tools, and a GitHub Actions test workflow.
- Recovered lost commits with `git reflog` and found a regression with `git bisect run`.

**Portfolio:** your public `ob-storefront` (issues, PRs, reviews, release, Actions), your Mini Project 3 team repository, and the assignment
repository with `BRANCHING.md`.

**Profile hygiene:** a professional username, a README on your profile, pinned repositories, 2FA on, noreply email, no secrets anywhere.

**Interview drill:** every 💬 question in Sessions 19–22, plus "walk me through your team's Git workflow" using Mini Project 3 as the story.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Starting code before the ruleset and issues exist | Direct pushes, unreviewed code, no traceability | Part A first, then branches |
| Everyone merging at once | Cascading conflicts | Merge in order, one PR at a time |
| Resolving a conflict by taking only your side | A teammate's work silently disappears | Keep everyone's lines; test |
| The maintainer resolving everyone's conflicts | One bottleneck; authors don't learn | Each author fixes their own PR |
| Approving without running the code | Bugs merge with a ✅ | `gh pr checkout`, `./test.sh`, then review |
| "It's only a branch" after pushing a secret | The key is public and scanned within minutes | Rotate first, then clean the branch |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Real teams add merge queues, required CODEOWNERS reviews for risky paths and branch naming rules enforced by rulesets.
- Contribution guides and PR templates are where onboarding starts: new hires read `CONTRIBUTING.md` on day one.
- Release notes generated from PR titles are only as good as the PR titles: Conventional Commit titles make them useful.
- Leaked credentials follow an incident runbook: rotate, check access logs, clean history, report.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: AI in a Team, and AI Reviewing Your Strategy

**In the team project:** each reviewer may ask an AI for a first pass on the PR diff (through `ai-diff.sh` from lab 0406). The rule for
Part C: the posted review contains only points **you verified**, and approvals always come from people.

**On the assignment:** once `BRANCHING.md` is written, ask an approved AI tool:

```text
Here are a client's requirements (B1–B10) and our branching strategy document.
List every requirement the document doesn't satisfy, and any procedure step that is missing or ambiguous. Be specific and brief.
```

**Prove it:** for each point, find the requirement and the section, and decide yourself. AI reviewers are good at spotting missing steps
(no tag in the release procedure, no back-merge in the hotfix procedure); they're weak on **your constraints** and often recommend
trunk-based development without noticing a three-day app-store review.

**Takeaway:** the requirements are the judge; AI is a checklist generator. Follow the [AI guidelines](../../ai-guidelines.md).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Walk me through how your team collaborated on a repository, from issue to release.
2. Two PRs conflict. Who resolves it, how, and how do you make sure nothing was lost?
3. Why dismiss approvals when new commits are pushed?
4. A teammate pushed a secret to a feature branch. What do you do, in order?
5. How do you review a PR well in 15 minutes?
6. Design a branching strategy for a mobile app with fortnightly store releases. Justify it.
7. What belongs in `CONTRIBUTING.md` and a PR template?
8. Which Git and GitHub skills from this phase would you use in a CI/CD pipeline?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Collaborating with pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests) · [About releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
- [Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next phase:** Phase 5 — CI/CD with Jenkins and GitHub Actions: the `test` check you added in lab 0406 grows into a full pipeline that
builds, tests and deploys to AWS.
