# Git & GitHub Cheat Sheet

| Phase | Use it in | Print it? |
|---|---|---|
| 4 · Git & Source Control | Labs 0401–0407, the assignment, and every phase after | Yes: one page front and back |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚙️ One-Time Setup

```bash
git config --global user.name "Priya Sharma"
git config --global user.email "12345678+priya@users.noreply.github.com"
git config --global init.defaultBranch main
git config --global core.editor nano
git config --global merge.conflictstyle zdiff3
git config --global pull.rebase true
gh auth login --hostname github.com --git-protocol https --web
gh auth setup-git
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Everyday Loop

| Task | Command |
|---|---|
| What changed? | `git status` · `git diff` · `git diff --staged` |
| Stage all / part of a file | `git add <file>` · `git add -p <file>` |
| Commit | `git commit -m "type(scope): summary"` |
| History | `git log --oneline --graph --all --decorate` |
| One commit | `git show --stat <commit>` |
| Who changed this line? | `git blame -L '/regex/,+1' <file>` |
| Which commit added this text? | `git log -S '<text>' --oneline` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ↩️ Undo (Pick by Situation)

| Situation | Command | Shared branch? |
|---|---|---|
| Discard an unstaged edit | `git restore <file>` | — |
| Unstage | `git restore --staged <file>` | — |
| Change the last commit | `git commit --amend` | ❌ before push only |
| Undo a pushed commit | `git revert <commit>` | ✅ |
| Undo local commits, keep changes | `git reset --soft HEAD~1` | ❌ |
| Undo local commits, discard changes | `git reset --hard HEAD~1` | ❌ ⚠️ loses work |
| Get "lost" commits back | `git reflog` → `git reset --hard 'HEAD@{n}'` | local |
| Stop tracking a file | `git rm --cached <file>` + `.gitignore` | — |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌿 Branches and Merges

| Task | Command |
|---|---|
| New branch and switch | `git switch -c feature/OB-123-short-name` |
| Switch | `git switch <branch>` |
| Merge into the current branch | `git merge <branch>` · `--no-ff` (always a merge commit) · `--ff-only` |
| Abort a merge | `git merge --abort` |
| Conflict: take one whole side | `git checkout --ours <file>` / `--theirs <file>` |
| Finish after resolving | `git add <file>` then `git commit --no-edit` |
| Find leftover markers | `git grep -nE '^(<{7}\|>{7}\|={7}$)'` |
| Shelve work | `git stash push -u -m "…"` · `git stash list` · `git stash pop` |
| Delete merged branch | `git branch -d <branch>` (never `-D` unless you mean it) |
| Replay onto main | `git rebase main` (⚠️ unshared branches only) |
| Copy one commit | `git cherry-pick <commit>` |
| Is fix A in branch B? | `git merge-base --is-ancestor A B && echo yes` · `git log B..A --oneline` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ☁️ Remotes

| Task | Command |
|---|---|
| Publish a local repo | `gh repo create <name> --public --source . --remote origin --push` |
| Clone | `gh repo clone <owner>/<repo>` |
| Look without changing files | `git fetch` then `git log main..origin/main --oneline` |
| Get and integrate | `git pull` (with `pull.rebase true`: rebases your local commits) |
| Push a new branch | `git push -u origin HEAD` |
| Push rejected (fetch first) | `git pull --rebase` → test → `git push`. **Never** `--force` a shared branch |
| Rewrite **your own** pushed branch | `git push --force-with-lease` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔀 Pull Requests and Issues (`gh`)

| Task | Command |
|---|---|
| Issue | `gh issue create --title "…" --label bug --assignee @me --body "…"` |
| PR | `gh pr create --title "…" --body "Closes #12" --reviewer <login>` (`--fill` uses the commit) |
| See / diff / check out | `gh pr view` · `gh pr diff <n>` · `gh pr checkout <n>` |
| Review | `gh pr review <n> --approve` · `--request-changes -b "…"` · `--comment -b "…"` |
| Checks | `gh pr checks --watch` |
| Merge | `gh pr merge <n> --squash --delete-branch` |
| Release | `gh release create v1.0.0 --target main --generate-notes` |
| Protect main | `gh api -X POST repos/<owner>/<repo>/rulesets --input ruleset.json` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏷️ Tags and Versions

| Task | Command |
|---|---|
| Annotated tag | `git tag -a v1.4.0 -m "Release 1.4.0"` · push: `git push origin v1.4.0` |
| List with messages | `git tag -n` |
| Nearest tag | `git describe --tags` |
| Changes between releases | `git log --oneline --no-merges v1.4.0..v1.4.1` |
| SemVer | MAJOR breaking · MINOR features · PATCH fixes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ Conventional Commits

```text
type(scope): summary in the imperative, ≤ 72 characters

What changed and why (optional).

Refs: OB-4062
```

Types: `feat` · `fix` · `refactor` · `docs` · `test` · `ci` · `build` · `chore` · `perf` · `style` · `revert`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗺️ Branching Strategies in One Table

| | GitFlow | GitHub Flow | Trunk-based |
|---|---|---|---|
| Long-lived branches | `main` + `develop` | `main` | `main` |
| Work branches | `feature/*`, `release/*`, `hotfix/*` | short feature branches | tiny (hours) or none |
| Release | release branch → `main` + tag | deploy after merge | continuous; tags as snapshots; feature flags |
| Fits | versioned apps, several live versions | web apps, one live version | many deploys a day, strong CI |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔐 Never

- Commit or paste secrets (`.env`, keys, tokens) anywhere: repositories, chats, screenshots, AI tools. Leaked? **Rotate first.**
- Force-push or rewrite history on `main` or any shared branch.
- Type a GitHub password or token into a terminal prompt: `gh auth login` + `gh auth setup-git`.
