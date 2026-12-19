# Ishaara UX Requirements

- **Purpose:** Specify testable product-level UX requirements, behavioral invariants, state transitions, deterministic Data-Flow Indicator rules, privacy controls, and accessibility/responsive acceptance criteria for the Ishaara Chrome extension MVP.
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Documentation Index](../README.md) | [PRD](./PRD.md) | [User Flows](./USER_FLOWS.md) | [Glossary](../02-architecture/GLOSSARY.md) | [ADR-0001](../02-architecture/adr/0001-local-webcam-and-side-panel-ux.md) | [Frontend Design Spec](../03-technical/FRONTEND_DESIGN_SPEC.md) | [UI Component Inventory](../03-technical/UI_COMPONENT_INVENTORY.md)

> **Design provenance:** Reflects finalized UX design decisions Q1–Q17 and post-review product decisions approved on `2026-12-19`. This document is the canonical source for UX acceptance criteria (`UX-01`–`UX-12`); sibling documents cross-reference these IDs rather than duplicating them.

---

## 1. Scope & Foundational UX Invariants

These invariants govern every surface and state in the Ishaara MVP and map directly to [PRD.md](./PRD.md) (`FR-01`–`FR-13`) and [ADR-0001](../02-architecture/adr/0001-local-webcam-and-side-panel-ux.md):

1. **Local Webcam Only (MVP):** **Local Webcam** (`getUserMedia`) owned by the **Side Panel** is the sole recognition video input source. Experimental remote **Zoom Web** participant video capture is excluded from MVP.
2. **Honest Limited-Vocabulary Framing:** The UI must transparently communicate that Ishaara recognizes a finite, validated set of isolated signs—never open-domain continuous sign translation and never suitable for medical, legal, or emergency use.
3. **No Fabricated Recognition or Availability:** Model availability, status (`Validated`, `Experimental`, `Unavailable`), and **Supported Vocabulary** lists must come strictly from validated model metadata. Errors, loading states, and offline runtimes must never fabricate predictions or hardcode unvalidated vocabulary counts.
4. **Zero Raw Video Upload/Storage by Default:** Raw video and camera frames must remain local and must never be uploaded, logged, or stored for recognition, translation, TTS, or diagnostics.
5. **No Account Required in MVP:** Preferences persist locally in `chrome.storage.local` with optional backend synchronization when configured.

---

## 2. Requirements by UX Area

### UX-01 — Target Users & Usage Modes
- **UX-01.1:** Support **Signer**, **Meeting Participant**, and **Demo Operator** journeys without requiring login or account creation.
- **UX-01.2:** Keep everyday **Signer** and **Meeting Participant** controls uncluttered by collapsing **Demo Operator** diagnostics inside **Settings → Demo & Diagnostics** by default.
- **UX-01.3:** Provide identical core recognition, captioning, and TTS capabilities across **Zoom Web** and **Standalone Mode**.

### UX-02 — Onboarding & Camera Permissions
- **UX-02.1:** Present a skippable, revisitable **3-step inline onboarding flow** inside the **Side Panel** on first launch:
  1. **Scope & Privacy Disclosure** — states limited-vocabulary prototype boundaries and explicitly distinguishes local webcam/frame processing (zero upload/storage) from accepted recognized text sent to backend/Sarvam services for translation or cloud TTS.
  2. **Default Language Setup** — **Sign Language** (`ISL`/`ASL`, metadata-driven availability), **Target Language** (`English`, `हिन्दी (Hindi)`, `मराठी (Marathi)`), and initial Captions (`captions_enabled`, default `On`) and TTS (`speech_enabled`, default `Off`) toggles.
  3. **Camera Permission & Framing Check** — requests **Local Webcam** permission with live framing preview and camera selector on grant, or inline Chrome permission recovery / **Skip for now** on denial or hardware error.
- **UX-02.2:** Completing onboarding enters the workspace in `Idle / Ready` state; frame inference must never start automatically without an explicit user **Start Recognition** action.
- **UX-02.3:** Users must be able to revisit the privacy disclosure at any time from Settings or the **Data-Flow Indicator** popover.

### UX-03 — Chrome Extension Surface Responsibilities
- **UX-03.1 (Popup):** Strictly a lightweight status card, launcher, and active-session quick control (`340px` target width; `320–380px` safe):
  - Displays live status pill (`Idle`, `Active`, `Paused`, `Runtime Offline`, `Camera Error`), **Data-Flow Indicator** summary, read-only active language pair, and tab context (`Zoom Web` vs `Standalone Mode`).
  - Provides **Open Ishaara Workspace**, active-session **Pause / Resume**, **Stop & Release Camera**, **Show / Hide In-Page Caption Overlay** (on `*.zoom.us` only), and a **Settings** link that opens the **Side Panel** to the Settings Drawer.
  - Must never acquire a camera stream, render full caption feeds, or host configuration forms.
- **UX-03.2 (Side Panel):** Primary persistent workspace, sole runtime owner of the **Local Webcam** `MediaStream`, and host of onboarding, camera controls, language selectors, **Active Caption**, **Session Caption Feed**, TTS controls, **Supported Vocabulary** drawer, and the 4-section Settings Drawer. No separate `options/` page is used in MVP.
- **UX-03.3 (In-Page Caption Overlay):** Shadow-DOM-isolated floating **Active Caption** surface injected only on `*.zoom.us` tabs when captions are enabled and the overlay is visible.

### UX-04 — ASL & ISL Language Selection & Supported Vocabulary
- **UX-04.1:** Separate **Sign Language** (`ISL` / `ASL`) selection visually and semantically from **Target Language** (`English` / `हिन्दी (Hindi)` / `मराठी (Marathi)`).
- **UX-04.2:** Render each **Sign Language** option's live availability strictly from validated model metadata:
  - `Validated`: selectable, displaying validated sign count from the loaded label map.
  - `Experimental`: selectable, visibly badged `Experimental` with an accessible prototype-limit notice.
  - `Loading / Switching`: transient disabled loading state while the adapter initializes.
  - `Unavailable / Disabled`: remains visible (never silently hidden) in a disabled state with an explicit reason and **Refresh** action.
- **UX-04.3:** Disable **Start Recognition** with a clear inline explanation whenever no validated/loaded model is available.
- **UX-04.4:** Switching `ISL ↔ ASL` mid-session must keep the camera stream alive, pause inference briefly during adapter reload, reset any active **Session Threshold Override** to the new model's **Calibrated Threshold**, insert a visual divider into the **Session Caption Feed** (when captions are enabled), and refresh the **Supported Vocabulary** drawer. If loading the alternate adapter **fails or times out**, show an inline error banner with **Retry**, revert cleanly to the previous healthy adapter if still loaded, or transition to `Paused` without fabricating predictions.
- **UX-04.5:** Provide a non-blocking, searchable **Supported Vocabulary (N)** drawer populated solely from the active adapter's validated label map. Opening or searching it must never interrupt active recognition. If metadata is unavailable, display an explicit empty state with zero hardcoded fallback labels.

### UX-05 — Target Translation Language Selection
- **UX-05.1:** Display **Target Language** options with native scripts: **`English`**, **`हिन्दी (Hindi)`**, and **`मराठी (Marathi)`**.
- **UX-05.2:** Switching **Target Language** applies immediately to subsequent **Accepted Predictions** and inserts a lightweight divider in the **Session Caption Feed** (when captions are enabled).
- **UX-05.3 (English Direct Render):** When **Target Language** is `English` (`en`), render the normalized **Sign Gloss** immediately from the model's validated label map with **zero** translation API call.
- **UX-05.4 (Async Non-Blocking Translation):** When **Target Language** is Hindi (`hi`) or Marathi (`mr`), immediately display the accepted English **Sign Gloss** with a non-blocking `"Translating…"` indicator (when captions are enabled) and execute `POST /api/v1/translations` asynchronously. Translation latency or failure must never block recognition frame sampling or subsequent caption rendering.
- **UX-05.5 (Devanagari Typography):** Apply semantic `lang` attributes (`en`, `hi`, `mr`), a Devanagari-safe font stack, and line height `>= 1.5` across all caption sizes (`S / M / L / XL`) so vowel marks (*matras*) never clip.

### UX-06 — Webcam Recognition Interface & Camera Controls
- **UX-06.1:** Provide a compact, collapsible `16:9` **Local Webcam** preview in the **Side Panel** with:
  - **Display-only Mirror Toggle** (on by default for self-view; strictly CSS visual mirroring so inference frames preserve the exact orientation required by the active adapter).
  - **Camera Device Selector** (populated post-permission).
  - **Subtle Framing Guide** (visible when idle or no hands detected; auto-fades during active signing).
  - **Collapse Preview Toggle** (hides video box to expand caption space while showing a persistent `"Camera Active — Preview Hidden"` banner).
  - **Optional Landmark Overlay Toggle** (off by default; enabled only when the active runtime returns landmark coordinates).
- **UX-06.2 (`Pause` vs `Stop`):**
  - **Pause:** Immediately halts frame sampling/inference, dims preview with `"Paused — Not Recognizing"`, updates toolbar badge to `PAUSED`, and keeps the camera stream warm for instant resume.
  - **Stop & Release Camera:** Immediately stops all `MediaStreamTrack`s (turning off hardware LED), ends recognition, clears toolbar badge, resets any active **Session Threshold Override**, and retains the **Session Caption Feed** until the user clicks **Clear Feed**, closes the **Side Panel**, or starts a new **Recognition Session**.

### UX-07 — Live Caption Display & `captions_enabled` Semantics
- **UX-07.1 (Active Caption Card):** When `captions_enabled` is `true`, displays the latest **Accepted Prediction** with:
  - Translated text in high contrast (`>= 7:1` WCAG AAA) at user-selected size (`S / M / L / XL`).
  - Toggleable bilingual **Sign Gloss** sub-line (e.g., `ISL · hello`; on by default when output is Hindi or Marathi).
  - Toggleable confidence percentage badge (on by default).
  - Timestamp and one-click **Replay** audio button.
  - Calm dwell transition (~4s highlighted `"Just recognized"` → calmer `"Last recognized"`) rather than abruptly vanishing.
- **UX-07.2 (Session Caption Feed):** Chronological newest-at-bottom scrollable list with smart auto-scroll (pauses auto-scroll when scrolled up, showing `"Jump to latest"`), language-switch dividers, and an in-memory **Clear Feed** button. Starting a new **Recognition Session** clears any previously retained **Session Caption Feed**.
- **UX-07.3 (Cooldown Deduplication):** Repeated detections of a held sign during the **Cooldown Window** must not append duplicate rows to the **Session Caption Feed** and must not cause caption flicker.
- **UX-07.4 (`captions_enabled = false` Behavior):** When the user disables captions (in Onboarding Step 2 or **Settings → Appearance & Captions**):
  - Hide visible captions across both the **Side Panel** (**Active Caption** and **Session Caption Feed**) and the **Zoom Web** **In-Page Caption Overlay**, displaying a calm inline notice (`"Captions are turned off — recognition remains active"` with a quick **Turn Captions On** action).
  - Continue recognition normally, keep TTS operational if `speech_enabled` is `true`, and keep all session controls and privacy/**Data-Flow Indicators** visible.
  - Do **not** append new visible caption entries to the **Session Caption Feed** while captions are disabled.
  - When re-enabled, render subsequent **Accepted Predictions** normally; do **not** reconstruct hidden caption history.

### UX-08 — Text-to-Speech Controls
- **UX-08.1:** TTS Auto-Speak (`speech_enabled`) must be **Off by default**. Toggling it on clearly discloses that accepted caption text is sent to backend/Sarvam TTS when cloud speech is active.
- **UX-08.2:** Provide: Auto-Speak toggle, instant **Stop / Mute Speaking** button, per-caption **Replay** button (functional even when Auto-Speak is off), **Speech Rate (`0.85x` / `1.0x` / `1.25x`)**, and **Volume** control.
- **UX-08.3 (Bounded Queue):** Auto-spoken accepted captions use a **bounded FIFO queue (max 2 pending items)**, dropping stale oldest unplayed queued items if playback lags behind. Manual **Replay** or **Stop / Mute** interrupts active speech immediately and clears the queue.
- **UX-08.4 (Fallback & Non-Blocking Errors):** Use backend Sarvam TTS as primary with automatic fallback to Chrome Web Speech API (`speechSynthesis`) on timeout/failure (displaying `"Using browser voice"`). If neither provider has an available voice for the **Target Language**, show a non-blocking inline notice (`"Speech unavailable for [Language] — captions remain active"`). Handle Chrome autoplay blocks with a one-click `"Tap to unlock audio"` prompt. TTS errors must never delay or hide captions.
- **UX-08.5 (TTS Behavior on Hindi/Marathi Translation Failure):** When **Target Language** is Hindi or Marathi and asynchronous translation fails (falling back to the accepted English **Sign Gloss**):
  - **Skip automatic TTS** for that prediction so Ishaara never unexpectedly speaks English when the user selected Hindi or Marathi.
  - Keep manual **Replay** available on the fallback caption, explicitly labeled to indicate the available audio language (e.g., `Replay (English)`).

### UX-09 — Recognition Loading, Low-Confidence & Error States
- **UX-09.1 (Strict Rejection Invariants):** **Rejected Predictions** (`"Sign not recognized"`) must render strictly as a calm, transient inline pill in the recognition status strip. They must **never**:
  - overwrite the last accepted **Active Caption**,
  - append to the **Session Caption Feed**,
  - call `/api/v1/translations`, or
  - trigger TTS.
- **UX-09.2 (Stabilization Feedback):** Display `"Recognizing…"` in the status strip during temporal smoothing without rendering unstable frame-by-frame class guesses.
- **UX-09.3 (Translation Failure Fallback):** If asynchronous Hindi/Marathi translation fails or times out, retain the accepted English **Sign Gloss** in the **Active Caption** and **Session Caption Feed** (when captions are enabled) with a clear `"Translation unavailable — showing English"` notice, a **Retry** action, and the `UX-08.5` TTS safeguard.
- **UX-09.4 (Runtime, Model & Camera Recovery):** Provide explicit inline guidance and **Retry** controls for `Runtime Offline`, `Model Loading / Unavailable`, `Camera Permission Denied`, and `Camera Busy / Disconnected` (with **Switch Camera** selector). Never fabricate predictions in error or loading states.

### UX-10 — Privacy & Camera Safety Controls
- **UX-10.1 (Toolbar Badge):** Display live Chrome toolbar badge (`ON` during active recognition, `PAUSED` when paused) and clear it immediately on Stop or session teardown.
- **UX-10.2 (Runtime-Accurate Data-Flow Indicator):** Continuously display a clickable **Data-Flow Indicator** governed by the deterministic truth table in §3.3—reflecting **actual active services and runtime state**, never merely the selected language. Browser-only Web Speech API fallback must **never** be labeled as a cloud request. Clicking the indicator opens a concise privacy summary.
- **UX-10.3 (Multi-Surface Stop & Deterministic Cleanup):** Provide **Stop & Release Camera** from **Popup**, **Side Panel**, and **In-Page Caption Overlay**. Closing the **Side Panel**, panel navigation, and extension lifecycle events must deterministically stop recognition and release all `MediaStreamTrack`s ([FRONTEND_DESIGN_SPEC.md](../03-technical/FRONTEND_DESIGN_SPEC.md) §3).
- **UX-10.4 (User Data Controls):** Provide **Clear Caption Feed** (in-memory wipe) and **Reset Preferences & Local Data** (clears `chrome.storage.local` AND deletes synced backend preferences when synchronization is configured, reporting clearly if remote deletion fails while local reset succeeded). Do **not** include persistent transcript/caption history storage in MVP.

### UX-11 — Zoom Web Integration & Standalone Webcam Fallback
- **UX-11.1:** Automatically detect **Zoom Web** (`*.zoom.us`) tabs to offer the **In-Page Caption Overlay** toggle, while operating seamlessly in **Standalone Mode** on all non-Zoom tabs with zero Zoom errors. When multiple `*.zoom.us` tabs are open, the overlay attaches **only to the currently active** Zoom Web tab.
- **UX-11.2 (Shadow-DOM Overlay):** Mount inside an isolated Shadow DOM root showing **Active Caption** + optional bilingual **Sign Gloss** synced live with **Side Panel** theme, contrast, and `S / M / L / XL` size (hidden when `captions_enabled` is `false`). Position safely above Zoom's bottom meeting toolbar with zero interference with Zoom's native controls.
- **UX-11.3 (Positioning & Controls):** Support mouse drag repositioning plus keyboard-accessible **Top / Bottom** quick-snap (persisted locally), pointer-events pass-through outside the caption card, and compact **Pause / Resume**, **Stop & Release Camera**, and **Hide Overlay** controls.
- **UX-11.4 (Manual Hide Persistence):** If the user manually hides the **In-Page Caption Overlay**, keep it hidden for the remainder of the **Recognition Session** until explicitly re-enabled (never auto-reappear mid-session).
- **UX-11.5 (Resilient Fallback):** Tab switching, pre-existing uninjected Zoom tabs, or overlay DOM/CSP injection failure must **never stop recognition**. Display a non-blocking **Side Panel** fallback banner (`"Zoom overlay unavailable on this tab — captions continue in the Side Panel"`) with a **Retry Overlay** action.

### UX-12 — Accessibility, Responsive UI & Settings Drawer (Acceptance Criteria)
These criteria apply across **Popup**, **Side Panel**, and **In-Page Caption Overlay**:

- **UX-12.1 (Contrast & Theming):** Meet **WCAG 2.1 AA** across all UI surfaces (`>= 4.5:1` body text, `>= 3:1` UI components and focus indicators) and **WCAG AAA (`>= 7:1`)** on live captions. Support 4 themes (`System`, `Light`, `Dark`, `High-Contrast`) and 4 caption sizes (`S`, `M`, `L`, `XL`).
- **UX-12.2 (Keyboard & Shortcuts):** Full keyboard navigation (`Tab`, `Shift+Tab`, `Enter`, `Space`, `Escape` restoring focus), visible focus rings (`>= 3:1` contrast), keyboard-accessible Top/Bottom overlay positioning, and customizable Zoom-safe Chrome shortcuts (`Alt+Shift+P` Pause/Resume, `Alt+Shift+S` Stop & Release Camera, `Alt+Shift+M` Mute/Stop TTS, `Alt+Shift+C` Toggle In-Page Caption Overlay) managed via `chrome://extensions/shortcuts`. Handle unavailable or conflicting shortcuts gracefully by displaying `"Not assigned (conflict or unbound)"` in Settings.
- **UX-12.3 (Calm Screen-Reader `aria-live`):**
  - Announce newly accepted captions (or resolved translations) via `aria-live="polite"` (`aria-atomic="true"`), gated by an independent **Screen-Reader Live Caption Announcements** toggle that defaults to suppressing duplicate polite announcements while TTS Auto-Speak is active unless the user explicitly enables both.
  - Announce critical errors and camera hardware stop events via `aria-live="assertive"`.
  - Keep `"Recognizing…"` and cooldown holds strictly **visual-only** (never announced to `aria-live`). Keep `"Sign not recognized"` visual-only by default; if optional assistive rejection status is announced, rate-limit it to **at most once every 5 seconds** in the polite region.
- **UX-12.4 (Responsive & Scaling):**
  - **Popup:** `340px` target (`320–380px` safe), zero horizontal scroll.
  - **Side Panel:** `320px` minimum width, functional at **`200%` text scaling** with zero horizontal overflow and clean Latin/Devanagari wrapping.
  - **In-Page Caption Overlay:** `min(680px, 85vw)` max width with clean multi-line wrapping.
  - **Interactive Targets:** `>= 40×40px` minimum; `>= 44×44px` on primary Start/Pause/Stop controls.
- **UX-12.5 (Reduced Motion):** Respect `prefers-reduced-motion: reduce` throughout all surfaces by replacing pulse/shimmer animations with static high-contrast badges.
- **UX-12.6 (4-Section Settings Drawer):** Accessible inside the **Side Panel** during an active **Recognition Session** **without interrupting recognition**:
  1. **Appearance & Captions:** Captions Enabled (`captions_enabled`), Theme (`System / Light / Dark / High-Contrast`), Caption Size (`S / M / L / XL`), Show Bilingual Sign Gloss toggle, Show Confidence Score toggle.
  2. **Audio & Accessibility:** TTS Auto-Speak (`speech_enabled`), Speech Rate (`0.85x / 1.0x / 1.25x`), Volume, independent Screen-Reader Live Caption Announcements toggle, and live Chrome Keyboard Shortcuts list (with conflict status and `chrome://extensions/shortcuts` instructions).
  3. **Privacy & Data:** Revisit Scope & Privacy Disclosure, live **Data-Flow Indicator** summary, **Clear Caption Feed**, and **Reset Preferences & Local Data**.
  4. **Demo & Diagnostics (collapsed by default):**
     - Read-only live model metadata (`model_id`, `model_version`, validation status, validated sign count) and measured latency telemetry (`Unavailable` when disconnected; never captures, stores, or transmits raw video/frames).
     - Side-by-side read-only **Calibrated Threshold** and guarded **Session Threshold Override** slider: strictly session-only, clamped safely to model bounds, clearly badged (`Override Active`), one-click resettable to calibrated default, never persisted, never modifies model weights or calibrated defaults, and never described as improving model accuracy (explicitly framed as adjusting the acceptance/rejection operating point).

---

## 3. State Machine & Deterministic Data-Flow Specification

### 3.1 Master State Behavior Matrix

| Workspace State | Toolbar Badge | Camera Stream | Frame Sampling | Active Caption (`captions_enabled=true`) | Session Caption Feed | Translation / TTS |
| --- | --- | --- | --- | --- | --- | --- |
| **Onboarding** | *(empty)* | Off (Step 1–2) / Preview (Step 3) | Off | Hidden | Hidden | Off |
| **Idle / Ready** | *(empty)* | Off (released) | Off | Retained or empty | Retained until Clear / Start / Close | Manual Replay only |
| **Model Loading / Switching** | `ON` / `PAUSED` *(preserved)* | Warm (kept open) | Paused briefly | Retained | Retained + divider on success | Idle |
| **Active — Waiting for Hands** | `ON` | Live | Active | Retained | Retained | Idle |
| **Active — Recognizing…** | `ON` | Live | Active | Retained (no unstable guesses) | Retained | Idle |
| **Active — Low Confidence** | `ON` | Live | Active | **Unchanged** (pill in status strip only) | **Unchanged** | **Blocked (never called)** |
| **Active — Accepted (`en`)** | `ON` | Live | Active | Updated immediately (English gloss) | Appended | No translation; TTS if enabled |
| **Active — Translation Pending (`hi`/`mr`)** | `ON` | Live | Active | English gloss + `"Translating…"` | Appended (pending) | Async translation in-flight; TTS waits |
| **Active — Translation Resolved (`hi`/`mr`)** | `ON` | Live | Active | Translated script + optional English gloss | Updated in place by `caption_id` | TTS enqueued (max-2 FIFO) if enabled |
| **Active — Translation Failed (`hi`/`mr`)** | `ON` | Live | Active | Retained English gloss + fallback notice + Retry | Updated with fallback notice | Auto-TTS **skipped**; manual `Replay (English)` available |
| **Active — Captions Disabled** | `ON` | Live | Active | **Hidden** (Side Panel & Zoom Overlay) | **Not appended** / hidden | Async translation (for TTS) & TTS operate normally |
| **Active — Overlay Hidden / Blocked** | `ON` | Live | Active | Active in Side Panel (**Standalone Mode**) | Appended normally | Normal; Zoom Overlay suppressed |
| **Paused** | `PAUSED` | Warm (dimmed preview) | Stopped | Retained | Retained | Manual Replay only |
| **Stopped / Closed** | *(empty)* | **Released (`track.stop()`)** | Stopped | Retained if open / cleared on close | Retained if open / cleared on close | Stopped & queue cleared |
| **Runtime Offline / No Validated Model** | *(empty)* | Off (released) | Stopped | Retained | Retained | Recovery card + Start disabled |
| **Camera Permission Denied / Camera Busy** | *(empty)* | Off / Error | Stopped | Retained | Retained | Camera recovery card + device switch / Retry |

### 3.2 Explicit State Transition Table

| From State | Trigger | Next State | Required Side Effects |
| --- | --- | --- | --- |
| `Onboarding` | Complete or Skip Step 3 | `Idle / Ready` | Save `onboarding_completed = true`; release any Step 3 preview stream unless explicitly kept; do **not** start inference. |
| `Idle / Ready` | Click **Start Recognition** (runtime & model ready, camera granted) | `Active — Waiting for Hands` | Clear previously retained **Session Caption Feed**; acquire `MediaStream` in Side Panel; start frame sampling; set toolbar badge `ON`; mount Zoom Overlay if on active `*.zoom.us` tab and `captions_enabled = true`. |
| `Idle / Ready` | Click **Start Recognition** (camera denied / busy / runtime offline) | `Camera Error` or `Runtime Offline` | Keep badge empty; show actionable `RecoveryStateCard`; never fabricate predictions. |
| `Active — *` | Click **Pause** or press `Alt+Shift+P` | `Paused` | Stop frame sampling & abort in-flight recognition; keep `MediaStream` warm; dim preview; set toolbar badge `PAUSED`. |
| `Paused` | Click **Resume** or press `Alt+Shift+P` | `Active — Waiting for Hands` | Resume frame sampling on existing `MediaStream`; set toolbar badge `ON`. |
| `Active — *` or `Paused` | Switch **Sign Language** (`ISL ↔ ASL`) | `Model Loading / Switching` | Keep `MediaStream` warm; pause sampling; reset any **Session Threshold Override**; reload target adapter. On success → return to prior (`Active` or `Paused`) + insert feed divider + refresh **Supported Vocabulary**. On failure → show error banner + Retry + revert to previous healthy adapter or `Paused`. |
| `Active — *` or `Paused` | Click **Stop & Release Camera** (Side Panel / Popup / Overlay / `Alt+Shift+S`) | `Stopped` (`Idle / Ready`) | Stop sampling; abort requests; stop all `MediaStreamTrack`s (LED off); clear TTS queue; reset **Session Threshold Override**; clear toolbar badge; retain **Session Caption Feed**. |
| `Any` | Close **Side Panel** / navigate away / port disconnect | `Closed` (`Stopped`) | Synchronously stop all `MediaStreamTrack`s; Service Worker `port.onDisconnect` ends runtime session, clears toolbar badge, resets Zoom Overlay to idle; wipe in-memory feed. |
| `Active — *` | Switch browser tab away from / to `*.zoom.us` | `Active — *` *(unchanged)* | Recognition **never stops**. Detach/hide overlay when leaving Zoom Web; attach to newly active Zoom Web tab only if `captions_enabled = true` and overlay was not manually hidden this session. |
| `Active — *` | Hardware camera disconnected (`track.onended`) | `Camera Busy / Disconnected` | Stop sampling; release dead track; clear toolbar badge; show `RecoveryStateCard` with Switch Camera + Retry; assertive `aria-live` alert. |

### 3.3 Deterministic Data-Flow Indicator Truth Table

The **Data-Flow Indicator** always reflects **actual active runtime services and settings** (never blindly inferred from language selection alone):

| Session State | Active Cloud Translation? | Active TTS Provider | Exact Data-Flow Indicator Label |
| --- | --- | --- | --- |
| `Idle` / `Stopped` / `Paused` | None (no active recognition) | Idle | `Video: Local only · Idle (no active cloud requests)` |
| `Active` (`Target Language = en`) | No | Off / `none` | `Video: Local only · No cloud requests` |
| `Active` (`Target Language = en`) | No | `web-speech` (Browser fallback) | `Video: Local only · Speech: Browser voice (local)` |
| `Active` (`Target Language = en`) | No | `sarvam` (Cloud TTS active) | `Video: Local only · Accepted text → Cloud TTS` |
| `Active` (`Target Language = hi/mr`, backend healthy) | Yes | Off / `none` | `Video: Local only · Accepted text → Translation API` |
| `Active` (`Target Language = hi/mr`, backend healthy) | Yes | `web-speech` (Browser fallback) | `Video: Local only · Accepted text → Translation API · Speech: Browser voice` |
| `Active` (`Target Language = hi/mr`, backend healthy) | Yes | `sarvam` (Cloud TTS active) | `Video: Local only · Accepted text → Translation & TTS API` |
| `Active` (`Target Language = hi/mr`, translation offline/fallback) | No (failing over to local English gloss) | Off / `web-speech` | `Video: Local only · No active cloud requests (translation fallback)` |

---

## 4. References

- [Product Requirements Document](./PRD.md)
- [User Flows](./USER_FLOWS.md)
- [Domain & UX Glossary](../02-architecture/GLOSSARY.md)
- [ADR-0001: Local Webcam & Side Panel Architecture](../02-architecture/adr/0001-local-webcam-and-side-panel-ux.md)
- [Frontend Design Specification](../03-technical/FRONTEND_DESIGN_SPEC.md)
- [UI Component Inventory](../03-technical/UI_COMPONENT_INVENTORY.md)
