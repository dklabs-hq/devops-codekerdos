# Session Notes — Session 19: Git Core

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 4 · Git & Source Control | 19 of 22 (1 of 4 in Phase 4) | [0401](0401-commits-history-undo.md) · [0402](0402-branches-merges-conflicts.md) · [Git cheat sheet](cheatsheet-git.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Git records snapshots you choose (`add -p`), lets you question them years later (`log`, `blame`, `log -S`), undo almost anything with the
right tool (and the reflog as a safety net), and lets several people change the same code on branches that merge back, automatically when
they can and with your judgement when they conflict.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:05 | Why Phase 4: every DevOps tool from here on (CI/CD, Terraform, Kubernetes manifests) lives in Git |
| 0:05–1:00 | Lab [0401](0401-commits-history-undo.md): identity, history detective, `add -p`, `.gitignore`, the undo toolkit, the reflog Fix-it |
| 1:00–1:55 | Lab [0402](0402-branches-merges-conflicts.md): branches, fast-forward vs three-way, your first conflict, stash, the conflict-markers Fix-it |
| 1:55–2:00 | Wrap-up; the [quiz](quiz-session-19.md) is homework; create your GitHub account before Session 20 |

> 📱 **Before Session 20:** a free GitHub account with a professional username, and an authenticator app on your phone.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Recording and reading history

| Concept | What it means | Remember |
|---|---|---|
| **Working tree → staging area → commit** | Edit, choose what goes in, seal it | `git add -p` stages hunk by hunk |
| **Commit** | Snapshot + author + date + message + parent | Message = ticket + what and why |
| **`git log -- <file>`** · **`git blame`** · **`git log -S`** | History of a file · last change per line · commits that added/removed text | Audit questions answered in seconds |
| **`.gitignore`** | Untracked files Git must ignore | Tracked files need `git rm --cached` |
| **Committed secret** | In history and every clone | **Rotate first**, then clean history |

![Git's three areas](images/0401-three-areas.svg)

### Undo

| Situation | Command | Safe on shared branches? |
|---|---|---|
| Throw away an unstaged edit | `git restore <file>` | — (local) |
| Unstage | `git restore --staged <file>` | — (local) |
| Fix the last commit | `git commit --amend` | ❌ only before pushing |
| Undo a shared commit | `git revert <commit>` | ✅ |
| Undo local commits | `git reset --soft` / `--mixed` / `--hard HEAD~N` | ❌ local only; `--hard` loses uncommitted work |
| "Lost" commits | `git reflog`, then `git reset --hard HEAD@{n}` | Your local safety net (≥ 30 days) |

### Branches and merges

| Concept | What it means | Remember |
|---|---|---|
| **Branch** | A movable label on a commit | `git switch -c feature/OB-…` |
| **Fast-forward** | Target didn't move: slide the label | No merge commit |
| **Three-way merge** | Both moved: merge commit with two parents | `ort` strategy |
| **Conflict** | Same lines changed on both sides | Ours / original (`zdiff3`) / theirs → write the final version |
| **`git add` during a merge** | "This file is resolved" | Never to make a conflict go away |
| **Stash** | Shelf for unfinished work | `git stash push -u`, `pop` |
| **Rebase / cherry-pick** | Replay commits / copy one commit | Never rebase shared commits |

![Branches and merges](images/0402-branches-merges.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `git config --global user.name/user.email/init.defaultBranch/merge.conflictstyle` | One-time setup |
| `git log --format='%h %ad %an  %s' --date=short` · `git show --stat <c>` | Read history |
| `git blame -L '/regex/,+1' <file>` · `git log -S '<text>'` | Who changed this line · which commit added this text |
| `git add -p` · `git diff --staged` | Stage part of a file · see what will be committed |
| `git rm --cached <file>` · `git check-ignore -v <path>` | Stop tracking · which rule ignores it |
| `git commit --amend --no-edit` · `git revert --no-edit <c>` | Fix last commit · undo safely |
| `git reflog` · `git reset --hard 'HEAD@{1}'` | Find and restore lost commits |
| `git bisect start/bad/good/run ./test.sh/reset` | Find the commit that broke the tests |
| `git switch -c <b>` · `git merge [--no-ff\|--ff-only] <b>` · `git merge --abort` | Branch, merge, back out |
| `git grep -nE '^(<{7}\|>{7})'` · `git diff --cached --check` | Find / block conflict markers |
| `git stash push -u -m "…"` · `git stash pop` · `git branch -d <b>` | Shelve, restore, tidy up |
| `git rebase main` · `git cherry-pick <c>` | Linear history · copy one commit |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| `git add -A` without looking | Debug lines, `.env`, caches committed | `git status`, `git add -p`, a good `.gitignore` |
| Deleting a committed secret and moving on | The key stays in history and every clone | Rotate it, then clean history |
| `git reset --hard` to "unstage" | Commits and uncommitted work vanish | `git restore --staged`; if it happened: `git reflog` |
| `--amend` or `rebase` on pushed commits | Teammates' histories diverge | `git revert` on shared branches |
| `git add` on a conflicted file before editing it | Markers committed, build broken | Edit, delete every marker, test, then `git add` |
| Long-lived branches | Huge, painful conflicts | Merge `main` into your branch daily; keep branches short |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Commit messages carry ticket IDs; `git log` and `git blame` are used in audits and post-incident reviews.
- Shared branches are never rewritten; mistakes are reverted. `--amend`, `rebase -i` and `reset` are for your own unpushed work.
- Secret scanning (server-side) and pre-commit hooks (client-side) stop keys before they're committed or pushed.
- `git bisect run` with the test suite turns "it broke sometime last month" into the exact commit in minutes.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: AI as Your Git Explainer, Not Your Git Operator

AI assistants are excellent at explaining Git output and suggesting commands. They're also the source of many destructive "fixes"
(`git reset --hard`, `git push --force`) pasted without understanding: exactly Asha's incident in lab 0401.

**Try it:** paste your `git reflog -6` output (it contains no secrets) into an AI tool your organisation approves:

```text
Explain this git reflog output line by line. Which entry would restore the two commits that a reset removed?
Give the exact command, and say whether it can lose any work.
```

**Prove it:** before running any suggested command, find it in the **undo table** above and check its "safe?" column. If the AI suggests
`--hard`, `--force` or `rebase` on a shared branch, stop and ask why.

**Takeaway:** let AI explain; you decide and run. Paste outputs, never `.env` files or credentials (see the [AI guidelines](../../ai-guidelines.md)).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Explain the working tree, the staging area and the repository. Why does Git have a staging area?
2. What's the difference between `git reset` and `git revert`? When must you use `revert`?
3. You committed an API key and pushed it. What do you do, in order?
4. A teammate says their commits are gone after a reset. How do you get them back?
5. Fast-forward merge vs three-way merge: when does each happen?
6. Walk me through resolving a merge conflict. How do you make sure you didn't break anything?
7. Merge vs rebase: pros, cons, and the golden rule.
8. How would you find which of 200 commits introduced a bug?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Pro Git book](https://git-scm.com/book/en/v2) (chapters 2, 3 and 7) · [Git reference](https://git-scm.com/docs)
- [gitignore templates (GitHub)](https://github.com/github/gitignore)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 20 — **GitHub**: remotes, push and pull, pull requests, issues, reviews and protected branches.
