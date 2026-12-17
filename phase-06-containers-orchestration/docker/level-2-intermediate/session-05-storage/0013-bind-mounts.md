# 0013 — Bind Mounts: Host Folders Inside Containers

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Intermediate | 5 · Storage | ⭐ Core 25 min · 🚀 Stretch 10 min | 🟢 Free | Docker Engine 29, `nginx:1.30-alpine`, `ubuntu:24.04` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Containers are disposable: everything written inside one disappears with `docker rm`. Real apps need
data that **outlives** containers. Docker has three kinds of mounts, one per lab this session:

| Mount | Where the data lives | Use it for | Lab |
|---|---|---|---|
| **Bind mount** | A folder **you choose** on the host | Config files, source code during development, sharing files with the host | **0013** |
| **Volume** | Storage **managed by Docker** | Databases and any data the app owns | [0014](0014-volumes-database-backup.md) |
| **tmpfs** | **Memory** only | Temporary files, caches, secrets that must never touch disk | [0015](0015-tmpfs-read-only.md) |

![Three kinds of mounts: a bind mount maps a host folder you choose into the container; a volume is storage managed by Docker under /var/lib/docker/volumes; a tmpfs mount lives in memory and disappears when the container stops](images/0013-mount-types.svg)

### Two ways to write a mount

| Short (`-v`) | Long (`--mount`): clearer, stricter |
|---|---|
| `-v ~/codekerdos/labs/0013/site:/usr/share/nginx/html:ro` | `--mount type=bind,src=$HOME/codekerdos/labs/0013/site,dst=/usr/share/nginx/html,readonly` |
| Creates a **missing** host folder silently (owned by root, empty) | Fails with an error if the host folder is missing |

Teams prefer `--mount` in scripts because it fails loudly instead of quietly mounting an empty folder.

### Your scenario

> 🎫 **Ticket OB-501 · from the web team:** "We edit the Orbit Bazaar landing page several times a day.
> Rebuilding an image for each typo is too slow **in development**. Serve the page straight from a folder
> on the laptop, so a saved file shows up on refresh, but make sure the container can't modify it."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Mount a host folder into a container with `-v` and with `--mount`
- Make a mount read-only, and prove it
- See host edits appear live in the container
- Explain who owns files a container writes to a bind mount
- Diagnose an empty bind mount caused by a wrong path

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Level 1 done | You can run, inspect and remove containers |
| Port 8080 free | `docker ps --filter publish=8080` lists nothing |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

```bash
mkdir -p ~/codekerdos/labs/0013/site ~/codekerdos/labs/0013/reports && cd ~/codekerdos/labs/0013
docker rm -f ob-dev-site ob-dev-site-2 ob-report 2>/dev/null; true
cat > ~/codekerdos/labs/0013/site/index.html <<'EOF'
<!DOCTYPE html>
<html><head><title>Orbit Bazaar — Landing (dev)</title></head>
<body style="font-family: sans-serif; text-align: center; margin-top: 15%;">
  <h1>🛒 Orbit Bazaar</h1><p>Draft 1</p>
</body></html>
EOF
```

---

### ⭐ Step 1 — Serve a Host Folder

```bash
docker run -d --name ob-dev-site -p 8080:80 \
  --mount type=bind,src="$HOME/codekerdos/labs/0013/site",dst=/usr/share/nginx/html,readonly \
  nginx:1.30-alpine
curl -s http://localhost:8080 | grep -o '<p>.*</p>'
docker inspect ob-dev-site --format '{{range .Mounts}}{{.Type}} {{.Source}} → {{.Destination}} (writable: {{.RW}}){{end}}'
```

**🔍 What it does:** the container's `/usr/share/nginx/html` now **is** your `~/codekerdos/labs/0013/site` folder.
Nginx serves whatever is in it. `readonly` means the **container** can only read it.

✅ **Checkpoint:** `<p>Draft 1</p>` and `bind /home/<you>/codekerdos/labs/0013/site → /usr/share/nginx/html (writable: false)`.

---

### ⭐ Step 2 — Edit on the Host, See It Live

```bash
sed -i 's/Draft 1/Draft 2: free shipping this week/' ~/codekerdos/labs/0013/site/index.html
curl -s http://localhost:8080 | grep -o '<p>.*</p>'
```

Also open `http://localhost:8080` in your browser, edit `index.html` in VS Code (`code ~/codekerdos/labs/0013/site`),
save, and refresh.

**🔍 What happened:** no rebuild, no restart. The container reads the file straight from your disk.
That's perfect for **development**. In **production** the page goes into the image (Session 3), so every
server runs the same reviewed content.

✅ **Checkpoint:** `<p>Draft 2: free shipping this week</p>`.

---

### ⭐ Step 3 — Read-Only Means Read-Only

```bash
docker exec ob-dev-site sh -c 'echo HACKED > /usr/share/nginx/html/index.html'
docker exec ob-dev-site touch /usr/share/nginx/html/evil.html
ls ~/codekerdos/labs/0013/site
```

✅ **Checkpoint:** both commands fail with `Read-only file system`, and the folder still holds only `index.html`.

---

### ⭐ Step 4 — Writable Bind Mounts and File Ownership

A report job writes its output to the host:

```bash
docker run --rm --name ob-report \
  -v ~/codekerdos/labs/0013/reports:/out \
  ubuntu:24.04 sh -c 'echo "orders today: 1284" > /out/daily.txt; id'
ls -l ~/codekerdos/labs/0013/reports
docker run --rm -v ~/codekerdos/labs/0013/reports:/out --user "$(id -u):$(id -g)" \
  ubuntu:24.04 sh -c 'echo "orders today: 1290" > /out/daily-mine.txt'
ls -ln ~/codekerdos/labs/0013/reports
```

**🔍 What you see:** the first file belongs to **root**, because the container ran as root (`uid=0`), and
Linux stores the **number**, not the name. You can read it, but editing or deleting it needs `sudo`. The
second run used `--user` with **your** user and group IDs, so the file belongs to you.

> 💡 This is the most common bind-mount surprise: "permission denied" on files a container created, or
> a non-root container that can't write to a host folder. Match the **user IDs** on both sides.

✅ **Checkpoint:** `daily.txt` owned by `root`, `daily-mine.txt` owned by your user ID (usually `1000`).

---

### 🚀 Step 5 — `-v` vs `--mount`, and Why `/mnt/c` Is Slow  ·  *stretch*

```bash
docker run --rm -v ~/codekerdos/labs/0013/does-not-exist:/data ubuntu:24.04 ls -la /data
ls -ld ~/codekerdos/labs/0013/does-not-exist
docker run --rm --mount type=bind,src="$HOME/codekerdos/labs/0013/also-missing",dst=/data ubuntu:24.04 ls /data
```

**🔍 What it means:** `-v` quietly **created** an empty, root-owned folder. `--mount` refused:
`bind source path does not exist`. For WSL users: a bind mount from `/mnt/c/...` (your Windows drive)
goes through a translation layer and is many times slower, with odd permissions. Keep mounted folders in
`~` on the Linux disk.

```bash
sudo rmdir ~/codekerdos/labs/0013/does-not-exist
```

✅ **Checkpoint:** the first folder exists (owned by root); the `--mount` run fails with
`bind source path does not exist`.

---

## 🧪 Fix-it: The Preview Is Blank  ·  ~7 min

> 🎫 **Incident OB-502:** "A teammate started a second preview on port 8081 from their notes. Nginx
> answers **403 Forbidden**, but the container is Up and the page exists on the laptop."

```bash
docker run -d --name ob-dev-site-2 -p 8081:80 -v ~/codekerdos/labs/0013/stie:/usr/share/nginx/html:ro nginx:1.30-alpine
curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://localhost:8081
```

1. What does the container see in `/usr/share/nginx/html`? (`docker exec ob-dev-site-2 ls -la /usr/share/nginx/html`)
2. Compare the mount's **Source** (`docker inspect`) with the real folder. What happened?
3. Fix it (recreate the container, using `--mount` so a typo can't happen silently again) and prove
   `http://localhost:8081` serves the page. Remove the wrongly created folder with `sudo rmdir`.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. ```bash
   docker exec ob-dev-site-2 ls -la /usr/share/nginx/html
   ```
   The folder is **empty** (only `.` and `..`), so Nginx has no `index.html`: `403 Forbidden`.
2. ```bash
   docker inspect ob-dev-site-2 --format '{{range .Mounts}}{{.Source}}{{end}}'
   ```
   It prints `…/labs/0013/stie`, not `…/site`. `-v` silently **created** an empty `stie` folder (owned by
   root) and mounted it.
3. Recreate it with `--mount`, which refuses a missing folder, and remove the stray folder:
   ```bash
   docker rm -f ob-dev-site-2
   docker run -d --name ob-dev-site-2 -p 8081:80 \
     --mount type=bind,src="$HOME/codekerdos/labs/0013/site",dst=/usr/share/nginx/html,readonly \
     nginx:1.30-alpine
   curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://localhost:8081
   sudo rmdir ~/codekerdos/labs/0013/stie
   ```
   `curl` prints `HTTP 200`.

</details>

```bash
cat > ~/codekerdos/labs/0013/incident.md <<'EOF'
Symptom: <what you saw: the exact error or status>
Cause:   <why it happened, with your evidence>
Fix:     <what you did, and how you proved it works>
EOF
code ~/codekerdos/labs/0013/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0013/incident.md <<'EOF'
Symptom: ob-dev-site-2 was Up but http://localhost:8081 returned 403 Forbidden; /usr/share/nginx/html inside the container was empty
Cause:   the -v path had a typo (stie instead of site); -v silently created an empty root-owned ~/codekerdos/labs/0013/stie folder and mounted it, so Nginx had no index.html (Mounts Source showed /labs/0013/stie)
Fix:     recreated ob-dev-site-2 with --mount type=bind,src=$HOME/codekerdos/labs/0013/site,dst=/usr/share/nginx/html,readonly (it errors on a missing path), curl shows HTTP 200, and removed the stie folder with sudo rmdir
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0013/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Bind mounts are for **development** and for a few host files (a config file, a TLS certificate),
  always `readonly` where possible.
- Application data goes into **volumes** (lab 0014), application code into **images**.
- Scripts use `--mount` (or Compose's long syntax) so a wrong path fails instead of mounting nothing.
- Containers that write to bind mounts run with matching user IDs; never "fix" permissions with
  `chmod 777`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0013
cat > ~/codekerdos/labs/0013/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0013 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0013/verify-result.txt for submission.
set -u
LAB=0013; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line()  { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {   # check <points> <core|stretch> <description> <hint> <function>
  local pts=$1 kind=$2 desc=$3 hint=$4 fn=$5
  if [ "$kind" = stretch ]; then SMAX=$((SMAX + pts)); desc="🚀 $desc"; else MAX=$((MAX + pts)); fi
  if "$fn" >/dev/null 2>&1; then
    if [ "$kind" = stretch ]; then SSCORE=$((SSCORE + pts)); else SCORE=$((SCORE + pts)); fi
    line "$(printf '✅ %-52s %3s/%-3s' "$desc" "$pts" "$pts")"
  else
    line "$(printf '❌ %-52s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"
  fi
}
ci() { docker inspect --format "$2" "$1" 2>/dev/null; }
c_incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$DIR/incident.md")" -ge 3 ]; }
c_running()  { [ "$(ci ob-dev-site '{{.State.Status}}')" = running ]; }
c_bindro()   { ci ob-dev-site '{{range .Mounts}}{{.Type}}:{{.Destination}}:{{.RW}} {{end}}' | grep -q 'bind:/usr/share/nginx/html:false'; }
c_source()   { ci ob-dev-site '{{range .Mounts}}{{.Source}}{{end}}' | grep -q '/labs/0013/site$'; }
c_live()     { curl -fsS --max-time 5 http://localhost:8080 | grep -q 'Draft 2'; }
c_noevil()   { [ ! -e "$DIR/site/evil.html" ] && grep -q 'Orbit Bazaar' "$DIR/site/index.html"; }
c_owner()    { [ "$(stat -c %u "$DIR/reports/daily.txt")" = 0 ] && [ "$(stat -c %u "$DIR/reports/daily-mine.txt")" = "$(id -u)" ]; }
c_fixed()    { curl -fsS --max-time 5 http://localhost:8081 | grep -q 'Orbit Bazaar' && ci ob-dev-site-2 '{{range .Mounts}}{{.Source}}{{end}}' | grep -q '/labs/0013/site$'; }
c_nostie()   { [ ! -e "$DIR/stie" ]; }
c_mounterr() { [ ! -e "$DIR/also-missing" ] && [ ! -e "$DIR/does-not-exist" ]; }
NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
check 15 core    "ob-dev-site is running"                         "Step 1" c_running
check 15 core    "Bind mount is read-only"                        "Step 1: --mount …,readonly" c_bindro
check 5  core    "Mount source is ~/codekerdos/labs/0013/site"               "Step 1: src=\$HOME/codekerdos/labs/0013/site" c_source
check 10 core    "Host edit is live (Draft 2)"                    "Step 2" c_live
check 5  core    "Container couldn't write into the site folder"  "Step 3 — nothing should be created" c_noevil
check 15 core    "Ownership: root file and your own file"         "Step 4: second run with --user \$(id -u):\$(id -g)" c_owner
check 15 core    "Fix-it: localhost:8081 serves the real page"    "Fix-it: recreate ob-dev-site-2 with the correct source" c_fixed
check 5  core    "The wrong 'stie' folder was removed"            "Fix-it: sudo rmdir ~/codekerdos/labs/0013/stie" c_nostie
check 15 core    "incident.md has Symptom, Cause and Fix"         "Fix-it: fill in all three lines" c_incident
check 10 stretch "-v vs --mount explored and cleaned"             "Step 5, including sudo rmdir" c_mounterr
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0013/verify.sh.tmp ~/codekerdos/labs/0013/verify.sh && chmod +x ~/codekerdos/labs/0013/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0013/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0013/verify.sh
```

| Check | Points |
|---|---|
| Running, read-only, right source, live edit, no writes | 50 |
| File ownership understood | 15 |
| Fix-it fixed and cleaned · `incident.md` | 35 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `bind source path does not exist` | Typo, or `~` inside `--mount` (it isn't expanded there) | Use `$HOME/...` in `--mount`; check with `ls` |
| `403 Forbidden` | Mounted folder is empty or has no `index.html` | `docker exec <c> ls /usr/share/nginx/html` |
| `Permission denied` editing a file in the folder | The file was created by root in a container | `sudo chown $USER: <file>`; next time use `--user` |
| Changes don't show up | Browser cache, or you edited a different folder | Ctrl+F5; compare `docker inspect` Source with your path |
| Very slow, or files look owned by root on `/mnt/c` | Bind mount from the Windows drive | Keep files in `~/codekerdos/labs` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** `verify.sh`:

```bash
docker rm -f ob-dev-site ob-dev-site-2 2>/dev/null
sudo rm -f ~/codekerdos/labs/0013/reports/daily.txt; true
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A bind mount shows a host folder you choose inside the container: edits are live both ways.
- Add `readonly` (or `:ro`) whenever the container only needs to read.
- `--mount` fails on a missing path; `-v` silently creates an empty root-owned folder.
- Files keep **numeric** owners: a root container creates root-owned files on your disk; use `--user`.
- Bind mounts are for development and host config; data goes into volumes, code into images.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Storage overview](https://docs.docker.com/engine/storage/) · [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [`--mount` vs `-v`](https://docs.docker.com/engine/storage/bind-mounts/#options-for---mount)
- [WSL: file system performance](https://learn.microsoft.com/windows/wsl/filesystems#file-storage-and-performance-across-file-systems)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0014 — Volumes and a Database Backup You Actually Restore](0014-volumes-database-backup.md)
