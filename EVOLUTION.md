<!-- last_audit: 2026-12-22 | ttl: 120 -->

# EVOLUTION — Architecture Observation & Decision Timeline

> **Purpose:** A tiny, append-only **human-in-the-loop feedback log** (treat this repo like an AI system: `audit_notes.py` = observability, `ttl` & `INDEX.md` = cost control, `AGENTS.md` = guardrails, recall checks = evals, this file = feedback loop).  
> **Rule:** AI agents **never auto-restructure** the repo. Only when real friction appears (rapid word bloat, token spikes, repeated messy dumps, or a perspective shift), append **1 dated line** below. Review every **6 months** (or at **10+ entries**) by saying **`"Review evolution"`**.

## Entry Format
`- YYYY-MM-DD [Decision | Observation | Habit | Perspective] Short 1-line summary of what changed or what friction was seen.`

---

## Timeline Log

- 2026-12-22 [Decision] Moved from dual-track (`Technical Skill/` + `Interview Inspire/` + GitHub Issues CI/CD) to single-track IDE-only v2 with inline lifecycle questions, `<domain>/Scenarios.md`, and `PLAYBOOK.md`.
- 2026-12-22 [Decision] Replaced flat 45-day check with 3 TTL buckets (`30 | 120 | 365`), auto-generated low-token `INDEX.md`, capped top-3 audits, and monthly zero-key GitHub Action notifications (`audit_notes.yml`).
- 2026-12-22 [Decision] Switched from strict "tables only" to UX-First Mixed Format with GitHub/Obsidian-safe relative `.md` links (`Depends on / Extends / Used with`).
- 2026-12-22 [Decision] Split monolithic 8,791w `DevOps for Developer.md` along the DevOps SDLC lifecycle (`01-Code-Build-CICD` → `02-Package-Deploy-Infra` → `03-Monitor-IaC` + `04-Security-Basics` + `Scenarios.md`).
- 2026-12-22 [Perspective] Shifting toward **AI System Design** thinking (guardrails, output evals, cost/token control, security, feedback loops) applied both to production apps and this Second Brain.
