# 0012 — Ship It: Push to Docker Hub Safely

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 1 · Beginner | 4 · Dockerfiles & Docker Hub | ⭐ Core 25 min · 🚀 Stretch 10 min | 🟢 Free (Docker Hub personal account) | Docker Engine 29, Docker Hub, a browser |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

Until now your images lived only on your laptop (and a registry on your laptop). To run them anywhere
else (a teammate's machine, a server, Kubernetes in a few weeks) they must be in a **registry** those
machines can reach. Docker Hub is the default public registry, and the one most open-source images
come from.

### Signing in safely

| Do | Don't |
|---|---|
| Sign in with a **personal access token** (PAT), with only the permissions the job needs | Use your Docker Hub **password** on the command line |
| Pipe the token in with `--password-stdin` | Type `-p <secret>` (it lands in your shell history and process list) |
| Give each machine or pipeline its **own** token, and delete it when it's no longer used | Share one token everywhere |
| `docker logout` on shared machines | Leave credentials on a machine others can use |

> ⚠️ After `docker login`, the credential is saved in `~/.docker/config.json`. Without a credential
> helper it's only **base64-encoded**, which is not encryption. Anyone who can read that file can push
> as you. Production machines use a **credential helper** (Session 14 uses one for AWS).

### Tags for a release

A release usually gets **more than one tag** pointing to the same image:

```text
yourname/orbit-catalog-api:1.0.1   ← exact version: never reused
yourname/orbit-catalog-api:1.0     ← "latest patch of 1.0": moves with each patch release
```

![Docker Hub push flow: create a personal access token in the browser, docker login with --password-stdin, docker tag with your namespace, docker push uploads layers and returns a digest, another machine pulls by tag or digest; the credential is stored in ~/.docker/config.json](images/0012-docker-hub.svg)

### Your scenario

> 🎫 **Ticket OB-405 · from the catalog team:** "Our QA team works on other machines. Publish
> `catalog-api` **1.0.1** to Docker Hub as `orbit-catalog-api`, with tags `1.0.1` and `1.0`, signed in
> the safe way. Send us the digest so QA tests exactly what you pushed."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Create a Docker Hub personal access token with the right permissions
- Sign in with `docker login --password-stdin` without exposing the token
- Tag an image with your namespace and push several tags
- Pull and run your image **by digest**, as another machine would
- Diagnose a push denied because of token permissions

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| A Docker Hub account ([0000 Step 9](../../../../orientation/session-00-orientation/0000-pre-class-setup-wsl2.md)) | You can sign in at <https://hub.docker.com> |
| [0010](0010-containerize-node-app.md) done (recommended) | `docker image ls ob/catalog-api` shows `1.0.1`; Step 0 builds a stand-in if not |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

Replace `your-dockerhub-username` with **your** Docker Hub username (lowercase):

```bash
mkdir -p ~/codekerdos/labs/0012 && cd ~/codekerdos/labs/0012
echo "your-dockerhub-username" > ~/codekerdos/labs/0012/dockerhub-user.txt
export DH_USER="$(cat ~/codekerdos/labs/0012/dockerhub-user.txt)"
export REPO="$DH_USER/orbit-catalog-api"
echo "Pushing to: docker.io/$REPO"

# Stand-in image if lab 0010 wasn't done on this machine
docker image inspect ob/catalog-api:1.0.1 >/dev/null 2>&1 || {
  mkdir -p /tmp/ob-standin
  cat > /tmp/ob-standin/Dockerfile <<'EOF'
FROM node:26-alpine
USER node
EXPOSE 3000
CMD ["node", "-e", "require('http').createServer((q, r) => r.end('{\"status\":\"ok\"}')).listen(3000)"]
EOF
  docker build -q -t ob/catalog-api:1.0.1 /tmp/ob-standin; }
docker image ls ob/catalog-api
```

✅ **Checkpoint:** `Pushing to: docker.io/<your username>/orbit-catalog-api`, and `ob/catalog-api:1.0.1` listed.

> 💡 Opened a new terminal? Re-run the two `export` lines.

---

### ⭐ Step 1 — Create a Read & Write Access Token

In your browser:

1. Go to <https://app.docker.com> → your avatar → **Account settings** → **Personal access tokens**.
2. **Generate new token**. Description: `wsl-laptop-labs`. Expiration: **30 days**. Access permissions:
   **Read & Write**.
3. Copy the token. Docker Hub shows it **only once**.

**🔍 Why a token:** a token can be limited (read-only, or read & write, no delete), can expire, and can
be deleted on its own if a laptop is lost, without changing your password or breaking your other machines.

---

### ⭐ Step 2 — Sign In Without Exposing the Token

```bash
read -rsp "Paste your Docker Hub token (input hidden): " DH_TOKEN; echo
printf '%s' "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
unset DH_TOKEN
grep -c '"https://index.docker.io/v1/"' ~/.docker/config.json
```

**🔍 What the commands do**

- `read -rsp` asks for the token **without showing it** and without saving it in shell history.
- `--password-stdin` makes `docker login` read the token from the pipe, so it never appears in the
  process list either.
- `unset` removes it from the shell's memory afterwards.
- The last line confirms a saved credential exists for Docker Hub (`index.docker.io`).

✅ **Checkpoint:** `Login Succeeded`, then `1`. (A warning that credentials are stored unencrypted is
expected on a laptop without a credential helper; read the ⚠️ box in the Overview.)

---

### ⭐ Step 3 — Tag and Push Two Tags

```bash
docker tag ob/catalog-api:1.0.1 "$REPO:1.0.1"
docker tag ob/catalog-api:1.0.1 "$REPO:1.0"
docker image ls "$REPO"

docker push "$REPO:1.0.1"
docker push "$REPO:1.0"
```

**🔍 What happened:** both tags point to the **same image ID**. The first push uploads the layers; the
second only adds a tag (`Layer already exists`). Docker Hub creates the repository on the first push.

✅ **Checkpoint:** each push ends with `1.0.1: digest: sha256:…` / `1.0: digest: sha256:…`, the **same** digest.

---

### ⭐ Step 4 — Record the Digest and See It on Docker Hub

```bash
docker buildx imagetools inspect "$REPO:1.0.1" | head -5
docker buildx imagetools inspect "$REPO:1.0.1" --format '{{.Name}}@{{.Manifest.Digest}}' | sed 's/:1.0.1@/@/' | tee ~/codekerdos/labs/0012/release-1.0.1.txt
```

Open `https://hub.docker.com/r/<your username>/orbit-catalog-api/tags` in the browser.

**🔍 What it does:** `imagetools inspect` asks the **registry** (not your laptop) what the tag points to.
`release-1.0.1.txt` is what you send QA: `docker.io/<you>/orbit-catalog-api@sha256:…`.

> 💡 Docker Hub makes new repositories **public** on free accounts unless you changed the default. For
> this course that's fine: the image holds no secrets. Company images live in **private** repositories
> or a private registry (Session 14).

✅ **Checkpoint:** a line `docker.io/<you>/orbit-catalog-api@sha256:<64 hex>` in the file, and both tags
visible on the website.

---

### ⭐ Step 5 — Pull and Run It Like the QA Machine Would

```bash
docker image rm "$REPO:1.0.1" "$REPO:1.0" >/dev/null
docker run -d --name ob-qa -p 3002:3000 "$(cat ~/codekerdos/labs/0012/release-1.0.1.txt)"
sleep 5
curl -s http://localhost:3002/health; echo
docker inspect ob-qa --format 'Running image: {{.Config.Image}}'
```

**🔍 What happened:** with the local tags gone, Docker pulled the image **by digest** from Docker Hub,
exactly as QA's machine will. QA runs the same bytes you tested, even if someone pushes over `1.0` later.

✅ **Checkpoint:** `{"status":"ok",…}` and `Running image: docker.io/<you>/orbit-catalog-api@sha256:…`

Ticket OB-405 is done. Keep `ob-qa` running for `verify.sh`.

---

### 🚀 Step 6 — Add a Description and Check the Pull Limits  ·  *stretch*

1. On Docker Hub, open your repository → **General** → add a short description and a README (what the
   image is, how to run it, which port, which environment variables).
2. Check your pull limits:

```bash
TOKEN=$(curl -s "https://auth.docker.io/token?service=registry.docker.io&scope=repository:ratelimitpreview/test:pull" \
  | python3 -c 'import sys, json; print(json.load(sys.stdin)["token"])')
curl -s --head -H "Authorization: Bearer $TOKEN" \
  https://registry-1.docker.io/v2/ratelimitpreview/test/manifests/latest | grep -i ratelimit
```

**🔍 What it means:** Docker Hub limits how many images an **anonymous IP address** can pull in a time
window, and allows more for signed-in accounts. A whole classroom or office behind one public IP shares the
anonymous limit, which is why everyone signs in, and why companies use a **pull-through cache** registry.

---

## 🧪 Fix-it: "Push Denied" From the CI Machine  ·  ~7 min

> 🎫 **Incident OB-406:** "Our CI machine signs in to Docker Hub fine, but every push fails. It uses the
> token called `ci-readonly`. The pipeline worked last week with a different token."

Reproduce it:

1. In Docker Hub, create **another** token: description `ci-readonly`, permissions **Read-only**.
2. Sign in with it and try to push a new version:

```bash
read -rsp "Paste the READ-ONLY token: " DH_TOKEN; echo
printf '%s' "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin; unset DH_TOKEN
docker tag ob/catalog-api:1.0.1 "$REPO:1.0.2"
docker push "$REPO:1.0.2"
```

3. Read the error. Sign-in **succeeded**, so why does the push fail?
4. Fix it: sign in again with your **Read & Write** token, push `1.0.2`, then **delete** the `ci-readonly`
   token in Docker Hub (unused tokens are a risk).

<details>
<summary>✅ <b>Click to view</b> — answers to questions 3–4, with the commands</summary>

3. The push fails with `unauthorized: access token has insufficient scopes` (or `denied: requested access to
   the resource is denied`). Signing in only needs **read** access; pushing needs **write**. The token works,
   it just isn't allowed to write.
4. Sign in again with your **Read & Write** token, push, then delete `ci-readonly` in Docker Hub
   (**Account settings → Personal access tokens → ci-readonly → Delete**):
   ```bash
   read -rsp "Paste the READ & WRITE token: " DH_TOKEN; echo
   printf '%s' "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin; unset DH_TOKEN
   docker push "$REPO:1.0.2"
   docker buildx imagetools inspect "$REPO:1.0.2" | head -3
   ```
   `Login Succeeded`, the push ends with a `digest: sha256:…` line, and `imagetools inspect` shows the tag.

</details>

```bash
cat > ~/codekerdos/labs/0012/incident.md <<'EOF'
Symptom: <what you saw: the exact error or status>
Cause:   <why it happened, with your evidence>
Fix:     <what you did, and how you proved it works>
EOF
code ~/codekerdos/labs/0012/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0012/incident.md <<'EOF'
Symptom: docker login with the ci-readonly token said Login Succeeded, but docker push $REPO:1.0.2 failed with "unauthorized: access token has insufficient scopes"
Cause:   the ci-readonly token is Read-only: signing in only needs read access, pushing needs write, so Docker Hub refused the push
Fix:     signed in again with the Read & Write token (via --password-stdin), pushed 1.0.2 (a digest was printed and imagetools inspect shows the tag), and deleted the ci-readonly token in Docker Hub
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0012/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Pipelines push images; people don't. Each pipeline has its **own**, minimally-permissioned,
  **expiring** token stored in the CI system's secret store.
- Servers that only pull get **read-only** credentials.
- Credentials on servers live in a **credential helper** (OS keychain, `pass`, or a cloud helper such as
  `docker-credential-ecr-login`), not base64 in `config.json`.
- Releases are announced **by digest**; `X.Y` tags may move, `X.Y.Z` tags never do.
- Company images are private, in a company registry close to the servers (Session 14: Amazon ECR).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Run `verify.sh` **before** you log out (it reads your repository on Docker Hub):

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0012
cat > ~/codekerdos/labs/0012/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0012 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0012/verify-result.txt for submission.
set -u
LAB=0012; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
U="$(cat "$DIR/dockerhub-user.txt" 2>/dev/null)"; R="$U/orbit-catalog-api"
hubdigest() { docker buildx imagetools inspect "$R:$1" --format '{{.Manifest.Digest}}' 2>/dev/null; }
c_user()     { [ -n "$U" ] && [ "$U" != "your-dockerhub-username" ]; }
c_login()    { grep -q 'index.docker.io' "$HOME/.docker/config.json"; }
c_101()      { [ -n "$(hubdigest 1.0.1)" ]; }
c_10()       { [ -n "$(hubdigest 1.0)" ] && [ "$(hubdigest 1.0)" = "$(hubdigest 1.0.1)" ]; }
c_release()  { grep -Eq "^docker.io/$U/orbit-catalog-api@sha256:[0-9a-f]{64}$" "$DIR/release-1.0.1.txt" \
               && [ "$(cut -d@ -f2 "$DIR/release-1.0.1.txt")" = "$(hubdigest 1.0.1)" ]; }
c_qa()       { [ "$(ci ob-qa '{{.State.Status}}')" = running ] && ci ob-qa '{{.Config.Image}}' | grep -q '@sha256:'; }
c_102()      { [ -n "$(hubdigest 1.0.2)" ]; }
c_history()  { ! grep -Eq 'dckr_pat_[A-Za-z0-9_-]{10,}' "$HOME/.bash_history" 2>/dev/null; }
NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
check 5  core    "Docker Hub username set in dockerhub-user.txt"  "Step 0: echo <username> > ~/codekerdos/labs/0012/dockerhub-user.txt" c_user
check 10 core    "Signed in to Docker Hub"                        "Step 2: docker login … --password-stdin" c_login
check 15 core    "Tag 1.0.1 is on Docker Hub"                     "Step 3: docker push \$REPO:1.0.1" c_101
check 10 core    "Tag 1.0 points to the same digest as 1.0.1"     "Step 3: tag and push \$REPO:1.0" c_10
check 15 core    "release-1.0.1.txt holds the correct digest"     "Step 4" c_release
check 15 core    "ob-qa runs the image pulled by digest"          "Step 5" c_qa
check 10 core    "Tag 1.0.2 pushed after fixing the token"        "Fix-it: log in with the Read & Write token, push 1.0.2" c_102
check 10 core    "No access token in your shell history"          "Use read -rsp and --password-stdin; remove the line from ~/.bash_history" c_history
check 10 core    "incident.md has Symptom, Cause and Fix"         "Fix-it: fill in all three lines" c_incident
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0012/verify.sh.tmp ~/codekerdos/labs/0012/verify.sh && chmod +x ~/codekerdos/labs/0012/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0012/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0012/verify.sh
```

| Check | Points |
|---|---|
| Username · signed in | 15 |
| Tags `1.0.1` and `1.0` on Docker Hub · digest recorded | 40 |
| QA container by digest | 15 |
| Fix-it `1.0.2` · no token in history · `incident.md` | 30 |
| **Pass mark** | **70 of the 100 core points** |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0012/verify-result.txt`
2. `~/codekerdos/labs/0012/release-1.0.1.txt` and `~/codekerdos/labs/0012/incident.md`
3. A screenshot of your repository's **Tags** page on Docker Hub

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Error response from daemon: Get "https://registry-1.docker.io/v2/": unauthorized: incorrect username or password` | Wrong username (email instead of username), or the token was pasted incompletely | Use the **username** shown on Docker Hub; paste the whole token |
| `denied: requested access to the resource is denied` on push | The name's namespace isn't yours, or the token is read-only | `echo $REPO` must start with **your** username; use a Read & Write token |
| `invalid reference format: repository name must be lowercase` | Username or repo has capital letters | Use lowercase |
| `toomanyrequests` | Pull rate limit reached | Sign in; wait for the window to pass |
| `imagetools inspect` fails with `not found` | Push didn't finish, or private repo while signed out | Push again; sign in |
| `$REPO` is empty | New terminal | Re-run the `export` lines from Step 0 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** `verify.sh`:

```bash
docker rm -f ob-qa 2>/dev/null
docker logout
grep -c 'index.docker.io' ~/.docker/config.json; true
```

`docker logout` removes the saved credential (the last line should print `0`). Keep the repository on
Docker Hub: you'll use it again. On a **shared** machine, always log out.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Sign in with a **personal access token** via `--password-stdin`: never your password, never `-p`.
- Tokens get only the permissions they need (read-only vs read & write), expire, and are deleted when unused.
- `config.json` stores credentials base64-encoded, not encrypted: use a credential helper on real machines,
  and `docker logout` on shared ones.
- Tag with your namespace (`you/repo:1.0.1`), push exact versions plus moving `X.Y` tags, and hand over
  the **digest**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Personal access tokens](https://docs.docker.com/security/access-tokens/) · [`docker login`](https://docs.docker.com/reference/cli/docker/login/) · [Credential stores](https://docs.docker.com/reference/cli/docker/login/#credential-stores)
- [Push images to a repository](https://docs.docker.com/docker-hub/repos/manage/hub-images/push/)
- [Docker Hub usage and pull limits](https://docs.docker.com/docker-hub/usage/)
- [`docker buildx imagetools inspect`](https://docs.docker.com/reference/cli/docker/buildx/imagetools/inspect/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 4 notes](notes-session-04.md) · [Session 4 quiz](quiz-session-04.md) · [Level 1 assignment](assignment-level-1-containerize-python-app.md)
