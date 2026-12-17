# 0000 — Pre-class Setup: Your Linux Workstation with WSL2

| Part of | Session | When | Duration | Cost | Tools |
|---|---|---|---|---|---|
| Orientation | Before Session 1 | **At home, before Session 1** | 40–60 min (plus downloads and one reboot) | 🟢 Free | Windows 10 22H2 / 11, PowerShell, WSL2, Ubuntu 24.04, Windows Terminal, VS Code |

> **Do this before Session 1.** Every Linux lab from Phase 1 on runs in the Ubuntu you prepare here, and
> in Phase 6 you'll install Docker into it. If the setup check doesn't say `READY`, message your trainer **before** class.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

DevOps runs on **Linux**: servers, CI agents and containers all use it. Most of you have a Windows laptop,
so first we give it a real Linux system. It runs inside Windows, starts in about a second and costs nothing.

| Think of it as… | What it really is | Why we need it |
|---|---|---|
| A Linux computer living inside your Windows laptop | **WSL2** (Windows Subsystem for Linux, version 2) | Runs a real Linux kernel, which Docker needs later (Phase 6) |
| The operating system on that Linux computer | **Ubuntu 24.04 LTS** | The same Linux most cloud servers run |
| The manager that starts background services | **systemd** | Starts background services: your own in Phase 2, Docker in Phase 6 |
| Your desk for the course | **`~/codekerdos/labs`** folder | Every lab gets its own folder here |
| A Windows editor that edits Linux files directly | **VS Code + WSL extension** | Edit files without copying them back and forth |

![A Windows laptop runs WSL2 with Ubuntu 24.04 and systemd; the labs folder and base tools live in Ubuntu; VS Code and the browser stay on Windows and reach Ubuntu through the WSL extension and localhost](images/0000-workstation.svg)

> **🤔 Why not Docker Desktop?** Docker Desktop is a Windows/Mac app that needs a paid licence at
> larger companies, and servers never run it. Servers run **Docker Engine** on Linux, and that's
> what you'll install in Phase 6, inside the Ubuntu you prepare now.

### Not on Windows?

| Your laptop | What to do |
|---|---|
| **Linux** (Ubuntu 22.04/24.04/26.04, Debian, Fedora) | Skip Parts A–C. Do Parts D and E. |
| **macOS** | Phases 1–2 run **natively** in the **Terminal** app; the labs show a 🍎 note wherever a command differs. Install Apple's Command Line Tools once (`xcode-select --install`, for `git` and `python3`) and create `~/codekerdos/labs` (Step 7). Labs 0202 and 0203 run on your EC2 instance. For Phase 6 (Docker) you'll create an **Ubuntu 24.04 VM** (for example with [Multipass](https://canonical.com/multipass) or UTM; 4 GB RAM, 40 GB disk) and do Parts D and E inside it. |
| **Locked-down company laptop** | Ask IT to allow WSL2 and virtualization (Part A). If they refuse, tell your trainer now, not on the day. |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Check that a Windows laptop can run WSL2
- Install WSL2 and Ubuntu 24.04, and turn on systemd
- Limit how much memory and CPU WSL2 may use
- Prepare `~/codekerdos/labs` and the base tools the course uses
- Edit Linux files from Windows with VS Code
- Prove the setup with `setup-check.sh`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 What You Need

| Item | Minimum | Recommended |
|---|---|---|
| Windows | Windows 10 version 22H2 (build 19045) | Windows 11 |
| RAM | 8 GB | 16 GB |
| Free disk on `C:` | 30 GB | 50 GB |
| CPU | 4 logical cores with virtualization (VT-x / AMD-V) | 8 logical cores |
| Rights | Administrator on the laptop (once) | — |
| Accounts | A free [Docker Hub](https://hub.docker.com/signup) account (Part E; first used in Phase 6) | — |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Setup Steps

## Part A — Can This Laptop Run WSL2?  ·  ~5 min

Open **PowerShell** (Start → type `PowerShell`):

```powershell
winver
Get-ComputerInfo -Property OsName, OsBuildNumber, CsTotalPhysicalMemory
Get-PSDrive C | Select-Object @{n='FreeGB';e={[math]::Round($_.Free/1GB)}}
```

Then open **Task Manager → Performance → CPU** and look for **Virtualization**.

**🔍 What the commands do**

- `winver` opens a small window with your Windows version.
- `Get-ComputerInfo` prints the Windows build number and the total memory in bytes.
- `Get-PSDrive C` prints the free space on `C:` in GB. WSL keeps Ubuntu's disk on `C:`.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Windows | `OsBuildNumber` | Windows 11, or Windows 10 build **19045** or higher |
| Memory | `CsTotalPhysicalMemory` | `8000000000` or more (8 GB) |
| Virtualization | Task Manager | **Enabled** |
| Disk | `FreeGB` | **30** or more |

> If Virtualization is **Disabled**, restart into the BIOS/UEFI setup (often F2, F10, Del or Esc
> right after power-on) and enable *Intel Virtualization Technology (VT-x)* or *SVM Mode (AMD)*.

---

## Part B — Install WSL2 and Ubuntu 24.04  ·  ~15 min

### Step 1 — Install

Open **PowerShell as Administrator** (right-click → *Run as administrator*):

```powershell
wsl --install -d Ubuntu-24.04
```

Restart Windows if asked. After the restart, an Ubuntu window opens and asks for a **UNIX username**
and **password**. Use a short lowercase name (for example `asha`) and a password you'll remember,
because `sudo` asks for it. Nothing appears on screen while you type the password; that's normal.

<details>
<summary>💡 <b>Click to view</b> — WSL was already installed, or the Microsoft Store is blocked</summary>

- `wsl --install` only prints help text → WSL is already installed. Run `wsl --install -d Ubuntu-24.04`.
- Store blocked by company policy → `wsl --install --web-download -d Ubuntu-24.04`
- You already have another Ubuntu (for example 22.04) → keep it, install `Ubuntu-24.04` next to it,
  and make it the default in Step 2.

</details>

### Step 2 — Update WSL and Make Ubuntu 24.04 the Default

In a **normal PowerShell** window:

```powershell
wsl --update
wsl --set-default-version 2
wsl --set-default Ubuntu-24.04
wsl -l -v
```

**🔍 What the commands do**

- `wsl --update` installs the newest WSL and Linux kernel from Microsoft.
- `--set-default-version 2` makes sure Ubuntu uses WSL **2**, which runs a real Linux kernel. WSL 1
  can't run Docker.
- `--set-default Ubuntu-24.04` makes this Ubuntu open when you type `wsl` or open a Linux terminal tab.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Distribution | `wsl -l -v` | `* Ubuntu-24.04   Running   2` (the `*` marks the default; the last column must be **2**) |

> If the last column shows **1**: `wsl --set-version Ubuntu-24.04 2`

---

## Part C — Prepare WSL for Docker  ·  ~10 min

### Step 3 — Turn On systemd

Open **Ubuntu** (Start → *Ubuntu 24.04*) and run:

```bash
ps -p 1 -o comm=
grep -q '^systemd=true' /etc/wsl.conf 2>/dev/null || printf '[boot]\nsystemd=true\n' | sudo tee -a /etc/wsl.conf
```

If the first command printed `systemd`, you're done with this step. If it printed `init`, go to
**PowerShell** and run `wsl --shutdown`, reopen Ubuntu, and run `ps -p 1 -o comm=` again.

**🔍 What the commands do:** Docker Engine is a background **service**. On Ubuntu, services are
started by **systemd**, the first program Linux runs (process number 1). The second line adds the
setting only if it's missing, so running it twice does no harm.

### Step 4 — Limit WSL2's Memory and CPU

WSL2 borrows memory from Windows as it needs it. A limit keeps Windows responsive when containers are
busy. Pick the row for your laptop:

| Laptop RAM | `memory` | `processors` | `swap` |
|---|---|---|---|
| 8 GB | `4GB` | `2` | `4GB` |
| 16 GB | `8GB` | `4` | `4GB` |
| 32 GB or more | `12GB` | `6` | `8GB` |

In **PowerShell** (change the three values to match your row):

```powershell
@"
[wsl2]
memory=8GB
processors=4
swap=4GB
"@ | Set-Content -Path "$env:USERPROFILE\.wslconfig" -Encoding ascii
wsl --shutdown
```

Reopen Ubuntu, then check:

```bash
nproc
free -h
ps -p 1 -o comm=
```

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| systemd | `ps -p 1 -o comm=` | `systemd` |
| CPUs | `nproc` | your `processors` value |
| Memory | `free -h`, `Mem:` row, `total` | a little less than your `memory` value |

### Step 5 — Make Sure Docker Desktop Won't Get in the Way

```bash
command -v docker && readlink -f "$(command -v docker)" || echo "docker: not installed (good)"
```

| What you see | What to do |
|---|---|
| `docker: not installed (good)` | Nothing. Continue. |
| A path containing `docker-desktop` | Docker Desktop is connected to this Ubuntu. In Docker Desktop: **Settings → Resources → WSL integration → turn off Ubuntu-24.04**, then quit Docker Desktop (or uninstall it). In PowerShell: `wsl --shutdown`, then check again. |
| `/usr/bin/docker` from an old install | Leave it. The Docker phase removes old packages before installing. |

---

## Part D — Your Linux Workbench  ·  ~10 min

### Step 6 — Update Ubuntu and Install the Base Tools

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y curl wget git jq tree unzip ca-certificates python3
git config --global user.name  "Your Full Name"
git config --global user.email "you@example.com"
```

**🔍 What the commands do**

- `apt update` downloads the latest list of packages; `full-upgrade` installs all updates.
- `curl` and `wget` download files and test websites from the terminal; `jq` reads JSON; `tree`
  shows folders; `git` versions your files.
- Your **git name** is also printed on every lab's `verify-result.txt`, so use your real name as your
  trainer knows it.

### Step 7 — Create `~/codekerdos/labs` on the Linux Disk

```bash
mkdir -p ~/codekerdos/labs/0000 && cd ~/codekerdos/labs/0000
pwd
explorer.exe .
```

**🔍 What the commands do:** `~` is your Linux home folder (`/home/<you>`). `explorer.exe .` opens the
same folder in Windows Explorer, so you can drag screenshots in and out.

> ⚠️ **Never work in `/mnt/c/...`**. That's your Windows `C:` drive seen from Linux. It's much
> slower there, Linux file permissions don't work properly, and Docker behaves strangely with it. Keep
> every lab in `~/codekerdos/labs`.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Folder | `pwd` | `/home/<you>/codekerdos/labs/0000`, **not** `/mnt/c/...` |
| Explorer | window | Opens `\\wsl.localhost\Ubuntu-24.04\home\<you>\codekerdos\labs\0000` |

---

## Part E — Editor and Docker Hub  ·  ~10 min

### Step 8 — Windows Terminal and VS Code

1. **Windows Terminal** is built into Windows 11 (on Windows 10, install it from the Microsoft Store).
   In its settings, set **Default profile → Ubuntu 24.04**.
2. Install **Visual Studio Code** for Windows from <https://code.visualstudio.com/> (keep *Add to PATH*
   ticked).
3. In VS Code, install the **WSL** extension (publisher: Microsoft).

Then open a **new** Ubuntu tab and run:

```bash
cd ~/codekerdos/labs && code .
```

✅ **Checkpoint:** VS Code opens `~/codekerdos/labs` and shows **WSL: Ubuntu-24.04** in the bottom-left corner.

### Step 9 — Docker Hub Account

Create a free account at <https://hub.docker.com/signup> and verify your email. You'll push your
first image there in the Docker phase (Phase 6). Write your **Docker Hub username** down; you'll need it.

> 🔐 Never share your Docker Hub password with anyone, including in class chats. In the Docker phase you'll
> sign in with an **access token**, never with your password.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Check

<details>
<summary>👉 <b>Click to view</b> — create <code>setup-check.sh</code> (paste the whole block into your Ubuntu terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0000
cat > ~/codekerdos/labs/0000/setup-check.sh.tmp <<'SETUP_SH'
#!/usr/bin/env bash
# 0000 Pre-class setup check. Prints ✅/❌ per check and a score out of 100,
# then saves ~/codekerdos/labs/0000/setup-result.txt for your trainer.
set -u
OUTDIR="$HOME/codekerdos/labs/0000"; mkdir -p "$OUTDIR"
SCORE=0; MAX=0; OUT=""
line()  { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; MAX=$((MAX + pts))
  if "$fn" >/dev/null 2>&1; then SCORE=$((SCORE + pts)); line "$(printf '✅ %-50s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-50s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
c_ubuntu()  { . /etc/os-release; [ "$ID" = ubuntu ] && case "$VERSION_ID" in 24.04|26.04) true ;; *) false ;; esac; }
c_wsl2()    { if grep -qi microsoft /proc/version; then uname -r | grep -qi 'WSL2'; else true; fi; }
c_systemd() { [ "$(ps -p 1 -o comm=)" = systemd ]; }
c_ram()     { [ "$(free -m | awk '/Mem:/ {print $2}')" -ge 3500 ]; }
c_disk()    { [ "$(df -Pk "$HOME" | awk 'NR==2 {print int($4/1048576)}')" -ge 20 ]; }
c_labs()    { [ -d "$HOME/codekerdos/labs" ] && case "$(readlink -f "$HOME/codekerdos/labs")" in /mnt/*) false ;; *) true ;; esac; }
c_nodesk()  { if command -v docker >/dev/null; then ! readlink -f "$(command -v docker)" | grep -q docker-desktop; else true; fi; }
c_tools()   { for t in curl wget git jq tree python3; do command -v "$t" || return 1; done; }
c_gitname() { [ -n "$(git config --global user.name)" ]; }
c_code()    { if grep -qi microsoft /proc/version; then command -v code; else true; fi; }
c_net()     { curl -fsSI --max-time 10 https://download.docker.com/linux/ubuntu/gpg; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
STAMP="$(date '+%Y-%m-%d %H:%M')"
line "0000 Pre-class setup · $STAMP · learner: $NAME · host: $(hostname)"
line "──────────────────────────────────────────────────────────────"
check 15 "Ubuntu 24.04 (or 26.04)"                       "Part B: wsl --install -d Ubuntu-24.04" c_ubuntu
check 15 "Running on WSL 2 (or native Linux)"            "Step 2: wsl --set-version Ubuntu-24.04 2" c_wsl2
check 15 "systemd is process 1"                          "Step 3: /etc/wsl.conf, then wsl --shutdown" c_systemd
check 5  "At least 3.5 GB RAM visible to Linux"          "Step 4: memory= in .wslconfig" c_ram
check 5  "At least 20 GB free on the Linux disk"         "Free up space on C:, then wsl --shutdown" c_disk
check 10 "~/codekerdos/labs exists on the Linux disk (not /mnt/c)"  "Step 7: mkdir -p ~/codekerdos/labs" c_labs
check 10 "Docker Desktop is not used in this Ubuntu"     "Step 5: turn off Docker Desktop's WSL integration" c_nodesk
check 5  "Base tools: curl wget git jq tree python3"     "Step 6: sudo apt install -y ..." c_tools
check 5  "git user.name is set (used on your results)"   "Step 6: git config --global user.name \"Your Full Name\"" c_gitname
check 5  "VS Code opens from Ubuntu (code)"              "Step 8: install VS Code, then open a new terminal" c_code
check 10 "Can reach download.docker.com"                 "Check internet/VPN/proxy; see Troubleshooting" c_net
line "──────────────────────────────────────────────────────────────"
line "Score: $SCORE/$MAX"
if [ "$SCORE" -ge 85 ] && c_systemd >/dev/null 2>&1 && c_wsl2 >/dev/null 2>&1; then line "Session 1: READY"
else line "Session 1: NOT YET — fix the ❌ items and run again, or message your trainer"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$OUTDIR/setup-result.txt"; echo "Saved to $OUTDIR/setup-result.txt"
SETUP_SH
mv ~/codekerdos/labs/0000/setup-check.sh.tmp ~/codekerdos/labs/0000/setup-check.sh && chmod +x ~/codekerdos/labs/0000/setup-check.sh
echo "✔ setup-check.sh created. Run it with: ~/codekerdos/labs/0000/setup-check.sh"
```

</details>

```bash
~/codekerdos/labs/0000/setup-check.sh
```

| Check | Points |
|---|---|
| Ubuntu on WSL 2 with systemd | 45 |
| Memory, disk, `~/codekerdos/labs`, no Docker Desktop | 30 |
| Tools, git name, VS Code, internet | 25 |
| **Ready for Session 1** | **85 or more**, and WSL 2 and systemd must both be ✅ |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit Before Session 1

1. `~/codekerdos/labs/0000/setup-result.txt` (open the folder with `explorer.exe ~/codekerdos/labs/0000`)
2. A screenshot of VS Code with **WSL: Ubuntu-24.04** in the bottom-left corner
3. Your Docker Hub username

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `setup-check.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor (vim, nano) instead of pasted into the terminal | Paste the whole block into the terminal. Already saved it? Run it once (it prints `✔ setup-check.sh created`), then run `~/codekerdos/labs/0000/setup-check.sh` |
| `0x80370102` when installing | Virtualization is off in BIOS/UEFI, or *Virtual Machine Platform* is disabled | Enable VT-x / SVM in firmware. Then, in admin PowerShell, run `wsl --install --no-distribution` and restart |
| `0x8007019e` / "WSL optional component is not enabled" | The Windows feature isn't installed | Admin PowerShell: `wsl --install --no-distribution`, restart, then Step 1 again |
| `wsl --install` prints only help text | WSL is already installed | `wsl --install -d Ubuntu-24.04` |
| `wsl -l -v` shows version **1** | Ubuntu was created as WSL 1 | `wsl --set-version Ubuntu-24.04 2` |
| `ps -p 1` still shows `init` | WSL not restarted, or WSL too old | `wsl --update`, `wsl --shutdown`, reopen Ubuntu |
| `apt update` or `curl` fails with certificate or timeout errors | Company proxy or SSL inspection | Ask IT for the proxy settings and company root certificate; copy the certificate to `/usr/local/share/ca-certificates/` and run `sudo update-ca-certificates` |
| Internet works in Windows but not in Ubuntu while on VPN | The VPN changes routing/DNS | Windows 11: add `networkingMode=mirrored` and `dnsTunneling=true` under `[wsl2]` in `.wslconfig`, then `wsl --shutdown` |
| `code: command not found` | VS Code isn't on the PATH, or the terminal was opened before the install | Reinstall VS Code with *Add to PATH*; open a new Ubuntu tab |
| Laptop slow, fans loud | `.wslconfig` too generous, or files under `/mnt/c` | Use the 8 GB row in Step 4; keep work in `~/codekerdos/labs` |
| Forgot the Ubuntu password | — | PowerShell: `wsl -u root`, then `passwd <your-username>` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- WSL2 runs a real Linux kernel. That is what makes Docker Engine possible on Windows; WSL 1 can't.
- systemd must be process 1 so Docker can run as a service.
- All course work lives in `~/codekerdos/labs` on the Linux disk, never under `/mnt/c`.
- Docker Desktop stays out of the way: we install Docker Engine, as on a real server.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Install WSL](https://learn.microsoft.com/windows/wsl/install) · [Basic WSL commands](https://learn.microsoft.com/windows/wsl/basic-commands) · [wsl.conf and .wslconfig](https://learn.microsoft.com/windows/wsl/wsl-config) · [systemd in WSL](https://learn.microsoft.com/windows/wsl/systemd) · [Troubleshooting WSL](https://learn.microsoft.com/windows/wsl/troubleshooting)
- [Working across Windows and Linux file systems](https://learn.microsoft.com/windows/wsl/filesystems)
- [VS Code: developing in WSL](https://code.visualstudio.com/docs/remote/wsl)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0101 — Release Day at Orbit Bazaar](../../phase-01-devops-foundations/session-01-what-is-devops/0101-release-day-simulation.md) (Phase 1, Session 1) · Docker track: [0001 — Install Docker Engine on WSL2](../../phase-06-containers-orchestration/docker/level-1-beginner/session-01-install-first-commands/0001-install-docker-engine-wsl2.md)
