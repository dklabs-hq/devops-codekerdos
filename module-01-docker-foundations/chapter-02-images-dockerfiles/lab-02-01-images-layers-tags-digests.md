# Lab 02-01 — Images, Layers, Tags & Digests

| Module | Chapter | Lecture | Duration | Cost | Tools |
|---|---|---|---|---|---|
| 1 · Docker Foundations | 2 · Images & Dockerfiles | L03 | 120 min (15 demo · 75 lab · 20 break-it · 10 recap) | 🟢 Free · runs on your laptop | WSL2, Docker Engine, `registry:3`, curl, python3 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: "It's the same version — why does it behave differently?"

On Monday, staging and production both ran `ob/promo:1.0`. On Tuesday a developer fixed a typo, built
the image again — and pushed it as `1.0` once more. Production restarted overnight, pulled `1.0`, and
got the new code. Staging didn't restart, so it still runs the old one. Same tag, two different images,
and nobody can say which is which.

To run images safely in production you need to know what an image **is**: a stack of read-only
**layers**, described by a **manifest**, identified by a **digest** — with **tags** as movable name
labels on top.

| Library | Docker | What it means |
|---|---|---|
| The pages of a book, printed once and shared by every copy | **Layers** | Read-only filesystem changes, stored once and shared by every image that uses them |
| The table of contents listing which pages make the book | **Manifest** | A small JSON file listing the image's layers and config |
| The ISBN printed on the book | **Digest** (`sha256:…`) | A fingerprint of the manifest — change one byte and the digest changes |
| A sticky note on the shelf saying "This week's bestseller" | **Tag** (`1.0`, `latest`) | A human name pointing at a digest — anyone can move it to another book |
| The same title printed in English and Hindi | **Multi-platform index** | One name, one variant per CPU architecture (amd64, arm64) |

![Image anatomy: a tag pointing to an index digest, which points to one manifest per platform, each listing config and layers; two images sharing base layers; and a tag being moved to a new digest while a pinned digest keeps pointing at the original](images/lab-02-01-image-anatomy.svg)

> **🤔 Quick check — if you pull `nginx:1.28-alpine` today and again next month, do you get the same image?**
>
> Probably not. The Nginx maintainers rebuild `1.28-alpine` whenever Alpine ships security fixes, and
> move the tag. That is good for security and bad for repeatability. Production pins the **digest** and
> updates it on purpose.

### Naming

| Resource | Name |
|---|---|
| Lab folder | `~/labs/lab-02-01` |
| Local registry (stand-in for a company registry) | container `ob-registry`, `localhost:5000` |
| Images | `localhost:5000/ob/promo:1.0`, and in Break it & Fix it `localhost:5000/ob/catalog:*` |
| Deliverables | `pinned.txt`, `ob-promo-1.0.tar.gz` + `.sha256`, `break-answers.md` |

### Your Scenario

You are the platform engineer at ***Orbit Bazaar*** (a fictional company). The release manager wants a
rule for how images are named, pinned and shipped — including to an on-premises customer site with no
internet. Before writing the rule, you prove how images really work.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Read an image's layers with `docker image history` and `docker image inspect`, and explain layer sharing
- Explain tag, manifest, index and digest — and prove that tags move while digests do not
- Pull and run an image **by digest**, and read digests from a registry's API
- Inspect a multi-platform image and explain `exec format error`
- Move images without a registry using `docker save` / `docker load` with a checksum
- Check your Docker Hub pull rate limit and explain why companies authenticate or mirror

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- Docker Engine from [Lab 01-01](../../module-01-docker-foundations/chapter-01-docker-engine-containers/lab-01-01-docker-engine-first-containers.md), working without `sudo` — no other earlier lab is needed
- Internet access to Docker Hub (or the trainer's `docker save` file for `nginx:1.28-alpine` and `registry:3`)

```bash
docker version --format 'Server {{.Server.Version}}'
docker info --format 'Storage: {{.Driver}} {{index .DriverStatus 0}}'
ss -ltn | grep -q ':5000 ' && echo "port 5000 is BUSY" || echo "port 5000 is free"
```

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Engine | First line | `Server 29.x` (or newer) |
| Image store | Second line | `overlayfs` with `driver-type io.containerd.snapshotter.v1` (the containerd image store, default on new installs) — `overlay2` is fine too |
| Port | Third line | `port 5000 is free` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
WSL2 · Docker Engine
├── Part A  nginx:1.28-alpine  ──FROM──►  ob/promo:1.0   (one extra layer: the promo page)
├── Part B  ob-registry (registry:3) on localhost:5000
│             ob/promo:1.0  → digest V1   (pushed, then pinned in pinned.txt)
│             ob/promo:1.0  → digest V2   (hotfix pushed with the SAME tag)
├── Part C  docker buildx imagetools inspect → one index, many platforms (amd64, arm64, …)
└── Part D  docker save → ob-promo-1.0.tar.gz + sha256 → docker load   (no registry needed)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core** — everyone finishes these in class (about 60 minutes of hands-on) · 🚀 **Stretch** — for fast finishers, or as homework. `verify.sh` passes on the **core** checks alone; stretch checks are shown separately.

### ⭐ Step 0 — Set Lab Variables

```bash
export WORK=~/labs/lab-02-01
export BASE="nginx:1.28-alpine"
export REG="localhost:5000"
mkdir -p "$WORK/promo" && cd "$WORK"
echo "$WORK | $BASE | $REG"
```

✅ **Checkpoint:** the line prints the folder, `nginx:1.28-alpine` and `localhost:5000`.

---

## Part A — What Is Inside an Image  ·  ~20 min

> 🎫 **Ticket DKR-201 · from the platform team:** "Our images are hundreds of MB and nobody knows
> what is in them. Show us how an image is built up, and whether two images that share a base really
> store it twice."

### ⭐ Step 1 — Read the Layers of an Official Image

```bash
docker pull "$BASE"
docker image history "$BASE" --format 'table {{.CreatedBy}}\t{{.Size}}' --no-trunc | cut -c1-110
docker image inspect "$BASE" --format 'Layers: {{len .RootFS.Layers}}'
docker image inspect "$BASE" --format '{{range .RootFS.Layers}}{{println .}}{{end}}'
docker image inspect "$BASE" --format 'OS={{.Os}} Arch={{.Architecture}} Cmd={{json .Config.Cmd}} Entrypoint={{json .Config.Entrypoint}}'
```

**🔍 What the commands do**

- `docker image history` lists the instructions that built the image, newest first, and how much each
  added. Lines with size `0B` (`ENV`, `CMD`, `LABEL`…) only change **metadata**.
- `.RootFS.Layers` is the list of layer digests, base first. Each is the fingerprint of one layer's
  content.
- `Cmd` and `Entrypoint` are what runs when a container starts without a command of its own.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| History | First table | `ADD alpine-minirootfs…` near the bottom (the Alpine base), Nginx install steps above it |
| Layer count | `Layers:` | A small number (about 7–9) |
| Default command | Last line | `Cmd=["nginx","-g","daemon off;"]`, `Entrypoint=["/docker-entrypoint.sh"]` |

---

### ⭐ Step 2 — Build an Image on Top and Compare

You will learn Dockerfiles properly in Lab 02-02; this one has just two lines:

```bash
echo '<!DOCTYPE html><title>Orbit Bazaar — Flash Sale v1</title><h1>Flash Sale v1</h1>' > "$WORK/promo/index.html"
printf 'FROM %s\nCOPY promo/index.html /usr/share/nginx/html/index.html\n' "$BASE" > "$WORK/Dockerfile"
cat "$WORK/Dockerfile"
docker build -t ob/promo:1.0 "$WORK"

diff <(docker image inspect "$BASE" --format '{{range .RootFS.Layers}}{{println .}}{{end}}') \
     <(docker image inspect ob/promo:1.0 --format '{{range .RootFS.Layers}}{{println .}}{{end}}')
docker image history ob/promo:1.0 --format 'table {{.CreatedBy}}\t{{.Size}}' | head -3
docker system df -v | sed -n '/Images space usage/,/Containers space usage/p' | grep -E 'REPOSITORY|nginx|ob/promo'
```

**🔍 What the commands do**

- `FROM` starts from the Nginx image; `COPY` adds one new layer with your page.
- `diff` compares the two layer lists: the only difference is **one extra line** at the end — every
  base layer is reused, not copied.
- `docker system df -v` shows **SHARED SIZE**: disk counted once for layers several images use.

> **🤔 Quick check — 20 images all built `FROM nginx:1.28-alpine`. How many copies of the Nginx layers are on disk?**
>
> One. Layers are stored by digest; every image that lists the same digest shares the same files.
> This is why choosing **one** base image for a whole company saves disk, network and patching effort.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| One new layer | `diff` output | Exactly one line starting with `>` (a `sha256:` digest) |
| Its size | History | `COPY promo/index.html …` with a size of a few hundred bytes |
| Shared | `system df -v` | `ob/promo` shows a SHARED SIZE close to its total size |

Ticket DKR-201 is done.

---

## Part B — Tags Move, Digests Don't  ·  ~25 min

> 🎫 **Ticket DKR-202 · from the SRE lead:** "Staging and prod both say `ob/promo:1.0` but serve
> different pages. Reproduce it, prove the cause, and show us how to deploy so this can never happen."

### ⭐ Step 3 — Start a Local Registry and Push Version 1

```bash
docker run -d --name ob-registry --restart unless-stopped -p 127.0.0.1:5000:5000 \
  -v ob-registry-data:/var/lib/registry --label app=orbit-bazaar --label lab=02-01 registry:3

docker tag ob/promo:1.0 "$REG/ob/promo:1.0"
docker push "$REG/ob/promo:1.0"
curl -s "http://$REG/v2/ob/promo/tags/list"; echo

V1=$(docker image inspect "$REG/ob/promo:1.0" --format '{{index .RepoDigests 0}}')
echo "$V1" | tee "$WORK/pinned.txt"
```

**🔍 What the commands do**

- `registry:3` is the open-source registry (the "distribution" project) — the same API as Docker Hub,
  AWS ECR and every other registry. `-p 127.0.0.1:5000:5000` publishes it on your laptop only. Docker
  trusts plain HTTP for `localhost` registries; any other registry needs TLS (Lab 07-02).
- An image's **full name** includes its registry: `localhost:5000/ob/promo:1.0`. Without a registry part,
  Docker assumes Docker Hub (`docker.io/library/...` for official images).
- `docker push` uploads the layers the registry does not have yet, then the manifest. The registry
  answers with the **digest**.
- `.RepoDigests` records `name@sha256:…` — the pinned reference. You save it in `pinned.txt`.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Push | `docker push` output | Layers marked `Pushed` (or `Mounted`), and `1.0: digest: sha256:…` |
| Tag list | `curl` | `{"name":"ob/promo","tags":["1.0"]}` |
| Pinned | `pinned.txt` | `localhost:5000/ob/promo@sha256:<64 hex characters>` |

---

### ⭐ Step 4 — The Hotfix: Push a Different Image With the Same Tag

```bash
echo '<!DOCTYPE html><title>Orbit Bazaar — Flash Sale v1 HOTFIX</title><h1>Flash Sale v1 (hotfix)</h1>' > "$WORK/promo/index.html"
docker build -t "$REG/ob/promo:1.0" "$WORK"
docker push "$REG/ob/promo:1.0"

ACCEPT='Accept: application/vnd.oci.image.index.v1+json, application/vnd.oci.image.manifest.v1+json, application/vnd.docker.distribution.manifest.v2+json'
curl -sI -H "$ACCEPT" "http://$REG/v2/ob/promo/manifests/1.0" | grep -i docker-content-digest
echo "Pinned: $(cat "$WORK/pinned.txt")"
```

**🔍 What the commands do**

- The registry accepts the new image and **moves** tag `1.0` to it. No warning, no error.
- `curl -I` asks the registry API for the manifest of tag `1.0` and prints its digest from the
  `Docker-Content-Digest` header. The `Accept` header lists the manifest formats your client
  understands.

---

### ⭐ Step 5 — Two "Servers" Pull: by Tag and by Digest

```bash
docker image rm -f "$REG/ob/promo:1.0" "$(cat "$WORK/pinned.txt")" >/dev/null 2>&1

docker run --rm "$REG/ob/promo:1.0"           cat /usr/share/nginx/html/index.html
docker run --rm "$(cat "$WORK/pinned.txt")"   cat /usr/share/nginx/html/index.html
```

**🔍 What the commands do**

- Removing the local copies makes your laptop behave like a fresh server that must pull.
- The **tag** now gives the hotfix; the **digest** still gives exactly version 1 — forever, as long as
  the registry keeps it. A digest cannot be moved: it *is* the content.

> **🤔 Quick check — so should production never use tags?**
>
> Use both: the tag tells **humans** what it is (`1.4.2`), the digest tells **machines** exactly which
> bytes to run. Deploy files say `ob/promo:1.4.2@sha256:…` — Docker uses the digest and ignores the
> tag. And make release tags **immutable** in the registry (AWS ECR can enforce it — Lab 07-02).

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Digest moved | Step 4 `curl` | A digest **different** from the one in `pinned.txt` |
| By tag | First `docker run` | `…Flash Sale v1 HOTFIX…` |
| By digest | Second `docker run` | `…Flash Sale v1…` without HOTFIX |

Ticket DKR-202 is done.

---

## Part C — One Name, Many Platforms  ·  ~15 min

> 🎫 **Ticket DKR-203 · from the cost team:** "AWS Graviton (arm64) servers are cheaper. Can our
> images run there? What happens if someone pulls the wrong one?"

### ⭐ Step 6 — Inspect a Multi-Platform Image

```bash
docker buildx imagetools inspect "$BASE" | head -30
docker buildx imagetools inspect "$BASE" | grep -E 'Platform:' | sort -u
docker buildx imagetools inspect "$REG/ob/promo:1.0" | grep -E 'MediaType|Platform'
```

**🔍 What the commands do**

- `imagetools inspect` reads the registry directly (no pull). For `nginx:1.28-alpine` the top-level
  object is an **index** (a "manifest list"): one entry per platform, each pointing to its own manifest
  and layers.
- When you `docker pull`, Docker picks the entry that matches your machine (`linux/amd64` on most
  laptops). Your own `ob/promo` was built only for your platform.

### 🚀 Step 7 — Run the Wrong Architecture  ·  *stretch*

```bash
docker run --rm --platform linux/arm64 "$BASE" uname -m; echo "exit code: $?"
docker run --rm "$BASE" uname -m
```

**🔍 What the commands do**

- `--platform linux/arm64` pulls the **arm64** variant. Your amd64 CPU cannot execute arm64 programs,
  so the kernel refuses: `exec format error`. This is the error people see when an image built on an
  Apple Silicon Mac is deployed to an Intel server — or the reverse.
- Without `--platform`, Docker picks your own platform and prints `x86_64`.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Platforms | Step 6 | Several, including `linux/amd64` and `linux/arm64` |
| Your image | Step 6, last command | One platform only (yours) |
| Wrong platform | Step 7 first line | `exec /usr/bin/uname: exec format error` (or similar) and a non-zero exit code |
| Right platform | Step 7 second line | `x86_64` |

Ticket DKR-203 is done — Lab 03-01's Architect Extension builds real multi-platform images.

---

## Part D — Without a Registry, and Within the Limits  ·  ~15 min

> 🎫 **Ticket DKR-204 · from the enterprise accounts team:** "A hospital customer runs Orbit Bazaar
> on-premises with no internet. Ship them version 1.0 on a USB drive, in a way they can verify. Also:
> why did our whole office get `toomanyrequests` from Docker Hub yesterday?"

### ⭐ Step 8 — Save, Checksum, Load

```bash
docker pull "$(cat "$WORK/pinned.txt")"
docker tag "$(cat "$WORK/pinned.txt")" ob/promo:1.0
docker save ob/promo:1.0 | gzip > "$WORK/ob-promo-1.0.tar.gz"
( cd "$WORK" && sha256sum ob-promo-1.0.tar.gz | tee ob-promo-1.0.tar.gz.sha256 )
ls -lh "$WORK"/ob-promo-1.0.tar.gz

docker image rm ob/promo:1.0
( cd "$WORK" && sha256sum -c ob-promo-1.0.tar.gz.sha256 ) && docker load -i "$WORK/ob-promo-1.0.tar.gz"
docker run --rm ob/promo:1.0 cat /usr/share/nginx/html/index.html
```

**🔍 What the commands do**

- `docker save` writes the image — all layers, manifest and config — as one tar archive; `gzip`
  compresses it. The base Nginx layers are included, because the customer has nothing.
- `sha256sum` creates a checksum file; `sha256sum -c` on the customer's side proves the file arrived
  unchanged before anyone loads it.
- `docker load` imports the archive with its tags.

### 🚀 Step 9 — Check Your Docker Hub Rate Limit  ·  *stretch*

```bash
TOKEN=$(curl -s "https://auth.docker.io/token?service=registry.docker.io&scope=repository:ratelimitpreview/test:pull" \
  | python3 -c 'import sys, json; print(json.load(sys.stdin)["token"])')
curl -s --head -H "Authorization: Bearer $TOKEN" \
  https://registry-1.docker.io/v2/ratelimitpreview/test/manifests/latest | grep -i -E 'ratelimit|docker-ratelimit-source'
```

**🔍 What the commands do**

- Docker Hub limits how many image pulls an **unauthenticated IP address** may make in a time window.
  The first request gets an anonymous token; the second asks for a special test image's manifest and
  prints the `ratelimit-limit` and `ratelimit-remaining` headers (the window, in seconds, follows `w=`).
- A whole office or classroom behind one public IP shares one anonymous limit. Fixes: `docker login`
  (limits per account), a company registry or **pull-through cache** that fetches each image once
  (Lab 07-02's Architect Extension), or a paid plan.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Archive | `ls -lh` | `ob-promo-1.0.tar.gz`, about 20–25 MB |
| Checksum | `sha256sum -c` | `ob-promo-1.0.tar.gz: OK` |
| Loaded | `docker load` | `Loaded image: ob/promo:1.0` |
| Content | Last `docker run` of Step 8 | Version 1 — **without** HOTFIX |
| Rate limit | Step 9 | `ratelimit-limit: <number>;w=<seconds>` and `ratelimit-remaining: …` (no headers at all can mean your account or IP is not limited) |

Ticket DKR-204 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it  ·  20 min

The release manager pushed several `ob/catalog` tags to your registry and now asks four questions.
Create and run the script — **don't read it first**:

<details>
<summary>👉 <b>Click to view</b> — create <code>break.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/break.sh" <<'BREAK_SH'
#!/usr/bin/env bash
# Lab 02-01 — Break it & Fix it.   ./break.sh  |  ./break.sh reset
set -u
WORK="${WORK:-$HOME/labs/lab-02-01}"; REG="${REG:-localhost:5000}"; BASE="${BASE:-nginx:1.28-alpine}"
T="$WORK/.break"; rm -rf "$T"
if [ "${1:-}" = "reset" ]; then
  docker image rm -f $(docker image ls "$REG/ob/catalog" -q) >/dev/null 2>&1; echo "Local ob/catalog images removed."; exit 0
fi
mkdir -p "$T"
build_push() {   # build_push <page text> <tag>...
  echo "<title>$1</title>" > "$T/index.html"
  printf 'FROM %s\nCOPY index.html /usr/share/nginx/html/index.html\n' "$BASE" > "$T/Dockerfile"
  docker build -q -t "$REG/ob/catalog:$2" "$T" >/dev/null
  shift
  for tag in "$@"; do docker tag "$REG/ob/catalog:$1" "$REG/ob/catalog:$tag"; docker push -q "$REG/ob/catalog:$tag" >/dev/null; done
}
build_push "catalog 1.4.0" 1.4.0 1.4
build_push "catalog 1.5.0-rc1 (untested)" 1.5.0-rc1 latest
docker image rm -f $(docker image ls "$REG/ob/catalog" -q) >/dev/null 2>&1
rm -rf "$T"
cat <<'EOF'
The release manager asks:
  INC-1 "Staging runs ob/catalog:1.4.0 and production runs ob/catalog:latest. Same code?"
  INC-2 "Is ob/catalog:1.4 the same image as ob/catalog:1.4.0?"
  INC-3 "The deploy of ob/catalog:1.4.1 failed. Why?"
  INC-4 "Give me the pinned reference (name@sha256:...) for 1.4.0 to put in the prod deploy file."
Answer in break-answers.md — with the commands and output that prove each answer.
EOF
BREAK_SH
chmod +x "$WORK/break.sh"
```

</details>

```bash
cd "$WORK" && ./break.sh
```

Write `~/labs/lab-02-01/break-answers.md` with sections **INC-1** to **INC-4**. For INC-4, put the pinned
reference on a line of its own, starting with `localhost:5000/ob/catalog@sha256:`.

<details>
<summary>💡 <b>Click to view</b> — hints</summary>

- `curl -s http://localhost:5000/v2/ob/catalog/tags/list` lists every tag.
- The `curl -sI -H "$ACCEPT" …/manifests/<tag>` line from Step 4 gives the digest of any tag, without
  pulling anything.
- Two tags with the same digest are the same image.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$WORK/verify.sh" <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 02-01 — auto-checks (100 points). Saves $WORK/verify-result.txt
set -u
WORK="${WORK:-$HOME/labs/lab-02-01}"; REG="${REG:-localhost:5000}"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; case "$desc" in "🚀"*) SMAX=$((SMAX + pts)) ;; *) MAX=$((MAX + pts)) ;; esac
  if "$fn" >/dev/null 2>&1; then case "$desc" in "🚀"*) SSCORE=$((SSCORE + pts)) ;; *) SCORE=$((SCORE + pts)) ;; esac; line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
ACCEPT='Accept: application/vnd.oci.image.index.v1+json, application/vnd.oci.image.manifest.v1+json, application/vnd.docker.distribution.manifest.v2+json'
digest_of() { curl -sI -H "$ACCEPT" "http://$REG/v2/$1/manifests/$2" | tr -d '\r' | awk -F': ' 'tolower($1)=="docker-content-digest"{print $2}'; }
exists()    { [ "$(curl -s -o /dev/null -w '%{http_code}' -I -H "$ACCEPT" "http://$REG/v2/$1/manifests/$2")" = "200" ]; }
PIN=$(head -1 "$WORK/pinned.txt" 2>/dev/null | tr -d '[:space:]')

c_registry() { [ "$(docker inspect ob-registry --format '{{.State.Status}}')" = "running" ] && curl -sf "http://$REG/v2/" >/dev/null; }
c_promo()    { curl -s "http://$REG/v2/ob/promo/tags/list" | grep -q '"1.0"'; }
c_pinfmt()   { echo "$PIN" | grep -Eq "^$REG/ob/promo@sha256:[0-9a-f]{64}$"; }
c_pinold()   { d=${PIN#*@}; exists ob/promo "$d" && [ "$d" != "$(digest_of ob/promo 1.0)" ]; }
c_tarball()  { ( cd "$WORK" && sha256sum -c ob-promo-1.0.tar.gz.sha256 ); }
c_answers()  { f="$WORK/break-answers.md"; [ -s "$f" ] && for i in 1 2 3 4; do grep -q "INC-$i" "$f" || return 1; done; }
c_inc4()     { grep -q "$REG/ob/catalog@$(digest_of ob/catalog 1.4.0)" "$WORK/break-answers.md"; }

line "Lab 02-01 · verify.sh · $(date '+%Y-%m-%d %H:%M') · user: ${USER:-$(id -un)} · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 10 "ob-registry running and answering on $REG"   "Step 3" c_registry
check 10 "ob/promo:1.0 is in the registry"              "Step 3: docker push" c_promo
check 15 "pinned.txt holds a full digest reference"     "Step 3: echo \"\$V1\" > pinned.txt" c_pinfmt
check 20 "Pinned digest exists and is NOT the hotfix"    "pinned.txt must be saved BEFORE Step 4's push" c_pinold
check 15 "Tarball and checksum verify"                  "Step 8" c_tarball
check 10 "break-answers.md answers INC-1 to INC-4"      "Break it & Fix it" c_answers
check 20 "INC-4 pinned reference is correct"            "Use the digest of tag 1.4.0 from the registry" c_inc4
line "──────────────────────────────────────────────────────────────────────"
line "Core score: $SCORE/$MAX$([ "$SMAX" -gt 0 ] && echo "   ·   Stretch: $SSCORE/$SMAX")"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
printf '%s' "$OUT" > "$WORK/verify-result.txt"; echo "Saved to $WORK/verify-result.txt"
VERIFY_SH
chmod +x "$WORK/verify.sh"
```

</details>

```bash
cd "$WORK" && ./verify.sh
```

| Check | Points |
|---|---|
| Registry running · `ob/promo:1.0` pushed | 20 |
| `pinned.txt` format and content (version 1, not the hotfix) | 35 |
| Tarball with a valid checksum | 15 |
| Break-it answers, INC-4 digest correct | 30 |
| **Pass mark** | **70% of the core points** (stretch checks are extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

Save in `~/labs/lab-02-01/`: `verify-result.txt`, `pinned.txt`, `break-answers.md`, and `evidence.md`
with the Step 5 output (tag vs digest) and the Step 9 rate-limit headers.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~15 min)

### E1 — Content-Addressable Storage, Seen From the Inside

With the containerd image store, image content lives in containerd as **blobs named by their own
SHA-256**:

```bash
sudo ctr --namespace moby images ls | grep -E 'REF|ob/promo'
BLOBS=/var/lib/containerd/io.containerd.content.v1.content/blobs/sha256
D=$(docker image inspect ob/promo:1.0 --format '{{.Id}}' | cut -d: -f2)
sudo cat "$BLOBS/$D" | python3 -m json.tool | head -20
echo "file name: $D"; sudo sha256sum "$BLOBS/$D"
```

**🔍 What it does:** the image ID is the digest of the manifest/index blob; `sha256sum` of the file
equals its own name. Any change to any byte would produce a different name — that is why a digest can
be trusted and a tag cannot.

### E2 — Design Question

Write a half-page **image reference policy** for Orbit Bazaar: which registries are allowed, how tags
are formed (semver, git SHA), when digests are required, how base-image updates are rolled out, and
how long old images are kept for rollbacks.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `docker run … registry:3` fails: `port is already allocated` | Something else uses port 5000 | `ss -ltnp \| grep 5000`; stop it, or use `-p 127.0.0.1:5001:5000` and `export REG=localhost:5001` |
| `http: server gave HTTP response to HTTPS client` | The registry name is not `localhost`/`127.0.0.1` | Use exactly `localhost:5000`; other names need TLS (Lab 07-02) |
| `.RepoDigests` is empty | The image was never pushed or pulled from a registry | Push first (Step 3), then read `RepoDigests` |
| Step 5 by digest shows the HOTFIX page | `pinned.txt` was written after Step 4 | Re-run Step 2 with the v1 page, push, save the digest, then do Step 4 again |
| `curl -sI` shows no `Docker-Content-Digest` | Missing or mistyped `Accept` header, or wrong tag | Copy the `ACCEPT` line exactly; check `tags/list` |
| Step 7 prints `aarch64` instead of an error | QEMU emulation is installed on this machine (Docker Desktop or binfmt) | Nothing wrong — your machine can emulate arm64; read the Quick check and move on |
| Step 9 prints nothing | No limit applies to you, or a proxy strips headers | Fine for the lab; note it in `evidence.md` |
| `ctr: command not found` | `ctr` comes with `containerd.io` | Use `sudo /usr/bin/ctr`; check `dpkg -L containerd.io \| grep bin/ctr` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep **`ob-registry`** running — Lab 02-02 and Assignment 02 use it. Remove only the extra images:

```bash
./break.sh reset
docker image rm ob/promo:1.0 "$REG/ob/promo:1.0" 2>/dev/null
docker image ls --format '{{.Repository}}:{{.Tag}}' | grep -E 'ob/' || echo "no ob/ images left locally"
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- An image is layers + config + a manifest; a multi-platform image adds an **index** pointing to one
  manifest per platform.
- Layers are shared by digest: one base image used by 20 images is stored once.
- A **tag** is a movable label; a **digest** is the content's fingerprint and cannot move.
- Deploy by digest (`name:tag@sha256:…`), make release tags immutable, and update base images on purpose.
- `exec format error` = wrong CPU architecture.
- `docker save`/`load` with a checksum moves images where no registry can reach.
- Anonymous Docker Hub pulls are rate-limited per IP; authenticate or mirror.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

- Pull only from approved registries; mirror or cache public images in the company registry.
- Name images `<registry>/<team>/<service>:<semver>` and add the git commit as a label or second tag.
- Never deploy `latest`; pin digests in deploy files and automate digest updates (with review).
- Keep old release images long enough to roll back; delete the rest with lifecycle rules (Lab 07-02).
- Build images for every CPU architecture you run on (amd64 and, increasingly, arm64).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| Writing Dockerfiles properly | Build your own images | Next lab | Lab 02-02 |
| Building multi-platform images | One tag for amd64 + arm64 | Needs buildx and emulation | Lab 03-01 (Architect Extension) |
| Registry authentication, TLS and ECR | Real company registries | Needs a full lab | Lab 07-02 |
| Image signing | Prove who built an image | Needs a registry and keys | Lab 07-02 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Images and layers (storage drivers)](https://docs.docker.com/engine/storage/drivers/)
- [containerd image store](https://docs.docker.com/engine/storage/containerd/)
- [`docker image history`](https://docs.docker.com/reference/cli/docker/image/history/)
- [`docker buildx imagetools inspect`](https://docs.docker.com/reference/cli/docker/buildx/imagetools/inspect/)
- [Multi-platform images](https://docs.docker.com/build/building/multi-platform/)
- [Docker Hub usage and pull limits](https://docs.docker.com/docker-hub/usage/)
- [Registry (distribution) image](https://hub.docker.com/_/registry)
- [`docker image save`](https://docs.docker.com/reference/cli/docker/image/save/) · [`docker image load`](https://docs.docker.com/reference/cli/docker/image/load/)
