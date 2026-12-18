# Jenkins — Configure and integrate

Install is [README.md](./README.md) (image `jenkins/jenkins:2.580.3-lts-jdk21`). Do that first. This file is the path after the UI is up. Questions: [interview-questions.md](./interview-questions.md), section A through E, in that order.

---

## 1. Confirm the controller

1. Open `http://localhost:8080`.
2. Initial admin password is in the container:

```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

3. Install the suggested plugins. Create an admin user that is not the setup wizard default left in a bookmark.
4. Set **Jenkins URL** to the address agents will use. `localhost` inside an agent pod is the pod, not the controller.

Stop here if the UI does not load. Do not write a pipeline against a half-installed controller.

---

## 2. One pipeline in Git

1. Put this in a repo as `Jenkinsfile`:

```groovy
pipeline {
  agent any
  stages {
    stage('build') {
      steps {
        sh 'echo building ${BRANCH_NAME}'
      }
    }
  }
}
```

2. New Item → Pipeline, or Multibranch Pipeline if the repo has branches. Definition: Pipeline script from SCM. Branch: `main`.
3. Build. The log must show the echo. A green build that never checked out Git is the wrong job type.

`BRANCH_NAME` exists on Multibranch. A plain Pipeline job needs a parameter or a hardcoded branch until you switch.

---

## 3. Credentials

1. Manage Jenkins → Credentials → System → Global → Add **Username with password** or **Secret text**. Give it an ID, for example `github-read`.
2. In the Jenkinsfile, bind it inside the stage that uses it:

```groovy
withCredentials([string(credentialsId: 'github-read', variable: 'TOKEN')]) {
  sh 'curl -fsS -H "Authorization: Bearer $TOKEN" https://api.github.com/user >/dev/null'
}
```

3. Open the console log. The token must be masked. If you see the raw value, you printed it yourself (`set -x` or `echo $TOKEN`). Rotate it.

Do not paste the same AWS key into forty jobs. One credential ID. On Kubernetes agents, prefer IRSA on the agent ServiceAccount and no static key at all.

---

## 4. Move the build off the controller

1. Install the Kubernetes plugin only if the controller can reach a cluster. Create a pod template with a container that has `git` and a JRE, plus requests.
2. Point the Jenkins URL and the tunnel (port 50000) at an address the pod can route to.
3. Set the Jenkinsfile `agent { label 'java' }` to that template.
4. Run the job. `kubectl get pods` should show a short-lived agent. The controller CPU should stay flat.

If the pod is Pending, fix scheduling before you touch the Jenkinsfile again. If it runs and disconnects, the controller URL is wrong from inside the cluster.

---

## 5. Integrate the rest of the toolchain

In this order, on `main` only:

1. **Maven.** `sh 'mvn -B clean package'` with the JDK you pinned. Settings for Artifactory come from a bound `settings.xml`, not from a laptop file. See [../maven/](../maven/) and [../jfrog/](../jfrog/).
2. **Tests.** The stage fails the build on a non-zero exit. Do not add `|| true`.
3. **SonarQube.** Scanner token is a credential. Quality gate is required on `main`. See [../sonarqube/](../sonarqube/).
4. **Image.** Build, tag with the Git SHA, scan with Trivy, push to ECR. Fail on the severity you agreed. See [../trivy/](../trivy/).
5. **Deploy.** The job updates Git (image tag in Helm values) or calls a protected deploy. Production is not `ssh` from a feature branch. Delivery to the cluster belongs to [../argocd/guide.md](../argocd/guide.md) or a job that only `main` can run.

Protect `main`: webhook on push, not a poll every minute, and no credentials on pull requests from forks.

---

## 6. Keep it restorable

`JENKINS_HOME` holds jobs, credentials, and plugins. Back it up. Restore onto the same LTS line. Plugins are pinned. An upgrade is a staging controller first.

Two controllers must not share one home directory.
