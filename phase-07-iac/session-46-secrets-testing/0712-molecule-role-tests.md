# 0712 — Testing Roles With Molecule: Converge, Idempotence, Verify, in CI

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 7 · Infrastructure as Code | 46 · Secrets and Role Tests | ⭐ Core 50 min · 🚀 Stretch 15 min | 🟢 Free: containers on your laptop and on GitHub's runners, no AWS | Molecule 26.12.0, molecule-plugins[docker] 26.11.0, Docker, Ansible 14.7.0, ansible-lint 26.11.1, GitHub Actions |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

How do you know a change to a role works? So far: run it against real EC2 servers and look. That's slow (minutes per try), costs
money, and nobody does it for a one-line change, which is exactly when roles break. **ansible-lint** (lab 0708) checks style, not
behaviour. **Molecule** tests behaviour: it creates a throwaway machine (here a Docker container), applies the role, applies it
**again** to prove nothing changes, then runs your checks, and deletes the machine.

| Stage | What Molecule does | Catches |
|---|---|---|
| `syntax` | `ansible-playbook --syntax-check` | Typos, bad YAML |
| `create` + `prepare` | Starts an Ubuntu 24.04 container; installs what a cloud image has but a container doesn't | — |
| `converge` | Applies the role (`converge.yml`) | Tasks that fail on a fresh machine |
| `idempotence` | Applies it **again**; any `changed` task fails the test | Tasks that change something every run (and restart services for nothing) |
| `verify` | Runs `verify.yml`: your checks against the result | A role that "succeeds" but doesn't do the job |
| `destroy` | Removes the container | — |

```text
 roles/nginx/
 ├── tasks/ handlers/ templates/ defaults/ meta/        the role
 └── molecule/default/
     ├── molecule.yml    driver docker · platform ubuntu:24.04 · host_vars · test sequence
     ├── prepare.yml     python3, sudo, iproute2 (the container image is smaller than a cloud image)
     ├── converge.yml    hosts: all · roles: [nginx]
     └── verify.yml      nginx -t · /healthz says ok · banner · version hidden · security headers
 molecule test ─► destroy → syntax → create → prepare → converge → idempotence → verify → destroy    (≈ 1 minute)
```

![Molecule testing an Ansible role: molecule test destroys any old container, checks the syntax, creates an Ubuntu 24.04 container with Docker, prepares it with Python and sudo, converges by applying the nginx role, applies it again and fails if any task reports changed, runs verify.yml to check the configuration, the health check, the banner and the security headers, then destroys the container; the same test runs in GitHub Actions on every pull request that touches the roles, next to ansible-lint](images/0712-molecule.svg)

> 💡 **Analogy:** ansible-lint is the spell checker; Molecule is the test kitchen. The recipe is cooked on a spare stove, cooked a
> second time to make sure it doesn't burn when repeated, and tasted, before it goes on the restaurant's menu.

### Your scenario

> 🎫 **Ticket OB-7121 · from Meera:** "The nginx role builds our golden image and configures every server. Last week a 'small'
> change restarted nginx on every run. From now on, role changes come with tests that run on every pull request, in a container,
> before anything touches AWS."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Install Molecule with the Docker driver next to Ansible, pinned
- Write a Molecule scenario: platform, prepare, converge, verify; understand each stage of `molecule test`
- Use the development loop (`converge`, `login`, `verify`, `destroy`) and write a failing test before changing a role
- Recognise and fix an idempotence failure
- Run ansible-lint and Molecule for every role in GitHub Actions

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0708](../session-44-ansible/0708-ansible-roles.md) | `ob-infra/ansible/roles/nginx` and `hardening` exist; `ansible-lint` is installed |
| Docker Engine (Phase 6, Docker track) | `docker run --rm hello-world` prints `Hello from Docker!` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0712
cat > ~/codekerdos/labs/0712/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0712 — Start here. Checks Docker, Ansible and the roles; installs Molecule 26.12.0 with the Docker driver into Ansible's
# pipx environment. No AWS needed. Safe to run again.
set -euo pipefail
W="$HOME/codekerdos/labs/0712"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
LABS="$HOME/codekerdos/labs"; INFRA="$LABS/ob-infra"
if [ -d "$INFRA/.git" ]; then git -C "$INFRA" switch -q main && git -C "$INFRA" pull -q --ff-only && ok "ob-infra updated"
else gh repo clone "$GHUSER/ob-infra" "$INFRA" -- -q && ok "cloned $GHUSER/ob-infra"; fi
command -v docker >/dev/null && docker info >/dev/null 2>&1 || { echo "  ✖ Docker isn't running → start Docker Engine (Phase 6, Docker track, session 1) and paste this block again"; exit 1; }
ok "Docker $(docker version --format '{{.Server.Version}}')"
command -v ansible-playbook >/dev/null || { echo "  ✖ Ansible not found → lab 0707, Step 0"; exit 1; }
[ -d "$INFRA/ansible/roles/nginx" ] && [ -d "$INFRA/ansible/roles/hardening" ] || { echo "  ✖ the roles aren't in ob-infra → lab 0708"; exit 1; }
ok "$(ansible --version | head -1) · roles nginx and hardening"
if ! "$HOME/.local/bin/molecule" --version 2>/dev/null | grep -c 'molecule 26.12.0' >/dev/null; then
  pipx inject --include-apps ansible molecule==26.12.0 'molecule-plugins[docker]==26.11.0' >/dev/null
fi
"$HOME/.local/bin/molecule" --version 2>/dev/null | grep -E 'molecule 26|docker:' | sed 's/^/  ✔ /'
docker image inspect ubuntu:24.04 >/dev/null 2>&1 || docker pull -q ubuntu:24.04 >/dev/null
ok "image ubuntu:24.04"
mkdir -p "$INFRA/ansible/roles/nginx/molecule/default"
echo "READY — run: cd ~/codekerdos/labs/ob-infra/ansible/roles/nginx"
START_SH
mv ~/codekerdos/labs/0712/start-lab.sh.tmp ~/codekerdos/labs/0712/start-lab.sh && chmod +x ~/codekerdos/labs/0712/start-lab.sh && ~/codekerdos/labs/0712/start-lab.sh
```

</details>

✅ **Checkpoint:** `Docker 2…`, `ansible [core 2.21.7] · roles nginx and hardening`, `molecule 26.12.0 using python 3.…`,
`docker:26.11.0 from molecule_plugins`, `image ubuntu:24.04`, `READY`.

---

### ⭐ Step 1 — A Scenario for the nginx Role

```bash
cd ~/codekerdos/labs/ob-infra/ansible/roles/nginx
cat > molecule/default/molecule.yml <<'EOF'
---
# Molecule: a throwaway Ubuntu 24.04 container; apply the role, apply it again (nothing may change), then check it works.
driver:
  name: docker
platforms:
  - name: ob-nginx-noble
    image: ubuntu:24.04
    pre_build_image: true
    command: sleep infinity
provisioner:
  name: ansible
  env:
    ANSIBLE_ROLES_PATH: "${MOLECULE_PROJECT_DIRECTORY}/.."
  inventory:
    host_vars:
      ob-nginx-noble:
        nginx_banner: Molecule test
        nginx_status_token: molecule-test-token
verifier:
  name: ansible
scenario:
  test_sequence: [destroy, syntax, create, prepare, converge, idempotence, verify, destroy]
EOF
cat > molecule/default/prepare.yml <<'EOF'
---
- name: Prepare the container like a cloud server
  hosts: all
  gather_facts: false
  tasks:
    - name: Install Python, sudo and iproute2 (a cloud image has them; the container image doesn't)
      ansible.builtin.raw: >-
        command -v python3 sudo ip >/dev/null
        || (apt-get update -qq && apt-get install -y -qq python3 sudo iproute2)
      changed_when: false
EOF
cat > molecule/default/converge.yml <<'EOF'
---
- name: Converge
  hosts: all
  become: true
  roles:
    - role: nginx
EOF
cat > molecule/default/verify.yml <<'EOF'
---
- name: Verify
  hosts: all
  gather_facts: false
  tasks:
    - name: The configuration is valid
      ansible.builtin.command: nginx -t
      changed_when: false

    - name: The health check answers ok
      ansible.builtin.uri:
        url: http://localhost/healthz
        return_content: true
      register: nginx_verify_health
      failed_when: nginx_verify_health.content != "ok\n"

    - name: The home page shows the banner from the inventory
      ansible.builtin.uri:
        url: http://localhost/
        return_content: true
      register: nginx_verify_home
      failed_when: "'Molecule test' not in nginx_verify_home.content"

    - name: The version number is hidden
      ansible.builtin.uri:
        url: http://localhost/
      register: nginx_verify_version
      failed_when: nginx_verify_version.server != "nginx"
EOF
molecule list
```

| File / setting | Why |
|---|---|
| `driver: docker`, `image: ubuntu:24.04`, `pre_build_image: true` | The same OS as the servers, as a container: seconds to create, free, nothing on AWS |
| `command: sleep infinity` | Keeps the container running between Molecule's steps |
| `ANSIBLE_ROLES_PATH: "${MOLECULE_PROJECT_DIRECTORY}/.."` | Molecule runs from the role's folder; its parent `roles/` is where `nginx` is found |
| `host_vars` | Test values: a recognisable banner and a fake token. **Never** a real secret in a test |
| `prepare.yml` with `raw` | A cloud image has Python, sudo and `iproute2`; the minimal container image doesn't. `raw` works without Python |
| `verify.yml` | What "works" means: valid config, `/healthz` says `ok`, the banner from the inventory, no version number in `Server:` |
| `test_sequence` | Leaves out stages we don't use (`dependency`, `cleanup`, `side_effect`) |

✅ **Checkpoint:** `molecule list` shows `ob-nginx-noble  docker  ansible  default  false  false` (not created, not converged).

---

### ⭐ Step 2 — The Full Test

```bash
cd ~/codekerdos/labs/ob-infra/ansible/roles/nginx
time molecule test 2>&1 | tee ~/codekerdos/labs/0712/molecule-test.txt | grep -E 'Executed|SCENARIO RECAP|actions='
```

Then read the interesting parts of the log:

```bash
grep -E '^TASK \[nginx|^RUNNING HANDLER' -A1 ~/codekerdos/labs/0712/molecule-test.txt | grep -E 'changed|ok:' | head -12
grep -A3 'default > idempotence' ~/codekerdos/labs/0712/molecule-test.txt | head -4
```

✅ **Checkpoint:** every stage `Executed: Successful`, `actions=8  successful=8 … failed=0`, in about a minute. In `converge` the tasks
say `changed` (a fresh machine) and both handlers run; in `idempotence` the second run has **no** `changed` task.

---

### ⭐ Step 3 — The Development Loop: a Failing Test First

> 🎫 **Ticket OB-7123 · from security:** "Every page must send `X-Content-Type-Options: nosniff` and `X-Frame-Options: DENY`."

Write the test **first**, and watch it fail against today's role:

```bash
cd ~/codekerdos/labs/ob-infra/ansible/roles/nginx
cat >> molecule/default/verify.yml <<'EOF'

    - name: Security headers are sent (OB-7123)
      ansible.builtin.uri:
        url: http://localhost/
      register: nginx_verify_headers
      failed_when: >-
        nginx_verify_headers.x_content_type_options | default('') != 'nosniff'
        or nginx_verify_headers.x_frame_options | default('') != 'DENY'
EOF
molecule converge >/dev/null 2>&1 && echo "✔ converged"
molecule verify 2>&1 | grep -E 'TASK|fatal|failed=' | tail -4
```

Now change the role (the `hardening.conf` file the role already writes is the right place for http-wide headers), converge again,
verify, and look inside:

```bash
cd ~/codekerdos/labs/ob-infra/ansible/roles/nginx
python3 - <<'PY'
import pathlib
p = pathlib.Path("tasks/main.yml"); t = p.read_text()
old = '    content: "server_tokens {{ nginx_server_tokens }};\\n"\n'
assert t.count(old) == 1, "the hardening.conf task isn't as lab 0708 wrote it"
p.write_text(t.replace(old, '''    content: |
      server_tokens {{ nginx_server_tokens }};
      add_header X-Content-Type-Options "nosniff" always;
      add_header X-Frame-Options "DENY" always;
'''))
PY
molecule converge 2>&1 | grep -E 'changed:|RUNNING HANDLER' | head -4
molecule verify 2>&1 | grep -E 'failed=' 
docker exec ob-nginx-noble nginx -T 2>/dev/null | grep -E 'add_header|server_tokens'
molecule destroy >/dev/null 2>&1 && echo "✔ destroyed"
```

| Command | Use it for |
|---|---|
| `molecule converge` | Create the container if needed and apply the role: run it again after every edit |
| `molecule verify` | Only the checks, against the running container |
| `molecule login` | An interactive shell inside the container, to look around (`exit` to leave); `docker exec ob-nginx-noble <command>` runs one command |
| `molecule destroy` | Throw it away |
| `molecule test` | Everything from scratch: what CI runs, and what you run before pushing |

✅ **Checkpoint:** before the change: `fatal: … Security headers are sent (OB-7123)` and `failed=1`; after it: `changed:` for the
config task, both handlers, then `failed=0`; `nginx -T` (the full, effective configuration) shows `server_tokens off;` and both `add_header` lines; `✔ destroyed`.

---

### ⭐ Step 4 — Lint and Test in CI, Through a Pull Request

```bash
cd ~/codekerdos/labs/ob-infra
cat > .github/workflows/ansible.yml <<'EOF'
name: ansible roles

on:
  pull_request:
    paths: ["ansible/**", ".github/workflows/ansible.yml"]
  push:
    branches: [main]
    paths: ["ansible/**", ".github/workflows/ansible.yml"]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-24.04 # has Docker: Molecule's containers run on the runner itself, no AWS needed
    strategy:
      fail-fast: false
      matrix:
        role: [nginx] # lab 0712, Step 5 adds hardening
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"

      - name: Install the same pinned tools as your laptop
        run: python -m pip install ansible==14.7.0 ansible-lint==26.11.1 molecule==26.12.0 "molecule-plugins[docker]==26.11.0"

      - name: ansible-lint
        working-directory: ansible
        run: ansible-lint roles/${{ matrix.role }}

      - name: molecule test
        working-directory: ansible/roles/${{ matrix.role }}
        run: molecule test
EOF
(cd ansible/roles/nginx && molecule test 2>&1 | grep -E 'actions=')
(cd ansible && ansible-lint roles/nginx)
git switch -c ob-7123-security-headers
git add .github/workflows/ansible.yml ansible/roles/nginx
git commit -m "OB-7123: security headers in the nginx role; Molecule tests in CI" && git push -u origin ob-7123-security-headers
gh pr create --fill
sleep 30 && gh pr checks --watch
gh pr merge --squash --delete-branch && git switch main && git pull -q
```

| Workflow detail | Why |
|---|---|
| `matrix: role: [nginx]` | One job per role, in parallel (Step 5 adds `hardening`); `fail-fast: false` shows every broken role, not only the first |
| `pip install` with exact versions | The runner uses the same Molecule, plugins, Ansible and ansible-lint as your laptop |
| No `permissions` beyond `contents: read`, no secrets, no AWS | Role tests need none: forks' pull requests can run them safely |
| `ubuntu-24.04` runner | Has Docker, so Molecule's containers run on the runner itself |

> ⚠️ If the golden-image workflow (lab 0710) is still enabled, this change to `ansible/roles/**` starts it: reject the build, or
> disable it with `gh workflow disable packer.yml`.

✅ **Checkpoint:** `actions=8  successful=8`, `Passed: 0 failure(s)`; the PR shows `test (nginx)` green and you merge it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

### 🚀 Step 5 — A Scenario for the Hardening Role  ·  *stretch*

```bash
cd ~/codekerdos/labs/ob-infra/ansible/roles/hardening && mkdir -p molecule/default
cat > molecule/default/molecule.yml <<'EOF'
---
# Molecule for the hardening role: the SSH settings and security updates, tested in a throwaway Ubuntu 24.04 container.
driver:
  name: docker
platforms:
  - name: ob-hardening-noble
    image: ubuntu:24.04
    pre_build_image: true
    command: sleep infinity
provisioner:
  name: ansible
  env:
    ANSIBLE_ROLES_PATH: "${MOLECULE_PROJECT_DIRECTORY}/.."
verifier:
  name: ansible
scenario:
  test_sequence: [destroy, syntax, create, prepare, converge, idempotence, verify, destroy]
EOF
cat > molecule/default/prepare.yml <<'EOF'
---
- name: Prepare the container like a cloud server
  hosts: all
  gather_facts: false
  tasks:
    - name: Install Python, sudo and an SSH server (systemd would create /run/sshd; in a container we do it)
      ansible.builtin.raw: >-
        command -v python3 sudo sshd >/dev/null
        || (apt-get update -qq && DEBIAN_FRONTEND=noninteractive apt-get install -y -qq python3 sudo openssh-server);
        install -d -m 0755 -o root -g root /run/sshd
      changed_when: false
EOF
cat > molecule/default/converge.yml <<'EOF'
---
- name: Converge
  hosts: all
  become: true
  roles:
    - role: hardening
EOF
cat > molecule/default/verify.yml <<'EOF'
---
- name: Verify
  hosts: all
  gather_facts: false
  become: true
  tasks:
    - name: Read the SSH server's effective settings
      ansible.builtin.command: sshd -T
      register: hardening_verify_sshd
      changed_when: false

    - name: Keys only, no root login
      ansible.builtin.assert:
        that:
          - "'passwordauthentication no' in hardening_verify_sshd.stdout_lines"
          - "'permitrootlogin no' in hardening_verify_sshd.stdout_lines"

    - name: Daily security upgrades are on
      ansible.builtin.command: apt-config dump APT::Periodic::Unattended-Upgrade
      register: hardening_verify_upgrades
      changed_when: false
      failed_when: "'\"1\"' not in hardening_verify_upgrades.stdout"
EOF
molecule test 2>&1 | tee ~/codekerdos/labs/0712/molecule-hardening.txt | grep -E 'actions='
cd ~/codekerdos/labs/ob-infra && sed -i 's/role: \[nginx\]/role: [nginx, hardening]/' .github/workflows/ansible.yml
git add ansible/roles/hardening/molecule .github/workflows/ansible.yml && git commit -m "OB-7121: Molecule scenario for the hardening role" && git push
```

✅ **Checkpoint:** `actions=8  successful=8`, and the next `ansible roles` run on `main` has two jobs. `verify` reads `sshd -T` (the **effective** settings, lab 0206) instead of grepping the
file: it proves the drop-in really wins. Note `prepare.yml` creating `/run/sshd`: on a server systemd does that; in a container
nobody does, and `sshd -t` (the role's `validate:`) refuses to run without it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "The Idempotence Test Failed"  ·  ~8 min

> 🎫 **Incident OB-7122 · from Ravi:** "Sometimes servers didn't pick up a new config, so I added a task that reloads nginx at the
> end of the role. Works great on the servers, but now Molecule fails and CI is red. The role does exactly what it should!"

Create the problem (Ravi's task), then test:

```bash
cd ~/codekerdos/labs/ob-infra/ansible/roles/nginx
cat >> tasks/main.yml <<'EOF'

- name: Make sure nginx picked up the new configuration
  ansible.builtin.command: nginx -s reload
  tags: [config]
EOF
molecule test 2>&1 | tee ~/codekerdos/labs/0712/fixit-molecule.txt | grep -E 'Idempotence|^\* |Executed: Failed' | head -5
```

1. Which stage fails, and which task does it name?
2. The reload "works". Why is it still a bug, on a real server?
3. Fix it the Ansible way and prove the full test passes again.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `idempotence`: `CRITICAL Idempotence test failed because of the following tasks:` and
   `*  => nginx : Make sure nginx picked up the new configuration`. `converge` and the syntax check pass.
2. `command` always reports `changed`, so the role is never "done": every run (every 30 minutes from a scheduler, every rolling
   deploy) reloads nginx on every server for nothing, and a run can never report "no changes", so drift checks and `--check` become
   useless. The role **already** reloads when something changed: the `notify: Reload nginx` handlers (which also run `nginx -t`
   first). If a server "didn't pick up" a change, something else was wrong.
3. Remove Ravi's task: the handlers are the fix. (If a command really must run, make it honest with `changed_when:` or `creates:`.)

```bash
cd ~/codekerdos/labs/ob-infra/ansible/roles/nginx
git checkout tasks/main.yml
grep -c 'nginx -s reload' tasks/main.yml
molecule test 2>&1 | grep -E 'idempotence.*Executed|actions='
```

   `0`, then `default > idempotence: Executed: Successful` and `actions=8  successful=8`. `git status` is clean: the merged role
   (with the headers) was right.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0712/incident.md <<'EOF'
Symptom: <which Molecule stage failed, naming which task>
Cause:   <why that task breaks idempotence, and why it is a real problem on servers>
Fix:     <what you changed, and the proof>
EOF
vim ~/codekerdos/labs/0712/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0712/incident.md <<'EOF'
Symptom: molecule test failed at idempotence: "Idempotence test failed because of the following tasks: nginx : Make sure nginx picked up the new configuration"
Cause:   a command task (nginx -s reload) reports changed on every run, so the role is never idempotent: every run reloads every server and --check or drift checks can never report no changes; the notify handlers already reload when the config changes
Fix:     removed the task (git checkout tasks/main.yml), the handlers do the reload; molecule test passes all 8 actions again
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0712/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Every role (and every collection) has Molecule scenarios that run on each pull request; branch rules make them **required** checks.
- Teams test on every OS version the role claims in `meta/main.yml` (a platform per version), and with systemd-enabled images when
  a role manages services through systemd itself.
- Heavier scenarios use real VMs (`ec2` or Vagrant drivers) for things a container can't show: kernels, reboots, firewalls.
- Testinfra (pytest) or Goss are alternatives to Ansible-written `verify.yml`; the same checks often run against the golden image.
- The pipeline order: lint → Molecule → build the image (lab 0710) → deploy: a broken role never reaches an image or a server.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0712
cat > ~/codekerdos/labs/0712/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0712 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0712/verify-result.txt for submission.
# Read-only: it reads your Git repositories and your GitHub account through the GitHub API; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0712; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
RP="$GHUSER/ob-infra"
c_molecule(){ "$HOME/.local/bin/molecule" --version 2>/dev/null | grep -q 'molecule 26.12.0' && "$HOME/.local/bin/molecule" --version 2>/dev/null | grep -q 'docker:26.11.0'; }
c_scen()    { M=$(raw "$RP" ansible/roles/nginx/molecule/default/molecule.yml); printf '%s' "$M" | grep -q 'name: docker' && printf '%s' "$M" | grep -q 'image: ubuntu:24.04' \
              && raw "$RP" ansible/roles/nginx/molecule/default/verify.yml | grep -q '/healthz'; }
c_test()    { F="$DIR/molecule-test.txt"; grep -q 'default > idempotence: Executed: Successful' "$F" && grep -q 'default > verify: Executed: Successful' "$F" && grep -qE 'actions=8 +successful=8'  "$F"; }
c_headers() { raw "$RP" ansible/roles/nginx/molecule/default/verify.yml | grep -q 'x_content_type_options' \
              && raw "$RP" ansible/roles/nginx/tasks/main.yml | grep -q 'add_header X-Frame-Options "DENY" always;'; }
c_ci()      { W=$(raw "$RP" .github/workflows/ansible.yml); printf '%s' "$W" | grep -q 'molecule test' && printf '%s' "$W" | grep -q 'molecule==26.12.0' \
              && g "repos/$RP/actions/workflows/ansible.yml/runs?branch=main&status=success&per_page=5" --jq '.total_count' | grep -qv '^0$'; }
c_pr()      { g "repos/$RP/pulls?state=closed&per_page=20" --jq '.[] | select(.merged_at != null) | .title' | grep -q 'OB-7123'; }
c_fixit()   { grep -q 'Idempotence test failed' "$DIR/fixit-molecule.txt" && ! raw "$RP" ansible/roles/nginx/tasks/main.yml | grep -q 'nginx -s reload'; }
c_incident(){ incident "$DIR/incident.md" && grep -qi 'idempoten' "$DIR/incident.md"; }
c_hard()    { grep -qE 'actions=8 +successful=8' "$DIR/molecule-hardening.txt" && raw "$RP" ansible/roles/hardening/molecule/default/verify.yml | grep -q 'sshd -T'; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "Molecule 26.12.0 with the Docker driver"            "Step 0" c_molecule
check 10 core    "Scenario: docker, ubuntu:24.04, verify checks"      "Step 1, committed in Step 4" c_scen
check 20 core    "molecule-test.txt: idempotence and verify passed"   "Step 2: molecule test | tee" c_test
check 15 core    "Header test written, role changed"                  "Step 3" c_headers
check 15 core    "CI: ansible.yml ran green on main"                  "Step 4" c_ci
check 5  core    "The OB-7123 pull request was merged"                "Step 4" c_pr
check 15 core    "Fix-it: idempotence failure seen, reload task gone" "Fix-it: tee fixit-molecule.txt, then git checkout" c_fixit
check 10 core    "incident.md has Symptom, Cause and Fix"             "Fix-it: fill in all three lines" c_incident
check 10 stretch "Hardening role scenario passes"                     "Step 5" c_hard
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0712/verify.sh.tmp ~/codekerdos/labs/0712/verify.sh && chmod +x ~/codekerdos/labs/0712/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0712/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0712/verify.sh
```

| Check | Points |
|---|---|
| Molecule installed; the scenario; a passing full test | 40 |
| Test-first change; CI on main; the merged PR | 35 |
| Fix-it and `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0712/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0712`
3. The link to the green `ansible roles` run of your merged PR

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Cannot connect to the Docker daemon` | Docker isn't running | Start Docker Engine (Phase 6, Docker track); `docker info` |
| `permission denied while trying to connect to the Docker daemon socket` | Your user isn't in the `docker` group | `sudo usermod -aG docker "$USER"`, then log out and in (WSL: `wsl --shutdown`) |
| `The role 'nginx' was not found` | `ANSIBLE_ROLES_PATH` missing in `molecule.yml`, or `molecule` run outside the role folder | Run from `roles/nginx`; compare `molecule.yml` with Step 1 |
| `sudo: not found` / `/bin/sh: python3: not found` | `prepare.yml` didn't run (`molecule converge` on an old container) | `molecule destroy`, then `molecule converge` |
| `Idempotence test failed` on the **home page** task | The container lacked `iproute2` on the first run, so the page's IP changed on the second | Keep `iproute2` in `prepare.yml` (a cloud image has it) |
| `toomanyrequests: You have reached your pull rate limit` | Docker Hub limits anonymous pulls | `docker login` (free account), or wait; the image is cached after the first pull |
| CI: `test (hardening)` fails with `No such file or directory: molecule.yml` | No scenario for that role yet | Step 5, or remove it from the matrix |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Molecule destroys its containers at the end of `molecule test`. Check nothing is left, and keep the image for next time:

```bash
docker ps -a --filter name=ob- --format '{{.Names}}' | wc -l
cd ~/codekerdos/labs/ob-infra/ansible/roles/nginx && molecule destroy >/dev/null 2>&1; echo "✔ clean"
```

`0` and `✔ clean`. The scenarios and the workflow stay in Git: every future role change is tested.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Molecule tests behaviour: create → converge → **idempotence** → verify → destroy, in a throwaway container, in about a minute.
- `verify.yml` says what "works" means; write the failing check first, then change the role.
- Idempotence matters: a task that is always `changed` restarts things for nothing and hides real drift. Use handlers,
  `changed_when`, `creates`.
- Run ansible-lint and Molecule on every pull request, before roles reach images or servers.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- systemd-enabled test containers, several platforms per scenario, and the `ec2`/Vagrant drivers for full VMs
- Testinfra (pytest) and Goss verifiers; `molecule test --all` with several scenarios per role
- Testing whole playbooks and collections (`ansible-test` for collection authors)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Molecule documentation](https://docs.ansible.com/projects/molecule/) · [molecule-plugins (Docker driver)](https://github.com/ansible-community/molecule-plugins)
- [Ansible: idempotency and `changed_when`](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_error_handling.html#defining-changed) · [Handlers](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_handlers.html)
- [nginx `add_header`](https://nginx.org/en/docs/http/ngx_http_headers_module.html#add_header) · [ansible-lint in CI](https://docs.ansible.com/projects/lint/usage/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0713 — AI Insight: Terraform and Playbooks from AI, Proved](../session-47-ai-mini-project-6/0713-ai-terraform-ansible.md)
