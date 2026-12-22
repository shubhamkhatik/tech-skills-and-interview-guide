<!-- last_audit: 2026-12-22 | ttl: 365 -->

# Frontend — Timeless Scenarios & Classics

> **Rule:** Evergreen, high-signal problems that don't go stale (rescued from retiring `Interview Inspire/software-engineering/frontend/frontend.md`). Zero answers — use for recall & on-demand AI grilling.  
> **Depends on:** [Frontend.md](./Frontend.md) · [React JS.md](./React%20JS.md) · [Next JS.md](./Next%20JS.md) · **Used with:** [Frontend System Design.md](../Frontend%20System%20Design/Frontend%20System%20Design.md)

---

## 1. JS Engine & Runtime Traps
1. Predict execution order across synchronous logs, `Promise.then` (microtasks), `queueMicrotask`, and `setTimeout` (macrotasks) — explain starvation.
2. Explain **closures** and the classic `var` vs `let` loop trap (and how it causes stale closures inside React `useEffect` / event handlers).
3. Trace `this` binding across normal functions, arrow functions, `call`/`apply`/`bind`, constructors, and detached object methods.
4. Trace prototype chain lookup, shallow vs deep copy pitfalls (`structuredClone` limits vs `JSON.parse`), and equality (`==` vs `===` vs `Object.is`).

## 2. Machine Coding & Polyfills (Timeless)
5. Implement `debounce(fn, delay)` and `throttle(fn, limit)` with cancellation / leading vs trailing edge options.
6. Implement `Promise.all`, `Promise.allSettled`, and a concurrency-limited task runner (`p-limit`).
7. Implement `Array.prototype.flat(depth)` and deep clone handling circular references (`WeakMap`).
8. Implement a **Typeahead / Autocomplete** input handling race conditions (`AbortController`), keyboard navigation, and debouncing.
9. Implement **Infinite Scroll** using `IntersectionObserver` + list virtualization for 10,000+ rows without DOM collapse.

## 3. React & Next.js Production Traps
10. Why does passing an inline object/function break `React.memo` — and when is memoization actually *worse* than re-rendering?
11. Diagnose a **stale closure** bug inside `useEffect` / `setInterval` and fix it cleanly (`useRef`, functional updater, or effect deps).
12. Explain **hydration mismatch** errors in SSR/Next.js (dates, random values, `window` checks) and the exact clean fix.
13. How do you prevent a **Server → Client boundary leak** (accidentally marking a top layout `'use client'` or importing secrets into a client bundle)?
14. Explain **stale-while-revalidate** vs **cache invalidation** in TanStack Query / Next.js App Router when mutations succeed concurrently.

## 4. Browser, Performance & Security Scenarios
15. Walk through the **Critical Rendering Path** (HTML → DOM, CSSOM → Render Tree → Layout → Paint → Composite) and explain why `transform`/`opacity` avoid reflow.
16. Debug a slow **LCP (Largest Contentful Paint)** or **CLS (Cumulative Layout Shift)** regression using Chrome DevTools & Lighthouse.
17. Explain **XSS vs CSRF vs Clickjacking** and the exact defense for each (CSP, `HttpOnly` + `SameSite` cookies, output escaping, `X-Frame-Options`).
18. Explain why **CORS preflight (`OPTIONS`)** triggers, what causes 401/403 cookie issues across subdomains, and why CORS is *not* a backend auth mechanism.
