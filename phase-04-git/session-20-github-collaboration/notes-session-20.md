# Session Notes — Session 20: GitHub Collaboration

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 4 · Git & Source Control | 20 of 22 (2 of 4 in Phase 4) | [0403](0403-github-remotes-push-pull.md) · [0404](0404-pull-requests-issues-reviews.md) · [Git cheat sheet](../session-19-git-core/cheatsheet-git.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

GitHub holds the shared copy of the repository; `fetch`, `pull` and `push` move commits between it and your laptop, and in a team every
change travels issue → branch → pull request → review → merge, enforced by a ruleset that applies to everyone, including the owner.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:05 | One slide: your laptop, Ravi's laptop, GitHub, and the arrows between them |
| 0:05–1:00 | Lab [0403](0403-github-remotes-push-pull.md): `gh`, 2FA and noreply email, `gh auth`, publish, a teammate's clone, fetch vs pull, the rejected-push Fix-it |
| 1:00–1:55 | Lab [0404](0404-pull-requests-issues-reviews.md): settings, labels and issues, the ruleset, PR template, a PR that closes an issue, review and resolve, the GH013 Fix-it |
| 1:55–2:00 | Wrap-up; the [quiz](quiz-session-20.md) is homework |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Remotes

| Concept | What it means | Remember |
|---|---|---|
| **Remote** `origin` | A named URL of another full copy | `git remote -v` |
| **Remote-tracking branch** `origin/main` | Your last-known picture of the remote | Updated by `fetch` |
| **Upstream** | The branch `push`/`pull` use by default | `git push -u origin HEAD` sets it |
| **fetch / pull / push** | Look / look + integrate / publish | `git log main..origin/main` before pulling |
| **Non-fast-forward rejection** | Remote has commits you don't | `git pull --rebase`, test, push; never `--force` |
| **`gh auth login` + `setup-git`** | Browser sign-in; `gh` supplies Git's credentials | No passwords or tokens typed or stored by you |
| **2FA, noreply email** | Account protection, private commit email | Required by GitHub for code contributors |
| **Signed commits** | Prove which key made a commit (Verified) | Author names are just text |

![Local and remote](images/0403-local-remote.svg)

### Pull requests

| Concept | What it means | Remember |
|---|---|---|
| **Issue** | Tracked work with labels and an assignee | `gh issue create` |
| **Pull request** | Proposal to merge a branch, with diff, discussion, reviews, checks | Small, one ticket |
| **`Fixes #N`** | Links the PR; merging it closes the issue | Also `Closes`, `Resolves` |
| **Review** | Comment / approve / request changes, inline on lines | Can't approve your own PR |
| **Ruleset** | PR required, approvals, resolved conversations, checks, no force push, no deletion | Free on public repositories |
| **PR template, CODEOWNERS** | Checklist for every PR; automatic reviewers by path | `.github/` |
| **Squash merge** | One commit per PR, titled after the PR | Good PR titles = good history |
| **GH013** | "Repository rule violations": the ruleset refused the push | Branch + PR, never a bypass |

![Pull request flow](images/0404-pull-request-flow.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `gh auth login --hostname github.com --git-protocol https --web` · `gh auth setup-git` · `gh auth status` | Sign in; connect Git |
| `gh repo create <name> --public --source . --remote origin --push` | Publish a local repository |
| `gh repo clone <name> <dir>` · `git config user.name "…"` (no `--global`) | Clone; per-repository identity |
| `git fetch` · `git status -sb` · `git log main..origin/main` · `git pull --ff-only` | Inspect and integrate |
| `git pull --rebase` · `git config --global pull.rebase true` | Fix a rejected push; make it the default |
| `gh repo edit --enable-squash-merge --enable-merge-commit=false --enable-rebase-merge=false --delete-branch-on-merge` | PR-friendly settings |
| `gh label create` · `gh issue create --label … --assignee @me` · `gh issue view N --json state` | Labels and issues |
| `gh api -X POST repos/<o>/<r>/rulesets --input ruleset.json` · `gh api repos/<o>/<r>/rules/branches/main` | Protect `main` · see its rules |
| `gh pr create --title … --body-file …` · `gh pr diff` · `gh pr review --comment` · `gh pr merge --squash --delete-branch` | The PR cycle |
| `git branch -f main origin/main` | Move your local `main` back to GitHub's (after a refused push) |
| `gh issue develop N --name … --checkout` · `gh pr create --draft` · `gh pr ready` | Branch from an issue; draft PRs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Typing a token at `Username for 'https://github.com'` | The token ends up in shell history or a plain-text store | `gh auth setup-git` |
| `git push --force` after a rejection | Teammates' commits disappear from GitHub | `git pull --rebase`, then push |
| Plain `git pull` with local commits | Noise merge commits ("Merge branch 'main' of …") | `pull.rebase true` |
| Private repository on a free plan | Rulesets unavailable (HTTP 403) | Public repository (no secrets in it, ever) |
| Huge PRs mixing several tickets | Shallow reviews, painful conflicts | One ticket per PR, under ~400 lines |
| Switching the ruleset off "just once" | No review, no audit trail, mistakes in production | Branch + PR, even for one line |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Repositories belong to organizations with SSO; access comes from teams, and offboarding removes it.
- `main` requires one or two approvals from people other than the author, CODEOWNERS for sensitive paths, and green CI.
- PRs are reviewed within hours; teams track "time to first review" as a health metric.
- Hotfixes go through PRs too, just faster: a bypass leaves no record of who approved what.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: AI-Written PR Descriptions

A good PR description saves reviewers time: what, why, how it was tested, the issue it closes. AI tools draft one from the diff in seconds
(Copilot's PR summaries need a paid plan; any approved chat AI works with the diff).

**Try it** with your OB-4041 fix:

```bash
source ~/codekerdos/labs/0404/env.sh && cd ~/codekerdos/labs/0404/ob-storefront
gh pr diff "$PR" > /tmp/pr.diff
```

```text
Write a pull request description for this diff, with the sections "What and why", "How I tested it" and "Checklist".
It fixes issue #1. Mention only what is in the diff.
```

**Prove it:** compare each sentence with the diff. Typical AI errors: claiming tests that aren't there, inventing performance benefits,
or forgetting the `Fixes #1` line that links the issue. Lab 0406 builds a guard that checks diffs for secrets before they go to any AI.

**Takeaway:** AI drafts, the author signs. A wrong PR description misleads the reviewer, and the reviewer is your safety net.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What's the difference between `git fetch` and `git pull`?
2. Your push is rejected with "fetch first". What happened, and what do you do?
3. Why is `git push --force` dangerous, and when is `--force-with-lease` acceptable?
4. Walk me through your team's pull request process, from ticket to merge.
5. How do you protect `main` on GitHub? Name the rules you'd enable and why.
6. What makes a good code review? What do you look for first?
7. Squash, merge commit or rebase merge: which would you choose for `main`, and why?
8. How do you keep credentials safe when working with GitHub from the command line?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [GitHub CLI manual](https://cli.github.com/manual/) · [About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
- [About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) · [Securing your account](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 21 — **Branching strategies** (GitFlow, GitHub Flow, trunk-based) and the **AI Insight** lab: AI commit messages,
PR reviews and YAML, with guardrails.
