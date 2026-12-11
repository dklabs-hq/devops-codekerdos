# Quiz — Session 8: Mini Project 5A — WordPress the Production Way

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the project |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Analyse

Why build `FROM wordpress:7.1-php8.4-apache` instead of installing Apache, PHP and WordPress on `ubuntu:24.04`
in your own Dockerfile?

- **A.** Ubuntu images can't run Apache
- **B.** The official image is maintained and rebuilt with security fixes; you only add your small customisations
- **C.** Official images don't need volumes
- **D.** It's the only way to use PHP 8.4

### Q2 · Apply

In a Compose health check, why write `$$(cat /run/secrets/db_root_password)` instead of `$(cat …)`?

- **A.** `$$` makes the command run twice
- **B.** `$$` hides the password from logs
- **C.** Compose treats `$` as its own variable syntax; `$$` passes a literal `$` to the container's shell
- **D.** It's required by MySQL

### Q3 · Recall

Why is `db` attached only to the `backend` network, which is `internal: true`?

- **A.** So only services on `backend` can reach it, and it has no route to the internet
- **B.** MySQL can't use two networks
- **C.** Internal networks are faster
- **D.** So it can publish port 3306 safely

### Q4 · Apply

WordPress reads `WORDPRESS_DB_PASSWORD_FILE` as the `www-data` user. Outside Swarm, Compose mounts secret files with
their host permissions. What's a sensible setup on a single host?

- **A.** `chmod 777` the secret files
- **B.** Put the password in `environment:` instead
- **C.** Run WordPress as root
- **D.** Secret files `644` inside a `700` folder, so the app can read them and other host users can't reach them

### Q5 · Recall

What does `docker compose run --rm wpcli wp core install …` do?

- **A.** Starts a short-lived WP-CLI container that shares the WordPress volume and network, runs the command, then removes itself
- **B.** Installs WP-CLI into the `blog` container permanently
- **C.** Rebuilds the `blog` image
- **D.** Starts the `tools` profile for every future `up`

### Q6 · Analyse

Why use `mysqldump --single-transaction` for the backup?

- **A.** It compresses the dump
- **B.** It locks every table until the dump finishes
- **C.** It gives a consistent snapshot of InnoDB tables without stopping the site
- **D.** It encrypts the dump

### Q7 · Apply

Your database dump exists and isn't empty. What proves it's a usable backup?

- **A.** Its file size is over 1 MB
- **B.** Restoring it into a fresh MySQL and finding the expected posts
- **C.** `grep` finds the word `INSERT`
- **D.** It has a `.sql` extension

### Q8 · Analyse

After writing a new password into `secrets/db_password.txt` and recreating the stack, WordPress can't connect.
Why?

- **A.** `MYSQL_PASSWORD_FILE` is applied only when the data directory is empty; the existing volume still has the old password
- **B.** Secrets can't be changed after the first start
- **C.** WordPress caches the password in the image
- **D.** The `db` health check deleted the user

### Q9 · Apply

What's the right no-outage order for rotating the WordPress database password?

- **A.** Delete the volume, then start again with the new password
- **B.** Update the secret file, restart everything, hope MySQL picks it up
- **C.** Stop the site, edit `wp-config.php` by hand inside the container
- **D.** Change the password in MySQL (`ALTER USER`), update the secret, restart the app

### Q10 · Recall

Which item must **never** be submitted with the project or committed to git?

- **A.** `compose.yaml`
- **B.** `RUNBOOK.md`
- **C.** The `secrets/` and `backups/` folders
- **D.** The `Dockerfile`

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
