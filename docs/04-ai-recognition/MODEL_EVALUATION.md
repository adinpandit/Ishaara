# Model Evaluation, Training & Dataset Specification

- **Purpose:** Canonical AI recognition specification for Ishaara's custom lightweight ISL MLP model (dataset, CC BY 4.0 attribution, 11-sign vocabulary, 126-D MediaPipe HandLandmarker preprocessing, training, evaluation, and handoff artifacts), alongside Phase 0 comparative evaluation records.
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Documentation Index](../README.md) | [Team Handoff](../TEAM_HANDOFF.md) | [PRD](../01-product/PRD.md) | [MVP Implementation Plan](../01-product/MVP_PLAN.md) | [TRD](../02-architecture/TRD.md) | [Recognition Runtime API](../03-technical/RECOGNITION_RUNTIME_API.md) | [Testing Strategy](../05-development/TESTING_STRATEGY.md)

> **Current Status (`2026-12-19`):**
> - **Evaluated:** Read-only Python 3.11 Apple Silicon (`arm64`) wheel compatibility audit and comparative ISL model evaluation (AI4Bharat INCLUDE vs VSRS V1).
> - **Planned / Pending verification:** Dataset download, custom lightweight ISL MLP training, offline test-set evaluation, live multi-signer CPU webcam benchmarking, and threshold calibration have **not** been executed yet. **Zero measured accuracy or live latency figures exist today.**

---

## 1. Selected MVP AI Strategy (ISL-First)

- **Primary Recognition Target (`Planned`):** **Custom lightweight ISL MLP (`isl-include11-mlp-v1`)** trained cleanly from scratch by Developer 2 on an **11-sign subset of the AI4Bharat INCLUDE dataset (CC BY 4.0)**.
- **Why Custom Lightweight MLP Instead of External VSRS V1 Weights (`Evaluated`):**
  - During Phase 0 Step 3 inspection (`2026-12-19`), **`YojitArora/VSRS-V1-Models`** on Hugging Face was verified to have **no explicit model-artifact license** (`CardData` omits `license:`; README states dataset CC BY 4.0 is separate from model artifact licensing) AND its linked source repo (`github.com/YojitArora/VSRS`) returns **`HTTP 404`**.
  - **Policy:** **VSRS V1 pretrained weights must NOT be redistributed or bundled** in GitHub, S3, or the Chrome extension. Training our own clean-room lightweight MLP on the **CC BY 4.0** AI4Bharat INCLUDE dataset provides unambiguous licensing, full source reproducibility, exact `scikit-learn` / `mediapipe` version control, and CPU real-time efficiency.
- **Fallback Reference (`Evaluated`):** **AI4Bharat INCLUDE (`include50_no_cnn_transformer_small.pth`, MIT license)** — confirmed live (`HTTP 206`, `45.6 MB`) on W&B, kept only as a fallback due to 2021 legacy MediaPipe (`upper_body_only=True` removal), fixed `1920×1080` scaling, eval-time `F.dropout` bug, and offline clip-segmentation mismatch.
- **ASL Status (`Planned` / Deferred):** Deferred behind future validation; UI must display ASL as `Unavailable` or `Experimental` until an ASL model clears independent validation and licensing review.

---

## 2. Dataset Source, License & Mandatory Attribution

- **Dataset:** **INCLUDE / INCLUDE-50** (Indian Sign Language Recognition dataset)
- **Authors & Publication:** Advaith Sridhar, Rohith Gandhi Ganesan, Pratyush Kumar, Mitesh Khapra — *"INCLUDE: A Large Scale Dataset for Indian Sign Language Recognition"*, ACM Multimedia 2020.
- **DOI:** `https://doi.org/10.1145/3394171.3413528`
- **Official Dataset Archive:** Zenodo Record `4010759` (`https://zenodo.org/records/4010759`)
- **Dataset Metadata & Splits Reference:** `https://huggingface.co/datasets/ai4bharat/INCLUDE`
- **Dataset License:** **Creative Commons Attribution 4.0 International (CC BY 4.0)**
- **Mandatory Attribution Requirements:**
  - Credit AI4Bharat / Sridhar et al. (ACM MM 2020) and link Zenodo `4010759` and the CC BY 4.0 license in repository docs, model metadata (`model_config.yaml`), and demo credits.
  - Keep raw dataset videos strictly outside Git (never commit videos or extracted dataset frames).

---

## 3. Initial Vocabulary (11 Isolated ISL Signs)

The initial MVP vocabulary targets **11 isolated ISL signs** selected from **INCLUDE / INCLUDE-50**:

| Index | Canonical Sign Gloss (`labels.json`) | Notes |
| ---: | --- | --- |
| 0 | `cellphone` | Isolated sign |
| 1 | `good` | Isolated sign |
| 2 | `hello` | Isolated sign |
| 3 | `house` | Isolated sign |
| 4 | `i` | Isolated sign |
| 5 | `loud` | Isolated sign |
| 6 | `quiet` | Isolated sign |
| 7 | `red` | Isolated sign |
| 8 | `shoes` | Isolated sign |
| 9 | `teacher` | Isolated sign |
| 10 | `time` | Isolated sign |

- **Strict Metadata Rule:** Exact class ordering at runtime **must** be loaded dynamically from Developer 2's validated `recognition/isl/labels.json` (never hardcoded in the Chrome extension).
- **Explicit Limitation:** Static/hold-dominant isolated-sign classification only—not continuous ISL translation, grammar, or open-domain conversation.

---

## 4. Feature Extraction & Normalization Pipeline (`Planned`)

Developer 2 must implement a single deterministic module (`recognition/isl/preprocessing.py`) shared identically by offline dataset training and live CPU inference:

### 4.1 Landmark Extraction
- **Extractor:** **MediaPipe HandLandmarker** (Tasks API, `hand_landmarker.task`), configured for up to **2 hands** per RGB frame.
- **Input Orientation:** Unmirrored native camera frame (`expects_mirrored: false` in `model_config.yaml`; Chrome Side Panel preview mirroring is display-only CSS).
- **Feature Vector Dimension:** **`126` floats (`float32`)** = `21 landmarks × 3 coordinates (x, y, z) × 2 hands`.
- **Canonical Slot Ordering:**
  - Features **`0–62`**: **Right hand** (`21 × 3`, flattened `[x0, y0, z0, ..., x20, y20, z20]`).
  - Features **`63–125`**: **Left hand** (`21 × 3`, flattened `[x0, y0, z0, ..., x20, y20, z20]`).
- **Missing Hand & No-Hand Handling:**
  - If only one hand is detected, populate its assigned slot (`0–62` or `63–125`) and **zero-pad** the absent hand's 63 features.
  - If **zero hands** are detected, return explicit `no_hands` (`None`) rather than passing an all-zero vector to the classifier, and clear the live 5-frame rolling probability buffer.

### 4.2 Normalization
1. **Wrist-Centered Coordinate Translation (per detected hand):** Subtract landmark `0` (wrist `(x0, y0, z0)`) from all 21 landmarks of that hand so the wrist sits at `(0, 0, 0)`.
2. **Maximum-Radius Scale Normalization (per detected hand):** Compute `max_radius = max(sqrt(dx^2 + dy^2 + dz^2))` over the hand's 21 translated landmarks. Divide all coordinates of that hand by `max_radius` (guarding `max_radius < 1e-6` to prevent division by zero).
3. **Feature Standardization:** Apply a `scikit-learn` `StandardScaler` fitted **exclusively on the training partition** (never fit on validation or test partitions).

---

## 5. Custom Lightweight MLP Architecture & Training Process (`Planned`)

### 5.1 Model Architecture (CPU Target)
- **Framework:** `scikit-learn` (`MLPClassifier`) + `StandardScaler`, serialized via `joblib` with SHA-256 verification.
- **Topology:**
  ```text
  Input (126 features) -> Dense(256, ReLU) -> Dense(128, ReLU) -> Output(11 classes, Softmax)
  ```
- **Baseline Hyperparameters (starting point for Phase 0 calibration):**
  - `hidden_layer_sizes=(256, 128)`
  - `activation="relu"`
  - `solver="adam"`
  - `alpha=0.01` (L2 regularization)
  - `max_iter=500`, `early_stopping=True` (or monitored on held-out validation split)
  - `random_state=42`
- **Why CPU MLP:** Lightweight (`~1 MB` expected artifact size), sub-millisecond forward pass on Apple Silicon CPU, zero PyTorch/TensorFlow bloat, and well-suited to the initial **`3–5 FPS`** HTTP `POST /predict` runtime budget.

### 5.2 Training Process & Anti-Leakage Rules
1. **Partitioning:** Split at the **video level (and signer-aware where metadata allows)** into `train` / `val` / `test` BEFORE frame sampling. Frames from the same source video **must never** appear in more than one split.
2. **Frame Sampling:** Sample representative signing frames uniformly from the active middle window of each isolated clip (e.g., ~40%–60% of clip duration, excluding idle start/end frames), recording exact sampling parameters in `model_config.yaml`.
3. **Fitting:** Fit `StandardScaler` on `train` features only; train `MLPClassifier` on scaled `train` features; tune regularization and select model strictly on `val` (never tune on `test`).
4. **Live Prediction Stabilization:** At inference time, average class probability vectors across a **five-frame rolling probability buffer** (`RECOGNITION_SMOOTHING_FRAMES=5`), clearing the buffer immediately on `no_hands`, then gate against the model's calibrated threshold and apply cooldown suppression (`RECOGNITION_COOLDOWN_MS=1000`).

---

## 6. Host Environment & Python 3.11 Compatibility (`Evaluated` / `Pending verification`)

- **Verified host machine:** `macOS 27.2.1` (`arm64` Apple Silicon), host `Python 3.14.10` (**do not use** for recognition), `Homebrew` available.
- **Target environment (`.venv-isl`, native `arm64` Python `3.11.x`):**
  - `mediapipe==0.10.21` (native `arm64` `cp311` wheel; supports MediaPipe Tasks `HandLandmarker`)
  - `numpy==1.26.4` (`<2.0`, ABI-safe with `mediapipe==0.10.21`)
  - `protobuf>=4.25.3,<5.0`
  - `opencv-contrib-python` (`4.10.0.84` or `4.11.0.86`; single `cv2` variant only—never mix with `opencv-python-headless`)
  - `scikit-learn` (pin exact `1.5.x` or `1.6.x` minor version identically between training and `inference_server.py`)
  - `joblib>=1.4,<2.0`, `fastapi`, `uvicorn`, `pydantic`
- **No TensorFlow / No PyTorch required** for the primary custom ISL MLP runtime (keeping `.venv-isl` minimal and conflict-free).

---

## 7. Evaluation Strategy & Model Artifact Requirements (`Planned`)

### 7.1 Mandatory Evaluation Protocol (Before Marking Model `validated`)
1. Record exact dataset source (Zenodo `4010759`), split manifest, Python/package versions, training commit hash, and artifact SHA-256.
2. Evaluate on the held-out **test split** (unseen videos/signers): report per-class precision, recall, F1, macro-F1, and full 11×11 confusion matrix.
3. Run **negative / out-of-vocabulary rejection tests** (resting hands, waving, random everyday hand motions, non-supported signs) to measure false-acceptance rate and empirically select the authoritative **`calibrated_threshold`** and safe **`threshold_bounds`** (never assume `.env.example`'s `0.75` fallback is optimal).
4. Run **live `arm64` CPU webcam tests** at `3–5 FPS` across `>= 2` signers, varied lighting, backgrounds, camera distances, and handedness. Measure frame capture → MediaPipe → MLP → 5-frame aggregation latency end-to-end.
5. Never report offline test-split accuracy as live webcam accuracy.

### 7.2 Required Handoff Artifacts (Developer 2 → Developer 1)
1. **`./models/isl/model.joblib`** *(outside Git)*: `{"model", "scaler", "classes", "sklearn_version", "feature_dim": 126, "model_id": "isl-include11-mlp-v1", "model_version": "1.0.0"}` + verified SHA-256.
2. **`./models/isl/hand_landmarker.task`** *(outside Git)*: pinned MediaPipe HandLandmarker asset + verified SHA-256.
3. **`recognition/isl/labels.json`**: exact ordered 11-sign label map matching `classes`.
4. **`recognition/isl/model_config.yaml`**: `model_id`, `version`, `status`, `artifact_sha256`, `hand_landmarker_sha256`, `sklearn_version`, `mediapipe_version`, `calibrated_threshold`, `threshold_bounds`, `expects_mirrored: false`, `smoothing_window_frames: 5`, `cooldown_ms: 1000`, `supports_landmarks`, `license_notes` (CC BY 4.0 attribution).
5. **`recognition/isl/preprocessing.py` & `recognition/isl/adapter.py`**: shared extraction/normalization + adapter contract verifying SHA-256 before `joblib.load()` + `pytest` unit tests.

### 7.3 Measured Results Ledger (`Pending verification`)

| Model ID | Dataset & Split | Artifact SHA-256 | Calibrated Threshold | Offline Test Acc / Macro-F1 | Unknown-Sign Rejection Rate | Live Webcam Accuracy (`>= 2` Signers) | Median CPU Latency (ms) | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `isl-include11-mlp-v1` *(Custom MLP)* | INCLUDE 11-sign subset (CC BY 4.0) | *Pending* | *Pending* | *Pending* | *Pending* | *Pending* | *Pending* | **Planned** |

---

## 8. Phase 0 Comparative Reference Record (`Evaluated` — Do Not Redistribute VSRS Weights)

Summary of external candidates audited read-only on `2026-12-19`:

| Candidate | Verified Findings (`2026-12-19`) | Disposition for Ishaara MVP |
| --- | --- | --- |
| **VSRS V1** (`YojitArora/VSRS-V1-Models`, SHA `85454d47...`) | `1.08 MB` `mlp/model.joblib` + `hand_landmarker.task` on HF; 11 signs, 126-D features, 5-frame buffer. **Missing/unclear model-weight license** and **linked GitHub repo `YojitArora/VSRS` returns `HTTP 404`**. | **Do NOT redistribute or bundle weights.** Architectural reference only; superseded by our clean-room custom MLP trained on CC BY 4.0 INCLUDE. |
| **AI4Bharat INCLUDE** (`AI4Bharat/INCLUDE`, commit `df348f4a...`, 2021-05-16) | **MIT** code/weights + **CC BY 4.0** dataset; 6 live (`HTTP 206`) `no_cnn` PyTorch `.pth` checkpoints (`45.6–205.8 MB`); 4 `use_cnn` entries are `"link"` placeholders. Legacy 2021 MediaPipe `upper_body_only=True` removed, fixed `1920×1080` scaling, eval-time `F.dropout` bug, offline clip-only design. | **Dataset adopted (CC BY 4.0);** `include50_no_cnn_transformer_small.pth` retained only as a documented **MIT fallback**. |
| **ASL Candidates** (`WLASL Pose-TGCN`, `SPOBET`) | Subject to **C-UDA non-commercial** restrictions; OpenPose `arm64` incompatibility (`Pose-TGCN`) and TensorFlow isolation overhead (`SPOBET`). | **Deferred** beyond ISL-first MVP. |

---

## 9. Sources & References

- AI4Bharat INCLUDE Dataset (Zenodo `4010759`, CC BY 4.0): `https://zenodo.org/records/4010759`
- Sridhar et al. (2020), ACM Multimedia: `https://doi.org/10.1145/3394171.3413528`
- AI4Bharat INCLUDE Repository (MIT): `https://github.com/AI4Bharat/INCLUDE` | `https://huggingface.co/datasets/ai4bharat/INCLUDE`
- MediaPipe HandLandmarker Documentation: `https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker`
- VSRS V1 Model Card *(architectural reference only — weights not redistributed)*: `https://huggingface.co/YojitArora/VSRS-V1-Models`
- [Team Handoff Guide](../TEAM_HANDOFF.md)
- [Technical Requirements Document](../02-architecture/TRD.md)
- [Recognition Runtime API](../03-technical/RECOGNITION_RUNTIME_API.md)
- [Testing Strategy](../05-development/TESTING_STRATEGY.md)
