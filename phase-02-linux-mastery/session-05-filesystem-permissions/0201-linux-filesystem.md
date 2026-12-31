# 0201 — The Linux Filesystem: Lay Out a Server Like Production

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Linux Mastery | 5 · Filesystem & Permissions | ⭐ Core 50 min · 🚀 Stretch 10 min | 🟢 Free | Bash on Ubuntu 24.04 (WSL2 or EC2) or macOS |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Phase 1 showed you **why** DevOps works. Phase 2 gives you the skill every DevOps tool stands on:
**Linux**. Today you learn how Linux organises files, move around it quickly, and use that to lay out
an app on a server **the way production teams do**: every release in its own folder, shared files kept
apart, and a `current` link that makes deploying and rolling back a one-second job.

### Everything is a file, in one tree

Windows has drives (`C:\`, `D:\`). Linux has **one tree** that starts at `/` (the **root**), and every
disk, setting, log and program hangs somewhere in it.

| Folder | What lives there | Like… |
|---|---|---|
| `/` | The root: the top of the tree | The front door of the building |
| `/home/<you>` (`~`) | Your files | Your own flat |
| `/etc` | System settings (text files) | The building's rule book |
| `/var/log` | Logs | The security guard's logbook |
| `/usr/bin`, `/bin` | Programs (`ls`, `bash`, `python3` …) | The toolbox |
| `/tmp` | Temporary files, cleared at reboot | A scratch pad |
| `/opt`, `/srv` | Extra software, data a server serves | Rented storage units |
| `/proc` | Live information about the system and processes (Linux only) | A live dashboard |

![The Linux tree from / with home, etc, var/log, usr/bin, tmp and proc, and this lab's orbit-server layout: releases/1.0.1, releases/1.0.2, shared/config, shared/logs, and the current link pointing at releases/1.0.2](images/0201-filesystem-tree.svg)

### Your scenario

> 🎫 **Ticket OB-2101 · from the platform lead:** "From now on every server gets the same layout:
> each release unpacked in `releases/<version>`, config and logs in `shared/`, and a `current` link to the
> live release. Rolling back must take one command. The build team dropped the files in `incoming/`."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain the main folders of the Linux tree and what lives in each
- Use **absolute** and **relative** paths, `.`, `..` and `~` confidently
- Create, copy, move, rename and delete files and folders, including hidden ones
- Unpack a `.tar.gz` release and lay it out in a production-style folder structure
- Use a **symbolic link** to deploy and roll back in one command
- Find files by name, type and size, and check disk usage

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Phase 1 done | You can paste a Click to view block and edit with `vim` |
| A terminal | Ubuntu 24.04 in WSL2, your EC2 Ubuntu 24.04 instance, or macOS Terminal |

> 🍎 **Mac:** this whole lab works on your Mac. The top of the tree looks different (`/Users` instead
> of `/home`, `/Applications`, `/System`), `/etc` is a link to `/private/etc`, and there is no `/proc`.
> The commands are the same.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0201
cat > ~/codekerdos/labs/0201/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0201 — Start here. Puts the files the build team sent you into ~/codekerdos/labs/0201/incoming.
# Safe to run again: it resets incoming/ but never touches your orbit-server/ folder.
set -euo pipefail
W="$HOME/codekerdos/labs/0201"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
rm -rf incoming && mkdir -p incoming
T=$(mktemp -d)
for v in 1.0.1 1.0.2; do
  mkdir -p "$T/orbit-bazaar-$v"
  cat > "$T/orbit-bazaar-$v/index.html" <<EOF_HTML
<!DOCTYPE html>
<html><head><meta charset="utf-8"><title>Orbit Bazaar</title></head>
<body><h1>🛒 Orbit Bazaar</h1><p>version $v</p></body></html>
EOF_HTML
  echo "$v" > "$T/orbit-bazaar-$v/VERSION"
  tar -czf "incoming/orbit-bazaar-$v.tar.gz" -C "$T" "orbit-bazaar-$v"
done
rm -rf "$T"
cat > incoming/orbit.conf <<'EOF_CONF'
# Orbit Bazaar settings shared by every release
port=8201
log_dir=shared/logs
currency=INR
EOF_CONF
printf '2026-12-20 10:00:01 INFO started\n2026-12-20 10:05:12 WARN slow payment gateway\n' > incoming/checkout.log
printf 'temporary notes, delete me\n' > incoming/notes.tmp
printf 'old build output\n' > incoming/build-cache.tmp
mkdir -p incoming/.cache && printf 'hidden cache\n' > incoming/.cache/data
ok "incoming/: two release archives, a config file, a log, temporary files and a hidden folder"
echo "READY — your files are in $W/incoming"
START_SH
mv ~/codekerdos/labs/0201/start-lab.sh.tmp ~/codekerdos/labs/0201/start-lab.sh && chmod +x ~/codekerdos/labs/0201/start-lab.sh && ~/codekerdos/labs/0201/start-lab.sh
```

</details>

```bash
cd ~/codekerdos/labs/0201
ls incoming
ls -a incoming
```

✅ **Checkpoint:** `ls` shows six files; `ls -a` also shows `.`, `..` and `.cache`. Names starting with
`.` are **hidden**: `ls` skips them, `ls -a` shows **a**ll.

---

### ⭐ Step 1 — Tour the Tree

```bash
ls /
ls /etc | head
cat /etc/hostname
ls /var/log | head
echo "$HOME"
which bash python3
ls /proc | head -5
```

**🔍 What you see:** the top-level folders from the table above; `/etc` is full of text-file settings
(your machine's name is in `/etc/hostname`); `/var/log` holds logs; `$HOME` is your home folder;
`which` tells you where a program lives; `/proc` has a numbered folder for each running process.

> 🍎 **Mac:** `/etc/hostname` doesn't exist (use `hostname`), and `ls /proc` fails: macOS has no `/proc`.

✅ **Checkpoint:** `which bash` prints `/usr/bin/bash` (Mac: `/bin/bash`), and you can name what
`/etc`, `/var/log` and `/home` are for.

---

### ⭐ Step 2 — Paths: Absolute, Relative, `.`, `..` and `~`

```bash
cd ~/codekerdos/labs/0201/incoming
pwd
cd ..
pwd
cd ./incoming
cd /tmp
pwd
cd -
cd ~
pwd
```

**🔍 Path rules**

| Path | Meaning | Example |
|---|---|---|
| Starts with `/` | **Absolute**: from the root, works from anywhere | `/home/priya/codekerdos/labs/0201` |
| Doesn't start with `/` | **Relative**: from where you are now | `incoming/orbit.conf` |
| `.` | This folder | `./release-sim.sh` |
| `..` | The folder above | `cd ..` |
| `~` | Your home folder | `cd ~` |
| `cd -` | Back to the previous folder | Handy when jumping between two places |

✅ **Checkpoint:** after `cd -` you're back in `…/0201/incoming`; after `cd ~`, `pwd` prints your home
folder.

---

### ⭐ Step 3 — Build the Server Layout

```bash
cd ~/codekerdos/labs/0201
mkdir -p orbit-server/{releases,shared/config,shared/logs}
find orbit-server -type d | sort
```

**🔍 What `{…}` did:** **brace expansion**. The shell turned `orbit-server/{releases,shared/config,
shared/logs}` into three paths before `mkdir` ran, so one command made all of them. `-p` created
`orbit-server` and `shared` on the way.

✅ **Checkpoint:** `find` lists `orbit-server`, `orbit-server/releases`, `orbit-server/shared`,
`orbit-server/shared/config` and `orbit-server/shared/logs`.

---

### ⭐ Step 4 — Unpack the Releases

```bash
cd ~/codekerdos/labs/0201
tar -tzf incoming/orbit-bazaar-1.0.1.tar.gz
tar -xzf incoming/orbit-bazaar-1.0.1.tar.gz -C orbit-server/releases
tar -xzf incoming/orbit-bazaar-1.0.2.tar.gz -C orbit-server/releases
ls orbit-server/releases
```

The folders are called `orbit-bazaar-1.0.1` and `orbit-bazaar-1.0.2`; the layout wants just the
version. **Rename** them with `mv`:

```bash
mv orbit-server/releases/orbit-bazaar-1.0.1 orbit-server/releases/1.0.1
mv orbit-server/releases/orbit-bazaar-1.0.2 orbit-server/releases/1.0.2
ls orbit-server/releases
cat orbit-server/releases/1.0.2/VERSION
```

**🔍 `tar` flags**

| Flag | Meaning |
|---|---|
| `-t` | **List** what's inside, without unpacking |
| `-x` | E**x**tract (unpack) |
| `-z` | The archive is gzip-compressed (`.gz`) |
| `-f <file>` | The archive **f**ile to use |
| `-C <folder>` | Unpack into this folder |

> 💡 `mv` both **moves** and **renames**: Linux has no separate rename command. `mv a b` renames `a`
> to `b`; `mv a folder/` moves `a` into the folder.

✅ **Checkpoint:** `ls orbit-server/releases` shows `1.0.1  1.0.2`, and `VERSION` prints `1.0.2`.

---

### ⭐ Step 5 — Shared Files: Copy the Config, Move the Log

```bash
cd ~/codekerdos/labs/0201
cp incoming/orbit.conf orbit-server/shared/config/
mv incoming/checkout.log orbit-server/shared/logs/
ls incoming orbit-server/shared/*
```

**🔍 `cp` vs `mv`:** `cp` leaves the original where it was (you keep the delivered config as a
reference); `mv` takes it away (there must be only **one** live log). Config and logs live in
`shared/` because they must survive every new release.

✅ **Checkpoint:** `incoming` still has `orbit.conf` but no `checkout.log`; `shared/config` has
`orbit.conf`; `shared/logs` has `checkout.log`.

---

### ⭐ Step 6 — Deploy With a Symbolic Link

```bash
cd ~/codekerdos/labs/0201/orbit-server
ln -s releases/1.0.2 current
ls -l
cat current/VERSION
readlink current
```

**🔍 What a symbolic link is:** a tiny file that **points to** another path, like a shortcut. Programs
open `current/index.html` and land in `releases/1.0.2/index.html`. In `ls -l` it shows as
`current -> releases/1.0.2`, and its line starts with `l`.

**Rollback in one command**, then forward again:

```bash
ln -sfn releases/1.0.1 current && cat current/VERSION
ln -sfn releases/1.0.2 current && cat current/VERSION
```

| Flag | Meaning |
|---|---|
| `-s` | Make a **s**ymbolic link |
| `-f` | **F**orce: replace the link if it already exists |
| `-n` | Treat an existing link as a file, not as the folder it points to (so it's replaced, not entered) |

> 🧠 **Why production uses this:** switching a link is instant and **atomic** (there's no moment where
> half the files are old and half new), and the old release stays on disk, so rollback is one command.
> Many deployment tools work exactly like this.

✅ **Checkpoint:** `ls -l` shows `current -> releases/1.0.2`; the rollback prints `1.0.1`, then `1.0.2`.

---

### ⭐ Step 7 — Find Things, Check Space, Clean Up

```bash
cd ~/codekerdos/labs/0201
find incoming -name '*.tmp'
find . -type f -name '*.conf'
find orbit-server -type l
du -sh incoming orbit-server
df -h ~
```

Now delete the temporary files and the hidden cache, carefully:

```bash
rm incoming/*.tmp
rm -r incoming/.cache
ls -a incoming
```

Save an inventory of the server layout for the platform lead:

```bash
find orbit-server | sort > inventory.txt
cat inventory.txt
```

**🔍 Commands**

| Command | What it does |
|---|---|
| `find <where> -name '<pattern>'` | Find by name; `*` matches anything. Quote the pattern |
| `find <where> -type f` / `-type d` / `-type l` | Only files / folders / links |
| `du -sh <folder>` | **D**isk **u**sage of a folder, as a **s**ummary in **h**uman units |
| `df -h <path>` | Free space on the **d**isk that holds this path |
| `rm <file>` | Delete a file. There's no recycle bin |
| `rm -r <folder>` | Delete a folder and everything in it (**r**ecursive) |

> ⚠️ `rm` can't be undone. Before deleting with a wildcard, run the same pattern with `ls` first:
> `ls incoming/*.tmp`, check the list, **then** `rm incoming/*.tmp`.

✅ **Checkpoint:** no `*.tmp` and no `.cache` left in `incoming`; `inventory.txt` lists the releases,
`shared/` files and `current`.

---

### 🚀 Step 8 — Rollback Drill  ·  *stretch*

> 🎫 **Ticket OB-2102 · from the on-call lead:** "Prove we can roll back and forward in under 10
> seconds, and keep a record."

```bash
cd ~/codekerdos/labs/0201/orbit-server
time ( ln -sfn releases/1.0.1 current && readlink current >> ../rollback.log )
time ( ln -sfn releases/1.0.2 current && readlink current >> ../rollback.log )
cat ../rollback.log
```

**🔍 What `time` shows:** how long the command took (`real` is the wall-clock time). `>>` **appends** to
a file; `>` would overwrite it.

✅ **Checkpoint:** `real` is a tiny fraction of a second; `rollback.log` has `releases/1.0.1`, then
`releases/1.0.2`.

---

## 🧪 Fix-it: "The Site Points Nowhere"  ·  ~10 min

> 🎫 **Incident OB-2103:** "A teammate freed disk space by deleting 'old stuff' in `releases/`. Now the
> site shows nothing."

Create the problem:

```bash
cd ~/codekerdos/labs/0201/orbit-server
rm -rf releases/1.0.2
cat current/VERSION
```

1. Run `ls -l` and `readlink current`. What does `current` point to? Does that exist?
2. Test it: `[ -e current ] && echo "link OK" || echo "link BROKEN"`.
3. Bring 1.0.2 back **without** a rebuild. Where is the original artifact?
4. Prove the site works again.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–4, with the commands</summary>

1. `cat current/VERSION` fails with `No such file or directory`. `ls -l` shows
   `current -> releases/1.0.2`, and `readlink current` prints `releases/1.0.2`, which no longer exists:
   a **broken** (dangling) link.
2. It prints `link BROKEN`: `[ -e current ]` checks the link's **target**, not the link itself.
3. The artifact is still in `incoming/`. Unpack it again:
   ```bash
   cd ~/codekerdos/labs/0201/orbit-server
   tar -xzf ../incoming/orbit-bazaar-1.0.2.tar.gz -C releases
   mv releases/orbit-bazaar-1.0.2 releases/1.0.2
   ```
4. ```bash
   [ -e current ] && echo "link OK" || echo "link BROKEN"
   cat current/VERSION
   ```
   It prints `link OK`, then `1.0.2`. Lesson: never delete the release `current` points to, and keep
   artifacts so you can restore without rebuilding.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0201/incident.md <<'EOF'
Symptom: <what you saw>
Cause:   <what the deletion did to the current link>
Fix:     <the commands you ran, and how you proved it>
EOF
vim ~/codekerdos/labs/0201/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0201/incident.md <<'EOF'
Symptom: cat current/VERSION failed with "No such file or directory" and the site showed nothing; [ -e current ] printed link BROKEN
Cause:   rm -rf releases/1.0.2 deleted the release that the current symlink points to, so current became a broken (dangling) link to releases/1.0.2
Fix:     tar -xzf ../incoming/orbit-bazaar-1.0.2.tar.gz -C releases && mv releases/orbit-bazaar-1.0.2 releases/1.0.2; now [ -e current ] prints link OK and cat current/VERSION prints 1.0.2
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0201/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Apps live under `/opt/<app>` or `/srv/<app>` with this exact pattern: `releases/<version>`, `shared/`
  and a `current` link. A deploy unpacks the new release, then switches the link; a rollback switches it
  back.
- A cleanup job keeps the last few releases and **never** deletes the one `current` points to (that's
  the Phase 2 assignment).
- Logs go to `/var/log/<app>` or to the system journal; config to `/etc/<app>`. Nothing important is
  kept in `/tmp`.
- Disk full is one of the most common causes of outages: `df -h` and `du -sh` are first-minute commands
  in every incident.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0201
cat > ~/codekerdos/labs/0201/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0201 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0201/verify-result.txt for submission.
# Works on Ubuntu (WSL2 or EC2) and on macOS.
set -u
LAB=0201; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
O="$DIR/orbit-server"
c_layout()    { [ -d "$O/releases" ] && [ -d "$O/shared/config" ] && [ -d "$O/shared/logs" ]; }
c_releases()  { [ "$(cat "$O/releases/1.0.1/VERSION")" = 1.0.1 ] && [ -f "$O/releases/1.0.1/index.html" ] && [ -f "$O/releases/1.0.2/index.html" ] && [ ! -e "$O/releases/orbit-bazaar-1.0.1" ]; }
c_shared()    { [ -f "$O/shared/config/orbit.conf" ] && [ -f "$DIR/incoming/orbit.conf" ] && [ -f "$O/shared/logs/checkout.log" ] && [ ! -e "$DIR/incoming/checkout.log" ]; }
c_current()   { [ -L "$O/current" ] && [ "$(readlink "$O/current")" = releases/1.0.2 ] && [ "$(cat "$O/current/VERSION")" = 1.0.2 ]; }
c_clean()     { [ -z "$(find "$DIR/incoming" -name '*.tmp')" ] && [ ! -e "$DIR/incoming/.cache" ]; }
c_inventory() { grep -q 'releases/1.0.2' "$DIR/inventory.txt" && grep -q 'shared/config/orbit.conf' "$DIR/inventory.txt" && grep -q 'orbit-server/current' "$DIR/inventory.txt"; }
c_incident()  { incident "$DIR/incident.md"; }
c_rollback()  { grep -q 'releases/1.0.1' "$DIR/rollback.log" && [ "$(tail -1 "$DIR/rollback.log")" = releases/1.0.2 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "orbit-server/ has releases/ and shared/{config,logs}" "Step 3: mkdir -p orbit-server/{releases,shared/config,shared/logs}" c_layout
check 15 core    "releases/1.0.1 and releases/1.0.2 unpacked and renamed" "Step 4: tar -xzf … -C orbit-server/releases, then mv" c_releases
check 15 core    "Config copied to shared/, log moved to shared/"    "Step 5: cp the config, mv the log" c_shared
check 20 core    "current -> releases/1.0.2, and it works"           "Step 6 and Fix-it: ln -sfn releases/1.0.2 current" c_current
check 10 core    "No *.tmp files or .cache left in incoming/"        "Step 7: rm incoming/*.tmp; rm -r incoming/.cache" c_clean
check 10 core    "inventory.txt lists the layout"                   "Step 7: find orbit-server | sort > inventory.txt" c_inventory
check 20 core    "incident.md has Symptom, Cause and Fix"            "Fix-it: fill in all three lines" c_incident
check 10 stretch "rollback.log shows a rollback and a roll-forward"  "Step 8" c_rollback
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0201/verify.sh.tmp ~/codekerdos/labs/0201/verify.sh && chmod +x ~/codekerdos/labs/0201/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0201/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0201/verify.sh
```

| Check | Points |
|---|---|
| Server layout and both releases unpacked and renamed | 25 |
| Config copied, log moved | 15 |
| `current` points to a working `releases/1.0.2` | 20 |
| Temporary and hidden junk removed; `inventory.txt` saved | 20 |
| `incident.md` complete | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0201/verify-result.txt`
2. `inventory.txt` and `incident.md` from `~/codekerdos/labs/0201`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor instead of pasted into the terminal | Paste the whole block into the terminal, then run `~/codekerdos/labs/0201/verify.sh` |
| `mkdir` made a folder literally called `{releases,shared…}` | A space inside the braces, or you're in a shell without brace expansion | No spaces inside `{…}`; run it in `bash` (type `bash` first if your prompt ends with `%` on a Mac; zsh also supports it) |
| `tar: incoming/…: Cannot open: No such file or directory` | Wrong folder | `cd ~/codekerdos/labs/0201` first |
| `mv: cannot move … Directory not empty` | You ran the rename twice | `ls orbit-server/releases`; it's probably already done |
| `ln: failed to create symbolic link 'current': File exists` | `current` already exists | Use `ln -sfn …` to replace it |
| `current` turned into a folder **inside** `releases/1.0.2` | You used `ln -sf` without `-n` on an existing link | `rm releases/1.0.2/1.0.1` (the stray link), then `ln -sfn releases/1.0.2 current` |
| 🍎 `ls /proc: No such file or directory` | macOS has no `/proc` | Expected; skip that line |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Nothing to clean up; keep `orbit-server/`, the Phase 2 assignment uses the same layout.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Linux has **one tree** from `/`. Know `/etc` (settings), `/var/log` (logs), `/home` (users), `/usr/bin`
  (programs), `/tmp` (temporary), `/proc` (live system info).
- **Absolute** paths start with `/`; **relative** paths start from where you are. `.` here, `..` up,
  `~` home, `cd -` back.
- `mkdir -p`, `cp`, `mv` (move **and** rename), `rm`, `rm -r`. `rm` has no undo: `ls` the pattern first.
- `tar -tzf` lists, `tar -xzf … -C` unpacks a `.tar.gz`.
- A **symbolic link** (`ln -sfn target link`) makes deploy and rollback one instant command. A link to
  a deleted target is **broken**.
- `find` by name/type, `du -sh` for folder size, `df -h` for free disk space.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Hard links vs symbolic links, inodes
- Mounting disks (`mount`, `/etc/fstab`) and partitions: AWS EBS volumes in Phase 3
- `less` for long files (try it: `less /etc/services`, **q** quits)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Filesystem Hierarchy Standard](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)
- [GNU coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html) (`ls`, `cp`, `mv`, `rm`, `ln`, `du`, `df`)
- [GNU tar manual](https://www.gnu.org/software/tar/manual/tar.html) · [GNU findutils](https://www.gnu.org/software/findutils/manual/html_mono/find.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0202 — Users, Groups and Permissions](0202-users-groups-permissions.md)
