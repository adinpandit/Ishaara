# Technical Requirements Document (TRD)

- **Purpose:** Define Ishaara's system architecture, technology stack, custom ISL model strategy and adapter contract, local inference placement, backend API overview, AWS responsibilities, security/privacy rules, and testing baseline.
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Documentation Index](../README.md) | [Team Handoff](../TEAM_HANDOFF.md) | [PRD](../01-product/PRD.md) | [Glossary](./GLOSSARY.md) | [ADR-0001](./adr/0001-local-webcam-and-side-panel-ux.md) | [API Specification](../03-technical/API_SPECIFICATION.md) | [Recognition Runtime API](../03-technical/RECOGNITION_RUNTIME_API.md) | [Database Schema](../03-technical/DATABASE_SCHEMA.md) | [File Structure](../03-technical/FILE_STRUCTURE.md) | [Frontend Design Spec](../03-technical/FRONTEND_DESIGN_SPEC.md) | [Model Evaluation](../04-ai-recognition/MODEL_EVALUATION.md) | [Testing Strategy](../05-development/TESTING_STRATEGY.md)

> **Architecture reconciliation notes (`2026-12-19`):**
> - **Status:** Architecture and contracts are **Evaluated**; application and ML implementations are **Planned** (all 59 source scaffold files are currently `0 B`).
> - **Canonical AI & training spec:** Lives in [MODEL_EVALUATION.md](../04-ai-recognition/MODEL_EVALUATION.md) (custom lightweight 11-sign ISL MLP trained on CC BY 4.0 AI4Bharat INCLUDE; VSRS V1 pretrained weights must not be redistributed or bundled).
> - **Canonical API contracts:** Backend `/api/v1` lives in [API_SPECIFICATION.md](../03-technical/API_SPECIFICATION.md); local recognition runtime (`127.0.0.1:8001`) lives in [RECOGNITION_RUNTIME_API.md](../03-technical/RECOGNITION_RUNTIME_API.md).
> - **MVP Video Source & Surface Architecture:** Local webcam (`getUserMedia`) owned exclusively by the Chrome **Side Panel** is the sole MVP recognition source; Zoom Web is limited to tab detection + Shadow-DOM In-Page Caption Overlay ([ADR-0001](./adr/0001-local-webcam-and-side-panel-ux.md)).
> - **PostgreSQL (`DATABASE_URL`):** Explicitly out of scope for MVP; retained in `.env.example` solely as an unused optional placeholder.

---

## 1. Architecture & Data Flow

```text
Local Webcam (getUserMedia — sole MVP video source)
          |
          v
Chrome Extension (Manifest V3, React + TypeScript)
  - Popup: lightweight status card, launcher & active-session quick controls
  - Side Panel (sole MediaStream owner): camera controls, unmirrored frame sampling (3-5 FPS),
    live captions, TTS, Supported Vocabulary drawer, 4-section Settings Drawer & Standalone Mode
  - Zoom Web Content Script (*.zoom.us): optional Shadow-DOM In-Page Caption Overlay
          |
          | HTTP POST /predict (authenticated bearer token + strict extension-origin check)
          v
Local Recognition Runtime (FastAPI, 127.0.0.1:8001 — never 0.0.0.0, CPU target)
  - MediaPipe HandLandmarker -> 126-D hand features (Right 0-62, Left 63-125, zero-padded missing hand)
  - Wrist-centered translation + max-radius scale normalization + training-only StandardScaler
  - Custom lightweight ISL MLP (126 -> 256 -> 128 -> 11) trained on AI4Bharat INCLUDE (CC BY 4.0)
  - Five-frame rolling probability buffer (clears on no_hands) + per-model calibrated threshold + cooldown
  - Raw frame discarded immediately in memory (zero disk/log persistence)
          |
          v
Prediction Response { state, label, confidence, is_accepted, timestamp_ms, latency_ms }
          |
          +---- Rejected / no_hands / stabilizing / cooldown:
          |       Transient status pill only (never updates captions, translation, or TTS)
          |
          +---- Accepted (English target):
          |       Rendered directly from validated labels.json (zero translation API call)
          |
          +---- Accepted (Hindi / Marathi target, or Cloud TTS enabled):
                FastAPI Backend (/api/v1)
                  |
                  +---- Sarvam AI API (server-side SARVAM_API_KEY)
                  |       - Translation: POST /api/v1/translations (en-IN -> hi-IN / mr-IN)
                  |       - TTS: POST /api/v1/tts (Bulbul; bulbul:v4-flash preferred,
                  |              subject to live verification; browser Web Speech fallback)
                  |
                  +---- AWS API Gateway (optional cloud deployment)
                            |
                            +-- Lambda: lightweight preferences/metadata
                            +-- DynamoDB: optional synced preferences & model registry
                            +-- S3: license-permitted static/model assets
                            +-- CloudWatch: aggregate logs and latency metrics
```

## 2. Technology Stack

| Layer | Technology | Status |
| --- | --- | --- |
| Extension | Chrome Manifest V3 (`sidePanel`, `storage`, `commands`), React, TypeScript, Vite | Planned |
| Video Capture | `getUserMedia` owned exclusively by Side Panel (local webcam only in MVP) | Planned |
| Landmark Extraction | **MediaPipe HandLandmarker** (`hand_landmarker.task`), 126-D hand features | Evaluated / Planned |
| Python Runtime | Dedicated native `arm64` **Python 3.11** venv (`.venv-isl`; do not use host Python 3.14) | Pending verification |
| Local Recognition Runtime | Dedicated local Python FastAPI service bound strictly to `127.0.0.1:8001` (`HTTP POST /predict`, `3–5 FPS` initial target) | Planned |
| Primary ISL Inference | Custom lightweight `scikit-learn` CPU **MLP** (`126→256→128→11`) + `StandardScaler` trained on **AI4Bharat INCLUDE (CC BY 4.0)** | Planned |
| ISL Fallback | AI4Bharat INCLUDE (`include50_no_cnn_transformer_small.pth`, MIT, PyTorch) — fallback only | Evaluated |
| ASL Inference | Deferred behind future validation; separate `recognition/asl/` adapter slot | Deferred |
| Backend | Python FastAPI (`/api/v1`) | Planned |
| Translation & TTS | Sarvam AI API (`translate` + `text-to-speech` Bulbul), server-side; Chrome Web Speech API fallback | Planned / Pending verification |
| Persistence | `chrome.storage.local` primary (MVP); optional feature-flagged DynamoDB sync; PostgreSQL out of scope | Planned |
| AWS (Optional) | API Gateway, Lambda, DynamoDB, S3 (license-permitted assets only), CloudWatch | Planned |
| Tests | `pytest`, `Vitest`, `Playwright` where feasible | Planned |

## 3. Model Strategy

Canonical training, preprocessing, licensing, and evaluation details live in [MODEL_EVALUATION.md](../04-ai-recognition/MODEL_EVALUATION.md):

- **Primary ISL Model (`Planned`):** Custom lightweight CPU **MLP (`isl-include11-mlp-v1`)** trained by Developer 2 on an **11-sign subset of AI4Bharat INCLUDE** (Zenodo `4010759`, **CC BY 4.0** attribution required) using MediaPipe HandLandmarker 126-D features and wrist-centered + max-radius normalization.
- **VSRS V1 Policy (`Evaluated`):** **VSRS V1 pretrained weights (`YojitArora/VSRS-V1-Models`) must NOT be redistributed or bundled** because their model-artifact license is missing/unclear and its upstream GitHub repository returns `HTTP 404`.
- **Fallback & Deferred Scope:** AI4Bharat INCLUDE's MIT-licensed `include50_no_cnn_transformer_small.pth` is retained as a documented fallback reference; ASL remains deferred and shown honestly as `Unavailable` / `Experimental` until validated.

## 4. Model Adapter Contract

Each model adapter (`recognition/isl/adapter.py`, future `recognition/asl/adapter.py`) implements:
- `load(config_path, device="cpu")` — verifies SHA-256 checksums before loading serialized `model.joblib` and `hand_landmarker.task`
- `preprocess(frame_bgr)` — deterministic MediaPipe HandLandmarker 126-D extraction + wrist-centered/max-radius normalization; returns `None` when no hands are detected
- `predict_proba(features_126)` — returns class probability map over `supported_labels()` for the five-frame rolling probability buffer
- `supported_labels()` — returns the exact ordered validated vocabulary from `labels.json`
- `health_check()` — reports model readiness, ID, version, calibrated threshold, and device

Example accepted prediction returned by `POST /predict`:

```json
{
  "language": "ISL",
  "label": "hello",
  "confidence": 0.91,
  "timestamp_ms": 1730000000000,
  "model_id": "isl-include11-mlp-v1",
  "model_version": "1.0.0",
  "is_accepted": true
}
```

Keep ISL and ASL adapters, preprocessing, `model_config.yaml`, and `labels.json` strictly separate. Per-model `calibrated_threshold` in `model_config.yaml` is authoritative; `.env.example` `RECOGNITION_CONFIDENCE_THRESHOLD=0.75` is a global fallback only.

## 5. Inference Placement

For MVP, recognition runs strictly inside the local Python FastAPI service (`recognition/runtime/inference_server.py`) bound exclusively to `127.0.0.1:8001` on **CPU** ([RECOGNITION_RUNTIME_API.md](../03-technical/RECOGNITION_RUNTIME_API.md)). Start with HTTP `POST /predict` targeting `3–5 FPS`; consider WebSocket only if measured latency justifies it. Never send raw frames to AWS Lambda, API Gateway, or `/api/v1/translations`.

## 6. Real-Time Processing Pipeline

1. Capture **Local Webcam** frames in the Chrome **Side Panel** (unmirrored native orientation for inference; preview mirror is display-only CSS).
2. Sample frames at `3–5 FPS` and send authenticated HTTP `POST http://127.0.0.1:8001/predict`.
3. Extract 126-D MediaPipe HandLandmarker features, normalize, run CPU MLP inference, and immediately discard the raw frame from memory.
4. Clear the **five-frame rolling probability buffer** immediately on `no_hands`; otherwise average class probabilities across 5 consecutive valid frames and gate against the model's `calibrated_threshold` (or ephemeral Demo Operator session override).
5. Suppress repeated accepted signs within `RECOGNITION_COOLDOWN_MS`; render rejected predictions strictly as a transient `"Sign not recognized"` pill (never captions, translation, or TTS).
6. For accepted predictions: render **English** gloss directly without a translation API call; dispatch asynchronous non-blocking `POST /api/v1/translations` for **Hindi/Marathi**; optionally play speech via `POST /api/v1/tts` (or Chrome Web Speech fallback).

## 7. Backend API (`/api/v1`)

Canonical schemas live in [API_SPECIFICATION.md](../03-technical/API_SPECIFICATION.md):
- `GET /api/v1/health`
- `GET /api/v1/models`
- `GET /api/v1/preferences`
- `PUT /api/v1/preferences`
- `DELETE /api/v1/preferences`
- `POST /api/v1/translations`
- `POST /api/v1/tts`
- `POST /api/v1/sessions`
- `DELETE /api/v1/sessions/{session_id}`

## 8. AWS Responsibilities (Optional Cloud Deployment)

- **S3:** Versioned model artifacts (only where licenses permit hosting/redistribution), label maps, and approved static assets.
- **API Gateway:** HTTPS API entry point.
- **Lambda:** Short-lived preference, metadata, and lightweight session tasks.
- **DynamoDB:** Optional synced preferences (`IshaaraUsers`) and model registry (`IshaaraModels`).
- **CloudWatch:** Structured aggregate logs, latency, and error metrics.

Continuous video inference must never run in Lambda. PostgreSQL is out of scope for MVP.

## 9. Security and Privacy

- Keep `SARVAM_API_KEY` and cloud credentials strictly server-side; never expose secrets in the extension or documentation.
- Bind `inference_server.py` strictly to `127.0.0.1:8001` (never `0.0.0.0`); enforce per-install/session bearer token auth (`hmac.compare_digest`), strict `chrome-extension://` `Origin`/`Host` validation, payload size/rate limits, and SHA-256 verification before loading serialized artifacts. Never rely on CORS alone.
- Validate all request schemas and enforce bounded upstream timeouts on Sarvam translation/TTS calls.
- Never persist raw video, camera frames, or landmarks by default (`STORE_RAW_VIDEO=false`, `STORE_VIDEO_FRAMES=false`).
- Provide persistent live processing and runtime-accurate **Data-Flow Indicators** plus deterministic camera track release on Stop or Side Panel closure.

## 10. Testing

Canonical seams and verification rules live in [TESTING_STRATEGY.md](../05-development/TESTING_STRATEGY.md):
- Unit tests (`pytest`) for 126-D preprocessing, wrist/radius normalization, SHA-256 verification, 5-frame rolling probability smoothing, `no_hands` reset, confidence gating, and FastAPI routes.
- Extension unit/component tests (`Vitest`) for camera lifecycle cleanup, caption/TTS rules, and accessibility.
- Held-out test split + cross-signer live CPU webcam evaluation (`>= 2` signers, negative/unknown gestures, lighting/distance/handedness checks) and measured end-to-end latency.

## 11. References

- [Team Handoff Guide](../TEAM_HANDOFF.md)
- [Product Requirements Document](../01-product/PRD.md)
- [ADR-0001: Local Webcam & Side Panel Architecture](./adr/0001-local-webcam-and-side-panel-ux.md)
- [API Specification](../03-technical/API_SPECIFICATION.md)
- [Recognition Runtime API](../03-technical/RECOGNITION_RUNTIME_API.md)
- [Database Schema](../03-technical/DATABASE_SCHEMA.md)
- [Model Evaluation & Training Specification](../04-ai-recognition/MODEL_EVALUATION.md)
- [Testing Strategy](../05-development/TESTING_STRATEGY.md)
