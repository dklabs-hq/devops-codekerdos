# 0022 — Multi-Stage Builds: Slimming the Java Orders API

| Level | Session | Duration | Cost | Tools |
|---|---|---|---|---|
| 3 · Advanced | 9 · Multi-Stage Builds | 120 min (15 demo · 75 lab · 20 break-it · 10 recap) | 🟢 Free · runs on your laptop | WSL2, Docker Engine (BuildKit), `maven:3.9-eclipse-temurin-21`, `eclipse-temurin:21-jre-alpine` |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🌍 Overview

### The problem: an 800 MB image that ships the whole workshop

The orders team builds their Spring Boot service inside the official Maven image and ships **that**
image to production. It contains the JDK, Maven, the full source code and 150 MB of downloaded
libraries — none of which a running service needs. Every release pushes hundreds of megabytes, every
build re-downloads half the internet, and every extra tool in the image is one more thing a scanner
flags and an attacker can use.

| Moving house | Multi-stage build | What it means |
|---|---|---|
| The carpenter's workshop with saws, glue and offcuts | **Build stage** (`FROM maven… AS build`) | Has every tool needed to *make* the app |
| The finished cupboard | The **artifact** (`orders-api.jar`) | The only thing the app needs at runtime |
| The moving truck carries only the cupboard | **Runtime stage** + `COPY --from=build` | The final image gets the artifact, not the workshop |
| Keeping the box of screws in the van between jobs | **Cache mount** (`--mount=type=cache`) | Downloads survive between builds without entering the image |
| Packing the cupboard in labelled boxes: hinges, doors, shelves | **Layered jar** | Libraries that rarely change in one layer, your code in another |

![Multi-stage build: the build stage with Maven, JDK, source and a cache mount for downloaded libraries produces a jar, which is extracted into layers; only those layers are copied into a small JRE runtime stage; a code change only changes the application layer](images/lab-03-01-multi-stage.svg)

> **🤔 Quick check — does a multi-stage build make the build faster?**
>
> Not by itself — it makes the **image** smaller. Speed comes from the **cache**: dependency layers
> ordered before code (Lab 0010) and cache mounts for package managers. This lab does both.

### Naming

| Resource | Name |
|---|---|
| Lab folder | `~/codekerdos/labs/0022` |
| Source code | `~/codekerdos/labs/0022/orbit-bazaar/orders-api` |
| Images | `orbitbazaar/orders-api:naive`, `:stage2`, `:1.0.0`, `:1.0.1`; pushed as `localhost:5000/ob/orders-api` |
| Container | `ob-orders-api` on port **8080** |

### Your Scenario

The orders team at ***Orbit Bazaar*** (a fictional company) owns the Java 21 / Spring Boot service that
takes customer orders. Deploys are slow and the security team's scanner complains about tools in the
image. You will rebuild their image properly.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 Learning Objectives

- Explain why build tools do not belong in runtime images
- Write a multi-stage Dockerfile with named stages and `COPY --from`
- Speed up Java builds with a dependency layer and a BuildKit **cache mount** for `~/.m2`
- Split a Spring Boot jar into layers so a release pushes only what changed
- Compare runtime bases (JRE on Ubuntu, Alpine, distroless) by size and trade-offs
- Run a JVM in a container with memory limits it respects

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧰 Prerequisites

- Docker Engine from [Lab 0006](../../level-1-beginner/session-02-lifecycle-production-run/0006-production-docker-run.md), working without `sudo`
- 4 GB free disk and a good connection — the first Maven build downloads about 150 MB
- **No earlier lab is needed.** The **Start here** block creates this lab's starting point: the local registry `ob-registry` on `localhost:5000`. Run it even if you did the previous lab — it only writes inside `~/codekerdos/labs/0022`.

<details>
<summary>🏁 <b>Click to view</b> — <b>Start here</b>: create <code>start-lab.sh</code> and run it (always run it, even if you did the previous lab)</summary>

```bash
mkdir -p ~/codekerdos/labs/0022
cat > ~/codekerdos/labs/0022/start-lab.sh <<'START_SH'
#!/usr/bin/env bash
# 0022 — Start here. Creates everything this lab starts from. Safe to run again.
set -euo pipefail
WORK="${WORK:-$HOME/codekerdos/labs/0022}"; APP="$WORK/orbit-bazaar"
mkdir -p "$WORK" && cd "$WORK"
ok() { printf '  ✔ %s\n' "$*"; }
# Local registry from Lab 0009 (started here if it is not running)
if ! curl -s http://localhost:5000/v2/ >/dev/null 2>&1; then
  docker start ob-registry >/dev/null 2>&1 || docker run -d --name ob-registry --restart unless-stopped -p 127.0.0.1:5000:5000 \
    -v ob-registry-data:/var/lib/registry --label app=orbit-bazaar registry:3 >/dev/null
  sleep 2
fi
curl -s http://localhost:5000/v2/ >/dev/null && ok "registry on localhost:5000"
echo "READY — the starting point for Lab 0022 is in $WORK"
START_SH
chmod +x ~/codekerdos/labs/0022/start-lab.sh && ~/codekerdos/labs/0022/start-lab.sh
```

</details>

✅ **Checkpoint:** the block ends with `READY — the starting point for Lab 0022 is in …`. Run it again at any time to get back to a clean start.


━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏗️ Lab Architecture

```text
~/codekerdos/labs/0022/orbit-bazaar/orders-api/            Spring Boot 3.4 · Java 21 · POST/GET /orders · /actuator/health
├── pom.xml · src/main/java/…  · src/main/resources/application.properties
├── Dockerfile.naive        Part A  single stage: Maven image ships to prod          (~800 MB)
├── Dockerfile.stage2       Part B  two stages: build → JRE                           (~220 MB)
└── Dockerfile              Part C/D two stages + dependency layer + cache mount + layered jar

orbitbazaar/orders-api:1.0.0 ──push──► localhost:5000/ob/orders-api:1.0.0
orbitbazaar/orders-api:1.0.1 ──push──► only the small "application" layer is new
docker run ► ob-orders-api :8080 · 384 MiB · JVM uses 75% of the limit · read-only + /tmp · healthy
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Lab Steps

> ⭐ **Core** — everyone finishes these in class (about 60 minutes of hands-on) · 🚀 **Stretch** — for fast finishers, or as homework. `verify.sh` passes on the **core** checks alone; stretch checks are shown separately.

### ⭐ Step 0 — Set Lab Variables and Create the Source Code

```bash
export WORK=~/codekerdos/labs/0022
export APP=~/codekerdos/labs/0022/orbit-bazaar
export SRC="$APP/orders-api"
export REG="localhost:5000"
mkdir -p "$WORK" "$SRC/src/main/java/com/orbitbazaar/orders" "$SRC/src/main/resources" && cd "$SRC"
```

<details>
<summary>👉 <b>Click to view</b> — create <code>orders-api</code> source code (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$SRC/pom.xml" <<'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.4.1</version>
    <relativePath/>
  </parent>
  <groupId>com.orbitbazaar</groupId>
  <artifactId>orders-api</artifactId>
  <version>1.0.0</version>
  <name>orders-api</name>
  <properties>
    <java.version>21</java.version>
  </properties>
  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-data-redis</artifactId>
    </dependency>
  </dependencies>
  <build>
    <finalName>orders-api</finalName>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
      </plugin>
    </plugins>
  </build>
</project>
EOF

cat > "$SRC/src/main/resources/application.properties" <<'EOF'
spring.application.name=orders-api
server.port=8080
server.shutdown=graceful
spring.data.redis.host=${REDIS_HOST:localhost}
spring.data.redis.port=${REDIS_PORT:6379}
management.endpoints.web.exposure.include=health,info
management.endpoint.health.probes.enabled=true
management.health.redis.enabled=false
EOF

cat > "$SRC/src/main/java/com/orbitbazaar/orders/OrdersApplication.java" <<'EOF'
package com.orbitbazaar.orders;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class OrdersApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrdersApplication.class, args);
    }
}
EOF

cat > "$SRC/src/main/java/com/orbitbazaar/orders/OrderController.java" <<'EOF'
package com.orbitbazaar.orders;

import com.fasterxml.jackson.databind.ObjectMapper;
import java.net.InetAddress;
import java.time.Instant;
import java.util.List;
import java.util.Map;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.concurrent.atomic.AtomicLong;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;

@RestController
public class OrderController {

    record OrderRequest(String sku, int qty, String phone) {}
    record Order(long id, String sku, int qty, String phone, String createdAt, boolean eventPublished) {}

    private static final String QUEUE = "orders:events";
    private final List<Order> orders = new CopyOnWriteArrayList<>();
    private final AtomicLong ids = new AtomicLong(1000);
    private final StringRedisTemplate redis;
    private final ObjectMapper json;
    private final boolean eventsEnabled = System.getenv("REDIS_HOST") != null;

    public OrderController(StringRedisTemplate redis, ObjectMapper json) {
        this.redis = redis;
        this.json = json;
    }

    @PostMapping("/orders")
    @ResponseStatus(HttpStatus.CREATED)
    public Order create(@RequestBody OrderRequest req) {
        long id = ids.incrementAndGet();
        boolean published = false;
        if (eventsEnabled) {
            try {
                Map<String, Object> event = Map.of("id", id, "sku", req.sku(), "qty", req.qty(), "phone", req.phone());
                redis.opsForList().leftPush(QUEUE, json.writeValueAsString(event));
                published = true;
            } catch (Exception e) {
                System.err.println("orders-api: could not publish order event: " + e.getMessage());
            }
        }
        Order order = new Order(id, req.sku(), req.qty(), req.phone(), Instant.now().toString(), published);
        orders.add(order);
        System.out.println("orders-api: order #" + id + " " + req.qty() + " x " + req.sku() + " (event published: " + published + ")");
        return order;
    }

    @GetMapping("/orders")
    public List<Order> list() {
        return orders;
    }

    @GetMapping("/version")
    public Map<String, String> version() throws Exception {
        return Map.of("service", "orders-api",
                "version", System.getenv().getOrDefault("APP_VERSION", "dev"),
                "host", InetAddress.getLocalHost().getHostName());
    }
}
EOF

cat > "$SRC/.dockerignore" <<'EOF'
target/
.idea/
*.iml
.git/
Dockerfile*
EOF
find "$SRC" -type f | sort
```

</details>

**🔍 What the code does**

- `POST /orders` takes `{"sku", "qty", "phone"}`, keeps the order in memory and returns it with an id.
  When `REDIS_HOST` is set (Session 6 onwards) it also publishes the order to the Redis list
  `orders:events` for `notifier-worker`.
- `GET /orders` lists orders; `GET /version` shows `APP_VERSION`; `/actuator/health` is Spring Boot's
  health endpoint. `server.shutdown=graceful` lets in-flight requests finish on `SIGTERM`.

✅ **Checkpoint:** `find` lists `pom.xml`, `application.properties` and the two `.java` files.

---

## Part A — The Single-Stage Build  ·  ~15 min

> 🎫 **Ticket DKR-301 · from the orders team:** "Here's orders-api. We build it with `mvn package` —
> please containerize it the same way."

### ⭐ Step 1 — Build and Run the Naive Image

```bash
cat > "$SRC/Dockerfile.naive" <<'EOF'
FROM maven:3.9-eclipse-temurin-21
WORKDIR /src
COPY . .
RUN mvn -B package -DskipTests
EXPOSE 8080
CMD ["java", "-jar", "target/orders-api.jar"]
EOF

time docker build -f Dockerfile.naive -t orbitbazaar/orders-api:naive "$SRC" 2>&1 | tail -3
docker image ls orbitbazaar/orders-api --format 'table {{.Tag}}\t{{.Size}}'

docker run -d --name ob-orders-naive -p 8081:8080 orbitbazaar/orders-api:naive
sleep 20
curl -s -X POST http://localhost:8081/orders -H 'Content-Type: application/json' \
  -d '{"sku":"OB-MILLET-BOX","qty":2,"phone":"+91-98450-00001"}'; echo
curl -s http://localhost:8081/actuator/health; echo
```

### ⭐ Step 2 — Look at What Ships to Production

```bash
docker run --rm orbitbazaar/orders-api:naive sh -c 'which mvn javac; du -sh /root/.m2 /src; ls /src'
docker image history orbitbazaar/orders-api:naive --format 'table {{.CreatedBy}}\t{{.Size}}' | head -6
```

**🔍 What the commands do**

- The first build downloads Maven plugins and every Spring library into `/root/.m2` **inside** the
  image, compiles, and packages `target/orders-api.jar`.
- Step 2 proves the production image contains a compiler (`javac`), a build tool (`mvn`), the full
  source code and the whole download cache.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Size | `image ls` | About **750–850 MB** |
| Works | `POST /orders` | `{"id":1001,"sku":"OB-MILLET-BOX","qty":2,…,"eventPublished":false}` |
| Health | `/actuator/health` | `{"status":"UP",…}` |
| Workshop shipped | Step 2 | Paths for `mvn` and `javac`, `/root/.m2` about **100+ MB**, `/src` with `pom.xml src target` |

Ticket DKR-301 is "done" — but nobody should ship this.

---

## Part B — Two Stages: Build With Maven, Run With a JRE  ·  ~15 min

> 🎫 **Ticket DKR-302 · from the security team:** "Our scanner found a compiler, Maven and your source
> code in the production orders image. Production images contain the runtime and the app — nothing else."

### ⭐ Step 3 — The First Multi-Stage Dockerfile

```bash
cat > "$SRC/Dockerfile.stage2" <<'EOF'
# ---------- stage 1: build ----------
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY . .
RUN mvn -B -q package -DskipTests

# ---------- stage 2: runtime ----------
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /src/target/orders-api.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
EOF

docker build -f Dockerfile.stage2 -t orbitbazaar/orders-api:stage2 "$SRC" 2>&1 | tail -2
docker image ls orbitbazaar/orders-api --format 'table {{.Tag}}\t{{.Size}}'
docker run --rm orbitbazaar/orders-api:stage2 sh -c 'which mvn javac || echo "no build tools"; ls -la /app'
```

**🔍 What the commands do**

- `AS build` names the first stage. The **last** `FROM` starts the image that gets tagged; everything
  in earlier stages is thrown away unless you copy it.
- `COPY --from=build <path in that stage> <path here>` takes just the jar.
- `eclipse-temurin:21-jre-alpine` is a Java **runtime** (JRE) — it runs Java programs but cannot
  compile them — on Alpine Linux.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Smaller | `image ls` | `stage2` about **200–230 MB**, vs ~800 MB |
| No tools | Last command | `no build tools`, and `/app` contains only `app.jar` (~25 MB) |

Ticket DKR-302 is done.

---

## Part C — Builds That Don't Download the Internet Every Time  ·  ~20 min

> 🎫 **Ticket DKR-303 · from the orders team lead:** "A one-line Java change takes 4–6 minutes to
> build, because Maven downloads everything again. Make it fast."

### ⭐ Step 4 — Measure the Problem

```bash
sed -i 's/order #/order no. /' "$SRC/src/main/java/com/orbitbazaar/orders/OrderController.java"
time docker build --progress=plain -f Dockerfile.stage2 -t orbitbazaar/orders-api:stage2 "$SRC" 2>&1 | grep -E 'RUN mvn|DONE [0-9]' | tail -4
```

`COPY . .` copies the changed source, so the `RUN mvn` step is not cached: Maven starts with an empty
`/root/.m2` and downloads every plugin and library again.

### ⭐ Step 5 — Dependency Layer + Cache Mount

```bash
cat > "$SRC/Dockerfile" <<'EOF'
# ---------- stage 1: build ----------
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src

# 1. Dependencies: rebuilt only when pom.xml changes. Downloads live in a cache mount, not in a layer.
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 mvn -B -q dependency:go-offline

# 2. Code: compile and package, re-using the same download cache
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 mvn -B -q package -DskipTests \
 && cp target/orders-api.jar application.jar \
 && java -Djarmode=tools -jar application.jar extract --layers --destination extracted

# ---------- stage 2: runtime ----------
FROM eclipse-temurin:21-jre-alpine

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION} \
    JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError"
LABEL org.opencontainers.image.title="orbit-bazaar orders-api" \
      org.opencontainers.image.vendor="Orbit Bazaar" \
      org.opencontainers.image.version="${APP_VERSION}"

WORKDIR /app
# 3. Layers from least to most often changing
COPY --from=build /src/extracted/dependencies/ ./
COPY --from=build /src/extracted/spring-boot-loader/ ./
COPY --from=build /src/extracted/snapshot-dependencies/ ./
COPY --from=build /src/extracted/application/ ./

EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --start-period=60s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1:8080/actuator/health || exit 1
ENTRYPOINT ["java", "-jar", "application.jar"]
EOF

time docker build --build-arg APP_VERSION=1.0.0 -t orbitbazaar/orders-api:1.0.0 "$SRC" 2>&1 | tail -2

sed -i 's/order no. /order #/' "$SRC/src/main/java/com/orbitbazaar/orders/OrderController.java"
time docker build --build-arg APP_VERSION=1.0.0 -t orbitbazaar/orders-api:1.0.0 "$SRC" 2>&1 | grep -E 'CACHED|dependency:go-offline|package' | head -6
```

**🔍 What the instructions do**

| Instruction | Effect |
|---|---|
| `COPY pom.xml .` then `mvn dependency:go-offline` | Downloads libraries in their own step, which stays cached until `pom.xml` changes |
| `RUN --mount=type=cache,target=/root/.m2` | BuildKit keeps `/root/.m2` between builds **outside** the image. Even when `pom.xml` changes, only *new* libraries are downloaded |
| `COPY src ./src` then `mvn package` | Compiles your code — the only slow part left after a code change |
| `java -Djarmode=tools … extract --layers` | Spring Boot splits the jar into folders: `dependencies`, `spring-boot-loader`, `snapshot-dependencies`, `application` |
| `JAVA_TOOL_OPTIONS=-XX:MaxRAMPercentage=75` | The JVM sizes its heap to 75% of the **container's** memory limit, leaving room for threads and metaspace |
| `-XX:+ExitOnOutOfMemoryError` | A JVM out of heap exits (and the restart policy restarts it) instead of limping on |

> 💡 `dependency:go-offline` downloads most, not always all, plugins needed by `package`. The cache
> mount catches the rest — and keeps them for next time.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Problem | Step 4 | The `RUN mvn` step takes about as long as the very first build (minutes) |
| First proper build | Step 5, first `time` | Similar to before (it must download once) |
| Code-only rebuild | Step 5, second `time` | `dependency:go-offline` step `CACHED`; total well under a minute |

Record the three times in `~/codekerdos/labs/0022/evidence.md`. Ticket DKR-303 is done.

---

## Part D — Layered Releases and the Right Runtime  ·  ~25 min

> 🎫 **Ticket DKR-304 · from the SRE lead:** "Each release pushes a 25 MB fat jar to every server even
> when one class changed. And pick the runtime base we standardize on — with reasons."

### ⭐ Step 6 — Release 1.0.1 and Watch What Gets Pushed

```bash
docker tag orbitbazaar/orders-api:1.0.0 "$REG/ob/orders-api:1.0.0" && docker push "$REG/ob/orders-api:1.0.0" | tail -2

sed -i 's/"dev"/"unknown"/' "$SRC/src/main/java/com/orbitbazaar/orders/OrderController.java"
docker build -q --build-arg APP_VERSION=1.0.1 -t orbitbazaar/orders-api:1.0.1 "$SRC"
docker tag orbitbazaar/orders-api:1.0.1 "$REG/ob/orders-api:1.0.1" && docker push "$REG/ob/orders-api:1.0.1"

diff <(docker image inspect orbitbazaar/orders-api:1.0.0 --format '{{range .RootFS.Layers}}{{println .}}{{end}}') \
     <(docker image inspect orbitbazaar/orders-api:1.0.1 --format '{{range .RootFS.Layers}}{{println .}}{{end}}')
docker image history orbitbazaar/orders-api:1.0.1 --format 'table {{.CreatedBy}}\t{{.Size}}' | grep -E 'COPY|CREATED'
```

**🔍 What the commands do**

- Pushing 1.0.1 uploads only layers the registry does not have: the push shows `Layer already exists`
  for the base and the 20+ MB `dependencies` layer, and pushes only the small `application` layer.
- `diff` of the two layer lists shows exactly which layer changed.

### 🚀 Step 7 — Compare Runtime Bases  ·  *stretch*

```bash
for base in eclipse-temurin:21-jre eclipse-temurin:21-jre-alpine gcr.io/distroless/java21-debian12; do
  docker pull -q "$base" >/dev/null && printf '%-40s %s\n' "$base" "$(docker image ls "$base" --format '{{.Size}}')"
done
docker run --rm eclipse-temurin:21-jre-alpine sh -c 'cat /etc/os-release | head -1; id'
docker run --rm --entrypoint sh gcr.io/distroless/java21-debian12 -c 'echo hi' 2>&1 | head -1
```

**🔍 What the commands do**

| Base | What it is | Trade-off |
|---|---|---|
| `eclipse-temurin:21-jre` | JRE on Ubuntu | Familiar glibc and tools; the biggest |
| `eclipse-temurin:21-jre-alpine` | JRE on Alpine (musl libc) | Small, has a shell and `wget` for health checks; musl occasionally differs from glibc for native libraries |
| `gcr.io/distroless/java21-debian12` | Only the JRE and its libraries — **no shell, no package manager** | Smallest attack surface; health checks and debugging need other tools (Lab 0004 E2, Lab 0023 E1) |

Write your choice and reasons in `evidence.md` — there is no single right answer.

<details>
<summary>✅ <b>Click to view</b> — answer: <code>evidence.md</code> (sizes and layers are filled in automatically; set your three times first)</summary>

```bash
export WORK=~/codekerdos/labs/0022
# Your three "real" times from Part C: Step 4, Step 5 first build, Step 5 code-only rebuild
T4="4m 30s"; T5A="4m 10s"; T5B="25s"
sz() { docker image inspect "orbitbazaar/orders-api:$1" --format '{{.Size}}' 2>/dev/null | awk '{ printf "%.0f MB", $1 / 1000000 }'; }
LAYERS=$(diff <(docker image inspect orbitbazaar/orders-api:1.0.0 --format '{{range .RootFS.Layers}}{{println .}}{{end}}') \
              <(docker image inspect orbitbazaar/orders-api:1.0.1 --format '{{range .RootFS.Layers}}{{println .}}{{end}}') | grep -c '^[<>]')
cat > "$WORK/evidence.md" <<EOF
# Lab 0022 — evidence

## Image sizes
| Image | Size |
|---|---|
| orbitbazaar/orders-api:naive | $(sz naive) |
| orbitbazaar/orders-api:stage2 | $(sz stage2) |
| orbitbazaar/orders-api:1.0.1 | $(sz 1.0.1) |

## Build times (Part C)
| Build | Time |
|---|---|
| Step 4: code change, single cache-less RUN mvn | $T4 |
| Step 5: first build with dependency layer + cache mount | $T5A |
| Step 5: code-only rebuild (dependency step CACHED) | $T5B |

## Step 6 push
Pushing 1.0.1 printed "Layer already exists" for the base and the dependencies layers; only the small
application layer was uploaded. The layer lists of 1.0.0 and 1.0.1 differ in $LAYERS line(s) (one < and one >).

## Runtime base choice
eclipse-temurin:21-jre-alpine: it is the smallest of the three with a shell and wget, so the HEALTHCHECK and
docker exec debugging work, and it gets regular security updates. distroless/java21 has a smaller attack
surface but no shell, so health checks and debugging need extra tools; the Ubuntu JRE is the biggest.
EOF
cat "$WORK/evidence.md"
```

Only the three `T…` values are yours to set: copy the `real` lines from your `time` outputs.

</details>

### ⭐ Step 8 — Run It Like Production

```bash
docker rm -f ob-orders-naive
docker run -d --name ob-orders-api \
  --restart unless-stopped \
  --memory 384m --memory-swap 384m --cpus 1 --pids-limit 200 \
  --read-only --tmpfs /tmp:rw,size=32m \
  -p 8080:8080 \
  --log-opt max-size=10m --log-opt max-file=3 \
  --label app=orbit-bazaar --label env=dev --label owner=orders \
  orbitbazaar/orders-api:1.0.1

sleep 45
docker ps --filter name=ob-orders-api --format '{{.Names}}: {{.Status}}'
docker logs ob-orders-api 2>&1 | grep -E 'Picked up JAVA_TOOL_OPTIONS|Started OrdersApplication'
docker exec ob-orders-api java -XX:+PrintFlagsFinal -version 2>/dev/null | grep -E ' MaxHeapSize '
curl -s -X POST http://localhost:8080/orders -H 'Content-Type: application/json' -d '{"sku":"OB-ILKAL-SAREE","qty":1,"phone":"+91-98450-00002"}'; echo
curl -s http://localhost:8080/version; echo
```

**🔍 What the commands do**

- Spring Boot's embedded Tomcat writes temporary files to `/tmp`, so a read-only container needs a
  `/tmp` tmpfs.
- `MaxHeapSize` shows the JVM picked a heap of about 75% of 384 MiB (≈ 288 MiB) — it reads the
  **cgroup** limit, not the host's RAM.

✅ **Checkpoint:**

| Check | Where | Expected |
|---|---|---|
| Only the app layer pushed | Step 6 push | `Layer already exists` for all but one or two small layers |
| One layer differs | Step 6 `diff` | One `<` line and one `>` line |
| Bases | Step 7 | Ubuntu JRE biggest, Alpine smallest or near it; distroless fails with `exec: "sh": executable file not found` |
| Healthy | `docker ps` | `ob-orders-api: Up … (healthy)` |
| JVM sees the limit | `MaxHeapSize` | About `301989888` bytes (≈ 288 MiB) |
| Works | Last two `curl` | An order with `"id":1001`; `"version":"1.0.1"` |

Ticket DKR-304 is done.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Break it & Fix it  ·  20 min

<details>
<summary>👉 <b>Click to view</b> — create <code>break.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/break.sh.tmp" <<'BREAK_SH'
#!/usr/bin/env bash
# 0022 — Break it & Fix it.   ./break.sh  |  ./break.sh reset
set -u
WORK="${WORK:-$HOME/codekerdos/labs/0022}"; SRC="${SRC:-$WORK/orbit-bazaar/orders-api}"; B="$WORK/broken"
if [ "${1:-}" = "reset" ]; then rm -rf "$B"; docker image rm -f $(docker image ls 'ob-break-*' -q) >/dev/null 2>&1; echo "Reset done."; exit 0; fi
rm -rf "$B"
for n in 1 2 3 4; do mkdir -p "$B/$n"; cp -r "$SRC/pom.xml" "$SRC/src" "$SRC/.dockerignore" "$B/$n/"; done
sed 's/COPY --from=build/COPY --from=builder/' "$SRC/Dockerfile" > "$B/1/Dockerfile"
sed 's#eclipse-temurin:21-jre-alpine#eclipse-temurin:17-jre-alpine#' "$SRC/Dockerfile" > "$B/2/Dockerfile"
cat > "$B/3/Dockerfile" <<'EOF'
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY . .
RUN mvn -B -q package -DskipTests
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /target/orders-api.jar app.jar
CMD ["java", "-jar", "app.jar"]
EOF
cat > "$B/4/Dockerfile" <<'EOF'
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY . .
RUN mvn -B -q package -DskipTests
FROM build
WORKDIR /app
RUN cp /src/target/orders-api.jar app.jar
CMD ["java", "-jar", "app.jar"]
EOF
cat <<'EOF'
Folders ~/codekerdos/labs/0022/broken/1 … 4:
  INC-1 "docker build fails in folder 1 — but we only renamed something."
  INC-2 "Folder 2 builds fine. The container exits after one second."      (try: docker run --rm <image>)
  INC-3 "docker build fails in folder 3 at the COPY --from line."
  INC-4 "Folder 4 is 'multi-stage' — so why is the image still 800 MB?"
Fix each one, build it as ob-break-<n>:fixed, and write incidents.md. When done: ./break.sh reset
EOF
BREAK_SH
mv "$WORK/break.sh.tmp" "$WORK/break.sh" && chmod +x "$WORK/break.sh"
echo "✔ break.sh created. Run it with: $WORK/break.sh"
```

</details>

```bash
cd "$WORK" && ./break.sh
```

<details>
<summary>✅ <b>Click to view</b> — answers for INC-1 to INC-4, with the exact fixes</summary>

Run each block in your terminal. When all four `ob-break-<n>:fixed` images exist, write `incidents.md` (next block), then `./break.sh reset`.

**INC-1 — COPY --from names a stage that doesn't exist**

The build fails at the `COPY --from=builder` line: Docker can't find a stage called `builder`, so it tries to pull an **image** called `builder` (`docker.io/library/builder`) and fails. The first stage is named `AS build`. Fix the name:

```bash
export WORK=~/codekerdos/labs/0022; cd "$WORK"
sed -i 's/COPY --from=builder/COPY --from=build/' broken/1/Dockerfile
grep -n -- "--from=" broken/1/Dockerfile
docker build -t ob-break-1:fixed broken/1
```

**INC-2 — The runtime Java is older than the compiler**

`docker run --rm <image>` stops with `UnsupportedClassVersionError … class file version 65.0 … only recognizes class file versions up to 61.0`. 65 = Java **21** (Maven compiles with the JDK 21 image), 61 = Java **17** (the runtime base was changed to `17-jre-alpine`). Put the runtime back on Java 21:

```bash
export WORK=~/codekerdos/labs/0022; cd "$WORK"
sed -i 's#eclipse-temurin:17-jre-alpine#eclipse-temurin:21-jre-alpine#' broken/2/Dockerfile
docker build -t ob-break-2:fixed broken/2
docker run --rm --entrypoint java ob-break-2:fixed -version 2>&1 | head -1
```

**INC-3 — COPY --from uses the wrong path**

The build fails with `"/target/orders-api.jar": not found`. In stage `build`, `WORKDIR` is `/src`, so Maven writes the jar to `/src/target/`, not `/target/`:

```bash
export WORK=~/codekerdos/labs/0022; cd "$WORK"
sed -i 's#COPY --from=build /target/#COPY --from=build /src/target/#' broken/3/Dockerfile
docker build -t ob-break-3:fixed broken/3
```

**INC-4 — The runtime stage starts FROM the build stage**

`FROM build` starts the final image from the **build** stage, with Maven, the JDK, the sources and the download cache in it, so it is as big as the naive image. The runtime stage must start from a JRE and copy only the jar:

```bash
export WORK=~/codekerdos/labs/0022; cd "$WORK"
cat > broken/4/Dockerfile <<'EOF'
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY . .
RUN mvn -B -q package -DskipTests

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /src/target/orders-api.jar app.jar
CMD ["java", "-jar", "app.jar"]
EOF
docker build -t ob-break-4:fixed broken/4
docker image ls ob-break-4 --format '{{.Tag}}  {{.Size}}'
```

</details>

<details>
<summary>✅ <b>Click to view</b> — answer: the complete <code>incidents.md</code> (paste the whole block into your terminal)</summary>

```bash
cat > ~/codekerdos/labs/0022/incidents.md <<'EOF'
# Incidents — lab 0022

## INC-1 — build fails after renaming a stage
Symptom: docker build in broken/1 failed at COPY --from=builder: Docker tried to pull an image called builder (docker.io/library/builder)
Cause: the first stage is named AS build; --from=builder named a stage that does not exist, so Docker treated it as an image name
Fix: changed it to COPY --from=build and built ob-break-1:fixed
Prevent: keep stage names short and fixed; build every Dockerfile change in CI

## INC-2 — container exits after one second
Symptom: docker run of the broken/2 image exited with UnsupportedClassVersionError: class file version 65.0, runtime only knows up to 61.0
Cause: the jar was compiled with Java 21 (version 65) but the runtime base was changed to eclipse-temurin:17-jre-alpine (Java 17, version 61)
Fix: set the runtime base back to eclipse-temurin:21-jre-alpine, built ob-break-2:fixed; java -version shows 21
Prevent: compile and run on the same Java major version; pin both images together

## INC-3 — COPY --from fails
Symptom: docker build in broken/3 failed with "/target/orders-api.jar": not found
Cause: in the build stage WORKDIR is /src, so Maven writes /src/target/orders-api.jar; the COPY used /target/
Fix: changed the path to COPY --from=build /src/target/orders-api.jar and built ob-break-3:fixed
Prevent: use absolute paths that match the build stage's WORKDIR

## INC-4 — multi-stage image still about 800 MB
Symptom: the broken/4 image was as big as the naive one (about 800 MB) and still contained mvn and javac
Cause: FROM build started the runtime stage from the build stage, so Maven, the JDK, the sources and the cache all shipped
Fix: started the runtime stage FROM eclipse-temurin:21-jre-alpine and copied only the jar; ob-break-4:fixed is about 200 MB
Prevent: the last FROM must be a runtime image; check image size and tools in CI (like verify.sh does)
EOF
grep -c '^## INC-' ~/codekerdos/labs/0022/incidents.md
```

The last command must print `4`.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔎 Final Verification

<details>
<summary>👉 <b>Click to view</b> — create <code>verify.sh</code> (paste the whole block into your terminal, not into an editor)</summary>

```bash
cat > "$WORK/verify.sh.tmp" <<'VERIFY_SH'
#!/usr/bin/env bash
# 0022 — auto-checks (100 points). Saves $WORK/verify-result.txt
set -u
WORK="${WORK:-$HOME/codekerdos/labs/0022}"; SRC="${SRC:-$WORK/orbit-bazaar/orders-api}"; REG="${REG:-localhost:5000}"
SCORE=0; MAX=0; SSCORE=0; SMAX=0; OUT=""
line() { OUT+="$1"$'\n'; printf '%s\n' "$1"; }
check() {
  local pts=$1 desc=$2 hint=$3 fn=$4; case "$desc" in "🚀"*) SMAX=$((SMAX + pts)) ;; *) MAX=$((MAX + pts)) ;; esac
  if "$fn" >/dev/null 2>&1; then case "$desc" in "🚀"*) SSCORE=$((SSCORE + pts)) ;; *) SCORE=$((SCORE + pts)) ;; esac; line "$(printf '✅ %-56s %3s/%-3s' "$desc" "$pts" "$pts")"
  else line "$(printf '❌ %-56s %3s/%-3s' "$desc" 0 "$pts")"; line "      ↳ $hint"; fi
}
I=orbitbazaar/orders-api:1.0.1
c_image()   { docker image inspect "$I" >/dev/null; }
c_size()    { [ "$(docker image inspect "$I" --format '{{.Size}}')" -lt 314572800 ]; }
c_notools() { ! docker run --rm --entrypoint sh "$I" -c 'command -v mvn || command -v javac'; }
c_stages()  { [ "$(grep -c '^FROM ' "$SRC/Dockerfile")" -ge 2 ] && grep -q 'COPY --from=build' "$SRC/Dockerfile"; }
c_cache()   { grep -q -- '--mount=type=cache,target=/root/.m2' "$SRC/Dockerfile"; }
c_layered() { docker run --rm --entrypoint sh "$I" -c 'test -f /app/application.jar && test -d /app/lib'; }
c_label()   { [ "$(docker image inspect "$I" --format '{{index .Config.Labels "org.opencontainers.image.version"}}')" = "1.0.1" ]; }
c_healthy() { [ "$(docker inspect ob-orders-api --format '{{.State.Health.Status}}')" = "healthy" ]; }
c_order()   { [ "$(curl -s -o /dev/null -w '%{http_code}' -X POST http://localhost:8080/orders -H 'Content-Type: application/json' -d '{"sku":"OB-MILLET-BOX","qty":1,"phone":"+91-98450-00009"}')" = "201" ]; }
c_limits()  { [ "$(docker inspect ob-orders-api --format '{{.HostConfig.Memory}} {{.HostConfig.ReadonlyRootfs}}')" = "402653184 true" ]; }
c_pushed()  { curl -s "http://$REG/v2/ob/orders-api/tags/list" | grep -q '"1.0.0"' && curl -s "http://$REG/v2/ob/orders-api/tags/list" | grep -q '"1.0.1"'; }
c_fixed()   { for n in 1 2 3 4; do docker image inspect "ob-break-$n:fixed" >/dev/null 2>&1 || return 1; done; }

line "Lab 0022 · verify.sh · $(date '+%Y-%m-%d %H:%M') · learner: $(git config --global user.name 2>/dev/null || id -un) · host: $(hostname)"
line "──────────────────────────────────────────────────────────────────────"
check 5  "Image orbitbazaar/orders-api:1.0.1 exists"     "Step 6" c_image
check 15 "Image is under 300 MB"                         "Runtime stage from a JRE image" c_size
check 10 "No mvn or javac in the runtime image"          "Copy only the jar layers into the last stage" c_notools
check 5  "Dockerfile has a build and a runtime stage"    "Step 5" c_stages
check 10 "Maven cache mount used"                        "RUN --mount=type=cache,target=/root/.m2" c_cache
check 10 "Layered jar: /app/application.jar + /app/lib"  "jarmode=tools extract --layers" c_layered
check 5  "Version label 1.0.1"                           "--build-arg APP_VERSION=1.0.1" c_label
check 15 "ob-orders-api is healthy"                      "Step 8; allow ~45 s to start" c_healthy
check 10 "POST /orders returns 201"                      "Step 8" c_order
check 5  "384 MiB limit and read-only"                   "Step 8 flags" c_limits
check 5  "1.0.0 and 1.0.1 pushed"                        "Step 6" c_pushed
check 5  "All four break-it images rebuilt as :fixed"    "Break it & Fix it" c_fixed
line "──────────────────────────────────────────────────────────────────────"
line "Core score: $SCORE/$MAX$([ "$SMAX" -gt 0 ] && echo "   ·   Stretch: $SSCORE/$SMAX")"
if [ $((SCORE * 100)) -ge $((MAX * 70)) ]; then line "Result: PASS"; else line "Result: NOT YET — fix the ❌ items and run again"; fi
line "Proof code: $(printf '%s' "$OUT" | sha256sum | cut -c1-12)"
printf '%s' "$OUT" > "$WORK/verify-result.txt"; echo "Saved to $WORK/verify-result.txt"
VERIFY_SH
mv "$WORK/verify.sh.tmp" "$WORK/verify.sh" && chmod +x "$WORK/verify.sh"
echo "✔ verify.sh created. Run it with: $WORK/verify.sh"
```

</details>

```bash
cd "$WORK" && ./verify.sh
```

| Check | Points |
|---|---|
| Image: size, no build tools, stages, cache mount, layers, label | 55 |
| Running service: healthy, accepts orders, limits | 30 |
| Releases pushed · break-it fixed | 15 |
| **Pass mark** | **70% of the core points** (stretch checks are extra) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📸 Evidence to Save

`verify-result.txt`, `incidents.md`, and `evidence.md` with: the size of `naive`, `stage2` and `1.0.1`;
the three build times from Part C; the Step 6 push output; and your runtime-base choice with reasons.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏛️ Architect Extension (optional · ~20 min)

### E1 — One Tag for amd64 and arm64 (AWS Graviton)

Java bytecode is the same on every CPU, so the **build** stage can run on your own platform and only
the runtime stage needs to be per-platform. Change the first line of the Dockerfile to:

```dockerfile
FROM --platform=$BUILDPLATFORM maven:3.9-eclipse-temurin-21 AS build
```

Then install QEMU emulation (so your amd64 laptop can run arm64 programs) and build both platforms
with a `docker-container` builder:

```bash
docker run --privileged --rm tonistiigi/binfmt --install arm64
docker buildx create --name ob-multi --driver docker-container --driver-opt network=host --use
docker buildx build --platform linux/amd64,linux/arm64 --build-arg APP_VERSION=1.0.1 \
  -t "$REG/ob/orders-api:1.0.1-multi" --push "$SRC"
docker buildx imagetools inspect "$REG/ob/orders-api:1.0.1-multi" | grep Platform
docker run --rm --platform linux/arm64 "$REG/ob/orders-api:1.0.1-multi" java -version 2>&1 | tail -1
docker buildx use default
```

**🔍 What it does:** `$BUILDPLATFORM` keeps Maven native (fast), the result is one index with two
manifests, and `--platform linux/arm64` now runs through QEMU emulation. `--driver-opt network=host`
lets the builder container reach `localhost:5000`.

### E2 — Discuss

Your company runs 40 Java services. Would you standardize on Alpine JRE, a distroless JRE, or a
company-owned "golden" JRE image built from one of them? Who patches it, how often, and how do the 40
teams pick up the update? (Sessions 11–12 adds scanning to this decision.)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Maven fails: `Could not transfer artifact … Connection refused / timed out` | No internet in the build, or a corporate proxy | Check `curl -I https://repo.maven.apache.org`; pass the proxy as build args, or configure a Maven mirror |
| Build very slow in Part C even after the change | The cache mount was lost (`docker builder prune`) or the `target` path differs | Keep `target=/root/.m2` in both `RUN` lines exactly |
| `invalid from flag value build` | The first stage is not named `build` | `FROM … AS build` |
| `ob-orders-api` exits with code 1, logs show `Read-only file system` under `/tmp` | No `/tmp` tmpfs | Add `--tmpfs /tmp:rw,size=32m` |
| Container killed with 137, `OOMKilled=true` | Limit too small for Spring Boot + JVM | Keep `--memory 384m`; check `JAVA_TOOL_OPTIONS` is set |
| `(health: starting)` for a long time | Spring Boot takes 20–40 s on 1 CPU | Wait; `start-period=60s` covers it |
| `extract` fails: `Unknown jarmode 'tools'` | Spring Boot older than 3.3 | The `pom.xml` must use parent version `3.4.1` |
| E1: `exec format error` | binfmt emulation not installed | Re-run the `tonistiigi/binfmt` line |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧹 Cleanup

Keep `orbitbazaar/orders-api:1.0.1` and the source folder — the capstone can reuse them.

```bash
./break.sh reset
docker rm -f ob-orders-api ob-orders-naive 2>/dev/null
docker image rm orbitbazaar/orders-api:naive orbitbazaar/orders-api:stage2 2>/dev/null
docker buildx rm ob-multi 2>/dev/null
docker image ls orbitbazaar/orders-api
```

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Takeaways

- Build stages hold the tools; the runtime stage holds the app. Only the last stage becomes the image.
- `COPY --from=<stage>` moves artifacts between stages.
- Dependency layers before code + cache mounts make rebuilds fast without bloating the image.
- Layered jars turn a 25 MB release into a push of a few hundred kB.
- The JVM respects container memory limits; size the heap with `MaxRAMPercentage`.
- Alpine, Debian and distroless runtimes trade size, compatibility and debuggability.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Best Practices

- Never ship compilers, package managers' caches or source code in runtime images.
- Pin the build and runtime base images (by digest in CI) and update them on a schedule.
- Keep a company-wide runtime base per language, owned and patched by one team.
- Build multi-platform images if any environment runs arm64.
- Set JVM memory options from the container limit, and exit on `OutOfMemoryError`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔮 What We Skipped

| Topic | What it does | Why we skipped it | When you will see it |
|---|---|---|---|
| Non-root users and health checks in depth | Least privilege, health signals | Next lab | Lab 0023 |
| Scanning the runtime base | Find CVEs in the JRE and OS | Its own chapter | Lab 0024 |
| `dive` and similar layer explorers | Browse layer contents interactively | `docker image history` covers the need here | — |
| Native images (GraalVM) and CDS | Faster start-up, smaller memory | Specialist Java topic | — |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Cache mounts (`RUN --mount=type=cache`)](https://docs.docker.com/build/cache/optimize/#use-cache-mounts)
- [Spring Boot — efficient container images (layered jars)](https://docs.spring.io/spring-boot/reference/packaging/container-images/efficient-images.html)
- [Eclipse Temurin images](https://hub.docker.com/_/eclipse-temurin)
- [Distroless images](https://github.com/GoogleContainerTools/distroless)
- [Multi-platform builds](https://docs.docker.com/build/building/multi-platform/)
