# Session Notes — Session 31: Services and Cluster Networking

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 6 · Containers & Orchestration (Kubernetes) | 31 of 40 (3 of 12 in the Kubernetes track) | [0603](0603-services-networking.md) | 12 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Pods come and go, so clients use a **Service**: a stable name and virtual IP in front of the ready pods its selector matches,
**ClusterIP** inside the cluster, **NodePort** on every node, **LoadBalancer** through a cloud load balancer, all found by name through
**CoreDNS** and routed by the **CNI**.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (2 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Quiz 30 recap; why pod IPs can't be used directly |
| 0:10–0:30 | Step 1: ClusterIP Service, EndpointSlices, DNS and load spreading from a client pod |
| 0:30–0:50 | Step 2: the web tier talks to the API by name (ConfigMap-mounted nginx config) |
| 0:50–1:05 | Step 3: NodePort and the node security group |
| 1:05–1:25 | Step 4: a LoadBalancer Service → a real AWS NLB, restricted to your IP |
| 1:25–1:35 | Step 5: pod IPs, Service IPs, cross-node traffic, Cilium |
| 1:35–1:55 | Fix-it: 502 Bad Gateway, a Service with no endpoints |
| 1:55–2:00 | `verify.sh` **before** the Cleanup (it checks the NLB); delete the namespace |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

| Concept | What it means | Remember |
|---|---|---|
| **ClusterIP** | Virtual IP + DNS name, inside the cluster only | The default type |
| **NodePort** | A port (30000–32767) on **every** node | The node security group decides who reaches it |
| **LoadBalancer** | NodePort + a cloud load balancer created by the cloud controller | One per Service: costs money |
| **Headless** (`clusterIP: None`) | DNS returns the pods' IPs | For StatefulSets |
| **EndpointSlice** | The live list of ready pod IPs behind a Service | Empty = selector matches no ready pod |
| `port` / `targetPort` / `nodePort` | Clients' port / pods' port (name it) / node's port | `targetPort: http` |
| **CoreDNS** | `api`, `api.<ns>`, `api.<ns>.svc.cluster.local` | Search domains in `/etc/resolv.conf` |
| **Pod network** | Every pod gets an IP; pods reach each other across nodes without NAT | Cilium |

![Services](images/0603-services.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `kubectl get svc,endpointslices -n <ns>` | Services and their live endpoints |
| `kubectl describe svc <s>` | Selector, ports, endpoints |
| `kubectl run client --rm -i --restart=Never --image=busybox:1.37 -- sh -c '…'` | A throw-away client pod |
| `nslookup <svc>` · `wget -qO- http://<svc>:<port>/` | DNS and HTTP from inside the cluster |
| `kubectl create configmap <c> --from-file=… --dry-run=client -o yaml` | A ConfigMap from files, as YAML |
| `kubectl get --raw /api/v1/namespaces/<ns>/services/<svc>:<port>/proxy/<path>` | HTTP to a Service through the API server |
| `aws ec2 authorize-/revoke-security-group-ingress …` | Open and close a port for your IP |
| `aws elbv2 describe-load-balancers` | What the cloud controller created |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Changing a Service's selector without changing the pods | No endpoints, clients get errors (502 through nginx) | Check `endpointslices` first when "the Service doesn't work" |
| A LoadBalancer per Service | Many load balancers, many bills | One ingress controller / gateway (lab 0606) |
| `loadBalancerSourceRanges` forgotten | The app is open to the world | Restrict it, or put auth and TLS in front |
| Hard-coding pod IPs | Breaks at the next restart | Service names |
| Opening NodePorts in the security group and forgetting them | Invisible to kops, open forever | Remove them again |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- On AWS, the **AWS Load Balancer Controller** creates ALBs/NLBs with IP targets, TLS from ACM and WAF.
- Internal Services stay ClusterIP, protected by NetworkPolicies (lab 0610).
- `externalTrafficPolicy: Local` keeps clients' real IPs when needed.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Explaining a Broken Service

Give an AI tool the **objects**, not the cluster: the Service and the pods' labels.

```bash
kubectl get svc api -n ob-0603 -o yaml | grep -A6 -E '^spec:|selector:' > /tmp/svc.txt
kubectl get pods -n ob-0603 --show-labels >> /tmp/svc.txt
cat /tmp/svc.txt
```

```text
This Kubernetes Service has no endpoints. Using only the YAML and labels below, explain why, and give the one-line fix.
```

**Prove it:** the answer must point at the selector vs the pods' labels (the Fix-it). Apply the fix and check
`kubectl get endpointslices`. Typical AI errors: blaming kube-proxy, DNS or the port when the labels already explain it.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. Explain ClusterIP, NodePort and LoadBalancer, and when you'd use each.
2. How does a pod find a Service by name?
3. What is an EndpointSlice, and how does it relate to readiness?
4. A Service exists but requests fail. How do you troubleshoot it?
5. What's a headless Service for?
6. How does traffic from a pod on node 1 reach a pod on node 2?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Service](https://kubernetes.io/docs/concepts/services-networking/service/) · [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Debug Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 32 — **Configuration and health**: ConfigMaps, Secrets, probes, requests and limits.
