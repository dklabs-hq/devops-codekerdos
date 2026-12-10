# Session Notes — Lab 05-01: Volumes, Postgres and Backups That Restore

| Module | Chapter | Lecture | Lab | Read time |
|---|---|---|---|---|
| 3 · Data, Networking & Compose | 5 · Storage & Networking | L09 | [Lab 05-01](lab-05-01-volumes-postgres-backup.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Containers are disposable, data is not: keep state in a **named volume**, replace the container freely, and prove your backups by **restoring them** — a logical `pg_dump` and a physical volume tar.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Writable layer** | The container's own changes; deleted with `docker rm` | Never keep data there |
| **Named volume** | Docker-managed storage under `/var/lib/docker/volumes/<name>/_data` | Survives container removal; label it |
| **Anonymous volume** | Created by an image's `VOLUME` when you give no name | Survives, but orphaned with a random name |
| **Bind mount** | A host folder mapped into the container | Great for source code; exposes host UIDs and paths |
| **tmpfs** | Memory-only mount | Scratch data and secrets that must never hit disk |
| **Seed script** | `/docker-entrypoint-initdb.d/*.sql` runs only when the data directory is empty | Not on every start |
| **Logical backup** | `pg_dump -Fc` — objects and rows, portable | Online, can restore one table |
| **Physical backup** | A tar of the volume's files | Exact copy; stop the database first (or use the DB's tools) |
| **Restore test** | Restoring into a fresh volume and checking the data | A backup you never restored is a hope |

![Writable layer vs named/anonymous volumes vs bind mounts vs tmpfs, and the two backup flows](images/lab-05-01-storage.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker volume create --label backup=daily ob-postgres-data` | Create a labelled named volume |
| `docker run -d -v ob-postgres-data:/var/lib/postgresql/data postgres:<ver>` | Mount it into Postgres |
| `docker volume ls --filter dangling=true` | Find orphaned volumes |
| `docker volume inspect ob-postgres-data --format '{{.Mountpoint}}'` | Where the data lives on the host |
| `docker exec ob-postgres pg_dump -U catalog -d catalog -Fc > backup.dump` | Logical backup |
| `docker exec -i ob-postgres pg_restore -U catalog -d catalog --clean --if-exists < backup.dump` | Logical restore |
| `docker run --rm -v ob-postgres-data:/data:ro -v $PWD/backups:/b alpine tar czf /b/vol.tgz -C /data .` | Physical backup of a volume |
| `docker run --rm -v ob-postgres-restored:/data -v $PWD/backups:/b:ro alpine tar xzf /b/vol.tgz -C /data` | Physical restore into a new volume |
| `docker run --tmpfs /tmp:size=64m …` | Memory-only scratch space |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes to Avoid

- Running a database without `-v` and losing everything on `docker rm`.
- `docker volume prune` / `docker system prune --volumes` on a server — deletes unused but valuable volumes.
- Expecting the seed script to run again on a volume that already has data.
- Taking a tar of a live database volume and calling it a backup.
- Never testing a restore.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Prefer a managed database (RDS) for production state; containers for stateless services.
- If you do run a DB in a container: named volume on a dedicated EBS disk, label it, back up on a schedule, copy backups off the host (S3).
- Test restores regularly and measure RPO (data you can lose) and RTO (time to restore).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Interview Questions

Answer out loud first, then open the model answer.

<details>
<summary><b>1. Volume vs bind mount — when do you use each?</b></summary>

Named volumes for application data (Docker manages location and permissions, portable). Bind mounts for development source code or host config files you must edit directly.

</details>

<details>
<summary><b>2. You ran `docker rm` on a database container. Is the data gone?</b></summary>

It depends: if it was in a named volume, no. If the image declares `VOLUME` and you gave no name, it is in an orphaned anonymous volume — find it with `docker volume ls --filter dangling=true`. If neither, it was in the writable layer and is gone.

</details>

<details>
<summary><b>3. Logical vs physical backups?</b></summary>

Logical (`pg_dump`) is portable, online and selective but slower to restore large databases. Physical (file copy) is exact and fast but tied to the version and needs the database stopped or proper DB tooling.

</details>

<details>
<summary><b>4. How do you know a backup works?</b></summary>

Restore it into a fresh volume/instance, start the app against it and compare row counts or checksums — automatically and regularly.

</details>

<details>
<summary><b>5. What is tmpfs good for?</b></summary>

Temporary files and secrets that must never be written to disk; it lives in memory and disappears with the container.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Go Deeper

- [Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [PostgreSQL — pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** take the [session quiz](quiz-05-01-volumes-postgres-backup.md) · revise with the [Chapter 05 cheat sheet](cheatsheet-05-storage-networking.md)
