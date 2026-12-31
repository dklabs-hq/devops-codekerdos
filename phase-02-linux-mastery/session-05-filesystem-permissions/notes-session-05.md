# Session Notes — Session 5: The Linux Filesystem, Users and Permissions

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 2 · Linux Mastery | 5 of 10 in Phases 1–2 | [0201](0201-linux-filesystem.md) · [0202](0202-users-groups-permissions.md) · [cheat sheet](cheatsheet-linux.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Linux keeps everything in **one tree** from `/`, and every file in it has an **owner**, a **group** and
**permissions** that decide who may read, change or run it, so a well-run server gives each person and
program exactly the access it needs, and nothing more.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Review: two learners give their 60-second "Why DevOps?" |
| 0:10–0:20 | The tree, paths, and why servers use `releases/` + `current` |
| 0:20–1:10 | Lab [0201](0201-linux-filesystem.md): lay out a server, deploy and roll back with a link |
| 1:10–1:50 | Lab [0202](0202-users-groups-permissions.md): fix the audit, create the team, shared folder |
| 1:50–2:00 | Recap and [quiz](quiz-session-05.md) |

> 🍎 Mac users do lab 0202 on their EC2 instance; lab 0201 works on the Mac.

> 🚀 Stretch steps and any unfinished Fix-it are **homework**. Submit both `verify-result.txt` files
> before Session 6.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Root `/`** | The top of the one filesystem tree | Not the same as the **root user** |
| **Absolute / relative path** | From `/` / from where you are | `.` here · `..` up · `~` home |
| `/etc` · `/var/log` · `/home` · `/usr/bin` · `/tmp` · `/proc` | Settings · logs · users · programs · temporary · live system info | `/proc` is Linux-only |
| **Hidden file** | Name starts with `.` | `ls -a` shows them |
| **Symbolic link** | A pointer to another path | `ln -sfn releases/1.0.2 current`: instant deploy and rollback |
| **Archive** `.tar.gz` | Many files packed into one, compressed | `tar -tzf` list · `tar -xzf … -C dir` unpack |
| **Owner · group · others** | The three sets of permissions on every file | `-rwxr-x---` |
| `r` `w` `x` = 4 2 1 | Read · write · run (on folders: list · create/delete · enter) | `750` = `rwxr-x---` |
| **umask** | Permissions removed from new files | Ubuntu `0002`, often `0022` |
| **uid / gid** | Numeric user and group ids | `id`, `/etc/passwd`, `/etc/group` |
| **sudo** | Run one command as root, logged | Only when needed |
| **setgid on a folder** | New files get the folder's group | `chmod 2775` for team folders |
| **Least privilege** | Exactly the access needed, nothing more | **Never `777`** |

![The filesystem tree and the release layout](images/0201-filesystem-tree.svg)

![Permissions, users and groups](images/0202-permissions.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `ls -la` · `cd` · `pwd` · `cd -` | List all with details · move · where am I · go back |
| `mkdir -p a/{b,c}` | Create folders, with brace expansion |
| `cp` · `mv` · `rm` · `rm -r` | Copy · move **or rename** · delete file · delete folder |
| `ln -sfn <target> <link>` · `readlink <link>` | Create/replace a symlink · where it points |
| `tar -tzf` · `tar -xzf f.tar.gz -C dir` · `tar -czf out.tar.gz dir` | List · unpack · create |
| `find <dir> -name '*.log' -type f` | Find files by name and type |
| `du -sh <dir>` · `df -h` | Size of a folder · free disk space |
| `chmod 755 f` · `chmod u+x,go-w f` | Set permissions: numeric · symbolic |
| `chown user:group f` · `chown -R` | Change owner and group (recursively) |
| `install -m 600 -o u -g g src dst` | Copy and set mode/owner in one step |
| `umask` | Show the default-permission mask |
| `id` · `id <user>` · `getent group <g>` | Ids and groups |
| `sudo groupadd g` · `sudo useradd -m -s /bin/bash -G g u` | Create a group · a user in that group |
| `sudo -u <user> <cmd>` | Run a command as another user |
| `sudo userdel -r u` · `sudo groupdel g` | Remove a user (and home) · a group |
| `find <dir> -perm -o+w` | Find world-writable files |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| `rm -rf` with a wildcard you didn't check | Deletes more than you meant, with no undo | `ls <pattern>` first, then `rm` |
| `ln -sf` on an existing link to a folder | A stray link appears **inside** the folder | `ln -sfn` |
| Deleting the release `current` points to | Broken link: the site serves nothing | Keep `current`'s target; keep artifacts |
| `chmod 777` to "fix" access | Anyone can change or run it | Fix the owner/group; use 755/644/600/2775 |
| Secrets with mode 644 | Every user can read the password | `600`, owned by the service user |
| Working as root "to avoid permission errors" | Files owned by root that the app can't use | Use your user; `sudo` only for the one command that needs it |
| Doing labs in `/mnt/c/…` on WSL | `chmod` has no effect on Windows drives | Work under `~` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Apps live in `/opt/<app>` or `/srv/<app>` with `releases/`, `shared/` and `current`; logs in
  `/var/log/<app>`; settings in `/etc/<app>`.
- Every service has its own user; people have their own accounts and use `sudo`; nobody shares the
  root password.
- Security audits scan for world-writable files, secrets with loose permissions and unexpected sudo
  rights. The same least-privilege idea is AWS **IAM** in Phase 3.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight (10 min)

**Goal:** see whether AI fixes a permission problem with least privilege.

**Try it:**

```text
On Ubuntu, my web server user www-data gets "Permission denied" reading /srv/shop/index.html.
The file is -rw------- root root. Give me the fix.
```

**Prove it:** for each command the AI gives, write down **who** gains **which** permission. Compare with
the smallest fix: `sudo chown www-data /srv/shop/index.html` (or group read: `sudo chgrp www-data … &&
sudo chmod 640 …`).

**What to look for:** answers with `chmod 777`, `chmod -R 755 /` or "run the web server as root" are
wrong, even if they "work". A good answer explains **why** www-data can't read (owner root, mode 600).

**Takeaway:** "it works" isn't the test; "who else can now do what?" is.

> Follow the [AI guidelines](../../ai-guidelines.md).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Explain the Linux directory structure: what lives in `/etc`, `/var/log`, `/home`, `/tmp`, `/proc`?
2. What's the difference between an absolute and a relative path?
3. What does `-rwxr-x---` mean? Write it as a number.
4. What do read, write and execute mean on a **directory**?
5. How would you deploy and roll back using a symbolic link?
6. What is `umask`? What permissions does a new file get with umask `022`?
7. Why is `chmod 777` a bad idea? What would you do instead?
8. What does the setgid bit do on a shared directory?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Filesystem Hierarchy Standard](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)
- [GNU coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [Ubuntu Server: user management](https://documentation.ubuntu.com/server/how-to/security/user-management/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 6 — Processes, signals, services with systemd, and reading logs with text
tools.
