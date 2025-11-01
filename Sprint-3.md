# Sprint 3 — Eventual Connectivity, Storage, Multithreading & Caching (Sombri-Ya)

> **Goal:** Design and justify eventual-connectivity behaviors across the app, specify Business Questions (BQs), and define strategies for connectivity, local storage, multithreading, and caching.

---

## Table of Contents
- [a) Feature List](#a-feature-list-including-those-kept-from-sprint-2)
- [b) Business Questions (BQs)](#b-business-questions-bqs)
- [c) Eventual Connectivity Strategy](#c-eventual-connectivity-strategies)
- [d) Local Storage Strategy](#d-local-storage-strategies)
- [e) Multithreading Strategy](#e-multi-threading-strategies)
- [f) Caching Strategy](#f-caching-strategies)
- [Acceptance Criteria](#acceptance-criteria)
- [Rationale](#rationale-why-these-choices)
- [Implementation Pointers](#implementation-pointers-concise)

---

## a) Feature List (including those kept from Sprint 2)

### Stabilized / Kept from Sprint 2
- **Authentication**
  - Email + password login (BLoC), logout, secure token storage.
  - Forgot/Reset password with deep-links.
- **Connectivity Layer**
  - `ConnectivityService` + `ConnectivityCubit` that stream `online/offline`.
- **Weather Card**
  - OpenWeather integration with **10-minute TTL** cache; day/night theming.
- **Stations Map**
  - Station list fetch and markers; basic availability display.
- **NFC/QR Scaffold**
  - Read flow skeleton for station tags.
- **Global Theming & ES Localization**

### New / Improved in Sprint 3
- **Connectivity UX Guardrails**
  - Single-shot **offline snackbar** (debounced; no spam).
  - **Hard-online features auto-disabled** while offline (auth submit, rent/return).
  - Inline **Retry** CTA (invokes `ConnectivityService.pingNow()`).
  - Compact **offline banner** in header.
- **Login Page Link Protection**
  - “Forgot password?” and “No account?” become **non-tappable** and visually muted when offline.
- **Stations SWR (Stale-While-Revalidate)**
  - Serve cached stations instantly → refresh in background → reconcile UI.
- **Rental Network Policy**
  - **Hard-online only** (no offline queueing) with explicit rationale (consistency).
- **Image & Asset Caching**
  - Pre-cache critical assets on first run; disk cache for icons/images (7 days).
- **Local Prefs Hardening**
  - Persist last weather code and night flag for fast cold start.
- **Observability**
  - Emit counters for cache hit/miss, offline aborts, rental API failures, connectivity flips.

---

## b) Business Questions (BQs)

1. **BQ-1:** How many interactions are aborted due to offline state? (by feature: login, rent, return, forgot-pwd, stations)
2. **BQ-2:** How effective is caching? (cache-hit rate by resource: weather, stations, images)
3. **BQ-3:** Does connectivity impact login conversion? (intent → success, segmented by network status)
4. **BQ-4:** What’s “Home” perceived latency? (Time-to-First-Content with SWR vs without cache)
5. **BQ-5:** How frequently do stations change? (% of responses with changed **ETag** per 24h → informs TTL tuning)
6. **BQ-6:** Where do rent/return failures happen? (Top-3 error codes and associated network conditions)

> *Analytics deliverables:* app event table, Python ingest job, and a small dashboard (Power BI/Superset) covering BQ-1..BQ-6.

---

## c) Eventual Connectivity Strategies

### Policy by Feature
- **Hard-online (no offline queue):** must have Internet; otherwise **blocked**
  - **Login/Logout**, **Rent/Return**, **Forgot/Reset password**, **Credential changes**
  - **Rationale:** strong consistency with backend (inventory/billing), avoid double-rent or phantom returns.
- **Soft-online (SWR / graceful degradation):**
  - **Home/Stations**, **Weather card**, **Basic profile**
- **Offline-first (static):**
  - **Icons, images, help texts**

### Scenarios & App Behavior
1. **Cold start with no network**
   - Show compact **OFFLINE banner**.
   - **Home:** render **cached stations** (if any) with a “data may be outdated” badge.
   - **Weather:** render last cached value; auto-refresh once network returns.
2. **Network drops during hard-online action**
   - Relevant buttons become **disabled** immediately.
   - If a submit was in-flight and fails, show a **single** message: “No connection. Try again later.”
   - **No local queue** is created.
3. **Flapping / unstable network**
   - **Debounce** connectivity transitions (≈1–2s) to prevent UI flicker.
   - Retries (max 2 with jitter) for **idempotent GETs** (stations, weather).
4. **Fresh install / first run**
   - Pre-cache **static assets** and initialize cache keys.
   - Show skeleton/empty states until the first successful fetch.

### Detection & Propagation
- `ConnectivityService` (isolate) performs lightweight HTTP probes and emits `ConnectivityStatus`.
- `ConnectivityCubit` consumes the stream and drives UI guards (banners, disabled actions).

### Per-endpoint Network Policy
- **GET (idempotent):** **SWR** + bounded retries with jitter.
- **POST/PUT (non-idempotent):** **no auto-retries**, fail fast with clear UX; require explicit user retry on restored network.

```mermaid
flowchart LR
  A[User Action] --> B{Endpoint Type?}
  B -- GET --> C[SWR: return cache]
  C --> D[Background refresh (+retry<=2)]
  D -->|200/304| E[Update UI & cache]
  B -- POST/PUT --> F{Online?}
  F -- No --> G[Disable CTA + show single offline msg]
  F -- Yes --> H[Send once; no auto-retry]
