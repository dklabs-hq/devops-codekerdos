# Quiz — Session 20: GitHub Collaboration

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What does `git fetch` do?

- **A.** Downloads remote commits and merges them into your current branch
- **B.** Uploads your commits to the remote
- **C.** Downloads remote commits and updates `origin/main`, without changing your files or your local `main`
- **D.** Deletes branches that were merged on the remote

### Q2 · Apply

Your `git push` fails with `! [rejected] main -> main (fetch first)`. Ravi pushed a commit a minute ago. What do you run?

- **A.** `git pull --rebase`, run the tests, then `git push`
- **B.** `git push --force`
- **C.** `git reset --hard origin/main`, then push
- **D.** Delete your local repository and clone again

### Q3 · Recall

Which is the safest way to give Git your GitHub credentials on a laptop?

- **A.** Put a personal access token in the remote URL
- **B.** Type your password when Git asks for it
- **C.** Save a token in a `.env` file in the repository
- **D.** `gh auth login` (browser sign-in) followed by `gh auth setup-git`

### Q4 · Analyse

On GitHub, a commit in your repository shows the author **Ravi Kumar**, but Ravi says he never made it. What does this tell you?

- **A.** GitHub verified that Ravi made it
- **B.** Author names are just text in the commit; only a **signed** commit marked Verified proves which key made it
- **C.** Ravi's account was hacked, certainly
- **D.** The commit can't be from your repository

### Q5 · Apply

You want merging your PR to close issue #12 automatically. What do you put in the PR description?

- **A.** `Fixes #12`
- **B.** `See issue 12`
- **C.** `@12`
- **D.** Nothing: GitHub closes the most recent issue

### Q6 · Recall

Which ruleset rule stops anyone from rewriting `main`'s history with a force push?

- **A.** `deletion`
- **B.** `pull_request`
- **C.** `non_fast_forward`
- **D.** `required_status_checks`

### Q7 · Analyse

You're alone on a repository whose ruleset requires 1 approval. Your PR can't be merged. Why?

- **A.** The PR has a conflict
- **B.** GitHub is down
- **C.** Squash merging is disabled
- **D.** You can't approve your own PR, and nobody else can approve it

### Q8 · Apply

You committed on `main` and `git push` says `GH013: Repository rule violations … Changes must be made through a pull request`. Which
sequence fixes it?

- **A.** Disable the ruleset, push, enable it again
- **B.** `git switch -c fix/…`, `git branch -f main origin/main`, push the branch, open a PR, merge it
- **C.** `git push --force`
- **D.** `git revert HEAD` and push the revert to `main`

### Q9 · Recall

What does a **squash merge** do?

- **A.** Keeps all of the branch's commits and adds a merge commit
- **B.** Deletes the PR
- **C.** Combines the PR's commits into a single new commit on the base branch, titled after the PR
- **D.** Rebases `main` onto the branch

### Q10 · Analyse

The ruleset requires every review conversation to be resolved. A reviewer left an inline question on your PR. What's the right way to get the
PR merged?

- **A.** Reply to the question (or change the code), then resolve the conversation, then merge
- **B.** Delete the reviewer's comment
- **C.** Merge with administrator privileges
- **D.** Close the PR and open a new one without the comment

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
