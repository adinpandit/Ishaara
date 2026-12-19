# Ishaara — MVP Implementation Plan

- **Purpose:** Outline the phased MVP execution plan (Phases 0–5), two-person parallel workflow milestones, and Definition of Done for Ishaara.
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Documentation Index](../README.md) | [Team Handoff](../TEAM_HANDOFF.md) | [PRD](./PRD.md) | [TRD](../02-architecture/TRD.md) | [Model Evaluation](../04-ai-recognition/MODEL_EVALUATION.md) | [Backlog](../06-tickets/BACKLOG.md)

> **Documentation note:** Detailed model training, evaluation, and CC BY 4.0 dataset rules live canonically in [MODEL_EVALUATION.md](../04-ai-recognition/MODEL_EVALUATION.md). Two-person ownership splits live in [TEAM_HANDOFF.md](../TEAM_HANDOFF.md).

---

## 1. Guiding Principle

Prove one complete, legally clean, reliable **ISL-first** working path before expanding scope. A reproducible 11-sign custom lightweight MLP trained on the **CC BY 4.0** AI4Bharat INCLUDE dataset is stronger than an unverified or unclearly licensed external checkpoint.

## 2. Phase 0 — Readiness, Environment & Custom ISL Model Training

- **Step 0.1 — Contract Reconciliation & Documentation Handoff (`Evaluated`):** Complete UX/frontend specs, API/DB/local-runtime contracts, and team handoff documentation.
- **Step 0.2 — Python 3.11 Apple Silicon Setup (`Pending verification`):** Provision isolated native `arm64` Python 3.11 virtual environment (`.venv-isl`) and verify `mediapipe==0.10.21`, `numpy==1.26.4`, `opencv-contrib-python`, `scikit-learn`, and `joblib` wheels.
- **Step 0.3 — INCLUDE Dataset Preparation (`Planned` — Developer 2):** Download the 11-sign ISL subset from Zenodo `4010759` (**CC BY 4.0**, stored outside Git) and create leak-free video-level/signer-aware `train`/`val`/`test` splits.
- **Step 0.4 — Preprocessing & Lightweight MLP Training (`Planned` — Developer 2):** Implement shared **MediaPipe HandLandmarker** 126-D feature extraction + wrist-centered/max-radius normalization (`recognition/isl/preprocessing.py`), fit training-only `StandardScaler`, and train the lightweight CPU `MLPClassifier (126→256→128→11)`. Do **not** redistribute or bundle third-party VSRS V1 weights.
- **Step 0.5 — Offline Parity & Live Multi-Signer Webcam Calibration (`Planned` — Developer 2):** Evaluate held-out test split and live `arm64` CPU webcam (`>= 2` signers + negative non-sign gestures) to calibrate `calibrated_threshold`, record SHA-256 checksums, and document measured results in [MODEL_EVALUATION.md](../04-ai-recognition/MODEL_EVALUATION.md).
- **ASL Gate (`Deferred`):** ASL remains deferred until ISL is validated end-to-end; never fake ASL predictions.

## 3. Phase 1 — Local Recognition Runtime & Adapter Integration (`Planned`)

- Dedicated local FastAPI inference server on `127.0.0.1:8001` (`recognition/runtime/inference_server.py`) with per-install/session auth, strict extension-origin checks, and HTTP `POST /predict` (`3–5 FPS` initial target) — **Developer 1**.
- Shared five-frame rolling probability buffer (clearing on `no_hands`), calibrated confidence gating, and cooldown suppression (`recognition/common/`) — **Developer 1**.
- Validated ISL adapter (`recognition/isl/adapter.py`), `labels.json`, `model_config.yaml`, and SHA-256 verification — **Developer 2**.
- Standalone CLI webcam verification (`recognition/runtime/webcam.py`) and mock/stub adapter for parallel extension integration.

## 4. Phase 2 — FastAPI Backend, Translation & Audio (`Planned` — Developer 1)

- FastAPI `/api/v1` backend (`backend/`) with `GET /health`, `GET /models`, `GET/PUT/DELETE /preferences` (`theme` supported), `POST /translations`, `POST /tts`, and `POST/DELETE /sessions`.
- Server-side Sarvam AI integration (`SARVAM_API_KEY` server-side only): English → Hindi/Marathi translation (`POST /api/v1/translations`) and Bulbul TTS (`POST /api/v1/tts`, preferring `bulbul:v4-flash` subject to live verification) with bounded lengths, timeouts, and Chrome Web Speech fallback.

## 5. Phase 3 — Chrome Extension (`Planned` — Developer 1)

- Manifest V3 extension (`extension/`) with lightweight **Popup**, persistent **Side Panel** (sole `getUserMedia` `MediaStream` owner, 3-step onboarding, live captions, TTS, Supported Vocabulary, 4-section Settings Drawer, Standalone Mode), and optional Shadow-DOM **In-Page Caption Overlay** on `*.zoom.us` tabs.
- Verify Chrome Side Panel `getUserMedia()` prompt behavior, `127.0.0.1:8001` localhost access, deterministic `MediaStreamTrack` cleanup on Stop/Close, WCAG AA/AAA accessibility, and Zoom Web overlay placement early.

## 6. Phase 4 — Optional AWS Cloud Integration (`Planned` / Optional)

- Optional cloud deployment via API Gateway, Lambda (lightweight preferences/metadata), DynamoDB (optional feature-flagged preference sync & model registry), S3 (only license-permitted static/model assets), and CloudWatch (aggregate logs/metrics).
- Never stream raw video frames through Lambda; PostgreSQL remains out of scope for MVP.

## 7. Phase 5 — Demo Hardening (`Planned`)

- Cross-signer live webcam evaluation across lighting, backgrounds, camera distances, and handedness.
- Verify unknown-sign rejection rate, false-accept rate, and immediate hardware camera release on Stop and Side Panel close.
- Confirm zero raw video persistence and visible **CC BY 4.0** attribution for AI4Bharat INCLUDE.
- Prepare truthful demo script and explicit limitations summary.

## 8. Definition of Done

- Custom 11-sign lightweight ISL MLP loads reproducibly with verified SHA-256 and clean CC BY 4.0 attribution (zero VSRS V1 weight redistribution).
- Live local webcam signs are recognized on CPU at `3–5 FPS` with five-frame probability stabilization and safe unknown-sign rejection.
- Direct English gloss display and asynchronous Hindi/Marathi translation + optional TTS work without blocking recognition.
- User can pause or stop and immediately release camera hardware from Popup, Side Panel, and Zoom Overlay (and automatically on Side Panel close).
- Standalone Mode works seamlessly whenever Zoom Web is inactive or overlay injection is unavailable.
- Measured accuracy, rejection rate, latency, and limitations are documented honestly.

## 9. References

- [Team Handoff Guide](../TEAM_HANDOFF.md)
- [Product Requirements Document](./PRD.md)
- [Technical Requirements Document](../02-architecture/TRD.md)
- [Model Evaluation & Training Specification](../04-ai-recognition/MODEL_EVALUATION.md)
- [Master Ticket Backlog](../06-tickets/BACKLOG.md)
