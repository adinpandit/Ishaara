# Ishaara

**An accessible, privacy-first Chrome extension prototype for Indian Sign Language (ISL) recognition, live multilingual captions, and optional speech output.**

> **Project Status (`2026-12-19`):** Product, UX, architecture, API, and AI training specifications are **Evaluated** and ready for two-person team handoff. Application, extension, backend, and ML code are **Planned** (all 59 scaffold files under `backend/`, `extension/`, `recognition/`, `infrastructure/`, `scripts/`, and `tests/` are currently `0 B`).

---

## MVP Overview

Ishaara enables a signer to perform isolated **Indian Sign Language (ISL)** signs from an explicit **11-sign initial vocabulary** in front of their own **Local Webcam** (`getUserMedia`, owned exclusively by the Chrome **Side Panel**):

1. Sampled unmirrored webcam frames (`3–5 FPS` initial target) are sent strictly over local loopback (`http://127.0.0.1:8001/predict`) to a **FastAPI local recognition runtime** running on **CPU**.
2. **MediaPipe HandLandmarker** extracts **126-dimensional hand features** (`0–62` Right hand, `63–125` Left hand, zero-padded missing hand, wrist-centered + max-radius normalized).
3. A **custom lightweight MLP** trained cleanly on an 11-sign subset of the **AI4Bharat INCLUDE** dataset (**CC BY 4.0**) classifies the sign, stabilized by a **five-frame rolling probability buffer** (cleared on `no_hands`), per-model calibrated confidence threshold, and cooldown deduplication.
4. Accepted sign glosses render directly in **English** (zero translation API call) or translate asynchronously via the **FastAPI backend (`/api/v1`)** and Sarvam AI into **Hindi (`हिन्दी`)** or **Marathi (`मराठी`)**, with optional Text-to-Speech (Sarvam Bulbul primary + Chrome Web Speech API fallback).
5. Captions display inside the persistent **Side Panel** (works on any tab in **Standalone Mode**) and optionally in a Shadow-DOM **In-Page Caption Overlay** on **Zoom Web** (`*.zoom.us`) tabs.

**Explicit Limitations:** Ishaara MVP is an isolated 11-sign ISL prototype—not unrestricted continuous sign-language translation, not for medical/legal/emergency use, no remote Zoom participant video capture, no Zoom desktop client support, and ASL is deferred behind future validation.

---

## Dataset, Model Strategy & Attribution

- **Primary ISL Model (`Planned`):** Custom lightweight CPU **MLP (`isl-include11-mlp-v1`)** trained by Developer 2 on an 11-sign subset (`cellphone`, `good`, `hello`, `house`, `i`, `loud`, `quiet`, `red`, `shoes`, `teacher`, `time`) of **AI4Bharat INCLUDE**.
- **Dataset Attribution (Mandatory — CC BY 4.0):**
  - Sridhar, A., Ganesan, R. G., Kumar, P., & Khapra, M. (2020). *"INCLUDE: A Large Scale Dataset for Indian Sign Language Recognition"*. ACM Multimedia 2020. DOI: `https://doi.org/10.1145/3394171.3413528`
  - Official Zenodo Archive (`CC BY 4.0`): `https://zenodo.org/records/4010759`
- **VSRS V1 Non-Redistribution Policy:** Pretrained weights from `YojitArora/VSRS-V1-Models` **must not be redistributed or bundled** because their model-artifact license is missing/unclear (and its linked GitHub repo returns `HTTP 404`).
- **Fallback Reference:** AI4Bharat INCLUDE (`https://github.com/AI4Bharat/INCLUDE`, MIT code & pretrained checkpoints) is retained as a documented fallback reference only.

---

## Start Here (Two-Person Hackathon Handoff)

- **[Team Handoff Guide](docs/TEAM_HANDOFF.md)** — Complete Developer 1 (Chrome Extension + FastAPI) vs Developer 2 (Custom ISL MLP) split, deliverables, integration contracts, and blockers.
- **[Master Documentation Index](docs/README.md)** — Full directory of all product, architecture, technical, AI, and development specs:
  - Product & UX: [PRD](docs/01-product/PRD.md) | [MVP Plan](docs/01-product/MVP_PLAN.md) | [User Flows](docs/01-product/USER_FLOWS.md) | [UX Requirements](docs/01-product/UX_REQUIREMENTS.md)
  - Architecture: [TRD](docs/02-architecture/TRD.md) | [Glossary](docs/02-architecture/GLOSSARY.md) | [ADR-0001](docs/02-architecture/adr/0001-local-webcam-and-side-panel-ux.md)
  - Technical Contracts: [API Specification](docs/03-technical/API_SPECIFICATION.md) | [Recognition Runtime API](docs/03-technical/RECOGNITION_RUNTIME_API.md) | [Database Schema](docs/03-technical/DATABASE_SCHEMA.md) | [File Structure](docs/03-technical/FILE_STRUCTURE.md) | [Frontend Design Spec](docs/03-technical/FRONTEND_DESIGN_SPEC.md) | [UI Component Inventory](docs/03-technical/UI_COMPONENT_INVENTORY.md)
  - AI Recognition: [Model Evaluation & Training Spec](docs/04-ai-recognition/MODEL_EVALUATION.md)
  - Process & Testing: [Documentation Maintenance](docs/05-development/DOCUMENTATION_MAINTENANCE.md) | [Testing Strategy](docs/05-development/TESTING_STRATEGY.md) | [Backlog](docs/06-tickets/BACKLOG.md) | [Agent Instructions](AGENTS.md)

---

## Privacy & Security Baseline

- Zero raw meeting video or camera frame upload or storage by default (`STORE_RAW_VIDEO=false`, `STORE_VIDEO_FRAMES=false`).
- Local recognition runtime binds strictly to `127.0.0.1:8001` (never `0.0.0.0`) with per-install/session authentication, strict extension-origin validation, and SHA-256 verification before loading serialized model artifacts.
- `SARVAM_API_KEY` stays strictly server-side; never expose secrets in the Chrome extension or docs.
- Live toolbar badge, runtime-accurate Data-Flow Indicator, and deterministic camera track release on Stop or Side Panel closure.
