# Session Notes — Lab 03-01: Multi-Stage Builds — the Java Orders API

| Module | Chapter | Lecture | Lab | Read time |
|---|---|---|---|---|
| 2 · Production Images | 3 · Image Optimization | L05 | [Lab 03-01](lab-03-01-multi-stage-builds.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Build with the full toolchain in one stage, ship only the runtime and the application in the last stage — and use a dependency layer, a BuildKit cache mount and layered jars so rebuilds and pushes stay small.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Multi-stage build** | Several `FROM` stages in one Dockerfile; only the last one is the image | Compilers never reach production |
| **`COPY --from=build`** | Copy files from an earlier stage | Copy the artifact, not the toolchain |
| **Dependency layer** | `COPY pom.xml` + `mvn dependency:go-offline` before copying `src` | Code changes do not re-download dependencies |
| **Cache mount** | `RUN --mount=type=cache,target=/root/.m2` | Downloads are reused between builds but never stored in a layer |
| **Layered jar** | `java -Djarmode=tools -jar app.jar extract --layers` | Dependencies and app code become separate image layers |
| **JDK vs JRE** | JDK compiles; JRE only runs | Runtime stage uses `eclipse-temurin:21-jre-alpine` |
| **Distroless** | Runtime with no shell or package manager | Smallest attack surface, hardest to debug |
| **`MaxRAMPercentage`** | JVM heap sized from the **container** memory limit | Leave room for threads, metaspace, buffers |

![Maven build stage, cache mount, layered jar extraction and the JRE runtime stage](images/lab-03-01-multi-stage.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker build --build-arg APP_VERSION=1.0.0 -t orbitbazaar/orders-api:1.0.0 .` | Multi-stage build |
| `docker build --target build -t orders:build .` | Build only up to one stage (debugging) |
| `docker image history orbitbazaar/orders-api:1.0.1` | See which layers changed between releases |
| `diff <(docker image inspect A --format '{{range .RootFS.Layers}}{{println .}}{{end}}') <(… B …)` | Compare layer digests of two releases |
| `docker run --rm --entrypoint sh img -c 'which mvn javac'` | Prove no build tools in the runtime image |
| `docker builder prune` | Clear the build cache (including cache mounts) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes to Avoid

- Shipping the Maven/JDK image to production — hundreds of MB of tools and CVEs.
- Copying the whole project before `dependency:go-offline` — every code change downloads the internet.
- Using a fat jar as one layer — every release pushes 20+ MB even for a one-line change.
- Leaving the JVM to guess memory — set `MaxRAMPercentage` and a container memory limit.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Toolchain in build stages, JRE (or distroless) in the runtime stage.
- Cache mounts in CI with a shared cache backend (BuildKit `--cache-to/--cache-from`).
- Layer by change frequency so pulls and pushes move only what changed.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Interview Questions

Answer out loud first, then open the model answer.

<details>
<summary><b>1. What problem do multi-stage builds solve?</b></summary>

They separate building from running: compilers, package managers and source stay in build stages; the final image contains only what the app needs, so it is smaller, faster to pull and has fewer vulnerabilities.

</details>

<details>
<summary><b>2. How do you avoid downloading all dependencies on every build?</b></summary>

Copy only the dependency manifest first and resolve dependencies in their own layer, and use a BuildKit cache mount so downloads persist across builds without being stored in the image.

</details>

<details>
<summary><b>3. What are Spring Boot layered jars good for?</b></summary>

Dependencies, loader, snapshot dependencies and application classes become separate layers, so a code-only release changes and pushes only the small application layer.

</details>

<details>
<summary><b>4. Alpine JRE vs distroless — how do you choose?</b></summary>

Distroless is smaller and has no shell (good for security, hard for debugging); Alpine is small with a shell; Debian-based images avoid musl differences. Choose by your debugging needs and compatibility, then standardize.

</details>

<details>
<summary><b>5. How should a JVM get its memory settings in a container?</b></summary>

Set a container memory limit and size the heap relative to it (`-XX:MaxRAMPercentage=75`), with `ExitOnOutOfMemoryError` so the orchestrator restarts a broken JVM.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Go Deeper

- [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Optimize cache usage (cache mounts)](https://docs.docker.com/build/cache/optimize/)
- [Spring Boot — efficient container images](https://docs.spring.io/spring-boot/reference/packaging/container-images/efficient-images.html)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** take the [session quiz](quiz-03-01-multi-stage-builds.md) · revise with the [Chapter 03 cheat sheet](cheatsheet-03-image-optimization.md)
