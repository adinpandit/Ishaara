# Ishaara — Two-Person Team Handoff Guide

- **Purpose:** Provide a single, authoritative onboarding and integration guide for Ishaara's two-person hackathon workflow—splitting Chrome extension/application integration (**Developer 1**) from custom ISL ML model creation and training (**Developer 2**).
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Documentation Index](./README.md) | [PRD](./01-product/PRD.md) | [UX Requirements](./01-product/UX_REQUIREMENTS.md) | [TRD](./02-architecture/TRD.md) | [ADR-0001](./02-architecture/adr/0001-local-webcam-and-side-panel-ux.md) | [API Specification](./03-technical/API_SPECIFICATION.md) | [Recognition Runtime API](./03-technical/RECOGNITION_RUNTIME_API.md) | [Frontend Design Spec](./03-technical/FRONTEND_DESIGN_SPEC.md) | [Model Evaluation & Training Spec](./04-ai-recognition/MODEL_EVALUATION.md)

> **Status Labels Used Throughout This Document:**
> - **Implemented** — Working code or artifact exists and is verified in the repository.
> - **Evaluated** — Read-only research, design, or audit completed and documented.
> - **Planned** — Approved in specifications; not yet implemented in code.
> - **Pending verification** — Depends on live hardware, browser, environment, or API validation before sign-off.

---

## 1. What Ishaara Does

**Ishaara** is an accessible **Chrome Extension (Manifest V3)** prototype for **Indian Sign Language (ISL)** recognition during online video communication.

1. A signer performs isolated ISL signs from an explicit **11-sign initial vocabulary** in front of their own **Local Webcam** (`getUserMedia`), owned exclusively by the Chrome **Side Panel**.
2. Sampled frames (`3–5 FPS` initial target) are sent strictly over local loopback (`http://127.0.0.1:8001/predict`) to a **FastAPI local recognition runtime** running on **CPU**.
3. The local runtime extracts **126-dimensional hand landmarks** using **MediaPipe HandLandmarker**, runs our custom lightweight **MLP** classifier, applies a **five-frame rolling probability buffer**, confidence gating, and cooldown suppression, and immediately discards raw frames (zero raw video storage or upload).
4. Accepted sign glosses render directly in **English** (zero network translation call), or translate asynchronously via the **FastAPI backend (`/api/v1`)** and Sarvam AI into **Hindi (`हिन्दी`)** or **Marathi (`मराठी`)**, with optional Text-to-Speech (Sarvam Bulbul primary + Chrome Web Speech API fallback).
5. Captions appear in the persistent **Side Panel** (works on any tab in **Standalone Mode**) and optionally in a Shadow-DOM **In-Page Caption Overlay** on **Zoom Web** (`*.zoom.us`) tabs.

**Explicit MVP Limitations:** Isolated 11-sign ISL prototype only—not unrestricted continuous sign-language translation, not for medical/legal/emergency interpretation, no Zoom desktop client support, no remote Zoom participant video capture, and ASL is deferred behind future validation.

---

## 2. Current Project Status (Verified Fact vs Planned Work)

| Workstream | Current Status | Verified State as of `2026-12-19` |
| --- | --- | --- |
| **Product, UX & Frontend Specs** | **Evaluated** | Complete & approved across [PRD.md](./01-product/PRD.md), [USER_FLOWS.md](./01-product/USER_FLOWS.md), [UX_REQUIREMENTS.md](./01-product/UX_REQUIREMENTS.md), [FRONTEND_DESIGN_SPEC.md](./03-technical/FRONTEND_DESIGN_SPEC.md), [UI_COMPONENT_INVENTORY.md](./03-technical/UI_COMPONENT_INVENTORY.md), [GLOSSARY.md](./02-architecture/GLOSSARY.md), and [ADR-0001](./02-architecture/adr/0001-local-webcam-and-side-panel-ux.md). |
| **API, DB & Local Runtime Contracts** | **Evaluated** | Reconciled across [API_SPECIFICATION.md](./03-technical/API_SPECIFICATION.md), [RECOGNITION_RUNTIME_API.md](./03-technical/RECOGNITION_RUNTIME_API.md), [DATABASE_SCHEMA.md](./03-technical/DATABASE_SCHEMA.md), [TRD.md](./02-architecture/TRD.md), and [FILE_STRUCTURE.md](./03-technical/FILE_STRUCTURE.md). |
| **Phase 0 Model & Python Compatibility Audit** | **Evaluated** | Read-only Apple Silicon (`arm64`) Python 3.11 wheel audit and comparative ISL model evaluation (AI4Bharat INCLUDE vs VSRS V1) completed in [MODEL_EVALUATION.md](./04-ai-recognition/MODEL_EVALUATION.md). |
| **Repository Source Tree (`backend/`, `extension/`, `recognition/`, `infrastructure/`, `scripts/`, `tests/`)** | **Planned** | **All 59 scaffold files + `docker-compose.yml` are currently `0 B` empty files.** Zero application, extension, backend, or ML code has been written yet. |
| **Python 3.11 Environment & ML Dependencies** | **Pending verification** | Host Mac (`arm64`) has system `Python 3.14.10` (unsuitable for MediaPipe). Native `arm64` Python 3.11 venv not yet created or installed. |
| **Custom ISL MLP Model Training & Live Webcam Evaluation** | **Planned / Pending verification** | Dataset not yet downloaded; custom lightweight MLP not yet trained; zero measured live webcam accuracy or latency figures exist yet. |
| **Sarvam API Live Key & Chrome MV3 Verification** | **Pending verification** | Sarvam translation/TTS calls and Chrome Side Panel `getUserMedia()` + localhost access have not yet been verified live. |

---

## 3. Locked Architecture & Licensing Decisions

Do not silently alter these established decisions:

- **Project Name & Platform:** **Ishaara** — Chrome Extension (Manifest V3: lightweight **Popup**, persistent **Side Panel** as sole `MediaStream` owner, optional Shadow-DOM **In-Page Caption Overlay** on `*.zoom.us` only, and **Standalone Mode** on all other tabs).
- **Primary Sign Language:** **Indian Sign Language (ISL)** first. ASL is deferred and must be displayed as `Unavailable` / `Experimental` until independently validated.
- **Training Dataset & Attribution:** **AI4Bharat INCLUDE** (Zenodo `4010759`, Sridhar et al., ACM MM 2020, DOI `10.1145/3394171.3413528`) — **CC BY 4.0** attribution is mandatory in repository docs and demo materials.
- **VSRS V1 Legal Boundary:** **VSRS V1 pretrained weights (`YojitArora/VSRS-V1-Models`) MUST NOT be redistributed or bundled** in GitHub, S3, or the Chrome extension because their model-artifact license is missing/unclear (and the upstream GitHub repo `github.com/YojitArora/VSRS` returns `HTTP 404`). Instead, Developer 2 trains our own clean-room custom lightweight MLP from the **CC BY 4.0** AI4Bharat INCLUDE dataset.
- **Custom Model Specification:** Lightweight CPU **MLP** (`126 → 256 → 128 → 11`, `scikit-learn` + `StandardScaler`), initial **11-sign** ISL vocabulary, **MediaPipe HandLandmarker** 126-D hand features (`0–62` Right hand, `63–125` Left hand, zero-padded missing hand, wrist-centered translation + max-radius scale normalization).
- **Runtime & Stabilization:** Dedicated local **FastAPI** recognition service on **`127.0.0.1:8001`** (never `0.0.0.0`), **CPU** inference, initial **`3–5 FPS`** HTTP `POST /predict` target, **five-frame rolling probability buffer** (clears when no hands detected), per-model `calibrated_threshold` in `model_config.yaml` (`.env.example` `0.75` is global fallback only), and cooldown deduplication.
- **Backend & Persistence:** FastAPI `/api/v1` backend (`POST /translations`, `POST /tts` preferring Sarvam `bulbul:v4-flash` subject to live verification with Chrome Web Speech fallback, `GET`/`PUT`/`DELETE /preferences` with `theme` support). Primary MVP persistence is `chrome.storage.local` with optional feature-flagged DynamoDB sync; **PostgreSQL (`DATABASE_URL`) is out of scope for MVP**.
- **Privacy Baseline:** Zero raw video or camera frame upload/storage by default; `SARVAM_API_KEY` stays strictly server-side; local runtime requires per-install/session auth token + strict `chrome-extension://` origin validation (never relying on CORS alone).

---

## 4. Parallel Development Split (Two-Person Workflow)

### Developer 1 — Chrome Extension, FastAPI Backend & Local Runtime Integration (`Planned`)

**Owned directories:** `extension/`, `backend/`, `recognition/runtime/inference_server.py`, `recognition/common/` (smoothing/confidence/prediction contracts coordinated with Dev 2).

**Core responsibilities:**
1. **Chrome Extension (Manifest V3, React + TypeScript + Vite):**
   - Implement **Popup** (`extension/src/popup/`): status card, direct `chrome.sidePanel.open()`, active-session Pause/Resume, Stop & Release Camera, Zoom Overlay toggle, Settings deep-link (`chrome.storage.session`).
   - Implement **Side Panel** (`extension/src/sidepanel/`, replacing superseded `0 B` `extension/src/options/Options.tsx` scaffold): 3-step inline onboarding, sole `getUserMedia` `MediaStream` owner + deterministic cleanup (`pagehide`/`beforeunload` + `port.onDisconnect`), collapsible display-mirrored `16:9` preview (sending unmirrored frames to inference), `ISL` selector (metadata-driven, zero hardcoded labels), **Supported Vocabulary** drawer, **Active Caption** + **Session Caption Feed** (`captions_enabled = false` hides captions without stopping recognition/TTS or building hidden history), **TTS** controller (max-2 bounded FIFO queue, Sarvam primary + Web Speech fallback, skip auto-TTS on Hindi/Marathi translation failure with labeled `Replay (English)`), runtime-accurate **Data-Flow Indicator**, and 4-section **Settings Drawer** (including collapsed session-only Demo & Diagnostics).
   - Implement **Zoom Web Shadow-DOM Overlay** (`extension/src/content/`): active `*.zoom.us` tab only, positioned safely above Zoom toolbar, draggable + Top/Bottom keyboard snap, manual-hide persistence, resilient fallback to **Standalone Mode**.
   - Enforce all WCAG 2.1 AA / AAA caption contrast, Devanagari typography, `320px` / `200%` scaling, keyboard/shortcut, and `aria-live` criteria in [UX_REQUIREMENTS.md](./01-product/UX_REQUIREMENTS.md) (`UX-12`).
2. **Local Recognition Runtime Wrapper (`recognition/runtime/inference_server.py`):**
   - Implement FastAPI server bound strictly to `127.0.0.1:8001` per [RECOGNITION_RUNTIME_API.md](./03-technical/RECOGNITION_RUNTIME_API.md).
   - Implement auth token (`hmac.compare_digest`), strict `Origin`/`Host` checks, payload size/rate bounds, `GET /health`, `GET /models`, `POST /models/select`, `POST /sessions`, `DELETE /sessions/{session_id}`, and `POST /predict`.
   - Implement `recognition/common/` (`prediction.py`, `temporal_smoothing.py`, `confidence.py`) supporting the five-frame rolling probability buffer (clearing on `no_hands`), per-model `calibrated_threshold` + ephemeral `threshold_override`, and cooldown suppression.
   - Build a **mock/stub adapter** behind the adapter contract so extension + runtime integration can proceed in parallel before Developer 2 delivers the trained model!
3. **FastAPI Backend (`backend/`):**
   - Implement `/api/v1` endpoints per [API_SPECIFICATION.md](./03-technical/API_SPECIFICATION.md): `GET /health`, `GET /models`, `POST /translations` (Sarvam `en-IN → hi-IN/mr-IN`), `POST /tts` (Sarvam Bulbul `en-IN/hi-IN/mr-IN`, normalized base64 WAV, `<= 200` chars, bounded timeout), `GET/PUT/DELETE /preferences` (optional feature-flagged sync), and `POST/DELETE /sessions`.

### Developer 2 — Custom ISL ML Model Creation, Training & Evaluation (`Planned`)

**Owned directories:** `recognition/isl/`, `recognition/evaluation/`, `recognition/runtime/webcam.py`, `scripts/verify_model_files.py`.

**Core responsibilities:**
1. **Python 3.11 Environment & Dataset Curation:**
   - Provision isolated native `arm64` **Python 3.11** venv (`.venv-isl`: `mediapipe==0.10.21`, `numpy==1.26.4`, `protobuf>=4.25.3,<5`, `opencv-contrib-python`, `scikit-learn`, `joblib`).
   - Download **AI4Bharat INCLUDE** videos for the **11 target ISL signs** (`cellphone`, `good`, `hello`, `house`, `i`, `loud`, `quiet`, `red`, `shoes`, `teacher`, `time`) from Zenodo `4010759` (**keep dataset strictly outside Git**).
   - Create clean **video-level / signer-aware train/validation/test splits** with **zero frame leakage** from the same video across partitions.
2. **Deterministic Feature Extraction & Normalization (`recognition/isl/preprocessing.py`):**
   - Implement **MediaPipe HandLandmarker** (`hand_landmarker.task`) extraction producing a **126-dimensional float32 vector**:
     - Features `0–62`: Right-hand 21 landmarks × `(x, y, z)`
     - Features `63–125`: Left-hand 21 landmarks × `(x, y, z)`
     - Missing hand slot: zero-padded (`63` zeros).
     - Explicit `no_hands` signal when zero hands are detected.
   - Implement per-hand **wrist-centered translation** + **maximum-radius L2 scale normalization** (guarding `radius == 0`), plus `StandardScaler` fitted **strictly on training features only**.
   - Ensure the exact same `preprocessing.py` module runs identically in training AND live inference (`recognition/isl/adapter.py`)!
3. **Lightweight MLP Training & Calibration:**
   - Train `scikit-learn` `MLPClassifier(hidden_layer_sizes=(256, 128), activation='relu', solver='adam', alpha=0.01, max_iter=500, random_state=42)` on CPU.
   - Evaluate on held-out test clips **and** live multi-signer webcam sessions (including deliberate resting-hand / random non-sign negatives) to measure per-class precision/recall/F1, confusion matrix, unknown-sign rejection rate, and CPU latency.
   - Calibrate the authoritative `calibrated_threshold` and safe `threshold_bounds` (do not assume `0.75` is optimal).
4. **Adapter & Handoff Package (`recognition/isl/`):**
   - Implement `recognition/isl/adapter.py` conforming to the adapter contract in [TRD.md](./02-architecture/TRD.md) §4 (`load`, `preprocess`, `predict`, `supported_labels`, `health_check`), verifying artifact SHA-256 before `joblib.load()`.

---

## 5. Exact Expected Deliverables & Handoff Artifacts

### Developer 1 Deliverables (`Planned`)
| Deliverable | Location | Acceptance Check |
| --- | --- | --- |
| Chrome MV3 Extension (Popup, Side Panel, Zoom Overlay) | `extension/` | Passes `Vitest` unit/component tests, WCAG AA/AAA & `320px`/`200%` checks, deterministic camera track release on Stop/Close, works in Zoom Web & Standalone Mode. |
| Local Recognition Runtime Server | `recognition/runtime/inference_server.py` | Binds strictly `127.0.0.1:8001`, enforces auth + Origin/Host checks, serves all 6 endpoints in [RECOGNITION_RUNTIME_API.md](./03-technical/RECOGNITION_RUNTIME_API.md), zero frame persistence. |
| Shared Smoothing & Confidence Module | `recognition/common/` | Passes `pytest` for 5-frame rolling mean buffer, `no_hands` buffer reset, threshold gating, and cooldown suppression. |
| FastAPI Backend (`/api/v1`) | `backend/` | Passes `pytest` with mocked Sarvam responses/timeouts, `POST /translations`, `POST /tts`, `GET/PUT/DELETE /preferences`, server-side `SARVAM_API_KEY`. |

### Developer 2 Deliverables (`Planned` — Model Handoff Bundle)
| Deliverable | Location | Exact Requirement |
| --- | --- | --- |
| Trained Model Bundle *(outside Git)* | Local `./models/isl/model.joblib` (ignored by `.gitignore`) | Serialized dict `{ "model": MLPClassifier, "scaler": StandardScaler, "classes": list[str], "sklearn_version": str, "feature_dim": 126, "model_id": "isl-include11-mlp-v1", "model_version": "1.0.0" }`. |
| MediaPipe Task Asset *(outside Git)* | Local `./models/isl/hand_landmarker.task` | Pinned MediaPipe HandLandmarker model + SHA-256 recorded in `model_config.yaml`. |
| Validated Label Map | `recognition/isl/labels.json` | Ordered JSON list/map matching `classes` exactly (11 signs). |
| Model Configuration | `recognition/isl/model_config.yaml` | `model_id`, `version`, `status`, `artifact_sha256`, `hand_landmarker_sha256`, `sklearn_version`, `mediapipe_version`, `calibrated_threshold`, `threshold_bounds`, `expects_mirrored: false`, `smoothing_window_frames: 5`, `cooldown_ms: 1000`, `license_notes` (CC BY 4.0 attribution). |
| Preprocessing & Adapter Modules | `recognition/isl/preprocessing.py`, `recognition/isl/adapter.py` | Deterministic 126-D extraction + normalization + adapter contract + SHA-256 check before load + unit tests (`pytest`). |
| Evaluation Report | `docs/04-ai-recognition/MODEL_EVALUATION.md` §7 + test fixtures | Real measured test-set confusion matrix, multi-signer live webcam accuracy, unknown-sign rejection rate, and CPU latency on `arm64`. |

---

## 6. Integration Contract Summary (Dev 1 ↔ Dev 2 Seam)

### 6.1 Python Adapter Seam (`recognition/isl/adapter.py`)
Developer 1's `inference_server.py` calls Developer 2's adapter exclusively through this contract:
- `load(config_path: str, device: str = "cpu") -> None` *(verifies SHA-256 before loading `model.joblib` and `hand_landmarker.task`)*
- `preprocess(frame_bgr: np.ndarray) -> tuple[np.ndarray | None, list | None]` *(returns `(features_126, optional_landmarks)` or `(None, None)` when no hands are detected)*
- `predict_proba(features_126: np.ndarray) -> dict[str, float]` *(returns class probabilities over `supported_labels()` for feeding into the 5-frame rolling buffer)*
- `supported_labels() -> list[str]`
- `health_check() -> dict`

### 6.2 Local Runtime HTTP Contract (`http://127.0.0.1:8001`)
Full schema lives in [RECOGNITION_RUNTIME_API.md](./03-technical/RECOGNITION_RUNTIME_API.md). Key integration rules:
- **Request (`POST /predict`):** `Authorization: Bearer <token>`, `Origin: chrome-extension://<id>`, JSON `{ session_id, input_sign_language: "ISL", frame_base64, mime_type, timestamp_ms, include_landmarks, threshold_override }`.
- **Response (`200 OK`):** `{ session_id, language: "ISL", state, label, confidence, active_threshold, threshold_override_active, is_accepted, timestamp_ms, model_id, model_version, latency_ms, landmarks }`.
- **State Mapping:**
  - `no_hands`: Clears the 5-frame rolling probability buffer; UI shows `"Ready — show hands in frame"`.
  - `stabilizing`: Buffer has `1–4` valid frames; UI shows `"Recognizing…"`.
  - `rejected`: 5-frame averaged max probability `< active_threshold`; UI shows transient `"Sign not recognized"` pill ONLY (never updates captions, translation, or TTS).
  - `cooldown`: Accepted label matches prior accepted label inside cooldown window; silently deduplicated.
  - `accepted`: 5-frame averaged max probability `>= active_threshold`; UI renders English gloss immediately or dispatches async Hindi/Marathi translation.
- **Error Responses:** `401 UNAUTHORIZED`, `403 FORBIDDEN_ORIGIN`, `400 INVALID_REQUEST` / `INVALID_FRAME`, `413 PAYLOAD_TOO_LARGE`, `404 SESSION_NOT_FOUND`, `503 MODEL_UNAVAILABLE`, `429 RATE_LIMITED`, `500 INTERNAL_ERROR`.

---

## 7. Current Technical Blockers & Verification Gates (`Pending verification`)

| # | Blocker / Verification Gate | Owner | Resolution Required |
| --- | --- | --- | --- |
| **1** | **Python 3.11 Provisioning on Apple Silicon (`arm64`)** | Dev 1 + Dev 2 | Host system runs `Python 3.14.10` (incompatible with MediaPipe). Provision native `arm64` Python 3.11 (`brew install python@3.11`) and verify `mediapipe==0.10.21`, `numpy==1.26.4`, `opencv-contrib-python`, and `scikit-learn` wheels. |
| **2** | **INCLUDE Dataset Download & Clean Split Curation** | Dev 2 | Download 11-sign subset from Zenodo `4010759` locally outside Git; verify exact video-level/signer splits with zero leakage. |
| **3** | **Live Webcam Accuracy, Unknown-Sign Rejection & Latency** | Dev 2 | Measure actual CPU latency (target 3–5 FPS / 1–2s caption update) and unknown-sign false-accept rate across `>= 2` signers to calibrate `calibrated_threshold`. |
| **4** | **Chrome MV3 Side Panel `getUserMedia()` & Localhost Access** | Dev 1 | Verify inline camera permission prompt inside Chrome Side Panel (or activate one-time origin-permission helper tab fallback) and verify `fetch("http://127.0.0.1:8001/...")` on target Chrome version. |
| **5** | **Sarvam AI Live API Verification** | Dev 1 | Verify `POST /translate` (`en-IN` → `hi-IN`/`mr-IN`) and `POST /text-to-speech` (`bulbul:v4-flash` / speaker IDs) with a local `SARVAM_API_KEY` in `.env`. |
| **6** | **Zoom Web Shadow-DOM Overlay Compatibility** | Dev 1 | Verify Shadow-DOM mounting above Zoom Web's bottom toolbar on a live `*.zoom.us` meeting tab without affecting Zoom controls. |

---

## 8. References

- [Master Documentation Index](./README.md)
- [Product Requirements Document](./01-product/PRD.md)
- [UX Requirements](./01-product/UX_REQUIREMENTS.md)
- [Technical Requirements Document](./02-architecture/TRD.md)
- [API Specification](./03-technical/API_SPECIFICATION.md)
- [Recognition Runtime API](./03-technical/RECOGNITION_RUNTIME_API.md)
- [Model Evaluation & Training Specification](./04-ai-recognition/MODEL_EVALUATION.md)
- [Testing Strategy](./05-development/TESTING_STRATEGY.md)
