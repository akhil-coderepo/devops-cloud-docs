# GitHub Actions — End to end

You do not install a controller. You add a workflow file and push it. GitHub runs it.

---

## 1. What runs

| Piece | Meaning |
|-------|---------|
| Workflow | A YAML file in `.github/workflows/` |
| Event | What starts it: `push`, `pull_request`, `workflow_dispatch` |
| Job | A set of steps on one runner. Jobs run in parallel unless one `needs` another |
| Step | One shell command or one action (`uses:`) |
| Runner | The machine. `ubuntu-latest` is GitHub-hosted |
| `GITHUB_TOKEN` | A token GitHub creates for this run. It is not your personal PAT |

---

## 2. First workflow

Create `.github/workflows/ci.yml`:

```yaml
name: ci
on:
  push:
    branches: [main]
  pull_request:
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "ref is ${{ github.ref }}"
```

Commit and push. Open the **Actions** tab. The run is green only if every step exited 0.

`actions/checkout` is required. Without it the runner has an empty workspace and your build script is not there.

---

## 3. A real build

Pin the runtime. Fail the job when tests fail. Do not hide the exit code.

```yaml
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "21"
          cache: maven
      - run: mvn -B -ntp clean verify
```

Maven details are in [../maven/](../maven/). The cache key is there so the second run does not download the world. The cache is not a substitute for a lockfile.

---

## 4. Secrets

Repository **Settings → Secrets and variables → Actions**.

```yaml
      - run: echo "token length ${#TOKEN}"
        env:
          TOKEN: ${{ secrets.SONAR_TOKEN }}
```

The log masks values that came from secrets. It does not mask a secret you printed after splitting it. Fork pull requests do not receive repository secrets. That is the protection. Do not turn on “secrets for forks” to make a demo pass.

Variables (non-secret) are `vars.AWS_REGION`. Use those for region and account id. Use secrets only for material that must stay hidden.

---

## 5. AWS without a long-lived key

This is the production path.

1. In AWS, an IAM OIDC identity provider for `token.actions.githubusercontent.com`.
2. An IAM role whose trust policy allows only `repo:ORG/NAME:ref:refs/heads/main` (and the audience `sts.amazonaws.com`).
3. The workflow asks for a token and assumes that role:

```yaml
permissions:
  id-token: write
  contents: read
jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/gha-main
          aws-region: us-east-1
      - run: aws sts get-caller-identity
```

`permissions.id-token: write` is what allows the OIDC token. A workflow with `permissions: {}` cannot assume the role.

Do not store `AWS_ACCESS_KEY_ID` in secrets if this role exists. A key in secrets is valid until someone remembers to rotate it. The OIDC role is valid for one job.

Tighten the trust policy. `repo:ORG/*` lets every repository in the org deploy. Production roles trust `main` on one repository.

---

## 6. Environments

Create an environment named `production` with required reviewers.

```yaml
  deploy:
    needs: test
    runs-on: ubuntu-latest
    environment: production
    steps:
      - run: echo deploy
```

The job waits until a reviewer approves. Environment secrets override repository secrets of the same name. Use that so the production role ARN is not available to a pull-request job.

`workflow_dispatch` is the button for a human. It is not a replacement for the review if the workflow can still be triggered by a push.

---

## 7. Reuse and scope

A job that copies the same ten steps into fifteen repositories will drift. A reusable workflow is a file you call:

```yaml
jobs:
  call:
    uses: ORG/ci-templates/.github/workflows/maven.yml@v1
    secrets: inherit
```

Pin the caller to a tag (`@v1`) or a full SHA. `@main` means a commit to the template changes every caller today.

`concurrency` stops two deploys of the same environment:

```yaml
concurrency:
  group: production
  cancel-in-progress: false
```

Cancel in-progress is right for tests. It is wrong for a production apply that already started.

Default `GITHUB_TOKEN` permissions should be read-only at the organization if you can set that. Each workflow then opts in (`contents: read`, `pull-requests: write` only when it comments). A token that can push to every repo is how a compromised action rewrites `main`.

---

## 8. Integrate the rest, in order

On `main`, after tests:

1. Build the jar (Maven) or the image (Docker).
2. Scan with Trivy. Fail on the severity you agreed. See [../trivy/](../trivy/).
3. Push the image to ECR with the role from section 5. Tag is the Git SHA, not `latest`.
4. Either open a commit that bumps the Helm values, or assume a deploy role and run `terraform apply` / `helm upgrade` only from the `production` environment.
5. Prefer writing the new tag to Git and letting [Argo CD](../argocd/guide.md) sync, so Actions is CI and Argo CD is delivery.

Self-hosted runners are for special hardware or a private network. A self-hosted runner on a production EKS node, with a workflow that can run any YAML from a pull request, is remote code execution on that node. Public repositories should use GitHub-hosted runners.

---

## 9. Done when

- A pull request runs tests and cannot read production secrets.
- `main` can assume one AWS role and `get-caller-identity` shows that role.
- A second push while a deploy is running does not start a second production apply.
- The workflow file is reviewed like application code. Actions are pinned (`@v4` at least, a SHA if the org requires it).
