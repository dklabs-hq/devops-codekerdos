# Session Notes — Session 14: Registries, Amazon ECR and Image Signing

| Level | Session | Lab | Read time |
|---|---|---|---|
| 3 · Advanced | 14 · Registries, ECR & Signing | [Lab 0027](0027-registries-ecr-signing.md) | 10 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Know exactly what runs in production: push to a registry with **immutable tags, scan on push and lifecycle rules**, deploy by **digest**, and **sign** the digest so only approved images are trusted.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **Registry vs repository vs tag** | Server → repository (`ob/catalog-api`) → tag (`1.3.0`) | Tags are pointers; digests are content |
| **Private registry** | `registry:3` with TLS and htpasswd auth | Trust its CA in `/etc/docker/certs.d/` |
| **Amazon ECR** | Managed registry; auth with `aws ecr get-login-password` | IAM controls push/pull |
| **Immutable tags** | A pushed tag can never be overwritten | `1.3.0` always means the same image |
| **Scan on push** | ECR scans each new image | `describe-image-scan-findings` |
| **Lifecycle policy** | Rules that expire old/untagged images | Preview before applying |
| **Digest** | `sha256:` of the manifest | Deploy `repo@sha256:…` for exactness |
| **Cosign signatures** | Signature stored next to the image in the registry | `cosign verify --key cosign.pub` before deploy |
| **Promotion** | Re-tag the tested digest as a release; never rebuild | Same bytes from test to prod |

![Build → push → scan → sign digest → verify → deploy by digest](images/lab-07-02-registry-flow.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `docker run -d -p 127.0.0.1:5000:5000 -v ob-registry-data:/var/lib/registry registry:3` | Local registry |
| `aws ecr create-repository --repository-name ob/catalog-api --image-scanning-configuration scanOnPush=true --image-tag-mutability IMMUTABLE` | ECR repository |
| `aws ecr get-login-password \| docker login --username AWS --password-stdin $ECR` | Log in to ECR |
| `docker push $ECR/ob/catalog-api:1.3.0` | Push |
| `aws ecr describe-images --repository-name ob/catalog-api --image-ids imageTag=1.3.0 --query 'imageDetails[0].imageDigest'` | Get the digest |
| `aws ecr get-lifecycle-policy-preview …` | Preview what a lifecycle policy would delete |
| `cosign generate-key-pair` | Create signing keys |
| `cosign sign --key cosign.key $ECR/ob/catalog-api@sha256:…` | Sign a digest |
| `cosign verify --key cosign.pub $ECR/ob/catalog-api@sha256:…` | Verify before deploy |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Mistakes to Avoid

- Deploying `:latest` or mutable tags — nobody knows what is running.
- Signing a tag instead of the digest.
- Committing the Cosign private key or its password.
- Lifecycle policies applied without a preview, deleting images still in production.
- `docker login` passwords stored unencrypted on servers — use credential helpers or instance roles.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 In Production

- IMMUTABLE tags, scanOnPush, lifecycle rules, and least-privilege IAM (CI pushes, servers only pull).
- Sign in CI with a key in KMS or keyless (OIDC) signing; verify at deploy and in admission control.
- Promote digests between environments; record digest → commit → build in release notes.

━━━━━━━━━━━━━━━━━━━━━━━━━━


## 🤖 AI Insight (10 min)

**Goal:** validate AI-written AWS policies before they touch an account.

**Try it:** ask: *"Write an Amazon ECR lifecycle policy that keeps the last 10 release images and deletes
untagged images after 7 days."*

**Prove it:** save it as `lifecycle.json`, then preview it without applying:

```bash
python3 -m json.tool lifecycle.json >/dev/null && echo "valid JSON"
aws ecr start-lifecycle-policy-preview --repository-name <repo> --lifecycle-policy-text file://lifecycle.json
aws ecr get-lifecycle-policy-preview --repository-name <repo>
```

**What to look for:** rules in the wrong priority order, a `tagStatus: any` rule that deletes **release**
images, or a policy that expires the image currently in production.

**Takeaway:** for anything that deletes or grants access, preview or dry-run first: AI or not.

> Follow the [AI guidelines](../../../../ai-guidelines.md): never paste secrets, `.env` files or full `docker inspect` output into an online AI tool.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💼 Interview Questions

Answer out loud first, then open the model answer.

<details>
<summary><b>1. Tag vs digest?</b></summary>

A tag is a movable name; a digest is the content hash of the manifest. Deploy by digest so the image cannot change under you.

</details>

<details>
<summary><b>2. Why make ECR tags immutable?</b></summary>

So a released version can never be overwritten — rollbacks and audits stay trustworthy.

</details>

<details>
<summary><b>3. What does image signing prove, and what not?</b></summary>

That the holder of a key approved this exact digest. It does not prove the image is free of vulnerabilities — combine with scanning and policy.

</details>

<details>
<summary><b>4. How do servers authenticate to ECR without stored passwords?</b></summary>

An IAM instance role plus `aws ecr get-login-password` (or the ECR credential helper) — short-lived tokens.

</details>

<details>
<summary><b>5. What is image promotion?</b></summary>

Moving the exact tested digest to the next environment by adding tags or copying, rather than rebuilding.

</details>

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔗 Go Deeper

- [Amazon ECR User Guide](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
- [Distribution registry](https://distribution.github.io/distribution/)
- [Sigstore Cosign](https://docs.sigstore.dev/cosign/signing/overview/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next:** take the [session quiz](quiz-session-14.md) · revise with the [Sessions 13–14 cheat sheet](../session-13-runtime-security/cheatsheet-sessions-13-14.md)
