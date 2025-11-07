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
- [Video](#video)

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
- **Chatbot: Sombri-Ya**
- **Pedometer**

### New / Improved in Sprint 3
- Forgot/Reset password with deep links.
- **Connectivity behaviors by feature:** Home map, **NFC** rent/return, and **Notifications panel** with network guards.
- **Payment Methods LRU (capacity 5):** keeps the most recently used card at the top.
- **Local DB for rental history:** instant read and **background sync** with backend.

---

## b) Business Questions (BQs)

1. **BQ2** – Which feature do users use more to rent: NFC or QR code? *(Santi C)*
2. **BQ3** – What is the frequency of booking at the same place? *(Silva)*
3. **BQ4** – What is the dropout rate of our users? *("put the button back") *(Santi T)*
4. **BQ5** – In which locations do users open the app most often to look for an umbrella? *(Juan Diego)*
5. **BQ6** – What periods have the most umbrella loans, and how do they relate to class start/end schedules? *(Gaby)*

> *Analytics deliverables:* app event table, Python ingest job, and a small dashboard (Power BI/Superset) covering BQ-2..BQ-6.

---

## c) Eventual Connectivity Strategies

### Policy by Feature
- **Hard-online (no offline queue):** must have Internet; otherwise **blocked**  
  Features: **Login/Logout**, **Rent/Return**, **Forgot/Reset password**, **Credential changes**.  
  *Rationale:* strong consistency with backend (inventory/billing), avoid double-rent or phantom returns.
- **Soft-online (SWR / graceful degradation):** **Home/Stations**, **Weather card**, **Basic profile**, **Notifications panel**.
- **Offline-first (static):** **Icons, images, help texts**.

### Scenarios & App Behavior
1. **Cold start with no network**
   - Show **OFFLINE banner**.
   - **Home:** render **cached stations** with an “Outdated” badge.
   - **Weather:** render last cached value; auto-refresh when network returns.
   - **If a session existed:** allow entering Home; hard-online features remain blocked.
2. **Network drops during a hard-online action**
   - Relevant buttons become **disabled** immediately.
   - If a submit fails, show **one** message: “No connection. Try again later.”
   - **No local queues** are created.
3. **Flapping / unstable network**
   - **Debounce** connectivity transitions (~1–2 s) to prevent UI flicker.
   - Retries (max 2 with jitter) only for **idempotent GETs**.
4. **Fresh install / first run**
   - Pre-cache **static assets** and initialize cache keys.
   - Show skeleton/empty states until the first successful fetch.

### Detection & Propagation
- **Connectivity Monitor** (isolate): reachability/Wi-Fi + light HTTP probe; **notifies changes** via `Stream<ConnectivityStatus>` (Android can integrate OS network callbacks via **Flow**).
- **ConnectivityCubit** consumes the stream and **drives** banners, guards, and disabling of actions.

### Per-endpoint Network Policy (including newly covered surfaces)
- **Home map (GET stations):** **SWR** + bounded retries + in-memory LRU (see caching).
- **NFC rent/return (POST):** **fail-fast**, no automatic retries.
- **Notifications panel (GET):** **SWR** + light backoff.
- **POST/PUT non-idempotent:** no auto-retry; manual retry after connectivity is restored.

---

## d) Local Storage Strategies

| Type | Tech | What we store | Retention |
|---|---|---|---|
| **Secure store** | `flutter_secure_storage` | Access token, sensitive toggles | Until logout |
| **Preferences** | `SharedPreferences` | `weather.code`, `isNight`, onboarding flags, **`prefs:user:email`** | Persistent |
| **KV / objects** | `Hive` / `drift` | **`cache:user:profile:v1`**, **rental history**, cached stations | Per-resource TTL / sync |
| **Light logs** | Rotating file / `Hive` | Telemetry when upload fails | 24–72h |

**Added details**
- **User session:** on sign-in, persist user (basic profile and `email`) for **auto-sign-in** and partial offline start.
- **Rental history (local DB):** instant read; when online, **background sync** with backend and reconciliation.

**Suggested keys**
- `cache:weather:<lat>,<lon>` — TTL **10m**
- `cache:user:profile:v1` — TTL **24h**, purge on profile update
- `prefs:user:email`
- `img:station:<id>` — managed by cache manager with ETag
- `local:history:rentals` — table/box with rentals and `synced_at`

---

## e) Multi-threading Strategies

### Goals
- Keep UI frame time **≤16 ms**.
- Absorb network flaps without jank.
- Offload CPU/IO-heavy/background work away from the main isolate.

### Our Isolates (three)

1. **Connectivity Monitor Isolate** *(long-lived)*
   - **Does:** HTTP probe + reachability/Wi-Fi, debounce transitions, emits `online/offline`.
   - **Messaging:** `Stream<ConnectivityStatus>`; optional Android integration with **Flow**.
   - **Targets:** probe ≤150 ms; emissions at most every 1–2 s (debounce).

2. **App Core Worker Isolate** *(long-lived service worker)*
   - **Does:** SWR refresh (stations/weather), ETag validation, light data transforms, **rental history sync**, image pre-cache, telemetry batching.
   - **Failure policy:** per-job timeout (10 s), retries for idempotent GETs (max 2 + jitter).

3. **Pedometer Isolate** *(sensor aggregation)*
   - **Does:** subscribe to step events, aggregate per window, write debounced snapshots to local store.
   - **Concurrency:** **Stream** of snapshots + **async/await** with futures for IO.

> **Rule:** heavy JSON (≥200 KB or ≥300 items) is parsed in **App Core Worker**, not on the UI isolate.

---

## f) Caching Strategies

### Layers & Responsibilities
| Layer | Tech | Purpose | TTL / Validation |
|---|---|---|---|
| **In-memory (UI)** | **Custom LRU** + Flutter ImageCache | **Nearby stations** and images | LRU; warm-up in Splash |
| **KV persistent** | `Hive` / `drift` | Stations, profile, small lists, **rental history** | Per-resource TTL, ETag-aware |
| **Preferences** | `SharedPreferences` | Lightweight flags, **Payment Methods LRU indices/ids** | Persistent |
| **Secure** | `flutter_secure_storage` | Tokens | Until logout |
| **Assets/Images** | `flutter_cache_manager` | Icons, station images | 7 days, respect ETag/Last-Modified |

### Policies by Resource
- **Stations (GET)**
  - **In-memory LRU of stations within 100 meters** of the user; when requesting stations, check LRU first.
  - If not in LRU → hit backend, **store** in LRU and in KV (`cache:stations:v1`), then respond.
  - **KV TTL:** 5 min · **Mode:** SWR + `If-None-Match` (count 304s).
- **Weather (GET)**
  - **Key:** `cache:weather:<lat>,<lon>` · **TTL:** 10 min · serve stale immediately and revalidate in background.
- **Profile (GET)**
  - **Key:** `cache:user:profile:v1` · **TTL:** 24 h · purge after profile update.
- **Payment Methods (LRU 5)**
  - LRU with **5 slots**, keeping the **most recently used** card at the top; persist ids/aliases in `SharedPreferences` for fast boot.
- **Images/Assets**
  - Cache manager · TTL 7 days · respect `ETag`/`Last-Modified`.

### Invalidation & Coherency
- **After rent/return success:** invalidate `cache:stations:v1` and refetch; update in-memory LRU.
- **After login/logout:** clear `cache:user:*` and tokens; keep Payment LRU only if user-scoped.
- **After profile update:** purge `cache:user:profile:v1` and refetch.
- **After app version change:** bump namespace (e.g., `cache:stations:v2`) to avoid stale schemas.

### Instrumentation (feeds BQs)
- Metrics: `cache_hit`, `cache_miss`, `stale_served`, `etag_304`, `retry_attempt`, `offline_abort`, `ttfc_ms`, `revalidate_ms`.
- NFC vs QR: events `rental_started { authType: NFC|QR }`, `rental_completed`.

### Edge Cases & Fallbacks
- Expired **and** no network → serve last cache with “Outdated” badge.
- Poisoned cache (parse error) → delete key and retry once.
- Large payloads → chunked writes to Hive.

---

## Acceptance Criteria

**Offline**
- “Sign in” **disabled** without network; only **one** offline snackbar within an 8–10 s window.
- If the user had a prior session, they can open Home; hard-online features remain blocked.
- Home shows cached stations with an “Outdated” badge.

**Connectivity**
- Banner does **not flicker** on offline→online→offline transitions <1.5 s.
- **Home map** uses SWR + LRU and renders in <150 ms from cache.
- **NFC rent/return** fails fast without network and does not auto-retry.
- **Notifications panel** degrades via SWR with light backoff.

**Caching**
- Stations LRU keeps only **within 100 m** and respects capacity.
- **Payment Methods LRU** has **5 entries** and MRU at position 1.
- Weather ≤1 request/10 min per location; images respect ETag (count 304s).

**Local Storage**
- Session persists user/email for auto-sign-in; local rental history is visible offline and synced in background.

**Observability**
- `cache_hit/miss`, `offline_abort`, `retry_attempts` events captured and queryable.

---

## Rationale (Why These Choices)
- **No queues for rent/return:** inventory and billing require **strong consistency**.
- **SWR + spatial LRU for stations:** better **TTFC** and spatial relevance; lower bandwidth.
- **Payment LRU:** reduces checkout friction by surfacing the **most used** card first.
- **Local DB for history:** instant offline UX followed by **eventual consistency** through sync.
- **Connectivity isolate with debounce:** less visual churn and lower jank during flaps.
- **ETag + metrics:** data savings and a foundation for future **TTL tuning**.

---

## Video
[Video](https://youtu.be/dgkqAUqhuIg)
