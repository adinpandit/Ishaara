# Database Schema

- **Purpose:** Define Ishaara's MVP persistence boundary (`chrome.storage.local` + optional DynamoDB sync), DynamoDB table schemas, S3 asset layout, access patterns, and data retention/privacy principles.
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Documentation Index](../README.md) | [TRD](../02-architecture/TRD.md) | [API Specification](./API_SPECIFICATION.md) | [File Structure](./FILE_STRUCTURE.md) | [Frontend Design Spec](./FRONTEND_DESIGN_SPEC.md)

> **Contract reconciliation notes (`2026-12-19`):**
> - **Session language attribute:** `IshaaraSessions` standardized on `input_sign_language` to match `IshaaraUsers` and `POST /api/v1/sessions` in [API_SPECIFICATION.md](./API_SPECIFICATION.md).
> - **Preferences `theme` attribute:** Reconciled with `GET`/`PUT /api/v1/preferences` (`system`, `light`, `dark`, `high-contrast`; default `system`).
> - **Confidence threshold:** Per-model calibrated thresholds live in each model's `model_config.yaml` (and `IshaaraModels` metadata); `0.75` (`.env.example`) is a global fallback only, never assumed optimal for every model.
> - **PostgreSQL (`DATABASE_URL`):** Explicitly **out of scope for MVP**. `DATABASE_URL` is retained in `.env.example` solely as a documented unused optional placeholder—do not provision PostgreSQL or add PostgreSQL dependencies for MVP.

---

## 1. Persistence Principles

Ishaara stores as little personal data as possible. Raw meeting video and camera frames are never stored. Local recognition does not require a database.

- **Primary MVP persistence:** User preferences persist locally in Chrome's `chrome.storage.local` (no login or account required).
- **Optional backend preference sync (feature-flagged):** DynamoDB (`IshaaraUsers`) is optional and disabled by default in local MVP; enable only when cross-device persistence or AWS demonstration is required.
- **No PostgreSQL in MVP:** `DATABASE_URL` in `.env.example` is unused and out of scope for MVP.
- **No persistent transcript history in MVP:** Session captions remain strictly in memory and are never persisted by default.

## 2. DynamoDB Tables

### `IshaaraUsers`

Stores optional synced user preferences.

| Attribute | Type | Description |
| --- | --- | --- |
| `user_id` (PK) | String | Random application user identifier |
| `created_at` | String | ISO-8601 timestamp |
| `updated_at` | String | ISO-8601 timestamp |
| `input_sign_language` | String | `ISL` or `ASL` |
| `output_language` | String | `en`, `hi`, or `mr` |
| `captions_enabled` | Boolean | Caption visibility preference (default `true`) |
| `speech_enabled` | Boolean | TTS auto-speak preference (default `false`) |
| `theme` | String | `system` (default), `light`, `dark`, or `high-contrast` |
| `confidence_threshold` | Number | Optional fallback threshold only (`0.75` global fallback; never overwritten by session-only Demo Operator overrides) |

Example:

```json
{
  "user_id": "usr_random",
  "input_sign_language": "ISL",
  "output_language": "mr",
  "captions_enabled": true,
  "speech_enabled": false,
  "theme": "system",
  "confidence_threshold": 0.75
}
```

### `IshaaraModels`

Model registry metadata; model binaries do not belong in DynamoDB.

| Attribute | Type | Description |
| --- | --- | --- |
| `model_id` (PK) | String | e.g., `isl-include11-mlp-v1`, `asl-candidate-tbd` |
| `model_version` (SK) | String | Exact version or upstream commit identifier |
| `language` | String | `ASL` or `ISL` |
| `framework` | String | `scikit-learn`, `PyTorch`, etc. |
| `artifact_uri` | String | S3 URI or approved external upstream reference |
| `labels_uri` | String | Validated label map URI |
| `preprocessing_version` | String | Required preprocessing version |
| `calibrated_threshold` | Number | Authoritative per-model calibrated confidence threshold (populated after Phase 0 calibration) |
| `source_url` | String | Upstream repository/model card |
| `license_notes` | String | Verified license and commercial-use restriction notes |
| `status` | String | `validated`, `experimental`, `unavailable`, or `disabled` |
| `created_at` | String | ISO-8601 timestamp |

### `IshaaraSessions` (Optional)

Short-lived session metadata only.

| Attribute | Type | Description |
| --- | --- | --- |
| `session_id` (PK) | String | Random session ID |
| `user_id` | String | Owner identifier |
| `input_sign_language` | String | `ISL` or `ASL` |
| `output_language` | String | `en`, `hi`, or `mr` |
| `started_at` | String | ISO-8601 timestamp |
| `ended_at` | String | ISO-8601 timestamp |
| `status` | String | `active` or `ended` |
| `ttl` | Number | DynamoDB TTL epoch |

Do not store raw frames, video, or meeting transcripts here.

### `IshaaraTranslations` (Optional; Disabled in MVP)

Excluded from MVP UI and disabled by default. Only store if explicitly opted in during future debugging/analytics phases.

| Attribute | Type | Description |
| --- | --- | --- |
| `translation_id` (PK) | String | Random ID |
| `session_id` | String | Session reference |
| `recognized_text` | String | Recognized sign gloss |
| `translated_text` | String | Translated output |
| `source_language` | String | `ASL` or `ISL` context |
| `target_language` | String | `en`, `hi`, or `mr` |
| `confidence` | Number | Model confidence |
| `created_at` | String | ISO-8601 timestamp |
| `ttl` | Number | Expiration epoch |

## 3. S3 Layout

```text
ishaara-assets/
  models/
    asl/
      <model-slug>/<version>/
        checkpoint
        labels.json
        model-card.md
    isl/
      include11-mlp/<version>/
        model.joblib
        labels.json
        model-card.md
  static/
    icons/
    demo-assets/
  evaluation/
    reports/
```

Only upload model artifacts to S3 where applicable dataset and checkpoint licenses explicitly permit hosting and redistribution (for example, do **not** redistribute C-UDA non-commercial WLASL/SPOBET weights without verifying terms). Otherwise document verified upstream download and SHA-256 verification steps.

## 4. Access Patterns

- Get, update, and delete (`DELETE /api/v1/preferences`) user preferences by `user_id`.
- List models by language and validation status (`validated`, `experimental`, `unavailable`, `disabled`).
- Retrieve per-model `calibrated_threshold`, label map URI, and preprocessing metadata.
- Create and end short-lived sessions by `session_id`.
- Translation history remains disabled in MVP.

## 5. Privacy and Retention

- No raw video or camera frame storage.
- No face or hand landmark persistence by default.
- Session records expire via DynamoDB TTL.
- Translation history is disabled in MVP.
- Support explicit deletion of local (`chrome.storage.local`) and synced backend (`DELETE /api/v1/preferences`) preferences.

## 6. References

- [Technical Requirements Document](../02-architecture/TRD.md)
- [API Specification](./API_SPECIFICATION.md)
- [Frontend Design Specification](./FRONTEND_DESIGN_SPEC.md)
- [File Structure](./FILE_STRUCTURE.md)
