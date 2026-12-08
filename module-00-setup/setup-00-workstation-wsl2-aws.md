# Setup 00 — Your Docker Workstation: WSL2, Ubuntu 24.04, VS Code and AWS CLI

| Module | Chapter | When | Duration | Cost | Tools |
|---|---|---|---|---|---|
| 0 · Pre-work | 0 · Setup | **Before Lecture 1** (self-paced) | 45–60 min (plus downloads and one reboot) | 🟢 Free · AWS part costs nothing until Chapter 7 | Windows 10 22H2 / 11, PowerShell, WSL2, Ubuntu 24.04, Windows Terminal, VS Code, AWS CLI v2 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### Why a setup session at all?

In a cooking class, nobody learns to cook if the first hour is spent finding pans and lighting the
stove. Setup 00 is your **mise en place**: by Lecture 1, every learner has the same Linux workstation,
the same folders, the same tools and a working AWS sign-in — so the first lecture can start with Docker,
not with installation problems.

| Kitchen | Your workstation | What it means |
|---|---|---|
| A professional kitchen inside your home | **WSL2** | A real Linux kernel running in a small, managed virtual machine on Windows |
| The kitchen's standard layout | **Ubuntu 24.04 LTS** | The same Linux that runs on most production servers — and on the EC2 host in Chapter 8 |
| The head chef who starts every appliance in the morning | **systemd** | Starts services such as Docker Engine at boot (Lab 01-01 needs it) |
| Your own workbench | **`~/labs`** | Every lab and assignment folder lives here, on the Linux disk |
| A recipe notebook that writes straight onto the bench | **VS Code + WSL extension** | Edit Linux files from Windows without copying them |
| The key to the restaurant's storeroom | **AWS CLI + credentials** | Lets your terminal create ECR repositories and EC2 servers in Chapters 7–8 |

![Setup 00: a Windows laptop runs WSL2 with Ubuntu 24.04 and systemd; the labs folder, base tools and the AWS CLI live in Ubuntu; VS Code and the browser stay on Windows and connect through the WSL extension and localhost forwarding; the AWS CLI reaches the training account in ap-south-1; Docker Desktop is not used](images/setup-00-workstation.svg)

> **🤔 Quick check — why not just install Docker Desktop?**
>
> Docker Desktop needs a paid subscription for larger companies, and production servers never run it —
> they run **Docker Engine** on Linux. This course installs Docker Engine inside Ubuntu in Lab 01-01,
> exactly as you would on a server. Setup 00 prepares that Ubuntu, and makes sure Docker Desktop does not
> get in the way.

> **💡 Docker itself is NOT installed in Setup 00.** Installing Docker Engine the right way is Part A of
> Lab 01-01.

### Naming

| Item | Value |
|---|---|
| Linux distribution | `Ubuntu-24.04` (WSL **version 2**) |
| Course folder | `~/labs` (Linux disk) — this setup uses `~/labs/setup-00` |
| AWS region | `ap-south-1` (Mumbai) |
| Result file to submit | `~/labs/setup-00/setup-result.txt` |

### Not on Windows?

| Your laptop | What to do |
|---|---|
| **Linux** (Ubuntu 22.04/24.04, Debian, Fedora) | Skip Parts A–C. Do Part D (`~/labs`, base tools), Part E (VS Code, no WSL extension) and Part F (AWS CLI). Labs work natively |
| **macOS** | Docker Engine needs Linux. Create an **Ubuntu 24.04 VM** (for example with Multipass or UTM — 4 GB RAM, 40 GB disk), then do Parts D–F inside it |
| **Locked-down company laptop** | Ask IT for WSL2 and virtualization first (Part A). If refused, your trainer can give you a cloud Ubuntu machine instead |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Check that a Windows laptop can run WSL2 (version, virtualization, memory, disk)
- Install WSL2 and Ubuntu 24.04, and turn on systemd
- Size the WSL2 virtual machine with `.wslconfig`
- Prepare `~/labs` on the Linux disk and install the base tools the course uses
- Edit Linux files from Windows with VS Code and the WSL extension
- Install AWS CLI v2, sign in to the training account and set up a budget alert
- Prove the whole setup with `setup-check.sh`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 What You Need

| Item | Minimum | Recommended |
|---|---|---|
| Windows | Windows 10 version 22H2 (build 19045) | Windows 11 23H2 or newer |
| RAM | 8 GB | 16 GB |
| Free disk on `C:` | 30 GB | 50 GB |
| CPU | 4 logical cores, virtualization (VT-x / AMD-V) | 8 logical cores |
| Rights | Administrator on the laptop (once, for WSL) | — |
| Accounts | A free [Docker Hub](https://hub.docker.com/signup) account; AWS access from your trainer (Part F) | — |
| Network | Internet without SSL-intercepting proxy, or the proxy details from IT | — |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ What You Will Have at the End

```text
Windows laptop
├── Windows Terminal          PowerShell tab (wsl commands) · Ubuntu tab (everything else)
├── VS Code + WSL extension   "code ~/labs" opens the Linux folder
├── Browser                   http://localhost:<port> reaches containers in WSL (from Lab 01-01)
├── %UserProfile%\.wslconfig  memory / processors / swap for the WSL2 VM
└── WSL2 VM ── Ubuntu-24.04 (systemd = PID 1)
     ├── ~/labs/setup-00/     setup-check.sh · setup-result.txt
     ├── curl wget git unzip jq python3 tree
     └── AWS CLI v2 ── ~/.aws/config (region ap-south-1) ── training AWS account
Docker Desktop: not installed, or WSL integration turned off
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Setup Steps

## Part A — Can This Laptop Run WSL2?  ·  ~5 min

Open **PowerShell** (Start → type `PowerShell`):

```powershell
winver
Get-ComputerInfo -Property OsName, OsVersion, OsBuildNumber, CsTotalPhysicalMemory, HyperVRequirementVirtualizationFirmwareEnabled
Get-PSDrive C | Select-Object @{n='FreeGB';e={[math]::Round($_.Free/1GB)}}
```

Also open **Task Manager → Performance → CPU** and look at **Virtualization**.

**🔍 What the commands do**

- `winver` opens a window with the Windows version and build.
- `Get-ComputerInfo` prints the OS build, total memory in bytes, and whether virtualization is enabled
  in the firmware (BIOS/UEFI). On some laptops this field is empty once WSL or Hyper-V is already on —
  then Task Manager is the reliable check.
- `Get-PSDrive C` shows free space on `C:` in GB — WSL stores Ubuntu's disk there.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Windows | `winver` / `OsBuildNumber` | Windows 11, or Windows 10 build **19045** or higher |
| Memory | `CsTotalPhysicalMemory` | at least `8000000000` (8 GB) |
| Virtualization | Task Manager | **Enabled** |
| Disk | `FreeGB` | **30** or more |

> If virtualization is **Disabled**, restart into the BIOS/UEFI setup (often F2, F10, Del or Esc at
> start-up) and enable *Intel Virtualization Technology (VT-x)* or *SVM Mode (AMD)*. On a company laptop,
> ask IT.

---

## Part B — Install WSL2 and Ubuntu 24.04  ·  ~15 min

### Step 1 — Install

Open **PowerShell as Administrator** (right-click → *Run as administrator*):

```powershell
wsl --install -d Ubuntu-24.04
```

Restart Windows if asked. After the restart an Ubuntu window opens and asks for a **UNIX username** and
**password** — use a short lowercase name (for example `asha`) and a password you will remember; `sudo`
asks for it.

<details>
<summary>💡 <b>Click to view</b> — WSL was already installed, or the Store is blocked</summary>

- `wsl --install` only prints help → WSL is already there. Run `wsl --install -d Ubuntu-24.04` to add the
  distribution, or `wsl --list --online` to see what can be installed.
- Microsoft Store blocked by company policy → `wsl --install --web-download -d Ubuntu-24.04`
- You already have an older `Ubuntu` (for example 22.04) → keep it for other work, but install
  `Ubuntu-24.04` side by side for this course and make it the default (Step 2).

</details>

### Step 2 — Update WSL and Make Ubuntu 24.04 the Default

In a **normal PowerShell** window:

```powershell
wsl --update
wsl --set-default-version 2
wsl --set-default Ubuntu-24.04
wsl --version
wsl -l -v
```

**🔍 What the commands do**

- `wsl --update` installs the newest WSL and Linux kernel from Microsoft.
- `--set-default-version 2` makes every new distribution use WSL **2** (a real Linux kernel). WSL 1
  translates Linux calls and **cannot run Docker Engine**.
- `--set-default Ubuntu-24.04` makes `wsl` and the Terminal's default Linux tab open this distribution.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| WSL version | `wsl --version` | `WSL version: 2.x` or newer |
| Distribution | `wsl -l -v` | `* Ubuntu-24.04   Running/Stopped   2` (the `*` marks the default) |

> If `VERSION` shows **1**: `wsl --set-version Ubuntu-24.04 2`

---

## Part C — Configure WSL for Docker  ·  ~10 min

### Step 3 — Turn On systemd

Open **Ubuntu** (Start → *Ubuntu 24.04*, or a Windows Terminal tab) and run:

```bash
ps -p 1 -o comm=
grep -q '^systemd=true' /etc/wsl.conf 2>/dev/null || printf '[boot]\nsystemd=true\n' | sudo tee -a /etc/wsl.conf
cat /etc/wsl.conf
```

If the first line printed `systemd`, it was already on. Otherwise, in **PowerShell** run `wsl --shutdown`,
reopen Ubuntu and check `ps -p 1 -o comm=` again.

**🔍 What the commands do:** Docker Engine is a service, and services on Ubuntu are started by
**systemd**. New WSL installs usually turn it on already; the `grep … ||` line adds the setting only if it
is missing, so running it twice does no harm.

### Step 4 — Give the WSL2 VM the Right Size

WSL2 takes memory from Windows as it needs it. A limit keeps Windows responsive when containers get busy.
Pick the row for your laptop:

| Laptop RAM | `memory` | `processors` | `swap` |
|---|---|---|---|
| 8 GB | `4GB` | `2` (or half your cores) | `4GB` |
| 16 GB | `8GB` | `4` | `4GB` |
| 32 GB or more | `12GB` | `6` | `8GB` |

In **PowerShell** (change the three values to your row):

```powershell
@"
[wsl2]
memory=8GB
processors=4
swap=4GB
"@ | Set-Content -Path "$env:USERPROFILE\.wslconfig" -Encoding ascii
Get-Content "$env:USERPROFILE\.wslconfig"
wsl --shutdown
```

Reopen Ubuntu, then:

```bash
nproc; free -h | awk '/Mem:/ {print "RAM visible to Linux:", $2}'
```

**🔍 What the commands do:** `.wslconfig` in your Windows home folder sets limits for the **whole** WSL2
virtual machine (all distributions). `wsl --shutdown` stops the VM so the new limits apply at the next
start.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| systemd | `ps -p 1 -o comm=` | `systemd` |
| VM size | `nproc`, `free -h` | your `processors` value; slightly less RAM than your `memory` value |

### Step 5 — Make Sure Docker Desktop Will Not Interfere

```bash
command -v docker && readlink -f "$(command -v docker)" || echo "docker: not installed (good)"
```

| What you see | What to do |
|---|---|
| `docker: not installed (good)` | Nothing — continue |
| A path containing `docker-desktop` | Docker Desktop's WSL integration is on. In Docker Desktop: **Settings → Resources → WSL integration → turn off Ubuntu-24.04**, then quit Docker Desktop (or uninstall it). In PowerShell: `wsl --shutdown` and check again |
| `/usr/bin/docker` from an old install | Leave it — Lab 01-01 Step 2 removes old packages before installing Docker Engine |

---

## Part D — Your Linux Workbench  ·  ~10 min

### Step 6 — Update Ubuntu and Install the Base Tools

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y curl wget git unzip jq tree ca-certificates gnupg python3 python3-venv
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

**🔍 What the commands do**

| Tool | Used for |
|---|---|
| `curl`, `wget` | Download files and test web services from the terminal (every lab) |
| `git` | Version your Dockerfiles and Compose files (assignments, capstone) |
| `unzip` | Install the AWS CLI (Part F) |
| `jq` | Read JSON from `docker inspect` and the AWS CLI |
| `python3` | Small helpers inside the `verify.sh` scripts |
| `tree`, `ca-certificates`, `gnupg` | Show folder trees; trust HTTPS sites; check package signatures (Lab 01-01) |

### Step 7 — Create `~/labs` on the Linux Disk

```bash
mkdir -p ~/labs/setup-00 && cd ~/labs/setup-00
pwd; df -h ~ | awk 'NR==2 {print "Free on the Linux disk:", $4}'
explorer.exe .
```

**🔍 What the commands do:** `~/labs` is inside Ubuntu's own disk (`ext4`). `explorer.exe .` opens the same
folder in Windows Explorer as `\\wsl.localhost\Ubuntu-24.04\home\<you>\labs\setup-00` — so you can still
drag screenshots into it.

> ⚠️ **Never work in `/mnt/c/...`** (your Windows drive seen from Linux). File access there is many times
> slower, Linux file permissions do not work properly, and Docker bind mounts behave strangely. Keep
> everything for this course in `~/labs`.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Tools | `jq --version; git --version` | version numbers, no `command not found` |
| Folder | `pwd` | `/home/<you>/labs/setup-00` — **not** `/mnt/c/...` |
| Explorer | `explorer.exe .` | a Windows Explorer window on `\\wsl.localhost\Ubuntu-24.04\...` |

---

## Part E — Terminal and Editor  ·  ~5 min

### Step 8 — Windows Terminal and VS Code with the WSL Extension

1. Install **Windows Terminal** from the Microsoft Store (already included in Windows 11). In its
   settings, set **Default profile → Ubuntu 24.04**.
2. Install **Visual Studio Code** for Windows from https://code.visualstudio.com/ (keep *Add to PATH*
   ticked).
3. In VS Code, install the **WSL** extension (publisher: Microsoft, ID `ms-vscode-remote.remote-wsl`).
   Also useful: **Docker** / **Container Tools** (Microsoft) and **YAML** (Red Hat).

Then, in **Ubuntu** (open a new tab so the PATH is fresh):

```bash
cd ~/labs && code .
```

**🔍 What happens:** the first time, VS Code installs a small server inside Ubuntu. The window's bottom-left
corner shows **WSL: Ubuntu-24.04** — files you edit are the Linux files, and VS Code's terminal
(`` Ctrl+` ``) is a Linux shell.

✅ **Checkpoint:** VS Code opens `~/labs` with **WSL: Ubuntu-24.04** in the bottom-left corner.

---

## Part F — AWS Access  ·  ~10 min

> 🎫 You need AWS from **Chapter 7** (ECR) and **Chapter 8** (EC2). Set it up now, so that day is spent on
> Docker, not on sign-in problems. Your trainer tells you which of the two sign-in options to use.

### Step 9 — Install AWS CLI v2

```bash
cd /tmp
curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-$(uname -m).zip" -o awscliv2.zip
unzip -q -o awscliv2.zip && sudo ./aws/install --update && rm -rf aws awscliv2.zip
cd ~/labs/setup-00 && aws --version
```

**🔍 What the commands do:** `uname -m` is `x86_64` on most laptops and `aarch64` on ARM laptops (for
example Snapdragon); the URL picks the matching installer. **Do not** use `sudo apt install awscli` —
that is the old version 1.

### Step 10 — Sign In

Use **one** of the two options:

<details>
<summary>👉 <b>Click to view</b> — Option 1 (recommended): IAM Identity Center / SSO</summary>

Your trainer gives you an **SSO start URL** (like `https://<name>.awsapps.com/start`) and the **SSO region**.

```bash
aws configure sso --profile default
#   SSO session name:     docker-course
#   SSO start URL:        <from your trainer>
#   SSO region:           <from your trainer>
#   → a browser opens: sign in and allow
#   choose the training account and role
#   CLI default client Region: ap-south-1
#   CLI default output format: json
aws sts get-caller-identity
```

Sessions expire (usually after 8–12 hours). When a command says the token has expired: `aws sso login`.

</details>

<details>
<summary>👉 <b>Click to view</b> — Option 2: a training IAM user with access keys</summary>

Your trainer gives you an **access key ID** and **secret access key** for a training IAM user (never
for the account's root user).

```bash
aws configure
#   AWS Access Key ID:     <from your trainer>
#   AWS Secret Access Key: <from your trainer>
#   Default region name:   ap-south-1
#   Default output format: json
chmod 600 ~/.aws/credentials
aws sts get-caller-identity
```

Never paste these keys into a lab file, a screenshot, a chat or Git. If they leak, tell your trainer at
once so they can be deactivated.

</details>

### Step 11 — Check What You Are Allowed to Do

```bash
export AWS_REGION=ap-south-1
aws configure get region
aws ec2 describe-availability-zones --region "$AWS_REGION" --query 'AvailabilityZones[].ZoneName' --output text
aws ecr describe-repositories --region "$AWS_REGION" --query 'length(repositories)' --output text
aws s3api list-buckets --query 'length(Buckets)' --output text
aws ssm describe-parameters --region "$AWS_REGION" --max-results 1 --query 'length(Parameters)' --output text
```

**🔍 What the commands do:** each line is a harmless **read** in a service the course uses: EC2, ECR, S3
and Systems Manager. A number (even `0`) means you have access; `AccessDenied` means your trainer needs to
adjust the role. Chapter 8 also creates IAM roles — that permission is checked in Lab 08-01.

### Step 12 — A Budget Alert (Own Account Only)

Skip this if your trainer manages the account. If it is **your own** account, set a monthly alert so a
forgotten server never surprises you:

```bash
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
EMAIL="you@example.com"     # ← your e-mail address
aws budgets create-budget --account-id "$ACCOUNT" \
  --budget '{"BudgetName":"docker-course-monthly","BudgetLimit":{"Amount":"10","Unit":"USD"},"TimeUnit":"MONTHLY","BudgetType":"COST"}' \
  --notifications-with-subscribers "[{\"Notification\":{\"NotificationType\":\"ACTUAL\",\"ComparisonOperator\":\"GREATER_THAN\",\"Threshold\":50,\"ThresholdType\":\"PERCENTAGE\"},\"Subscribers\":[{\"SubscriptionType\":\"EMAIL\",\"Address\":\"$EMAIL\"}]}]"
aws budgets describe-budgets --account-id "$ACCOUNT" --query 'Budgets[].BudgetName' --output text
```

**🔍 What it does:** you get an e-mail when actual spend this month passes **50% of US$10**. The whole
course costs well under that if you follow every Cleanup section.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| CLI | `aws --version` | `aws-cli/2.x …` |
| Identity | `get-caller-identity` | your account ID and an ARN with your user or SSO role |
| Region | `aws configure get region` | `ap-south-1` |
| Access | Step 11 | three zone names (`ap-south-1a ap-south-1b ap-south-1c`) and three numbers, no `AccessDenied` |
| Budget (own account) | `describe-budgets` | `docker-course-monthly` |

### Step 13 — Docker Hub Account

Create a free account at https://hub.docker.com/signup and note the username. You will run
`docker login` in Lab 01-01 if the classroom hits Docker Hub's anonymous pull limit. Use an **access
token** (Account settings → Personal access tokens) instead of your password when you log in from the
terminal.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Check

<details>
<summary>👉 <b>Click to view</b> — create <code>setup-check.sh</code> (copy the whole block into your terminal)</summary>

```bash
cat > "$HOME/labs/setup-00/setup-check.sh" <<'SETUP_SH'
#!/usr/bin/env bash
# Setup 00 — workstation check (100 points). Saves ~/labs/setup-00/setup-result.txt
set -u
OUTDIR="$HOME/labs/setup-00"; mkdir -p "$OUTDIR"
SCORE=0; MAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; MAX=$((MAX + pts))
  if "$fn" >/dev/null 2>&1; then SCORE=$((SCORE + pts)); line "$(printf '✅ %-52s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-52s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
c_ubuntu()  { . /etc/os-release; [ "$ID" = ubuntu ] && [ "$VERSION_ID" = "24.04" ]; }
c_wsl2()    { if grep -qi microsoft /proc/version; then uname -r | grep -qi 'WSL2'; else true; fi; }
c_systemd() { [ "$(ps -p 1 -o comm=)" = systemd ]; }
c_ram()     { [ "$(free -m | awk '/Mem:/ {print $2}')" -ge 3500 ]; }
c_disk()    { [ "$(df -Pk "$HOME" | awk 'NR==2 {print int($4/1048576)}')" -ge 20 ]; }
c_labs()    { [ -d "$HOME/labs" ] && case "$(readlink -f "$HOME/labs")" in /mnt/*) false ;; *) true ;; esac \
              && ! df -PT "$HOME/labs" | awk 'NR==2 {print $2}' | grep -Eq '9p|drvfs|v9fs'; }
c_nodesk()  { if command -v docker >/dev/null; then ! readlink -f "$(command -v docker)" | grep -q docker-desktop \
              && ! docker info --format '{{.OperatingSystem}}' 2>/dev/null | grep -qi 'docker desktop'; else true; fi; }
c_tools()   { for t in curl wget git unzip jq python3; do command -v "$t" || return 1; done; }
c_code()    { command -v code; }
c_awscli()  { aws --version 2>&1 | grep -q '^aws-cli/2\.'; }
c_awsid()   { aws sts get-caller-identity --query Account --output text | grep -Eq '^[0-9]{12}$'; }
c_region()  { [ "${AWS_REGION:-$(aws configure get region)}" = ap-south-1 ]; }
c_access()  { aws ec2 describe-availability-zones --region ap-south-1 >/dev/null && aws ecr describe-repositories --region ap-south-1 >/dev/null \
              && aws s3api list-buckets >/dev/null && aws ssm describe-parameters --region ap-south-1 --max-results 1 >/dev/null; }

line "Setup 00 · setup-check.sh · $(date '+%Y-%m-%d %H:%M') · user: ${USER:-$(id -un)} · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────"
line "Linux workstation"
check 10 "Ubuntu 24.04"                                 "Part B: wsl --install -d Ubuntu-24.04" c_ubuntu
check 10 "Running on WSL 2 (or native Linux)"           "Part B Step 2: wsl --set-version Ubuntu-24.04 2" c_wsl2
check 10 "systemd is PID 1"                             "Step 3: /etc/wsl.conf, then wsl --shutdown" c_systemd
check 5  "At least 3.5 GB RAM visible to Linux"         "Step 4: memory= in .wslconfig" c_ram
check 5  "At least 20 GB free on the Linux disk"        "Free space on C:, then wsl --shutdown" c_disk
check 5  "~/labs exists on the Linux disk (not /mnt/c)" "Step 7: mkdir -p ~/labs" c_labs
check 10 "Docker Desktop is not used in this Ubuntu"    "Step 5: turn off WSL integration" c_nodesk
check 5  "Base tools: curl wget git unzip jq python3"   "Step 6: sudo apt install -y …" c_tools
check 5  "VS Code can be started from Ubuntu (code)"    "Step 8: install VS Code, open a new terminal" c_code
LINUX=$SCORE
line "AWS"
check 10 "AWS CLI version 2"                            "Step 9 — not the apt package" c_awscli
check 10 "Signed in to AWS"                             "Step 10: aws configure sso / aws configure (or aws sso login)" c_awsid
check 5  "Default region ap-south-1"                    "aws configure set region ap-south-1" c_region
check 10 "Read access to EC2, ECR, S3 and SSM"          "Step 11 — ask your trainer about AccessDenied" c_access
line "──────────────────────────────────────────────────────────────────"
AWS=$((SCORE - LINUX))
line "Score: $SCORE/$MAX   (Linux workstation $LINUX/65 · AWS $AWS/35)"
if [ "$LINUX" -ge 55 ]; then line "Lecture 1:  READY"; else line "Lecture 1:  NOT YET — fix the ❌ Linux items and run again"; fi
if [ "$AWS" -eq 35 ]; then line "Chapter 7 (AWS): READY"; else line "Chapter 7 (AWS): NOT YET — finish Part F before Lecture 13"; fi
printf '%s' "$OUT" > "$OUTDIR/setup-result.txt"; echo "Saved to $OUTDIR/setup-result.txt"
SETUP_SH
chmod +x "$HOME/labs/setup-00/setup-check.sh"
```

</details>

```bash
cd ~/labs/setup-00 && ./setup-check.sh
```

| Check | Points | Needed |
|---|---|---|
| Ubuntu 24.04 on WSL 2 with systemd | 30 | |
| Resources, `~/labs`, no Docker Desktop, tools, VS Code | 35 | |
| **Linux workstation subtotal** | **65** | **55 or more before Lecture 1** |
| AWS CLI, sign-in, region, access | 35 | **All 35 before Lecture 13 (Chapter 7)** — if your trainer hands out AWS access later, run the check again then |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Submit (before Lecture 1)

1. `~/labs/setup-00/setup-result.txt`
2. A screenshot of VS Code showing **WSL: Ubuntu-24.04** in the bottom-left corner

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `WslRegisterDistribution failed with error: 0x80370102` | Virtualization is off in the BIOS/UEFI, or *Virtual Machine Platform* is disabled | Enable VT-x / SVM in firmware; in admin PowerShell: `wsl --install --no-distribution`, then restart |
| `0x8007019e` / "WSL optional component is not enabled" | The Windows feature is not installed | Admin PowerShell: `wsl --install --no-distribution`, restart, then Step 1 again |
| `wsl --install` prints only help text | WSL is already installed | `wsl --install -d Ubuntu-24.04` |
| Store download blocked or very slow | Company policy or network | `wsl --install --web-download -d Ubuntu-24.04` |
| `wsl -l -v` shows VERSION **1** | Distribution created as WSL 1 | `wsl --set-version Ubuntu-24.04 2` |
| `ps -p 1` still shows `init` | WSL not restarted, or WSL too old | `wsl --update`, `wsl --shutdown`, reopen Ubuntu |
| `apt update` or `curl` fails with certificate or timeout errors | Company proxy or SSL inspection | Ask IT for proxy settings; set `http_proxy`/`https_proxy` in `~/.bashrc` and `/etc/apt/apt.conf.d/95proxy`; install the company root certificate into `/usr/local/share/ca-certificates/` and run `sudo update-ca-certificates` |
| Internet works in Windows but not in Ubuntu while on VPN | VPN changes routing/DNS for the WSL network | Windows 11 22H2+: add `networkingMode=mirrored` and `dnsTunneling=true` under `[wsl2]` in `.wslconfig`, then `wsl --shutdown` |
| `code: command not found` | VS Code not on the Windows PATH, or the terminal is older than the install | Reinstall VS Code with *Add to PATH*; open a new Ubuntu tab |
| Everything is slow, fans loud | `.wslconfig` too generous for an 8 GB laptop, or files under `/mnt/c` | Use the 8 GB row in Step 4; move work to `~/labs` |
| `aws: command not found` after Step 9 | The installer failed (often missing `unzip`) | Install `unzip` (Step 6) and repeat Step 9 |
| `Unable to locate credentials` | Not signed in in this profile | Step 10; for SSO run `aws sso login` |
| `Token has expired` / `The SSO session … has expired` | SSO sessions last hours, not days | `aws sso login` |
| `SignatureDoesNotMatch` or `Signature expired` | Ubuntu's clock drifted (laptop slept) | `wsl --shutdown` and reopen; or `sudo hwclock -s` |
| `AccessDenied` in Step 11 | The training role lacks that service | Send the full error line to your trainer |
| `C:` keeps filling up | Ubuntu's virtual disk (`ext4.vhdx`) grows and does not shrink by itself | `wsl --manage Ubuntu-24.04 --set-sparse true` (recent WSL); clean old images with `docker system df` from Lab 01-01 on |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- WSL2 runs a real Linux kernel — that is what makes Docker Engine possible on Windows. WSL 1 cannot.
- systemd must be PID 1 so Docker Engine can run as a service.
- All course work lives in `~/labs` on the Linux disk, never under `/mnt/c`.
- Docker Desktop stays out of the way; Docker Engine is installed in Lab 01-01.
- AWS CLI v2 with SSO or a training IAM user — never root keys, never keys in files you share.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Install WSL](https://learn.microsoft.com/windows/wsl/install) · [Basic WSL commands](https://learn.microsoft.com/windows/wsl/basic-commands) · [Advanced settings: wsl.conf and .wslconfig](https://learn.microsoft.com/windows/wsl/wsl-config) · [systemd in WSL](https://learn.microsoft.com/windows/wsl/systemd) · [Troubleshooting WSL](https://learn.microsoft.com/windows/wsl/troubleshooting)
- [Working across Windows and Linux file systems](https://learn.microsoft.com/windows/wsl/filesystems)
- [VS Code: developing in WSL](https://code.visualstudio.com/docs/remote/wsl)
- [Install or update the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) · [Configure IAM Identity Center with the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)
- [AWS Budgets — create a cost budget](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html)
- [Docker Hub usage and pull limits](https://docs.docker.com/docker-hub/usage/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Chapter 01 — Docker Engine & Containers](../../module-01-docker-foundations/chapter-01-docker-engine-containers/README.md) · start with [Lab 01-01](../../module-01-docker-foundations/chapter-01-docker-engine-containers/lab-01-01-docker-engine-first-containers.md)
