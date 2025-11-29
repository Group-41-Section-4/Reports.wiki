# Sprint 4 — New Features, Optimizations, Local Storage, Multithreading, Caching and more (Sombri-Ya)

## Value Proposition

The core value proposition of Sombri-Ya is to offer on-demand, reliable, and sustainable access to umbrellas in a city with highly variable weather, while generating operational and business insights from every rental. For end users, the app promises “dry, predictable commutes without needing to own or carry an umbrella”: whenever it starts raining, they can quickly locate the nearest station, rent an umbrella with a few taps, and return it at any other station when the rain ends.

This promise is grounded in the features already implemented. The map of stations with availability indicators reduces search costs and uncertainty: users can see where there are umbrellas before walking to a station. The rental flow, integrated with NFC tags, minimizes friction and rental time. The rental history and rental-detail views provide transparency over past usage (start/end station, timestamps, duration) and help build trust in the service. The damage report form (rental-format), which allows attaching a description and a photo—even offline, thanks to the queued local storage—reinforces the perception of quality and safety: users know that broken umbrellas can be reported and taken out of circulation. The profile, which aggregates number of rentals and step counts, creates an additional layer of perceived value by transforming occasional usage into a personal record of mobility and “saved from the rain” events.

Our business questions are aligned with this value proposition and help us evaluate whether we are actually delivering it. Questions such as which stations concentrate the highest demand, at what times rentals peak, how often users repeat rentals, and how frequently umbrellas are reported as damaged allow us to measure reliability and convenience in practice. By analyzing correlations between rainy periods, station usage, and user segments, we can check whether Sombri-Ya truly reduces the pain of unexpected rain or if there are gaps in coverage or availability that erode the promised value.

From a revenue perspective, Sombri-Ya is conceived primarily as an eB2B solution. The main clients are institutions—universities, companies, shopping centers, transport hubs—that pay to deploy and maintain umbrella stations as an added-value service for their communities. These institutional clients benefit from (1) the physical service of umbrellas that improve their users’ experience on rainy days, and (2) analytics derived from the collected data: demand per station and time of day, patterns of movement between locations, frequency of repeat usage, and operational indicators such as damage rates or stock-outs. This opens the door to different B2B pricing schemes: fixed-fee contracts per station, tiered plans based on number of active users or rentals, or premium plans that include custom analytics dashboards and service-level agreements for maintenance and redistribution.

---

## Table of Contents

* Value Proposition  
* a) Feature List  
* b) Business Questions (BQs)  
* c) Micro-Optimization Strategies  
* d) Eventual Connectivity Strategy  
* e) Local Storage Strategy  
* f) Multithreading Strategy  
* g) Caching Strategy  
* h) Implemented Views  
* i) Rationale  
* j) Video  

---

## a) Feature List

In Sprint 4 we focused on extending and polishing the core experience around rentals, profile information and support flows. On the profile side, we integrated the steps counter with the backend so the app can correlate movement with usage, ensured that the email is consistently displayed and updated, and prepared the path for managing a profile photo without degrading performance. We also implemented the delete-account feature, wired to the backend with a clear confirmation flow, so users can formally request that their account be removed in a consistent way.

At the station level, we added support for retrieving station images from the backend and caching them locally. This not only improves the aesthetics of the map and station views, but also reduces load time on repeated visits. The rental experience now includes a detailed history view that displays start station, end station, time, cost and other rental metadata; once the information has been fetched, it is designed to be safely readable offline. To handle incidents, we implemented a report form for damaged umbrellas that stores drafts (text and image) locally and re-sends them automatically when the network becomes available again, avoiding data loss if the connection drops.

We also improved support and navigation. A help chatbot was added as a lightweight FAQ assistant whose processing runs off the main isolate to avoid UI freezes. The main menu was redesigned to provide central access to profile, history, the chatbot and the new Terms & Conditions screen, making the information architecture more coherent. Finally, we created a dedicated T&C view where users can read the terms in full and whose acceptance is stored locally, so the app can remember that the user already agreed without asking repeatedly.

### Sprint 2 – Core MVP

- **Authentication**
  - Email + password login (BLoC), logout, secure token storage.
- **Weather Card**
  - OpenWeather integration with a short-TTL cache and day/night theming.
- **Stations Map**
  - Station list fetch from the backend and basic availability markers.
- **NFC / QR Scaffold**
  - Initial read flow for station tags (rental scaffold).
- **Global Theming & ES Localization**
  - Common color + typography system and Spanish localization.
- **Chatbot: Sombri-Ya**
  - Embedded FAQ / help assistant for common questions.
- **Pedometer**
  - Step counter service exposed in the profile area.

---

### Sprint 3 – Eventual Connectivity, Storage & Caching

- **Forgot / Reset Password with Deep Links**
  - End-to-end flow to request a reset, open the app via deep link, and set a new password.
- **Connectivity Behaviors by Feature**
  - Network guards and user feedback for:
    - Home map (station list and availability).
    - NFC rent / return flow.
    - Notifications panel.
- **Payment Methods LRU (Capacity 5)**
  - Local cache that keeps the most recently used payment method at the top of the list.
- **Local DB for Rental History**
  - Rental history stored locally for instant reads, with background synchronization against the backend when connectivity is available.

---

### Sprint 4 – Advanced UX, Offline Reports & Micro-optimizations

- **Profile & Account Enhancements**
  - Profile page showing total rentals, step count, user email and profile picture.
  - Consistent profile header reused in Menu and Manage Account screens.

- **Rental History Detail**
  - New rental-detail screen with richer information (start/end time, start/end station, duration, distance, status).
  - Backend support extended to expose both `start_station` and `end_station` in the export / detail APIs.

- **Integrated Damage Report (Rental-Format)**
  - Report form attached to a specific rental from the history.
  - Rating, optional description and photo upload.
  - Offline-first pipeline: reports are queued locally (SharedPreferences + repository queue) and flushed when connectivity is restored.

- **Station Image & Report Image Caching**
  - Station entity extended with `image_url`.
  - Station images loaded via `flutter_cache_manager` and reused across map cards / detail views.
  - Same caching strategy applied to damage-report images to avoid unnecessary network fetches.

- **Legal & Settings UX**
  - **Terms and Conditions** screen accessible from the Menu.
  - Acceptance persisted with SharedPreferences so the app remembers that the user has already accepted.

- **Internal Micro-optimizations**
  - Use of cached data (stations, rentals, images) to reduce CPU work and network calls during interaction and navigation.
---

## b) Business Questions (BQs)

For Sprint 4 we defined a new set of Business Questions that focus on understanding user behavior and operational issues from the data generated by the app. The first question (BQ1, type 4) asks how the average number of daily steps relates to weekly umbrella usage patterns, linking physical activity with service consumption. BQ2 (type 5) examines which stations produce the highest volume of problematic rentals or help-desk requests, which is essential for locating operational “hotspots” where we might need more maintenance, different hardware or better UX guidance.

BQ3 (type 4) explores at what times the application is used the most, helping us identify peak periods and potential bottlenecks. BQ4 (type 4) investigates which stations are most frequently accessed during a normal campus day, which can inform station placement, inventory sizing and prioritization of improvements. Finally, BQ5 (type 5) looks at how umbrella rental spikes correlate with class start and end times, tying usage directly to the academic schedule. Together, these questions feed into the analytics pipeline and dashboards, where they can be monitored and refined over time.

1. **BQ1** – How does the average number of daily steps relate to weekly umbrella usage patterns? (Type 4)  
2. **BQ2** – Which stations produce the highest volume of problematic rentals or help-desk requests? (Type 5)  
3. **BQ3** – At what times is the application used the most? (Type 4)  
4. **BQ4** – What stations are most frequently accessed throughout a normal campus day? (Type 4)  
5. **BQ5** – During what times and days of the week do umbrellas get most congested at certain stations? (Type 5)  

---

## c) Micro-Optimization Strategies

To design our micro-optimizations, we first used the profiling tools on the existing implementation, before any changes. In this baseline run we saw that image-heavy views, especially those showing station images, had noticeable rendering delays; the new rental history detail view triggered nested widget rebuilds; and the report form became sluggish when handling large images because compression and file operations were happening on the main isolate. CPU usage also spiked when parsing larger backend responses and when processing chatbot messages that required more logic.

Based on those profiling results, we implemented a set of targeted micro-optimizations and then ran the profiler again to validate their impact. We reduced unnecessary widget rebuilds by tightening our use of `BlocBuilder` and splitting parts of the UI into smaller, more focused widgets. We deferred and memoized expensive operations where repeated work was detected, offloaded image compression to a separate isolate and applied lazy-loading patterns so that station images are only loaded when actually needed. We replaced blocking file reads with asynchronous versions and added simple debouncing to avoid multiple consecutive calls to the same station endpoints. In the second profiling run we observed that station images loaded much faster, navigation between views produced smoother frame times, chatbot interactions remained responsive even during heavy use, and the report form stayed usable even with large attached images. This completes the required cycle of “profile–optimize–profile again” for this sprint.

### Profiling comparison (before vs. after micro-optimizations)

We ran performance profiling in two stages. First, we used **Android Studio Profiler** in *profile* mode (`flutter run --profile`) to capture CPU, GPU and memory behaviour while performing critical flows such as login and starting a rental. Afterwards, we used **Flutter DevTools** to inspect the same runs in more detail (CPU flame charts, Dart/Flutter library breakdown and FPS timelines).

Across both rounds, the CPU flame charts show a very similar pattern: short blue samples spread across the timeline, with a denser cluster during navigation and rent/login actions. Most of the time is still spent inside the Flutter frame pipeline (`_drawFrame`, `SchedulerBinding.handleDrawFrame`, `WidgetsBinding.drawFrame`, `BuildOwner.buildScope`, `PipelineOwner.flushPaint` and painting methods). On the Dart side, the hot path continues to be the microtask loop (`_startMicrotaskLoop`, `_microtaskLoop`) and futures completing JSON / map work and callbacks. There is no new, isolated long-running function dominating the profile.

The FPS chart with the Impeller engine also maintains the same behaviour as before: a group of red bars (jank) appears around the moment of heavy UI transitions (e.g., navigating into the rental flow), while the rest of the timeline is composed of blue bars at or near 60 FPS. Memory usage remains stable across the session and does not show a continuous upward trend, which suggests the absence of evident leaks during normal interaction.

In summary, the “before vs. after” profiling confirms that performance issues are localized to short spikes during navigation and screen updates, and that there is no new bottleneck introduced by recent changes. The app is mostly bound by normal Flutter rendering and asynchronous work on the main isolate rather than by a single pathological function.

### Micro-optimization strategy: dead code and unused assets

Given that the profiler did not reveal a single dominant hotspot, our main micro-optimization during this sprint was **reducing binary bloat** rather than aggressively refactoring runtime logic. We relied on the **APK size analysis** (Android Studio / `apk-code-size-analysis` in DevTools) to understand where our 42 MB release build was being spent: native libraries (`arm64-v8a`, `x86_64`, `armeabi-v7a`), Flutter/Dart code, third-party packages and the `assets/` + `res/` trees.

From this analysis, we focused on:

- **Removing dead code paths** that were no longer reachable after design changes (e.g., experimental flows that had been replaced, old widgets that were not part of the final navigation graph, or legacy helpers kept only for debugging).
- **Deleting unused assets** (icons, images and other resources that were not referenced from the current UI), which directly reduces the `flutter_assets` and `res/` sections of the APK.
- **Cleaning up configuration and glue code** around features that the team decided not to ship in this release, to avoid keeping dormant logic that still needs to be compiled and linked.

These changes do not drastically alter the CPU flame charts, but they have two important effects for the app:

1. **Smaller APK / install size**, which improves the perceived quality of the app for users with limited storage and reduces download time.
2. **Potentially faster startup and asset loading**, because the runtime has fewer assets to index and less bytecode to load and JIT/AOT-map.

Overall, our micro-optimization work in this sprint was oriented towards making Sombri-Ya leaner by eliminating code and assets that did not contribute to the current feature set, rather than chasing micro-optimizations inside the core Flutter rendering pipeline.

---

## d) Eventual Connectivity Strategy

The app continues to follow an eventual connectivity approach that aims to keep the user experience functional while ensuring that data is synchronized once the network becomes available. When the device is offline, the home screen can still render the last known station list and their cached images, so the user understands the layout of the system. The rental detail view uses cached rental information and replaces missing fields with placeholders instead of blocking access to the screen. The profile view relies on the last known snapshot of steps and rentals, postponing updates until connectivity returns. The damage-report form is designed so that a user can complete and save a report offline; the app keeps that report in a pending state and sends it in the background when it detects that the connection is restored.

Not all operations can be handled this way, so some actions remain strictly hard-online. Deleting an account, submitting finalized rental-format reports and updating account fields require a live connection and are disabled when the connectivity state indicates that the device is offline or unstable. A Connectivity Cubit monitors network status and drives these guards across the UI. Synchronization of pending reports and similar tasks is delegated to a background process that retries using strategies such as exponential backoff, which helps avoid overloading the backend when connectivity is intermittent.

---

## e) Local Storage Strategy

The local storage strategy in this sprint focuses on a small set of high-impact data that improves continuity across sessions and protects the user experience during connectivity problems. For flags and simple values we rely on `SharedPreferences`, which we use, for example, to store whether the user has accepted the Terms & Conditions so that this decision persists across app restarts. We also use local file storage to persist station images after their first download, allowing us to show them immediately on subsequent visits and avoid repeated network requests for the same asset.

More structured information, such as drafts of the damage-report form, is stored using lightweight structured storage that can hold both the description text and a reference to the image file associated with the report. In summary, we store data such as the T&C acceptance flag, pending offline reports (description, image path and rentalId), cached station images with a simple time-to-live policy and basic profile metadata to improve startup behavior. All keys follow a consistent naming scheme, for example `prefs:tac:accepted` and `cache:station:<id>`, which makes housekeeping easier. During warm-up the app also performs basic cleanup of expired cached items so local storage does not grow without control.

---

## f) Multithreading Strategy

Our multithreading strategy in Sprint 4 is centered on keeping the main isolate as light as possible, so that screens remain responsive even when the app is performing heavier work. The chatbot is an example of this approach: its logic for analyzing user input and selecting responses runs in a dedicated isolate, and only the final result is sent back to the UI. This prevents complex processing from blocking scrolling or interactions on the main thread. Another important case is image handling in the damage-report form, where compression and preparation of photos happen off the main isolate before being uploaded or stored.

In addition to these cases, background synchronization work is also treated as a long-lived asynchronous process that communicates with the UI through message passing. Pending reports are re-submitted when the network is available, and success or failure is reported back in a way that does not freeze the interface. Technically, this is achieved through a combination of `compute()` for CPU-bound functions, custom isolates where needed and streams or futures for longer tasks. This combination lets us support more complex workflows without sacrificing the responsiveness expected in a mobile app.

---

## g) Caching Strategy

The caching strategy in this sprint targets resources where reuse substantially improves perceived performance. Station images are cached on disk after they are first downloaded, so the next time the user opens the map or station view, the images can be loaded from local storage rather than waiting for the network. Rental details are cached in memory after their initial fetch so that returning to an already visited rental detail screen is quick and does not require repeated round-trips to the backend. Profile information, especially steps and rental statistics, is also cached so that the profile screen can show meaningful content as soon as it opens, even while a fresh request is in progress.

We also treat the damage-report flow and help content as cache-friendly. For reports, the image associated with a draft remains stored locally until the report is successfully submitted, which avoids forcing the user to repeat photo capture when the connection fails. For the chatbot, static or slowly changing FAQ information can be cached so that answers for common questions load immediately and do not depend on repeated network calls. Invalidation rules are intentionally simple: we clear or refresh cached data after successful profile updates, after station changes or after a report is sent, and we can invalidate T&C content and acceptance flags when a new version of the terms is introduced. This keeps the cache coherent while still delivering the performance advantages of reuse.

---

## h) Implemented Views

- **Umbrella Condition Form**
  - View to report the state of an umbrella (description + optional photo).
  - Drafts (text and image reference) are stored locally so the user does not lose progress if connectivity fails.
  - When the network is available, pending reports are sent in the background.

- **Rental Detail View**
  - Shows full rental information: start station, end station, timestamps, duration and cost.
  - Uses cached data so previously loaded rentals can be inspected offline.
  - Designed to integrate with the eventual connectivity and caching strategies.

- **Account Management View**
  - Central place to edit profile information and trigger the delete-account flow.
  - Enforces the hard-online policy for sensitive operations (updates and deletion require connectivity).
  - Provides clearer feedback around account-related changes.

- **Help / FAQ / Chatbot View**
  - Conversational interface for common questions and basic guidance about the app.
  - Response generation runs off the main isolate as part of the multithreading strategy.
  - Can reuse cached FAQ content to reduce network usage and improve response time.

- **Menu View**
  - Redesigned main entry point that links to profile, rental history, chatbot/help and Terms & Conditions.
  - Simplifies navigation by grouping the most relevant actions in one place.
  - Acts as the gateway to most of the features implemented in this sprint.

- **Terms & Conditions View**
  - Dedicated screen that displays the full text of the Terms & Conditions in a scrollable format.
  - Stores the user’s acceptance in local storage (e.g., SharedPreferences) to avoid asking repeatedly.
  - Can be used to enforce that users accept the latest version before accessing certain features.

---

## i) Rationale

The main motivation behind the choices in Sprint 4 was to bring the app closer to a real, deployable product that can handle typical campus conditions: unstable connectivity, users who need basic transparency about their data and operations staff who depend on reliable reports and usage patterns. Micro-optimizations and multithreading were necessary to keep the user interface fluid as the app grew in complexity, especially because new flows such as image-heavy forms and station visuals add significant processing and rendering costs. Caching and local storage, on the other hand, help the app remain usable and predictable even when the network does not cooperate.

From a product perspective, features like the rental detail view and the damage-report form give users concrete visibility and agency over their interactions with the system, while the Terms & Conditions screen formalizes the relationship between the user and the service. The decisions taken around connectivity, storage, multithreading and caching are aligned with these product goals: they prioritize robustness, clarity and a manageable mental model for both users and developers. Overall, Sprint 4 was about consolidating the app into something that feels stable, understandable and ready to handle more demanding real-world usage.

---

## j) Video

The video for Sprint 4 walks through the features described in this wiki. It demonstrates the new views (umbrella condition form, rental detail, account management, help chatbot, menu and Terms & Conditions), shows before-and-after profiling evidence for the selected micro-optimizations and presents scenarios with and without connectivity to highlight how local storage, caching, multithreading and background synchronization behave at runtime.

Video: https://youtu.be/hMzYgOXZxEo 
