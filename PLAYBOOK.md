<!-- last_audit: 2026-12-22 | ttl: 120 -->

# 📘 PLAYBOOK — How to Use & Profit from This Repo

> **Core Idea:** This repo is **not** a bloated textbook or a static interview question dump. It is your **low-token, high-signal Engineering Second Brain** — the distilled version of everything you know.

---

## 🧠 The 2-Tier Workflow (Why This Saves Tokens & Time)

```text
Tier 1 (Cold Full Notes)          Tier 2 (Hot Distilled Brain — This Repo)
Raw .txt notes (don't beautify)   Dump 1 topic into inbox.md
  → Store untouched in       ──►  IDE Agent summarizes into Technical Skill/
    Notion or local laptop        Concise (no 300w min, max 2,000w ceiling)
                                  Includes: UX-best format + Dependency links
                                            + End-to-end lifecycle questions
```

- **Why:** AI agents stay fast, accurate, and cheap on tokens when reading concise summaries instead of 10,000-word raw transcripts.
- **IDE-Only Processing:** Only process `inbox.md` from VS Code / Antigravity (no GitHub Issues CI/CD, no API-key hassle).

---

## 💰 High-Leverage Use Cases (How to Profit from This Repo)

| Use Case | Exact Prompt to Give Your AI Agent | Outcome |
| :--- | :--- | :--- |
| **1. On-Demand Interview Prep** | *"Read `Technical Skill/Backend/` and `AI Engineering/`. Grill me for a Senior Full-Stack + AI Engineer interview — one question at a time, give blunt feedback."* | Fresh, role-specific mock interviews tailored to what *you* actually know — zero stale question bank. |
| **2. Resume Bullet Extraction** | *"Based on `Technical Skill/AI Engineering/` and my project `<X>`, write 4 high-impact, metric-ready resume bullets."* | Stronger resumes grounded in your real engineering vocabulary. |
| **3. LinkedIn / Tech Blog Factory** | *"Post angles on `<topic>`"* (**on-demand only** — 1–3 angles for short topics, up to **10** for broad topics in chat). | Turn daily learning directly into public authority & inbound leads (zero token waste during normal ingestion). |
| **4. System Design Reviewer** | *"I need to build `<feature>`. Using my notes on caching, queues, and RAG, critique my architecture and list failure modes."* | Personal design partner aligned with your preferred stack. |
| **5. New Project / Job Onboarding** | *"Which topics in `Technical Skill/` apply to `<tech stack>`, and what gaps should I read up on first?"* | Faster ramp-up without starting from scratch. |
| **6. Teaching / Mentoring / PR Reviews** | *"Draft a 5-line explanation of `<topic>` with tradeoffs using the mental model in my notes."* | Clearer technical communication with teammates & juniors. |
| **7. 30-Day Audit & TTL Revision** | Run `python scripts/audit_notes.py` when your monthly GitHub Issue or Google Calendar reminder fires (`30/120/365` TTL buckets). | Prevents "write once, never read again" syndrome without backlog guilt. |
| **8. Visual Knowledge Graph (Free)** | Open this repo folder in **Obsidian** (Settings → Files & Links → turn **OFF** *Use `[[Wikilinks]]`*). | Instant Graph View & Backlinks over your GitHub-safe relative `.md` links with zero migration. |

---

## ✨ Built-In Features & Rules

- **UX-First Mixed Format:** The AI chooses the cleanest, lowest-token layout per topic — **tables** for comparisons/tradeoffs, **bullets** for mental models/steps, **tiny Mermaid/code blocks** for flows.
- **Dependency / Relation Links:** Every major topic links how ideas connect using standard GitHub-safe relative `.md` links:
  - `**Depends on:** [Agent Memory](./Agentic%20AI%20%26%20Orchestration.md)`
  - `**Extends:** [RAG & Vector Architecture](./RAG%20%26%20Vector%20Architecture.md)`
  - `**Used with:** [LLM Serving & Gateways](./LLM%20Serving%20%26%20Gateways.md)`
- **End-to-End Lifecycle Questions:** 3–5 answer-free recall questions directly below a topic — covering SDLC (*Mental Model → Implementation → Tradeoffs → Monitoring → Debugging*) or the topic's natural end-to-end lifecycle (e.g., *Pattern Clue → Edge Cases → Complexity* for DSA).
- **Timeless Scenarios (`<domain>/Scenarios.md`):** Keep rich evergreen scenarios/coding classics (e.g., AI memory in Inngest, DBMS traps, JS polyfills) in **one sibling `<domain>/Scenarios.md`** inside that same domain — never recreate a parallel `Interview Inspire/` tree.
- **Mandatory Freshness + TTL Tag:** Every note in `Technical Skill/` must have `<!-- last_audit: YYYY-MM-DD | ttl: 30|120|365 -->` at the top.
- **Enrichment Diff Mode:** Re-visiting an existing topic updates it **in-place** with `+ Added` changes instead of creating duplicates.

---

## 🛠️ Commands & Split Prompt Cheat Sheet

```bash
# 1. Read-only audit (capped top-3 queue so 60-day gaps never overwhelm you)
python scripts/audit_notes.py

# 2. Regenerate compact root INDEX.md manifest (saves AI agent tokens!)
python scripts/audit_notes.py --write-index

# 3. Audit one domain at a time (e.g. AI Engineering, Backend, Frontend, DevOps)
python scripts/audit_notes.py --domain "AI Engineering" --top 3

# 4. Align all markdown table columns cleanly (only needed when tables change)
python scripts/prettify_tables.py --all
```

### Extra Power Prompts
- **Split oversized note (>2,000 words):** *"Split `<file>` into focused ≤1,500-word sub-topic files and wire `Depends on / Extends` links, then run `audit_notes.py --write-index`."*
- **Recall-first 30-day review:** *"Run `audit_notes.py --top 3`. Ask me the inline recall questions BEFORE showing the note body. Score my answers and update `last_audit`."*
- **Legacy deprecation:** Mark replaced tools/APIs with `⚠️ Legacy → replaced by [New Topic](./path.md)` instead of deleting history.
- **30-day phone reminders (both active):**
  1. Recurring **Google Calendar / Tasks reminder** every 30 days.
  2. Automated **`.github/workflows/audit_notes.yml`** (zero API keys) runs on the **1st of every month** and updates one single `Monthly Skill Audit & Recall` GitHub Issue for push/email alerts.

---

## 🧹 Legacy Items You Can Manually Delete (Optional)

Per the **Zero-Destruction Guardrail**, AI agents do not delete existing files. When you're ready, you can manually delete (or move to an `archive` branch):

- `Technical Skill/TECHNICAL SKILL.md` — stale duplicate of `README.md` + `INDEX.md`.
- `Interview Inspire/` — retired static question bank (replaced by inline lifecycle questions + `<domain>/Scenarios.md` + on-demand AI grilling).
- `.github/workflows/process_issue.yml` — GitHub Issues auto-sort CI/CD (already paused to manual-only).
- `scripts/process_questions.py` — legacy script used only by `process_issue.yml`.
- `.agents/skills/curate-questions/` — legacy skill for `Interview Inspire/`.
