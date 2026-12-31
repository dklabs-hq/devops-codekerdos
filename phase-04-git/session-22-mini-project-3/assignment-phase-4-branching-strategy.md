# Assignment Phase 4 — Implement a Branching Strategy in Git

| Phase | Covers | Effort | Cost | Tools |
|---|---|---|---|---|
| 4 · Git & Source Control | Sessions 19–22 · Labs 0401–0407 | 4–5 hours, take-home | 🟢 Free (everything is local; GitHub is optional for the stretch goals) | Git, Markdown, Mermaid, JSON, Python 3 (for `check.sh`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

"Which branching strategy would you use, and how would you set it up?" is a standard DevOps interview question, and a real first task in
many jobs. In this assignment you **choose** a strategy for a client from its requirements, **write it down** so a new developer could
follow it, **encode the rules** as GitHub rulesets, and then **implement it**: a repository whose history shows a full release cycle
(features, a release branch, a tagged release, a hotfix while the next release is in QA) exactly as your document says.

| Deliverable | What you prove | Points |
|---|---|---|
| The repository history | You can run the strategy: branches, `--no-ff` merges, annotated tags, back-merges | Auto |
| `BRANCHING.md` | You can choose and justify a strategy and write procedures people can follow | Auto + trainer |
| `rulesets/main.json`, `rulesets/develop.json` | You can turn rules into enforceable GitHub configuration | Auto |
| `CONTRIBUTING.md`, PR template, `CODEOWNERS` | You can set up a repository for a team | Auto |

### The client

> 🎫 **Ticket OB-4901 · from Orbit Bazaar's consulting arm:** "Kirana Express liked our AWS design. Their next project is the **Kirana
> Partner App**, an Android app that shop owners use to accept orders. Five developers, one QA engineer, one release manager. They've been
> working on one branch and shipping broken builds. Define their branching strategy and set up the repository."

**Kirana Partner App requirements**

| # | Requirement |
|---|---|
| B1 | The app ships to Google Play **every two weeks**; Play review takes 1–3 days, and QA needs a **frozen** build for 3 days before submission |
| B2 | A crash in the **live** version must be fixable within 24 hours, **even while the next release is in QA** |
| B3 | Every change that reaches the production line must be **reviewed** and **traceable to a ticket** `KE-<number>` |
| B4 | Versions follow **semantic versioning**; every production release is identifiable by an **annotated tag** `vX.Y.Z` |
| B5 | Nobody may **force-push** or **delete** the production or the integration branch |
| B6 | Commit messages follow **Conventional Commits** and mention the ticket (`feat(orders): accept an order (KE-104)`) |
| B7 | Developers need written procedures: how to start a feature, cut a release, ship a hotfix |
| B8 | AI tools may draft commit messages, PR descriptions and YAML, but a human reviews everything, and no secrets ever go into AI tools |
| B9 | The **web dashboard** team (a separate repository) deploys several times a day (stretch goal S1) |
| B10 | The repository contains contribution rules, a pull request template and code owners |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Before You Start

**Everything here is new work.** The block creates `~/codekerdos/labs/assignment-p4/kirana-partner-app`: a Git repository with one commit
on `main` (the app skeleton, version `0.9.0`) and templates for the documents, which are **not committed yet** (they'll arrive through your
own feature branch). It's safe to run again: it never overwrites files you've started.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/assignment-p4
cat > ~/codekerdos/labs/assignment-p4/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Assignment Phase 4 — Start here. Creates the Kirana Partner App repository (one commit on main) and the document
# templates (untracked). Never overwrites files you've started.
set -euo pipefail
W="$HOME/codekerdos/labs/assignment-p4"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
new() { if [ -e "$1" ]; then ok "$1 exists: kept"; return 1; fi; }
[ -n "$(git config --global user.name)" ] || { echo "  ✖ No Git identity → lab 0401, Step 1"; exit 1; }
if [ -d kirana-partner-app/.git ]; then ok "kirana-partner-app exists: kept"; else
  mkdir -p kirana-partner-app/app && cd kirana-partner-app && git init -q -b main
  echo "0.9.0" > VERSION
  printf '# Changelog\n\n## 0.9.0\n- Pilot build for 20 shops\n' > CHANGELOG.md
  printf 'Screens: login, today\x27s orders\n' > app/screens.txt
  printf 'ORDER_TIMEOUT_MINUTES = 10\n' > app/settings.txt
  printf '# Kirana Partner App\n\nThe Android app shop owners use to accept Kirana Express orders.\n' > README.md
  git add -A && git -c commit.gpgsign=false commit -q -m "chore: app skeleton for the pilot (KE-100)"
  git -c tag.gpgsign=false tag -a v0.9.0 -m "Pilot 0.9.0"
  cd "$W"; ok "kirana-partner-app: main at v0.9.0"
fi
cd kirana-partner-app
if new BRANCHING.md; then cat > BRANCHING.md <<'EOF'
# Kirana Partner App: Branching Strategy

## 1. Strategy and why
<which strategy, and which requirements (B1–B10) decided it>

## 2. Branches
<every long-lived and short-lived branch type: name pattern, created from, merged into, lifetime>

## 3. Diagram
<a mermaid gitGraph showing one release cycle with a hotfix>

## 4. Feature workflow
<numbered steps a developer follows, with the git and gh commands>

## 5. Release workflow
<numbered steps for the release manager, from cutting the branch to the tag and back-merge>

## 6. Hotfix workflow
<numbered steps, including what happens when a release branch is open>

## 7. Versioning and tags
<SemVer rules for this app, tag format, who creates tags>

## 8. Protection rules
<a table: branch, rule, why, and the ruleset file that enforces it>

## 9. Commit messages and AI use
<the commit format with an example, and the team's rules for AI tools>

## 10. Why not trunk-based or GitHub Flow
<why not, and what would have to change before switching>
EOF
ok "BRANCHING.md (template)"; fi
if new CONTRIBUTING.md; then printf '# Contributing\n\n<the short version of BRANCHING.md: the rules a developer must follow every day>\n' > CONTRIBUTING.md; ok "CONTRIBUTING.md (template)"; fi
mkdir -p .github rulesets
if new .github/pull_request_template.md; then printf '<sections every PR description must have>\n' > .github/pull_request_template.md; ok ".github/pull_request_template.md (template)"; fi
if new .github/CODEOWNERS; then printf '<path patterns and owners>\n' > .github/CODEOWNERS; ok ".github/CODEOWNERS (template)"; fi
if new rulesets/main.json; then printf '{ "name": "<ruleset name>" }\n' > rulesets/main.json; ok "rulesets/main.json (template)"; fi
if new rulesets/develop.json; then printf '{ "name": "<ruleset name>" }\n' > rulesets/develop.json; ok "rulesets/develop.json (template)"; fi
echo "READY — your repository is $W/kirana-partner-app (the templates are untracked on purpose)"
START_SH
mv ~/codekerdos/labs/assignment-p4/start-lab.sh.tmp ~/codekerdos/labs/assignment-p4/start-lab.sh && chmod +x ~/codekerdos/labs/assignment-p4/start-lab.sh && ~/codekerdos/labs/assignment-p4/start-lab.sh
```

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📐 The Specification

### Part 1 · Choose the strategy

Read B1–B10 and decide. (Hint: lab 0405, Step 6, and its *questions to ask* table.) Whatever you choose, the rest of the specification
describes the history `check.sh` expects, which is a GitFlow cycle: if you'd choose differently, argue it in section 10 and in the
interview, but implement the cycle below.

### Part 2 · The history to build

Work in `~/codekerdos/labs/assignment-p4/kirana-partner-app`. Every non-merge commit uses Conventional Commits with a `KE-` ticket. Build
this, in this order:

| # | What | Rules |
|---|---|---|
| 1 | `develop` from `main` | |
| 2 | `feature/KE-101-order-list` → `develop` | Any small change to `app/`; merge with `--no-ff` |
| 3 | `feature/KE-102-accept-order` → `develop` | `--no-ff` |
| 4 | `feature/KE-103-branching-docs` → `develop` | Commits **your documents**: `BRANCHING.md`, `CONTRIBUTING.md`, `.github/…`, `rulesets/…`; `--no-ff` |
| 5 | `release/1.0.0` from `develop` | `VERSION` → `1.0.0`, a `CHANGELOG.md` entry, **one QA fix** commit |
| 6 | Finish 1.0.0 | `--no-ff` into `main`; annotated tag `v1.0.0`; `--no-ff` back into `develop`; delete the release branch |
| 7 | `feature/KE-104-…` → `develop` | One more feature after the release |
| 8 | `hotfix/1.0.1` from `v1.0.0` | A fix + `VERSION` → `1.0.1`; `--no-ff` into `main`; annotated tag `v1.0.1`; `--no-ff` into `develop`; delete it |
| 9 | `release/1.1.0` from `develop` | `VERSION` → `1.1.0`; **leave it open** (it's "in QA"): it must already contain the 1.0.1 fix |

### Part 3 · The documents

| File | Must contain |
|---|---|
| `BRANCHING.md` | All 10 sections from the template, none of the template's `<…>` lines left, at least 600 words, and in section 3 a ` ```mermaid ` block with a `gitGraph` |
| `CONTRIBUTING.md` | The daily rules: branch names, commit format, PR and review rules, conflict handling |
| `.github/pull_request_template.md` | What and why, `Closes KE-…`, how it was tested, a checklist |
| `.github/CODEOWNERS` | Owners for everything and for `rulesets/` and `.github/` |
| `rulesets/main.json` | A GitHub ruleset (lab 0404's format) targeting `refs/heads/main`: `deletion`, `non_fast_forward`, `pull_request` with **at least one approval**, `required_status_checks` |
| `rulesets/develop.json` | The same for `refs/heads/develop` (status checks optional) |

> 💡 `conditions.ref_name.include` takes `["refs/heads/main"]` or `["~DEFAULT_BRANCH"]` for `main`, and `["refs/heads/develop"]` for
> `develop`. Check your JSON with `python3 -m json.tool rulesets/main.json`.

### Stretch goals

| # | Goal |
|---|---|
| S1 | `TRUNK-WEB.md`: a one-page **trunk-based** proposal for the web dashboard team (B9): short-lived branches, feature flags, release tags, the CI it needs |
| S2 | A shared hook: `.githooks/commit-msg` enforcing your commit format (lab 0406), committed, and `git config core.hooksPath .githooks` |
| S3 | Push the repository to GitHub (public), apply both rulesets with `gh api`, and show that a direct push to `main` is refused (screenshot) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Check Your Work

<details>
<summary>👉 <b>Click to view</b> — create <code>check.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/assignment-p4
cat > ~/codekerdos/labs/assignment-p4/check.sh.tmp <<'CHECK_SH'
#!/usr/bin/env bash
# Assignment Phase 4 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/assignment-p4/assignment-result.txt for submission.
# Read-only: it reads your assignment repository and documents on this machine; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=assignment-p4; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line()  { OUT="$OUT$1"$'\n'; printf '%s\n' "$1"; }
check() {   # check <points> <core|stretch> <description> <hint> <function>
  local pts=$1 kind=$2 desc=$3 hint=$4 fn=$5
  if [ "$kind" = stretch ]; then SMAX=$((SMAX + pts)); desc="🚀 $desc"; else MAX=$((MAX + pts)); fi
  if "$fn" >/dev/null 2>&1; then
    if [ "$kind" = stretch ]; then SSCORE=$((SSCORE + pts)); else SCORE=$((SCORE + pts)); fi
    line "$(printf '✅ %-54s %3s/%-3s' "$desc" "$pts" "$pts")"
  else
    line "$(printf '❌ %-54s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"
  fi
}
sha()      { if command -v sha256sum >/dev/null 2>&1; then sha256sum; else shasum -a 256; fi; }
filled()   { [ -s "$1" ] && ! grep -q '<[^>]*>' "$1"; }     # file exists and no <placeholders> are left
incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$1")" -eq 3 ]; }
subj()     { git -C "$1" log --format=%s "${2:-HEAD}" 2>/dev/null; }       # subj <repo> [rev] → commit subjects
has()      { subj "$1" "${3:-HEAD}" | grep -qE "$2"; }                     # has <repo> <regex> [rev]
command -v git >/dev/null 2>&1 || { echo "❌ git not found: sudo apt install -y git"; exit 1; }
R="$DIR/kirana-partner-app"; G() { git -C "$R" "$@" 2>/dev/null; }
DOC() { G show "develop:$1"; }
annot() { [ "$(G cat-file -t "$1")" = tag ]; }
noph()  { [ -s "$1" ] && ! grep -qE '^<[^>]*>$' "$1"; }                  # no template placeholder line left
CC='^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\([a-z0-9-]+\))?!?: .*KE-[0-9]+'
c_repo()      { [ -d "$R/.git" ] && G rev-parse -q --verify main >/dev/null && G rev-parse -q --verify develop >/dev/null && G rev-parse -q --verify release/1.1.0 >/dev/null; }
c_tags()      { annot v1.0.0 && annot v1.0.1 && G rev-parse -q --verify 'v1.0.0^2' >/dev/null && G rev-parse -q --verify 'v1.0.1^2' >/dev/null \
                && G merge-base --is-ancestor v1.0.0 main && G merge-base --is-ancestor v1.0.1 main; }   # tags on merge commits on main
c_mainline()  { local c n=0 bad=0; for c in $(G rev-list --first-parent main | sed '$d'); do n=$((n + 1)); [ "$(G rev-list --parents -n1 "$c" | wc -w)" -eq 3 ] || bad=1; done
                [ "$n" -ge 2 ] && [ "$bad" -eq 0 ]; }
c_features()  { [ "$(G log develop --merges --format=%s | grep -cE "^Merge branch 'feature/KE-[0-9]+-[a-z0-9-]+' into develop")" -ge 4 ]; }
c_backmerge() { G merge-base --is-ancestor 'v1.0.1^2' develop && G merge-base --is-ancestor 'v1.0.1^2' release/1.1.0 \
                && G merge-base --is-ancestor 'v1.0.0^2' develop && ! G merge-base --is-ancestor release/1.1.0 main; }
c_versions()  { [ "$(G show v1.0.0:VERSION)" = 1.0.0 ] && [ "$(G show v1.0.1:VERSION)" = 1.0.1 ] && [ "$(G show release/1.1.0:VERSION)" = 1.1.0 ] \
                && [ "$(G show main:VERSION)" = 1.0.1 ]; }
c_commits()   { local s t m; s=$(G log --all --no-merges --format=%s | grep -v '(KE-100)$'); t=$(printf '%s\n' "$s" | grep -c .); m=$(printf '%s\n' "$s" | grep -cE "$CC")
                [ "$t" -ge 8 ] && [ $((m * 100)) -ge $((t * 90)) ]; }
c_rulesets()  { DOC rulesets/main.json > "$DIR/.m.json" && DOC rulesets/develop.json > "$DIR/.d.json" && python3 - "$DIR/.m.json" "$DIR/.d.json" <<'PY'
import json, sys
for f, need_checks in ((sys.argv[1], True), (sys.argv[2], False)):
    r = json.load(open(f))
    types = {x["type"]: x for x in r["rules"]}
    assert r.get("enforcement") == "active" and r.get("target", "branch") == "branch"
    assert {"deletion", "non_fast_forward", "pull_request"} <= types.keys()
    assert types["pull_request"]["parameters"]["required_approving_review_count"] >= 1
    assert r["conditions"]["ref_name"]["include"]
    if need_checks:
        assert types["required_status_checks"]["parameters"]["required_status_checks"]
PY
}
c_docs()      { DOC BRANCHING.md > "$DIR/.b.md" && noph "$DIR/.b.md" && [ "$(grep -cE '^## ([1-9]|10)\. ' "$DIR/.b.md")" -eq 10 ] \
                && grep -q '^```mermaid' "$DIR/.b.md" && grep -q 'gitGraph' "$DIR/.b.md" && [ "$(wc -w < "$DIR/.b.md")" -ge 600 ]; }
c_files()     { local f; for f in CONTRIBUTING.md .github/pull_request_template.md .github/CODEOWNERS; do DOC "$f" > "$DIR/.f" && noph "$DIR/.f" || return 1; done
                DOC .github/CODEOWNERS | grep -q '^\*' && ! G grep -qE '^(<{7}|>{7}|[|]{7})( |$)|^={7}$' develop release/1.1.0 main; }
s_trunk()     { DOC TRUNK-WEB.md > "$DIR/.t.md" && noph "$DIR/.t.md" && grep -qi 'feature flag' "$DIR/.t.md" && [ "$(wc -w < "$DIR/.t.md")" -ge 200 ]; }
s_hooks()     { [ "$(G config core.hooksPath)" = .githooks ] && [ -x "$R/.githooks/commit-msg" ] && DOC .githooks/commit-msg | grep -q 'KE-'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Assignment Phase 4 · check.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "Repository with main, develop, release/1.1.0"      "Part 2, rows 1 and 9" c_repo
check 10 core    "Annotated tags v1.0.0 and v1.0.1 on merges"         "Part 2, rows 6 and 8: git tag -a" c_tags
check 10 core    "main: every commit is a release/hotfix merge"       "B1/B3: --no-ff merges only, nothing else on main" c_mainline
check 10 core    "4 feature/KE-… merges into develop (--no-ff)"       "Part 2, rows 2–4 and 7" c_features
check 10 core    "Back-merges: 1.0.0 and 1.0.1 in develop and 1.1.0"  "Part 2, rows 6, 8 and 9" c_backmerge
check 5  core    "VERSION: 1.0.0, 1.0.1, 1.1.0 in the right places"   "Part 2, rows 5, 8 and 9" c_versions
check 5  core    "≥90% Conventional Commits with KE- tickets"         "B6: type(scope): summary (KE-123)" c_commits
check 5  core    "rulesets/main.json and develop.json are valid"      "Part 3: rules and approvals" c_rulesets
check 5  core    "BRANCHING.md: 10 sections, gitGraph, no <…>"        "Part 3, committed on develop" c_docs
check 5  core    "CONTRIBUTING, PR template, CODEOWNERS; no markers"  "Part 3, committed on develop" c_files
check 5  stretch "TRUNK-WEB.md for the web team"                      "S1" s_trunk
check 5  stretch "Shared commit-msg hook in .githooks"                "S2" s_hooks
line "──────────────────────────────────────────────────────────────────────"
line "Automatic checks: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX   ·   The trainer marks the rest (see Rubric)"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/assignment-result.txt"; echo "Saved to $DIR/assignment-result.txt"
CHECK_SH
mv ~/codekerdos/labs/assignment-p4/check.sh.tmp ~/codekerdos/labs/assignment-p4/check.sh && chmod +x ~/codekerdos/labs/assignment-p4/check.sh
echo "✔ check.sh created. Run it with: ~/codekerdos/labs/assignment-p4/check.sh"
```

</details>

```bash
~/codekerdos/labs/assignment-p4/check.sh
```

`check.sh` reads the documents **from `develop`**, so commit them (Part 2, row 4) before checking. Your trainer marks the remaining 30 points
by reading `BRANCHING.md`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📊 Rubric (100 points)

| Area | Points | Full marks look like |
|---|---|---|
| Automatic checks | 70 | Every `check.sh` core line is ✅ |
| Justification | 15 | The strategy is tied to specific requirements (B1, B2, B4…); section 10 honestly says what would make trunk-based possible (test automation, feature flags, faster store review) |
| Procedures | 10 | A new developer could follow sections 4–6 without asking anyone: commands included, the "release branch open during a hotfix" case covered |
| Clarity | 5 | The diagram matches the real history; tables are complete; no filler |

> **Pass mark:** 60 / 100.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📤 Submission

1. A zip of the repository **including** `.git` (the history is the deliverable):
   `cd ~/codekerdos/labs/assignment-p4 && zip -qr kirana-partner-app.zip kirana-partner-app`
2. `assignment-result.txt`
3. Stretch S3: the GitHub URL and the screenshot

Submit before **Phase 5** starts. This repository is a strong portfolio piece: "I designed and implemented a GitFlow strategy with rulesets
for a mobile team" is an interview story with evidence.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `check.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| ❌ on documents although you wrote them | They're not committed on `develop` yet, a template line `<…>` is left, or `BRANCHING.md` is under 600 words | `git show develop:BRANCHING.md \| grep -nE '^<.*>$'`; `git show develop:BRANCHING.md \| wc -w` |
| ❌ *main: every commit is a release/hotfix merge* | A commit was made directly on `main`, or a merge fast-forwarded | `git log --first-parent --oneline main`; redo with `--no-ff` (only possible before you push anywhere) |
| ❌ on features although you merged four | A merge fast-forwarded (no merge commit), or the branch name doesn't match `feature/KE-<n>-<words>` | `git log develop --merges --oneline` |
| ❌ on back-merges | The hotfix went into `main` only | `git switch develop && git merge --no-ff hotfix/1.0.1` (or the tag `v1.0.1` if the branch is gone), then recreate `release/1.1.0` from `develop` |
| ❌ on tags | Lightweight tags (`git tag v1.0.0` without `-a`) | `git tag -d v1.0.0`, then `git tag -a v1.0.0 -m "Release 1.0.0" <merge-commit>` |
| ❌ on rulesets | JSON syntax, or a missing rule/parameter | `python3 -m json.tool rulesets/main.json`; compare with lab 0404's `ruleset-main.json` |
| The mermaid diagram doesn't render | A syntax error | Paste it into [mermaid.live](https://mermaid.live) (`gitGraph` uses `commit`, `branch`, `checkout`, `merge`) |
