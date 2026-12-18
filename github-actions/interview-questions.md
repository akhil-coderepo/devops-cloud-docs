# GitHub Actions Interview Questions

Read [guide.md](./guide.md) in order. Questions follow that path.

---

## 1. What it is

**Q1. Where does a workflow live, and what starts it?**  
**A:** `.github/workflows/*.yml` in the repository. An event starts it: push, pull request, schedule, or a manual `workflow_dispatch`. There is no Jenkins controller to install.

**Q2. Job versus step.**  
**A:** A job is one runner. Steps in a job share the workspace and run in order. Jobs run in parallel unless `needs` orders them. A failed step fails the job unless you set `continue-on-error`.

**Q3. Why is the build “successful” and the tests never ran?**  
**A:** The workflow did not check out the repo, the path filter excluded the commit, or the test command’s failure was hidden (`|| true`, `continue-on-error`). Open the log for that step. A green workflow only means the steps you wrote exited 0.

**Q4. `GITHUB_TOKEN` versus a PAT.**  
**A:** `GITHUB_TOKEN` is minted for the run and dies with it. A PAT is a user credential stored as a secret. Prefer the token. Grant it the smallest `permissions` block. A PAT in secrets is a long-lived key with whatever scopes the user clicked.

---

## 2. Configure

**Q5. Pull requests from forks cannot see secrets. A developer wants that turned off.**  
**A:** Leave it on. A fork’s workflow can print secrets. Require the workflow from the base repository (`pull_request_target` is dangerous if you then check out the fork and run its code). Test forks without production credentials.

**Q6. You need the AWS account id in the workflow and it is not a secret.**  
**A:** A variable (`vars.AWS_ACCOUNT`), not a secret. Secrets are for tokens and private keys. Stuffing a region into a secret makes the logs harder to debug and does not add safety.

**Q7. Two deploys to production started from two merges.**  
**A:** There is no `concurrency` group. Add `group: production` and `cancel-in-progress: false` so the second run waits. Cancelling an in-progress apply can leave Terraform half-finished.

**Q8. The Maven job is slow on every commit.**  
**A:** Cache the Maven repository (`actions/setup-java` with `cache: maven` or `actions/cache`). Do not cache the build output and call it a cache hit if the source changed. Pin the Java version so the cache key is stable.

---

## 3. Integrate AWS

**Q9. Walk OIDC to AWS.**  
**A:** GitHub is an OIDC provider. The job requests an ID token (`permissions: id-token: write`). AWS STS trusts that issuer and the `sub` claim (`repo:org/name:ref:refs/heads/main`). `configure-aws-credentials` assumes the role. The next step uses the default credential chain. No access key in the secret store.

**Q10. `get-caller-identity` shows the wrong role.**  
**A:** The trust policy’s `sub` does not match this repo and ref, the workflow assumed a different ARN, or a static key in `env` overrode the role. Remove static keys. Fix the condition. A trust of `repo:org/*` is wider than this repository.

**Q11. The assume-role step says it cannot request an OIDC token.**  
**A:** The workflow permissions do not include `id-token: write`, or the organization default permissions are read-only and this job did not opt in. This is not an IAM policy bug yet. Fix the workflow, then the role trust.

**Q12. Where should `terraform apply` be allowed to run?**  
**A:** A job with `environment: production`, required reviewers, and a role that only `main` can assume. Pull requests run `plan` with a read-only role. The plan output is not applied from a laptop. See [../terraform/](../terraform/).

---

## 4. Supply chain

**Q13. An action update broke every repository on Monday.**  
**A:** Callers used `@main` or a floating major tag that moved. Pin reusable workflows and third-party actions to a tag you control or to a commit SHA. Renovate or Dependabot can bump the pin in a pull request so you see the diff.

**Q14. A third-party action ran in a workflow that has `contents: write`.**  
**A:** That action’s code runs in the job and can use the token. Pin it, read it, and drop permissions the job does not need. Prefer official actions or a copy in your org. `pull_request_target` plus a checkout of the PR head plus a write token is how a pull request pushes to your default branch.

**Q15. You need a private module from another repository.**  
**A:** Checkout that repo with a token that can read it, or publish the module to a registry. `GITHUB_TOKEN` from repo A cannot read repo B unless you give it that access (a GitHub App or a fine-grained token). Do not use a personal admin PAT.

---

## 5. Incidents

**Q16. A secret appeared in the log.**  
**A:** Rotate it. Masking only matches the exact secret string. Someone echoed it in pieces or used it as a command-line argument that the runner recorded. Move the value to a secret, stop printing it, and restrict the workflow to `main` until you are done.

**Q17. A self-hosted runner on a shared EC2 instance executed a pull request.**  
**A:** Treat the instance as untrusted. Public or fork workflows must not target that runner label. Rebuild the instance. A label such as `self-hosted` with no isolation is a shared admin shell.

**Q18. Production deployed the pull request branch.**  
**A:** The deploy job’s `if` did not require `github.ref == 'refs/heads/main'`, and the environment had no protection. Add both. Environment protection is the gate a bad `if` does not replace by itself, and the `if` is the gate a missing environment does not replace.

**Q19. Artifacts from a failed build were reused as the release.**  
**A:** A later job downloaded an old artifact name. Upload the artifact with the SHA in the name, and only deploy from the job that just built it (`needs`). Do not “pick the latest artifact” from the Actions UI as a release process.

**Q20. Close it.**  
**A:** Workflows are code in `.github/workflows`. Pull requests run tests without production secrets. `main` assumes an AWS role with OIDC, scoped to that repo and branch. Production is an environment with a reviewer and a concurrency group. Actions are pinned. `GITHUB_TOKEN` is least privilege. Delivery to the cluster is still GitOps after the image tag is known.
