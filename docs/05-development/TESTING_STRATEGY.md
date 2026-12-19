# Testing Strategy

- **Purpose:** Define Ishaara's test levels, agreed testing seams, model evaluation verification expectations, and TDD workflow rules.
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Documentation Index](../README.md) | [TRD](../02-architecture/TRD.md) | [Model Evaluation](../04-ai-recognition/MODEL_EVALUATION.md) | [PRD](../01-product/PRD.md) | [Documentation Maintenance](./DOCUMENTATION_MAINTENANCE.md)

---

## 1. Current State (Verified Fact)

As of `2026-12-19`:
- Application source files under `backend/`, `extension/`, `recognition/`, and `tests/e2e/test_webcam_flow.py` are empty scaffold files (`0 B`).
- No automated test suite is executing yet.
- The planned test stack documented in [TRD.md](../02-architecture/TRD.md) (§2 and §10) is `pytest` (Python backend & recognition), `Vitest` (extension unit/component tests), and `Playwright` (where feasible).

---

## 2. TDD & Seam-Based Testing Rules

When using the installed `tdd` skill during implementation:

1. **Agree seams before writing tests:** Identify the public interface boundary (seam) to test and confirm it before writing test code.
2. **Test behavior, not internals:** Assert observable outputs through public contracts (HTTP API routes, adapter interface methods, extension state/UI rendering) rather than private helper functions.
3. **Work in vertical slices:** One seam, one failing test (red), minimal implementation to pass (green), then refactor in review.
4. **Use independent expected values:** Expected outputs for preprocessing, label mapping, API responses, and smoothing must come from specifications or known-good fixtures—never recomputed with the same code under test.
5. **Keep this document updated:** Whenever a new test seam, fixture convention, or test command is added, update this file.

---

## 3. Planned Test Seams & Coverage Scope (Proposal — Derived from TRD §10 & PRD)

| Component | Primary Test Seam | Verification Focus | Planned Runner |
| --- | --- | --- | --- |
| **Recognition Adapters (`recognition/isl/`, `recognition/asl/`)** | Adapter contract (`load`, `preprocess`, `predict`, `supported_labels`, `health_check`) | Exact model preprocessing parity, label mapping, golden-input clips, invalid/empty frame handling | `pytest` |
| **Post-Processing (`recognition/common/`)** | Confidence filter & temporal smoothing public functions | Confidence threshold gating, unknown-sign rejection, multi-frame stability, cooldown/debounce | `pytest` |
| **Backend API (`backend/app/`)** | FastAPI `/api/v1/*` routes | Schema validation, error codes (`API_SPECIFICATION.md`), mocked Sarvam provider timeouts/retries, DynamoDB repository boundaries | `pytest` |
| **Chrome Extension (`extension/`)** | UI components, preference state, API/recognition client boundaries | Language/preference persistence, visible processing indicator, immediate pause/stop control, caption rendering | `Vitest` |
| **End-to-End & Compatibility (`tests/e2e/`)** | Standalone webcam flow & Zoom Web source access | Live webcam capture-to-caption pipeline, latency measurement, Zoom Web fallback validation | `pytest` / `Playwright` |

---

## 4. Model Evaluation & Field Testing

Automated unit/integration tests do **not** replace model evaluation. For every ASL or ISL candidate model, follow the 10-step protocol in [MODEL_EVALUATION.md](../04-ai-recognition/MODEL_EVALUATION.md):
- Cross-signer evaluation without train/test leakage.
- Per-class precision/recall and confusion matrix.
- Unknown-sign rejection, no-hand, low-light, occlusion, and handedness checks.
- End-to-end latency measurement (frame capture to caption render) against the PRD ~1–2 second target.

---

## 5. References

- [TRD.md §10 Testing](../02-architecture/TRD.md)
- [MODEL_EVALUATION.md §7 Evaluation protocol](../04-ai-recognition/MODEL_EVALUATION.md)
- [PRD.md §8–§10](../01-product/PRD.md)
- [DOCUMENTATION_MAINTENANCE.md](./DOCUMENTATION_MAINTENANCE.md)
