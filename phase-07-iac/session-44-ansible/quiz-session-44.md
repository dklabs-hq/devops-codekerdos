# Quiz — Session 44: Ansible

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

How does Ansible change a server?

- **A.** From your laptop over SSH: it sends small modules, runs them with the server's Python, and removes them; no agent runs on the server
- **B.** Through an agent installed on every server that polls for changes
- **C.** Through the AWS API, like Terraform
- **D.** By rebuilding the server from an image

### Q2 · Apply

You run the same playbook twice. The second run shows `changed=0` for both servers. What does that tell you?

- **A.** The second run failed silently
- **B.** Ansible skipped the servers
- **C.** Everything was already in the desired state, so nothing was done: the playbook is idempotent
- **D.** The handlers ran again

### Q3 · Analyse

Ravi added `shell: echo "server_tokens off;" >> /etc/nginx/nginx.conf`. The first run works; the second run fails at `nginx -t` with
`"server_tokens" directive is duplicate`. What's the fix?

- **A.** Add `ignore_errors: true` to the task
- **B.** Run the playbook only once
- **C.** Add `become: true`
- **D.** Describe the state instead of the step: a `copy` or `template` of a config file (or `lineinfile`)

### Q4 · Recall

When does a handler run?

- **A.** Before every task
- **B.** Once, at the end of the play (or at `flush_handlers`), and only if a task that notifies it reported a change
- **C.** Every time the playbook runs
- **D.** Only when a task fails

### Q5 · Apply

You changed the banner in `group_vars`. How do you see exactly what would change on the servers, without changing anything?

- **A.** `ansible-playbook site.yml --check --diff`
- **B.** `ansible-playbook site.yml --syntax-check`
- **C.** `ansible-lint`
- **D.** `ansible-inventory --graph`

### Q6 · Recall

With the `aws_ec2` inventory, where does the group `role_web` come from?

- **A.** From `/etc/ansible/hosts`
- **B.** From the security group's name
- **C.** From the AWS Region
- **D.** From `keyed_groups`: the tag `Role = web` (set by Terraform) becomes the group `role_web`

### Q7 · Analyse

Marketing set `nginx_banner: "Diwali Sale: 30% off sweets and gifts"` in `group_vars/role_web/main.yml`. The play runs green and the
page still says `Welcome!`. The role has a new file `vars/main.yml` with `nginx_banner: Welcome!`. Why?

- **A.** `group_vars` only work with static inventories
- **B.** The template is cached on the server
- **C.** Role `vars/` have higher precedence than `group_vars`, so the role's value wins; a safe default belongs in `defaults/`
- **D.** The banner needs single quotes instead of double quotes

### Q8 · Apply

The status page needs a token, and the playbook must stay in a public repository. What do you do?

- **A.** Put the token in `group_vars` and make the repository private
- **B.** Encrypt it with `ansible-vault encrypt_string`, keep the vault password in a `0600` file outside the repository, and use `no_log` on tasks that handle it
- **C.** Pass it with `-e` and paste it into the README
- **D.** Store it in the template

### Q9 · Recall

How does lab 0707 trust the servers' SSH host keys?

- **A.** It reads each server's host keys from its EC2 console output (through the AWS API) into a `known_hosts` file, and keeps `host_key_checking = True`
- **B.** It accepts whatever key the server presents the first time
- **C.** It sets `StrictHostKeyChecking=no`
- **D.** It doesn't use SSH

### Q10 · Analyse

The hardening play uses `serial: 1` and a post-task that checks `/healthz`. A change breaks nginx on the first server. What happens?

- **A.** Ansible changes all servers at once and reports the failure at the end
- **B.** Ansible rolls back the first server automatically
- **C.** Only the first server is changed; its check fails and the run stops, so the other server keeps serving
- **D.** Ansible skips the check
