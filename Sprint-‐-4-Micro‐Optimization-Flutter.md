## Process
First, before changing any part of the code base, we ran the application in **profile mode** using the `flutter run --profile` command from Android Studio and captured traces with **Android Studio Profiler** while exercising the main user journeys (login, station selection, umbrella rental and return). The CPU flame charts and the “Flutter / Dart” timeline show short, concentrated spikes during navigation and API calls, but no long-running work blocking the UI thread. Frame times remain mostly under the 16 ms budget, and there are no extended periods at 0 FPS during the rental flow. The memory chart is also relatively stable: the “Dart/Flutter” and “Dart/Flutter native” lines grow slightly when maps and rental history are opened, but they return to a baseline instead of drifting upward, which suggests the absence of obvious leaks in the current implementation.

After validating this initial profiling with Android Studio, we attached **Flutter DevTools** to the same profile run to obtain a more detailed view of the CPU and memory behaviour. The DevTools performance timeline confirms that most frames are rendered within budget; the few outliers coincide with known expensive operations such as map rendering and rental API calls. The DevTools memory chart shows periodic garbage-collection events and a saw-tooth pattern in heap usage, again without the gradual increase that would indicate a leak.

We also used the **Code Size** tab in DevTools by generating a release build with `flutter build apk --release --analyze-size` and loading the resulting JSON report. The treemap shows that the 42 MB APK is dominated by native libraries under `lib/` (around 35 MB), mainly the three ABIs (`arm64-v8a`, `x86_64`, `armeabi-v7a`). The textual breakdown for `arm64-v8a` highlights the relative weight of our own package (`flutter_sombri_ya`) and of third-party dependencies such as `google_maps_flutter`, `drift`, `flutter_cache_manager`, `sqlite3_common` and the `mlkit_barcode_models` asset. The `assets/` and `res/` sections contribute several additional megabytes, mostly due to bundled PNG images and static resources.

## Frame rendering and FPS timeline
![image](https://github.com/user-attachments/assets/d91393c7-ff2b-4b80-8525-0d2a85acb648)

The performance timeline shows that, in general, most frames stay within the 16 ms budget required to sustain 60 FPS. Short spikes appear during navigation between key screens such as login, home and the rental flow. This indicates that the app does not suffer from constant jank, but from localized periods where too much work is scheduled in a single frame (layout, build and initial data loading). As a micro-optimization strategy, we plan to split large widgets into smaller, more focused sub-trees, introduce const where possible for static UI, and move some data-loading logic to be triggered before navigation so the first frame of the new screen has less work to perform.
## CPU flame chart – Flutter framework
![image](https://github.com/user-attachments/assets/80e3b370-38d7-4a60-a46b-07cddc995427)

The CPU flame chart focused on Flutter libraries reveals that most of the execution time during a frame is spent inside the framework’s rendering pipeline, particularly in WidgetsBinding.drawFrame, Element.rebuild and PaintingContext.repaintCompositedChild. This pattern confirms that our bottlenecks are primarily related to UI rebuilding and painting rather than to heavy custom algorithms. To address this, we will reduce unnecessary rebuilds by limiting the scope of BlocBuilder/BlocConsumer to specific widgets instead of wrapping entire pages, using BlocSelector where appropriate, and ensuring that scrollable content such as station lists uses builders (ListView.builder) and stable keys so that only visible items are rebuilt.
## CPU flame chart – Dart libraries and asynchronous work
![image](https://cdn.discordapp.com/attachments/1213999807161696296/1444245505121980477/image.png?ex=692c01f1&is=692ab071&hm=8267f860da5696561dfaa1760b5f3c0be029728ca48e42d8a415df0962fc2164&)

When inspecting the Dart libraries view , the flame chart is dominated by _microtaskLoop, _Future_asyncCompleteWithValue and other asynchronous primitives. This matches our architecture, which relies heavily on BLoC events, network requests and the pedometer stream. The profile suggests that a significant portion of work corresponds to frequent, small asynchronous updates rather than a few very expensive operations. As micro-optimizations, we plan to debounce or throttle high-frequency streams (for example, step count updates) before dispatching them to the BLoC, and to aggregate certain state changes into single events when possible, thereby reducing the number of rebuilds triggered by the microtask queue.
## Memory profile during a rental flow
![image](https://github.com/user-attachments/assets/074ea552-ad4b-4dba-bbc0-235ff76a8a2c)

The memory chart captured during a complete rental flow shows relatively stable RSS and Dart/Flutter memory usage. Short-term increases are followed by garbage-collection events that return usage to previous levels, and no upward trend is observed over time. This suggests that the current implementation does not exhibit obvious memory leaks and that object lifetimes are being managed correctly. Even so, we reinforce this behavior by explicitly disposing controllers in dispose(), relying on image caching for station and report photos, and avoiding long-lived collections that hold references to data no longer needed once the user leaves a screen. These practices help keep the memory profile flat as new features are added.

## DevTools treemap of the APK
<img width="1141" height="293" alt="aeef84f3-bc96-4815-a05a-8d4a346b4383" src="https://github.com/user-attachments/assets/4a4a6ce9-076b-447e-b7e3-a5563f48496f" />

This view is the most synthetic: it shows the total compressed size of the release APK (~42 MB) and how it is distributed across lib/, assets/, and classes.dex. In particular, lib/ dominates (≈35 MB), with arm64-v8a, x86_64 and armeabi-v7a accounting for most of the size. This is important because it reveals that a large portion of the APK is native code generated by the Flutter engine and Dart AOT, not our own Dart code. The main micro-optimization that follows from this is enabling ABI-splits so that end-users download only the native library that matches their architecture, instead of a universal APK that bundles three ABIs. At Gradle level this can be justified as a concrete way to reduce the download size without removing functionality.

## Micro-optimization opportunities
Based on these measurements, we identified several micro-optimization opportunities. At runtime, the main risk is not a current performance bug but unnecessary work during rebuilds of complex screens (for example, the rental detail and map views). This can be mitigated by further isolating widgets that depend on changing BLoC state, using `const` constructors where possible, and ensuring that expensive operations such as JSON parsing, image decoding or local-database queries are either cached or moved off the UI thread. Regarding binary size, the data from DevTools suggests three concrete actions: enabling ABI splits or app bundles so users download only the native libraries required for their device; auditing heavy plugins (maps, ML Kit, local SQL) to confirm that all of them are strictly necessary and configured with minimal models; and reducing the footprint of static assets by compressing images, converting suitable PNGs to WebP or vectors, and removing unused resources.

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
