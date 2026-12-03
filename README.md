### Hi there, I'm Eren Koçak 👋 | From CAD to Cloud & Containers 🐳

Former Architect turned **DevOps & Cloud Engineer**, bringing structural precision and systems thinking into automated cloud infrastructure, CI/CD pipelines, and resilient Kubernetes platforms.

---

### 🛠️ Core Tech Stack & Architecture

- **Cloud & IaC:** AWS (VPC, EC2, RDS, S3, IAM, EKS, ECR), Terraform (Modular Architecture, Remote State, FinOps Guardrails)
- **Containers & Orchestration:** Docker (Multi-Stage Builds), Kubernetes (CKA Track), Red Hat OpenShift, Helm
- **CI/CD & GitOps:** Jenkins (Declarative Pipelines), ArgoCD, GitHub Webhooks
- **DevSecOps & Governance:** Aqua Security Trivy (CVE Scanning), Open Policy Agent (OPA / Rego v1), OIDC / IRSA, IMDSv2
- **SRE & Observability:** Prometheus, Grafana (Provisioning as Code), Alertmanager, Chaos Engineering, Autonomous Self-Healing (Python / Bash)

---

### 🏗️ Featured End-to-End Architecture

- **Cloud Infrastructure:** Multi-AZ 3-Tier AWS VPCs, isolated database subnets, S3 VPC Endpoints, and DRY modular environments (`dev`/`prod`).
- **Automated Delivery:** Keyless IAM-authenticated CI/CD pipelines building hardened containers, enforcing Trivy security gates, and syncing to AWS EKS via ArgoCD.
- **Reliability & Self-Healing:** Custom PromQL alerting (`CPU > 80%`), OPA security/cost admission policies, and automated MTTR post-mortem remediation.
[🔗 Connect with me on LinkedIn](https://www.linkedin.com/in/eerenkocak/)

```mermaid
flowchart TD
    subgraph IaC [1. Cloud & IaC - Terraform]
        VPC[Multi-AZ AWS VPC] --> EKS[AWS EKS Cluster]
    end

    subgraph CICD [2. CI/CD & DevSecOps]
        Code[Git Push] --> Jenkins[Jenkins Pipeline]
        Jenkins --> Trivy{Trivy CVE Gate}
        Trivy -->|Pass| ECR[AWS ECR]
    end

    subgraph GitOps [3. GitOps Delivery]
        ECR --> Argo[ArgoCD Sync]
        Argo --> EKS
        OPA[OPA Rego Policies] -.-> EKS
    end

    subgraph SRE [4. SRE & Self-Healing]
        EKS --> Prom[Prometheus & Alertmanager]
        Prom -->|High CPU Alert| Heal[Auto-Remediation & Post-Mortem]
        Heal -.-> EKS
    end

    IaC ~~~ CICD
    CICD ~~~ GitOps
    GitOps ~~~ SRE
```


