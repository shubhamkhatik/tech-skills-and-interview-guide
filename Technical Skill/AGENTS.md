# AGENTS.md — Technical Skill Learning Ingestion & Table System

> **Notice to AI Coding Agents:**  
> This file defines the repository architecture, file schemas, and execution workflows for **Technical-Skill**. Follow these instructions whenever the user provides a technical topic, raw learning notes, or asks to "process inbox".

---

## 1. Core Workflow: Learning-to-Table Ingestion

Whenever the user inputs a **topic name** (e.g., `communication pattern in frontend`, `websocket`, `seo`), a **topic + raw learning notes**, or asks to **"process inbox"** (reading from root `inbox.md`):

### Step 1: Domain & Target File Resolution
Automatically detect the appropriate file and section based on topic keywords (even if domain is not explicitly mentioned):

| Domain / Topics                                                                                   | Target File (relative to `Technical Skill/`)                                                                                            | Established Table Schema                                                                                                               |
| :------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------- |
| **Frontend System Design** (Networking, Comm patterns, rendering, performance, security, caching) | `Frontend System Design/Frontend System Design.md`                                                                                      | `\| Topic \| Core Concepts & Mental Model \| Tools & Libraries \| Key Techniques \| Tradeoffs & Failure Modes \| Resources \|`         |
| **Backend Engineering** (Node/Express, Fastify, APIs, SQL, NoSQL, Redis, Queues, Auth)            | `Backend/Backend.md`                                                                                                                    | `\| Skill \| Core Concepts & Mental Model \| Tools & Libraries \| Key Techniques \| Tradeoffs & Failure Modes \| Resources \|`         |
| **DevOps & Cloud** (Linux, Git, Docker, Kubernetes, CI/CD, Nginx, Terraform, SRE)                 | `DevOps for Developers/DevOps for Developer.md`                                                                                         | `\| Skill \| Core Concepts & Mental Model \| Key Commands & Techniques \| Tradeoffs & Failure Modes \| Resources \|`                   |
| **Frontend Core** (HTML, CSS, JS, TS, React, Next.js, Redux, Zustand)                             | `Frontend/Frontend.md`, `Frontend/React JS.md`, or `Frontend/Next JS.md`                                                                | `\| Skill \| Core Concepts \| Tools & Libraries \| Key Techniques \| Resources \|`                                                     |
| **Backend System Design** (HLD, sharding, distributed systems, consensus)                         | `Backend System Design/`                                                                                                                | Match existing guide structure / tables                                                                                                |
| **AI Engineering — Core Foundations** (Embeddings, ANN, Attention, Compression)                   | `AI Engineering/Core AI/AI Engineering Concept.md`                                                                                      | `\| Topic / Skill \| Core Concepts & Mental Model \| Tools & Libraries \| Key Techniques \| Tradeoffs & Failure Modes \| Resources \|` |
| **AI Engineering — Backend & Runtime** (RAG, Vector DBs, Agents, MCP, Serving, Gateways)          | `AI Engineering/AI Backend Engineering/` (`RAG & Vector Architecture.md`, `Agentic AI & Orchestration.md`, `LLM Serving & Gateways.md`) | `\| Topic / Skill \| Core Concepts & Mental Model \| Tools & Libraries \| Key Techniques \| Tradeoffs & Failure Modes \| Resources \|` |
| **AI Engineering — LLMOps & Quality** (Evals, Ragas, Tracing, Guardrails)                         | `AI Engineering/LLMsOps/` (`LLM Evals & Benchmarks.md`, `Observability & Guardrails.md`)                                                | `\| Topic / Skill \| Core Concepts & Mental Model \| Tools & Libraries \| Key Techniques \| Tradeoffs & Failure Modes \| Resources \|` |
| **AI Engineering — Frontend & System Design** (Generative UI, Vercel AI SDK, GEO/AEO)             | `AI Engineering/AI Frontend Engineering/` or `AI System Design/`                                                                        | Match existing guide structure / tables                                                                                                |

---

## 2. Mandatory File Grounding & Deduplication (Read BEFORE Proposing)

> [!IMPORTANT]
> **Zero Guesswork / Never Generate from Memory:**  
> The agent MUST NOT generate table rows solely from general memory.  
> Before proposing any table row or diff, the agent **MUST read the target file's relevant section** using file inspection tools.

### Grounding Checklist for the Agent:
1. **Learn from Current Structure**: Open the target file and inspect:
   - What are the exact table headers in that specific section?
   - What is the tone, depth, and formatting style (e.g. bold titles, backtick usage, link formatting)?
   - How are existing rows formatted? (Use them as the direct few-shot template).
2. **Audit for Duplicates & Trigger Enrichment Diff Mode**:
   - Check if the topic or any sub-concept is already documented (e.g., `WebSockets` under `## Communication Patterns`).
   - If already present: **DO NOT** create a duplicate row.
   - **Enrichment Diff Protocol (Evergreen Notes)**:
     - Compare the existing row against the new information across: (1) New tools/libraries, (2) Modern techniques/patterns, (3) Additional tradeoffs or failure modes, (4) Better official resources.
     - Present an **Enrichment Diff** preview showing exactly what would be added:
       ```diff
         Topic: WebSockets
           Tools & Libraries: Socket.io, native WebSocket API
       +   Added Tools: PartyKit, Cloudflare Durable Objects
           Key Techniques: Event-based messaging, heartbeat/ping-pong
       +   Added Techniques: Exponential backoff with jitter, binary streaming
           Tradeoffs: ✅ Lowest latency bidirectional
       +   Added Tradeoffs: ❌ Sticky sessions required without Redis Pub/Sub adapter
       ```
     - Show the merged table row preview.
     - Upon user approval, update the row **in-place** in the markdown file without creating a duplicate row.
3. **Section Placement**:
   - Confirm the exact heading and line position where the new row should be placed before proposing.

---

## 3. Raw Notes Cleanup & Gap Analysis
1. **Never add raw, unvetted text directly**: Strip conversational filler, timestamps, typos, and formatting noise. Extract clean, structured technical facts.
2. **If Raw Notes were provided**:
   - Compare what the user's notes cover vs. existing codebase coverage vs. industry best practices.
   - Present a clear comparison summary:
     - ✅ **Covered in User Notes**: Extracted key points.
     - 🔍 **Already in Codebase**: Existing context.
     - 💡 **Missing Gaps Found**: Key edge cases, failure modes, or RFC standards not in the user's notes.
   - **Ask permission** before adding the extra missing points into the final table.
3. **If only Topic Name was provided (No Raw Notes)**:
   - Automatically cover all standard, high-yield concepts under that pattern/topic.

---

## 4. Formatting & Structure Rules (UX-First Mixed Format)

### Fundamental Rule: Distilled Summary Only (2-Tier Model)
- **Summarized Learning, Zero Bloat**: Full raw `.txt` / course notes live in Notion or local storage. This repo is the **concise, low-token summary** (target **300–1,500 words**, max **2,000** per file).
- **UX-First Mixed Format (Agent Chooses Best Fit)**:
  - **Tables** → Best for *comparisons, tradeoffs, and multi-attribute catalogs* (match existing table column headers when appending to an existing table).
  - **Bullets** → Best for *mental models, step-by-step workflows, checklists, and gotchas*.
  - **Tiny Mermaid / Code Blocks** → Best for *architecture flows or syntax* (keep under ~10 lines).
  - **Relation / Dependency Links** → Use GitHub-safe relative `.md` links (never `[[wikilinks]]`):
    `**Depends on:** [Topic](./path.md) · **Extends:** [Topic](./path.md) · **Used with:** [Topic](./path.md)`
  - **Inline End-to-End Lifecycle Questions** → Add 3–5 concise recall questions below the topic (SDLC for systems/features, or natural lifecycle for theory/DSA).
  - **Mandatory Freshness Tag** → Add/update `<!-- last_audit: YYYY-MM-DD -->` at the top of the file.

### 💡 Core Keynote: Plain-Language Intuition & Simple Use Cases (What, Why & When)
- **Always Use Simple, Plain Words**: Explain technical concepts in human-friendly terms without dense academic jargon.
- Every concept should quickly answer: (1) **WHAT** it is, (2) **WHY** we use it, and (3) **WHEN** to use it in real production apps.

### Reference Table Schemas (When Using Tables):
1. **Rule of Existing Context**: If appending to an existing table, **ALWAYS match that table's exact column headers**.
2. **Architecture, System Design & Protocol Comparisons**:
   `| Topic / Skill | Core Concepts & Mental Model | Tools & Libraries | Key Techniques | Tradeoffs & Failure Modes | Resources |`
3. **Core Tech, Syntax & Language/Framework APIs**:
   `| Skill | Core Concepts | Tools & Libraries | Key Techniques | Resources |`
4. **DevOps & Cloud Infrastructure**:
   `| Skill | Core Concepts & Mental Model | Key Commands & Techniques | Tradeoffs & Failure Modes | Resources |`

### Resource Linking Priority:
- **Priority 1**: Official documentation first (MDN, React, Next.js, Node, Socket.io, Stripe, RFCs).
- **Priority 2**: Authoritative tutorials (OWASP, web.dev, DigitalOcean, Cloudflare) only if official docs lack guides.

---

## 5. Post-Append Routine
- Upon user approval, append or enrich the note cleanly and update `<!-- last_audit: YYYY-MM-DD -->`.
- If input was read from `inbox.md`, reset `inbox.md` to its clean template.
- Output **1–3 LinkedIn/Article post angles** in chat (up to **10** for broad/long topics).
- Run `python scripts/audit_notes.py` (and `python scripts/prettify_tables.py <file>` if any tables were edited).
