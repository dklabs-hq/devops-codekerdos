# Session Notes — Lab 02-01: Images, Layers, Tags & Digests

| Module | Chapter | Lecture | Lab | Read time |
|---|---|---|---|---|
| 1 · Docker Foundations | 2 · Images & Dockerfiles | L03 | [Lab 02-01](lab-02-01-images-layers-tags-digests.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

An image is a stack of read-only, content-addressed layers described by a manifest; a **tag** is a movable name, a **digest** is the content itself — so production pins digests.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Layer** | A read-only filesystem diff produced by one build step | Shared between images; pulled once |
| **Manifest** | Lists an image's config and layers for one platform | Identified by its own digest |
| **Image index** | A list of manifests, one per platform (amd64, arm64…) | What a multi-platform tag points to |
| **Tag** | A human name (`nginx:1.28-alpine`) that points to a digest | Can be moved to new content at any time |
| **Digest** | `sha256:` hash of the content | Changes if one byte changes — the safe way to pin |
| **Registry** | Server that stores and serves images (`registry:3`, Docker Hub, ECR) | `localhost:5000/ob/promo:1.0` = registry/repo:tag |
| **containerd image store** | Docker 29 default: images stored by containerd snapshotters | `docker info` shows `io.containerd.snapshotter.v1` |
| **`exec format error`** | A binary built for another CPU architecture | Check the platform you pulled |
| **`docker save` / `load`** | Image ↔ tar file, no registry needed | Verify with a checksum for air-gapped sites |

![Tag → index → manifest → config and layers](images/lab-02-01-image-anatomy.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker image history --no-trunc nginx:1.28-alpine` | Every layer and the instruction that made it |
| `docker image inspect --format '{{json .RootFS.Layers}}' img` | Layer digests |
| `docker buildx imagetools inspect nginx:1.28-alpine` | Index digest and platforms without pulling |
| `docker run -d -p 127.0.0.1:5000:5000 --name ob-registry registry:3` | A local registry |
| `docker tag img localhost:5000/ob/promo:1.0 && docker push …` | Name and push to a registry |
| `docker pull localhost:5000/ob/promo@sha256:…` | Pull exactly one content version |
| `docker run --platform linux/arm64 …` | Ask for another architecture |
| `docker save -o img.tar img && sha256sum img.tar` | Export and fingerprint an image |
| `docker load -i img.tar` | Import an exported image |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes to Avoid

- Deploying by tag and assuming the same tag means the same image everywhere.
- Copying a platform-specific manifest digest when you meant the multi-platform **index** digest.
- Building on an ARM laptop and shipping to an x86 server without `--platform` → `exec format error`.
- Pulling anonymously from Docker Hub from a whole classroom or CI farm behind one IP — rate limits.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- Pin base images and deployed images by digest; let a bot propose digest updates.
- Keep a private registry or a pull-through cache close to your servers.
- Record digests in release notes — they are the incident-response inventory.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Interview Questions

Answer out loud first, then open the model answer.

<details>
<summary><b>1. What is the difference between a tag and a digest?</b></summary>

A tag is a mutable pointer chosen by a human; a digest is a hash of the content. Two pulls of the same tag can give different images; a digest always gives the same bytes.

</details>

<details>
<summary><b>2. Why are image layers shared and cached?</b></summary>

Layers are content-addressed: identical layers have the same digest, so a host or registry stores them once and only downloads layers it does not have.

</details>

<details>
<summary><b>3. How does one tag serve both amd64 and arm64?</b></summary>

The tag points to an image index listing one manifest per platform; the client picks the manifest for its platform.

</details>

<details>
<summary><b>4. How would you move an image to a server with no internet access?</b></summary>

`docker save` to a tar, record its `sha256sum`, copy it, verify the checksum, `docker load` — or run a registry inside the closed network.

</details>

<details>
<summary><b>5. A container fails with `exec format error`. What do you check?</b></summary>

The image's platform versus the host's (`uname -m`, `docker image inspect --format '{{.Architecture}}'`); rebuild or pull for the right platform.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Go Deeper

- [Image layers](https://docs.docker.com/get-started/docker-concepts/building-images/understanding-image-layers/)
- [docker buildx imagetools](https://docs.docker.com/reference/cli/docker/buildx/imagetools/)
- [Multi-platform images](https://docs.docker.com/build/building/multi-platform/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** take the [session quiz](quiz-02-01-images-layers-tags-digests.md) · revise with the [Chapter 02 cheat sheet](cheatsheet-02-images-dockerfiles.md)
