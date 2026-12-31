# Quiz — Session 19: Git Core

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What does `git add -p src/cart.py` do?

- **A.** Pushes `src/cart.py` to the remote
- **B.** Shows each changed hunk of the file and lets you choose which ones to stage
- **C.** Permanently deletes the unstaged changes in the file
- **D.** Prints the file's history

### Q2 · Apply

You need to know who last changed the `DELIVERY_FEE = 59` line, and in which commit. Which command answers it most directly?

- **A.** `git status`
- **B.** `git diff --staged`
- **C.** `git stash list`
- **D.** `git blame -L '/^DELIVERY_FEE/,+1' src/cart.py`

### Q3 · Analyse

A teammate committed `.env` with a real payment key three days ago and pushed it to the shared repository. What should happen **first**?

- **A.** Rotate the key (create a new one, revoke the old one), then remove the file and clean the history
- **B.** Add `.env` to `.gitignore`; that removes it from history
- **C.** `git rm .env` and push; the key is then gone
- **D.** Nothing: the repository is only visible to the team

### Q4 · Recall

`debug.log` is already tracked. You add `*.log` to `.gitignore`. What happens to `debug.log`?

- **A.** Git deletes it from disk
- **B.** Git stops tracking it automatically
- **C.** Nothing: it stays tracked until you run `git rm --cached debug.log`
- **D.** The next commit fails

### Q5 · Apply

A commit with a wrong banner was pushed to `main` two days ago and others have pulled it. How do you undo it?

- **A.** `git reset --hard HEAD~1` and `git push --force`
- **B.** `git commit --amend`
- **C.** `git revert <commit>`: a new commit that undoes it, without rewriting history
- **D.** Delete the repository and push again

### Q6 · Analyse

Asha ran `git reset --hard HEAD~2` and her last two commits disappeared from `git log`. What's true?

- **A.** The commits still exist; `git reflog` shows them and `git reset --hard 'HEAD@{1}'` brings them back
- **B.** They're deleted forever
- **C.** Only GitHub can restore them
- **D.** `git stash pop` restores them

### Q7 · Recall

When does `git merge feature/x` produce a **fast-forward**?

- **A.** When both branches have new commits
- **B.** When the current branch has no new commits since `feature/x` was created, so Git can just move the label
- **C.** When there's a conflict
- **D.** Only with `--no-ff`

### Q8 · Apply

During a merge, `git status` lists `both modified: site/index.html`. What's the correct sequence?

- **A.** `git add site/index.html` immediately, then commit
- **B.** `git merge --continue` without changes
- **C.** `git push --force`
- **D.** Edit the file to the final version, delete every marker line, run the tests, `git add site/index.html`, `git commit`

### Q9 · Analyse

After a merge, `./test.sh` fails and `git grep` finds `<<<<<<< HEAD` in `src/cart.py`. Which hook command would have refused that commit?

- **A.** `git diff --cached --check` in `.git/hooks/pre-commit`
- **B.** `git log -S` in `.git/hooks/post-commit`
- **C.** `git stash` in `.git/hooks/pre-push`
- **D.** No hook can detect conflict markers

### Q10 · Analyse

Which statement about `git rebase` is correct?

- **A.** It's always safer than merging
- **B.** It replays your commits onto another base with new commit IDs, so never rebase commits others already have
- **C.** It deletes the other branch
- **D.** It creates a merge commit with two parents

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
