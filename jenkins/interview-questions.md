# Jenkins Interview Questions (Scenario-Based)

Senior CI bank. Install steps stay in [README.md](./README.md). Jenkins is the controller plus agents. It is not the cluster and it is not the artifact store.

---

## A. Controller and agents

**S1. The controller is at 100% CPU and every build is slow.**  
**A:** Builds are running on the controller. Move them to agents. The controller should schedule, hold credentials, and serve the UI. A fat controller is also how one pipeline kills the platform.

**S2. Agents are static VMs that drifted.**  
**A:** Use ephemeral agents (Kubernetes plugin or EC2) so each build gets a clean workspace. Static agents accumulate tools and secrets. Keep a small permanent agent only if a legacy tool cannot run in a pod.

**S3. Kubernetes agent pods sit in Pending.**  
**A:** Requests are larger than the node, the pod cannot pull the agent image, or the JNLP/inbound connection cannot reach the controller on port 50000. Check pod events, then the controller’s tunnel/URL. A Pending agent is a Kubernetes scheduling problem first.

**S4. Agent connects, then the build fails with “unable to create live FilePath”.**  
**A:** The remoting channel dropped. Controller URL from the pod’s point of view is wrong (localhost inside the pod is not the controller). Set the Jenkins URL and the agent tunnel to an address the pod can route to.

**S5. You mounted the Docker socket into every agent so they can build images.**  
**A:** That socket is root on the node. Prefer a dedicated build cluster, Kaniko, or BuildKit with scoped privileges. If the socket stays, isolate those agents on nodes that do not run production pods.

---

## B. Jenkinsfile and pipelines

**S6. A freestyle job cannot be reviewed.**  
**A:** Move it to a Declarative Jenkinsfile in the app repo. The job definition is then a pull request. Multibranch or an organization folder discovers branches. Click-ops jobs drift and cannot be restored from Git.

**S7. Checkout works on `main` and fails on PRs from forks.**  
**A:** Forks should not receive credentials. Use a trusted pipeline for `main` and a restricted one for untrusted PRs (no secrets, no deploy). Jenkins multibranch trust settings exist because a PR can otherwise print every credential to the log.

**S8. Replay fixed the build and the next run on `main` failed again.**  
**A:** Replay edits the run, not Git. Commit the Jenkinsfile. The next SCM build loads the branch as it is.

**S9. `when { branch 'main' }` still deploys from a feature branch.**  
**A:** The deploy stage’s `when` is wrong, or a shared library ignores the branch, or someone started the job with a parameter override. Log the branch name in the stage. Protect production credentials so a non-main branch cannot use them even if `when` is buggy.

**S10. Parallel stages deadlocked on the same agent label.**  
**A:** Both stages requested the only executor of that label. Add executors, split labels, or don’t pin both stages to a single-executor agent. `lock` around a deploy is separate: that is intentional serialization.

**S11. A 4-hour integration stage blocks the executor after the test already hung.**  
**A:** Set `timeout` on the stage or pipeline and a post action that archives logs. Agents must be ephemeral so a kill actually frees capacity. A hung static agent stays hung.

---

## C. Credentials and secrets

**S12. A password appeared in the blue console log.**  
**A:** Rotate it. Someone echoed the env var or ran `set -x` around a secret. Credentials binding masks known bindings, not strings you print yourself. Turn off echo for that block and scrub the build log.

**S13. The same AWS key is pasted into 40 jobs.**  
**A:** One credential ID, bound where needed, ideally from a store outside Jenkins (IAM role on the agent). On EKS agents, IRSA on the agent ServiceAccount beats a long-lived key in the credentials plugin. Rotate by changing one binding, not 40 job configs.

**S14. A shared library can run any Groovy on the controller.**  
**A:** Libraries execute with the trust you give them. Restrict who can change the library repo. Approve scripts deliberately. An unreviewed library is remote code execution on the controller.

**S15. `withCredentials` in a parallel stage mixed up two secrets.**  
**A:** Bind inside the stage that uses them, with distinct variable names. Don’t export secrets to a global env that another branch of the parallel block inherits.

---

## D. Delivery integration

**S16. The pipeline builds a JAR and SSHes it to production.**  
**A:** Publish the artifact to Artifactory or ECR, then deploy by GitOps (Argo CD) or a controlled deploy job with environment protection. SSH-to-prod from a feature branch is how outages and leaked keys happen.

**S17. Maven tests pass locally and fail in Jenkins.**  
**A:** Different JDK, different `settings.xml`, or a dependency the laptop cached and CI cannot reach. Pin the JDK tool, commit the Maven settings that CI needs (no passwords; those are bound), and use the repository mirror. See [../maven/](../maven/).

**S18. SonarQube quality gate is “optional” so the build stays green.**  
**A:** Wire the gate as a required stage on `main`. A decorative scan does not stop a vulnerable merge. The token is a credential, and the project key must match the Sonar project.

**S19. Image scan fails and the team sets the Trivy step to `|| true`.**  
**A:** That deletes the control. Fail the branch on critical findings you have agreed, and allow a time-boxed exception list in Git. Don’t swallow the exit code.

**S20. Deploy job is green and production is still on the old image.**  
**A:** The job updated a value file and never pushed, or it pushed and Argo CD did not refresh, or it `kubectl set image` against the wrong context. A green Jenkins stage means the shell exited 0. Confirm the revision in the cluster.

---

## E. Operations

**S21. You must restore Jenkins after the disk died.**  
**A:** Restore `JENKINS_HOME` (jobs, credentials, plugins, config) from backup, pin plugin versions, and start the same LTS line. Without a backup you recreate jobs from Jenkinsfiles only if every job was Pipeline-as-code. Credentials are not in Git. Test the restore.

**S22. An upgrade broke a plugin and the UI will not load.**  
**A:** Roll back the container image or the apt package to the previous LTS, and restore the matching plugin set. Upgrade in a staging controller first. Don’t “latest” every plugin on the morning of a release.

**S23. Two controllers point at one home directory.**  
**A:** Jenkins is not active-active on one `JENKINS_HOME`. You will corrupt builds and the fingerprint database. High availability here means a warm standby and a backup, or a second controller with its own home for a different set of jobs.

**S24. Configuration as Code says a job exists and the UI shows an old one.**  
**A:** JCasC did not apply, or a person edited the UI and overwrote the file on disk. Make the CasC repo the only writer. Reload and confirm. Drift between UI and Git is the same disease as drift on a cluster.

**S25. Webhook storms from GitHub restarted builds for every comment.**  
**A:** Trigger on push and on labeled pull requests you care about, not on every event. Multibranch indexing on a schedule is a backstop, not a replacement for a webhook, and indexing every minute on a huge org will melt the controller.

**S26. Close it.**  
**A:** Jenkinsfiles live in Git, credentials are bound and not printed, untrusted PRs get no secrets, agents are ephemeral and not the controller, artifacts go to a registry, and production deploy is a protected `main` path that you can trace to a commit. The controller is backed up. Plugins stay on the LTS you tested.
