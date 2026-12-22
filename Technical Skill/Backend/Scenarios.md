<!-- last_audit: 2026-12-22 | ttl: 365 -->

# Backend & System Design — Timeless Scenarios & Traps

> **Rule:** Evergreen, high-signal scenarios that don't go stale (rescued from retiring `Interview Inspire/software-engineering/backend/` & `system-design/`). Zero answers — use for recall & on-demand AI grilling.  
> **Depends on:** [Backend.md](./Backend.md) · [Nodejs+Express.md](./Nodejs+Express.md) · **Used with:** [Backend System Design.md](../Backend%20System%20Design/Backend%20System%20Design.md) · [Production System Design.md](../Production%20System%20Design/Production%20System%20Design.md)

---

## 1. Node.js Runtime & API Reliability
1. Trace what blocks the Node.js **Event Loop** (heavy sync JSON/crypto vs I/O) and how to move CPU-bound work off the main thread (`worker_threads` / queue).
2. Design **idempotent payment / webhook APIs** so duplicate client retries or provider redeliveries never double-charge or corrupt state.
3. Explain **graceful shutdown (`SIGTERM`)**: stop accepting new connections, drain in-flight requests, close DB/Redis pools, then exit.
4. Compare **Rate Limiting algorithms** (Token Bucket, Leaky Bucket, Fixed Window, Sliding Window Log/Counter) and why naive in-memory limiters break behind a load balancer.

## 2. Database, Concurrency & Caching Traps
5. Diagnose and fix an **N+1 query** storm and explain **B-Tree vs Hash vs GIN vs Composite Index** column-order rules (leftmost prefix).
6. Walk through **ACID Isolation Levels** (`Read Committed`, `Repeatable Read`, `Serializable`), **MVCC**, and when to use **Optimistic vs Pessimistic locking** (e.g., ticket booking / inventory decrement).
7. Prevent **Cache Stampede (Thundering Herd)**, **Cache Penetration** (missing keys), and **Cache Avalanche** (simultaneous TTL expiry).
8. Choose between **Replication**, **Sharding (consistent hashing)**, and **Read Replicas** — and explain **replication lag** ("read your own writes").

## 3. Distributed Systems & Messaging
9. Handle **dual-write failure** (DB commit succeeds, Kafka/BullMQ publish fails) using the **Transactional Outbox Pattern** + **Dead Letter Queue (DLQ)**.
10. Explain **Circuit Breaker**, **Retries with Exponential Backoff + Jitter**, and **Bulkhead isolation** to stop cascading failures.
11. Design **Zero-Downtime Schema Migrations** (expand-and-contract) when renaming or dropping a column on a high-traffic table.

## 4. Classic End-to-End Architecture Designs
12. **URL Shortener** (key generation, 301 vs 302, caching hot reads, analytics async write).
13. **Distributed Notification Service** (Email/SMS/Push channels, queue load-leveling, retries, per-user rate limits, preferences).
14. **Real-Time Chat / Feed System** (fan-out on write vs fan-out on read for celebrity accounts, cursor pagination, ordering).
