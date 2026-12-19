# Product Requirements Document (PRD)

- **Purpose:** Define the product vision, MVP scope, target users, functional/non-functional requirements, UX rules, explicit limitations, success criteria, and risks for Ishaara.
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Documentation Index](../README.md) | [Team Handoff](../TEAM_HANDOFF.md) | [MVP Implementation Plan](./MVP_PLAN.md) | [User Flows](./USER_FLOWS.md) | [UX Requirements](./UX_REQUIREMENTS.md) | [Technical Requirements Document](../02-architecture/TRD.md) | [ADR-0001](../02-architecture/adr/0001-local-webcam-and-side-panel-ux.md) | [API Specification](../03-technical/API_SPECIFICATION.md) | [Model Evaluation](../04-ai-recognition/MODEL_EVALUATION.md)

> **Implementation status (`2026-12-19`):** Product, UX, and architecture specifications are **Evaluated**. Application, extension, backend, and ML code are **Planned** (not yet implemented).

---

## 1. Product Overview

- **Product:** Ishaara
- **Platform:** Chrome Extension (Manifest V3: lightweight Popup, persistent Side Panel as sole camera owner, optional Shadow-DOM In-Page Caption Overlay on Zoom Web `*.zoom.us`, and Standalone Mode on all other tabs)
- **Purpose:** Recognize an explicit initial vocabulary of **11 isolated Indian Sign Language (ISL)** signs from the user's local webcam, display translated captions in English, Hindi, or Marathi, and provide optional Text-to-Speech.

## 2. Problem Statement

People who use Indian Sign Language and people who do not know sign language face real-time communication barriers during online meetings. Existing video-conferencing captions transcribe spoken audio only and leave sign-language users underserved. Ishaara provides an accessible, privacy-first assistive prototype for a clearly bounded vocabulary of isolated signs.

## 3. Product Vision

A signer performs supported isolated signs in front of their own webcam. Ishaara processes hand landmarks locally on CPU, stabilizes predictions across a five-frame rolling probability buffer, rejects uncertain gestures safely, translates accepted text into the viewer's chosen language, and renders high-contrast captions with optional speech during Zoom Web calls or standalone sessions.

## 4. MVP Scope & Explicit Limitations

### In Scope (`Planned`)
- Chrome extension Manifest V3 with 3-surface UX (**Popup**, **Side Panel**, optional Zoom Web **In-Page Caption Overlay**) and seamless **Standalone Mode** ([ADR-0001](../02-architecture/adr/0001-local-webcam-and-side-panel-ux.md)).
- **ISL-first recognition** powered by a custom lightweight CPU **MLP** trained cleanly on an **11-sign subset of the AI4Bharat INCLUDE dataset (CC BY 4.0)** using **MediaPipe HandLandmarker** 126-dimensional hand features.
- Separate architecture slots for ISL and ASL adapters (ASL remains deferred and shown honestly as `Unavailable` / `Experimental` until validated).
- Explicit display of the active model's validated **Supported Vocabulary** in the UI (never hardcoded).
- Local FastAPI recognition runtime (`127.0.0.1:8001`, CPU, `3–5 FPS` initial target) with five-frame rolling probability aggregation, per-model calibrated confidence threshold, cooldown suppression, and `"Sign not recognized"` handling.
- Direct English gloss display (zero translation API call) + asynchronous English → Hindi (`हिन्दी`) and Marathi (`मराठी`) translation via FastAPI backend (`/api/v1`) and Sarvam AI.
- Optional Text-to-Speech (off by default; Sarvam Bulbul primary + Chrome Web Speech API fallback).
- Local user preferences (`chrome.storage.local`) with optional feature-flagged backend sync, WCAG 2.1 AA / AAA caption contrast, and one-click camera stop/release.
- Aggregate latency and error telemetry without raw video storage.

### Out of Scope & Explicit Limitations
- Full continuous sign-language translation, grammar, or open-domain conversation understanding.
- Recognition of signs outside the explicit 11-sign initial ISL vocabulary.
- Medical, legal, or emergency interpretation.
- Experimental remote-participant Zoom Web video capture ([ADR-0001](../02-architecture/adr/0001-local-webcam-and-side-panel-ux.md)) or Zoom desktop client support.
- Redistributing or bundling third-party VSRS V1 pretrained weights (excluded due to unclear model-weight licensing).
- ASL live recognition in the initial ISL-first hackathon sprint (deferred behind independent feasibility and licensing validation).
- Training large deep-learning sequence models from scratch or provisioning PostgreSQL for MVP.
- Persistent recording, upload, or storage of raw meeting video, camera frames, or caption transcripts by default.

## 5. Target Users

1. **Signer:** Selects ISL, signs supported isolated signs in front of their local webcam, verifies recognized labels/glosses, and controls camera privacy.
2. **Meeting Participant:** Chooses English, Hindi, or Marathi captions, adjusts theme/contrast/caption size, positions or hides the Zoom Web overlay, and optionally enables or replays speech.
3. **Demo Operator:** Inspects live model metadata and measured latency telemetry and optionally applies a session-only confidence threshold override during demonstrations.

## 6. Core User Journey

Detailed flows across all three personas live in [USER_FLOWS.md](./USER_FLOWS.md):
1. User opens Ishaara from the Chrome toolbar **Popup** and launches the **Side Panel**.
2. First-run 3-step inline onboarding discloses limited-vocabulary scope and local-video vs cloud-text privacy, sets default languages, and requests **Local Webcam** permission.
3. User clicks **Start Recognition**; live Chrome toolbar badge (`ON`) and runtime-accurate **Data-Flow Indicator** appear.
4. Sampled frames (`3–5 FPS`) go strictly to the local FastAPI runtime (`127.0.0.1:8001`), where **MediaPipe HandLandmarker** extracts 126-D hand features and the custom lightweight CPU **MLP** outputs class probabilities.
5. A **five-frame rolling probability buffer** (cleared on `no_hands`) and per-model calibrated confidence threshold filter unstable/unknown signs into a transient `"Sign not recognized"` pill without polluting captions, translation, or TTS.
6. Accepted signs render immediately in English (no translation call) or translate asynchronously into Hindi/Marathi via `/api/v1/translations`, updating the Side Panel and optional Zoom Web overlay with optional TTS.
7. User can pause or stop and immediately release the camera hardware at any time (including automatically on Side Panel close).

## 7. Functional Requirements

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| FR-01 | Select ISL (and keep ASL strictly separate; show unavailable until validated) | P0 | Planned |
| FR-02 | Select output language (`English`, `Hindi`, `Marathi`) | P0 | Planned |
| FR-03 | Access permitted local webcam exclusively via Side Panel | P0 | Planned |
| FR-04 | Load validated model artifact, SHA-256 checksum, and label map dynamically | P0 | Planned |
| FR-05 | Predictions include label, confidence, state, and timestamp | P0 | Planned |
| FR-06 | Low-confidence/unknown signs are never translated, captioned, or spoken | P0 | Planned |
| FR-07 | Captions update live without page refresh | P0 | Planned |
| FR-08 | User can pause or stop and release camera hardware immediately | P0 | Planned |
| FR-09 | Standalone webcam mode works on any non-Zoom tab | P0 | Planned |
| FR-10 | Asynchronous translation of accepted recognized text (`hi`, `mr`) | P1 | Planned |
| FR-11 | Optional TTS (Sarvam Bulbul primary + browser Web Speech fallback) | P1 | Planned |
| FR-12 | Persist preferences locally (`chrome.storage.local`) with optional backend sync & reset | P1 | Planned |
| FR-13 | Aggregate error and latency telemetry without raw video storage | P1 | Planned |

## 8. Non-Functional Requirements

- **Responsiveness:** Target usable caption update within ~1–2 seconds for supported isolated signs at `3–5 FPS` on CPU; measure actual end-to-end latency honestly.
- **Reliability:** Never emit predictions without valid model input or validated model metadata; degrade translation/TTS errors gracefully without blocking recognition.
- **Privacy:** Zero raw video upload or retention by default; clear runtime-accurate boundary between local video and accepted text sent to cloud translation/TTS.
- **Security:** Keep `SARVAM_API_KEY` server-side; bind local runtime strictly to `127.0.0.1:8001` with per-install/session auth and strict extension-origin validation; verify SHA-256 before loading serialized models.
- **Accessibility:** WCAG 2.1 AA overall, WCAG AAA (`>= 7:1`) on live captions, 4 themes, `S/M/L/XL` caption sizes, Devanagari-safe typography, keyboard navigation, and calm `aria-live` announcements ([UX_REQUIREMENTS.md](./UX_REQUIREMENTS.md)).
- **Maintainability:** Isolate model-specific preprocessing behind separate ISL/ASL adapters.
- **Licensing & Attribution:** Never redistribute unclear-license VSRS V1 weights; maintain mandatory **CC BY 4.0** attribution for the AI4Bharat INCLUDE dataset.

## 9. Recognition & UX Rules

Canonical acceptance criteria live in [UX_REQUIREMENTS.md](./UX_REQUIREMENTS.md):
- Show the validated **Supported Vocabulary** dynamically in the UI.
- Never present an unknown gesture as a confident translation.
- Require five-frame rolling probability stabilization and per-model calibrated confidence gating.
- Apply cooldown/debounce to prevent duplicate captions while holding a sign.
- Evaluate on unseen videos/signers and negative gestures without train/test leakage.

## 10. Success Criteria

- Custom 11-sign lightweight ISL MLP trains reproducibly from CC BY 4.0 AI4Bharat INCLUDE with verified SHA-256 and zero train/test leakage.
- End-to-end local webcam → MediaPipe 126-D → CPU MLP → captions/translation/optional TTS demo works reliably in both Zoom Web (Shadow-DOM overlay) and Standalone Mode.
- Unknown/low-confidence signs are rejected safely without polluting captions, translation, or TTS.
- Processing stops and releases camera hardware immediately on Stop or Side Panel close.
- Measured accuracy, unknown-sign rejection rate, latency, and limitations are documented honestly.

## 11. Risks

- Hand-only 126-D landmarks miss facial, torso, and dynamic trajectory cues for signs outside static/hold-dominant gestures.
- Closed-set 11-class softmax can over-confidently trigger on out-of-vocabulary gestures unless calibrated on negative samples.
- Python 3.11 native `arm64` environment provisioning and MediaPipe/scikit-learn version pinning are required on Apple Silicon (host Python 3.14 is incompatible).
- Chrome MV3 Side Panel `getUserMedia()` prompt behavior and localhost access require verification on the target Chrome version.
- Translation of isolated glosses can lose conversational grammar and context.

## 12. Demo Narrative

Demonstrate one supported ISL sign at a time from the explicit 11-sign vocabulary, show the recognized sign gloss and confidence, translate it asynchronously into Hindi or Marathi, display high-contrast captions in the Side Panel and Zoom Web overlay, and optionally play speech. State clearly that Ishaara is an ISL-first 11-sign assistive prototype trained on the CC BY 4.0 AI4Bharat INCLUDE dataset, not unrestricted sign-language translation.

## 13. References

- [Team Handoff Guide](../TEAM_HANDOFF.md)
- [UX Requirements](./UX_REQUIREMENTS.md)
- [User Flows](./USER_FLOWS.md)
- [Technical Requirements Document](../02-architecture/TRD.md)
- [Model Evaluation & Training Specification](../04-ai-recognition/MODEL_EVALUATION.md)
