# Quiz — Session 37: Authorization and Security

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

A client certificate's subject is `CN=asha, O=ob-developers`. How does Kubernetes read it?

- **A.** User `ob-developers`, group `asha`
- **B.** Namespace `asha`, user `ob-developers`
- **C.** User `asha`, in the group `ob-developers`
- **D.** A ServiceAccount named `asha`

### Q2 · Apply

As an admin, how do you check what Asha (group `ob-developers`) may do in `ob-0610`, without her credentials?

- **A.** `kubectl auth can-i --list -n ob-0610 --as asha --as-group ob-developers`
- **B.** `kubectl get rolebindings -A`
- **C.** Ask her to send you her kubeconfig
- **D.** `kubectl describe user asha`

### Q3 · Analyse

`kubectl patch deployment api` as `release-bot` fails: `cannot patch resource "deployments" in API group "apps"`. Its Role has
`apiGroups: [""]`, `resources: ["deployments"]`, `verbs: ["patch"]`. Why?

- **A.** ServiceAccounts can never patch Deployments
- **B.** Deployments are in the `apps` API group; `""` is the core group, so the rule never matches
- **C.** The RoleBinding needs `kind: User`
- **D.** `patch` must be written `PATCH`

### Q4 · Recall

How do you **deny** a specific action with RBAC?

- **A.** A rule with `effect: Deny`
- **B.** A ClusterRole named `deny`
- **C.** A RoleBinding with `deny: true`
- **D.** You can't: RBAC only allows. Anything not granted is forbidden

### Q5 · Apply

A pipeline needs to update one Deployment. How should it get a token?

- **A.** Your admin certificate, stored as a CI secret
- **B.** A token Secret that never expires
- **C.** A dedicated ServiceAccount with a minimal Role, and `kubectl create token <sa> --duration=10m` per run (or OIDC federation)
- **D.** The `default` ServiceAccount's token

### Q6 · Recall

How do you make a namespace accept only pods that meet the **restricted** Pod Security Standard?

- **A.** Label the namespace `pod-security.kubernetes.io/enforce=restricted`
- **B.** Create a ClusterRole named `restricted`
- **C.** Add `securityContext: restricted: true` to every pod
- **D.** Install a NetworkPolicy

### Q7 · Analyse

In a `restricted` namespace, you apply a Deployment; it shows `0/2` and the ReplicaSet has `FailedCreate` events. What's the cause?

- **A.** The image doesn't exist
- **B.** The namespace has a quota
- **C.** The nodes are full
- **D.** The pod template lacks required security settings (`runAsNonRoot`, `allowPrivilegeEscalation: false`, dropped capabilities,
  seccomp), so admission rejects the pods

### Q8 · Recall

What does a NetworkPolicy with `podSelector: {}` and `policyTypes: ["Ingress"]` and no `ingress` rules do?

- **A.** Allows all traffic to every pod
- **B.** Selects every pod in the namespace and allows no incoming traffic to them
- **C.** Applies only to pods without labels
- **D.** Blocks outgoing traffic only

### Q9 · Apply

Asha leaves the team today. Her client certificate is valid for 24 hours. What cuts her access immediately?

- **A.** Deleting the CSR object
- **B.** Rotating the cluster's CA tonight
- **C.** Removing her from the RoleBinding (or deleting the binding): her certificate still authenticates until it expires, but grants
  nothing
- **D.** Deleting her kubeconfig from your laptop

### Q10 · Recall

Who enforces NetworkPolicies in your cluster?

- **A.** The CNI plugin (Cilium)
- **B.** The API server
- **C.** kube-scheduler
- **D.** The AWS security groups
