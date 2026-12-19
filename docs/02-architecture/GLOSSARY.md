# Ishaara Domain & UX Glossary

- **Purpose:** Define canonical product, recognition, and user-experience terminology for Ishaara so product specs, architecture docs, UI copy, and code share a single unambiguous vocabulary.
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Documentation Index](../README.md) | [PRD](../01-product/PRD.md) | [TRD](./TRD.md) | [User Flows](../01-product/USER_FLOWS.md) | [UX Requirements](../01-product/UX_REQUIREMENTS.md) | [ADR-0001](./adr/0001-local-webcam-and-side-panel-ux.md)

---

Ishaara is an assistive browser extension for limited-vocabulary sign-language recognition, multilingual captioning, and optional speech output. This glossary defines the canonical domain terms shared across product requirements, UX design, and system boundaries.

## Language

### Personas

**Signer**:
A person performing isolated signs in a selected **Sign Language** in front of their own **Local Webcam** during a **Recognition Session**.
_Avoid_: Speaker, presenter, camera user

**Meeting Participant**:
A person reading an **Active Caption** or **Session Caption Feed**, or listening to optional speech output, in their chosen **Target Language** during a video call or standalone session.
_Avoid_: Viewer, listener, attendee

**Demo Operator**:
A user configuring the active **Sign Language**, camera source, or **Session Threshold Override** and inspecting live diagnostics during evaluation or demonstration.
_Avoid_: Admin, tester, developer user

### Recognition & Language Concepts

**Sign Language**:
The input sign language mode selected by the user—American Sign Language (ASL) or Indian Sign Language (ISL)—each backed by its own separate recognition model and **Supported Vocabulary**.
_Avoid_: Source language, input dialect

**Target Language**:
The user-selected output language for captions and speech: English, Hindi, or Marathi.
_Avoid_: Caption language, display language, destination language

**Sign Gloss**:
The normalized canonical English text label defined by a recognition model's validated vocabulary for a recognized isolated sign (for example, `hello` or `teacher`).
_Avoid_: Raw label, class name, transcript word

**Supported Vocabulary**:
The explicit, finite list of isolated signs defined by the active **Sign Language** model's validated metadata.
_Avoid_: Dictionary, full vocabulary, gesture set, supported signs

**Accepted Prediction**:
A stable recognition result that meets or exceeds the active confidence threshold, making it eligible to update the **Active Caption**, append to the **Session Caption Feed** (when captions are enabled), request translation, and trigger optional speech output.
_Avoid_: Valid guess, confirmed frame, hit

**Rejected Prediction**:
A recognition attempt that fails stability checks or falls below the active confidence threshold, producing a transient "Sign not recognized" status without changing captions, requesting translation, or triggering speech.
_Avoid_: Error prediction, failed caption, low-score caption

**Cooldown Window**:
A short suppression period after an **Accepted Prediction** during which repeated detections of the same held sign do not create duplicate entries in the **Session Caption Feed**.
_Avoid_: Debounce delay, caption timeout, lock period

**Calibrated Threshold**:
The baseline confidence score threshold defined by the active model's validated configuration to balance acceptance and rejection.
_Avoid_: Accuracy setting, hardcoded threshold

**Session Threshold Override**:
A temporary, session-only adjustment to the operating confidence threshold made by a **Demo Operator** during evaluation; it never alters model weights or the persisted **Calibrated Threshold**.
_Avoid_: Model tuning, accuracy boost, threshold save

### Extension Surfaces & Modes

**Popup**:
The compact browser toolbar popover acting strictly as a lightweight status card, launcher for the **Side Panel**, and active-session quick control.
_Avoid_: Control panel, main window, mini workspace

**Side Panel**:
The persistent browser side-panel workspace that owns **Local Webcam** capture and hosts onboarding, live recognition, language controls, captions, speech controls, **Supported Vocabulary**, and settings.
_Avoid_: Sidebar, drawer, options page

**In-Page Caption Overlay**:
An optional floating caption bar shown on **Zoom Web** meeting tabs to display the **Active Caption** over the meeting stage without interfering with Zoom's native controls.
_Avoid_: Subtitle widget, meeting HUD, popup captions, Zoom overlay

**Local Webcam**:
The user's own camera granted directly to Ishaara—the sole video input source for recognition in the MVP.
_Avoid_: Meeting camera, remote feed, video stream

**Zoom Web**:
The browser-based Zoom meeting client where Ishaara detects the active meeting tab and offers the **In-Page Caption Overlay**.
_Avoid_: Zoom app, Zoom desktop, meeting host

**Standalone Mode**:
The full **Side Panel** experience operating on any non-**Zoom Web** tab (or whenever the **In-Page Caption Overlay** is unavailable or hidden), providing identical **Local Webcam** recognition, captions, and speech.
_Avoid_: Fallback demo page, offline mode, web app mode

### Sessions, Captions & Privacy

**Recognition Session**:
An active lifecycle period from starting **Local Webcam** recognition until the user stops and releases the camera or closes the **Side Panel**.
_Avoid_: Meeting session, call, recording

**Active Caption**:
The single most recent **Accepted Prediction** displayed prominently in the **Side Panel** and (when enabled and visible) the **In-Page Caption Overlay**, showing translated text and an optional **Sign Gloss**.
_Avoid_: Current subtitle, live line, headline

**Session Caption Feed**:
The chronological list of **Accepted Predictions** accumulated during the current **Recognition Session** in the **Side Panel** while captions are enabled; it clears on user reset, starting a new **Recognition Session**, or closing the **Side Panel** or browser, and is never persisted by default.
_Avoid_: Transcript history, saved log, chat history, session feed

**Data-Flow Indicator**:
The persistent header indicator showing the actual active privacy boundary at that moment—distinguishing local-only video processing from accepted text sent to backend translation or cloud speech services.
_Avoid_: Privacy badge, cloud icon, network indicator

---

## References

- [Product Requirements Document](../01-product/PRD.md)
- [Technical Requirements Document](./TRD.md)
- [UX Requirements](../01-product/UX_REQUIREMENTS.md)
- [Frontend Design Specification](../03-technical/FRONTEND_DESIGN_SPEC.md)
