# Quiz — Session 29: Cluster Setup with kops

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Which component stores the whole state of a Kubernetes cluster?

- **A.** The scheduler
- **B.** The kubelet
- **C.** etcd
- **D.** The CNI plugin

### Q2 · Recall

In lab 0601, what did `kops create cluster` (without `--yes`) do?

- **A.** Started the EC2 instances and the load balancer
- **B.** Wrote the cluster's definition to the S3 state store; nothing was built in AWS yet
- **C.** Installed kubectl and wrote your kubeconfig
- **D.** Checked that all nodes were Ready

### Q3 · Apply

Working from a café, every `kubectl` command ends with `Unable to connect to the server: dial tcp …:443: i/o timeout`. The cluster is
fine for everyone else. What do you do?

- **A.** Delete `~/.kube/config` and run `kops export kubeconfig`
- **B.** Recreate the cluster
- **C.** Set `kubernetesApiAccess` to `0.0.0.0/0` so it works anywhere
- **D.** Run `~/codekerdos/labs/k8s-myip.sh` so the API accepts your current IP

### Q4 · Recall

Why is the kops state store bucket private, versioned and encrypted?

- **A.** It holds the cluster's spec and its certificates and keys: anyone who can read it can become cluster admin, and versions let
  you recover a bad change
- **B.** S3 refuses to store files bigger than 5 MB otherwise
- **C.** kops only works with public buckets in other regions
- **D.** Versioning makes the cluster boot faster

### Q5 · Analyse

On Monday morning, `kubectl get pods` fails with `error: You must be logged in to the server (Unauthorized)`. On Friday it worked.
What's the most likely cause?

- **A.** The cluster was deleted over the weekend
- **B.** Your 24-hour admin certificate expired; run `k8s-login.sh`
- **C.** Your IP changed
- **D.** etcd lost its data

### Q6 · Apply

Why did you run `kops edit instancegroup nodes-ap-south-1a --set spec.cpuCredits=standard`?

- **A.** To give the nodes more memory
- **B.** To make the nodes free forever
- **C.** To let pods use more than 100 % CPU
- **D.** So the `t3` nodes can't run up extra charges by borrowing CPU (`unlimited` mode); they slow down instead

### Q7 · Recall

Which component runs on **every** node and starts the pods' containers?

- **A.** The kubelet
- **B.** The controller manager
- **C.** The API server
- **D.** etcd-manager

### Q8 · Analyse

You terminate one worker node's EC2 instance in the console. What happens?

- **A.** The cluster stops until you run `kops update cluster --yes`
- **B.** Nothing: the node is gone until you add one by hand
- **C.** The instance group's Auto Scaling group starts a replacement, which installs Kubernetes and joins the cluster by itself
- **D.** kops deletes the whole cluster to keep it consistent

### Q9 · Apply

How did kops get AWS credentials in lab 0601, without any access keys?

- **A.** From a file `~/.aws/credentials` you created with `aws configure`
- **B.** `source k8s-env.sh` ran `aws configure export-credentials`, turning your `aws login` session into temporary environment
  variables in that terminal
- **C.** From the EC2 instance profile of your laptop
- **D.** kops asks for your AWS console password

### Q10 · Recall

Which kubectl versions may you use with a cluster whose API server runs 1.37?

- **A.** Exactly 1.37.0
- **B.** Any version, kubectl is backwards compatible forever
- **C.** Only versions newer than the cluster
- **D.** 1.36, 1.37 or 1.38 (one minor version either side)
