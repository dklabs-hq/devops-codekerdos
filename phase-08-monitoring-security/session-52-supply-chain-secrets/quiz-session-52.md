# Quiz — Session 52: Supply Chain and Secrets

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What makes cosign's signing in lab 0813 "keyless"?

- **A.** The job's OIDC identity gets a short-lived certificate from Fulcio, and the signature is recorded in Rekor
- **B.** The private key is stored as a GitHub secret, so nobody on the team ever sees it
- **C.** cosign signs with the GitHub token, which GHCR then checks when the image is pulled
- **D.** Nothing is signed: the image's digest alone proves where it came from

### Q2 · Recall

Why does `image.yml` sign `${{ steps.meta.outputs.image }}@${{ steps.push.outputs.digest }}` and not the tag?

- **A.** cosign can't read tags from GHCR, only digests from the build step
- **B.** A tag can be moved to other content; the digest **is** the content
- **C.** Digests are shorter, so the Rekor entry costs less to store
- **D.** Kyverno ignores tags entirely and only looks at digests in pod specs

### Q3 · Apply

Which `cosign verify` call actually proves that **your** release workflow signed `4.1.2`?

- **A.** `cosign verify "$IMG:4.1.2" --certificate-identity-regexp '.*' --certificate-oidc-issuer https://token.actions.githubusercontent.com`
- **B.** `cosign verify "$IMG:4.1.2"` with no options, which checks every known identity
- **C.** `cosign verify "$IMG:4.1.2" --certificate-identity-regexp "^https://github.com/$GHUSER/" --certificate-oidc-issuer https://accounts.google.com`
- **D.** `cosign verify "$IMG:4.1.2" --certificate-identity-regexp "^https://github.com/$GHUSER/ob-shop-k8s/.github/workflows/image.yml@refs/tags/v" --certificate-oidc-issuer https://token.actions.githubusercontent.com`

### Q4 · Apply

You apply the image policy for the first time. Why `validationActions: [Audit]` before `[Deny]`?

- **A.** Kyverno only accepts Deny after a policy has run in Audit for 24 hours
- **B.** Audit mode verifies signatures faster because it skips Rekor
- **C.** To see in PolicyReports what **would** be refused (4.1.1 failed) before anything is blocked
- **D.** Audit mode applies the policy to every namespace first, then Deny narrows it

### Q5 · Analyse

Ravi's hand-run build on `main` is signed by `…/image.yml@refs/heads/main`, and Kyverno refuses it. What is the right response?

- **A.** Change `subjectRegExp` to `.*`, since the issuer is still GitHub and that's enough
- **B.** Disable the policy for an hour, deploy, then enable it again
- **C.** Re-sign the image on a laptop with a long-lived key so the identity no longer matters
- **D.** Keep the policy; ship the fix as a tagged release (or a scoped, expiring exception)

### Q6 · Recall

What does `failurePolicy: Fail` mean for the image policy?

- **A.** A pod is refused if Kyverno can't answer (down or timed out): the policy fails closed
- **B.** A failed signature check is only logged, never enforced
- **C.** Kyverno deletes running pods whose images fail the check
- **D.** Helm upgrades fail if the chart has no policy annotations

### Q7 · Recall

After the nightly pause, `vault-0` is `0/1 Running` and the ExternalSecret shows a connection error. What happened?

- **A.** The PVC was deleted with the node, so Vault lost its data
- **B.** Vault started **sealed**: its data key stays encrypted until it is unsealed
- **C.** The root token expired after 24 hours and must be generated again
- **D.** The NetworkPolicy only allows Vault traffic during working hours

### Q8 · Analyse

Ravi rewrote the policy as `path "secret/shop/*" { capabilities = ["read"] }`. ESO now gets `403`. Why?

- **A.** Vault policies don't support wildcards like `*` at the end of a path
- **B.** The role's TTL is too short to read a secret from KV
- **C.** ESO reads through a ClusterSecretStore, which needs a different policy syntax
- **D.** KV v2 serves the data at `secret/data/shop/db`, which `secret/shop/*` doesn't match

### Q9 · Apply

Which Vault Kubernetes-auth role gives **only** ESO's `shop-secrets` service account read access to the database secret?

- **A.** `bound_service_account_names=* bound_service_account_namespaces=shop token_policies=shop-db-read`
- **B.** `bound_service_account_names=shop-secrets bound_service_account_namespaces=shop audience=vault token_policies=shop-db-read token_ttl=15m`
- **C.** `bound_service_account_names=shop-secrets bound_service_account_namespaces=* token_policies=root`
- **D.** `bound_service_account_names=default bound_service_account_namespaces=shop token_policies=shop-db-read token_ttl=768h`

### Q10 · Analyse

In 0814 Step 4 you rotated the password. Why are `shop-db` **and** `shop-api` restarted at the end?

- **A.** ESO only updates a Secret after the pods that use it have been deleted
- **B.** PostgreSQL forgets the new password unless its pod restarts within a minute
- **C.** Environment variables are read at start, so both pods must start again to carry the new value
- **D.** Kyverno re-verifies image signatures only when pods restart, and rotation needs that
