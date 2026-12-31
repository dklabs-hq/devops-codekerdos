# 0208 — "The Disk Is Full": Space, Inodes, Deleted-but-Open Files and logrotate

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Linux Mastery | 8 · Server Triage | ⭐ Core 55 min · 🚀 Stretch 10 min | 🟢 Free | `df`, `du`, `find`, `lsof`, `mkfs.ext4`, `mount`, `logrotate`, `journalctl` on Ubuntu 24.04 (WSL2 or EC2) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

A full disk doesn't slow a server down: it **breaks** it. Uploads fail, the database stops accepting writes, logs
stop, deployments can't unpack. And "full" comes in three kinds, each with its own clue:

| Kind | Clue | Find it with | Fix |
|---|---|---|---|
| **Out of space** | `df -h` at 100% | `du -xh --max-depth=1 \| sort -h`, `find -size +100M` | Remove what isn't needed (old releases, caches), rotate logs, grow the volume |
| **Out of inodes** | `No space left on device` but `df -h` shows free space; `df -i` at 100% | Count files per folder: `find … \| cut -d/ -f4 \| sort \| uniq -c` | Remove the millions of tiny files, fix what creates them |
| **Deleted but still open** | `df` says full, `du` adds up to much less | `lsof +L1` | Truncate through `/proc/PID/fd/N`, or restart the process |

```text
 a file = an inode (owner, size, where the blocks are) + its data blocks + one or more names in folders
 rm deletes the NAME. The space comes back only when no name AND no open file descriptor points at the inode.

 df  → asks the filesystem: blocks and inodes used          du → walks the folders and adds up the names it finds
 df ≫ du  ⇒ space held by deleted files that are still open (lsof +L1)
```

![Three ways a disk is full: out of space, where df -h shows 100% and du finds the folder holding it; out of inodes, where df -h still shows free space but df -i shows 100% because millions of tiny files used every inode; and deleted but still open, where df counts space that du cannot find because a running process still holds a deleted file open, found with lsof +L1 and freed by truncating the file through /proc/PID/fd; logrotate prevents the most common cause by rotating, compressing and deleting old logs on a schedule](images/0208-disk-full.svg)

To practise safely, you create a small separate "data disk" (a 300 MB file formatted as ext4 and mounted at
`/srv/orbit-data`) and fill that one, never your real disk.

> 🍎 **Mac users: do this lab on your EC2 instance.** macOS uses a different filesystem and tools.

### Your scenario

> 🎫 **Ticket OB-2081 · from Meera:** "Uploads to the shop's data disk fail with `No space left on device`. We grew
> it last month. Find out what's filling it, free it without breaking the live release, and make sure logs can't
> do this again."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Create, format and mount a filesystem, and read `df -hT`, `lsblk` and `findmnt`
- Find what fills a disk with `du`, `find` and `sort`, and clean up old releases safely
- Recognise and fix inode exhaustion with `df -i`
- Configure `logrotate` for an application (`copytruncate`, `maxsize`, `su`) and test it
- Check the system's own disk users (journal, APT cache)
- Find and free space held by deleted-but-open files with `lsof +L1`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0207](0207-slow-server.md) done | You can read `df`, `ps` and `pgrep` output |
| `sudo` and ~400 MB free disk | `sudo -v` · `df -h ~` |
| `/srv/orbit-data` not in use | `findmnt /srv/orbit-data` prints nothing |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0208
cat > ~/codekerdos/labs/0208/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0208 — Start here. Checks the tools, writes the two simulators into sim/ and disk-report.md (your answers sheet).
# Changes nothing on the system. Safe to run again: it keeps disk-report.md if you already started filling it in.
set -euo pipefail
[ "$(uname -s)" = Linux ] || { echo "✖ This lab needs Linux (WSL2 Ubuntu or your EC2 instance). On a Mac, ssh to EC2 and run it there."; exit 1; }
W="$HOME/codekerdos/labs/0208"; mkdir -p "$W/sim" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
sudo -v && ok "sudo works"
command -v lsof >/dev/null && ok "lsof found" || echo "  ✖ lsof missing → sudo apt install -y lsof"
command -v logrotate >/dev/null && ok "logrotate found" || echo "  ✖ logrotate missing → sudo apt install -y logrotate"
[ "$(df -Pm "$W" | awk 'NR==2{print $4}')" -gt 400 ] && ok "more than 400 MB free in $W" || echo "  ✖ less than 400 MB free in $W"
findmnt -n /srv/orbit-data >/dev/null && echo "  ℹ /srv/orbit-data is already mounted (fine if you are repeating the lab)"
cat > sim/fill-disk.sh <<'FILL_SH'
#!/usr/bin/env bash
# Lab 0208 — fills /srv/orbit-data the way months of deployments do: seven releases, a big log. Run it once, in Step 2.
set -euo pipefail
D=/srv/orbit-data
findmnt -n "$D" >/dev/null || { echo "✖ $D is not mounted: do Step 1 first"; exit 1; }
[ -w "$D" ] || { echo "✖ $D is not writable by you: sudo chown \"\$USER:\" $D"; exit 1; }
mkdir -p "$D/releases" "$D/logs" "$D/uploads" "$D/cache"
DAYS=60
for v in 2.1.0 2.2.0 2.3.0 2.4.0 2.5.0 2.6.0 2.6.1; do
  mkdir -p "$D/releases/$v"
  fallocate -l 33M "$D/releases/$v/shop.tar"
  touch -d "$DAYS days ago" "$D/releases/$v/shop.tar" "$D/releases/$v"
  DAYS=$((DAYS - 9))
done
yes 'INFO 2026-12-30T09:14:07 order placed cart=23 items payment=upi status=ok latency_ms=184' | head -c 25M > "$D/logs/app.log" || true
ln -sfn "$D/releases/2.6.1" "$D/current"
df -h "$D"
FILL_SH
cat > sim/debug-writer.py <<'DEBUG_PY'
#!/usr/bin/env python3
"""Orbit Bazaar app with debug logging left on (lab 0208 Fix-it): writes 150 MB to debug.log and keeps the file open."""
import ctypes, os, sys, time
try:
    ctypes.CDLL(None).prctl(15, b"orbit-debug", 0, 0, 0)
except (OSError, AttributeError):
    pass
path = sys.argv[1] if len(sys.argv) > 1 else "/srv/orbit-data/logs/debug.log"
log = open(path, "a")
chunk = "DEBUG cart recalculated, 23 items, all fields dumped ".ljust(1023, ".") + "\n"
log.write(chunk * (150 * 1024))
log.flush()
print(f"orbit-debug: PID {os.getpid()}, {path} is {os.path.getsize(path)} bytes, keeping it open", flush=True)
while True:
    time.sleep(60)
DEBUG_PY
chmod +x sim/fill-disk.sh sim/debug-writer.py
ok "sim/: fill-disk.sh (Step 2), debug-writer.py (Fix-it)"
[ -f disk-report.md ] || cat > disk-report.md <<'EOF'
1. Biggest folder in /srv/orbit-data before the cleanup (du): <folder name>
2. Error message when the upload failed: <message>
3. IUse% of /srv/orbit-data when touch failed (df -i): <percent>
4. Use% of /srv/orbit-data at the same moment (df -h): <percent>
5. SIZE/OFF of the deleted file in lsof +L1 (bytes): <number>
EOF
ok "disk-report.md (fill it in as you go, with vim)"
echo "READY — your files are in $W"
START_SH
mv ~/codekerdos/labs/0208/start-lab.sh.tmp ~/codekerdos/labs/0208/start-lab.sh && chmod +x ~/codekerdos/labs/0208/start-lab.sh && ~/codekerdos/labs/0208/start-lab.sh
```

</details>

✅ **Checkpoint:** `sudo works`, `lsof found`, `logrotate found`, the free-space line, `sim/`, `READY`.

---

### ⭐ Step 1 — A Data Disk of Your Own

On EC2 the data disk would be an EBS volume (`/dev/nvme1n1`); here it's a file attached as a **loop device**.
Every command after `mount` is the same.

```bash
cd ~/codekerdos/labs/0208
truncate -s 300M orbit-data.img
mkfs.ext4 -q -N 4096 -L orbit-data orbit-data.img
sudo mkdir -p /srv/orbit-data
sudo mount -o loop orbit-data.img /srv/orbit-data
sudo chown "$USER:" /srv/orbit-data
df -hT /srv/orbit-data
df -i /srv/orbit-data
findmnt /srv/orbit-data
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS | grep -E 'NAME|orbit'
```

| Command | Why |
|---|---|
| `truncate -s 300M` | A 300 MB file that takes no space until written (a **sparse** file: Step 6 shows it) |
| `mkfs.ext4 -N 4096` | Format it as ext4 with only 4,096 **inodes** (one per file or folder): a real 300 MB disk would get ~76,000. Small on purpose, for Step 3 |
| `mount -o loop` | Attach the file as a block device (`/dev/loopN`) and mount it at `/srv/orbit-data` |
| `chown "$USER:"` | A fresh filesystem's top folder belongs to root; the app (you) must write there |
| `Size 283M`, `Avail 262M` | Filesystem overhead, and ~5% **reserved** for root so the system can still work when users fill the disk |

✅ **Checkpoint:** `df -hT` shows `/dev/loopN ext4 283M … 1% /srv/orbit-data`; `df -i` shows about `4128` inodes;
`findmnt` shows the source `/dev/loopN` and `ext4`; `lsblk` shows the label `orbit-data`. (A real data disk would also
get a line in `/etc/fstab`, by UUID, so it mounts again after a reboot: not needed here.)

---

### ⭐ Step 2 — "No Space Left on Device"

Months of deployments, in one command. Then the upload that fails:

```bash
~/codekerdos/labs/0208/sim/fill-disk.sh
head -c 20M /dev/urandom > /srv/orbit-data/uploads/catalog-2026.zip
```

Investigate. Start wide, then narrow:

```bash
df -h /srv/orbit-data
du -xh --max-depth=1 /srv/orbit-data 2>/dev/null | sort -h
du -sh /srv/orbit-data/releases/* | sort -h
find /srv/orbit-data -xdev -type f -size +20M -printf '%TY-%Tm-%Td  %s  %p\n' 2>/dev/null | sort
ls -lt /srv/orbit-data/releases
ls -l /srv/orbit-data/current
```

Fill in lines 1 and 2 of `disk-report.md`.

| Option | Why |
|---|---|
| `du -x` / `find -xdev` | Stay on this filesystem (on `/`, `du` would otherwise wander into `/proc` and other disks) |
| `--max-depth=1 … \| sort -h` | One line per folder, sorted by human-readable size: the culprit is at the bottom |
| `2>/dev/null` | Hide `Permission denied` for `lost+found` (root-only) |
| `current → releases/2.6.1` | The live release. Whatever you delete, never this one, and keep the previous one for a rollback |

Free the space: keep the **newest two** releases and remove the rest. Always look at the list before deleting:

```bash
cd /srv/orbit-data/releases
ls -1t | tail -n +3
ls -1t | tail -n +3 | xargs -d '\n' -I{} rm -r -- "/srv/orbit-data/releases/{}"
ls -lt /srv/orbit-data/releases
head -c 20M /dev/urandom > /srv/orbit-data/uploads/catalog-2026.zip
df -h /srv/orbit-data | tee ~/codekerdos/labs/0208/df-after.txt
```

**🔍 Reading the pipeline:** `ls -1t` lists one name per line, newest first; `tail -n +3` starts at the 3rd line,
so it skips the newest two; `xargs -d '\n'` splits on new lines only (names with spaces stay whole); `-I{}` builds one
**absolute** path per name, so the command can't delete anything outside `releases/`.

✅ **Checkpoint:** `df -h` showed `98%`–`100%`; the upload said `No space left on device`; `releases` was by far the
biggest folder (seven `shop.tar` files of 33 MB); the preview listed `2.5.0` … `2.1.0`; afterwards only `2.6.0` and
`2.6.1` remain, the upload works and `df-after.txt` shows about `43%`.

---

### ⭐ Step 3 — Plenty of Space, Still "No Space Left"

A bug in the session code creates one file per visitor and never deletes them:

```bash
seq -f '/srv/orbit-data/cache/sess-%05g' 1 5000 | xargs touch 2>&1 | tail -3
df -h /srv/orbit-data
df -i /srv/orbit-data
```

Fill in lines 3 and 4 of `disk-report.md`. Then find **where** the files are, and clear them:

```bash
find /srv/orbit-data -xdev -type f 2>/dev/null | cut -d/ -f4 | sort | uniq -c | sort -n
find /srv/orbit-data/cache -type f -name 'sess-*' | wc -l
find /srv/orbit-data/cache -type f -name 'sess-*' -delete
df -i /srv/orbit-data | tee ~/codekerdos/labs/0208/df-i-after.txt
```

| Concept | Meaning |
|---|---|
| Inode | Every file and folder needs one, whatever its size. A filesystem gets a fixed number when it's formatted |
| `df -i` | Inodes used and free (`IUse%`): the second number to check whenever a disk says "full" |
| `cut -d/ -f4 \| sort \| uniq -c` | Take the first folder under `/srv/orbit-data` from each path, count the files per folder |
| `find … -delete` | Deletes as it finds: no `Argument list too long`, which `rm cache/*` would hit with millions of files |

In production you'd also fix the cause: expire sessions (e.g. `find … -mmin +1440 -delete` from a timer) or keep them in
Redis instead of files.

✅ **Checkpoint:** `touch: cannot touch '/srv/orbit-data/cache/sess-0…': No space left on device` (the last 3 of ~900 such lines); `df -h` shows only
~`43%` used but `df -i` shows `100%`; the count puts `cache` at about 4,100 files; afterwards `IUse%` is back to `1%`.

---

### ⭐ Step 4 — logrotate: Logs That Can't Fill the Disk

The app writes `/srv/orbit-data/logs/app.log` forever (it's already 25 MB). **logrotate** renames, compresses and
eventually deletes old logs; a systemd timer runs it daily.

```bash
ls -lh /srv/orbit-data/logs
sudo tee /etc/logrotate.d/orbit-app >/dev/null <<EOF
/srv/orbit-data/logs/*.log {
    daily
    rotate 7
    maxsize 20M
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
    su $USER $USER
}
EOF
cat /etc/logrotate.d/orbit-app
sudo logrotate -d /etc/logrotate.d/orbit-app 2>&1 | grep -E 'rotating|copying|truncating|error'
sudo logrotate -f /etc/logrotate.d/orbit-app
ls -lh /srv/orbit-data/logs
echo "INFO $(date -Is) shop started" >> /srv/orbit-data/logs/app.log
sudo logrotate -f /etc/logrotate.d/orbit-app
ls -lh /srv/orbit-data/logs
systemctl list-timers logrotate.timer --no-pager
```

| Directive | Meaning |
|---|---|
| `daily` + `rotate 7` | Rotate once a day, keep 7 old files: a week of history, then the oldest is deleted |
| `maxsize 20M` | Also rotate early if the log passes 20 MB (checked each time logrotate runs) |
| `compress` + `delaycompress` | Gzip old logs, but leave the newest old one (`app.log.1`) uncompressed: easy to read, safe if the app still writes to it |
| `copytruncate` | Copy the log, then empty the original **in place**. The app keeps writing to the same open file, so it needs no restart or signal (a few lines can be lost in between; apps that can reopen their log use `create` + a `postrotate` reload instead) |
| `missingok`, `notifempty` | No error if the log is missing; don't rotate an empty one |
| `su $USER $USER` | Rotate as the folder's owner, not root. logrotate refuses folders writable by a non-root user or group without it |
| `-d` / `-f` | Dry run (prints, changes nothing) / force a rotation now |

✅ **Checkpoint:** the dry run prints `rotating pattern…`, `copying … app.log to … app.log.1`, `truncating`, and no
`error`; after the first `-f`, `app.log` is `0` and `app.log.1` is `25M`; after the second, `app.log.1` holds your one
line and `app.log.2.gz` is a few dozen KB (text compresses well); `logrotate.timer` runs daily.

---

### ⭐ Step 5 — The System's Own Disk Users

The same disciplines apply to your root disk. Look before you clean:

```bash
df -h /
sudo du -xh --max-depth=1 /var 2>/dev/null | sort -h | tail -5
journalctl --disk-usage
du -sh /var/cache/apt/archives
sudo apt clean
du -sh /var/cache/apt/archives
grep -E '^#?SystemMaxUse' /etc/systemd/journald.conf
```

| Where | What | Safe cleanup |
|---|---|---|
| `/var/log/journal` | The systemd journal (lab 0204) | `sudo journalctl --vacuum-time=14d` or `--vacuum-size=500M`; a permanent cap with `SystemMaxUse=` in `journald.conf` |
| `/var/cache/apt/archives` | Every `.deb` APT downloaded (lab 0205) | `sudo apt clean`: they're downloaded again if ever needed |
| `/var/lib/docker` | Images, containers, volumes (Docker track) | `docker system df`, then `docker image prune` (never delete files there by hand) |
| `/var/log/*.log` | Classic logs | Already rotated by `/etc/logrotate.d/*`: check those before deleting anything |

✅ **Checkpoint:** the journal usage (`Archived and active journals take up …`), the APT cache before and after
`apt clean` (a few KB after), and `SystemMaxUse` commented out (journald's default cap: 10% of the disk, at most 4 GB).

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 6 — Reserved Blocks and Sparse Files  ·  *stretch*

```bash
cd ~/codekerdos/labs/0208
tune2fs -l orbit-data.img | grep -E '^(Block count|Reserved block count|Inode count)'
sudo tune2fs -m 1 "$(findmnt -no SOURCE /srv/orbit-data)"
tune2fs -l orbit-data.img | grep -E '^Reserved block count'
df -h /srv/orbit-data
ls -lh orbit-data.img
du -h orbit-data.img
```

✅ **Checkpoint:** reserved blocks drop from 5% to 1% of the block count and `Avail` grows by ~12 MB: on a big data disk
that only stores files (no system), 5% is a lot of wasted space. `ls -lh` shows `300M` (the apparent size), `du -h` far
less (the blocks actually written): the image is **sparse**. It's also why `du` and `ls` can disagree about one file.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "We Deleted the Log and the Disk Is Still Full"  ·  ~10 min

> 🎫 **Incident OB-2082 · from Asha:** "Debug logging was left on, the data disk hit 90% and the alert fired. I deleted
> the 150 MB `debug.log`. The alert is still firing and `df` hasn't moved. `du` says the folder is tiny!"

Create the problem:

```bash
cd ~/codekerdos/labs/0208
nohup sim/debug-writer.py /srv/orbit-data/logs/debug.log > debug-writer.log 2>&1 &
sleep 5
cat debug-writer.log
df -h /srv/orbit-data
rm /srv/orbit-data/logs/debug.log
```

Investigate:

```bash
df -h /srv/orbit-data
du -sh /srv/orbit-data 2>/dev/null
lsof -nP +L1 /srv/orbit-data
ls -l /proc/$(pgrep orbit-debug)/fd
```

1. Why didn't `rm` free the space, and why do `df` and `du` disagree?
2. Fill in line 5 of `disk-report.md`. What does `NLINK 0` mean?
3. Free the space **without** stopping the app first, and prove it.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `rm` only removed the file's **name**. The app (`orbit-debug`, shown as `orbit-deb` because `lsof` shortens names)
   still has it open on file descriptor 3, so the inode and its 150 MB stay allocated until that descriptor closes.
   `df` asks the filesystem, which still counts those blocks; `du` adds up the files it can find by name, and the
   deleted one has none.
2. `SIZE/OFF` is `157286400` (150 MB). `NLINK 0` = zero names point at the inode: deleted, but still open. `ls -l
   /proc/PID/fd` shows `3 -> /srv/orbit-data/logs/debug.log (deleted)`.
3. Empty the file through the process's own descriptor: the space comes back at once and the app keeps running. Then,
   at a quiet moment, restart the app (and switch debug logging off) so it opens a fresh log.

```bash
P=$(pgrep orbit-debug)
: > "/proc/$P/fd/3"
df -h /srv/orbit-data | tee ~/codekerdos/labs/0208/df-fixit.txt
lsof -nP +L1 /srv/orbit-data
pkill orbit-debug
lsof -nP +L1 /srv/orbit-data
```

   `df` drops from about `90%` back to about `33%`; `lsof` first shows the file with `SIZE/OFF 0`, then nothing after
   the app stops. Next time: rotate with `copytruncate` (Step 4) or truncate (`: > debug.log`) instead of `rm`.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0208/incident.md <<'EOF'
Symptom: <what Asha saw, and what df, du and lsof showed>
Cause:   <why rm did not free the space>
Fix:     <what you did, the proof, and what to do next time>
EOF
vim ~/codekerdos/labs/0208/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ run the fix commands above first; this file only records them</summary>

```bash
cat > ~/codekerdos/labs/0208/incident.md <<'EOF'
Symptom: after rm debug.log the data disk stayed at about 90 percent in df while du showed only about 87 MB; lsof +L1 showed debug.log (deleted) with NLINK 0 and 157286400 bytes, held open by orbit-debug on fd 3
Cause:   rm removes only the name; the running app still had the file open, so the inode and its 150 MB stayed allocated until the descriptor closed
Fix:     truncated it through /proc/PID/fd/3, df went back to about 33 percent, then restarted the app with debug logging off; next time truncate or rotate with copytruncate instead of rm
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0208/incident.md
```

The command prints `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Disk usage **and** inode usage are monitored on every filesystem, with alerts at 80–85% (Prometheus `node_exporter`
  in Phase 8), so nobody learns about a full disk from customers.
- Data lives on its own volume (EBS), separate from the root disk: a full data disk doesn't stop the OS, and an EBS
  volume can be grown online (`aws ec2 modify-volume`, then `growpart` and `resize2fs`).
- Deployment tools keep the last N releases automatically (Capistrano's `keep_releases`, Ansible in Phase 7); containers
  move the same problem to image and log pruning.
- Logs leave the server: shipped to a central system (Loki or ELK in Phase 8) and rotated locally after a short time.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0208
cat > ~/codekerdos/labs/0208/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0208 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0208/verify-result.txt for submission. Needs Linux. Changes nothing.
set -u
LAB=0208; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
[ "$(uname -s)" = Linux ] || { echo "❌ Run this lab and verify.sh on Linux (WSL2 or your EC2 instance)."; exit 1; }
D=/srv/orbit-data; R="$DIR/disk-report.md"; L=/etc/logrotate.d/orbit-app
ans() { sed -n "$1p" "$R" | sed 's/^[^:]*:[[:space:]]*//; s/[[:space:]]*$//'; }
pct() { awk 'NR==2{gsub("%","",$5); print $5}' "$1"; }
c_mount()    { [ "$(findmnt -no FSTYPE "$D")" = ext4 ] && findmnt -no SOURCE "$D" | grep -q '^/dev/loop' && [ -O "$D" ]; }
c_releases() { [ "$(ls -1 "$D/releases" | tr '\n' ' ')" = "2.6.0 2.6.1 " ] && [ "$(readlink "$D/current")" = "$D/releases/2.6.1" ]; }
c_upload()   { [ "$(stat -c %s "$D/uploads/catalog-2026.zip")" = 20971520 ]; }
c_space()    { P=$(pct "$DIR/df-after.txt"); [ -n "$P" ] && [ "$P" -lt 70 ]; }
c_inodes()   { [ "$(find "$D/cache" -type f -name 'sess-*' | wc -l)" -eq 0 ] && P=$(pct "$DIR/df-i-after.txt") && [ "$P" -lt 20 ]; }
c_report()   { filled "$R" && [ "$(ans 1 | sed 's#.*/##')" = releases ] && ans 2 | grep -qi 'No space left on device' \
               && [ "$(ans 3 | tr -d '%')" = 100 ] && [ "$(ans 4 | tr -d '%')" -lt 90 ] && [ "$(ans 5)" = 157286400 ]; }
c_lrconf()   { for d in daily 'rotate 7' 'maxsize 20M' compress delaycompress copytruncate "su $(id -un) "; do grep -q "^[[:space:]]*$d" "$L" || return 1; done
               grep -q '^/srv/orbit-data/logs/\*\.log' "$L" && ! logrotate -d -s "$DIR/.lr-state" "$L" 2>&1 | grep -q '^error:'; }
c_rotated()  { [ -s "$D/logs/app.log.1" ] && gzip -t "$D/logs/app.log.2.gz"; }
c_fixit()    { P=$(pct "$DIR/df-fixit.txt"); [ -n "$P" ] && [ "$P" -lt 70 ] \
               && ! lsof -nP +L1 "$D" 2>/dev/null | awk 'NR>1 && $7 > 1048576' | grep -q .; }
c_incident() { incident "$DIR/incident.md" && grep -qi 'lsof\|open' "$DIR/incident.md"; }
c_reserved() { tune2fs -l "$DIR/orbit-data.img" 2>/dev/null | awk -F: '/^Block count/{b=$2} /^Reserved block count/{r=$2} END{exit !(b>0 && r/b < 0.02)}'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname) · $(uname -s)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "/srv/orbit-data: ext4 on a loop device, yours"    "Step 1: mkfs.ext4, mount -o loop, chown" c_mount
check 10 core    "Releases: only 2.6.0 and 2.6.1, current intact"   "Step 2: keep the newest two" c_releases
check 5  core    "Upload stored (20 MB)"                            "Step 2: run the head -c 20M line again after the cleanup" c_upload
check 5  core    "df-after.txt: below 70%"                          "Step 2: df -h … | tee df-after.txt" c_space
check 10 core    "Inodes: session files gone, IUse% low"            "Step 3: find … -delete; df -i … | tee df-i-after.txt" c_inodes
check 15 core    "disk-report.md: five correct answers"             "Steps 2–3 and the Fix-it: copy what the commands printed" c_report
check 10 core    "logrotate config: directives, dry run clean"      "Step 4: /etc/logrotate.d/orbit-app" c_lrconf
check 10 core    "Rotated twice: app.log.1 and app.log.2.gz"        "Step 4: two sudo logrotate -f runs" c_rotated
check 15 core    "Fix-it: space freed, no big deleted-open file"    "Fix-it, question 3: truncate through /proc/PID/fd/3" c_fixit
check 10 core    "incident.md has Symptom, Cause and Fix"           "Fix-it: fill in all three lines" c_incident
check 10 stretch "Reserved blocks lowered to 1%"                    "Step 6: sudo tune2fs -m 1 …" c_reserved
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0208/verify.sh.tmp ~/codekerdos/labs/0208/verify.sh && chmod +x ~/codekerdos/labs/0208/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0208/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0208/verify.sh
```

| Check | Points |
|---|---|
| Data disk, releases cleaned, upload stored | 30 |
| Inodes and `disk-report.md` | 25 |
| logrotate configured and tested | 20 |
| Fix-it and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0208/verify-result.txt`
2. `~/codekerdos/labs/0208/disk-report.md` and `incident.md`
3. The output of `ls -lh /srv/orbit-data/logs`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `mount: /srv/orbit-data: failed to setup loop device` | No free loop device, or a very old WSL kernel | `sudo losetup -f` (prints a free one); update WSL (`wsl --update` in PowerShell) or use EC2 |
| `Permission denied` writing to `/srv/orbit-data` | The `chown` was skipped (or the disk was remounted) | `sudo chown "$USER:" /srv/orbit-data` |
| `fill-disk.sh: … is not mounted` | Step 1 not done, or the machine restarted (loop mounts don't survive a reboot or `wsl --shutdown`) | `cd ~/codekerdos/labs/0208 && sudo mount -o loop orbit-data.img /srv/orbit-data` |
| `error: skipping … because parent directory has insecure permissions` | The `su` line is missing from the logrotate config | Write the config again exactly as in Step 4 |
| `error: … unknown user 'yourname'` in logrotate | `$USER` was empty when the config was written | `echo "$USER"`, then write the config again |
| `lsof` prints nothing in the Fix-it | The writer isn't running, or you deleted the file before it finished writing | `pgrep orbit-debug`; start the Fix-it again from `nohup …` |
| `umount: target is busy` in Cleanup | A terminal or a process is still inside `/srv/orbit-data` | `cd ~`; `pkill orbit-debug`; `lsof +D /srv/orbit-data` shows who |
| `verify.sh: Permission denied`, or it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal, then run `~/codekerdos/labs/0208/verify.sh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** running `verify.sh`:

```bash
pkill orbit-debug; true
cd ~
sudo umount /srv/orbit-data
sudo rmdir /srv/orbit-data
sudo rm -f /etc/logrotate.d/orbit-app
rm -f ~/codekerdos/labs/0208/orbit-data.img
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- "Disk full" has three forms: check `df -h`, `df -i`, and compare `df` with `du`.
- Find space top-down with `du -xh --max-depth=1 | sort -h`, then `find -size`; preview every deletion first, and never
  delete what `current` points at.
- Inodes are a fixed budget: millions of tiny files exhaust it with gigabytes still free.
- `rm` removes a name; an open file keeps its space. `lsof +L1` finds it, truncating through `/proc/PID/fd` frees it.
- logrotate (`daily`, `rotate`, `maxsize`, `compress`, `copytruncate`, `su`) makes logs a fixed cost; test with `-d`, then `-f`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- `/etc/fstab` entries by UUID, `nofail`, and mount options (`noexec`, `noatime`)
- Growing volumes and filesystems (`growpart`, `resize2fs`), LVM, and XFS (the default on Amazon Linux)
- Disk quotas per user, and `ncdu` for interactive exploration

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- `man 1 df` · `man 1 du` · `man 8 lsof` · `man 8 logrotate` · `man 8 mkfs.ext4` · `man 8 tune2fs`
- [Ubuntu Server: logging and log rotation](https://documentation.ubuntu.com/server/) · [`journald.conf`](https://www.freedesktop.org/software/systemd/man/latest/journald.conf.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 8 notes](notes-session-08.md) · [Session 8 quiz](quiz-session-08.md)
