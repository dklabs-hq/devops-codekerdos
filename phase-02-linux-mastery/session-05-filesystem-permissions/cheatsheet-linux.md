# 🐧 Linux Cheat Sheet — Sessions 5–6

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

━━━━━━━━━━━━━━━━━━━━━━━━━━

**More:** [Shell scripting & networking cheat sheet](../session-07-networking-scripting/cheatsheet-shell-scripting.md)
