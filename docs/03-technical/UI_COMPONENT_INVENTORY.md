# Ishaara UI Component Inventory

- **Purpose:** Catalog every UI component across Ishaara's Popup, Side Panel, Settings Drawer, and Zoom Web In-Page Caption Overlay with responsibilities, authoritative data sources, state coverage, accessibility rules, and requirement traceability.
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Documentation Index](../README.md) | [PRD](../01-product/PRD.md) | [User Flows](../01-product/USER_FLOWS.md) | [UX Requirements](../01-product/UX_REQUIREMENTS.md) | [Glossary](../02-architecture/GLOSSARY.md) | [Frontend Design Spec](./FRONTEND_DESIGN_SPEC.md) | [File Structure](./FILE_STRUCTURE.md)

> **Design provenance:** Component catalog aligned with finalized UX decisions Q1–Q17 and post-review product decisions (`2026-12-19`). Acceptance criteria referenced via `UX-01`–`UX-12` live canonically in [UX_REQUIREMENTS.md](../01-product/UX_REQUIREMENTS.md).

---

## 1. Component Organization Rules

- Group components by extension surface (`popup/`, `sidepanel/`, `content/`) with shared accessible primitives under `extension/src/components/`.
- Every interactive component must satisfy `UX-12` (WCAG 2.1 AA contrast, `>= 7:1` AAA on live captions, `>= 3:1` focus rings, `>= 40×40px` hit targets / `44×44px` on primary Start/Pause/Stop controls, keyboard operability, and `prefers-reduced-motion`).
- No component may hardcode model availability, **Supported Vocabulary** labels, or **Calibrated Threshold** defaults.

---

## 2. Shared Primitives (`extension/src/components/`)

| Component | Responsibility | Data Source | Required States | Accessibility & Privacy Rules |
| --- | --- | --- | --- | --- |
| **`StatusPill`** | Displays live recognition or connection status (`Idle`, `Ready`, `Recognizing…`, `Paused`, `Sign not recognized`, `Runtime Offline`, `Camera Error`). | Ephemeral session state / `chrome.storage.session` snapshot | Default, Active, Warning, Error, Low-Confidence Transient | Icon + text label (never color-only); disables pulse under `prefers-reduced-motion`. |
| **`DataFlowIndicator`** | Clickable pill reflecting actual active services per [UX_REQUIREMENTS.md](../01-product/UX_REQUIREMENTS.md) §3.3. | Runtime service state (`sessionStatus`, active translation flag, active TTS provider) | Idle, Local-Only, Cloud-Text-Active, Browser-TTS-Local, Fallback-Local | Browser-only TTS never labeled cloud; `aria-expanded` button opening `PrivacySummaryPopover`. |
| **`PrivacySummaryPopover`** | Revisitable disclosure distinguishing local webcam/frame processing (zero upload/storage) from accepted text sent to backend/Sarvam for translation or cloud TTS. | Active runtime data-flow state | Open, Closed | `role="dialog"`, `Escape` closes and returns focus to `DataFlowIndicator`. |
| **`InlineAlertBanner`** | Non-blocking banner for translation fallback, model-switch failure, Zoom overlay fallback, or audio autoplay unlock. | Ephemeral error/fallback state | Info, Warning, Error | Critical errors routed to assertive region; non-blocking notices never fabricate predictions. |
| **`SegmentedControl`** | Accessible toggle group used for **Sign Language**, **Target Language**, Theme, and Caption Size pickers. | Parent props (`modelsMetadata` or `chrome.storage.local` preferences) | Default, Selected, Loading, Disabled | `role="radiogroup"` / `role="radio"`, arrow-key navigation, `>= 40px` height. |
| **`VisuallyHiddenLiveRegion`** | Manages calm screen-reader announcements separated from visual flicker (`UX-12.3`). | Accepted caption stream, critical errors, `sr_announce_captions`, `speech_enabled` | Enabled, Suppressed (TTS-guard) | Polite (`aria-live="polite" aria-atomic="true"`) for accepted captions; assertive (`aria-live="assertive"`) for critical errors/stop. |

---

## 3. Popup Surface (`extension/src/popup/`)

Strictly a lightweight status card, launcher, and active-session quick control (`340px` target width, `320–380px` safe; zero camera acquisition or configuration forms; `UX-03.1`).

| Component | Responsibility | Data Source | Required States | Accessibility & Notes |
| --- | --- | --- | --- | --- |
| **`PopupApp`** | Root container for the Chrome toolbar popover; reads live snapshot and theme. | `chrome.storage.session` snapshot + `chrome.storage.local` (`theme`) | Loading, Idle, Active, Paused, Error | Single-column layout, zero horizontal scroll, synced theme. |
| **`PopupStatusCard`** | Shows brand header, `StatusPill`, compact `DataFlowIndicator`, and tab context (`Zoom Web detected` vs `Standalone Mode`). | `chrome.storage.session` (`sessionStatus`, `dataFlowState`, `activeZoomTabId`) | Idle, Active, Paused, Offline, Camera Error | High-contrast text + icon; unambiguous active hardware badge. |
| **`PopupLanguageSummary`** | Read-only summary of configured `Sign Language → Target Language` pair. | `chrome.storage.local` + `chrome.storage.session` model status | Ready, Experimental, Unavailable | Read-only; directs configuration edits to Side Panel. |
| **`PopupQuickActions`** | **Open Ishaara Workspace** (calls `chrome.sidePanel.open()` directly in click handler), active-session **Pause / Resume**, **Stop & Release Camera**, **Show / Hide In-Page Caption Overlay** (active `*.zoom.us` tab only), and **Settings** deep-link (`chrome.storage.session.pendingView` + `sidePanel.open()`). | `chrome.storage.session` snapshot | Idle (launcher only), Active, Paused | Primary Stop/Pause targets `>= 44×44px`; Stop immediately triggers track cleanup via Side Panel / Service Worker fallback. |

---

## 4. Side Panel Surface (`extension/src/sidepanel/`)

Primary persistent workspace (`>= 320px` minimum width, `200%` text scaling safe) and sole runtime owner of the **Local Webcam** `MediaStream` (`UX-03.2`).

### 4.1 Shell & Onboarding
| Component | Responsibility | Data Source | Required States | Accessibility & Notes |
| --- | --- | --- | --- | --- |
| **`SidePanelApp`** | Root orchestrator: owns `MediaStream` lifecycle, long-lived `chrome.runtime.connect` port (with SW-restart reconnection), recognition/translation/TTS controllers, and routes between Onboarding and Main Workspace. | `chrome.storage.local`, `chrome.storage.session` (`pendingView`), local runtime, FastAPI backend | Onboarding, Workspace, Drawer Open | Registers `pagehide`/`beforeunload` track cleanup; consumes `pendingView`; never auto-starts inference on mount. |
| **`SidePanelHeader`** | Persistent top bar with mode badge (`Zoom Web` / `Standalone Mode`), live `DataFlowIndicator`, `Override Active` badge (only when Demo Override active), and **Settings** button. | `chrome.storage.session` (tab context), runtime data-flow state, ephemeral override state | Default, Override Active | Settings button remains interactive mid-session without interrupting recognition. |
| **`OnboardingFlow`** | 3-step inline first-run stepper (`Step 1 of 3`) inside Side Panel (`UX-02`). | `chrome.storage.local` (`onboarding_completed`) + local step state | Step 1, Step 2, Step 3 | Focus moves to step heading on advance; progress uses `aria-current="step"`. |
| **`OnboardingStepDisclosure`** | Step 1: Limited-vocabulary prototype notice + local video vs backend/Sarvam text privacy boundary + immediate Stop guarantee. | Static policy copy | Default | Clear bullets; Continue CTA `>= 44px` height. |
| **`OnboardingStepLanguages`** | Step 2: Select initial `ISL`/`ASL`, `English`/`हिन्दी (Hindi)`/`मराठी (Marathi)`, and initial `captions_enabled` / `speech_enabled` toggles. | Live model metadata (`GET /api/v1/models` + local runtime) + `chrome.storage.local` | Loading Metadata, Ready, No Models Available | Unavailable models shown disabled with reason; zero hardcoded counts. |
| **`OnboardingStepCamera`** | Step 3: Requests **Local Webcam** permission (`getUserMedia`, with MV3 helper-tab fallback if Chrome suppresses inline prompt), shows framing preview + camera selector on grant, or inline recovery / **Skip for now**. | `navigator.mediaDevices` (`getUserMedia`, `enumerateDevices`) | Prompt Ready, Granted Preview, Denied Recovery, Busy / No Camera | Finishing enters `Idle / Ready` without auto-starting inference. |

### 4.2 Camera & Recognition Controls
| Component | Responsibility | Data Source | Required States | Accessibility & Notes |
| --- | --- | --- | --- | --- |
| **`CameraPreviewCard`** | Collapsible `16:9` webcam container hosting `VideoViewport`, `FramingGuideOverlay`, `LandmarkCanvasOverlay`, `CameraToolbar`, or `CollapsedCameraBanner`. | Side Panel owned `MediaStream`, `chrome.storage.local` (`mirror_preview`, `show_landmarks`), session state | Idle, Active, Paused (dimmed), Collapsed, Error | Collapsing hides video while rendering `CollapsedCameraBanner`. |
| **`VideoViewport`** | Renders `<video autoPlay playsInline muted>` with display-only CSS mirroring (`scaleX(-1)`) while hidden capture canvas keeps unmirrored model-expected orientation. | Side Panel owned `MediaStream` + `mirror_preview` preference | Active, Paused, Empty | `aria-label="Local webcam preview"`; never exposed to Zoom Web. |
| **`FramingGuideOverlay`** | Subtle SVG/CSS upper-body/hand silhouette cue helping signers center hands. | Ephemeral hand-detection / idle state | Visible, Hidden | `aria-hidden="true"`; static transition under `prefers-reduced-motion`. |
| **`LandmarkCanvasOverlay`** | Optional hand/pose skeleton overlay drawn strictly when toggled on AND active runtime returns landmark coordinates. | Local recognition runtime landmark payload + `show_landmarks` preference | Hidden (default), Active, Unsupported (disabled) | `aria-hidden="true"`; toggle disabled with explanation if runtime omits landmarks. |
| **`CollapsedCameraBanner`** | Persistent compact banner displayed whenever the video preview is collapsed during an active or paused session (`"Camera Active — Preview Hidden"` + **Show Preview** button). | Session state + preview collapse state | Active-Hidden, Paused-Hidden | Clearly indicates camera remains active; Expand button `>= 40×40px`. |
| **`CameraToolbar`** | Preview controls: **Mirror Toggle**, **Camera Device Selector**, **Landmark Toggle**, and **Collapse / Expand Preview**. | `navigator.mediaDevices.enumerateDevices()` + `chrome.storage.local` | Enabled, No Permission, Single / Multi Device | All buttons `>= 40×40px` with `aria-pressed` / `aria-label`. |
| **`RecognitionControlBar`** | Primary controls: **Start Recognition** (Idle) or **Pause / Resume** + **Stop & Release Camera** (Active/Paused), **In-Page Caption Overlay Toggle** (active `*.zoom.us` tab only), and live `StatusPill`. | Ephemeral session state, runtime/model readiness, active Zoom tab context | Idle, Model Loading, Active, Paused, Disabled (Offline / No Model) | Primary Start/Pause/Stop buttons `>= 44×44px`; Start disabled with inline reason if offline or unvalidated. |

### 4.3 Language & Supported Vocabulary
| Component | Responsibility | Data Source | Required States | Accessibility & Notes |
| --- | --- | --- | --- | --- |
| **`LanguageSelectorGroup`** | Visually separates **Sign Language** (`ISL` / `ASL`) from **Target Language** (`English` / `हिन्दी (Hindi)` / `मराठी (Marathi)`) using `SegmentedControl` (`UX-04`, `UX-05`). | Live model metadata (`GET /api/v1/models` + local runtime) + `chrome.storage.local` | Ready, Switching Model, Switch Error, Partial / No Models | Distinct fieldsets/labels prevent confusing input sign language with output language. |
| **`SupportedVocabularyDrawer`** | Non-blocking collapsible searchable list of supported signs populated solely from the active adapter's validated label map (`UX-04.5`). | Active adapter `supported_labels()` metadata + local search query state | Closed, Open (Populated), Open (Filtered Empty), Unavailable | Opening or searching never pauses recognition; `Escape` closes; zero hardcoded fallback words. |

### 4.4 Live Captions & TTS
| Component | Responsibility | Data Source | Required States | Accessibility & Notes |
| --- | --- | --- | --- | --- |
| **`ActiveCaptionCard`** | Prominent card displaying latest **Accepted Prediction**: translated text (`>= 7:1` AAA), toggleable bilingual **Sign Gloss**, toggleable confidence badge, timestamp, `TranslationRetryAction` (on error), and **Replay** button (labeled `Replay (English)` on translation fallback). Hidden when `captions_enabled = false` (`UX-07.4`). | Ephemeral active `CaptionEntry` + `chrome.storage.local` (`captions_enabled`, `caption_size`, `show_bilingual_gloss`, `show_confidence`) | Hidden (`captions_enabled=false` notice), Empty, Translating, Translated, Translation Fallback, Settled | Dynamic `lang` (`en`/`hi`/`mr`); Devanagari-safe `line-height >= 1.5`; never overwritten by `"Sign not recognized"`. |
| **`SessionCaptionFeed`** | Scrollable newest-at-bottom chronological list of `CaptionFeedItem`s and `LanguageSwitchDivider`s with smart auto-scroll, `JumpToLatestPill`, and **Clear Feed** button. Hidden and not appended when `captions_enabled = false`. | Ephemeral in-memory `CaptionEntry[]` (cleared on Clear, Start New Session, or Close) | Hidden (`captions_enabled=false`), Empty, Populated, Scrolled Up | Strictly in-memory (zero persistence); silent cooldown deduplication; never appends rejected signs. |
| **`CaptionFeedItem`** | Individual accepted caption row with translated text, optional **Sign Gloss**, confidence, timestamp, fallback notice + `TranslationRetryAction`, and **Replay** button (`Replay (English)` when in fallback). | Ephemeral `CaptionEntry` + display preferences | Pending Translation, Resolved, Translation Fallback | Dynamic `lang`; Replay button `>= 40×40px`. |
| **`TranslationRetryAction`** | Inline button shown on a failed Hindi/Marathi caption entry to re-dispatch `POST /api/v1/translations` for that `caption_id`. | Ephemeral `CaptionEntry` (`translationStatus === 'failed'`) | Ready, Retrying | Keyboard-accessible button (`>= 40×40px`); never blocks live recognition. |
| **`JumpToLatestPill`** | Floating button shown inside `SessionCaptionFeed` whenever the user scrolls up to inspect earlier items, returning smoothly to the latest bottom entry. | Scroll position state (`autoScrollPaused`) | Hidden, Visible | Respects `prefers-reduced-motion` (instant scroll instead of smooth animation); `>= 40px` height. |
| **`LanguageSwitchDivider`** | Lightweight separator inserted into `SessionCaptionFeed` when the user switches **Sign Language** or **Target Language** mid-session. | Ephemeral feed event | Default | `role="separator"` with readable switch text. |
| **`TtsControlStrip`** | Audio bar with **Auto-Speak Toggle** (`speech_enabled`, off by default, cloud-text disclosure), **Stop / Mute Speaking**, speaking status / `"Using browser voice"` pill, and `"Tap to unlock audio"` prompt on autoplay block (`UX-08`). | `chrome.storage.local` (`speech_enabled`) + ephemeral TTS queue/provider state (`sarvam` / `web-speech` / `none`) | Off, Idle Ready, Speaking, Browser Fallback, Unavailable, Autoplay Blocked | Never delays or hides captions; Stop/Mute immediately aborts audio & clears max-2 queue. |

### 4.5 Settings Drawer (`extension/src/sidepanel/settings/`)
Accessible anytime from `SidePanelHeader` **without interrupting an active Recognition Session** (`UX-12.6`).

| Component | Responsibility | Data Source | Required States | Accessibility & Notes |
| --- | --- | --- | --- | --- |
| **`SettingsDrawer`** | Slide-over / expandable drawer containing the 4 collapsible settings sections with close button. | Local drawer open state + `chrome.storage.session` (`pendingView`) | Closed, Open | `Escape` closes and restores focus; fits `320px` Side Panel at `200%` text scaling with zero overflow. |
| **`AppearanceSettingsSection`** | Section 1: **Captions Enabled** (`captions_enabled`), Theme (`System` / `Light` / `Dark` / `High-Contrast`), Caption Size (`S` / `M` / `L` / `XL`), **Show Bilingual Sign Gloss**, **Show Confidence Score**. | `chrome.storage.local` + optional backend sync | Default | Live updates across Side Panel and In-Page Caption Overlay. |
| **`AudioAccessibilitySection`** | Section 2: TTS Auto-Speak, Speech Rate (`0.85x` / `1.0x` / `1.25x`), Volume, independent **Screen-Reader Live Caption Announcements** toggle, and live Keyboard Shortcuts list with `chrome://extensions/shortcuts` instructions. | `chrome.storage.local` + `chrome.commands.getAll()` | Default, Shortcut Unbound / Conflict | Displays `"Not assigned (conflict or unbound)"` gracefully on shortcut conflicts. |
| **`PrivacyDataSection`** | Section 3: Revisit Scope & Privacy Disclosure, live **Data-Flow Indicator** summary, **Clear Caption Feed**, and **Reset Preferences & Local Data** (opens `ResetConfirmDialog`). | Runtime data-flow state, backend sync config, reset status | Default, Resetting, Partial Remote Reset Warning | Reports clearly if local reset succeeded while synced backend deletion failed. |
| **`ResetConfirmDialog`** | Confirmation modal triggered before executing **Reset Preferences & Local Data** (explaining it stops any active session, clears local preferences, and deletes synced backend preferences if configured). | Local dialog state + backend sync flag | Closed, Open, Submitting | `role="alertdialog"`, focus-trapped, `Escape` cancels and returns focus; `>= 44px` confirm/cancel buttons. |
| **`DemoDiagnosticsSection`** | Section 4 (**collapsed by default**): Read-only live model metadata (`model_id`, `version`, status, validated sign count), live latency telemetry (`recognition_ms`, `translation_ms`, last confidence, **Calibrated Threshold**), and session-only **Session Threshold Override** slider + **Reset to calibrated default**. | Local runtime health/telemetry + `GET /api/v1/models` + ephemeral override state | Collapsed, Expanded (Live), Expanded (Disconnected — `Unavailable`), Override Active | Session-only override; never persisted; never modifies model weights/defaults; never framed as improving accuracy; zero raw video in diagnostics. |

### 4.6 Recovery Components
| Component | Responsibility | Data Source | Required States | Accessibility & Notes |
| --- | --- | --- | --- | --- |
| **`RecoveryStateCard`** | Actionable recovery views for `Runtime Offline`, `Camera Permission Denied`, `Camera Busy / Disconnected` (with device selector), and `No Validated Model Loaded`. | Ephemeral error state + `navigator.mediaDevices.enumerateDevices()` | Runtime Offline, Permission Denied, Camera Busy, No Model | Plain-language guidance + `>= 44px` Retry CTA; assertive `aria-live` alert on critical transition. |

---

## 5. Zoom Web In-Page Caption Overlay (`extension/src/content/`)

Mounted exclusively on the **currently active** `https://*.zoom.us/*` tab inside an isolated Shadow DOM root (`UX-11`).

| Component | Responsibility | Data Source | Required States | Accessibility & Notes |
| --- | --- | --- | --- | --- |
| **`ZoomOverlayHost`** | Content-script wrapper creating Shadow DOM (`#ishaara-caption-root`), injecting scoped theme/typography tokens, handling viewport-clamped drag bounds and pointer-events pass-through. | Service Worker broadcast messages + `chrome.storage.local` (`overlay_position`, `theme`, `caption_size`) | Unmounted, Hidden (`captions_enabled=false` or manually hidden), Visible | Container `pointer-events: none`; card `pointer-events: auto`; zero CSS/DOM interference with Zoom controls. |
| **`FloatingCaptionBar`** | Displays **Active Caption** only (translated text + optional bilingual **Sign Gloss**) synced live with Side Panel theme, AAA contrast (`>= 7:1`), and `S / M / L / XL` size, plus compact status dot (`Active` / `Paused` / `Sign not recognized`). | Service Worker `ACTIVE_CAPTION_BROADCAST` + `STATUS_UPDATE` | Active, Translating, Translation Fallback, Paused, Idle | `max-width: min(680px, 85vw)`; dynamic `lang`; Devanagari-safe `line-height >= 1.5`; positioned safely above Zoom toolbar. |
| **`OverlayActionStrip`** | Compact hover/focus controls: **Pause / Resume**, **Stop & Release Camera**, **Snap Top / Bottom** keyboard button, and **Hide Overlay** (persists hidden for session until explicitly re-enabled). | Session state + `overlay_position.snap` | Visually quiet, Expanded (hover / focus-within) | Always keyboard-reachable on focus; `>= 40×40px` targets; Stop immediately releases camera via Service Worker → Side Panel. |

---

## 6. Requirement Traceability Matrix

| UX Requirement Area | Primary Components |
| --- | --- |
| **UX-01** Target Users & Modes | `SidePanelApp`, `SidePanelHeader`, `DemoDiagnosticsSection`, `FloatingCaptionBar` |
| **UX-02** Onboarding & Camera Permissions | `OnboardingFlow`, `OnboardingStepDisclosure`, `OnboardingStepLanguages`, `OnboardingStepCamera`, `RecoveryStateCard` |
| **UX-03** Popup vs Side Panel Split | `PopupApp`, `PopupStatusCard`, `PopupLanguageSummary`, `PopupQuickActions`, `SidePanelApp` |
| **UX-04** ASL/ISL & Supported Vocabulary | `LanguageSelectorGroup`, `SegmentedControl`, `SupportedVocabularyDrawer`, `InlineAlertBanner` |
| **UX-05** Target Language & Devanagari | `LanguageSelectorGroup`, `ActiveCaptionCard`, `CaptionFeedItem`, `TranslationRetryAction`, `FloatingCaptionBar` |
| **UX-06** Webcam Interface & Pause/Stop | `CameraPreviewCard`, `VideoViewport`, `FramingGuideOverlay`, `LandmarkCanvasOverlay`, `CollapsedCameraBanner`, `CameraToolbar`, `RecognitionControlBar` |
| **UX-07** Live Caption Display & `captions_enabled` | `ActiveCaptionCard`, `SessionCaptionFeed`, `CaptionFeedItem`, `JumpToLatestPill`, `LanguageSwitchDivider`, `AppearanceSettingsSection` |
| **UX-08** Text-to-Speech Controls | `TtsControlStrip`, `AudioAccessibilitySection`, `ActiveCaptionCard`, `CaptionFeedItem` |
| **UX-09** Loading, Low-Confidence & Errors | `StatusPill`, `InlineAlertBanner`, `RecoveryStateCard`, `ActiveCaptionCard`, `TranslationRetryAction` |
| **UX-10** Privacy & Camera Safety | `DataFlowIndicator`, `PrivacySummaryPopover`, `PrivacyDataSection`, `ResetConfirmDialog`, `RecognitionControlBar`, `PopupQuickActions`, `OverlayActionStrip` |
| **UX-11** Zoom Web & Standalone Fallback | `ZoomOverlayHost`, `FloatingCaptionBar`, `OverlayActionStrip`, `SidePanelHeader`, `InlineAlertBanner` |
| **UX-12** Accessibility, Responsive & Settings | `SettingsDrawer`, `AppearanceSettingsSection`, `AudioAccessibilitySection`, `VisuallyHiddenLiveRegion`, all surface roots |

---

## 7. References

- [Product Requirements Document](../01-product/PRD.md)
- [User Flows](../01-product/USER_FLOWS.md)
- [UX Requirements](../01-product/UX_REQUIREMENTS.md)
- [Frontend Design Specification](./FRONTEND_DESIGN_SPEC.md)
- [File Structure](./FILE_STRUCTURE.md)
- [Domain & UX Glossary](../02-architecture/GLOSSARY.md)
