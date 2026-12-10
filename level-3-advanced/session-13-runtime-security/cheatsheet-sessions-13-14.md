# Cheat Sheet — Sessions 13–14: Runtime Security & Registries

> One page for revision and on-the-job reference. Covers Lab 0026, Lab 0027 and Assignment Level 3C.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## Least-privilege `docker run`

| Command / setting | Use it to |
|---|---|
| `--user 10001:10001` | non-root |
| `--cap-drop ALL [--cap-add NET_BIND_SERVICE]` | capabilities |
| `--security-opt no-new-privileges:true` | no setuid escalation |
| `--read-only --tmpfs /tmp` | immutable root FS |
| `--memory 256m --cpus 0.5 --pids-limit 200` | limits |
| `never: --privileged, -v /var/run/docker.sock, seccomp=unconfined` | red flags |

## Compose overlay

| Command / setting | Use it to |
|---|---|
| `user: "10001:10001"` | per service |
| `cap_drop: [ALL]` |  |
| `security_opt: ["no-new-privileges:true"]` |  |
| `read_only: true + tmpfs: [/tmp]` |  |
| `docker compose -f compose.yaml -f compose.secure.yaml up -d` | apply overlay |

## Registries and signing

| Command / setting | Use it to |
|---|---|
| `aws ecr get-login-password \| docker login -u AWS --password-stdin $ECR` | ECR login |
| `aws ecr create-repository --repository-name R --image-tag-mutability IMMUTABLE --image-scanning-configuration scanOnPush=true` | repo |
| `aws ecr describe-image-scan-findings --repository-name R --image-id imageTag=T` | scan results |
| `docker buildx imagetools inspect REF` | digest and platforms |
| `cosign sign --key cosign.key REPO@sha256:…` | sign |
| `cosign verify --key cosign.pub REPO@sha256:…` | verify |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✅ Rules of Thumb

- Non-root, no capabilities, no new privileges, read-only — by default.
- The Docker socket and `--privileged` mean host root.
- Immutable tags, deploy by digest, verify the signature first.
- Promote digests; never rebuild between environments.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧯 Quick Diagnosis

| You see | Look at | Usually means |
|---|---|---|
| `Permission denied` binding port 80 | `Config.User`, CapDrop | Non-root on a low port |
| App crashes with read-only FS | Which path it writes | Missing tmpfs |
| `x509: certificate signed by unknown authority` | `/etc/docker/certs.d/` | Registry CA not trusted |
| `tag invalid: ... already exists` | ECR tag mutability | Immutable tag reused |
| `no matching signatures` | Digest and public key | Unsigned digest or wrong key |
