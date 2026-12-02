# Capture and comparison

## Pick a metric that reflects the symptom

| Symptom | Primary metric | Evidence to explain it |
| --- | --- | --- |
| Scroll or animation stutter | Cumulative hitch duration over the interaction, or hitch time ratio for equivalent animation activity | Overlapping update groups, long updates, or rendering activity |
| Tap, presentation, or navigation delay | Elapsed time from the action to the same usable state, or main-thread hang duration if the symptom is unresponsiveness | Signpost interval, Hangs track, main-thread samples or wait evidence |
| Excessive updates after one action | Evaluations of the same affected view or subtree per action | Cause & Effect Graph trigger and update fan-out |
| Expensive view or representable update | Duration per occurrence for the same view and event, or total duration for the same interaction | Time Profiler stacks from those occurrences |
| CPU or memory pressure during an interaction | Process CPU time or peak memory footprint over a fixed interval, as appropriate | Time Profiler, or Allocations or VM Tracker for memory |

Define the same event boundaries for both captures. For a feed, start on the same seeded list at the top, use the same scroll sequence to the same last row, and end when scrolling stops. Decide whether this is a cold or warm cache scenario. For navigation, mark a specific milestone such as the first frame displaying populated results. Use existing signposts where available. Otherwise use recognizable timeline landmarks and report the uncertainty in the selected boundaries.

## Record in Instruments

1. Select the app scheme and the device that reproduces the symptom. For mobile performance, prefer a physical device and record its model and OS version. In Xcode's scheme editor, verify the Profile action's build configuration. Prefer an optimized, Release-like configuration with matching debug symbols unless the issue is specific to another configuration. For the new SwiftUI instrument and graph, verify the installed Instruments version and target OS support.
2. With build authorization, choose **Product > Profile** in Xcode and select the **SwiftUI** template in Instruments. If a suitable build is already installed and can be targeted from Instruments, open Instruments directly, choose the device and app, and use the appropriate launch or attach mode. Preserve the same mode across runs. Capture launch symptoms from process launch.
3. Verify that SwiftUI, Time Profiler, and the relevant responsiveness track are present. For an older toolchain without the SwiftUI graph, record with the available SwiftUI or Time Profiler template and add Hangs or Hitches if supported. When the evidence points to a wait, a short System Trace recording can show thread states and scheduling. Add only the instruments needed to answer the question.
4. Click **Record**, prepare the agreed starting state, and perform just the chosen interaction. For a warmed run, finish setup before the measured interval. Make the start and end identifiable using existing signposts or note their elapsed times. Click **Stop**, wait for processing, and save the `.trace` file with **File > Save**. Capture each variant with identical instrumentation and equivalent starting conditions.
5. Return the trace with the run number, build revision, capture setup, and interval. If the trace cannot be shared, provide a timeline screenshot with the selected time range and tracks, the metric summary, and the selected event details. Include the Cause & Effect Graph with the source node selected for frequent updates, or the Time Profiler call tree expanded through app symbols for expensive work. Redact sensitive paths and data without removing diagnostic context.

Apple documents the supported capture flow and SwiftUI tracks. [Understanding and improving SwiftUI performance](https://developer.apple.com/documentation/xcode/understanding-and-improving-swiftui-performance), [Optimize SwiftUI performance with Instruments](https://developer.apple.com/videos/play/wwdc2025/306/).

## Compare like for like

- Change only the revision or switch being evaluated. Match device, OS, build configuration, dataset, account state, action sequence, instrument template and options, and metric definition. Control cache, network, device refresh settings, thermal conditions, background load, and debugger attachment when they can affect the result. Record material differences.
- Keep setup and idle time outside the selection unless they are part of the symptom. Keep cold and warm samples separate. If timings are noisy, collect several comparable trials per build and report count, median, and spread, or use the statistic already defined by the project. For a single pair, report the observed difference and note that variability is unknown.
- Show the baseline and after values in the same units. Compute an absolute delta as after minus before. Include a relative delta only when the baseline is nonzero and specify which direction is better. Show the user-facing metric and the supporting mechanism metric when they differ. Fewer body updates alone support an update-count claim. A scrolling improvement requires matched hitch evidence.

Workflow sources. [OpenAI's SwiftUI performance audit](https://github.com/openai/plugins/blob/main/plugins/build-ios-apps/skills/swiftui-performance-audit/SKILL.md), [Axiom's SwiftUI performance workflow](https://github.com/CharlesWiltgen/Axiom/blob/main/axiom-codex/skills/axiom-swiftui/skills/swiftui-performance.md).
