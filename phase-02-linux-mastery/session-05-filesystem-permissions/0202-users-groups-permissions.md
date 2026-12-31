# 0202 — Users, Groups and Permissions: Pass the Security Audit

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Linux Mastery | 5 · Filesystem & Permissions | ⭐ Core 65 min · 🚀 Stretch 10 min | 🟢 Free | Bash and `sudo` on Ubuntu 24.04 (WSL2 or EC2) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Linux is a **multi-user** system: many people and programs share one machine, and **permissions**
decide who may read, change or run each file. Get them wrong and passwords leak, or anyone can replace
your deploy script. Get them right and each person and program has **exactly** the access they need,
and nothing more. That's the **principle of least privilege**, and it's the first thing a security
audit checks.

### Reading a permission string

```text
-rwxr-x---  1  ob-deploy  orbit  1024  Dec 20 10:00  deploy.sh
│└┬┘└┬┘└┬┘     └───┬───┘  └─┬─┘
│ │  │  │          owner    group
│ │  │  └── others (everyone else): ---  nothing
│ │  └───── group (members of orbit): r-x  read, run
│ └──────── user (the owner):          rwx  read, write, run
└────────── type: - file · d folder · l link
```

| Letter | On a file | On a folder | Number |
|---|---|---|---|
| `r` | Read the contents | List the names inside | 4 |
| `w` | Change the contents | Create, delete, rename files inside | 2 |
| `x` | Run it as a program | Enter it (`cd`) and reach files inside | 1 |

Add the numbers per group of three: `rwx` = 7, `r-x` = 5, `rw-` = 6, `r--` = 4, `---` = 0. So
`rwxr-x---` is **750**.

![A permission string split into type, user, group and others, with r=4, w=2, x=1; the orbit group with ob-deploy and ob-dev as members and ob-guest outside; the shared folder /srv/orbit owned by ob-deploy:orbit with mode 2775](images/0202-permissions.svg)

### Your scenario

> 🎫 **Ticket OB-2201 · from security:** "The audit failed. The database password file is readable by
> everyone, a web page is writable by everyone, the deploy script can't even run, and the whole team
> works as root on the server. Fix the files, then set up an `orbit` group, a deployment user
> `ob-deploy`, a developer `ob-dev`, and a shared folder `/srv/orbit` that only the team can write to."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Read any `ls -l` permission string and convert it to numbers (and back)
- Change permissions with `chmod` (symbolic and numeric) and ownership with `chown`
- Explain what `r`, `w`, `x` mean on a **folder**
- Explain `umask` and the default permissions of new files
- Create users and groups, and check them with `id`, `getent`, `/etc/passwd` and `/etc/group`
- Build a shared team folder with the **setgid** bit, and test access as other users with `sudo -u`
- Apply least privilege and explain why `chmod 777` is never the fix

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0201](0201-linux-filesystem.md) done | You can move around the tree and read `ls -l` output |
| **Linux** with `sudo` | WSL2 Ubuntu (your password) or EC2 Ubuntu (no password needed): `sudo whoami` prints `root` |

> 🍎 **Mac users: do this whole lab on your EC2 instance** (`ssh` to it first). macOS manages users with
> different tools, and you shouldn't create test users on your own laptop. Permissions (`chmod`, `ls -l`,
> `umask`) work the same on a Mac, so Part A is fine to repeat there for practice.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0202
cat > ~/codekerdos/labs/0202/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0202 — Start here. Creates the app files exactly as the security audit found them (badly).
# Safe to run again: it resets app/ to the "before" state. It never touches users or /srv.
set -euo pipefail
[ "$(uname -s)" = Linux ] || { echo "✖ This lab needs Linux (WSL2 Ubuntu or your EC2 instance). On a Mac, ssh to EC2 and run it there."; exit 1; }
W="$HOME/codekerdos/labs/0202"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
rm -rf app vault private.txt && mkdir -p app/logs
cat > app/deploy.sh <<'EOF_SH'
#!/usr/bin/env bash
echo "Deploying Orbit Bazaar…"
EOF_SH
cat > app/secrets.conf <<'EOF_CONF'
# Orbit Bazaar database settings — FAKE values for this lab
DB_HOST=db.orbit.internal
DB_USER=orbit_app
DB_PASSWORD=FAKE-change-me-0202
EOF_CONF
printf '<!DOCTYPE html><html><head><meta charset="utf-8"><title>Orbit Bazaar</title></head><body><h1>Orbit Bazaar</h1></body></html>\n' > app/index.html
printf 'started\n' > app/logs/app.log
chmod 666 app/deploy.sh; chmod 644 app/secrets.conf; chmod 777 app/index.html; chmod 777 app/logs
ok "app/ created with the audit's findings: deploy.sh 666, secrets.conf 644, index.html 777, logs/ 777"
echo "READY — your files are in $W/app"
START_SH
mv ~/codekerdos/labs/0202/start-lab.sh.tmp ~/codekerdos/labs/0202/start-lab.sh && chmod +x ~/codekerdos/labs/0202/start-lab.sh && ~/codekerdos/labs/0202/start-lab.sh
```

</details>

```bash
cd ~/codekerdos/labs/0202/app
ls -l
```

✅ **Checkpoint:** `READY`, and `ls -l` shows the audit's findings:

```text
-rw-rw-rw- … deploy.sh
-rwxrwxrwx … index.html
drwxrwxrwx … logs
-rw-r--r-- … secrets.conf
```

---

## Part A — Fix the Files (Your Own User)

### ⭐ Step 1 — Read What's Wrong

```bash
./deploy.sh
cat secrets.conf
```

For each file, say **who** can do **what** today, using the table in the Overview:

| File | Today | Problem |
|---|---|---|
| `deploy.sh` | `rw-rw-rw-` (666) | Nobody can **run** it, and **everyone** can change it |
| `secrets.conf` | `rw-r--r--` (644) | **Everyone** on the machine can read the database password |
| `index.html` | `rwxrwxrwx` (777) | Everyone can change the web page; a page doesn't need `x` |
| `logs/` | `rwxrwxrwx` (777) | Anyone can delete or fake log files |

✅ **Checkpoint:** `./deploy.sh` fails with `Permission denied`, and you can explain each row.

---

### ⭐ Step 2 — `chmod` the Symbolic Way

```bash
chmod u+x deploy.sh
chmod go-w deploy.sh
ls -l deploy.sh
./deploy.sh
```

**🔍 Symbolic `chmod`:** **who** (`u` user/owner, `g` group, `o` others, `a` all), **how** (`+` add, `-`
remove, `=` set exactly), **what** (`r`, `w`, `x`). `u+x` = "give the owner run permission"; `go-w` =
"take write away from group and others".

✅ **Checkpoint:** `deploy.sh` is now `-rwxr--r--` and prints `Deploying Orbit Bazaar…`.

---

### ⭐ Step 3 — `chmod` the Numeric Way

```bash
chmod 755 deploy.sh
chmod 644 index.html
chmod 600 secrets.conf
chmod 750 logs
ls -l
```

| Mode | Means | Use it for |
|---|---|---|
| `755` | Owner everything; others read and run | Scripts and programs |
| `644` | Owner reads and writes; others read | Normal files: pages, docs |
| `600` | Owner reads and writes; nobody else anything | Secrets, keys, passwords |
| `750` | Owner everything; group reads and enters; others nothing | Team folders |
| `777` | Everyone can do everything | **Never.** If it "fixes" a problem, the real fix is an owner or group change |

✅ **Checkpoint:** `-rwxr-xr-x deploy.sh`, `-rw-r--r-- index.html`, `drwxr-x--- logs`, `-rw------- secrets.conf`.

---

### ⭐ Step 4 — What `r` and `x` Mean on a Folder

```bash
cd ~/codekerdos/labs/0202
mkdir vault && echo "launch codes" > vault/codes.txt
chmod 600 vault
ls vault
cat vault/codes.txt
chmod 700 vault
cat vault/codes.txt
```

**🔍 What happened:** with `rw-` (600) you can see the **names** in the folder (`r`; `ls` may print
them with errors), but you can't **enter** it or open anything inside: that needs `x`. Folders almost
always need `x` together with `r`: `700`, `750`, `755`.

✅ **Checkpoint:** with 600, `cat vault/codes.txt` says `Permission denied`; with 700 it prints `launch
codes`.

---

### ⭐ Step 5 — Default Permissions: `umask`

```bash
umask
touch normal.txt
ls -l normal.txt
( umask 077 && touch private.txt )
ls -l private.txt
```

**🔍 What `umask` is:** a mask of permissions **taken away** from every new file. Ubuntu uses
`0002`: it removes `w` from **others**, so new files are `664` (`rw-rw-r--`) and folders `775`. That's
safe on Ubuntu because every user has a **private group** of their own name. macOS and many servers
use `0022` (new files `644`, folders `755`). With `077`, group and others get nothing: `600`. The `( … )`
runs the commands in a **subshell**, so your terminal's umask doesn't change.

✅ **Checkpoint:** `umask` prints `0002` (or `0022`); `normal.txt` is `-rw-rw-r--` (or `-rw-r--r--`);
`private.txt` is always `-rw-------`.

---

## Part B — Users, Groups and a Shared Folder (`sudo`)

### ⭐ Step 6 — Who Are You?

```bash
id
grep "^$(whoami):" /etc/passwd
tail -3 /etc/group
sudo whoami
```

**🔍 What you see**

| File / command | Holds |
|---|---|
| `id` | Your user id (**uid**), your main group (**gid**) and every group you're in |
| `/etc/passwd` | One line per user: `name:x:uid:gid:description:home:shell` (passwords are **not** here) |
| `/etc/group` | One line per group: `name:x:gid:members` |
| `sudo <cmd>` | Run one command as **root**, the all-powerful admin user, if you're allowed (you're in the `sudo` group) |

✅ **Checkpoint:** `id` shows `sudo` in your groups (WSL) or `ubuntu … sudo` (EC2); `sudo whoami` prints
`root`.

---

### ⭐ Step 7 — Create the Team

```bash
sudo groupadd orbit
sudo useradd -m -s /bin/bash -G orbit ob-deploy
sudo useradd -m -s /bin/bash -G orbit ob-dev
sudo useradd -m -s /bin/bash ob-guest
id ob-deploy; id ob-dev; id ob-guest
getent group orbit
```

| Flag | Meaning |
|---|---|
| `-m` | Create the user's home folder (`/home/ob-dev`) |
| `-s /bin/bash` | Their login shell |
| `-G orbit` | Add them to the `orbit` group as well as their own |

> 💡 These users have **no password**, so nobody can log in as them; you'll act as them with `sudo -u
> <user> <command>`. On real servers, people log in with SSH keys (lab 0206), never shared passwords.

✅ **Checkpoint:** `id ob-dev` lists `orbit` in its groups; `id ob-guest` doesn't; `getent group orbit`
prints `orbit:x:<gid>:ob-deploy,ob-dev`.

---

### ⭐ Step 8 — The Shared Folder `/srv/orbit`

```bash
sudo mkdir -p /srv/orbit/releases
sudo chown -R ob-deploy:orbit /srv/orbit
sudo chmod 2775 /srv/orbit /srv/orbit/releases
ls -ld /srv/orbit /srv/orbit/releases
```

Test it as each user:

```bash
sudo -u ob-dev   touch /srv/orbit/releases/dev-note.txt && echo "ob-dev: can write ✅"
sudo -u ob-guest touch /srv/orbit/releases/guest.txt    || echo "ob-guest: blocked ✅"
ls -l /srv/orbit/releases
```

**🔍 What happened**

| Part | Meaning |
|---|---|
| `chown ob-deploy:orbit` | **Ch**ange **own**er to `ob-deploy` and group to `orbit`; `-R` for everything inside |
| `2775` | `775` (owner and group full, others read and enter) plus `2` = the **setgid** bit |
| **setgid** on a folder | New files inside get the folder's **group** (`orbit`), not the creator's own group, so the whole team can keep working on them. `ls -ld` shows it as `s`: `drwxrwsr-x` |

✅ **Checkpoint:** `drwxrwsr-x … ob-deploy orbit`; `ob-dev: can write ✅`; `ob-guest` gets `Permission
denied` and `ob-guest: blocked ✅`; `dev-note.txt` belongs to `ob-dev orbit`.

---

### ⭐ Step 9 — The Secret on the Server

```bash
sudo install -m 600 -o ob-deploy -g orbit ~/codekerdos/labs/0202/app/secrets.conf /srv/orbit/secrets.conf
ls -l /srv/orbit/secrets.conf
sudo -u ob-deploy cat /srv/orbit/secrets.conf | head -2
sudo -u ob-dev cat /srv/orbit/secrets.conf
```

**🔍 What `install` did:** copied the file **and** set its mode, owner and group in one step, so there's
no moment where the secret sits on the server with the wrong permissions. Only `ob-deploy` (the app's
user) can read it; developers can't.

✅ **Checkpoint:** `-rw------- … ob-deploy orbit … secrets.conf`; `ob-deploy` sees the first lines;
`ob-dev` gets `Permission denied`.

---

### ⭐ Step 10 — `sudo` for Exactly One Job, and Accounts That End

`ob-deploy` must restart the `cron` service after a release, nothing more. Giving it the `sudo` group would make it
root for everything. A **sudoers drop-in** allows one exact command:

```bash
cd ~/codekerdos/labs/0202
printf '%s\n' '# Lab 0202: ob-deploy may restart cron as root, and nothing else' 'ob-deploy ALL=(root) NOPASSWD: /usr/bin/systemctl restart cron' > ob-deploy.sudoers
sudo visudo -cf ob-deploy.sudoers
sudo install -m 0440 -o root -g root ob-deploy.sudoers /etc/sudoers.d/ob-deploy
sudo -l -U ob-deploy | tee sudo-rules.txt
sudo -u ob-deploy sudo -n /usr/bin/systemctl restart cron && echo "restart cron: allowed ✅"
sudo -u ob-deploy sudo -n /usr/bin/systemctl stop cron || echo "stop cron: blocked ✅"
sudo -u ob-deploy sudo -n cat /etc/shadow || echo "read /etc/shadow: blocked ✅"
```

| Part | Why |
|---|---|
| `visudo -c` **before** installing | A syntax error in a sudoers file can break `sudo` for everyone, including you. Check first, then copy |
| `/etc/sudoers.d/`, mode `0440`, owned by root | Drop-ins are read by `/etc/sudoers`; `sudo` ignores files others could change |
| `ALL=(root) NOPASSWD: <full command>` | On any host, as root, without a password, **only** this exact command line |
| `sudo -n` | Never prompt: fail at once if not allowed (what scripts and CI should use) |

People leave and contractors have end dates. Lock accounts down instead of hoping someone remembers:

```bash
sudo chage -E 2027-03-31 ob-dev
sudo usermod -s /usr/sbin/nologin ob-guest
sudo chage -l ob-dev | tee accounts.txt
getent passwd ob-guest | tee -a accounts.txt
sudo -u ob-guest -i
sudo passwd -S ob-dev
```

| Command | Effect |
|---|---|
| `chage -E 2027-03-31` | The account stops working after that date, whatever else happens |
| `usermod -s /usr/sbin/nologin` | No interactive shell: logins print `This account is currently not available.` (it can still own files and run services) |
| `passwd -S` | `L` = locked (no usable password); `P` = has a password. `usermod -L` locks one, `usermod -U` unlocks |

✅ **Checkpoint:** `visudo` prints `ob-deploy.sudoers: parsed OK`; `sudo -l -U ob-deploy` ends with
`(root) NOPASSWD: /usr/bin/systemctl restart cron`; restart is allowed (on WSL without systemd you'll see `System has not
been booted with systemd`: sudo allowed it, systemctl couldn't do it), while `stop` and `cat /etc/shadow` print `sudo: a
password is required` and `blocked ✅`; `Account expires : Mar 31, 2027`; `ob-guest`'s line ends in `/usr/sbin/nologin`
and `sudo -u ob-guest -i` says `This account is currently not available.`; `ob-dev L …`.

---

### 🚀 Step 11 — Audit Like the Security Team  ·  *stretch*

> 🎫 **Ticket OB-2202 · from security:** "Prove there are no world-writable files left in the app."

```bash
cd ~/codekerdos/labs/0202
chmod o+w app/index.html                       # someone "quickly fixes" something again
find app vault -perm -o+w                      # files that others can write
find app vault -perm -o+w | tee audit.txt
chmod o-w app/index.html
find app vault -perm -o+w | wc -l
echo "Re-checked after fix: 0 world-writable files" >> audit.txt
```

**🔍 `find -perm -o+w`:** finds everything where **others** have write permission. Security teams run
checks like this on every server, on a schedule.

✅ **Checkpoint:** `audit.txt` lists `app/index.html`, then the re-check line; the count is `0`.

---

## 🧪 Fix-it: "Deploy Can't Write the New Release"  ·  ~10 min

> 🎫 **Incident OB-2203:** "An admin prepared the folder for release 1.0.3 with `sudo`. Now the deploy
> user can't put any files in it. Someone on the team suggests `chmod 777`."

Create the problem:

```bash
sudo mkdir /srv/orbit/releases/1.0.3
sudo -u ob-deploy touch /srv/orbit/releases/1.0.3/index.html
```

1. Look at the new folder: `ls -ld /srv/orbit/releases/1.0.3`. Who owns it? Which group?
2. Why can't `ob-deploy` write there, although it owns `/srv/orbit`?
3. Why is `chmod 777` the wrong fix?
4. Fix it with least privilege, then prove `ob-deploy` can write and `ob-guest` still can't.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–4, with the commands</summary>

1. `ls -ld` shows `drwxr-sr-x … root orbit … 1.0.3`: owner **root**, group **orbit** (from the setgid bit
   on `releases`), and the group has no `w`. `touch` failed with `Permission denied`.
2. `sudo mkdir` ran as **root**, so root owns the new folder. Owning the parent folder `/srv/orbit` gives
   no rights inside a child folder; `ob-deploy` is only in the group, and the group can't write.
3. `777` lets **every** user write there, including `ob-guest` and any hacked program, so anyone could
   change the release.
4. Fix it with least privilege, **then prove it**: run **every** line below. The third line creates the
   `index.html` that `verify.sh` checks; the fourth proves `ob-guest` is still blocked.

```bash
sudo chown ob-deploy:orbit /srv/orbit/releases/1.0.3
sudo chmod 2775 /srv/orbit/releases/1.0.3
sudo -u ob-deploy touch /srv/orbit/releases/1.0.3/index.html && echo "ob-deploy can write"
sudo -u ob-guest touch /srv/orbit/releases/1.0.3/guest.txt || echo "ob-guest still can't write"
ls -ld /srv/orbit/releases/1.0.3
```

   Expected: `ob-deploy can write`; then `touch: cannot touch '/srv/orbit/releases/1.0.3/guest.txt': Permission denied`
   and `ob-guest still can't write`; `ls -ld` shows `drwxrwsr-x … ob-deploy orbit`. Better still: let the deploy user
   create its own folders, and don't do routine work as root.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0202/incident.md <<'EOF'
Symptom: <the error, and what ls -ld showed>
Cause:   <why ob-deploy could not write, and why 777 is wrong>
Fix:     <the commands you ran, and how you proved it>
EOF
vim ~/codekerdos/labs/0202/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0202/incident.md <<'EOF'
Symptom: sudo -u ob-deploy touch /srv/orbit/releases/1.0.3/index.html failed with "Permission denied"; ls -ld showed drwxr-sr-x root orbit
Cause:   sudo mkdir made the folder as root, so root owned it and the orbit group had no write permission; owning /srv/orbit gives no rights inside it; chmod 777 would let every user, ob-guest included, change the release
Fix:     sudo chown ob-deploy:orbit /srv/orbit/releases/1.0.3 && sudo chmod 2775 /srv/orbit/releases/1.0.3; ob-deploy can now touch index.html, ob-guest still gets Permission denied, ls -ld shows drwxrwsr-x ob-deploy orbit
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0202/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Every service runs as its **own user** (`nginx` runs as `www-data`, databases as `postgres`, your app as
  `orbit`), never as root, so a bug in one app can't touch the others.
- People log in with their **own** account and SSH key; admin work goes through `sudo`, which logs
  every command. Shared accounts and shared passwords are not allowed.
- Secrets are `600` (or `640` for a service group), owned by the service user. Better still, they come
  from a secrets manager at runtime (Phase 3: AWS).
- On AWS, **IAM** applies the same least-privilege idea to cloud resources: users, groups, policies.
  You'll see the parallels in Phase 3.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Run it on the machine where you did the lab (WSL or EC2):

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0202
cat > ~/codekerdos/labs/0202/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0202 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0202/verify-result.txt for submission.
# Works on Ubuntu (WSL2 or EC2) and on macOS.
set -u
LAB=0202; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
[ "$(uname -s)" = Linux ] || { echo "❌ Run this lab and verify.sh on Linux (WSL2 or your EC2 instance)."; exit 1; }
A="$DIR/app"
mode()  { stat -c %a "$1" 2>/dev/null; }
owner() { stat -c %U:%G "$1" 2>/dev/null; }
inorbit() { id -nG "$1" 2>/dev/null | tr ' ' '\n' | grep -qx orbit; }
c_files()    { [ "$(mode "$A/deploy.sh")" = 755 ] && [ "$(mode "$A/index.html")" = 644 ] && [ "$(mode "$A/secrets.conf")" = 600 ] && [ "$(mode "$A/logs")" = 750 ]; }
c_umask()    { [ "$(mode "$DIR/private.txt")" = 600 ] && [ "$(mode "$DIR/vault")" = 700 ]; }
c_users()    { getent group orbit >/dev/null && inorbit ob-deploy && inorbit ob-dev && id ob-guest >/dev/null && ! inorbit ob-guest; }
c_shared()   { [ "$(owner /srv/orbit)" = ob-deploy:orbit ] && [ "$(mode /srv/orbit)" = 2775 ] && [ "$(mode /srv/orbit/releases)" = 2775 ] && [ "$(owner /srv/orbit/releases/dev-note.txt)" = ob-dev:orbit ] && [ ! -e /srv/orbit/releases/guest.txt ]; }
c_secret()   { [ "$(mode /srv/orbit/secrets.conf)" = 600 ] && [ "$(stat -c %U /srv/orbit/secrets.conf)" = ob-deploy ]; }
c_release()  { [ "$(owner /srv/orbit/releases/1.0.3)" = ob-deploy:orbit ] && [ "$(stat -c %U /srv/orbit/releases/1.0.3/index.html)" = ob-deploy ] && [ "$(mode /srv/orbit/releases/1.0.3)" != 777 ]; }
c_incident() { incident "$DIR/incident.md"; }
c_sudo()     { S="$DIR/sudo-rules.txt"; grep -q '(root) NOPASSWD: /usr/bin/systemctl restart cron' "$S" && ! grep -qE '\(ALL( : ALL)?\) (NOPASSWD: )?ALL$' "$S" \
               && grep -q 'Account expires[[:space:]]*: Mar 31, 2027' "$DIR/accounts.txt" && [ "$(getent passwd ob-guest | cut -d: -f7)" = /usr/sbin/nologin ]; }
c_audit()    { grep -q 'app/index.html' "$DIR/audit.txt" && grep -q 'Re-checked' "$DIR/audit.txt" && [ -z "$(find "$A" -perm -o+w)" ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
check 15 core    "Part A: deploy.sh 755 · index.html 644 · secrets 600 · logs 750" "Steps 2–3: chmod" c_files
check 5  core    "private.txt is 600; vault/ is 700"                "Steps 4–5" c_umask
check 15 core    "Group orbit: ob-deploy and ob-dev in, ob-guest out" "Step 7: groupadd, useradd -G orbit" c_users
check 20 core    "/srv/orbit: ob-deploy:orbit 2775; ob-dev's file"   "Step 8: chown -R ob-deploy:orbit; chmod 2775; test with sudo -u" c_shared
check 10 core    "/srv/orbit/secrets.conf: 600, owned by ob-deploy" "Step 9: sudo install -m 600 -o ob-deploy -g orbit …" c_secret
check 10 core    "sudo for one command; ob-dev expires; ob-guest nologin" "Step 10: sudo-rules.txt and accounts.txt" c_sudo
check 15 core    "Release 1.0.3 owned by ob-deploy, who wrote in it" "Fix-it answer 4: run all 5 lines (the touch as ob-deploy creates 1.0.3/index.html)" c_release
check 10 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 10 stretch "audit.txt: found, fixed and re-checked"           "Step 11" c_audit
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0202/verify.sh.tmp ~/codekerdos/labs/0202/verify.sh && chmod +x ~/codekerdos/labs/0202/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0202/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0202/verify.sh
```

| Check | Points |
|---|---|
| Part A: `deploy.sh` 755, `index.html` 644, `secrets.conf` 600, `logs/` 750; `private.txt` 600 | 20 |
| Part B: group and users, with the right memberships | 15 |
| `/srv/orbit` shared folder (ob-deploy:orbit, 2775) and `ob-dev`'s file | 20 |
| Secret on the server: 600, owned by ob-deploy | 10 |
| `sudo` limited to one command; account expiry and `nologin` | 10 |
| Fix-it: `ob-deploy` owns release 1.0.3 and wrote into it; `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0202/verify-result.txt`
2. `~/codekerdos/labs/0202/incident.md`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor instead of pasted into the terminal | Paste the whole block into the terminal, then run `~/codekerdos/labs/0202/verify.sh` |
| `✖ This lab needs Linux` | You're on a Mac | `ssh` to your EC2 instance and do the lab there |
| `sudo: … is not in the sudoers file` | Your user isn't allowed to use `sudo` | WSL: you're not using the user created at setup; EC2: use the `ubuntu` user |
| `groupadd: group 'orbit' already exists` / `useradd: user … already exists` | You ran Step 7 before | Fine; carry on. `id ob-dev` should still show `orbit` |
| `ob-dev` can't write to `/srv/orbit/releases` | Mode isn't `2775`, or the group isn't `orbit` | `ls -ld /srv/orbit/releases`; repeat Step 8 |
| `chmod: changing permissions of …: Operation not permitted` | You're not the owner of the file | Only the owner (or root with `sudo`) can `chmod` a file |
| WSL: files under `/mnt/c/…` ignore `chmod` | Windows drives don't store Linux permissions | Always work under `~` (your Linux home), never in `/mnt/c` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`, remove the sudo rule (first!), then the test users, group and folder:

```bash
sudo rm -f /etc/sudoers.d/ob-deploy
sudo userdel -r ob-deploy; sudo userdel -r ob-dev; sudo userdel -r ob-guest
sudo groupdel orbit
sudo rm -rf /srv/orbit
```

> `userdel -r` also deletes the user's home folder. `userdel` may print `mail spool not found`: that's fine.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Every file has an **owner**, a **group** and permissions for **user / group / others**: `r` 4, `w` 2,
  `x` 1. On folders, `x` means "may enter".
- `chmod u+x` (symbolic) or `chmod 755` (numeric); `chown user:group`; `install -m -o -g` copies and sets
  both at once.
- Remember the common modes: **755** scripts, **644** files, **600** secrets, **750/2775** team folders.
  **777 is never the fix.**
- `umask` sets the default permissions of new files (Ubuntu `0002` → 664/775; often `0022` → 644/755).
- Users and groups live in `/etc/passwd` and `/etc/group`; check with `id` and `getent`. `sudo -u
  <user>` tests access as someone else.
- **setgid** on a shared folder keeps new files in the team's group.
- `sudo` rules go in `/etc/sudoers.d/` (0440), checked with `visudo -c` first, and name exact commands.
- Accounts end: `chage -E` for an expiry date, `nologin` for accounts that must never get a shell.
- **Least privilege:** each person and program gets exactly the access it needs, nothing more.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Central identity (LDAP/SSSD, AWS IAM Identity Center) instead of local users on each server
- Access Control Lists (`setfacl`) for finer permissions, and the sticky bit (`/tmp` is `1777`)
- Password policies (`pam_pwquality`, `faillock`): servers in this course use keys only (lab 0206)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Ubuntu Server: user management](https://documentation.ubuntu.com/server/how-to/security/user-management/)
- [GNU coreutils: file permissions](https://www.gnu.org/software/coreutils/manual/html_node/File-permissions.html)
- `man chmod` · `man chown` · `man useradd` · `man sudo`

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 5 notes](notes-session-05.md) · [Session 5 quiz](quiz-session-05.md) · [Linux cheat sheet](cheatsheet-linux.md)