<!-- last_audit: 2026-12-22 | ttl: 30 -->

# DevOps — 04. Security Basics (DevSecOps)

**Hub:** [DevOps for Developer](./DevOps%20for%20Developer.md) · **Depends on:** [02. Package, Deploy & Infra](./02-Package-Deploy-Infra.md) · **Used with:** [03. Monitor & IaC](./03-Monitor-IaC.md) · [Scenarios](./Scenarios.md)

> **Mental Model:** Security is not a final step before launch — it runs across the whole lifecycle: **who can access what (IAM)**, **where secrets live**, **how traffic is encrypted (TLS)**, and **what vulnerabilities sit in your image/dependencies**.

| Topic | Core Concepts & Mental Model | Tools & Standards | Key Techniques / Gotchas |
| :--- | :--- | :--- | :--- |
| **IAM & Least Privilege** | Give every user, container, and CI job *only* the exact permissions it needs — never `AdministratorAccess` | AWS IAM Roles, OIDC Federation (GitHub Actions → AWS) | Use **short-lived OIDC tokens** instead of static `AWS_ACCESS_KEY_ID` secrets in CI |
| **Secrets Management** | Never hardcode API keys or `.env` files in Git or Docker image layers (`ENV` leaks in history) | AWS Secrets Manager, SSM Parameter Store, HashiCorp Vault, Doppler | Rotate keys automatically; add `gitleaks` / secret scanning pre-commit & in CI |
| **TLS & Network Boundaries** | Encrypt traffic in transit (`HTTPS` / `TLS 1.3`) and isolate databases in **private subnets** | Let's Encrypt / ACM, Nginx / Cloudflare, AWS Security Groups / VPC | Never expose Postgres/Redis ports (`5432`, `6379`) to `0.0.0.0/0` |
| **Container & Dependency Scanning** | Catch known CVEs in base images and npm/pip packages *before* deploy | Trivy, Snyk, Dependabot, `npm audit`, Docker distroless/alpine images | Pin base image digests/versions; run containers as **non-root user** (`USER node`) |
| **Supply Chain & CI Hardening** | Untrusted PRs or compromised actions can steal secrets during build | Pin GitHub Actions by SHA, minimal `permissions:` block | Never run `pull_request_target` with secrets against untrusted fork code |

---

### Inline End-to-End Lifecycle Questions
1. 🧠 **Mental Model:** Why is committing a secret and deleting it in the next commit *still* a breach?
2. ⚙️ **Implementation:** How does **GitHub Actions OIDC → AWS IAM Role** eliminate long-lived AWS keys in CI?
3. ⚖️ **Tradeoffs:** **Alpine vs Distroless vs full Debian** container images — security surface vs debugging convenience?
4. 📊 **Monitoring:** Which automated scans (**secret scanning, Trivy CVE scan, Dependabot**) should block merges vs warn?
5. 🚨 **Debugging:** A production key leaked publicly — what is the exact **revoke → rotate → audit logs → check blast radius** checklist?
