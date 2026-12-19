# ADR-0001: MVP Local-Webcam-Only Video Source & 3-Surface Side Panel Architecture

- **Purpose:** Record the architectural decision to restrict MVP recognition input strictly to local webcam capture owned by a Chrome Side Panel, with Zoom Web limited to an optional Shadow-DOM caption overlay.
- **Status:** Approved
- **Last updated:** 2026-12-19
- **Related documents:** [Documentation Index](../../README.md) | [PRD](../../01-product/PRD.md) | [TRD](../TRD.md) | [Glossary](../GLOSSARY.md) | [Frontend Design Spec](../../03-technical/FRONTEND_DESIGN_SPEC.md)

---

## Decision

For the MVP, Ishaara restricts recognition video input exclusively to the user's **Local Webcam** (`getUserMedia`) owned directly by the Chrome **Side Panel**, and splits the extension UI across three surfaces: a lightweight **Popup** (status card, launcher, and active-session quick controls), the **Side Panel** (sole owner of the webcam `MediaStream` and host of all interactive workspace, recognition, caption, TTS, **Supported Vocabulary**, and settings UI), and an optional Shadow-DOM **In-Page Caption Overlay** injected only onto **Zoom Web** (`*.zoom.us`) tabs. Experimental remote-participant video capture from Zoom Web is explicitly excluded from the MVP.

We chose this boundary because Zoom Web frequently restricts or alters access to remote participant `<video>`/`<canvas>` elements via CSP/DOM changes, while Chrome Manifest V3 Popups close on focus loss and cannot reliably hold a live camera stream. Anchoring camera ownership and core UX in the persistent Side Panel gives both Zoom Web and **Standalone Mode** one reliable, privacy-auditable video pipeline with deterministic hardware cleanup.

## Considered Options

1. **Remote Zoom Web participant video capture as primary (with local webcam fallback):** Rejected for MVP due to high fragility against Zoom Web DOM/DRM/CSP changes, elevated third-party privacy/consent ambiguity when capturing remote participants without explicit consent, and unpredictable cross-origin video extraction.
2. **Popup-only settings + separate `options/` page + standalone full-tab demo page:** Rejected because Manifest V3 Popups dismiss on focus loss (unable to host a persistent `getUserMedia` stream or live caption feed), splitting controls across three disconnected windows fragments the user journey, and switching tabs away from Zoom breaks visual continuity.
3. **Offscreen document owning the camera while Side Panel acts as a thin viewer:** Rejected for MVP because camera lifecycle becomes decoupled from workspace visibility—creating a risk that closing the Side Panel leaves the webcam hardware LED active unless every lifecycle edge case is coordinated across extra MV3 contexts.

## Consequences

- **Single camera owner & fail-safe cleanup:** Because the Side Panel is the sole runtime owner of the `MediaStream`, closing the workspace stops recognition and releases all `MediaStreamTrack`s (reinforced by `pagehide`/`beforeunload` cleanup and a long-lived `chrome.runtime.connect` port to the Service Worker for authoritative badge/session/overlay teardown on disconnect). Closing a Side Panel must never be assumed to release a `MediaStream` owned by another MV3 context; if a future phase relocates camera ownership outside the Side Panel, explicit cross-context teardown must be added.
- **Chrome Side Panel permission-prompt verification gate:** Chrome versions differ on whether first-time `getUserMedia()` displays a browser camera permission prompt directly inside a Side Panel. Phase 3 must verify inline prompting on target Chrome builds; if suppressed on an ungranted origin, a one-time origin-permission helper tab may be used solely to obtain permission (immediately releasing any helper stream), while the Side Panel remains the sole runtime `MediaStream` owner.
- **Identical Zoom Web and Standalone Mode core:** **Standalone Mode** requires no separate web page or duplicate UI; the Side Panel works identically on every tab, and **Zoom Web** overlay injection failures degrade gracefully without interrupting recognition.
- **File structure alignment:** [FILE_STRUCTURE.md](../../03-technical/FILE_STRUCTURE.md) has been reconciled to reflect `extension/src/sidepanel/` (`sidepanel.html`) and the inline Settings Drawer. The existing `0 B` `extension/src/options/Options.tsx` scaffold remains in the repo until Phase 3 implementation removes it.
- **PRD/TRD scope clarification:** References in [PRD.md](../../01-product/PRD.md) and [TRD.md](../TRD.md) to exploring remote Zoom Web participant video access remain deferred beyond MVP; MVP Zoom Web integration is strictly tab detection and the toggleable **In-Page Caption Overlay**.

---

## References

- [Chrome Extensions Manifest V3 — Side Panel API](https://developer.chrome.com/docs/extensions/reference/api/sidePanel)
- [Product Requirements Document](../../01-product/PRD.md)
- [Technical Requirements Document](../TRD.md)
- [UX Requirements](../../01-product/UX_REQUIREMENTS.md)
