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
- Forgot/Reset password with deep-links.

---

## b) Business Questions (BQs)

1. **BQ2** – Which feature are the users using more for renting: NFC or QR code? *(Santi C)*
2. **BQ3** – What is the frequency of booking at the same place? *(Silva)*
3. **BQ4** – What is the dropout rate of our users? *(“put the button back”) *(Santi T)***
4. **BQ5** – In which locations do users open the app most frequently to look for an umbrella? *(Juan Diego)*
5. **BQ6** – What periods of time have the most umbrella loans, and how do they relate to class entry/exit schedules? *(Gaby)*

> *Analytics deliverables:* app event table, Python ingest job, and a small dashboard (Power BI/Superset) covering BQ-2..BQ-6.

---

## c) Eventual Connectivity Strategies

### Policy by Feature
- **Hard-online (no offline queue):** must have Internet; otherwise **blocked**  
  Features: **Login/Logout**, **Rent/Return**, **Forgot/Reset password**, **Credential changes**.  
  *Rationale:* strong consistency with backend (inventory/billing), avoid double-rent or phantom returns.
- **Soft-online (SWR / graceful degradation):** **Home/Stations**, **Weather card**, **Basic profile**.
- **Offline-first (static):** **Icons, images, help texts**.

### Scenarios & App Behavior
1. **Cold start with no network**
   - Show compact **OFFLINE banner**.
   - **Home:** render **cached stations** (if any) with an “outdated data” badge.
   - **Weather:** render last cached value; auto-refresh once network returns.
2. **Network drops during a hard-online action**
   - Relevant buttons become **disabled** immediately.
   - If a submit was in-flight and fails, show a **single** message: “No connection. Try again later.”
   - **No local queue** is created.
3. **Flapping / unstable network**
   - **Debounce** connectivity transitions (~1–2s) to prevent UI flicker.
   - Retries (max 2 with jitter) for **idempotent GETs** (stations, weather).
4. **Fresh install / first run**
   - Pre-cache **static assets** and initialize cache keys.
   - Show skeleton/empty states until the first successful fetch.

### Detection & Propagation
- `ConnectivityService` (isolate) performs lightweight HTTP probes and emits `ConnectivityStatus`.
- `ConnectivityCubit` consumes the stream and drives UI guards (banners, disabled actions).

### Per-endpoint Network Policy
- **GET (idempotent):** **SWR** + bounded retries with jitter.
- **POST/PUT (non-idempotent):** **no auto-retries**, fail fast with clear UX; require explicit user retry once network is restored.

---

## d) Local Storage Strategies

| Type | Tech | What we store | Retention |
|---|---|---|---|
| **Secure store** | `flutter_secure_storage` | Access token, sensitive toggles | Until logout |
| **Preferences** | `SharedPreferences` | `weather.code`, `isNight`, onboarding flags | Persistent |
| **KV / structured cache** | `Hive` (or `drift`) | Stations (`stations:v1`), basic profile | Per-resource TTL |
| **Asset/Image cache** | `flutter_cache_manager` | Icons, station photos | 7 days (respect ETag/Last-Modified) |
| **Light logs** | Rotating file / `Hive` | Telemetry when upload fails | 24–72h |

**Suggested keys**
- `cache:weather:<lat>,<lon>` — TTL **10m**
- `cache:stations:v1` — TTL **5m**, SWR
- `cache:user:profile:v1` — TTL **24h**, purge on profile update
- `img:station:<id>` — managed by cache manager with ETag

---

## e) Multi-threading Strategies

### Goals
- Keep UI frame time ≤ **16 ms**.
- Absorb network “flaps” without jank.
- Offload CPU/IO-heavy/background work away from the main isolate.

### Our Isolates (exactly three)

1. **Connectivity Monitor Isolate** *(long-lived)*
   - **Responsibilities:** lightweight HTTP probe + OS reachability; debounce transitions; emit `online/offline`.
   - **Triggers:** app start; stays alive while app is in foreground.
   - **Messaging:** `SendPort` → `Stream<ConnectivityStatus>` consumed by `ConnectivityCubit`.
   - **Perf targets:** probe ≤ **150 ms**; emit changes at most every **1–2 s** (debounce).
   - **Failure policy:** exponential backoff on probe errors; never crash the app.

2. **App Core Worker Isolate** *(long-lived service worker for background tasks)*
   - **Responsibilities:** SWR background refresh (stations/weather), ETag validation, small data transforms, telemetry batching/flush, image pre-cache warmup.
   - **Triggers:** on demand (e.g., `refresh()`), after successful mutations (rent/return → invalidate stations), and periodic maintenance (e.g., every 5–10 min while foreground).
   - **Messaging:** command pattern (`RefreshStations`, `WarmImages`, `FlushTelemetry`) over `SendPort`; responses via `Stream<CoreWorkerEvent>`.
   - **Perf targets:** individual job ≤ **2 s**; queue coalescing (merge duplicate refresh commands).
   - **Failure policy:** per-job timeout (**10 s**); log and surface non-fatal failures to analytics; retry idempotent GETs max **2** with jitter.

3. **Pedometer Isolate** *(sensor aggregation)*
   - **Responsibilities:** subscribe to step events, aggregate per-window (e.g., 15 s), compute distance estimates, write debounced snapshots to local store.
   - **Triggers:** user opts-in; active while app foreground (or per OS background constraints).
   - **Messaging:** periodic `PedometerSnapshot { steps, distance_m, window }` to UI; accepts `Reset`/`Pause`/`Resume`.
   - **Perf targets:** aggregation loop work ≤ **1 ms**; disk writes ≤ **1/10 s** and debounced.
   - **Failure policy:** if sensor stream errors, isolate auto-restarts once; otherwise falls back to no-op.

> We purposely **do not** parse heavy JSON on the UI isolate. When payloads exceed the threshold (≥ **200 KB** or ≥ **300** items), parsing is executed in the **App Core Worker**.

### Async / Futures / `await` usage (how concurrency is structured)
- **I/O-bound work:** use `async`/`await`; never block the UI isolate.
- **CPU-bound work:** send a command to **App Core Worker** or **Pedometer Isolate**.
- **Fire-and-forget with logging** (e.g., SWR revalidate):
  ```dart
  // ignore: unawaited_futures
  () async {
    try { await stationsRepo.refresh(); }
    catch (e, st) { log('revalidate failed', error: e, stackTrace: st); }
  }();


---

## f) Caching Strategies

### Layers & Responsibilities
| Layer | Tech | Purpose | TTL / Validation |
|---|---|---|---|
| **In-memory** | Maps/Providers | Hot objects for the current session | Evicted on app kill |
| **KV persistent** | `Hive` / `drift` | Stations, profile, small lists | Per-resource TTL, ETag-aware |
| **Preferences** | `SharedPreferences` | Lightweight flags | Persistent |
| **Secure** | `flutter_secure_storage` | Tokens | Until logout |
| **Assets/Images** | `flutter_cache_manager` | Icons, station images | 7 days, respect ETag/Last-Modified |

### Policies by Resource
- **Weather (GET)**  
  **Key:** `cache:weather:<lat>,<lon>` · **TTL:** 10 min · **Mode:** serve stale immediately → background revalidate.
- **Stations (GET)**  
  **Key:** `cache:stations:v1` · **TTL:** 5 min · **Mode:** SWR + `If-None-Match` with `ETag` (count 304s).
- **Profile (GET)**  
  **Key:** `cache:user:profile:v1` · **TTL:** 24 h · **Invalidation:** purge after profile update.
- **Images/Assets**  
  Managed by cache manager · **TTL:** 7 days · Respect `ETag`/`Last-Modified`; pre-cache critical icons.

### Invalidation & Coherency
- **After rent/return success:** invalidate `cache:stations:v1` and refetch.
- **After login/logout:** clear `cache:user:*` and user-scoped caches; clear tokens.
- **After profile update:** purge `cache:user:profile:v1` and refetch.
- **After app version change:** bump namespace (e.g., `cache:stations:v2`) to avoid stale schema.

### Instrumentation (feeds BQs)
Emit counters/timers per resource:
- `cache_hit`, `cache_miss`, `stale_served`
- `etag_304`, `retry_attempt`
- `offline_abort`
- `ttfc_ms` (time to first content), `revalidate_ms`

### Edge Cases & Fallbacks
- Expired but **no network** → serve last cache with “Outdated” badge.
- Poisoned cache (parse error) → delete key and retry once.
- Large payloads → chunked writes to Hive to avoid frame drops.

---

## Acceptance Criteria
- **Offline**
  - “Sign in” button disabled; only **one** offline snackbar within 8–10s window.
  - “Forgot password?” / “No account?” links non-tappable and muted.
  - Home shows cached stations (if present) with an “Outdated data” badge.
- **Unstable network**
  - Rapid offline→online→offline (<1.5s) does **not** flicker the banner.
- **SWR**
  - Home renders cached stations in <150 ms and revalidates in background.
- **Caching**
  - Weather limited to ≤1 request/10 min per location unless user forces refresh.
  - Image requests respect ETag; 304s are counted.
- **Observability**
  - `cache_hit/miss`, `offline_abort`, `retry_attempts` events recorded.

---

## Rationale (Why These Choices)
- **No offline queue for rent/return:** inventory and billing require **strong consistency**; local queues risk double-rent or phantom returns.
- **SWR for stations/weather:** acceptable **eventual consistency** with fast time-to-first-content improves perceived performance.
- **Connectivity isolate + debounce:** reduces UI churn and avoids jank during network flaps.
- **ETag-aware caches:** reduce bandwidth and enable evidence-based TTL tuning for future iterations.
