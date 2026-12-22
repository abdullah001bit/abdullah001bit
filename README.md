# Hi, I'm Abdullah

**Cloud & DevOps Engineer** | AWS Certified Solutions Architect – Associate | CCNA

I trained as a cloud engineer at Mobily for 7 months, and I work with Azure, Kubernetes and Terraform.
I build the path from a commit to a running service: tested, scanned, deployed from Git and monitored.
I'm open to Cloud and DevOps roles.

## Experience and certifications

- **Cloud Engineer Trainee, Mobily** (7 months)
- **AWS Certified Solutions Architect – Associate** (Amazon Web Services)
- **CCNA: Cisco Certified Network Associate** (Cisco)

## Featured project

### [Task Manager on AKS](https://github.com/abdullah001bit/taskmanager-devops)

A personal project: a small React and FastAPI app with a complete delivery pipeline on Azure Kubernetes Service.

```mermaid
flowchart LR
  push[git push] --> ci[GitHub Actions<br/>tests and scans]
  ci -->|OIDC| acr[Container Registry]
  acr --> dev[Argo CD<br/>dev]
  dev -->|promote| prod[Argo CD<br/>prod]
  prod --> mon[Prometheus<br/>Grafana, Loki]
```

- **Infrastructure as code:** 25 Azure resources created and removed with Terraform.
- **No stored cloud credentials:** GitHub signs in to Azure with OIDC, and the pods read Key Vault with workload identity.
- **GitOps:** Argo CD deploys dev and prod, including a practised rollback of prod.
- **Load test:** 41,242 requests with no failures during a rolling update, while the autoscaler went from 2 to 4 pods.
- **Incident drill:** a planned database outage, recovered in 4 min 18 s, with a tested backup restore and a [postmortem](https://github.com/abdullah001bit/taskmanager-devops/blob/main/docs/postmortem-2026-12-22.md).

![Grafana dashboard during the load test](grafana.png)

<sub>Grafana during the load test. The Azure environment was deleted afterwards to save cost, and Terraform can build it again.</sub>

## Tools I have used

| Area | Tools |
| --- | --- |
| Cloud | Azure (AKS, Container Registry, Key Vault, managed identities) |
| Infrastructure as code | Terraform |
| Containers | Docker, Kubernetes, Helm |
| CI/CD and GitOps | GitHub Actions, Argo CD |
| Monitoring | Prometheus, Grafana, Loki, Alertmanager |
| Security | Trivy, Gitleaks, RBAC, network policies |
| Languages | Python, Bash, JavaScript |
