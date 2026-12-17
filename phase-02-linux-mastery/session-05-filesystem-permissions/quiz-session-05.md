# Quiz — Session 5: The Linux Filesystem, Users and Permissions

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Where does Linux keep system-wide **settings** as text files?

- **A.** `/var/log`
- **B.** `/etc`
- **C.** `/home`
- **D.** `/tmp`

### Q2 · Apply

You're in `/home/priya/codekerdos/labs/0201/orbit-server/releases`. Which command takes you to
`/home/priya/codekerdos/labs/0201/incoming`?

- **A.** `cd incoming`
- **B.** `cd /incoming`
- **C.** `cd ../../incoming`
- **D.** `cd ~/incoming`

### Q3 · Analyse

`current` points to `releases/1.0.2`. You run `ln -sfn releases/1.0.1 current`. What happens, and why do
production teams deploy this way?

- **A.** The files of 1.0.2 are copied over 1.0.1, which is safer
- **B.** `current` now points to 1.0.1; the switch is instant and 1.0.2 stays on disk, so going back is one command
- **C.** Release 1.0.2 is deleted to save space
- **D.** Nothing happens because `current` already exists

### Q4 · Apply

`ls -l` shows `-rw-r--r--` for `secrets.conf`, which holds a database password. Which command applies
least privilege for its owner?

- **A.** `chmod 600 secrets.conf`
- **B.** `chmod 777 secrets.conf`
- **C.** `chmod 755 secrets.conf`
- **D.** `chmod 444 secrets.conf`

### Q5 · Recall

What is `-rwxr-x---` as a number?

- **A.** 755
- **B.** 640
- **C.** 750
- **D.** 570

### Q6 · Analyse

A folder has mode `drw-------` and you own it. `cat folder/file.txt` says `Permission denied`. Why?

- **A.** You need `w` to read files
- **B.** Files inside folders can never be read by their owner
- **C.** The file must be 777
- **D.** Without `x` on the folder, you can't enter it or reach files inside it

### Q7 · Apply

Your user is in the `orbit` group, which should be able to add files to `/srv/orbit/releases`. `ls -ld`
shows `drwxr-sr-x root orbit`. What is the least-privilege fix?

- **A.** `sudo chmod 777 /srv/orbit/releases`
- **B.** `sudo chmod 2775 /srv/orbit/releases` (and, if the deploy user should own it, `sudo chown ob-deploy:orbit …`)
- **C.** Work as root from now on
- **D.** Delete the folder and create it in `/tmp`

### Q8 · Recall

What does the **setgid** bit (`2` in `2775`) do on a shared folder?

- **A.** New files inside it get the folder's group, so the team keeps access to them
- **B.** Only the owner can delete files inside it
- **C.** Files inside become executable
- **D.** It hides the folder from other users

### Q9 · Apply

How do you check, without a password, whether user `ob-guest` can create a file in a folder?

- **A.** Log out and log in as `ob-guest`
- **B.** `chmod 777` the folder and see
- **C.** `sudo -u ob-guest touch /path/folder/test.txt`
- **D.** `cat /etc/passwd`

### Q10 · Analyse

An AI assistant suggests `sudo chmod -R 777 /srv` because "the deploy is failing with permission
denied". Why is this wrong, and what should you do instead?

- **A.** It's fine on servers, just not on laptops
- **B.** It's wrong only because `-R` is slow
- **C.** It's wrong because `sudo` isn't allowed in `/srv`
- **D.** It gives every user and program write access to everything in `/srv`; find which user needs which access (`ls -ld`, `id`) and fix the owner, group or mode for just that

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
