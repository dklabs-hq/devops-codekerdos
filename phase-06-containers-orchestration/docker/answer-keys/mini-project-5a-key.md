# Answer Key — Mini Project 5A: WordPress the Production Way

> 🔒 Trainer and grader use only.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Reference `compose.yaml`

```yaml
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
    deploy: { resources: { limits: { memory: 1G } } }
    logging: *logging
    labels: { app: orbit-bazaar-blog, owner: content-platform, tier: db }

  blog:
    build: ./wordpress
    image: ob/blog:${BLOG_VERSION:?set BLOG_VERSION in .env}
    environment: *wp-db-env
    secrets: [db_password]
    volumes:
      - wp-html:/var/www/html
    ports: ["127.0.0.1:8080:80"]
    networks: [frontend, backend]
    depends_on:
      db: { condition: service_healthy }
    restart: unless-stopped
    deploy: { resources: { limits: { memory: 512M } } }
    logging: *logging
    labels: { app: orbit-bazaar-blog, owner: content-platform, tier: web }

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
  backend: { internal: true }

volumes:
  db-data: {}
  wp-html: {}

secrets:
  db_root_password: { file: ./secrets/db_root_password.txt }
  db_password:      { file: ./secrets/db_password.txt }
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Grading Notes

| Area | Full marks | Common deductions |
|---|---|---|
| `verify.sh` (70) | Scale the core score to 70 | — |
| `RUNBOOK.md` (20) | All seven sections; commands copied from the real project; backups copied off-host; restore **test** included; upgrade says "back up → bump pinned tag → `up -d` → verify → keep old image for rollback"; rotation order DB → secret → restart app | −5 no restore test · −5 upgrade = "pull latest" · −3 commands that don't match their project · −5 passwords pasted into the runbook |
| `incident.md` (10) | Symptom: `Error establishing a database connection`, `blog` unhealthy. Cause: `MYSQL_PASSWORD_FILE` only applies on first init; the volume kept the old password. Fix: `ALTER USER` inside MySQL, restart `blog`; prevention: rotate in DB first | −5 "deleted the volume" (data loss) · −3 cause = "wrong password" without the init-only reason |
| **Automatic fail of Part B** | — | Any password in `environment:` or in `compose.yaml` |

## Model `incident.md`

```text
Symptom: After writing a new secrets/db_password.txt and recreating the stack, the blog shows "Error
         establishing a database connection"; ob-blog-blog-1 is unhealthy (wp-login.php returns 500); db is healthy.
Cause:   MYSQL_PASSWORD_FILE is read only when MySQL initialises an EMPTY data directory. db-data already held
         the wordpress user with the OLD password, so MySQL ignored the new file while WordPress sent the new one.
Fix:     ALTER USER 'wordpress'@'%' IDENTIFIED BY '<new>' inside MySQL (via root password file), restarted blog,
         blog healthy again, posts intact. Next time: change the password in the DB first, then the secret,
         then restart the app — no outage. Deleted /tmp/ob-old-db-password.txt.
```

## Quick Oral Questions (optional, 2 minutes per learner)

1. Why does `db` sit only on `backend`, and what does `internal: true` add?
2. Why do the secret files have mode `644` inside a `700` folder here?
3. What would `docker compose down -v` have done to this project?
4. How would you move to WordPress 7.2 safely?
