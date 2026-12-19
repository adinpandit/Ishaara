# API Specification

- **Purpose:** Specify the `/api/v1` FastAPI backend HTTP endpoints, request/response schemas, Sarvam translation and TTS contracts, error format, and security constraints for Ishaara.
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Documentation Index](../README.md) | [Team Handoff](../TEAM_HANDOFF.md) | [TRD](../02-architecture/TRD.md) | [Database Schema](./DATABASE_SCHEMA.md) | [Recognition Runtime API](./RECOGNITION_RUNTIME_API.md) | [Frontend Design Spec](./FRONTEND_DESIGN_SPEC.md) | [PRD](../01-product/PRD.md)

> **Contract reconciliation notes (`2026-12-19`):**
> - **Confidence threshold:** Each model's calibrated threshold in `recognition/<lang>/model_config.yaml` (exposed via `/models` and the local runtime) is authoritative. `.env.example` `RECOGNITION_CONFIDENCE_THRESHOLD=0.75` is a global fallback only—never assume `0.75` is optimal for every model. Demo Operator overrides are session-only and must never be written to `PUT /api/v1/preferences`.
> - **Language field naming:** Standardized on `input_sign_language` across both this API spec and [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md) (`IshaaraSessions` reconciled).
> - **Theme preference:** Optional `theme` (`system`, `light`, `dark`, `high-contrast`; default `system`) added to `GET`/`PUT /api/v1/preferences`. UI-only display/audio preferences remain in `chrome.storage.local` for MVP.
> - **Local recognition runtime:** Specified separately in [RECOGNITION_RUNTIME_API.md](./RECOGNITION_RUNTIME_API.md) (`127.0.0.1:8001`).

---

Base path: `/api/v1`

## 1. Health

`GET /health`

Response (`200 OK`):

```json
{
  "status": "ok",
  "service": "ishaara-api",
  "version": "0.1.0",
  "sarvam_translation_enabled": true,
  "sarvam_tts_enabled": true,
  "preferences_sync_enabled": false
}
```

## 2. List Models

`GET /models`

Returns validated model registry metadata. Availability, sign counts, `supported_labels`, and `calibrated_threshold` **must** come from validated model metadata—never hardcoded or claimed available before Phase 0 checkpoint validation.

Response (`200 OK`):

```json
{
  "models": [
    {
      "model_id": "isl-include11-mlp-v1",
      "language": "ISL",
      "version": "1.0.0",
      "status": "unavailable",
      "supported_signs": null,
      "supported_labels": [],
      "calibrated_threshold": null,
      "threshold_bounds": {
        "min": 0.5,
        "max": 0.95
      },
      "supports_landmarks": false,
      "license_notes": "Custom lightweight MLP trained on AI4Bharat INCLUDE (CC BY 4.0 attribution required); pending training & calibration"
    },
    {
      "model_id": "asl-candidate-tbd",
      "language": "ASL",
      "version": "pending-validation",
      "status": "unavailable",
      "supported_signs": null,
      "supported_labels": [],
      "calibrated_threshold": null,
      "threshold_bounds": {
        "min": 0.5,
        "max": 0.95
      },
      "supports_landmarks": false,
      "license_notes": "Pending Phase 0 feasibility and C-UDA non-commercial verification"
    }
  ]
}
```

Allowed `status` values: `"validated"`, `"experimental"`, `"unavailable"`, `"disabled"`. Populate `supported_signs`, `supported_labels`, and `calibrated_threshold` only from the validated checkpoint's label map and `model_config.yaml`.

## 3. Get Preferences

`GET /preferences`

Optional backend preference synchronization (feature-flagged off by default in local MVP; primary MVP persistence is `chrome.storage.local`).

Response (`200 OK`):

```json
{
  "input_sign_language": "ISL",
  "output_language": "mr",
  "captions_enabled": true,
  "speech_enabled": false,
  "theme": "system",
  "confidence_threshold": 0.75
}
```

- `theme` allowed values: `"system"` (default), `"light"`, `"dark"`, `"high-contrast"`.
- `confidence_threshold` reflects stored fallback/default metadata only; per-model `calibrated_threshold` from model metadata remains authoritative at recognition time.

## 4. Update Preferences

`PUT /preferences`

Request:

```json
{
  "input_sign_language": "ISL",
  "output_language": "hi",
  "captions_enabled": true,
  "speech_enabled": false,
  "theme": "high-contrast"
}
```

- `theme` is optional (`"system"` | `"light"` | `"dark"` | `"high-contrast"`, default `"system"`).
- `confidence_threshold` is optional and **must be omitted** by the Chrome extension when a Demo Operator adjusts the session-only threshold override so calibrated defaults are never silently mutated.
- UI-only preferences (`caption_size`, `show_bilingual_gloss`, `show_confidence`, `mirror_preview`, `show_landmarks`, `tts_rate`, `tts_volume`, `sr_announce_captions`, `overlay_position`, `onboarding_completed`) remain in `chrome.storage.local` for MVP.

Response (`200 OK`):

```json
{
  "updated": true
}
```

## 5. Delete Preferences (Reset)

`DELETE /preferences`

Deletes the user's synced preference record when backend synchronization is enabled (invoked by the extension's **Reset Preferences & Local Data** action). Idempotent: returns `200 OK` even if no preference record currently exists.

- **Scoping & Auth:** In local/demo MVP, scoped by an application-generated user identifier header (`X-Ishaara-User-Id`); must be bound to an authenticated principal before exposing user-specific preferences publicly.

Response (`200 OK`):

```json
{
  "deleted": true
}
```

## 6. Translate Recognized Text

`POST /translations`

Calls Sarvam AI Translation (`POST https://api.sarvam.ai/translate`, server-side `api-subscription-key`) only after recognition accepts a stable prediction and `target_language` is `"hi"` or `"mr"`. English (`"en"`) captions render directly from the normalized sign gloss on the client without calling this endpoint.

Request:

```json
{
  "recognized_text": "hello",
  "source_context": "ISL",
  "target_language": "mr",
  "session_id": "sess_random"
}
```

- `recognized_text`: non-empty string, max `200` characters.
- `source_context`: `"ISL"` | `"ASL"`.
- `target_language`: `"hi"` | `"mr"` (mapped server-side to `"hi-IN"` / `"mr-IN"`; `"en"` returns normalized text directly if called).

Response (`200 OK`):

```json
{
  "recognized_text": "hello",
  "translated_text": "नमस्कार",
  "target_language": "mr",
  "provider": "sarvam",
  "latency_ms": 210
}
```

Never send raw video frames or tensors to this endpoint. Verify Sarvam's live `mayura:v1` / `sarvam-translate:v1` payload schema during Phase 2 integration.

## 7. Synthesize Speech (TTS)

`POST /tts`

Server-side proxy to Sarvam AI Text-to-Speech (`POST https://api.sarvam.ai/text-to-speech`, auth header `api-subscription-key`). Keeps `SARVAM_API_KEY` strictly server-side, normalizes Sarvam's base64 audio response into Ishaara's API format, and enforces bounded length and timeouts so TTS failures never block recognition or captions.

Request:

```json
{
  "text": "नमस्कार",
  "language_code": "mr",
  "rate": 1.0,
  "session_id": "sess_random"
}
```

- `text`: non-empty string, strictly bounded (`1–200` characters) to prevent abuse and bound audio latency.
- `language_code`: `"en"` | `"hi"` | `"mr"` (mapped server-side to Sarvam BCP-47 codes `"en-IN"`, `"hi-IN"`, `"mr-IN"`).
- `rate`: optional float in `[0.5, 2.0]` (extension presets: `0.85`, `1.0`, `1.25`; default `1.0`, mapped to Sarvam `pace`).
- **Upstream Sarvam configuration (subject to Phase 2 live verification):** Prefer `bulbul:v4-flash` (fallback `bulbul:v3` if unavailable on account), with a verified compatible `speaker` per language and `22050` Hz WAV output.

Response (`200 OK`):

```json
{
  "audio_base64": "<normalized-wav-base64>",
  "content_type": "audio/wav",
  "sample_rate_hz": 22050,
  "language_code": "mr-IN",
  "provider": "sarvam",
  "model": "bulbul:v4-flash",
  "latency_ms": 340
}
```

- **Failure handling:** If `SARVAM_TTS_ENABLED=false`, return `503` with `TTS_DISABLED`. On upstream timeout (bounded, e.g., `<= 4s`) or provider error, return `502`/`504` with `TTS_PROVIDER_ERROR`. The Chrome extension automatically falls back to Chrome Web Speech API (`window.speechSynthesis`) without blocking captions.

## 8. Create Session

`POST /sessions`

Request:

```json
{
  "input_sign_language": "ISL",
  "output_language": "hi"
}
```

Response (`200 OK`):

```json
{
  "session_id": "sess_random",
  "status": "active"
}
```

## 9. End Session

`DELETE /sessions/{session_id}`

Response (`200 OK`):

```json
{
  "session_id": "sess_random",
  "status": "ended"
}
```

## 10. Error Format

```json
{
  "error": {
    "code": "MODEL_UNAVAILABLE",
    "message": "The selected recognition model is not available."
  }
}
```

Common codes:
- `INVALID_REQUEST`
- `UNSUPPORTED_LANGUAGE`
- `MODEL_UNAVAILABLE`
- `LOW_CONFIDENCE`
- `TRANSLATION_PROVIDER_ERROR`
- `TTS_DISABLED`
- `TTS_PROVIDER_ERROR`
- `RATE_LIMITED`
- `INTERNAL_ERROR`

## 11. Security & API Constraints

- Validate all request bodies, string lengths, enum values, and numeric bounds at the FastAPI schema boundary.
- Keep `SARVAM_API_KEY` and cloud credentials strictly server-side (environment variables or AWS Secrets Manager); never expose secrets in the extension or error payloads.
- Enforce bounded upstream timeouts and bounded retries on Sarvam calls; never allow translation or TTS errors to block recognition or caption rendering.
- Never accept, log, or persist raw meeting video or camera frames on backend API routes.
- Restrict CORS to the configured Chrome extension origin and local development frontend origin; do not rely on CORS alone for authentication.
- Add proper user authentication before exposing preference endpoints (`GET`/`PUT`/`DELETE /preferences`) publicly.

## 12. References

- [Technical Requirements Document](../02-architecture/TRD.md)
- [Database Schema](./DATABASE_SCHEMA.md)
- [Recognition Runtime API](./RECOGNITION_RUNTIME_API.md)
- [Frontend Design Specification](./FRONTEND_DESIGN_SPEC.md)
- [Product Requirements Document](../01-product/PRD.md)
