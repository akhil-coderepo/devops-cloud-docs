# Maven in CI/CD (Jenkins + GitHub Actions)

Goal: reproducible build → tests → artifact publish → Docker image → scan → deploy.

---

## 1. Standard pipeline stages

```text
Checkout
  -> Setup JDK + Maven
  -> mvn clean verify
  -> publish jar to Artifactory (deploy)
  -> docker build/push
  -> trivy scan
  -> deploy image digest
```

---

## 2. GitHub Actions example

```yaml
name: maven-ci
on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
          cache: maven

      - name: Build & test
        run: mvn -B clean verify

      - name: Deploy to Artifactory
        if: github.ref == 'refs/heads/main'
        env:
          ARTIFACTORY_USER: ${{ secrets.ARTIFACTORY_USER }}
          ARTIFACTORY_TOKEN: ${{ secrets.ARTIFACTORY_TOKEN }}
        run: mvn -B clean deploy -DskipTests

      - name: Build Docker image
        if: github.ref == 'refs/heads/main'
        run: |
          IMAGE=ghcr.io/${{ github.repository }}/app:${{ github.sha }}
          docker build -t "$IMAGE" .
          echo "IMAGE=$IMAGE" >> $GITHUB_ENV

      - name: Trivy scan
        if: github.ref == 'refs/heads/main'
        run: |
          curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin
          trivy image --exit-code 1 --severity HIGH,CRITICAL "$IMAGE"
```

**Outcome:** PRs compile/test; main publishes artifacts/images when secrets exist.

---

## 3. Jenkins declarative example

```groovy
pipeline {
  agent any
  tools {
    jdk 'jdk21'
    maven 'maven-3.10.2'
  }
  environment {
    ARTIFACTORY_USER = credentials('artifactory-user')
    ARTIFACTORY_TOKEN = credentials('artifactory-token')
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Test') {
      steps { sh 'mvn -B clean verify' }
    }
    stage('Publish JAR') {
      when { branch 'main' }
      steps { sh 'mvn -B clean deploy -DskipTests' }
    }
    stage('Docker') {
      when { branch 'main' }
      steps {
        sh '''
          docker build -t myrepo/app:${GIT_COMMIT} .
          trivy image --exit-code 1 --severity HIGH,CRITICAL myrepo/app:${GIT_COMMIT}
          docker push myrepo/app:${GIT_COMMIT}
        '''
      }
    }
  }
  post {
    always {
      junit '**/target/surefire-reports/*.xml'
      archiveArtifacts artifacts: '**/target/*.jar', fingerprint: true, allowEmptyArchive: true
    }
  }
}
```

**Outcome:** Surefire reports in Jenkins UI; jar fingerprinted; image scanned before push.

---

## 4. Versioning strategies in CI

| Strategy | Example | Notes |
|----------|---------|-------|
| Git tag | `1.4.2` | Best for releases |
| `${GIT_SHA}` | `sha-a1b2c3d` | Great for images |
| CI build number | `1.4.2.348` | Traceable |
| SNAPSHOT on feature branches | `1.4.2-SNAPSHOT` | Dev only |

```bash
mvn -B versions:set -DnewVersion=1.4.2 -DgenerateBackupPoms=false
mvn -B clean deploy
```

---

## 5. Caching tips

- Cache `~/.m2/repository` between CI jobs
- Prefer Artifactory remote/cache repo for Central
- Don’t cache corrupted partial downloads blindly

---

## 6. Local simulation of CI

```bash
mvn -B clean verify
mvn -B clean package -DskipTests
docker build -t app:local .
trivy image --severity HIGH,CRITICAL app:local || true
```

**Outcome:** Same stages as CI without Jenkins/GitHub.

---

## 7. Interview soundbite

> CI runs pinned JDK/Maven, `mvn clean verify`, deploys release artifacts to Artifactory, builds a Docker image from the jar, scans with Trivy, and deploys digests—not mutable `latest` tags.
