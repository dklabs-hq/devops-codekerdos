# Session Notes — Session 5: Storage — Bind Mounts, Volumes and tmpfs

| Level | Session | Labs | Read time |
|---|---|---|---|
| 2 · Intermediate | 5 of 19 | [0013](0013-bind-mounts.md) · [0014](0014-volumes-database-backup.md) · [0015](0015-tmpfs-read-only.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Containers are disposable, so data lives in mounts: **bind mounts** for host files and development,
**named volumes** for app data (with backups you've actually restored), and **tmpfs** for temporary,
memory-only files in read-only containers.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Recap of Session 4 quiz; "I ran `docker rm` and every order is gone" |
| 0:10–0:35 | Lab [0013](0013-bind-mounts.md): bind mounts, read-only, ownership, a silent typo |
| 0:35–1:20 | Lab [0014](0014-volumes-database-backup.md): orphaned volumes, Postgres with a named volume, backup and restore |
| 1:20–1:45 | Lab [0015](0015-tmpfs-read-only.md): tmpfs, read-only containers, "no space left" |
| 1:45–2:00 | Recap and [quiz](quiz-session-05.md) |

> 🤖 The **AI Insight** below runs in the recap if time allows; otherwise it's 10 minutes of homework.

> 🤖 The **AI Insight** below runs in the recap if time allows; otherwise it's 10 minutes of homework.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Bind mount** | A host folder you choose, shown inside the container | Dev and host config; add `readonly` |
| **`-v` vs `--mount`** | Short vs explicit syntax | `-v` silently creates missing folders; `--mount` fails |
| **Numeric ownership** | Files keep user **IDs** across the mount | Root containers create root-owned files; use `--user` |
| **Named volume** | Docker-managed storage with a name you choose | Survives container replacement: how databases are upgraded |
| **Anonymous volume** | Created automatically for an image's `VOLUME` | Becomes a **dangling** orphan after `docker rm` |
| **Backup** | A copy you can restore elsewhere | A volume is not a backup; restore-test into a fresh DB |
| **`*_FILE` variables** | Read a password from a mounted file | `docker inspect` shows only the path |
| **Init scripts** | Run only when the data folder is empty | Later schema changes need migrations |
| **tmpfs** | Memory-only folder | Sized; gone on stop; counts against the memory limit |
| **`--read-only`** | Container files can't change | Pair with small tmpfs folders where the app writes |

![Three kinds of mounts](images/0013-mount-types.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `--mount type=bind,src=$HOME/x,dst=/y,readonly` | Read-only bind mount |
| `--user "$(id -u):$(id -g)"` | Run as your user so created files are yours |
| `docker volume create --label app=… ob-pgdata` | Named, labelled volume |
| `--mount type=volume,src=ob-pgdata,dst=/var/lib/postgresql/data` | Use it |
| `docker volume ls --filter dangling=true` | Volumes no container uses (orphans) |
| `docker rm -v <c>` | Remove a container **and** its anonymous volumes |
| `docker exec <db> pg_dump -U u -d db -Fc > file.dump` | Logical backup |
| `docker exec -i <db> pg_restore -U u -d db --clean --if-exists < file.dump` | Restore |
| `docker run --rm -v vol:/data:ro -v $PWD:/backup alpine tar czf /backup/v.tgz -C /data .` | Physical volume backup (DB stopped) |
| `--mount type=tmpfs,dst=/cache,tmpfs-size=32m` / `--tmpfs /cache:size=32m` | Sized tmpfs |
| `docker exec <c> df -h /cache` | How full a mount is |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Typo in a `-v` host path | An empty root-owned folder is mounted; app sees nothing | `--mount` fails loudly |
| Bind mounts from `/mnt/c` in WSL | Very slow, odd permissions | Keep files in `~` |
| Database without a named volume | Data lost or orphaned on `docker rm` | Named volume, always |
| Calling a volume a backup | `DROP TABLE` or a dead disk takes both | `pg_dump`, off-host copy, restore test |
| `docker volume prune` on a server | Deletes orphaned data you may still need | Review the list first |
| `-e POSTGRES_PASSWORD=…` | Visible in `docker inspect` | `POSTGRES_PASSWORD_FILE` |
| Copying a running database's files | Possibly corrupt backup | Stop it first, or use `pg_dump` |
| tmpfs without a size | Can eat the host's memory | Always `size=` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Data: named, labelled volumes (or managed storage like Amazon EBS/RDS). Code: images. Config: small
  read-only bind mounts or Compose configs.
- Backups are scheduled, encrypted, stored off-host and **restore-tested**.
- Containers run read-only with sized tmpfs folders; secrets live in memory-backed files.

━━━━━━━━━━━━━━━━━━━━━━━━━━


## 🤖 AI Insight (10 min)

**Goal:** see why an AI-written backup script is worth nothing until it's restored.

**Try it:** ask: *"Write a bash script that backs up a PostgreSQL database running in a Docker container
named ob-postgres."* Save it as `~/codekerdos/labs/0014/ai-backup.sh` (replace any password it hard-codes with
`<redacted>` first).

**Prove it:**

```bash
bash -n ~/codekerdos/labs/0014/ai-backup.sh && echo "syntax OK"
```

Then run it, and **restore its output** into a fresh container exactly as in lab 0014 Step 6c.

**What to look for:** a hard-coded password (`-e PGPASSWORD=postgres`), copying `/var/lib/postgresql/data`
from a **running** database, backups written inside the container (lost with it), no restore test at all.

**Takeaway:** "the script ran" isn't a backup. A restore test is.

> Follow the [AI guidelines](../../ai-guidelines.md): never paste secrets, `.env` files or full `docker inspect` output into an online AI tool.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Compare bind mounts, volumes and tmpfs. When do you use each?
2. A colleague ran `docker rm` on the database container and says the data is gone. What do you check?
3. How do you upgrade a database container without losing data?
4. Why isn't a volume a backup? Describe a backup process you'd trust.
5. Why did a new init script not run after recreating the Postgres container?
6. "No space left on device" inside a container, but the host disk is half empty. Where do you look?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Storage overview](https://docs.docker.com/engine/storage/) · [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/) · [Volumes](https://docs.docker.com/engine/storage/volumes/) · [tmpfs](https://docs.docker.com/engine/storage/tmpfs/)
- [Postgres official image](https://hub.docker.com/_/postgres)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 6 — Networking: bridge networks and DNS, host and none, and a multi-tier
network where the database is unreachable from outside.
