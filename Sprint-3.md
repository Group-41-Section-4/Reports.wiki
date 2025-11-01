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
- **Weather Card**
  - OpenWeather integration with **10-minute TTL** cache; day/night theming.
- **Stations Map**
  - Station list fetch and markers; basic availability display.
- **NFC/QR Scaffold**
  - Read flow skeleton for station tags.
- **Global Theming & ES Localization**
- **Chatbot: Sombri-ya**
- **Pedometer**

### New / Improved in Sprint 3
 - Forgot/Reset password with Deep-links.

---

## b) Business Questions (BQs)

1. BQ2 - Which feature are the users using more for renting: NFC or QR code? (Santi C)
2. BQ3 - What is the frequency of booking at the same place? (Silva)
3. BQ4 - What is the dropout rate of our users? (Volver a poner botón) (Santi T)
4. BQ5 - In which locations do users open the app most frequently to look for an umbrela? (Juan Diego)
5. BQ6 - What periods of time are the ones with the most umbrella loans, and how are they related to the class entry and exit schedules? (Gaby)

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
