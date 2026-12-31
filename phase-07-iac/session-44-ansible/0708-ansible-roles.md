# 0708 — Roles and Configuration Management

| Phase | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 7 · Infrastructure as Code | 44 · Ansible | ⭐ Core 50 min · 🚀 Stretch 10 min | 🟢 The two servers from lab 0707 (about ₹1 more), destroyed at the end | Ansible 14.7.0, `ansible-galaxy`, `ansible-vault`, ansible-lint 26.11.1 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

A 300-line `site.yml` is hard to reuse and hard to review. A **role** packages one responsibility ("an nginx web server", "baseline
hardening") in a standard folder layout, with **defaults** a caller can override. Playbooks become short lists of roles.

```text
roles/nginx/
├── defaults/main.yml    variables with LOW precedence: the knobs callers may turn (nginx_port, nginx_banner…)
├── vars/main.yml        variables with HIGH precedence: internals callers must NOT override (often empty)
├── tasks/main.yml       what the role does
├── handlers/main.yml    "test the config, then reload"
├── templates/*.j2       files rendered per server
└── meta/main.yml        description, platforms, minimum Ansible version, dependencies
```

| Concept | What it means | Here |
|---|---|---|
| **Role** | Reusable unit: tasks + handlers + templates + defaults | `nginx`, later `hardening`, `shop_content` |
| **`group_vars/<group>/`** | Values for every host in a group | `group_vars/role_web/main.yml` |
| **Variable precedence** | Who wins when a variable is set in several places | role **defaults** < inventory/`group_vars` < `host_vars` < play vars < role **vars** < `-e` |
| **Ansible Vault** | Encrypts secrets so they can live in Git | `vault.yml` with the status-page token |
| **`no_log: true`** | Hides a task's values from output and logs | The task that writes the token |
| **Tags** | Run only part of a play | `--tags content` |
| **ansible-lint** | Best-practice checks (names, FQCNs, idempotence smells, role variable prefixes) | `--profile production` |

> 💡 **Analogy:** a role is a **recipe card** with "salt: to taste (default 1 tsp)". The cook (your `group_vars`) adjusts the salt;
> the card's **fixed** steps (role `vars`) aren't up for debate, which is exactly why putting the salt there breaks every cook's
> adjustment (the Fix-it).

![Roles: site.yml lists roles; the nginx role's defaults hold the knobs, overridden by group_vars/role_web (banner, shop name, the status token reference) and the encrypted vault.yml; tasks render templates and notify handlers; ansible-lint checks the role; a precedence ladder shows role defaults at the bottom, group_vars and host_vars above, then play vars, role vars, and extra vars at the top](images/0708-roles.svg)

### Your scenario

> 🎫 **Ticket OB-7081 · from Meera:** "Turn the playbook into a reusable nginx role that other teams can use with their own values.
> Add a status page for the on-call team, protected by a token that's encrypted in Git, and make it pass ansible-lint's production
> profile."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Create a role with `ansible-galaxy role init` and split a playbook into defaults, tasks, handlers and templates
- Override role defaults with `group_vars`, and explain Ansible's variable precedence
- Encrypt a secret with Ansible Vault, use it in a template, and hide it with `no_log`
- Run part of a play with tags, and make a role pass `ansible-lint --profile production`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0707](0707-ansible-basics.md) | `ansible lab_0707 -m ping -o` → two `SUCCESS` (run from `~/codekerdos/labs/ob-infra/ansible`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here

The block checks Ansible, re-creates the lab 0707 servers if they were destroyed, and pins their host keys again.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0708
cat > ~/codekerdos/labs/0708/start-lab.sh.tmp <<'START_SH'
#!/usr/bin/env bash
# Lab 0708 — Start here. Checks Ansible, makes sure the lab 0707 servers run, pins their host keys.
# Safe to run again.
set -euo pipefail
LABS="$HOME/codekerdos/labs"; W="$LABS/0708"; mkdir -p "$W" && cd "$W"
ok() { printf '  ✔ %s\n' "$*"; }
command -v gh >/dev/null 2>&1 || { echo "  ✖ GitHub CLI (gh) not found → lab 0403, Step 1 installs it"; exit 1; }
GHUSER=$(gh api user --jq .login 2>/dev/null || true)
[ -n "$GHUSER" ] || { echo "  ✖ gh isn't signed in → run:  gh auth login --hostname github.com --git-protocol https --web   then paste this block again"; exit 1; }
ok "GitHub CLI signed in as $GHUSER"
LABS="$HOME/codekerdos/labs"
command -v terraform >/dev/null 2>&1 || { echo "  ✖ terraform not found → lab 0701, Step 0 (then open a new terminal)"; exit 1; }
[ "$(terraform version 2>/dev/null | head -1)" = "Terraform v1.17.3" ] || { echo "  ✖ expected Terraform v1.17.3 → lab 0701, Step 0"; exit 1; }
[ -f "$LABS/tf-env.sh" ] || { echo "  ✖ $LABS/tf-env.sh not found → lab 0701, Step 0"; exit 1; }
. "$LABS/tf-env.sh" >/dev/null || { echo "  ✖ tf-env.sh failed → run:  aws login --remote   then paste this block again"; exit 1; }
ok "Terraform v1.17.3 · AWS …${ACCOUNT: -4} · admin IP $TF_VAR_admin_cidr"
INFRA="$LABS/ob-infra"
if [ -d "$INFRA/.git" ]; then git -C "$INFRA" switch -q main && git -C "$INFRA" pull -q --ff-only && ok "ob-infra updated"
else gh repo clone "$GHUSER/ob-infra" "$INFRA" -- -q && ok "cloned $GHUSER/ob-infra"; fi
"$HOME/.local/bin/ansible" --version 2>/dev/null | head -1 | grep -q 'core 2.21' || { echo "  ✖ Ansible not found → lab 0707, Step 0"; exit 1; }
[ -x "$LABS/pin-hostkeys.sh" ] && [ -f "$INFRA/stacks/ansible-0707/main.tf" ] && [ -f "$INFRA/ansible/site.yml" ] || { echo "  ✖ lab 0707 files missing → lab 0707"; exit 1; }
S="$INFRA/stacks/ansible-0707"
terraform -chdir="$S" init -backend-config="bucket=$STATE_BUCKET" >/dev/null
if terraform -chdir="$S" plan -detailed-exitcode >/dev/null 2>&1; then ok "lab 0707 servers are running"
else echo "  … (re)creating the lab 0707 servers (about 2 minutes)"; terraform -chdir="$S" apply -auto-approve >/dev/null; ok "servers ready"; fi
"$LABS/pin-hostkeys.sh" "$S"
mkdir -p "$HOME/.ansible" && chmod 700 "$HOME/.ansible"
echo "READY — run: source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible"
START_SH
mv ~/codekerdos/labs/0708/start-lab.sh.tmp ~/codekerdos/labs/0708/start-lab.sh && chmod +x ~/codekerdos/labs/0708/start-lab.sh && ~/codekerdos/labs/0708/start-lab.sh
```

</details>

✅ **Checkpoint:** `lab 0707 servers are running` (or `servers ready`), two `✔ … pinned` lines, `READY`.

---

### ⭐ Step 1 — The nginx Role

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
ansible-galaxy role init roles/nginx
rm -r roles/nginx/tests roles/nginx/files roles/nginx/README.md
cat > roles/nginx/defaults/main.yml <<'EOF'
---
# Defaults: the lowest precedence. Override them in group_vars or host_vars, not here.
nginx_port: 80
nginx_server_tokens: "off"
nginx_shop_name: Orbit Bazaar
nginx_banner: Welcome!
nginx_home_page: true  # false when another role (or S3) provides the site
nginx_status_token: ""  # set from the vault; empty = no /status page
EOF
cat > roles/nginx/tasks/main.yml <<'EOF'
---
- name: Install nginx
  ansible.builtin.apt:
    name: nginx
    state: present
    update_cache: true
    cache_valid_time: 3600
  tags: [packages]

- name: Remove the distribution's default site
  ansible.builtin.file:
    path: /etc/nginx/sites-enabled/default
    state: absent
  notify: Reload nginx
  tags: [config]

- name: Site configuration
  ansible.builtin.template:
    src: ob-shop.conf.j2
    dest: /etc/nginx/conf.d/ob-shop.conf
    owner: root
    group: root
    mode: "0644"
  notify: Reload nginx
  tags: [config]

- name: Hide the nginx version number
  ansible.builtin.copy:
    dest: /etc/nginx/conf.d/hardening.conf
    content: "server_tokens {{ nginx_server_tokens }};\n"
    owner: root
    group: root
    mode: "0644"
  notify: Reload nginx
  tags: [config]

- name: Status page, protected by a token from the vault
  ansible.builtin.template:
    src: ob-status.conf.j2
    dest: /etc/nginx/snippets/ob-status.conf
    owner: root
    group: root
    mode: "0600"
  no_log: true
  when: nginx_status_token | length > 0
  notify: Reload nginx
  tags: [config]

- name: Home page
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/html/index.html
    owner: root
    group: root
    mode: "0644"
  when: nginx_home_page | bool
  tags: [content]

- name: Ensure nginx runs now and after a reboot
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
  tags: [config]
EOF
cat > roles/nginx/handlers/main.yml <<'EOF'
---
# Both handlers listen to "Reload nginx" and run in this order: test the configuration first, then reload.
- name: Check the nginx configuration
  ansible.builtin.command: nginx -t
  changed_when: false
  listen: Reload nginx

- name: Reload the nginx service
  ansible.builtin.service:
    name: nginx
    state: reloaded
  listen: Reload nginx
EOF
cat > roles/nginx/templates/ob-shop.conf.j2 <<'EOF'
# {{ ansible_managed }}
server {
    listen {{ nginx_port }} default_server;
    server_name _;

    root /var/www/html;
    index index.html;

    location = /healthz {
        access_log off;
        default_type text/plain;
        return 200 "ok\n";
    }

    location / {
        try_files $uri $uri/ =404;
    }

    include /etc/nginx/snippets/ob-*.conf;
}
EOF
cat > roles/nginx/templates/ob-status.conf.j2 <<'EOF'
# {{ ansible_managed }}
location = /status {
    if ($http_x_status_token != "{{ nginx_status_token }}") {
        return 403;
    }
    stub_status;
}
EOF
cat > roles/nginx/templates/index.html.j2 <<'EOF'
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>{{ nginx_shop_name }}</title>
  <style>body{font-family:system-ui,sans-serif;max-width:40rem;margin:3rem auto}.banner{background:#fde68a;padding:.6rem 1rem;border-radius:.5rem}</style>
</head>
<body>
  <h1>{{ nginx_shop_name }}</h1>
  <p class="banner">{{ nginx_banner }}</p>
  <p>Served by <b>{{ inventory_hostname }}</b> ({{ ansible_facts['hostname'] }}, {{ ansible_facts['default_ipv4']['address'] | default('no IPv4') }})</p>
  <p><small>Configured by Ansible. Changes made by hand are overwritten on the next run.</small></p>
</body>
</html>
EOF
cat > roles/nginx/meta/main.yml <<'EOF'
---
galaxy_info:
  author: orbit-bazaar
  description: nginx serving the Orbit Bazaar shop page, with a token-protected status page
  license: MIT
  min_ansible_version: "2.21"
  platforms:
    - name: Ubuntu
      versions:
        - noble
dependencies: []
EOF
find roles/nginx -type f | sort
cat roles/nginx/vars/main.yml
```

| Part | Why |
|---|---|
| `ansible-galaxy role init` | Creates the standard layout (we delete what we don't use: tests, files, the generated README) |
| `nginx_*` names in `defaults` | ansible-lint's rule: role variables start with the role name, so two roles never fight over `port` |
| `tags: [packages]` / `[config]` / `[content]` | Lets you run just the page update, or just the config |
| `when: nginx_home_page \| bool` | The page can come from elsewhere (Mini Project 6 serves files from S3) |
| `no_log: true` on the status task | The token never appears in the output, the logs, or a CI log |
| `include /etc/nginx/snippets/ob-*.conf;` | Optional pieces (the status page) live in their own file with tighter permissions (`0600`) |
| `vars/main.yml` (empty) | High-precedence internals; **leave it empty** unless callers must never override something |

✅ **Checkpoint:** `- Role roles/nginx was created successfully`; the file list shows `defaults/`, `handlers/`, `meta/`, `tasks/`,
`templates/` (3 files) and `vars/main.yml`, which contains only a comment.

---

### ⭐ Step 2 — `group_vars` and a Short Playbook

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
mkdir -p group_vars/role_web && rm -rf host_vars
cat > group_vars/role_web/main.yml <<'EOF'
---
nginx_shop_name: Orbit Bazaar
nginx_banner: "Monsoon Sale: 20% off everything"
nginx_status_token: "{{ vault_nginx_status_token }}"
EOF
cat > site.yml <<'EOF'
---
- name: Configure the Orbit Bazaar web servers
  hosts: role_web
  become: true
  roles:
    - role: nginx
      tags: [nginx]
  post_tasks:
    - name: The health check answers
      ansible.builtin.uri:
        url: "http://{{ ansible_host | default(inventory_hostname) }}:{{ nginx_port }}/healthz"
        return_content: true
      delegate_to: localhost
      become: false
      register: health
      failed_when: health.content != "ok\n"
      tags: [nginx]
EOF
git rm -rq templates
ansible-playbook site.yml --limit lab_0707 --syntax-check
```

`group_vars/role_web/main.yml` refers to `vault_nginx_status_token`, which doesn't exist yet: the next step creates it, so don't run
the playbook yet.

| Line | Why |
|---|---|
| `group_vars/role_web/` next to `site.yml` | Loaded automatically for every host in `role_web` |
| `nginx_banner: "Monsoon Sale…"` | Overrides the role's default `Welcome!` |
| `nginx_status_token: "{{ vault_nginx_status_token }}"` | The readable file says **which** secret is used; the secret itself lives encrypted in `vault.yml` (a common naming convention: `vault_` prefix) |
| `post_tasks` → `uri` … `delegate_to: localhost` | After the role, your laptop requests `/healthz` on each server: the play fails if the site doesn't answer |
| `git rm -r templates` | The templates now live **in the role** |

✅ **Checkpoint:** `playbook: site.yml` (syntax OK).

---

### ⭐ Step 3 — A Secret in Git, Encrypted with Vault

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
( umask 077; openssl rand -base64 32 > ~/.ansible/ob-vault-pass; openssl rand -hex 16 > ~/.ansible/ob-status-token )
ls -l ~/.ansible/ob-vault-pass ~/.ansible/ob-status-token
grep -q '^vault_password_file' ansible.cfg || sed -i '/^\[defaults\]/a vault_password_file = ~/.ansible/ob-vault-pass' ansible.cfg
tr -d '\n' < ~/.ansible/ob-status-token | ansible-vault encrypt_string --stdin-name vault_nginx_status_token > group_vars/role_web/vault.yml
cat group_vars/role_web/vault.yml
ansible-playbook site.yml --limit lab_0707
```

Test the status page with and without the token:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
IP=$(terraform -chdir=../stacks/ansible-0707 output -json public_ips | python3 -c 'import json,sys; print(json.load(sys.stdin)["web-a"])')
curl -s -o /dev/null -w 'no token: %{http_code}\n' "http://$IP/status"
curl -s -H "X-Status-Token: $(cat ~/.ansible/ob-status-token)" "http://$IP/status"
ansible-playbook site.yml --limit lab_0707 -v 2>/dev/null | grep -A1 'Status page' | tail -1
cd ~/codekerdos/labs/ob-infra && git add ansible && git status --short ansible && git commit -m "OB-7081: nginx role, group_vars, status page token in Vault" && git push
```

| Piece | Why |
|---|---|
| `~/.ansible/ob-vault-pass` (`0600`, **outside** the repo) | The key that decrypts the vault. It never goes to Git, chat or an AI tool; in CI it comes from a secret |
| `vault_password_file` in `ansible.cfg` | Ansible finds the key without asking each time |
| `encrypt_string --stdin-name` | Encrypts one value (read from stdin, so it isn't in your shell history) as `!vault \|` YAML |
| `~/.ansible/ob-status-token` | Your copy of the token, to test the page (in a team it would live in a password manager) |

✅ **Checkpoint:** both files are `-rw-------`; `vault.yml` starts with `vault_nginx_status_token: !vault |` and
`$ANSIBLE_VAULT;1.1;AES256`; the play ends with `changed=` > 0 and the health check `ok`; `no token: 403`; with the token
`Active connections: 1`; the `-v` run shows `"censored": "the output has been hidden due to the fact that 'no_log: true' was
specified for this result"`; `git status` lists `vault.yml` (encrypted: safe to commit) and nothing from `~/.ansible`.

---

### ⭐ Step 4 — Tags and Lint

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
ansible-playbook site.yml --limit lab_0707 --list-tags
ansible-playbook site.yml --limit lab_0707 --tags content -e 'nginx_banner="Flash sale: 2 hours only"' | grep -E 'TASK|changed='
ansible-playbook site.yml --limit lab_0707 --tags content | grep -E 'changed='
ansible-lint --profile production site.yml roles
```

✅ **Checkpoint:** `--list-tags` shows `config, content, nginx, packages`; the tagged run executes only `Home page` (and the
always-run fact gathering) with `changed=1` per host; the second tagged run puts the group_vars banner back (`changed=1`);
ansible-lint ends with `Passed: 0 failure(s), 0 warning(s)` and `Profile 'production' was required, and it passed.`

---

### 🚀 Step 5 — A Hardening Role and a Rolling Run  ·  *stretch*

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
mkdir -p roles/hardening/{defaults,tasks,handlers,templates,meta}
cat > roles/hardening/defaults/main.yml <<'EOF'
---
hardening_ssh_password_auth: false
hardening_ssh_root_login: false
EOF
cat > roles/hardening/tasks/main.yml <<'EOF'
---
- name: SSH accepts keys only, and no root login
  ansible.builtin.template:
    src: 10-ob-hardening.conf.j2
    dest: /etc/ssh/sshd_config.d/10-ob-hardening.conf
    owner: root
    group: root
    mode: "0644"
    validate: /usr/sbin/sshd -t -f %s
  notify: Restart ssh

- name: Install unattended-upgrades for security patches
  ansible.builtin.apt:
    name: unattended-upgrades
    state: present
    update_cache: true
    cache_valid_time: 3600

- name: Turn on daily security upgrades
  ansible.builtin.copy:
    dest: /etc/apt/apt.conf.d/20auto-upgrades
    content: |
      APT::Periodic::Update-Package-Lists "1";
      APT::Periodic::Unattended-Upgrade "1";
    owner: root
    group: root
    mode: "0644"
EOF
cat > roles/hardening/handlers/main.yml <<'EOF'
---
- name: Restart ssh
  ansible.builtin.service:
    name: ssh
    state: restarted
EOF
cat > roles/hardening/templates/10-ob-hardening.conf.j2 <<'EOF'
# {{ ansible_managed }}
PasswordAuthentication {{ 'yes' if hardening_ssh_password_auth else 'no' }}
KbdInteractiveAuthentication no
PermitRootLogin {{ 'yes' if hardening_ssh_root_login else 'no' }}
EOF
cat > roles/hardening/meta/main.yml <<'EOF'
---
galaxy_info:
  author: orbit-bazaar
  description: Baseline hardening for the Orbit Bazaar servers (SSH keys only, automatic security updates)
  license: MIT
  min_ansible_version: "2.21"
  platforms:
    - name: Ubuntu
      versions:
        - noble
dependencies: []
EOF
cat > site.yml <<'EOF'
---
- name: Configure the Orbit Bazaar web servers
  hosts: role_web
  become: true
  serial: "{{ rolling_batch | default('100%') }}"  # rolling_batch=1 updates one server at a time
  roles:
    - role: hardening
      tags: [hardening]
    - role: nginx
      tags: [nginx]
  post_tasks:
    - name: The health check answers
      ansible.builtin.uri:
        url: "http://{{ ansible_host | default(inventory_hostname) }}:{{ nginx_port }}/healthz"
        return_content: true
      delegate_to: localhost
      become: false
      register: health
      failed_when: health.content != "ok\n"
      tags: [nginx]
EOF
ansible-playbook site.yml --limit lab_0707 -e rolling_batch=1 | grep -E '^PLAY|changed='
ansible lab_0707 -b -m shell -a 'sshd -T | grep -E "^(passwordauthentication|permitrootlogin) "' -o
ansible-lint --profile production site.yml roles | tail -1
cd ~/codekerdos/labs/ob-infra && git add ansible && git commit -m "OB-7082: hardening role, rolling runs" && git push
```

✅ **Checkpoint:** two `PLAY [Configure …]` batches (one server each, because `serial: 1`); `sshd -T` shows
`passwordauthentication no` and `permitrootlogin no` on both; lint still passes. `validate: /usr/sbin/sshd -t -f %s` checked the new
SSH configuration **before** it replaced the old one, so a typo can't lock you out.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Fix-it: "My group_vars Are Ignored"  ·  ~12 min

> 🎫 **Incident OB-7083 · from Ravi:** "Marketing changed the banner in `group_vars/role_web/main.yml` for the Diwali sale. The play
> runs green, `changed=0`, and the site still says `Welcome!`. Yesterday I added a 'safe default' for the banner to the role, in case
> someone forgets to set it."

Create the problem (Ravi's "safe default" and Marketing's change):

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
printf -- '---\n# Ravi: a safe default for the banner, in case group_vars forgets it\nnginx_banner: Welcome!\n' > roles/nginx/vars/main.yml
sed -i 's/^nginx_banner: .*/nginx_banner: "Diwali Sale: 30% off sweets and gifts"/' group_vars/role_web/main.yml
ansible-playbook site.yml --limit lab_0707 | grep -E 'changed='
IP=$(terraform -chdir=../stacks/ansible-0707 output -json public_ips | python3 -c 'import json,sys; print(json.load(sys.stdin)["web-a"])')
curl -s "http://$IP/" | grep 'class="banner"'
ansible lab_0707 -m ansible.builtin.debug -a var=nginx_banner -o
grep -rn 'nginx_banner' roles/ group_vars/
```

Investigate, then answer:

1. The ad-hoc `debug` (which loads the inventory and `group_vars`, but no roles) prints the Diwali text. The page says `Welcome!`.
   Which value wins **inside the play**, and where does it come from?
2. Why does `roles/nginx/vars/main.yml` beat `group_vars`? Where should a "safe default" go?
3. Fix it, prove the Diwali banner is on both servers, and commit.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3</summary>

1. `Welcome!`, from `roles/nginx/vars/main.yml`. The inventory is right (the ad-hoc `debug` shows Diwali), but inside the play the
   role's `vars` are loaded too, and they win; the `grep` shows the two places that set it (plus the harmless default in
   `defaults/`).
2. Role **vars** have high precedence: above inventory, `group_vars` and `host_vars`, and above play `vars`. They're meant for values
   the role's callers must not change. A default that callers **should** be able to override belongs in **`defaults/main.yml`**
   (the lowest precedence), and the role already has `nginx_banner: Welcome!` there, so Ravi's line added nothing but a lock.
3. Empty `vars/main.yml` again (the default stays in `defaults/`), run, check, commit:

```bash
source ~/codekerdos/labs/tf-env.sh && cd ~/codekerdos/labs/ob-infra/ansible
printf -- '---\n# vars file for nginx (high precedence: only internals callers must never override)\n' > roles/nginx/vars/main.yml
grep -n nginx_banner roles/nginx/defaults/main.yml group_vars/role_web/main.yml
ansible-playbook site.yml --limit lab_0707 | grep -E 'changed='
ansible-inventory --list | python3 -c 'import json,sys; h=json.load(sys.stdin)["_meta"]["hostvars"]; [print(v["ansible_host"]) for k, v in h.items() if k.startswith("ob-0707")]' \
  | xargs -I{} curl -s --max-time 5 http://{}/ | grep 'class="banner"'
cd ~/codekerdos/labs/ob-infra && git add ansible && git commit -m "OB-7083: banner default back in role defaults; group_vars wins again" && git push
```

   `changed=1` per host, and both servers print `<p class="banner">Diwali Sale: 30% off sweets and
   gifts</p>`. To see the value a **play** uses, add a task `ansible.builtin.debug: var=nginx_banner` (or run with `-v` and read
   the rendered template diff); ad-hoc `debug` only knows the inventory's view.

</details>

Record it:

```bash
cat > ~/codekerdos/labs/0708/incident.md <<'EOF'
Symptom: <what the site showed, and what Ansible reported>
Cause:   <where the winning value came from, and why it wins>
Fix:     <the change, and the proof>
EOF
vim ~/codekerdos/labs/0708/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> — ⚠️ fix it first; this file only records it</summary>

```bash
cat > ~/codekerdos/labs/0708/incident.md <<'EOF'
Symptom: after setting the Diwali banner in group_vars/role_web/main.yml the play ran green with changed=0 and the site still showed "Welcome!", although ad-hoc debug showed the Diwali value
Cause:   nginx_banner was set in roles/nginx/vars/main.yml; role vars have higher precedence than group_vars, so the group value was ignored
Fix:     emptied roles/nginx/vars/main.yml (the default lives in defaults/main.yml); play changed=1 per host; both pages show the Diwali banner
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0708/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Roles are versioned and shared (a Git repository per role, or a **collection**), installed with `ansible-galaxy install -r
  requirements.yml`, and tested with **Molecule** (spins up a container or VM, converges twice, checks idempotence).
- Secrets come from a vault at run time (Ansible Vault with the key in the CI secret store, or HashiCorp Vault / AWS Secrets Manager
  lookups); `no_log` on every task that touches them.
- `ansible-lint --profile production` runs in CI on every pull request, like `terraform fmt`/`test`.
- Rolling updates (`serial`, `max_fail_percentage`) behind a load balancer change servers a few at a time without downtime.
- Configuration drift is corrected by scheduled runs; `--check --diff` in CI shows what a merge would change on the servers.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0708
cat > ~/codekerdos/labs/0708/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0708 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0708/verify-result.txt for submission.
# Read-only: it reads your Terraform state, your AWS account, your servers' web pages and GitHub; it never commits, pushes or changes anything.
# Works on Ubuntu (WSL2) and macOS.
set -u
LAB=0708; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
command -v terraform >/dev/null 2>&1 || { echo "❌ terraform not found: lab 0701, Step 0 installs it (then open a new terminal)"; exit 1; }
ACCOUNT=$(aws sts get-caller-identity --query Account --output text 2>/dev/null)
STATE_BUCKET="ob-tfstate-$ACCOUNT-ap-south-1"; INFRA="$HOME/codekerdos/labs/ob-infra"
st()   { aws s3 cp "s3://$STATE_BUCKET/$1" - 2>/dev/null; }                 # st <key> → remote state JSON
res()  { python3 -c 'import json,sys; d=json.load(sys.stdin); [print((r["module"]+"." if r.get("module") else "")+r["type"]+"."+r["name"]+("" if "index_key" not in i else "[%s]" % json.dumps(i["index_key"]))) for r in d.get("resources",[]) if r["mode"]=="managed" for i in r["instances"]]' 2>/dev/null; }   # res < state → instance addresses
web()  { curl -fsS --max-time 8 "$@" 2>/dev/null; }
RP="$GHUSER/ob-infra"; AN="$INFRA/ansible"; S="$INFRA/stacks/ansible-0707"; export PATH="$HOME/.local/bin:$PATH"
eval "$(aws configure export-credentials --format env 2>/dev/null)" 2>/dev/null || true
IPS() { terraform -chdir="$S" output -json public_ips 2>/dev/null | python3 -c 'import json,sys; print(" ".join(json.load(sys.stdin).values()))'; }
A()   { (cd "$AN" && ansible "$@" 2>/dev/null); }
c_role()    { for f in tasks/main.yml handlers/main.yml defaults/main.yml meta/main.yml templates/ob-shop.conf.j2 templates/index.html.j2; do raw "$RP" "ansible/roles/nginx/$f" | grep -q . || return 1; done; \
              ! raw "$RP" ansible/roles/nginx/vars/main.yml | grep -q '^nginx_banner'; }
c_site()    { raw "$RP" ansible/site.yml | grep -q 'role: nginx' && ! raw "$RP" ansible/site.yml | grep -q '^  tasks:'; }
c_gv()      { G=$(raw "$RP" ansible/group_vars/role_web/main.yml); printf '%s' "$G" | grep -q '^nginx_banner:' && printf '%s' "$G" | grep -qF '{{ vault_nginx_status_token }}'; }
c_vault()   { V=$(raw "$RP" ansible/group_vars/role_web/vault.yml); printf '%s' "$V" | grep -q '^vault_nginx_status_token: !vault |' && printf '%s' "$V" | grep -q 'ANSIBLE_VAULT;1.1;AES256' \
              && [ "$(stat -c %a "$HOME/.ansible/ob-vault-pass" 2>/dev/null || stat -f %Lp "$HOME/.ansible/ob-vault-pass")" = 600 ] \
              && ! g "repos/$RP/git/trees/HEAD?recursive=1" --jq '.tree[].path' | grep -qE 'vault-pass|status-token'; }
c_status()  { T=$(cat "$HOME/.ansible/ob-status-token" 2>/dev/null); n=0; for ip in $(IPS); do [ "$(curl -s -o /dev/null -w '%{http_code}' --max-time 8 "http://$ip/status")" = 403 ] \
              && curl -s --max-time 8 -H "X-Status-Token: $T" "http://$ip/status" | grep -q 'Active connections' && n=$((n+1)); done; [ "$n" -eq 2 ]; }
c_banner()  { B=$(raw "$RP" ansible/group_vars/role_web/main.yml | sed -n 's/^nginx_banner: "\{0,1\}\([^"]*\)"\{0,1\}$/\1/p'); [ -n "$B" ] && n=0 && for ip in $(IPS); do web "http://$ip/" | grep -qF "$B" && n=$((n+1)); done; [ "$n" -eq 2 ]; }
c_idem()    { O=$(cd "$AN" && ansible-playbook site.yml --limit lab_0707 --check 2>/dev/null); [ "$(printf '%s\n' "$O" | grep -cE 'ob-0707-web-. +: ok=[0-9]+ +changed=0 +unreachable=0 +failed=0')" -eq 2 ]; }
c_lint()    { (cd "$AN" && ansible-lint --profile production site.yml roles >/dev/null 2>&1); }
c_incident(){ incident "$DIR/incident.md"; }
c_harden()  { [ "$(A lab_0707 -b -m shell -a 'sshd -T | grep -c "^passwordauthentication no"' -o | grep -c '(stdout) 1$')" -eq 2 ]; }

NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · GitHub: $GHUSER · AWS …${ACCOUNT: -4} · Terraform $(terraform version 2>/dev/null | head -1 | cut -d' ' -f2)"
line "──────────────────────────────────────────────────────────────────────"
check 10 core    "nginx role in Git; vars/ has no banner"              "Step 1 and the Fix-it" c_role
check 5  core    "site.yml is a list of roles"                         "Step 2" c_site
check 5  core    "group_vars: banner and the vault reference"          "Step 2" c_gv
check 15 core    "vault.yml encrypted in Git; key 0600, not in Git"    "Step 3" c_vault
check 15 core    "Status page: 403 without token, stats with it"       "Step 3" c_status
check 10 core    "Both servers show the group_vars banner"             "Fix-it" c_banner
check 10 core    "Idempotent: --check reports changed=0"               "Run the play once more" c_idem
check 15 core    "ansible-lint production profile passes"              "Step 4" c_lint
check 15 core    "incident.md has Symptom, Cause and Fix"              "Fix-it: fill in all three lines" c_incident
check 10 stretch "Hardening: SSH password login off on both"           "Step 5" c_harden
line "──────────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0708/verify.sh.tmp ~/codekerdos/labs/0708/verify.sh && chmod +x ~/codekerdos/labs/0708/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0708/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0708/verify.sh
```

| Check | Points |
|---|---|
| Role, playbook, `group_vars` | 20 |
| Vault and the status page | 30 |
| Banner, idempotence, lint | 35 |
| `incident.md` | 15 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0708/verify-result.txt`
2. `incident.md` from `~/codekerdos/labs/0708`
3. The link to `ansible/roles/nginx/` in your `ob-infra` repository. **Never** submit `~/.ansible/ob-vault-pass` or the token

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `'vault_nginx_status_token' is undefined` | `vault.yml` not created yet (Step 3) | Do Step 3 before running the play |
| `Attempting to decrypt but no vault secrets found` | `vault_password_file` missing from `ansible.cfg` | The `sed` in Step 3; check with `grep vault ansible.cfg` |
| `Decryption failed (no vault secrets were found that could decrypt)` | The vault was encrypted with another password file | Recreate the password and `vault.yml` together (Step 3) |
| `the role 'nginx' was not found` | Running from the wrong folder | `cd ~/codekerdos/labs/ob-infra/ansible` (roles are found next to `site.yml`) |
| The `uri` post-task fails | nginx isn't answering on that server (or your IP changed and port 80 is fine but SSH isn't) | `curl http://<ip>/healthz`; on the server `sudo nginx -t` |
| Lint: `var-naming[no-role-prefix]` | A role variable without the `nginx_` prefix | Rename it everywhere (defaults, templates, group_vars) |
| `sshd: no hostkeys available` or `Missing privilege separation directory` (stretch) | Unusual image | Ubuntu 24.04 EC2 images have both; check you're on the lab servers |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Run `verify.sh` **first**. Then destroy the servers (the role and the vault stay in Git for Mini Project 6):

```bash
source ~/codekerdos/labs/tf-env.sh && terraform -chdir=~/codekerdos/labs/ob-infra/stacks/ansible-0707 destroy -auto-approve | tail -1
aws ec2 describe-instances --filters Name=tag:Lab,Values=0707 Name=instance-state-name,Values=pending,running,stopped --query 'length(Reservations)'
```

`Destroy complete! Resources: 15 destroyed.` and `0`. Keep `~/.ansible/ob-vault-pass` and `ob-status-token`: Mini Project 6 uses the
same vault.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- A role packages one responsibility with a standard layout; playbooks become short lists of roles.
- `defaults/` are the knobs (lowest precedence); `group_vars`/`host_vars` turn them; role `vars/` override almost everything, so keep
  them for internals.
- When precedence surprises you, `grep -rn <name>` across roles, `group_vars` and `host_vars`, and debug the value inside the play.
- Ansible Vault keeps secrets encrypted in Git; the vault password stays outside the repo; `no_log` keeps values out of logs.
- Tags run part of a play; ansible-lint's production profile catches naming, FQCN and idempotence smells.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

- Collections, `requirements.yml` and Ansible Galaxy publishing
- Molecule tests for roles
- Secrets from HashiCorp Vault or AWS Secrets Manager lookups instead of Ansible Vault

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Roles](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html) · [Variable precedence](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_variables.html#understanding-variable-precedence) · [`group_vars` and `host_vars`](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html#organizing-host-and-group-variables)
- [Ansible Vault](https://docs.ansible.com/ansible/latest/vault_guide/index.html) · [`no_log`](https://docs.ansible.com/ansible/latest/reference_appendices/logging.html#protecting-sensitive-data-with-no-log) · [Tags](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_tags.html)
- [ansible-lint profiles](https://docs.ansible.com/projects/lint/profiles/) · [Rolling updates (`serial`)](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_strategies.html#setting-the-batch-size-with-serial)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0709 — Golden Images With Packer: Bake Once, Launch in Seconds](../session-45-golden-images/0709-golden-image-packer.md)
