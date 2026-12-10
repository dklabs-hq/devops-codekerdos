# Quiz — Session 3: Images, Dockerfiles, Tags and Digests

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Twenty images are built `FROM nginx:1.30-alpine`. How many copies of the Nginx layers are stored on the host?

- **A.** Twenty
- **B.** One: layers are stored once and shared by every image that uses them
- **C.** None: layers are downloaded again each time a container starts
- **D.** Two: one compressed and one uncompressed per image

### Q2 · Recall

What does `docker diff <container>` show?

- **A.** The differences between two images
- **B.** Changes in the Dockerfile since the last build
- **C.** Files added, changed or deleted in the container's writable layer
- **D.** The difference between a tag and a digest

### Q3 · Analyse

Which is the **strongest** reason production images aren't made with `docker commit`?

- **A.** Committed images can't be pushed to a registry
- **B.** `docker commit` only works on stopped containers
- **C.** Committed images can't have a `CMD`
- **D.** There's no recipe, so nobody can review it or rebuild it with a patched base

### Q4 · Apply

A Dockerfile has `RUN apt-get update`, then on the next line `RUN apt-get install -y curl`, then
`RUN rm -rf /var/lib/apt/lists/*`. What's wrong?

- **A.** The package lists stay in the first `RUN`'s layer forever, so the image is bigger than needed
- **B.** Nothing: three steps are easier to read
- **C.** `rm` isn't allowed in a Dockerfile
- **D.** `apt-get` can't run during a build

### Q5 · Apply

You change one line in `index.html` and rebuild. The Dockerfile is `FROM …`, `RUN apt-get …`,
`COPY index.html …`, `CMD …`. Which steps run again?

- **A.** All of them
- **B.** Only `FROM`
- **C.** `COPY` and every step after it; `FROM` and `RUN` come from the cache
- **D.** None: Docker ignores changes to HTML files

### Q6 · Analyse

A Dockerfile ends with `COPY . .`. The project folder contains `.env` with an API key. There's no
`.dockerignore`. What happens?

- **A.** Docker skips hidden files automatically
- **B.** The build fails because of the hidden file
- **C.** Docker encrypts `.env` inside the image
- **D.** `.env` is copied into the image, and anyone with the image can read the key

### Q7 · Recall

What does `EXPOSE 80` in a Dockerfile do?

- **A.** Documents that the app listens on port 80; you still need `-p` to publish it
- **B.** Publishes port 80 on the host automatically
- **C.** Opens port 80 in the host firewall
- **D.** Forces the app to listen on port 80

### Q8 · Analyse

Staging and production both run `ob/site:1.0` but serve different pages. Nobody changed the deploy
files. What is the most likely cause, and the fix?

- **A.** A browser cache problem; clear the cache
- **B.** Someone pushed a different image under the same tag; deploy by digest and make tags immutable
- **C.** The registry corrupted the image; delete the registry
- **D.** Docker Engine versions differ; upgrade both servers

### Q9 · Apply

`docker push ob/site:2.0` fails with `denied: requested access to the resource is denied`, although you
meant your private registry at `localhost:5000`. Why?

- **A.** The private registry is down
- **B.** Version `2.0` is an invalid tag
- **C.** Without a registry part, the name means Docker Hub; tag it `localhost:5000/ob/site:2.0` first
- **D.** You must `docker commit` before pushing

### Q10 · Recall

You run an `arm64` image on an Intel/AMD laptop and get `exec format error`. What does it mean?

- **A.** The image is corrupted
- **B.** The image's programs were built for a different CPU type than your machine
- **C.** The image is missing a `CMD`
- **D.** Docker needs to be updated

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Answers:** your trainer has the answer key.
