# Session Notes — Session 52: Supply Chain and Secrets

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 8 · Monitoring, Logging & Security | 52 of 53 (7 of 8 in Phase 8) | [0813](0813-cosign-kyverno.md) · [0814](0814-vault-external-secrets.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

CI signs every released image **keylessly** with **cosign** (an OIDC identity, a short-lived Fulcio certificate, a Rekor log
entry) and attests its SBOM, and **Kyverno** admits only images signed by exactly that workflow for a version tag; then the
database password moves into **Vault**, read through **Kubernetes auth** with a least-privilege policy, and the **External Secrets
Operator** keeps the Kubernetes Secret in sync, so a rotation is a repeatable sequence instead of a manual edit.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | "How do you know what runs is what CI built?" and "where does the password live?" |
| 0:10–0:30 | 0813 Steps 0–2: cosign in `image.yml`, release 4.1.2, verify identity and issuer, the SBOM attestation |
| 0:30–0:50 | 0813 Steps 3–5: Kyverno, the policy in Audit, run signed, then Deny; dry runs prove it |
| 0:50–1:00 | 0813 Fix-it: signed by `refs/heads/main`, blocked, and why `.*` is wrong |
| 1:00–1:30 | 0814 Steps 0–3: Vault init and unseal, KV v2, policy, Kubernetes auth, ESO takes over the Secret |
| 1:30–1:50 | 0814 Step 4 and Fix-it: rotate end to end; a KV v2 policy path mistake |
| 1:50–2:00 | Both `verify.sh`; `k8s-pause.sh` (and remember: `vault-unseal.sh` after every resume) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Signed images

| Concept | What it means | Remember |
|---|---|---|
| **Sign the digest** | `image@sha256:…` is the content; a tag can move | `steps.push.outputs.digest` |
| **Keyless (Sigstore)** | OIDC token → Fulcio certificate (minutes) → signature; Rekor records it publicly | `id-token: write` on that one job; no key to leak |
| **Identity + issuer** | Who signed (workflow file and ref) and who vouched (GitHub) | Verifying without both proves nothing |
| **Attestation** | A signed statement about the image (SBOM, provenance) | `cosign attest --type cyclonedx` |
| **`ImageValidatingPolicy`** | Kyverno's CEL policy: attestors + `verifyImageSignatures()` | Audit → read PolicyReports → Deny; `failurePolicy: Fail` |
| **A denial is the control working** | The fix is the release path or a scoped, expiring exception | Never widen the identity to `.*` |

![Signed images only](images/0813-cosign-kyverno.svg)

### Secrets from Vault

| Concept | What it means | Remember |
|---|---|---|
| **Seal / unseal** | Vault's data key is encrypted until unsealed (keys or cloud KMS) | `vault-unseal.sh` after every resume; production: auto-unseal |
| **Root token, unseal keys** | Full control of Vault | `~/codekerdos/labs/secrets/` (700/600): never Git, chats, AI tools |
| **KV v2** | Versioned secrets; data at `secret/data/…` | Policies name `secret/data/shop/db`, not `secret/shop/*` |
| **Kubernetes auth** | Service-account token → TokenReview → policy | Role = SA + namespace + `audience=vault` + policy + short TTL |
| **ESO** | `SecretStore` + `ExternalSecret` → a Secret it owns and refreshes | `force-sync` annotation; `deletionPolicy: Retain` |
| **Rotation** | Vault → Secret → database → restart | Zero downtime needs two credentials or dynamic secrets |

![Secrets from Vault](images/0814-vault-eso.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `cosign verify IMG --certificate-identity-regexp '^https://github.com/<you>/ob-shop-k8s/.github/workflows/image.yml@refs/tags/v' --certificate-oidc-issuer https://token.actions.githubusercontent.com` | Verify who signed |
| `cosign verify-attestation IMG --type cyclonedx …` | Verify the SBOM statement |
| `kubectl get imagevalidatingpolicy` · `kubectl get policyreports -n shop` | The policy and what passed or failed |
| `kubectl apply --dry-run=server -f pod.yaml` | Run every admission check, store nothing |
| `vault.sh kv put secret/shop/db -` · `vault.sh policy write NAME - < file.hcl` · `vault.sh write auth/kubernetes/role/shop …` | Vault, with the token on stdin |
| `kubectl annotate externalsecret db-credentials -n shop force-sync="$(date +%s)" --overwrite` | Sync now |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Signing `image:tag` | The signature follows whatever the tag points to later | Sign `image@sha256:…` |
| `cosign verify` with `--certificate-identity-regexp '.*'` | Any GitHub workflow's signature passes | Pin repository, workflow file and ref |
| Enforcing a new policy straight away | Running workloads can't restart | Audit, read reports, then Deny |
| `id-token: write` at workflow level | Every job can mint OIDC tokens | Only on the job that signs |
| Policy on `secret/shop/*` for KV v2 | `403 permission denied` | `secret/data/shop/*` |
| Passwords as command arguments | Visible in `ps` and shell history | stdin: `printf '%s' "$X" \| vault … key=-`, SQL on stdin |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Verify **every** image (mirror, scan and sign third-party images), pin pods to digests, and add SLSA provenance checks.
- Kyverno with 3 replicas and a PodDisruptionBudget; its health is monitored because it fails closed.
- Vault HA with Raft, TLS, auto-unseal with KMS, audit devices shipped to the log platform; or AWS Secrets Manager behind ESO with
  IRSA/Pod Identity.
- Dynamic database credentials; alerts on ESO sync errors; Vault policies as code through review.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: A Policy From a Requirement

```text
Write a Kyverno ImageValidatingPolicy (policies.kyverno.io/v1) for namespace shop: images matching ghcr.io/acme/ob-shop-api*
must be signed with cosign keyless by https://github.com/acme/ob-shop-k8s/.github/workflows/image.yml for tags vX.Y.Z, issuer
https://token.actions.githubusercontent.com. Start in Audit mode. Other images are not affected.
```

**Prove it:** `kubectl apply --dry-run=server` validates the schema; then test with a signed image, an unsigned one and nginx, as
in 0813 Step 5. Read the identity regexp character by character: AIs often leave the dots unescaped, forget the `$`, or match
`refs/heads/*`. Use a made-up organisation in the prompt; never paste your real tokens or kubeconfig.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What does keyless signing remove, and what does it rely on instead?
2. A deploy is blocked by an image policy although the image is signed. What do you check, and what do you not do?
3. Why sign digests rather than tags, and why should pods ideally reference digests too?
4. How does a pod (or ESO) authenticate to Vault on Kubernetes, step by step?
5. Walk through rotating a database password with Vault and ESO. Where can it cause downtime, and how do teams avoid it?
6. Vault is sealed after a node restart. What happened, and how is this handled in production?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Sigstore cosign](https://docs.sigstore.dev/cosign/signing/overview/) · [Kyverno ImageValidatingPolicy](https://kyverno.io/docs/policy-types/image-validating-policy/)
- [Vault on Kubernetes](https://developer.hashicorp.com/vault/docs/deploy/kubernetes/helm) · [Kubernetes auth](https://developer.hashicorp.com/vault/docs/auth/kubernetes) · [External Secrets Operator](https://external-secrets.io/latest/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 53 — **AI Insight and Mini Project 7**: AI proved by tools, then the baseline, a drill, and deleting everything.
