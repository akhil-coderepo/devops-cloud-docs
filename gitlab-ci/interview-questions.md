# GitLab CI Interview Questions

Read [guide.md](./guide.md) in order. Questions follow that path.

---

## 1. What it is

**Q1. What is a pipeline, a stage, and a job?**  
**A:** A pipeline is one execution for a commit or a merge request. Stages run in order. Jobs in a stage run in parallel on runners. The file is `.gitlab-ci.yml` in the project.

**Q2. The pipeline page says “skipped”.**  
**A:** No job’s `rules` matched this source. A push to a feature branch will skip a job that only runs on `main`. Add a rule for merge requests if tests should run there. This is not a runner outage.

**Q3. Shared runner versus project runner.**  
**A:** Shared runners are the fleet GitLab (or your admin) offers to many projects. A project runner is registered to one project or group. Production deploys and privileged builds belong on runners you tag and lock, not on a shared shell that also builds forks.

**Q4. `image` on the job versus the image you ship.**  
**A:** The job `image` is the build environment (Maven, Docker CLI). The image you ship is the artifact of `docker build` / Kaniko, tagged with `$CI_COMMIT_SHA`, pushed to a registry. They are different images.

---

## 2. Configure

**Q5. `only: main` is in an old file. What do you write now?**  
**A:** `rules:` with `if: $CI_COMMIT_BRANCH == "main"`. Rules are evaluated in order. The first match wins. A later rule does not override an earlier one.

**Q6. A merge request pipeline deployed to production.**  
**A:** The deploy job’s rules matched `merge_request_event`, or there were no rules and the job runs on every pipeline. Restrict deploy to `$CI_COMMIT_BRANCH == "main"`. Protect `main`. Mark deploy variables protected so MR pipelines cannot see them even if the rule is wrong once.

**Q7. Masked variable still showed up in the log.**  
**A:** The value was printed in a way the mask does not cover (split across lines, or too short to mask). Rotate it. Stop echoing it. Masked is not encryption of the script.

**Q8. Two jobs need the same jar.**  
**A:** The build job declares `artifacts`. The later job in a later stage downloads them. `cache` is the wrong tool: it is a best-effort dependency cache, keyed so that a `pom.xml` change misses. `dependencies` limits which artifacts are downloaded.

---

## 3. Runners and registry

**Q9. A job is stuck “pending”.**  
**A:** No runner has the tags, or every matching runner is paused or at its concurrency limit. Look at the job’s tags and at **Settings → CI/CD → Runners**. Adding a minute to the script will not create a runner.

**Q10. Why is Docker-in-Docker a risk?**  
**A:** The DinD service wants a privileged container. That runner can escape into the host if the job is hostile. Do not put that runner on a production node. Do not let it run untagged jobs from every project. Kaniko builds without a privileged daemon.

**Q11. Push to the GitLab registry failed with 403.**  
**A:** The job used a personal token, or `CI_JOB_TOKEN` is not allowed to write to that project’s container registry. For this project, log in to `$CI_REGISTRY` with `gitlab-ci-token` and `$CI_JOB_TOKEN`. Cross-project push needs an explicit allow or a deploy token, not a maintainer’s password.

---

## 4. AWS and other systems

**Q12. Walk GitLab OIDC to AWS.**  
**A:** The job sets `id_tokens` with the audience your IAM provider expects. GitLab signs a JWT for this project, ref, and pipeline. The role trust checks `project_path` and `ref`. The script calls `AssumeRoleWithWebIdentity`. There is no long-lived access key in CI variables.

**Q13. Assume-role works on `main` and fails on a tag pipeline you also trust.**  
**A:** The IAM condition allows `ref_type:branch` and `ref:main` only. A tag pipeline has a different `sub`. Add a second statement for that tag pattern, or deploy only from `main`. Do not open the trust to `*` to make the tag work.

**Q14. Terraform plan on a merge request used the production role.**  
**A:** The plan job was not split from apply. Give merge requests a read-only role (or no AWS at all) and keep the apply role protected and bound to `main`. Review the plan in the merge request. Apply from the protected pipeline. See [../terraform/](../terraform/).

**Q15. Sonar and Trivy in the same pipeline.**  
**A:** Test stage, then a scan stage that fails the pipeline on the quality gate and on the Trivy severity you agreed. Both tokens are protected variables. A green scan that uses `allow_failure: true` does not count. See [../sonarqube/](../sonarqube/) and [../trivy/](../trivy/).

---

## 5. Incidents

**Q16. A template change on `main` broke twenty projects in an hour.**  
**A:** Includes used `ref: main`. Pin `ref` to a tag. Upgrade the tag in one project, then the rest. A template repository needs the same review as an application.

**Q17. A child pipeline did not see the parent’s production variables.**  
**A:** Trigger jobs do not forward variables unless you set `forward`. Forward the ones the child needs. Do not forward all variables into a child that runs unreviewed code from a downstream project.

**Q18. A compromised maintainer’s personal access token was stored as a project variable.**  
**A:** Revoke the PAT. Move the integration to `CI_JOB_TOKEN` or to OIDC. Personal tokens in project variables outlive the person and are valid outside the pipeline. Audit who can read CI variables (Maintainer).

**Q19. Production applied twice at the same time.**  
**A:** Two pipelines on `main` both reached deploy. Use `resource_group: production` so deploy jobs for that environment run one at a time. A manual gate on the environment is the other half. Cancelling a running apply is not a rollback.

**Q20. Close it.**  
**A:** `.gitlab-ci.yml` defines stages and jobs. Merge requests test without protected variables. `main` is protected, deploys with OIDC into AWS, and uses a resource group so two applies do not overlap. Runners that need privilege are tagged and locked. Includes are pinned tags. The image tag is the commit SHA, and the cluster deploy is still GitOps after that tag exists.
