# Artifactory in CI/CD

---

## 1. Reference pipeline

```text
mvn verify
  -> mvn deploy (jar to Artifactory)
  -> docker build (from jar)
  -> trivy scan
  -> docker push registry
  -> (optional) promote artifact/image between stages
```

---

## 2. GitHub Actions publish snippet

```yaml
- name: Publish to Artifactory
  env:
    ARTIFACTORY_USER: ${{ secrets.ARTIFACTORY_USER }}
    ARTIFACTORY_TOKEN: ${{ secrets.ARTIFACTORY_TOKEN }}
  run: mvn -B clean deploy -DskipTests
```

Store `settings.xml` in repo **without secrets**, or generate it in the job:

```bash
cat > settings.xml <<EOF
<settings>
  <servers>
    <server>
      <id>jfrog-releases</id>
      <username>\${env.ARTIFACTORY_USER}</username>
      <password>\${env.ARTIFACTORY_TOKEN}</password>
    </server>
  </servers>
</settings>
EOF
mvn -s settings.xml -B clean deploy
```

---

## 3. Jenkins snippet

```groovy
withCredentials([usernamePassword(credentialsId: 'artifactory-ci',
                                  usernameVariable: 'ARTIFACTORY_USER',
                                  passwordVariable: 'ARTIFACTORY_TOKEN')]) {
  sh 'mvn -B clean deploy'
}
```

Optional: Jenkins Artifactory plugin for build-info — nice-to-have, not required to understand concepts.

---

## 4. Promotion concept (senior talking point)

1. CI deploys `1.4.2` to `libs-dev-local` or snapshot  
2. After QA sign-off, **promote** same bits to `libs-release-local` / prod virtual  
3. Deploy systems only read from prod repos  

Even if your OSS lab promotes by re-upload/copy, the *idea* is: **same bytes move through quality gates**.

---

## 5. Local simulation

```bash
export ARTIFACTORY_USER=admin
export ARTIFACTORY_TOKEN=****
mvn -B clean deploy
curl -u "$ARTIFACTORY_USER:$ARTIFACTORY_TOKEN" \
  -I "http://localhost:8082/artifactory/libs-release-local/com/example/demo/1.0.0/demo-1.0.0.jar"
```

**Outcome:** HEAD/GET succeeds for published artifact.

---

## 6. Interview soundbite

> CI authenticates with a least-privilege token, runs `mvn deploy` to Artifactory, then builds/pushes container images. Production consumes promoted immutable versions only.
