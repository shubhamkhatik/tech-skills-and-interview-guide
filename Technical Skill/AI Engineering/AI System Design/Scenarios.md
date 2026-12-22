<!-- last_audit: 2026-12-22 | ttl: 365 -->

# AI Engineering — Timeless Scenarios & System Traps

> **Rule:** Evergreen, high-signal AI architecture scenarios that won't go stale (rescued from retiring `Interview Inspire/ai-engineering/`). Zero answers — use for recall & on-demand AI grilling.  
> **Depends on:** [AI System Design](./AI%20System%20Design.md) · [Agentic AI & Orchestration](../AI%20Backend%20Engineering/Agentic%20AI%20%26%20Orchestration.md) · [RAG & Vector Architecture](../AI%20Backend%20Engineering/RAG%20%26%20Vector%20Architecture.md) · **Used with:** [LLMsOps](../LLMsOps/LLMsOps.md)

---

## 1. Agent Memory & Durable Workflows (e.g., Inngest / LangGraph)
1. How do you design **short-term working memory** (per-run thread state) vs **long-term episodic/semantic memory** (vector/DB profile across sessions) inside durable workflows like **Inngest**?
2. When a multi-step agent workflow hits the context limit mid-run, how do you **compact, summarize, or evict** tool outputs without losing critical constraints or IDs?
3. How do you make **agent tool calls idempotent** across workflow retries (e.g., sending an email, charging Stripe, writing to DB) with human-in-the-loop approval pauses?

## 2. RAG, Grounding & Retrieval Traps
4. When should you pick **RAG vs Fine-Tuning (SFT/LoRA) vs Long-Context Prompting** — and why does fine-tuning fail for mutable facts or per-user ACLs?
5. Why does pure dense vector search fail on exact error codes/SKUs (`1099-MISC`), and how does **Hybrid Search (BM25 + Dense) + RRF (`k=60`)** fix it?
6. Explain **metadata pre-filtering vs post-filtering** (and why post-filtering causes recall collapse under strict tenant permissions).
7. How do you detect and stop **citation drift** (attaching a real chunk ID to an unsupported or fabricated claim)?
8. How do you tune a **semantic prompt cache** (e.g., cosine threshold `~0.85`) without serving dangerous **near-miss false positives**?

## 3. Security, Guardrails & Reliability
9. Defend against **indirect prompt injection** hidden inside retrieved PDFs, emails, or web pages before the LLM invokes privileged tools.
10. How do you prevent runaway **agent tool-call loops** and budget explosions (max steps, token caps, circuit breakers, cost-per-run alerts)?
11. How do you guarantee strict **Structured Outputs** (JSON Schema / Pydantic / constrained decoding) and handle partial/invalid streams on the frontend?

## 4. Serving, Latency & Evals
12. Separate **TTFT (Time To First Token)** from **TPOT (Time Per Output Token)** — which bottlenecks (**prefill vs decode / KV cache**) drive each, and how does continuous batching help?
13. Design a **model routing & fallback** gateway (cheap fast model → strong reasoning model → fallback provider) when primary API latency spikes or returns `429/5xx`.
14. Explain how to evaluate a RAG pipeline without hand-checking 1,000 chats: **Context Recall / Precision, Faithfulness (Groundedness), Answer Relevance**, and golden eval regression sets in CI.
