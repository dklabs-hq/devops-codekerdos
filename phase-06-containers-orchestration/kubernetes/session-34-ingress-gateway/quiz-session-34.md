# Quiz — Session 34: Ingress with Traefik, and Gateway API

| Questions | Time | Pass mark | Format |
|---|---|---|---|
| 10 | 15 minutes | 7 / 10 | One correct answer per question · closed book, on your own, without AI · scenario questions use what you did in the labs |

━━━━━━━━━━━━━━━━━━━━━━━━━━

### Q1 · Recall

Why did the labs use Traefik instead of the community **ingress-nginx** controller?

- **A.** ingress-nginx doesn't support path-based routing
- **B.** ingress-nginx was retired in March 2026: no more releases or security fixes
- **C.** Traefik is built into Kubernetes
- **D.** ingress-nginx only runs on Google Cloud

### Q2 · Apply

An Ingress rule routes `api.orbitbazaar.test` to the api Service. That name isn't in public DNS. How do you test the rule from your
laptop?

- **A.** `curl http://api.orbitbazaar.test/api/info`
- **B.** `kubectl port-forward svc/api 8080:8080`
- **C.** `nslookup api.orbitbazaar.test $LB`
- **D.** `curl -H "Host: api.orbitbazaar.test" http://$LB/api/info`

### Q3 · Recall

In Gateway API, which object does an **application team** usually own and edit?

- **A.** HTTPRoute
- **B.** GatewayClass
- **C.** Gateway
- **D.** The CRDs

### Q4 · Analyse

A new HTTPRoute shows `Accepted=False NoMatchingParent`, and requests get Traefik's `404 page not found`. What's the most likely cause?

- **A.** The backend Service has no endpoints
- **B.** Traefik is out of memory
- **C.** Its `parentRefs` names a Gateway listener (`sectionName`) that doesn't exist
- **D.** The route's hostname is too long

### Q5 · Apply

You want exactly 10 % of `/api` requests on `shop.orbitbazaar.test` to go to `api-v3`. How?

- **A.** Scale `api-v3` to 1 pod and `api` to 9
- **B.** An annotation `traefik.canary: "10"` on the Service
- **C.** Two Ingresses for the same host
- **D.** One HTTPRoute rule with `backendRefs` `api` weight 90 and `api-v3` weight 10

### Q6 · Recall

Why did you run `kubectl apply --server-side -f …/standard-install.yaml` before installing Traefik?

- **A.** It upgrades kubectl
- **B.** Gateway API objects aren't built into Kubernetes: their CRDs must be installed first (v1.7.1, the version Traefik 3.8 uses)
- **C.** It installs Traefik's dashboard
- **D.** It removes ingress-nginx

### Q7 · Analyse

`kubectl apply -f httproute-deals.yaml` printed `httproute.gateway.networking.k8s.io/deals created`, yet the route doesn't work. Why
didn't `apply` warn you?

- **A.** `apply` never validates anything
- **B.** The API server was down
- **C.** The API server only checks that the object is valid; whether it can attach is decided later by the controller and reported in
  the route's status
- **D.** HTTPRoutes are applied asynchronously by Helm

### Q8 · Recall

What does an **IngressClass** decide?

- **A.** Which controller handles an Ingress
- **B.** Which namespaces may create Ingresses
- **C.** The TLS certificate
- **D.** The load balancer's size

### Q9 · Apply

Which command installs (or upgrades) Traefik reproducibly, with your settings from Git?

- **A.** `helm install traefik traefik/traefik`
- **B.** `kubectl apply -f https://traefik.io/latest.yaml`
- **C.** `helm upgrade traefik --set everything=true`
- **D.** `helm upgrade --install traefik traefik/traefik --version 43.4.0 -n traefik --create-namespace -f platform/traefik-values.yaml`

### Q10 · Recall

An HTTPRoute has a rule matching path `/api`, and another matching path `/api` **and** the header `X-Api-Version: 2`. A request to
`/api/info` with that header arrives. Which rule wins?

- **A.** The first one in the file
- **B.** The more specific one (path and header)
- **C.** Both: the request is duplicated
- **D.** Neither: it's rejected as ambiguous
