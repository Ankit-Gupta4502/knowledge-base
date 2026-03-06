
# Advanced Frontend Interview Practice Plan (Step-by-Step)

> No basics (e.g., `useState`, “what is a hook?”). This is a curated ladder of **problems to solve**, **systems to design**, and **topics to master** that map directly to the companies and themes you listed.

---

## Step 1 — JavaScript/TypeScript Internals & Runtime Mastery

### Problems to Solve

- Implement **debounce** and **throttle** (leading/trailing, flush, cancel). Explain scheduler trade-offs.
    
- Build a **buffered file writer** in the browser using the **Streams API** with backpressure and an **AbortController**.
    
- **Directory traversal & size aggregation**: simulate a file tree; compute sizes using **DFS/BFS**, with iterators/generators.
    
- Implement **LRU / LFU** caches (hash map + doubly linked list). Add: TTL, size limits, async loaders, stale-while-revalidate.
    
- **Binary search variants**: lower/upper bound, first/last occurrence, “binary search on answer” problems.
    
- Implement a **hash map** from scratch with open addressing; analyze clustering & perf.
    
- Build a **priority task scheduler** (microtasks vs macrotasks); implement a cooperative scheduler with yielding.

### Topics to Master

- Event loop phases, microtask queue vs macrotask queue, rendering opportunities.
    
- JS memory model: closures, hidden classes, deopts; object shapes & performance.
    
- **TypeScript**: conditional types, distributive conditional types, `infer`, variance, mapped & template literal types, utility types in anger (`Partial` vs `DeepPartial`, branded types).
    
- **Immutability at scale**: structural sharing, copy-on-write trade-offs.

---

## Step 2 — Browser & Platform APIs (Real-World Integration)

### Problems to Solve

- **CORS lab**: secure a cross-origin `fetch` matrix (simple vs preflight, credentials, `SameSite`, `Vary`, idempotency keys).
    
- **Streaming ingestion UI**: parse a large NDJSON response with **ReadableStream**; progressively render rows.
    
- **Multi-tab coordination**: use **BroadcastChannel**, **IndexedDB**, and **Web Locks API** to prevent conflicting writes.
    
- **Offline-first**: design a sync engine (queue ops offline, reconcile on reconnect with version vectors).
    
- **Web Workers & OffscreenCanvas**: move a heavy layout calc to a worker; measure main-thread blocking before/after.

### Topics to Master

- Fetch pipeline (DNS, TLS, TCP, HTTP/2/3), caching layers (browser cache, Service Worker, CDN) and invalidation.
    
- Streams (Readable/Writable/Transform), backpressure and cancellation.
    
- Observers: `IntersectionObserver`, `ResizeObserver`; virtualized rendering triggers.

---

## Step 3 — React (Advanced Patterns Only)

### Problems to Solve

- **Debug “double render”** in Strict Mode: find side-effects, idempotent initializations, tearing issues.
    
- Build **compound components** with context + controlled/uncontrolled patterns (form fields, tabs, menus).
    
- Implement a **virtualized list/grid** (windowing, sticky headers, dynamic row heights).
    
- **Error boundaries**: capture, categorize, and route errors to an observable/reporting pipeline.
    
- **Concurrency-aware UI**: simulate pending/transition states; race-condition-safe data fetching with request dedupe & abort.

### Topics to Master

- Reconciliation & keys, React’s scheduling model; preventing layout thrash.
    
- State architecture at scale: module boundaries, selectors, normalization, cache invalidation.
    
- Server boundaries (SPA vs SSR vs RSC), hydration pitfalls, streaming SSR.

---

## Step 4 — UI Architecture & System Design (Enterprise-Grade)

### Design Drills (Whiteboard + Implementation Sketch)

- **Notifications at scale** (Stripe-style): fan-out strategy (polling vs SSE vs WebSocket), dedupe, backoff, per-tenant rate limiting, in-tab inbox, delivery guarantees.
    
- **Metrics dashboard (Datadog/Elastic flavor)**: time-series queries, downsampling, progressive rendering, cross-filtering, viewport aggregation.
    
- **Log viewer**: infinite scroll with anchor-based pagination, jump to timestamp, search with server cursors.
    
- **Micro-frontends**: route-level module federation, shared deps versioning, cross-app events, auth boundary.
    
- **Design a secure upload pipeline**: resumable uploads, checksums, size/type enforcement, malware scanning hand-off.
    
- **Enterprise table**: column pinning, grouping, server-side sort/filter, optimistic edits with conflict resolution.

### Artifacts to Produce

- Sequence diagrams (data flow), caching strategy doc (what/where/how long), failure matrix (timeouts, partial data, retries).
    
- API contracts with pagination schemes (cursor vs page), idempotency design.

---

## Step 5 — Performance Engineering & Measurement

### Hands-On Tasks

- Build a **performance budget**: LCP/CLS/INP targets; list blocking resources; propose fixes.
    
- Implement **code splitting** plan: route-, component-, and data-driven splits with prefetch/preload.
    
- **Image pipeline**: DPR-aware sources, formats (AVIF/WebP), lazy vs eager, priority hints; measure LCP impact.
    
- **Memoization vs recomputation**: design experiments; measure CPU time and memory at different dataset sizes.
    
- **Critical CSS** extraction vs CSS-in-JS trade-offs; evaluate style recalculation cost.

### Topics to Master

- Core Web Vitals deep dive; interaction to next paint (INP) debugging.
    
- Tree-shaking pitfalls (side effects, module format), bundle analyzers, symbol hoisting.
    
- Compositing & layers (`will-change`, `contain`, paint worklets).

---

## Step 6 — Security & Privacy (Frontend-Centric)

### Problems to Solve

- Harden a sample app with **CSP**, **SRI**, **Trusted Types** (where supported). Break it, then fix it.
    
- **XSS/XSRF lab**: encode/escape strategy per sink, strict cookie settings, double submit vs same-site.
    
- **OAuth/OIDC** front-channel flow**:** PKCE, state/nonce, silent refresh, token storage risk analysis.
    
- **PostMessage security**: origin checks, structured clone traps, message schema validation.

### Topics to Master

- Supply-chain hardening: dependency review, subresource integrity, lockfiles, sandboxed iframes.
    
- Secrets handling: where **not** to store tokens, short-lived credentials, token binding patterns.

---

## Step 7 — Data Visualization & Heavy UI

### Problems to Solve

- **Time-series chart** with millions of points: windowing, downsampling (LOD), brushing/zooming; offload to Web Worker.
    
- **Canvas/WebGL** heatmap: pan/zoom, tile strategy, accessibility text layer overlay.
    
- **Accessibility in virtualized UIs**: roving tabindex, ARIA for grids/menus with full keyboard support.

### Topics to Master

- Scale types, tick/label strategy for dense data; interaction models (lasso, brush, hover throttling).
    
- Perf trade-offs: SVG vs Canvas vs WebGL vs Hybrid.

---

## Step 8 — Testing, Quality, and Reliability

### Tasks

- **Contract tests** between UI and API using a mocked server; validate pagination, sorting, error envelopes.
    
- **Property-based tests** for data utils (e.g., sorting stability, pagination math).
    
- **Visual regression** for complex components (diff noise mitigation, thresholds).
    
- **E2E race conditions**: write Playwright tests that assert aborting/deduping behavior under flakiness.

### Topics to Master

- Mocking `fetch` vs running a local test server; test flakiness tax and mitigation.
    
- Coverage that matters: mutation testing mindset over raw %.

---

## Step 9 — CSS Architecture & Advanced Layout

### Problems to Solve

- Build a **design-system-grade** component set: button, modal, tooltip, combobox, data table — all accessible & themeable.
    
- **Animations**: spring-based micro-interactions; reduce-motion support; GPU-friendly transforms.
    
- **Dark mode**: theming tokens with CSS variables; dynamic color contrast checks.
    

### Topics to Master

- CSS containment, subgrid, container queries; cascade layers.
    
- BEM vs utility-first vs CSS-in-JS — choose and defend with perf & DX data.
    

---

## Step 10 — “Machine Coding” Drills (Timed, from Spec)

Run these multiple times, tightening time budgets:

- **Autocomplete**: async, debounced, keyboard navigation, virtualization, a11y complete.
    
- **Accordion/Tabs**: roving tabindex, ARIA, nested focus traps.
    
- **Progress bar & toast system**: queueing, priority, stacking logic, screen-reader announcements.
    
- **Tic-Tac-Toe** with time travel and URL-state sync (shareable links).
    
- **Railway reservation UI** (LLD): seat map, conflict resolution in concurrent sessions.

Deliverables: spec doc, implementation, tests, perf notes, a11y checklist.

---

## Step 11 — Debugging & Observability

### Drills

- Given a **slow render** repo: identify wasted renders, fix with memoization/normalized state; prove with profiler traces.
    
- **Memory leak hunt**: reproduce leaks via devtools heap snapshots (dangling listeners, retained closures), patch and verify.
    
- **Network flake**: inject 429/503 timeouts; implement exponential backoff with jitter & circuit breaker; log metrics.
    

### Observability Deliverables

- Frontend metrics taxonomy: RUM events, error taxonomy, sampling, PII redaction.
    
- Correlate UI spans with backend traces (traceparent propagation).

---

## Step 12 — System Design Question Bank (Practice Prompts)

Work through each as: **requirements → constraints → API design → data flow → caching → failure modes → trade-offs**.

1. **Global notifications** (millions of updates/min).
    
2. **Real-time dashboard** for logs/metrics with cross-filters.
    
3. **Large table** with server-side pagination + infinite scroll + editing.
    
4. **Document collaboration** (CRDT/OT overview; conflict policy).
    
5. **Feature flag console** (rollouts, targeting rules, audit log).
    
6. **Multi-tenant theming** at scale (tokens, SSR, caching, isolation).
    
7. **File upload & virus scan** pipeline (resumable, chunking, checksum, quarantine).
    
8. **Design a CORS gateway** with CSRF mitigation (cookies vs tokens).
    
9. **Search UI** over large index (debounced query, cancel in-flight, optimistic UI).
    
10. **Micro-frontend platform** (routing, shared deps, auth, analytics, error isolation).

---

## Step 13 — DSA Set Tailored for Frontend

### Arrays & Strings

- Implement **KMP (Knuth-Morris-Pratt)** for substring search (used in search/autocomplete).
    
- Build **Trie with prefix queries** (autocomplete, spell-check, suggestion engine).
    
- **Rabin–Karp rolling hash** for large text search (log viewer / diff tool).
    
- **Anagram grouping** and **palindrome substring** finder (sliding window + hashing).
    
- **Subarray variants**:
    
    - Max/min subarray sum (Kadane + extensions).
        
    - Subarray sum divisible by k.
        
    - Count subarrays with XOR = target.
        

### Stacks & Queues

- **Monotonic stack/queue** problems: next greater element, sliding window max (perf-critical in UIs).
    
- **Min-stack / Max-stack** design with O(1) queries.
    
- **Expression parsing**: evaluate infix/postfix (basis for filters, query builders).
    

### Trees & Graphs

- **Lowest Common Ancestor (LCA)** (used in DOM/tree queries).
    
- **Segment Tree/Fenwick Tree (BIT)** for range sums/min/max — e.g., table aggregations.
    
- **Disjoint Set Union (DSU/Union-Find)** for connectivity (collaborative editing, graph overlays).
    
- **Topological Sort** (module resolution, dependency graphs).
    
- **Bipartite check** (conflict resolution in resource allocation).

### Scheduling, Intervals & Geometry

- **Interval scheduling/merging** (calendar, reservation system UI).
    
- **Meeting room allocation** (min heap of end times).
    
- **Sweep line algorithm** for overlapping intervals.
    
- **2D matrix traversal** problems (spiral, BFS shortest path in a grid).
    
- **Convex hull** basics (for map/drawing apps).

### Advanced / Streaming

- **Reservoir sampling** (random sample from unknown-length stream).
    
- **Moving average / rate limiter** with sliding window.
    
- **Median of data stream** (two heaps).
    
- **Top-K frequent elements** with heap or bucket sort.
    
- **Bloom Filter** & **LRU/LFU hybrid** (cache-friendly data streams).

### Dynamic Programming (Focused)

- **Edit distance** (string diff tool).
    
- **Longest increasing subsequence (LIS)** (UI version tracking / dependency resolution).
    
- **Matrix DP**: unique paths, min-cost path (grid-based UI navigation).
    
- **Knapsack variants** (resource allocation in dashboards).

---

## Step 14 — Security Review Checklist (Apply to Any Project)

- CSP (script/style), SRI, Trusted Types; third-party script isolation (sandboxed iframes).
    
- Auth flows: PKCE, state/nonce; token storage strategy; refresh & revocation.
    
- Storage: avoid long-lived secrets; encrypt at rest where feasible; anti-replay.
    
- PostMessage origin checks; JSON schema validation on boundaries.
    
- Protections: XSS, CSRF, clickjacking, open redirects; dependency pinning.
    

---

## Step 15 — Capstone Builds (Portfolio-Ready)

Pick two:

1. **Observability Console** (logs, metrics, traces) with streaming, filters, and saved views.
    
2. **Data-heavy Admin Table** with virtualization, server-side ops, offline edits, conflict UI.
    
3. **Realtime Notifications Center** with per-channel preferences, inbox, and delivery receipts.
    
4. **Micro-frontend Shell** with two remotes, shared design system, and analytics.
    

**Include**: architecture doc, perf budget, a11y audit, threat model, and load test notes.

---

## Quick Daily Practice Loop (30–60 min)

1. **One runtime kata** (cache/scheduler/stream).
    
2. **One system design slice** (15 min: requirements→diagram).
    
3. **One debugging task** (perf leak or network flake).
    
4. **Write 5–10 TypeScript types/tests** (narrowing, branded IDs, `infer` tricks).
    

---

## Interview-Style Question Prompts (Rapid-Fire)

- “Why is my component rendering twice?” → enumerate Strict Mode, referential equality, stale closures; propose fixes.
    
- “Design a buffered logger in the browser that never loses messages.” → flush policy, unload handling, `sendBeacon`, backpressure.
    
- “How would you secure cross-origin requests for cookie-based auth?” → `SameSite`, CSRF token, preflight, CORS headers, failure cases.
    
- “Render 1M points interactively.” → LOD, downsampling, workers, canvas/WebGL, a11y overlay.
    
- “Paginate vs infinite scroll: choose and defend for an audit trail.” → SEO, shareability, memory, perceived perf.

---

### How to Use This Plan

- Treat each **Step** as a mini-sprint. Produce code + a short write-up with measurements and trade-offs.
    
- Prefer **proof via metrics** (profiles, sizes, vitals) over claims.
    
- For every problem, add: **failure scenarios**, **time/space analysis**, and at least one **alternative design** with trade-offs.