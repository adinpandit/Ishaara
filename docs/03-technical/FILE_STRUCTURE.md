# Recommended Repository File Structure

- **Purpose:** Document the canonical repository layout and structural rules separating the Chrome extension, FastAPI backend, separate ASL/ISL recognition adapters, local inference runtime, infrastructure, scripts, documentation, and tests.
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Documentation Index](../README.md) | [Team Handoff](../TEAM_HANDOFF.md) | [TRD](../02-architecture/TRD.md) | [ADR-0001](../02-architecture/adr/0001-local-webcam-and-side-panel-ux.md) | [Frontend Design Spec](./FRONTEND_DESIGN_SPEC.md) | [API Specification](./API_SPECIFICATION.md) | [Recognition Runtime API](./RECOGNITION_RUNTIME_API.md) | [Database Schema](./DATABASE_SCHEMA.md) | [Documentation Maintenance](../05-development/DOCUMENTATION_MAINTENANCE.md)

> **Actual vs Planned State (`2026-12-19`):**
> - **Implemented (documentation only):** `docs/` (including `docs/TEAM_HANDOFF.md`), `AGENTS.md`, `README.md`, `.env.example`, `.gitignore`, and `.agents/skills/`.
> - **Actual empty scaffolds (`0 B`, not yet implemented):** All 59 source files under `backend/`, `extension/`, `recognition/`, `infrastructure/`, `scripts/`, `tests/`, and `docker-compose.yml`, including the legacy `0 B` `extension/src/options/Options.tsx` scaffold.
> - **Planned paths (do not exist on disk yet — marked `[Planned]` below):** `extension/sidepanel.html`, `extension/src/sidepanel/`, `backend/app/api/routes/tts.py`, `backend/app/schemas/tts.py`, and `recognition/isl/train.py`. Per [ADR-0001](../02-architecture/adr/0001-local-webcam-and-side-panel-ux.md), `extension/src/sidepanel/` replaces the superseded `extension/src/options/` scaffold when Phase 3 begins.

---

## 1. Repository Layout

```text
ishaara/
├── README.md
├── AGENTS.md
├── .gitignore
├── .env.example
├── docker-compose.yml
├── .agents/
│   └── skills/                         # Project-local OWASP security skills
│
├── docs/
│   ├── README.md                       # Master documentation index
│   ├── TEAM_HANDOFF.md                 # Two-person hackathon handoff guide
│   ├── 01-product/
│   │   ├── PRD.md
│   │   ├── MVP_PLAN.md
│   │   ├── USER_FLOWS.md
│   │   └── UX_REQUIREMENTS.md
│   ├── 02-architecture/
│   │   ├── TRD.md
│   │   ├── GLOSSARY.md
│   │   └── adr/
│   │       └── 0001-local-webcam-and-side-panel-ux.md
│   ├── 03-technical/
│   │   ├── API_SPECIFICATION.md
│   │   ├── RECOGNITION_RUNTIME_API.md
│   │   ├── DATABASE_SCHEMA.md
│   │   ├── FILE_STRUCTURE.md
│   │   ├── FRONTEND_DESIGN_SPEC.md
│   │   └── UI_COMPONENT_INVENTORY.md
│   ├── 04-ai-recognition/
│   │   └── MODEL_EVALUATION.md
│   ├── 05-development/
│   │   ├── DOCUMENTATION_MAINTENANCE.md
│   │   └── TESTING_STRATEGY.md
│   ├── 06-tickets/
│   │   ├── BACKLOG.md
│   │   └── tickets/
│   ├── 07-security/
│   ├── 08-deployment/
│   └── 09-research/
│
├── extension/
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   ├── index.html                      # Popup HTML entry
│   ├── sidepanel.html                  # [Planned] Side Panel HTML entry (primary workspace)
│   ├── public/
│   │   ├── manifest.json               # MV3 manifest (sidePanel, storage, commands)
│   │   └── icons/
│   └── src/
│       ├── background/
│       │   └── service-worker.ts
│       ├── content/
│       │   ├── zoom-content.ts         # *.zoom.us Shadow-DOM overlay mount
│       │   └── caption-overlay.tsx
│       ├── options/
│       │   └── Options.tsx             # [Superseded 0 B scaffold — remove in Phase 3]
│       ├── popup/
│       │   ├── Popup.tsx               # Lightweight status card & launcher only
│       │   └── popup.css
│       ├── sidepanel/                  # [Planned] Primary workspace & sole MediaStream owner
│       │   ├── SidePanel.tsx
│       │   ├── onboarding/
│       │   └── settings/               # 4-section inline Settings Drawer (replaces options/)
│       ├── components/                 # Shared accessible UI primitives
│       │   ├── LanguageSelector.tsx
│       │   ├── CaptionPanel.tsx
│       │   ├── ProcessingIndicator.tsx
│       │   └── CameraControls.tsx
│       ├── services/
│       │   ├── api-client.ts
│       │   ├── camera.ts
│       │   └── recognition-client.ts
│       ├── state/
│       │   └── preferences.ts
│       └── types/
│           └── index.ts
│
├── backend/
│   ├── requirements.txt
│   ├── pyproject.toml
│   └── app/
│       ├── main.py
│       ├── config.py
│       ├── api/
│       │   └── routes/
│       │       ├── health.py
│       │       ├── models.py
│       │       ├── preferences.py      # GET / PUT / DELETE /api/v1/preferences
│       │       ├── translations.py
│       │       ├── tts.py              # [Planned] POST /api/v1/tts (Sarvam Bulbul)
│       │       └── sessions.py
│       ├── schemas/
│       │   ├── preferences.py
│       │   ├── translation.py
│       │   ├── tts.py                  # [Planned]
│       │   └── prediction.py
│       ├── services/
│       │   ├── sarvam_service.py
│       │   ├── preferences_service.py
│       │   └── model_registry.py
│       ├── db/
│       │   ├── dynamodb.py
│       │   └── repositories/
│       └── core/
│           ├── logging.py
│           └── security.py
│
├── recognition/
│   ├── README.md
│   ├── common/
│   │   ├── prediction.py
│   │   ├── temporal_smoothing.py
│   │   └── confidence.py
│   ├── asl/
│   │   ├── adapter.py
│   │   ├── preprocessing.py
│   │   ├── labels.json
│   │   └── model_config.yaml           # Authoritative per-model calibrated threshold & bounds
│   ├── isl/
│   │   ├── adapter.py
│   │   ├── preprocessing.py            # Shared MediaPipe HandLandmarker 126-D extraction & normalization
│   │   ├── train.py                    # [Planned] Custom 11-sign MLP training script (Developer 2)
│   │   ├── labels.json
│   │   └── model_config.yaml           # Authoritative per-model calibrated threshold & SHA-256 checksums
│   ├── runtime/
│   │   ├── webcam.py
│   │   └── inference_server.py         # Dedicated local FastAPI service (127.0.0.1:8001)
│   └── evaluation/
│       ├── evaluate.py
│       └── metrics.py
│
├── infrastructure/
│   └── aws/
│       ├── template.yaml
│       ├── iam/
│       └── dynamodb/
│
├── scripts/
│   ├── download_models.md
│   ├── verify_model_files.py
│   └── run_demo.sh
│
└── tests/
    ├── fixtures/
    └── e2e/
        └── test_webcam_flow.py
```

## 2. Structure Rules

- Keep ASL and ISL adapters, label maps, `model_config.yaml`, and preprocessing strictly separate.
- Keep `extension/src/sidepanel/` as the sole owner of local webcam capture and interactive settings; remove the superseded empty `extension/src/options/Options.tsx` scaffold when Phase 3 implementation begins.
- Keep Zoom Web Shadow-DOM overlay code (`extension/src/content/`) decoupled from local webcam capture (`extension/src/sidepanel/` and `extension/src/services/camera.ts`).
- Do not commit model weights or datasets unless their terms explicitly permit redistribution; store local model weights outside Git and verify SHA-256 checksums before loading.
- Ignore `.env`; commit only `.env.example`.
- Keep raw video processing strictly inside the local recognition runtime (`127.0.0.1:8001`) and out of the FastAPI translation/TTS backend and AWS Lambda.
- Keep `docs/` version-controlled and indexed in [docs/README.md](../README.md).

## 3. References

- [Documentation Index](../README.md)
- [ADR-0001: Local Webcam & Side Panel Architecture](../02-architecture/adr/0001-local-webcam-and-side-panel-ux.md)
- [Frontend Design Specification](./FRONTEND_DESIGN_SPEC.md)
- [Recognition Runtime API](./RECOGNITION_RUNTIME_API.md)
- [Documentation Maintenance Policy](../05-development/DOCUMENTATION_MAINTENANCE.md)
