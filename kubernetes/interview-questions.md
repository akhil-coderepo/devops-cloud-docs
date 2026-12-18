# Kubernetes + EKS Interview Questions (Scenario-Based)

Hard AWS DevOps bank. Kubernetes and EKS are one topic. No install walkthrough.

---

## A. Workloads

**S1. Deployment shows 3/3 ready, users still get 502s.**  
**A:** Ready is not “serving the right thing.” Check Service selector vs pod labels, targetPort vs containerPort, endpoints (`kubectl get endpoints`), Ingress backend, app listening on `0.0.0.0` not localhost, and whether a new ReplicaSet is ready while the old one was the one the Service still matched.

**S2. Rollout stuck at 1/3, old pods still taking traffic.**  
**A:** `kubectl rollout status` / `describe` the new ReplicaSet. Usual causes: failing readiness probe, ImagePullBackOff, insufficient CPU/memory, PDB blocking eviction, or `maxUnavailable: 0` with a probe that never passes. Fix the new pods; don’t scale the old ReplicaSet by hand as the permanent fix.

**S3. `kubectl delete pod` “fixes” a crash every few minutes.**  
**A:** That only restarts the symptom. Read previous logs (`--previous`), exit code, OOMKilled vs probe failure vs config error. If the Deployment recreates the same bad spec, deleting pods will loop forever.

**S4. Two containers in one pod, only one should restart on failure.**  
**A:** They share the pod lifecycle. A crash of an essential container restarts the pod (restartPolicy). Sidecars still share network/volumes. If they must fail independently, they are separate pods.

**S5. Team uses a bare Pod YAML in prod.**  
**A:** No self-heal, no rolling update, no replica control. Production workloads are Deployments (or StatefulSets/DaemonSets/Jobs). A bare Pod is for debugging.

**S6. StatefulSet for a stateless API “because we want stable names.”**  
**A:** Stable network identity and ordered disks are for stateful data. Stateless APIs belong on a Deployment. Stable names are not a reason to take on ordered rollouts and PVC coupling.

---

## B. Services, Ingress, probes

**S7. ClusterIP Service exists, endpoints are empty.**  
**A:** Selector does not match pod labels, pods are not Ready, or they are in another namespace. Service and pods must share a namespace. Readiness false removes the pod from endpoints even if the process is up.

**S8. App works on `kubectl port-forward`, fails through the Service.**  
**A:** Port-forward hits the container port directly. The Service may target the wrong port, or readiness is failing so endpoints stay empty. Compare `targetPort` with the port the process binds.

**S9. Readiness vs liveness vs startup — you killed healthy pods.**  
**A:** Liveness failure restarts the container. Use it only for deadlocks, not for dependency blips. Readiness removes traffic without restart. Startup protects slow boots so liveness does not kill the process before it listens.

**S10. Liveness HTTP probe hits a path that checks the database.**  
**A:** A database blip restarts every replica together. Liveness should be “process is stuck.” Dependency health belongs on readiness (or a separate circuit breaker), with a cautious failureThreshold.

**S11. Ingress returns 404, Service curl inside the cluster works.**  
**A:** Host/path rules don’t match, Ingress class is wrong, or the controller is not watching that namespace. On EKS, the ALB Ingress Controller (AWS Load Balancer Controller) ignores Ingresses without `ingressClassName: alb` (or the matching annotation) and without a healthy target group.

**S12. ALB target group is unhealthy, pods are Ready.**  
**A:** ALB health checks are separate from kube probes. Path, port, success codes, and security groups must allow the ALB subnets to the node or pod port. IP target type needs the pod SG (or node SG) to allow the ALB. Instance target type health-checks NodePort on the node.

**S13. Need internal-only traffic on EKS.**  
**A:** Internal ALB (`scheme: internal`) in private subnets, or keep ClusterIP and enter through a mesh/VPN. A public ALB plus “security through an obscure hostname” is not internal.

**S14. WebSocket or long request dies at 60s behind ALB.**  
**A:** Idle timeout on the ALB and the app must both be raised. Ingress annotation `idle_timeout.timeout_seconds`. Also check target group stickiness if the protocol needs it.

---

## C. Requests, limits, HPA, VPA

**S15. Node has free CPU in `kubectl top`, new pods stay Pending.**  
**A:** Scheduling uses **requests**, not usage. A pod requesting 2 CPU will not land on a node that has 2 CPU already requested even if usage is near zero. Check `kubectl describe pod` for `Insufficient cpu/memory`.

**S16. Limits set, requests omitted.**  
**A:** If you set a limit and no request, Kubernetes sets the request equal to the limit (QoS Guaranteed for that resource). That packs the node as if the app always uses the ceiling. Set requests to the real steady need and limits to the burst ceiling.

**S17. CPU throttling, no OOM, latency spikes.**  
**A:** CPU limit causes throttle (`container_cpu_cfs_throttled_seconds_total`), not kills. Either raise the limit or drop it and rely on requests plus a fair node. Memory limit is what OOMKills.

**S18. HPA stays at min replicas while CPU looks high on the dashboard.**  
**A:** HPA scales on the metric it is configured for, usually utilization vs **request**. No requests means the percentage is meaningless and HPA may not scale. Also check metrics-server (or the custom metrics adapter), the scale target, and cooldown/behavior windows.

**S19. HPA and Cluster Autoscaler both “should scale” but replicas never rise and nodes never join.**  
**A:** HPA adds pods. Those pods Pending with Insufficient cpu/memory are what Cluster Autoscaler reacts to. If requests are tiny, pods schedule on existing nodes and CA does nothing. If the pending pod cannot fit the instance type (request larger than the node), CA will not scale either — it marks the pod unschedulable.

**S20. VPA and HPA both on CPU for the same Deployment.**  
**A:** They fight. VPA changes requests, which changes HPA’s utilization math. Use HPA for replica count and VPA in recommendation (or off) for that resource, or split metrics (HPA on QPS, VPA on memory) only with a clear owner.

**S21. Burst traffic, HPA reacts too late.**  
**A:** CPU HPA is lagging. For request-driven apps, scale on ALB/RPS or a custom metric, lower stabilizationWindow for scale-up, and keep a higher minReplicas for the known peak. Scaling from zero pods cannot serve the first spike.

---

## D. Config, Secrets, namespaces, RBAC

**S22. ConfigMap updated, app still uses old values.**  
**A:** Env vars from a ConfigMap are snapshotted at container start. A volume mount can update, but the process must reload. Roll the Deployment (`kubectl rollout restart`) after config changes that are injected as env.

**S23. Secret in a manifest in Git.**  
**A:** Treat it as compromised. Rotate the credential, remove it from Git history if it was a real secret, and move to External Secrets / Secrets Manager / SSM with IRSA. Kubernetes Secrets are base64, not encryption, unless encryption at rest is on etcd (EKS supports KMS encryption for secrets).

**S24. Pod in `payments` cannot read a ConfigMap in `platform`.**  
**A:** ConfigMaps and Secrets are namespaced. You cannot mount another namespace’s object. Copy, replicate with a controller, or put shared config in a place the workload is allowed to read (and prefer not to share prod secrets across namespaces).

**S25. Developer can `get pods` in `dev` and, from the same kubeconfig, delete prod Deployments.**  
**A:** The user (or their group) is bound to a ClusterRole, or the prod RoleBinding grants the same subject. Fix with namespace-scoped Roles and RoleBindings. Cluster-admin is not a developer default. On EKS, map IAM to Kubernetes groups in the access entries / aws-auth, then bind those groups per namespace.

**S26. CI job in-cluster needs to roll out one Deployment and nothing else.**  
**A:** A ServiceAccount in that namespace, Role with `get/list/watch/patch/update` on that Deployment (and pods/replicasets as needed), RoleBinding to the SA. The job uses that SA. Do not mount a cluster-admin kubeconfig into CI pods.

**S27. App lists Secrets in its own namespace and you did not mean it to.**  
**A:** Default ServiceAccount has no Secret list permission. Someone bound a broad Role. Drop the binding. Workloads should get secrets by name via env/volume, not by listing the namespace.

**S28. NetworkPolicy “deny all” added in one namespace, other namespaces break.**  
**A:** Policies are namespaced but pods can call across namespaces. A default-deny in `payments` blocks ingress from `ingress-nginx` and egress to CoreDNS/RDS unless you explicitly allow DNS (UDP/TCP 53 to kube-system) and the gateway. Always allow DNS before default-deny egress.

---

## E. Troubleshooting drills

**S29. CrashLoopBackOff.**  
**A:** `describe` for last state and probe messages; `logs --previous` for the stack trace. Split causes: bad command/args, missing env/secret, failing liveness, non-zero exit. ImagePullBackOff is a different status — registry auth, tag, or network, not a crash.

**S30. Pending forever.**  
**A:** `describe pod` events: Insufficient cpu/memory, untolerated taint, node selector/affinity, PVC unbound, or too many pods per node. Fix the constraint; deleting the pod repeats the same scheduling failure.

**S31. CreateContainerConfigError.**  
**A:** Missing ConfigMap/Secret key, or the object is in another namespace. The pod will not start until the referenced key exists.

**S32. Pod Running, not Ready, Service has no endpoints.**  
**A:** Readiness probe failing. Test the probe path/port from inside the pod. A wrong `periodSeconds` is rarely the bug; a wrong port or path is.

**S33. DNS works for `kubernetes.default`, fails for `app.other-ns.svc`.**  
**A:** CoreDNS is up but a NetworkPolicy, ndots, or a stale CoreDNS config is in the way. Check CoreDNS logs and whether the Service actually exists in that namespace. `*.svc.cluster.local` does not cross clusters.

**S34. After a bad deploy, you need the previous app now.**  
**A:** `kubectl rollout undo deploy/<name>` (optionally `--to-revision`). Confirm the previous ReplicaSet still has the image pulled and the config it needs. Undo does not roll back a database migration.

---

## F. EKS — identity (IRSA)

**S35. Why IRSA instead of node instance role for an app?**  
**A:** The node role is shared by every pod on the node. IRSA gives one IAM role to one ServiceAccount via projected OIDC tokens. Blast radius stays on that workload.

**S36. Pod has the right SA annotation, AWS calls still AccessDenied.**  
**A:** Walk the chain: cluster OIDC provider exists, IAM role trust policy allows `system:serviceaccount:NAMESPACE:SA` on that OIDC issuer, role has the IAM permission, pod actually uses that SA, and the app uses the default AWS SDK credential chain (no baked static keys overriding it). A wrong namespace in the trust policy is the usual miss.

**S37. Two SAs annotated with the same role, one namespace is prod.**  
**A:** The trust policy must list both subjects or use a condition you fully intend. Annotating a prod SA onto a dev role (or the reverse) is a cross-env breach. Separate roles per environment.

**S38. IRSA works on the node, fails after you moved the Deployment to Fargate.**  
**A:** Fargate needs the pod execution role to pull images and write logs, and IRSA still needs the OIDC trust for the app role. Execution role is not a substitute for the application role. Also confirm the Fargate profile selects that namespace and labels.

**S39. Someone put long-lived `AWS_ACCESS_KEY_ID` in a Secret “because IRSA was hard.”**  
**A:** Remove the keys, rotate them, switch the SA to IRSA. Static keys in etcd do not expire when the pod dies and they show up in Git and crash dumps.

---

## G. EKS — add-ons, nodes, autoscaling

**S40. What do you run as an EKS managed add-on vs a Helm chart you own?**  
**A:** Managed add-ons (vpc-cni, CoreDNS, kube-proxy, aws-ebs-csi-driver, and optionally others) are versioned with the cluster and patched by AWS. You still set configuration (CNI prefix delegation, custom CoreDNS). Controllers you operate (AWS Load Balancer Controller, ExternalDNS, Karpenter, External Secrets) are usually Helm/GitOps, not “click install and forget.”

**S41. vpc-cni add-on upgrade, pods lose east-west traffic.**  
**A:** CNI and IP address management changed under running pods. Check addon version compatibility with the cluster minor, custom networking / prefix delegation settings, and security groups on pod ENIs. Roll nodes only after the add-on is healthy. Don’t upgrade CNI and Kubernetes the same afternoon without a rollback point.

**S42. Cluster Autoscaler vs Karpenter.**  
**A:** Cluster Autoscaler scales **managed node groups** you already defined (min/max, instance types). It reacts to unschedulable pods and respects group constraints. Karpenter provisions **nodes directly** from pod requirements (instance family, capacity type, zone) and consolidates underutilized nodes. CA fits stable, pre-shaped groups. Karpenter fits diverse pending pods and bin-packing. Don’t run both against the same unmanaged capacity without a clear split (they will fight or leave orphan nodes).

**S43. CA will not add nodes; pods Pending; node group max not reached.**  
**A:** ASG tags and the CA `--node-group-auto-discovery` flag must see the group, the CA role must be allowed to set desired capacity, the pod must be schedulable on that group’s labels/taints/instance size, and the AZ must have the instance type in stock. A pod with a GPU request will not scale a general-purpose group.

**S44. Karpenter NodePool allows spot, a batch Job gets killed mid-run.**  
**A:** Spot interruption is normal. Batch Jobs need `karpenter.sh/do-not-disrupt` or on-demand capacity, a retry-safe job, and PDB/graceful shutdown. Don’t put unreplicated databases on spot.

**S45. Managed node group upgrade cordons nodes and a singleton pod is stuck.**  
**A:** The pod has no second replica and a PDB of `minAvailable: 1` blocks drain, or it has a local-disk constraint. For the data plane upgrade: replicas > 1, PDB that allows one disruption, topology spread across AZs, and volumes that can detach (EBS) rather than hostPath.

**S46. New node group never becomes Ready.**  
**A:** Nodes joined but CNI not placing IPs (subnet out of IPs, wrong SG on the node, aws-node CrashLoop), or the node cannot reach the API (private endpoint, missing route, wrong cluster SG). `kubectl describe node` and aws-node logs beat guessing at the AMI.

**S47. Subnets run out of IPs, pods Pending with no CPU pressure.**  
**A:** VPC CNI consumes one (or more) IPs per pod from the subnet. Enable prefix delegation, add secondary CIDRs carefully, thin the max pods, or move high-density workloads. This is not an HPA problem.

---

## H. EKS — networking, upgrades, failures

**S48. Private-only API endpoint, CI in another VPC cannot deploy.**  
**A:** Expected. Peer or PrivateLink the API, or run deploy agents inside the VPC. A public endpoint “just for CI” plus a wide CIDR allow-list is how clusters get scanned. Prefer private endpoint plus a known CI network path.

**S49. Control plane upgrade succeeded, apps misbehave.**  
**A:** Data plane is still on the old kubelet until node groups roll. Deprecated APIs removed in the new minor fail when the API server starts rejecting them. Run `kubectl`/`pluto` API checks **before** the control plane bump, upgrade add-ons to the supported version, then roll node groups one AZ at a time.

**S50. You jumped two Kubernetes minors in one change window.**  
**A:** EKS upgrades one minor at a time. Skipping is unsupported and breaks add-on and kubelet skew. Upgrade N to N+1, stabilize, then N+2.

**S51. AZ dies. One third of pods are gone and the ALB still sends traffic there.**  
**A:** Topology spread and replicas across AZs, PodDisruption handled by the remaining replicas, ALB cross-zone, and target group deregistration when the node goes NotReady. A single replica pinned to one AZ is a regional outage waiting on one building. Karpenter/CA should be allowed to replace capacity in the healthy AZs (subnet and instance diversity).

**S52. etcd or API latency, deploys time out, nodes stay Ready.**  
**A:** You don’t operate etcd on EKS; you do notice API slowness, admission webhook timeouts, and controller retries. Check webhook endpoints (they fail closed and can wedge creates), quota, and whether a client is list-watching the whole cluster without resource limits. Scale the workload path; open an AWS case if the managed control plane is the bottleneck.

**S53. A validating webhook from a removed Helm release rejects every pod create.**  
**A:** The webhook config outlived the service (`failurePolicy: Fail`). Delete or fix the ValidatingWebhookConfiguration so it points at a live endpoint or excludes the namespaces you must keep scheduling. This presents as pods stuck creating, not as ImagePullBackOff.

**S54. Prod and dev namespaces on one EKS cluster, dev load evicts prod.**  
**A:** Shared node pool means shared CPU, memory, and IP space. Separate node groups (taints) or separate clusters/accounts for prod. Use PriorityClass, quotas, and LimitRanges so a dev namespace cannot schedule unlimited Burstable pods. Namespaces isolate RBAC and quotas, not noisy neighbors on the same nodes.

**S55. Security group on the node allows the ALB, pod-to-RDS times out after you turned on security groups for pods.**  
**A:** Pod ENIs use the pod security group, not only the node SG. The RDS SG must allow the pod SG. IRSA and SG-for-pods solve different problems; fixing IAM will not open TCP 5432.

**S56. You need to explain a bad Friday in one minute.**  
**A:** “Requests schedule, limits isolate, probes decide Ready vs restart. HPA adds pods; Karpenter or the node group adds nodes only when those pods cannot schedule. On EKS the app’s AWS permissions are IRSA on the ServiceAccount, traffic enters through an internal or public ALB with its own health check, and a minor upgrade is control plane, then add-ons, then one node group at a time. Namespaces split RBAC; they do not split a saturated node.”
