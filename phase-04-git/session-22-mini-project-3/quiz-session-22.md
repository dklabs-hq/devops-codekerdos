# Quiz — Session 22: Mini Project 3 and the Phase 4 Wrap-Up

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the project |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

In Mini Project 3's group mode, why does the ruleset require **1** approval while the solo labs used 0?

- **A.** With teammates, someone other than the author can approve; alone, GitHub doesn't let you approve your own PR
- **B.** Approvals cost money on the free plan
- **C.** One approval disables force pushes
- **D.** Solo repositories can't have rulesets

### Q2 · Apply

PR #1 was merged. Your PR #2 now says *This branch has conflicts that must be resolved* in `deals.csv`. What do you, the author, run?

- **A.** `git push --force`
- **B.** Ask the maintainer to merge with administrator privileges
- **C.** `git fetch origin && git merge --no-edit origin/main` on your branch, keep everyone's rows, run the tests, commit, push
- **D.** Close the PR and start again from scratch

### Q3 · Analyse

You resolved the conflict and pushed. Your PR, approved an hour ago, now says *Review required*. Why?

- **A.** GitHub lost the review
- **B.** `dismiss_stale_reviews_on_push`: an approval only counts for the code it was given on, so new commits need a fresh approval
- **C.** Your reviewer revoked access
- **D.** Conflicts always delete reviews

### Q4 · Recall

Which file tells new contributors the team's rules for branch names, commits, reviews and conflicts?

- **A.** `.gitignore`
- **B.** `CODEOWNERS`
- **C.** `deals.csv`
- **D.** `CONTRIBUTING.md`

### Q5 · Apply

In solo mode, Ravi's PR shows a red `test` check: `OB-2003: discount 140 must be 1-99`. What's the best response?

- **A.** Comment on the PR, fix the data on his branch (`gh pr checkout`), push, and wait for the check to turn green
- **B.** Remove `test` from the required checks so the PR can merge
- **C.** Merge it; the validator is too strict
- **D.** Delete the test that failed

### Q6 · Analyse

You pushed `settings.env` with a key to your feature branch. Nobody opened a PR. Why is this still an incident?

- **A.** It isn't: only `main` matters
- **B.** The repository is public, so the key was readable (and scannable by bots) the moment it was pushed; it must be rotated
- **C.** GitHub automatically merges all branches
- **D.** Feature branches are visible only to the owner

### Q7 · Apply

On your **own** feature branch, after `git commit --amend` removed the file, which push is appropriate?

- **A.** `git push --force` to `main`
- **B.** A normal `git push` (it will be accepted)
- **C.** `git push --force-with-lease`
- **D.** No push: the old commit disappears from GitHub by itself

### Q8 · Recall

What does `gh release create v1.0.0 --generate-notes` produce?

- **A.** A new branch called `v1.0.0`
- **B.** A deployment to production
- **C.** A merge of all open PRs
- **D.** A tag and a GitHub release whose notes list the merged PRs and contributors since the previous release

### Q9 · Analyse

The Kirana Partner App ships to Google Play every two weeks after a three-day QA freeze, and must hotfix the live version while the next
release is in QA. Which strategy does this point to?

- **A.** GitFlow, with release branches and hotfix branches from the production tag
- **B.** Committing directly to `main`
- **C.** GitHub Flow, deploying every merged PR
- **D.** One long-lived branch per developer

### Q10 · Analyse

`check.sh` reports ❌ *main: every commit is a release/hotfix merge*. Which mistake causes it?

- **A.** Using annotated tags
- **B.** Deleting `release/1.0.0` after finishing it
- **C.** Committing the version bump directly on `main`, or merging into `main` with a fast-forward
- **D.** Writing Conventional Commits

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
