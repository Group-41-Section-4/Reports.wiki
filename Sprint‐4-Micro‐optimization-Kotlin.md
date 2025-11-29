# Micro-optimisation strategies and profiling

This section documents the micro-optimisations we implemented in the app and how we validated them using Android Studio’s **Profiler / View Line Telemetry**.
For each area we describe:

* **Problem** – what was inefficient.
* **Code change** – what we changed (high-level, not full diff).
* **Impact** – why this reduces CPU, allocations, I/O or jank.
* **Profiling** – how we validated the improvement with *before / after* traces.

> All screenshots mentioned below were captured with **Android Studio Profiler – View Line Telemetry** on a physical device.

---

## 0. size reduce of assets.

Before optimisation:

<img width="791" height="517" alt="image" src="https://github.com/user-attachments/assets/b95ebf5a-64ab-42f7-951f-11e6743632bf" />

After optimisation:

<img width="791" height="517" alt="image" src="https://github.com/user-attachments/assets/a31470b4-dc48-496f-8f83-809a4f303e61" />

## 1. Chat scenario (chat screen and backend calls)

### 1.1 Move image processing off the main thread (High)

**Problem**

* Image loading and processing for the chat UI was happening on the **main thread**, adding work to every frame and increasing jank.

**Code change**

* Moved any heavy image operations (decode/resize) to background threads.
* Reduced image size where possible (smaller bitmaps, correct `contentScale`).

**Impact**

* Less work per frame on the UI thread → smoother scrolling and lower jank in the chat screen.
* Lower memory footprint thanks to smaller images.

**Profiling**

* Scenario: open Chat, send messages, scroll through long conversation.
* Observation: in View Line Telemetry the main thread shows fewer long tasks and smoother frame time after the change.

> **Screenshot placeholders**


Before optimisation (Chat – main thread under load):

<img width="791" height="517" alt="image" src="https://github.com/user-attachments/assets/20c35ca1-816f-4fca-ae21-a2dd5f518eb8" />
After optimisation:

<img width="791" height="517" alt="image" src="https://github.com/user-attachments/assets/d8c137c4-7d73-44a1-ab1b-c3b6186c909c" />

---

### 1.2 Lifecycle-aware state collection in `ChatbotScreen` (High)

**Problem**

* The screen used `collectAsState()` on several `Flow`s.
* These flows kept collecting even when the screen was not in `STARTED/RESUMED`, so the chat kept doing work in the background.

**Code change**

* Replaced:

  * `collectAsState()`
* With:

  * `collectAsStateWithLifecycle()` for `chat`, `chatbotState` and `isConnected`.

**Impact**

* When the chat screen is not visible, flows stop collecting → fewer CPU wakeups and recompositions while the app is in the background.

**Profiling**

* Scenario: open Chat, send several messages, then send app to background.
* Before: CPU timeline shows regular wakeups while in background.
* After: background CPU usage is clearly lower; fewer spikes.

---

### 1.3 Reuse a single `Gson` instance in `ChatbotRepositoryImpl` (High)

**Problem**

* Each call to `sendMessage()` created new `Gson()` instances for both `toJson()` and `fromJson()`.
* In a long conversation this creates many short-lived objects and GC pressure.

**Code change**

* Added a single lazily-initialised property:

```kotlin
private val gson by lazy { Gson() }
```

* Replaced `Gson().toJson(...)` / `Gson().fromJson(...)` with this shared instance.

**Impact**

* Fewer `Gson` allocations per request → lower memory pressure and fewer GC pauses during chat sessions.

**Profiling**

* Scenario: send ~30 quick messages.
* Before: Allocation trace shows many `com.google.gson.Gson` instances.
* After: number of `Gson` allocations is significantly reduced.

---

### 1.4 Remove redundant Room read after insert in `ChatbotRepositoryImpl` (High)

**Problem**

* After inserting a message, the code queried Room to fetch the just-inserted row only to log it.
* This extra `SELECT` added I/O and CPU but didn’t affect behaviour.

**Code change**

* Kept only:

  * `val localId = messageDao.insert(entity).toInt()`
  * Log only `localId` instead of loading the full entity again.

**Impact**

* One less database read per message → lower I/O and CPU usage, especially in long chats.

**Profiling**

* Scenario: send ~20 messages.
* Before: Database profiler shows an extra `SELECT` after each `INSERT`.
* After: only `INSERT` operations remain in this flow.

---

### 1.5 Avoid double `Chat` creation in `ChatbotViewModel` (Medium)

**Problem**

* `sendMessage()` was:

  * Copying `messages` into a `MutableList`.
  * Creating `Chat(currentList)` twice (UI state and request).

**Code change**

* Use immutable list concatenation:

```kotlin
val updatedMessages = currentMessages + newMessage
val updatedChat = Chat(updatedMessages)
_chat.value = updatedChat
val reply = chatbotRepository.sendMessage(updatedChat)
```

**Impact**

* Fewer temporary lists and `Chat` instances → fewer allocations per message and more idiomatic Kotlin.

**Profiling**

* Scenario: send ~50 messages in one session.
* After optimisation the allocation trace shows fewer temporary list and `Chat` objects.

---

## 2. Map & stations scenario (location, map, weather worker)

### 2.1 Throttle location updates in `MainScreen` (High)

**Problem**

* `LaunchedEffect(location)` sent the current location to the backend on every change, even for tiny GPS jitter, causing unnecessary network traffic and CPU usage.

**Code change**

* Introduced `lastSentLat/lastSentLon` and a **distance threshold (~20 m)** using `GeoUtils.distanceMeters`.
* Only send location when the user has moved more than the threshold.

**Impact**

* Fewer redundant network requests and less work decoding responses.
* Better battery usage while keeping adequate location accuracy.

**Profiling**

* Scenario: walk ~5 minutes with the map screen open.
* Before: many location requests in Network profiler.
* After: significantly fewer requests (roughly halved) for the same path.

---

### 2.2 Stability filter in `GPSManager` (Medium)

**Problem**

* Every GPS emission was propagated through `locationFlow()` even if the movement was only a few meters; this created recompositions and extra work in upper layers.

**Code change**

* Cached the last emitted `Location`.
* Only emit a new value when `distanceTo(previous) > 10f`.

**Impact**

* Fewer flows emissions and recompositions for almost-identical positions, while still updating UI when the user actually moves.

**Profiling**

* Scenario: walk ~3–5 minutes with the map open.
* After optimisation, log count / trace shows fewer location emissions per minute.

---

### 2.3 Reuse `OkHttpClient` with timeouts in `WeatherWorker` (Medium)

**Problem**

* Each `WeatherWorker` instance lazily created its own `OkHttpClient`.
* No explicit timeouts were configured, so workers could stay alive for a long time on bad networks.

**Code change**

* Moved `OkHttpClient` into a `companion object` with:

```kotlin
OkHttpClient.Builder()
  .connectTimeout(10, SECONDS)
  .readTimeout(10, SECONDS)
  .writeTimeout(10, SECONDS)
  .build()
```

**Impact**

* Fewer client instances and better connection reuse.
* Shorter stuck jobs on slow networks → less background CPU and battery drain.

**Profiling**

* Scenario: trigger `WeatherWorker` with poor connectivity.
* Before: multiple worker instances and long-running requests.
* After: worker duration respects timeouts; fewer OkHttp threads live at once.

---

### 2.4 Use shared `GeoUtils.distanceMeters` in `WeatherWorker` (Medium)

**Problem**

* `WeatherWorker` had its own Haversine implementation, duplicated from `GeoUtils.distanceMeters`, increasing maintenance cost.

**Code change**

* Removed the local distance function and reused `GeoUtils.distanceMeters` everywhere.

**Impact**

* Single, optimisable distance implementation.
* Slightly smaller bytecode and less duplication (micro impact but cleaner).

**Profiling**

* No specific numeric impact expected; mainly a maintainability optimisation.

---

Before optimisation:

<img width="791" height="517" alt="image" src="https://github.com/user-attachments/assets/576a28a0-f844-46dc-8ee0-75cac5d7961a" />
After optimisation:

<img width="791" height="517" alt="image" src="https://github.com/user-attachments/assets/d8179614-2a0f-41d8-9172-0ec7acceeeae" />


Before optimisation:

<img width="791" height="517" alt="image" src="https://github.com/user-attachments/assets/9a10173d-1144-4257-a4cb-8484c0270cc9" />

After optimisation:

<img width="791" height="517" alt="image" src="https://github.com/user-attachments/assets/6fcf4439-fe31-411b-b69a-f008c9a321fb" />

---

## 3. Pedometer scenario

### 3.1 Avoid coroutine per sensor event in `AndroidPedometerRepository` (High)

**Problem**

* Each sensor event launched a new coroutine to emit a `StepEvent`:

  * `scope.launch { _events.emit(...) }`
* With high step frequency this meant many tiny coroutines and scheduling overhead.

**Code change**

* Replaced coroutine launch with `_events.tryEmit(...)` inside the sensor callback.

**Impact**

* No coroutine creation per step event.
* Uses the flow’s buffer for backpressure; CPU usage drops while walking.

**Profiling**

* Scenario: walk ~5 minutes with pedometer active.
* After optimisation, the CPU trace shows fewer coroutines and lower background CPU.

---

### 3.2 Conflate step events in `PodometroManager` (Medium)

**Problem**

* `observeStepEvents().collect { ... }` updated the `StateFlow` on every sensor event.
* This caused many recompositions in the pedometer UI.

**Code change**

* Added `.conflate()` before collecting:

```kotlin
repo.observeStepEvents()
  .conflate()
  .collect { ev -> ... }
```

**Impact**

* Intermediate step events are collapsed; the UI focuses on the latest count.
* Fewer recompositions and smoother animations.

---

### 3.3 Lifecycle-aware step collection in `PedometerCounter` (Medium)

**Problem**

* `collectAsState()` was used for `count` and `isRunning`, so flows kept collecting even when the composable was not visible.

**Code change**

* Switched to `collectAsStateWithLifecycle()` for both values.

**Impact**

* No unnecessary step updates when the pedometer screen is in the back stack.
* Lower CPU and wakeups while the screen is hidden.


---

## 4. Large lists scenario (history, stations, notifications)

### 4.1 Stable keys in `HistoryScreen` (Medium)

**Problem**

* `LazyColumn` used `itemsIndexed(history) { _, h -> ... }` with no key, so identity was based only on position.

**Code change**

* Added a stable key: `key = { _, h -> h.id }`.

**Impact**

* Compose can better reuse item composition when items are inserted/removed.
* Less recomposition and more stable scrolling for long history lists.

---

### 4.2 Stable keys in `Stations` bottom sheet (Medium)

**Problem**

* Station list also lacked explicit keys.

**Code change**

* Switched to:

```kotlin
items(
  items = stationsUiState.stations,
  key = { station -> station.id }
) { station -> ... }
```

**Impact**

* Same benefits as history: smoother updates when stations data changes.

---

### 4.3 Simplified keys in `NotificationsScreen` (Medium)

**Problem**

* Keys were built as `"${item.id}#$index"`, allocating a new `String` for each item.

**Code change**

* Simplified to `key = { _, item -> item.id }`.

**Impact**

* Avoids unnecessary `String` allocations for keys, reducing GC pressure on large notification lists.

---

## 5. Auth, profile and rentals scenario

### 5.1 `derivedStateOf` for profile percentage (Low)

**Problem**

* The distance progress percentage was recomputed in every recomposition even though it only depends on `userDistance`.

**Code change**

* Wrapped the calculation in a `remember(userDistance) { derivedStateOf { ... } }`.

**Impact**

* Micro-optimisation; keeps derived values consistent with Compose best practices and avoids future redundant work if more composables depend on the same state.

---

### 5.2 Lifecycle-aware login and sign-up state (Medium)

**Problem**

* Login and sign-up screens used `collectAsState()` for their state flows, which continued collecting when the screen was not visible.

**Code change**

* Replaced with `collectAsStateWithLifecycle()` for `loginState` and `signUpState`.

**Impact**

* CPU usage drops when auth screens are in the back stack or the app is backgrounded.

---

### 5.3 Group `LaunchedEffect(Unit)` blocks in `RentScreen` (Low)

**Problem**

* Multiple `LaunchedEffect(Unit)` blocks were used for:

  * Fetching active rentals.
  * Connectivity checks.
  * Navigation logic.
* This produced several independent coroutines at start-up.

**Code change**

* Grouped initial work into a **single** `LaunchedEffect(Unit)` and used `LaunchedEffect(navigateToMain)` for navigation.

**Impact**

* Fewer jobs launched and a clearer, more predictable initialisation order.

---

### 5.4 Lifecycle-aware notifications state (Low/Medium)

**Problem**

* Notification screen collected its `notifications` flow with `collectAsState()`.

**Code change**

* Switched to `collectAsStateWithLifecycle()`.

**Impact**

* Stops collecting notifications when the screen is not visible, reducing background work.

---

## 6. QR scanner scenario (CameraX)

### 6.1 Avoid unnecessary camera reconfiguration in `QrScannerScreen` (Medium)

**Problem**

* The CameraX configuration (preview and `ImageAnalysis`) lived inside a listener that could be affected by recompositions, potentially reconfiguring the camera pipeline more often than needed.

**Code change**

* Ensured `ProcessCameraProvider.getInstance(context)` is remembered.
* Reused a single executor and kept camera setup scoped to `DisposableEffect(lifecycleOwner)` with the remembered provider.

**Impact**

* Avoids repeated setup of `Preview` and `ImageAnalysis` when the UI recomposes.
* Reduces CPU overhead and potential frame drops in the camera preview.

**Profiling**

* Scenario: open QR scanner, rotate device, navigate away and back.
* After optimisation, View Line Telemetry shows more stable CPU usage and shorter camera initialisation periods.

---

## 7. Profiling methodology and test cases

We validated each optimisation qualitatively using:

* **Android Studio Profiler** (CPU, Memory, Network, Energy).
* **View Line Telemetry** for per-line CPU and memory cost.
* **System Trace / Perfetto** for frame timing and threads.
* **WorkManager Inspector** for worker duration and scheduling.
* `adb shell dumpsys gfxinfo` for jank / frame statistics when relevant.

### Reproducible manual scenarios

* **Chat** – open chat, send ~30–50 messages, scroll full history up and down.
* **Map & stations** – open main map, move around or use mock locations, open stations bottom sheet and scroll.
* **Pedometer** – open the steps screen, walk 3–5 minutes with the screen on; repeat with screen off but app in foreground.
* **History & notifications** – generate ≥50 history entries and notifications, then scroll both lists.
* **Auth & rentals** – go through login / sign-up flows, open rent screen, scan QR (or simulate), navigate between screens and background the app.
* **QR scanner** – open the scanner, rotate the device several times and return to the screen.

In all cases we captured **before / after** traces and exported screenshots of the relevant profiler view, which are embedded above as evidence.

---

## 8. Limitations and future work

* We focused on **local micro-optimisations**; the overall architecture (layers, navigation, etc.) remains unchanged.
* Thresholds like *distance in meters* or *HTTP timeouts* were chosen conservatively and should be tuned with more production data.
* The comparison is currently **visual** (screenshots) rather than numeric metrics; future iterations can add benchmark projects or automated Macrobenchmark tests to obtain exact numbers.