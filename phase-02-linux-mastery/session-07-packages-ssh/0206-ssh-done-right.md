# 0206 — SSH Done Right: Keys, Agents, Config and a Hardened Server

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Linux Mastery | 7 · Packages & SSH | ⭐ Core 60 min · 🚀 Stretch 10 min | 🟢 Free | OpenSSH 9.6 (`ssh`, `ssh-keygen`, `ssh-agent`, `sshd`), `scp`, `rsync` on Ubuntu 24.04 (WSL2 or EC2) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

**SSH** is how you, your CI pipeline and your automation tools get onto a Linux server: EC2 in Phase 3,
Jenkins agents and deploy keys in Phase 5, Ansible in Phase 7, tunnels to Grafana in Phase 8. Doing it right
means **keys instead of passwords**, a **verified** server identity, and a server that refuses everything else.

| Piece | Where | What it does |
|---|---|---|
| **Key pair** | Client: `~/.ssh/orbit_deploy` (private) + `orbit_deploy.pub` (public) | The private key proves who you are; it never leaves your machine |
| **Passphrase** | Encrypts the private key file | A stolen key file is useless without it |
| **ssh-agent** | Client memory | Holds the unlocked key, so you type the passphrase once per session |
| **authorized_keys** | Server: `~deploy/.ssh/authorized_keys` | The public keys allowed to log in as that user |
| **Host key** + **known_hosts** | Server: `/etc/ssh/ssh_host_ed25519_key.pub` · client: `~/.ssh/known_hosts` | Proves the **server** is the real one; checked on every connection |
| **sshd** + drop-ins | Server: `/etc/ssh/sshd_config.d/*.conf` | The SSH server and its rules (who, how) |
| **~/.ssh/config** | Client | Short names and per-host settings: `ssh orbit-shop` |

```text
 your laptop (client)                                       the shop server (sshd on port 22)
 ~/.ssh/orbit_deploy  (private, passphrase) ─► ssh-agent       /etc/ssh/sshd_config.d/10-orbit-hardening.conf
 ~/.ssh/config: Host orbit-shop → deploy@…                     PermitRootLogin no · PasswordAuthentication no · AllowGroups ssh-users
 ~/.ssh/known_hosts: server's host key (verified once)  ◄──── host key  /etc/ssh/ssh_host_ed25519_key.pub
                 └──── "I hold the private key for this public key" ───►  ~deploy/.ssh/authorized_keys (700/600)
```

![SSH done right: on the client a passphrase-protected ed25519 private key is unlocked once into ssh-agent, and ~/.ssh/config gives the server a short name with the user and key to use; on the first connection the client checks the server's host key fingerprint against the real one and stores it in known_hosts; the server's sshd accepts the client only if its public key is in the deploy user's authorized_keys, with strict permissions, and a hardening drop-in in /etc/ssh/sshd_config.d refuses root logins, passwords and any user outside the ssh-users group](images/0206-ssh-flow.svg)

In this lab the "server" is your own machine: you install the SSH server, create a `deploy` user, and log in to
`localhost` as that user. Everything works exactly as it would against a remote server, at no cost.

> 🍎 **Mac users: do this lab on your EC2 instance**, logged in as `ubuntu`: you'll SSH from the instance to itself.

### Your scenario

> 🎫 **Ticket OB-2061 · from security:** "Releases are copied to the shop server by logging in as `ubuntu` with a
> shared password. Stop that. Create a `deploy` user that logs in **only** with a key, verify the server's identity,
> give the team a one-word way to connect, and harden the server: no root logins, no passwords, only people we list."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain key-based authentication, host keys and `known_hosts`, and why keys beat passwords
- Generate a passphrase-protected ed25519 key and use it through `ssh-agent`
- Authorise a key for a user with the right ownership and permissions
- Verify a server's host key fingerprint before trusting it
- Write `~/.ssh/config` entries; copy files with `scp` and synchronise folders with `rsync`
- Harden `sshd` with a drop-in file, test it safely, and diagnose `Permission denied (publickey)`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0205](0205-apt-packages.md) done | You can install a package with `apt` |
| Linux with systemd and `sudo` | `ps -p 1 -o comm=` prints `systemd`; `sudo -v` works |
| Port 22 free on this machine | `sudo ss -ltnp 'sport = :22'` prints only a header (or `sshd`/`systemd` if the SSH server is already installed) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0206
cat > ~/codekerdos/labs/0206/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0206 — Start here. Checks Linux, systemd and sudo; creates the release folder you will copy to the server.
# Changes nothing on the system and never touches ~/.ssh. Safe to run again.
set -euo pipefail
[ "$(uname -s)" = Linux ] || { echo "✖ This lab needs Linux (WSL2 Ubuntu or your EC2 instance). On a Mac, ssh to EC2 and run it there."; exit 1; }
W="$HOME/codekerdos/labs/0206"; mkdir -p "$W/site/assets" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
[ "$(ps -p 1 -o comm=)" = systemd ] && ok "systemd is running" || echo "  ✖ systemd is not running: see lab 0203, Troubleshooting (WSL)"
sudo -v && ok "sudo works"
printf '<!DOCTYPE html><html><head><meta charset="utf-8"><title>Orbit Bazaar</title></head><body><h1>Orbit Bazaar release 2.6.1</h1></body></html>\n' > site/index.html
printf 'console.log("orbit bazaar 2.6.1");\n' > site/assets/app.js
printf '<p>old promo page</p>\n' > site/old-promo.html
tar -czf release-2.6.1.tar.gz -C site .
ok "site/ (3 files) and release-2.6.1.tar.gz"
id deploy >/dev/null 2>&1 && echo "  ℹ user deploy already exists (fine if you are repeating the lab)"
[ -e "$HOME/.ssh/orbit_deploy" ] && echo "  ℹ ~/.ssh/orbit_deploy already exists: Step 2 keeps it, don't overwrite it"
echo "READY — your files are in $W"
START_SH
mv ~/codekerdos/labs/0206/start-lab.sh.tmp ~/codekerdos/labs/0206/start-lab.sh && chmod +x ~/codekerdos/labs/0206/start-lab.sh && ~/codekerdos/labs/0206/start-lab.sh
```

</details>

✅ **Checkpoint:** `systemd is running`, `sudo works`, the site and the release archive, `READY`.

---

### ⭐ Step 1 — The Server Side: sshd and a `deploy` User

```bash
sudo apt update && sudo apt install -y openssh-server
systemctl status ssh.socket ssh --no-pager | grep -E 'Loaded|Active|TriggeredBy'
sudo ss -ltnp 'sport = :22'
sudo adduser --disabled-password --comment "Orbit Bazaar deploy" deploy
sudo passwd -S deploy
ls -ld /home/deploy
```

| What you see | Meaning |
|---|---|
| `ssh.socket … active (listening)`, `ssh.service … inactive` / `TriggeredBy: ssh.socket` | Ubuntu 24.04 uses **socket activation**: systemd listens on port 22 and starts `sshd` on the first connection |
| `--disabled-password` → `passwd -S` shows `L` | `deploy` has **no** password at all: the only way in will be a key |
| `drwxr-x--- deploy deploy` (750) | Other users can't read `deploy`'s home: that's where its keys and releases live |

✅ **Checkpoint:** `ssh.socket` listening on `0.0.0.0:22` / `[::]:22`; `deploy L …`; `/home/deploy` is `drwxr-x---`.

---

### ⭐ Step 2 — The Client Side: a Key With a Passphrase

```bash
[ -e ~/.ssh/orbit_deploy ] || ssh-keygen -t ed25519 -a 100 -C "$USER@$(hostname) orbit-deploy" -f ~/.ssh/orbit_deploy
ls -l ~/.ssh/orbit_deploy ~/.ssh/orbit_deploy.pub
ssh-keygen -lf ~/.ssh/orbit_deploy.pub
cat ~/.ssh/orbit_deploy.pub
```

Choose a passphrase when `ssh-keygen` asks (8+ characters, not your login password), and remember it.

| Option / file | Why |
|---|---|
| `-t ed25519` | Modern, short, fast keys; the default choice in 2026 (RSA only for very old systems, then 4096 bits) |
| `-a 100` | 100 rounds of key derivation: guessing the passphrase of a stolen file takes far longer |
| `-C "…"` | A comment that says whose key and what for, so servers' `authorized_keys` stay readable |
| `orbit_deploy` (`-rw-------`) | The **private** key: never copied, never pasted, never sent to anyone or any AI tool |
| `orbit_deploy.pub` | The **public** key: safe to share; it goes onto servers |

✅ **Checkpoint:** the private key is `-rw-------`, the public one `-rw-r--r--`; the fingerprint line ends in
`(ED25519)`; the public key is one line starting with `ssh-ed25519 AAAA…` and ending with your comment.

---

### ⭐ Step 3 — Authorise the Key for `deploy`

On a real server you'd send the `.pub` file to an admin (or put it in the EC2 launch, or use `ssh-copy-id` while
passwords are still allowed). Here you are the admin:

```bash
sudo install -d -m 700 -o deploy -g deploy /home/deploy/.ssh
sudo install -m 600 -o deploy -g deploy ~/.ssh/orbit_deploy.pub /home/deploy/.ssh/authorized_keys
sudo ls -la /home/deploy/.ssh
sudo cat /home/deploy/.ssh/authorized_keys
```

**🔍 Why `install` and these modes:** `install` creates the file with owner and mode in one step, so there's never a
moment where it's readable by others. `sshd` checks ownership and permissions (`StrictModes`) and **refuses** keys
whose home, `.ssh` folder or `authorized_keys` file can be written by anyone else: someone who could edit that file
could add their own key.

✅ **Checkpoint:** `.ssh` is `drwx------ deploy deploy`, `authorized_keys` is `-rw------- deploy deploy` and contains
your one `ssh-ed25519` line.

---

### ⭐ Step 4 — Verify the Server, Then Log In

The first time you connect, SSH shows the server's **host key fingerprint** and asks if you trust it. Typing `yes`
without checking is exactly how a man-in-the-middle gets in. Check it instead:

```bash
ssh-keyscan -t ed25519 localhost 2>/dev/null > /tmp/orbit-hostkey
ssh-keygen -lf /tmp/orbit-hostkey
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

The two `SHA256:…` fingerprints must be **identical** (on a real server you read the second one from the server's
console or from your cloud provider, never over the same connection you're checking). Only then trust it:

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
cat /tmp/orbit-hostkey >> ~/.ssh/known_hosts
ssh-keygen -F localhost | head -2
ssh -i ~/.ssh/orbit_deploy deploy@localhost 'whoami; hostname; pwd'
```

✅ **Checkpoint:** both fingerprints match; `ssh-keygen -F localhost` finds the entry; SSH asks for your **key
passphrase** (not a password: `deploy` has none) and prints `deploy`, your hostname and `/home/deploy`, with no
`Are you sure you want to continue connecting` question.

---

### ⭐ Step 5 — ssh-agent and `~/.ssh/config`

```bash
eval "$(ssh-agent -s)"
ssh-add -t 8h ~/.ssh/orbit_deploy
ssh-add -l
cat >> ~/.ssh/config <<'EOF'

Host orbit-shop
    HostName localhost
    User deploy
    IdentityFile ~/.ssh/orbit_deploy
    IdentitiesOnly yes
EOF
chmod 600 ~/.ssh/config
ssh orbit-shop 'whoami; id -nG'
```

| Line | Why |
|---|---|
| `eval "$(ssh-agent -s)"` | Starts an agent for **this terminal** and tells `ssh` where it is (`SSH_AUTH_SOCK`) |
| `ssh-add -t 8h` | Unlocks the key once; it's forgotten after 8 hours (a working day), or when the agent stops |
| `Host orbit-shop` | The short name; everything indented below applies to it |
| `IdentitiesOnly yes` | Offer **only** this key. Without it the agent may offer all your keys, and servers give up after `MaxAuthTries` |

✅ **Checkpoint:** `Identity added … (lifetime 28800s)`; `ssh-add -l` shows your fingerprint; `ssh orbit-shop` prints
`deploy` and `deploy` without asking for anything.

---

### ⭐ Step 6 — Copy a Release, Sync a Folder

```bash
cd ~/codekerdos/labs/0206
scp release-2.6.1.tar.gz orbit-shop:
ssh orbit-shop 'ls -l release-2.6.1.tar.gz && sha256sum release-2.6.1.tar.gz'
sha256sum release-2.6.1.tar.gz
rsync -av site/ orbit-shop:site/
rm site/old-promo.html
rsync -avn --delete site/ orbit-shop:site/
rsync -av --delete site/ orbit-shop:site/ | tee rsync.txt
ssh orbit-shop 'find site -type f'
```

| Command | Why |
|---|---|
| `scp file orbit-shop:` | Copy one file into the user's home on the server (the `:` means "on the remote side") |
| `sha256sum` on both sides | The same checksum proves the copy is complete and unchanged |
| `rsync -av site/ orbit-shop:site/` | Copy only what changed, keep permissions and times (`-a`), show each file (`-v`). The **trailing `/`** on `site/` means "the contents of" |
| `-n` (dry run) then `--delete` | `--delete` removes files on the server that are gone locally: always look at the dry run first |

✅ **Checkpoint:** the two checksums match; the dry run says `deleting old-promo.html` and changes nothing; the real run
says it again and `rsync.txt` ends with `sent … bytes  received … bytes`; the server now has `site/index.html` and
`site/assets/app.js` only.

---

### ⭐ Step 7 — Harden the Server

> ⚠️ **On EC2: keep this terminal connected the whole time and test from a second terminal.** If a setting locks you
> out, the open session is how you fix it.

```bash
sudo groupadd -f ssh-users
sudo usermod -aG ssh-users deploy
sudo usermod -aG ssh-users "$USER"
getent group ssh-users
ls /etc/ssh/sshd_config.d/
sudo tee /etc/ssh/sshd_config.d/10-orbit-hardening.conf >/dev/null <<'EOF'
# Orbit Bazaar SSH hardening (lab 0206). The lowest-numbered file wins: sshd uses the FIRST value it reads.
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
AllowGroups ssh-users
EOF
sudo sshd -t && echo "✔ config is valid"
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication|maxauthtries|allowgroups) '
sudo systemctl restart ssh
```

Now test, from a **second terminal** on EC2 (on WSL the same terminal is fine):

```bash
ssh orbit-shop 'echo key login still works'
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password deploy@localhost true
ssh -o BatchMode=yes root@localhost true
sudo journalctl -u ssh -n 8 --no-pager
```

| Setting | Why |
|---|---|
| `PermitRootLogin no` | Nobody logs in as root; people log in as themselves and use `sudo` (audited) |
| `PasswordAuthentication no`, `KbdInteractiveAuthentication no` | Password guessing (bots try thousands a day on any public server) has nothing to guess |
| `MaxAuthTries 3` | Fewer attempts per connection |
| `AllowGroups ssh-users` | Only listed people get in at all; adding `$USER` keeps **you** in |
| File name `10-…` | `sshd_config` includes `sshd_config.d/*.conf` **first**, in name order, and the **first** value wins. Cloud images ship `50-cloud-init.conf` (sometimes with `PasswordAuthentication yes`): `10-` beats it |
| `sshd -t`, then `sshd -T` | Syntax check before restarting; then the **effective** settings, after all files are combined |

✅ **Checkpoint:** `✔ config is valid`; `sshd -T` shows `permitrootlogin no`, `passwordauthentication no`,
`kbdinteractiveauthentication no`, `maxauthtries 3`, `allowgroups ssh-users`; the key login still works; the password
attempt ends in `Permission denied (publickey)` (no password prompt at all); root ends in `Permission denied`; the
journal shows `Accepted publickey for deploy` and `User root from 127.0.0.1 not allowed because none of user's groups
are listed in AllowGroups`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 8 — A Tunnel to a Private Port  ·  *stretch*

Admin pages (Jenkins in Phase 5, Grafana in Phase 8) listen only on `127.0.0.1` on the server. You reach them through
SSH, never by opening them to the internet:

```bash
ssh orbit-shop 'nohup python3 -m http.server 8216 --bind 127.0.0.1 --directory site </dev/null >/dev/null 2>&1 &'
ssh -N -L 18216:127.0.0.1:8216 orbit-shop &
sleep 2
curl -s http://localhost:18216/ | tee ~/codekerdos/labs/0206/tunnel.txt
kill %1
ssh orbit-shop 'pkill -f "http[.]server 8216"'
```

✅ **Checkpoint:** the page with `Orbit Bazaar release 2.6.1`, fetched through `localhost:18216`. `-L 18216:127.0.0.1:8216`
= "my port 18216 → through SSH → the server's own `127.0.0.1:8216`"; `-N` = no remote command, just the tunnel.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "Permission denied (publickey)"  ·  ~10 min

> 🎫 **Incident OB-2062 · from Ravi:** "The CI job couldn't write releases into `/home/deploy`, so I ran
> `chmod -R 777 /home/deploy`. Now **nobody** can log in as `deploy`, not even with the right key. The key hasn't changed!"

Create the problem:

```bash
sudo chmod -R 777 /home/deploy
```

Investigate:

```bash
ssh orbit-shop true
ssh -v orbit-shop true 2>&1 | grep -E 'Offering|Authentications that can continue|denied'
sudo journalctl -u ssh -n 10 --no-pager | grep -iE 'refused|Accepted|Failed'
sudo ls -ld /home/deploy /home/deploy/.ssh /home/deploy/.ssh/authorized_keys
```

1. The client offers the right key. Why does the server refuse it?
2. Why is this a security feature, not a bug?
3. Fix it properly (not by turning `StrictModes` off), and prove the key works again.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. The journal says `Authentication refused: bad ownership or modes for directory /home/deploy`. With `StrictModes yes`
   (the default), `sshd` ignores `authorized_keys` if the home folder, `.ssh` or the file itself can be written by
   anyone but the owner. `777` makes all three world-writable.
2. If anyone could write to `/home/deploy` or `.ssh`, anyone could replace `authorized_keys` and add their own key:
   `sshd` refuses rather than trust a file someone else might have changed. Turning `StrictModes` off would hide that
   hole, not close it.
3. Remove write access for group and others everywhere, then set the three modes SSH cares about. (The CI job's real
   problem gets a real fix: it should log in as `deploy`, so it writes as `deploy`.)

```bash
sudo chmod -R go-w /home/deploy
sudo chmod 750 /home/deploy
sudo chmod 700 /home/deploy/.ssh
sudo chmod 600 /home/deploy/.ssh/authorized_keys
sudo ls -ld /home/deploy /home/deploy/.ssh /home/deploy/.ssh/authorized_keys
ssh orbit-shop 'echo back in'
```

   `drwxr-x---`, `drwx------`, `-rw-------`, then `back in`; the journal shows a new `Accepted publickey for deploy`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0206/incident.md <<'EOF'
Symptom: <what users saw, and what the journal said>
Cause:   <what the chmod changed, and why sshd refused>
Fix:     <the modes you set, and the proof>
EOF
vim ~/codekerdos/labs/0206/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0206/incident.md <<'EOF'
Symptom: every key login as deploy failed with Permission denied (publickey); the journal said Authentication refused: bad ownership or modes for directory /home/deploy
Cause:   chmod -R 777 /home/deploy made the home folder, .ssh and authorized_keys world-writable; with StrictModes sshd refuses an authorized_keys file that anyone else could have changed
Fix:     chmod -R go-w /home/deploy, then 750 on /home/deploy, 700 on .ssh and 600 on authorized_keys; ssh orbit-shop works again and the journal shows Accepted publickey for deploy; the CI job should log in as deploy instead
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0206/incident.md
```

The command prints `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Cloud servers get public keys at launch (EC2 key pairs, cloud-init), and teams increasingly skip SSH keys entirely:
  **AWS Systems Manager Session Manager** or EC2 Instance Connect give audited shell access with IAM, and no open port 22.
- Large teams use **SSH certificates** (a company CA signs short-lived user keys) instead of copying public keys to
  every server, and pin servers' host keys the same way.
- Port 22 is open only to known addresses (security groups in Phase 3), or only through a **bastion** host
  (`ProxyJump bastion` in `~/.ssh/config`); `fail2ban` blocks repeated failures.
- Private keys live on hardware (YubiKeys, `ed25519-sk`) or in a password manager's SSH agent, never in Git, chat or
  screenshots. Automation (CI, Ansible) gets its **own** key per purpose, with the least access it needs.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0206
cat > ~/codekerdos/labs/0206/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0206 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0206/verify-result.txt for submission. Needs Linux. Changes nothing and never reads your private key.
set -u
LAB=0206; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$1")" -eq 3 ]; }
[ "$(uname -s)" = Linux ] || { echo "❌ Run this lab and verify.sh on Linux (WSL2 or your EC2 instance)."; exit 1; }
K="$HOME/.ssh/orbit_deploy"; D=/etc/ssh/sshd_config.d/10-orbit-hardening.conf
JOURNAL=$(journalctl -u ssh --no-pager -q 2>/dev/null | grep sshd); [ -n "$JOURNAL" ] || JOURNAL=$(sudo -n journalctl -u ssh --no-pager -q 2>/dev/null)
KFP=$(ssh-keygen -lf "$K.pub" 2>/dev/null | awk '{print $2}')
mode() { stat -c %a "$1" 2>/dev/null; }
c_server()  { [ "$(dpkg-query -W -f='${db:Status-Abbrev}' openssh-server 2>/dev/null | tr -d ' ')" = ii ] && ss -ltn | grep -qE '[:.]22[[:space:]]'; }
c_user()    { [ "$(getent passwd deploy | cut -d: -f7)" = /bin/bash ] && { P=$(sudo -n passwd -S deploy 2>/dev/null | awk '{print $2}'); [ -z "$P" ] || [ "$P" = L ]; }; }
c_key()     { [ -s "$K" ] && [ "$(mode "$K")" = 600 ] && ssh-keygen -lf "$K.pub" | grep -q '(ED25519)$' && ! ssh-keygen -y -P '' -f "$K" >/dev/null 2>&1; }
c_known()   { H=$(ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub | awk '{print $2}') && ssh-keygen -F localhost 2>/dev/null | grep -v '^#' | ssh-keygen -lf - 2>/dev/null | grep -q "$H"; }
c_config()  { C="$HOME/.ssh/config"; awk '/^Host orbit-shop/{f=1;next} /^Host /{f=0} f' "$C" > /tmp/.orbit-host.$$ && grep -qi 'User deploy' /tmp/.orbit-host.$$ \
              && grep -qi 'IdentitiesOnly yes' /tmp/.orbit-host.$$ && grep -qi 'IdentityFile .*orbit_deploy' /tmp/.orbit-host.$$ && [ "$(( 0$(mode "$C") & 022 ))" -eq 0 ]; rm -f /tmp/.orbit-host.$$; }
c_login()   { [ -n "$KFP" ] && printf '%s\n' "$JOURNAL" | grep 'Accepted publickey for deploy' | grep -qF "$KFP"; }
c_rsync()   { grep -q 'deleting old-promo.html' "$DIR/rsync.txt" && grep -qE '^sent [0-9,.]+ bytes' "$DIR/rsync.txt"; }
c_group()   { getent group ssh-users | cut -d: -f4 | tr ',' '\n' | grep -qx deploy && getent group ssh-users | cut -d: -f4 | tr ',' '\n' | grep -qx "$(id -un)"; }
c_harden()  { for s in 'PermitRootLogin no' 'PasswordAuthentication no' 'KbdInteractiveAuthentication no' 'AllowGroups ssh-users'; do grep -qix "$s" "$D" || return 1; done
              F=$(ls /etc/ssh/sshd_config.d/*.conf 2>/dev/null | head -1); [ "$F" = "$D" ] || ! grep -qiE '^(PermitRootLogin|PasswordAuthentication)[[:space:]]+yes' "$F"; }
c_refused() { printf '%s\n' "$JOURNAL" | grep -qE 'User root from .* not allowed|ROOT LOGIN REFUSED|Failed .* for root|authenticating user root'; }
c_fixit()   { B=$(printf '%s\n' "$JOURNAL" | grep -n 'bad ownership or modes' | tail -1 | cut -d: -f1); A=$(printf '%s\n' "$JOURNAL" | grep -n 'Accepted publickey for deploy' | tail -1 | cut -d: -f1)
              [ -n "$B" ] && [ -n "$A" ] && [ "$A" -gt "$B" ] && [ "$(( 0$(mode /home/deploy) & 022 ))" -eq 0 ]; }
c_incident(){ incident "$DIR/incident.md" && grep -q 'bad ownership' "$DIR/incident.md"; }
c_tunnel()  { grep -q 'Orbit Bazaar release 2.6.1' "$DIR/tunnel.txt"; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
[ -n "$JOURNAL" ] || line "⚠ Can't read the ssh journal: run 'sudo -v' first, then verify.sh again"
check 5  core    "openssh-server installed, port 22 listening"      "Step 1: sudo apt install -y openssh-server" c_server
check 5  core    "User deploy exists, no password"                  "Step 1: sudo adduser --disabled-password … deploy" c_user
check 10 core    "ed25519 key with a passphrase, mode 600"          "Step 2: ssh-keygen -t ed25519 -a 100 … (set a passphrase)" c_key
check 10 core    "known_hosts has the server's real host key"       "Step 4: compare fingerprints, then append" c_known
check 10 core    "~/.ssh/config: orbit-shop with IdentitiesOnly"    "Step 5: the Host orbit-shop block; chmod 600 ~/.ssh/config" c_config
check 10 core    "Key login as deploy (journal)"                    "Steps 4–5: ssh orbit-shop" c_login
check 10 core    "rsync.txt: --delete run with its summary"         "Step 6: rsync -av --delete … | tee rsync.txt" c_rsync
check 5  core    "ssh-users has deploy and you"                     "Step 7: usermod -aG ssh-users" c_group
check 10 core    "Hardening drop-in in place, nothing overrides it" "Step 7: 10-orbit-hardening.conf" c_harden
check 5  core    "Root login refused (journal)"                     "Step 7: ssh -o BatchMode=yes root@localhost true" c_refused
check 10 core    "Fix-it: refused, then accepted again"             "Fix-it, question 3: the four chmod lines, then ssh orbit-shop" c_fixit
check 10 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 10 stretch "tunnel.txt: page through ssh -L"                  "Step 8" c_tunnel
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0206/verify.sh.tmp ~/codekerdos/labs/0206/verify.sh && chmod +x ~/codekerdos/labs/0206/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0206/verify.sh"
```

</details>

```bash
sudo -v
~/codekerdos/labs/0206/verify.sh
```

| Check | Points |
|---|---|
| Server, `deploy` user, your key | 20 |
| Host key verified, `~/.ssh/config`, key login, `rsync` | 40 |
| Hardening: group, drop-in, root refused | 20 |
| Fix-it and `incident.md` | 20 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0206/verify-result.txt`
2. `~/codekerdos/labs/0206/incident.md`
3. The output of `sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|allowgroups) '`

**Never** submit or paste anything from `~/.ssh/` except a `.pub` file.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `ssh: connect to host localhost port 22: Connection refused` | `openssh-server` not installed, or `ssh.socket` stopped | `sudo systemctl enable --now ssh.socket`; `sudo ss -ltnp 'sport = :22'` |
| WSL: port 22 answers, but with a different host key | WSL in **mirrored** networking mode, and Windows runs its own OpenSSH server on 22 | Stop the Windows "OpenSSH SSH Server" service, or use NAT mode for this lab |
| `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` | The server's host key differs from `known_hosts` (reinstalled server … or an attack) | Find out **why** first; if the server was legitimately rebuilt: `ssh-keygen -R localhost`, then verify the new fingerprint again |
| `Permission denied (publickey)` | Wrong user, key not in `authorized_keys`, or bad modes | `ssh -v` (which key was offered?); `sudo journalctl -u ssh -n 20`; the Fix-it |
| `Too many authentication failures` | The agent offered several keys before the right one | `IdentitiesOnly yes` in the `Host` block |
| `Could not open a connection to your authentication agent` | No agent in **this** terminal | `eval "$(ssh-agent -s)"`, then `ssh-add -t 8h ~/.ssh/orbit_deploy` |
| `UNPROTECTED PRIVATE KEY FILE!` | The private key is readable by others | `chmod 600 ~/.ssh/orbit_deploy` |
| `Bad owner or permissions on ~/.ssh/config` | The config file is writable by others | `chmod 600 ~/.ssh/config` |
| EC2: locked out after Step 7 | You weren't in `ssh-users`, or `ubuntu`'s key login was blocked | From the session you kept open: `sudo rm /etc/ssh/sshd_config.d/10-orbit-hardening.conf && sudo systemctl restart ssh`, then redo Step 7 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`. Keep the `deploy` user, your key and the hardening: later labs and Phase 3 build on them.
Only the test files go:

```bash
ssh orbit-shop 'rm -f release-2.6.1.tar.gz && rm -rf site'
rm -f /tmp/orbit-hostkey
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Keys, not passwords: an ed25519 key with a passphrase, unlocked once into `ssh-agent`.
- The private key never leaves your machine; the public key goes into the user's `authorized_keys` (700 / 600).
- Verify a host key's fingerprint before the first `yes`; `known_hosts` then protects every later connection.
- `~/.ssh/config` with `IdentitiesOnly yes` gives each server a short name and the right key.
- Harden with a low-numbered drop-in (`PermitRootLogin no`, `PasswordAuthentication no`, `AllowGroups`), check it with
  `sshd -t` and `sshd -T`, and test from a second session before closing the first.
- `Permission denied (publickey)` + `bad ownership or modes` = fix the permissions, never turn the check off.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- SSH certificates and `TrustedUserCAKeys`; hardware-backed keys (`ed25519-sk`)
- `ProxyJump` through a bastion (Phase 3, with a private subnet) and remote tunnels (`-R`)
- `fail2ban`, changing the SSH port, and two-factor login

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Ubuntu Server: OpenSSH server](https://documentation.ubuntu.com/server/how-to/security/openssh-server/) · [OpenSSH manual pages](https://www.openssh.org/manual.html)
- [`ssh_config`](https://man.openbsd.org/ssh_config) · [`sshd_config`](https://man.openbsd.org/sshd_config) · [`ssh-keygen`](https://man.openbsd.org/ssh-keygen) · [`rsync`](https://download.samba.org/pub/rsync/rsync.1)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 7 notes](notes-session-07.md) · [Session 7 quiz](quiz-session-07.md)
