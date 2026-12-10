# Session Notes — Lab 06-02: Compose for Dev and Prod — Overrides, Profiles, Releases

| Module | Chapter | Lecture | Lab | Read time |
|---|---|---|---|---|
| 3 · Data, Networking & Compose | 6 · Docker Compose | L12 | [Lab 06-02](lab-06-02-compose-environments.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

One **base file** plus an automatic **dev override** and an explicit **prod file**: dev gets builds, `watch` and tools; prod gets pinned images, limits and log rotation — released and rolled back by changing one `TAG`.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Base file** | `compose.yaml`: what every environment shares | Services, networks, volumes, secrets |
| **`compose.override.yaml`** | Loaded automatically when no `-f` is given | Dev: build, watch, debug ports |
| **Explicit prod file** | `-f compose.yaml -f compose.prod.yaml` | Override is NOT loaded when you use `-f` |
| **Merge rules** | Maps merge, many lists append | `!override` replaces, `!reset` removes |
| **Variables** | `${TAG:?set TAG}` from `.env` / `--env-file prod.env` | Fail fast when missing |
| **Profiles** | `profiles: [tools]` services start only with `--profile tools` | Adminer, debug tools |
| **`watch`** | Sync or rebuild on file changes | `develop.watch` with `sync`/`rebuild` actions |
| **Extension fields & anchors** | `x-logging: &logging` reused with `*logging` | DRY prod settings |
| **Release & rollback** | Build → push → `TAG=1.2.1 up -d`; roll back with the previous TAG | Digest pinning for exact prod |

![Base + override (dev, automatic) vs base + prod (explicit), side by side as two projects](images/lab-06-02-environments.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker compose up -d --build` | Dev: base + override automatically |
| `docker compose watch` | Live sync / rebuild while editing |
| `docker compose --profile tools up -d adminer` | Start an optional tool |
| `docker compose --env-file prod.env -f compose.yaml -f compose.prod.yaml config` | See exactly what prod will run |
| `docker compose build && docker compose push` | Build and push the release |
| `TAG=1.2.1 docker compose --env-file prod.env -f compose.yaml -f compose.prod.yaml up -d` | Deploy a version |
| `… up -d --scale notifier-worker=3` | Scale a stateless worker |
| `TAG=1.2.0 … up -d` | Roll back |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes to Avoid

- Expecting `compose.override.yaml` to be ignored in prod while running plain `docker compose up` there.
- Adding prod ports without `!override` and publishing both ports.
- `build:` in production — prod should pull the tested image, not rebuild it.
- Committing `.env` with secrets; variables are for config, secrets go in files.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Prod pulls pinned images (tag + digest), never builds.
- Log rotation (`max-size`, `max-file`), memory/CPU limits and restart policies in the prod file.
- Keep the previous tag ready: rollback is one variable change.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Interview Questions

Answer out loud first, then open the model answer.

<details>
<summary><b>1. How do you keep one Compose setup for dev and prod?</b></summary>

Shared base file; dev differences in the automatic `compose.override.yaml`; prod differences in an explicit `compose.prod.yaml` with its own env file.

</details>

<details>
<summary><b>2. What does `!override` do?</b></summary>

Replaces a list or map from earlier files instead of merging it — for example production ports.

</details>

<details>
<summary><b>3. How do you roll back a Compose deployment?</b></summary>

Deploy the previous image tag (or digest) with `up -d`; data stays in volumes. Database migrations must be backward-compatible for this to be safe.

</details>

<details>
<summary><b>4. What are profiles for?</b></summary>

Optional services such as admin tools or test runners that should only start when asked.

</details>

<details>
<summary><b>5. Why should production not use `build:`?</b></summary>

You want to run the exact image that passed tests and scans, identified by tag/digest, not a fresh build.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Go Deeper

- [Merge Compose files](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/)
- [Profiles](https://docs.docker.com/compose/how-tos/profiles/)
- [Compose Watch](https://docs.docker.com/compose/how-tos/file-watch/)
- [Interpolation](https://docs.docker.com/reference/compose-file/interpolation/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** take the [session quiz](quiz-06-02-compose-environments.md) · revise with the [Chapter 06 cheat sheet](cheatsheet-06-docker-compose.md)
