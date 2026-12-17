# 0015 — tmpfs Mounts and Read-Only Containers

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Intermediate | 5 · Storage | ⭐ Core 20 min · 🚀 Stretch 5 min | 🟢 Free | Docker Engine 29, `nginx:1.30-alpine`, `alpine:3.24` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

A **tmpfs** mount is a folder that lives in **memory**. It's fast, it never touches the disk, and it
disappears when the container stops. That makes it the right place for:

| Use | Why tmpfs |
|---|---|
| Temporary files and caches | Fast, and cleaned up automatically |
| Writable folders in a **read-only** container | The app can write where it must, and nowhere else |
| Short-lived secrets (decrypted keys, tokens) | Never written to disk, so never in a backup or a disk image |

Two rules: a tmpfs always gets a **size limit** (it uses RAM, and an unlimited one could eat the host's
memory), and **nothing in it survives** a stop.

### Your scenario

> 🎫 **Ticket OB-505 · from the security team:** "The image-resizer writes temporary thumbnails to
> `/cache`. Today they land on disk inside the container and pile up. Move them to memory, cap the size,
> and lock the rest of the container's filesystem."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Create tmpfs mounts with `--tmpfs` and `--mount type=tmpfs`, with a size limit
- Prove tmpfs data lives in memory and disappears on stop
- Combine `--read-only` with tmpfs folders
- Diagnose "No space left on device" in a tmpfs

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0006](../../level-1-beginner/session-02-lifecycle-production-run/0006-production-docker-run.md) seen | You've used `--read-only` once |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

```bash
mkdir -p ~/codekerdos/labs/0015 && cd ~/codekerdos/labs/0015
docker rm -f ob-resizer ob-resizer-ro ob-resizer-big 2>/dev/null; true
docker pull -q alpine:3.24; docker pull -q nginx:1.30-alpine
```

---

### ⭐ Step 1 — A tmpfs With a Size Limit

```bash
docker run -d --name ob-resizer \
  --mount type=tmpfs,dst=/cache,tmpfs-size=32m,tmpfs-mode=1777 \
  alpine:3.24 sleep infinity
docker exec ob-resizer df -h /cache
docker exec ob-resizer mount | grep /cache
docker inspect ob-resizer --format '{{range .Mounts}}{{.Type}} → {{.Destination}}{{end}}'
```

**🔍 What it shows:** `df` reports a **32 MB** filesystem of type `tmpfs` at `/cache`. `tmpfs-mode=1777`
makes it writable for every user (like `/tmp`). The short form `--tmpfs /cache:rw,size=32m` does the same.

✅ **Checkpoint:** `tmpfs  32.0M  0  32.0M  0% /cache`, and `tmpfs → /cache`.

---

### ⭐ Step 2 — Fast, and Gone After a Stop

```bash
docker exec ob-resizer sh -c 'dd if=/dev/zero of=/cache/thumb-001.jpg bs=1M count=5 2>/dev/null; ls -lh /cache; df -h /cache'
docker exec ob-resizer sh -c 'echo "kept" > /root/on-disk.txt'
docker restart ob-resizer
docker exec ob-resizer ls -la /cache
docker exec ob-resizer cat /root/on-disk.txt
```

**🔍 What happened:** after the restart `/cache` is **empty**: tmpfs lives in memory and is thrown away
when the container stops. The file in `/root` (the container's writable layer, on disk) survived the
restart. It would only disappear with `docker rm`.

✅ **Checkpoint:** 5 MB used before the restart; empty `/cache` after; `kept` from the on-disk file.

---

### ⭐ Step 3 — Read-Only Container, Writable Only Where Needed

```bash
docker run -d --name ob-resizer-ro --read-only \
  --tmpfs /cache:rw,size=32m,mode=1777 \
  --tmpfs /tmp:rw,size=8m \
  alpine:3.24 sleep infinity
docker exec ob-resizer-ro sh -c 'echo ok > /cache/a.jpg && echo "cache: writable"'
docker exec ob-resizer-ro sh -c 'echo ok > /tmp/x && echo "tmp: writable"'
docker exec ob-resizer-ro sh -c 'echo evil > /etc/evil.conf' ; echo "exit: $?"
docker exec ob-resizer-ro sh -c 'echo evil > /usr/bin/evil' ; echo "exit: $?"
```

**🔍 What it means:** with `--read-only`, an attacker (or a bug) can't drop files into `/etc` or
`/usr/bin`, can't change the app's code, and can't fill the disk. The app still gets exactly the two small
writable folders it needs. This is the pattern you used for Nginx in lab 0006.

✅ **Checkpoint:** `cache: writable`, `tmp: writable`, then two `Read-only file system` errors with
non-zero exit codes.

Ticket OB-505 is done. Keep `ob-resizer-ro` running for `verify.sh`.

---

### 🚀 Step 4 — Where tmpfs Memory Is Counted  ·  *stretch*

```bash
docker run -d --name ob-resizer-mem --memory 64m --memory-swap 64m \
  --tmpfs /cache:rw,size=128m alpine:3.24 sleep infinity
docker exec ob-resizer-mem sh -c 'dd if=/dev/zero of=/cache/big bs=1M count=100 2>&1 | tail -1'; echo "exit: $?"
docker inspect ob-resizer-mem --format 'OOMKilled={{.State.OOMKilled}} Status={{.State.Status}}'
docker rm -f ob-resizer-mem
```

**🔍 What it means:** files in a tmpfs use the **container's** memory allowance. A 128 MB tmpfs in a 64 MB
container can't actually be filled: writing stops (or the process is killed) when the memory limit is
reached. Size tmpfs mounts to fit **inside** the container's memory limit.

---

## 🧪 Fix-it: "No Space Left on Device"  ·  ~5 min

> 🎫 **Incident OB-506:** "The resizer crashes on big product photos with *No space left on device*. The
> laptop has 40 GB free. The disk can't be full!"

```bash
docker run -d --name ob-resizer-big --read-only --tmpfs /cache:rw,size=16m,mode=1777 alpine:3.24 sleep infinity
docker exec ob-resizer-big sh -c 'dd if=/dev/zero of=/cache/photo-raw.tif bs=1M count=40'; echo "exit: $?"
```

1. Which filesystem is full? Prove it with `df`.
2. Why doesn't the laptop's free disk space help?
3. Recreate `ob-resizer-big` so a 40 MB photo fits in `/cache` (keep it read-only, keep a size limit), and
   prove it.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. ```bash
   docker exec ob-resizer-big df -h /cache
   ```
   `/cache` is a `tmpfs` of **16.0M**, `100%` used; `dd` stopped with `No space left on device`.
2. A tmpfs lives in **memory** with a fixed size. The host's disk isn't involved, so its 40 GB don't help.
3. Recreate it with a bigger tmpfs that still has a limit:
   ```bash
   docker rm -f ob-resizer-big
   docker run -d --name ob-resizer-big --read-only --tmpfs /cache:rw,size=64m,mode=1777 alpine:3.24 sleep infinity
   docker exec ob-resizer-big sh -c 'dd if=/dev/zero of=/cache/photo-raw.tif bs=1M count=40'; echo "exit: $?"
   docker exec ob-resizer-big df -h /cache
   ```
   `exit: 0`, and `/cache` shows 64M with about 40M used. (Files that must survive restarts, or are really
   large, belong in a **volume**.)

</details>

```bash
cat > ~/codekerdos/labs/0015/incident.md <<'EOF'
Symptom: <what you saw: the exact error or status>
Cause:   <why it happened, with your evidence>
Fix:     <what you did, and how you proved it works>
EOF
code ~/codekerdos/labs/0015/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0015/incident.md <<'EOF'
Symptom: dd of a 40 MB photo into /cache in ob-resizer-big failed with "No space left on device" although the laptop had 40 GB free
Cause:   /cache is a tmpfs limited to size=16m: it lives in memory with a fixed size, so the host disk is not used; df -h /cache showed 16.0M at 100%
Fix:     recreated ob-resizer-big with --read-only --tmpfs /cache:rw,size=64m,mode=1777; the 40 MB dd now exits 0 and df -h /cache shows 64M
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0015/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Production containers run **`--read-only`** with small, sized tmpfs folders for the few paths the app
  writes to (`/tmp`, caches, PID files).
- tmpfs sizes fit inside the container's memory limit; anything big or persistent goes into a volume.
- Secrets that must exist as files at runtime are placed in memory-backed paths (Compose and Kubernetes
  secrets do this for you).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0015
cat > ~/codekerdos/labs/0015/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0015 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0015/verify-result.txt for submission.
set -u
LAB=0015; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
tmpfs_of() { ci "$1" '{{range $k, $v := .HostConfig.Tmpfs}}{{$k}}={{$v}} {{end}}{{range .HostConfig.Mounts}}{{if eq .Type "tmpfs"}}{{.Target}}=size:{{.TmpfsOptions.SizeBytes}} {{end}}{{end}}'; }
c_tmpfs()    { tmpfs_of ob-resizer | grep -Eq '/cache=size:33554432|/cache=.*size=32m'; }
c_rorun()    { [ "$(ci ob-resizer-ro '{{.State.Status}}')" = running ] && [ "$(ci ob-resizer-ro '{{.HostConfig.ReadonlyRootfs}}')" = true ]; }
c_rotmpfs()  { tmpfs_of ob-resizer-ro | grep -q '/cache=' && tmpfs_of ob-resizer-ro | grep -q '/tmp='; }
c_blocked()  { ! docker exec ob-resizer-ro sh -c 'echo x > /etc/verify-test' ; }
c_cachew()   { docker exec ob-resizer-ro sh -c 'echo x > /cache/verify-test && rm /cache/verify-test'; }
c_bigfix()   { [ "$(ci ob-resizer-big '{{.HostConfig.ReadonlyRootfs}}')" = true ] && docker exec ob-resizer-big sh -c 'dd if=/dev/zero of=/cache/verify.tif bs=1M count=40 2>/dev/null && rm /cache/verify.tif'; }
c_biglimit() { tmpfs_of ob-resizer-big | grep -Eq 'size'; }
NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
check 15 core    "ob-resizer has a 32 MB tmpfs at /cache"         "Step 1: --mount type=tmpfs,dst=/cache,tmpfs-size=32m" c_tmpfs
check 15 core    "ob-resizer-ro runs with a read-only root"       "Step 3: --read-only" c_rorun
check 10 core    "ob-resizer-ro has tmpfs /cache and /tmp"        "Step 3: two --tmpfs flags" c_rotmpfs
check 10 core    "Writes to /etc are blocked"                     "Step 3: --read-only" c_blocked
check 10 core    "Writes to /cache still work"                    "Step 3: --tmpfs /cache:rw,…,mode=1777" c_cachew
check 15 core    "Fix-it: a 40 MB photo fits, still read-only"    "Fix-it: recreate with a bigger tmpfs" c_bigfix
check 5  core    "Fix-it: the tmpfs still has a size limit"       "Fix-it: keep size=…" c_biglimit
check 20 core    "incident.md has Symptom, Cause and Fix"         "Fix-it: fill in all three lines" c_incident
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0015/verify.sh.tmp ~/codekerdos/labs/0015/verify.sh && chmod +x ~/codekerdos/labs/0015/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0015/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0015/verify.sh
```

| Check | Points |
|---|---|
| Sized tmpfs | 15 |
| Read-only container with tmpfs folders, writes blocked/allowed correctly | 45 |
| Fix-it · `incident.md` | 40 |
| **Pass mark** | **70 of the 100 core points** |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `invalid mount config for type "tmpfs"` | Option name typo | `--mount type=tmpfs,dst=/cache,tmpfs-size=32m` (or `--tmpfs /cache:size=32m`) |
| `Permission denied` writing to the tmpfs as non-root | Default mode is root-only | Add `mode=1777` (or the app's user ID) |
| App crashes with `Read-only file system` | A path it writes to has no tmpfs | Find the path in the error and add a sized `--tmpfs` for it |
| Data missing after restart | That's tmpfs: memory only | Use a volume for data that must survive |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** `verify.sh`:

```bash
docker rm -f ob-resizer ob-resizer-ro ob-resizer-big ob-resizer-mem 2>/dev/null; true
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- tmpfs = memory-backed folder: fast, never on disk, **gone on stop**.
- Always give a tmpfs a **size**, and keep it inside the container's memory limit.
- `--read-only` + small tmpfs folders = the app can write only where it must.
- "No space left on device" inside a container may mean a full **tmpfs**, not a full disk: check `df`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [tmpfs mounts](https://docs.docker.com/engine/storage/tmpfs/)
- [`docker run --read-only`](https://docs.docker.com/reference/cli/docker/container/run/#read-only)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 5 notes](notes-session-05.md) · [Session 5 quiz](quiz-session-05.md)
