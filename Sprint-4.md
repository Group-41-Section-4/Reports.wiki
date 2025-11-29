# Sprint 4 — New Features, Optimizations, Local Storage, Multithreading, Caching and T&C (Sombri-Ya)

> **Goal:** Implement new features, micro-optimization strategies, performance profiling, Business Questions (BQs), and full strategies for caching, local storage, multithreading, and eventual connectivity. Add new views required for this sprint, including the Terms & Conditions module.

---

## Table of Contents

* [[a) Feature List](https://chatgpt.com/c/692aaa24-6558-8330-96dc-b14c50566080#a-feature-list)](#a-feature-list)
* [[b) Business Questions (BQs)](https://chatgpt.com/c/692aaa24-6558-8330-96dc-b14c50566080#b-business-questions-bqs)](#b-business-questions-bqs)
* [[c) Micro-Optimization Strategies](https://chatgpt.com/c/692aaa24-6558-8330-96dc-b14c50566080#c-micro-optimization-strategies)](#c-micro-optimization-strategies)
* [[d) Eventual Connectivity Strategy](https://chatgpt.com/c/692aaa24-6558-8330-96dc-b14c50566080#d-eventual-connectivity-strategy)](#d-eventual-connectivity-strategy)
* [[e) Local Storage Strategy](https://chatgpt.com/c/692aaa24-6558-8330-96dc-b14c50566080#e-local-storage-strategy)](#e-local-storage-strategy)
* [[f) Multithreading Strategy](https://chatgpt.com/c/692aaa24-6558-8330-96dc-b14c50566080#f-multithreading-strategy)](#f-multithreading-strategy)
* [[g) Caching Strategy](https://chatgpt.com/c/692aaa24-6558-8330-96dc-b14c50566080#g-caching-strategy)](#g-caching-strategy)
* [[h) Implemented Views](https://chatgpt.com/c/692aaa24-6558-8330-96dc-b14c50566080#h-implemented-views)](#h-implemented-views)
* [[Rationale](https://chatgpt.com/c/692aaa24-6558-8330-96dc-b14c50566080#rationale)](#rationale)
* [[Video](https://chatgpt.com/c/692aaa24-6558-8330-96dc-b14c50566080#video)](#video)

---

## a) Feature List

### New Features Implemented in Sprint 4

* **Profile Extensions**

  * Steps counter integrated with backend.
  * Email displayed and updated reliably.
  * Profile photo (preparation and partial integration).

* **Delete Account**

  * Endpoint integration for account removal.
  * Confirmation flow.

* **Station Image Caching**

  * Retrieval of station images from backend.
  * Local file caching for fast subsequent loads.

* **Rental Detail (History Detail)**

  * Display of start station, end station, time, cost, and rental metadata.
  * Support for offline-safe viewing.

* **Report Form with Local Storage**

  * Form for reporting damaged umbrellas.
  * Local persistence of draft (text + image) until submission.
  * Re-sync mechanism when back online.

* **Chat Bot (Help / FAQ)**

  * Lightweight assistant for FAQs.
  * Uses multithreading to compute responses and avoid UI blocking.

* **Menu Redesign**

  * Centralized access to profile, history, chatbot, and new T&C screen.

* **Terms & Conditions**

  * Read-only T&C screen.
  * Acceptance persisted locally with SharedPreferences.

---

## b) Business Questions (BQs)

1. **BQ1** – How does the average number of daily steps relate to weekly umbrella usage patterns.
2. **BQ2** – Which stations produce the highest volume of problematic rentals or help-desk requests.
3. **BQ3** – At what times is the application used the most.
4. **BQ4** – What stations are most frequently accessed throughout a normal campus day.
5. **BQ5** – How do umbrella rental spikes correlate with class start/end times.

*Processing and data ingestion occur through the analytics pipeline, enabling dashboards for answering these questions.*

---

## c) Micro-Optimization Strategies

### Profiling Before Optimization

* Initial rendering delays observed in:

  * Image-heavy views (station images).
  * Rental history detail (nested rebuilds).
  * Report form (image compression on main isolate).

* CPU spikes caused by:

  * Parsing backend responses.
  * Processing chatbot messages.

### Micro-Optimizations Implemented

* Reduced widget rebuilds with selective `BlocBuilder` usage.
* Deferred and memoized expensive operations.
* Offloaded image compression to a separate isolate.
* Lazy-loaded images in station cards.
* Replaced synchronous file reads with async operations.
* Debounced multiple calls to station endpoints.

### Profiling After Optimization

* Station image loads became significantly faster due to caching and lazy-loading.
* Lower frame time across navigation transitions.
* Chatbot interactions became smoother after isolating message processing.
* Report form became responsive even with large images.

---

## d) Eventual Connectivity Strategy

### General Policy

The app follows an eventual connectivity approach that keeps the application usable offline while synchronizing data when the network returns.

### Offline Behavior

* **Home**: cached station images and station list available.
* **Rental Detail**: cached rental data displayed; missing fields replaced with placeholders.
* **Profile**: steps and rentals displayed from prior fetch; updates postponed.
* **Report Form**: user can create a report offline; pending reports are queued and dispatched automatically when online.

### Hard-Online Features

* Delete account.
* Submit rental-format reports to backend.
* Update account fields.

### Connectivity Handling

* Connectivity Cubit monitors network state.
* Guards prevent hard-online interactions when network is unavailable.
* Background service synchronizes pending reports with exponential backoff.

---

## e) Local Storage Strategy

### Technologies

* **SharedPreferences** for flags and small primitives.
* **Local file storage** for cached images.
* **Small structured storage** (e.g., JSON) for draft forms.

### Stored Data

* Terms & Conditions acceptance flag.
* Pending offline reports containing:

  * Description text.
  * Image path.
  * RentalId.
* Cached station images with file TTL.
* Profile metadata for offline starts.

### Additional Notes

* Keys use a consistent namespacing scheme (`prefs:tac:accepted`, `cache:station:<id>`).
* Expired cached items are purged during warm-up.

---

## f) Multithreading Strategy

### Goals

* Prevent blocking the main isolate.
* Improve responsiveness during image operations, chatbot processing, and synchronization tasks.

### Implemented Multithreaded Operations

* **Chatbot**: text analysis and selection logic moved to a dedicated isolate.
* **Image compression** (report form): heavy work offloaded to an isolate.
* **Background sync**: report re-submission handled asynchronously with minimal UI impact.

### Mechanisms

* Use of `compute()` and custom isolates for CPU-intensive work.
* Asynchronous streams for synchronization workflows.
* All interactions return results to the UI isolate through message passing.

---

## g) Caching Strategy

### Goals

* Improve load time for repeated actions.
* Reduce bandwidth use.
* Allow partial offline availability.

### Cached Resources

* Station images (local file cache).
* Rental details (short-lived JSON cache).
* Profile summary (steps, rentals).
* Help/FAQ content for the chatbot.

### Policy by Category

* **Images**: written to disk and reused until invalidated; fetched only when ETag changes.
* **Rental details**: cached in memory until refreshed explicitly.
* **Profile data**: refreshed on app open or profile visit.
* **Report form**: image remains in local storage until the report is submitted.

### Invalidation

* After a successful report submission.
* After a profile update.
* After station metadata changes.
* After a new T&C version (if applicable).

---

## h) Implemented Views

### Umbrella Condition Form

* Text description, optional image, and submission.
* Local storage for drafts.
* Background sync on connectivity restoration.

### Rental Detail View

* Displays rental metadata, start and end stations, time, and duration.
* Supports offline reading.

### Account Management View

* Update editable fields.
* Delete account workflow.
* Tied to hard-online connectivity checks.

### Help / FAQ / Chatbot

* Basic flow for common questions.
* Multithreading used for response processing.

### Menu

* Updated navigation.
* Direct access to profile, history, chatbot, and Terms & Conditions.

### Terms & Conditions

* Read-only scrollable text.
* Acceptance stored in local storage and used to unlock features when needed.

---

## Rationale

The features and strategies were selected to support reliable offline usage, smooth UI performance, and robust background handling of user actions.
Micro-optimizations were necessary due to the increased complexity introduced by new screens and features, especially those involving images and JSON-heavy operations.
Caching and local storage are used to ensure continuity in offline sessions, while multithreading prevents expensive operations from harming UI performance.
Terms & Conditions were added to strengthen compliance and improve clarity for users.

---

## Video

The video demonstrates all Sprint 4 features, profiling results, offline scenarios, caching behavior, multithreading operations, and the Terms & Conditions module.

---