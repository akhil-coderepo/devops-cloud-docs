# JFrog Artifactory — Complete DevOps Learning Hub

Binary repository manager for Maven/npm/Docker/etc. This hub focuses on **Artifactory OSS** for labs, with clear notes on what Enterprise/Pro adds.

**Owner:** [akhil-coderepo](https://github.com/akhil-coderepo)  
**Verified reference version:** Artifactory OSS **7.161.26** (pin in real installs)  
**Docs:** https://jfrog.com/help/ / https://docs.jfrog.com/

Related Maven flow: [`../maven/`](../maven/)

---

## Documents

| # | File | Purpose |
|---|------|---------|
| 1 | [oss-vs-enterprise.md](./oss-vs-enterprise.md) | OSS vs Pro/Enterprise capabilities |
| 2 | [installation-local.md](./installation-local.md) | Local Docker Compose lab |
| 3 | [installation-linux.md](./installation-linux.md) | Linux server / compose production-ish setup |
| 4 | [ui-configuration.md](./ui-configuration.md) | **UI setup:** users, tokens, repos, permissions, proxy, cleanup |
| 5 | [repositories-versioning-auth.md](./repositories-versioning-auth.md) | Repo types, versioning, users/tokens, permissions |
| 6 | [maven-integration.md](./maven-integration.md) | settings.xml + deploy/resolve from Artifactory |
| 7 | [cicd-integration.md](./cicd-integration.md) | Jenkins/GitHub Actions publish & promote |
| 8 | [troubleshooting.md](./troubleshooting.md) | Auth, storage, performance debug |
| 9 | [interview-questions.md](./interview-questions.md) | Foundations → UI → senior scenarios |

---

## Mental model

```text
Developers / CI
      |
      |  mvn deploy / docker push / curl upload
      v
 Artifactory repositories (local / remote / virtual)
      |
      +--> versioned artifacts (jar/war/docker layers/...)
      |
      +--> CI downloads approved versions for Docker/runtime deploy
```

**Problem it solves:** one governed place to store, version, secure, and distribute build outputs instead of random shares and Jenkins workspaces.
