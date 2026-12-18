# Argo CD Interview Questions (Scenario-Based)

Senior AWS/DevOps bank. Read [guide.md](./guide.md) sections 1–15 in order, then this file from section A through section H. A is the idea. H is the incident. Argo Rollouts is a different product; say so if they mix the names.

---

## A. Why it exists

**S1. A team applies Helm from laptops and prod drifted.**  
**A:** Put the chart and values in Git. Argo CD’s controller reconciles the cluster to that revision. Laptops lose write access. Drift shows up as OutOfSync instead of a surprise during an incident.

**S2. Why not only run `helm upgrade` from CI?**  
**A:** CI applies what the pipeline knows and then leaves. It will not notice a `kubectl edit` at 2 a.m. Argo CD keeps watching. CI is still useful to run tests and merge. Delivery to the cluster can be the merge itself.

**S3. Argo CD vs Flux vs Terraform.**  
**A:** Terraform builds accounts, VPCs, EKS, IAM. Argo CD (or Flux) deploys Kubernetes objects. Flux is pull-based GitOps with a different CRD model. Don’t manage EKS node groups as an Argo CD Helm release and also in Terraform; pick one owner per resource.

**S4. Argo CD vs Argo Rollouts.**  
**A:** Argo CD syncs desired manifests. Rollouts replaces a Deployment strategy with canary or blue-green and analysis. You can use both. You cannot answer a canary-metric question by describing `syncPolicy`.

**S5. What is an Application, really?**  
**A:** A CR that names a source (repo, revision, path or chart) and a destination (cluster, namespace) plus a project. The controller renders the source and compares it to live objects. It is not a Kubernetes Deployment.

---

## B. Install and access failures

**S6. Pods in `argocd` are ImagePullBackOff.**  
**A:** The node cannot reach the registry (NAT, VPC endpoints, or pull secrets). This is a cluster problem, not a Git problem. Fix pull before you debug an Application.

**S7. UI loads, login says invalid password, you never saved it.**  
**A:** Read `argocd-initial-admin-secret`. If that secret was deleted after the first password change, the secret is not the password anymore. Reset through the documented admin recovery on the server pod, then rotate and store it in your password store.

**S8. Port-forward works, the internal ALB returns 404.**  
**A:** The Ingress points at the wrong Service port or the wrong namespace. `argocd-server` serves HTTPS on 443 and HTTP on 80 when insecure mode is enabled. Match the Service port to the probe and the ALB target group. A 404 from the ALB with no targets is a rule/host mismatch; an empty target group is health checks.

**S9. You exposed Argo CD with a public ALB and the `admin` user.**  
**A:** Treat it as an incident. Rotate the password, restrict the security group, put SSO in front, and disable or lock the local admin. Audit Applications for anything you did not create.

**S10. Repo-server and controller restart forever after a chart upgrade.**  
**A:** You upgraded CRDs and controllers out of order, or two Argo CD versions are installed. Check the install manifests or Helm release version against the running image tags. Don’t run a second “lab” install in another namespace against the same cluster-scoped CRDs without knowing which controller wins.

---

## C. Repositories and rendering

**S11. Application says ComparisonError, repository not accessible.**  
**A:** Credentials, deploy key, or org SSO blocking the machine user. `argocd repo list` and repo-server logs. A PAT that expired looks like a Git outage. SSH known_hosts mismatches fail the same way.

**S12. Manifests render locally with Helm and fail in Argo CD.**  
**A:** Different Helm version, missing `helm dependency build`, or values files not listed under `source.helm.valueFiles`. Argo CD renders in repo-server, not on your laptop. Private chart dependencies need repo credentials available to that render.

**S13. `targetRevision: HEAD` on a Helm repo shipped a breaking chart.**  
**A:** Pin the chart version. HEAD is not a release. Roll the Application back to the previous revision and pin. Automated sync will keep moving if you leave HEAD in Git.

**S14. Kustomize overlay works locally and Argo CD builds `base`.**  
**A:** `source.path` is wrong. Point it at `overlays/prod`. Also check `kustomize build` version skew; a new directive in a newer binary fails in an older repo-server.

**S15. Repo-server OOMs when three apps refresh at once.**  
**A:** Helm and Kustomize are memory-heavy. Raise the repo-server limit, scale replicas, and avoid huge unsplit apps. A single Application that renders an entire platform is how you melt the cache. Split by concern.

**S16. Manifest generation is fast and apply is slow.**  
**A:** The controller is applying thousands of objects, or the destination API is throttling. Split Applications, turn on server-side apply if field ownership is the retry storm, and look at controller logs for `429` from the EKS API.

---

## D. Sync, drift, prune

**S17. Status is OutOfSync right after a successful deploy. Git did not change.**  
**A:** Something writes the live object: HPA (`spec.replicas`), a mutating webhook (sidecar), or a defaulted field (cluster adds a field you don’t store). Ignore the diff with `ignoreDifferences`, or stop writing that field from Git. Blindly syncing over an HPA will reset replica count every time.

**S18. Self-heal reverted the hotfix you made with `kubectl`.**  
**A:** That is self-heal doing its job. Commit the hotfix to Git, or turn automated sync off for the incident window and turn it on after the commit. Don’t disable self-heal forever because it was inconvenient once.

**S19. Prune deleted a Production Service you still needed.**  
**A:** The Service left Git, and `prune: true` deleted it. Restore the manifest and sync. If the Service is owned by a controller outside this app, it should not have been in this app’s prune set. Use a sync window and review `argocd app diff` before enabling prune on an existing namespace.

**S20. Two Applications both manage the same Deployment. They flap.**  
**A:** One owner per object. Split by namespace or by resource. Argo CD’s tracking annotation/label shows which app thinks it owns the object. Shared CRDs belong to one platform app, not to every product app.

**S21. Sync is Progressing for 15 minutes, then degraded.**  
**A:** A Deployment never became Ready (probes, image pull, quota), or a hook Job did not finish. Read the resource tree, not only the app health. Fix the workload. Hitting Sync again repeats the failure.

**S22. You need a Job to run before the Deployment and a migration that must not run on every reconcile.**  
**A:** Sync waves and hooks (`PreSync`, `Sync`, `PostSync`) order work. Hooks re-run when the hook manifest changes or when policy says so. A migration Job needs a stable name tied to the schema version, or you will re-run it. Don’t use a hook as a CronJob.

**S23. Rollback in the UI worked, then the app jumped forward again.**  
**A:** Automated sync tracks the Git branch. History rollback moves the cluster, then the next reconcile redeploys `main`. Revert the Git commit. Use UI rollback only as a bridge.

**S24. `argocd app diff` is empty and the app is still OutOfSync.**  
**A:** Hard-refresh. The repo cache or the cluster cache is stale. If it remains, look for a resource the diff ignores by annotation while status still counts it. `ApplyOutOfSyncOnly` does not fix a bad cache.

**S25. A CRD is Synced and the custom resource stays Progressing.**  
**A:** Argo CD has no built-in health check for that CRD. It stays Progressing or falls back to a generic check. Add a custom health check in the `argocd-cm` ConfigMap for that kind, or the app will never look Healthy. Don’t lower the team’s bar by ignoring health.

---

## E. Projects, RBAC, multi-cluster

**S26. A developer registered a second Git repo and deployed into `kube-system`.**  
**A:** They used the `default` project, which is wide open. Move apps to an AppProject with `sourceRepos` and `destinations` locked. Blacklist cluster-scoped kinds they do not need. Remove their right to create Applications in the `argocd` namespace unless they are platform.

**S27. The project allows the repo and sync still says destination not permitted.**  
**A:** The Application’s `destination.server` string does not match the project, including trailing differences and in-cluster URL versus the registered cluster URL. Match them exactly. Namespace wildcards must be explicit (`payments-*` is not automatic unless you configured a glob the version supports).

**S28. Prod and dev are two EKS clusters. One Argo CD or two?**  
**A:** One Argo CD in a tools account can register both clusters and is easier to audit. Two Argo CDs isolate blast radius if the prod cluster must not trust the dev tools cluster. Either way, AppProjects and separate Git paths (`overlays/prod`) stop a dev values file landing in prod. The failure mode is one Application with the wrong destination, so the project allow-list is mandatory.

**S29. `argocd cluster add` stored a kubeconfig that belongs to a person.**  
**A:** Replace it with a service identity. When that person leaves, the token dies and every prod sync fails. On EKS, use a dedicated IAM role and a short-lived token path you can rotate. Audit cluster Secrets.

**S30. SSO works and local admin still bypasses the group model.**  
**A:** Disable local admin after break-glass is documented, or keep the password offline and off the ingress. RBAC CSV must map IdP groups to project roles. Test with a user who is not in the platform group: `app get` may be allowed while `sync` is not. That is the test.

**S31. You want payments on-call to sync and not to delete the AppProject.**  
**A:** Grant `sync` and `get` on applications in project `payments`. Do not grant `delete` on projects or `*` on clusters. Argo CD RBAC is not Kubernetes RBAC; locking the Kubernetes role and leaving Argo CD as admin still lets them ship anything the controller can apply.

---

## F. Helm, secrets, and ownership fights

**S32. Values in Git contain a database password.**  
**A:** Rotate the password. Remove it from Git history if it is a real secret. Render the password from External Secrets or a sealed secret. Argo CD will happily sync a secret you committed. It is not a secret manager.

**S33. Helm release was also installed by laptop `helm upgrade`. Argo CD wants to change the same objects.**  
**A:** One owner. Adopt the release into the Application and stop the laptop, or leave Helm in CI and do not also point Argo CD at it. Double management looks like constant OutOfSync.

**S34. A mutating webhook injects a sidecar and the app is permanently OutOfSync.**  
**A:** Ignore the injected fields, or render the sidecar in Git so desired matches live. Ignoring is correct when the webhook owns the injection. Don’t turn off the webhook to make the UI green.

**S35. Server-side apply is off and a kubectl field manager keeps fighting.**  
**A:** Turn on `ServerSideApply=true` for that app and name the fields each manager owns. This is the same fight as HPA and `spec.replicas`. Git should not own the field a live controller owns.

**S36. Chart hooks and Argo CD hooks both run.**  
**A:** Helm hooks in a chart still execute when Argo CD renders and applies, depending on how you configure hook handling. Decide one mechanism. Duplicate pre-install hooks mean duplicate migrations.

---

## G. ApplicationSets and blast radius

**S37. A one-line values change rolled to 12 clusters because of a cluster generator.**  
**A:** That is what a generator does. Gate it: different target revisions per cluster, a promotion branch, or sync waves across the set. Review the generated Applications before you automate the set. A bad commit is multiplied by the generator.

**S38. Git generator created an Application per directory, including `README`.**  
**A:** The generator path is too broad. Exclude files and match only directories that contain a chart or kustomization. Delete the bad Application before prune deletes something you did not intend.

**S39. You deleted the ApplicationSet and every app vanished.**  
**A:** Generators own the Applications they create. Deleting the set deletes them unless you changed the policy. Deleting those Applications with prune then deletes workloads. Recover from Git. Practice this in dev before you teach the team the button.

---

## H. Incidents

**S40. Checkout is down. Argo CD shows Synced and Healthy.**  
**A:** Git matches the cluster, and the probes Argo CD trusts are green. The bug is in the app, the database, or traffic (ALB, DNS), not in sync. Don’t re-sync hoping for a different result. Use the Kubernetes incident path. Healthy means the resource health checks passed.

**S41. Argo CD shows Degraded. The ALB is 503.**  
**A:** The Deployment is not Ready or the Service has no endpoints. Open the tree, find the red node, read pod events. Sync status can still be Synced while health is Degraded: Git was applied and the workload is broken. Fix the image, probes, or config in Git.

**S42. Nobody can tell who synced prod.**  
**A:** Use SSO so the audit log has a person, not `admin`. Argo CD records the user on the operation. A shared admin password makes that useless. Ship controller and API logs to the same place as the rest of the platform.

**S43. The `argocd` namespace was drained and every app went Unknown.**  
**A:** The controller is down, so status is stale. Workloads already on the cluster keep running. Treat Argo CD as a platform service: replicas, PDB, and a node pool that can reschedule it. Don’t put it on spot with a single replica.

**S44. Rebuild the cluster. What do you restore first?**  
**A:** Cluster and IAM (Terraform), then Argo CD, then repo and cluster Secrets, then the root Application. Data stores are restored from their own backups. Argo CD does not contain your Postgres data. If the root app is missing, nothing else comes back by itself.

**S45. Close it in under a minute.**  
**A:** Argo CD reconciles Kubernetes to a Git revision through a project that limits repos and destinations. I pin chart versions, I do not let Git fight HPA on replicas, I turn on prune only when Git is complete, and I revert Git rather than only clicking rollback. SSO identifies who synced. Terraform still owns the cloud. Rollouts, if we use them, own the canary. The controller being down does not delete running pods; it stops new convergence.
