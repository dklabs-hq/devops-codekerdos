# Quiz — Lab 07-02: Registries, Amazon ECR and Image Signing

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book · scenario questions use what you did in the lab |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What identifies image content exactly, regardless of tags?

- **A.** The digest (`sha256:…`)
- **B.** The tag
- **C.** The repository name
- **D.** The image ID shown by `docker ps`

### Q2 · Apply

You want `catalog-api:1.3.0` to be impossible to overwrite in ECR:

- **A.** Use a lifecycle policy
- **B.** Set the repository's tag mutability to IMMUTABLE
- **C.** Enable scanOnPush
- **D.** Sign it

### Q3 · Analyse

Why sign the digest instead of the tag?

- **A.** Tags cannot be signed
- **B.** Digests are shorter
- **C.** Cosign requires it
- **D.** A tag can later point to different content; the digest is the exact artifact

### Q4 · Recall

How does Docker trust a private registry using your own CA?

- **A.** Put the CA certificate in `/etc/docker/certs.d/<host:port>/ca.crt`
- **B.** `--insecure` flag on push
- **C.** Disable TLS
- **D.** Add it to the image

### Q5 · Apply

Before applying a lifecycle policy to production repositories you should:

- **A.** Apply and watch
- **B.** Delete old tags by hand
- **C.** Run a lifecycle policy preview and check nothing in use would be expired
- **D.** Disable scanning

### Q6 · Recall

Which command checks a signature before deploying?

- **A.** `cosign sign`
- **B.** `docker trust inspect`
- **C.** `cosign verify --key cosign.pub IMAGE@DIGEST`
- **D.** `trivy verify`

### Q7 · Analyse

A signed image has a CRITICAL CVE. What does the signature tell you?

- **A.** Only that a trusted key approved this exact digest — not that it is vulnerability-free
- **B.** The image is safe
- **C.** Nothing
- **D.** That it was scanned

### Q8 · Apply

Release the digest that passed staging to production:

- **A.** Rebuild from the same commit
- **B.** Push `latest`
- **C.** Re-sign a new build
- **D.** Promote the same digest (add the release tag / copy by digest)

### Q9 · Recall

How should an EC2 server authenticate to ECR?

- **A.** A stored IAM user access key
- **B.** Its instance role, via `aws ecr get-login-password`
- **C.** No auth needed
- **D.** The root account

### Q10 · Analyse

Where should the Cosign private key live in a real team?

- **A.** In the Git repo
- **B.** On every laptop
- **C.** In the image
- **D.** In a KMS/HSM or replaced by keyless (OIDC) signing in CI

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✍️ Your Answers

| Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 | Q9 | Q10 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

Submit this table to your trainer. Revise with the [session notes](notes-07-02-registries-ecr-signing.md) first if you are unsure.
