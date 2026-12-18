# DevOps & Cloud Documentation Hub

Curated, working installation guides for core open-source DevOps tools. Maintained for hands-on labs, production bootstrap, and interview prep.

**Owner:** [akhil-coderepo](https://github.com/akhil-coderepo)  
**Last verified:** December 2026

---

## Tools Covered

| Tool | Folder | Latest Version (verified) | Primary Install Path |
|------|--------|---------------------------|----------------------|
| Jenkins | [`jenkins/`](./jenkins/) | **2.580.3 LTS** | Docker + apt, scenario interviews |
| Apache Kafka | [`kafka/`](./kafka/) | **4.4.0** | KRaft install, scenario interviews |
| Keycloak | [`keycloak/`](./keycloak/) | **26.8.2** | IAM hub: vs Cognito/cost, Docker/EKS, realms/clients, JWT, UI, interviews |
| Kong API Gateway | [`kong/`](./kong/) | **3.9.5 (OSS)** | DB-less + Postgres, scenario interviews |
| Docker | [`docker/`](./docker/) | **Engine 29.10.1** (full hub) | Layers, golden images, multi-stage, install, Compose, interviews w/ commands+outputs |
| Trivy | [`trivy/`](./trivy/) | Image CVE scanning | Install, scan, fix→rebuild→rescan, best practices, interview Qs |
| Maven | [`maven/`](./maven/) | **3.10.2** | Local/Linux install, lifecycle, POM/settings, artifacts, Java Dockerfile, CI/CD, interviews |
| JFrog Artifactory | [`jfrog/`](./jfrog/) | **OSS 7.161.26** | OSS vs EE, install, repos/auth/versioning, Maven+CI integration, interviews |
| Kubernetes | [`kubernetes/`](./kubernetes/) | **1.37.3** | Install, configure/operate guide, 203 scenario interviews |
| Argo CD | [`argocd/`](./argocd/) | stable channel | GitOps install, AppProject, ApplicationSet, scenario interviews |
| Linux | [`linux/`](./linux/) | Ubuntu / RHEL-like | Consolidated hub (4 guides): fundamentals, commands/ops, administration, interviews |
| SonarQube | [`sonarqube/`](./sonarqube/) | **Community Build 26.11.0.134175** | Static analysis: install, UI, Java/Node/Python, CI/CD, quality gates, interviews |
| Git | [`git/`](./git/) | SCM end-to-end | Commands, workflows, GitHub/GitLab/Bitbucket, protected branches, secret scanning, submodules, interviews |
| Terraform | [`terraform/`](./terraform/) | IaC end-to-end | vs CFN/Bicep, multi-account modules, state/import, HCP/Enterprise, scenario interviews |
| Helm | [`helm/`](./helm/) | **4.3.2** | Charts, values, repos, multi-env/cluster/ns, commands, scenario interviews |
| Observability | [`observability/`](./observability/) | Prom/Grafana/Loki/AM | Multi-cluster EKS Helm, dashboards, alerts, large scenario interviews |
| GitHub Actions | [`github-actions/`](./github-actions/) | Workflows on GitHub | CI, OIDC to AWS, environments, scenario interviews |
| GitLab CI | [`gitlab-ci/`](./gitlab-ci/) | `.gitlab-ci.yml` + runners | Pipelines, protected variables, OIDC to AWS, scenario interviews |

---

## Quick Start

```bash
git clone https://github.com/akhil-coderepo/devops-cloud-docs.git
cd devops-cloud-docs
```

Open any tool folder and follow `README.md`. Each guide includes:

1. Prerequisites  
2. Latest-version install steps (working commands)  
3. Verification checklist  
4. Common troubleshooting  
5. Interview talking points  

---

## Recommended Forks (AWS + Azure + DevOps)

See [`recommended-forks/README.md`](./recommended-forks/README.md) for the **Top 10** GitHub repositories to fork for interviews and daily work.

---

## Repo Layout

```
devops-cloud-docs/
├── README.md
├── jenkins/
├── kafka/
├── keycloak/
├── kong/
├── docker/
├── trivy/
├── maven/
├── jfrog/
├── kubernetes/
├── argocd/
├── linux/
├── sonarqube/
├── git/
├── terraform/
├── helm/
├── observability/
├── github-actions/
├── gitlab-ci/
└── recommended-forks/
```

Each tool lives in its **own folder** so you can grow it into a dedicated repo later if needed.

---

## Contribution Notes

- Prefer official docs links and pin versions in examples.  
- Keep commands copy-paste ready for Ubuntu 22.04/24.04/26.04 LTS.  
- Mark breaking changes when upstream releases ship.
