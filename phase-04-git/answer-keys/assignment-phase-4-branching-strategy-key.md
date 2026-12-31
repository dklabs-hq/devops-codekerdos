# Answer Key — Assignment Phase 4: Implement a Branching Strategy in Git

> 🔒 Trainer and grader use only. `check.sh` gives the automatic 70 points; this key covers the expected answer, the 30 trainer-marked
> points, common mistakes, and a **reference solution** you can build in two minutes to demonstrate or to compare against.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## The expected choice

**GitFlow** (or a GitFlow variant with release branches). The requirements that decide it:

| Requirement | Why it points to GitFlow |
|---|---|
| B1: fortnightly store releases, 3-day QA freeze, 1–3 day store review | A **release branch** gives QA a frozen target while features keep landing on `develop` |
| B2: hotfix the live version while the next release is in QA | **Hotfix branches from the production tag**, merged into `main` and into the open release / `develop` |
| B4: SemVer, every production release tagged | `main` = production, one annotated tag per release or hotfix merge |
| B3, B5: reviewed, traceable, no force-push/delete | Rulesets on `main` and `develop` |

A learner who argues for "trunk-based with release branches" can still get full Justification marks **if** section 10 shows they understand
what it requires here: excellent automated tests, feature flags for unfinished work, and cherry-picking fixes into release branches. Plain
GitHub Flow fails B1/B2 (no frozen build, no way to patch the live version while `main` already has new features): deduct Justification
points if a learner recommends it without addressing that.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Marking the 30 trainer points

| Area | Full marks | Typical deductions |
|---|---|---|
| Justification (15) | Each major choice cites a requirement (B1, B2, B4, B5…); section 10 names concrete preconditions for switching (test coverage, flags, faster review) | −5 "GitFlow is industry standard" with no requirement; −5 section 10 dismisses trunk-based without saying what would change |
| Procedures (10) | Sections 4–6 have numbered steps **with commands**; the hotfix section says where the fix goes when a release branch is open | −4 no commands; −3 hotfix not merged back (or only into `main`); −3 tags missing from the release steps |
| Clarity (5) | The gitGraph matches the real history; protection table matches the JSON | −2 diagram contradicts the history; −2 tables with empty cells |

**Fast grading:** `git -C kirana-partner-app log --oneline --graph --all --decorate | head -40` next to section 3 of `BRANCHING.md`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Common mistakes (and the `check.sh` line that catches them)

| Mistake | Caught by |
|---|---|
| Merging features without `--no-ff` (fast-forwards leave no merge commit) | *4 feature/KE-… merges* |
| Committing the version bump directly on `main` | *main: every commit is a release/hotfix merge* |
| Hotfix merged into `main` only (the exact bug of lab 0405's Fix-it) | *Back-merges* |
| Lightweight tags (`git tag v1.0.0`) | *Annotated tags* |
| Documents edited but never committed, or committed on `main` only | *BRANCHING.md* and *CONTRIBUTING…* (read from `develop`) |
| Rulesets with `required_approving_review_count: 0` (copied from the solo lab) | *rulesets … are valid* |
| Commit messages without `KE-` numbers | *≥90% Conventional Commits* |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Reference solution

Run the learner's **Start here** block first (it creates the repository at `v0.9.0` and the templates), then this script. It builds the
whole history in Part 2's order and writes reference versions of every document (overwriting the templates). Then run `check.sh`: **70/70
core, 10/10 stretch**.

````bash
cat > ~/codekerdos/labs/assignment-p4/build-reference.sh <<'REF'
#!/usr/bin/env bash
# Builds the reference solution for Assignment Phase 4 in ~/codekerdos/labs/assignment-p4/kirana-partner-app.
set -euo pipefail
cd "$HOME/codekerdos/labs/assignment-p4/kirana-partner-app"
git() { command git -c commit.gpgsign=false -c tag.gpgsign=false "$@"; }
[ "$(git log --oneline | wc -l)" -eq 1 ] || { echo "✖ Run this on a fresh repository (one commit on main)"; exit 1; }
git switch -q -c develop main
git switch -q -c feature/KE-101-order-list develop
echo "Screens: login, today's orders, order list" > app/screens.txt
git add -A && git commit -q -m "feat(orders): order list screen (KE-101)"
git switch -q develop && git merge -q --no-ff --no-edit feature/KE-101-order-list && git branch -q -d feature/KE-101-order-list
git switch -q -c feature/KE-102-accept-order develop
echo "ACCEPT_BUTTON = true" >> app/settings.txt
git add -A && git commit -q -m "feat(orders): accept an order with one tap (KE-102)"
git switch -q develop && git merge -q --no-ff --no-edit feature/KE-102-accept-order && git branch -q -d feature/KE-102-accept-order
git switch -q -c feature/KE-103-branching-docs develop
mkdir -p .github rulesets .githooks
cat > BRANCHING.md <<'EOF'
# Kirana Partner App: Branching Strategy

## 1. Strategy and why

We use **GitFlow**. The Partner App is a versioned Android app: a release goes to Google Play every two weeks (B1), QA needs a frozen
build for three days, and Play review takes one to three more. While that release is being tested, developers keep working on the next
one, and the version shop owners already run must stay patchable within 24 hours (B2). GitFlow gives us exactly those three lines of
work: `develop` for the next release, a `release/x.y.z` branch frozen for QA and the store, and `main` plus `hotfix/x.y.z` for what is
live. Every production version is a tagged merge on `main` (B4), and every change reaches `main` through a reviewed pull request (B3).

## 2. Branches

| Branch | Created from | Merged into | Lifetime | Who |
|---|---|---|---|---|
| `main` | (permanent) | (nothing) | Forever: exactly what is on Google Play | Release manager merges |
| `develop` | `main`, once | (nothing) | Forever: the next release, integrated | Everyone, through PRs |
| `feature/KE-<number>-<words>` | `develop` | `develop` (`--no-ff` merge commit) | Hours to 3 days | One developer |
| `release/<x.y.z>` | `develop` | `main` and back into `develop` | About a week (QA + store review) | Release manager |
| `hotfix/<x.y.z>` | the production tag `v<x.y.z>` | `main`, then the open `release/*` branch or `develop` | Hours | On-call developer |

## 3. Diagram

```mermaid
gitGraph
  commit id: "skeleton" tag: "v0.9.0"
  branch develop
  checkout develop
  branch feature/KE-101-order-list
  commit id: "KE-101"
  checkout develop
  merge feature/KE-101-order-list
  branch feature/KE-102-accept-order
  commit id: "KE-102"
  checkout develop
  merge feature/KE-102-accept-order
  branch release/1.0.0
  commit id: "version 1.0.0"
  commit id: "QA fix"
  checkout main
  merge release/1.0.0 tag: "v1.0.0"
  checkout develop
  merge release/1.0.0
  commit id: "KE-104"
  checkout main
  branch hotfix/1.0.1
  commit id: "crash fix"
  checkout main
  merge hotfix/1.0.1 tag: "v1.0.1"
  checkout develop
  merge hotfix/1.0.1
  branch release/1.1.0
  commit id: "version 1.1.0"
```

## 4. Feature workflow

1. Take a Jira ticket assigned to you, for example KE-215.
2. `git switch develop && git pull` then `git switch -c feature/KE-215-order-filter`.
3. Commit in small steps with Conventional Commits: `git commit -m "feat(orders): filter orders by status (KE-215)"`.
4. Run the tests: `./gradlew test` (today: `./test.sh`).
5. `git push -u origin HEAD`, then `gh pr create --base develop --title "feat(orders): filter orders by status (KE-215)"`; fill in the
   template and request a reviewer.
6. Address review comments with new commits; keep the branch current with `git fetch origin && git merge origin/develop`.
7. When approved and green, merge with **Create a merge commit** (our `--no-ff`) and delete the branch.

## 5. Release workflow

1. Every second Monday the release manager cuts the release: `git switch develop && git pull && git switch -c release/1.1.0`.
2. Bump the version (`VERSION`, `versionName` in Gradle), add the `CHANGELOG.md` entry, push, and hand the build to QA.
3. Only fixes for problems QA finds go onto the release branch, through PRs into `release/1.1.0`. New features keep going to `develop`.
4. When QA signs off and the store accepts the build: open a PR `release/1.1.0` → `main`, merge with a merge commit, then
   `git switch main && git pull && git tag -a v1.1.0 -m "Release 1.1.0" && git push origin v1.1.0`.
5. Merge the release branch back into `develop` (PR, merge commit) so QA fixes are not lost, then delete `release/1.1.0`.

## 6. Hotfix workflow

1. Branch from the production tag, never from `develop`: `git switch -c hotfix/1.0.1 v1.0.0`.
2. Fix with a test, bump `VERSION` to the next patch, open a PR into `main`, get one urgent review.
3. Merge with a merge commit and tag it: `git tag -a v1.0.1 -m "Hotfix 1.0.1"`, push the tag, ship the build.
4. Merge the hotfix into the **open release branch** if there is one (QA must test the fix too), otherwise into `develop`. Prove it:
   `git merge-base --is-ancestor v1.0.1 develop && echo ok`.
5. Delete `hotfix/1.0.1`.

## 7. Versioning and tags

We follow semantic versioning: MAJOR when an update forces shop owners to change how they work or drops an Android version, MINOR for each
fortnightly release with new features, PATCH for hotfixes. Tags are annotated, `v` + version (`v1.1.0`), created only by the release
manager or the on-call developer, only on merge commits on `main`, and never moved or deleted. The Play Store `versionName` always equals
the tag without the `v`.

## 8. Protection rules

| Branch | Rule | Why | Enforced by |
|---|---|---|---|
| `main` | Pull request with 2 approvals, stale approvals dismissed, conversations resolved | B3: everything in production is reviewed | `rulesets/main.json` |
| `main` | Status check `test` required | Broken builds never reach the store | `rulesets/main.json` |
| `main` | No force-push, no deletion | B5: production history is permanent | `rulesets/main.json` |
| `develop` | Pull request with 1 approval, conversations resolved | B3: integration stays reviewable | `rulesets/develop.json` |
| `develop` | No force-push, no deletion | B5 | `rulesets/develop.json` |
| `.github/`, `rulesets/` | Code owner review (release manager) | Rules can't be weakened quietly | `.github/CODEOWNERS` |

## 9. Commit messages and AI use

Format: `type(scope): summary (KE-<number>)`, first line at most 72 characters, for example `fix(orders): keep the accept button enabled
offline (KE-231)`. Types: feat, fix, docs, refactor, test, ci, chore, build, perf, style, revert. The shared hook in `.githooks/commit-msg`
enforces it (`git config core.hooksPath .githooks` once per clone). AI rules: AI may draft commit messages, PR descriptions, review comments
and YAML, but the author checks every claim against the diff and stays accountable; only approved tools; never paste secrets, keystores,
customer data or `.env` files; run the diff through a secret check first; AI reviews never replace the required human approvals.

## 10. Why not trunk-based or GitHub Flow

GitHub Flow has one long-lived branch and deploys after every merge. We can't: a store release needs a frozen build for days (B1), and
the live version must be patchable while `main` already contains the next release's features (B2). Trunk-based development would need
three things we don't have yet: automated UI tests good enough to release from `main` at any moment, feature flags for unfinished screens,
and a faster path to users. If the team reaches high test coverage, adds remote-config feature flags and moves to Play's staged rollouts with
weekly releases, we would switch to trunk-based development with short-lived release branches, and retire `develop`.
EOF
cat > CONTRIBUTING.md <<'EOF'
# Contributing

- Branch from `develop`: `feature/KE-<number>-<words>`; hotfixes from the production tag: `hotfix/<x.y.z>`.
- Commits: `type(scope): summary (KE-<number>)`; run `git config core.hooksPath .githooks` once so the hook checks them.
- Run the tests before every push. Never push to `main` or `develop`; open a pull request with the template filled in.
- One approval for `develop`, two for `main`, green `test` check, every conversation resolved.
- Conflicts: `git fetch origin && git merge origin/develop` on your branch, keep everyone's work, test, push.
- Merge features with a merge commit and delete the branch. Never force-push a shared branch.
- See BRANCHING.md for releases and hotfixes.
EOF
cat > .github/pull_request_template.md <<'EOF'
## What and why

Closes KE-

## How I tested it

- [ ] Tests pass locally
- [ ] Tested on a device or emulator (screens changed)

## Checklist

- [ ] Branch name and commit messages follow CONTRIBUTING.md
- [ ] No secrets, keystores or customer data in the diff
- [ ] CHANGELOG.md updated (release and hotfix PRs)
EOF
cat > .github/CODEOWNERS <<'EOF'
*            @kirana-express/partner-app-devs
/rulesets/   @kirana-express/release-managers
/.github/    @kirana-express/release-managers
EOF
cat > rulesets/main.json <<'EOF'
{
  "name": "protect-main",
  "target": "branch",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["refs/heads/main"], "exclude": [] } },
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" },
    { "type": "pull_request", "parameters": {
        "required_approving_review_count": 2, "dismiss_stale_reviews_on_push": true, "require_code_owner_review": true,
        "require_last_push_approval": false, "required_review_thread_resolution": true } },
    { "type": "required_status_checks", "parameters": {
        "strict_required_status_checks_policy": false, "required_status_checks": [ { "context": "test" } ] } }
  ],
  "bypass_actors": []
}
EOF
cat > rulesets/develop.json <<'EOF'
{
  "name": "protect-develop",
  "target": "branch",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["refs/heads/develop"], "exclude": [] } },
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" },
    { "type": "pull_request", "parameters": {
        "required_approving_review_count": 1, "dismiss_stale_reviews_on_push": true, "require_code_owner_review": false,
        "require_last_push_approval": false, "required_review_thread_resolution": true } }
  ],
  "bypass_actors": []
}
EOF
cat > TRUNK-WEB.md <<'EOF'
# Web Dashboard: Trunk-Based Development (proposal)

The dashboard is a web app with one live version, deployed several times a day (B9), so it doesn't need release branches or `develop`.

- **One trunk:** `main` is always releasable. Branches live hours (at most a day), are small, and merge by squash after one review and green CI.
- **Feature flags:** unfinished features merge behind a flag that is off in production (remote config), are turned on per shop or for
  everyone without a deploy, and the flag is deleted within two weeks of full rollout.
- **CI is the gate:** unit and end-to-end tests run on every PR and on `main`; `main` deploys automatically to staging, then to production
  after smoke tests. A red `main` is fixed or reverted within 15 minutes.
- **Releases are tags:** every production deploy is tagged `web-YYYY.MM.DD.N` and release notes are generated from merged PRs.
- **Hotfixes are normal PRs:** fix on a short branch, merge, deploy; rollbacks redeploy the previous tag.
- **Protection:** ruleset on `main` with PR required, one approval, required status checks, no force-push, no deletion.
- **Why it fits:** deploying many times a day with strong tests makes long-lived branches pure cost: every day a branch lives adds
  merge conflicts and delays feedback.
EOF
cat > .githooks/commit-msg <<'EOF'
#!/usr/bin/env bash
# Kirana Partner App: type(scope): summary (KE-<number>)
first=$(head -n1 "$1")
case "$first" in "Merge "*|"Revert "*) exit 0 ;; esac
printf '%s' "$first" | grep -qE '^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\([a-z0-9-]+\))?!?: .+ \(KE-[0-9]+\)$' && exit 0
echo "✖ Use: type(scope): summary (KE-123)   got: $first" >&2
exit 1
EOF
chmod +x .githooks/commit-msg
git add -A && git commit -q -m "docs(repo): branching strategy, contribution rules and rulesets (KE-103)"
git switch -q develop && git merge -q --no-ff --no-edit feature/KE-103-branching-docs && git branch -q -d feature/KE-103-branching-docs
git config core.hooksPath .githooks
git switch -q -c release/1.0.0 develop
echo "1.0.0" > VERSION
printf '\n## 1.0.0\n- Order list (KE-101)\n- Accept an order (KE-102)\n' >> CHANGELOG.md
git add -A && git commit -q -m "chore(release): version 1.0.0 (KE-110)"
sed -i 's/^ORDER_TIMEOUT_MINUTES = 10$/ORDER_TIMEOUT_MINUTES = 15/' app/settings.txt
git add -A && git commit -q -m "fix(orders): longer order timeout found in QA (KE-111)"
git switch -q main && git merge -q --no-ff -m "Merge branch 'release/1.0.0'" release/1.0.0
git tag -a v1.0.0 -m "Release 1.0.0"
git switch -q develop && git merge -q --no-ff --no-edit release/1.0.0 && git branch -q -d release/1.0.0
git switch -q -c feature/KE-104-order-sound develop
echo "NEW_ORDER_SOUND = bell" >> app/settings.txt
git add -A && git commit -q -m "feat(orders): sound for new orders (KE-104)"
git switch -q develop && git merge -q --no-ff --no-edit feature/KE-104-order-sound && git branch -q -d feature/KE-104-order-sound
git switch -q -c hotfix/1.0.1 v1.0.0
echo "Screens: login, today's orders, order list (no crash when empty)" > app/screens.txt
echo "1.0.1" > VERSION
git add -A && git commit -q -m "fix(orders): no crash on an empty order list (KE-120)"
git switch -q main && git merge -q --no-ff -m "Merge branch 'hotfix/1.0.1'" hotfix/1.0.1
git tag -a v1.0.1 -m "Hotfix 1.0.1"
git switch -q develop && git merge -q --no-ff --no-edit hotfix/1.0.1 && git branch -q -d hotfix/1.0.1
git switch -q -c release/1.1.0 develop
echo "1.1.0" > VERSION
git add -A && git commit -q -m "chore(release): version 1.1.0 (KE-130)"
git log --oneline --graph --all --decorate | head -30
echo "✔ reference solution built"
REF
chmod +x ~/codekerdos/labs/assignment-p4/build-reference.sh
~/codekerdos/labs/assignment-p4/build-reference.sh
````

**Notes on the reference:**

- The hotfix merge into `develop` conflicts on `VERSION` when `develop` already has a different version; here it doesn't (`develop` still
  says `1.0.0`). Learners who cut `release/1.1.0` **before** the hotfix must merge the hotfix into that release branch and keep `1.1.0`
  (`git checkout --ours VERSION`), as in lab 0405's Fix-it.
- `main` requires **2** approvals in the reference: a defensible choice for production with five developers. `check.sh` accepts 1 or more.
- Every step is written out (no loops or helpers) so you can show it line by line in class.
