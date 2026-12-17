# 0021 — Mini Project 5A: Containerize and Run WordPress the Production Way

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Intermediate | 8 · Mini Project 5A | 2 hours in class + 1–2 hours take-home (runbook) | 🟢 Free | Docker Engine 29, Compose, `wordpress:7.1-php8.4-apache`, `mysql:8.4`, `wordpress:cli-2-php8.4`, `alpine:3.24` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

This is the project that proves you can do the job on your own: take a real application with a database,
**containerize** it, **run** it with everything from Levels 1 and 2, **back it up**, **restore** it, **fix**
a real outage, and hand over a **runbook** a colleague could follow at 2 AM.

The app is the **Orbit Bazaar blog**: WordPress (PHP on Apache) and MySQL.

![Mini Project 5A: the custom ob/blog image built from the official WordPress image; the Compose stack with blog on frontend and backend networks publishing 127.0.0.1:8080; db (MySQL 8.4) on the internal backend network with the db-data volume; secrets mounted as files; wp-html volume shared with the wpcli tool; backups written to the host and restore-tested](images/0021-mini-project.svg)

> 💡 **Why not install Apache, PHP and WordPress on Ubuntu by hand in a Dockerfile?** You could, but then
> **you** own every security update for Apache, PHP and its extensions. The official `wordpress` image is
> maintained, rebuilt when its base gets fixes, and pinned by version here. You customise it with a short
> Dockerfile instead: the same idea as `FROM node:26-alpine` in lab 0010.

### What you must deliver

| Part | Deliverable | Where it's checked |
|---|---|---|
| **A** | A custom image `ob/blog:1.0.0` built from a Dockerfile | `verify.sh` |
| **B** | A `compose.yaml` that meets every requirement in the table in Part B | `verify.sh` |
| **C** | WordPress installed, with the Orbit Bazaar welcome post | `verify.sh` |
| **D** | A database backup **and a restore test** into a fresh database | `verify.sh` |
| **E** | An incident fixed and written up | `verify.sh` + `incident.md` |
| **F** | `RUNBOOK.md`: how to start, stop, back up, restore, upgrade | Trainer review (rubric) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Extend an official image with a Dockerfile: configuration, labels, a health check
- Write a production Compose file from requirements, not from a finished example
- Handle secrets as files for **two** different official images
- Back up and restore a MySQL database, and prove it
- Diagnose a real "Error establishing a database connection"
- Write operating instructions someone else can follow

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| Sessions 1–7 | Especially [0014](../session-05-storage/0014-volumes-database-backup.md) (backup/restore), [0018](../session-06-networking/0018-multi-tier-network.md) (internal networks) and [0020](../session-07-docker-compose/0020-compose-environments.md) (secrets) |
| Port 8080 free | `docker ps --filter publish=8080` lists nothing |
| About 1.5 GB free disk | The WordPress and MySQL images |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Project Steps

### Step 0 — Start Here: Folder, Secrets, Images

```bash
mkdir -p ~/codekerdos/labs/0021/blog/{wordpress,secrets,backups} && cd ~/codekerdos/labs/0021/blog
docker compose -p ob-blog down 2>/dev/null; true
for i in wordpress:7.1-php8.4-apache mysql:8.4 wordpress:cli-2-php8.4 alpine:3.24; do docker pull -q "$i"; done

for s in db_root_password db_password wp_admin_password; do
  tr -dc 'A-Za-z0-9' </dev/urandom | head -c 24 > secrets/$s.txt
done
chmod 700 secrets && chmod 644 secrets/*.txt
echo "BLOG_VERSION=1.0.0" > .env
ls -la secrets
```

**🔍 Why `644` files in a `700` folder:** outside Docker Swarm, Compose mounts secret files with their host
permissions. MySQL reads its files as root, but WordPress's PHP code reads the database password as the
`www-data` user, so the file must be readable. The **folder** is private, so other users on the host can't
get to the files.

---

## Part A — The Custom Image  ·  ~20 min

> 🎫 **Ticket OB-801 · from the content team:** "We upload product photos up to 25 MB, and the security team
> wants the server to stop advertising its Apache and PHP versions."

Create the configuration files and the Dockerfile:

```bash
cd ~/codekerdos/labs/0021/blog/wordpress
cat > uploads.ini <<'EOF'
upload_max_filesize = 32M
post_max_size = 32M
memory_limit = 256M
expose_php = Off
EOF

cat > security.conf <<'EOF'
ServerTokens Prod
ServerSignature Off
EOF

cat > Dockerfile <<'EOF'
FROM wordpress:7.1-php8.4-apache

LABEL org.opencontainers.image.title="orbit-bazaar-blog" \
      org.opencontainers.image.vendor="Orbit Bazaar" \
      org.opencontainers.image.version="1.0.0"

COPY uploads.ini /usr/local/etc/php/conf.d/zz-orbit-uploads.ini
COPY security.conf /etc/apache2/conf-enabled/zz-orbit-security.conf

HEALTHCHECK --interval=15s --timeout=5s --start-period=30s --retries=3 \
  CMD curl -fsS -o /dev/null http://127.0.0.1/wp-login.php || exit 1
EOF
cat > .dockerignore <<'EOF'
*.md
.git
EOF
cd ~/codekerdos/labs/0021/blog
docker build -t ob/blog:1.0.0 ./wordpress
docker run --rm ob/blog:1.0.0 php -r 'echo ini_get("upload_max_filesize"), " ", ini_get("expose_php") ? "expose_php=On" : "expose_php=Off", PHP_EOL;'
```

**🔍 What it does:** the official image already contains Apache, PHP and WordPress. You add two small
configuration files and a health check that loads the login page through PHP. If PHP or the database
connection breaks, `wp-login.php` returns an error and the container turns **unhealthy**.

✅ **Checkpoint:** `32M expose_php=Off`.

---

## Part B — The Compose File (Your Work)  ·  ~50 min

> 🎫 **Ticket OB-802 · from the platform lead:** "Run the blog with our standard. Here are the
> requirements. You write the file."

### Requirements

| # | Requirement |
|---|---|
| B1 | Project name `ob-blog`. Services: `blog` (your image), `db` (`mysql:8.4`), and `wpcli` (`wordpress:cli-2-php8.4`, in the profile `tools`) |
| B2 | `blog` is built from `./wordpress` and tagged `ob/blog:${BLOG_VERSION}`; the variable is **required** |
| B3 | Only `blog` publishes a port: `127.0.0.1:8080` → `80` |
| B4 | Two networks: `frontend` and `backend`; `backend` is **internal**. `db` is on `backend` only; `blog` on both; `wpcli` on `backend` |
| B5 | Secrets as **files** for every password: `db_root_password`, `db_password`. No password in `environment:` |
| B6 | `db`: database `wordpress`, user `wordpress`, using `MYSQL_ROOT_PASSWORD_FILE` and `MYSQL_PASSWORD_FILE` |
| B7 | `blog`: `WORDPRESS_DB_HOST=db`, `WORDPRESS_DB_NAME`, `WORDPRESS_DB_USER`, and `WORDPRESS_DB_PASSWORD_FILE` |
| B8 | Named volumes: `db-data` for MySQL's data (`/var/lib/mysql`), `wp-html` for WordPress (`/var/www/html`), shared with `wpcli` |
| B9 | `db` has a health check; `blog` starts only when `db` is **healthy** |
| B10 | `blog` and `db`: `restart: unless-stopped`, memory limits (`blog` 512M, `db` 1G), log rotation (10m × 3), labels `app` and `owner` |
| B11 | `wpcli` runs as user `33:33` (the `www-data` user of the Apache image) and gets the same `WORDPRESS_DB_*` settings and secret as `blog` |

Start from this skeleton and fill in every `TODO`:

<details>
<summary>👉 <b>Click to view</b> — <code>compose.yaml</code> skeleton</summary>

```bash
cat > ~/codekerdos/labs/0021/blog/compose.yaml <<'EOF'
name: ob-blog

x-logging: &logging
  driver: json-file
  options: { max-size: "10m", max-file: "3" }

x-wp-db-env: &wp-db-env
  WORDPRESS_DB_HOST: db
  WORDPRESS_DB_NAME: wordpress
  WORDPRESS_DB_USER: wordpress
  WORDPRESS_DB_PASSWORD_FILE: /run/secrets/db_password

services:
  db:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      # TODO B6: the two *_FILE variables
    secrets: [] # TODO B5
    volumes:
      - db-data:/var/lib/mysql
    networks: [] # TODO B4
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -u root --password=\"$$(cat /run/secrets/db_root_password)\" --silent"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s
    # TODO B10: restart, deploy.resources.limits.memory, logging, labels

  blog:
    # TODO B2: build and image
    environment: *wp-db-env
    secrets: [db_password]
    volumes:
      - wp-html:/var/www/html
    # TODO B3: ports
    # TODO B4: networks
    # TODO B9: depends_on with a condition
    # TODO B10: restart, limits, logging, labels

  wpcli:
    image: wordpress:cli-2-php8.4
    profiles: [tools]
    # TODO B11: user, environment, secrets, volumes, networks

networks:
  # TODO B4

volumes:
  db-data: {}
  wp-html: {}

secrets:
  db_root_password: { file: ./secrets/db_root_password.txt }
  db_password:      { file: ./secrets/db_password.txt }
EOF
code ~/codekerdos/labs/0021/blog/compose.yaml
```

</details>

<details>
<summary>✅ <b>Click to view</b> — answer: the complete <code>compose.yaml</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0021/blog/compose.yaml <<'EOF'
name: ob-blog

x-logging: &logging
  driver: json-file
  options: { max-size: "10m", max-file: "3" }

x-wp-db-env: &wp-db-env
  WORDPRESS_DB_HOST: db
  WORDPRESS_DB_NAME: wordpress
  WORDPRESS_DB_USER: wordpress
  WORDPRESS_DB_PASSWORD_FILE: /run/secrets/db_password

services:
  db:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_ROOT_PASSWORD_FILE: /run/secrets/db_root_password
      MYSQL_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_root_password, db_password]
    volumes:
      - db-data:/var/lib/mysql
    networks: [backend]
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -u root --password=\"$$(cat /run/secrets/db_root_password)\" --silent"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s
    restart: unless-stopped
    deploy:
      resources:
        limits:
          memory: 1G
    logging: *logging
    labels:
      app: orbit-bazaar-blog
      owner: content-team

  blog:
    build: ./wordpress
    image: ob/blog:${BLOG_VERSION:?set BLOG_VERSION in .env}
    environment: *wp-db-env
    secrets: [db_password]
    volumes:
      - wp-html:/var/www/html
    ports:
      - "127.0.0.1:8080:80"
    networks: [frontend, backend]
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    deploy:
      resources:
        limits:
          memory: 512M
    logging: *logging
    labels:
      app: orbit-bazaar-blog
      owner: content-team

  wpcli:
    image: wordpress:cli-2-php8.4
    profiles: [tools]
    user: "33:33"
    environment: *wp-db-env
    secrets: [db_password]
    volumes:
      - wp-html:/var/www/html
    networks: [backend]

networks:
  frontend: {}
  backend:
    internal: true

volumes:
  db-data: {}
  wp-html: {}

secrets:
  db_root_password: { file: ./secrets/db_root_password.txt }
  db_password:      { file: ./secrets/db_password.txt }
EOF
cd ~/codekerdos/labs/0021/blog && docker compose config --quiet && echo "valid"
```

| Requirement | Where it is |
|---|---|
| B2 | `build: ./wordpress` + `image: ob/blog:${BLOG_VERSION:?…}` (`:?` makes it required) |
| B3 | Only `blog` has `ports`, bound to `127.0.0.1:8080` |
| B4 | `backend` is `internal: true`; `db` only on `backend`; `blog` on both; `wpcli` on `backend` |
| B5–B7 | Passwords only as `*_FILE` variables pointing at `/run/secrets/…` |
| B9 | `depends_on: db: condition: service_healthy` |
| B10 | `restart`, `deploy.resources.limits.memory`, the `*logging` anchor, `app` and `owner` labels |
| B11 | `user: "33:33"`, the same `*wp-db-env` anchor and `db_password` secret, the `wp-html` volume |

</details>

Check your file, then start the stack:

```bash
cd ~/codekerdos/labs/0021/blog
docker compose config --quiet && echo "valid"
docker compose up -d --build
docker compose ps
```

> 💡 **Stuck for more than 10 minutes on one requirement?** Every one of them appeared in labs 0014–0020.
> `docker compose config` shows exactly what Compose understood. The `$$` in the health check is how you
> write a literal `$` inside a Compose file.

✅ **Checkpoint:** `valid`; after a minute `db` is `(healthy)` and `blog` is `(healthy)` or still
`(health: starting)`; `curl -sI http://localhost:8080/ | head -1` returns a `302` (the installer).

---

## Part C — Install WordPress Without Clicking  ·  ~10 min

```bash
cd ~/codekerdos/labs/0021/blog
docker compose run --rm wpcli wp core install \
  --url="http://localhost:8080" --title="Orbit Bazaar Blog" \
  --admin_user=obadmin --admin_password="$(cat secrets/wp_admin_password.txt)" \
  --admin_email=admin@example.com --skip-email

docker compose run --rm wpcli wp post create --post_status=publish \
  --post_title="Welcome to the Orbit Bazaar blog" \
  --post_content="Deals, launches and stories from orbit."

docker compose run --rm wpcli wp post list --fields=ID,post_title,post_status
curl -s http://localhost:8080/ | grep -o '<title>.*</title>'
curl -sI http://localhost:8080/ | grep -iE '^server:|^x-powered-by:'
```

Open `http://localhost:8080` in your browser, and log in at `/wp-admin` as `obadmin` with the password from
`secrets/wp_admin_password.txt`.

**🔍 What it does:** `wpcli` is the official WordPress command-line tool, running in its own short-lived
container that shares the `wp-html` volume and the database. It's the same "one-off task container" idea as
the backup containers in lab 0014. Installs and content changes become **repeatable commands** instead of
clicks.

✅ **Checkpoint:** `Success: WordPress installed successfully.`, the welcome post in the list, the title
`Orbit Bazaar Blog`, `Server: Apache` **without** a version, and **no** `X-Powered-By` header.

---

## Part D — Back Up and Prove the Restore  ·  ~25 min

> 🎫 **Ticket OB-803 · from the data team:** "No blog goes live without a tested restore."

**D1 — Logical database backup:**

```bash
cd ~/codekerdos/labs/0021/blog
STAMP=$(date +%Y%m%d-%H%M)
docker compose exec -T db sh -c 'exec mysqldump --single-transaction -uroot -p"$(cat /run/secrets/db_root_password)" wordpress' \
  > backups/wordpress-$STAMP.sql
chmod 600 backups/*.sql
grep -c 'Welcome to the Orbit Bazaar blog' backups/wordpress-$STAMP.sql
echo "$STAMP" > backups/LATEST
```

**D2 — Files backup (themes, plugins, uploads):**

```bash
docker run --rm -v ob-blog_wp-html:/data:ro -v ~/codekerdos/labs/0021/blog/backups:/backup alpine:3.24 \
  tar czf /backup/wp-content-$(cat backups/LATEST).tgz -C /data wp-content
ls -lh backups/
```

**D3 — Restore test into a fresh MySQL:**

```bash
docker run -d --name ob-blog-restore-test -e MYSQL_ROOT_PASSWORD=restore-test-only -e MYSQL_DATABASE=wordpress mysql:8.4
echo "waiting for MySQL..."; until docker exec ob-blog-restore-test mysqladmin ping -uroot -prestore-test-only --silent 2>/dev/null; do sleep 3; done
docker exec -i ob-blog-restore-test mysql -uroot -prestore-test-only wordpress < backups/wordpress-$(cat backups/LATEST).sql
docker exec ob-blog-restore-test mysql -uroot -prestore-test-only -N -e \
  "SELECT post_title FROM wordpress.wp_posts WHERE post_status='publish' AND post_type='post';"
```

**🔍 Why each part:** `--single-transaction` gives a consistent dump without stopping the site. The files
backup covers what the database doesn't (uploaded images, plugins). The restore test proves the dump loads
into a database that has **never seen** the original.

✅ **Checkpoint:** `1` match in the dump, two archives in `backups/`, and `Welcome to the Orbit Bazaar blog`
from the restored database.

Leave `ob-blog-restore-test` running for `verify.sh`.

---

## Part E — Fix-it: "Error Establishing a Database Connection"  ·  ~15 min

> 🎫 **Incident OB-804:** "Security asked us to rotate the database password. We wrote a new password into
> `secrets/db_password.txt` and restarted everything. Now the blog shows *Error establishing a database
> connection*."

Reproduce the rotation exactly as the team did it:

```bash
cd ~/codekerdos/labs/0021/blog
cp secrets/db_password.txt /tmp/ob-old-db-password.txt
tr -dc 'A-Za-z0-9' </dev/urandom | head -c 24 > secrets/db_password.txt
docker compose up -d --force-recreate
sleep 40
docker compose ps
curl -s http://localhost:8080/ | grep -io 'error establishing a database connection'
```

1. Which container is unhealthy, and what does its health check / the page say?
2. `db` was recreated too, with the new password file. Why does MySQL still expect the **old** password?
   (Think about lab 0014's init scripts.)
3. Rotate the password **properly**: make MySQL's `wordpress` user use the **new** password, without losing
   any posts, and prove the blog is healthy again. Then delete `/tmp/ob-old-db-password.txt`.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. `blog` is `(unhealthy)`: its health check loads `wp-login.php`, which fails, and the page says
   `Error establishing a database connection`. `db` is `(healthy)`.
2. `MYSQL_PASSWORD_FILE` is used **only when the data folder is empty** (the first start), like lab 0014's
   init scripts. The `db-data` volume already holds the `wordpress` user with the **old** password, so MySQL
   ignored the new file, and WordPress now sends a password MySQL doesn't accept.
3. Change the password **inside** MySQL to match the new file, restart the blog, and prove it:
   ```bash
   cd ~/codekerdos/labs/0021/blog
   docker compose exec -T db sh -c 'mysql -uroot -p"$(cat /run/secrets/db_root_password)" \
     -e "ALTER USER '"'"'wordpress'"'"'@'"'"'%'"'"' IDENTIFIED BY '"'"'$(cat /run/secrets/db_password)'"'"'; FLUSH PRIVILEGES;"'
   docker compose restart blog
   sleep 40; docker compose ps
   docker compose exec -T db sh -c 'mysql -uwordpress -p"$(cat /run/secrets/db_password)" -N -e "SELECT COUNT(*) FROM wp_posts WHERE post_status='"'"'publish'"'"'" wordpress'
   curl -s http://localhost:8080/ | grep -o '<title>.*</title>'
   rm /tmp/ob-old-db-password.txt
   ```
   `blog` is `(healthy)`, the `wordpress` user logs in with the new password, the posts are still there, and
   the title is `Orbit Bazaar Blog`. (The odd quoting passes single quotes through two shells. Real rotations
   change the database **first**, then the secret file, then restart the app: no outage.)

</details>

```bash
cat > ~/codekerdos/labs/0021/incident.md <<'EOF'
Symptom: <what you saw: the exact error or status>
Cause:   <why it happened, with your evidence>
Fix:     <what you did, and how you proved it works>
EOF
code ~/codekerdos/labs/0021/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0021/incident.md <<'EOF'
Symptom: after writing a new secrets/db_password.txt and running docker compose up -d --force-recreate, blog was unhealthy and the page said "Error establishing a database connection"; db was healthy
Cause:   MYSQL_PASSWORD_FILE is only used when the data folder is empty; the db-data volume already had the wordpress user with the old password, so MySQL kept it while WordPress sent the new one
Fix:     ran ALTER USER 'wordpress'@'%' IDENTIFIED BY the new secret inside db, then docker compose restart blog; blog is healthy again, the posts are still there, and /tmp/ob-old-db-password.txt is deleted
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0021/incident.md
```

The last command must print `3`.

</details>

---

## Part F — The Runbook (Take-Home)

> 🎫 **Ticket OB-805 · from the on-call lead:** "If you're on holiday and the blog breaks, the person on call
> must be able to run it from your notes alone."

Write `~/codekerdos/labs/0021/blog/RUNBOOK.md` with these sections (use real commands from your project):

| Section | Must include |
|---|---|
| **Architecture** | Services, networks (which is internal), volumes, secrets, the one published port |
| **Start / stop / status** | Commands, and what "healthy" looks like |
| **Back up** | The two backup commands, where files go, how to copy them off the machine |
| **Restore** | Step by step, including a restore test |
| **Upgrade** | How to move to a new WordPress or MySQL version safely (backup first, pin versions, test) |
| **Rotate the DB password** | The no-outage order from Part E |
| **Troubleshooting** | At least three symptoms with causes and fixes from this project |
| **AI usage note** *(only if you used AI)* | Tool, what for, what you changed, how you verified it ([AI guidelines](../../../../ai-guidelines.md)) |

<details>
<summary>✅ <b>Click to view</b> — answer: a complete <code>RUNBOOK.md</code> (paste the whole block into your terminal)</summary>

````bash
cat > ~/codekerdos/labs/0021/blog/RUNBOOK.md <<'RUNBOOK_EOF'
# Orbit Bazaar Blog — Runbook

Project folder: `~/codekerdos/labs/0021/blog` · Compose project: `ob-blog` · Owner: content team

## Architecture

| Part | What |
|---|---|
| Services | `blog` (`ob/blog:${BLOG_VERSION}`, WordPress on Apache), `db` (`mysql:8.4`), `wpcli` (`wordpress:cli-2-php8.4`, profile `tools`, one-off tasks) |
| Networks | `frontend` (blog only) and `backend` (**internal**: no internet; `db`, `blog`, `wpcli`) |
| Volumes | `ob-blog_db-data` → `/var/lib/mysql`; `ob-blog_wp-html` → `/var/www/html` (shared with `wpcli`) |
| Secrets | `secrets/db_root_password.txt`, `secrets/db_password.txt` (folder `700`), mounted at `/run/secrets/…` |
| Published port | Only `blog`: `127.0.0.1:8080` → `80`. The database has no published port |

## Start, stop and status

```bash
cd ~/codekerdos/labs/0021/blog
docker compose up -d --build      # start (or apply changes)
docker compose ps                 # healthy = db (healthy) and blog (healthy)
docker compose logs --tail 50 blog
docker compose stop               # stop, keep containers and data
docker compose down               # remove containers and networks; volumes (data) stay
```

Healthy looks like: both services `Up … (healthy)`, and `curl -sI http://localhost:8080/ | head -1` returns `200`.

## Back up

```bash
cd ~/codekerdos/labs/0021/blog
STAMP=$(date +%Y%m%d-%H%M)
docker compose exec -T db sh -c 'exec mysqldump --single-transaction -uroot -p"$(cat /run/secrets/db_root_password)" wordpress' > backups/wordpress-$STAMP.sql
docker run --rm -v ob-blog_wp-html:/data:ro -v "$PWD/backups":/backup alpine:3.24 tar czf /backup/wp-content-$STAMP.tgz -C /data wp-content
chmod 600 backups/*; echo "$STAMP" > backups/LATEST
```

Files go to `backups/`. Copy them off the machine every day (for example to an S3 bucket with `aws s3 cp`, or
with `scp` to a backup server). A backup that only lives on the same disk is not a backup.

## Restore

1. Restore test first, into a throwaway MySQL (never into production first):
   ```bash
   docker run -d --name ob-blog-restore-test -e MYSQL_ROOT_PASSWORD=restore-test-only -e MYSQL_DATABASE=wordpress mysql:8.4
   until docker exec ob-blog-restore-test mysqladmin ping -uroot -prestore-test-only --silent 2>/dev/null; do sleep 3; done
   docker exec -i ob-blog-restore-test mysql -uroot -prestore-test-only wordpress < backups/wordpress-$(cat backups/LATEST).sql
   docker exec ob-blog-restore-test mysql -uroot -prestore-test-only -N -e "SELECT COUNT(*) FROM wordpress.wp_posts;"
   docker rm -f ob-blog-restore-test
   ```
2. Real restore: `docker compose stop blog`, then
   `docker compose exec -T db sh -c 'exec mysql -uroot -p"$(cat /run/secrets/db_root_password)" wordpress' < backups/wordpress-<STAMP>.sql`
3. Files: `docker run --rm -v ob-blog_wp-html:/data -v "$PWD/backups":/backup alpine:3.24 tar xzf /backup/wp-content-<STAMP>.tgz -C /data`
4. `docker compose start blog`, check `docker compose ps` and the home page.

## Upgrade

1. Take a backup and run the restore test (above).
2. Change one pinned version at a time: the `FROM` line in `wordpress/Dockerfile` (then raise `BLOG_VERSION`
   in `.env`), or the `mysql:8.4` tag (only within a supported upgrade path; never skip major versions).
3. `docker compose up -d --build`, wait for `(healthy)`, check the site and `wp-admin`.
4. Roll back: put the old tag back and `docker compose up -d`; restore the backup if the database was changed.

## Rotate the DB password

No-outage order (the database first, the app second):

```bash
cd ~/codekerdos/labs/0021/blog
NEW=$(tr -dc 'A-Za-z0-9' </dev/urandom | head -c 24)
docker compose exec -T db sh -c "mysql -uroot -p\"\$(cat /run/secrets/db_root_password)\" -e \"ALTER USER 'wordpress'@'%' IDENTIFIED BY '$NEW'; FLUSH PRIVILEGES;\""
printf '%s' "$NEW" > secrets/db_password.txt; unset NEW
docker compose up -d --force-recreate blog
```

Never change only the secret file: MySQL reads `MYSQL_PASSWORD_FILE` only on the very first start.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Page says "Error establishing a database connection"; `blog` unhealthy | The `wordpress` user's password in MySQL doesn't match `secrets/db_password.txt` (file changed without `ALTER USER`) | Run the rotation's `ALTER USER` with the file's password, then `docker compose restart blog` |
| `docker compose` fails: `required variable BLOG_VERSION is missing a value` | `.env` missing or empty | `echo "BLOG_VERSION=1.0.0" > .env` |
| `blog` stays in `Created`, never starts | `db` never becomes healthy (wrong root password file, out of memory) | `docker compose logs db`; check the secret files and the 1G limit |
| Uploads over 2 MB fail | Image built without `uploads.ini` | Rebuild: `docker compose up -d --build`; check with `php -r 'echo ini_get("upload_max_filesize");'` |
| Port 8080 already in use | Another container or program on 8080 | `docker ps --filter publish=8080`; stop it or change the port mapping |
RUNBOOK_EOF
grep -ciE '^#+ .*(architecture|start|back ?up|restore|upgrade|rotat|troubleshoot)' ~/codekerdos/labs/0021/blog/RUNBOOK.md
````

The last command must print `7` (at least `6` passes). Add an **AI usage note** section only if you used AI.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- The same Compose file runs on a server behind a TLS-terminating load balancer or reverse proxy; the blog
  port stays on `127.0.0.1`.
- The database is often a managed service (Amazon RDS); WordPress containers stay stateless except
  `wp-content`, which goes to shared storage or object storage.
- Backups run on a schedule, go off-host, are encrypted, and are restore-tested monthly.
- Image versions are pinned and updated deliberately: WordPress core auto-updates write into the volume,
  so many teams disable them and update the **image** instead.
- Passwords are rotated in the database first, then in the secret store, then in the app.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0021
cat > ~/codekerdos/labs/0021/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0021 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0021/verify-result.txt for submission.
set -u
LAB=0021; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line()  { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {   # check <points> <core|stretch> <description> <hint> <function>
  local pts=$1 kind=$2 desc=$3 hint=$4 fn=$5
  if [ "$kind" = stretch ]; then SMAX=$((SMAX + pts)); desc="🚀 $desc"; else MAX=$((MAX + pts)); fi
  if "$fn" >/dev/null 2>&1; then
    if [ "$kind" = stretch ]; then SSCORE=$((SSCORE + pts)); else SCORE=$((SCORE + pts)); fi
    line "$(printf '✅ %-52s %3s/%-3s' "$desc" "$pts" "$pts")"
  else
    line "$(printf '❌ %-52s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"
  fi
}
ci() { docker inspect --format "$2" "$1" 2>/dev/null; }
c_incident() { [ "$(grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' "$DIR/incident.md")" -ge 3 ]; }
P="$DIR/blog"
dc() { docker compose --project-directory "$P" -p ob-blog "$@"; }
cfg() { dc config 2>/dev/null; }
nets() { ci "$1" '{{range $n, $v := .NetworkSettings.Networks}}{{$n}} {{end}}'; }
c_image()    { docker image inspect ob/blog:1.0.0 --format '{{index .Config.Labels "org.opencontainers.image.version"}}' | grep -qx 1.0.0 \
               && docker image inspect ob/blog:1.0.0 --format '{{json .Config.Healthcheck.Test}}' | grep -q wp-login; }
c_phpconf()  { docker run --rm ob/blog:1.0.0 php -r 'echo ini_get("upload_max_filesize");' | grep -qx 32M; }
c_required() { grep -Eq 'ob/blog:\$\{BLOG_VERSION:\?' "$P/compose.yaml"; }
c_healthy()  { [ "$(ci ob-blog-db-1 '{{.State.Health.Status}}')" = healthy ] && [ "$(ci ob-blog-blog-1 '{{.State.Health.Status}}')" = healthy ]; }
c_port()     { [ "$(docker port ob-blog-blog-1 80/tcp)" = "127.0.0.1:8080" ] && [ -z "$(docker port ob-blog-db-1)" ]; }
c_netlayout(){ [ "$(docker network inspect ob-blog_backend --format '{{.Internal}}')" = true ] && [ "$(nets ob-blog-db-1 | xargs)" = ob-blog_backend ] \
               && nets ob-blog-blog-1 | grep -q frontend && nets ob-blog-blog-1 | grep -q backend; }
c_nopass()   { ! ci ob-blog-db-1 '{{range .Config.Env}}{{println .}}{{end}}' | grep -Eq '^MYSQL_(ROOT_)?PASSWORD=' \
               && ! ci ob-blog-blog-1 '{{range .Config.Env}}{{println .}}{{end}}' | grep -q '^WORDPRESS_DB_PASSWORD='; }
c_files()    { ci ob-blog-db-1 '{{range .Config.Env}}{{println .}}{{end}}' | grep -q '^MYSQL_PASSWORD_FILE=' \
               && ci ob-blog-blog-1 '{{range .Config.Env}}{{println .}}{{end}}' | grep -q '^WORDPRESS_DB_PASSWORD_FILE='; }
c_volumes()  { ci ob-blog-db-1 '{{range .Mounts}}{{.Name}}:{{.Destination}} {{end}}' | grep -q 'ob-blog_db-data:/var/lib/mysql' \
               && ci ob-blog-blog-1 '{{range .Mounts}}{{.Name}}:{{.Destination}} {{end}}' | grep -q 'ob-blog_wp-html:/var/www/html'; }
c_depends()  { cfg | grep -A3 'depends_on' | grep -q 'service_healthy'; }
c_hardening(){ for c in ob-blog-blog-1 ob-blog-db-1; do [ "$(ci $c '{{.HostConfig.RestartPolicy.Name}}')" = unless-stopped ] && [ "$(ci $c '{{.HostConfig.Memory}}')" != 0 ] \
               && ci $c '{{index .HostConfig.LogConfig.Config "max-size"}}' | grep -q 10m && [ -n "$(ci $c '{{index .Config.Labels "owner"}}')" ] || return 1; done; }
c_wpcli()    { dc --profile tools config 2>/dev/null | grep -A40 '^  wpcli:' | grep -q 'user: "\?33:33' && dc --profile tools config 2>/dev/null | grep -A40 '^  wpcli:' | grep -q 'tools'; }
c_install()  { curl -fsS --max-time 10 http://localhost:8080/ | grep -q '<title>.*Orbit Bazaar Blog'; }
c_noleak()   { ! curl -fsSI --max-time 10 http://localhost:8080/ | grep -iq '^x-powered-by' && curl -fsSI --max-time 10 http://localhost:8080/ | grep -iq '^server: Apache.\?$'; }
c_backup()   { f="$P/backups/wordpress-$(cat "$P/backups/LATEST" 2>/dev/null).sql"; [ -s "$f" ] && grep -q 'Orbit Bazaar' "$f" && ls "$P"/backups/wp-content-*.tgz; }
c_restore()  { docker exec ob-blog-restore-test mysql -uroot -prestore-test-only -N -e "SELECT COUNT(*) FROM wordpress.wp_posts WHERE post_title LIKE 'Welcome to the Orbit Bazaar%';" 2>/dev/null | grep -q '^[1-9]'; }
c_rotated()  { [ ! -e /tmp/ob-old-db-password.txt ] && docker exec ob-blog-db-1 sh -c 'mysql -uwordpress -p"$(cat /run/secrets/db_password)" -e "SELECT 1" wordpress' >/dev/null 2>&1; }
c_runbook()  { [ -f "$P/RUNBOOK.md" ] && [ "$(grep -ciE '^#+ .*(architecture|start|back ?up|restore|upgrade|rotat|troubleshoot)' "$P/RUNBOOK.md")" -ge 6 ]; }
NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
line "Part A — image"
check 5  core    "ob/blog:1.0.0: labels and wp-login health check" "Part A" c_image
check 5  core    "PHP upload limit 32M in the image"              "Part A: uploads.ini" c_phpconf
line "Part B — compose"
check 5  core    "Image tag uses a required BLOG_VERSION"         "B2: ob/blog:\${BLOG_VERSION:?…}" c_required
check 5  core    "db and blog are healthy"                        "B9; docker compose ps; docker compose logs" c_healthy
check 5  core    "Only blog publishes, on 127.0.0.1:8080"         "B3" c_port
check 10 core    "backend internal; db on backend only; blog on both" "B4" c_netlayout
check 10 core    "No password in any environment variable"        "B5–B7: use *_FILE and secrets:" c_nopass
check 5  core    "Password files used by db and blog"             "B6–B7" c_files
check 5  core    "Named volumes for MySQL and WordPress"          "B8" c_volumes
check 5  core    "blog waits for a healthy db"                    "B9: depends_on … condition: service_healthy" c_depends
check 5  core    "Restart, memory limit, log rotation, owner label" "B10" c_hardening
check 5  core    "wpcli: profile tools, user 33:33"               "B11" c_wpcli
line "Part C — install"
check 5  core    "WordPress installed: Orbit Bazaar Blog"         "Part C" c_install
check 5  core    "No PHP or Apache version leaked in headers"     "Part A: expose_php Off, ServerTokens Prod" c_noleak
line "Part D — backup and restore"
check 5  core    "Database and files backups exist"               "D1, D2" c_backup
check 5  core    "Restore test shows the welcome post"            "D3" c_restore
line "Part E — incident"
check 5  core    "Password rotated properly, old copy deleted"    "Part E" c_rotated
check 5  core    "incident.md has Symptom, Cause and Fix"         "Part E" c_incident
line "Part F — runbook (also graded by the trainer)"
check 10 stretch "RUNBOOK.md has the required sections"           "Part F" c_runbook
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0021/verify.sh.tmp ~/codekerdos/labs/0021/verify.sh && chmod +x ~/codekerdos/labs/0021/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0021/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0021/verify.sh
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📋 Grading Rubric (100 points)

| Area | Points | How |
|---|---|---|
| `verify.sh` core score | 70 | Scaled from the core checks above (Parts A–E) |
| `RUNBOOK.md` quality | 20 | Trainer: complete, correct commands, a stranger could follow it |
| `incident.md` quality | 10 | Trainer: correct root cause (init-only password), correct no-outage rotation order |
| **Pass** | **70** | And Part B must have **no** password in environment variables |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Submit

1. `~/codekerdos/labs/0021/verify-result.txt`
2. `~/codekerdos/labs/0021/blog/compose.yaml`, `wordpress/Dockerfile`
3. `~/codekerdos/labs/0021/blog/RUNBOOK.md` and `~/codekerdos/labs/0021/incident.md`
4. A screenshot of the blog's home page with the welcome post

**Never submit** the `secrets/` folder or the `backups/` folder: they contain passwords and data.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `db` restarts; logs say `--initialize specified but the data directory has files in it` | Leftover data in the volume from an earlier attempt with different settings | Lab only: `docker compose down -v`, then `up -d` again |
| `blog` waits forever: `dependency db failed to start` | `db` health check failing | `docker compose logs db`; check the `$$` and the secret name in the health check |
| Page: `Error establishing a database connection` | Wrong password, wrong host, or `db` not on `backend` | Part E; `docker compose config`; `docker compose exec blog getent hosts db` |
| `wpcli`: `Error: This does not seem to be a WordPress installation` | `wpcli` doesn't share `wp-html` at `/var/www/html` | B8/B11 volumes |
| `wpcli`: permission errors writing files | Not running as `33:33` | B11 |
| `docker compose run wpcli …`: `no such service: wpcli` | Profile not active, or the service is misnamed | `docker compose run` starts profiled services directly; check the name |
| `Bind for 127.0.0.1:8080 failed` | Another lab still runs | `docker ps --filter publish=8080` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** submitting:

```bash
docker rm -f -v ob-blog-restore-test 2>/dev/null
cd ~/codekerdos/labs/0021/blog && docker compose down
```

`docker compose down -v` also deletes the blog's database and files. Only do that when you're sure.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Extend maintained official images with small Dockerfiles; don't hand-build runtimes.
- A production Compose file is a checklist: pinned versions, required variables, internal data network,
  localhost entry point, secrets as files, named volumes, health-checked start order, restart, limits, logs,
  labels.
- One-off tasks (install, backup) run in short-lived containers that share volumes and networks.
- Backups count only after a restore test into a fresh database.
- Database passwords set by `*_FILE` variables apply only on first start: rotate inside the database first.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [WordPress official image](https://hub.docker.com/_/wordpress) · [MySQL official image](https://hub.docker.com/_/mysql)
- [WP-CLI](https://developer.wordpress.org/cli/commands/) · [`wp core install`](https://developer.wordpress.org/cli/commands/core/install/)
- [`mysqldump`](https://dev.mysql.com/doc/refman/8.4/en/mysqldump.html) · [`ALTER USER`](https://dev.mysql.com/doc/refman/8.4/en/alter-user.html)
- [Compose secrets](https://docs.docker.com/compose/how-tos/use-secrets/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [Session 8 notes](notes-session-08.md) · [Session 8 quiz](quiz-session-08.md) · Level 3 starts with
[Session 9 — Multi-Stage Builds](../../level-3-advanced/session-09-multi-stage-builds/0022-multi-stage-builds.md)
