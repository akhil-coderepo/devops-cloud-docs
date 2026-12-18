# Kubernetes + EKS Interview Questions (Scenario-Based)

Read this file from section A through section AD. Early sections are the workload. Later sections are admin incidents. Do not start at the end.

Hard AWS DevOps / cluster-admin bank. 203 scenarios, Kubernetes and EKS as one topic: control plane, kubelet, CNI, kube-proxy, scheduling, workloads, probes, RBAC, admission, storage, DNS, ALB/NLB, autoscaling, upgrades, and incidents. No install walkthrough.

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

---

## I. How a request actually moves

**S57. User hits the hostname. Walk the path on EKS.**  
**A:** DNS → public or internal ALB → target group (instance NodePort or pod IP) → Service ClusterIP via kube-proxy or eBPF rules on the node → pod IP:container port. Ready pods only. Security groups must allow that hop. kube-proxy is not the Ingress controller, and the ALB health check is not the readiness probe.

**S58. ClusterIP, NodePort, LoadBalancer, ExternalName — which one for an in-cluster API?**  
**A:** ClusterIP. NodePort exposes a port on every node. LoadBalancer on EKS creates a cloud LB (use it at the edge, usually via Ingress/NLB, not one LB per microservice). ExternalName is a DNS CNAME alias, not a proxy, and it skips kube-proxy.

**S59. Stateful app needs a stable pod DNS name.**  
**A:** Headless Service (`clusterIP: None`) plus a StatefulSet. DNS is `pod-0.svc.ns.svc.cluster.local`. A normal ClusterIP balances and hides individual pods.

**S60. `app.payments.svc` works inside the cluster and fails from your laptop.**  
**A:** Cluster DNS is only on the pod network. From a laptop you use Ingress, a VPN into the VPC, or `kubectl port-forward`. You do not route `cluster.local` over the public internet.

**S61. External calls are slow, and every short name lookup tries the cluster search list first.**  
**A:** `ndots:5` makes `api.partner.com` try several `*.svc.cluster.local` suffixes before the real name. Use an FQDN with a trailing dot in the app config, or lower `ndots` for that workload. CoreDNS upstream and VPC DNS still have to work for the final lookup.

**S62. Pods cannot pull from ECR or reach RDS, and there is no NAT gateway.**  
**A:** Private subnets need a NAT gateway or VPC endpoints (ECR api/dkr, S3, STS, and the RDS path). ImagePullBackOff and RDS timeouts here are network design, not a bad image tag. Nodes without a route to the API also never become Ready.

---

## J. Scheduling end to end

**S63. Pod is Pending: `node(s) had untolerated taint`. Nodes have free CPU.**  
**A:** The node is tainted (dedicated node group, Karpenter, control-plane, or `NoSchedule` from a condition). Add a matching toleration only if this workload belongs on that pool. Do not strip taints off a prod pool so dev pods can land.

**S64. You want payments on its own nodes and nothing else there.**  
**A:** Taint the node group `workload=payments:NoSchedule` and toleration plus nodeSelector/affinity on the payments pods. A toleration alone lets the pod onto the tainted nodes; it does not keep other pods off. The taint does that.

**S65. Replicas all land in one AZ, then that AZ fails.**  
**A:** Add topology spread constraints on `topology.kubernetes.io/zone` with `ScheduleAnyway` or `DoNotSchedule`, and keep replicas high enough to cover three zones. Preferred pod anti-affinity is a hint; the scheduler can ignore it when the cluster is tight.

**S66. Required anti-affinity “one pod per node” and a scale-up to 10 stays Pending.**  
**A:** `DoNotSchedule` anti-affinity needs 10 eligible nodes. HPA will create unschedulable pods. Either add nodes (CA/Karpenter sees the pending pods) or relax the rule to a preference.

**S67. Drain never finishes.**  
**A:** A PodDisruptionBudget says `minAvailable` is already at the floor, a pod has no toleration for the drain taint and also no eviction permission, or a bare pod has no controller to reschedule it. Fix PDBs so one node can drain, and do not put unreplicated workloads behind `minAvailable: 1` on a single replica.

**S68. Node has MemoryPressure. Which pods die first?**  
**A:** Kubelet eviction picks BestEffort first, then Burstable over request, and tries to spare Guaranteed. QoS comes from requests and limits: Guaranteed means request equals limit for every resource. No requests makes the pod BestEffort and first in line.

**S69. DaemonSets (log agent, VPC CNI, kube-proxy) are Pending or starving app pods.**  
**A:** They must schedule on every node, so they need tolerations for the pool taints and small, honest requests. On Fargate there is no DaemonSet: logging and CNI are not something you place yourself. A fat DaemonSet request reduces allocatable CPU for every app pod.

**S70. `kubectl top` fails and HPA says metrics are unknown.**  
**A:** `metrics.k8s.io` is not served. metrics-server (or the managed equivalent) is down, not scheduled, or its APIService has no ready backends. HPA cannot compute utilization without it. Usage charts in CloudWatch are a different pipeline.

---

## K. Releases, rollbacks, and day-2 deploys

**S71. Change the container image without a reckless edit.**  
**A:** Change the image in Git and let CI/GitOps apply, or `kubectl set image` / `kubectl rollout undo` in an incident. A live `kubectl edit` on prod drifts from Git and the next sync overwrites it or, worse, Git keeps the bad spec and re-applies it.

**S72. Rolling update causes a traffic dip even though maxUnavailable is 0.**  
**A:** New pods are added (`maxSurge`) but they are not Ready yet, or they become Ready before the app finishes warming and the ALB already registered them. Use a startup probe, a real readiness check, `minReadySeconds`, and a preStop hook so the process stays up while the LB deregisters.

**S73. Deploy finishes, in-flight requests get connection reset.**  
**A:** On SIGTERM the process exits immediately, or `terminationGracePeriodSeconds` is shorter than the ALB deregistration delay. Handle SIGTERM, add a `preStop` sleep long enough for the target to leave the ALB, and keep the grace period above that sleep plus app shutdown.

**S74. Rollback brings the old image back and the app still crashes.**  
**A:** The old pod spec referenced a Secret key or ConfigMap that was deleted, or a migration already ran forward. `rollout undo` restores the Pod template, not the database and not cluster-scoped objects you removed. Check the ReplicaSet revision before you undo.

**S75. You changed the Deployment selector to “fix labels.”**  
**A:** The selector is immutable. Changing it is a new Deployment, and a Service that still selects the old labels goes empty. Add labels freely; do not rewrite `spec.selector` in place.

**S76. Canary: 10% of traffic to the new version.**  
**A:** Two Deployments, one Service that selects both only if you want a crude split by replica count, or a real weight (ALB annotations / Gateway / a mesh). Replica ratio is a rough canary, not a percentage you can trust under HPA. Keep the same probes and an instant way to point 100% back.

**S77. CI applies manifests and a field you removed in Git is still on the Deployment.**  
**A:** Client-side `kubectl apply` does not delete fields it no longer sends unless that field was in `last-applied-configuration`. Server-side apply with a field manager, or GitOps prune, is what makes deletion stick. `apply` is not `replace`.

**S78. A Job must run once per deploy (migration) and must not run again on every sync.**  
**A:** A bare Job reruns only when the object is recreated. GitOps hooks that recreate Jobs on every sync will re-migrate. Use a Job name tied to the schema version, `ttlSecondsAfterFinished`, and a migration tool that is safe to retry. A CronJob is the wrong object for “once per release.”

---

## L. Batch, stateful, and storage

**S79. CronJob runs twice or overlaps the previous run.**  
**A:** Set `concurrencyPolicy: Forbid` (or Replace if you truly want to kill the previous run). `startingDeadlineSeconds` controls how late a missed tick may still start. `backoffLimit` on the Job stops a poison run from restarting forever.

**S80. StatefulSet pod-2 is Pending, pod-0 and pod-1 are up, and the rollout looks frozen.**  
**A:** Default pod management is OrderedReady. pod-2 will not start until the earlier ordinals are Ready, and a broken pod-0 blocks the set. `Parallel` relaxes that. Do not delete PVCs to “unstick” an ordinal unless you mean to wipe that replica’s disk.

**S81. Scale the StatefulSet from 3 to 1. Disks are gone.**  
**A:** Scale-down deletes pods, not PVCs created from `volumeClaimTemplates`. That is the safe default. A reclaim policy of `Delete` on the StorageClass plus a human deleting PVCs is what destroys data. `Retain` keeps the EBS volume even if the PV object is removed.

**S82. Pod scheduled in us-east-1a, volume is in us-east-1b: FailedAttachVolume / Multi-Attach.**  
**A:** EBS is zonal and usually ReadWriteOnce. The scheduler must use `volumeBindingMode: WaitForFirstConsumer` so the PV is created in the same AZ as the pod. A second pod on another node cannot attach the same RWO volume. For many readers across AZs, use EFS (ReadWriteMany), not a second mount of that EBS volume.

**S83. Postgres container starts and crashes with permission denied on the data directory.**  
**A:** The volume is owned by root and the process runs as another uid. Set `securityContext.fsGroup` so the kubelet fixes group ownership on the mounted volume. Do not chmod 777 the EBS volume as the fix.

**S84. EmptyDir filled the node and kubelet evicted the pod.**  
**A:** EmptyDir is on the node disk (or memory if `medium: Memory`) and dies with the pod. Set `sizeLimit` and an ephemeral-storage request. Anything that must survive a restart belongs on a PVC. Memory-backed EmptyDir counts against the container memory limit.

**S85. You need a shared volume for three web pods and a restore drill.**  
**A:** Shared files: EFS. A single writer with snapshots: EBS gp3 plus the EBS CSI snapshot. Practice a restore into a new PVC. Velero (or the same manifests in Git) is how you rebuild the namespace in another cluster; EKS will not hand you an etcd snapshot to restore yourself.

---

## M. Identity, image pull, and pod security

**S86. IRSA is configured and the SDK still uses the node role.**  
**A:** The app has static keys in the environment, a shared credentials file in the image, or the pod is not using the annotated ServiceAccount. Fix that before you widen the node role. Separately, IMDS hop limit must stay at 1 so pods cannot scrape the node role from `169.254.169.254`. Hop limit 2 hands every pod the node IAM role and makes IRSA optional in practice.

**S87. IRSA vs EKS Pod Identity.**  
**A:** Both give a pod an IAM role. IRSA uses the cluster OIDC provider and a trust policy on `system:serviceaccount:ns:name`. Pod Identity uses an association on the cluster plus the Pod Identity agent, without an OIDC provider per cluster. Do not configure both for the same SA and expect a clear credential chain.

**S88. ImagePullBackOff on a private ECR image. The node role looks correct.**  
**A:** Nodes need `ecr:GetAuthorizationToken` and pull permissions (the managed worker policy), a route to ECR (NAT or VPC endpoints), and a tag that exists in this account and region. IRSA does not pull the pod image; kubelet does, as the node. `imagePullSecrets` matter for registries that are not ECR-on-the-node-role.

**S89. Production Deployment uses `image: api:latest`.**  
**A:** `latest` plus `imagePullPolicy: Always` is not a version. Pin a tag you immutable-promote, or a digest. A rollback then has a real image to return to, and two nodes cannot silently run different builds under the same tag.

**S90. Pod Security Admission blocks the deploy in a restricted namespace.**  
**A:** Restricted means run as non-root, drop capabilities, seccomp RuntimeDefault, no privilege escalation, no hostPath/hostNetwork. Fix the securityContext. Do not label the prod namespace `privileged` to get the deploy through. Platform DaemonSets that need host access belong in a namespace with an explicit, reviewed exception.

**S91. A container runs as root on a read-only root filesystem and cannot write `/tmp`.**  
**A:** Keep the root filesystem read-only and mount an EmptyDir on `/tmp` (and any other write path). Running as root to make the write succeed throws away the control.

**S92. ServiceAccount token was mounted and the app does not call the Kubernetes API.**  
**A:** Disable automount (`automountServiceAccountToken: false`) on that SA or pod. The token is a credential. Workloads that only need AWS use IRSA/Pod Identity, not a Kubernetes API token.

**S93. Secret is encrypted at rest and still shows up in the pod spec.**  
**A:** EKS KMS encryption protects etcd, not the pod. Anyone who can `get pods` or read logs/env still sees the material if you inject it as env. Prefer a volume or the Secrets Store CSI driver, rotate in Secrets Manager, and tighten RBAC on `secrets`.

---

## N. Multi-namespace failures

**S94. Ingress is in `edge`, the Service is in `payments`, and the ALB has no targets.**  
**A:** An Ingress backend Service is same-namespace as the Ingress object. Cross-namespace needs an Ingress in `payments`, a gateway that supports it explicitly, or an external name you accept the tradeoffs for. Creating a second Service with the same name in `edge` does not attach the foreign pods.

**S95. Default-deny NetworkPolicy in `payments`. Ingress, DNS, and RDS all break.**  
**A:** Allow ingress from the ALB/controller namespace or CIDR, egress UDP/TCP 53 to CoreDNS, and egress to RDS on 5432. Policies do not cross into “what the ALB already allows.” A policy in `payments` does not filter pods in `checkout` unless those pods are the source or destination of a flow you wrote down.

**S96. ResourceQuota in `dev` is met. Prod on the same cluster is fine. Deploys in dev fail.**  
**A:** Quota is per namespace (`pods`, `requests.cpu`, `persistentvolumeclaims`, …). The error is `exceeded quota`, not Pending. Raise the quota, delete leftover Jobs/PVCs, or split the team. A LimitRange is what assigns default requests so a pod with no resources cannot sneak in as BestEffort and blow the node.

**S97. Namespace is stuck in Terminating.**  
**A:** A finalizer remains on a namespaced object, usually because a controller (Ingress, PVC, custom resource) is gone. Find the object with a finalizer, remove the finalizer only after you know the cloud resource (ALB, EBS, ENI) will not be orphaned, then the namespace can go.

**S98. Team A can list pods in team B’s namespace.**  
**A:** Some binding grants them a ClusterRole or a RoleBinding in that namespace. Check `kubectl auth can-i --list` as that user. Access entries / IAM groups on EKS should map to a Kubernetes group that has RoleBindings only in its own namespaces.

**S99. One bad namespace’s CronJobs list the whole API and the control plane slows for everyone.**  
**A:** A privileged controller or a tight loop of LIST/WATCH. Find the client in audit logs (EKS control plane logging), fix the selector, and put ResourceQuota plus RBAC so app namespaces cannot read all secrets cluster-wide. API Priority and Fairness limits a noisy client; it does not fix a bad watch.

---

## O. EKS operations: nodes, add-ons, upgrades, logs

**S100. Managed node group vs Karpenter vs Fargate for this workload.**  
**A:** Managed node group: steady instance types, familiar ASG upgrades, CA if you need more of the same. Karpenter: mixed sizes and spot/on-demand from pending pod requirements. Fargate: no nodes to patch, no DaemonSets, no GPUs, and a pod execution role plus a profile selector. Do not put a DaemonSet-based log shipper or a hostPath agent on Fargate and expect it to run.

**S101. Control plane is on 1.32, nodes are still on 1.31, and someone wants the apps to use a removed API.**  
**A:** Kubelet may be one minor behind the API. It must not be ahead, and it must not lag past the supported skew. Removed APIs fail at apply time against the new API server even while old kubelets still run. Upgrade path is control plane, compatible add-ons (vpc-cni, CoreDNS, kube-proxy, EBS CSI), then node groups.

**S102. CoreDNS pods are Pending during an upgrade and every Service name fails.**  
**A:** Cluster DNS is down, so readiness probes that use names, image pulls that use names, and app calls all fail together. CoreDNS needs capacity (and a priority) before you cordon the last nodes it runs on. Confirm `kube-dns` Service endpoints before you call the app broken.

**S103. Where do you look when the node is up and the pod never starts?**  
**A:** Pod events, then the component that owns that event: ImagePull and RunPodSandbox → kubelet, containerd, CNI (`aws-node`), and free IPs. FailedMount → CSI, AZ, and IAM for the EBS driver (IRSA on the CSI controller). FailedScheduling → scheduler, requests, taints, affinity. The managed control plane will not show a kubelet log; the node and the pod events will.

**S104. You turned on EKS control plane logs. What do you use them for?**  
**A:** API audit (who deleted the Deployment), authenticator (which IAM role mapped to which user), and controller/scheduler logs when creates are rejected or throttled. They do not replace pod logs or VPC flow logs. Pod stdout goes to your log agent or Fargate’s log setup, not to the control plane log group.

**S105. A node disappeared and a Deployment with one replica was down for minutes.**  
**A:** The controller recreates the pod only after the node object times out or you delete the pod, unless the workload had another ready replica. Run at least two replicas, spread zones, and use a PDB that still allows a node to go away. Karpenter consolidation or a spot interruption is a normal drain, not an exception, so the app has to survive it.

**S106. Rebuild the cluster from nothing.**  
**A:** Git holds manifests, Helm values, and add-on config. IAM, OIDC or Pod Identity, and security groups are in Terraform. Data is in EBS snapshots, RDS, or EFS, not in etcd. You do not restore an EKS cluster by copying etcd. A drill is: new cluster, install add-ons, apply Git, restore data, move DNS.

---

## P. End-to-end incident (talk track)

**S107. Checkout returns 503. You are on call. Order the checks.**  
**A:** ALB target health and recent deploy → Ingress and Service endpoints → pod Ready and probe failures → last rollout and image → logs and previous crash → requests versus node pressure → HPA and pending pods → node Ready, CNI, and IP exhaustion → DNS and NetworkPolicy → RDS security group and IRSA errors. Change one thing at a time. Scale or undo the rollout before you resize the cluster.

**S108. Close the interview with the whole system in one pass.**  
**A:** A Deployment defines pods. Requests place them, taints and spread decide where, probes decide whether the Service and the ALB may send traffic, and preStop plus grace period decide whether shutdown is clean. HPA grows pods; Cluster Autoscaler or Karpenter grows nodes when those pods cannot schedule. Config and AWS access come from ConfigMaps, Secrets Manager, and IRSA or Pod Identity, scoped per namespace with RBAC and NetworkPolicy. Disks are zonal EBS unless you chose EFS. An upgrade is the control plane, then add-ons, then nodes, and Git is what you apply and what you roll back to.

---

## Q. Control plane and data plane (admin)

**S109. Name what AWS runs and what you run on EKS.**  
**A:** AWS runs the API server, etcd, the scheduler, and the controller manager across AZs. You run the data plane: kubelet, containerd, kube-proxy, and the VPC CNI on nodes (or Fargate’s equivalent), plus every add-on and workload. You do not snapshot etcd, resize the API server, or SSH the control plane. You do own node AMIs, IAM, security groups, quotas, and manifests.

**S110. A create call succeeds in etcd but no pod is ever placed.**  
**A:** The scheduler is the component that binds a node. If it is down (self-managed) or pods lack a schedulable fit, they stay Pending with scheduler events. The controller manager is what creates Pods from a Deployment’s ReplicaSet. The API server only stored the object. On EKS, Pending with events almost always means the pod does not fit, not a dead scheduler.

**S111. Two deployments of the same controller both think they are leader.**  
**A:** Leader election is a Lease (or a ConfigMap/Endpoint on old controllers) in `kube-system`. Two winners means two namespaces, two identities, or a broken lease. Split-brain Ingress controllers create two load balancers or fight reconciliation. Run one replica set of the controller and confirm a single holder on the Lease.

**S112. `kubectl` returns `429` and clients retry forever.**  
**A:** API Priority and Fairness is shedding or queueing that user/agent. Find the LIST/WATCH storm (a controller with no field selector, a CI loop, a verbose watch). Fix the client. Raising cluster size does not fix a client that lists all pods every second. EKS control plane logs show the user-agent.

**S113. Self-managed etcd versus EKS, if they ask you to “back up etcd.”**  
**A:** On kubeadm, etcd is yours: odd member count, quorum, snapshot, restore, defrag, compaction. On EKS, AWS owns etcd quorum and backups. Your disaster plan is Git plus data-plane backups (RDS, EBS snapshots, EFS), not an etcd snapshot file. Say which cluster you are talking about before you describe member loss.

**S114. Kubelet is running, the node object does not exist.**  
**A:** The kubelet registers the node with the API. Failure means it cannot reach the API (private endpoint, SG, DNS), the bootstrap IAM role cannot authenticate (`aws-auth` or access entry for the node role), or the kubelet is configured with the wrong cluster CA/URL. A Ready node is a successful register plus a healthy runtime and CNI.

**S115. Pod sandbox fails: “network is not ready”.**  
**A:** The runtime (containerd) asked the CNI to build the pod network namespace and it failed. On EKS that is `aws-node`: no free IPs, IMDS unreachable, ENI attach denied, or the CNI DaemonSet itself is not Ready. This is not ImagePullBackOff and not a Service problem. Pause containers never get an IP, so the app container never starts.

---

## R. kube-proxy, Services, and client IP

**S116. What does kube-proxy actually program?**  
**A:** It watches Services and EndpointSlices and programs rules (iptables, ipvs, or nftables) so traffic to a ClusterIP or NodePort is DNATed to a ready pod IP. It does not terminate HTTP, does not read Ingress objects, and does not assign pod IPs. That last part is the CNI.

**S117. `externalTrafficPolicy: Local` on an NLB Service. Some nodes fail health checks.**  
**A:** Local means the node only accepts traffic if it has a ready local pod, and the source IP is preserved. Nodes without a local pod fail the NLB health check on `healthCheckNodePort`. You get real client IPs and an extra hop removed, plus uneven load if pods are not on every node. `Cluster` balances to any pod and usually SNATs away the client IP.

**S118. Clients all see the node IP, not their own, at the app.**  
**A:** Expected for ClusterIP and for LoadBalancer with `externalTrafficPolicy: Cluster`, because the forwarding node SNATs. To preserve the source, use an NLB with `externalTrafficPolicy: Local`, or ALB target-type IP (the ALB talks to the pod IP) and read `X-Forwarded-For`. Do not trust XFF unless the edge overwrites it.

**S119. A Service has no selector and you were told to “just point it at RDS.”**  
**A:** A selector-less Service does not create endpoints. You maintain an EndpointSlice (or legacy Endpoints) with the RDS IPs, or you use an external name and accept CNAME behavior. Hard-coding pod IPs into an app config skips readiness and will rot. ExternalName is DNS only: kube-proxy will not proxy those connections.

**S120. EndpointSlice exists, Service still sends traffic to a terminating pod.**  
**A:** Ready is false when the pod is terminating, unless `publishNotReadyAddresses` is set (StatefulSet peer discovery wants that). A proxy or mesh that watches pods instead of EndpointSlices can ignore readiness. Confirm the slice’s `ready` condition, not just `kubectl get pods`.

**S121. Two Ingress controllers, one Ingress, traffic goes nowhere.**  
**A:** IngressClass selects the controller. An Ingress with no class, or with the wrong class, is ignored by the AWS Load Balancer Controller. Two controllers without classes both reconcile the same object and fight. One class, one controller, and the Ingress names it.

---

## S. ALB, NLB, and edge failures

**S122. 503 vs 502 vs 504 from the ALB.**  
**A:** 503: no healthy targets (registration, SG, health check path, or no ready pods). 502: a target closed or sent garbage (app crash, wrong port, HTTP to an HTTPS target). 504: the target accepted the connection and did not answer before the idle/request timeout. Those are three different fixes. Raising the idle timeout does not repair an empty target group.

**S123. Target type `ip` vs `instance`.**  
**A:** `ip` registers pod IPs. Health checks and client traffic go to the pod, so pod security groups and the VPC CNI must allow the ALB subnets. `instance` registers nodes and uses NodePort plus kube-proxy. Instance mode is how you get a target when pods are on Fargate only with IP mode — Fargate has no node to register. IP mode preserves a shorter path and works with NetworkPolicy; instance mode hides the pod behind the node.

**S124. You need client IP, a static private address, and TCP — not HTTP.**  
**A:** NLB, not ALB. ALB is HTTP/HTTPS/gRPC. NLB is L4, can be internal, and with `externalTrafficPolicy: Local` can preserve the source IP. Do not put an ALB in front of raw Postgres.

**S125. TLS certificate on the ALB expires and every host fails at once.**  
**A:** The ACM cert is on the listener via the Ingress annotation, not inside the pod. Renew or replace the ARN and confirm the Ingress group did not drop the certificate annotation. Pods can still be Ready while users see a browser error. Termination at the ALB means the pod often sees plain HTTP; don’t also redirect HTTP→HTTPS inside the app unless the forwarded proto is honored.

**S126. Deleting one Ingress deleted the ALB other teams were using.**  
**A:** Those Ingresses shared an Ingress group (one ALB). Deleting the last rule, or destroying the group, destroys the load balancer. Group membership is an annotation. Production ALBs need deletion protection and a clear owner for the group.

**S127. HTTPRoute / Gateway API versus Ingress, if they ask which you would pick now.**  
**A:** Ingress is the widely installed, annotation-heavy object the AWS Load Balancer Controller implements. Gateway API splits gateway (platform: listeners, certs, LB) from routes (app teams) and is the successor model. On EKS today, know Ingress plus ALB annotations cold; describe Gateway as the role split you want, and don’t pretend every cluster already runs it.

---

## T. DNS admin

**S128. CoreDNS is Running and every lookup returns SERVFAIL.**  
**A:** CoreDNS is up but upstream forwarding is broken (VPC resolver, NetworkPolicy blocking egress 53, a bad Corefile from an add-on overwrite). `kubernetes.default` is answered from the CoreDNS Kubernetes plugin, not from the VPC. If cluster names fail and upstream names work, the plugin or the API watch is the problem. If only external names fail, forwarding is the problem.

**S129. A node-local cache was added and stale Service IPs stick for minutes.**  
**A:** NodeLocal DNSCache or a long CoreDNS cache TTL is serving a deleted Service. Lower the cache for Kubernetes records, restart the cache pods, and don’t cache negative answers for so long that a new Service stays NXDOMAIN. Apps that resolve once at startup and never again have the same bug without any cache.

**S130. A DaemonSet uses `hostNetwork: true` and it cannot resolve cluster Services.**  
**A:** `dnsPolicy` defaults in a way that host-network pods use the node DNS, not CoreDNS. Set `ClusterFirstWithHostNet` when that pod must resolve `*.svc.cluster.local`.

**S131. Pod spec sets `dnsPolicy: None` with one nameserver and the app cannot find in-cluster services.**  
**A:** `None` means you replaced cluster DNS. You must list CoreDNS plus search domains yourself, or use `ClusterFirst` and only add `dnsConfig` options (`ndots`, `timeout`, `attempts`).

---

## U. Scheduling, QoS, eviction, preemption

**S132. Explain QoS from a pod spec out loud.**  
**A:** Guaranteed: every container has memory and CPU request equal to limit. Burstable: at least one request or limit, but not Guaranteed. BestEffort: no requests and no limits. Eviction under memory pressure takes BestEffort first, then Burstable pods using more than their request. Guaranteed is last. QoS is not a priority class.

**S133. Node `Allocatable` is much smaller than `Capacity`.**  
**A:** Allocatable is what pods can request after `system-reserved`, `kube-reserved`, eviction reserves, and DaemonSet usage. Scheduling against Capacity overcommits the node and triggers pressure. On Karpenter or a managed node group, set kube-reserved to match the real kubelet, CNI, and kube-proxy.

**S134. Node condition is DiskPressure and image pulls start failing.**  
**A:** Kubelet is evicting pods and garbage-collecting images because the node disk crossed the eviction threshold. EmptyDir, container logs, and pulled layers share that disk. A pod with no ephemeral-storage request is an easy eviction target. Fix the leak and raise the volume; don’t just delete the node in a loop.

**S135. Taint effects: a pod was running and then got evicted when the node went unreachable.**  
**A:** `NoSchedule` blocks new pods. `PreferNoSchedule` is a soft hint. `NoExecute` evicts running pods that do not tolerate it. The unreachable taint (`node.kubernetes.io/unreachable:NoExecute`) is tolerated by default for 300 seconds (`tolerationSeconds`). That is why a dead node’s pods sit for about five minutes before they are rescheduled. Lower it only if you accept false failovers on a network blip.

**S136. Cordon, drain, and delete node — three different operations.**  
**A:** Cordon sets unschedulable; existing pods stay. Drain cordons and evicts, respecting PDBs and skipping DaemonSets unless you force it, and drops EmptyDir data. Deleting the node object does not drain pods cleanly and can leave volumes attached until the node lease expires. Scale-in should drain first.

**S137. A low-priority batch pod is running, a production pod is Pending, and the node is “full” on requests.**  
**A:** If the production pod’s PriorityClass is higher and preemption is allowed, the scheduler can evict the batch pod. If priorities are equal, it will not. Don’t give app teams `system-cluster-critical`. A non-preempting priority keeps a pod important without killing others.

**S138. Topology spread with `minDomains: 3` and only two AZs have capacity.**  
**A:** `DoNotSchedule` plus `minDomains: 3` waits for three domains. Pods stay Pending even if two AZs have room. Use that when a two-zone placement is worse than waiting, and make sure Karpenter or the node group can actually create capacity in the third zone.

**S139. Pod anti-affinity uses `topologyKey: kubernetes.io/hostname` but you meant “not the same AZ.”**  
**A:** Hostname is per node. Zone is `topology.kubernetes.io/zone`. The wrong key spreads across nodes inside one AZ and still dies in an AZ failure. Required rules that cannot be met block scheduling entirely.

---

## V. Workload controllers (admin edge cases)

**S140. Deployment is paused. A new image “will not roll out.”**  
**A:** `spec.paused: true` freezes the rollout. `kubectl rollout resume` continues. Progress deadline exceeded is a different failure: the new ReplicaSet did not become available in time (probes, pulls, quota) and the Deployment marks itself failed while leaving the old pods in place.

**S141. Strategy is Recreate and the site goes down on every deploy.**  
**A:** Recreate kills all old pods before starting new ones. That is for workloads that cannot run two versions (a lock, a host port). User-facing APIs should use RollingUpdate with surge, readiness, and a PDB. Recreate plus one replica is a planned outage.

**S142. DaemonSet update stuck.**  
**A:** Default RollingUpdate uses `maxUnavailable`. A pod that never becomes Ready blocks the next node. `OnDelete` waits until someone deletes the old pod. DaemonSets also don’t schedule where the node affinity or taint forbids them, so “missing on one node” is often a taint, not a broken controller.

**S143. StatefulSet rolling update should stop after the first ordinal so you can check it.**  
**A:** Set `updateStrategy.rollingUpdate.partition` to the ordinal you want to freeze below. Pods with index ≥ partition update; lower ones stay. That is the StatefulSet canary. Set partition back to 0 to finish. OrderedReady still requires each updated pod to be Ready.

**S144. StatefulSet peers must reach pod-0 even when it is NotReady.**  
**A:** The governing headless Service needs `publishNotReadyAddresses: true`. Otherwise a restarting member disappears from DNS and the cluster cannot form quorum. This is the opposite of a normal web Service, where NotReady must leave the endpoints.

**S145. Scale-down of a StatefulSet should delete the PVC too.**  
**A:** Only if `persistentVolumeClaimRetentionPolicy.whenScaled` is `Delete`. The default keeps the PVC so the ordinal gets its disk back. Set it on purpose. `whenDeleted: Delete` removes claims when the StatefulSet itself is deleted. Retain is still the safer production default.

**S146. Indexed Job: only index 7 fails, the other 9 succeeded, and the whole Job retries.**  
**A:** Without a pod failure policy, a failed index fails the Job according to `backoffLimit`. Use `completionMode: Indexed`, a per-index backoff, and a `podFailurePolicy` so an application error does not look like a node failure that should retry blindly. `completions` and `parallelism` are not the same: parallelism is how many run at once.

**S147. CronJob in UTC fired at the wrong local hour, and a suspended job still created a run.**  
**A:** Set `timeZone` on the CronJob. `suspend: true` stops new runs; it does not kill a Job already created. `successfulJobsHistoryLimit` / `failedJobsHistoryLimit` are what leave hundreds of completed Jobs in the API. Clean them or the namespace’s object quota fills up.

**S148. Init container fails. The app container never starts. Someone adds a liveness probe to the init container.**  
**A:** Init containers run in order, to completion, before app containers. A failing init retries per the pod restart policy and never reaches the app. Probes are for app containers. A native sidecar (`restartPolicy: Always` on an init container) stays up beside the app; a classic init must exit.

**S149. The process does not reap zombies and `ps` inside the container shows a pile of defunct children.**  
**A:** PID 1 must reap children. A shell as PID 1 often does not. Use an init that forwards signals (tini, or the runtime’s init) or run the real supervisor as PID 1. `shareProcessNamespace` lets containers see each other’s processes and is not a substitute for a real PID 1.

---

## W. Probes, signals, and process limits

**S150. Exit code 137. Is it OOM or a probe?**  
**A:** 137 means SIGKILL. OOMKill is 137 with `OOMKilled` in the last state and a memory event. A liveness probe that exceeds its threshold also ends in SIGKILL, without OOMKilled. Read `describe` before you raise memory. A liveness probe on a slow GC pause kills a healthy JVM that was only busy.

**S151. Startup probe math for a Java app that listens after two minutes.**  
**A:** `failureThreshold * periodSeconds` must exceed the worst cold start. Example shape: period 10, failureThreshold 30 → about five minutes before startup fails and the kubelet restarts it. Until startup succeeds, liveness must not run. A 3-second liveness with no startup probe will CrashLoop a slow JVM.

**S152. TCP probe is green and users get HTTP 500.**  
**A:** A TCP probe only checks that the port accepts a handshake. It does not check the URL, the dependency, or a 500. Use an HTTP(S) or gRPC probe on a path that proves the process can serve. Don’t point that path at the database if the probe is a liveness probe.

**S153. Exec probes every second, node CPU climbs, and the app is “idle.”**  
**A:** Every exec probe forks a process in the container. High-frequency exec probes on hundreds of pods become the load. Prefer HTTP probes with a sane period. `timeoutSeconds` must be lower than `periodSeconds` or probes pile up.

**S154. CPU limits are set “for safety” and p99 latency is worse than with no limit.**  
**A:** A CPU limit turns on CFS quota. The container is throttled even when the node has idle CPU. Requests are what reserve and what HPA and the scheduler use. For latency-sensitive services, set requests, watch throttle metrics, and only keep a limit if a neighbor must be protected. Memory limits stay: memory has no throttle, it has the OOM killer.

**S155. The JVM sees the node’s memory, not the limit, and gets OOMKilled.**  
**A:** Java does not look at the cgroup unless the flags or a modern JDK that reads cgroup limits are in place. Set `-XX:MaxRAMPercentage` (or an explicit `-Xmx`) below the memory limit, leaving room for non-heap and the sidecar. The limit is the cgroup ceiling, not the heap size.

**S156. `pids` cgroup: a fork bomb in one container made the node unusable.**  
**A:** Set a pod `pids` limit or run restricted policies so one container cannot exhaust node PIDs. Disk, memory, PID, and process limits are separate. Memory limits do not stop fork bombs.

---

## X. RBAC, access entries, and admission

**S157. Role vs ClusterRole, and why a ClusterRoleBinding to `system:masters` showed up.**  
**A:** A Role and RoleBinding are one namespace. A ClusterRole is cluster-wide, but you can still bind it inside one namespace with a RoleBinding (reuse a ClusterRole as a namespaced grant). A ClusterRoleBinding grants it everywhere. `system:masters` is break-glass cluster-admin. On EKS it should not be the mapping for every IAM principal in `aws-auth` or in access entries.

**S158. `aws-auth` versus EKS access entries.**  
**A:** `aws-auth` is the old ConfigMap that maps IAM roles to Kubernetes users and groups. Access entries are the API AWS now prefers: you associate an IAM principal and attach an access policy (cluster admin, namespace admin, view) or keep a custom group and bind that group with RBAC. The node role needs a node access entry, not cluster-admin. Don’t leave both systems granting the same human admin by accident without knowing which one you audit.

**S159. A developer can create RoleBindings that grant themselves cluster-admin.**  
**A:** They have the `bind` or `escalate` verb, or permission to create ClusterRoleBindings. Granting RBAC is itself a privileged verb. CI should be the only identity that binds production roles, and `kubectl auth can-i create rolebindings -n prod --as=<user>` is how you prove it.

**S160. Impersonation: support “needs to see what the user sees.”**  
**A:** `--as` and `--as-group` require impersonate permission on users, groups, and the extra attributes. It is an admin tool, not a developer default. Audit logs show the impersonator and the impersonated user. Don’t ship a kubeconfig that impersonates `system:admin`.

**S161. A validating webhook has `failurePolicy: Fail` and its pod is not Ready. No one can create anything.**  
**A:** Fail closed is correct for security webhooks and dangerous for optional ones. Exclude `kube-system`, set a short timeout, and keep the webhook highly available before you use Fail. `Ignore` fails open: creates succeed with no policy. A stale `caBundle` looks like a timeout, not like a deny message.

**S162. Mutating webhook injects a sidecar and the namespace quota then rejects the pod.**  
**A:** Mutation runs, then quota counts the final spec, including the sidecar’s requests. Teams see “exceeded quota” with no sidecar in Git. Size the quota for the injected containers, or make the webhook skip that namespace. Deleting the sidecar in Git will not help while the webhook adds it back.

**S163. Pod Security Admission: enforce, audit, and warn are different labels.**  
**A:** `pod-security.kubernetes.io/enforce: restricted` denies. `audit` and `warn` only record and warn. A namespace can warn on restricted and enforce baseline while you migrate. Privileged DaemonSets need an exemption or a different namespace, not a cluster-wide enforce of privileged.

**S164. Gatekeeper or Kyverno denies a pod that PSA would have allowed.**  
**A:** PSA is in-tree pod security levels. Kyverno/Gatekeeper are extra admission policies (registry allow-lists, required labels, banned hostPath). The deny message names the policy. Fix the spec or the policy. Don’t uninstall the policy engine during an incident unless you know it is the outage.

**S165. A CRD was deleted and every custom object vanished. The controller is still running.**  
**A:** CRD deletion cascades to custom resources. Controllers do not recreate objects that the API no longer serves. Restoring means reapplying the CRD and the CRs from Git, not restarting the controller. A conversion webhook that is down blocks reads of stored versions that need conversion.

---

## Y. Storage admin

**S166. PVC is Pending. No volume is created.**  
**A:** There is no default StorageClass and the PVC names none, the class’s provisioner is down, or the CSI controller lacks IAM (EBS CSI needs its own IRSA, not the node role, on modern setups). `Immediate` binding can also leave a volume in the wrong AZ. `WaitForFirstConsumer` waits for a pod on purpose; that Pending is not a failure until a pod exists and still cannot bind.

**S167. Two StorageClasses are marked default.**  
**A:** The annotation `storageclass.kubernetes.io/is-default-class` should be on one class. Two defaults make provisioning ambiguous. Say which class is default (gp3), which is for throughput, and which is EFS, and make PVCs name the non-default ones.

**S168. You increased the PVC size and the filesystem stayed the old size.**  
**A:** The StorageClass must allow expansion (`allowVolumeExpansion: true`). The CSI controller expands the EBS volume, then the filesystem expands when the volume is mounted (sometimes only after a pod restart, depending on driver and access mode). Editing the PV size by hand does not resize EBS.

**S169. Restore from a snapshot into a new PVC is smaller than the snapshot.**  
**A:** The new PVC must be at least the snapshot size. Restore is a new volume, not an in-place rewind. Snapshot the volume before a risky migration, and test the restore on a different claim. Deleting the snapshot content in the API without deleting the AWS snapshot (or the reverse) is how you leak disks or lose the restore point. Check the reclaim path.

**S170. A pod uses a local PV. The pod is rescheduled to another node and cannot mount.**  
**A:** Local volumes are pinned with node affinity. They do not move. Drain that node and the workload cannot come back elsewhere unless the data is replicated at the application layer. Don’t use local PVs for a Deployment with no node pinning and no replicated data.

**S171. `subPath` mounts a single key, and an admin mounts a Secret with `defaultMode: 0777`.**  
**A:** Volume-mounted Secrets default to 0644, which is world-readable inside the pod security context. Tighten `defaultMode` (0400) and run as non-root. Prefer files over environment variables so the secret is not in the process environ and in every crash dump. `subPath` does not update when the Secret changes; a directory mount can.

**S172. Fargate pods and EBS.**  
**A:** Fargate has no EC2 node and does not attach EBS volumes. Use EFS for shared files, or keep stateful pods on EC2 node groups. The pod execution role does not change that.

---

## Z. Config, tokens, and the pod spec

**S173. Kubernetes 1.24+ and a long-lived ServiceAccount Secret.**  
**A:** The API no longer creates a forever token Secret for every ServiceAccount. Pods get a projected, time-limited token mounted by the kubelet, rotated in place. A manually created token Secret is a static credential: treat it like a password, or stop creating it. IRSA uses a projected token whose audience is `sts.amazonaws.com`, not the token used to call the Kubernetes API.

**S174. ConfigMap is 2 MB and the API rejects it. The app reads a 1 MB config fine from a volume, then you add one key and pods fail.**  
**A:** etcd objects are capped (about 1 MiB). Big config belongs in S3 or a file in an image, not in a ConfigMap. Immutable ConfigMaps (`immutable: true`) avoid hot-reload watches and accidental edits; you roll a new object and a new pod instead.

**S175. Pod `securityContext` says `runAsUser: 1000`. The container says `runAsUser: 0`. Who wins?**  
**A:** Container securityContext wins over pod securityContext for the same field. Capabilities, read-only root, and privilege are per container. `runAsNonRoot: true` on the pod plus a root image with no numeric user makes the kubelet reject the pod. That is the outcome you want.

**S176. Downward API: the app must log its node name and its memory limit without a custom controller.**  
**A:** Project `spec.nodeName`, `metadata.namespace`, `metadata.labels`, and `resourceFieldRef` for `limits.memory` into env or a volume. If the limit changes only when the pod is recreated, the env value is still correct for that pod. This is not a substitute for the app reading cgroup when the limit must match reality inside a resized container.

**S177. `command` replaced the image entrypoint and the args no longer make sense.**  
**A:** Kubernetes `command` replaces Docker `ENTRYPOINT`. `args` replaces `CMD`. Setting `args` alone appends to the image entrypoint. Setting `command` and forgetting `args` drops the flags the image expected. `kubectl explain pod.spec.containers.command` is the check, not a guess from the Dockerfile.

---

## AA. Cluster networking (VPC CNI)

**S178. A `t3.medium` node hits max pods long before CPU or memory is full.**  
**A:** The VPC CNI’s pod density is limited by ENIs and IPs for that instance type. Prefix delegation (`ENABLE_PREFIX_DELEGATION`) assigns `/28` prefixes so a node can hold more pods. Without it, a small instance runs out of IPs and the scheduler reports an unschedulable pod even though CPU looks free. Recheck max-pods on the kubelet after you enable prefixes so the scheduler’s count matches the CNI.

**S179. Pods can talk inside the VPC but cannot reach the internet. ClusterIP still works.**  
**A:** Pod SNAT uses the node’s route to a NAT gateway. No NAT, or `AWS_VPC_K8S_CNI_EXTERNALSNAT` without an external SNAT design, means RFC1918 works and `0.0.0.0/0` does not. ECR pulls fail the same way unless private endpoints exist. This is independent of NetworkPolicy until a policy also drops egress.

**S180. Security groups for pods are on, and a new pod stays in ContainerCreating.**  
**A:** Trunk/branch ENIs are a limited resource. The pod SG annotation must match a security group the CNI is allowed to attach, and the node instance type must support the trunk. A bad SG id waits forever. This is separate from the node security group that `aws-node` itself uses.

**S181. You want to stop every pod from calling IMDS.**  
**A:** Set the instance hop limit to 1 so pods cannot reach IMDS, and add a NetworkPolicy egress deny to `169.254.169.254` for workloads that must not see it. Hop limit 2 is how a pod inherits the node role and bypasses IRSA. NetworkPolicy alone is not enough if the CNI path to IMDS is still open on a host-network pod.

**S182. Service CIDR overlaps the VPC CIDR.**  
**A:** ClusterIP addresses are virtual; if they overlap real VPC routes, traffic to a Service can be blackholed or sent to a real instance. Pick a Service CIDR that is not a VPC subnet, not the pod CIDR, and not a peered network. You cannot casually change it after the cluster exists.

---

## AB. Autoscaling admin

**S183. HPA scales on CPU. During a deploy the replica count doubles, then shrinks, and the rollout flaps.**  
**A:** New pods burn CPU at startup, utilization versus request spikes, and HPA scales. Then they go idle and scale down, killing the rollout. Raise the scale-down stabilization window, don’t scale on startup CPU, or pause HPA across the deploy. `behavior.scaleDown` and `scaleUp` policies exist so you can cap how many pods change per minute.

**S184. HPA on memory keeps replicas high after a leak, and never comes down.**  
**A:** Memory rarely drops until the process restarts, so utilization stays above target and HPA pins at max. Fix the leak. Prefer CPU, RPS, or queue depth (external metric / KEDA) for scale decisions. A memory-based HPA plus a leak is a one-way ratchet.

**S185. Queue depth is the real signal. CPU is idle while the backlog grows.**  
**A:** CPU HPA will not scale. Use an external metric (SQS `ApproximateNumberOfMessages`, Kafka lag) via KEDA or the Prometheus adapter, with a min and max and a cooldown so an empty queue can scale to zero only if cold start is acceptable. The metric API must be up or HPA reports unknown and sits at the last replica count or at min, depending on the failure mode. Check events.

**S186. VPA mode `Auto` restarts pods in production.**  
**A:** `Off` only recommends. `Initial` sets requests at start. `Recreate` / Auto updates requests and restarts pods to apply them. Don’t combine Auto on CPU with an HPA on CPU. Read the recommendation before you let VPA recreate a StatefulSet.

**S187. Cluster Autoscaler will not scale down a node that looks empty.**  
**A:** A DaemonSet is fine to ignore, but a pod without a controller, a pod with local storage, a kube-system pod without `safe-to-evict`, or a PDB that would be violated blocks scale-down. Annotation `cluster-autoscaler.kubernetes.io/safe-to-evict: "true"` is an explicit allow, not something you stamp on a database. Utilization threshold and scale-down delay decide when an underused node is eligible at all.

**S188. Karpenter keeps replacing nodes every hour.**  
**A:** `expireAfter` or drift is on: AMI or NodePool changes make existing nodes drifted, and consolidation plus a disruption budget rolls them. That is how you patch, and it is also how you cause an outage if PDBs and replica counts cannot absorb it. Pin `karpenter.sh/do-not-disrupt` on the few pods that cannot move, and set a disruption budget so not every node leaves at once.

**S189. Two NodePools, and every pod lands on the expensive one.**  
**A:** Weight, requirements, and taints decide. If both pools match the pod, the higher weight wins until its CPU limit is hit. Put spot at a lower weight or behind a taint the batch Jobs tolerate, and keep on-demand for services that cannot die on interruption. A NodePool `limits` block is the cap, not the ASG max of a managed node group.

---

## AC. Upgrades, add-ons, and node patching

**S190. Version skew you are willing to run.**  
**A:** kubectl may be one minor off the API server. The kubelet may be up to three minors behind the API server and must not be newer than the API server (the supported skew is the rule you quote from the docs for that release, and you do not invent a bigger gap). EKS still upgrades the control plane one minor at a time. Add-ons have their own compatibility matrix: vpc-cni, kube-proxy, and CoreDNS must match the target version before you finish the story.

**S191. Managed add-on upgrade overwrote a custom Corefile.**  
**A:** Conflict resolution `Overwrite` replaces your config with the AWS default. `Preserve` keeps your Corefile and can leave you on a config the new version does not understand. Diff the Corefile before the bump, keep custom config in a small additional ConfigMap where the chart allows it, and roll the add-on in a window where you can revert the add-on version.

**S192. Node group AMI rotation and a PodDisruptionBudget of `maxUnavailable: 0`.**  
**A:** The group cannot drain, the upgrade stalls, and you pay for both old and new nodes. PDBs must allow one voluntary disruption when replicas are greater than one. Force-terminating the node leaks connections and can leave an EBS volume stuck attaching. Fix the PDB, then continue the node refresh.

**S193. Bottlerocket nodes and “SSH in and fix the kubelet.”**  
**A:** There is no general SSH shell. You use the control plane, nodeadm/admin container if you enabled it, and SSM where the AMI allows. Debug from `kubectl debug node` and from kubelet logs shipped off the node. A fix that only lives in an SSH session is not a fix.

**S194. Fargate profile selects the namespace, and the pod still runs on EC2.**  
**A:** The profile is a namespace plus an optional label selector. A pod that does not match stays on EC2 if EC2 capacity exists. A pod that matches Fargate and also requests a DaemonSet, hostPath, privileged mode, or EBS will sit Pending. Profiles only schedule into private subnets.

**S195. Upgrade insights show a removed API still in use.**  
**A:** Something in the cluster still applies a beta API that the next minor deletes (`kubectl get --raw` or the insights list names the client). Update the controller or chart before the control plane upgrade. After the bump those applies fail closed. Finding this during the upgrade is how you get a half-moved platform.

---

## AD. Incidents an admin is expected to finish

**S196. A pod is stuck in Terminating and the node is gone.**  
**A:** A finalizer (often the volume protection finalizer) waits for a detach that will never complete. Confirm the EBS volume is free in AWS, then remove the pod finalizer if the node object is dead. `kubectl delete pod --force --grace-period=0` skips the graceful path; it does not detach a disk by itself. Don’t force-delete a pod whose volume is mounted on a live node.

**S197. Namespace quota allows the Deployment, the new pods are Pending, and events say `0/12 nodes are available: pod has unbound immediate PersistentVolumeClaims`.**  
**A:** Storage, not CPU. The claim is `Immediate` and unbound, so the scheduler will not place the pod. Fix the provisioner or switch the class to `WaitForFirstConsumer`. Quota would have said `exceeded quota` at create time.

**S198. `kubectl apply` works for you and fails for CI with a conflict on `spec.replicas`.**  
**A:** HPA owns `spec.replicas`, and a Git apply that also sets replicas fights the HPA field manager. Stop setting replicas in the Deployment manifest when an HPA exists, or use a server-side apply field owner that does not take replicas. The same fight happens between `kubectl edit` and a GitOps controller: look at `managedFields`.

**S199. You need to know who deleted a production Deployment.**  
**A:** EKS API audit logs, if you enabled the audit log type. The user identity is the IAM principal mapped through access entries, not the Linux user on your laptop. Without audit logging you have only Kubernetes events, which expire, and Git history, which does not show a hand edit. Turn audit logs on before you need them.

**S200. Secrets are encrypted with KMS. A person with `get secrets` still reads the password.**  
**A:** Encryption at rest protects etcd and snapshots AWS holds. The API server decrypts for any caller authorized to get the Secret. RBAC is the control. Envelope encryption does not hide env vars from `kubectl describe` or from a process list inside the pod.

**S201. One team’s NetworkPolicy is “deny ingress” and another team says NetworkPolicy has no deny rule.**  
**A:** Both are right in a sense. Policies select pods and list what is allowed. There is no standalone Deny object in standard NetworkPolicy. If a pod is selected by at least one policy, anything not allowed is denied. Pods selected by nothing stay open. Order is not first-match; allows add together.

**S202. Build a namespace a product team can use without calling you every day.**  
**A:** Namespace plus ResourceQuota and LimitRange (default requests so HPA and QoS work), RoleBinding for their group, default-deny NetworkPolicy with DNS and ingress exceptions, Pod Security label, a ServiceAccount per app with IRSA or Pod Identity, and no ability to bind cluster-admin. You keep the node pools, the CNI, the ingress class, and the cluster upgrade.

**S203. Walk a single failed deploy from Git to the user.**  
**A:** Git diff → CI auth (access entry, not a personal kubeconfig) → API admission (PSA, quota, webhooks) → ReplicaSet → scheduler (requests, taints, spread, topology) → kubelet pull (ECR, node role) → CNI IP → volume attach → start and startup probe → readiness → EndpointSlice → Service → Ingress/ALB target health → app logs and ALB 5xx. The first red event in that chain is the one you fix. Everything after it is a consequence.
