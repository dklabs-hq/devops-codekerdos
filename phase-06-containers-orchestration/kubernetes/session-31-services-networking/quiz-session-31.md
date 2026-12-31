# Quiz — Session 31: Services and Cluster Networking

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

What type does a Service get if you don't set `type`?

- **A.** NodePort
- **B.** ClusterIP
- **C.** LoadBalancer
- **D.** Headless

### Q2 · Apply

A pod in namespace `ob-0603` must call the Service `api` (port 8080) in namespace `ob-0604`. Which URL works?

- **A.** `http://api:8080`
- **B.** `http://api.default:8080`
- **C.** `http://api.ob-0604:8080`
- **D.** `http://ob-0604.api:8080`

### Q3 · Recall

In a Service, what is `targetPort`?

- **A.** The port on the **pods** that traffic is sent to
- **B.** The port clients use to reach the Service
- **C.** The port opened on every node
- **D.** The load balancer's port

### Q4 · Analyse

The storefront loads, but every `/api/…` call returns `502 Bad Gateway`. The api pods are Running and ready. `kubectl get
endpointslices -l kubernetes.io/service-name=api` shows no addresses. What's the most likely cause?

- **A.** CoreDNS is down
- **B.** The api pods have no readiness probe
- **C.** The cluster has run out of IP addresses
- **D.** The api Service's selector doesn't match the api pods' labels

### Q5 · Apply

How did you make the `web-lb` load balancer accept traffic only from your IP?

- **A.** An annotation `aws-load-balancer-internal: "true"`
- **B.** `spec.loadBalancerSourceRanges: [<your-ip>/32]`
- **C.** A NetworkPolicy in the namespace
- **D.** A NodePort instead of a LoadBalancer

### Q6 · Recall

In lab 0603, why did `curl http://<node-public-ip>:30080/` time out at first?

- **A.** NodePorts only work from inside the cluster
- **B.** The web pods weren't ready
- **C.** The nodes' security group didn't allow port 30080 from the internet
- **D.** kube-proxy was disabled

### Q7 · Analyse

You run `nslookup api-headless` from a client pod, where `api-headless` is a Service with `clusterIP: None` in front of 3 ready pods.
What does it return?

- **A.** One virtual IP
- **B.** `NXDOMAIN`
- **C.** The node IPs
- **D.** The three pods' own IPs

### Q8 · Recall

Who created the AWS Network Load Balancer for the `web-lb` Service?

- **A.** The cloud controller manager running in the cluster
- **B.** kops, during `kops update cluster`
- **C.** The kubelet on each node
- **D.** You, in the EC2 console

### Q9 · Apply

Which object do you read to see exactly which pod IPs a Service is sending traffic to right now?

- **A.** The Deployment
- **B.** The Service's EndpointSlice(s)
- **C.** The Service's `status`
- **D.** The node's `Allocatable`

### Q10 · Recall

Why do the labs name the container port (`name: http`) and use `targetPort: http` in the Service?

- **A.** Kubernetes requires named ports for HTTP
- **B.** Named ports are faster
- **C.** The port number in the image can change without editing the Service
- **D.** It makes the Service public
