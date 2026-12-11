# 0002 — Docker Command Basics: Images and Containers

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 1 · Beginner | 1 · Install & First Commands | ⭐ Core 35 min · 🚀 Stretch 10 min | 🟢 Free | Docker Engine 29, `ubuntu:24.04` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

You installed Docker in [0001](0001-install-docker-engine-wsl2.md). Now you learn the **dozen
commands you'll use every day**, one at a time, and see what each one does to images and containers.

### The life of a container

A container moves through a few simple states. Every command in this lab moves it from one state to
another:

```text
            docker run  (= create + start)
image ──────────────────────────────────────►  Running ──── main program ends ────►  Exited
                                                 ▲   │                                  │
                                    docker start │   │ docker stop                      │
                                                 │   ▼                                  │
                                                 └── Exited ◄───────────────────────────┘
                                                       │
                                            docker rm  ▼
                                                     (gone)
```

| Rule | Why it matters |
|---|---|
| A container lives **as long as its main program runs** | When the program finishes, the container stops (`Exited`) |
| A stopped container **still exists**, with its files | You can start it again; `docker ps -a` shows it |
| `docker rm` deletes the container **and every change made inside it** | Data you need must live outside the container (Session 5) |
| Removing a container never touches the **image** | You can create a new container from the image at any time |

### How every Docker command is built

```text
docker   <object>    <action>   [options]          <arguments>
docker   container   run        -d --name web      nginx:1.30-alpine
docker   image       ls
docker   ps                     -a                 ← short form of "docker container ls -a"
```

### Your scenario

> 🎫 **Ticket OB-104 · from your onboarding buddy:** "On call you'll need to look at containers fast:
> what's running, what stopped, what it printed, what's inside. Practise the daily commands on a
> plain Ubuntu image, then leave me one container called `ob-notes` running with your name inside,
> so I can check you got it."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Read and build Docker commands: `docker <object> <action> [options]`
- Pull an image with a **pinned tag** and list local images
- Run containers three ways: one-off, interactive and in the background
- List, start, stop, inspect and remove containers by **name**
- Run a command inside a running container with `docker exec`
- Clean up without deleting things you need

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0001](0001-install-docker-engine-wsl2.md) done | `docker version` shows Client **and** Server without `sudo` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

```bash
mkdir -p ~/codekerdos/labs/0002 && cd ~/codekerdos/labs/0002
docker version --format 'Client {{.Client.Version}} · Server {{.Server.Version}}'
docker rm -f ob-shell ob-sleeper ob-busy ob-notes 2>/dev/null; true
```

**🔍 What the commands do:** the last line removes containers left over from an earlier attempt at
this lab, so you always start clean. `2>/dev/null; true` hides the error if they don't exist.

✅ **Checkpoint:** `Client 29.x · Server 29.x`

---

### ⭐ Step 1 — Ask Docker for Help

```bash
docker --help | head -30
docker container --help
docker run --help | grep -E -- '--name|--rm|--detach|--interactive|--tty'
```

**🔍 What you see:** `docker --help` lists the **objects** (`container`, `image`, `network`, `volume`, …)
and the common shortcuts (`run`, `ps`, `images`, …). Every object has its own `--help`. When you
forget an option, `--help` is faster than a search engine.

| Long form (clear) | Short form (common) |
|---|---|
| `docker container ls` | `docker ps` |
| `docker container ls -a` | `docker ps -a` |
| `docker image ls` | `docker images` |
| `docker container rm` | `docker rm` |
| `docker image rm` | `docker rmi` |

---

### ⭐ Step 2 — Pull an Image and List Your Images

```bash
docker pull ubuntu:24.04
docker image ls
docker image ls ubuntu
```

**🔍 What the commands do**

- `docker pull` downloads an image from Docker Hub without running it.
- An image name has two parts: **repository** `ubuntu` and **tag** `24.04`. The tag is the version.
- `docker image ls` shows each image with its **ID** and two sizes: **CONTENT SIZE** is what was
  downloaded (compressed, about 30 MB here) and **DISK USAGE** is what it takes on disk once
  unpacked (about 100 MB). That's tiny next to a full Ubuntu installation, because the image holds
  only the basic files and **no kernel**: containers use the host's kernel.
- The **EXTRA** column shows `U` when a container is **u**sing the image.

> 💡 **Always write the tag.** `docker pull ubuntu` means `ubuntu:latest`, and `latest` changes
> whenever a new Ubuntu comes out. Your lab (or your server) would quietly get a different system.
> **Pin the version**: `ubuntu:24.04`.

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| `docker image ls ubuntu` | A row starting `ubuntu:24.04   <id>`, with sizes in the tens of MB (exact numbers vary) |

---

### ⭐ Step 3 — Run a One-Off Command

```bash
docker run --rm ubuntu:24.04 cat /etc/os-release
docker run --rm ubuntu:24.04 echo "Hello from inside a container"
docker ps -a
```

**🔍 What happened:** each `docker run` created a **new** container, ran **one** command in it, and the
container stopped as soon as the command finished. `--rm` deleted it right away, so `docker ps -a`
doesn't list them. Containers can be this short-lived: seconds, not days.

✅ **Checkpoint:** the first command prints `PRETTY_NAME="Ubuntu 24.04.x LTS"`, and `docker ps -a`
shows **no** Ubuntu containers.

---

### ⭐ Step 4 — Work Inside an Interactive Container

```bash
docker run -it --name ob-shell ubuntu:24.04 bash
```

Your prompt changes to something like `root@3f2a1b4c5d6e:/#`. You're **inside** the container. Run:

```bash
hostname
ps aux
ls /
echo "I was here" > /tmp/hello.txt
cat /tmp/hello.txt
exit
```

**🔍 What you see**

| Command | What it shows |
|---|---|
| `-it` | `-i` keeps input open and `-t` gives you a terminal, so you can type into the container |
| `--name ob-shell` | Gives the container a name you choose. Without it Docker invents one like `eager_turing` |
| `hostname` | The container's **ID** (short form). Each container has its own hostname |
| `ps aux` | Only **two** processes: `bash` (process **1**) and `ps` itself. The container can't see the host's other programs |
| `exit` | Ends `bash`, the main program, so the container **stops** |

Back on Ubuntu (your normal prompt), look at the container:

```bash
docker ps
docker ps -a
```

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| `docker ps` | `ob-shell` is **not** listed (it isn't running) |
| `docker ps -a` | `ob-shell` with status `Exited (0) … ago` |

---

### ⭐ Step 5 — Start the Same Container Again

```bash
docker start -ai ob-shell
```

Inside the container again:

```bash
cat /tmp/hello.txt
exit
```

**🔍 What happened:** `docker start` restarted the **same** container (`-a` attaches your terminal,
`-i` keeps input open). Your file is still there, because a **stopped** container keeps its files.
Only `docker rm` throws them away.

✅ **Checkpoint:** `I was here`

---

### ⭐ Step 6 — Run a Container in the Background

Most real containers (web servers, databases) run in the **background** for days:

```bash
docker run -d --name ob-sleeper ubuntu:24.04 sleep 3600
docker ps
docker logs ob-sleeper
docker exec ob-sleeper ps aux
docker exec -it ob-sleeper bash
```

Inside, run `ls /tmp`, then `exit`. Then check the container again:

```bash
docker ps --filter name=ob-sleeper
```

**🔍 What the commands do**

| Command | Meaning |
|---|---|
| `-d` | **Detached**: start in the background and give the terminal back. Docker prints the full container ID |
| `sleep 3600` | The main program: wait one hour. The container runs as long as it does |
| `docker logs` | Shows what the main program printed. `sleep` prints nothing, so it's empty |
| `docker exec ob-sleeper ps aux` | Runs an **extra** program inside a **running** container |
| `docker exec -it … bash` | Opens a shell inside it. `exit` ends only that shell, not the main program, so the container keeps running |

✅ **Checkpoint:** after `exit`, `docker ps --filter name=ob-sleeper` still shows it `Up … minutes`.

---

### ⭐ Step 7 — Stop It, and Notice the Wait

```bash
time docker stop ob-sleeper
docker ps -a --filter name=ob-sleeper
```

**🔍 Why did it take about 10 seconds?** `docker stop` first politely asks the main program to finish
(signal **SIGTERM**). `sleep` running as process 1 ignores the request, so after **10 seconds** Docker
forces it to stop (signal **SIGKILL**). The status shows `Exited (137)`: 137 means "killed".
A well-written app finishes in under a second; Session 4 shows how to build images that stop
cleanly.

✅ **Checkpoint:** `real 0m10.…s` and `Exited (137)`

---

### ⭐ Step 8 — Find Information Fast

```bash
docker ps -a --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'
docker inspect ob-shell | head -20
docker inspect --format '{{.State.Status}} since {{.State.StartedAt}}' ob-shell
docker inspect --format '{{.Config.Image}}' ob-sleeper
```

**🔍 What the commands do**

- `--format 'table …'` shows only the columns you want. `{{.Names}}` etc. are **fields**.
- `docker inspect` prints **everything** Docker knows about a container as JSON: its image, state,
  settings and network. `--format` picks out one value.
- You can use the **name** or the **ID** (even just the first 3–4 characters of the ID). Use names in
  notes and scripts, because IDs change every time a container is recreated.

✅ **Checkpoint:** a 3-column table; `exited since 2026-…`; `ubuntu:24.04`

---

### ⭐ Step 9 — Remove Things Safely

```bash
docker run -d --name ob-busy ubuntu:24.04 sleep 600
docker rm ob-busy
```

The second command **fails on purpose**: Docker won't delete a running container. Read the message,
then remove things the right way:

```bash
docker rm -f ob-busy
docker rm ob-shell ob-sleeper
docker ps -a --filter name=ob-
docker system df
```

**🔍 What the commands do**

- `docker rm` deletes **stopped** containers; you can list several names at once.
- A running container needs `docker stop` first, or `docker rm -f` (**f**orce: stop with SIGKILL and
  delete in one go).
- `docker system df` shows how much disk images, containers, volumes and the build cache use.

> ⚠️ **Be careful with clean-up "everything" commands** such as `docker system prune -a` or
> `docker rm -f $(docker ps -aq)`. They delete **every** stopped container and unused image on the
> machine, not just yours. On a shared server that can mean another team's work. Remove things **by
> name**.

✅ **Checkpoint:**

| Check | Expected |
|---|---|
| `docker rm ob-busy` | `cannot remove container "ob-busy": container is running: stop the container before removing or force remove` |
| `docker ps -a --filter name=ob-` | no `ob-busy`, `ob-shell` or `ob-sleeper` |

---

### ⭐ Step 10 — Your Turn: Leave `ob-notes` for Your Buddy

Without copying a finished command, use what you learned to:

1. Start a container named **`ob-notes`** from **`ubuntu:24.04`** that keeps running in the background
   (hint: the main program can be `sleep infinity`).
2. Use `docker exec` to write the file `/tmp/notes.txt` inside it, containing the line
   `Owner: <your name>`.
3. Check that the container is still running and the file is there.

<details>
<summary>💡 <b>Click to view</b> — solution (try first!)</summary>

```bash
docker run -d --name ob-notes ubuntu:24.04 sleep infinity
docker exec ob-notes sh -c 'echo "Owner: Asha Rao" > /tmp/notes.txt'
docker exec ob-notes cat /tmp/notes.txt
docker ps --filter name=ob-notes
```

`sh -c '…'` is needed because `>` is a shell feature: without it, the `>` would run on **your**
Ubuntu, not inside the container.

</details>

✅ **Checkpoint:** `docker ps` shows `ob-notes` `Up`, and `docker exec ob-notes cat /tmp/notes.txt`
prints your line.

Ticket OB-104 is done.

---

### 🚀 Step 11 — Filters, Quiet Mode and Labels  ·  *stretch*

Real servers run dozens of containers. Find exactly the ones you want:

```bash
docker run -d --name ob-tmp1 --label lab=0002 ubuntu:24.04 sleep 600
docker run -d --name ob-tmp2 --label lab=0002 ubuntu:24.04 sleep 600
docker ps --filter label=lab=0002
docker ps -q --filter label=lab=0002
docker rm -f $(docker ps -aq --filter label=lab=0002)
docker ps -a --filter label=lab=0002
```

**🔍 What it means:** a **label** is a `key=value` tag you attach to a container. `--filter` selects by
label, name, status or image, and `-q` prints only IDs, ready to pass to another command. This is how
you clean up **only your own** containers safely. Teams label every container with `app`, `env` and
`owner`.

✅ **Checkpoint:** the last command lists nothing.

---

## 🧪 Fix-it: Two Errors Everyone Meets  ·  ~5 min

> 🎫 **Incident OB-105:** "A new joiner's script fails with two different errors. Explain both and
> fix them."

Run these and read each error:

```bash
docker run -d --name ob-notes ubuntu:24.04 sleep infinity
docker image rm ubuntu:24.04
```

1. **First error:** why can't Docker create this container? Find a fix that does **not** delete your
   `ob-notes` container.
2. **Second error:** why can't Docker delete the image? Which container blocks it?

<details>
<summary>💡 <b>Click to view</b> — hint</summary>

1. `Conflict. The container name "/ob-notes" is already in use by container "…"`: names are unique.
   Use another name (`--name ob-notes-2`), or remove the old container if you really want to replace it.
2. `conflict: unable to delete ubuntu:24.04 (must be forced) - container … is using its referenced
   image …`: `docker ps -a --filter ancestor=ubuntu:24.04` shows which container. Never force-delete
   an image without knowing what uses it.

</details>

Record both in `~/codekerdos/labs/0002/incident.md`:

```bash
cat > ~/codekerdos/labs/0002/incident.md <<'EOF'
Symptom: <first error message>
Cause:   <why>
Fix:     <what you did>
Symptom: <second error message>
Cause:   <why>
Fix:     <what you did, or why you left it>
EOF
code ~/codekerdos/labs/0002/incident.md
```

> If you created `ob-notes-2` while testing, remove it: `docker rm -f ob-notes-2`. Leave `ob-notes`
> running.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- **Pinned tags** (`ubuntu:24.04`, `nginx:1.30-alpine`), never a bare name or `latest`. Session 3
  goes one step further and pins by **digest**.
- **Names and labels**, never copied IDs, in runbooks and scripts.
- **No one runs `docker system prune -a`** on a shared server. Clean-up is scheduled and targeted,
  usually by label or age (`--filter until=24h`).
- Nobody "fixes" a production container by `exec`-ing into it and changing files: the change is lost
  when it's recreated. Fixes go into the **image** (Session 4).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (copy the whole block into your terminal)</summary>

```bash
mkdir -p ~/codekerdos/labs/0002
cat > ~/codekerdos/labs/0002/verify.sh <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0002 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0002/verify-result.txt for submission.
set -u
LAB=0002; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
c_image()    { docker image inspect ubuntu:24.04; }
c_running()  { [ "$(ci ob-notes '{{.State.Status}}')" = running ]; }
c_from()     { [ "$(ci ob-notes '{{.Config.Image}}')" = "ubuntu:24.04" ]; }
c_bg()       { [ "$(ci ob-notes '{{.Config.Tty}}')" = false ] && ci ob-notes '{{join .Config.Cmd " "}}' | grep -q '^sleep'; }
c_notes()    { docker exec ob-notes cat /tmp/notes.txt | grep -Eq '^Owner: *[^< ]'; }
c_clean()    { [ -z "$(docker ps -aq --filter name='^ob-shell$' --filter name='^ob-sleeper$' --filter name='^ob-busy$' --filter name='^ob-notes-2$')" ]; }
c_incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$DIR/incident.md")" -ge 6 ]; }
c_labels()   { [ -z "$(docker ps -aq --filter label=lab=0002)" ] && [ -z "$(docker ps -aq --filter name='^ob-tmp')" ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — finish lab 0001 first."; exit 1; }
check 10 core    "Image ubuntu:24.04 is present (pinned tag)"     "Step 2: docker pull ubuntu:24.04" c_image
check 20 core    "Container ob-notes is running"                  "Step 10: docker run -d --name ob-notes …" c_running
check 10 core    "ob-notes was created from ubuntu:24.04"         "Step 10: use the pinned tag, not ubuntu or ubuntu:latest" c_from
check 10 core    "ob-notes runs a background sleep program"       "Step 10: -d … sleep infinity (no -it)" c_bg
check 20 core    "/tmp/notes.txt in ob-notes has 'Owner: <name>'" "Step 10: docker exec ob-notes sh -c 'echo \"Owner: …\" > /tmp/notes.txt'" c_notes
check 10 core    "No leftovers: ob-shell, ob-sleeper, ob-busy …"   "Step 9 / Fix-it: docker rm -f <name>" c_clean
check 20 core    "incident.md explains both errors"               "Fix-it: six lines, Symptom/Cause/Fix twice" c_incident
check 10 stretch "Labelled test containers cleaned up"            "Step 11: docker rm -f \$(docker ps -aq --filter label=lab=0002)" c_labels
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
chmod +x ~/codekerdos/labs/0002/verify.sh
```

</details>

```bash
~/codekerdos/labs/0002/verify.sh
```

| Check | Points |
|---|---|
| Pinned image present | 10 |
| `ob-notes` running, from `ubuntu:24.04`, in the background | 40 |
| `notes.txt` written with `docker exec` | 20 |
| No leftovers · `incident.md` explains both errors | 30 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

> 🚀 The stretch check also passes if you skipped Step 11 (there's nothing to clean up). It's there
> to catch labelled containers left running.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0002/verify-result.txt`
2. `~/codekerdos/labs/0002/incident.md`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Unable to find image 'ubuntu:24.04' locally`, then a download | Normal: the image wasn't on your machine yet | Nothing; `docker run` pulls automatically |
| `manifest for ubuntu:24.4 not found` | Typo in the tag | Check the tag on Docker Hub: `24.04` |
| `Conflict. The container name "/ob-…" is already in use` | A container with that name exists, maybe stopped | `docker ps -a`; pick another name, or `docker rm` the old one |
| `Error response from daemon: container … is not running` with `exec` | `exec` works only on **running** containers | `docker start <name>` first |
| Container exits immediately after `docker run -d ubuntu:24.04` | No long-running main program: `bash` without `-it` exits at once | Give it a program that keeps running, e.g. `sleep infinity` |
| `You cannot remove a running container` | `docker rm` on a running container | `docker stop <name>` first, or `docker rm -f <name>` |
| Prompt stays `root@…:/#` | You're still inside a container | Type `exit` |
| `>` in `docker exec` created a file on your Ubuntu instead | The shell on **your** side handled `>` | Wrap it: `docker exec <name> sh -c '… > /tmp/file'` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**Keep `ob-notes` running until you've run `verify.sh`.** Then:

```bash
docker rm -f ob-notes ob-notes-2 ob-tmp1 ob-tmp2 2>/dev/null; true
```

Keep the `ubuntu:24.04` image; later labs use it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Commands follow `docker <object> <action> [options] <arguments>`; `--help` works at every level.
- A container runs **as long as its main program runs**. A stopped container keeps its files until
  `docker rm`.
- `docker run` = create + start. Use `-it` to work inside a container and `-d` to run it in the
  background.
- `docker exec` runs an extra program in a **running** container; `docker logs` shows what the main
  program printed.
- Pin tags, use names and labels, and never run machine-wide clean-ups on shared servers.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Docker CLI reference](https://docs.docker.com/reference/cli/docker/)
- [`docker run`](https://docs.docker.com/reference/cli/docker/container/run/) · [`docker exec`](https://docs.docker.com/reference/cli/docker/container/exec/) · [`docker ps`](https://docs.docker.com/reference/cli/docker/container/ls/) · [`docker inspect`](https://docs.docker.com/reference/cli/docker/inspect/)
- [Format command output](https://docs.docker.com/engine/cli/formatting/) · [Filter commands](https://docs.docker.com/engine/cli/filter/)
- [Prune unused objects](https://docs.docker.com/engine/manage-resources/pruning/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0003 — Your First Web Container](0003-first-web-container.md)
