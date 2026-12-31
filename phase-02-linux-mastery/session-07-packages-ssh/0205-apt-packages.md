# 0205 — Packages the Production Way: APT, Vendor Repositories and Signing Keys

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Linux Mastery | 7 · Packages & SSH | ⭐ Core 55 min · 🚀 Stretch 10 min | 🟢 Free | `apt`, `dpkg`, `apt-mark`, `gpg`, `unattended-upgrades` on Ubuntu 24.04 (WSL2 or EC2) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Almost every tool in this course reaches your servers as a **package**: Git, curl, nginx, Docker, Jenkins,
Grafana, Elasticsearch. On Ubuntu, **APT** downloads packages from **repositories**, checks that they were
**signed** by someone you trust, installs their **dependencies** and keeps a record of everything it did.
**dpkg** is the lower layer underneath: it knows which files belong to which package.

| Word | Meaning | On your machine |
|---|---|---|
| **Package** (`.deb`) | Files + metadata: name, version, dependencies, install scripts | `jq_1.7.1-3build1_amd64.deb` |
| **Repository** | A web server with packages and an index, signed with the publisher's key | `http://archive.ubuntu.com/ubuntu noble main` |
| **Package index** | Your local copy of "what's available where", refreshed by `apt update` | `/var/lib/apt/lists/` |
| **Signing key** | The publisher's public key; APT refuses an index it can't verify | `/usr/share/keyrings/ubuntu-archive-keyring.gpg` |
| **Source file** | Which repository, which suites, **which key** | `/etc/apt/sources.list.d/ubuntu.sources` |
| **Manual / auto** | You asked for it / it came as a dependency | `apt-mark showmanual` |

```text
 /etc/apt/sources.list.d/*.sources ──► apt update ──► /var/lib/apt/lists/  (index, signature checked with Signed-By key)
                                                           │
 apt install jq ──► resolve dependencies ──► download .deb ──► dpkg unpacks files, runs scripts ──► /var/lib/dpkg/
                                                                                        └──► /var/log/apt/history.log
```

![How APT installs software: source files in /etc/apt/sources.list.d name each repository and the one key allowed to sign it; apt update downloads each repository's index and checks its signature against that key; apt install resolves dependencies, downloads the packages and hands them to dpkg, which unpacks the files, records which files belong to which package in /var/lib/dpkg and writes the action to /var/log/apt/history.log; a vendor repository such as GitHub's is added the same way, with its own key in /etc/apt/keyrings, verified by fingerprint before it is trusted](images/0205-apt-flow.svg)

> 🍎 **Mac users: do this lab on your EC2 instance.** macOS uses Homebrew, not APT, and servers run Linux.

### Your scenario

> 🎫 **Ticket OB-2051 · from the platform lead:** "Every server was set up by hand, each a bit differently.
> Write down how we install software: from Ubuntu where we can, from the vendor's **signed** repository when
> Ubuntu's copy is too old, nothing unsigned, the versions we tested **pinned**, and security updates on
> autopilot. Do it once on your server so we can see it works."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain repositories, the package index, dependencies and signing keys, and read a `.sources` file
- Search, inspect, install, remove and **purge** packages; clean up dependencies with `autoremove`
- Answer "which package owns this file?" and "what did this package install?" with `dpkg`
- Add a vendor repository the current way: a keyring in `/etc/apt/keyrings`, **verified by fingerprint**,
  scoped with `Signed-By`
- Pin a version with `apt-mark hold` and check that security updates install themselves
- Fix a repository whose signing key no longer matches

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0204](../session-06-processes-logs/0204-logs-text-tools.md) done | You can read a log with `grep` and `tail` |
| Ubuntu 24.04 with `sudo` | `grep VERSION_ID /etc/os-release` shows `24.04`; `sudo -v` asks for your password and succeeds |
| Internet access | `curl -sI https://archive.ubuntu.com \| head -1` prints an HTTP status |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0205
cat > ~/codekerdos/labs/0205/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0205 — Start here. Checks Ubuntu, sudo and the tools this lab uses, and writes packages.md (your answers sheet).
# Changes nothing on the system. Safe to run again: it keeps packages.md if you already started filling it in.
set -euo pipefail
[ "$(uname -s)" = Linux ] && command -v apt >/dev/null || { echo "✖ This lab needs Ubuntu (WSL2 or your EC2 instance). On a Mac, ssh to EC2 and run it there."; exit 1; }
W="$HOME/codekerdos/labs/0205"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
. /etc/os-release
[ "${VERSION_ID:-}" = 24.04 ] && ok "Ubuntu $VERSION_ID ($VERSION_CODENAME)" || echo "  ⚠ Ubuntu ${VERSION_ID:-?}: the lab is written for 24.04; most steps still work"
sudo -v && ok "sudo works"
command -v gpg >/dev/null && ok "gpg found" || echo "  ✖ gpg missing → sudo apt update && sudo apt install -y gpg"
command -v curl >/dev/null && ok "curl found" || echo "  ✖ curl missing → sudo apt update && sudo apt install -y curl"
[ -f /etc/apt/sources.list.d/ubuntu.sources ] && ok "Ubuntu's repositories are in the deb822 format (ubuntu.sources)"
[ -f /etc/apt/sources.list.d/github-cli.list ] && echo "  ℹ You already have GitHub's repository as github-cli.list: Step 5 replaces it with github-cli.sources"
[ -f packages.md ] || cat > packages.md <<'EOF'
1. jq version installed (dpkg -l jq): <version>
2. Package that owns /usr/bin/curl (dpkg -S): <package>
3. dpkg state of nginx-common after apt remove (first two letters in dpkg -l): <state>
4. Folder nginx-common left behind after apt remove: <path>
5. Repository gh comes from (the 500 line under the installed version in apt policy gh): <url>
6. Last 16 characters of the GitHub CLI key fingerprint you verified: <characters>
EOF
ok "packages.md (fill it in as you go, with vim)"
echo "READY — your files are in $W"
START_SH
mv ~/codekerdos/labs/0205/start-lab.sh.tmp ~/codekerdos/labs/0205/start-lab.sh && chmod +x ~/codekerdos/labs/0205/start-lab.sh && ~/codekerdos/labs/0205/start-lab.sh
```

</details>

✅ **Checkpoint:** `Ubuntu 24.04 (noble)`, `sudo works`, `gpg found`, `curl found`, the `ubuntu.sources` line, `READY`.

---

### ⭐ Step 1 — Where Packages Come From

```bash
grep -E '^(VERSION_ID|VERSION_CODENAME)=' /etc/os-release
cat /etc/apt/sources.list.d/ubuntu.sources
ls /etc/apt/sources.list.d/ /etc/apt/keyrings/ 2>/dev/null
sudo apt update
apt list --upgradable 2>/dev/null | head -5
ls /var/lib/apt/lists/ | head -5
```

**🔍 Reading `ubuntu.sources` (the deb822 format)**

| Field | Example | Meaning |
|---|---|---|
| `Types` | `deb` | Binary packages (`deb-src` would be source code) |
| `URIs` | `http://archive.ubuntu.com/ubuntu/` | The repository's address (EC2 uses a regional mirror) |
| `Suites` | `noble noble-updates noble-backports` and `noble-security` | The release, its bug fixes, newer extras, **security fixes** |
| `Components` | `main restricted universe multiverse` | Supported by Canonical · drivers · community · non-free |
| `Signed-By` | `/usr/share/keyrings/ubuntu-archive-keyring.gpg` | The **only** key allowed to sign this repository |

`apt update` downloads the **index**, not software: it changes nothing that's installed. That's why it comes
before every install, and why `apt list --upgradable` only knows about updates after it.

✅ **Checkpoint:** `VERSION_CODENAME=noble`; two stanzas in `ubuntu.sources` (the second one for
`noble-security`); `apt update` ends with `Reading package lists... Done` and maybe `N packages can be
upgraded`; `/var/lib/apt/lists/` holds files named after the repositories.

---

### ⭐ Step 2 — Look Before You Install

```bash
apt search --names-only '^jq$' 2>/dev/null
apt show jq 2>/dev/null | grep -E '^(Package|Version|Depends|Installed-Size|Homepage|APT-Sources):'
apt policy jq
apt-cache depends jq
```

| Command | Answers |
|---|---|
| `apt search --names-only '^jq$'` | Is there a package with exactly this name? (`^…$` = whole name) |
| `apt show` | What it is, its version, its size, its **dependencies**, which repository has it |
| `apt policy` | `Installed:` version, `Candidate:` (what `install` would pick), and **where from**, with priorities |
| `apt-cache depends` | The packages it needs (`libjq1`, `libonig5`) |

✅ **Checkpoint:** one search result `jq/noble …`; `Depends: libjq1 (= …)`; `apt policy jq` says
`Installed: (none)` (or a version, if you already had it) and a `Candidate:` from `noble/main` or `noble-updates`.

---

### ⭐ Step 3 — Install, Then Prove What Happened

```bash
sudo apt install -y jq tree
dpkg -l jq tree | tail -2
jq --version; tree --version
dpkg -L jq | grep bin/
dpkg -S "$(command -v curl)"
apt-mark showmanual | grep -E '^(jq|tree)$'
apt-mark showauto | grep -E '^lib(jq|onig)'
grep -A4 'Commandline: apt install -y jq tree' /var/log/apt/history.log | tail -5
```

| Output | Meaning |
|---|---|
| `ii` at the start of `dpkg -l` | **i**nstalled (wanted) and **i**nstalled (actual state): fully installed and configured |
| `dpkg -L jq` | Every file the package put on disk |
| `dpkg -S /usr/bin/curl` | The package that **owns** a file: the first question when something odd sits in `/usr/bin` |
| Manual vs auto | `jq` and `tree` are **manual** (you asked); `libjq1` is **auto** (a dependency) and `autoremove` may remove it once nothing needs it |
| `history.log` | Who installed what, and when: the audit trail of every `apt` action |

Fill in lines 1 and 2 of `packages.md`:

```bash
vim ~/codekerdos/labs/0205/packages.md
```

✅ **Checkpoint:** two `ii` lines; `jq-1.7.1` and `tree v2.1.1` (or similar); `/usr/bin/jq`; `curl: /usr/bin/curl`;
`jq` and `tree` listed as manual, `libjq1` and `libonig5` as auto; a `history.log` block with `Install: jq…`.

---

### ⭐ Step 4 — Remove, Purge and Autoremove

nginx is a good test subject: it brings configuration files in `/etc/nginx` and a few libraries.

```bash
sudo apt install -y nginx
dpkg -l nginx nginx-common | tail -2
ls /etc/nginx
sudo apt remove -y nginx nginx-common
dpkg -l nginx nginx-common | tail -2
ls /etc/nginx
```

Fill in lines 3 and 4 of `packages.md`. Then finish the job:

```bash
sudo apt purge -y nginx-common
ls /etc/nginx
sudo apt autoremove -y
```

| Command | Removes | Keeps |
|---|---|---|
| `apt remove` | The program files | **Configuration files** (state `rc`: removed, config remains), so a reinstall finds your settings |
| `apt purge` | Program files **and** configuration | Nothing (your own extra files in those folders may stay) |
| `apt autoremove` | Auto-installed dependencies nothing needs any more | Everything marked manual |

✅ **Checkpoint:** `ii` twice after the install; after `remove`, `nginx` shows `un` and `nginx-common` shows
`rc`, and `/etc/nginx` still lists `nginx.conf`, `sites-available` …; after `purge`, `ls: cannot access
'/etc/nginx'`; `autoremove` removes leftover libraries (or `0 to remove`).

---

### ⭐ Step 5 — A Vendor Repository, the Secure Way

Ubuntu's own `gh` (GitHub CLI) is often far behind. GitHub publishes its own signed repository. Adding a
repository means trusting its key with root access to your server, so you check the key **before** trusting it.

```bash
apt policy gh | head -3
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL -o /tmp/githubcli-archive-keyring.gpg https://cli.github.com/packages/githubcli-archive-keyring.gpg
gpg --show-keys --with-fingerprint /tmp/githubcli-archive-keyring.gpg
```

Compare **all 40 characters** of the fingerprint with the one GitHub publishes for the key it has used since
September 2026: **`7F38 BBB5 9D06 4DBC B3D8 4D72 5612 B364 6231 3325`**. (If the file also shows the older
key `2C61 0620 …`, that one is marked expired: fine.) Only if it matches:

```bash
sudo install -m 0644 /tmp/githubcli-archive-keyring.gpg /etc/apt/keyrings/githubcli-archive-keyring.gpg
sudo rm -f /etc/apt/sources.list.d/github-cli.list
sudo tee /etc/apt/sources.list.d/github-cli.sources >/dev/null <<EOF
Types: deb
URIs: https://cli.github.com/packages
Suites: stable
Components: main
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/githubcli-archive-keyring.gpg
EOF
cat /etc/apt/sources.list.d/github-cli.sources
sudo apt update 2>&1 | grep -i 'cli.github.com'
apt policy gh
sudo apt install -y gh
gh --version | head -1
```

Fill in lines 5 and 6 of `packages.md`.

| Choice | Why |
|---|---|
| Key file in `/etc/apt/keyrings/`, named in `Signed-By` | The key can sign **only** this repository. The old `apt-key add` trusted a key for **every** repository and is gone |
| Fingerprint checked, all 40 characters | A download proves nothing by itself; the published fingerprint proves it's GitHub's key. Short IDs (last 8) can be faked |
| A `.sources` file of its own | One file per vendor: easy to review, easy to remove |
| `Architectures:` | Only download the index for your CPU (`amd64` here; `arm64` on Graviton servers) |
| Never `[trusted=yes]` / `Trusted: yes` | It switches the signature check off: anyone between you and the server could hand you packages |

✅ **Checkpoint:** `apt policy gh` first shows Ubuntu's version (or `Unable to locate` if it isn't in your
index), then after the change a `Candidate:` from `https://cli.github.com/packages stable/main`, with
`500 https://cli.github.com/packages stable/main amd64 Packages` under it; `gh version 2.…`.

---

### ⭐ Step 6 — Pin What You Tested, Patch the Rest Automatically

```bash
sudo apt-mark hold gh
apt-mark showhold
apt-config dump APT::Periodic::Update-Package-Lists APT::Periodic::Unattended-Upgrade
dpkg -l unattended-upgrades | tail -1
grep -A4 'Allowed-Origins' /etc/apt/apt.conf.d/50unattended-upgrades | head -6
sudo unattended-upgrade --dry-run --debug 2>&1 | grep -E 'Allowed origins|upgraded' | head -3
ls /var/run/reboot-required 2>/dev/null || echo "no reboot needed"
```

If `apt-config` printed nothing, or `"0"`, turn it on:

```bash
printf 'APT::Periodic::Update-Package-Lists "1";\nAPT::Periodic::Unattended-Upgrade "1";\n' | sudo tee /etc/apt/apt.conf.d/20auto-upgrades
apt-config dump APT::Periodic::Unattended-Upgrade
```

| Setting | What it does |
|---|---|
| `apt-mark hold gh` | `apt upgrade` leaves `gh` alone until you `unhold` it: upgrades happen when **you** decide (after testing) |
| `Update-Package-Lists "1"` | Refresh the index once a day (the `apt-daily` timer) |
| `Unattended-Upgrade "1"` | Install updates from the **allowed origins** once a day (`apt-daily-upgrade` timer) |
| `Allowed-Origins` | By default only `…-security` (and ESM): security fixes, not new features |
| `/var/run/reboot-required` | Some updates (the kernel) only take effect after a reboot; this file tells you |

✅ **Checkpoint:** `gh set on hold.` and `gh` in `showhold`; both settings `"1"`; `ii  unattended-upgrades`;
`Allowed origins are: …noble-security…` (the dry run can take a minute); either `no reboot needed` or the file exists (plan a reboot).

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 7 — Build Your Own Package  ·  *stretch*

A `.deb` is just files plus a `control` file. Package the team's health script, then install it like any other:

```bash
cd ~/codekerdos/labs/0205
mkdir -p orbit-tools_1.0.0_all/DEBIAN orbit-tools_1.0.0_all/usr/bin
cat > orbit-tools_1.0.0_all/DEBIAN/control <<'EOF'
Package: orbit-tools
Version: 1.0.0
Architecture: all
Maintainer: Orbit Bazaar Platform <platform@orbit-bazaar.example>
Depends: jq, curl
Description: Orbit Bazaar helper scripts
 orbit-health prints the server name and how long it has been up.
EOF
printf '#!/usr/bin/env bash\necho "$(hostname): $(uptime -p)"\n' > orbit-tools_1.0.0_all/usr/bin/orbit-health
chmod 755 orbit-tools_1.0.0_all/usr/bin/orbit-health
dpkg-deb --root-owner-group --build orbit-tools_1.0.0_all
sudo apt install -y ./orbit-tools_1.0.0_all.deb
dpkg -L orbit-tools
orbit-health
```

✅ **Checkpoint:** `building package 'orbit-tools'`; `Setting up orbit-tools (1.0.0)`; `dpkg -L` lists
`/usr/bin/orbit-health`; it prints your hostname and uptime. `apt install ./file.deb` (with `./`) installs a local
file **and** fetches its dependencies; `dpkg -i` wouldn't.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "apt update Is Red"  ·  ~10 min

> 🎫 **Incident OB-2052 · from the on-call engineer:** "Ravi rebuilt a server from an old backup of `/etc/apt`.
> Now `apt update` ends in red and `gh` never gets updates. He wants to add `[trusted=yes]` to make it go away."

Create the problem (the backup brought back the wrong key file):

```bash
sudo cp /usr/share/keyrings/ubuntu-archive-keyring.gpg /etc/apt/keyrings/githubcli-archive-keyring.gpg
```

Investigate:

```bash
sudo apt update 2>&1 | grep -iE 'cli.github|NO_PUBKEY|not signed'
grep Signed-By /etc/apt/sources.list.d/github-cli.sources
gpg --show-keys /etc/apt/keyrings/githubcli-archive-keyring.gpg | grep -E '^uid'
```

1. What exactly does APT say is missing?
2. Why is `[trusted=yes]` (or turning signature checks off) the wrong fix?
3. Fix it, and prove `apt update` is clean.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `The following signatures couldn't be verified because the public key is not available: NO_PUBKEY …` (a
   16-character key ID: GitHub's signing key), then `The repository 'https://cli.github.com/packages stable InRelease'
   is not signed`. The index is signed with GitHub's key, but the file named in `Signed-By` holds **Ubuntu's** archive
   keys (`uid … Ubuntu Archive Automatic Signing Key`). Servers that still have only GitHub's **old** key show the same
   kind of error since the September 2026 rotation (`EXPKEYSIG` for the expired key, `NO_PUBKEY` for the new one).
2. `trusted=yes` tells APT to install whatever that address serves, unchecked: a compromised mirror, a hijacked DNS
   name or a man in the middle could hand you a "gh" that runs as root. The signature check is the control; fix the key.
3. Get the current key again, verify the fingerprint again, put it back:

```bash
curl -fsSL -o /tmp/githubcli-archive-keyring.gpg https://cli.github.com/packages/githubcli-archive-keyring.gpg
gpg --show-keys --with-fingerprint /tmp/githubcli-archive-keyring.gpg | grep -A1 '^pub'
sudo install -m 0644 /tmp/githubcli-archive-keyring.gpg /etc/apt/keyrings/githubcli-archive-keyring.gpg
sudo apt update 2>&1 | tee ~/codekerdos/labs/0205/apt-update-after.txt | grep -iE 'cli.github|NO_PUBKEY|not signed'
```

   The fingerprint is `7F38 BBB5 9D06 4DBC B3D8 4D72 5612 B364 6231 3325` again; `apt update` shows
   `Hit:… https://cli.github.com/packages stable InRelease` and no `NO_PUBKEY` or `not signed` line.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0205/incident.md <<'EOF'
Symptom: <what apt update printed>
Cause:   <what was wrong with the key file>
Fix:     <what you did, how you verified it, and why not trusted=yes>
EOF
vim ~/codekerdos/labs/0205/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0205/incident.md <<'EOF'
Symptom: apt update printed NO_PUBKEY with GitHub's key ID and The repository https://cli.github.com/packages stable InRelease is not signed; gh got no updates
Cause:   the keyring named in Signed-By, /etc/apt/keyrings/githubcli-archive-keyring.gpg, held Ubuntu's archive keys from an old backup instead of GitHub's current key, so the index signature could not be verified
Fix:     downloaded GitHub's keyring again, checked the full fingerprint 7F38BBB59D064DBCB3D84D725612B36462313325 against GitHub's published one, installed it in /etc/apt/keyrings; apt update is clean; trusted=yes would switch off the signature check and let anyone serve us packages
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0205/incident.md
```

The command prints `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Servers are built from code (Ansible in Phase 7, or images baked with Packer), so every server gets the same
  repositories, keys and pinned versions, and nobody installs by hand.
- Teams mirror or proxy repositories (Artifactory, Nexus, Aptly, AWS-hosted mirrors) so builds don't depend on the
  internet and every package is scanned before use.
- Security updates install automatically; kernel updates are followed by planned, rolling reboots (or Ubuntu
  Livepatch), watched by monitoring.
- Vendors rotate signing keys (GitHub did in 2026): a keyring is configuration that has to be maintained, with the
  fingerprints written down in the runbook.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0205
cat > ~/codekerdos/labs/0205/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0205 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0205/verify-result.txt for submission. Needs Ubuntu (WSL2 or EC2). Changes nothing.
set -u
LAB=0205; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
filled()   { [ -s "$1" ] && ! grep -q '<[^>]*>' "$1"; }
incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$1")" -eq 3 ]; }
command -v dpkg-query >/dev/null || { echo "❌ Run this lab and verify.sh on Ubuntu (WSL2 or your EC2 instance)."; exit 1; }
KEY=/etc/apt/keyrings/githubcli-archive-keyring.gpg; SRC=/etc/apt/sources.list.d/github-cli.sources
FPR=7F38BBB59D064DBCB3D84D725612B36462313325
st()  { dpkg-query -W -f='${db:Status-Abbrev}' "$1" 2>/dev/null | tr -d ' '; }
ans() { sed -n "$1p" "$DIR/packages.md" | sed 's/^[^:]*:[[:space:]]*//; s/[[:space:]]*$//'; }
c_tools()    { [ "$(st jq)" = ii ] && [ "$(st tree)" = ii ]; }
c_manual()   { apt-mark showmanual | grep -qx jq && apt-mark showmanual | grep -qx tree; }
c_purged()   { S=$(st nginx-common); [ -z "$S" ] || [ "$S" = un ]; } 
c_noetc()    { [ ! -e /etc/nginx/nginx.conf ] && c_purged; }
c_facts()    { filled "$DIR/packages.md" && [ "$(ans 1)" = "$(dpkg-query -W -f='${Version}' jq)" ] && [ "$(ans 2)" = curl ] \
               && [ "$(ans 3)" = rc ] && ans 4 | grep -qx '/etc/nginx/\{0,1\}' && ans 5 | grep -q 'cli.github.com/packages' \
               && [ "$(ans 6 | tr -d ' ' | tr '[:lower:]' '[:upper:]')" = 5612B36462313325 ]; }
c_key()      { gpg --show-keys --with-colons "$KEY" 2>/dev/null | grep -q "^fpr:*$FPR:"; }
c_source()   { grep -q '^URIs: https://cli.github.com/packages' "$SRC" && grep -q "^Signed-By: $KEY" "$SRC" \
               && [ ! -e /etc/apt/sources.list.d/github-cli.list ] \
               && ! grep -rqiE 'trusted=yes|^Trusted:[[:space:]]*yes' /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null; }
c_gh()       { [ "$(st gh)" = ii ] && apt-cache policy gh | sed -n '/\*\*\*/,/^ *[0-9]/p' | grep -q 'cli.github.com/packages'; }
c_hold()     { apt-mark showhold | grep -qx gh; }
c_auto()     { [ "$(st unattended-upgrades)" = ii ] && apt-config dump APT::Periodic::Unattended-Upgrade | grep -q '"1"' \
               && apt-config dump APT::Periodic::Update-Package-Lists | grep -q '"1"'; }
c_fixit()    { F="$DIR/apt-update-after.txt"; grep -q 'cli.github.com' "$F" && ! grep -qiE 'NO_PUBKEY|not signed|^E:' "$F" && c_key; }
c_incident() { incident "$DIR/incident.md" && grep -q 'NO_PUBKEY' "$DIR/incident.md"; }
c_deb()      { [ "$(dpkg-query -W -f='${Version}' orbit-tools 2>/dev/null)" = 1.0.0 ] || [ -s "$DIR/orbit-tools_1.0.0_all.deb" ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
check 5  core    "jq and tree installed (ii)"                       "Step 3: sudo apt install -y jq tree" c_tools
check 5  core    "jq and tree marked manual"                        "Step 3: you installed them by name" c_manual
check 10 core    "nginx purged: no rc state, no /etc/nginx"         "Step 4: sudo apt purge -y nginx-common" c_noetc
check 15 core    "packages.md: six correct answers"                 "Steps 3–5: compare each line with what the commands print" c_facts
check 10 core    "GitHub key in /etc/apt/keyrings (7F38…3325)"      "Step 5 / Fix-it: download, verify the fingerprint, install" c_key
check 10 core    "github-cli.sources with Signed-By, nothing trusted=yes" "Step 5: the .sources file; remove github-cli.list" c_source
check 10 core    "gh installed from cli.github.com"                 "Step 5: sudo apt update && sudo apt install -y gh" c_gh
check 5  core    "gh is on hold"                                    "Step 6: sudo apt-mark hold gh" c_hold
check 10 core    "Unattended security updates on"                   "Step 6: 20auto-upgrades with both settings \"1\"" c_auto
check 10 core    "Fix-it: apt update clean again"                   "Fix-it, question 3: save the output to apt-update-after.txt" c_fixit
check 10 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 10 stretch "orbit-tools 1.0.0 built"                          "Step 7: dpkg-deb --build, then apt install ./…deb" c_deb
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0205/verify.sh.tmp ~/codekerdos/labs/0205/verify.sh && chmod +x ~/codekerdos/labs/0205/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0205/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0205/verify.sh
```

| Check | Points |
|---|---|
| Installed, marked manual, purged cleanly | 20 |
| `packages.md`: six answers that match your system | 15 |
| GitHub's repository: verified key, `.sources` file, `gh` from it, on hold | 35 |
| Automatic security updates | 10 |
| Fix-it: `apt update` clean; `incident.md` | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0205/verify-result.txt`
2. `~/codekerdos/labs/0205/packages.md` and `incident.md`
3. The output of `apt policy gh` (copy it into your submission)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Could not get lock /var/lib/dpkg/lock-frontend … held by process 1234 (unattended-upgr)` | Automatic updates are running right now | Wait a few minutes (`ps -p 1234`); never delete the lock files |
| `dpkg was interrupted, you must manually run 'sudo dpkg --configure -a'` | An earlier install was cut off (closed terminal, lost connection) | `sudo dpkg --configure -a`, then `sudo apt install -f` to finish missing dependencies |
| `E: Unable to locate package …` | Index not refreshed, wrong name, or the repository isn't configured | `sudo apt update`; `apt search --names-only '^name$'` |
| `Target Packages … is configured multiple times` | The same repository in two files (`github-cli.list` and `github-cli.sources`) | `sudo rm -f /etc/apt/sources.list.d/github-cli.list` |
| `Conflicting values set for option Signed-By` | Two files name the same repository with different key paths | Keep only `github-cli.sources` |
| Step 4: nginx fails to start, `Address already in use` | Something else listens on port 80 | Fine for this lab: you remove it anyway |
| `curl: (6) Could not resolve host` | No DNS / no internet in WSL | `ping -c 2 archive.ubuntu.com`; restart WSL (`wsl --shutdown` in PowerShell) |
| `verify.sh: Permission denied`, or it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal, then run `~/codekerdos/labs/0205/verify.sh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`, release the hold (you'll want `gh` updates in Phase 4) and remove the test package.
Keep `jq`, `tree` and `gh`: later labs use them.

```bash
sudo apt-mark unhold gh
sudo apt purge -y orbit-tools 2>/dev/null; true
rm -f /tmp/githubcli-archive-keyring.gpg
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- `apt update` refreshes the index; `apt install` installs; `apt upgrade` upgrades; neither runs without the other's
  information.
- Look first: `apt show`, `apt policy`. Prove after: `dpkg -l`, `dpkg -L`, `dpkg -S`, `/var/log/apt/history.log`.
- `remove` keeps configuration (`rc`); `purge` removes it; `autoremove` cleans up dependencies.
- A vendor repository = a verified key in `/etc/apt/keyrings` + a `.sources` file with `Signed-By`. Never `trusted=yes`.
- `apt-mark hold` pins what you tested; unattended-upgrades installs security fixes daily.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Snap and Flatpak packages, PPAs (`add-apt-repository`)
- APT pinning by priority (`/etc/apt/preferences.d/`) and installing an exact version (`apt install gh=2.x.y`)
- Building proper packages from source (`debhelper`) and hosting your own repository (Aptly, reprepro)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Ubuntu Server: package management](https://documentation.ubuntu.com/server/how-to/software/package-management/) · [Automatic updates](https://documentation.ubuntu.com/server/how-to/software/automatic-updates/)
- `man 5 sources.list` (the deb822 format) · `man 8 apt` · `man 1 dpkg` · `man 8 apt-mark`
- [GitHub CLI on Linux](https://github.com/cli/cli/blob/trunk/docs/install_linux.md) · [GitHub CLI signing key rotation (2026)](https://github.blog/changelog/2026-04-08-new-pgp-signing-key-for-github-cli-linux-packages/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0206 — SSH Done Right: Keys, Agents, Config and a Hardened Server](0206-ssh-done-right.md)
