# Session Notes — Session 7: Packages and SSH

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 2 · Linux Mastery | 7 of 10 in Phases 1–2 | [0205](0205-apt-packages.md) · [0206](0206-ssh-done-right.md) · [cheat sheet](../session-05-filesystem-permissions/cheatsheet-linux.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Software reaches a server as **signed packages** from repositories you chose on purpose, with the versions you tested
pinned and security fixes applied automatically; people and tools reach the server over **SSH with keys only**, to a
server whose identity they verified and which refuses everything else.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:05 | Why "it works on my server" starts with how software was installed |
| 0:05–1:00 | Lab [0205](0205-apt-packages.md): APT and dpkg, remove vs purge, GitHub's signed repository, hold, unattended upgrades |
| 1:00–1:55 | Lab [0206](0206-ssh-done-right.md): a `deploy` user, a key with a passphrase, host key check, agent, config, rsync, hardening |
| 1:55–2:00 | Recap and [quiz](quiz-session-07.md) |

> 🍎 Mac users do both labs on their EC2 instance.

> 🚀 Stretch steps and any unfinished Fix-it are **homework**. Submit both `verify-result.txt` files
> before Session 8.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Repository** · **index** | Where packages come from · your local list of what's available | `apt update` refreshes the index only |
| **`.sources` file** (deb822) | `Types`, `URIs`, `Suites`, `Components`, `Signed-By` | One file per vendor in `/etc/apt/sources.list.d/` |
| **Signing key** + `Signed-By` | The one key allowed to sign that repository | Keyrings in `/etc/apt/keyrings/`; never `trusted=yes` |
| **Fingerprint** | 40 hex characters that identify a key | Compare all of it with the vendor's published one |
| **`ii` · `rc` · `un`** | Installed · removed, config remains · not installed | `remove` keeps config, `purge` deletes it |
| **Manual / auto** | You asked for it / it came as a dependency | `autoremove` removes unneeded autos |
| **`apt-mark hold`** | Pin a package at its current version | Upgrade when **you** decide |
| **unattended-upgrades** | Installs security updates daily | `APT::Periodic::Unattended-Upgrade "1"` |
| **Key pair** | Private key (stays with you, passphrase) + public key (goes on servers) | `ssh-keygen -t ed25519 -a 100` |
| **authorized_keys** | Public keys allowed to log in as a user | `~/.ssh` 700, file 600, owned by the user |
| **Host key** · **known_hosts** | The server's identity · the ones you've verified | Check the fingerprint before the first `yes` |
| **ssh-agent** · `~/.ssh/config` | Holds unlocked keys · short names and per-host settings | `IdentitiesOnly yes` |
| **sshd drop-in** | `/etc/ssh/sshd_config.d/10-….conf`; the **first** value read wins | `sshd -t`, then `sshd -T` |

![How APT installs software](images/0205-apt-flow.svg)

![SSH done right](images/0206-ssh-flow.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `sudo apt update` · `apt list --upgradable` | Refresh the index · what could be upgraded |
| `apt show <pkg>` · `apt policy <pkg>` · `apt-cache depends <pkg>` | Details · installed and candidate version, and from where · dependencies |
| `sudo apt install -y <pkg>` · `remove` · `purge` · `autoremove` | Install · remove (keep config) · remove with config · clean dependencies |
| `dpkg -l <pkg>` · `dpkg -L <pkg>` · `dpkg -S <file>` | State · files of a package · package owning a file |
| `apt-mark showmanual` · `hold` · `unhold` · `showhold` | Manual packages · pin · unpin · list pins |
| `gpg --show-keys --with-fingerprint <file>` | Show a key file's fingerprint without importing it |
| `sudo install -m 0644 <src> /etc/apt/keyrings/<name>.gpg` | Put a verified key in place with the right mode |
| `apt-config dump APT::Periodic::Unattended-Upgrade` | Is automatic patching on? |
| `less /var/log/apt/history.log` | Who installed what, when |
| `ssh-keygen -t ed25519 -a 100 -C "…" -f ~/.ssh/<name>` · `ssh-keygen -lf <file.pub>` | New key with passphrase · fingerprint |
| `ssh-keyscan -t ed25519 <host>` · `ssh-keygen -F <host>` · `ssh-keygen -R <host>` | Fetch a host key · find it in known_hosts · remove it |
| `eval "$(ssh-agent -s)"` · `ssh-add -t 8h <key>` · `ssh-add -l` | Start an agent · unlock a key for 8 hours · list keys |
| `scp <file> host:` · `rsync -avn --delete src/ host:dst/` | Copy one file · preview a sync that deletes extras |
| `sudo sshd -t` · `sudo sshd -T \| grep -E '^(permitrootlogin\|passwordauthentication) '` | Check the config · show effective settings |
| `ssh -v host` · `sudo journalctl -u ssh -n 20` | Client-side and server-side debugging |
| `ssh -N -L 18080:127.0.0.1:8080 host` | Tunnel to a port that only listens on the server's localhost |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| `apt install` without `apt update` on a fresh server | `Unable to locate package` or old versions | `apt update` first |
| `[trusted=yes]` to silence a signature error | Any mirror or attacker can hand you packages | Fix the key: download, verify fingerprint, install |
| `apt-key add` from an old blog post | Deprecated and removed: one key trusted for every repository | `/etc/apt/keyrings/` + `Signed-By` |
| `remove` and expecting a clean reinstall | Old config in `/etc` comes back | `purge` |
| A key without a passphrase | A copied file = instant access | Passphrase + agent |
| Typing `yes` to an unknown host key | You may be talking to an impostor | Compare the fingerprint first |
| `chmod -R 777` on a home folder | `sshd` refuses the user's keys | 750 home, 700 `.ssh`, 600 `authorized_keys` |
| Hardening sshd and closing the only session | Locked out of the server | Keep one session open; test from a second |
| A drop-in named `99-hardening.conf` | `50-cloud-init.conf` wins (first value read) | Name it `10-….conf`; check with `sshd -T` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Servers are built by code (Packer and Ansible in Phase 7) with the same repositories, keys, pins and SSH settings,
  so no two servers drift apart.
- Security updates install themselves; kernel updates are followed by planned reboots that monitoring watches.
- Many teams no longer open port 22 at all: AWS Systems Manager Session Manager gives IAM-controlled, audited shells.
  Where SSH stays, it's restricted by security groups or a bastion, with per-purpose keys (your CI deploy key in
  Phase 5 is one).
- Vendors rotate signing keys (GitHub did in 2026): fingerprints belong in the runbook.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** use AI to review a hardening change before you apply it.

**Try it:**

```text
Review this OpenSSH drop-in for Ubuntu 24.04 that will be saved as /etc/ssh/sshd_config.d/10-orbit-hardening.conf.
Which settings could lock out an admin, and how would I test it safely before closing my session?
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
MaxAuthTries 3
AllowGroups ssh-users
```

**Prove it:** for each risk the AI names, find the matching line in lab 0206 (Step 7, Troubleshooting). Check every
claim about precedence with `sudo sshd -T`, not with the AI's word.

**What to look for:** good answers mention adding your own user to `ssh-users`, keeping a session open, `sshd -t`
before restarting, and that the **first** value wins across drop-ins. Some AI answers still claim the last value wins
or suggest `ChallengeResponseAuthentication` (the old name of `KbdInteractiveAuthentication`).

**Takeaway:** AI is a good second reviewer of a config change; `sshd -T` is the judge.

> Follow the [AI guidelines](../../ai-guidelines.md): config without secrets is fine to share. **Never** paste a private
> key, `authorized_keys` with real users' comments, or `known_hosts` from production into an online AI tool.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What's the difference between `apt update` and `apt upgrade`?
2. How do you add a third-party APT repository securely? What does `Signed-By` protect against?
3. What's the difference between `apt remove` and `apt purge`? What does `rc` mean in `dpkg -l`?
4. Which package installed `/usr/bin/xyz`? How do you find out?
5. How do you stop one package from being upgraded, and how do you make sure security patches still install?
6. Why are SSH keys safer than passwords? Why put a passphrase on a key?
7. What is `known_hosts` for? What does "REMOTE HOST IDENTIFICATION HAS CHANGED" mean, and what do you do?
8. A user gets `Permission denied (publickey)` with the right key. What do you check?
9. Which `sshd` settings do you change on every new server, and how do you apply them without locking yourself out?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Ubuntu Server: package management](https://documentation.ubuntu.com/server/how-to/software/package-management/) · [Automatic updates](https://documentation.ubuntu.com/server/how-to/software/automatic-updates/)
- [Ubuntu Server: OpenSSH server](https://documentation.ubuntu.com/server/how-to/security/openssh-server/) · [`sshd_config`](https://man.openbsd.org/sshd_config) · [`ssh_config`](https://man.openbsd.org/ssh_config)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 8 — Server Triage: "the server is slow" (CPU, load, memory and the OOM killer) and "the disk
is full" (space, inodes, deleted-but-open files and logrotate).
