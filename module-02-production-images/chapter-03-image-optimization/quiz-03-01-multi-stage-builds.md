# Quiz — Lab 03-01: Multi-Stage Builds — the Java Orders API

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

In a multi-stage build, which stage becomes the final image?

- **A.** The first stage
- **B.** All stages merged
- **C.** The last stage (unless `--target` is used)
- **D.** The largest stage

### Q2 · Apply

You want Maven downloads reused between builds but **not** stored in any image layer. Use:

- **A.** `RUN --mount=type=cache,target=/root/.m2 mvn …`
- **B.** `COPY ~/.m2 /root/.m2`
- **C.** A volume in `docker run`
- **D.** `ADD` with a URL

### Q3 · Analyse

After a one-line code change every build re-downloads 150 MB of dependencies. What is wrong?

- **A.** The base image is too old
- **B.** BuildKit is off
- **C.** The JRE stage is missing
- **D.** `COPY src` (or `COPY .`) happens before dependencies are resolved

### Q4 · Recall

Which image should the runtime stage of a Java service use?

- **A.** `maven:3.9-eclipse-temurin-21`
- **B.** A JRE image such as `eclipse-temurin:21-jre-alpine`
- **C.** `ubuntu:latest` with apt install
- **D.** The build stage

### Q5 · Apply

Release 1.0.1 changed one Java class. With layered jars, which layer differs from 1.0.0?

- **A.** All layers
- **B.** Only the dependencies layer
- **C.** The base JRE layers
- **D.** Only the `application` layer

### Q6 · Analyse

A container with a 384 MiB limit is OOM-killed under load although heap usage looked fine. A likely fix is:

- **A.** Set `-XX:MaxRAMPercentage=75` so heap + non-heap fit inside the limit
- **B.** Remove the memory limit
- **C.** Use a larger base image
- **D.** Add more CPUs

### Q7 · Recall

What does `docker build --target build` do?

- **A.** Builds all stages and keeps them
- **B.** Stops at the stage named `build` and tags it
- **C.** Pushes the image
- **D.** Skips the cache

### Q8 · Analyse

Why might a team choose distroless despite its smaller size being only a little better than Alpine?

- **A.** It builds faster
- **B.** It supports more CPUs
- **C.** It needs no base updates
- **D.** No shell or package manager — far less for an attacker to use

### Q9 · Apply

How can you prove the runtime image contains no build tools?

- **A.** `docker run --rm --entrypoint sh img -c 'which mvn javac'` returns nothing
- **B.** Check the image tag
- **C.** Look at `docker ps`
- **D.** Run `docker system df`

### Q10 · Recall

`COPY --from=build /src/app.jar .` copies from:

- **A.** The host
- **B.** A registry
- **C.** An earlier stage named `build`
- **D.** A volume

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ Your Answers

| Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 | Q9 | Q10 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

Submit this table to your trainer. Revise with the [session notes](notes-03-01-multi-stage-builds.md) first if you are unsure.
