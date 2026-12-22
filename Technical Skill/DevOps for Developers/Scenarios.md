<!-- last_audit: 2026-12-22 | ttl: 365 -->

# DevOps & SRE — Timeless Scenarios & Incidents

> **Rule:** Evergreen, high-signal incidents & architecture scenarios that don't go stale (rescued from retiring `Interview Inspire/software-engineering/devops/devops.md`). Zero answers — use for recall & on-demand AI grilling.  
> **Depends on:** [DevOps for Developer](./DevOps%20for%20Developer.md) · [01. Code, Build & CI/CD](./01-Code-Build-CICD.md) · [02. Package, Deploy & Infra](./02-Package-Deploy-Infra.md) · [03. Monitor & IaC](./03-Monitor-IaC.md) · [04. Security Basics](./04-Security-Basics.md)

---

## 1. Linux, Processes & Networking
1. A server hits **100% disk full** even though `du -sh` looks normal — explain **inodes** and deleted-but-open log files (`lsof +L1`).
2. Trace a request from browser to container: **DNS → TCP/TLS handshake → Reverse Proxy (Nginx) → Upstream App** and name the exact failure code (`502` vs `503` vs `504`).
3. Debug **high CPU vs high load average** (I/O wait vs runnable processes) using `top`/`htop`, `vmstat`, `ss -tulpn`, and `journalctl`.

## 2. Docker & Containers
4. Why does a Node/Python app ignore `SIGTERM` inside Docker and hang 10 seconds before `SIGKILL`? (**PID 1** signal forwarding / exec vs shell `CMD`).
5. Explain how to shrink a **1.2 GB Node Docker image** down to ~150 MB without breaking builds (multi-stage build, `.dockerignore`, layer ordering, non-root).

## 3. Kubernetes & Deployment Strategies
6. Diagnose the Big 3 K8s failures: **`ImagePullBackOff`**, **`CrashLoopBackOff`**, and **`OOMKilled` (`exit code 137`)**.
7. Compare **Rolling Update vs Blue-Green vs Canary** deployments (rollback speed, cost, DB migration safety).
8. Why does a misconfigured **Liveness Probe** cause cascading restarts during a temporary DB slowdown (and how **Readiness Probe** differs)?

## 4. CI/CD, IaC & Security
9. Handle **Terraform state drift** and prevent concurrent `terraform apply` corruption (remote S3 backend + DynamoDB/native lock).
10. Design a **zero-downtime secrets rotation** flow so running pods don't immediately throw `401` when credentials roll.

## 5. Observability & SRE
11. Choose the right **Prometheus metric type**: **Counter vs Gauge vs Histogram vs Summary** (and why averages lie compared to P95/P99).
12. Explain **distributed tracing context propagation** (`traceparent` / W3C Trace Context) across an API gateway, backend, queue, and worker.
