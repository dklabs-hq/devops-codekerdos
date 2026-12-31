# 0503 — Harden Jenkins: Users, Roles, Agents and Settings

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 5 · CI/CD Pipelines | 23 · Jenkins Fundamentals | ⭐ Core 60 min · 🚀 Stretch 10 min | 🟡 Credits: `ob-jenkins` while it runs (≈ US$0.09 per hour); the stretch snapshot ≈ US$0.25 per month until deleted | Jenkins security settings, Role-based Authorization Strategy, SSH Build Agents, credentials |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

A CI server holds the keys to everything: source code, deployment access, cloud credentials. Attackers know it, so a Jenkins that
"works" isn't finished until it's **hardened**. Today you give each person only the access their job needs, take builds off the
controller onto an **agent**, and lock down the settings that matter.

| Idea | What it is | Today |
|---|---|---|
| **Authentication** | Who you are: Jenkins' own user database, or company login (LDAP, SSO) | Jenkins users, sign-up **off** |
| **Authorization** | What you may do once logged in | **Role-based Authorization Strategy** plugin |
| **Global role** | Permissions everywhere (`Overall/Read`, `Overall/Administer`, …) | `admin`, `read-only` |
| **Item role** | Permissions on jobs whose name matches a pattern | `ob-developer` on `ob-.*` |
| **Executor** | A slot that runs one build. The controller ("built-in node") has 2 by default | Built-in: **0** |
| **Agent** (node) | A machine (or user, or container) that runs builds for the controller | `agent-1`, label `linux` |
| **Credential scope** | `Global`: jobs can use it · `System`: only Jenkins itself (for example, to connect agents) | Agent key: **System** |

> 💡 **Analogy:** the controller is the **site office** and agents are the **workshop**. You don't saw wood in the office where the
> keys and contracts are kept. Roles are **badges**: a visitor's badge opens the lobby, a developer's opens the workshop, and only
> the site manager's opens the safe.

![Hardened Jenkins: users meera, asha and ravi sign in; the role strategy gives meera admin, asha read-only plus ob-developer on jobs matching ob-.*, ravi read-only; the controller has zero executors and launches agent-1 (user jenkins-agent, label linux, 2 executors) over SSH with a System-scoped key; builds and deploys run on the agent; sign-up is off, the inbound agent port is disabled, markup is escaped and CSRF protection is on](images/0503-harden-jenkins.svg)

### Your scenario

> 🎫 **Ticket OB-5031 · from security:** "Before we add more people to Jenkins: everyone has their own account with the least
> access that works, no builds on the controller, and the dangerous settings checked. Meera is the admin, Asha builds the
> `ob-` jobs, Ravi (our auditor this quarter) may only look."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain executors and agents, and why builds shouldn't run on the controller
- Connect an SSH agent with a System-scoped credential and verified host key, and move the pipeline onto it with a label
- Create users and give them **global** and **item** roles with the Role-based Authorization Strategy
- Prove permissions by testing them, not by reading the settings
- Check the security settings that matter: sign-up, markup, agent port, CSRF, plugin updates
- Explain why `Overall/Administer` (and the Script Console) is equivalent to root on the controller

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0502](0502-jenkinsfile-pipeline.md) done | `ob-deals-pipeline` is green and `http://localhost:8000/health` answers |
| Tunnel open | `~/codekerdos/labs/jenkins-up.sh` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.
> ⚠️ **Don't lock yourself out.** Keep one browser window logged in as **your admin user** for the whole lab. Test the other users
> in a **private (incognito) window**.

### ⭐ Step 0 — Start Here

```bash
~/codekerdos/labs/jenkins-up.sh
```

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0503
cat > ~/codekerdos/labs/0503/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0503 — Start here. Checks Jenkins, clones ob-deals-api, and writes the script that creates the build agent's user on
# ob-jenkins. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0503"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
. "$HOME/codekerdos/labs/jenkins.env"
curl -fs -o /dev/null -u "$JUSER:$JTOKEN" http://localhost:8080/api/json \
  || { echo "  ✖ Jenkins doesn't answer on localhost:8080 → run ~/codekerdos/labs/jenkins-up.sh, then paste this block again"; exit 1; }
ok "Jenkins answers through the tunnel as $JUSER"
REPO="$GHUSER/ob-deals-api"
if [ -d ob-deals-api/.git ]; then git -C ob-deals-api pull -q --ff-only && ok "ob-deals-api updated"
else gh repo clone "$REPO" ob-deals-api -- -q && ok "cloned $REPO"; fi
echo "export REPO=$REPO GHUSER=$GHUSER" > env.sh
cat > setup-agent.sh <<'SETUP'
#!/usr/bin/env bash
# Creates the build agent's user on ob-jenkins and hands deployments over to it (lab 0503). Runs as root.
set -euo pipefail
id jenkins-agent >/dev/null 2>&1 || useradd --create-home --shell /bin/bash jenkins-agent
install -d -o jenkins-agent -g jenkins-agent -m 0700 /home/jenkins-agent/.ssh
install -d -o jenkins-agent -g jenkins-agent -m 0755 /home/jenkins-agent/agent
if [ ! -f /var/lib/jenkins/agent-key.pub ]; then
  sudo -u jenkins ssh-keygen -q -t ed25519 -N '' -C 'jenkins controller to agent-1' -f /var/lib/jenkins/agent-key
fi
install -o jenkins-agent -g jenkins-agent -m 0600 /var/lib/jenkins/agent-key.pub /home/jenkins-agent/.ssh/authorized_keys
install -d -o jenkins -g jenkins -m 0700 /var/lib/jenkins/.ssh
ssh-keyscan -t ed25519 localhost 2>/dev/null > /var/lib/jenkins/.ssh/known_hosts
chown jenkins:jenkins /var/lib/jenkins/.ssh/known_hosts
# From now on, deployments come from the agent's user, not from the controller's.
chown -R jenkins-agent:jenkins-agent /opt/ob-deals
echo 'jenkins-agent ALL=(root) NOPASSWD: /usr/bin/systemctl restart ob-deals' > /tmp/jenkins-ob-deals
visudo -cf /tmp/jenkins-ob-deals
install -m 0440 /tmp/jenkins-ob-deals /etc/sudoers.d/jenkins-ob-deals && rm -f /tmp/jenkins-ob-deals
echo "--- jenkins (the controller):";     sudo -l -U jenkins | tail -1
echo "--- jenkins-agent (builds):";       sudo -l -U jenkins-agent | tail -1
SETUP
ok "setup-agent.sh (user jenkins-agent, its SSH key, known_hosts, deploy rights moved to it)"
echo "READY — run: source ~/codekerdos/labs/0503/env.sh && source ~/codekerdos/labs/jenkins.env"
START_SH
mv ~/codekerdos/labs/0503/start-lab.sh.tmp ~/codekerdos/labs/0503/start-lab.sh && chmod +x ~/codekerdos/labs/0503/start-lab.sh && ~/codekerdos/labs/0503/start-lab.sh
```

</details>

✅ **Checkpoint:** `Jenkins answers through the tunnel`, `setup-agent.sh …`, `READY`.

> 🔁 **New terminal?** Always start with `source ~/codekerdos/labs/0503/env.sh && source ~/codekerdos/labs/jenkins.env`.

---

### ⭐ Step 1 — Executors: Why Not on the Controller?

```bash
source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" 'http://localhost:8080/computer/api/json?tree=computer[displayName,numExecutors,offline]' | python3 -m json.tool
jssh 'sudo -u jenkins ls /var/lib/jenkins | head -20; sudo -u jenkins ls /var/lib/jenkins/secrets'
```

**🔍 What a build on the controller can reach:** builds so far ran as the `jenkins` user, the **same user** that owns
`/var/lib/jenkins`: every job's configuration, `credentials.xml`, and `secrets/master.key`, the key that decrypts all
credentials. Any build step (a malicious test, a compromised dependency) could read them. Builds belong on an **agent**: another
user, machine or container, that holds only its workspace.

✅ **Checkpoint:** one computer, `Built-In Node`, with `"numExecutors": 2`; the `secrets` folder contains `master.key`.

---

### ⭐ Step 2 — An Agent, and No Executors on the Controller

Create the agent's user on the server (read the script first):

```bash
source ~/codekerdos/labs/0503/env.sh && source ~/codekerdos/labs/jenkins.env && cd ~/codekerdos/labs/0503
cat setup-agent.sh
jssh 'sudo bash -s' < setup-agent.sh
```

Store the controller's private key for the agent as a Jenkins credential with **System** scope, straight from the server into
Jenkins (it never appears on your screen), then delete the file:

```bash
source ~/codekerdos/labs/jenkins.env
jssh 'sudo cat /var/lib/jenkins/agent-key' | python3 -c '
import sys, html
key = html.escape(sys.stdin.read())
print(f"""<com.cloudbees.jenkins.plugins.sshcredentials.impl.BasicSSHUserPrivateKey>
  <scope>SYSTEM</scope><id>agent-1-ssh</id><description>Controller to agent-1 (lab 0503)</description><username>jenkins-agent</username>
  <privateKeySource class="com.cloudbees.jenkins.plugins.sshcredentials.impl.BasicSSHUserPrivateKey$DirectEntryPrivateKeySource"><privateKey>{key}</privateKey></privateKeySource>
</com.cloudbees.jenkins.plugins.sshcredentials.impl.BasicSSHUserPrivateKey>""")' \
  | curl -s -u "$JUSER:$JTOKEN" -X POST -H 'Content-Type: application/xml' --data-binary @- \
    http://localhost:8080/manage/credentials/store/system/domain/_/createCredentials -w 'credential: HTTP %{http_code}\n'
jssh 'sudo rm -f /var/lib/jenkins/agent-key && sudo ls /var/lib/jenkins/agent-key*'
```

Now in the browser: **Manage Jenkins** → **Nodes** → **+ New Node** → name `agent-1` → **Permanent Agent** → **Create**:

| Field | Value |
|---|---|
| Number of executors | `2` |
| Remote root directory | `/home/jenkins-agent/agent` |
| Labels | `linux` |
| Usage | **Use this node as much as possible** |
| Launch method | **Launch agents via SSH** → Host `localhost` → Credentials `jenkins-agent (Controller to agent-1 (lab 0503))` → Host Key Verification Strategy **Known hosts file Verification Strategy** |

→ **Save**. Within a few seconds `agent-1` is online (open it → **Log** ends with `Agent successfully connected and online`).

Then take the executors away from the controller: **Manage Jenkins** → **Nodes** → **Built-In Node** → **Configure** → Number
of executors `0` → **Save**.

✅ **Checkpoint:** `credential: HTTP 200`; `ls` finds only `agent-key.pub`; **Nodes** lists `agent-1` (online, 2 executors) and
the Built-In Node with `0` executors.

---

### ⭐ Step 3 — Move the Pipeline onto the Agent

```bash
source ~/codekerdos/labs/0503/env.sh && cd ~/codekerdos/labs/0503/ob-deals-api
git pull -q --ff-only
sed -i "s/^  agent any$/  agent { label 'linux' }/" Jenkinsfile
grep -n 'agent' Jenkinsfile
git commit -am "OB-5032: run the pipeline on agents labelled linux"
git push
```

Wait for the polled build (about 2 minutes; if the stretch approval from 0502 is in your Jenkinsfile, click **Deploy**), then:

```bash
source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" http://localhost:8080/job/ob-deals-pipeline/lastBuild/consoleText | grep -E 'Running on|Finished:'
curl -s http://localhost:8000/health; echo
jssh 'ls /home/jenkins-agent/agent/workspace/; ls -l /opt/ob-deals | head -3'
```

**🔍 What changed:** `agent { label 'linux' }` means "any node with the label `linux`". The build now runs as `jenkins-agent`
in its own workspace, deploys with **its** single `sudo` rule, and can't read `/var/lib/jenkins` (it's `700`, owned by `jenkins`).
To add capacity, add another agent with the same label: the Jenkinsfile doesn't change.

✅ **Checkpoint:** `Running on agent-1 in /home/jenkins-agent/agent/workspace/ob-deals-pipeline` and `Finished: SUCCESS`; `/health`
shows the new build number; `/opt/ob-deals` is owned by `jenkins-agent`.

---

### ⭐ Step 4 — Users and Roles

**4a — Install the plugin.** **Manage Jenkins** → **Plugins** → **Available plugins** → **Role-based Authorization Strategy** →
**Install**.

**4b — Create three users.** **Manage Jenkins** → **Users** → **+ Create User**, three times. Use strong passwords and keep
them somewhere safe (a password manager):

| Username | Full name | Will be |
|---|---|---|
| `meera` | Meera Iyer | admin (team lead) |
| `asha` | Asha Verma | developer on the `ob-` jobs |
| `ravi` | Ravi Kumar | auditor: read only |

**4c — Switch to roles.** **Manage Jenkins** → **Security** → **Authorization** → **Role-Based Strategy** → **Save**.

**4d — Define the roles.** **Manage Jenkins** → **Manage and Assign Roles** → **Manage Roles**:

| Role | Type | Pattern | Permissions to tick |
|---|---|---|---|
| `admin` | Global | | **Overall: Administer** (already there) |
| `read-only` | Global | | **Overall: Read**, **Job: Read** |
| `ob-developer` | Item | `ob-.*` | **Job: Build, Cancel, Read, Workspace** · **Run: Replay** is *not* ticked |

→ **Save**.

**4e — Assign them.** **Manage and Assign Roles** → **Assign Roles**:

- Global roles: **your admin user** → `admin` (check it's still ticked!), `meera` → `admin`, `asha` → `read-only`, `ravi` →
  `read-only`.
- Item roles: `asha` → `ob-developer`.

→ **Save**.

✅ **Checkpoint:** your admin window still works, and **Manage and Assign Roles → Assign Roles** shows the ticks above.

---

### ⭐ Step 5 — Prove It: Test Each Role

Reading the settings isn't proof. Ask Jenkins as each user (passwords are read hidden and not saved):

```bash
printf 'Asha password: '; stty -echo; read -r AP; stty echo; echo
as_asha() { curl -s -o /dev/null -w "asha  $1  → HTTP %{http_code}\n" -u "asha:$AP" "$2" "http://localhost:8080/$1"; }
as_asha job/ob-deals-pipeline/api/json -G
as_asha job/ob-deals-pipeline/config.xml -G
as_asha manage/ -G
as_asha job/ob-deals-pipeline/build -XPOST
unset AP
```

```bash
printf 'Ravi password: '; stty -echo; read -r RP; stty echo; echo
as_ravi() { curl -s -o /dev/null -w "ravi  $1  → HTTP %{http_code}\n" -u "ravi:$RP" "$2" "http://localhost:8080/$1"; }
as_ravi job/ob-deals-pipeline/api/json -G
as_ravi job/ob-deals-pipeline/build -XPOST
as_ravi script -G
unset RP
```

**🔍 Reading the codes:** `200` = allowed; `201` = build queued; `403` = forbidden. Then log in as `asha` in a private window:
she sees the jobs and a **Build Now** button, but no **Configure** and no **Manage Jenkins**.

✅ **Checkpoint:** asha: `200`, `403`, `403`, `201`. ravi: `200`, `403`, `403`.

> 💡 The build Asha just queued runs on `agent-1` and deploys the same version again: harmless.

---

### ⭐ Step 6 — The Security Settings That Matter

In **Manage Jenkins** → **Security**, check each of these, then **Save**:

| Setting | Value | Why |
|---|---|---|
| Security Realm | Jenkins' own user database, **Allow users to sign up: off** | Nobody creates their own account |
| Markup Formatter | **Plain text** | Job descriptions can't carry `<script>` (stored cross-site scripting) |
| Agents → TCP port for inbound agents | **Disable** | We connect agents over SSH; an open agent port is attack surface |
| CSRF Protection | On (crumb issuer): you can't turn it off in the UI | Stops other websites from posting forms to Jenkins as you |

Then **Manage Jenkins** → **Plugins** → **Updates**: if anything is listed, **select all** → **Update** → tick **Restart Jenkins
when installation is complete and no jobs are running**. (Re-run `jenkins-up.sh` if the browser loses the page.)

Check the result in Jenkins' own configuration file:

```bash
source ~/codekerdos/labs/jenkins.env
jssh 'sudo grep -oE "<(disableSignup|numExecutors|slaveAgentPort)>[^<]*|<(authorizationStrategy|markupFormatter|crumbIssuer) class=\"[^\"]*" /var/lib/jenkins/config.xml'
```

✅ **Checkpoint:** `RoleBasedAuthorizationStrategy`, `disableSignup>true`, `EscapedMarkupFormatter`, `numExecutors>0`,
`slaveAgentPort>-1`, and a `crumbIssuer`.

---

### 🚀 Step 7 — Back Up Jenkins (an EBS Snapshot)  ·  *stretch*

Everything Jenkins knows lives on its disk (`/var/lib/jenkins`). Take a snapshot of it (lab 0313's idea, one command):

```bash
source ~/codekerdos/labs/jenkins.env
VOL=$(aws ec2 describe-instances --instance-ids "$JID" --query 'Reservations[0].Instances[0].BlockDeviceMappings[0].Ebs.VolumeId' --output text)
aws ec2 create-snapshot --volume-id "$VOL" --description "ob-jenkins JENKINS_HOME (lab 0503)" \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Name,Value=ob-jenkins-backup},{Key=Project,Value=orbit-bazaar},{Key=Lab,Value=0503}]' \
  --query '[SnapshotId,State]' --output text
```

**🔍 Treat the backup like the server:** it contains `credentials.xml` **and** `master.key`. Whoever can restore it can decrypt
every credential. It stays in your account, encrypted (the volume is), and is deleted in the Cleanup.

✅ **Checkpoint:** `snap-… pending` (it becomes `completed` in a few minutes).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The Auditor Opened the Script Console"  ·  ~10 min

> 🎫 **Incident OB-5034 · from Ravi:** "Just reporting: I clicked around for my audit and ended up in **Manage Jenkins →
> Script Console**. It let me type Groovy. I didn't run anything. Should I be able to?"

Create the problem (someone "made the read-only role a bit more useful"):

```bash
source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" -X POST http://localhost:8080/role-strategy/strategy/addRole \
  --data-urlencode type=globalRoles --data-urlencode roleName=read-only --data-urlencode overwrite=true \
  --data-urlencode 'permissionIds=hudson.model.Hudson.Read,hudson.model.Item.Read,hudson.model.Hudson.Administer' -w 'role changed: HTTP %{http_code}\n'
curl -s -u "$JUSER:$JTOKEN" -X POST http://localhost:8080/role-strategy/strategy/assignUserRole -d type=globalRoles -d roleName=read-only -d user=asha -w 'asha: HTTP %{http_code}\n'
curl -s -u "$JUSER:$JTOKEN" -X POST http://localhost:8080/role-strategy/strategy/assignUserRole -d type=globalRoles -d roleName=read-only -d user=ravi -w 'ravi: HTTP %{http_code}\n'
```

1. What can a user with `Overall/Administer` do? Why is the Script Console so dangerous?
2. Find the bad permission with the API (or the UI), and say who has it.
3. Fix it, and prove with Ravi's account that the Script Console is closed and he can still read.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. **Everything.** `Overall/Administer` is full control: change any job, add users, read and **use** every credential, install
   plugins. The **Script Console** runs any Groovy code **inside the controller** as the `jenkins` user: it can run shell
   commands, read `master.key` and decrypt every credential (`hudson.util.Secret.decrypt(…)`). It's root on your CI.
2. The `read-only` role now includes `hudson.model.Hudson.Administer`, and both `asha` and `ravi` have it:

```bash
source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" 'http://localhost:8080/role-strategy/strategy/getRole?type=globalRoles&roleName=read-only' | python3 -m json.tool
```

3. Remove the permission (UI: **Manage and Assign Roles → Manage Roles** → untick **Overall: Administer** in the `read-only` row →
   **Save**), or with the API, then test as Ravi:

```bash
source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" -X POST http://localhost:8080/role-strategy/strategy/addRole \
  --data-urlencode type=globalRoles --data-urlencode roleName=read-only --data-urlencode overwrite=true \
  --data-urlencode 'permissionIds=hudson.model.Hudson.Read,hudson.model.Item.Read' -w 'role fixed: HTTP %{http_code}\n'
curl -s -u "$JUSER:$JTOKEN" -X POST http://localhost:8080/role-strategy/strategy/assignUserRole -d type=globalRoles -d roleName=read-only -d user=asha -w 'asha: HTTP %{http_code}\n'
curl -s -u "$JUSER:$JTOKEN" -X POST http://localhost:8080/role-strategy/strategy/assignUserRole -d type=globalRoles -d roleName=read-only -d user=ravi -w 'ravi: HTTP %{http_code}\n'
printf 'Ravi password: '; stty -echo; read -r RP; stty echo; echo
curl -s -o /dev/null -w 'ravi script → HTTP %{http_code}\n' -u "ravi:$RP" http://localhost:8080/script
curl -s -o /dev/null -w 'ravi read   → HTTP %{http_code}\n' -u "ravi:$RP" http://localhost:8080/job/ob-deals-pipeline/api/json
unset RP
```

   `role fixed: HTTP 200`, `asha: HTTP 200`, `ravi: HTTP 200`, `ravi script → HTTP 403`, `ravi read → HTTP 200`. (The two
   assign lines are needed because `overwrite=true` recreates the role empty.) In a real incident you would also check the **audit trail**: what the account did while it
   had admin (`Manage Jenkins → System Log`, or an audit-log plugin) and rotate the credentials it could have read.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0503/incident.md <<'EOF'
Symptom: <what Ravi could do, and what the API showed>
Cause:   <which permission, in which role, and why it is so powerful>
Fix:     <what you changed, and how you proved it>
EOF
vim ~/codekerdos/labs/0503/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix the role first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0503/incident.md <<'EOF'
Symptom: auditor ravi could open Manage Jenkins → Script Console; getRole showed the read-only role (asha and ravi) with hudson.model.Hudson.Administer
Cause:   Overall/Administer had been added to the global read-only role; Administer means full control, and the Script Console runs any code on the controller, including decrypting every credential
Fix:     removed Administer from read-only (Read + Job/Read only) and re-assigned asha and ravi; as ravi, /script returns 403 and the pipeline's api/json still returns 200
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0503/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Users come from the company directory (**SSO**: SAML, OIDC, LDAP) with groups mapped to roles; leavers lose access with their
  company account.
- Agents are **ephemeral**: a fresh container or VM per build (Kubernetes or EC2 agents), so nothing a build leaves behind can
  affect the next one.
- Credentials are scoped to **folders**, so team A's jobs can't use team B's deploy keys.
- Jenkins itself is managed as code (**JCasC**), patched within days of security advisories, and its plugins kept to a reviewed list.
- `JENKINS_HOME` is backed up daily and restores are **tested**; the backup is treated as a secret.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

Keep the tunnel open, then:

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0503
cat > ~/codekerdos/labs/0503/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0503 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0503/verify-result.txt for submission.
# Read-only: it reads your AWS account, your Jenkins (through the SSH tunnel) and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0503; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line()  { OUT="$OUT$1"$'\n'; printf '%s\n' "$1"; }
check() {   # check <points> <core|stretch> <description> <hint> <function>
  local pts=$1 kind=$2 desc=$3 hint=$4 fn=$5
  if [ "$kind" = stretch ]; then SMAX=$((SMAX + pts)); desc="🚀 $desc"; else MAX=$((MAX + pts)); fi
  if "$fn" >/dev/null 2>&1; then
    if [ "$kind" = stretch ]; then SSCORE=$((SSCORE + pts)); else SCORE=$((SCORE + pts)); fi
    line "$(printf '✅ %-54s %3s/%-3s' "$desc" "$pts" "$pts")"
  else
    line "$(printf '❌ %-54s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"
  fi
}
sha()      { if command -v sha256sum >/dev/null 2>&1; then sha256sum; else shasum -a 256; fi; }
filled()   { [ -s "$1" ] && ! grep -q '<[^>]*>' "$1"; }     # file exists and no <placeholders> are left
incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$1")" -eq 3 ]; }
subj()     { git -C "$1" log --format=%s "${2:-HEAD}" 2>/dev/null; }       # subj <repo> [rev] → commit subjects
has()      { subj "$1" "${3:-HEAD}" | grep -qE "$2"; }                     # has <repo> <regex> [rev]
command -v git >/dev/null 2>&1 || { echo "❌ git not found: sudo apt install -y git"; exit 1; }
command -v gh >/dev/null 2>&1 || { echo "❌ GitHub CLI (gh) not found: lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null) || GHUSER=""
[ -n "$GHUSER" ] || { echo "❌ gh isn't signed in: run  gh auth login --hostname github.com --git-protocol https --web  and then run verify.sh again"; exit 1; }
g()   { gh api "$@" 2>/dev/null; }                                          # g <endpoint> [--jq …]   (GET only)
raw() { gh api -H 'Accept: application/vnd.github.raw' "repos/$1/contents/$2${3:+?ref=$3}" 2>/dev/null; }   # raw <owner/repo> <path> [ref]
command -v aws >/dev/null 2>&1 || { echo "❌ AWS CLI not found: lab 0301, Step 3 installs it"; exit 1; }
export AWS_REGION="${AWS_REGION:-$(aws configure get region 2>/dev/null || echo ap-south-1)}" AWS_PAGER=""
aws sts get-caller-identity >/dev/null 2>&1 || { echo "❌ The AWS CLI isn't signed in: run  aws login --remote  and then run verify.sh again"; exit 1; }
a()   { aws "$@" 2>/dev/null; }                                             # a <aws args…>   (read-only calls)
pj()  { python3 -c 'import json,sys; d=json.load(sys.stdin); print(eval(sys.argv[1]))' "$1" 2>/dev/null; }   # pj '<python expr on d>' < json
ENVF="$HOME/codekerdos/labs/jenkins.env"
[ -f "$ENVF" ] && . "$ENVF"
jget() { curl -fsS --max-time 10 -u "${JUSER:-x}:${JTOKEN:-x}" "http://localhost:8080/$1" 2>/dev/null; }   # jget <path>  (Jenkins API, GET)
jssh() { ssh -F "$HOME/codekerdos/labs/ssh_config" -o BatchMode=yes -o ConnectTimeout=8 ob-jenkins "$@" 2>/dev/null; }
CONF() { jssh 'sudo cat /var/lib/jenkins/config.xml'; }
ROLES() { jget "role-strategy/strategy/getAllRoles?type=$1"; }
c_plugin()   { jget 'pluginManager/api/json?depth=1&tree=plugins[shortName,active]' | grep -q '"role-strategy"' && CONF | grep -q 'RoleBasedAuthorizationStrategy'; }
c_users()    { for u in meera asha ravi; do jget "securityRealm/user/$u/api/json" >/dev/null || return 1; done; }
c_roles()    { G=$(ROLES globalRoles); P=$(ROLES projectRoles)
               printf '%s' "$G" | pj 'all(u in str(d.get("admin", [])) for u in ["meera"]) and all(u in str(d.get("read-only", [])) for u in ["asha", "ravi"])' | grep -qx True \
               && printf '%s' "$P" | pj '"asha" in str(d.get("ob-developer", []))' | grep -qx True; }
c_readonly() { R=$(jget 'role-strategy/strategy/getRole?type=globalRoles&roleName=read-only'); [ -n "$R" ] \
               && printf '%s' "$R" | pj '("Administer" not in str([k for k, v in d["permissionIds"].items() if v])) if isinstance(d["permissionIds"], dict) else ("Administer" not in str(d["permissionIds"]))' | grep -qx True; }
c_agent()    { jget 'computer/api/json?tree=computer[displayName,offline,numExecutors,assignedLabels[name]]' \
               | pj 'any(c["displayName"] == "agent-1" and not c["offline"] and any(l["name"] == "linux" for l in c["assignedLabels"]) for c in d["computer"]) and all(c["numExecutors"] == 0 for c in d["computer"] if c["displayName"] == "Built-In Node")' | grep -qx True; }
c_onagent()  { L=$(jget job/ob-deals-pipeline/lastBuild/consoleText); printf '%s' "$L" | grep -q 'Running on agent-1' && printf '%s' "$L" | grep -q 'Finished: SUCCESS'; }
c_settings() { C=$(CONF); printf '%s' "$C" | grep -q '<disableSignup>true' && printf '%s' "$C" | grep -q '<slaveAgentPort>-1' \
               && ! printf '%s' "$C" | grep -q 'RawHtmlMarkupFormatter'; }
c_sudo()     { S=$(jssh 'sudo grep -h NOPASSWD /etc/sudoers.d/jenkins-ob-deals'); [ "$S" = 'jenkins-agent ALL=(root) NOPASSWD: /usr/bin/systemctl restart ob-deals' ]; }
c_incident() { incident "$DIR/incident.md"; }
c_snapshot() { [ -n "$(a ec2 describe-snapshots --owner-ids self --filters Name=tag:Lab,Values=0503 --query 'Snapshots[0].SnapshotId' --output text | grep -v None)" ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · Jenkins user: ${JUSER:-?}"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Role-based Authorization Strategy is active"     "Step 4a and 4c" c_plugin
check 10 core    "Users meera, asha and ravi exist"                "Step 4b" c_users
check 15 core    "Roles assigned: admin, read-only, ob-developer"  "Step 4d–4e" c_roles
check 10 core    "read-only has no Administer permission"          "Fix-it: untick Overall: Administer" c_readonly
check 15 core    "agent-1 online (linux); controller 0 executors"  "Step 2" c_agent
check 10 core    "Last pipeline build ran on agent-1, green"       "Step 3: agent { label 'linux' }, push, wait" c_onagent
check 10 core    "Sign-up off, plain-text markup, agent port off"  "Step 6" c_settings
check 5  core    "Only jenkins-agent may restart ob-deals"         "Step 2: setup-agent.sh" c_sudo
check 15 core    "incident.md has Symptom, Cause and Fix"          "Fix-it: fill in all three lines" c_incident
check 10 stretch "A snapshot of the Jenkins disk exists"           "Step 7" c_snapshot
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0503/verify.sh.tmp ~/codekerdos/labs/0503/verify.sh && chmod +x ~/codekerdos/labs/0503/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0503/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0503/verify.sh
```

| Check | Points |
|---|---|
| Users, roles and the Fix-it permission | 45 |
| Agent, executors and the pipeline on the agent | 25 |
| Settings and sudo | 15 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0503/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0503`
3. A screenshot of **Manage and Assign Roles → Assign Roles**

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `verify.sh: Permission denied`, or running it prints nothing | The **Click to view** block was saved with an editor | Paste the whole block into the terminal |
| **Locked out**: your admin gets `Access Denied` | Your own user isn't in the `admin` role | `jssh 'sudo sed -i "s#<useSecurity>true#<useSecurity>false#" /var/lib/jenkins/config.xml && sudo systemctl restart jenkins'`, log in, set roles again, then **Security → Save** (turns security back on). Do it immediately |
| `agent-1` log: `Host key verification failed` / `No entry currently exists in the Known Hosts file` | `known_hosts` missing | Re-run `jssh 'sudo bash -s' < setup-agent.sh`, then **Relaunch agent** |
| `agent-1` log: `Authentication failed` | The credential's username or key is wrong | The credential must be `agent-1-ssh`, user `jenkins-agent`; re-run Step 2's credential block (delete the old credential first) |
| Build hangs at `Waiting for next available executor` | Executors are 0 and the agent is offline | **Nodes → agent-1 → Launch agent**; check its log |
| Deploy: `Permission denied` on `/opt/ob-deals` or `sudo: a password is required` | `setup-agent.sh` wasn't run | Run it (Step 2), then **Build Now** |
| `credential: HTTP 409` | The ID `agent-1-ssh` already exists | Fine, it's there |
| `HTTP 404` on `role-strategy/…` | The plugin isn't installed, or Role-Based Strategy isn't selected | Step 4a and 4c |
| `asha: HTTP 404` on `assignUserRole` (older plugin version) | That API call doesn't exist in your version | Assign the users in the UI: **Manage and Assign Roles → Assign Roles** |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep the users, roles and agent: the next labs build on them. Delete the stretch snapshot (if you made one), then stop the server:

```bash
source ~/codekerdos/labs/jenkins.env
aws ec2 describe-snapshots --owner-ids self --filters Name=tag:Lab,Values=0503 --query 'Snapshots[].SnapshotId' --output text | xargs -rn1 aws ec2 delete-snapshot --snapshot-id
~/codekerdos/labs/jenkins-down.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- **Executors** run builds; keep **0 on the controller** and build on **agents** that can't read `JENKINS_HOME`.
- Labels connect jobs to agents: `agent { label 'linux' }`. Agent-launch keys are **System**-scoped credentials.
- Authentication says who you are; **authorization** (roles) says what you may do. Give global read, item roles per job pattern.
- **Test** permissions as the user (`200` / `403`), don't just read the settings.
- `Overall/Administer` and the **Script Console** are root on the controller: admins only, few of them.
- Sign-up off, plain-text markup, no inbound agent port, CSRF on, plugins updated, backups protected.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Single sign-on (SAML/OIDC) and LDAP groups
- Cloud and Kubernetes agents (one fresh agent per build)
- Folder-scoped credentials and the Folders plugin
- Configuration as Code (JCasC) and audit-log plugins

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Securing Jenkins](https://www.jenkins.io/doc/book/security/) · [Access control](https://www.jenkins.io/doc/book/security/managing-security/)
- [Distributed builds and agents](https://www.jenkins.io/doc/book/managing/nodes/) · [Controller isolation](https://www.jenkins.io/doc/book/security/controller-isolation/)
- [Role-based Authorization Strategy plugin](https://plugins.jenkins.io/role-strategy/) · [SSH Build Agents plugin](https://plugins.jenkins.io/ssh-slaves/)
- [Credentials: scopes](https://www.jenkins.io/doc/book/using/using-credentials/) · [Script Console](https://www.jenkins.io/doc/book/managing/script-console/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 23 notes](notes-session-23.md) · [Session 23 quiz](quiz-session-23.md) · [CI/CD cheat sheet](cheatsheet-cicd.md)
