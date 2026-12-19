# Ishaara Documentation Index

- **Purpose:** Master entry point for all Ishaara project documentation, explaining every documentation category, which documents to consult for each task, and current documentation status.
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Repository README](../README.md) | [Team Handoff Guide](./TEAM_HANDOFF.md) | [Agent Instructions](../AGENTS.md) | [Documentation Maintenance Policy](./05-development/DOCUMENTATION_MAINTENANCE.md)

---

## 1. Documentation Categories

| Category | Directory | What It Contains | Current Status |
| --- | --- | --- | --- |
| **Team Handoff** | `docs/TEAM_HANDOFF.md` | Two-person hackathon workflow split (Dev 1 Extension/FastAPI vs Dev 2 Custom ISL MLP), deliverables, integration contract, and blockers | Active (`TEAM_HANDOFF.md`) |
| **Product** | `01-product/` | Product vision, PRD, MVP phases, user journeys, UX requirements, and scope notes | Active (`PRD.md`, `MVP_PLAN.md`, `USER_FLOWS.md`, `UX_REQUIREMENTS.md`) |
| **Architecture** | `02-architecture/` | System architecture (`TRD.md`), domain glossary (`GLOSSARY.md`), and Architecture Decision Records (`adr/`) | Active (`TRD.md`, `GLOSSARY.md`, `adr/0001-local-webcam-and-side-panel-ux.md`) |
| **Technical** | `03-technical/` | Backend `/api/v1` contract, local recognition runtime API (`127.0.0.1:8001`), database/storage schema, repo layout, frontend design spec, and UI component inventory | Active (`API_SPECIFICATION.md`, `RECOGNITION_RUNTIME_API.md`, `DATABASE_SCHEMA.md`, `FILE_STRUCTURE.md`, `FRONTEND_DESIGN_SPEC.md`, `UI_COMPONENT_INVENTORY.md`) |
| **AI & Recognition** | `04-ai-recognition/` | Custom 11-sign ISL MLP training/preprocessing/artifact spec, CC BY 4.0 INCLUDE dataset attribution, and Phase 0 comparative evaluation record | Active (`MODEL_EVALUATION.md`) |
| **Development** | `05-development/` | Documentation standards, skill workflow rules, testing strategy, and developer setup guides | Active (`DOCUMENTATION_MAINTENANCE.md`, `TESTING_STRATEGY.md`) |
| **Tickets** | `06-tickets/` | Master backlog (`BACKLOG.md`) and individual vertical-slice tickets (`tickets/ISH-NNN-*.md`) | Initialized (`BACKLOG.md`; no tickets yet) |
| **Security** | `07-security/` | Threat models, privacy baseline, OWASP ASVS/AISVS checklists, and security review reports | Empty — planned |
| **Deployment** | `08-deployment/` | AWS deployment guides, environment configuration references, packaging, and operational runbooks | Empty — planned |
| **Research** | `09-research/` | Primary-source research findings (Zoom Web overlay, Sarvam API live verification, licensing) | Empty — planned |

---

## 2. Which Document to Consult by Task

| Development Task | Start Here | Supporting Documents |
| --- | --- | --- |
| Onboard onto the two-person hackathon workflow (Dev 1 vs Dev 2) | [TEAM_HANDOFF.md](./TEAM_HANDOFF.md) | [TRD.md](./02-architecture/TRD.md), [FILE_STRUCTURE.md](./03-technical/FILE_STRUCTURE.md) |
| Understand product goals, MVP scope, limitations, and functional requirements | [PRD.md](./01-product/PRD.md) | [MVP_PLAN.md](./01-product/MVP_PLAN.md), [UX_REQUIREMENTS.md](./01-product/UX_REQUIREMENTS.md), [Repository README](../README.md) |
| Review user journeys, onboarding, UX rules, and accessibility criteria | [UX_REQUIREMENTS.md](./01-product/UX_REQUIREMENTS.md) | [USER_FLOWS.md](./01-product/USER_FLOWS.md), [GLOSSARY.md](./02-architecture/GLOSSARY.md), [ADR-0001](./02-architecture/adr/0001-local-webcam-and-side-panel-ux.md) |
| Design or implement Chrome extension surfaces, camera lifecycle, or UI components | [FRONTEND_DESIGN_SPEC.md](./03-technical/FRONTEND_DESIGN_SPEC.md) | [UI_COMPONENT_INVENTORY.md](./03-technical/UI_COMPONENT_INVENTORY.md), [UX_REQUIREMENTS.md](./01-product/UX_REQUIREMENTS.md), [ADR-0001](./02-architecture/adr/0001-local-webcam-and-side-panel-ux.md) |
| Build or integrate the local recognition runtime (`127.0.0.1:8001`) | [RECOGNITION_RUNTIME_API.md](./03-technical/RECOGNITION_RUNTIME_API.md) | [TRD.md](./02-architecture/TRD.md), [MODEL_EVALUATION.md](./04-ai-recognition/MODEL_EVALUATION.md), [TEAM_HANDOFF.md](./TEAM_HANDOFF.md) |
| Design or implement FastAPI backend `/api/v1` endpoints (translation, TTS, preferences) | [API_SPECIFICATION.md](./03-technical/API_SPECIFICATION.md) | [TRD.md](./02-architecture/TRD.md), [DATABASE_SCHEMA.md](./03-technical/DATABASE_SCHEMA.md) |
| Train, preprocess, calibrate, or evaluate the custom 11-sign ISL MLP model | [MODEL_EVALUATION.md](./04-ai-recognition/MODEL_EVALUATION.md) | [TEAM_HANDOFF.md](./TEAM_HANDOFF.md), [RECOGNITION_RUNTIME_API.md](./03-technical/RECOGNITION_RUNTIME_API.md), [TESTING_STRATEGY.md](./05-development/TESTING_STRATEGY.md) |
| Work with `chrome.storage.local`, optional DynamoDB tables, or S3 layout | [DATABASE_SCHEMA.md](./03-technical/DATABASE_SCHEMA.md) | [TRD.md](./02-architecture/TRD.md), [API_SPECIFICATION.md](./03-technical/API_SPECIFICATION.md) |
| Check actual vs planned repository paths and placement rules | [FILE_STRUCTURE.md](./03-technical/FILE_STRUCTURE.md) | [DOCUMENTATION_MAINTENANCE.md](./05-development/DOCUMENTATION_MAINTENANCE.md) |
| Plan or sequence MVP phases and milestones | [MVP_PLAN.md](./01-product/MVP_PLAN.md) | [BACKLOG.md](./06-tickets/BACKLOG.md), [PRD.md](./01-product/PRD.md) |
| Write tests or follow TDD workflows | [TESTING_STRATEGY.md](./05-development/TESTING_STRATEGY.md) | [TRD.md](./02-architecture/TRD.md), [MODEL_EVALUATION.md](./04-ai-recognition/MODEL_EVALUATION.md) |
| Apply documentation standards, agent skill rules, or OWASP security reviews | [DOCUMENTATION_MAINTENANCE.md](./05-development/DOCUMENTATION_MAINTENANCE.md) | [AGENTS.md](../AGENTS.md), `.agents/skills/` |

---

## 3. Current Document Inventory & Status

| Document | Category | Status | Last Updated | Notes |
| --- | --- | --- | --- | --- |
| [TEAM_HANDOFF.md](./TEAM_HANDOFF.md) | `docs/` | Draft | 2026-12-19 | Two-person workflow split (Dev 1 vs Dev 2), deliverables, integration contract, and blockers |
| [PRD.md](./01-product/PRD.md) | `01-product/` | Draft | 2026-12-19 | ISL-first product requirements (`FR-01`–`FR-13`), MVP scope, and explicit limitations |
| [MVP_PLAN.md](./01-product/MVP_PLAN.md) | `01-product/` | Draft | 2026-12-19 | Phased execution plan (Phases 0–5) aligned with custom 11-sign ISL MLP & Definition of Done |
| [USER_FLOWS.md](./01-product/USER_FLOWS.md) | `01-product/` | Draft | 2026-12-19 | End-to-end journeys for all 3 personas, onboarding, Zoom/Standalone & failure recovery flows |
| [UX_REQUIREMENTS.md](./01-product/UX_REQUIREMENTS.md) | `01-product/` | Draft | 2026-12-19 | Canonical UX acceptance criteria (`UX-01`–`UX-12`), state transitions, and Data-Flow Indicator truth table |
| [TRD.md](./02-architecture/TRD.md) | `02-architecture/` | Draft | 2026-12-19 | Reconciled system architecture, stack, adapter contract, and security/privacy baseline |
| [GLOSSARY.md](./02-architecture/GLOSSARY.md) | `02-architecture/` | Draft | 2026-12-19 | Canonical domain & UX vocabulary (implementation-free definitions) |
| [0001-local-webcam-and-side-panel-ux.md](./02-architecture/adr/0001-local-webcam-and-side-panel-ux.md) | `02-architecture/adr/` | Approved | 2026-12-19 | MVP Local-Webcam-Only video source, 3-surface Side Panel UX boundary & MV3 verification gates |
| [API_SPECIFICATION.md](./03-technical/API_SPECIFICATION.md) | `03-technical/` | Draft | 2026-12-19 | Reconciled `/api/v1` backend contract (`theme`, `DELETE /preferences`, `POST /tts`, `input_sign_language`) |
| [RECOGNITION_RUNTIME_API.md](./03-technical/RECOGNITION_RUNTIME_API.md) | `03-technical/` | Draft | 2026-12-19 | Dedicated local FastAPI runtime (`127.0.0.1:8001`), HTTP `POST /predict` (`3–5 FPS`), auth & 5-frame smoothing contract |
| [DATABASE_SCHEMA.md](./03-technical/DATABASE_SCHEMA.md) | `03-technical/` | Draft | 2026-12-19 | Reconciled `chrome.storage.local` + optional DynamoDB schema (`input_sign_language`, PostgreSQL out of scope) |
| [FILE_STRUCTURE.md](./03-technical/FILE_STRUCTURE.md) | `03-technical/` | Draft | 2026-12-19 | Actual (`0 B` scaffolds) vs planned repo layout including `extension/src/sidepanel/` and `recognition/isl/train.py` |
| [FRONTEND_DESIGN_SPEC.md](./03-technical/FRONTEND_DESIGN_SPEC.md) | `03-technical/` | Draft | 2026-12-19 | Chrome MV3 surfaces, `sidePanel.open` / `storage.session`, camera lifecycle, async translation/TTS & Shadow-DOM overlay |
| [UI_COMPONENT_INVENTORY.md](./03-technical/UI_COMPONENT_INVENTORY.md) | `03-technical/` | Draft | 2026-12-19 | Complete Popup, Side Panel, Settings Drawer & Zoom Overlay component catalog with data sources and traceability |
| [MODEL_EVALUATION.md](./04-ai-recognition/MODEL_EVALUATION.md) | `04-ai-recognition/` | Draft | 2026-12-19 | Custom 11-sign ISL MLP spec (AI4Bharat INCLUDE CC BY 4.0), 126-D preprocessing, training, artifacts & Phase 0 audit |
| [DOCUMENTATION_MAINTENANCE.md](./05-development/DOCUMENTATION_MAINTENANCE.md) | `05-development/` | Draft | 2026-12-19 | Standards, maintenance policy, and skill routing rules |
| [TESTING_STRATEGY.md](./05-development/TESTING_STRATEGY.md) | `05-development/` | Draft | 2026-12-19 | TDD & seam-based testing strategy |
| [BACKLOG.md](./06-tickets/BACKLOG.md) | `06-tickets/` | Draft | 2026-12-19 | Master ticket backlog (ready for `ISH-001+` once environment & model gates pass) |

---

## 4. Reconciled Decisions & Remaining Open Documentation Gaps

### Reconciled on `2026-12-19`
1. **Confidence threshold:** Per-model `calibrated_threshold` in `recognition/<lang>/model_config.yaml` is authoritative; `.env.example` `0.75` is global fallback only.
2. **Session language field:** Standardized on `input_sign_language` across [API_SPECIFICATION.md](./03-technical/API_SPECIFICATION.md) and [DATABASE_SCHEMA.md](./03-technical/DATABASE_SCHEMA.md).
3. **Preferences `theme` & deletion:** Added optional `theme` (`system` / `light` / `dark` / `high-contrast`) and `DELETE /api/v1/preferences` to [API_SPECIFICATION.md](./03-technical/API_SPECIFICATION.md).
4. **PostgreSQL (`DATABASE_URL`):** Explicitly out of scope for MVP (retained in `.env.example` as a documented unused placeholder).
5. **Extension layout & local runtime:** Reconciled `extension/src/sidepanel/` in [FILE_STRUCTURE.md](./03-technical/FILE_STRUCTURE.md) and created [RECOGNITION_RUNTIME_API.md](./03-technical/RECOGNITION_RUNTIME_API.md) (`127.0.0.1:8001`).
6. **ISL model licensing & strategy:** Adopted a custom lightweight 11-sign ISL MLP trained on **AI4Bharat INCLUDE (CC BY 4.0)**; explicitly excluded redistributing/bundling unclear-license VSRS V1 weights.

### Remaining Open Items & Planned Docs (`Planned` / `Pending verification`)
- **Empty placeholder docs outside `docs/`:** `recognition/README.md` and `scripts/download_models.md` are currently `0 B`.
- **Implementation code:** All 59 source files under `backend/`, `extension/`, `recognition/`, `infrastructure/`, `scripts/`, `tests/`, and `docker-compose.yml` are currently `0 B` scaffolds.
- **Pending live verification gates:** Python 3.11 native `arm64` venv setup, custom 11-sign ISL MLP training & live webcam measurements, Sarvam live translation/TTS verification (`bulbul:v4-flash`), Chrome MV3 Side Panel `getUserMedia()` & localhost access, and Zoom Web Shadow-DOM overlay verification.
- **Planned future docs:** `05-development/` local developer setup guide, `07-security/` OWASP ASVS/AISVS threat model & checklists, `08-deployment/` AWS/packaging runbooks, and `09-research/` live verification reports.

---

## 5. References

- [Team Handoff Guide](./TEAM_HANDOFF.md)
- [Documentation Standards, Maintenance Policy & Skill Rules](./05-development/DOCUMENTATION_MAINTENANCE.md)
- [Repository Root README](../README.md)
- [Project Agent Instructions](../AGENTS.md)
