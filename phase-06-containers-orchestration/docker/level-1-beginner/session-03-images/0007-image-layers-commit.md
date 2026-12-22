# 0007 — Inside an Image: Layers, `docker diff` and `docker commit`

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 1 · Beginner | 3 · Images | ⭐ Core 30 min · 🚀 Stretch 10 min | 🟢 Free | Docker Engine 29, `ubuntu:24.04`, `nginx:1.30-alpine`, `sha256sum` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

You've used images for two sessions. Now you open one up. An image isn't one big file: it's a **stack of
read-only layers**, each holding the files one step added. A container adds one thin **writable layer**
on top. That's why 20 containers from one image start in a second and use almost no extra disk.

![An image is a stack of read-only layers; a container adds a thin writable layer; docker diff lists changes in the writable layer; docker commit freezes that layer into a new image layer](images/0007-layers.svg)

There are two ways to make your own image:

| Way | How | Used in production? |
|---|---|---|
| **`docker commit`** | Change a running container by hand, then freeze it into an image | ❌ No: there's no recipe, and it captures everything, including junk and secrets |
| **Dockerfile** | Write the steps in a file; `docker build` runs them | ✅ Yes, always (lab [0008](0008-first-dockerfile.md)) |

Today you'll use `commit` once, so you **understand** layers and **know why** teams don't use it.

### Your scenario

> 🎫 **Ticket OB-301 · from the support team:** "We need a small 'toolbox' image with `curl` and a
> welcome note, so on-call engineers can test our APIs from inside the network. Make one quickly, and
> tell us if *quickly* is good enough for production."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Read an image's layers, size, default command and platform
- See a container's changes with `docker diff`
- Create an image from a container with `docker commit`
- Explain four reasons `commit` is not used for production images
- Move an image without a registry with `docker save` / `docker load` (stretch)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Session 2 done | You can read `docker inspect` output |
| Internet | `apt-get` inside the container downloads `curl` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

```bash
mkdir -p ~/codekerdos/labs/0007 && cd ~/codekerdos/labs/0007
docker rm -f ob-toolbox-build ob-leaky 2>/dev/null
docker image rm ob/toolbox:commit-1 ob/toolbox:commit-2 ob/toolbox:leaky 2>/dev/null; true
docker pull -q ubuntu:24.04; docker pull -q nginx:1.30-alpine
```

---

### ⭐ Step 1 — Read an Image

```bash
docker image history nginx:1.30-alpine --format 'table {{.CreatedBy}}\t{{.Size}}' | cut -c1-100
docker image inspect nginx:1.30-alpine --format 'Layers: {{len .RootFS.Layers}}'
docker image inspect nginx:1.30-alpine --format 'OS={{.Os}} Arch={{.Architecture}}'
docker image inspect nginx:1.30-alpine --format 'Cmd={{json .Config.Cmd}}  Entrypoint={{json .Config.Entrypoint}}'
docker image inspect nginx:1.30-alpine --format 'ExposedPorts={{json .Config.ExposedPorts}}  StopSignal={{.Config.StopSignal}}'
```

**🔍 What you see**

- `history` lists the steps that built the image, **newest first**, with the size each added. Steps
  with size `0B` (`CMD`, `ENV`, `EXPOSE`, …) only change **settings**, not files.
- `RootFS.Layers` is the list of file layers. Each is identified by a **digest** (a fingerprint of its
  content).
- `Cmd` and `Entrypoint` are what runs when a container starts with no command of its own.
- `StopSignal` is the signal `docker stop` sends. Nginx uses `SIGQUIT` ("finish open requests, then
  stop"); that's why it stopped with exit 0 in Session 2.

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| History | An Alpine base (`ADD alpine-minirootfs…`) at the bottom, Nginx install steps above it |
| Layers | A small number (about 7–9) |
| Command | `Cmd=["nginx","-g","daemon off;"]` and `Entrypoint=["/docker-entrypoint.sh"]` |
| Ports | `{"80/tcp":{}}`, `StopSignal=SIGQUIT` |

---

### ⭐ Step 2 — Change a Container by Hand

```bash
docker rm -f ob-toolbox-build 2>/dev/null; true
docker run --name ob-toolbox-build ubuntu:24.04 bash -c '
  apt-get update &&
  apt-get install -y --no-install-recommends curl ca-certificates &&
  mkdir -p /opt/orbit &&
  echo "Orbit Bazaar on-call toolbox. Try: curl -I https://example.com" > /opt/orbit/motd.txt'
docker diff ob-toolbox-build | head -20
docker diff ob-toolbox-build | grep -E 'motd.txt$|/usr/bin/curl$'
docker diff ob-toolbox-build | wc -l
```

**🔍 What happened:** the container installed `curl` and wrote a note, then exited (its command
finished). The changes live in its **writable layer**. `docker diff` lists them:

| Letter | Meaning |
|---|---|
| `A` | **A**dded file or folder |
| `C` | **C**hanged |
| `D` | **D**eleted |

✅ **Checkpoint:** the first 20 lines are mostly under `/etc` (the list is sorted by path, and the new
certificates in `/etc/ssl/certs` come first); the `grep` finds `A /opt/orbit/motd.txt` and `A /usr/bin/curl`;
several hundred lines in total (many under `/etc/ssl/certs` and `/var/lib/apt/lists`).

---

### ⭐ Step 3 — Freeze It With `docker commit`

```bash
docker commit -m "toolbox: curl + motd" ob-toolbox-build ob/toolbox:commit-1
docker run --rm ob/toolbox:commit-1 cat /opt/orbit/motd.txt
docker run --rm ob/toolbox:commit-1 curl --version | head -1
docker image history ob/toolbox:commit-1 --format 'table {{.CreatedBy}}\t{{.Size}}\t{{.Comment}}' | head -3
docker image ls --format 'table {{.Repository}}:{{.Tag}}\t{{.Size}}' | grep -E 'ubuntu:24.04|ob/toolbox'
```

**🔍 What happened:** `docker commit` copied the container's writable layer into a **new image layer**
on top of `ubuntu:24.04`. The image works. But look at its history: the new layer says only
`bash -c apt-get update && …` (the command the container happened to run) and is **tens of MB**.

✅ **Checkpoint:** the note prints, `curl 8.x …` prints, and `ob/toolbox:commit-1` is noticeably larger
than `ubuntu:24.04`.

---

### ⭐ Step 4 — Why `commit` Isn't Used in Production

```bash
docker run --rm ob/toolbox:commit-1 sh -c 'du -sh /var/lib/apt/lists; ls /var/lib/apt/lists | wc -l'
```

**🔍 What you see:** the package lists that `apt-get update` downloaded are **still in the image**:
tens of MB nobody needs. A Dockerfile cleans them in the same step (lab 0008). Now the bigger
problems:

| Problem | What it means in real life |
|---|---|
| **No recipe** | Nobody can see or review how the image was made. Next month, nobody can rebuild it |
| **Can't patch** | When a security fix for `ubuntu:24.04` comes out, you can't "rebuild": you must redo everything by hand |
| **Captures junk** | Caches, temp files, logs… everything in the writable layer |
| **Captures secrets** | Passwords typed into a shell, tokens in files: frozen into every copy (see the Fix-it) |

> 💡 `docker commit` is still handy for one thing: **saving evidence** from a broken container for
> later investigation, without touching production images.

Make one small improvement with `--change`, which sets settings while committing:

```bash
docker commit --change 'CMD ["cat", "/opt/orbit/motd.txt"]' ob-toolbox-build ob/toolbox:commit-2
docker run --rm ob/toolbox:commit-2
```

✅ **Checkpoint:** `du` shows tens of MB of apt lists; `ob/toolbox:commit-2` prints the note with no command.

Ticket OB-301 is done. Your answer to "is quickly good enough?" goes into the evidence file:

```bash
cat > ~/codekerdos/labs/0007/answer.md <<'EOF'
Is docker commit good enough for production? <yes/no>
Because: <two reasons in your own words>
EOF
code ~/codekerdos/labs/0007/answer.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>answer.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0007/answer.md <<'EOF'
Is docker commit good enough for production? no
Because: nobody can see or repeat how a committed image was made (no Dockerfile to review, rebuild or update with security fixes), and everything left in the container goes into the image for good: caches, apt lists, shell history and secrets.
EOF
grep -ciE '^(Is docker commit|Because:)' ~/codekerdos/labs/0007/answer.md
```

The last command must print `2`.

</details>

---

### 🚀 Step 5 — Ship an Image Without a Registry  ·  *stretch*

> 🎫 **Ticket OB-302 · from enterprise accounts:** "A hospital customer has no internet. Ship them the
> toolbox on a USB drive, in a way they can check it arrived intact."

```bash
docker save ob/toolbox:commit-2 | gzip > ~/codekerdos/labs/0007/toolbox.tar.gz
( cd ~/codekerdos/labs/0007 && sha256sum toolbox.tar.gz | tee toolbox.tar.gz.sha256 )
docker image rm ob/toolbox:commit-2
( cd ~/codekerdos/labs/0007 && sha256sum -c toolbox.tar.gz.sha256 ) && docker load -i ~/codekerdos/labs/0007/toolbox.tar.gz
docker run --rm ob/toolbox:commit-2
```

**🔍 What it does:** `docker save` writes the image (all layers and settings) into one archive.
`sha256sum` makes a checksum; on the other side, `sha256sum -c` proves the file arrived unchanged
**before** loading it. `docker load` imports it, tag included.

✅ **Checkpoint:** `toolbox.tar.gz: OK`, `Loaded image: ob/toolbox:commit-2`, then the note.

---

## 🧪 Fix-it: What's in That Image?  ·  ~7 min

> 🎫 **Incident OB-303 (security):** "A contractor left us an image, `ob/toolbox:leaky`, made with
> `docker commit`. Before anyone uses it: is anything sensitive inside?"

Create the image (this imitates what the contractor did):

```bash
docker rm -f ob-leaky 2>/dev/null; true
docker run --name ob-leaky ubuntu:24.04 bash -c '
  echo "mysql -h orders-db -u admin -pFAKE-Passw0rd-123 orders" >> /root/.bash_history
  echo "export PAYMENTS_KEY=FAKE_sk_live_000111" >> /root/.bash_history
  echo "ready" > /tmp/status'
docker commit ob-leaky ob/toolbox:leaky && docker rm ob-leaky
```

1. Find what was changed, **without** running a shell in the image. (Hint: run a throwaway container and
   look in `/root`; `docker diff` works on a container, not an image.)
2. What did you find, and why is it dangerous **even after** someone deletes the file in a later layer?
3. What must happen now? Write it down, then **delete the image**.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. Look inside with throwaway containers (no shell needed):
   ```bash
   docker run --rm ob/toolbox:leaky ls -la /root
   docker run --rm ob/toolbox:leaky cat /root/.bash_history
   ```
   `/root/.bash_history` contains `mysql -h orders-db -u admin -pFAKE-Passw0rd-123 orders` and
   `export PAYMENTS_KEY=FAKE_sk_live_000111`.
2. A database password and a payments key. Every layer of an image is kept: if a later layer deleted the
   file, the old layer would still contain it, and anyone who has the image can extract it.
3. Delete the image, treat both secrets as **leaked** and **rotate** them (change them everywhere), and build
   images only from Dockerfiles that never contain secrets:
   ```bash
   docker image rm ob/toolbox:leaky
   docker image inspect ob/toolbox:leaky >/dev/null 2>&1 || echo "✔ leaky image gone"
   ```

</details>

```bash
cat > ~/codekerdos/labs/0007/incident.md <<'EOF'
Symptom: <what you saw: the exact error or status>
Cause:   <why it happened, with your evidence>
Fix:     <what you did, and how you proved it works>
EOF
code ~/codekerdos/labs/0007/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0007/incident.md <<'EOF'
Symptom: ob/toolbox:leaky, made with docker commit, has /root/.bash_history with a database password (-pFAKE-Passw0rd-123) and export PAYMENTS_KEY=FAKE_sk_live_000111
Cause:   docker commit saves everything left in the container, shell history included; image layers are kept for ever, so deleting the file in a later layer would not remove it, and anyone with the image can read it
Fix:     deleted the image with docker image rm ob/toolbox:leaky (docker image inspect now fails), treated both secrets as leaked and rotated them, and build images only from Dockerfiles without secrets
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0007/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Every production image is built from a **Dockerfile in version control**, by a pipeline, never by
  `docker commit`.
- Package caches are removed **in the same step** that creates them, so they never land in a layer.
- Secrets never enter any layer. A secret found in an image is treated as **leaked**: rotate it.
- `docker commit` is used only to keep evidence from a broken container; that image never gets deployed.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0007
cat > ~/codekerdos/labs/0007/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0007 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0007/verify-result.txt for submission.
set -u
LAB=0007; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
c_commit1()  { docker run --rm ob/toolbox:commit-1 test -f /opt/orbit/motd.txt && docker run --rm ob/toolbox:commit-1 sh -c 'command -v curl'; }
c_parent()   { [ "$(docker image inspect ob/toolbox:commit-1 --format '{{len .RootFS.Layers}}')" -eq $(( $(docker image inspect ubuntu:24.04 --format '{{len .RootFS.Layers}}') + 1 )) ]; }
c_commit2()  { docker image inspect ob/toolbox:commit-2 --format '{{json .Config.Cmd}}' | grep -q 'motd.txt'; }
c_answer()   { grep -Eiq '^Is docker commit good enough for production\? *no' "$DIR/answer.md" && grep -Eq '^Because: *[^< ]' "$DIR/answer.md"; }
c_leakgone() { ! docker image inspect ob/toolbox:leaky; }
c_noleftover(){ ! docker inspect ob-leaky; }
c_saved()    { ( cd "$DIR" && sha256sum -c toolbox.tar.gz.sha256 ); }
NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
check 20 core    "ob/toolbox:commit-1 has curl and the motd"      "Steps 2–3" c_commit1
check 10 core    "commit-1 = ubuntu:24.04 + exactly one layer"   "Step 3: commit the ob-toolbox-build container" c_parent
check 15 core    "commit-2 default command prints the motd"      "Step 4: docker commit --change 'CMD [...]'" c_commit2
check 15 core    "answer.md: 'no', with reasons"                 "Step 4: fill in answer.md" c_answer
check 20 core    "Leaky image deleted"                           "Fix-it: docker image rm ob/toolbox:leaky" c_leakgone
check 5  core    "Helper container ob-leaky removed"             "docker rm ob-leaky" c_noleftover
check 15 core    "incident.md has Symptom, Cause and Fix"        "Fix-it: fill in all three lines" c_incident
check 10 stretch "toolbox.tar.gz saved with a valid checksum"    "Step 5" c_saved
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0007/verify.sh.tmp ~/codekerdos/labs/0007/verify.sh && chmod +x ~/codekerdos/labs/0007/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0007/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0007/verify.sh
```

| Check | Points |
|---|---|
| Committed images work, built on `ubuntu:24.04` | 45 |
| `answer.md` | 15 |
| Leaky image removed, incident written up | 40 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0007/verify-result.txt`
2. `~/codekerdos/labs/0007/answer.md` and `~/codekerdos/labs/0007/incident.md`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `apt-get update` fails: `Temporary failure resolving` | No DNS inside containers (VPN or company network) | Try without VPN; see [0000 Troubleshooting](../../../../orientation/session-00-orientation/0000-pre-class-setup-wsl2.md) |
| `Error response from daemon: No such container: ob-toolbox-build` | Step 2 container removed or named differently | Run Step 2 again |
| `Conflict. The container name "/ob-toolbox-build" is already in use` | An old copy of the container still exists | Run the whole Step 2 block: its first line removes the old copy |
| `docker diff` prints nothing | You ran it on an **image** name | `docker diff` needs a **container** |
| `invalid reference format` with `--change` | Quotes got lost when copying | Copy the whole line again: single quotes outside, double quotes inside |
| `sha256sum: WARNING: 1 computed checksum did NOT match` | The archive changed after the checksum | Save again; never edit the `.tar.gz` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** `verify.sh`:

```bash
docker rm -f ob-toolbox-build 2>/dev/null; true
```

Keep `ob/toolbox:commit-1`: lab 0008 compares it with a Dockerfile-built image.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- An image is a stack of **read-only layers**; a container adds one **writable layer**.
- `docker image history` and `docker image inspect` show how an image was made and what it runs.
- `docker diff` lists a container's changes: `A` added, `C` changed, `D` deleted.
- `docker commit` works, but has **no recipe**, can't be **patched**, and captures **junk and secrets**.
  Production images come from **Dockerfiles**.
- A secret that reached an image is **leaked**: delete the image and rotate the secret.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [What is an image?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-an-image/) · [Image layers](https://docs.docker.com/get-started/docker-concepts/building-images/understanding-image-layers/)
- [`docker commit`](https://docs.docker.com/reference/cli/docker/container/commit/) · [`docker diff`](https://docs.docker.com/reference/cli/docker/container/diff/) · [`docker image history`](https://docs.docker.com/reference/cli/docker/image/history/)
- [`docker save`](https://docs.docker.com/reference/cli/docker/image/save/) · [`docker load`](https://docs.docker.com/reference/cli/docker/image/load/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0008 — Your First Dockerfile](0008-first-dockerfile.md)