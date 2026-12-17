# 0014 — Volumes and a Database Backup You Actually Restore

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 2 · Intermediate | 5 · Storage | ⭐ Core 40 min · 🚀 Stretch 10 min | 🟢 Free | Docker Engine 29, `postgres:17-alpine`, `alpine:3.24` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: "I ran `docker rm` and every order is gone"

A database in a container writes its files **somewhere**. If that somewhere is the container's writable
layer, or a volume nobody tracks, one `docker rm` (or a routine upgrade) loses everything. A **named
volume** is storage that Docker manages **separately** from any container: you can delete and recreate
the database container as often as you like, and the data stays.

But a volume is **not a backup**. A bad `DELETE`, a disk failure or ransomware hits the volume too. A
backup is only real once you've **restored** it.

| | Named volume | Backup |
|---|---|---|
| Survives `docker rm` and upgrades | ✅ | ✅ |
| Survives `DROP TABLE`, a bug, a dead disk | ❌ | ✅ |
| Where | `/var/lib/docker/volumes/<name>` on the same host | Somewhere else (another disk, S3, …) |

![The postgres container writes to the named volume ob-pgdata; pg_dump writes a logical backup to the host; a restore test loads it into a brand-new container and volume; anonymous volumes become dangling orphans when their container is removed](images/0014-volumes-backup.svg)

### Your scenario

> 🎫 **Ticket OB-503 · from the data team:** "The orders database runs in Docker. Make sure its data
> survives container replacement, take a backup, and **prove** the backup restores, before we trust it
> with real orders. Also: last month someone lost data with `docker rm`. Find out how that happens."

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain anonymous vs named volumes, and recover data from an orphaned volume
- Run PostgreSQL with a named volume and a password **file**, not a password in `-e`
- Replace the database container without losing data
- Take a logical backup with `pg_dump` and restore it twice: in place, and into a fresh database
- Explain why init scripts run only on an empty volume

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

| Need | Check |
|---|---|
| [0013](0013-bind-mounts.md) done (recommended) | You know `--mount` |
| Free disk | About 500 MB |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core:** everyone finishes these in class. 🚀 **Stretch:** for fast finishers, or as homework.

### ⭐ Step 0 — Start Here: Secret, Seed Script, Clean Slate

```bash
mkdir -p ~/codekerdos/labs/0014/{secrets,initdb,backups} && cd ~/codekerdos/labs/0014
export PG=postgres:17-alpine
docker rm -f ob-pg-demo ob-postgres ob-postgres-restored 2>/dev/null
docker volume rm ob-pgdata ob-pgdata-restored 2>/dev/null; true
docker pull -q "$PG"; docker pull -q alpine:3.24

tr -dc 'A-Za-z0-9' </dev/urandom | head -c 24 > secrets/pg_password.txt
chmod 600 secrets/pg_password.txt

cat > initdb/10-orders.sql <<'EOF'
CREATE TABLE orders (id int PRIMARY KEY, sku text NOT NULL, qty int NOT NULL);
INSERT INTO orders VALUES (1001, 'MOON-LAMP', 1), (1002, 'ROCKET-MUG', 2), (1003, 'ASTRO-SOCKS', 3);
EOF
ls -l secrets initdb
```

**🔍 What it does:** a random database password in a file only you can read (`600`), and a seed script
that creates the `orders` table. The official Postgres image runs every `*.sql` file in
`/docker-entrypoint-initdb.d/` **the first time** it starts with an empty data folder.

---

### ⭐ Step 1 — Reproduce the Accident

```bash
docker run -d --name ob-pg-demo -e POSTGRES_PASSWORD=demo "$PG"
sleep 6
docker exec ob-pg-demo psql -U postgres -c "CREATE TABLE refunds (id int); INSERT INTO refunds VALUES (77);"
docker image inspect "$PG" --format 'The image declares VOLUME: {{json .Config.Volumes}}'
docker inspect ob-pg-demo --format '{{range .Mounts}}{{.Type}} {{.Name}} → {{.Destination}}{{end}}'

docker rm -f ob-pg-demo
docker run -d --name ob-pg-demo -e POSTGRES_PASSWORD=demo "$PG"
sleep 6
docker exec ob-pg-demo psql -U postgres -c "SELECT * FROM refunds;"
```

**🔍 What happened:** the Postgres image declares a `VOLUME`, so Docker created an **anonymous volume**
(a long random name) for the data. `docker rm` removed the container but **not** that volume. The new
container got a **new** anonymous volume: empty database, `relation "refunds" does not exist`.

✅ **Checkpoint:** `{"/var/lib/postgresql/data":{}}`, a `volume <64-hex-name> → /var/lib/postgresql/data`
line, and finally `ERROR: relation "refunds" does not exist`.

---

### ⭐ Step 2 — Find the Orphan and Recover the Data

```bash
docker volume ls --filter dangling=true
ORPHAN=$(docker volume ls -q --filter dangling=true | head -1); echo "$ORPHAN"
docker rm -f ob-pg-demo
docker run -d --name ob-pg-demo -e POSTGRES_PASSWORD=demo -v "$ORPHAN":/var/lib/postgresql/data "$PG"
sleep 6
docker exec ob-pg-demo psql -U postgres -c "SELECT * FROM refunds;"
docker rm -f -v ob-pg-demo
```

**🔍 What happened:** **dangling** volumes are volumes no container uses: exactly where lost data hides.
Mounting the orphan into a new container brought the data back. `docker rm -v` finally removes the
container **with** its anonymous volume.

> ⚠️ If you have several dangling volumes, `head -1` may pick the wrong one. Check with
> `docker volume inspect <name> --format '{{.CreatedAt}}'` and choose the one created in Step 1.
> And never run `docker volume prune` on a server before checking what it would delete.

✅ **Checkpoint:** the `refunds` row `77` is back.

---

### ⭐ Step 3 — A Named Volume, a Password File, a Seeded Database

```bash
docker volume create --label app=orbit-bazaar --label owner=data --label backup=daily ob-pgdata

docker run -d --name ob-postgres --restart unless-stopped \
  --mount type=volume,src=ob-pgdata,dst=/var/lib/postgresql/data \
  --mount type=bind,src="$HOME/codekerdos/labs/0014/secrets/pg_password.txt",dst=/run/secrets/pg_password,readonly \
  --mount type=bind,src="$HOME/codekerdos/labs/0014/initdb",dst=/docker-entrypoint-initdb.d,readonly \
  -e POSTGRES_USER=orders -e POSTGRES_DB=orders \
  -e POSTGRES_PASSWORD_FILE=/run/secrets/pg_password \
  --health-cmd "pg_isready -U orders -d orders" --health-interval 5s --health-retries 5 \
  --memory 512m --memory-swap 512m \
  --label app=orbit-bazaar --label owner=data \
  "$PG"
sleep 10
docker ps --filter name=ob-postgres --format '{{.Names}}: {{.Status}}'
docker exec ob-postgres psql -U orders -d orders -c "SELECT * FROM orders ORDER BY id;"
docker inspect ob-postgres --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -i password
```

**🔍 What it does**

| Part | Why |
|---|---|
| `type=volume,src=ob-pgdata` | A **named** volume you can find, label, back up and reattach |
| Password **file** + `POSTGRES_PASSWORD_FILE` | `docker inspect` shows only the file **path**, not the password |
| `initdb` mount | Seeds the table on first start |
| `pg_isready` health check | `healthy` = Postgres accepts connections, not just "the process exists" |

✅ **Checkpoint:** `(healthy)`, three orders, and only `POSTGRES_PASSWORD_FILE=/run/secrets/pg_password`
(no actual password) in the environment.

---

### ⭐ Step 4 — Replace the Container, Keep the Data

```bash
docker exec ob-postgres psql -U orders -d orders -c "INSERT INTO orders VALUES (1004, 'COMET-CAP', 1);"
docker rm -f ob-postgres
docker volume ls --filter name=ob-pgdata
```

Now start it again with **exactly** the Step 3 command (press ↑ in your terminal until you find it), then:

```bash
sleep 10
docker exec ob-postgres psql -U orders -d orders -c "SELECT count(*) FROM orders;"
docker logs ob-postgres 2>&1 | grep -i 'skipping initialization'
```

**🔍 What happened:** the container was deleted, the volume wasn't. The new container found existing
data and **skipped initialization** (the seed script didn't run again). This is exactly how you
**upgrade** a database container: new container, same volume.

✅ **Checkpoint:** `count = 4`, and a `Skipping initialization` log line.

---

### ⭐ Step 5 — Take a Logical Backup

```bash
STAMP=$(date +%Y%m%d-%H%M)
docker exec ob-postgres pg_dump -U orders -d orders -Fc > ~/codekerdos/labs/0014/backups/orders-$STAMP.dump
chmod 600 ~/codekerdos/labs/0014/backups/*.dump
ls -l ~/codekerdos/labs/0014/backups
docker run --rm -v ~/codekerdos/labs/0014/backups:/b:ro "$PG" pg_restore --list /b/orders-$STAMP.dump | grep -E 'TABLE|DATA'
echo "$STAMP" > ~/codekerdos/labs/0014/backups/LATEST
```

**🔍 What it does:** `pg_dump -Fc` writes a **logical** backup (tables and rows, in Postgres's compact
custom format) through the database itself, so it's consistent even while the database runs.
`pg_restore --list` reads the table of contents: a quick check that the file isn't empty or broken.

✅ **Checkpoint:** a `.dump` file of a few kB, and `TABLE public orders` / `TABLE DATA public orders` lines.

---

### ⭐ Step 6 — Disaster, Then Two Restores

**6a — Someone drops the table:**

```bash
docker exec ob-postgres psql -U orders -d orders -c "DROP TABLE orders;"
docker exec ob-postgres psql -U orders -d orders -c "SELECT count(*) FROM orders;"
```

The volume is fine, and useless: the data is gone **inside** it.

**6b — Restore in place:**

```bash
STAMP=$(cat ~/codekerdos/labs/0014/backups/LATEST)
docker exec -i ob-postgres pg_restore -U orders -d orders --clean --if-exists < ~/codekerdos/labs/0014/backups/orders-$STAMP.dump
docker exec ob-postgres psql -U orders -d orders -c "SELECT count(*) FROM orders;"
```

**6c — The real test: restore into a brand-new database:**

```bash
docker volume create --label purpose=restore-test ob-pgdata-restored
docker run -d --name ob-postgres-restored \
  --mount type=volume,src=ob-pgdata-restored,dst=/var/lib/postgresql/data \
  -e POSTGRES_USER=orders -e POSTGRES_DB=orders -e POSTGRES_PASSWORD=restore-test-only \
  "$PG"
sleep 8
docker exec -i ob-postgres-restored pg_restore -U orders -d orders < ~/codekerdos/labs/0014/backups/orders-$STAMP.dump
docker exec ob-postgres-restored psql -U orders -d orders -c "SELECT * FROM orders ORDER BY id;"
```

**🔍 Why two restores:** 6b fixes today's problem. 6c proves the backup works **without** the original
database, which is what you need when the server itself is gone. A backup you've never restored is a
hope, not a backup.

✅ **Checkpoint:** after 6a `relation "orders" does not exist`; after 6b `count = 4`; after 6c four rows
in the **restored** database.

Ticket OB-503 is done. Keep `ob-postgres` and `ob-postgres-restored` running for `verify.sh`.

---

### 🚀 Step 7 — A Physical Backup of the Volume  ·  *stretch*

```bash
docker stop ob-postgres
docker run --rm -v ob-pgdata:/data:ro -v ~/codekerdos/labs/0014/backups:/backup alpine:3.24 \
  tar czf /backup/ob-pgdata-volume.tar.gz -C /data .
docker start ob-postgres
ls -lh ~/codekerdos/labs/0014/backups/ob-pgdata-volume.tar.gz
```

**🔍 What it means:** a throwaway Alpine container mounts the volume **read-only** and archives its files.
The database is **stopped** first: copying the files of a running database can produce a broken copy.
Physical backups are fast to restore but tied to the same Postgres major version; logical dumps are
portable. Production teams usually keep both.

---

## 🧪 Fix-it: "The New Seed Script Didn't Run"  ·  ~7 min

> 🎫 **Incident OB-504:** "We added `20-promotions.sql` to the init folder and recreated the
> container. The `promotions` table doesn't exist. Is Postgres broken?"

```bash
cat > ~/codekerdos/labs/0014/initdb/20-promotions.sql <<'EOF'
CREATE TABLE promotions (code text PRIMARY KEY, percent int NOT NULL);
INSERT INTO promotions VALUES ('FLASH40', 40), ('WELCOME10', 10);
EOF
docker rm -f ob-postgres
```

Start it again with the Step 3 command, then:

```bash
sleep 10
docker exec ob-postgres psql -U orders -d orders -c "SELECT * FROM promotions;"
docker logs ob-postgres 2>&1 | grep -i 'initialization'
```

1. Why didn't `20-promotions.sql` run?
2. What would be the **wrong** fix in production? (Hint: it involves the volume.)
3. Apply the **right** fix without losing any orders, and prove both tables are there.

<details>
<summary>✅ <b>Click to view</b> — answers to questions 1–3, with the commands</summary>

1. The `SELECT` fails with `ERROR:  relation "promotions" does not exist`, and the log says
   `PostgreSQL Database directory appears to contain a database; Skipping initialization`. Init scripts run
   **only** when the data folder is empty: the very first start. The `ob-pgdata` volume already holds a
   database.
2. Deleting the volume (`docker volume rm ob-pgdata`) to make Postgres "initialize again": it would wipe
   every order.
3. Run the script yourself against the running database, and prove both tables:
   ```bash
   docker exec -i ob-postgres psql -U orders -d orders < ~/codekerdos/labs/0014/initdb/20-promotions.sql
   docker exec ob-postgres psql -U orders -d orders -c "SELECT * FROM promotions;"
   docker exec ob-postgres psql -U orders -d orders -c "SELECT count(*) FROM orders;"
   ```
   `promotions` shows `FLASH40 | 40` and `WELCOME10 | 10`; `orders` still has all its rows. (Real teams use a
   migration tool such as Flyway, Liquibase or Alembic for schema changes after day one.)

</details>

```bash
cat > ~/codekerdos/labs/0014/incident.md <<'EOF'
Symptom: <what you saw: the exact error or status>
Cause:   <why it happened, with your evidence>
Fix:     <what you did, and how you proved it works>
EOF
code ~/codekerdos/labs/0014/incident.md
```

<details>
<summary>✅ <b>Click to view</b> — answer: the completed <code>incident.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0014/incident.md <<'EOF'
Symptom: after recreating ob-postgres, SELECT * FROM promotions failed with relation "promotions" does not exist; the log said Skipping initialization
Cause:   the postgres image runs /docker-entrypoint-initdb.d scripts only when the data folder is empty; the ob-pgdata volume already held the database, so 20-promotions.sql never ran (deleting the volume would lose every order)
Fix:     ran the script against the running database: docker exec -i ob-postgres psql -U orders -d orders < initdb/20-promotions.sql; SELECT * FROM promotions shows FLASH40 and WELCOME10 and the orders count is unchanged
EOF
grep -cE '^(Symptom|Cause|Fix):[[:space:]]*[^<[:space:]]' ~/codekerdos/labs/0014/incident.md
```

The last command must print `3`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Every database container uses a **named, labelled** volume (or managed storage), never an anonymous one.
- Passwords come from **files** (`*_FILE` variables, Docker/Compose secrets), never `-e PASSWORD=…`.
- Backups run on a schedule, are copied **off the host** (S3 or another server), are encrypted, and are
  **restore-tested** regularly into a fresh database. Many teams use managed databases (Amazon RDS) and
  keep containers for apps.
- Schema changes after the first start go through a **migration tool**, not init scripts.
- `docker volume prune` and `docker system prune --volumes` are never run on a database host without a
  reviewed list.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
mkdir -p ~/codekerdos/labs/0014
cat > ~/codekerdos/labs/0014/verify.sh.tmp <<'VERIFY_SH'
#!/usr/bin/env bash
# Lab 0014 — checks your work. Prints ✅/❌ per check and a score,
# and saves ~/codekerdos/labs/0014/verify-result.txt for submission.
set -u
LAB=0014; DIR="$HOME/codekerdos/labs/$LAB"; mkdir -p "$DIR"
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
q() { docker exec "$1" psql -U orders -d orders -tAc "$2" 2>/dev/null; }
c_volume()   { docker volume inspect ob-pgdata --format '{{index .Labels "app"}}' | grep -q orbit-bazaar; }
c_mounted()  { ci ob-postgres '{{range .Mounts}}{{.Name}}:{{.Destination}} {{end}}' | grep -q 'ob-pgdata:/var/lib/postgresql/data'; }
c_healthy()  { [ "$(ci ob-postgres '{{if .State.Health}}{{.State.Health.Status}}{{end}}')" = healthy ]; }
c_pwfile()   { ci ob-postgres '{{range .Config.Env}}{{println .}}{{end}}' | grep -q '^POSTGRES_PASSWORD_FILE=' \
               && ! ci ob-postgres '{{range .Config.Env}}{{println .}}{{end}}' | grep -q '^POSTGRES_PASSWORD='; }
c_secperm()  { [ "$(stat -c %a "$DIR/secrets/pg_password.txt")" = 600 ]; }
c_orders()   { [ "$(q ob-postgres 'SELECT count(*) FROM orders')" -ge 4 ]; }
c_dump()     { ls "$DIR"/backups/orders-*.dump >/dev/null && [ "$(stat -c %s "$(ls -t "$DIR"/backups/orders-*.dump | head -1)")" -gt 500 ]; }
c_restored() { [ "$(q ob-postgres-restored 'SELECT count(*) FROM orders')" -ge 4 ] \
               && ci ob-postgres-restored '{{range .Mounts}}{{.Name}} {{end}}' | grep -q 'ob-pgdata-restored'; }
c_promo()    { [ "$(q ob-postgres 'SELECT count(*) FROM promotions')" -ge 2 ]; }
c_noorphan() { ! docker inspect ob-pg-demo; }
c_physical() { tar tzf "$DIR/backups/ob-pgdata-volume.tar.gz" | grep -q 'PG_VERSION'; }
NAME="$(git config --global user.name 2>/dev/null || true)"; NAME="${NAME:-$(id -un)}"
line "Lab $LAB · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $NAME · host: $(hostname)"
ENGINE="$(docker info --format '{{.ID}}' 2>/dev/null | head -1)"
line "Engine ID: ${ENGINE:-unknown}"
line "──────────────────────────────────────────────────────────────────"
docker info >/dev/null 2>&1 || { line "❌ Docker isn't reachable — sudo systemctl start docker"; exit 1; }
check 5  core    "Named volume ob-pgdata with labels"             "Step 3: docker volume create --label …" c_volume
check 10 core    "ob-postgres uses ob-pgdata"                     "Step 3: --mount type=volume,src=ob-pgdata,…" c_mounted
check 10 core    "ob-postgres is healthy"                         "Step 3: --health-cmd pg_isready …" c_healthy
check 10 core    "Password comes from a file, not -e"             "Step 3: POSTGRES_PASSWORD_FILE" c_pwfile
check 5  core    "Password file is private (600)"                 "Step 0: chmod 600" c_secperm
check 10 core    "At least 4 orders after replacing the container" "Steps 4 and 6b" c_orders
check 10 core    "A pg_dump backup exists"                        "Step 5" c_dump
check 15 core    "Backup restored into a fresh database"          "Step 6c" c_restored
check 10 core    "Fix-it: promotions table added without data loss" "Fix-it: psql < 20-promotions.sql" c_promo
check 5  core    "Demo container removed with its volume"         "Step 2: docker rm -f -v ob-pg-demo" c_noorphan
check 10 core    "incident.md has Symptom, Cause and Fix"         "Fix-it: fill in all three lines" c_incident
check 10 stretch "Physical volume backup archived"                "Step 7" c_physical
line "──────────────────────────────────────────────────────────────────"
line "Core: $SCORE/$MAX   ·   Stretch: $SSCORE/$SMAX"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$DIR/verify-result.txt"; echo "Saved to $DIR/verify-result.txt"
VERIFY_SH
mv ~/codekerdos/labs/0014/verify.sh.tmp ~/codekerdos/labs/0014/verify.sh && chmod +x ~/codekerdos/labs/0014/verify.sh
echo "✔ verify.sh created. Run it with: ~/codekerdos/labs/0014/verify.sh"
```

</details>

```bash
~/codekerdos/labs/0014/verify.sh
```

| Check | Points |
|---|---|
| Named volume, mounted, healthy, password file | 40 |
| Data survives replacement · backup · restore into a fresh database | 35 |
| Fix-it without data loss · clean-up · `incident.md` | 25 |
| **Pass mark** | **70 of the 100 core points** (the stretch check is extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `psql: error: connection … failed: … the database system is starting up` | Postgres needs a few seconds | Wait for `(healthy)`, then retry |
| `FATAL: role "orders" does not exist` | The volume was created earlier with other settings; `POSTGRES_USER` only applies on first start | Use the user the volume was created with, or start over with a new volume (lab only!) |
| `pg_restore: error: input file appears to be a text format dump` | The dump was made without `-Fc` | Use `psql < file.sql` for text dumps |
| `docker volume rm` says `volume is in use` | A container (even a stopped one) uses it | `docker ps -a --filter volume=<name>` |
| `could not open file "…/pg_password": Permission denied` | The password file isn't readable inside | Check the `--mount` path; the official image reads it as root before switching user |
| Restore test container exits | Wrong `POSTGRES_*` variables or a typo | `docker logs ob-postgres-restored` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

**After** `verify.sh`:

```bash
docker rm -f ob-postgres ob-postgres-restored 2>/dev/null
docker volume rm ob-pgdata-restored 2>/dev/null; true
```

Keep `ob-pgdata` and your backups if you want to practise more; remove them with
`docker volume rm ob-pgdata` when you're done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Images that declare `VOLUME` get an **anonymous** volume; `docker rm` leaves it behind as a dangling
  orphan. Use **named** volumes.
- A volume survives container replacement. That's how databases are upgraded.
- A volume is **not** a backup. `pg_dump` + a **restore test into a fresh database** is.
- Passwords via `*_FILE` variables and mounted files, never `-e`.
- Init scripts run only on an empty data folder; later changes need migrations.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Volumes](https://docs.docker.com/engine/storage/volumes/) · [Back up, restore, or migrate data volumes](https://docs.docker.com/engine/storage/volumes/#back-up-restore-or-migrate-data-volumes)
- [Postgres official image](https://hub.docker.com/_/postgres) (initialization scripts, `*_FILE` variables)
- [`pg_dump`](https://www.postgresql.org/docs/17/app-pgdump.html) · [`pg_restore`](https://www.postgresql.org/docs/17/app-pgrestore.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** [0015 — tmpfs and Read-Only Containers](0015-tmpfs-read-only.md)
