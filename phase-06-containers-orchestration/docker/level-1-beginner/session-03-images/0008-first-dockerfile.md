# 0008 — Your First Dockerfile

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 1 · Beginner | 3 · Images | ⭐ Core 35 min · 🚀 Stretch 10 min | 🟢 Free | Docker Engine 29 (BuildKit), `nginx:1.30-alpine`, `ubuntu:24.04`, VS Code |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

A **Dockerfile** is a text file with the steps to build an image, like a recipe. `docker build` follows
it and produces the image. Because the recipe lives in a file, anyone can **read** it, **review** it in a
pull request and **rebuild** it next month when a security fix comes out. None of that is possible with
`docker commit`.

### The instructions you'll use today

| Instruction | What it does | Creates a file layer? |
|---|---|---|
| `FROM image:tag` | The base image to start from. Always first | (uses the base's layers) |
| `LABEL key="value"` | Adds information (owner, version, source) | No, settings only |
| `RUN command` | Runs a command at **build** time, e.g. install packages | ✅ Yes |
| `WORKDIR /path` | Sets (and creates) the working folder for the next steps | Small |
| `COPY src dest` | Copies files from your folder (the **build context**) into the image | ✅ Yes |
| `EXPOSE 80` | Documents which port the app listens on. **Doesn't publish it**: you still need `-p` | No |
| `CMD ["prog", "arg"]` | The default command when a container starts | No |

### The build cache

Docker remembers each step's result. On the next build, a step whose **instruction and inputs haven't
changed** is reused (`CACHED`) instead of run again. As soon as one step changes, **that step and every
step after it** run again. So: **put things that change rarely first, and things that change often last.**

![A Dockerfile's instructions become image layers; docker build sends the build context (minus .dockerignore) to the builder; unchanged steps come from the cache, a changed step and every step after it are rebuilt](images/0008-build-cache.svg)

### Your scenario

> 🎫 **Ticket OB-304 · from the platform lead:** "From now on, every image comes from a Dockerfile in
> git. Start with two: the **Orbit Bazaar site** on Nginx, and the **toolbox** from yesterday, rebuilt
> properly. Show me it's smaller and reproducible."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Write a Dockerfile with `FROM`, `LABEL`, `RUN`, `WORKDIR`, `COPY`, `EXPOSE` and `CMD`
- Build and tag images with `docker build -t name:version`
- Read the build output and use the cache on purpose
- Keep the build context small with `.dockerignore`
- Clean package caches in the same `RUN` step

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0007](0007-image-layers-commit.md) done (recommended) | You know what a layer is |
| Port 8080 free | `docker ps --filter publish=8080` lists nothing |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here: the Project Folders

```bash
mkdir -p ~/codekerdos/labs/0008/site ~/codekerdos/labs/0008/toolbox && cd ~/codekerdos/labs/0008
docker rm -f ob-site 2>/dev/null; true

cat > ~/codekerdos/labs/0008/site/index.html <<'EOF'
<!DOCTYPE html>
<html>
<head><title>Orbit Bazaar — Home</title></head>
<body style="font-family: sans-serif; text-align: center; margin-top: 15%;">
  <h1>🛒 Orbit Bazaar</h1>
  <p>Version 1.0 — built from a Dockerfile</p>
</body>
</html>
EOF
echo "Orbit Bazaar on-call toolbox. Try: curl -I https://example.com" > ~/codekerdos/labs/0008/toolbox/motd.txt
tree ~/codekerdos/labs/0008
```

---

### ⭐ Step 1 — The Site's Dockerfile

```bash
cat > ~/codekerdos/labs/0008/site/Dockerfile <<'EOF'
FROM nginx:1.30-alpine

LABEL org.opencontainers.image.title="orbit-bazaar-site" \
      org.opencontainers.image.version="1.0" \
      org.opencontainers.image.vendor="Orbit Bazaar"

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
EOF
code ~/codekerdos/labs/0008/site/Dockerfile
```

Build it, run it, test it:

```bash
cd ~/codekerdos/labs/0008/site
docker build -t ob/site:1.0 .
docker run -d --name ob-site -p 8080:80 ob/site:1.0
curl -s http://localhost:8080 | grep -o '<p>.*</p>'
```

**🔍 What the build command means**

| Part | Meaning |
|---|---|
| `-t ob/site:1.0` | **T**ag the result: repository `ob/site`, version `1.0` |
| `.` | The **build context**: the folder whose files `COPY` can use (here, the current folder) |

There's no `CMD`: the image keeps Nginx's command from `FROM`. Labels named
`org.opencontainers.image.*` are a standard that registries and scanners understand.

✅ **Checkpoint:** the build ends with `naming to docker.io/ob/site:1.0`, and `curl` prints
`<p>Version 1.0 — built from a Dockerfile</p>`.

---

### ⭐ Step 2 — Read the Result

```bash
docker image history ob/site:1.0 --format 'table {{.CreatedBy}}\t{{.Size}}' | head -5
docker image inspect ob/site:1.0 --format '{{json .Config.Labels}}' | python3 -m json.tool
diff <(docker image inspect nginx:1.30-alpine --format '{{range .RootFS.Layers}}{{println .}}{{end}}') \
     <(docker image inspect ob/site:1.0       --format '{{range .RootFS.Layers}}{{println .}}{{end}}')
```

**🔍 What you see:** the history is **readable**: every line is one Dockerfile instruction. The `diff` of
the two layer lists shows exactly **one** extra layer (your `COPY`): all Nginx layers are **shared**, not
copied. Twenty images built `FROM nginx:1.30-alpine` store the Nginx layers **once**.

✅ **Checkpoint:** `COPY index.html …` at the top of the history; your three labels; one `>` line in `diff`.

---

### ⭐ Step 3 — Change the Page, Rebuild, and Watch the Cache

```bash
sed -i 's/Version 1.0/Version 1.1/' ~/codekerdos/labs/0008/site/index.html
sed -i 's/image.version="1.0"/image.version="1.1"/' ~/codekerdos/labs/0008/site/Dockerfile
docker build -t ob/site:1.1 . 2>&1 | grep -E 'CACHED|COPY|DONE' | head -8

docker rm -f ob-site
docker run -d --name ob-site -p 8080:80 ob/site:1.1
curl -s http://localhost:8080 | grep -o '<p>.*</p>'
docker image ls ob/site
```

**🔍 What happened:** the `FROM` step came from the cache; the `COPY` step ran again because its input
file changed. You now have **two versions** side by side: `1.0` and `1.1`. To roll back, run `1.0` again.
That's why every build gets a **new version tag**.

✅ **Checkpoint:** `Version 1.1` from `curl`, and both `ob/site:1.0` and `ob/site:1.1` listed.

---

### ⭐ Step 4 — The Toolbox, Done Properly

```bash
cat > ~/codekerdos/labs/0008/toolbox/Dockerfile <<'EOF'
FROM ubuntu:24.04

LABEL org.opencontainers.image.title="orbit-bazaar-toolbox" \
      org.opencontainers.image.version="1.0"

RUN apt-get update \
 && apt-get install -y --no-install-recommends curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /opt/orbit
COPY motd.txt .

CMD ["cat", "/opt/orbit/motd.txt"]
EOF

cd ~/codekerdos/labs/0008/toolbox
docker build -t ob/toolbox:1.0 .
docker run --rm ob/toolbox:1.0
docker run --rm ob/toolbox:1.0 curl --version | head -1
docker image ls --format 'table {{.Repository}}:{{.Tag}}\t{{.Size}}' | grep -E 'ubuntu:24.04|ob/toolbox'
```

**🔍 Why it's written this way**

- `apt-get update`, `install` and `rm -rf /var/lib/apt/lists/*` are in **one** `RUN`, joined with `&&`.
  The package lists are deleted **before** the layer is saved, so they never enter the image. In three
  separate `RUN`s, the lists would stay in the first layer forever.
- `--no-install-recommends` installs only what `curl` really needs.
- `WORKDIR /opt/orbit` creates the folder and makes `COPY motd.txt .` land there.
- `CMD ["cat", …]` is the **exec form** (a JSON list). It runs the program directly as process 1, with no
  shell in between, so it gets stop signals properly (Session 4 goes deeper).

✅ **Checkpoint:** the note and `curl 8.x` print, and `ob/toolbox:1.0` is **smaller** than
`ob/toolbox:commit-1` from 0007 (if you still have it).

---

### ⭐ Step 5 — The Build Context and `.dockerignore`

`docker build` can use any file in the **build context** folder. A very common shortcut, `COPY . .`
("copy everything"), copies **all** of it into the image. Watch what happens when the folder holds a big
backup and a file with a secret:

```bash
cd ~/codekerdos/labs/0008/toolbox
dd if=/dev/zero of=old-backup.tar bs=1M count=80 2>/dev/null
echo "PAYMENTS_KEY=FAKE_sk_live_000111" > .env
printf 'FROM ubuntu:24.04\nWORKDIR /opt/orbit\nCOPY . .\n' > Dockerfile.all
docker build -f Dockerfile.all -t ob/toolbox:copy-all . 2>&1 | grep -i 'transferring context'
docker run --rm ob/toolbox:copy-all ls -la /opt/orbit
```

Now tell Docker what to leave out, and build again:

```bash
cat > ~/codekerdos/labs/0008/toolbox/.dockerignore <<'EOF'
# Never send these to the builder
.git
.env
*.tar
*.log
EOF
docker build -f Dockerfile.all -t ob/toolbox:copy-all . 2>&1 | grep -i 'transferring context'
docker run --rm ob/toolbox:copy-all ls -la /opt/orbit
```

**🔍 What happened:** without `.dockerignore`, the 80 MB backup and the `.env` file with a (fake) secret
were sent to the builder **and copied into the image**. Anyone who pulls that image can read the key.
With `.dockerignore`, those files never leave your folder. (`-f Dockerfile.all` picks a Dockerfile with
another name.)

> 💡 BuildKit only transfers the files a `COPY` actually needs, so a careful `COPY motd.txt .` was never
> at risk. But one `COPY . .` added later is enough. `.dockerignore` protects you either way: every
> project gets one on day one.

✅ **Checkpoint:** first `transferring context: 83.9MB` (about) with `.env` and `old-backup.tar` inside the
image; after `.dockerignore`, a context of a few hundred bytes and neither file inside.

Ticket OB-304 is done. Keep `ob-site` running for `verify.sh`.

---

### 🚀 Step 6 — Order Matters: a Cache-Unfriendly Dockerfile  ·  *stretch*

```bash
cd ~/codekerdos/labs/0008/toolbox
cat > Dockerfile.slow <<'EOF'
FROM ubuntu:24.04
WORKDIR /opt/orbit
COPY motd.txt .
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*
CMD ["cat", "/opt/orbit/motd.txt"]
EOF
docker build -f Dockerfile.slow -t ob/toolbox:slow . >/dev/null
echo "v2: $(date)" >> motd.txt
time docker build -f Dockerfile.slow -t ob/toolbox:slow . >/dev/null
time docker build -t ob/toolbox:1.1 . >/dev/null
```

**🔍 What you see:** in `Dockerfile.slow` the `COPY` of a file that changes often comes **before** the
slow `apt-get` step, so a one-line text change re-installs `curl` every time. In your real Dockerfile
the slow step comes first and stays cached. Same result, very different build times.

✅ **Checkpoint:** the `.slow` build takes many seconds; the normal one takes about a second.

---

## 🧪 Fix-it: "COPY failed: not found"  ·  ~7 min

> 🎫 **Incident OB-305:** "A teammate cleaned up `.dockerignore` for the site and now the build fails.
> They swear `index.html` is right there."

Create the problem:

```bash
cd ~/codekerdos/labs/0008/site
cat > .dockerignore <<'EOF'
# keep the context small
*.tar
*.html
.git
EOF
ls -l index.html
docker build -t ob/site:1.2 .
```

1. Read the error. Which step fails, and which file can't be found?
2. The file exists in the folder. Why can't the builder see it?
3. Fix `.dockerignore` (not the Dockerfile) so `ob/site:1.2` builds, and prove the page is inside:
   `docker run --rm ob/site:1.2 cat /usr/share/nginx/html/index.html | head -3`

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. The `COPY index.html /usr/share/nginx/html/index.html` step fails with an error like
   `failed to compute cache key: failed to calculate checksum of ref …: "/index.html": not found`.
2. `*.html` in `.dockerignore` removes **every** HTML file from the build context **before** the build
   starts, so the builder never receives `index.html`.
3. Remove that line, build, and prove it (block below). The build succeeds and `cat` prints the first
   lines of the page.

```bash
cd ~/codekerdos/labs/0008/site
cat > .dockerignore <<'EOF'
# keep the context small
*.tar
.git
EOF
docker build -t ob/site:1.2 .
docker run --rm ob/site:1.2 cat /usr/share/nginx/html/index.html | head -3
```

</details>

```bash
cat > ~/codekerdos/labs/0008/incident.md <<'EOF'
Symptom: <what you saw: the exact error or status>
Cause:   <why it happened, with your evidence>
Fix:     <what you did, and how you proved it works>
EOF
code ~/codekerdos/labs/0008/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0008/incident.md <<'EOF'
Symptom: docker build -t ob/site:1.2 . failed at the COPY index.html step with "/index.html": not found, although ls -l showed index.html in the folder
Cause:   the new .dockerignore had the line *.html, which removes every HTML file from the build context before the build starts, so COPY had nothing to copy
Fix:     removed *.html from .dockerignore (kept *.tar and .git), rebuilt ob/site:1.2, and docker run --rm ob/site:1.2 cat /usr/share/nginx/html/index.html shows the page
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0008/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- The Dockerfile lives **next to the code** in git; image changes are reviewed like code changes.
- Every build gets a **unique, never-reused version tag** (`1.4.2`, or the git commit), so any version can
  be redeployed or rolled back.
- Package caches are cleaned in the **same** `RUN`; steps are ordered from least to most frequently changing.
- Every repository has a `.dockerignore` that excludes `.git`, local env files, logs and build output.
- Images carry `org.opencontainers.image.*` labels: source, version, revision.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0008
cat > ~/codekerdos/labs/0008/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0008 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0008/verify-result.txt for submission.
set -u
LAB=0008; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
c_site10()   { docker image inspect ob/site:1.0 --format '{{index .Config.Labels "org.opencontainers.image.version"}}' | grep -qx '1.0'; }
c_site11()   { docker run --rm ob/site:1.1 cat /usr/share/nginx/html/index.html | grep -q 'Version 1.1'; }
c_running()  { [ "$(ci ob-site '{{.Config.Image}}')" = "ob/site:1.1" ] && curl -fsS --max-time 5 http://localhost:8080 | grep -q 'Version 1.1'; }
c_toolbox()  { docker run --rm ob/toolbox:1.0 | grep -q 'Orbit Bazaar on-call toolbox'; }
c_curl()     { docker run --rm ob/toolbox:1.0 curl --version; }
c_nolists()  { [ "$(docker run --rm ob/toolbox:1.0 sh -c 'ls /var/lib/apt/lists 2>/dev/null | grep -vc -e partial -e lock')" -eq 0 ]; }
c_execform() { docker image inspect ob/toolbox:1.0 --format '{{json .Config.Cmd}}' | grep -q '^\["cat"'; }
c_ignore()   { grep -qx '.env' "$DIR/toolbox/.dockerignore" && grep -q '\*.tar' "$DIR/toolbox/.dockerignore"; }
c_copyall()  { docker image inspect ob/toolbox:copy-all && ! docker run --rm ob/toolbox:copy-all ls -a /opt/orbit | grep -Eq '^\.env$|old-backup\.tar'; }
c_fixed()    { docker run --rm ob/site:1.2 cat /usr/share/nginx/html/index.html | grep -q 'Orbit Bazaar' && ! grep -qx '\*.html' "$DIR/site/.dockerignore"; }
c_slow()     { docker image inspect ob/toolbox:slow; }
NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
check 10 core    "ob/site:1.0 built with OCI version label"       "Step 1" c_site10
check 10 core    "ob/site:1.1 contains Version 1.1"               "Step 3" c_site11
check 10 core    "ob-site runs ob/site:1.1 on port 8080"          "Step 3: docker run -d --name ob-site -p 8080:80 ob/site:1.1" c_running
check 10 core    "ob/toolbox:1.0 prints the motd by default"      "Step 4: CMD [\"cat\", \"/opt/orbit/motd.txt\"]" c_toolbox
check 5  core    "ob/toolbox:1.0 has curl"                        "Step 4: apt-get install curl" c_curl
check 15 core    "No apt package lists left in the image"         "Step 4: rm -rf /var/lib/apt/lists/* in the SAME RUN" c_nolists
check 5  core    "CMD uses the exec form"                         "Step 4: CMD [\"cat\", …]" c_execform
check 5  core    ".dockerignore excludes .env and *.tar"          "Step 5" c_ignore
check 5  core    "copy-all image has no .env or backup inside"    "Step 5: rebuild Dockerfile.all after adding .dockerignore" c_copyall
check 15 core    "ob/site:1.2 builds and contains the page"       "Fix-it: remove *.html from site/.dockerignore" c_fixed
check 10 core    "incident.md has Symptom, Cause and Fix"         "Fix-it: fill in all three lines" c_incident
check 10 stretch "Cache-unfriendly image built for comparison"    "Step 6" c_slow
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0008/verify.sh.tmp ~/codekerdos/labs/0008/verify.sh && chmod +x ~/codekerdos/labs/0008/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0008/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0008/verify.sh
```

| Check | Points |
|---|---|
| Site images 1.0 and 1.1, running 1.1 | 30 |
| Toolbox: default command, curl, no apt lists, exec form | 35 |
| `.dockerignore` · Fix-it image 1.2 · `incident.md` | 35 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0008/verify-result.txt`
2. `~/codekerdos/labs/0008/site/Dockerfile`, `~/codekerdos/labs/0008/toolbox/Dockerfile`, `~/codekerdos/labs/0008/toolbox/.dockerignore`
3. `~/codekerdos/labs/0008/incident.md`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `failed to read dockerfile: open Dockerfile: no such file or directory` | You're in the wrong folder | `cd ~/codekerdos/labs/0008/site` (or `toolbox`), or use `-f path/to/Dockerfile` |
| `"/index.html": not found` | File missing from the context, or excluded by `.dockerignore` | `ls`, then check `.dockerignore` |
| `docker build` requires exactly 1 argument | The `.` at the end is missing | `docker build -t name:tag .` |
| `E: Unable to locate package curl` | `apt-get update` missing or in a different `RUN` | Keep `update` and `install` in the same `RUN` |
| Page still shows 1.0 | Container still runs the old image | `docker rm -f ob-site`, run `ob/site:1.1` |
| `Bind for 0.0.0.0:8080 failed` | Another lab's container uses 8080 | `docker ps --filter publish=8080`; remove it |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** `verify.sh`:

```bash
docker rm -f ob-site 2>/dev/null
rm -f ~/codekerdos/labs/0008/toolbox/old-backup.tar ~/codekerdos/labs/0008/toolbox/.env; true
```

Keep the images: lab 0009 pushes `ob/site` to a registry.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A Dockerfile is a reviewable, repeatable recipe: `FROM`, `LABEL`, `RUN`, `WORKDIR`, `COPY`, `EXPOSE`, `CMD`.
- `docker build -t name:version .`: the `.` is the **build context**.
- Unchanged steps come from the **cache**; a changed step rebuilds itself and **everything after it**.
  Rarely-changing steps first.
- Clean package caches in the **same** `RUN` step.
- `.dockerignore` keeps the context small and keeps backups, `.git` and secret files like `.env` out of your images.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/) · [Writing a Dockerfile](https://docs.docker.com/get-started/docker-concepts/building-images/writing-a-dockerfile/)
- [Build cache](https://docs.docker.com/build/cache/) · [Build context and `.dockerignore`](https://docs.docker.com/build/concepts/context/)
- [Dockerfile best practices](https://docs.docker.com/build/building/best-practices/)
- [OCI image annotations](https://github.com/opencontainers/image-spec/blob/main/annotations.md)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0009 — Tags, Digests and Registries](0009-tags-digests-registries.md)
