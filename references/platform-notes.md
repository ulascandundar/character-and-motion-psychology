# Platform implementation notes (character and motion)

## Contents

- **1. Reduced motion**
  - What "reduce" should mean
- **2. Character animation runtimes: what to pick**
  - Spring physics APIs (life comes from springs plus velocity hand-off)
- **3. Performance and battery**
- **4. Haptics**
- **5. Sound**
- **6. Gesture-driven characters**
- **7. Randomized idle behaviors and small state machines**
- **8. Testing and verification**
- **Things that commonly go wrong**


Scope: short, accurate platform notes and pitfalls for giving UI characters (mascots, assistant robots, animated icons, voice orbs) and emotional moments (success, error, loading) a sense of life. Not tutorials. Checked December 2026 against official docs where the pages could be read. Apple's documentation pages are rendered with JavaScript and could not be read as text. The Apple API names below are long-stable, but check them in Xcode before you cite them.

Legend: **API**: exact name · **Use**: one-line usage · **Pitfall**: what bites · **Doc**: official link.

---

## 1. Reduced motion

### What "reduce" should mean
- Reduce means less **vestibular-triggering** motion: large translation, scaling, zoom, parallax, spinning, bouncing and auto-playing loops. It does not mean "no feedback."
- **Keep state feedback**: a success check can still appear, an error can still turn red, and focus can still move. Swap travel or scale for a short cross-fade (about 150–250 ms), a color or opacity change, or a static end pose.
- Characters: stop idle loops, wandering, follow-the-finger drift and squash/stretch. Keep a **static expressive pose** for each state (listening, thinking, done, error) so the meaning survives.
- Spinners: you can keep them (they are essential progress information), but prefer a small, in-place one, or a progress bar or pulsing opacity.
- WCAG anchors: **2.2.2 Pause, Stop, Hide** (A): auto-starting motion that lasts more than 5 s and runs alongside other content needs a way to pause it. This covers idle loops. **2.3.3 Animation from Interactions** (AAA): motion triggered by interaction can be turned off unless it is essential. https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html
- Respect it **live**. Users toggle it mid-session, so subscribe to changes wherever the platform allows.

| Platform | API | Use | Pitfall | Doc |
|---|---|---|---|---|
| Web CSS | `@media (prefers-reduced-motion: reduce)` | Override keyframes/transitions; the values are `reduce` and `no-preference` | Writing "motion-first, then disable" leaks. Prefer `no-preference` as the opt-in for big motion. Android 9+ maps it from "Remove animations"; Windows 11 from "Animation effects" | https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion |
| Web JS | `matchMedia('(prefers-reduced-motion: reduce)')` + `.addEventListener('change', …)` | Gate JS, canvas, WebGL, Lottie and Rive loops | CSS media queries do **not** stop rAF/canvas/WebGL; gate those yourself | same |
| Web (Motion lib) | `<MotionConfig reducedMotion="user">`, `useReducedMotion()` | `"user"` turns off transform and layout animations but keeps opacity and color | The default is `"never"`, so you must opt in | https://motion.dev/docs/react-accessibility |
| iOS UIKit | `UIAccessibility.isReduceMotionEnabled`, `UIAccessibility.reduceMotionStatusDidChangeNotification`, `UIAccessibility.prefersCrossFadeTransitions` | Read at the start of each animation; observe the notification | System transitions adapt on their own; custom `UIView.animate` and `CADisplayLink` code does not | https://developer.apple.com/documentation/uikit/uiaccessibility/isreducemotionenabled |
| iOS SwiftUI | `@Environment(\.accessibilityReduceMotion)` | `withAnimation(reduce ? .easeInOut(duration: 0.2) : .bouncy)`; swap `.transition(.scale)` for `.opacity` | A `nil` animation removes the feedback entirely; prefer a short fade | https://developer.apple.com/documentation/swiftui/environmentvalues/accessibilityreducemotion |
| Android Views | `ValueAnimator.areAnimatorsEnabled()` (API 26), `ValueAnimator.getDurationScale()` and `registerDurationScaleChangeListener()` (API 33), `Settings.Global.ANIMATOR_DURATION_SCALE` | A scale of 0 means animators jump to the end. "Remove animations" (Accessibility) sets it to 0 | Hand-rolled `Choreographer` and GL loops ignore the scale; check it yourself. Low values such as 0.5 are a developer setting, not a reduce-motion request | https://developer.android.com/reference/android/animation/ValueAnimator · https://developer.android.com/reference/android/provider/Settings.Global#ANIMATOR_DURATION_SCALE |
| Android Compose | `MotionDurationScale` (coroutine context element, `scaleFactor`) | Compose animations follow the system scale: at 0 they finish on the next frame | `withFrameNanos` infinite loops still spin; gate idle loops by reading the scale | https://developer.android.com/reference/kotlin/androidx/compose/ui/MotionDurationScale |
| React Native | `AccessibilityInfo.isReduceMotionEnabled()` (Promise), `addEventListener('reduceMotionChanged', cb)`, `prefersCrossFadeTransitions()` (iOS) | Subscribe in a context provider; on Android it reflects animation scale "off" | Async: the first render may animate before the Promise resolves. Remove the subscription on unmount | https://reactnative.dev/docs/accessibilityinfo |
| Reanimated | `useReducedMotion()`; `ReduceMotion.System \| Always \| Never` passed as `{ reduceMotion }` to `withTiming`/`withSpring`, as the 3rd argument of `withDelay`, `.reduceMotion()` on layout presets; `<ReducedMotionConfig mode>` | The default is `System`: timing/spring jump to the target; infinite or even reversed `withRepeat` **does not start**; exiting animations are skipped | `useReducedMotion` is a **startup snapshot** and does not re-render on change. `ReducedMotionConfig` is **global**. A jump-to-end can hide a state change; add your own fade | https://docs.swmansion.com/react-native-reanimated/docs/guides/accessibility/ · https://docs.swmansion.com/react-native-reanimated/docs/device/useReducedMotion/ |
| Flutter | `MediaQuery.disableAnimationsOf(context)` | Shorten or skip custom explicit animations | Per the API docs this maps to Android "Remove animations". **iOS Reduce Motion is exposed separately** as `AccessibilityFeatures.reduceMotion` (`dart:ui`, via `PlatformDispatcher.instance.accessibilityFeatures`) and does not set `disableAnimations`. Check both | https://api.flutter.dev/flutter/widgets/MediaQuery/disableAnimationsOf.html · https://api.flutter.dev/flutter/dart-ui/AccessibilityFeatures/reduceMotion.html |

---

## 2. Character animation runtimes: what to pick

| Runtime | Strength | Limits / pitfalls | Pick when | Doc |
|---|---|---|---|---|
| **Rive** | Designer-built **state machines** run inside the file. Editor **Listeners** (pointer down/up/click/drag/enter/exit, view-model change) react without app code. The app drives state through **Data Binding / View Models** (number, boolean, trigger, string, color, enum, list). Blends, layered states, bones, constraints, small binary | The **Inputs API is deprecated** in favor of Data Binding, and listener "Input Change" in favor of "View Model Change". Rive Events (legacy) are also deprecated in favor of data binding. The runtime costs some bundle and memory. Text and fonts need embedding | Reactive characters that must blend between many states, look at the pointer, or react mid-animation. This is the best fit for "alive" mascots | https://rive.app/docs/runtimes/data-binding · https://rive.app/docs/editor/state-machine/listeners · https://rive.app/docs/runtimes/inputs |
| **Lottie** (lottie-web, lottie-ios, lottie-android, lottie-react-native) | Huge After Effects workflow; great for **pre-baked one-shots** (success burst, empty state) | Interactivity is limited to play, segment, speed and progress scrubbing. Blending between states is manual. **Masks and mattes are the biggest cost on Android**; `RenderMode.AUTOMATIC/HARDWARE/SOFTWARE`; merge paths are opt-in; outline costly layers with `setOutlineMasksAndMattes(true)`. Big JSON parses slowly | Linear moments with a clear start and end | https://airbnb.gitbook.io/lottie/android/performance |
| **dotLottie** (`.lottie`, ThorVG renderer) | Adds **state machines** to Lottie: `stateMachineLoad(id)` then `stateMachineStart()` (web, iOS, Android, Flutter) | A newer ecosystem; signatures vary by player version; less expressive than Rive blending | The team is already on Lottie and needs simple interactivity | https://docs.lottiefiles.com/en/runtimes/distributions/js/v0.x/state-machines |
| **Sprite / pixel art** | Cheapest to render; deterministic; honest "handmade" feel | Memory scales with frame count × size × DPR. Needs nearest-neighbor scaling (`image-rendering: pixelated` on web; `FilterMode.Nearest` or equivalent in Skia) | Retro or pixel personalities, tiny icons, very low-end targets | https://developer.mozilla.org/en-US/docs/Web/CSS/image-rendering |
| **SVG + CSS / WAAPI** | No runtime; `element.animate()` can be cancelled and retargeted | Animating SVG geometry and filters repaints on the main thread; only transform and opacity stay cheap | Simple icons, eyes, blinks, pulses on web | https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API |
| **React Native Skia** | 2D canvas on the GPU; takes **Reanimated shared/derived values directly as props** (no `useAnimatedProps`); `useClock` for time-driven shaders | `interpolateColor` from Reanimated does not work; use Skia's `interpolateColors`. Every Canvas is a GPU surface, so many surfaces get expensive (Android) | Custom procedural characters, eyes, shader glows, voice orbs in RN | https://wcandillon.github.io/react-native-skia/docs/animations/hooks/ |
| **three.js / react-three-fiber / expo-gl** | Real 3D, lighting, materials | Heavy: shader compile hitch on first show, GPU memory, battery. `expo-gl` on Android has no MSAA, so aliasing shows. Always dispose geometries, materials and textures | A 3D identity is the product's look; otherwise avoid it for a small button | https://r3f.docs.pmnd.rs/advanced/scaling-performance |
| **SwiftUI / Compose native** | Springs that carry velocity, interruption, accessibility built in; no extra runtime | Complex character rigs are painful by hand | Animated icons, button and state reactions, layout-coupled motion | see §2 springs |
| **Flutter** | `AnimationController`, implicit animations, `SpringSimulation` via `animateWith`; Rive and Lottie packages exist | Reduced-motion split between iOS and Android (see §1) | Flutter apps | https://docs.flutter.dev/ui/animations |

### Spring physics APIs (life comes from springs plus velocity hand-off)
| Platform | API | Note |
|---|---|---|
| SwiftUI | `.spring(duration:bounce:)`, presets `.smooth`, `.snappy`, `.bouncy` (iOS 17+); older `.spring(response:dampingFraction:)` | `bounce` 0 means no overshoot. Springs retarget while keeping velocity when interrupted |
| UIKit | `UIViewPropertyAnimator` + `UISpringTimingParameters(dampingRatio:initialVelocity:)` | Pass the gesture velocity, normalized to the remaining distance |
| Compose | `spring(dampingRatio, stiffness)`, `Spring.DampingRatioMediumBouncy`, `Spring.StiffnessLow`; `Animatable.animateTo(target, spec, initialVelocity)`; `animateDecay` | `Animatable` is interruptible; feed it the `VelocityTracker` result |
| Reanimated 4 | `withSpring(to, { stiffness, damping, mass } \| { duration, dampingRatio }, cb)`, `withDecay({ velocity })` | v4: `duration` is **perceptual** (actual ≈ 1.5×); `energyThreshold` replaces the rest thresholds; old defaults are in `Reanimated3DefaultSpringConfig`. https://docs.swmansion.com/react-native-reanimated/docs/guides/migration-from-3.x/ |
| Web | Motion `type: "spring"` (`stiffness`/`damping` or `visualDuration`/`bounce`); CSS `linear()` easing for pre-computed springs | CSS `linear()` springs cannot be interrupted while keeping velocity; use JS springs for gesture follow |
| Flutter | `SpringDescription`, `SpringSimulation`, `controller.animateWith(sim)` | https://api.flutter.dev/flutter/physics/SpringSimulation-class.html |

---

## 3. Performance and battery

- **An always-on loop is the #1 cost.** A character that idles at 60–120 fps keeps the GPU, the display pipeline and often the JS thread awake. Idle should be **event-driven**: render only while something moves, then stop. A 3 s blink timer plus a 150 ms blink is roughly 95% idle; a `useFrame` that re-renders every frame is 0% idle.
- **Render on demand** (r3f): `<Canvas frameloop="demand">`, then call `invalidate()` from `useThree()` when something changes. Several calls in one frame cause one render. Direct mutations (for example by controls) are invisible to React, so invalidate manually. Adapt quality with `performance={{ min: 0.5 }}` + `regress()`, and use `PerformanceMonitor` (`onIncline` / `onDecline`) to lower `dpr`. https://r3f.docs.pmnd.rs/advanced/scaling-performance
- **Stop when not visible**:
  - Web: `IntersectionObserver` for offscreen; the Page Visibility API (`document.visibilityState`, the `visibilitychange` event) for hidden tabs. Browsers already pause rAF in background tabs and hidden iframes, but timers (`setInterval`) keep firing. https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API
  - React Native: `AppState.addEventListener('change', s => …)` (`active` / `background` / `inactive`). Also pause on screen blur (`useIsFocused` / `useFocusEffect` in React Navigation): a screen under a stack keeps animating otherwise. https://reactnative.dev/docs/appstate
  - iOS: pause `CADisplayLink` (`isPaused = true`) on `sceneDidEnterBackground`; SwiftUI `TimelineView(.animation(paused:))`.
  - Android: `Lifecycle` (`repeatOnLifecycle(STARTED)`); in Compose, loops in `LaunchedEffect` stop when the composable leaves, but not when it is merely covered.
- **Frame-rate independence**: rAF and display links run at the panel's rate (60, 90, 120 or 144 Hz). Always animate from **timestamp deltas**, never per-frame increments. https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame
- **ProMotion (iOS)**: Core Animation adapts by itself. Custom `CADisplayLink` should set `preferredFrameRateRange`. Custom animations above 60 Hz on iPhone need the `CADisableMinimumFrameDurationOnPhone` Info.plist key. **Low Power Mode caps the display at 60 Hz.** Idle motion rarely needs 120 Hz; request lower rates for slow breathing. https://developer.apple.com/documentation/quartzcore/optimizing-promotion-refresh-rates-for-iphone-13-pro-and-ipad-pro
- **Web compositor-only**: animate `transform` and `opacity`; avoid animating `top/left/width/height`, `box-shadow`, `filter: blur()` and SVG path `d` on large areas. Set `will-change: transform` only while animating; leaving it on costs memory. https://web.dev/articles/animations-guide
- **UI thread vs JS thread (RN)**: Reanimated worklets run on the UI thread, so the animation survives a busy JS thread. Reanimated 4 + `react-native-worklets`: `runOnJS` → `scheduleOnRN`, `runOnUI` → `scheduleOnUI`; New Architecture only. Do **not** call `setState` every frame from a worklet. Write a shared value **in one assignment** (spreading object writes part by part can race).
- **Low-end Android tiers**: gate heavy versions (3D, shaders, particles) by `ActivityManager.isLowRamDevice()`, total RAM, or Jetpack Core Performance media performance class; also check `PowerManager.isPowerSaveMode()` and iOS `ProcessInfo.processInfo.isLowPowerModeEnabled` / `thermalState`. Ship a 2D or static fallback with **the same personality states**. https://developer.android.com/topic/performance/performance-class
- **First-show hitch**: shader compilation and asset decoding happen on first display. Prewarm offscreen, or show a static poster frame and swap it in once ready.
- **Memory**: dispose three.js resources; release Rive and Lottie instances on unmount; avoid keeping many Skia or GL surfaces mounted in lists.

---

## 4. Haptics

Principles (Android haptics guidance, matches Apple HIG): prefer **clear, crisp** haptics over buzzy ones. Given a choice between buzzy and none for touch feedback, choose **none**. Scale strength to importance and frequency. Be consistent: same action, same haptic. **Co-design with visuals and sound**: a haptic out of sync feels broken. Avoid legacy `Vibrator.vibrate(long)` and `createOneShot` for UI feedback. https://developer.android.com/develop/ui/views/haptics/haptics-principles

| Platform | API | Use | Pitfall | Doc |
|---|---|---|---|---|
| iOS UIKit | `UIImpactFeedbackGenerator(style:)` (`.light/.medium/.heavy/.soft/.rigid`, `impactOccurred(intensity:)`), `UISelectionFeedbackGenerator`, `UINotificationFeedbackGenerator` (`.success/.warning/.error`); iOS 17.5+ view-attached init `(view:)` and location-based `impactOccurred(at:)` | Call `prepare()` just before the expected moment (for example on touch-down) to cut latency | Prepared state is short-lived. No haptics on iPad (most models) or Simulator, or when the user has System Haptics off | https://developer.apple.com/documentation/uikit/uifeedbackgenerator |
| iOS SwiftUI | `.sensoryFeedback(_:trigger:)` (iOS 17+): `.success`, `.warning`, `.error`, `.selection`, `.increase`, `.decrease`, `.start`, `.stop`, `.alignment`, `.levelChange`, `.impact(weight:intensity:)`, `.impact(flexibility:intensity:)` | Declarative; fires when `trigger` changes | Fires on **every** change of the trigger value; derive a dedicated counter | https://developer.apple.com/documentation/swiftui/view/sensoryfeedback(_:trigger:) |
| iOS Core Haptics | `CHHapticEngine` (`capabilitiesForHardware().supportsHaptics`), `CHHapticPattern`, `CHHapticEvent` (transient / continuous; intensity, sharpness), AHAP files | Custom textures: a heartbeat for a "listening" orb, a purr | Handle `resetHandler` and `stoppedHandler` (backgrounding, audio interruption). Put audio events in the same pattern for tight sync | https://developer.apple.com/documentation/corehaptics |
| Android Views | `View.performHapticFeedback(HapticFeedbackConstants.X)`: `CONFIRM`, `REJECT`, `CLOCK_TICK`, `CONTEXT_CLICK`, `LONG_PRESS`, `VIRTUAL_KEY`, `GESTURE_START/END`, `SEGMENT_TICK`, `SEGMENT_FREQUENT_TICK`, `TOGGLE_ON/OFF`, `DRAG_START`, `GESTURE_THRESHOLD_ACTIVATE` (newer ones API 30/34) | **First choice**: needs no `VIBRATE` permission; the platform provides fallbacks and honors user settings | Check the API level for newer constants | https://developer.android.com/reference/android/view/HapticFeedbackConstants |
| Android custom | `VibrationEffect.startComposition().addPrimitive(PRIMITIVE_CLICK \| TICK \| LOW_TICK \| THUD \| SPIN \| QUICK_RISE \| SLOW_RISE \| QUICK_FALL, scale, delay)`; `Vibrator.areAllPrimitivesSupported()` / `arePrimitivesSupported()` | Rich effects (a wobble, a "thud" landing) | Many devices lack primitives, so **always define a fallback** (or none). Good key-click length is 10–20 ms; the actuator rings on for 20–50 ms | https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects |
| Compose | `LocalHapticFeedback.current.performHapticFeedback(HapticFeedbackType.X)`: `Confirm`, `Reject`, `ToggleOn/Off`, `SegmentTick`, `SegmentFrequentTick`, `GestureThresholdActivate`, `ContextClick`, `VirtualKey`, `GestureEnd` (1.8+), `KeyboardTap` (1.9+), `LongPress`, `TextHandleMove` | Semantic types map to platform constants | Before Compose 1.8 only `LongPress` and `TextHandleMove` exist | https://developer.android.com/reference/kotlin/androidx/compose/ui/hapticfeedback/HapticFeedbackType |
| Expo | `expo-haptics`: `impactAsync(ImpactFeedbackStyle.Light\|Medium\|Heavy\|Rigid\|Soft)`, `notificationAsync(NotificationFeedbackType.Success\|Warning\|Error)`, `selectionAsync()`, `performAndroidHapticsAsync(AndroidHaptics.Confirm\|Reject\|Segment_Tick…)` | On Android prefer `performAndroidHapticsAsync` | On Android, `impactAsync` and `notificationAsync` use the `Vibrator` service (buzzier). iOS is silent in Low Power Mode, with Taptic disabled, while the camera is active, or during dictation | https://docs.expo.dev/versions/latest/sdk/haptics/ |
| Flutter | `HapticFeedback.lightImpact()`, `.mediumImpact()`, `.heavyImpact()`, `.selectionClick()`, `.vibrate()` | Quick semantic taps | There is no rich API; use plugins for patterns | https://api.flutter.dev/flutter/services/HapticFeedback-class.html |
| Web | `navigator.vibrate(ms \| pattern)` | Android Chrome only, in practice | **Not supported on iOS Safari** (MDN marks limited availability). Needs a user gesture and is ignored in background tabs. Never rely on it for meaning | https://developer.mozilla.org/en-US/docs/Web/API/Vibration_API |

Sync tip: fire the haptic **on the visual contact frame** (the landing, the snap, the checkmark completion), not at animation start. With springs, trigger it from the threshold crossing, not from a timer.

---

## 5. Sound

- UI sounds should be **short (< ~300 ms), quiet, optional** (an in-app toggle) and **never carry meaning alone** (pair them with visuals and text). Preload; decoding on tap causes latency.

| Platform | API | Note | Doc |
|---|---|---|---|
| iOS | `AVAudioSession` category `.ambient` | Respects the **Ring/Silent switch** and **mixes** with the user's music: right for UI sounds. The default `.soloAmbient` also obeys the switch but **interrupts** other audio. `.playback` **ignores** the silent switch, so never use it for UI chirps | https://developer.apple.com/documentation/avfaudio/avaudiosession/category-swift.struct/ambient |
| iOS | `AudioServicesPlaySystemSound` / short `AVAudioPlayer` | System sounds are cheap but have no volume control | — |
| Android | `SoundPool` + `AudioAttributes.USAGE_ASSISTANCE_SONIFICATION` (UI sounds) | Short UI sounds don't need long-term focus. For a voice reply use `AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK` so music ducks. Android 12+ enforces focus and fades; Android 15+ can only request focus as the top app or from a foreground service | https://developer.android.com/media/optimize/audio-focus |
| Web | `AudioContext` | Created before a user gesture, it starts `suspended`; call `resume()` inside a click or tap. Media with sound can't autoplay. Check `ctx.state === 'running'` | https://developer.chrome.com/blog/autoplay |
| Expo | `expo-audio`: `useAudioPlayer(src)` (auto-released), `createAudioPlayer` (manual release), `setAudioModeAsync({ playsInSilentMode, interruptionMode: 'mixWithOthers' \| 'duckOthers' \| 'doNotMix' \| 'doNotMixPersistent', shouldPlayInBackground })`, `preload` | `playsInSilentMode` **defaults to `true`**; set it to `false` for UI sounds so the ringer switch is honored. Use `'mixWithOthers'` (the default) so you don't stop the user's music. Calling `setAudioModeAsync` from several places makes the last call win, so centralize it | https://docs.expo.dev/versions/latest/sdk/audio/ |

---

## 6. Gesture-driven characters

Feel rules: follow the finger with a **small lag** (a spring toward the finger position, not a 1:1 copy, so the character has mass). Derive **tilt or lean from velocity**. On release, use **velocity hand-off** to a spring or decay. React to fling speed: a gentle release lands softly, a hard fling causes a dizzy or brace reaction. Clamp to the screen and avoid system-gesture edges.

| Platform | API | Pitfall | Doc |
|---|---|---|---|
| Web | Pointer Events (`pointerdown/move/up/cancel`), `element.setPointerCapture(id)`, `getCoalescedEvents()` for smooth paths, `getPredictedEvents()` | Set `touch-action: none` (or `pan-y`) on the draggable, or the page scroll steals the gesture. Handle `pointercancel` | https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events |
| iOS SwiftUI | `DragGesture(minimumDistance:)` `.onChanged` / `.onEnded`; `value.velocity` (iOS 17+), `predictedEndTranslation` | Inside a `ScrollView`, use `.simultaneousGesture` or a minimum distance carefully; `.highPriorityGesture` blocks scrolling | https://developer.apple.com/documentation/swiftui/draggesture |
| iOS UIKit | `UIPanGestureRecognizer` `velocity(in:)`; `gestureRecognizer(_:shouldRecognizeSimultaneouslyWith:)` | Use `require(toFail:)` for priority | https://developer.apple.com/documentation/uikit/uipangesturerecognizer |
| Compose | `Modifier.pointerInput(key) { detectDragGestures(onDragStart, onDragEnd, onDragCancel, onDrag) }`, `VelocityTracker`, `Modifier.draggable` / `anchoredDraggable` | `pointerInput(Unit)` captures stale lambdas, so key on the state you need. Nested scroll conflict: consume deltas deliberately | https://developer.android.com/develop/ui/compose/touch-input/pointer-input/drag-swipe-fling |
| React Native | **Gesture Handler 3** (needs RN 0.82+): `usePanGesture({ onBegin, onActivate, onUpdate, onDeactivate, onFinalize, activeOffsetX, failOffsetY, hitSlop })`, `velocityX/velocityY` (pt/s). v2's `Gesture.Pan().onStart/onEnd` is **deprecated** in v3 | Callbacks are worklets on the UI thread; drive shared values, not React state. GH `hitSlop` positive values work **only on Android**; use the View `hitSlop` for both platforms. For scroll conflict use `activeOffsetX` + `failOffsetY` (horizontal drag in a vertical list) | https://docs.swmansion.com/react-native-gesture-handler/docs/gestures/use-pan-gesture · https://docs.swmansion.com/react-native-gesture-handler/docs/guides/upgrading-to-3/ |
| Flutter | `GestureDetector(onPanUpdate, onPanEnd: (d) => d.velocity.pixelsPerSecond)`; `Draggable` | Gesture arena: a vertical `ListView` beats `onPanUpdate`; use `onHorizontalDrag*` or a custom recognizer | https://api.flutter.dev/flutter/widgets/GestureDetector-class.html |

- Touch target: at least 44×44 pt (iOS) / 48×48 dp (Android) even if the character looks smaller; extend it with hit-slop.
- Always handle **cancel** (an incoming call, a system gesture) the same as release: return to rest, no orphaned "held" pose.

---

## 7. Randomized idle behaviors and small state machines

Pattern: **explicit states + a pure scheduler + injected randomness and clock.**
- States: `idle → (blink | glance | stretch | look-at-content) → idle`, plus `reacting` (user input) and `asleep` (after N seconds untouched). Interaction **always wins**: cancel pending timers and running idle animations (`clearTimeout`, an `AbortController`, Reanimated `cancelAnimation(sv)`, Compose job cancel), then enter `reacting`.
- **Weighted random with cooldowns**: each behavior has a weight and a cooldown; pick among eligible behaviors with weight × (time since last ÷ cooldown), capped. Never repeat the same behavior twice in a row. Keep rare behaviors rare (≤ 5%) so they stay surprising.
- **Jittered timers**: the next idle comes after base ± 30–50% (for example a blink every 2–6 s, a small glance every 6–15 s, a big gesture every 30–90 s). Blinks occasionally come as a double blink. Regular intervals read as mechanical.
- **Decay**: reduce idle frequency the longer the user ignores the character, then sleep. This saves battery and avoids nagging (see 2.2.2).
- **Testability**: write `nextAction(state, now, rng) → { action, at }` as a pure function. Inject a seeded RNG (for example mulberry32) and a fake clock; unit-test distributions, cooldowns and "no repeat." Render layers only consume `{ action }`.
- **Where the machine lives**: put it in the Rive state machine if the character is Rive, with app logic setting data-binding properties. Use XState / Stately for complex app-side logic (https://stately.ai/docs). Otherwise a small reducer is enough. Keep **one** owner; don't split timing between JS timers and the animation runtime.
- Reduced motion: the scheduler emits no idle actions, and state changes map to static poses.

---

## 8. Testing and verification

| Need | Web | iOS | Android | React Native | Flutter |
|---|---|---|---|---|---|
| **Slow motion** | DevTools **Animations** panel (25% / 10% playback) | Simulator **Debug ▸ Slow Animations** | Developer options **Animator duration scale** 5×/10× | Follows the OS scale (Android); Reanimated has no global slow-mo, so temporarily scale durations | `timeDilation = 5.0` (`package:flutter/scheduler.dart`) |
| **Reduced-motion check** | DevTools **Rendering ▸ Emulate CSS prefers-reduced-motion** | Settings ▸ Accessibility ▸ Motion ▸ Reduce Motion | Accessibility ▸ **Remove animations** | Toggle the OS setting **with the app running** (live update) | Test both the Android flag and the iOS flag |
| **Frame timing** | Performance panel; Rendering ▸ Frame rendering stats, Paint flashing | Instruments **Animation Hitches**; Xcode Organizer / MetricKit hitch rate | **Profile HWUI rendering** bars, **Perfetto**, Android Studio profiler jank tracks, `JankStats`, Macrobenchmark `FrameTimingMetric` | Dev Menu **Perf Monitor** (JS vs UI fps), React Native DevTools, Flashlight (Android) | DevTools Performance; run with `--profile`, never in debug |
| **Frames to PNG / video** | Playwright screenshots at fixed times (`page.clock`), WAAPI `currentTime`, canvas `toDataURL` (WebGL needs `preserveDrawingBuffer`) | Snapshot tests; screen recording via `xcrun simctl io booted recordVideo` | `adb shell screenrecord`; Compose `captureToImage()` in tests | Skia `makeImageSnapshot()` / offscreen render; Reanimated Jest helpers for time-stepping | Golden tests `matchesGoldenFile` with a fixed `AnimationController.value` |

- Review **contact sheets** (frames at fixed time offsets side by side) to judge anticipation, overshoot and settle, and stitch them into a GIF or MP4 (ffmpeg) for stakeholder review.
- Check on **a real low-end Android** and **a 120 Hz iPhone in Low Power Mode**. Simulators hide both the jank and the haptics.
- Test every path: interrupt mid-animation, fling hard, background the app mid-moment, turn on reduced motion mid-session, enable silent mode, disable system haptics.

---

## Things that commonly go wrong

1. **Infinite idle loop renders every frame**, so a small button drains battery and causes jank on low-end Android. Make idle event-driven, use `frameloop="demand"`, and pause offscreen, in the background and on blurred screens.
2. **Reduced motion is handled only in CSS**, while canvas, WebGL, Lottie, Rive and Reanimated loops keep running. Gate them in JS too.
3. **Reduced motion is read once.** Reanimated `useReducedMotion` is a startup snapshot; subscribe to `reduceMotionChanged`, `matchMedia` change, or the iOS notification.
4. **Reduced motion deletes feedback**: animations jump to the end, so success or error moments become invisible. Replace them with a fade or a static pose, don't remove them.
5. **Flutter on iOS** checks only `MediaQuery.disableAnimationsOf`, which ignores iOS Reduce Motion (that is `AccessibilityFeatures.reduceMotion`).
6. **Frame-count-based motion** runs 2× fast on 120 Hz displays. Use timestamp deltas.
7. **Animating layout properties** (`top/left/width`, blur, shadows, SVG paths) instead of `transform`/`opacity` on web causes main-thread jank.
8. **Gesture fights scroll**: missing `touch-action`, or no `activeOffsetX`/`failOffsetY`. Also, a positive RNGH `hitSlop` silently fails on iOS.
9. **Character snaps on release** because gesture velocity was not handed to the spring or decay. It feels like a sticker, not a creature.
10. **Haptics out of sync** (fired at animation start, or with a long `createOneShot` buzz on Android). Fire on the contact frame using `HapticFeedbackConstants` or primitives with a fallback.
11. **Relying on the Web Vibration API**: it does nothing on iOS Safari.
12. **UI sounds ignore the silent switch** (iOS `.playback`, or expo-audio `playsInSilentMode: true` as the default) or stop the user's music (`.soloAmbient` / `doNotMix`).
13. **Building new Rive integrations on the deprecated Inputs API** instead of Data Binding / View Models.
14. **Lottie with heavy masks and mattes on Android**, or giant JSON parsed on the main thread at first show. Simplify the file or switch to Rive or sprites.
15. **Idle randomness that repeats or never stops**: no cooldowns, no no-repeat rule, no sleep state, no cancel on interaction, and RNG and clock not injected, so it cannot be tested.
