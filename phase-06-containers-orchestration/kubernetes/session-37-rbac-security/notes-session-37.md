# Session Notes — Session 37: Authorization and Security

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 6 · Containers & Orchestration (Kubernetes) | 37 of 40 (9 of 12 in the Kubernetes track) | [0610](0610-rbac-pod-security.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Security in Kubernetes is layered: **authentication** says who you are (certificates, tokens), **RBAC** says what you may do (Roles +
RoleBindings, allow-only), **Pod Security Admission** accepts only hardened pods, the **securityContext** hardens them, and
**NetworkPolicies** decide which pods may talk.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Quiz 36 recap; "everyone is `system:masters`" is the problem |
| 0:10–0:35 | Steps 1–2: `auth whoami`; a 24-hour certificate for Asha via a CSR; her kubeconfig |
| 0:35–0:55 | Step 3: the `developer` Role bound to a group; `auth can-i --as`; Asha deploys but can't read Secrets |
| 0:55–1:10 | Step 4: a ServiceAccount for CI with a 10-minute token |
| 1:10–1:30 | Step 5: the `restricted` Pod Security Standard and a hardened API |
| 1:30–1:45 | Step 6: default-deny and one allow rule, tested |
| 1:45–2:00 | Fix-it: `forbidden … in API group "apps"`; `verify.sh`; Cleanup (shred Asha's key) |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **User / group** | From a certificate's CN / O, or an OIDC token | Kubernetes has no user objects |
| **ServiceAccount** | An identity for programs, per namespace | Short-lived tokens: `kubectl create token` |
| **Role / ClusterRole** | Verbs on resources in API groups | `""` = core; `apps` = Deployments |
| **RoleBinding / ClusterRoleBinding** | Who gets a Role, where | Bind **groups**, not people |
| **Allow-only** | No deny rules; not granted = forbidden | `auth can-i … --as … --as-group …` |
| **Pod Security Admission** | Namespace labels: `privileged` / `baseline` / `restricted` | `enforce`, `warn`, `audit` modes |
| **securityContext** | Non-root, no escalation, drop ALL, seccomp, read-only root | What `restricted` demands (+ read-only by choice) |
| **NetworkPolicy** | Allowed traffic to selected pods | Default-deny first; the CNI enforces it |
| **Certificates can't be revoked** | Only expire | Keep them short; remove the binding to cut access |

![Kubernetes security layers](images/0610-security.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `kubectl auth whoami` | Who the API thinks you are |
| `kubectl auth can-i <verb> <resource>[.group] -n <ns> --as <user> --as-group <g>` | Test permissions by impersonation |
| `kubectl auth can-i --list -n <ns> --as …` | Everything someone may do |
| `openssl req -new -key … -subj "/CN=<user>/O=<group>"` | A certificate request |
| `kubectl certificate approve <csr>` | Sign it |
| `kubectl config set-cluster/-credentials/-context` | Build a kubeconfig |
| `kubectl create token <sa> --duration=10m` | A short-lived ServiceAccount token |
| `kubectl label namespace <ns> pod-security.kubernetes.io/enforce=restricted` | Enforce restricted pods |
| `kubectl api-resources --api-group=apps` | Which group a resource lives in |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| `apiGroups: [""]` for Deployments | `forbidden … in API group "apps"` | `apiGroups: ["apps"]`; check with `api-resources` |
| Granting `secrets` or `*` "to make it work" | Anyone with the Role reads every password | Least privilege, test with `can-i` |
| Long-lived tokens in CI | Leaked forever | Short-lived tokens or OIDC federation |
| Pods mounting tokens they never use | A compromised container can call the API | `automountServiceAccountToken: false` |
| NetworkPolicies on a CNI that ignores them | False sense of safety | Test with a blocked pod |
| Long-lived client certificates | Can't be revoked | Hours, not years |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- OIDC/SSO sign-in (EKS access entries, Okta, Google), groups from the identity provider, no shared admin.
- Policy engines (Kyverno, Gatekeeper) on top of Pod Security: allowed registries, required labels, no `latest`.
- Audit logs on the API server; Secrets encrypted at rest; regular RBAC reviews (who can read Secrets, `exec`, create pods).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Reviewing a Role

```bash
kubectl get role developer -n ob-0610 -o yaml | sed -n '/^rules:/,$p'
```

```text
Review this Kubernetes RBAC Role for least privilege. For each rule, say what it allows, whether anything is broader than a developer needs, and what is missing for "deploy and debug, never read Secrets".
```

**Prove it:** for every claim, run `kubectl auth can-i … --as asha --as-group ob-developers`. Typical AI errors: saying `pods/log`
is covered by `pods`, suggesting `secrets: get` "for debugging", or claiming RBAC supports deny rules.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. How do authentication, authorization and admission differ in Kubernetes?
2. How would you give a new developer access to one namespace only?
3. Role vs ClusterRole, RoleBinding vs ClusterRoleBinding?
4. How should a CI pipeline authenticate to a cluster?
5. What does the `restricted` Pod Security Standard require?
6. How do you isolate an API so only the frontend can call it?
7. Someone's client certificate leaked. What do you do?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Using RBAC authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) · [Certificate signing requests](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) · [Network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 38 — **Cluster administration and production**: upgrade the cluster, drain nodes, backups, quotas.
