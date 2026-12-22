---
name: learn-to-doc
description: Ingests technical topics or raw learning notes, resolves target domain files, detects duplicates, performs gap analysis, asks permission for missing concepts, and formats clean markdown tables for Technical Skill documentation.
---

# Learn-to-Doc Skill

This skill guides the AI agent to turn raw technical notes or topic keywords into structured, schema-compliant documentation tables inside `Technical Skill`.

## Invocation Triggers
Trigger this skill whenever the user says:
- "Process inbox" (when content contains technical concepts or architecture notes)
- "Process inbox technical"
- "I learned X..."
- "Add topic X to my notes..."
- "Process this raw learning on X..."
- "Document X in table format..."

## Execution Steps

### 1. Identify Domain & Target File
- Analyze the topic keywords.
- Locate the target file inside the `Technical Skill/` directory:
  - `Technical Skill/Frontend System Design/Frontend System Design.md`
  - `Technical Skill/Backend/Backend.md`
  - `Technical Skill/DevOps for Developers/DevOps for Developer.md`
  - `Technical Skill/Frontend/` (`Frontend.md`, `React JS.md`, `Next JS.md`)
  - `Technical Skill/AI Engineering/`
  - `Technical Skill/Backend System Design/`
  - `Technical Skill/DSA/DSA.md`

### 2. Mandatory Grounding & Deduplication (Read First)
- **Inspect Target File**: Open and read the target section using `view_file`.
- **Learn from Existing Rows**: Check the exact column headers, formatting conventions, depth, and tone. Use existing rows as the direct few-shot template.
- **Audit & Enrichment Diff Mode**:
  - Check if the concept or synonyms already exist.
  - If already present, **do not duplicate**. Compare current content vs new learning.
  - If new tools, techniques, or failure modes are found, present an **Enrichment Diff** (`+ Added`) and merged row preview.
  - Update the existing row **in-place** upon user approval.

### 3. Clean & Analyze Notes
- Strip colloquial speech, timestamps, filler, and unverified data.
- If raw notes were provided:
  - Summarize what the user provided.
  - Check for critical missing industry concepts (e.g., reconnection backoff, heartbeat/ping-pong, fallback strategies).
  - Explicitly ask the user: *"Your notes cover A and B. Would you like me to include C and D as well?"*
- If no raw notes were provided:
  - Fill all standard canonical patterns under the topic.

### 4. Render UX-First Preview (Mixed Format)
- **Summarized Only (2-Tier Model)**: Keep notes concise and low-token (`2,000` words ceiling, no 300-word minimum). Full raw `.txt` / course transcripts stay untouched in Notion or local storage (don't waste tokens beautifying Tier 1).
- **Check `INDEX.md` First**: Read root `INDEX.md` before scanning folders to prevent duplicates and save tokens.
- **Choose the Best UX Format**:
  - **Tables** for comparisons, tradeoffs, and multi-attribute references (match existing table headers when appending).
  - **Bullets** for mental models, workflows, checklists, and failure modes.
  - **Tiny Mermaid / Code Blocks** for architecture flows or syntax.
- **💡 Plain-Language Intuition**: Answer (1) **WHAT** it is, (2) **WHY** we use it, and (3) **WHEN** to use it in real production apps.
- **Dependency / Relation Links**: Add GitHub-safe relative `.md` links only when meaningful (never `[[wikilinks]]`):
  `**Depends on:** [Topic](./path.md) · **Extends:** [Topic](./path.md) · **Used with:** [Topic](./path.md)`
- **Mandatory Freshness + TTL Tag**: Include/update `<!-- last_audit: YYYY-MM-DD | ttl: 30|120|365 -->` at the top (`30` = volatile AI/frameworks/security, `120` = standard, `365` = evergreen DSA/CS).
- **Industry Radar (Gated)**: Run a quick live web search for new standards/deprecations **only** for `ttl: 30` volatile topics — never waste tokens searching evergreen fundamentals.

### 5. Append & Reset Dropzone
- Upon user confirmation, append or enrich in-place cleanly (mark superseded tools `⚠️ Legacy → replaced by [X]` instead of deleting).
- If processed from `inbox.md`, reset `inbox.md` to its clean starter template.

### 6. Audit & Format
- Run `python scripts/audit_notes.py --write-index` to refresh `INDEX.md` and check TTL/word count/broken links.
- Run `python scripts/prettify_tables.py <target_file>` if any markdown table was edited.

### 7. Inline End-to-End Lifecycle Questions (Post Angles On-Demand)
- Add **3–5 concise, answer-free recall questions** directly below the topic (SDLC: *Mental Model → Implementation → Tradeoffs → Monitoring → Debugging*, or the topic's natural end-to-end lifecycle for theory/DSA).
- **Post Angles (On-Demand Only):** Only generate LinkedIn/Article post angles (1–3 short, up to 10 broad) when the user explicitly asks to post — saves tokens on normal ingestion.

