# Answer Key — Mini Project 3: Orbit Bazaar Deals, Built by a Team

> 🔒 Trainer and grader use only. The lab itself contains every command and answer (role blocks, review round, conflict resolution, Fix-it,
> both extensions); this key is about **running** it with groups and **grading** it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Before class (20 minutes)

- Run the **solo mode** yourself once in a throwaway repository (`PROJ=ob-team-trainer`) so you've seen every message, including Ravi's red
  check and the dismissed approval.
- Make sure every learner finished labs 0403–0406: `gh auth status` works, `pull.rebase true` is set, and they know `gh pr checkout`.
- Form groups of three at the end of Session 21. With a class size not divisible by three, make one or two **pairs**: the maintainer also
  does issue #3 (or the pair runs `teammates.sh` for the missing teammate in a solo repository and reviews each other's comments).
- Ask each group to choose its maintainer: the person with the most reliable laptop and network does Part A.

## Running it live (≈ 80 minutes)

| Part | Time | Trainer focus |
|---|---|---|
| Step 0–1 | 5 min | Check one `env.sh` per group: `MODE=group`, the **maintainer's** login as `OWNER`, the same `PROJ` for all three |
| A · Setup | 15 min | Watch the maintainers' screens; developers read commands aloud. The invitation step stalls most often: developers must accept **before** A4 assigns issues |
| B · Issues and PRs | 20 min | Everyone has a PR with `Closes #N` and a reviewer. Point at the first `test` runs in the Actions tab |
| C · Reviews | 15 min | Insist on `gh pr checkout` + `./test.sh` before approving. Make the maintainer's **request changes** on #2 visible on the projector |
| D · Merges and conflicts | 15 min | Strict order: #1, #2, #3. Let Developer 2 *see* the conflict banner before touching the terminal. Stop the class when the first dismissed approval appears and explain why |
| E · Release | 5 min | Project one group's release notes: PR titles become the changelog |
| F · Fix-it | 5 min (or homework) | Everyone must say "rotate first" before running any Git command |

- **Parking lot:** a group that's more than one part behind switches the slowest member's work to the maintainer's laptop (pair programming)
  so the group still reaches Part D together.
- **Network trouble** on a laptop: that learner reviews and resolves from a teammate's laptop with their own `gh auth login` session, and
  logs out afterwards (`gh auth logout`).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Grading

`verify.sh` gives the 100 core points; the pass mark is 70. Each learner submits their own `verify-result.txt` (group) and, for the homework,
the solo one. Spot-check with the repository:

```bash
R="<owner>/<repo>"     # the group's repository, e.g. priya-sharma/ob-team-nova
gh pr list -R "$R" --state merged --json number,author,headRefName,reviewDecision --jq '.[] | "\(.number) \(.author.login) \(.headRefName) \(.reviewDecision)"'
gh api "repos/$R/pulls/5/reviews" --jq '.[] | "\(.user.login) \(.state)"'
git log --oneline --graph origin/main
```

| Look for | Good sign | Red flag |
|---|---|---|
| Who resolved conflicts | Merge commits *Merge remote-tracking branch 'origin/main' into feat/…* authored by the PR's author | The maintainer resolved everything |
| Reviews | A `CHANGES_REQUESTED` followed by `APPROVED` on #2 | Approvals within seconds of the PR opening |
| `deals.csv` | 4 deals, no duplicates | A row missing (someone took only their side) |
| Release notes | Three PRs listed with authors | No release, or a draft |

**Learners who were absent:** the solo mode is graded identically by `verify.sh` (it switches rules on `MODE=solo`).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Common problems in class

| Symptom | Cause | Fix |
|---|---|---|
| `could not assign user` in A4 | Invitation not accepted yet | Accept (B1), rerun that one `gh issue create` |
| A developer can't push: `Permission to … denied` | Invitation pending, or the developer cloned with a different account | `gh auth status`; accept the invitation |
| `Required status check "test" is expected` forever | The workflow didn't trigger (e.g. the PR was opened before the starter's first push finished) | Push an empty commit: `git commit --allow-empty -m "ci: trigger"` |
| Conflict resolved, but `./test.sh` says `conflict markers found` | A `\|\|\|\|\|\|\|` or `=======` line was left | `grep -n '^[<>=\|]\{7\}' CONTRIBUTORS.md deals.csv` |
| Developer 3 merged `origin/main` too early (before #2) | Conflict appears again after #2 merges | Normal: resolve again; that's the lesson about merging in order |
| The maintainer merged with `--admin` to "save time" | The reviews were bypassed | Ask the group what was skipped; `verify.sh` then fails *Every feature PR reviewed* for that PR: they redo it properly in solo mode |
