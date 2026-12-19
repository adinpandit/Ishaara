# Local Recognition Runtime API Specification

- **Purpose:** Specify the local loopback HTTP/IPC contract, security controls, session lifecycle, metadata schema, and frame-prediction protocol for `recognition/runtime/inference_server.py`.
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Documentation Index](../README.md) | [Team Handoff](../TEAM_HANDOFF.md) | [TRD](../02-architecture/TRD.md) | [API Specification](./API_SPECIFICATION.md) | [Frontend Design Spec](./FRONTEND_DESIGN_SPEC.md) | [UX Requirements](../01-product/UX_REQUIREMENTS.md) | [Model Evaluation](../04-ai-recognition/MODEL_EVALUATION.md)

---

## 1. Service Placement & Binding

- **Process:** Dedicated local Python FastAPI service implemented in `recognition/runtime/inference_server.py`, running in a pinned **Python 3.11** environment (not host Python 3.14; see [MODEL_EVALUATION.md](../04-ai-recognition/MODEL_EVALUATION.md)).
- **Network Binding (Strict Loopback):** Bind **exclusively** to `127.0.0.1:8001` (configurable locally only across loopback interfaces). **Must never bind to `0.0.0.0`**, LAN interfaces, or public ports.
- **Transport (MVP):** HTTP `POST /predict` targeting **3–5 FPS** as the initial experiment baseline. WebSocket streaming (`ws://127.0.0.1:8001/ws/predict`) is deferred and will be considered **only if** Phase 0/1 latency measurements justify it against the PRD 1–2s caption target.
- **Privacy Guarantee:** Frames are decoded in memory strictly for immediate landmark/pose extraction and inference, then discarded. **Zero raw video or frame persistence** to disk, temporary files, or logs (`STORE_RAW_VIDEO=false`, `STORE_VIDEO_FRAMES=false`).

## 2. Security, Origin Validation & Authentication

CORS is a browser safeguard and **must never be treated as a standalone security mechanism**. Every request to `127.0.0.1:8001` enforces layered controls:

1. **Per-Install / Per-Launch Authentication Token:**
   - On startup, `inference_server.py` requires or generates a high-entropy random secret token (at least 32 bytes, cryptographically random) stored locally for the runtime session—never committed to Git.
   - Every endpoint (except optional minimal `/health` liveness if explicitly scoped, or better: require auth on all mutating and inference endpoints and return only `{ "status": "ok" }` on unauthenticated `/health`) validates `Authorization: Bearer <runtime_token>` (or `X-Ishaara-Runtime-Token`) using constant-time comparison (`hmac.compare_digest`).
2. **Strict Extension-Origin Validation:**
   - Validate the `Origin` header server-side against an explicit allowlist containing only the configured Chrome extension origin (`chrome-extension://<extension-id>`).
   - Reject requests carrying unauthorized web origins (`http://*`, `https://*`) with `403 Forbidden` to mitigate cross-site localhost / DNS-rebinding attacks.
   - Configure CORS `allow_origins` strictly to the same allowlist (never `*`).
3. **Host Header Validation:**
   - Accept only `Host: 127.0.0.1:8001` (reject arbitrary hostnames to prevent DNS rebinding).
4. **Input & Resource Bounds:**
   - Reject oversized frame payloads (e.g., max `512 KB` per compressed JPEG/WebP frame) with `413 Payload Too Large`.
   - Validate image dimensions, MIME type, `session_id` format, and optional `threshold_override` range against the active model's `threshold_bounds`.
   - Apply per-session request rate caps matching the target sampling rate (e.g., max `10 req/s`) to prevent runaway loops or local DoS.
5. **Safe Model Artifact Loading:**
   - Before loading any serialized model artifact (such as Developer 2's custom `model.joblib`), verify file SHA-256 against the recorded checksum in `model_config.yaml`. Refuse to load unverified or tampered artifacts. Never redistribute or bundle unclear-license VSRS V1 pretrained weights.

### Chrome Extension Localhost Access & Verification Gate
- Extension `manifest.json` declares explicit host permission `http://127.0.0.1:8001/*` (narrowly scoped; never `<all_urls>`).
- **Phase 3 Verification Gate:** Verify `fetch("http://127.0.0.1:8001/...")` from the Chrome Side Panel (`chrome-extension://` origin) on the target Chrome version, including any Chrome Local Network Access / Private Network Access preflight behavior.

## 3. Endpoints

Base URL: `http://127.0.0.1:8001`

### 3.1 Health Check

`GET /health`

Response (`200 OK`):

```json
{
  "status": "ok",
  "service": "ishaara-recognition-runtime",
  "version": "0.1.0",
  "device": "cpu",
  "active_language": "ISL",
  "active_model_id": "isl-include11-mlp-v1",
  "active_model_status": "validated"
}
```

If no model is loaded yet, `active_language` and `active_model_id` are `null` and `active_model_status` is `"unavailable"`.

### 3.2 List Available Models & Metadata

`GET /models` *(authenticated)*

Returns live, validated metadata for each separate `ISL` and `ASL` adapter loaded from `recognition/<lang>/model_config.yaml` and `labels.json`. Never hardcodes unvalidated sign counts or claims availability before checkpoint validation.

Response (`200 OK`):

```json
{
  "models": [
    {
      "model_id": "isl-include11-mlp-v1",
      "language": "ISL",
      "version": "1.0.0",
      "status": "unavailable",
      "supported_signs": 0,
      "supported_labels": [],
      "calibrated_threshold": null,
      "threshold_bounds": {
        "min": 0.5,
        "max": 0.95
      },
      "supports_landmarks": false,
      "input_spec": {
        "expects_mirrored": false,
        "feature_dim": 126,
        "target_fps": 5,
        "smoothing_window_frames": 5,
        "cooldown_ms": 1000
      },
      "license_notes": "Custom lightweight MLP trained on AI4Bharat INCLUDE (CC BY 4.0 attribution required)",
      "unavailable_reason": "Custom ISL MLP not yet trained or validated"
    },
    {
      "model_id": "asl-candidate-tbd",
      "language": "ASL",
      "version": "pending-validation",
      "status": "unavailable",
      "supported_signs": 0,
      "supported_labels": [],
      "calibrated_threshold": null,
      "threshold_bounds": {
        "min": 0.5,
        "max": 0.95
      },
      "supports_landmarks": false,
      "input_spec": null,
      "license_notes": "Pending Phase 0 feasibility and C-UDA license verification",
      "unavailable_reason": "ASL candidate pending Phase 0 validation"
    }
  ]
}
```

Allowed `status` values: `"validated"`, `"experimental"`, `"unavailable"`, `"disabled"`.

### 3.3 Select / Switch Active Model

`POST /models/select` *(authenticated)*

Loads or switches between the separate `ISL` and `ASL` adapters without restarting the webcam stream. Resets temporal smoothing buffers and any active session threshold override.

Request:

```json
{
  "input_sign_language": "ISL",
  "session_id": "rec_sess_123"
}
```

Response (`200 OK`):

```json
{
  "input_sign_language": "ISL",
  "model_id": "isl-include11-mlp-v1",
  "model_version": "1.0.0",
  "status": "validated",
  "calibrated_threshold": 0.78,
  "supported_signs": 11,
  "supported_labels": ["cellphone", "good", "hello", "house", "i", "loud", "quiet", "red", "shoes", "teacher", "time"]
}
```

*(Threshold and label list above are illustrative of the target 11-sign INCLUDE vocabulary; actual values must be loaded dynamically from Developer 2's validated `recognition/isl/model_config.yaml` and `labels.json`.)*

If the requested model is unavailable or fails to initialize, returns `503 Service Unavailable` with `MODEL_UNAVAILABLE` and preserves the previously loaded healthy adapter if still usable.

### 3.4 Create Recognition Session

`POST /sessions` *(authenticated)*

Initializes per-session temporal smoothing state, cooldown tracker, and session-only diagnostic counters.

Request:

```json
{
  "input_sign_language": "ISL"
}
```

Response (`200 OK`):

```json
{
  "session_id": "rec_sess_123",
  "input_sign_language": "ISL",
  "model_id": "isl-include11-mlp-v1",
  "calibrated_threshold": 0.78,
  "status": "active"
}
```

### 3.5 End Recognition Session

`DELETE /sessions/{session_id}` *(authenticated)*

Deterministically clears temporal smoothing buffers, drops any session-only threshold override, and releases session resources. Invoked by the Side Panel on **Stop**, **Pause/Close cleanup**, and by the Service Worker on `port.onDisconnect`. Idempotent (`200 OK` even if already ended).

Response (`200 OK`):

```json
{
  "session_id": "rec_sess_123",
  "status": "ended"
}
```

### 3.6 Predict From Sampled Frame

`POST /predict` *(authenticated)*

Runs the active adapter's preprocessing, inference, temporal smoothing, calibrated confidence gating, and cooldown suppression for a single sampled webcam frame.

Request (`multipart/form-data` or JSON with bounded base64 JPEG/WebP):

```json
{
  "session_id": "rec_sess_123",
  "input_sign_language": "ISL",
  "frame_base64": "<jpeg-or-webp-base64>",
  "mime_type": "image/jpeg",
  "timestamp_ms": 1730000000000,
  "include_landmarks": false,
  "threshold_override": null
}
```

- `threshold_override`: optional Demo Operator session-only operating threshold, strictly validated against `threshold_bounds` (`min`–`max`). Never persisted, never mutates model weights or `calibrated_threshold`. When `null`, the model's `calibrated_threshold` (or `.env.example` `0.75` global fallback if unconfigured) is applied.
- `include_landmarks`: boolean (`false` by default). Landmarks are returned only when `true` AND the active adapter sets `supports_landmarks: true`.

Response (`200 OK`):

```json
{
  "session_id": "rec_sess_123",
  "language": "ISL",
  "state": "accepted",
  "label": "hello",
  "confidence": 0.91,
  "active_threshold": 0.78,
  "threshold_override_active": false,
  "is_accepted": true,
  "timestamp_ms": 1730000000120,
  "model_id": "isl-include11-mlp-v1",
  "model_version": "1.0.0",
  "latency_ms": 42,
  "landmarks": null
}
```

Allowed `state` values (mapped directly to [UX_REQUIREMENTS.md](../01-product/UX_REQUIREMENTS.md) §3.1):
- `"no_hands"` — Zero hands detected by MediaPipe HandLandmarker (`label: null`, `is_accepted: false`). **Immediately clears the five-frame rolling probability buffer** so stale hand frames do not bleed into the next sign.
- `"stabilizing"` — Hands detected; five-frame rolling probability buffer has `1–4` frames (`label: null`, `is_accepted: false`).
- `"rejected"` — Five-frame averaged max probability falls below `active_threshold` (`label: null`, `is_accepted: false`; UI shows transient `"Sign not recognized"` pill only).
- `"cooldown"` — Same accepted sign held inside `cooldown_ms` (`label: null`, `is_accepted: false`; UI suppresses duplicate captions).
- `"accepted"` — Five-frame averaged max probability meets or exceeds `active_threshold` (`label` populated from validated `labels.json`, `is_accepted: true`).

## 4. Error Format

```json
{
  "error": {
    "code": "INVALID_FRAME",
    "message": "Frame payload could not be decoded as a supported image."
  }
}
```

Standard codes:
- `UNAUTHORIZED` (`401`) — Missing or invalid runtime auth token.
- `FORBIDDEN_ORIGIN` (`403`) — Disallowed `Origin` or `Host` header.
- `INVALID_REQUEST` (`400`) — Schema, session ID, or threshold-bounds validation failure.
- `INVALID_FRAME` (`400`) — Undecodable image or unsupported MIME type.
- `PAYLOAD_TOO_LARGE` (`413`) — Frame exceeds max size bound.
- `SESSION_NOT_FOUND` (`404`) — Unknown or ended `session_id`.
- `MODEL_UNAVAILABLE` (`503`) — Requested adapter is unvalidated, missing, or failed checksum/load.
- `RATE_LIMITED` (`429`) — Frame sampling rate exceeded cap.
- `INTERNAL_ERROR` (`500`) — Unhandled runtime failure (no raw stack traces returned to client).

## 5. Integration Responsibilities (Two-Person Seam)

| Responsibility | Owner | Boundary |
| --- | --- | --- |
| Chrome Side Panel unmirrored frame sampling (`3–5 FPS`), auth header, session create/delete, UI state mapping | **Developer 1** | `extension/src/services/recognition-client.ts` |
| FastAPI loopback server (`127.0.0.1:8001`), Origin/Host/Bearer auth, payload bounds, 5-frame rolling probability buffer, `no_hands` reset, cooldown & threshold gating | **Developer 1** | `recognition/runtime/inference_server.py`, `recognition/common/` |
| MediaPipe HandLandmarker 126-D extraction, wrist-centered/max-radius normalization, custom MLP training, SHA-256 verification, `adapter.py`, `labels.json`, `model_config.yaml` | **Developer 2** | `recognition/isl/`, `recognition/evaluation/` |

## 6. Observability & Diagnostics

- Log structured JSON timings (`preprocess_ms`, `inference_ms`, `total_ms`, `model_id`, `state`, `error_code`) without logging raw frames, base64 payloads, landmarks, or user identifiers.
- Surface only aggregate live telemetry to the extension's Demo & Diagnostics drawer (`latency_ms`, `model_id`, `model_version`, `calibrated_threshold`, `confidence`).

## 7. References

- [Team Handoff Guide](../TEAM_HANDOFF.md)
- [Technical Requirements Document](../02-architecture/TRD.md)
- [API Specification](./API_SPECIFICATION.md)
- [Frontend Design Specification](./FRONTEND_DESIGN_SPEC.md)
- [UX Requirements](../01-product/UX_REQUIREMENTS.md)
- [Model Evaluation & Training Specification](../04-ai-recognition/MODEL_EVALUATION.md)
