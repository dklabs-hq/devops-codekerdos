# 0009 — Tags, Digests and Registries

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 1 · Beginner | 3 · Images | ⭐ Core 30 min · 🚀 Stretch 10 min | 🟢 Free | Docker Engine 29, `registry:3` (a private registry on your laptop), `nginx:1.30-alpine`, curl |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: "It's the same version, so why does it behave differently?"

Staging and production both run `ob/site:1.0`, but they serve different pages. Nobody changed the
deployment. What happened? Someone pushed a **different image with the same tag**. Registries allow it
without a warning.

| | Tag (`:1.0`) | Digest (`@sha256:…`) |
|---|---|---|
| What it is | A **name** someone chose | A **fingerprint** of the image's exact content |
| Can it change? | ✅ Yes: anyone with push rights can move it to another image | ❌ Never: different content = different digest |
| Good for | Humans: "this is version 1.4.2" | Machines: "run exactly these bytes" |

### An image's full name

```text
localhost:5000 / ob/site : 1.0 @sha256:9f2c…
└─ registry ─┘  └ repo ┘  └tag┘ └── digest ──┘

nginx:1.30-alpine  =  docker.io/library/nginx:1.30-alpine     (no registry part → Docker Hub)
```

![The same tag 1.0 is pushed twice and moves to the hotfix image, while the digest saved from the first push still points to the original; one server pulls by tag and gets the hotfix, another pulls by digest and gets the original](images/0009-tags-digests.svg)

### Your scenario

> 🎫 **Ticket OB-306 · from the SRE lead:** "Staging and prod both say `ob/site:1.0` but serve different
> pages. Reproduce it on a private registry, prove the cause, and show us how to deploy so this can
> never happen again."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Read an image's full name: registry, repository, tag and digest
- Run a private registry and push images to it
- Prove that a tag can move and a digest can't
- Pull and run an image **by digest**
- Read a multi-platform image index (stretch)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0008](0008-first-dockerfile.md) done (recommended) | You can write a two-line Dockerfile and build it |
| Port 5000 free | `docker ps --filter publish=5000` lists nothing |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

```bash
mkdir -p ~/codekerdos/labs/0009/site && cd ~/codekerdos/labs/0009
export REG=localhost:5000
docker rm -f ob-registry 2>/dev/null; docker volume rm ob-registry-data 2>/dev/null; true

echo '<!DOCTYPE html><title>Orbit Bazaar — v1</title><h1>Orbit Bazaar v1</h1>' > site/index.html
printf 'FROM nginx:1.30-alpine\nCOPY index.html /usr/share/nginx/html/index.html\n' > site/Dockerfile
docker build -q -t ob/site:1.0 site
```

**🔍 What it does:** a tiny site image (`ob/site:1.0`), built exactly as in 0008. `REG` is the address
of the private registry you start next.

---

### ⭐ Step 1 — Where Do Images Come From?

```bash
docker image inspect nginx:1.30-alpine --format '{{json .RepoTags}}  {{json .RepoDigests}}'
docker pull docker.io/library/nginx:1.30-alpine | tail -2
```

**🔍 What you see:** `nginx:1.30-alpine` is short for `docker.io/library/nginx:1.30-alpine`: registry
**Docker Hub**, namespace **library** (official images). `RepoDigests` shows `nginx@sha256:…`: the
digest of exactly what you downloaded.

✅ **Checkpoint:** a `RepoDigests` entry with `sha256:` and 64 hex characters, and `Status: Image is up
to date` for the long name (it's the same image).

---

### ⭐ Step 2 — Start a Private Registry and Push Version 1

```bash
docker run -d --name ob-registry --restart unless-stopped \
  -p 127.0.0.1:5000:5000 -v ob-registry-data:/var/lib/registry \
  --label app=orbit-bazaar registry:3

docker tag ob/site:1.0 "$REG/ob/site:1.0"
docker push "$REG/ob/site:1.0"
curl -s "http://$REG/v2/ob/site/tags/list"; echo

docker image inspect "$REG/ob/site:1.0" --format '{{index .RepoDigests 0}}' | tee ~/codekerdos/labs/0009/pinned.txt
```

**🔍 What the commands do**

- `registry:3` is the open-source registry with the **same API** as Docker Hub, AWS ECR and every other
  registry. `-p 127.0.0.1:5000:5000` makes it reachable **only from your laptop**. Docker allows plain
  HTTP only for `localhost` registries; any other registry needs HTTPS (Session 14).
- `docker tag` gives the **same image** a second name that includes the registry. Nothing is copied.
- `docker push` uploads the layers the registry doesn't have yet. The registry replies with the **digest**.
- `pinned.txt` now holds `localhost:5000/ob/site@sha256:…`: the reference that can never change.

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| Push | `1.0: digest: sha256:… size: …` |
| Tag list | `{"name":"ob/site","tags":["1.0"]}` |
| `pinned.txt` | `localhost:5000/ob/site@sha256:<64 hex characters>` |

---

### ⭐ Step 3 — The "Hotfix": Same Tag, Different Image

```bash
echo '<!DOCTYPE html><title>Orbit Bazaar — v1 HOTFIX</title><h1>Orbit Bazaar v1 (hotfix)</h1>' > site/index.html
docker build -q -t "$REG/ob/site:1.0" site
docker push "$REG/ob/site:1.0" | tail -1
echo "Pinned: $(cat ~/codekerdos/labs/0009/pinned.txt)"
```

**🔍 What happened:** the registry accepted the new image and **moved** tag `1.0` to it. No warning, no
error. The digest printed by the push is **different** from the one in `pinned.txt`.

✅ **Checkpoint:** the new `1.0: digest: sha256:…` differs from the pinned digest.

---

### ⭐ Step 4 — Two "Servers" Pull: by Tag and by Digest

Remove the local copies so your laptop behaves like a fresh server that has to pull:

```bash
docker image rm -f "$REG/ob/site:1.0" "$(cat ~/codekerdos/labs/0009/pinned.txt)" >/dev/null 2>&1

echo "--- server A pulls by TAG ---"
docker run --rm "$REG/ob/site:1.0" cat /usr/share/nginx/html/index.html
echo "--- server B pulls by DIGEST ---"
docker run --rm "$(cat ~/codekerdos/labs/0009/pinned.txt)" cat /usr/share/nginx/html/index.html
```

**🔍 What happened:** the **tag** now gives the hotfix; the **digest** still gives exactly version 1, and
always will, as long as the registry keeps it. A digest can't be moved, because it **is** the content.

> 🤔 **So should we never use tags?** Use **both**: `ob/site:1.0@sha256:…`. Humans read the tag, Docker
> uses the digest (and ignores the tag). Also make release tags **immutable** in the registry, so nobody
> can push over them. Amazon ECR can enforce that (Session 14).

✅ **Checkpoint:** server A prints `v1 HOTFIX`; server B prints `v1` without HOTFIX.

Ticket OB-306 is done.

---

### ⭐ Step 5 — Pin the Base Image Too

Your Dockerfile says `FROM nginx:1.30-alpine`, which is also a tag that moves (Nginx publishes security
fixes under the same tag). Find its digest and write the pinned form:

```bash
DIGEST=$(docker image inspect nginx:1.30-alpine --format '{{index .RepoDigests 0}}' | cut -d@ -f2)
echo "FROM nginx:1.30-alpine@$DIGEST" | tee ~/codekerdos/labs/0009/pinned-from.txt
```

**🔍 What it means:** a build that starts `FROM nginx:1.30-alpine@sha256:…` gets **exactly** the same base
every time. Teams pin like this and let a bot (such as Renovate or Dependabot) open a pull request when a
new digest appears, so updates are **deliberate and reviewed**, not accidental.

✅ **Checkpoint:** `pinned-from.txt` holds one line: `FROM nginx:1.30-alpine@sha256:<64 hex characters>`.

---

### 🚀 Step 6 — One Name, Many Platforms  ·  *stretch*

```bash
docker buildx imagetools inspect nginx:1.30-alpine | head -20
docker buildx imagetools inspect nginx:1.30-alpine | grep -E 'Platform:' | sort -u
docker run --rm --platform linux/arm64 nginx:1.30-alpine uname -m; echo "exit code: $?"
docker run --rm nginx:1.30-alpine uname -m
```

**🔍 What it means:** the **tag** `nginx:1.30-alpine` points to an **index**: one entry per platform
(`linux/amd64`, `linux/arm64`, …). `docker pull` picks the one matching your machine. Forcing
`linux/arm64` on an Intel/AMD laptop fails with `exec format error`, the error people see when an image
built on an Apple Silicon Mac is deployed to an Intel server. Session 9 builds multi-platform images.

✅ **Checkpoint:** several platforms listed; the arm64 run fails with `exec format error`; the normal run prints `x86_64`.

---

## 🧪 Fix-it: "Push Denied"  ·  ~7 min

> 🎫 **Incident OB-307:** "I built version 2.0 and pushed it to our private registry, but I get *access
> denied*. The registry must be broken."

Create the problem:

```bash
echo '<!DOCTYPE html><title>Orbit Bazaar — v2</title><h1>Orbit Bazaar v2</h1>' > ~/codekerdos/labs/0009/site/index.html
docker build -q -t ob/site:2.0 ~/codekerdos/labs/0009/site
docker push ob/site:2.0
```

1. Read the error. **Which registry** did Docker try to push to? (Hint: the first line of the push output.)
2. Why there, when the colleague "pushed to our private registry"?
3. Fix it so `2.0` is in **your** registry, and prove it with the registry's tag list.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. The first push line is `The push refers to repository [docker.io/ob/site]`: Docker tried **Docker Hub**,
   and it answered `denied: requested access to the resource is denied`.
2. `ob/site:2.0` has no registry part, so Docker assumes `docker.io`. You don't own the `ob` namespace
   there. The private registry is fine; the image **name** is wrong.
3. Tag it with the registry address, push, and prove it:
   ```bash
   docker tag ob/site:2.0 localhost:5000/ob/site:2.0
   docker push localhost:5000/ob/site:2.0
   curl -s http://localhost:5000/v2/ob/site/tags/list; echo
   ```
   The tag list shows `"2.0"` next to `"1.0"`.

</details>

```bash
cat > ~/codekerdos/labs/0009/incident.md <<'EOF'
Symptom: <what you saw: the exact error or status>
Cause:   <why it happened, with your evidence>
Fix:     <what you did, and how you proved it works>
EOF
code ~/codekerdos/labs/0009/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0009/incident.md <<'EOF'
Symptom: docker push ob/site:2.0 failed with "denied: requested access to the resource is denied"; the push output said "The push refers to repository [docker.io/ob/site]"
Cause:   the image name had no registry part, so Docker pushed to Docker Hub (docker.io), where we don't own the ob namespace; the private registry was never contacted
Fix:     docker tag ob/site:2.0 localhost:5000/ob/site:2.0 and docker push localhost:5000/ob/site:2.0; curl http://localhost:5000/v2/ob/site/tags/list shows "2.0"
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0009/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Deploy files reference images **by digest** (often `name:tag@sha256:…`), so every server runs the
  exact same bytes, and a rollback means "the previous digest".
- Release tags are **immutable** in the registry; `latest` is never deployed.
- Base images are pinned by digest; a bot proposes updates as reviewed pull requests.
- Companies run a **private registry** (ECR, Artifact Registry, Harbor, …) close to their servers, often
  with a pull-through cache for Docker Hub images.
- The registry address is always part of the name in scripts. A missing prefix means Docker Hub.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Keep `ob-registry` running, then create and run `verify.sh`:

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0009
cat > ~/codekerdos/labs/0009/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0009 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0009/verify-result.txt for submission.
set -u
LAB=0009; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
REG=localhost:5000
c_registry() { [ "$(ci ob-registry '{{.State.Status}}')" = running ] && ci ob-registry '{{range $p, $b := .HostConfig.PortBindings}}{{range $b}}{{.HostIp}}{{end}}{{end}}' | grep -q '^127.0.0.1$'; }
c_tags()     { curl -fsS "http://$REG/v2/ob/site/tags/list" | grep -q '"1.0"'; }
c_pinned()   { grep -Eq '^localhost:5000/ob/site@sha256:[0-9a-f]{64}$' "$DIR/pinned.txt"; }
c_moved()    { local d; d=$(cut -d@ -f2 "$DIR/pinned.txt"); \
               cur=$(curl -fsSI -H 'Accept: application/vnd.oci.image.index.v1+json, application/vnd.oci.image.manifest.v1+json, application/vnd.docker.distribution.manifest.v2+json' "http://$REG/v2/ob/site/manifests/1.0" | tr -d '\r' | awk -F': ' 'tolower($1)=="docker-content-digest"{print $2}'); \
               [ -n "$cur" ] && [ "$cur" != "$d" ]; }
c_v1digest() { docker run --rm "$(cat "$DIR/pinned.txt")" cat /usr/share/nginx/html/index.html | grep -q 'v1</h1>'; }
c_from()     { grep -Eq '^FROM nginx:1\.30-alpine@sha256:[0-9a-f]{64}$' "$DIR/pinned-from.txt"; }
c_v2()       { curl -fsS "http://$REG/v2/ob/site/tags/list" | grep -q '"2.0"'; }
c_platform() { docker buildx imagetools inspect nginx:1.30-alpine | grep -q 'linux/arm64'; }
NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
check 10 core    "ob-registry running, bound to 127.0.0.1 only"   "Step 2: -p 127.0.0.1:5000:5000" c_registry
check 10 core    "Tag 1.0 is in the registry"                     "Step 2: docker push localhost:5000/ob/site:1.0" c_tags
check 10 core    "pinned.txt holds a digest reference"            "Step 2: … --format '{{index .RepoDigests 0}}' | tee pinned.txt" c_pinned
check 15 core    "Tag 1.0 moved away from the pinned digest"      "Step 3: build and push the hotfix as 1.0" c_moved
check 15 core    "The pinned digest still serves v1"              "Step 4" c_v1digest
check 10 core    "Base image pinned by digest"                    "Step 5: pinned-from.txt" c_from
check 15 core    "Tag 2.0 pushed to YOUR registry"                "Fix-it: docker tag … localhost:5000/ob/site:2.0, then push" c_v2
check 15 core    "incident.md has Symptom, Cause and Fix"         "Fix-it: fill in all three lines" c_incident
check 5  stretch "Multi-platform index readable"                  "Step 6" c_platform
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0009/verify.sh.tmp ~/codekerdos/labs/0009/verify.sh && chmod +x ~/codekerdos/labs/0009/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0009/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0009/verify.sh
```

| Check | Points |
|---|---|
| Private registry, tag 1.0, pinned digest | 30 |
| Tag moved · digest still v1 · base pinned | 40 |
| Fix-it: 2.0 in your registry · `incident.md` | 30 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0009/verify-result.txt`
2. `~/codekerdos/labs/0009/pinned.txt`, `~/codekerdos/labs/0009/pinned-from.txt`, `~/codekerdos/labs/0009/incident.md`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Bind for 127.0.0.1:5000 failed: port is already allocated` | Another registry (or app) uses 5000 | `docker ps --filter publish=5000`; remove it |
| `http: server gave HTTP response to HTTPS client` | You used an address other than `localhost`/`127.0.0.1` | Use `localhost:5000` for this lab |
| `denied: requested access to the resource is denied` | The name has no registry part, so Docker tried Docker Hub | Tag with `localhost:5000/…` first |
| `curl … tags/list` prints `NAME_UNKNOWN` | Nothing pushed to that repository yet | Push first; check spelling `ob/site` |
| `RepoDigests` is empty (`[]`) | The image was built locally and never pushed or pulled | Push it; the digest appears after the push |
| `manifest unknown` when running by digest | Typo in the digest, or the registry volume was deleted | `cat pinned.txt`; don't remove `ob-registry-data` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** `verify.sh`, you can keep the registry (Session 4 doesn't need it) or remove it with its data:

```bash
docker rm -f ob-registry && docker volume rm ob-registry-data
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Full image name: `registry/repository:tag@digest`. No registry part = **Docker Hub**.
- **Tags move, digests don't.** A digest is a fingerprint of the content.
- Deploy **by digest** (`name:tag@sha256:…`); make release tags immutable; never deploy `latest`.
- Pin base images by digest and update them on purpose.
- `docker tag` adds a name, `docker push` uploads to the registry in that name.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Image naming: tags and digests](https://docs.docker.com/get-started/docker-concepts/building-images/build-tag-and-publish-an-image/) · [`docker image tag`](https://docs.docker.com/reference/cli/docker/image/tag/) · [`docker image push`](https://docs.docker.com/reference/cli/docker/image/push/)
- [Pull an image by digest](https://docs.docker.com/reference/cli/docker/image/pull/#pull-an-image-by-digest-immutable-identifier)
- [Registry (Distribution) docs](https://distribution.github.io/distribution/) · [Multi-platform images](https://docs.docker.com/build/building/multi-platform/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 3 notes](notes-session-03.md) · [Session 3 quiz](quiz-session-03.md)
