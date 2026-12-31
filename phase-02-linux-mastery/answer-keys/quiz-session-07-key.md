# Quiz Answer Key — Session 7: Packages and SSH

> 🔒 Trainer and grader use only. One point per question; pass mark 7 / 10.

**Answer string:** `DBACBDACAB`

| Q | Answer | Level | Why it's right, and why the others are wrong |
|---|---|---|---|
| 1 | **D** | Recall | `apt update` refreshes the index only. Upgrading is `apt upgrade` (A); APT itself (B) and security-only installs (C) are other jobs (the latter is unattended-upgrades). |
| 2 | **B** | Apply | `purge` removes the package's configuration files and its `rc` entry. `rm -rf` (A) leaves dpkg's record behind; `autoremove` (C) only removes unneeded dependencies; `update` (D) touches the index. |
| 3 | **A** | Recall | `dpkg -S <file>` searches which package owns a file. `dpkg -L` (B) lists the files of a package you already know; `apt show` (C) takes package names; `which` (D) only prints the path. |
| 4 | **C** | Analyse | A verified fingerprint proves it's the vendor's key; `Signed-By` limits that key to that one repository. `trusted=yes` (A) disables the check; `apt-key` (B) is removed and trusted keys everywhere; HTTPS (D) proves only who served the file, not whose key it is. |
| 5 | **B** | Apply | `hold` pins the installed version until `unhold`. Removing (A) isn't pinning; `manual` (C) only changes autoremove behaviour; turning off unattended-upgrades (D) stops security fixes for everything and doesn't stop `apt upgrade`. |
| 6 | **D** | Recall | `authorized_keys` in the user's `~/.ssh` lists allowed public keys. A is the server's own host key; B is the client's list of verified servers; C is the server's settings. |
| 7 | **A** | Analyse | The question is the moment to detect an impostor: verify the fingerprint through another channel. B skips the check; C disables host key checking for good (never in this course); D throws away every verified host. |
| 8 | **C** | Apply | `StrictModes` refuses keys when the home, `.ssh` or `authorized_keys` is writable by others; restore 750/700/600. A hides a real hole; B doesn't help (the key was fine); D re-opens password guessing. |
| 9 | **A** | Analyse | `sshd_config` includes `sshd_config.d/*.conf` in name order and keeps the first value for each option, so `50-cloud-init.conf` wins over `99-…`. That's why the lab names its file `10-…`. B and D are false; C: duplicates are allowed, just ignored. |
| 10 | **B** | Recall | The agent holds the decrypted key in memory for the lifetime given. Copying keys to servers is `ssh-copy-id` (A); the file stays encrypted (C); no new key is made (D). |

**If many learners miss the same question:** re-teach at the start of Session 8 with a 2-minute live demo
(`apt policy gh` and the `.sources` file for Q4/Q5; `sudo sshd -T | grep passwordauthentication` with two drop-ins for Q9).
