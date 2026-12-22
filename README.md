# ⚡ Tech Skills — Personal Engineering Mental-Model Hub

> **A lean, low-mess engineering reference library designed for IDE + AI agent workflows.**  
> Built for zero prose clutter, strict markdown table schemas, evergreen enrichment diffs, inline SDLC-cycle questions, and a 45-day notes audit.

> **Start here:** See [`PLAYBOOK.md`](./PLAYBOOK.md) for all high-leverage use cases (on-demand AI mock interviews, resume bullets, LinkedIn posts, 2-tier workflow, and Obsidian Graph View setup).
> **Note:** `Interview Inspire/` is retired/frozen in favor of **inline end-to-end lifecycle questions** inside `Technical Skill/`. (Untouched on disk per the Zero-Destruction guardrail until manually archived/removed.)

---

## ⚡ Quick Navigation

| Track                        | Primary Guides                                                                                                                                                                                                                                                                                                                                                      | Description                                                   |
| :--------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------ |
| **Frontend Engineering**     | [`Frontend.md`](./Technical%20Skill/Frontend/Frontend.md) · [`React JS.md`](./Technical%20Skill/Frontend/React%20JS.md) · [`Next JS.md`](./Technical%20Skill/Frontend/Next%20JS.md)                                                                                                                                                                                 | Web APIs, React 18+ hooks, App Router, SSR/SSG/ISR            |
| **Frontend System Design**   | [`Frontend System Design.md`](./Technical%20Skill/Frontend%20System%20Design/Frontend%20System%20Design.md)                                                                                                                                                                                                                                                         | Protocols (SSE/WS/Webhooks), Security (XSS/CSRF/CSP), Caching |
| **Backend Engineering**      | [`Backend.md`](./Technical%20Skill/Backend/Backend.md) · [`Nodejs+Express.md`](./Technical%20Skill/Backend/Nodejs+Express.md)                                                                                                                                                                                                                                       | Node Event Loop, APIs, PostgreSQL, Redis, Queues, Auth        |
| **Backend System Design**    | [`Backend System Design.md`](./Technical%20Skill/Backend%20System%20Design/Backend%20System%20Design.md) · [`roadmap.sh`](./Technical%20Skill/Backend%20System%20Design/roadmap.sh%20system-design.md)                                                                                                                                                              | Scalability, Sharding, Caching, CAP, Consensus, HLD           |
| **Production System Design** | [`Production System Design.md`](./Technical%20Skill/Production%20System%20Design/Production%20System%20Design.md)                                                                                                                                                                                                                                                   | High Availability, Fault Tolerance, SLOs/SLIs, Zero Downtime  |
| **DevOps & Cloud**           | [`DevOps for Developer.md`](./Technical%20Skill/DevOps%20for%20Developers/DevOps%20for%20Developer.md)                                                                                                                                                                                                                                                              | Linux, Git, Docker, Kubernetes, CI/CD, Nginx, Terraform       |
| **AI Engineering**           | [`AI Engineering Hub`](./Technical%20Skill/AI%20Engineering/AI%20Engineering.md) · [`Core AI`](./Technical%20Skill/AI%20Engineering/Core%20AI/AI%20Engineering%20Concept.md) · [`AI Backend`](./Technical%20Skill/AI%20Engineering/AI%20Backend%20Engineering/AI%20Backend%20Engineering.md) · [`LLMsOps`](./Technical%20Skill/AI%20Engineering/LLMsOps/LLMsOps.md) | Vector Search, RAG, Agentic AI, MCP, vLLM, Evals              |
| **DSA & Algorithms**         | [`DSA.md`](./Technical%20Skill/DSA/DSA.md)                                                                                                                                                                                                                                                                                                                          | Pattern Recognition, Sliding Window, Two Pointers, Trees, DP  |

---

## 🛠️ Repository Scripts

| Script               | Purpose                                                                          | Command                                   |
| :------------------- | :------------------------------------------------------------------------------- | :---------------------------------------- |
| **Table Prettifier** | Aligns all vertical `\|` pipes across markdown tables                            | `python scripts/prettify_tables.py --all` |
| **Notes Audit**      | Flags missing `last_audit` dates, notes older than 45 days, and >2,000-word docs | `python scripts/audit_notes.py`           |

---

## 🏛️ Schema Guidelines

All documentation files follow strict reference table formats with **zero prose clutter**:

- **System Design & Protocols** (6 columns): `| Topic / Skill | Core Concepts & Mental Model | Tools & Libraries | Key Techniques | Tradeoffs & Failure Modes | Resources |`
- **Core Syntax & Language APIs** (5 columns): `| Skill | Core Concepts | Tools & Libraries | Key Techniques | Resources |`
- **DevOps & Infrastructure** (5 columns): `| Skill | Core Concepts & Mental Model | Key Commands & Techniques | Tradeoffs & Failure Modes | Resources |`
