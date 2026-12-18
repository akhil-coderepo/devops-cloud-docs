# Kong Gateway Interview Questions (Scenario-Based)

Senior API-edge bank. OSS install stays in [README.md](./README.md). Kong is the gateway in front of services. It is not the service mesh dataplane unless you deliberately deploy one, and it is not the EKS ALB.

---

## A. Where it sits

**S1. Draw the path for a mobile client calling payments.**  
**A:** Client → DNS → load balancer → Kong proxy port (8000/8443) → route match → plugin chain → upstream target. The Admin API (8001) is not on that path and must not be reachable from the internet. Kubernetes may put an ALB in front of the Kong proxy. That ALB is not a substitute for routes and plugins.

**S2. DB-less versus Postgres mode.**  
**A:** DB-less loads `kong.yml` (or deck sync) and has no Admin API writes to a database. Good for GitOps. Postgres mode stores routes and plugins in the database and is what you use when the Admin API is the control plane. Don’t point two modes at one mental model. A DB-less reload that fails validation leaves the previous config or fails the container; know which version you run.

**S3. Someone published the Admin API on a public load balancer.**  
**A:** Treat it as a full compromise. Anyone who can POST a route can intercept traffic. Lock the admin listener to a private network, put RBAC in front if you are on Enterprise, and rotate any credentials that were configured through that API.

**S4. Kong versus the AWS ALB versus the Kubernetes Ingress.**  
**A:** The ALB terminates client TLS at the edge and forwards. Kong authenticates, rate-limits, transforms, and routes to upstreams. You can run Kong behind the ALB. Replacing Kong with only an ALB drops the plugin chain. The Kong Ingress Controller is how Kubernetes Ingress or Gateway API becomes Kong routes. Don’t configure the same route in the Admin API and in an Ingress and expect one owner.

---

## B. Routes, services, upstreams

**S5. A request returns 404 from Kong and the app never logs it.**  
**A:** No route matched host, path, method, or header. Kong answered. Check route priority and regex versus prefix. A more specific route that was added later may not win if regex priority is wrong. The upstream being healthy does not matter if the route missed.

**S6. Kong returns 502 and the app logs nothing.**  
**A:** Kong matched a route and could not get a valid response from the upstream: wrong port, DNS to a dead Service, connect timeout, or TLS handshake to the pod failed. 503 is often “no healthy target.” 504 is a read timeout after connect. Read the Kong error log for the upstream address it actually used.

**S7. All traffic goes to one pod.**  
**A:** The upstream has one target, or DNS resolved once and cached a single IP, or the ring-balancer hash key is constant. For Kubernetes, the upstream should track Service endpoints and health. A target that is always the ClusterIP is fine only if kube-proxy then balances. Confirm you did not pin a pod IP.

**S8. Health checks marked every target unhealthy and the route is down.**  
**A:** Active health checks hit a path the app does not serve, or the success code does not match. Passive health checks tripped on a burst of 500s and ejected the pool. Fix the probe path before you disable health checks. Disabling them hides a dead upstream.

**S9. Strip-path is on and the app receives `/` instead of `/payments/v1/...`.**  
**A:** That is what strip-path does. The app must be mounted at root or you turn strip off and teach the app the prefix. Don’t “fix” it in a request-transformer plugin until you know which team owns the path.

**S10. Two routes match and the wrong plugin runs.**  
**A:** Regex priority and route specificity decide the winner. Plugins are bound to the route, service, or global scope. A global key-auth plugin now protects a health route that must stay open. Scope plugins to the route. Don’t use global because it was faster to click.

---

## C. Auth, rate limit, and plugins

**S11. Key-auth was added and mobile clients all get 401.**  
**A:** The header or query key is missing, the consumer credential was created on the wrong consumer, or a different Kong (another environment) issued the key. 401 is Kong, before the upstream. Confirm with a direct call that bypasses Kong only as a test, then fix the credential. Don’t remove auth to go green.

**S12. JWT plugin accepts a token from the wrong issuer.**  
**A:** The plugin is not pinned to the identity provider’s issuer and JWKS, or `claims_to_verify` does not include `exp` and `iss`. Pin Keycloak or Cognito. A plugin that only checks a signature against a shared secret you copied into Git is not an IdP integration.

**S13. Rate limiting is per Kong node, so the real limit is N times the fleet.**  
**A:** The default counter is local memory. Three nodes means about three times the configured limit. Use a shared Redis policy when the limit must be global. Know which one you configured before you promise a contract of 100 requests per minute.

**S14. A plugin throws and every request is 500.**  
**A:** Plugin order runs before the upstream. A bad custom plugin or a required config value crashes the phase. Check `nginx` error logs. Remove or fix the plugin. A plugin set to run on every route is a platform outage, not an app outage.

**S15. You need to prove which service version answered.**  
**A:** Correlation-id plugin on the way in, and the id forwarded to the upstream and to logs. Without it, the ALB log, Kong log, and app log cannot be joined. Put the header on the route before the incident.

---

## D. GitOps and Kubernetes

**S16. Someone clicked a route in the Admin UI and the next deck sync deleted it.**  
**A:** decK (or the ingress controller) is the source of truth and the UI edit was drift. Either stop UI writes or export and commit them. DB-less plus Git is the cleaner story: a PR changes `kong.yml`, CI validates, Kong reloads.

**S17. `deck sync` dry-run shows it will delete half the routes.**  
**A:** The state file is incomplete or pointed at the wrong workspace or control plane. Do not sync. Diff against the live dump. A partial file plus sync is a production delete. Same class of bug as Argo CD prune with an incomplete Git tree.

**S18. The Kong Ingress Controller and a hand-written Service upstream disagree.**  
**A:** Two owners. Either the controller builds upstreams from Kubernetes Services or you manage upstreams in decK. Dual writes flap. Pick the controller if routes live next to the apps, or decK if the gateway team owns all routes in one repo.

**S19. The controller cannot read Ingresses in another namespace.**  
**A:** RBAC on the controller ServiceAccount, or an Ingress class it does not watch. This is the same failure as an ALB controller ignoring an Ingress without `ingressClassName`. Check controller logs for the Ingress name before you rewrite the route by hand.

---

## E. TLS and production

**S20. TLS terminates at the ALB and again at Kong and the app sees HTTP.**  
**A:** Decide the hop that terminates. Double TLS is valid and costs CPU. The app should not assume scheme from the socket; use `X-Forwarded-Proto` only if Kong and the ALB are configured to set it and the app trusts only them. A client-supplied forwarded proto is spoofable if you do not overwrite it at the edge.

**S21. Certificates expired on the proxy listener.**  
**A:** Kong serves the cert you configured on the route or as the default. Rotate the secret and reload. ALB ACM certs are a different store. If the browser error is at the ALB, Kong never saw the request. Check which hop presented the expired cert.

**S22. Upstream TLS verification is off “because pods use a private CA.”**  
**A:** Add the CA and turn verification on. Disabling it accepts any certificate, which is a silent man-in-the-middle inside the cluster. Private CA is a reason to configure trust, not to disable it.

**S23. Close it.**  
**A:** Kong matches a route, runs a scoped plugin chain, and load-balances to a healthy upstream. Admin API stays private. Config is Git (deck or Ingress), not clicks. Rate limits that must be global use a shared store. 401 is auth, 404 is no route, 502/503/504 are upstream reachability and health. The ALB in front of Kong is just the entrance.
