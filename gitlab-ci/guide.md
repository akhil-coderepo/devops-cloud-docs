# GitLab CI — End to end

GitLab.com or a self-managed GitLab already has the coordinator. You register a runner if the shared runners are not enough, and you commit `.gitlab-ci.yml`.

---

## 1. What runs

| Piece | Meaning |
|-------|---------|
| Pipeline | One run for one commit or one merge request |
| Stage | An ordered column: `test`, then `build`, then `deploy` |
| Job | One script block, one runner, inside a stage |
| Runner | The agent that executes the job. GitLab.com shared runners, or one you register |
| Variable | CI/CD variable. Masked and protected are properties, not hopes |

Jobs in the same stage run in parallel. The next stage starts only if the previous stage succeeded, unless you mark a job `when: always` or `allow_failure`.

---

## 2. First pipeline

`.gitlab-ci.yml` at the repository root:

```yaml
stages:
  - test

unit:
  stage: test
  image: maven:3.9-eclipse-temurin-21
  script:
    - mvn -B -ntp clean verify
```

Push. **Build → Pipelines** shows the run. The job log must show Maven. A pipeline that is “skipped” never matched `rules`.

The `image` is the container the script runs in. It is not the image you deploy, unless you build that later on purpose.

---

## 3. Rules

Run tests on merge requests and on `main`. Deploy only on `main`.

```yaml
unit:
  stage: test
  image: maven:3.9-eclipse-temurin-21
  script:
    - mvn -B -ntp clean verify
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == "main"

deploy:
  stage: deploy
  script:
    - echo deploy "$CI_COMMIT_SHA"
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
  environment: production
```

`only` / `except` are the old syntax. Use `rules`. A job with no rules runs on every push, including branches you did not mean to deploy.

`$CI_COMMIT_SHA` is the commit. Tag images with it.

---

## 4. Variables

**Settings → CI/CD → Variables.**

| Flag | Use |
|------|-----|
| Masked | Log hides the value if it matches the mask rules |
| Protected | Only pipelines on protected branches or tags receive it |
| File | The value is written to a temp file and the variable is the path |

Protect `main`. Mark the production AWS role and the Sonar token protected. A merge request pipeline on an unprotected branch then cannot read them.

Do not put secrets in `.gitlab-ci.yml`. That file is in Git.

---

## 5. Runners

Shared runners on GitLab.com are enough for a lab and for most builds.

A project runner is yours. Register it with a project token, a locked executor, and tags (`docker`, `eks`). Jobs opt in with `tags: [eks]`. An untagged job on a privileged Kubernetes runner will run there if the runner accepts untagged jobs. Turn that off.

```yaml
build-image:
  stage: build
  tags: [docker]
  image: docker:27
  services:
    - docker:27-dind
  script:
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA" .
```

`docker:dind` is a privileged service. Prefer a hosted runner that already isolates builds, or Kaniko / Buildah, over a privileged DinD runner sitting on a production node.

The GitLab container registry is `$CI_REGISTRY` / `$CI_REGISTRY_IMAGE`. `CI_JOB_TOKEN` can push to this project’s registry. It should not be an admin token for the whole instance.

---

## 6. AWS with OIDC

Same idea as GitHub Actions, different issuer.

1. IAM OIDC provider for your GitLab, for example `https://gitlab.com`.
2. Role trust allows `project_path:group/project:ref_type:branch:ref:main`.
3. The job requests an ID token:

```yaml
deploy:
  stage: deploy
  id_tokens:
    AWS_ID_TOKEN:
      aud: https://gitlab.com
  script:
    - >
      aws sts assume-role-with-web-identity
      --role-arn "$AWS_ROLE_ARN"
      --role-session-name "gitlab-$CI_PIPELINE_ID"
      --web-identity-token "$AWS_ID_TOKEN"
      --duration-seconds 3600
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
```

Many teams wrap that in a single `aws-actions`-style script or the GitLab AWS template. The token must be an `id_tokens` entry. A normal variable named `AWS_ID_TOKEN` is not a JWT from GitLab.

`$AWS_ROLE_ARN` is protected. The trust policy names this project and `main`, not the whole group, unless you mean the whole group.

---

## 7. Split the YAML

A 2,000-line `.gitlab-ci.yml` in every repo will drift. Include a template:

```yaml
include:
  - project: platform/ci-templates
    ref: v1.4.0
    file: /templates/maven.yml
```

Pin `ref` to a tag. `ref: main` means a template commit changes every product the same day.

Parent-child pipelines: the parent includes a bridge job with `trigger: include: child.yml`. Use that when a monorepo should only run the service that changed. The child does not automatically get the parent’s protected variables unless you forward them. Forward on purpose.

---

## 8. Integrate, in order

1. Unit tests in the `test` stage on merge requests.
2. Sonar scanner with a protected token, quality gate on `main`. See [../sonarqube/](../sonarqube/).
3. Image build, Trivy, push to the GitLab registry or to ECR with the OIDC role. See [../trivy/](../trivy/).
4. Deploy job only on `main`, environment `production`, protected variables.
5. Prefer committing the image tag and letting Argo CD sync, instead of `kubectl` from the runner. See [../argocd/guide.md](../argocd/guide.md).

Artifacts pass files to a later job (`artifacts: paths`). Cache is for dependencies (`cache: key: files: [pom.xml]` plus a prefix). Do not use cache as the only copy of a release binary. Caches are evicted. Artifacts expire. A release image lives in a registry.

---

## 9. Done when

- A merge request pipeline runs tests and does not receive protected variables.
- `main` is a protected branch.
- A deploy job can assume the AWS role and cannot be started from a feature branch.
- Runners that are privileged are tagged, locked to the projects that need them, and do not accept untagged jobs.
- The template include is a tag, not a moving branch.
