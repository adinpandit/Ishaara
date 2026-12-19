# Ishaara Frontend Design Specification

- **Purpose:** Define the technical frontend architecture, Chrome Manifest V3 surface boundaries, camera ownership and cleanup lifecycle, async recognition/translation/TTS pipelines, Shadow-DOM Zoom Web overlay, accessibility engineering, and cross-document alignment notes for the Ishaara extension.
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Documentation Index](../README.md) | [Team Handoff](../TEAM_HANDOFF.md) | [PRD](../01-product/PRD.md) | [User Flows](../01-product/USER_FLOWS.md) | [UX Requirements](../01-product/UX_REQUIREMENTS.md) | [TRD](../02-architecture/TRD.md) | [Glossary](../02-architecture/GLOSSARY.md) | [ADR-0001](../02-architecture/adr/0001-local-webcam-and-side-panel-ux.md) | [API Specification](./API_SPECIFICATION.md) | [Recognition Runtime API](./RECOGNITION_RUNTIME_API.md) | [Database Schema](./DATABASE_SCHEMA.md) | [File Structure](./FILE_STRUCTURE.md) | [UI Component Inventory](./UI_COMPONENT_INVENTORY.md)

> **Design provenance:** Technical specification realizing finalized UX decisions Q1–Q17 and post-review product decisions (`2026-12-19`). Product-level behavioral and accessibility acceptance criteria live canonically in [UX_REQUIREMENTS.md](../01-product/UX_REQUIREMENTS.md) (`UX-01`–`UX-12`).

---

## 1. Extension Surface Architecture (Chrome Manifest V3)

Ishaara is built with **Chrome Manifest V3, React, TypeScript, and Vite** ([TRD.md](../02-architecture/TRD.md)) across four runtime contexts:

| MV3 Context | Planned Path | Role & Strict Boundaries |
| --- | --- | --- |
| **Popup** | `extension/src/popup/` | Lightweight status card (`340px` target width), direct `chrome.sidePanel.open()` launcher, active-session **Pause/Resume**, **Stop & Release Camera**, **In-Page Caption Overlay** toggle, and Settings shortcut (`UX-03.1`). Never acquires `getUserMedia` or hosts configuration forms. |
| **Side Panel** | `extension/src/sidepanel/` | Primary persistent workspace (`>= 320px` width). **Sole runtime owner of the Local Webcam `MediaStream`**. Hosts onboarding, camera controls, language pickers, **Active Caption**, **Session Caption Feed**, TTS controller, **Supported Vocabulary** drawer, Settings Drawer, and **Standalone Mode** (`UX-03.2`). |
| **Zoom Content Script** | `extension/src/content/` (`zoom-content.ts`, `caption-overlay.tsx`) | Statically declared in `manifest.json` for `https://*.zoom.us/*` only. Mounts an isolated Shadow-DOM **In-Page Caption Overlay** (`UX-03.3`, `UX-11`). Never accesses Zoom's video elements or camera streams. |
| **Background Service Worker** | `extension/src/background/service-worker.ts` | Routes cross-context commands, persists volatile session state in `chrome.storage.session`, owns the Chrome toolbar badge (`ON` / `PAUSED` / cleared), tracks active Zoom Web tab transitions, handles Chrome `commands` shortcuts, and enforces deterministic session teardown when the Side Panel port disconnects. |

> **Alignment note with [FILE_STRUCTURE.md](./FILE_STRUCTURE.md):** [FILE_STRUCTURE.md](./FILE_STRUCTURE.md) has been reconciled to reflect `extension/src/sidepanel/` (`sidepanel.html`) and the inline 4-section Settings Drawer per [ADR-0001](../02-architecture/adr/0001-local-webcam-and-side-panel-ux.md). The existing `0 B` `extension/src/options/Options.tsx` scaffold remains on disk until removed during Phase 3 implementation.

### Least-Privilege Manifest Permissions
- **Permissions:** `sidePanel`, `storage` (grants `chrome.storage.local` and `chrome.storage.session`).
  - *Why not `activeTab` or broad `tabs`?* `activeTab` only grants temporary permission on explicit toolbar invocation and cannot observe tab switches passively (`chrome.tabs.onActivated` / `onUpdated`). Meanwhile, declaring `host_permissions: ["https://*.zoom.us/*"]` already allows Chrome to expose `tab.url` **exclusively** for Zoom Web tabs in `chrome.tabs` events without requesting the broad `tabs` permission (preserving least privilege across all non-Zoom tabs).
- **Host Permissions:** Strictly scoped to:
  1. `https://*.zoom.us/*` (Zoom Web tab detection and static caption-overlay content script),
  2. Configured local recognition runtime loopback origin (`http://127.0.0.1:*` / `http://localhost:*`), and
  3. Configured Ishaara FastAPI backend origin.
  - Never request `<all_urls>`.
- **Commands:** Manifest `commands` declares the 4 Zoom-safe shortcuts (`Alt+Shift+P`, `Alt+Shift+S`, `Alt+Shift+M`, `Alt+Shift+C`; see §7).
- **Secrets Policy:** Zero provider API keys (such as `SARVAM_API_KEY`) ever exist in extension code, build output, or `chrome.storage`.

---

## 2. Inter-Context Messaging, User-Gesture Rules & Service Worker Ephemerality

### Critical MV3 User-Gesture & Deep-Link Contract
- **Direct `chrome.sidePanel.open()` from Popup:** In Chrome MV3, `chrome.sidePanel.open({ windowId })` **must be invoked directly inside the Popup's click event handler** to preserve the browser user-gesture token. Never proxy `sidePanel.open()` asynchronously through a `Popup → Service Worker` message hop.
- **Popup → Settings Deep-Link:** When the user clicks **Settings** inside the Popup:
  1. Write a transient navigation intent `{ pendingView: 'settings', requestedAt: Date.now() }` into `chrome.storage.session` (or send directly if the Side Panel port is already connected).
  2. Immediately call `chrome.sidePanel.open({ windowId })` in the same user-gesture handler.
  3. On mount (or on `chrome.storage.session.onChanged`), `SidePanelApp` consumes and clears `pendingView` and opens the Settings Drawer.

### Service Worker Ephemerality & `chrome.storage.session`
Chrome MV3 Service Workers are ephemeral and may terminate after idle periods or reload during extension updates.
- Store volatile cross-context session metadata (`sessionStatus`, `activeLanguages`, `dataFlowState`, `overlayManuallyHiddenThisSession`, `activeZoomTabId`, `pendingView`) in **`chrome.storage.session`** (ephemeral in-memory browser session storage cleared automatically on browser close—never written to disk and never containing caption history or video frames).
- **Side Panel Port Reconnection:** While open, the Side Panel maintains a long-lived port (`chrome.runtime.connect({ name: 'ishaara-sidepanel' })`). If Chrome restarts the Service Worker while the Side Panel remains visibly open, the Side Panel's `port.onDisconnect` handler detects that the workspace is *not* unloading (`!isUnloading`), immediately reconnects the port, and pushes a fresh `SIDEPANEL_STATE_SYNC` snapshot so the toolbar badge, Popup, and Zoom Overlay remain accurate without dropping the active local webcam stream.

### Typed Messaging Topology (`extension/src/types/index.ts`)
```text
Popup ──(direct chrome.sidePanel.open in click handler)──► Side Panel (Sole Camera Owner)
  │                                                           ▲
  │ queries chrome.storage.session + dispatches commands      │ long-lived port: "ishaara-sidepanel"
  ▼                                                           ▼
Background Service Worker (chrome.storage.session + Toolbar Badge + Commands + Router)
  │
  └──► Active Zoom Web Tab Content Script (https://*.zoom.us/*)
         receives: ACTIVE_CAPTION_UPDATE | STATUS_UPDATE | STYLE_SYNC | OVERLAY_VISIBILITY | SESSION_STOPPED
         sends:    OVERLAY_PAUSE | OVERLAY_RESUME | OVERLAY_STOP | OVERLAY_HIDE | OVERLAY_MOUNT_ERROR
```

---

## 3. Explicit Camera Ownership, Lifecycle & MediaStreamTrack Cleanup

### Ownership Boundary & MV3 Verification Gate
- **Single Camera Owner (MVP):** Exclusively the **Side Panel** document calls `navigator.mediaDevices.getUserMedia` and holds references to the active `MediaStream` and its `MediaStreamTrack`s. Neither the Popup, Service Worker, Zoom Content Script, nor any Offscreen Document acquires or clones a camera stream during recognition.
- **No Implicit Cross-Context Release Assumption:** Closing a Chrome Side Panel **must never be assumed** to automatically release a `MediaStream` owned by another MV3 context (such as an offscreen document or separate tab). If a future phase ever moves capture outside the Side Panel, the Service Worker's `port.onDisconnect` handler must explicitly terminate that owning context so hardware tracks always release when the workspace closes.
- **Chrome MV3 Permission-Prompt Verification Gate (Phase 3 Mandatory Check):** Because Chrome behavior varies across versions on whether first-time `getUserMedia()` renders a camera permission prompt directly inside a Side Panel for a newly installed `chrome-extension://<id>` origin, Phase 3 must validate inline prompting on target Chrome versions.
  - **Approved Fallback if Inline Prompt is Suppressed:** Open a one-time extension permission helper page (`extension/permission-helper.html` or equivalent route) **strictly to request and persist camera permission for the extension origin**, immediately call `track.stop()` on any test stream in that helper page, close the helper tab, and return control to the **Side Panel**, which remains the **sole runtime `MediaStream` owner**.

### Deterministic Multi-Layer Cleanup Protocol
Closing the workspace, stopping recognition, navigating, or encountering hardware/lifecycle events must deterministically stop recognition and turn off the webcam hardware LED:

1. **Explicit User Stop (Side Panel, Popup, In-Page Caption Overlay, or `Alt+Shift+S`):**
   - Stop frame-sampling timer (`clearInterval` / `cancelAnimationFrame`) and abort in-flight recognition `AbortController` requests.
   - Iterate `stream.getTracks()` and call `track.stop()` on every `MediaStreamTrack`; detach `<video>.srcObject = null` and drop stream references.
   - Reset any active **Session Threshold Override** in memory; abort TTS audio and clear the bounded TTS queue.
   - Notify local recognition runtime to end any active runtime session handle.
   - Broadcast `SESSION_ENDED` to Service Worker → updates `chrome.storage.session`, clears toolbar badge (`""`), and sends `SESSION_STOPPED` to the active Zoom Web tab.
   - If the Popup or Overlay sends `CMD_STOP_AND_RELEASE_CAMERA` while the Side Panel port is unexpectedly missing/crashed, the Service Worker immediately runs fallback cleanup (clears badge, clears `chrome.storage.session` active state, notifies Zoom Web overlay, and requests local runtime session teardown).
2. **Side Panel Close / Unload / Navigation (`pagehide` & `beforeunload`):**
   - Set `isUnloading = true`, synchronously stop frame sampling and call `track.stop()` on all active `MediaStreamTrack`s, clear in-memory `SessionCaptionFeed`, and post a best-effort cleanup message.
3. **Authoritative Service Worker Port Disconnect (`port.onDisconnect`):**
   - When Chrome closes, navigates, or crashes the Side Panel, `port.onDisconnect` fires reliably in the Service Worker, which immediately:
     - marks session `stopped` in `chrome.storage.session`,
     - clears the Chrome toolbar badge (`chrome.action.setBadgeText({ text: '' })`),
     - sends `SESSION_STOPPED` to any active Zoom Web tab content script, and
     - sends a best-effort stop request to the local recognition runtime if a runtime session ID was recorded.
4. **Hardware / OS Track Interruption (`track.onended`):**
   - Listen to `videoTrack.addEventListener('ended', ...)` to handle webcam unplugging or OS permission revocation; immediately stop sampling, clear badge, and transition to `Camera Busy / Disconnected` recovery state.
5. **Pause vs Stop (`UX-06.2`):**
   - **Pause** halts frame sampling and inference immediately while keeping `MediaStream` warm (toolbar badge `PAUSED`); **Stop** executes full track release above (LED off).

---

## 4. Recognition, Asynchronous Translation & TTS Pipelines

### 4.1 Video Capture & Display-Only Mirroring (`UX-06.1`)
- Preview `<video>` defaults to CSS `transform: scaleX(-1)` (**display-only mirror toggle**).
- Hidden frame-extraction `<canvas>` always captures the **unmirrored native frame orientation** (or exact orientation declared by the active model adapter's metadata), preserving ASL/ISL handedness.
- Raw video frames are sent **only** to the local recognition runtime (`recognition/runtime/inference_server.py`) and are never sent to `/api/v1/translations`, AWS Lambda, DynamoDB, or diagnostics.

### 4.2 Metadata-Driven Model Selection & Failure Recovery (`UX-04`)
- Queries live model metadata (`GET /api/v1/models` and local runtime readiness) on startup and **Refresh**.
- Renders `ISL` and `ASL` statuses strictly from validated metadata (`validated`, `experimental`, `loading`, `unavailable`/`disabled`) and populates **Supported Vocabulary** solely from the active adapter's validated `supported_labels()` list. Zero hardcoded vocabulary counts or unvalidated availability flags are permitted.
- **Mid-Session Switch Failure:** If switching `ISL ↔ ASL` fails or times out, abort reload, show an inline error banner with **Retry**, revert to the previous healthy adapter if still loaded (or enter `Paused`), and never fabricate predictions.

### 4.3 Recognition State Machine & Rejection Invariants (`UX-09`)
- Enforces the canonical state matrix and transition rules in [UX_REQUIREMENTS.md](../01-product/UX_REQUIREMENTS.md) §3.1–§3.2.
- **Rejected Predictions** (`is_accepted: false` or below active operating threshold) render strictly as a transient `"Sign not recognized"` status pill—never altering **Active Caption**, never appending to **Session Caption Feed**, never calling `/api/v1/translations`, and never triggering TTS.

### 4.4 Asynchronous Non-Blocking Caption Translation & `captions_enabled` (`UX-05`, `UX-07`)
- **English (`en`) Target Language:** Normalized **Sign Gloss** renders immediately with **zero** translation API request.
- **Hindi (`hi`) & Marathi (`mr`) Target Languages:**
  1. Assign a unique client `caption_id`. If `captions_enabled === true`, immediately render the normalized English **Sign Gloss** in `ActiveCaptionCard` and `SessionCaptionFeed` with `translationStatus: "pending"` (`"Translating…"` shimmer).
  2. Dispatch `POST /api/v1/translations` **asynchronously** with a bounded timeout—**never blocking** ongoing frame sampling, subsequent recognition events, or UI updates.
  3. On success: update the matching `caption_id` if still present in the active session (guarding against cleared feeds or session resets) and pass translated text to TTS if `speech_enabled === true`.
  4. On timeout/error: set `translationStatus: "failed"`, retain the accepted English **Sign Gloss** with `"Translation unavailable — showing English"` and a **Retry** action (`UX-09.3`), and **skip automatic TTS** (`UX-08.5`).
- **`captions_enabled === false` (`UX-07.4`):** Hide visible captions in Side Panel and Zoom Overlay and do **not** append new entries to `SessionCaptionFeed`. Recognition continues normally; if `speech_enabled === true`, accepted predictions still run async translation (for `hi`/`mr`) and feed the TTS queue directly without rendering or storing hidden caption history.

### 4.5 Session-Only Confidence Threshold Override (`UX-12.6`)
- Defaults to the active model's **Calibrated Threshold** from live runtime/backend config (never hardcoded in UI).
- Optional Demo Operator slider inside **Settings → Demo & Diagnostics** (collapsed by default), clamped safely within model-defined operating bounds (e.g., `0.50–0.95`).
- Stored **exclusively in ephemeral Side Panel React state**: automatically resets on **Stop**, **Side Panel close**, or **`ISL ↔ ASL` model switch**; never written to `chrome.storage.local` or `PUT /api/v1/preferences`; never modifies model weights or calibrated defaults; clearly badged (`Override Active`) with a one-click reset; and framed strictly as adjusting the acceptance/rejection operating point (never "improving model accuracy").

### 4.6 Text-to-Speech (TTS) Engine & Runtime-Accurate Data-Flow State (`UX-08`, `UX-10.2`)
- **Default:** `speech_enabled: false`.
- **Bounded FIFO Queue:** `maxQueueLength = 2` pending captions for auto-speak; drops the oldest unplayed queued item on overflow. Manual **Replay** or **Stop / Mute** immediately aborts active audio (`audio.pause()`, `speechSynthesis.cancel()`) and clears the queue.
- **Provider Chain:** Backend Sarvam TTS (primary) → Chrome `window.speechSynthesis` fallback (`"Using browser voice"`) → non-blocking `"Speech unavailable for [Language] — captions remain active"`. Catch `NotAllowedError` on `HTMLAudioElement.play()` to show `"Tap to unlock audio"`.
- **Translation Failure Rule (`UX-08.5`):** Never auto-speak fallback English gloss when `output_language` is `hi` or `mr`; expose manual `Replay (English)` clearly labeled as English.
- **Data-Flow Indicator State Calculation:** Implements the deterministic truth table in [UX_REQUIREMENTS.md](../01-product/UX_REQUIREMENTS.md) §3.3 using **actual active runtime service flags** (`sessionStatus`, `cloudTranslationActive`, `activeTtsProvider: 'sarvam' | 'web-speech' | 'none'`). When `activeTtsProvider === 'web-speech'`, `cloudTtsActive` is strictly `false` so browser-only TTS is never labeled as a cloud request.

---

## 5. Zoom Web Shadow-DOM Overlay & Standalone Fallback (`UX-11`)

- **Active-Tab Detection & Multi-Zoom-Tab Targeting:** Service Worker tracks `chrome.tabs.onActivated` and `chrome.tabs.onUpdated` using `host_permissions: ["https://*.zoom.us/*"]`. When multiple `*.zoom.us` tabs are open, the overlay attaches **only to the currently active Zoom Web tab**; switching away hides/detaches the overlay on the backgrounded tab without interrupting recognition. Non-Zoom tabs run cleanly in **Standalone Mode**.
- **Shadow DOM Mount:** `zoom-content.ts` mounts `<div id="ishaara-caption-root">` on `document.documentElement` with `attachShadow({ mode: 'open' })` and scoped CSS tokens (WCAG AAA contrast, zero interference with Zoom Web's styles or controls). Container uses `pointer-events: none`; only the caption card uses `pointer-events: auto`.
- **Safe Positioning & Controls:** Defaults above Zoom's bottom toolbar (`bottom: 88px`), supports clamped mouse drag and keyboard-accessible **Top / Bottom** snap persisted locally (`overlay_position`), and provides **Pause/Resume**, **Stop & Release Camera**, and **Hide Overlay**.
- **Manual Hide Persistence:** Setting `overlayManuallyHiddenThisSession = true` in `chrome.storage.session` keeps the overlay hidden for the remainder of the session until explicitly re-enabled from Side Panel, Popup, or `Alt+Shift+C`.
- **Pre-Existing Zoom Tabs & Injection Failure Fallback:** Static manifest `content_scripts` do not retroactively inject into Zoom Web tabs already open before extension install/reload. In MVP, avoid adding broad `scripting` permission solely for retroactive injection: if `chrome.tabs.sendMessage` returns no receiving content script (or DOM/CSP blocks mounting), **never stop recognition**—display a calm Side Panel fallback banner (`"Zoom overlay unavailable on this tab — reload Zoom tab or continue with Side Panel captions"`) with a **Retry Overlay** action.

---

## 6. Preferences Persistence, Sync & Reset Behavior

### Local Storage Schema (`chrome.storage.local`)
| Key | Type | Default | Synced to Backend? |
| --- | --- | --- | --- |
| `onboarding_completed` | `boolean` | `false` | Local only |
| `input_sign_language` | `'ISL' \| 'ASL' \| null` | `null` (resolves to first available validated/experimental model from metadata) | Yes (when non-null & sync enabled) |
| `output_language` | `'en' \| 'hi' \| 'mr'` | `'en'` | Yes (when sync enabled) |
| `captions_enabled` | `boolean` | `true` | Yes (when sync enabled) |
| `speech_enabled` | `boolean` | `false` | Yes (when sync enabled) |
| `theme` | `'system' \| 'light' \| 'dark' \| 'high-contrast'` | `'system'` | Yes (when sync enabled; reconciled in API spec) |
| `caption_size` | `'sm' \| 'md' \| 'lg' \| 'xl'` | `'md'` | Local only (MVP) |
| `show_bilingual_gloss` | `boolean` | `true` | Local only |
| `show_confidence` | `boolean` | `true` | Local only |
| `mirror_preview` | `boolean` | `true` | Local only |
| `show_landmarks` | `boolean` | `false` | Local only |
| `tts_rate` | `0.85 \| 1 \| 1.25` | `1` | Local only |
| `tts_volume` | `number` (`0–1`) | `1` | Local only |
| `sr_announce_captions` | `boolean` | `true` | Local only |
| `overlay_position` | `{ snap: 'bottom' \| 'top'; xOffset?: number; yOffset?: number }` | `{ snap: 'bottom' }` | Local only |

> **Strict Persistence Guards:**
> - Never store raw video/frames, session caption history, or Demo Operator **Session Threshold Override** in `chrome.storage.local` or `chrome.storage.session`.
> - When syncing preferences via `PUT /api/v1/preferences`, the frontend **must omit (never overwrite)** `confidence_threshold` with any Demo Operator **Session Threshold Override** so calibrated defaults remain untouched.

### Reset Preferences & Local Data Flow (`UX-10.4`)
1. Execute full Stop & Release Camera cleanup (§3).
2. Clear in-memory `ActiveCaption` and `SessionCaptionFeed`, and clear volatile `chrome.storage.session` keys.
3. Clear all Ishaara keys from `chrome.storage.local`.
4. **When backend sync is configured:** Invoke backend preference deletion/reset. If remote deletion fails while local reset succeeded, show an explicit non-blocking warning with **Retry Remote Reset** rather than claiming full remote deletion.
5. Route Side Panel to Onboarding Step 1.

---

## 7. Design System, Typography & Accessibility Implementation (`UX-12`)

- **Themes & Contrast Tokens:** CSS custom properties driven by `data-theme="light" | "dark" | "high-contrast"` (resolved from `prefers-color-scheme` for `system`). Enforces WCAG 2.1 AA (`>= 4.5:1` text, `>= 3:1` controls/focus rings) globally and **WCAG AAA (`>= 7:1`)** on live captions.
- **Typography & Devanagari Support:** Caption stack `'Noto Sans Devanagari', 'Kohinoor Devanagari', system-ui, -apple-system, sans-serif`; dynamic `lang="en" | "hi" | "mr"` on every caption node; size scale `sm` (`1rem`), `md` (`1.25rem`), `lg` (`1.5rem`), `xl` (`1.875rem`) with `line-height >= 1.5`.
- **Responsive & Hit-Target Layout:** Popup `340px` (`320–380px` safe); Side Panel fluid stack down to `320px` at `200%` text scaling with zero horizontal scroll; Zoom Overlay `max-width: min(680px, 85vw)` with `overflow-wrap: break-word`; hit targets `>= 40×40px` (`44×44px` on Start/Pause/Stop).
- **Shortcuts & Conflict Handling:** Manifest `commands` (`Alt+Shift+P/S/M/C`). Settings queries `chrome.commands.getAll()` to surface live keybindings and displays `"Not assigned (conflict or unbound)"` with guidance to `chrome://extensions/shortcuts` whenever Chrome cannot bind a shortcut.
- **Calm `aria-live` & Reduced Motion:** Separate polite (`aria-live="polite" aria-atomic="true"`) and assertive (`aria-live="assertive"`) regions implementing `UX-12.3` (including TTS duplicate-speech guard and independent toggle); `@media (prefers-reduced-motion: reduce)` disables all shimmer/pulse animations.

---

## 8. Security & Privacy Controls (Frontend Boundary)

Following OWASP ASVS / project security guidance:
- **XSS Prevention:** Render all model glosses, translated captions, and error strings strictly as plain React text nodes (never `dangerouslySetInnerHTML` or `innerHTML`, especially inside the Zoom Web Shadow DOM).
- **Runtime Payload Validation:** Validate all local runtime and FastAPI responses against strict TypeScript runtime schemas before rendering.
- **Zero Sensitive Diagnostics:** Telemetry displays only live aggregate metrics (`latency_ms`, `model_id`, `confidence`, `status`)—never raw frames, base64 images, or PII.
- **Local Runtime Boundary:** Restrict local recognition runtime communication to loopback origins (`127.0.0.1` / `localhost`) and never expose raw stack traces in UI error states.

---

## 9. Reconciled Cross-Document Contracts & Remaining Alignment Notes

All six cross-document contract gaps identified during UX design were reconciled on `2026-12-19`:

| # | Contract Area | Reconciliation Status (`2026-12-19`) | Authoritative Handling |
| --- | --- | --- | --- |
| **1** | **Confidence threshold default** | **Reconciled** | Per-model `calibrated_threshold` in `recognition/<lang>/model_config.yaml` (exposed via `/models` & local runtime) is authoritative; `.env.example` `0.75` is global fallback only; Demo Operator overrides remain strictly session-only and are never sent to `PUT /api/v1/preferences`. |
| **2** | **Session language field** | **Reconciled** | Standardized on `input_sign_language` across [API_SPECIFICATION.md](./API_SPECIFICATION.md) and [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md) (`IshaaraSessions`). |
| **3** | **`theme` preference field** | **Reconciled** | Added optional `theme` (`system` / `light` / `dark` / `high-contrast`, default `system`) to `GET`/`PUT /api/v1/preferences`; UI-only settings stay in `chrome.storage.local` for MVP. |
| **4** | **Optional `DATABASE_URL` (PostgreSQL)** | **Reconciled** | Explicitly out of scope for MVP; retained in `.env.example` solely as a documented unused optional placeholder. |
| **5** | **Extension `sidepanel/` vs `options/` layout** | **Reconciled** | [FILE_STRUCTURE.md](./FILE_STRUCTURE.md) updated to `extension/src/sidepanel/`; existing `0 B` `extension/src/options/Options.tsx` scaffold will be removed during Phase 3. |
| **6** | **Backend TTS, Preference Reset & Local Runtime contracts** | **Reconciled** | `POST /api/v1/tts` and `DELETE /api/v1/preferences` added to [API_SPECIFICATION.md](./API_SPECIFICATION.md); dedicated local runtime (`127.0.0.1:8001`) specified in [RECOGNITION_RUNTIME_API.md](./RECOGNITION_RUNTIME_API.md). |

---

## 10. References

- [Product Requirements Document](../01-product/PRD.md)
- [User Flows](../01-product/USER_FLOWS.md)
- [UX Requirements](../01-product/UX_REQUIREMENTS.md)
- [Technical Requirements Document](../02-architecture/TRD.md)
- [ADR-0001: Local Webcam & Side Panel Architecture](../02-architecture/adr/0001-local-webcam-and-side-panel-ux.md)
- [API Specification](./API_SPECIFICATION.md)
- [Database Schema](./DATABASE_SCHEMA.md)
- [File Structure](./FILE_STRUCTURE.md)
- [UI Component Inventory](./UI_COMPONENT_INVENTORY.md)
