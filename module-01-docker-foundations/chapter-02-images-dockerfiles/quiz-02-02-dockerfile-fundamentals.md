# Quiz — Lab 02-02: Dockerfile Fundamentals — Containerize the Catalog API

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Apply

Which order gives the fastest rebuild after a one-line code change?

- **A.** `COPY . .` → `RUN pip install -r requirements.txt`
- **B.** `RUN pip install …` → `COPY requirements.txt .`
- **C.** `COPY requirements.txt .` → `RUN pip install …` → `COPY app/ ./app/`
- **D.** Order does not matter

### Q2 · Recall

What does `.dockerignore` control?

- **A.** Which files are sent in the build context
- **B.** Which images Docker ignores
- **C.** Which ports are closed
- **D.** Which layers are cached

### Q3 · Recall

`ARG APP_VERSION` without `ENV` — is the value available to the running container?

- **A.** Yes, always
- **B.** Only in labels
- **C.** Only with `--privileged`
- **D.** No, `ARG` exists only during the build

### Q4 · Analyse

`CMD uvicorn app.main:app --host 0.0.0.0` makes `docker stop` slow. Why?

- **A.** uvicorn is slow to start
- **B.** Shell form: `/bin/sh -c` is PID 1 and does not forward SIGTERM
- **C.** The port is wrong
- **D.** There is no health check

### Q5 · Apply

The image has `ENTRYPOINT ["python"]` and `CMD ["app.py"]`. What runs with `docker run img -V`?

- **A.** `app.py -V`
- **B.** `-V` alone
- **C.** `python app.py -V`
- **D.** `python -V`

### Q6 · Recall

Which label key records the source commit of an image?

- **A.** `org.opencontainers.image.revision`
- **B.** `org.opencontainers.image.version`
- **C.** `maintainer`
- **D.** `org.opencontainers.image.title`

### Q7 · Apply

You want lint warnings about your Dockerfile without building. Run:

- **A.** `docker lint .`
- **B.** `docker build --check .`
- **C.** `docker scan .`
- **D.** `docker build --dry-run .`

### Q8 · Analyse

A build sends 900 MB of context although the app is 50 KB. Most likely cause?

- **A.** The base image is large
- **B.** BuildKit is disabled
- **C.** Too many layers
- **D.** No `.dockerignore`: `.git`, data or `node_modules` are in the folder

### Q9 · Recall

Which instruction adds a health check that every container from the image inherits?

- **A.** `HEALTHCHECK`
- **B.** `EXPOSE`
- **C.** `ONBUILD`
- **D.** `STOPSIGNAL`

### Q10 · Analyse

Which tag is the best choice for a release you will deploy and maybe roll back to?

- **A.** `latest`
- **B.** `stable`
- **C.** `1.0.0` (and record its digest)
- **D.** `prod`

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ Your Answers

| Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 | Q9 | Q10 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

Submit this table to your trainer. Revise with the [session notes](notes-02-02-dockerfile-fundamentals.md) first if you are unsure.
