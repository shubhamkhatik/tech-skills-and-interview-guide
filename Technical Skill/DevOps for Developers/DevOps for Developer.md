<!-- last_audit: 2026-12-22 | ttl: 120 -->

# DevOps for Developers — SDLC Lifecycle Hub

> **Mental Model:** Just like an app flows `Frontend → Backend → DBMS`, DevOps flows **Code & CI/CD → Package & Deploy → Monitor & IaC → Security (across all stages)**.  
> **Depends on:** [Backend.md](../Backend/Backend.md) · **Used with:** [Production System Design](../Production%20System%20Design/Production%20System%20Design.md)

```mermaid
flowchart LR
    A["01. Code, Build & CI/CD<br/>(Linux, Git, CI/CD)"] --> B["02. Package, Deploy & Infra<br/>(Docker, AWS, Kubernetes)"]
    B --> C["03. Monitor & IaC<br/>(Observability, Terraform, GitOps)"]
    D["04. Security Basics<br/>(IAM, Secrets, TLS, CVEs)"] -.-> A
    D -.-> B
    D -.-> C
    C --> E["Scenarios.md<br/>(Timeless Incidents)"]
```

| Stage | File | What It Covers | TTL |
| :---: | :--- | :--- | :--- |
| **01** | [01-Code-Build-CICD.md](./01-Code-Build-CICD.md) | Linux & Terminal, Git & Version Control, CI/CD Pipelines | `120` |
| **02** | [02-Package-Deploy-Infra.md](./02-Package-Deploy-Infra.md) | Docker & Containerization, AWS for Developers, Kubernetes Basics | `120` |
| **03** | [03-Monitor-IaC.md](./03-Monitor-IaC.md) | Monitoring & Observability (Logs/Metrics/Traces), Terraform, Pulumi, GitOps | `120` |
| **04** | [04-Security-Basics.md](./04-Security-Basics.md) | IAM/OIDC, Secrets Management, TLS/VPC, Container Scanning, CI Hardening | `30` |
| **★** | [Scenarios.md](./Scenarios.md) | 12 timeless DevOps & SRE incident/debugging scenarios (zero answers) | `365` |
