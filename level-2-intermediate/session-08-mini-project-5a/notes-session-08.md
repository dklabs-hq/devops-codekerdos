# Session Notes — Session 8: Mini Project 5A — WordPress the Production Way

| Level | Session | Project | Read time |
|---|---|---|---|
| 2 · Intermediate | 8 of 19 | [0021 — Mini Project 5A](0021-mini-project-wordpress.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

You put Levels 1 and 2 together on a real two-tier app: extend an official image, write the Compose file from
requirements, install and back up WordPress with one-off containers, prove the restore, fix a real outage, and
write the runbook.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Recap of Session 7 quiz; project brief and rubric |
| 0:10–0:30 | Part A: the custom image |
| 0:30–1:20 | Part B: `compose.yaml` from requirements; Part C: install with WP-CLI |
| 1:20–1:45 | Part D: backup and restore test |
| 1:45–2:00 | Part E: the password-rotation incident; [quiz](quiz-session-08.md). Part F (runbook) is take-home |

> 🤖 The **AI Insight** below runs in the recap if time allows; otherwise it's 10 minutes of homework.

> 🤖 The **AI Insight** below runs in the recap if time allows; otherwise it's 10 minutes of homework.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 What the Project Uses, and Where You Learned It

| Requirement | Concept | Lab |
|---|---|---|
| Extend the official image, labels, health check | Dockerfile, `HEALTHCHECK`, OCI labels | 0008, 0010 |
| Pinned versions, required `${BLOG_VERSION:?}` | Tags, interpolation | 0009, 0019 |
| `127.0.0.1:8080` only | Port publishing | 0018 |
| Internal `backend` network | Network isolation | 0018 |
| Passwords as files, `*_FILE` variables | Secrets | 0014, 0020 |
| `db-data`, `wp-html` volumes | Named volumes | 0014 |
| `depends_on: service_healthy` | Start order | 0019 |
| Restart, limits, log rotation, labels | The production `docker run` | 0005, 0006 |
| WP-CLI and backup containers | One-off task containers sharing volumes | 0014 |
| Backup + restore test | Logical dumps, fresh-database restore | 0014 |
| Password set only on first init | Init-time vs runtime configuration | 0014 |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker build -t ob/blog:1.0.0 ./wordpress` | Build the custom image |
| `docker compose config --quiet` | Validate the file |
| `docker compose up -d --build` · `ps` · `logs db` | Run and watch |
| `docker compose run --rm wpcli wp core install …` | One-off WordPress command |
| `docker compose exec -T db sh -c 'exec mysqldump --single-transaction …' > backup.sql` | Consistent database dump |
| `docker run --rm -v ob-blog_wp-html:/data:ro -v $PWD/backups:/backup alpine tar czf …` | Files backup |
| `docker exec -i <test-db> mysql … < backup.sql` | Restore test |
| `ALTER USER 'wordpress'@'%' IDENTIFIED BY '…'` | Rotate a MySQL password in place |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes in This Project

| Mistake | Symptom | Fix |
|---|---|---|
| `$` instead of `$$` in the health check | `db` never healthy, or a Compose warning about a variable | `$$(cat …)` in Compose files |
| `db` on `frontend` too | Database reachable from the web tier's other network | `db` on `backend` only |
| Password in `environment:` | Visible in `docker inspect`: automatic fail | `*_FILE` + `secrets:` |
| `wpcli` without the `wp-html` volume | `This does not seem to be a WordPress installation` | Share `/var/www/html` |
| Changing the password file and expecting MySQL to follow | `Error establishing a database connection` | `ALTER USER` first |
| Deleting the volume to "fix" the password | All posts lost | Never in production |

━━━━━━━━━━━━━━━━━━━━━━━━━━


## 🤖 AI Insight (10 min)

**Goal:** use AI as a helper on a real project, honestly.

**In the mini project** AI is allowed (see the [AI guidelines](../../ai-guidelines.md)), with an **AI usage
note** at the end of `RUNBOOK.md`.

**Good uses:** explaining an error from `docker compose logs`; a first draft of the runbook's structure;
explaining `mysqldump` options.

**Prove it:** every command in the runbook must be one you actually ran. The trainer will pick one at random
and ask you to run it live.

**What to look for:** AI runbooks often say `docker-compose` (the old command), invent `--backup` flags, or
skip the restore test.

**Takeaway:** AI can speed up writing; it can't take responsibility for the system. You can.

> Follow the [AI guidelines](../../ai-guidelines.md): never paste secrets, `.env` files or full `docker inspect` output into an online AI tool.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Walk me through your WordPress stack: images, networks, volumes, secrets, and why each choice.
2. Why extend `wordpress:7.1-php8.4-apache` instead of installing Apache and PHP on Ubuntu yourself?
3. How do you back up WordPress completely, and how do you know the backup works?
4. You rotated the database password and the site went down. What happened, and what's the no-outage order?
5. What would you change to run this stack on a public server?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [WordPress image](https://hub.docker.com/_/wordpress) · [MySQL image](https://hub.docker.com/_/mysql) · [WP-CLI](https://developer.wordpress.org/cli/commands/)
- [Compose file reference](https://docs.docker.com/reference/compose-file/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 9 — **Level 3 · Advanced** begins: multi-stage builds.
