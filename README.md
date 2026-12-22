# ⚡ Tech Skills — Personal Engineering Second Brain

> **A lean, low-token engineering reference library designed for IDE + AI agent workflows.**  
> Uses a **2-tier model** (raw notes in Notion/local disk → distilled summaries here), **UX-first mixed formatting**, **GitHub + Obsidian relative dependency links**, **inline end-to-end lifecycle questions**, and **3 TTL audit buckets (`30 | 120 | 365`)**.

> **Start here:** [`PLAYBOOK.md`](./PLAYBOOK.md) (use cases, prompts & profit guide) · [`INDEX.md`](./INDEX.md) (auto-generated low-token manifest for AI agents) · [`inbox.md`](./inbox.md) (raw dropzone).  
> **Note:** `Interview Inspire/` and `process_issue.yml` are retired/paused in favor of inline lifecycle questions and optional `<domain>/Scenarios.md` files inside `Technical Skill/`. *(Untouched on disk per Zero-Destruction until manually removed.)*

---

## ⚡ Quick Navigation

| Track                        | Primary Guides                                                                                                                                                                                                                                                                                                                                                      | Description                                                    |
| :--------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------- |
| **Frontend Engineering**     | [`Frontend.md`](./Technical%20Skill/Frontend/Frontend.md) · [`React JS.md`](./Technical%20Skill/Frontend/React%20JS.md) · [`Next JS.md`](./Technical%20Skill/Frontend/Next%20JS.md)                                                                                                                                                                                 | Web APIs, React 18+ hooks, App Router, SSR/SSG/ISR             |
| **Frontend System Design**   | [`Frontend System Design.md`](./Technical%20Skill/Frontend%20System%20Design/Frontend%20System%20Design.md)                                                                                                                                                                                                                                                         | Protocols (SSE/WS/Webhooks), Security (XSS/CSRF/CSP), Caching  |
| **Backend Engineering**      | [`Backend.md`](./Technical%20Skill/Backend/Backend.md) · [`Nodejs+Express.md`](./Technical%20Skill/Backend/Nodejs+Express.md)                                                                                                                                                                                                                                       | Node Event Loop, APIs, PostgreSQL, Redis, Queues, Auth         |
| **Backend System Design**    | [`Backend System Design.md`](./Technical%20Skill/Backend%20System%20Design/Backend%20System%20Design.md) · [`roadmap.sh`](./Technical%20Skill/Backend%20System%20Design/roadmap.sh%20system-design.md)                                                                                                                                                              | Scalability, Sharding, Caching, CAP, Consensus, HLD            |
| **Production System Design** | [`Production System Design.md`](./Technical%20Skill/Production%20System%20Design/Production%20System%20Design.md)                                                                                                                                                                                                                                                   | High Availability, Fault Tolerance, SLOs/SLIs, Zero Downtime   |
| **DevOps & Cloud**           | [`DevOps for Developer.md`](./Technical%20Skill/DevOps%20for%20Developers/DevOps%20for%20Developer.md)                                                                                                                                                                                                                                                              | Linux, Git, Docker, Kubernetes, CI/CD, Nginx, Terraform        |
| **AI Engineering**           | [`AI Engineering Hub`](./Technical%20Skill/AI%20Engineering/AI%20Engineering.md) · [`Core AI`](./Technical%20Skill/AI%20Engineering/Core%20AI/AI%20Engineering%20Concept.md) · [`AI Backend`](./Technical%20Skill/AI%20Engineering/AI%20Backend%20Engineering/AI%20Backend%20Engineering.md) · [`LLMsOps`](./Technical%20Skill/AI%20Engineering/LLMsOps/LLMsOps.md) | Vector Search, RAG, Agentic AI, MCP, vLLM, Evals               |
| **DSA & Algorithms**         | [`DSA.md`](./Technical%20Skill/DSA/DSA.md)                                                                                                                                                                                                                                                                                                                          | 4-Step Thinking Loop, 16 Patterns × 3 Anchors, Taxonomy, Order |

---

## 🛠️ Repository Scripts & Automation

| Tool                         | Purpose                                                                                                        | Command / Schedule                            |
| :--------------------------- | :------------------------------------------------------------------------------------------------------------- | :-------------------------------------------- |
| **Notes Audit & `INDEX.md`** | Checks TTL (`30/120/365`), missing tags, >2,000w ceiling, broken relative `.md` links (capped top-3 focus)     | `python scripts/audit_notes.py --write-index` |
| **Table Prettifier**         | Aligns vertical `\|` pipes across markdown tables (when tables are edited)                                     | `python scripts/prettify_tables.py --all`     |
| **Monthly Notification**     | Zero-key GitHub Action updating one `Monthly Skill Audit & Recall` Issue (`.github/workflows/audit_notes.yml`) | 1st of every month at 09:30 IST               |

---

## 🏛️ Formatting Guidelines (UX-First Mixed Format)

- **Tables** → Comparisons, tradeoffs, multi-attribute catalogs (match existing headers when appending).
  - System Design & Protocols (6 col): `| Topic / Skill | Core Concepts & Mental Model | Tools & Libraries | Key Techniques | Tradeoffs & Failure Modes | Resources |`
  - Core Syntax & APIs (5 col): `| Skill | Core Concepts | Tools & Libraries | Key Techniques | Resources |`
  - DevOps & Infra (5 col): `| Skill | Core Concepts & Mental Model | Key Commands & Techniques | Tradeoffs & Failure Modes | Resources |`
- **Bullets** → Mental models, step-by-step lifecycles, checklists, and gotchas.
- **Tiny Mermaid / Code Blocks** → Architecture flows or syntax (<10 lines).
- **Links** → GitHub-safe relative `.md` links (`**Depends on:**`, `**Extends:**`, `**Used with:**`) — works in GitHub, VS Code, *and* Obsidian Graph View.
