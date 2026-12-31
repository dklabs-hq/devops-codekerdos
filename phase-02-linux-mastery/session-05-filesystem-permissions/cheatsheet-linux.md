# 🐧 Linux Cheat Sheet — Sessions 5–8

> One page for the terminal next to you. 🍎 = the macOS equivalent where it differs.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📁 Moving Around

| Command | Does |
|---|---|
| `pwd` · `cd <dir>` · `cd ..` · `cd ~` · `cd -` | Where am I · go · up · home · back |
| `ls -la` · `ls -lt` · `ls -lh` | All, with details · newest first · human sizes |
| `tree`-like: `find <dir> \| sort` | Everything under a folder |
| `less <file>` (q quits, `/text` searches) | Read a long file |
| `head -n 20` · `tail -n 20` · `tail -f` | First · last lines · follow a growing file |

**Key folders:** `/etc` settings · `/var/log` logs · `/home` users (🍎 `/Users`) · `/usr/bin` programs · `/tmp`
temporary · `/opt`, `/srv` apps and data · `/proc` live system info (Linux only)

## 📄 Files and Folders

| Command | Does |
|---|---|
| `mkdir -p a/{b,c}/d` | Create folders (and parents) |
| `touch f` · `cp a b` · `cp -R dir1 dir2` | Create/refresh · copy · copy a folder |
| `mv a b` | Move **or rename** |
| `rm f` · `rm -r dir` · `rm -i f` | Delete (no undo!) · a folder · ask first |
| `ln -sfn <target> <link>` · `readlink <link>` | Create/replace a symlink · where it points |
| `tar -czf out.tar.gz dir` · `tar -tzf x.tar.gz` · `tar -xzf x.tar.gz -C dir` | Pack · list · unpack |
| `find . -name '*.log' -type f -mtime +7` | Find by name, type, age |
| `du -sh <dir>` · `df -h` | Folder size · free disk |

## 🔐 Permissions and Users

```text
-rwxr-x---  owner group    r=4 w=2 x=1     755 scripts · 644 files · 600 secrets · 750/2775 team folders
 u   g   o                                  777 = never
```

| Command | Does |
|---|---|
| `chmod 750 f` · `chmod u+x,go-w f` | Set permissions: numeric · symbolic |
| `chown user:group f` · `chown -R` | Change owner/group (recursively) |
| `install -m 600 -o u -g g src dst` | Copy and set mode/owner at once |
| `umask` | Default-permission mask |
| `id` · `id <user>` · `getent group <g>` · `whoami` | Who is who |
| `sudo <cmd>` · `sudo -u <user> <cmd>` | As root · as another user |
| `sudo useradd -m -s /bin/bash -G <g> <u>` · `sudo groupadd <g>` | New user in a group · new group |
| `sudo userdel -r <u>` · `sudo groupdel <g>` | Remove |
| `find <dir> -perm -o+w` | World-writable files (audit) |
| `sudo visudo -cf <file>` · `sudo install -m 0440 <file> /etc/sudoers.d/<name>` · `sudo -l -U <u>` | Check a sudo rule · install it · list a user's rules |
| `sudo chage -E 2027-03-31 <u>` · `sudo usermod -s /usr/sbin/nologin <u>` · `sudo passwd -S <u>` | Expiry date · no shell · password state |

On folders: `r` list · `w` create/delete inside · `x` enter. **setgid** (`2xxx`) = new files get the folder's group.

## ⚙️ Processes and Services

| Command | Does |
|---|---|
| `ps -ef` · `ps aux --sort=-%cpu \| head` (🍎 `ps aux -r \| head`) | All processes · busiest first |
| `top` (q quits) · `pgrep -af <name>` | Live view · find by name |
| `kill <pid>` · `kill -HUP` · `kill -9` · `pkill -f <pattern>` | TERM (polite) · reload · KILL (last resort) · by pattern |
| `cmd &` · `jobs` · `fg` · `bg` · Ctrl+Z · Ctrl+C | Background · list · foreground · resume · pause · interrupt |
| `nohup cmd > out.log 2>&1 &` | Keep running after the terminal closes |
| `systemctl status\|start\|stop\|restart <svc>` | Control a service (Linux) |
| `sudo systemctl enable --now <svc>` · `disable` | At boot **and** now · not at boot |
| `sudo systemctl daemon-reload` | After editing a unit file |
| `journalctl -u <svc> -n 50 -f --since "10 min ago" -p err` | A service's logs |
| `sudo systemctl edit <svc>` · `systemctl cat <svc>` | Drop-in override (`<svc>.service.d/override.conf`) · unit + drop-ins |
| `sudo systemctl reload-or-restart <svc>` · `mask` · `unmask` | Reload if supported · block completely · unblock |
| `logger -t <tag> -p user.err "msg"` · `journalctl -t <tag> -b -p warning` | Write to the journal · by tag, this boot, warnings and worse |

Signals: **HUP 1** reload · **INT 2** Ctrl+C · **TERM 15** stop (default) · **KILL 9** now, can't be caught.

## 📜 Logs and Text

| Command | Does |
|---|---|
| `grep -n` · `-c` · `-v` · `-i` · `-E 'a\|b'` · `-o` | Numbers · count · invert · ignore case · either · only the match |
| `awk '{print $1}'` · `awk '$9 >= 500'` · `awk -F: '{print $1}'` | A field · filter by a field · other separator |
| `cut -d: -f2` | Field 2, split on `:` |
| `sort` · `-n` · `-r` · `-k11` · `-u` | Sort · numbers · reverse · by column · unique |
| `uniq -c` (after `sort`!) · `wc -l` | Count repeats · count lines |
| **`… \| sort \| uniq -c \| sort -rn \| head`** | Top N of anything |
| `>` · `>>` · `2>` · `> f 2>&1` · `\| tee -a f` | Overwrite · append · errors · both · screen and file |
| `tail -f app.log \| grep --line-buffered ERROR` | Watch new errors live |

## 📦 Packages (APT)

| Command | Does |
|---|---|
| `sudo apt update` · `apt list --upgradable` · `sudo apt upgrade` | Refresh the index · what's new · upgrade |
| `apt show <pkg>` · `apt policy <pkg>` | Details · installed/candidate version and its repository |
| `sudo apt install -y <pkg>` · `remove` · `purge` · `autoremove` · `sudo apt clean` | Install · keep config · delete config · unneeded deps · empty the download cache |
| `dpkg -l <pkg>` (`ii` `rc` `un`) · `dpkg -L <pkg>` · `dpkg -S <file>` | State · its files · who owns a file |
| `sudo apt-mark hold <pkg>` · `unhold` · `showhold` · `showmanual` | Pin · unpin · list |
| `gpg --show-keys --with-fingerprint key.gpg` | Verify a vendor key before trusting it |

**Vendor repository:** key in `/etc/apt/keyrings/` (verified fingerprint) + `/etc/apt/sources.list.d/<vendor>.sources` with
`Signed-By:`. Never `trusted=yes`, never `apt-key`.

## 🔑 SSH

| Command | Does |
|---|---|
| `ssh-keygen -t ed25519 -a 100 -C "who/what" -f ~/.ssh/<name>` · `ssh-keygen -lf <key.pub>` | New key with passphrase · fingerprint |
| `eval "$(ssh-agent -s)"` · `ssh-add -t 8h <key>` · `ssh-add -l` | Agent · unlock for 8 h · list |
| `ssh-keyscan -t ed25519 <host>` · `ssh-keygen -F <host>` · `ssh-keygen -R <host>` | Fetch host key · find · forget |
| `scp f host:` · `rsync -avn --delete src/ host:dst/` | Copy a file · preview a sync |
| `ssh -N -L 18080:127.0.0.1:8080 host` · `ssh -v host` | Tunnel to a private port · debug |
| `sudo sshd -t` · `sudo sshd -T` · `sudo journalctl -u ssh -n 20` | Check config · effective settings · server log |

Server side: `~/.ssh` 700 · `authorized_keys` 600 · home not group/world-writable · drop-in `10-….conf` (first value wins).

## 🩺 Triage: Slow Server, Full Disk

| Command | Does |
|---|---|
| `uptime` · `nproc` · `vmstat 1 5` · `free -h` | Load vs cores · r/si/so/wa · memory (`available`) |
| `pidstat -u 1 3` · `pidstat -d 1 3` · `iostat -xz 1 3` | CPU / disk per process · per disk (`sysstat`) |
| `renice -n 19 -p <pid>` · `ionice -c 3 -p <pid>` | Lower CPU / disk priority |
| `sudo systemd-run --unit=x -p MemoryMax=200M -p MemorySwapMax=0 cmd` · `systemctl show x -p Result` | Run with a memory limit · `oom-kill`? |
| `df -hT` · `df -i` · `du -xh --max-depth=1 <dir> \| sort -h` | Space · inodes · who uses it |
| `find <dir> -xdev -type f -size +100M` · `lsof -nP +L1 <mount>` | Big files · deleted but still open |
| `sudo logrotate -d /etc/logrotate.d/<app>` · `-f` · `journalctl --disk-usage` | Test · force rotation · journal size |

━━━━━━━━━━━━━━━━━━━━━━━━━━

**More:** [Shell scripting & networking cheat sheet](../session-09-networking-scripting/cheatsheet-shell-scripting.md)
