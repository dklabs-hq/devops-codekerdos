# Quiz — Session 7: Packages and SSH

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What does `sudo apt update` do?

- **A.** Upgrades every installed package to its newest version
- **B.** Updates APT itself to the latest release
- **C.** Installs security updates only
- **D.** Downloads the latest package index from each configured repository; nothing installed changes

### Q2 · Apply

After `sudo apt remove nginx-common`, `dpkg -l nginx-common` starts with `rc` and `/etc/nginx` still exists. What
removes the folder the right way?

- **A.** `sudo rm -rf /etc/nginx`
- **B.** `sudo apt purge nginx-common`
- **C.** `sudo apt autoremove`
- **D.** `sudo apt update`

### Q3 · Recall

Which command tells you which package installed `/usr/bin/curl`?

- **A.** `dpkg -S /usr/bin/curl`
- **B.** `dpkg -L curl`
- **C.** `apt show /usr/bin/curl`
- **D.** `which curl`

### Q4 · Analyse

You're adding a vendor's APT repository. Which setup is the secure one?

- **A.** Add the repository with `[trusted=yes]` so it never fails
- **B.** `curl … | sudo apt-key add -` so every repository can use the key
- **C.** Download the key, compare its full fingerprint with the vendor's published one, install it in
  `/etc/apt/keyrings/`, and name it in the repository's `Signed-By` field
- **D.** Download the key and trust it if the download used HTTPS

### Q5 · Apply

You tested your app with `gh` 2.83 and don't want `apt upgrade` to change it until you've tested the next version. What
do you run?

- **A.** `sudo apt remove gh`
- **B.** `sudo apt-mark hold gh`
- **C.** `sudo apt-mark manual gh`
- **D.** Turn off unattended-upgrades

### Q6 · Recall

Which file on the **server** lists the public keys allowed to log in as `deploy`?

- **A.** `/etc/ssh/ssh_host_ed25519_key.pub`
- **B.** `~/.ssh/known_hosts` on your laptop
- **C.** `/etc/ssh/sshd_config`
- **D.** `/home/deploy/.ssh/authorized_keys`

### Q7 · Analyse

You connect to a new server and SSH asks *"Are you sure you want to continue connecting?"* with a fingerprint. What
should you do?

- **A.** Compare the fingerprint with the real one from the server's console or your cloud provider, and only then
  answer `yes`
- **B.** Type `yes`: the question appears for every new server
- **C.** Use `-o StrictHostKeyChecking=no` so it never asks again
- **D.** Delete `~/.ssh/known_hosts`

### Q8 · Apply

`ssh orbit-shop` suddenly gives `Permission denied (publickey)`, and the server's journal says `Authentication refused:
bad ownership or modes for directory /home/deploy`. What's the fix?

- **A.** Set `StrictModes no` in `sshd_config`
- **B.** Generate a new key pair
- **C.** Remove group and world write access: `/home/deploy` 750, `.ssh` 700, `authorized_keys` 600
- **D.** Set `PasswordAuthentication yes`

### Q9 · Analyse

A cloud image ships `/etc/ssh/sshd_config.d/50-cloud-init.conf` with `PasswordAuthentication yes`. You add
`PasswordAuthentication no` in `99-hardening.conf`. What does `sudo sshd -T` show, and why?

- **A.** `passwordauthentication yes`: sshd uses the **first** value it reads, and `50-…` is read before `99-…`
- **B.** `passwordauthentication no`: the last file always wins
- **C.** An error: two files can't set the same option
- **D.** `passwordauthentication no`: `no` always beats `yes`

### Q10 · Recall

What does `ssh-add -t 8h ~/.ssh/orbit_deploy` do?

- **A.** Copies the public key to the server for 8 hours
- **B.** Unlocks the key once and keeps it in `ssh-agent` for 8 hours, so you don't retype the passphrase
- **C.** Removes the passphrase from the key file
- **D.** Creates a new key that expires in 8 hours

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
