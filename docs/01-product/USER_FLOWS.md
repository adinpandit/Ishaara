# Ishaara User Flows

- **Purpose:** Define end-to-end user journeys for all three personas, happy paths, edge cases, and recovery flows for Ishaara's Chrome extension across Popup, Side Panel, and Zoom Web In-Page Caption Overlay surfaces.
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Documentation Index](../README.md) | [PRD](./PRD.md) | [UX Requirements](./UX_REQUIREMENTS.md) | [Glossary](../02-architecture/GLOSSARY.md) | [ADR-0001](../02-architecture/adr/0001-local-webcam-and-side-panel-ux.md) | [Frontend Design Spec](../03-technical/FRONTEND_DESIGN_SPEC.md) | [UI Component Inventory](../03-technical/UI_COMPONENT_INVENTORY.md)

> **Design provenance:** Reflects finalized UX design decisions Q1–Q17 and post-review product decisions approved on `2026-12-19`. Detailed acceptance criteria are governed canonically in [UX_REQUIREMENTS.md](./UX_REQUIREMENTS.md) (`UX-01`–`UX-12`).

---

## 1. Personas & Entry Contexts

All journeys operate strictly on the user's **Local Webcam** owned by the **Side Panel** ([ADR-0001](../02-architecture/adr/0001-local-webcam-and-side-panel-ux.md)). No login or user account is required in the MVP.

| Persona | Primary Goal | Primary Surface(s) |
| --- | --- | --- |
| **Signer** | Select `ISL` or `ASL`, sign isolated signs from the **Supported Vocabulary** to their **Local Webcam**, confirm recognition via **Active Caption** / **Sign Gloss**, and control camera privacy at all times. | **Side Panel** (webcam preview, controls, vocabulary) + **Popup** (quick stop/status) |
| **Meeting Participant** | Read live captions in English, Hindi (`हिन्दी`), or Marathi (`मराठी`), tailor theme/contrast/caption size, position or hide the **In-Page Caption Overlay**, scroll back through the **Session Caption Feed**, and optionally enable or replay speech output. | **In-Page Caption Overlay** (**Zoom Web**) + **Side Panel** (caption feed, TTS, appearance/accessibility settings) |
| **Demo Operator** | Verify live model metadata, inspect measured latency telemetry, optionally apply a session-only **Session Threshold Override**, and run a truthful limited-vocabulary demo in **Zoom Web** or **Standalone Mode**. | **Side Panel** (Settings → Demo & Diagnostics) + **Popup** |

---

## 2. High-Level Session Architecture Flow

```mermaid
flowchart TD
    A["User clicks Extension Icon"] --> B["Popup Opens (Status + Launcher)"]
    B --> C["Click Open Ishaara Workspace (direct sidePanel.open)"]
    C --> D{"First Run Completed?"}
    D -- "No" --> E["Side Panel: 3-Step Inline Onboarding"]
    E --> F["Side Panel: Main Workspace (Idle)"]
    D -- "Yes" --> F
    F --> G{"Local Runtime & Model Metadata Ready?"}
    G -- "No" --> H["Inline Recovery Banner + Retry"]
    G -- "Yes" --> I["User clicks Start Recognition (Clears Prior Feed)"]
    I --> J{"Camera Permission Granted?"}
    J -- "No" --> K["Request Camera Permission / Inline Recovery"]
    J -- "Yes" --> L["Recognition Session Active (Toolbar Badge: ON)"]
    L --> M{"Active Tab is Zoom Web, Captions On & Not Hidden?"}
    M -- "Yes" --> N["Show In-Page Caption Overlay on Active Zoom Tab"]
    M -- "No" --> O["Standalone Mode in Side Panel (Or Audio-Only if Captions Off)"]
    L --> P["User clicks Stop OR Closes Side Panel"]
    P --> Q["Stop Inference + Release All MediaStreamTracks + Clear Badge"]
```

---

## 3. Flow 1 — First-Run Onboarding & Camera Permission (`UX-02`)

**Trigger:** First time the user opens the **Side Panel** (or after **Reset Preferences & Local Data**).

### Step 1: Scope & Privacy Disclosure
1. Displays limited-vocabulary prototype notice (not continuous translation; not for medical, legal, or emergency use) and distinguishes **local webcam/frame processing** (zero raw video upload/storage by default) from **accepted recognized text** sent to backend/Sarvam services when cloud translation or cloud TTS is active.
2. User clicks **Continue** to proceed to Step 2.

### Step 2: Default Language & Output Setup
1. Fetches live validated model metadata (`GET /api/v1/models` and local runtime health) to populate **Sign Language** (`ISL`/`ASL`) availability, status (`Validated`, `Experimental`, `Unavailable`), and validated vocabulary counts (zero hardcoded counts).
2. User selects **Sign Language** (only available models selectable; unavailable models appear disabled with reason), **Target Language** (`English`, `हिन्दी (Hindi)`, `मराठी (Marathi)`), and initial toggles for **Captions Enabled** (default `On`) and **TTS Auto-Speak** (default `Off`).
3. User clicks **Continue** (saves to `chrome.storage.local`) or **Back**.

### Step 3: Camera Permission & Framing Check
1. Explains why **Local Webcam** access is required and confirms video stays local.
2. User clicks **Allow Camera** or **Skip for now**:
   - **Grant path:** Displays live display-mirrored `16:9` preview, subtle framing guide, and camera device selector. Clicking **Finish & Open Workspace** enters `Idle / Ready` without auto-starting inference.
   - **Chrome Side Panel prompt fallback:** If the target Chrome build suppresses first-time inline `getUserMedia` prompts inside a Side Panel, Ishaara opens a one-time extension permission helper page strictly to grant origin permission, immediately releases any helper stream, and returns to the **Side Panel** as sole runtime camera owner ([FRONTEND_DESIGN_SPEC.md](../03-technical/FRONTEND_DESIGN_SPEC.md) §3).
   - **Deny (`NotAllowedError`) / Busy (`NotReadableError`) / Missing (`NotFoundError`):** Displays inline Chrome permission or device-switch recovery guidance, **Retry**, and **Continue Without Camera**.
   - **Skip path:** Marks onboarding complete and enters the workspace in `Camera Not Granted` state; clicking **Start Recognition** later re-prompts for permission.
3. Users may revisit the Scope & Privacy Disclosure anytime via Settings or the **Data-Flow Indicator** popover.

---

## 4. Flow 2 — Popup Launcher & Active-Session Quick Controls (`UX-03`)

**Trigger:** User clicks the Ishaara Chrome toolbar icon.

1. **Idle / Error State:** **Popup** (`340px` width) shows live status pill (`Idle`, `Runtime Offline`, `Camera Error`), compact **Data-Flow Indicator**, read-only `Sign Language → Target Language` summary, and tab mode (`Zoom Web detected` vs `Standalone Mode`).
   - Clicking **Open Ishaara Workspace** invokes `chrome.sidePanel.open()` directly from the Popup click handler.
   - Clicking **Settings** stores a transient `pendingView: 'settings'` intent in `chrome.storage.session` and invokes `chrome.sidePanel.open()` directly so the **Side Panel** opens straight to the Settings Drawer.
2. **Active / Paused Session:** Displays quick actions: **Pause / Resume**, **Stop & Release Camera**, and **Show / Hide In-Page Caption Overlay** (only on active `*.zoom.us` tabs). Clicking **Stop & Release Camera** stops recognition and releases all camera tracks via the Side Panel / Service Worker immediately.

---

## 5. Flow 3 — Signer Live Recognition Session (`UX-06`, `UX-07`)

1. **Signer** opens the **Side Panel** on either a **Zoom Web** (`*.zoom.us`) tab or any non-Zoom tab (**Standalone Mode**).
2. Side Panel confirms local runtime health and active model readiness (`ISL` or `ASL`).
3. Signer clicks **Start Recognition**:
   - Clears any previously retained **Session Caption Feed** from an earlier session (`UX-07.2`).
   - Acquires the **Local Webcam** `MediaStream` inside the **Side Panel**, starts frame sampling, sets Chrome toolbar badge to `ON`, and updates the **Data-Flow Indicator** per actual active services (`UX-10.2`).
   - If the active tab is **Zoom Web**, `captions_enabled` is `true`, and the user has not manually hidden the overlay during this session, mounts the **In-Page Caption Overlay** above Zoom's bottom toolbar (`UX-11`).
4. **Waiting & Stabilization:** Shows `"Ready — show hands in frame"` with subtle framing guide when no hands appear; shifts to `"Recognizing…"` during temporal smoothing without flashing raw frame guesses (`UX-09.2`).
5. **Accepted Prediction:**
   - **`Target Language = English`:** Normalized **Sign Gloss** renders immediately in **Active Caption**, appends to **Session Caption Feed** (when `captions_enabled = true`), updates the overlay, and dispatches to TTS if enabled—with **zero** translation API call (`UX-05.3`).
   - **`Target Language = Hindi / Marathi`:** Normalized **Sign Gloss** renders immediately with a non-blocking `"Translating…"` shimmer while `POST /api/v1/translations` executes asynchronously (`UX-05.4`). Recognition and subsequent captions are never blocked. On resolution, Devanagari text updates the entry in place, retaining the bilingual **Sign Gloss** sub-line when enabled.
6. **Captions Disabled (`captions_enabled = false`):** Visible captions hide across both **Side Panel** and **In-Page Caption Overlay**, recognition continues normally, TTS stays active if enabled, session controls and **Data-Flow Indicator** remain visible, and no hidden caption history is appended or reconstructed on re-enable (`UX-07.4`).
7. **Dwell & Cooldown:** The latest **Active Caption** highlights for ~4s (`"Just recognized"`) then settles to `"Last recognized"` without erasing prematurely; repeated held signs within the **Cooldown Window** are suppressed silently (`UX-07.1`, `UX-07.3`).

---

## 6. Flow 4 — Meeting Participant Consumption Journey (`UX-01`, `UX-05`, `UX-07`, `UX-08`, `UX-11`, `UX-12`)

**Goal:** A **Meeting Participant** follows live signing during a **Zoom Web** meeting or **Standalone Mode** session with comfortable visual and audio accessibility—without touching camera or model diagnostics.

1. **Choose Target Language & Visual Comfort:**
   - Selects **`English`**, **`हिन्दी (Hindi)`**, or **`मराठी (Marathi)`** in the **Side Panel** (applies immediately to upcoming **Accepted Predictions** with a visual divider in the **Session Caption Feed**).
   - Opens **Settings → Appearance & Captions** (mid-session, without interrupting recognition) to choose Theme (`System`, `Light`, `Dark`, or `High-Contrast`), Caption Size (`S / M / L / XL`), Bilingual **Sign Gloss** visibility, Confidence visibility, or `captions_enabled`. Changes sync live to both the **Side Panel** and **In-Page Caption Overlay**.
2. **Position or Manage the In-Page Caption Overlay (Zoom Web):**
   - Reads the high-contrast (`>= 7:1` AAA) **Active Caption** floating safely above Zoom's bottom toolbar.
   - Drags the overlay or uses the keyboard-accessible **Top / Bottom** snap control to move it out of the way of shared slides (position persists locally).
   - If preferring Side Panel captions only, clicks **Hide Overlay** (or presses `Alt+Shift+C`); the overlay remains hidden for the rest of the session until explicitly re-enabled (`UX-11.4`).
3. **Review Earlier Captions Without Losing Live Updates:**
   - Scrolls up in the **Session Caption Feed** to re-read an earlier sign; auto-scroll pauses automatically and displays **`Jump to latest`** while new signs continue arriving at the bottom (`UX-07.2`).
   - Clicks **Replay** on any individual caption row to hear it spoken even if Auto-Speak is `Off`.
4. **Optional Speech Listening (TTS):**
   - Toggles **Auto-Speak** `On` in the TTS strip or **Settings → Audio & Accessibility** (adjusting rate `0.85x / 1.0x / 1.25x` and volume, and independently configuring screen-reader live announcements to avoid double-speaking).
   - Presses `Alt+Shift+M` (or **Stop / Mute**) anytime to silence audio immediately without hiding captions.

---

## 7. Flow 5 — Switching Sign Language (`ISL` ↔ `ASL`) & Checking Supported Vocabulary (`UX-04`)

1. User selects the alternate **Sign Language** (`ISL` or `ASL`). Unavailable or unvalidated models remain visibly disabled with an explicit reason.
2. **Side Panel** keeps the **Local Webcam** stream warm, pauses inference, resets any active **Session Threshold Override**, and shows `"Loading [ASL/ISL] model…"`.
3. **Success Path:**
   - Resumes inference automatically if previously `Active` (stays `Paused` if previously `Paused`).
   - Inserts a visual divider in the **Session Caption Feed** (when captions are enabled) and refreshes **Supported Vocabulary (N)** from the new model's validated label map.
4. **Mid-Session Switch Failure Path:**
   - If the target adapter fails to load or times out, displays an inline error banner with **Retry**.
   - Reverts cleanly to the previously loaded healthy adapter (if still available) or transitions to `Paused`—never fabricating predictions or leaving the UI stuck in loading.
5. **Checking Supported Vocabulary Mid-Session:** Opening and searching **Supported Vocabulary (N)** never interrupts active recognition (`UX-04.5`).

---

## 8. Flow 6 — Target Language Switching & Text-to-Speech Playback (`UX-05`, `UX-08`)

1. Switching **Target Language** (`English` / `हिन्दी (Hindi)` / `मराठी (Marathi)`) applies immediately to subsequent **Accepted Predictions** and updates the **Data-Flow Indicator** once active services reflect the change.
2. **Auto-Speak Queue & Interrupts:** Off by default (`speech_enabled = false`). When enabled, newly accepted captions enter a **bounded FIFO queue (max 2 pending items)**, dropping the oldest unplayed item on overflow. Clicking **Replay** or **Stop / Mute** (`Alt+Shift+M`) immediately interrupts active playback and clears the queue.
3. **Provider Fallback Chain:** Backend Sarvam TTS (primary) → Chrome `window.speechSynthesis` (`"Using browser voice"`, **never** labeled as a cloud request in the **Data-Flow Indicator**) → non-blocking `"Speech unavailable for [Language] — captions remain active"`.
4. **Hindi/Marathi Translation Failure + TTS (`UX-08.5`):** When translation to Hindi or Marathi fails and falls back to the accepted English **Sign Gloss**, **automatic TTS is skipped** for that prediction so English is never spoken unexpectedly. Manual **Replay** remains available, clearly labeled as English (`Replay (English)`).
5. **Autoplay Unlock:** If Chrome blocks audio before a user gesture, displays a non-blocking `"Tap to unlock audio"` button in the TTS strip.

---

## 9. Flow 7 — Pause, Resume, Stop & Deterministic Camera Cleanup (`UX-06`, `UX-10`)

1. **Pause (`Pause` or `Alt+Shift+P`):** Halts frame sampling/inference immediately, dims preview (`"Paused — Not Recognizing"`), sets toolbar badge to `PAUSED`, keeps `MediaStream` warm for instant **Resume**.
2. **Stop & Release Camera (Side Panel, Popup, Overlay, or `Alt+Shift+S`):** Stops sampling, aborts in-flight requests, calls `track.stop()` on all `MediaStreamTrack`s (hardware LED off), resets any **Session Threshold Override**, clears toolbar badge, and retains **Session Caption Feed** until cleared, closed, or a new session starts.
3. **Workspace Closure / Navigation / Extension Lifecycle Cleanup:** Closing the **Side Panel** runs synchronous `pagehide`/`beforeunload` track release AND disconnects the long-lived `chrome.runtime.connect` port, causing the Service Worker's `port.onDisconnect` handler to end the session, clear the toolbar badge, reset Zoom Overlay status, and notify the local runtime ([FRONTEND_DESIGN_SPEC.md](../03-technical/FRONTEND_DESIGN_SPEC.md) §3).
4. **Tab Switching (Multi-Tab Zoom Support):** Switching away from a Zoom Web tab (or between tabs) **never stops recognition**. Captions continue uninterrupted in **Standalone Mode** inside the **Side Panel**; if multiple Zoom Web tabs are open, the overlay attaches only to the currently active Zoom Web tab.

---

## 10. Flow 8 — Low-Confidence Rejection & Error Recovery Journeys (`UX-09`, `UX-11`)

```mermaid
flowchart LR
    A["Frame Sampled"] --> B{"Local Runtime Reachable?"}
    B -- "No" --> C["Runtime Offline Card + Retry (Start Disabled)"]
    B -- "Yes" --> D{"Hands Detected?"}
    D -- "No" --> E["Status: Ready - show hands in frame"]
    D -- "Yes" --> F["Status: Recognizing... (Temporal Smoothing)"]
    F --> G{"Stable & Confidence >= Threshold?"}
    G -- "No" --> H["Transient Pill: Sign not recognized (No Caption / Translation / TTS)"]
    G -- "Yes" --> I{"Target Language == en?"}
    I -- "Yes" --> J["Render English Gloss Immediately (No Translation Call)"]
    I -- "No" --> K["Render English Gloss + Translating... (Async)"]
    K --> L{"Async Translation Succeeded?"}
    L -- "Yes" --> M["Render Translated Script + Bilingual Gloss (+ TTS if Enabled)"]
    L -- "No" --> N["Retain English Gloss + Fallback Notice (Skip Auto-TTS; Manual Replay English)"]
```

| Error / Non-Happy Scenario | User-Visible Behavior | Recovery Action |
| --- | --- | --- |
| **Low-Confidence / Unknown Sign** | Transient pill `"Sign not recognized — check Supported Vocabulary"` in status bar. Never modifies **Active Caption** or **Session Caption Feed**; never calls translation or TTS (`UX-09.1`). | Auto-clears on hand rest or next accepted sign; link opens **Supported Vocabulary**. |
| **Translation Timeout / Error** | Accepted English **Sign Gloss** remains visible with `"Translation unavailable — showing English"`. Auto-TTS skipped; manual `Replay (English)` remains available (`UX-08.5`, `UX-09.3`). | **Retry** action on fallback notice; recognition continues uninterrupted. |
| **Mid-Session Model Switch Failure** | Inline error banner explaining adapter load failure; zero fabricated predictions (`UX-04.4`). | **Retry** or continue on previous healthy adapter / `Paused`. |
| **Local Runtime Offline** | `RecoveryStateCard` (`"Local recognition runtime not connected"`); **Start Recognition** disabled (`UX-09.4`). | **Retry Connection** button. |
| **Model Checkpoint Unavailable** | Language option stays visible in disabled state with explicit reason (`UX-04.2`). | **Refresh Models** button. |
| **Camera Permission Denied** | Inline Chrome extension camera-permission steps (`UX-02.1`, `UX-09.4`). | **Retry Permission** or **Continue Without Camera**. |
| **Camera Busy / Disconnected** | Inline alert `"Camera is unavailable or in use by another app"` (`UX-09.4`). | **Switch Camera** dropdown + **Retry**. |
| **Zoom Overlay Blocked / Pre-Existing Tab** | Non-blocking Side Panel banner (`"Zoom overlay unavailable on this tab — captions continue in the Side Panel"`, noting tab reload if Zoom was open before extension load). Recognition never stops (`UX-11.5`). | **Retry Overlay** button or reload Zoom tab. |
| **User Manually Hides Overlay** | Overlay hides immediately and stays hidden for the session (`UX-11.4`). | Explicit **Show In-Page Caption Overlay** toggle or `Alt+Shift+C`. |

---

## 11. Flow 9 — Privacy Controls, Data Reset & Demo Operator Diagnostics (`UX-10`, `UX-12.6`)

### Privacy & Data Reset
1. Clicking the **Data-Flow Indicator** opens the revisitable privacy summary reflecting the exact runtime boundary (§3.3 of [UX_REQUIREMENTS.md](./UX_REQUIREMENTS.md)).
2. Inside **Settings → Privacy & Data** (accessible mid-session without interrupting recognition):
   - **Clear Caption Feed:** Wipes **Active Caption** and **Session Caption Feed** from memory immediately.
   - **Reset Preferences & Local Data:** Prompts confirmation (`ResetConfirmDialog`), stops any active session and releases camera tracks, clears `chrome.storage.local`, deletes synced backend preferences when sync is configured (reporting clearly if remote deletion fails while local reset succeeded), and returns to Onboarding Step 1.

### Demo Operator Diagnostics & Session-Only Threshold Override
1. **Demo Operator** expands **Settings → Demo & Diagnostics** (collapsed by default; never interrupts recognition).
2. Inspects live read-only model metadata (`model_id`, `model_version`, validation status, validated sign count) and measured latency telemetry (`recognition_ms`, `translation_ms`, last confidence, **Calibrated Threshold**). Shows `Unavailable` when disconnected; never captures, stores, or transmits raw video/frames for diagnostics.
3. Optionally adjusts the **Session Threshold Override** slider within safe model bounds:
   - Displays an **`Override Active`** badge in Diagnostics and the Side Panel header.
   - Ephemeral in memory only—never persisted, never alters model weights or calibrated defaults, never framed as improving model accuracy.
   - Clicking **Reset to calibrated default** (or stopping/closing the session or switching models) immediately restores the **Calibrated Threshold**.

---

## 12. References

- [Product Requirements Document](./PRD.md)
- [UX Requirements](./UX_REQUIREMENTS.md)
- [Domain & UX Glossary](../02-architecture/GLOSSARY.md)
- [ADR-0001: Local Webcam & Side Panel Architecture](../02-architecture/adr/0001-local-webcam-and-side-panel-ux.md)
- [Frontend Design Specification](../03-technical/FRONTEND_DESIGN_SPEC.md)
- [UI Component Inventory](../03-technical/UI_COMPONENT_INVENTORY.md)
