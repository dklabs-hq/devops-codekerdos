# Quiz — Session 21: Branching Strategies and AI Insight

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

In GitFlow, what does the `main` branch contain?

- **A.** The next release, still being integrated
- **B.** Every developer's work in progress
- **C.** Only hotfixes
- **D.** Exactly what is in production; every commit is a release or hotfix merge, tagged

### Q2 · Apply

Production runs 1.4.0 and `release/1.5.0` is in QA. A crash in 1.4.0 must be fixed today. Where does the hotfix branch start?

- **A.** From `develop`
- **B.** From the production tag `v1.4.0`
- **C.** From `release/1.5.0`
- **D.** From the newest feature branch

### Q3 · Analyse

Release 2.4.0 brings back a bug that hotfix 2.3.1 fixed. `git merge-base --is-ancestor v2.3.1 release/2.4.0` prints nothing and returns
false. What happened?

- **A.** The hotfix was merged into `main` and tagged, but never merged back into `develop` (or the open release)
- **B.** The tag `v2.3.1` is lightweight
- **C.** Someone force-pushed `main`
- **D.** Git lost the commit

### Q4 · Recall

Why do GitFlow teams merge features into `develop` with `--no-ff`?

- **A.** It's faster
- **B.** It avoids conflicts
- **C.** Every feature leaves a merge commit, so features stay visible in history and can be reverted as a unit
- **D.** GitHub requires it

### Q5 · Apply

The storefront deploys about ten times a day, has strong automated tests and uses feature flags. Which strategy fits best?

- **A.** GitFlow with fortnightly release branches
- **B.** Trunk-based development
- **C.** A long-lived branch per developer
- **D.** No branching: everyone commits to production servers

### Q6 · Recall

In trunk-based development, how is unfinished work merged into `main` safely?

- **A.** It isn't merged until it's finished, even if that takes months
- **B.** In a separate long-lived release branch
- **C.** By force-pushing at night
- **D.** Behind a feature flag that keeps it switched off in production

### Q7 · Analyse

An AI tool wrote: `feat(cart): improve delivery calculation and add tests`. `git diff --staged --stat` lists only `README.md` and
`src/cart.py`, and behaviour didn't change. What's wrong?

- **A.** It's a `refactor`, not a `feat`, and it claims tests that aren't in the diff
- **B.** Nothing: AI messages are always accurate
- **C.** Only the scope is wrong
- **D.** The message is too short

### Q8 · Apply

Before pasting a PR diff into an AI tool, your `ai-diff.sh` refuses: an added line contains `obpk_live_…`. What do you do?

- **A.** Paste it anyway; the AI provider is trusted
- **B.** Delete the line from the pasted text only
- **C.** Remove the key from the code (read it from the environment), and rotate it if it's real, since it's already on GitHub
- **D.** Rename the variable so the guard doesn't notice

### Q9 · Analyse

A workflow says `python-version: 3.10` (no quotes). The job tries to install Python 3.1 and fails. Why?

- **A.** GitHub doesn't support Python 3.10
- **B.** YAML reads `3.10` as the number 3.1; versions must be quoted strings
- **C.** `setup-python` only installs Python 2
- **D.** The runner is out of disk space

### Q10 · Analyse

An AI review of a PR lists three issues. Which approach is right?

- **A.** Fix all three without checking, since AI is usually right
- **B.** Ignore all three, since AI often hallucinates
- **C.** Forward the review to the author unchanged
- **D.** Prove or disprove each point (a quick test, reading the code), post only verified points, and add the questions only a human with
  business context would ask

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
